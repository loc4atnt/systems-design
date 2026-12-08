---
name: centralized-systems-design
description: "Designs and reviews centralized systems: one deployable application with one primary database (monolith or modular monolith, one server or a few stateless instances plus a standby). Covers module boundaries, relational data design and transactions, background jobs, single-node performance, backups, deploys, monitoring and security for small teams, and when to grow beyond one database. Use for small and mid-sized systems, roughly up to a hundred thousand daily users: internal tools, SaaS products and MVPs, CMS-backed sites (Strapi and similar), forums and social feeds, online shops and small marketplaces, booking systems, device dashboards, document workflows. Also use when the user asks whether they really need microservices, Kafka, Kubernetes, Redis, or sharding, wants to simplify an over-engineered architecture, or asks how far one server or one PostgreSQL can go. If it is unclear whether the system should be centralized or distributed, use the system-design skill first."
---

# Centralized System Design

A centralized system has **one place where state changes**: one deployable application and one primary database that is the source of truth. It may still run several identical stateless app instances behind a load balancer, keep a standby or read replica, and use managed building blocks such as object storage, a CDN, and an email provider. What makes it centralized is that every business state change is a local ACID transaction in one database.

That single property is why this shape is the right default for most systems:

- **Correctness is cheap.** "Charge the order and decrement stock" is one transaction. No sagas, no reconciliation between services, no partial failure in the middle.
- **It fits in the team's heads.** One codebase, one deploy, one place to look when something breaks.
- **It goes further than people expect.** One modern database server handles thousands of write transactions and tens of thousands of reads per second. Most products never reach that.

Its costs are real and should be stated in every design: a write ceiling set by one machine, a single failure domain around the database, and one release train. The work of this skill is to design within those limits deliberately, make the system reliable anyway, and know the measurable point at which the limits have been reached.

If the topology has not been decided yet, the `system-design` skill does that triage. If it sent you here, its scope facts, numbers, and decision block are already available. Do not ask for them again.

Reply in the language the user is writing in.

## Two modes

- **Design**: the user is building or reshaping a system. Follow the workflow below and produce the design document.
- **Review**: the user has a design, a diagram, or a running system. Go to "Review mode".

For a single narrow question (how to structure a jobs table, which backup tier to pick), answer it from the matching reference file without running the whole workflow.

## Design workflow

Work through these in order. Each step names the reference file that holds the detail. Read a reference when you reach its step and the design needs that depth. For a small internal tool, steps 3 to 7 may be a paragraph each.

### 1. Scope

Confirm what is known and fill gaps with stated assumptions. Ask in one batch, and only for what would change the design.

- Core user actions, and which ones write.
- Users and load now and in 12 to 24 months, and the peak shape.
- Data: volume, growth, and how much loss is tolerable (RPO).
- Downtime tolerance (RTO), and whether maintenance windows are acceptable.
- Anything regulated: personal data, payments, health, data residency.
- Existing infrastructure: what already runs (hosting, database, cache, queue, storage, CI/CD, monitoring) and how loaded it is.
- Team size, on-call reality, what the team knows well, budget, deadlines.

When working inside a repository or environment, read the infrastructure from it (compose and deployment files, infrastructure code, package manifests, CI configuration) before asking. Reuse what exists and is adequate. Every new component must earn its place, which is what the justification table in the output is for. `references/checklists.md` has the full assessment list.

### 2. Confirm it fits

Do the arithmetic (1 million actions a day is about 12 per second; multiply by the peak factor; separate writes from reads). Compare with one node: roughly 1,000 to 10,000 simple write transactions per second, 10,000 to 100,000 indexed reads per second, routine operation up to about 1 TB. Target peak load at no more than 50 to 60 percent of what one node can do.

If the numbers fit with room to spare, say so with the figures and move on. If one dimension does not fit, see "When this is no longer enough" before continuing. `references/performance.md` has the capacity table and the method.

### 3. Shape the application

Design a **modular monolith**: one deployable, divided into modules by business capability (orders, billing, catalogue), each with a small public interface and private internals. Module boundaries are where the system could be split later, and they are what keeps a monolith from turning into a tangle. Decide here: the module list, which module owns which tables, how modules call each other, how the outside world gets in (API, admin UI, webhooks), where files live, and whether anything is real-time.

→ `references/architecture.md`

### 4. Design the data

The database is the centre of this design, so spend the most care here. Model the entities and constraints first. Let the database enforce what must always be true (uniqueness, foreign keys, non-negative balances, no overlapping bookings). Identify every read-modify-write and decide how it is protected. Plan indexes from the actual queries. Any SQL or schema written into the design must be valid for the chosen database, so check constraints against features such as partitioning before writing them down. Decide the multi-tenancy model if there are tenants. Plan how schema changes will be deployed without downtime.

→ `references/data.md`

### 5. Move slow and unreliable work out of requests

Anything that calls a third party, takes more than a few hundred milliseconds, or must be retried belongs in a background job: email, payment capture follow-up, report generation, imports, webhooks. In a centralized system the queue can live in the same database, which lets a job be enqueued in the same transaction as the change that caused it. Design jobs to be safe to run twice. Decide how scheduled work fires exactly once when there are several app instances.

→ `references/background-work.md`

### 6. Plan performance

State the expected load per endpoint class and where the time will go (nearly always database queries). Name the two or three heaviest queries and how they are indexed. Choose caching only where a measured or clearly predictable need exists, starting from the cheapest layer (HTTP and CDN caching, then in-process, then summary tables, and a shared cache last). Set timeouts and limits so one bad request cannot take the system down.

→ `references/performance.md`

### 7. Make it reliable and operable

A single-database system is only as trustworthy as its restore procedure. Choose the backup and redundancy tier from the RPO and RTO in step 1, and include a restore test. Design the deploy (zero-downtime with two instances or blue/green on one host, migrations that are backward compatible). Specify the minimum monitoring: an external uptime check, error tracking, database and disk metrics, and an alert when a backup fails. Apply the security baseline.

→ `references/reliability-ops.md`

### 8. Name the growth path

State which limit this design will hit first, the metric that shows it approaching, and the next rung on the ladder below. Keep the cheap seams (stateless app processes, files in object storage, jobs behind an interface, module-owned tables) so that the later step is an extraction and not a rewrite. Do not build the later step now.

→ `references/graduation.md`

### Output: the design document

Use this structure. Keep it proportional to the system. Two pages is right for an internal tool. Say each thing once: a decision explained in the data design is not repeated in the risks and again in the growth path. Give full table definitions only where a constraint or index is the point. Drop any section that has nothing specific to this system to say, write for the person who asked (plain language, no skill-internal terms such as "forcing function"), and state each number once and reuse it.

```markdown
# <System name>: Design

## Topology decision
Centralized. Because: <numbers>. Assumptions: <...>. Revisit when: <measurable trigger>.

## Scope
What it does, who uses it, load now and expected, RPO/RTO, constraints.

## Sizing
The arithmetic, and the comparison with one node.

## Architecture
Diagram (text is fine). Modules and what each owns. Entry points. External services.
The main API endpoints or operations, when the reader will build from this document.

## Component justification
| Component | Requirement it serves | Simpler alternative considered | Why the alternative is not enough |
One row per piece of infrastructure, including what is reused from the existing setup.
Leave out anything that cannot fill its row. List under "Deliberately not included" the
things a reader might expect (cache, broker, search cluster, orchestrator) with the trigger
that would justify adding each. Close with the count of things the team runs themselves
versus hosted services.

## Data design
Main entities and relationships. Constraints that enforce business rules.
Concurrency hot spots and how each is protected. Index plan for the main queries.
Tenancy model if any. Migration approach.

## Background work
Job types, triggers, idempotency, retry policy, scheduled tasks.

## Performance plan
Expected load by endpoint class, heaviest queries, caching (if any, with the reason), limits and timeouts.

## Reliability and operations
Backup tier and restore test. Redundancy. Deploy and rollback. Monitoring and alerts. Security baseline.
Failure scenarios: a short table of what happens, and who notices, when the database, the app host,
each third party (payment gateway, SMS, storage), and a deploy fail.

## Getting there from today
When a system already exists: the ordered steps from the current setup to this design,
smallest and most valuable first, each one shippable on its own.

## Risks and open questions
What could go wrong, what is assumed, what needs a decision from someone.

## Growth path
First limit expected, its early-warning metric, the next step when it arrives.
```

## Sensible defaults

When the user has no stack yet, start from these and explain any deviation. When they have a stack, design within it. A working stack the team knows beats a better one they do not.

| Concern | Default | Notes |
|---|---|---|
| Application | One codebase in the team's strongest framework | Modular structure matters more than language |
| Database | PostgreSQL (managed if budget allows) | Also serves as queue, full-text search, JSON store, pub/sub, and scheduler at this scale |
| Very small or single-tenant | SQLite with streaming backup is legitimate | One writer, one host, superb read speed |
| Files | Object storage, never the app server's disk | Keeps app instances stateless and backups separate |
| Background jobs | A queue library backed by the same database | Enqueue inside the transaction that needs the job |
| Cache | None at first. HTTP/CDN caching for public content. | Add a shared cache when measurements say so |
| Search | Database full-text search | A search engine when relevance or volume demands it |
| Real-time | Server-sent events or WebSockets from the app, database notify for fan-in | Fine to tens of thousands of connections |
| Hosting | A managed app platform, or one or two VMs with containers behind a reverse proxy | An orchestrator is rarely justified for one deployable |
| Edge | CDN and TLS termination in front | Also absorbs static load and basic abuse |

## The ladder: what to try before distributing

When a centralized system strains, climb one rung at a time and re-measure. Each rung is cheaper and more reversible than the next. Most systems stop somewhere in the first five.

1. Find the slow queries and fix them: indexes, N+1 queries, pagination, missing limits.
2. Cache what is read far more than it changes: HTTP and CDN first, then in-process, then summary tables.
3. Move heavy or slow work to background jobs.
4. Give the database a bigger machine. This is usually the best value per engineering hour.
5. Add a read replica for reporting and heavy reads. Accept and handle replication lag.
6. Partition and archive large tables so the hot set stays small.
7. Move one workload with a different shape to its own store: analytics to a columnar database, search to a search engine, files to object storage, telemetry to a time-series store.
8. Extract one module with its own data into a separate service, along a boundary that already exists in the code.
9. Only then: shard the primary data or split the domain across services. This is the hand-off to `distributed-systems-design`.

## Review mode

Read the design or system description and check it in both directions. Under-building and over-building are equally findings.

**Missing essentials** (a small system that lacks these is fragile, whatever its scale):

- Backups that exist, are stored off the server, and have been test-restored. A recovery time someone has measured.
- Uploaded files and secrets included in the recovery plan.
- Business invariants enforced by constraints or locks, not only by application checks that race.
- Slow and third-party work out of the request path, with idempotent, retried jobs.
- Schema migrations that are versioned, reviewed, and backward compatible with the running code.
- External uptime monitoring, error tracking, disk-space and backup-failure alerts.
- Timeouts on every outbound call and a statement timeout on the database.
- A deploy that can be rolled back.

**Accidental distribution** (complexity the load does not justify):

- Several services sharing one database's tables. This has the costs of both shapes and the benefits of neither.
- A message broker, cache cluster, or search cluster carrying trivial volume.
- An orchestrator, service mesh, or API gateway in front of one application.
- A cache or NoSQL store holding data that has no other source of truth.
- Dual writes: "save to the database, then publish an event" with nothing making the pair atomic.
- More deployables than engineers.

Review what the material says, and keep what it says apart from what you infer. When it is silent on something that matters (restore tests, peak load, recovery targets, whether a service is managed or self-run), write "the document does not say whether a restore has been tested", not "nobody has tested a restore". Silence is a finding to raise as a question. Asserting the worst case as fact gives the team a reason to dismiss the review.

For each finding give: what it is, why it matters at this system's scale (with a number where possible), and the specific change. Order by risk to data and availability first, then cost and complexity. Say what is good about the design too, so the user knows what to keep.

→ `references/checklists.md` for the full review checklist and red-flag list.

## When this is no longer enough

Hand off when a forcing function appears and the ladder above has been climbed as far as it applies:

- Peak writes or data size are within about 2x of what one primary can do, after tuning and vertical scaling.
- A stated requirement to survive zone or region loss within seconds, or 99.99% and above.
- Users on several continents who need fast writes, or residency rules that need regional data.
- A component with a different shape: hundreds of thousands of live connections, a high-rate event stream, a large media pipeline.

For a single such component, keep the core centralized and design only that component with `distributed-systems-design` (a hybrid). For the core itself, hand the whole design over. If neither is clear, go back to `system-design` for triage. If `distributed-systems-design` is not installed, say so and continue with general knowledge, keeping the centralized core intact wherever the forcing function does not reach.

## Reference files

| File | Read when |
|---|---|
| `references/architecture.md` | Structuring the application: modules, boundaries, entry points, auth, files, real-time, multi-instance pitfalls |
| `references/data.md` | Schema, constraints, transactions and locking, indexes, connection pooling, migrations, multi-tenancy, large tables, SQLite |
| `references/background-work.md` | Job queues in the database, idempotency, retries, scheduled tasks, outbox for external calls |
| `references/performance.md` | Single-node capacity, finding bottlenecks, caching ladder, limits and timeouts, load testing |
| `references/reliability-ops.md` | Backup and redundancy tiers by RPO/RTO, restore drills, deploys, hosting choice, monitoring, security baseline |
| `references/graduation.md` | Growth triggers, the ladder in detail, cheap seams to keep, how to extract a component |
| `references/reference-designs.md` | Worked designs to adapt: internal tool, multi-tenant SaaS, CMS-backed site, online shop, booking system, device dashboard, document workflow |
| `references/checklists.md` | Reviewing a design; scope questions; red flags in both directions |
