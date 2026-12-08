# Growing Beyond One Database

When a centralized system is approaching its limits, how to tell, what to do in which order, and how to leave the door open without paying for it early.

**Contents:** Principle · Early-warning metrics · The ladder in detail · Seams worth keeping from day one · Things not worth doing early · Extracting a component · Hand-off to distributed design · Review questions

---

## Principle

Grow in response to a measured limit, one step at a time, choosing the cheapest step that removes that limit. Each step up the ladder adds operational surface permanently, so do not take a step whose limit has not been observed or reliably projected.

"Reliably projected" means: a growth trend in real data that reaches the limit inside the time it would take to do the work (usually three to six months), or a signed contract that brings the load. A pitch deck is not a projection.

## Early-warning metrics

Track these so the conversation starts from evidence. The thresholds are prompts to investigate, not triggers to re-architect.

| Metric | Investigate at | What it usually means |
|---|---|---|
| Primary database CPU at daily peak | Sustained above 50 to 60% | A few queries dominate. Tune first. |
| Database memory: cache hit ratio falling, disk reads rising | Hit ratio dropping below the high 90s | Working set no longer fits in memory |
| Connections in use | Above 70% of the limit | Pool sizing, slow queries, or connections held across external calls |
| Replication lag | Seconds and growing at peak | Write volume or long transactions |
| Largest table size and growth rate | Hundreds of GB, or doubling within a year | Needs partitioning or archiving |
| Backup and restore duration | Restore time approaching the RTO | Data size is now an availability risk |
| Migration duration and lock waits | Schema changes need planning days | Data size is slowing delivery |
| p95 and p99 latency at peak | Rising month over month at similar traffic | Data growth outpacing indexes or memory |
| Job queue: age of oldest job at peak | Growing during peaks, slow to drain | Worker capacity or database contention |
| Deploy queue: time from merge to production | Days, with teams waiting on each other | Organisational limit, not a technical one |

## The ladder in detail

| Rung | Action | Removes | Cost | Reversible |
|---|---|---|---|---|
| 1 | Fix slow queries: indexes, N+1, pagination, limits | Most CPU and latency problems | Hours to days | Yes |
| 2 | Cache: CDN and HTTP, in-process, summary tables | Read load | Days. Adds staleness to reason about. | Yes |
| 3 | Move slow work to background jobs | Request latency, pool exhaustion from external calls | Days | Yes |
| 4 | Bigger database machine | CPU, memory, I/O ceilings by 2 to 10x | A resize and a higher bill | Yes |
| 5 | Read replica for reports and heavy reads | Read load on the primary | Days. Replication lag to handle. | Yes |
| 6 | Partition and archive large tables | Operational pain of size, hot-set memory | Days to weeks | Mostly |
| 7 | Move a differently-shaped workload to its own store (analytics, search, telemetry, files) | Contention between workload types | Weeks. A second system and a sync path. | Yes, the store is derived |
| 8 | Extract one module with its own data into a service | A component with distinct scaling, availability, or team needs | Weeks to months. Loses transactions with the core. | Hard |
| 9 | Shard primary data or split the domain across services | The single-primary write and size ceiling | Months. Changes how every feature is built. | No |

Rules for climbing:

- Re-measure after every rung. Rungs 1 to 4 solve the large majority of real cases.
- Rungs 1 to 7 keep the system centralized: one source of truth, local transactions for business changes.
- Rung 8 makes it a hybrid. Rung 9 makes it distributed. Both are decisions to take with `distributed-systems-design`.
- Skipping rungs is how teams end up with a sharded database that still has the N+1 query.

## Seams worth keeping from day one

These cost almost nothing when done from the start and are expensive to retrofit. They are the whole of "designing for scale" that a small system needs.

| Seam | Why it matters later |
|---|---|
| **Stateless app processes** (no local files, no in-memory sessions or truth) | Add instances, deploy without downtime, move hosts freely |
| **Files in object storage** | Storage scales independently, and CDN delivery is a configuration change |
| **Module boundaries with table ownership** | A module can be extracted without untangling every query |
| **Background work behind an enqueue interface** | The queue implementation can change without touching callers |
| **Third parties behind adapters** | Swap or add providers, and isolate their failures |
| **IDs referenced across modules as plain IDs**, and public IDs that do not expose sequence | Data can move or merge without renumbering |
| **Idempotent handlers for jobs and webhooks** | Any later move to at-least-once messaging is already safe |
| **Tenant ID on every tenant-owned row** | A large tenant can be moved to its own database |
| **Configuration from the environment** | New environments and regions are deploys, not code changes |
| **Timestamps in UTC, money exact** | No data repair project later |

## Things not worth doing early

Each of these is a real technique with a real cost, justified only by a limit the system has not reached.

- Splitting into services before the module boundaries have been stable for a while.
- Introducing a message broker "for decoupling" when one application both produces and consumes.
- Sharding, or choosing a distributed database, for a dataset that fits on one node for years.
- Event sourcing as the default persistence model.
- A cache in front of queries that have not been measured as slow.
- Multi-region deployment without a stated requirement for it.
- An orchestrator, service mesh, or API gateway for a single deployable.
- A separate read model for every screen (CQRS) before any read path is measured as a problem.
- Abstracting the database away "in case we switch". The database's features are an asset. Use them.

## Extracting a component

When rung 7 or 8 is justified, extract along a boundary that already exists, incrementally, with the old path as a fallback.

1. **Pick the candidate by its different shape.** A different load profile (connection-heavy, CPU-heavy, bursty), a different availability need, or a different team. "It is big" is not a reason. "It needs 50 instances at night while the rest needs 2" is.
2. **Make the boundary real inside the monolith first.** All access goes through the module's public interface. No other module touches its tables. Run that way in production until it is boring.
3. **Separate the data.** Give the module its own schema, then its own database. Replace cross-module joins and foreign keys with ID references and calls. This is the hard step, and it is where transactions with the core are lost. Each former transaction needs a new answer: an outbox event, a saga, or accepting eventual consistency.
4. **Publish changes through an outbox**, so the rest of the system learns of them reliably.
5. **Move the code** behind the same interface, now implemented as a network client with timeouts, retries, and idempotency keys.
6. **Run both paths** (shadow traffic or a percentage rollout), compare results, then cut over. Keep the fallback until confidence is high.
7. **Add what a network boundary needs:** authentication between services, tracing across the call, versioned contracts, and monitoring of the new service and its queue.

Common first extractions, because they are derived or naturally separate: search indexing, analytics and reporting, media processing, notifications delivery, real-time connection handling, telemetry ingestion. Core transactional modules (orders, payments, inventory) are the last to be split, since they benefit most from shared transactions.

## Hand-off to distributed design

When handing over to `distributed-systems-design`, carry:

- The measurements that triggered it and the rungs already climbed.
- The module map and which module is being distributed.
- The transactions that currently span the boundary being cut.
- RPO, RTO, and the consistency each affected operation really needs.

Likely references there, by trigger:

| Trigger | Start with |
|---|---|
| Write volume or data size on the primary | Sharding and partitioning (chapters 1 and 5), `patterns-data-consistency.md` |
| Cross-service transactions after extraction | `patterns-data-consistency.md` (outbox, saga) |
| Availability across zones or regions | `patterns-reliability.md`, `patterns-coordination.md` |
| Many live connections | Chat system (chapter 12) |
| High-rate events or telemetry | `case-distributed-message-queue.md`, `case-iot-telemetry-ingestion.md`, `case-realtime-event-aggregation.md` |
| Feed fan-out at large scale | News feed (chapter 11) |
| Search outgrowing the database | `case-search-engine.md` |
| Marketplace at large scale | `case-ecommerce-marketplace.md` |

## Review questions

- [ ] Which limit will this system reach first, and which metric shows it coming?
- [ ] Is each proposed scaling step tied to a measurement or a reliable projection?
- [ ] Have the cheaper rungs been tried and measured before a more expensive one is proposed?
- [ ] Are the day-one seams in place?
- [ ] Is anything from the "not worth doing early" list present without a stated reason?
- [ ] For a proposed extraction, which transactions cross the new boundary, and what replaces each?
