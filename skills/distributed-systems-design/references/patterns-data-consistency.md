# Patterns: Data Consistency Across Stores and Services

How to keep data correct when a single change touches more than one database, service, cache, index, or message stream. The first and best option is to avoid the problem: if the data can live in one relational database, one ACID transaction gives atomicity, isolation, and durability for free, and almost every pattern below is unnecessary. These patterns exist because services own separate stores, or because a database alone cannot meet the load, latency, or residency requirement. Each one trades simplicity for decoupling, and most of them push complexity into the product (visible "pending" states) or into operations (relays, consumers, reconciliation). Adopt one only when you can name the boundary that forces it.

**Contents:** Pick by symptom · Crossing a boundary (dual write, outbox, CDC, inbox, delivery semantics) · Multi-step workflows (saga, TCC, 2PC) · Models built from events (event sourcing, CQRS) · Consistency guarantees (consistency models, CAP and PACELC, isolation levels, optimistic vs pessimistic, replication lag, conflict resolution) · Platform and lifecycle (distributed SQL, online schema migration, multi-tenant isolation) · Related

---

## Pick by symptom

| Symptom or requirement | Pattern | Section |
|---|---|---|
| "Write to DB, then publish an event" and events sometimes go missing | Transactional outbox | Outbox |
| Need a stream of changes from a database you cannot change much | Change data capture | CDC |
| Consumers process the same message twice | Inbox / dedupe table, idempotent consumer | Inbox |
| Someone claims "exactly-once" | Effectively-once = at-least-once + idempotence | Delivery semantics |
| One business action spans several services | Saga (orchestrated or choreographed) | Saga |
| Need to reserve a resource before committing across services | TCC | TCC |
| Proposal uses XA or 2PC between microservices | Avoid; use outbox plus saga, or one database | 2PC |
| Need a full audit history and the ability to replay | Event sourcing | Event sourcing |
| Read patterns differ sharply from write model, or need several views | CQRS with derived read models | CQRS |
| User does not see their own change after saving | Read-your-writes routing | Replication lag |
| Two concurrent updates and one silently disappears | Isolation level, optimistic concurrency | Isolation, OCC |
| Two invariants checked separately both pass, combined state is invalid | Write skew; serializable or explicit locks | Isolation |
| Concurrent writes in different regions | Conflict resolution (avoid LWW for valuable data) | Conflicts |
| Hand-rolled sharding plus sagas getting out of hand | Distributed SQL | Distributed SQL |
| Need to change a schema on a live system | Expand / migrate / contract | Schema migration |
| SaaS with tenants of very different size and compliance needs | Multi-tenant isolation model | Multi-tenant |

---

## Crossing a boundary

### The dual-write problem
**Problem.** Code that writes to two systems (DB then broker, DB then cache, DB then search index) without a shared transaction will leave them inconsistent: a crash, timeout, or deploy between the two writes loses one of them, and reordering under concurrency makes the second store hold an older value.
**How it works.** There is no safe ordering of two independent writes. Pick one store as the source of truth, commit there, and derive the other from it asynchronously and idempotently (outbox or CDC), with reconciliation as a backstop.
- DB then publish: crash after commit loses the event. Publish then DB: crash after publish announces a change that never happened.
- DB then cache update: two concurrent writers can leave the cache with the older value. Prefer deleting the cache key after commit (see cache invalidation in `techniques.md`) and short TTLs as a safety net.
- Periodic reconciliation (compare source and derived store, repair differences) catches what every mechanism misses, and is cheap insurance for anything that matters.
**Review check.** Is there any code path that writes to two systems and assumes both succeed?

### Transactional outbox
**Problem.** A service must update its database and publish an event, atomically.
**How it works.**
1. In the same local transaction as the business change, insert a row into an `outbox` table: `id, aggregate_id, type, payload, created_at`.
2. A relay reads unpublished rows and publishes them to the broker, then marks them sent (or a CDC connector tails the outbox table, which avoids polling).
3. Publishing is at-least-once: the relay may crash after publishing but before marking. Consumers must dedupe by event `id`.
4. For per-entity ordering, publish with `aggregate_id` as the partition key and have one relay (or one relay per partition) process rows in order.
```sql
BEGIN;
  UPDATE orders SET status = 'PAID' WHERE id = 42 AND status = 'PENDING';
  INSERT INTO outbox (id, aggregate_id, type, payload)
  VALUES (gen_random_uuid(), 42, 'OrderPaid', '{"order_id":42,"amount":1999}');
COMMIT;
-- relay: SELECT ... FROM outbox WHERE sent_at IS NULL ORDER BY created_at LIMIT 100;
--        publish each, then UPDATE outbox SET sent_at = now() WHERE id IN (...);
```
**Use when.** A service with its own database must notify others reliably. This is the default for "save and tell".
**Avoid when.** The consumer can read the same database in the same transaction, or a missed event is harmless.
**Pitfalls.** Multiple relay instances publishing the same rows out of order (use `SELECT ... FOR UPDATE SKIP LOCKED` with care for ordering, or a single leader). Outbox table never pruned. Payload that is a raw internal row, coupling consumers to the schema.
**Review check.** Is the outbox insert in the same transaction as the state change? Are consumers idempotent on event ID?

### Change data capture (CDC)
**Problem.** Downstream systems (search, cache, analytics, other services) need every change from a database, including changes made by code you do not control.
**How it works.** A connector reads the database's replication log (PostgreSQL logical decoding, MySQL binlog, and equivalents in managed services) and emits a change event per row, in commit order per table or key. Debezium is the common open-source option; most clouds have a managed equivalent.
**Use when.** Feeding read models, caches, search indexes, or a warehouse from a system of record. Combining with an outbox table gives curated domain events instead of raw row changes.
**Pitfalls.** Exposing raw table changes as a public contract, so every schema change breaks consumers. Replication slots that are never consumed and fill the primary's disk (PostgreSQL). Snapshot plus stream handover on first start that is not tested.
**Review check.** Are consumers coupled to internal table structure? What happens to the source database if the connector stops for a day?

### Inbox / idempotent consumer
**Problem.** Every real broker delivers at least once in some failure case. A consumer that is not idempotent will apply duplicates.
**How it works.** In the consumer's own transaction: insert `(consumer_name, message_id)` into a `processed_messages` table with a unique constraint, then apply the effect. A duplicate fails the insert and is skipped. Alternatives: make the effect itself idempotent (upsert by natural key, conditional update on version), or store the last processed offset per partition in the same transaction as the effect.
**Pitfalls.** Dedupe record written in a different store from the effect (Redis set plus SQL update), so a crash between them breaks it. Dedupe window shorter than the broker's redelivery window. Side effects outside the transaction (sending email) still need their own idempotency key.
**Review check.** Is the dedupe marker committed atomically with the effect?

### Delivery semantics and "exactly-once"
**Problem.** Exactly-once delivery over an unreliable network is not achievable in general; claims of it hide where the duplicates are handled.
**How it works.**
- At-most-once: ack before processing. Lost on crash. Acceptable for metrics samples, presence pings.
- At-least-once: ack after processing. Duplicates on crash or redelivery. The default for anything that matters.
- Effectively-once: at-least-once plus idempotent processing, so duplicates have no extra effect. This is what "exactly-once" means in practice.
Kafka's transactions give exactly-once for read-process-write within Kafka (consume, produce, commit offsets atomically). Effects outside Kafka, such as a database write or an HTTP call, still need idempotence.
**Review check.** Where in the pipeline are duplicates absorbed, and by what key?

---

## Multi-step workflows

### Saga
**Problem.** A business action (place order: reserve stock, charge card, book shipping) spans services that each own their data. No single transaction covers them.
**How it works.** Split it into local transactions, each with a compensating action that semantically undoes it (release stock, refund charge). If step N fails, run compensations for steps N-1 down to 1.
- Orchestrated: a coordinator (a state machine persisted in a database, or a workflow engine such as Temporal, AWS Step Functions, Camunda) tells each service what to do and records progress. Easier to see, change, and debug. Default for more than three steps.
- Choreographed: each service reacts to the previous service's event. No central component, but the flow exists only implicitly across services and is hard to change or trace. Fine for two or three steps.
```
PlaceOrder saga (orchestrated)          compensation
1. Inventory.reserve(order)             Inventory.release(order)
2. Payment.authorise(order)             Payment.void(order)
3. Shipping.book(order)   <- pivot      (none: after this, only forward recovery)
4. Payment.capture(order)               retried until success
saga_state: order_id, step, status, attempts, updated_at   (one row per saga, guarded transitions)
```
**The visible intermediate state.** Sagas give no isolation. Other readers see "stock reserved, payment pending". Model it explicitly in the product (PENDING status, holds, "processing" UI) and decide what other operations may do to an entity mid-saga (semantic locks).
**Pitfalls.** Compensation that is not possible (an email was sent; money left the platform). Order steps so irreversible ones (the pivot) come last. Compensations that are not idempotent or not retried until success. No timeout for a step that never answers. Treating a saga as atomic in reporting.
**Review check.** For each step, what is the compensation, and is it idempotent? What does a user see between steps?

### TCC (try / confirm / cancel)
**Problem.** A saga's intermediate state is too visible or too risky; you need a reservation that others respect before committing.
**How it works.** Each participant exposes Try (reserve: hold funds, block a seat, with an expiry), Confirm (turn the reservation into the real change), and Cancel (release). The coordinator calls Try on all; if all succeed, Confirm all, else Cancel all. Reservations expire on their own if the coordinator disappears.
**Use when.** Inventory holds, seat booking, wallet holds. **Avoid when.** Participants cannot model a reservation; then use a plain saga.
**Pitfalls.** Cancel arriving before Try (network reordering) must be recorded so the late Try is refused. Confirm and Cancel must be idempotent.
**Review check.** What happens if the coordinator dies after Try succeeds everywhere?

### Two-phase commit (2PC)
**Problem.** Atomic commit across several resource managers.
**How it works.** The coordinator asks every participant to prepare (durably promise it can commit, holding locks), then tells all to commit or abort. If the coordinator fails after prepare, participants hold locks and cannot decide on their own: the protocol blocks.
**Use when.** Inside a database that implements it over replicated, consensus-backed participants (distributed SQL engines do this internally and handle coordinator failure). Occasionally between two databases you operate, via XA, when the volume is low.
**Avoid when.** Across microservices, third-party APIs, or brokers. It couples availability (every participant must be up), holds locks across network round trips, and few services or HTTP APIs support it.
**Review check.** If 2PC is proposed, what happens to held locks when the coordinator crashes?

---

## Models built from events

### Event sourcing
**Problem.** Current-state tables lose history: why a balance is what it is, or what a record looked like last Tuesday.
**How it works.** Store an append-only sequence of domain events per entity (`AccountOpened`, `FundsDeposited`). Current state is a fold over the events, cached as snapshots. Writes append with an expected version for optimistic concurrency. Read models are projections built from the event stream.
**Use when.** Audit and temporal queries are a core requirement (ledgers, compliance, workflow history), or the domain is naturally a sequence of events.
**Avoid when.** CRUD domains. It adds event schema versioning forever, projection rebuild tooling, harder ad-hoc queries, and GDPR deletion problems (use crypto-shredding: encrypt personal data per subject and delete the key). An append-only audit table next to normal tables gives most of the audit benefit at a fraction of the cost.
**Review check.** Is history a product requirement, or would an audit log suffice?

### CQRS and derived read models
**Problem.** One model cannot serve both transactional writes and very different reads (search, dashboards, feeds) efficiently.
**How it works.** Writes go to a normalised write model. Changes flow (outbox, CDC, or event stream) into one or more read models shaped for queries: a search index, a denormalised table, a cache, a materialised view. Read models are eventually consistent with the write model.
**Rebuildability.** Every read model must be reproducible from the source of truth: replay events or re-snapshot the table into a new index, then switch. This turns corruption and schema changes into a rebuild, not an incident.
**Use when.** Read and write shapes differ greatly, or read load needs independent scaling. **Avoid when.** A few indexes or a materialised view in the same database would do.
**Pitfalls.** Users reading their own write from a lagging read model (route those reads to the write model or wait on a version). No lag metric. Read models that cannot be rebuilt because the source no longer holds the data.
**Review check.** Can each read model be dropped and rebuilt, and how long does it take?

---

## Consistency guarantees

### Consistency models in plain terms
Pick per operation, not per system. Stronger models cost latency and availability.

| Model | Guarantee | Bug it prevents |
|---|---|---|
| Linearizable | Every read sees the latest completed write, as if one copy existed, in real-time order | Two users both claim the last seat or the same username; a lock held by two nodes |
| Sequential | All clients see operations in the same order, consistent with each client's own order, but possibly behind real time | Two observers disagreeing on which of two events came first |
| Causal | If A could have influenced B, everyone sees A before B; unrelated writes may appear in any order | A reply visible before the message it answers; a permission removed after content shared, seen in the wrong order |
| Read-your-writes | A client always sees its own earlier writes | "I saved my profile and it reverted" |
| Monotonic reads | A client never sees older data after newer data | A comment appears, then disappears on refresh |
| Eventual | Replicas converge if writes stop; no ordering promise meanwhile | Nothing by itself; acceptable for counters, feeds, analytics |

### CAP stated correctly, and PACELC
CAP says: during a network partition, a replicated system must either refuse some requests (stay consistent) or serve them with possibly stale or conflicting data (stay available). It says nothing about behaviour when there is no partition, and "consistency" in CAP means linearizability specifically. Most systems are not purely CP or AP; they choose per operation and per failure. PACELC adds the everyday trade: if Partitioned, choose Availability or Consistency; Else, choose Latency or Consistency. Synchronous replication to a quorum costs a round trip on every write even when the network is healthy; that latency, not partitions, is the trade most designs actually make daily. Dynamo-style stores lean PA/EL; Spanner-style databases lean PC/EC. State the choice per operation: "balance debits are linearizable; feed reads are eventual with read-your-writes for the author".

### Transaction isolation levels and anomalies
| Anomaly | What happens |
|---|---|
| Lost update | Two transactions read a value, both write a modified value; one write is lost |
| Write skew | Two transactions read overlapping data, each checks an invariant, each writes a different row; both commit and the invariant breaks (two doctors both go off call) |
| Phantom | A query's result set changes because another transaction inserted matching rows |

What the defaults actually give:
- **PostgreSQL** default is READ COMMITTED: each statement sees a fresh snapshot; lost updates are possible with read-then-write in application code. REPEATABLE READ is snapshot isolation: concurrent updates to the same row abort with a serialization error (so lost update is detected), and phantoms are not visible in reads, but write skew is possible. SERIALIZABLE (SSI) prevents write skew by aborting one transaction; clients must retry on serialization failure.
- **MySQL InnoDB** default is REPEATABLE READ: plain SELECTs read a consistent snapshot, but UPDATE and locking reads act on the latest committed row, so a read-then-update in application code can still lose an update without an error. Locking reads (`SELECT ... FOR UPDATE`) take next-key locks that block phantoms in the locked range. Write skew is possible unless the reads are locking reads or the level is SERIALIZABLE.
Fixes in order of simplicity: atomic update (`SET qty = qty - 1 WHERE qty > 0`), a unique or check constraint, `SELECT ... FOR UPDATE` on the rows the invariant depends on, SERIALIZABLE with retry.
**Review check.** Which invariant could break under concurrent transactions, and what enforces it?

### Optimistic vs pessimistic concurrency control
**Optimistic.** Read with a version (`version` column, ETag, row timestamp); write with `UPDATE ... WHERE id = ? AND version = ?`; zero rows means conflict, so re-read and retry or report. Over HTTP use `If-Match` and 412. Choose when conflicts are rare and transactions span user think time or services.
**Pessimistic.** Lock first (`SELECT ... FOR UPDATE`), then change. Choose when conflicts are frequent on hot rows and retries would waste work. Keep lock scope short, lock in a consistent order to avoid deadlocks, and never hold a database lock across a network call.
**Review check.** For each contended update, which mechanism prevents the lost update?

### Replication lag handling
**Problem.** Reads from async replicas or read models return stale data; the bugs are read-your-writes and monotonic-read violations.
**How it works.**
- Route a user's reads to the primary for a short window after they write (a few seconds, or until the replica catches up).
- Sticky reads: pin a session to one replica so reads never go backwards.
- Version tokens: the write returns a position (log sequence number, commit timestamp, event version). Later reads carry it; a replica serves the read only once it has applied that position, otherwise wait or fall back to the primary.
- Show the author their write optimistically in the client while it propagates.
**Pitfalls.** Lag that is usually milliseconds and occasionally minutes (long transaction, replica restore). Alert on lag, and design for the bad case.
**Review check.** After a user saves, which read path serves the next page, and can it be behind?

### Conflict resolution
**Problem.** With multiple writers to the same data (multi-leader, active-active regions, offline clients), concurrent writes conflict.
**Options.**
- Avoid it: give each entity a home region or single writer. Usually the best answer.
- Last-writer-wins by timestamp: simple, and silently discards concurrent writes; clock skew can make an older write win. Acceptable for caches and presence, not for user data or money.
- Version vectors: detect concurrency and keep siblings for the application or user to merge (see vector clocks in `techniques.md`).
- CRDTs: data types whose merges are commutative, associative, and idempotent (counters, sets, registers, sequences for collaborative text such as Automerge or Yjs). Converge without coordination, but only for operations that fit, and with metadata overhead.
- Application merge: domain rules (union of cart items, max of two counters, flag for human review).
**Review check.** For each multi-writer entity, what happens to the losing write?

---

## Platform and lifecycle

### Distributed SQL / NewSQL
**Problem.** Sharding a relational database by hand, plus sagas between shards, is expensive to build and run.
**How it works.** Databases such as Google Spanner, CockroachDB, YugabyteDB, TiDB, and Amazon Aurora DSQL partition data automatically into ranges, replicate each range with consensus, and run cross-range ACID transactions, often with SQL compatibility close to PostgreSQL or MySQL.
**Use when.** Data or write volume genuinely exceeds a large single primary, or multi-region strong consistency is required, and the team would otherwise hand-roll sharding.
**Costs.** Higher per-transaction latency (consensus round trips; cross-region writes pay inter-region RTT). Contention and transaction retries under hot keys; sequential primary keys create hotspots. Compatibility gaps with the SQL dialect and extensions. Cost and licensing (check current terms, they have changed). Operational learning curve if self-hosted. A single well-sized PostgreSQL or MySQL primary is still simpler and faster for most systems.
**Review check.** Has a single-node or primary-plus-replicas setup been ruled out with numbers?

### Online schema migration: expand, migrate, contract
**Problem.** Old and new application versions run side by side during a deploy, and large tables cannot be locked for a rewrite.
**How it works.**
1. Expand: add new columns or tables as nullable or with defaults; deploy code that writes both old and new.
2. Migrate: backfill existing rows in small batches with throttling, idempotent and resumable, watching replication lag.
3. Switch reads to the new shape; verify.
4. Contract: stop writing the old shape, then drop it in a later release.
Use the database's online tools (`CREATE INDEX CONCURRENTLY` in PostgreSQL; online DDL, gh-ost or pt-online-schema-change for MySQL).
**Pitfalls.** Renaming a column in one step. Backfill in one transaction. Adding a NOT NULL constraint or index that takes a long lock. No rollback point between steps.
**Review check.** Can the previous application version run against every intermediate schema?

### Multi-tenant data isolation
| Model | Isolation | Cost and operations | Choose when |
|---|---|---|---|
| Shared schema, `tenant_id` column, row-level security | Logical; a missed filter leaks data unless RLS enforces it | Cheapest, one migration, noisy-neighbour risk | Many small tenants, self-serve SaaS |
| Schema per tenant | Stronger namespace separation | Migrations run N times; catalog bloat at thousands of tenants | Hundreds of mid-sized tenants needing some separation |
| Database (or cluster) per tenant | Strong; per-tenant backup, restore, residency, encryption keys | Highest cost and fleet management | Few large or regulated tenants |

Hybrids are common: shared for the long tail, dedicated for enterprise. With PostgreSQL RLS, set the tenant per transaction (`SET LOCAL app.tenant_id`), use `FORCE ROW LEVEL SECURITY`, and make sure the application role is not the table owner or a role with `BYPASSRLS`. Include `tenant_id` in every index and cache key.
**Review check.** What stops a query without a tenant filter from returning another tenant's rows?

---

## Related

- `patterns-reliability.md`: idempotency keys, retries, timeouts, multi-region RPO/RTO.
- `patterns-coordination.md`: consensus, leases, fencing tokens, clocks and ordering.
- `techniques.md`: quorum, vector clocks, replication basics, cache invalidation.
- `case-payment-and-ledger.md`: outbox, saga, and isolation applied to money.
- `updates-since-the-classics.md`: CAP and NoSQL corrections to the chapter files.
