# Triage Guide: Centralized, Distributed, or Hybrid

Read this when the numbers land near a threshold, when someone disputes the topology decision, or when reviewing an existing design for a mismatch between its shape and its load.

**Contents:** The question being answered · Signals and how to weigh them · Worked examples · Common hybrid shapes · Arguments you will hear · Review mode: spotting a mismatch · Writing "revisit when"

---

## The question being answered

Not "which is better" but: **does this problem contain something that one application with one primary database cannot do?** If nothing can be named, the design is centralized. If something can, the next question is how small a part of the system it touches.

What you give up by distributing, in concrete terms:

- A local transaction becomes a saga, an outbox, or a reconciliation job.
- A function call becomes a network call that can time out with an unknown result.
- A stack trace becomes a trace across services, if tracing exists.
- One deploy becomes a compatibility matrix.
- One on-call brain becomes several, or one that is stretched.

What you give up by staying centralized:

- A ceiling on writes and data size set by one machine.
- One failure domain. The database being down means everything is down.
- One release train. Fine for one or two teams, painful for ten.

## Signals and how to weigh them

| Signal | Points toward | Weight |
|---|---|---|
| Peak write rate above several thousand transactions per second on the core tables | Distributed data | Strong, if measured or derived from stated numbers |
| Hot dataset in the tens of terabytes | Distributed data, or tiering old data out first | Strong |
| Stated availability of 99.99% or zone-loss survival with seconds of recovery | Distributed (at least multi-zone with automatic failover, possibly multi-region) | Strong. Ask what downtime costs to confirm it is a requirement and not a wish. |
| Users on several continents with latency-sensitive writes | Distributed, regional | Strong |
| Data must stay in country or per tenant | Regional or per-tenant deployments. These can each be centralized. | Medium. "Many small centralized stacks" is often the answer. |
| 100,000+ concurrent real-time connections | Hybrid: a connection tier beside a centralized core | Strong for that component only |
| Device fleet or event stream producing thousands of events per second | Hybrid: an ingestion pipeline beside a centralized core | Strong for that component only |
| Heavy asynchronous processing: video, ML inference, large reports | Hybrid: worker pool and queue | Medium. Workers are stateless and do not make the data distributed. |
| Read traffic 100x write traffic | Centralized with caching, CDN, read replicas | This is not a reason to distribute |
| Team under about 10 engineers | Centralized | Strong. A small team cannot afford the operational surface. |
| Several teams blocked on each other's releases | Service boundaries, starting with module boundaries inside one deployable | Medium |
| Spiky load 100x normal for minutes | Traffic shaping first (queue, waiting room). Then possibly a hybrid for the hot path. | Medium |
| Early product, requirements still moving | Centralized | Strong. Boundaries drawn before the domain is understood are drawn in the wrong place. |
| "We expect to be big" with no numbers | Centralized with clean seams | Not a signal |

When signals conflict, the availability and data-size signals win over team preference, and a small-team signal wins over speculative growth.

## Worked examples

**1. Clinic chain booking system.** 40 clinics, 6,000 appointments a day, staff dashboard, SMS reminders. Peak perhaps 5 requests per second. → **Centralized.** One application, PostgreSQL, a job table for reminders. Double-booking is prevented by a database constraint, which is exactly what a single database is best at.

**2. B2B SaaS, 300 customer companies, 15,000 daily users.** About 2 million requests a day, 25 per second average, 100 at peak. Customers ask about uptime in contracts (99.9%). → **Centralized**, on a managed multi-zone database with two or three app instances. Tenant isolation by tenant ID with row-level security. Revisit if a single tenant asks for a dedicated region.

**3. Marketplace with 2 million daily users in one country.** 100 million requests a day, about 1,200 per second average, 5,000 at peak, of which perhaps 300 writes per second. Search over 20 million listings. → **Hybrid.** Transactional core is still centralized (300 writes per second is comfortable). Add a search cluster fed from the database, a CDN and object storage for images, and a cache. The core does not need sharding.

**4. Chat for a consumer app, 5 million daily users, 500,000 online at once.** → **Distributed** for the messaging path: connection gateways, message fan-out, a partitioned message store. Accounts, billing, and settings can stay in a centralized service.

**5. IoT platform, 3,000 devices reporting every 30 seconds.** 100 messages per second, 8.6 million rows a day. → **Centralized.** One MQTT broker, one PostgreSQL with a time-partitioned (or Timescale-style) table and a retention policy. At 300,000 devices the ingestion path becomes a hybrid component.

**6. Payment service for a regional wallet, 3 million transactions a day.** 35 per second average, about 400 at peak. Regulator requires recovery within minutes and no loss of acknowledged transactions. → **Centralized data model with high-availability deployment**: one primary with synchronous standby in a second zone and automatic failover. The load is small. The availability requirement shapes the deployment, not the data partitioning. This becomes distributed when regions must operate independently.

**7. Internal analytics dashboard over 2 TB of event data, 40 users.** → **Centralized**, but on the right engine: a columnar analytical database on one node rather than the transactional database. Wrong tool is a more common problem than too few nodes.

**8. Global collaborative document editor, users on four continents.** → **Distributed.** Geography plus real-time collaboration. Per-document session servers, regional presence, replicated storage.

**9. Ticket sales, normally 50 orders an hour, 80,000 people arriving in one minute at release.** → **Hybrid by time.** A centralized booking core protected by a waiting room that admits users at the rate the core can serve. The spike is handled at the edge, the inventory stays in one database where overselling is easy to prevent.

**10. Startup MVP, 3 engineers, "designing for 10 million users".** No current users. → **Centralized**, stated firmly but respectfully, with a short list of seams that keep the later move cheap (stateless app, files in object storage, jobs behind an interface, modules with clear boundaries). Name the trigger for revisiting.

## Common hybrid shapes

Each is a centralized core plus one component with its own forcing function. The core stays the source of truth. The component is a derived or specialised store that can be rebuilt or drained.

| Core + | When | Interface between them |
|---|---|---|
| CDN and object storage | Any public media or static assets | URLs. Almost free, nearly always worth having. |
| Search cluster | Search quality or volume beyond in-database search | Outbox or change data capture feeding an indexer. Search is rebuildable. |
| Real-time connection tier | Many concurrent sockets | The tier holds connections only. It calls the core for state and receives events to push. |
| Ingestion pipeline (broker → stream → time-series or analytical store) | High-rate telemetry or events | The core reads aggregates. Raw events never enter the transactional database. |
| Worker pool with a queue | Heavy or slow background work | Jobs carry IDs. Workers read and write through the core's API or database. |
| Analytical database or warehouse | Reporting that would hurt the transactional database | Periodic or streaming copy. Reports tolerate staleness. |
| Regional read replicas or edge cache | Distant readers, few distant writers | Reads local, writes to the single primary. |

A design with more than two or three of these, each with its own cluster to run, has stopped being a hybrid. Re-triage it as distributed and check the team can operate it.

## Arguments you will hear

| Argument | Response |
|---|---|
| "Microservices let us scale parts independently." | True, and rarely the bottleneck. Stateless app instances already scale independently of the database. Ask which part needs different scaling and whether it is measured. |
| "A monolith will become a big ball of mud." | That is a module-boundary problem, and network boundaries do not fix it. A distributed ball of mud is strictly worse. Enforce boundaries in the code. |
| "We don't want to rewrite later." | Extraction from a well-modularised monolith is incremental. Premature distribution means a rewrite too, when the boundaries turn out wrong. |
| "A single database is a single point of failure." | A standby with automatic failover addresses that without changing the data model. Ask what recovery time is actually required. |
| "Kubernetes is the standard." | It is a platform for running many services. For one or two deployables, a managed app platform or a couple of VMs does the job with far less to learn and maintain. |
| "We need Kafka for events." | Ask for the event rate and whether anything replays history. Under a few hundred events per second with one consumer, a database table is a queue with transactions included. |
| "One server cannot handle our users." | Do the arithmetic with them. It usually can, by one or two orders of magnitude. |
| "Our last company did it this way." | Their last company probably had 50 times the engineers. The architecture followed the organisation. |
| "It is only a few thousand users, a single box is fine" (when downtime has a contractual cost) | Small load does not remove an availability requirement. Size the redundancy to the cost of downtime, not to the traffic. |
| "We will add backups and failover later." | These are not scale features. A small system that loses its data is finished. They belong in the first version. |

The last two rows point the other way on purpose. Triage is about fit, not about always choosing less.

## Review mode: spotting a mismatch

**Over-built for its load** (recommend consolidating):

- More services than engineers.
- A message broker carrying a handful of messages per second.
- Several services reading and writing the same database tables.
- A cache in front of a database that is under 10 percent utilised.
- Sharding or a NoSQL store chosen for scale with no data-size estimate.
- A container orchestrator running one or two application images.
- No load numbers anywhere in the document.

**Under-built for its requirements** (recommend adding, specifically):

- An availability target in the document that the topology cannot meet (99.99% on one server).
- No backup or restore procedure, or backups never test-restored.
- All state on one machine's local disk, including uploads.
- Write volume or data growth that reaches the single-node envelope within the planning horizon, with no plan.
- Long-running work done inside web requests.
- Real-time or fan-out features on a design with no place to hold connections.

Report mismatches with the number that shows them: "the broker carries about 3 messages per second at peak; a jobs table in the existing database does this with one fewer system to operate."

## Writing "revisit when"

A decision without a trigger gets relitigated every quarter. Give one or two measurable conditions tied to the forcing functions:

- "Primary database CPU above 60% at peak for a week after query tuning."
- "Largest table passes 500 GB or restore time exceeds the recovery target."
- "A customer contract requires 99.99% or a second region."
- "Concurrent connections pass 50,000."
- "More than three teams deploy from this repository and release queueing exceeds a day."

Tie each trigger to something the team can see on a dashboard, so the decision is revisited because of evidence.
