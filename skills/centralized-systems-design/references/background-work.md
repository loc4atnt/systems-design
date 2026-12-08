# Background Work: Jobs, Schedules, and Reliable Side Effects

How to run work outside the request path in a centralized system, usually with nothing more than the database already in place.

**Contents:** What belongs in a job · The queue in the database · Idempotent handlers · Retries and dead jobs · Scheduled tasks · Reliable external side effects (outbox) · Long-running jobs · Fairness and limits · When to add a real broker · Review questions

---

## What belongs in a job

Move work out of the request when any of these is true:

- It calls a third party (email, SMS, payment follow-up, webhook, AI model, file conversion).
- It takes more than a few hundred milliseconds.
- It must eventually succeed even if the first attempt fails.
- The user does not need the result to continue.

Leave it in the request when the user is waiting for the answer and it is fast and local.

## The queue in the database

A jobs table in the same database as the business data is the right default. Its decisive advantage is **transactional enqueue**: the job is inserted in the same transaction as the change that needs it, so there is never an order without its confirmation email job, and never a job for an order that rolled back. An external broker cannot give that without extra machinery.

```sql
CREATE TABLE jobs (
  id          bigint GENERATED ALWAYS AS IDENTITY PRIMARY KEY,
  kind        text        NOT NULL,
  payload     jsonb       NOT NULL,
  run_at      timestamptz NOT NULL DEFAULT now(),
  attempts    int         NOT NULL DEFAULT 0,
  locked_at   timestamptz,
  status      text        NOT NULL DEFAULT 'pending',   -- pending | running | done | dead
  unique_key  text UNIQUE                               -- optional: dedupe at enqueue
);
CREATE INDEX ON jobs (run_at) WHERE status = 'pending';

-- A worker claims a batch. SKIP LOCKED lets many workers pull without blocking each other.
UPDATE jobs SET status = 'running', locked_at = now(), attempts = attempts + 1
WHERE id IN (
  SELECT id FROM jobs
  WHERE status = 'pending' AND run_at <= now()
  ORDER BY run_at
  LIMIT 10
  FOR UPDATE SKIP LOCKED
)
RETURNING *;
```

In practice use a maintained library that implements this pattern for the stack (for example pg-boss or Graphile Worker for Node, Oban for Elixir, Solid Queue or GoodJob for Rails, River for Go, Procrastinate for Python). They handle retries, scheduling, cleanup, and stuck-job recovery. Redis-backed queues (BullMQ, Sidekiq, Celery with Redis) are also fine choices when Redis is already present. They lose transactional enqueue, so pair them with the outbox pattern below for anything that must not be lost.

Operational notes:

- Delete or archive finished jobs promptly. A queue table with millions of dead rows bloats and slows claiming.
- Workers are the same codebase started with a different command. Scale them separately from web processes.
- A job claimed by a worker that then crashes must become claimable again. Libraries do this with a lock timeout or heartbeat.

## Idempotent handlers

Job delivery is at-least-once. A worker can finish the work and crash before marking the job done, and the job will run again. Every handler must therefore be safe to run twice.

| Technique | Example |
|---|---|
| Check state first | "If the order is already marked as confirmation-sent, exit." |
| Make the write a no-op on repeat | Upsert, or `UPDATE ... WHERE status = 'pending'` |
| Idempotency key to the third party | Pass a key derived from the job or business ID so the provider deduplicates the charge or message |
| Record the effect in the same transaction as the business change | Insert into `sent_notifications (order_id, kind)` with a unique constraint, then send. On repeat the insert conflicts. |

Pass IDs in the payload, not copies of the data. The handler loads current state, which avoids acting on stale snapshots.

## Retries and dead jobs

- Retry with exponential backoff and jitter (for example 30 seconds, 2 minutes, 10 minutes, 1 hour, 6 hours). Fixed-interval retries from many jobs line up and hammer a recovering provider.
- Distinguish retryable failures (timeout, 5xx, rate limit) from permanent ones (invalid address, 4xx validation). Do not retry the second kind.
- After the maximum attempts, mark the job dead and alert. Dead jobs need a human or an admin screen to inspect and re-run. Silent dead letters are lost work.
- Monitor queue depth and the age of the oldest pending job. Age is the better alert: it shows that work is not getting done, whatever the cause.

## Scheduled tasks

Cron-style work: nightly reports, reminder sweeps, subscription renewals, cleanup.

- With more than one app instance, a schedule inside the app process fires once per instance. Choose one: a single dedicated scheduler process; a lock per run (insert a row keyed by task name and scheduled time under a unique constraint, or take an advisory lock, and only the winner proceeds); or the queue library's built-in cron, which usually does the second.
- The scheduler only enqueues jobs. The work runs in workers with the normal retry behaviour.
- Design each task to catch up after downtime: "process everything due and not yet processed" based on data, not "do the 02:00 run". If the server was down at 02:00, the next run picks up the missed items.
- Sweeps over large tables work in batches with a cursor and can resume.

## Reliable external side effects (outbox)

The dual-write problem: "save to the database, then call the email API" can fail between the two, leaving a saved order with no email, or with retries, two emails. The fix in a centralized system is simple because the database is right there.

1. In the same transaction as the business change, insert a job (or an outbox row) describing the side effect.
2. Commit.
3. A worker picks it up, performs the external call with an idempotency key, and marks it done.

The business change and the intent to perform the side effect are now atomic. The side effect happens at least once, and the idempotency key makes that effectively once. Use this for emails, SMS, webhooks to customers, payment captures and refunds, pushing data to accounting or CRM systems, and updating a search index or cache.

For inbound webhooks apply the mirror image: verify, store the raw event with its provider ID under a unique constraint, acknowledge, and process from a job.

## Long-running jobs

- Break large work (import 200,000 rows, generate 5,000 invoices) into a parent job that fans out to many small jobs, or a job that processes one batch and re-enqueues itself with a cursor. Small jobs retry cheaply and survive deploys.
- Store progress in a table the UI can poll or receive over server-sent events.
- Handle shutdown: on a deploy, workers should stop taking new jobs, finish or checkpoint the current one within a grace period, and exit.
- Put generated files in object storage and give the user a link. Do not hold an HTTP request open for minutes.

## Fairness and limits

- **Separate queues or priorities** for interactive work (password reset email) and bulk work (monthly export), so bulk cannot delay interactive.
- **Per-tenant concurrency limits** so one customer's large import does not occupy every worker.
- **Rate limits toward third parties.** If a provider allows 10 requests per second, enforce it in the worker with a limiter keyed per provider, and let the queue absorb the backlog.
- **Bounded concurrency toward the database.** Workers share the connection budget with web processes (see `data.md`).

## When to add a real broker

Stay with the database queue until one of these is measured:

- Sustained throughput beyond what the table handles comfortably (roughly thousands of jobs per second), after tuning batch sizes and cleanup.
- Several independent consumers need the same event stream, or consumers need to replay history.
- Events must flow to systems outside this application at high volume.
- Queue churn is visibly hurting the primary database's other work.

The first step is usually a managed queue service for the hot job types, keeping the outbox so enqueueing stays reliable. A partitioned log (Kafka-style) is a larger commitment and belongs to a distributed design.

## Review questions

- [ ] Is every third-party call and every slow operation out of the request path?
- [ ] Is each job enqueued in the same transaction as the change that triggers it, or through an outbox?
- [ ] What happens if each handler runs twice? Is the answer "nothing bad"?
- [ ] Is there backoff with jitter, a maximum attempt count, and a visible dead-job list with an alert?
- [ ] With N app instances, how many times does each scheduled task fire?
- [ ] Does a missed schedule (server down) self-heal on the next run?
- [ ] Is the age of the oldest pending job monitored?
- [ ] Can a single tenant or a single bulk operation starve the queue?
