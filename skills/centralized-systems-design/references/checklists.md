# Checklists for Centralized Design and Review

Use these to make sure nothing essential is missed and nothing unnecessary has crept in. They summarise the other reference files. Follow the pointer when an item needs depth.

**Contents:** Requirements and infrastructure assessment · Component justification · Design review checklist · Red flags: under-built · Red flags: over-built · Writing review findings

---

## Requirements and infrastructure assessment

Do this before proposing anything. When working inside a repository or with access to the environment, read the answers from it (compose files, deployment config, package manifests, infrastructure code, CI pipeline, environment variable lists) before asking the user.

**Service requirements**

- [ ] Core user actions, and which of them write data
- [ ] Daily active users now and in 12 to 24 months, with the source of the estimate
- [ ] Peak shape: steady, daily cycle, or events and campaigns
- [ ] Data volume and growth. Which tables grow without bound.
- [ ] RPO: how much recent data loss is tolerable
- [ ] RTO: how much downtime is tolerable, and whether maintenance windows are allowed
- [ ] Latency expectations for the main actions
- [ ] Regulatory constraints: personal data, payments, health, residency
- [ ] Integrations with third parties and what happens to the product when each is down

**Existing infrastructure and team**

- [ ] What is already running: hosting, database engine and version, cache, queue, CDN, storage, CI/CD, monitoring
- [ ] Current utilisation of each (CPU, memory, connections, disk). Unused headroom is capacity already paid for.
- [ ] What the team knows well and operates today. Who is on call, if anyone.
- [ ] Budget for infrastructure and for managed services
- [ ] Deployment constraints: cloud, on-premises, customer-hosted, a specific provider
- [ ] Deadlines that limit how much can change

The design should reuse what exists and is adequate. Introduce a new component only when a requirement cannot be met with what is already there.

## Component justification

Every piece of infrastructure in the design must name the requirement it serves and the simpler alternative that was not enough. Include this table in the design document. A row that cannot be filled in is a component to remove.

| Component | Requirement it serves | Simpler alternative considered | Why the alternative is not enough |
|---|---|---|---|
| Example: managed multi-zone database | RTO 5 minutes, RPO near zero for orders | Single instance with nightly backup | Restore takes hours and loses up to a day |
| Example: CDN | 80% of traffic is images and public pages | Serve from the app | Wastes app capacity, slow for distant users |
| Example: shared cache | (none measured) | In-process cache, summary table | Sufficient. Remove the shared cache. |

## Design review checklist

**Fit**
- [ ] Load numbers are stated, with arithmetic, and compared with one node's capacity
- [ ] The topology decision and its revisit trigger are written down
- [ ] Every component passes the justification table

**Application** (`architecture.md`)
- [ ] Modules by business capability, each owning its tables
- [ ] App processes are stateless: no local files, no in-memory sessions
- [ ] Authorization checks the specific record and tenant on every entry point
- [ ] Third parties are behind adapters, with timeouts
- [ ] No external call is made while a database transaction is open

**Data** (`data.md`)
- [ ] Business invariants enforced by constraints or locks
- [ ] Every read-modify-write has a named protection
- [ ] Main queries listed with their indexes. Lists are paginated by key.
- [ ] Connection pool sizes add up to less than the database limit. Timeouts are set.
- [ ] Migrations are versioned and backward compatible with running code
- [ ] Tenancy enforced below application code, if multi-tenant
- [ ] Unbounded tables have partitioning and retention
- [ ] Money exact, time unambiguous

**Background work** (`background-work.md`)
- [ ] Slow and third-party work runs in jobs
- [ ] Jobs are enqueued transactionally or via an outbox
- [ ] Handlers are idempotent. Retries have backoff, a cap, and a visible dead list.
- [ ] Scheduled tasks fire once regardless of instance count

**Performance** (`performance.md`)
- [ ] Hot data fits in database memory
- [ ] Caches are justified and have stated invalidation
- [ ] Limits on request size, page size, and rate. Overload is rejected fast.

**Reliability and operations** (`reliability-ops.md`)
- [ ] RPO and RTO stated, and a backup tier that meets them
- [ ] Point-in-time recovery available. Restore tested and timed.
- [ ] Files, secrets, and infrastructure definitions are in the recovery plan
- [ ] Zero-downtime deploy and a quick rollback
- [ ] External uptime check, error tracking, disk-space alert, backup-failure alert
- [ ] Database not reachable from the public internet. Secrets not in the repository.
- [ ] A runbook exists

**Growth** (`graduation.md`)
- [ ] The first limit is named, with its early-warning metric
- [ ] Day-one seams are present
- [ ] Nothing from the "not worth doing early" list is included without a stated reason

## Red flags: under-built

| Flag | Risk | Fix |
|---|---|---|
| No backup, or a backup never restored | Permanent data loss | Point-in-time recovery plus a restore drill |
| Backups only on the same server or account | One incident destroys both | Off-site copy |
| Uploads on the app server's disk | Lost on redeploy or server failure, blocks a second instance | Object storage |
| Check-then-write on stock, slots, or balances | Overselling, double booking, lost updates under concurrency | Conditional update, lock, or constraint |
| Email, payment, or API calls inside the request and inside a transaction | Slow requests, pool exhaustion, lost or duplicated side effects | Jobs with transactional enqueue and idempotency keys |
| No timeouts on outbound calls or queries | One slow dependency takes everything down | Timeouts everywhere |
| Migrations applied by hand, or incompatible with running code | Downtime or failed deploys | Versioned, expand-migrate-contract |
| Availability promise the topology cannot keep | Contract breach | Raise the redundancy tier, or change the promise |
| "Logged in" treated as "authorised" | Users read or change each other's data | Per-record and per-tenant checks |
| No monitoring beyond "users will tell us" | Long, silent outages | The minimum monitoring kit |
| Database exposed to the internet or default credentials | Breach | Private network, strong credentials, least privilege |
| Unbounded table with no retention | Operations degrade until an emergency | Partition and retain |

## Red flags: over-built

| Flag | Cost | Simpler |
|---|---|---|
| Microservices for a team that fits in one room | Network failure modes, lost transactions, deploy matrix | Modular monolith |
| Services sharing the same tables | Coupled like a monolith, fragile like a distributed system | One deployable, or truly separate data |
| Message broker carrying a few messages per second | A cluster to run, no transactional enqueue | Jobs table |
| Cache cluster in front of an idle database | Stale-data bugs, another system to run | Fix queries, HTTP caching, in-process cache |
| Search cluster for a few thousand records | Sync pipeline and reindexing | Database full-text search |
| Kubernetes, service mesh, or API gateway for one application | A platform to operate | Managed app platform or a pair of VMs |
| NoSQL or sharding "for scale" with no data-size estimate | Lost joins, constraints, and transactions | Relational database on one node |
| Event sourcing or CQRS as the default | Every feature costs more to build | Plain tables, a history table where needed |
| Multi-region without a requirement | Cross-region consistency problems | One region, multi-zone, off-site backups |
| A separate database per feature | Cross-database consistency by hand | One database, schemas or table ownership per module |
| Queue plus workers plus cache plus search in the first version of an MVP | Weeks of setup before the first user | Add each when its trigger is measured |

## Writing review findings

For each finding give four things:

1. **What**: the specific issue, pointing at the part of the design.
2. **Why it matters here**: the consequence at this system's scale, with a number where possible ("at 5 orders per second, two buyers reaching the last unit within the same 50 ms is a daily event").
3. **Change**: the concrete alternative.
4. **Priority**: risk to data and availability first, then security, then cost and complexity, then polish.

Open with a one-paragraph verdict: is the topology right for the load, and what are the two or three things that matter most. Say what the design gets right, so those parts are kept. A review that lists thirty equal-weight items is not usable. Group minor items at the end.
