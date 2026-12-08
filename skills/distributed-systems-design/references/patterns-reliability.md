# Patterns: Reliability Under Partial Failure

How a system keeps serving when some of its parts are slow, broken, or overloaded. In a distributed system the normal state is that something, somewhere, is failing; these patterns decide whether that becomes a blip or an outage. Most of them cost code, configuration, and operational attention, so size them to the SLO rather than adding all of them by default. A single service talking to a single database inside one transaction needs very little of this: timeouts, sane retries, and readiness checks cover most of it. The rest earns its place when there are many hops, shared dependencies, or many tenants.

**Contents:** Pick by symptom · Calls between services (timeouts, retries, idempotency keys, circuit breaker, hedging) · Overload (bulkheads, backpressure, load shedding, rate vs concurrency limits, thundering herd, metastable failure) · Health and failure modes (health checks, static stability, fail open vs closed) · Blast radius and topology (cells, shuffle sharding, staged rollout, multi-AZ vs multi-region) · Deciding how much (SLOs, chaos testing) · Related

---

## Pick by symptom

| Symptom or requirement | Pattern | Section |
|---|---|---|
| Requests hang, threads pile up behind one slow dependency | Timeouts and deadline propagation | Timeouts |
| Transient errors fail user requests | Retries with backoff and jitter | Retries |
| A brief blip turns into a traffic spike many times normal | Retry budgets, retry at one layer only | Retries |
| A retry charged, emailed, or created something twice | Idempotency keys | Idempotency keys |
| A dead dependency keeps getting hammered and slows every caller | Circuit breaker | Circuit breaker |
| One noisy tenant or endpoint degrades everyone | Bulkheads, per-tenant limits | Bulkheads |
| Queues grow without bound, latency climbs for minutes | Backpressure, bounded queues | Backpressure |
| Overload makes everything slow instead of some things failing fast | Load shedding, admission control | Load shedding |
| A fixed QPS limit is wrong after every deploy or scale event | Adaptive concurrency limits | Rate vs concurrency |
| p99 is 10x p50 and fan-out amplifies it | Hedged requests | Hedging |
| Restarts cascade across the fleet when the DB is slow | Liveness vs readiness | Health checks |
| Cache expiry or cold start floods the database | Coalescing, jittered TTL, stale-while-revalidate | Thundering herd |
| The trigger is gone but the system stays down | Metastable failure handling | Metastable failures |
| Control plane outage takes down the data plane | Static stability | Static stability |
| A bad deploy or poison request hits every customer at once | Cells, shuffle sharding, staged rollout | Blast radius |
| Need to survive a zone or region loss with defined data loss | Multi-AZ / multi-region, RPO and RTO | Topology |
| Unsure how much of this is warranted | SLOs and error budgets | SLOs |

---

## Calls between services

### Timeouts and deadline propagation
**Problem.** A call with no timeout waits forever. Threads, connections, and memory leak into the wait, and a slow dependency becomes a dead caller.
**How it works.**
1. Every network call has a timeout: connect timeout (short, around 100 ms to 1 s) and request timeout set from the dependency's measured latency (for example p99.9 plus margin), not a round number.
2. The edge sets an overall deadline for the user request (for example 2 s). Each hop passes the remaining time downstream (gRPC does this natively; with HTTP use a header) and subtracts its own work.
3. A service that receives a request with too little remaining budget fails it immediately instead of starting work nobody will wait for.
```
edge: deadline = now + 2000ms
  svc A (spent 150ms) → call B with timeout = min(B_default, deadline - now - 50ms safety)
    svc B: if deadline - now < expected_work → return DEADLINE_EXCEEDED without querying the DB
```
**Use when.** Always. There is no case for an unbounded network call.
**Pitfalls.** Inner timeouts longer than outer ones, so the caller gives up while the callee keeps working. Library defaults of 30 to 60 s or infinity. Timing out the client but not cancelling the server-side query. Treating a timeout as "failed" when the operation may have succeeded (see idempotency keys).
**Review check.** Does every outbound call have an explicit timeout shorter than its caller's? Is the deadline propagated and checked before expensive work?

### Retries with backoff, jitter, and budgets
**Problem.** Many failures are transient, so retrying helps. Uncoordinated retries also multiply load at exactly the moment a dependency is struggling.
**How it works.**
1. Retry only errors that are plausibly transient and only operations that are safe to repeat (idempotent by nature or by key). Do not retry 4xx validation errors.
2. Exponential backoff with full jitter: `sleep = random(0, min(cap, base * 2^attempt))`. Jitter prevents synchronised retry waves.
3. Cap attempts (2 to 3 total is usually enough) and stay inside the request deadline.
4. Retry budget: retries may add at most a fixed fraction of normal traffic (around 10 percent) per client. When the budget is spent, fail fast. gRPC retry throttling and several service meshes implement this.
5. Retry at one layer. If five layers each retry 3 times, one user request can become 4^5 = 1024 calls at the bottom.
**Use when.** Calls to remote dependencies with transient failure modes. Honour `Retry-After` and 429/503 signals from the server.
**Pitfalls.** Retrying non-idempotent writes. Retrying on timeout against an overloaded service (the retry adds load to the thing that is slow). Fixed-interval retries with no jitter. Client SDK, sidecar, and application all retrying independently.
**Review check.** Which single layer owns retries for this path? Is there a budget or token bucket that stops retry storms?

### Idempotency keys
**Problem.** At-least-once delivery and client retries mean the same request arrives more than once. Without dedupe, the side effect happens twice.
**How it works.**
1. The client creates one key per user intent (a UUID per click of "Submit") and resends it on every retry.
2. The server stores `(scope, key) → request_hash, status, response, created_at` under a unique constraint, written in the same transaction as the effect.
3. Same key and same body: return the stored response. Same key, different body: reject (422). Same key while the first is still in flight: 409 or wait, never a second execution.
4. Scope the key to the caller (tenant or account) so two clients cannot collide or probe each other's keys.
5. Expire records after the longest retry window plus margin (24 hours to 7 days is common). Downstream calls derive their own key from yours so the chain dedupes end to end.
**Use when.** Any mutating API that clients or queues may retry, and any call to an external provider with side effects.
**Avoid when.** The operation is naturally idempotent (`PUT` of a full resource, `SET status = 'shipped' WHERE status = 'packed'`).
**Pitfalls.** Storing the key in a cache with a short TTL, separate from the effect, so a crash between them loses dedupe. Generating the key server-side per attempt. Keys that expire before the client's last retry. See `case-payment-and-ledger.md` for a full worked flow.
**Review check.** Is the dedupe record committed atomically with the side effect? What happens when a retry arrives while the first attempt is still running?

### Circuit breaker
**Problem.** When a dependency is down, every caller still waits for timeouts, burning threads and adding load to the thing trying to recover.
**How it works.** Wrap calls in a state machine per dependency (or per dependency and endpoint):
1. Closed: calls pass; track failure rate and slow-call rate over a rolling window.
2. Open: after the rate crosses a threshold with a minimum request count, fail immediately (or serve a fallback) for a cool-down period.
3. Half-open: let a few probe calls through; close on success, reopen on failure.
**Use when.** Calls to dependencies that can fail as a whole, where a fast failure or fallback is better than a slow one.
**Avoid when.** Inside a single database transaction or for calls with no sensible fallback where failing fast changes nothing. A retry budget plus timeouts often gives most of the benefit with less tuning.
**Pitfalls.** One breaker for a dependency with many independent hosts or partitions, so one bad shard opens the breaker for all. Thresholds with no minimum volume, so two failures at 3 a.m. trip it. No metric or alert on breaker state. A fallback that calls another overloaded service.
**Review check.** What does the caller return while the breaker is open? Is breaker granularity aligned with how the dependency actually fails?

### Hedged requests and tail latency
**Problem.** With fan-out, the slowest of N calls sets the response time. If one backend call has a 1 percent chance of being slow, a request fanning out to 100 backends is slow most of the time.
**How it works.** Send the request to one replica. If it has not answered by roughly the p95 latency, send a second copy to another replica and take whichever answers first; cancel the loser. This adds only a few percent extra load while cutting the tail sharply. Variants: tied requests (both replicas know about each other and cancel on start), and backup requests only for reads.
**Use when.** Read-only or idempotent calls to replicated backends where tail latency dominates (search, storage reads, fan-out aggregation).
**Avoid when.** Non-idempotent writes, or when the backend is slow because it is overloaded (hedging then adds load). Cap the hedge rate.
**Pitfalls.** Hedging immediately instead of after a delay (doubles load). No cancellation. Hedging every layer.
**Review check.** Is hedging limited to idempotent reads, delayed to around p95, and capped as a fraction of traffic?

---

## Overload

### Bulkheads and isolation
**Problem.** Shared pools (threads, connections, memory, a shared queue) let one slow dependency or one heavy tenant exhaust capacity for everyone.
**How it works.** Partition resources so a failure fills only its own compartment: separate connection pools or concurrency limits per downstream dependency; separate worker pools or queues for interactive vs batch traffic; per-tenant quotas and, for large tenants, dedicated capacity. At larger scale this becomes cells (see Blast radius).
**Use when.** Multiple dependencies or traffic classes share a process, or tenants differ widely in size.
**Pitfalls.** Pools sized so small they cause their own queueing. Isolation in the app tier but one shared database that still couples everyone.
**Review check.** If dependency X hangs, which other requests still succeed? Can one tenant consume more than a set share of any shared resource?

### Backpressure and bounded queues
**Problem.** An unbounded queue hides overload until memory runs out or latency is minutes. By then every queued item is stale.
**How it works.** Every queue and buffer has a maximum size. When full, the producer is told to slow down (blocking, credit-based flow control, TCP or HTTP/2 window, 429 or 503 with `Retry-After`) or the item is rejected. Size the queue by the latency you can tolerate: by Little's law, items waiting = arrival rate x wait time, so a queue holding 10 s of work means 10 s of added latency. For async pipelines, consumers pull at their own pace and lag is monitored and alerted.
**Use when.** Always for in-process queues; deliberately chosen depth for brokers.
**Pitfalls.** "Add a queue" to absorb a load spike that is not a spike but a sustained capacity gap. FIFO under overload serves the oldest requests, whose clients have already given up; prefer dropping old work or adaptive LIFO under pressure.
**Review check.** What is the maximum depth of each queue, and what happens to the producer when it is reached?

### Load shedding, admission control, and brownout
**Problem.** Past saturation, throughput falls as contention rises. Serving everyone slowly is worse than serving most people normally and rejecting the rest fast.
**How it works.**
1. Detect overload from local signals: concurrency in flight, queue wait time, CPU, or request deadline already expired.
2. Reject early and cheaply (before parsing large bodies or touching the database) with 503 or 429.
3. Prioritise: classify requests (checkout over browse, interactive over batch, paying over free, retries lowest) and shed from the bottom first.
4. Brownout: turn off optional work under load (recommendations, rich previews, non-critical writes) so the core path stays within SLO.
5. Client-side throttling: clients track their own recent rejection rate and drop a share of requests locally before sending, so a rejecting server is not also paying to receive and refuse traffic.
6. Graceful degradation is designed per feature in advance: what the page shows when recommendations, search, or avatars are unavailable.
**Use when.** Any service that can receive more than its capacity, which is every public service.
**Pitfalls.** Shedding only at the load balancer by connection count, which cannot see request cost. Clients that retry shed requests immediately. No test that the shedding path itself is cheap.
**Review check.** Under 2x expected peak, which requests fail, and does the critical path stay within SLO?

### Rate limiting vs concurrency limiting
**Problem.** A fixed requests-per-second limit protects against abuse but not against overload: capacity changes with request mix, deploys, and dependency latency.
**How it works.** Rate limits (token bucket and friends, see `techniques.md` and `chapter-04-design-rate-limiter.md`) are a fairness and abuse control per client. Concurrency limits cap requests in flight, which tracks actual capacity: concurrency = throughput x latency. Adaptive concurrency limiters (TCP-congestion-style algorithms such as AIMD or gradient-based ones, available in Envoy and in libraries such as Netflix concurrency-limits) raise the limit while latency stays flat and cut it when latency rises.
**Use when.** Rate limits at the edge per tenant or API key. Concurrency limits on each service and on calls into each dependency.
**Pitfalls.** Global rate limit set from a load test that no longer reflects the system. Adaptive limits without a floor, so a latency blip collapses throughput.
**Review check.** Is there a limit that reacts to the server's actual latency, not only a static QPS number?

### Thundering herd and cache stampede
**Problem.** Many clients do the same expensive thing at once: a hot cache key expires, a cache cluster restarts cold, or every client reconnects after an outage.
**How it works.**
- Request coalescing ("single flight"): one request per key recomputes; concurrent requests wait for its result.
- Jittered TTL: `ttl = base * random(0.9, 1.1)` so keys written together do not expire together.
- Stale-while-revalidate: serve the expired value while one background refresh runs. Probabilistic early refresh does the same without a lock.
- Reconnect and retry storms: jittered reconnect backoff on clients; warm caches before shifting traffic.
**Use when.** Hot keys with expensive recomputation, caches in front of databases sized for cache-hit traffic only.
**Pitfalls.** A database that can only survive with a warm cache, and no plan for a cold start. Lock-based coalescing with no timeout on the lock.
**Review check.** If the cache is flushed, can the backing store survive the miss rate, and what limits it?

### Metastable failures
**Problem.** A trigger (a spike, a slow deploy, a brief dependency outage) pushes the system into a bad state that sustains itself after the trigger is gone. Typical loops: timeouts cause retries, retries add load, load causes more timeouts; a cold cache causes database load, which slows cache fills.
**How it works.** Break the feedback loop rather than add capacity alone: retry budgets and backoff, load shedding that drops work whose deadline has passed, circuit breakers, capped queue depth, and cache warming. Have a recovery lever that removes load quickly (shed a traffic class, disable retries, drain queues). Test recovery, not only failure: after the fault is removed, does the system return to normal without human help?
**Pitfalls.** Running near the knee of the latency curve in normal operation, so any blip tips it over. Autoscaling that cannot react faster than the loop amplifies.
**Review check.** Which feedback loops can amplify load here, and what breaks each one?

---

## Health and failure modes

### Health checks: liveness vs readiness
**Problem.** Health checks that are too shallow route traffic to broken instances. Checks that are too deep turn a dependency outage into fleet-wide restarts.
**How it works.**
- Liveness: "is this process wedged?" Check only local state (event loop responsive, not deadlocked). Failure means restart.
- Readiness: "should I receive traffic now?" Can include warm-up, local resource limits, and maybe critical dependencies. Failure means remove from the load balancer, not restart.
- Startup probe for slow-starting processes, so liveness does not kill them during boot.
- Graceful shutdown: on SIGTERM, fail readiness first, wait for the load balancer to stop sending traffic, finish in-flight work, then exit. Skipping this turns every deploy into a burst of errors.
- Dependency health belongs in metrics and alerts, not in probes that restart or deregister instances.
**Pitfalls.** Liveness that pings the database: when the database is slow, every instance fails liveness, every instance restarts, and the restart storm adds load to the database. Readiness that fails all instances at once, leaving nothing in the pool; load balancers should fail open when every target is unhealthy.
**Review check.** Does liveness depend on anything outside the process? What happens if every instance fails readiness at the same time?

### Static stability
**Problem.** Systems that need a control plane (config service, service discovery, autoscaler, DNS change) to keep running fail when that control plane fails, often during the incident that needed it.
**How it works.** Keep the data plane able to run with its last known good state: cache config and discovery results locally and keep using them if refresh fails; pre-provision enough capacity to lose a zone without needing to launch instances; avoid recovery paths that depend on the thing that broke.
**Review check.** If the control plane is down for an hour, does the data plane keep serving with the current config?

### Failing open vs failing closed
**Problem.** Every dependency check (auth, rate limiter, fraud score, feature flag service) needs a defined behaviour when the dependency is unavailable.
**How it works.** Decide per check and write it down. Fail closed when a wrong "allow" is costly or unsafe (authentication, authorisation, payments over a threshold). Fail open when the check is advisory and blocking would cause a bigger outage than it prevents (rate limiter, non-critical feature flags, recommendation filters). Many checks split: allow low-value, block high-value.
**Pitfalls.** The default exception handler deciding by accident. Failing open on authz.
**Review check.** For each synchronous dependency, is the failure direction explicit and tested?

---

## Blast radius and topology

### Cells, shuffle sharding, staged rollout, kill switches
**Problem.** A bad deploy, a poison request, or a runaway tenant affects every customer when everything is shared.
**How it works.**
- Cells: run several independent copies of the full stack, each serving a subset of tenants, with a thin routing layer. A failure is contained to one cell. Costs: duplicated fixed overhead, a routing and placement layer, cross-cell operations become harder.
- Shuffle sharding: assign each tenant to a random small subset of workers (say 2 of 16). Two tenants rarely share the same full subset, so a poison tenant takes down only its own combination.
- Staged rollout: deploy to one canary instance, then one zone or cell, then the rest, with automated rollback on SLO regression. The same for config changes, which cause as many outages as code.
- Feature flags and kill switches: ship dark, enable gradually, and keep a fast off switch for expensive or risky features. Flags must be readable when the flag service is down (static stability) and removed after rollout.
**Use when.** Cells and shuffle sharding at large multi-tenant scale. Staged rollout and kill switches for nearly everyone.
**Review check.** What fraction of customers does the worst single bad change reach before it is stopped automatically?

### Multi-AZ vs multi-region, active-passive vs active-active
**Problem.** Zones fail occasionally; regions fail rarely but visibly. Each step up in topology adds cost and consistency problems.
**How it works.** Define RPO (how much data you may lose) and RTO (how long you may be down) per service, then pick the cheapest topology that meets them.

| Topology | Typical RPO / RTO | Cost and complexity |
|---|---|---|
| Single region, multi-AZ, sync replica | ~0 / minutes | Baseline for production. Synchronous replication across zones is cheap in latency. |
| Active-passive across regions, async replication | Seconds to minutes / minutes to an hour | Standby capacity, replication lag means some data loss on failover, failover must be rehearsed. |
| Active-active across regions | ~0 to seconds / near zero for reads | Every write path needs a conflict story (home region per entity, CRDTs, or a globally consistent database with cross-region write latency). |

Failover mechanics matter as much as topology: who decides to fail over (a human with a runbook is often right for regions), how traffic moves (DNS with low TTL, anycast, or a global load balancer), how the old primary is fenced so it cannot keep accepting writes (see `patterns-coordination.md`), and how you fail back.
**Use when.** Multi-AZ for any production system. Multi-region when the business cost of a region outage, or regulatory residency, justifies doubling infrastructure and solving write conflicts.
**Pitfalls.** Active-active chosen for prestige with no plan for concurrent writes. A failover that has never been run. A "multi-region" setup whose auth, DNS, or deploy pipeline lives in one region.
**Review check.** What are the stated RPO and RTO, and when was failover last exercised?

---

## Deciding how much

### SLOs and error budgets
**Problem.** Without a target, every reliability pattern looks necessary, and none can be traded against feature work.
**How it works.** Pick a few user-facing SLIs (success rate and latency at a percentile for key journeys). Set an SLO such as 99.9 percent of checkout requests succeed under 1 s over 28 days. The error budget is the allowed failure: 99.9 percent is about 43 minutes a month, 99.99 percent about 4.3 minutes. Burn-rate alerts page when the budget is being spent fast. When the budget is healthy, ship; when it is exhausted, prioritise reliability. Each nine roughly multiplies cost and needs patterns from further down this file.
Dependency arithmetic: availabilities of hard serial dependencies multiply. Five dependencies at 99.9 percent each cap the caller near 99.5 percent before its own failures. To promise more than your dependencies, you need redundancy, caching, or degradation that removes them from the critical path.

| Target | Usually needs |
|---|---|
| 99 to 99.5% | Timeouts, retries, health checks, one zone with backups |
| 99.9% | Multi-AZ, staged rollout, load shedding, on-call with runbooks |
| 99.95 to 99.99% | Bulkheads, static stability, automated rollback, tested failover, possibly cells or multi-region |

**Pitfalls.** SLOs on internal metrics (CPU) rather than user experience. 100 percent targets. A dependency with a lower SLO than the one you promise.
**Review check.** What SLO is this design meeting, and which patterns here are needed for it versus nice to have?

### Chaos and game-day testing
**Problem.** Failure handling that is never exercised does not work when needed: timeouts are wrong, failover scripts rot, runbooks are stale.
**How it works.** Inject faults deliberately, starting in staging and moving to production with a small blast radius: kill instances, add latency to a dependency, drop a zone, expire certificates, fill a disk. Game days rehearse a scenario end to end with the on-call team. Define the expected outcome first, stop if SLOs breach, and file what broke.
**Use when.** Once the basics exist (timeouts, retries, health checks, alerting). Chaos on a system without them only confirms it is fragile.
**Review check.** Which failure modes in this design have been tested, and when?

---

## Related

- `patterns-data-consistency.md`: outbox, inbox dedupe, sagas, delivery semantics, replication lag.
- `patterns-coordination.md`: leader election, leases, fencing tokens, failure detection.
- `techniques.md`: rate limiting algorithms, failover, heartbeat, gossip, cache-aside.
- `case-payment-and-ledger.md`: idempotency and timeouts applied end to end.
- `updates-since-the-classics.md`: what the chapter files under-cover here.
