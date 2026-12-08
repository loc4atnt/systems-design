# Data Design for a Single Primary Database

The database is the centre of a centralized system. This file covers what to decide and the mistakes that cost the most. Examples use PostgreSQL. The principles carry to MySQL and SQL Server, with differences noted where they matter.

**Contents:** One database, many jobs · Schema principles · Identifiers · Transactions and concurrency · Indexing · Connections and pooling · Schema migrations · Multi-tenancy · Large tables · Replicas · Reporting and analytics · SQLite · Review questions

---

## One database, many jobs

At centralized scale, a relational database replaces several pieces of infrastructure. Each row below is one less system to deploy, monitor, back up, and keep consistent with the others.

| Need | In-database approach | Good until roughly |
|---|---|---|
| Job queue | Jobs table claimed with `FOR UPDATE SKIP LOCKED` | Hundreds to low thousands of jobs per second |
| Scheduled tasks | Scheduler process plus a lock, or an in-database cron extension | Always fine at this scale |
| Full-text search | Text-search index (GIN on `tsvector`), trigram index for fuzzy match | A few million documents, modest relevance needs |
| Document / flexible data | `JSONB` columns with indexes | Fine indefinitely for attributes that vary by record |
| Pub/sub between app instances | `LISTEN/NOTIFY` | Thousands of notifications per second, small payloads |
| Cache of expensive results | Materialized view or summary table | Until refresh cost hurts |
| Time-series | Time-partitioned table, or a time-series extension | Tens of thousands of points per second with partitioning |
| Geospatial | PostGIS | Millions of places |
| Vector similarity | pgvector | A few million vectors |
| Key-value with expiry | Table with `expires_at` and a cleanup job | Until write rate or latency demands memory |

Use the specialised system when a measured limit is reached, not before. Note the limits in the design's growth path.

## Schema principles

- **Model the business first, normalised.** One fact in one place. Denormalise later, deliberately, for a measured read path.
- **Constraints are the specification.** `NOT NULL`, `UNIQUE`, foreign keys, `CHECK`, and exclusion constraints hold no matter which code path writes. Application validation gives good error messages. Constraints give guarantees. Use both.
- **Make illegal states unrepresentable where it is cheap.** A `status` column with a check constraint or enum. A unique index on `(user_id, idempotency_key)`. A partial unique index for "only one active subscription per account".
- **Money is an integer of minor units plus a currency code**, or an exact decimal type. Never floating point.
- **Time is stored as an absolute timestamp with time zone** (UTC inside). Store the user's or location's time zone separately when local time matters (opening hours, appointments).
- **Record who and when.** `created_at`, `updated_at`, and for anything sensitive an append-only audit table (who changed what, from what, to what).
- **Soft delete with care.** A `deleted_at` column leaks into every query and every unique constraint. Prefer real deletes plus an audit or archive table, unless the product has an undelete feature.
- **State machines get a history.** For orders, bookings, documents: keep a transitions table. It answers most support questions.
- **Use JSON for what is truly variable** (provider payloads, per-tenant custom fields), not to avoid deciding on a schema for core entities.

## Identifiers

| Choice | Use when |
|---|---|
| `bigint` identity (auto-increment) | Default for internal keys. Small, fast, ordered. Completely fine on a single primary. |
| UUIDv7 (time-ordered) | IDs are generated outside the database, exposed publicly, or the data may be merged across systems later |
| Random UUIDv4 | Avoid as a primary key on large tables. Random inserts scatter across the index and hurt cache locality. |
| Short public code (order number, booking reference) | A separate unique column for humans. Do not expose sequential internal IDs where they reveal volume or invite enumeration. |

## Transactions and concurrency

Local transactions are the main reason to be centralized. Use them fully.

**Keep transactions short.** No network calls, no user think-time, no large loops inside. Long transactions hold locks and block cleanup.

**Know the default isolation.** PostgreSQL defaults to Read Committed: each statement sees data committed before it began, so two transactions can both read a value and both write based on it. MySQL InnoDB defaults to Repeatable Read, which behaves differently but still allows lost updates through plain read-then-write. Neither default makes read-modify-write safe on its own.

**Every read-modify-write needs one of these:**

| Technique | Shape | Use when |
|---|---|---|
| Atomic statement | `UPDATE stock SET qty = qty - 1 WHERE id = $1 AND qty >= 1` then check rows affected | The rule fits in one statement. Simplest and fastest. |
| Row lock | `SELECT ... FOR UPDATE` then decide then write, in one transaction | The decision needs application logic over the current row |
| Optimistic version | `UPDATE ... SET ..., version = version + 1 WHERE id = $1 AND version = $2` | Conflicts are rare, or the edit spans user think-time (forms) |
| Constraint | Unique, check, or exclusion constraint. Catch the violation and report it. | The rule is "no two rows may...". The strongest option, since it cannot be bypassed. |
| Serializable isolation | Run the transaction at `SERIALIZABLE` and retry on serialization failure | Complex invariants across several rows where locks are hard to reason about |
| Advisory lock | `pg_advisory_xact_lock(key)` | Serialising a whole operation per entity (per account, per tenant) |

Typical places that need this: stock and seat counts, balance changes, "first come first served" claims, sequence-like counters (invoice numbers), status transitions, and uniqueness that spans rows (no overlapping bookings: use an exclusion constraint on a time range).

**Lock in a consistent order** when a transaction takes several row locks (for example, lowest ID first) to avoid deadlocks. Handle the deadlock error by retrying the transaction.

**Idempotency for requests that create things.** Store the client's idempotency key with a unique constraint in the same transaction as the effect. A repeat returns the stored result.

## Indexing

- Start from the queries. List the five to ten that run most often or matter most, and index for them.
- Every foreign key that is used for joins or cascading deletes needs an index on the referencing column. PostgreSQL does not create it automatically.
- Composite index column order: equality columns first, then the range or sort column. An index on `(tenant_id, created_at)` serves "this tenant's latest rows". An index on `(created_at, tenant_id)` mostly does not.
- Partial indexes for hot subsets: `WHERE status = 'pending'`.
- Unused indexes are not free. Each one slows writes and takes memory. Review index usage periodically and drop what is never read.
- Check plans with `EXPLAIN (ANALYZE, BUFFERS)` on production-like data volumes. Plans on a small development database say little.
- Paginate by key (`WHERE (created_at, id) < ($1, $2) ORDER BY created_at DESC, id DESC LIMIT 50`), not by large offsets, which scan and discard.

## Connections and pooling

Database connections are expensive (each is a process or thread with memory), and more connections do not mean more throughput. Past roughly the number of cores times two to four, added connections make the database slower.

- Give each app instance a small pool (often 5 to 20). Total across all instances and workers must stay under the database's limit with room for migrations and humans.
- Put a pooler (PgBouncer or the managed equivalent) in front when there are many app processes, serverless functions, or frequent short connections.
- Set timeouts: connection acquire timeout in the app, `statement_timeout` and `idle_in_transaction_session_timeout` on the database. One runaway query or a forgotten open transaction should fail on its own.
- Pool exhaustion is the most common way a centralized system goes down under load. It usually traces to slow queries or to holding a connection across an external call.

## Schema migrations

- Migrations are versioned files in the repository, applied by the deploy pipeline once, never by hand in production and never by each instance at boot.
- **Expand, migrate, contract.** With zero-downtime deploys the old and new code run at the same time, so each schema change must be compatible with both:
  1. Expand: add the new column or table, nullable or with a default. Deploy.
  2. Migrate: write to both, backfill old rows in batches, switch reads. Deploy.
  3. Contract: remove the old column once nothing reads it. Deploy.
- Avoid long locks. Create indexes concurrently. Add constraints as not-valid then validate. Set a short `lock_timeout` so a migration that cannot get its lock fails fast instead of queueing every request behind it.
- Backfill in small batches with pauses, as a job, not as one giant `UPDATE`.
- Every migration has a tested way back, or an explicit note that it does not (dropping data).

## Multi-tenancy

| Model | Isolation | Operations | Choose when |
|---|---|---|---|
| Shared tables with `tenant_id` | Logical. Enforce with row-level security or a mandatory query scope. | Simplest: one schema, one migration | Default. Hundreds to many thousands of tenants. |
| Schema per tenant | Stronger separation, per-tenant backup and restore possible | Migrations run per schema; hundreds are manageable, thousands are painful | A few dozen to a few hundred tenants with customisation or restore needs |
| Database (or whole stack) per tenant | Strongest. Meets contractual and residency demands. | Highest cost. Needs automation for provisioning and upgrades. | Few, large, regulated tenants |

For the shared model:

- `tenant_id` on every tenant-owned table, first column in most indexes and in unique constraints.
- Enforce scoping below the application code: row-level security policies keyed to a session setting, so a forgotten `WHERE` clause returns nothing instead of another tenant's data.
- Watch the noisy neighbour. Per-tenant rate limits and job concurrency limits keep one tenant's import from starving everyone.
- Plan the exit: a large tenant can later be moved to its own database if rows are cleanly keyed by tenant.

## Large tables

Query speed on a well-indexed table degrades slowly. What hurts first is operations: backup and restore time, migrations, index builds, vacuum.

- **Partition by time** tables that grow without bound (events, logs, telemetry, audit). Dropping an old partition is instant, while deleting billions of rows is not.
- **Partitioning limits unique constraints.** On a partitioned table every primary key and unique constraint must include the partition column. A table that relies on `UNIQUE (conversation_id, client_message_id)` for deduplication cannot simply be partitioned by `created_at`. Decide before partitioning: partition by something already in the key, keep the deduplication key in a separate small unpartitioned table, or accept uniqueness only within a partition.
- **Archive** completed business records past their active life (orders older than two years) to cheaper storage or an archive table, keeping the hot set small.
- **Retention policy** is a design decision. State how long each kind of data lives and who agreed to it.
- Watch bloat and long-running transactions that prevent cleanup.
- If a single table is heading past several hundred gigabytes, raise it in the growth path with the metric and the plan.

## Replicas

A replica serves two purposes that should not be confused.

- **Standby for failover.** Its job is to be promotable. See `reliability-ops.md`.
- **Read replica for load.** Send reporting, exports, and heavy list queries to it.

Replication is asynchronous by default, so a replica lags by milliseconds to seconds, sometimes more. A user who saves and then reloads from the replica may not see their change. Handle it: read your own writes from the primary for a short window after a write, or route by endpoint (dashboards and reports to the replica, anything following a write to the primary). Never read from a replica to make a decision that then writes.

## Reporting and analytics

Heavy analytical queries and transactional traffic compete for the same memory and I/O.

1. First: summary tables or materialized views refreshed on a schedule, for dashboards.
2. Then: run reports on a read replica.
3. Then: copy data to an analytical store (a columnar database or a warehouse) when reports scan large history. This is the first workload worth moving out, and it leaves the transactional design untouched.

## SQLite

A legitimate choice, not a toy, when the constraints fit: one application host, one writer at a time, modest write rates, and a team that values having no database server to run.

- Enable write-ahead logging. Reads then do not block the writer and read throughput is excellent.
- Durability comes from continuously streaming the file's changes to object storage (Litestream-style tools) plus periodic snapshots. Test the restore.
- The limits: one host means no second app instance on another machine, writes are serialised, and schema changes on large tables rewrite the table.
- Good fits: single-tenant deployments, internal tools, edge and embedded deployments, per-tenant database files. Move to a client-server database when a second host or heavy concurrent writing is needed.

## Review questions

- [ ] Is every business invariant enforced by a constraint or a lock, not only by an application check?
- [ ] For each read-modify-write, which technique from the table protects it?
- [ ] Are the main queries listed with the index that serves each?
- [ ] Is total connection count across all processes under the database limit, with timeouts set?
- [ ] Can each planned schema change be deployed while the old code is still running?
- [ ] If multi-tenant, what stops a missing filter from leaking data?
- [ ] Which tables grow without bound, and what is their partitioning and retention plan?
- [ ] Does anything read from a replica and then write based on what it read?
- [ ] Is money exact, and is time stored unambiguously?
