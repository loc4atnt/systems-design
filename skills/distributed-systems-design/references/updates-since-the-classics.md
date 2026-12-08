# Updates Since the Classics

A correction layer for the `chapter-NN-*.md` files. Those chapters digest material written around 2020 for interview preparation. Their core mechanisms (consistent hashing, quorum, fan-out, tries, token buckets) are still right, but some defaults, names, numbers, and framing have aged. Read this file alongside any chapter and prefer the current view below when the two disagree. Status is as of 2026; items marked "check" may have moved since.

**Contents:** Per-chapter index · Terminology · Consistency and CAP · IDs · APIs and protocols · Capacity numbers · Technology choices · Framing · Topics the chapters miss · Related

---

## Per-chapter index

Which sections below apply to the chapter you are reading.

| Chapter | Apply |
|---|---|
| 01 Scale from zero to millions | Terminology (heaviest use of master/slave), auto-increment, shard later, NoSQL, infrastructure-by-reflex step lists, multi-data-centre |
| 02 Back-of-envelope estimation | Peak factor, hardware and latency numbers; add a cost estimate |
| 03 Framework | Framing: drop time boxes and the interviewer lens |
| 04 Rate limiter | `RateLimit` headers and `Retry-After`, Redis licence; rate vs concurrency limits in `patterns-reliability.md` |
| 05 Consistent hashing | Still current; rebalancing and routing metadata in `patterns-coordination.md` |
| 06 Key-value store | CAP and PACELC, conflict resolution beyond LWW and vector clocks |
| 07 Unique ID generator | UUIDv7 / ULID as default, auto-increment on a single primary, terminology |
| 08 URL shortener | ID defaults, auto-increment, cache by measured need |
| 09 Web crawler | Peak factor; backpressure and bounded queues in `patterns-reliability.md` |
| 10 Notification system | Idempotency and dedupe for retries, SSE, queue justification |
| 11 News feed | Read-your-writes for the author, queue and cache justification, terminology |
| 12 Chat | SSE and HTTP/2/3 next to WebSocket, ID defaults, service discovery, NoSQL |
| 13 Search autocomplete | Shard later; cache by measured need |
| 14 YouTube | Terminology, cost as a design dimension (CDN egress), NoSQL |
| 15 Google Drive | Terminology, peak factor, sync conflicts (see conflict resolution), long polling vs SSE |

## Terminology

| The chapters say | Current view | Where |
|---|---|---|
| "master/slave" replication, "multi-master" (over 100 occurrences, most in chapter 01) | Say primary/replica (or leader/follower) and multi-primary. Same mechanism; use current names in any design you write. `foundations.md`, `checklists.md`, and `techniques.md` use the old names too. | 01 (82), 15 (15), 07 (10), 14 (7), 11, 06 |
| "Interviewer", "candidate" | Treat the interviewer as the stakeholder or product owner whose requirements and constraints you are clarifying. | All, mostly 03 |

## Consistency and CAP

| The chapters say | Current view | Where |
|---|---|---|
| Pick CP or AP for the system ("banking = CP, social media = AP") | CAP only describes behaviour during a network partition, and its C means linearizability. Outside partitions the daily trade is latency vs consistency (PACELC). Real systems choose per operation: a debit is linearizable, a feed read is eventual with read-your-writes for the author. See `patterns-data-consistency.md`. | 06; also `techniques.md` |
| Last-writer-wins vs vector clocks as the two conflict options | Also: avoid conflicts with a single writer or home region per entity, CRDTs for mergeable types, and application merge rules. LWW is acceptable only where losing a concurrent write is harmless. | 06 |
| Eventual consistency as the scaling answer | Name the specific guarantee needed (read-your-writes, monotonic reads, causal) and how it is provided (routing, version tokens). | 04, 06, 11 |

## IDs

| The chapters say | Current view | Where |
|---|---|---|
| Snowflake as the default distributed ID scheme; UUID dismissed as "not sortable" | UUIDv7 (RFC 9562, 2024) is time-ordered and needs no coordination; with ULID it is now the usual default when 128 bits is acceptable. Use Snowflake-style IDs when a 64-bit numeric ID is a hard requirement, and accept the worker-ID assignment and clock-rollback handling. Random UUIDv4 is still a poor B-tree primary key. See `patterns-coordination.md`. | 07, 08, 12 |
| "Auto-increment does not work in a distributed system" | It works fine on a single primary, which is most systems, including most that have replicas. It breaks only with multiple writers or sharded writes. Sequences are not gapless and reveal row counts; use a separate public ID if that matters. | 01, 07, 08, 12 |

## APIs and protocols

| The chapters say | Current view | Where |
|---|---|---|
| `X-Ratelimit-Limit`, `X-Ratelimit-Remaining`, `X-Ratelimit-Retry-After` headers | Return 429 with the standard `Retry-After` header (defined in HTTP semantics, RFC 9110). For quota information, the IETF HTTPAPI working group's `RateLimit` and `RateLimit-Policy` header fields are the emerging standard; as of this writing they are still an Internet-Draft, so check the current draft before relying on exact syntax. Earlier drafts used separate `RateLimit-Limit` / `-Remaining` / `-Reset` fields, which many APIs still emit. Never invent `X-Ratelimit-Retry-After`. | 04 |
| Polling, long polling, or WebSocket for server push | Add Server-Sent Events: one-way server-to-client over plain HTTP, with built-in reconnect and resume (`Last-Event-ID`), and usually passes through proxies (some buffer responses; disable buffering for the stream). Good for notifications, feeds, progress, and streaming responses. Keep WebSocket for genuinely bidirectional, low-latency traffic (chat typing, collaborative editing, games). Over HTTP/2, many streams share one connection, which removes the browser's per-origin connection limit that hurt SSE on HTTP/1.1. HTTP/3 (over QUIC) reduces head-of-line blocking and handles mobile network changes better. | 12, 15; 10, 11, 14 in passing |
| ZooKeeper as the service discovery choice | Still valid, but most deployments now use what the platform provides (Kubernetes Services and EndpointSlices, Consul, cloud service discovery, a service mesh). Kafka no longer depends on ZooKeeper (KRaft mode). | 12 |

## Capacity numbers

| The chapters say | Current view | Where |
|---|---|---|
| Peak QPS = 2x average | Measure it, or reason from the traffic shape. Peak-to-average ratios of 3 to 10x are common for consumer traffic with a daily cycle, and event-driven spikes (flash sales, ticket drops, push notification blasts, sports events) can be 10x to 100x or more for minutes. Size for the peak you can justify, and shed load beyond it (see `patterns-reliability.md`). | 02, 09, 15; `techniques.md` |
| Latency and hardware numbers from around 2010 (10 ms disk seek, modest servers) | Spinning-disk seek times are irrelevant for most primary databases now. NVMe SSD random reads take tens of microseconds and a single drive delivers hundreds of thousands of IOPS or more. Single servers with 64 to 192+ cores per socket and terabytes of RAM are available, and in-datacentre network links of 25 to 100+ Gbps are routine in the cloud. Ratios between memory, SSD, and network still guide design; the absolute numbers moved. | 02; `foundations.md`, `checklists.md` |
| Shard when one server is not enough, and that point comes early | A single well-tuned PostgreSQL or MySQL primary on modern hardware, plus read replicas, handles far more than the chapters imply: tens of thousands of transactions per second and multiple terabytes for many workloads. Shard when measurements say so, not by default. | 01, 08, 11, 13, 14, 15 |

## Technology choices

| The chapters say | Current view | Where |
|---|---|---|
| Redis / Memcached as the cache | Redis moved from the BSD licence to source-available licences in 2024 (and later added AGPLv3 as an option for newer versions). Valkey is the Linux Foundation fork of the last BSD-licensed Redis and is offered by major clouds; managed Redis-compatible services exist on every major cloud. Memcached is unchanged. The design advice (cache-aside, TTLs, eviction, hot keys) is the same; pick based on licence policy and what your platform manages. | 01, 04, 08, 10, 11, 14, 15 and others |
| NoSQL for scale; SQL "harder to scale horizontally" | Choose the data model by access pattern and consistency need. Relational is the default for most systems. Distributed SQL (Spanner, CockroachDB, YugabyteDB, TiDB, Aurora DSQL) gives horizontal scale with ACID and SQL, at a latency and cost premium; managed key-value and document stores (DynamoDB and peers) remain strong for simple, very high-volume access patterns. | 01, 11, 12, 14, 15 |
| Add a cache, load balancer, CDN, message queue, or second data centre as standard steps | Each is justified by a measured or clearly expected need: read load the database cannot serve, static content far from users, work that must survive a slow consumer, an RPO/RTO a single region cannot meet. Each one adds cost, failure modes, and consistency questions. Start with the simplest design that meets the requirements and say what would trigger each addition. | 01 (step lists), 10, 11, 15; `checklists.md` |
| Multiple data centres with geoDNS as a scaling step | Multi-AZ in one region is the production baseline. Multi-region is a deliberate choice driven by RPO/RTO, latency for distant users, or data residency, and active-active needs a write-conflict strategy. | 01 |

## Framing

| The chapters say | Current view | Where |
|---|---|---|
| 45-minute time boxes, four timed steps | For real design work, ignore the time boxes. Keep the order (clarify requirements, sketch, go deep on the risky parts, review trade-offs) and spend time where the risk is. | 03; `foundations.md`, `checklists.md` |
| "What the interviewer expects" as the reason to include a component | The reason must come from a requirement, a measurement, or a stated risk. | All |

## Topics the chapters miss

The chapters barely cover the following. Use the new files, and apply the baselines below in every design.

- **Reliability patterns** (timeouts, retries with budgets, idempotency keys, circuit breakers, load shedding, health checks, cells, SLOs): `patterns-reliability.md`.
- **Data consistency across services** (outbox, CDC, saga, isolation levels, replication lag, schema migration, tenant isolation): `patterns-data-consistency.md`.
- **Coordination** (consensus, leases, fencing tokens, clocks, ID schemes, rebalancing): `patterns-coordination.md`.
- **Cost as a design dimension.** Estimate monthly cost for the main components alongside QPS and storage. Egress and CDN bandwidth, cross-zone and cross-region transfer, managed-service premiums, and idle standby capacity often dominate. A design that meets the SLO at a third of the cost is the better design.
- **Security baseline.** Authenticate every service-to-service call (mTLS with workload identities, or signed tokens), authorise at each service rather than only at the edge, keep secrets in a secrets manager with rotation (never in code or images), encrypt in transit and at rest, enforce tenant isolation in the data layer, and log security-relevant actions for audit.
- **Observability.** Instrument with OpenTelemetry (traces, metrics, logs) and propagate trace context across every hop, including through queues. Define SLOs on user-facing journeys and alert on error-budget burn rather than on CPU or individual errors. Every queue needs a lag metric and every cache a hit-rate metric.

## Related

- `patterns-reliability.md`, `patterns-data-consistency.md`, `patterns-coordination.md`: the cross-cutting patterns.
- `techniques.md`: mechanisms the chapters share; its CAP, ID, and replication entries carry the same stale points listed here.
- `case-payment-and-ledger.md`: an example written to the current view.
