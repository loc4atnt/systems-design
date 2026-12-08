# Case: Job Scheduler and Durable Workflow

Running work outside the request path: background job queues, delayed tasks, distributed cron, and multi-step workflows that must survive crashes and deploys over minutes to months. Covers choosing the substrate, leases and retries, scheduling at scale, fairness between tenants, and durable execution.

**Contents:** When this applies · Scope questions · Scale sketch · Architecture · Key decisions · Deep dives (choosing the substrate, leases and retries, scheduling and cron, fairness and long jobs, durable workflows) · Failure modes · Review checklist · Related

---

## When this applies

Use it when work must happen later, elsewhere, or repeatedly, and a job that is lost, run twice, or stuck has a real cost: sending email, generating reports, charging subscriptions, syncing with partners, provisioning resources, multi-step onboarding.

**The smaller version.** Most systems never outgrow a jobs table. With PostgreSQL, workers claim work with `SELECT ... FROM jobs WHERE run_at <= now() AND status = 'ready' ORDER BY priority, run_at LIMIT 10 FOR UPDATE SKIP LOCKED`, and a single primary handles hundreds to low thousands of jobs per second, depending on payload size and how well vacuum keeps up with the row churn. The big advantage is that a job is enqueued in the same transaction as the business write, so there is no dual-write problem. Libraries such as Oban, River, Solid Queue, GoodJob, Graphile Worker, and pg-boss package this pattern. Everything below about idempotency, leases, retries, dead letters, fairness, and observability applies there unchanged. Move to a dedicated queue when job volume competes with the main workload for the database, and to a workflow engine when you are hand-building state machines across many steps.

## Scope questions that change the design

1. How long do jobs run: milliseconds, minutes, or hours? Long jobs need heartbeats and checkpoints.
2. What latency from enqueue to start is acceptable: sub-second, seconds, or minutes?
3. How many jobs per day, and how bursty? What share is delayed or recurring, and how far ahead?
4. What does running a job twice cost? What does never running it cost? Both answers set the delivery and retry policy.
5. Multi-tenant? Can one tenant enqueue a million jobs at once?
6. Is ordering needed, globally or per key (per account, per document)?
7. Do flows span several services or steps, wait on humans or external events, or run for days? That is a workflow, not a job.
8. What downstream limits exist (partner API quotas, database capacity)? Workers must respect them.

## Scale sketch

Assume 50 million jobs a day, peak 5x average, average run time 2 seconds, mostly I/O-bound.

- Arrival rate: 50,000,000 / 86,400 ≈ 580 jobs per second, peak about 2,900.
- Concurrency needed (Little's law: in-flight = rate × duration): 580 × 2 s ≈ 1,200 slots on average, about 5,800 at peak. At 50 concurrent jobs per I/O-bound worker process that is about 120 processes at peak. CPU-bound jobs need roughly one slot per core instead.
- Writes: each job goes through about 4 state changes (enqueued, claimed, heartbeat or retry, completed). 50 million × 4 = 200 million writes a day, about 2,300 per second average and 11,600 at peak. That is past what a jobs table on a shared primary should absorb, which is why this scale uses a dedicated queue.
- Delayed jobs: if 20 percent are scheduled up to 30 days out, 10 million a day × 30 days ≈ 300 million pending at steady state. At 1 KB each that is about 300 GB. They belong in time-bucketed storage, not in the hot ready queue.
- Cron: 1 million tenant schedules, 30 percent of them "at the top of the hour", means 300,000 jobs due in the same second. Spread them with deterministic jitter (hash of schedule ID into a window of a few minutes) unless the exact minute matters.

## Architecture

```
Services ──(same txn: business write + outbox or jobs row)──> Queue / broker (ready jobs)
                                                                 ▲         │ claim with lease
Scheduler (leader or claim-based) ───── due jobs ────────────────┘         ▼
   │ scans current bucket                                    Worker pools ──heartbeat / ack──> Queue
   ▼                                                            │       │
Scheduled-job store (time buckets)           retries exhausted  │       └──> Side effects (DB, APIs, email)
                                                                ▼
                                                       Dead-letter queue ──> alert, replay tool

Workflow engine: history store ──> task queues ──> workflow + activity workers ──> side effects
Everything above ──> metrics (depth, oldest-job age, lease expiries), traces, dashboard
```

| Component | Role | Notes |
|---|---|---|
| Queue or broker | Holds ready jobs and hands them out under a lease | SQS, RabbitMQ, Redis-based queues, Kafka with care, or a jobs table |
| Scheduler | Moves due delayed and cron jobs into the ready queue | Must fire each occurrence once across instances |
| Scheduled-job store | Holds future jobs indexed by due time | Time-bucketed so a scan touches only the current bucket |
| Workers | Claim, run, heartbeat, ack or fail | Stateless; drain gracefully on shutdown |
| Dead-letter queue | Parks jobs that exhausted retries or cannot be parsed | Needs an owner, alerting, and a replay tool |
| Workflow engine | Persists step history so multi-step flows resume after failure | Temporal, AWS Step Functions, Restate, Inngest, and similar |

## Key decisions

| Decision | Options | Choose |
|---|---|---|
| Substrate | Jobs table vs. queue with workers vs. durable-execution engine | See the first deep dive. Start with the simplest that meets the volume and flow complexity. |
| Delivery | At-most-once vs. at-least-once | At-least-once with idempotent handlers. At-most-once only for work that is safe to lose (cache warming, best-effort metrics). |
| Enqueue consistency | Write then publish vs. outbox vs. jobs row in the same DB | Same-DB jobs row or outbox. Never a bare dual write. |
| Lease length | Long fixed timeout vs. short lease plus heartbeat | Short lease (30 s to a few minutes) with heartbeat for anything that can run long. |
| Retry policy | Fixed interval vs. exponential backoff with jitter | Exponential with full jitter, capped, with a max attempt count and a dead-letter queue. |
| Multi-step flows | Choreography via events vs. orchestration vs. durable execution | Choreography for 2 to 3 loosely coupled steps. Orchestration or durable execution once you need to see, retry, or compensate the whole flow. |
| Tenant isolation | Shared FIFO vs. per-tenant queues or concurrency caps | Per-tenant caps from day one in multi-tenant systems. |

## Deep dives

### Choosing the substrate

- **Jobs table in the application database.** Transactional enqueue, easy inspection with SQL, one less system. Choose when volume is moderate (see the smaller version), jobs are mostly independent, and the team already runs PostgreSQL or MySQL well. Watch table bloat, index churn, and long-running claims holding back vacuum.
- **Dedicated queue with a worker fleet.** Scales throughput independently, isolates job load from the main database. Choose when volume or burstiness hurts the primary, or producers are many services. Needs an outbox for safe enqueue. Check the broker's limits: SQS, for example, caps per-message delay at 15 minutes, so longer delays need your own scheduler.
- **Durable-execution or workflow engine.** You write the flow as code or a state machine; the engine records each step's result and resumes from the last completed step after any crash. Choose when flows have several steps across services, include waits (timers, human approval, external callbacks), run for hours to months, or need compensation. The cost is a new runtime to operate or pay for, and programming rules (determinism, versioning) the team must learn.

A common mistake is a queue plus a hand-rolled `status` column per step plus cron sweepers to find stuck flows. That is a workflow engine without the tooling.

### Leases, heartbeats, retries, and dead letters

Delivery is at-least-once. A worker can finish the work and crash before it acks, so the job runs again. Handlers must be idempotent; see the last deep dive for how.

- **Lease.** Claiming a job makes it invisible to others until a deadline (SQS calls it the visibility timeout; a jobs table stores `locked_until`). If the worker does not ack in time, the job becomes visible again.
- **Heartbeat.** Long jobs extend the lease periodically, for example every third of the lease. Keep leases short so a dead worker's job is retried quickly.
- **Stalled is worse than dead.** A worker stuck in a GC pause, a hung socket, or a deadlock stops heartbeating, the lease expires, and a second worker starts. Then the first one wakes up and keeps writing. Defend with: timeouts on every outbound call shorter than the lease; a fencing token (the attempt number or lease version) that writes must present, so stale attempts are rejected; and a worker that checks whether it still holds the lease before committing results.
- **Retries.** Exponential backoff with full jitter, for example base 5 to 30 seconds, doubling, capped at an hour or so, random within the window so failed jobs do not retry in sync. Cap attempts (often 5 to 25 depending on how long recovery can take). Classify errors: retry transient failures (timeouts, 5xx, 429 with `Retry-After`), fail fast on permanent ones (validation errors, 4xx) straight to the dead-letter queue.
- **Poison jobs.** A job that crashes the worker process never reaches the failure handler. Count delivery attempts at claim time, not only on handled failures, so it still lands in the dead-letter queue.
- **Dead-letter queue.** Keep the payload, the last error, and the attempt history. Alert on arrivals. Provide a replay tool that re-enqueues after a fix, and decide who owns triage.

### Scheduling delayed jobs and cron at scale

- **Storage.** Keep future jobs out of the ready queue. Bucket them by due time (per minute or per second) in a table or sorted set; the scheduler reads only the current bucket and moves due jobs to the ready queue. A timing wheel is the in-memory form of the same idea: a ring of slots, each covering a tick, with hierarchical wheels for long delays, giving constant-time insert and expiry. Persist the jobs; the wheel is only an index.
- **Firing a cron exactly once across instances.** Two common designs:
  1. **Leader election.** One scheduler instance holds a lease (etcd, ZooKeeper, a Kubernetes Lease, a database advisory lock) and fires schedules. Pass the lease epoch as a fencing token so a deposed leader that wakes up cannot fire.
  2. **Unique-constraint claim.** Every instance computes due occurrences and tries `INSERT INTO cron_runs (schedule_id, fire_at) VALUES (...) ON CONFLICT DO NOTHING`, enqueuing the job in the same transaction. Exactly one insert wins. No leader, tolerant of instance loss, and idempotent by construction.
  The claim approach is simpler and is the better default when a database is available.
- **Misfire policy.** After an outage, decide per schedule: fire once now, fire every missed occurrence, or skip to the next. Billing usually wants catch-up; a "refresh dashboard" job wants skip.
- **Time zones.** Store schedules in the tenant's zone and compute the next fire time in it. Daylight saving skips and repeats local times; decide what a 02:30 job does on those days.
- **Clock skew.** Fire based on one clock (the database's `now()` or the leader's) rather than each instance's local clock.

### Fairness, priorities, and long-running jobs

- **Per-tenant concurrency caps.** Track running jobs per tenant (a counter in the database or an in-memory store, decremented on completion and on lease expiry) and skip tenants at their cap when claiming. Without this, one tenant's bulk import fills every worker.
- **Fair scheduling.** Per-tenant logical queues served round-robin or weighted, rather than one global FIFO. Weights can follow the pricing tier.
- **Priorities.** Strict priority starves low-priority work under sustained load. Prefer separate queues with reserved worker capacity, or weighted polling, plus aging so old jobs gain priority.
- **Downstream limits.** Rate-limit by the resource a job touches (partner API key, target database), not only by queue.
- **Long jobs.** Split large work into chunks that each finish within a few minutes. Otherwise checkpoint: persist a cursor (last processed ID, offset, page token) every N items, and resume from it on retry. Heartbeat with the progress so the dashboard shows it.
- **Graceful shutdown.** On SIGTERM, stop claiming, let in-flight jobs finish within the grace period, then checkpoint and release leases for the rest so they are retried at once instead of waiting for lease expiry. Make the platform's grace period (30 seconds by default on Kubernetes) match the longest job you let run to completion.
- **Deploys.** Jobs enqueued by the old version are run by the new one. Version payloads, keep handlers able to read the previous format for at least one release, and remove old job types only after their queue drains.

### Durable workflows

- **Choreography versus orchestration.** In choreography each service reacts to events and emits the next. It is loosely coupled but the flow exists nowhere as a whole, so "where is order 123 stuck?" is hard to answer. In orchestration one component drives the steps and owns the state. Choose orchestration once a flow has more than a few steps, needs timeouts, or needs compensation.
- **Deterministic replay.** Engines in the Temporal style persist an event history (step started, step result, timer fired). After a crash, the workflow code re-runs from the start and the engine feeds back recorded results instead of re-executing steps. So workflow code must be deterministic: no direct clock reads, random numbers, network calls, or iteration over unordered maps. Side effects go in activities (steps), and time and randomness come from the SDK. Other engines (Step Functions, Restate, Inngest) reach the same goal with a state-machine definition or a journal of completed steps, with different programming rules.
- **Versioning in-flight workflows.** A flow started last month may still be running when you change its code. Changing step order breaks replay of old histories. Options: branch on a version marker recorded in the history, pin running executions to the definition or worker build that started them, or start new executions under a new workflow type and let old ones drain. Test replay of recorded production histories against new code in CI.
- **Compensation (saga).** Each step that changes the world has an undo step: cancel the reservation, refund the charge, deprovision the resource. On failure, run compensations for completed steps in reverse order. Compensations must also be idempotent and retryable, and some effects cannot be undone (an email sent), so order irreversible steps last.
- **Exactly-once side effects do not exist.** The engine can guarantee a step's result is recorded once, but the call to the outside world can still happen more than once. Make the effect idempotent: pass an idempotency key derived from workflow ID plus step ID to the downstream API, use conditional writes (`INSERT ... ON CONFLICT DO NOTHING`, `UPDATE ... WHERE state = 'expected'`), or record "done" in the same transaction as the effect.

## Failure modes

| What fails | Effect | Mitigation |
|---|---|---|
| Worker crashes after the effect, before ack | Job runs twice | Idempotent handlers, idempotency keys downstream |
| Worker stalls, lease expires | Two attempts run concurrently | Short lease plus heartbeat, call timeouts below lease, fencing token |
| Enqueue after commit fails | Job silently never runs | Jobs row or outbox in the same transaction |
| Downstream outage | Retry storm, then mass dead-lettering | Backoff with jitter, circuit breaker, pause queue, bulk DLQ replay |
| One tenant floods the queue | Others starve | Per-tenant caps and fair scheduling |
| Two scheduler instances both fire | Duplicate cron runs | Unique-constraint claim or fenced leader |
| Scheduler down for an hour | Missed occurrences | Explicit misfire policy, alert on schedule lag |
| Deploy changes workflow code | Replay fails for in-flight flows | Version markers, pinning, replay tests in CI |
| Deploy kills long jobs | Work lost or restarted from zero | Graceful drain, checkpoints, lease release on shutdown |

## Review checklist

- [ ] Every handler is idempotent, and the review names how (key, conditional write, or dedupe record in the same transaction).
- [ ] Enqueue is transactional with the business write (jobs row or outbox).
- [ ] Leases are short with heartbeats; outbound calls time out well inside the lease; stale attempts are fenced.
- [ ] Retries use exponential backoff with jitter, a max attempt count, error classification, and a dead-letter queue with an owner.
- [ ] Each cron occurrence fires once across instances, with a stated misfire and time-zone policy.
- [ ] Multi-tenant queues have per-tenant concurrency caps and fair scheduling.
- [ ] Long jobs checkpoint; workers drain on shutdown; payloads are versioned across deploys.
- [ ] Workflows keep side effects in steps, keep workflow code deterministic, and have a versioning plan for in-flight runs.
- [ ] Metrics: queue depth, age of the oldest ready job, throughput, failure and retry rates, DLQ size, lease expirations, per-tenant backlog. Alerts fire on oldest-job age, not only depth.
- [ ] Trace context travels in job metadata so one trace links the enqueue to every attempt.

**Red flags:** "the queue guarantees exactly-once, so handlers need not be idempotent"; publishing to the queue after the database commit with no outbox; a 6-hour visibility timeout instead of a heartbeat; retrying immediately in a tight loop; cron running on every app instance; a single FIFO shared by all tenants; workflow code that calls `now()` or an HTTP API directly; a dead-letter queue nobody watches.

## Related

- `case-distributed-message-queue.md`: broker internals, partitions, consumer groups.
- `patterns-reliability.md`: retries, backoff, circuit breakers, timeouts.
- `patterns-data-consistency.md`: outbox, sagas, idempotency.
- `patterns-coordination.md`: leader election, leases, fencing tokens.
- `chapter-04-design-rate-limiter.md`: per-tenant and per-resource limits.
- `case-webhook-delivery.md`: a delivery pipeline built on these job primitives.
- `case-payment-and-ledger.md`: idempotency keys toward external providers.
