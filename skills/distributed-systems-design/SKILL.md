---
name: distributed-systems-design
description: "Designs and reviews distributed systems: those whose load, availability, geography, or workload shape cannot be met by one application with one primary database. Covers partitioning, replication, consistency, caching, messaging, cross-service data consistency (outbox, saga, idempotency), reliability patterns, coordination, multi-region, and capacity estimation, with reference designs for rate limiter, key-value store, news feed, chat, notifications, video streaming, file sync, e-commerce marketplace, payments, flash sales, ride matching, IoT telemetry, message queues, stream aggregation, metrics, object storage, search, collaborative editing, job schedulers, webhooks, and LLM serving. Use for large-scale design or review (about a million daily users and up, thousands of writes per second, multi-region), questions about these components or patterns, microservice architectures, and system design interview practice. If scale is small or unknown, use the system-design skill first."
---

# Distributed System Design

This skill helps design and review systems that must be distributed, and helps with the individual components and patterns such systems are made of.

Distribution is a cost paid to meet a requirement. Every network boundary turns a function call into something that can time out with an unknown result, and every additional data store turns a transaction into a consistency problem. A good distributed design pays that cost only where a requirement forces it, and says which requirement. So this skill works from two rules:

1. **Establish the forcing function before designing.** If nothing forces distribution, the right design is a centralized one and belongs to a different skill.
2. **Justify every component.** Each cache, queue, shard, replica, and service in the design names the requirement it serves and the simpler alternative that was not enough.

Reply in the language the user is writing in.

## First: does this need to be distributed?

If the `system-design` skill sent you here with a topology decision, that question is answered. Use its scope facts and numbers and go to the workflow.

Otherwise check for a forcing function before anything else:

| Forcing function | Rough threshold |
|---|---|
| Write load or data size beyond one node | Sustained peak writes in the many thousands per second, or hot data in the tens of terabytes, after tuning, vertical scaling, and replicas |
| Availability beyond single-primary failover | Survive zone or region loss within seconds, or 99.99% and above |
| Geography | Users on several continents needing fast writes, or data residency |
| Inherently distributed workload | Hundreds of thousands of live connections, large fan-out, device fleets, heavy media or event pipelines |
| Isolation | Regulatory or tenant isolation, untrusted workloads, blast-radius limits |
| Organization | Many teams blocked on one release train (argues for service boundaries, not necessarily distributed data) |

- **None present** (for example a few thousand or tens of thousands of users, a small team, no stated availability target): say so with the arithmetic, and use `centralized-systems-design`. If it is not installed, design the simple version from the "smaller version" paragraph at the top of the relevant case file and stop there. Do not apply the large-scale material to a small system. Product type does not decide this: a feed "like Facebook" or a shop "like Shopee" with tens of thousands of users is a single application and database.
- **Present for one component only**: design that component here and leave the rest centralized (a hybrid).
- **Unknown**: use `system-design` to triage, or ask for daily users, write rate, data size, and availability target. If the user cannot say, state assumptions and proceed.
- **The user has already chosen** a distributed architecture, or is practising for an interview: respect that and proceed. Mention a mismatch once if their own numbers make it obvious.

## Modes

| The user wants | Do |
|---|---|
| A design for a system or component | Design workflow |
| A review of a design, diagram, or running system | Review mode |
| An explanation of a technique or a choice between two | Answer from the matching reference file. No workflow needed. |
| Interview practice | Design workflow, plus the timing and communication advice in `references/chapter-03-framework-for-system-design-interviews.md` |

## Design workflow

### 1. Scope: requirements and existing infrastructure

Collect what is missing in one batch. When the user does not know, assume, say so, and continue.

- **Functional:** the core operations, and which are writes.
- **Load:** daily active users, actions per user, read-to-write ratio, peak factor and its source, growth over 12 to 24 months.
- **Data:** size, growth, retention.
- **Per-operation guarantees:** which operations must be strongly consistent (money, inventory, uniqueness) and which can be stale, and for how long.
- **Availability and recovery:** target, RPO, RTO, and the cost of an hour down.
- **Latency:** targets at the 95th or 99th percentile for the main operations.
- **Geography and regulation.**
- **Existing infrastructure and team:** what already runs and how loaded it is, what the team operates today, budget, deadlines. Read this from the repository or environment when available.

### 2. Estimate

Compute average and peak requests per second, reads versus writes, storage per year, bandwidth, and connection counts. Show the arithmetic and label assumptions. Use the real peak factor (commonly 3 to 10 for daily cycles, far higher for events), not a fixed 2. Add a rough monthly cost for the dominant components, since cost often decides between otherwise equal designs.

→ `references/chapter-02-back-of-envelope-estimation.md`, `references/checklists.md` (estimation template)

The estimate tells you which dimension is actually large. Design effort goes there. A system with 50,000 reads per second and 20 writes per second has a caching problem, not a sharding problem.

### 3. High-level design

Start from the simplest architecture that could meet the requirements, then add one component at a time, each tied to a number from step 2 or a requirement from step 1.

1. Draw clients, edge, services, data stores, and asynchronous paths.
2. Walk the two or three main operations through the diagram, write path first.
3. Mark, for every data store, what it is the source of truth for and what is derived. Derived stores (caches, search indexes, read models) must be rebuildable.
4. Mark every place where one operation writes to two systems. Each needs a consistency mechanism from `references/patterns-data-consistency.md`.
5. Get agreement on the shape before going deep.

### 4. Deep dive

Pick the two or three parts where the risk is: the largest number from the estimate, the strictest guarantee, the hardest failure. For each:

- Read the matching reference design or pattern file (index below).
- State the alternatives and why this one, in terms of this system's numbers.
- Run the three cross-cutting passes:
  - **Consistency:** which guarantee each operation needs, how it is provided, and what the user sees during lag. → `patterns-data-consistency.md`
  - **Failure:** for each dependency, what happens when it is slow, down, or returns an unknown result. Timeouts, retries, idempotency, backpressure, degradation. → `patterns-reliability.md`
  - **Coordination:** anything that needs exactly one actor (a leader, a lock holder, a scheduler, an ID range), how that is guaranteed, and what stops an old actor that was paused or partitioned from acting after it has been replaced (fencing). → `patterns-coordination.md`

### 5. Operability

A design that cannot be run is unfinished. Cover briefly: how it is observed (SLOs on user journeys, traces across hops, lag on every queue), how it is deployed and rolled back (staged rollout, compatibility between versions), how it is secured (authenticated service-to-service calls, tenant isolation, secrets), who is on call, and what it costs. Where data residency applies, check the side channels too: logs, traces, metrics, analytics exports, and backups carry personal data across borders more often than the primary database does.

### 6. Wrap-up

- The top bottlenecks and what addresses each.
- The most likely failure scenario and how the system recovers.
- What changes at 10 times the load.
- What was deliberately left out, with the trigger that would bring it in.

### Output: the design document

```markdown
# <System>: Design

## Topology decision
Distributed | Hybrid. Forcing functions: <which, with numbers>. Assumptions. Revisit when.

## Requirements
Functional. Load, data, per-operation consistency, availability (RPO/RTO), latency, geography.
Existing infrastructure and team.

## Estimates
Arithmetic for request rates, storage, bandwidth, connections. Rough cost.

## Architecture
Diagram. Components and responsibilities. Read and write paths for the main operations.
Source of truth versus derived, for each store.

## Component justification
| Component | Requirement it serves | Simpler alternative considered | Why the alternative is not enough |
Reuse what already runs. Close with the count of new things the team must operate.

## Data design
Data model, partitioning key and why, replication, consistency per operation.

## Deep dives
The two or three risky parts: alternatives, decision, reasoning.

## Failure handling
Per dependency: slow, down, unknown result. Idempotency, retries, degradation.

## Operations
Observability and SLOs, deploy and rollback, security, cost.

## Rollout
How to get from what runs today to this design in stages (shadow traffic, canary, cutover),
each stage reversible.

## Risks, open questions, and what was left out
```

Scale the document to the question. A single component question gets a focused answer, not every section. Write for the person who asked, in plain language, without this skill's internal terms. Say each thing once. Keep every figure in one estimates table, computed with one peak factor, and quote it from there.

## Review mode

1. Extract the requirements and numbers from the material. List what is not stated. Missing load figures or availability targets are findings, because nothing can be checked for fit without them.
2. Check the topology against the forcing functions. A distributed design with no forcing function is the first finding, and usually the most valuable one.
3. Check each component against the justification rule. Flag components with no requirement (over-built) and requirements with no component (under-built).
4. Check correctness: dual writes without an outbox, retries without idempotency, "exactly-once" claims, strong-consistency claims that the replication settings do not support, locks without fencing, timeouts mapped to failure.
5. Check failure handling for each dependency, and for the coordination points.
6. For specific components, use the "Review checklist" in the case files or the "DESIGN REVIEW CRITERIA" and "COMPONENT AUDIT TABLE" sections in the chapter files.

Review what the material says, and keep what it says apart from what you infer. Where it is silent on something that matters, write "the document does not say whether X", not "X is missing". Silence is a finding to raise as a question. Asserting the worst case as fact gives the team a reason to dismiss the review.

Report with a short verdict first (is the shape right, and the two or three things that matter most), then findings ordered by risk: data loss and correctness, availability, security, cost and complexity. Each finding says what, why it matters at this system's scale with a number where possible, and the specific change. Say what the design gets right.

→ `references/checklists.md` for the universal review checklist.

## Reference index

Read the file that matches the problem. For any `chapter-NN` file, also read `references/updates-since-the-classics.md`: the chapters digest older interview-oriented material, and that file corrects their dated defaults (terminology, IDs, headers, peak factors, when to shard).

Every case file opens with a "smaller version" paragraph. If the user's numbers fit the smaller version, that paragraph is the design.

**Reference designs**

| Problem | File |
|---|---|
| Growing a web system step by step: load balancing, replication, cache, CDN, stateless tier, sharding | `chapter-01-scale-from-zero-to-millions.md` |
| Rate limiting and throttling | `chapter-04-design-rate-limiter.md` |
| Spreading keys across a changing set of nodes | `chapter-05-design-consistent-hashing.md` |
| Distributed key-value store: quorum, vector clocks, gossip, anti-entropy | `chapter-06-design-key-value-store.md` |
| Unique IDs across nodes | `chapter-07-design-unique-id-generator.md` |
| URL shortener | `chapter-08-design-url-shortener.md` |
| Web crawler | `chapter-09-design-web-crawler.md` |
| Notifications: push, SMS, email | `chapter-10-design-notification-system.md` |
| News feed / social timeline at large scale | `chapter-11-design-news-feed-system.md` |
| Chat, presence, real-time messaging | `chapter-12-design-chat-system.md` |
| Search autocomplete / typeahead | `chapter-13-design-search-autocomplete.md` |
| Video upload, transcoding, streaming | `chapter-14-design-youtube.md` |
| File storage and sync | `chapter-15-design-google-drive.md` |
| E-commerce marketplace: catalogue, checkout, orders, campaign days | `case-ecommerce-marketplace.md` |
| Payments, wallet, double-entry ledger, reconciliation | `case-payment-and-ledger.md` |
| Reservations, ticketing, limited stock, flash sales | `case-reservation-and-flash-sale.md` |
| Nearby search, ride hailing, delivery dispatch | `case-proximity-and-ride-matching.md` |
| Device fleets, MQTT, telemetry, commands, firmware rollout | `case-iot-telemetry-ingestion.md` |
| Message broker / distributed log: using one well | `case-distributed-message-queue.md` |
| Stream aggregation: click counts, usage metering, analytics | `case-realtime-event-aggregation.md` |
| Metrics, monitoring, alerting, SLOs | `case-metrics-monitoring-alerting.md` |
| Object storage | `case-object-storage.md` |
| Full-text, faceted, and vector search | `case-search-engine.md` |
| Real-time collaborative editing | `case-collaborative-editing.md` |
| Background jobs, distributed cron, durable workflows | `case-job-scheduler-and-workflow.md` |
| Outbound and inbound webhooks | `case-webhook-delivery.md` |
| Leaderboards and ranking | `case-leaderboard.md` |
| LLM gateway, streaming inference, RAG, agents | `case-llm-serving-and-rag.md` |

**Cross-cutting patterns**

| Topic | File |
|---|---|
| Timeouts, retries, idempotency keys, circuit breakers, backpressure, load shedding, health checks, cells, multi-zone and multi-region, SLOs | `patterns-reliability.md` |
| Dual writes, outbox, CDC, saga, TCC, 2PC, delivery semantics, event sourcing, CQRS, consistency models, CAP and PACELC, isolation levels, replication lag, conflict resolution, distributed SQL, schema migration, multi-tenancy | `patterns-data-consistency.md` |
| Consensus, leader election, leases, locks and fencing tokens, failure detection, clocks, ID schemes, service discovery, rebalancing | `patterns-coordination.md` |
| Mechanisms shared by the classic designs: partitioning, quorum, caching, WebSocket, bloom filters, tries, gossip, Merkle trees | `techniques.md` |

**Method**

| Topic | File |
|---|---|
| Estimation method and reference numbers | `chapter-02-back-of-envelope-estimation.md` |
| Interview-style pacing and communication | `chapter-03-framework-for-system-design-interviews.md` |
| Scoping questions, estimation template, component decision trees, universal review checklist | `checklists.md` |
| Condensed overview of scaling concepts | `foundations.md` |
| Corrections to the chapter files | `updates-since-the-classics.md` |

## Component selection

Reach for a component when its trigger is measured or clearly follows from the requirements. The middle column is what to try first.

| Component | Try first | Add when | Main cost | Reference |
|---|---|---|---|---|
| Load balancer and multiple app instances | One instance | Availability matters or one instance is saturated. Cheap, usually worth it early. | Requires a stateless app tier | Ch1 |
| Read replicas | Query tuning, bigger machine | Read load dominates the primary | Replication lag in every read path | Ch1, data-consistency |
| Cache | Fix queries, HTTP/CDN caching | Reads vastly outnumber writes on data that is expensive to compute | Invalidation, stampedes, stale reads | Ch1, techniques |
| CDN | None needed first | Static or cacheable content, users far from origin | Purge and TTL discipline, egress cost | Ch1 |
| Message queue or log | Jobs table in the database | Work must survive slow consumers, several consumers, replay, or high event rates | At-least-once delivery means idempotent consumers; ordering; a cluster to run | message-queue case |
| Sharding / partitioned store | Vertical scaling, archiving, partitioned tables on one node | Write rate or data size exceeds one primary | Cross-shard queries and transactions, rebalancing, hot keys | Ch1, Ch5, data-consistency |
| Distributed SQL | Single primary | Need horizontal writes with transactions and cannot shard by hand | Latency, cost, operational maturity | data-consistency |
| Separate service | Module inside the existing deployable | Different scaling profile, availability need, or owning team | Network failures, lost transactions, versioned contracts | data-consistency, reliability |
| Search engine | Database full-text search | Relevance, facets, language handling, or volume beyond the database | Indexing pipeline, reindexing, eventual consistency | search case |
| Rate limiter | Edge or proxy limits | Public or multi-tenant APIs, expensive operations | Shared counter store, tuning | Ch4 |
| Coordination service (etcd, ZooKeeper, Consul) | Database constraint or advisory lock | Leader election or locks across many nodes with no shared database | Quorum cluster to run; misuse causes outages | coordination |
| Multi-region | Multi-zone in one region | RPO/RTO a region cannot meet, distant users, residency | Conflict handling or failover complexity, cost | reliability |
| Workflow engine | Jobs with a state column | Long-running multi-step processes with compensation | New programming model, versioning of running workflows | job-scheduler case |

## Judgment calls

Mistakes in distributed design run in both directions. Check a design against both columns.

| Topic | Under-building looks like | Over-building looks like |
|---|---|---|
| Scale-out | One node at 90% with no plan and no headroom | Sharding or microservices with no estimate that exceeds one node |
| Caching | Hot, expensive, read-mostly data recomputed on every request | A cache in front of an idle database, or caching data that must be exact |
| Queues | Third-party calls and slow work inside user requests | A broker carrying a few messages a second, or a queue between two components that always deploy together |
| Consistency | "Eventually consistent" for money, stock, or uniqueness | Strong consistency or distributed transactions for likes, views, and feeds |
| Failure handling | No timeouts, retries without idempotency, timeouts treated as failures | Circuit breakers and fallbacks on every internal call before any dependency has shown trouble |
| Availability | A 99.99% promise on a single zone, or failover never tested | Multi-region active-active for a system whose owner accepts an hour of downtime |
| IDs | A single sequence as a bottleneck across many writers | A Snowflake service for a single-primary database where a sequence or UUIDv7 works |
| Observability | No lag metrics on queues, no tracing across services | A custom metrics platform before the product has users |
| Estimation | "We will scale horizontally" with no numbers | Precision to three digits on guessed inputs |

When the user wants to skip scoping or estimation, do not refuse. State the assumptions you are making in their place, keep them visible in the output, and proceed. When the user pushes for more infrastructure than the numbers support, show the arithmetic and the cost once, then build what they decide.
