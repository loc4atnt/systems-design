# System Design Foundations

Universal knowledge that applies across ALL system design problems. Master this before tackling any specific design.

---

## 1. The 4-Step System Design Framework

Every system design interview follows this structure. Never skip a step.

### Time Allocation (45-minute interview)

| Step | Activity | Time | Purpose |
|------|----------|------|---------|
| 1 | Understand the problem and establish design scope | 3-10 min | Clarify requirements, write down assumptions, confirm scope |
| 2 | Propose high-level design and get buy-in | 10-15 min | Draw box diagrams, walk through use cases, get interviewer agreement |
| 3 | Design deep dive | 10-25 min | Prioritize with interviewer, dive into 2-3 critical areas |
| 4 | Wrap up | 3-5 min | Bottlenecks, failures, operations, next scale curve, refinements |

### Step 1: Understand the Problem (3-10 min)

Ask these questions before drawing anything:
- "What specific features are we going to build?"
- "How many users does the product have?" (DAU/MAU)
- "How fast does the company anticipate to scale up? Anticipated scales in 3 months, 6 months, 1 year?"
- "What is the company's technology stack? Existing services we can leverage?"
- Content types, sorting/ordering, limits, edge cases specific to the problem

Write down all assumptions. Get interviewer confirmation on each one.

### Step 2: High-Level Design (10-15 min)

1. Sketch an initial blueprint before presenting it
2. Draw box diagrams: clients, APIs, web servers, data stores, cache, CDN, message queue
3. Ask the interviewer for feedback -- treat them as a teammate
4. Do back-of-the-envelope calculations if appropriate (confirm with interviewer first)
5. Walk through concrete use cases against the design
6. Include API endpoints and DB schema for smaller-scoped problems; stay abstract for broad ones (e.g., "Design Google search")

### Step 3: Deep Dive (10-25 min)

1. Identify components to deep-dive based on interviewer feedback
2. Start with the most critical component
3. Manage time -- do not get lost in algorithmic minutiae
4. For each area, discuss tradeoffs and alternatives (present at least two approaches where applicable)

### Step 4: Wrap Up (3-5 min)

- Identify bottlenecks and propose improvements (never say "the design is perfect")
- Recap the overall design
- Discuss error cases (server failure, network loss)
- Mention operational concerns: monitoring, error logs, rollout strategy
- Discuss next scale curve (e.g., 1M to 10M users)
- Propose refinements you would make with more time

### Dos

| Do | Why |
|----|-----|
| Always ask for clarification | Surfaces hidden requirements; shows collaboration |
| Let the interviewer know what you are thinking | Silence gives no signal |
| Suggest multiple approaches if possible | Shows breadth and tradeoff evaluation |
| Design the most critical components first | Demonstrates prioritization |
| Bounce ideas off the interviewer | Good interviewers want to collaborate |
| Never give up | Persistence under pressure is evaluated |

### Don'ts

| Don't | Why |
|-------|-----|
| Jump into a solution without clarifying requirements | Huge red flag -- may design the wrong system |
| Go into too much detail on a single component early | High-level first, then drill down |
| Think in silence | Communication is being evaluated |
| Say "my design is perfect" | There is always something to improve |
| Over-engineer | "Over-engineering is a real disease." Show practical, balanced design |
| Hesitate to ask for hints when stuck | Wasting time hurts more than asking for help |

---

## 2. Core Scaling Concepts: Single Server to Millions of Users

### Progressive Architecture Evolution

Each step addresses a specific bottleneck. Add components only when the problem demands them.

| Stage | What You Add | Problem It Solves | Key Verification |
|-------|-------------|-------------------|------------------|
| 1 | Single server (web + DB on one machine) | Starting point | DNS resolves; request flow returns HTML/JSON |
| 2 | Separate web tier and data tier | Independent scaling of compute vs. storage | Web server and DB scale independently |
| 3 | SQL vs. NoSQL database choice | Match data model to requirements | Choice fits data structure, latency, and scale needs |
| 4 | Load balancer + multiple web servers | Eliminate web server SPOF; distribute traffic | Users hit LB public IP; web servers on private IPs; failover works |
| 5 | Database replication (master-slave) | Read scalability and data redundancy | Writes to master; reads to slaves; failover on node failure |
| 6 | Cache layer (Redis/Memcached) | Reduce DB load for read-heavy workloads | Read-through strategy; expiration policy set; miss falls through to DB |
| 7 | CDN for static assets | Fast delivery of JS/CSS/images globally | Static files from edge servers; TTL configured; fallback to origin |
| 8 | Stateless web tier + shared session store | Enable autoscaling; any server handles any request | No sticky sessions; session data in Redis/Memcached/NoSQL |
| 9 | Multiple data centers with geoDNS | Geographic coverage; survive DC outage | Users routed to nearest DC; failover redirects; data synced across DCs |
| 10 | Message queues | Decouple components; async processing | Producers and consumers scale independently |
| 11 | Logging, monitoring, metrics, automation | Visibility into system health | Errors aggregated; metrics collected; CI/CD operational |
| 12 | Database sharding | Scale data beyond single-server capacity | Shard key distributes evenly; no hot partitions; resharding plan exists |

### Vertical vs. Horizontal Scaling

| | Vertical (Scale Up) | Horizontal (Scale Out) |
|---|---|---|
| How | Add more CPU/RAM to existing server | Add more servers to the pool |
| Best for | Early stage, low traffic, simplicity | Large scale, high availability, growth |
| Ceiling | Hard hardware limit | No hard ceiling |
| Redundancy | None (SPOF) | Built-in failover |
| Cost | Expensive at high end | Cost-effective at scale |
| Complexity | Low | Higher (stateless design, load balancing) |

### Scaling Triggers

Use this table to know WHEN to add each component:

| Bottleneck Signal | Add This | Result |
|-------------------|----------|--------|
| Any single failure kills the system | Separate web + data tiers | Reduced blast radius |
| Web server overloaded or is SPOF | Load balancer + more web servers | Distributed traffic; automatic failover |
| Read latency increasing; DB CPU maxed | Master-slave replication | Reads distributed across slaves |
| Repeated identical queries hitting DB | Cache layer | Most reads from memory; DB load drops dramatically |
| Slow static content for distant users | CDN | Content from nearest edge server |
| Cannot add/remove web servers freely | Stateless web tier + shared session store | Autoscaling enabled |
| Regional outage = total outage | Multiple data centers + geoDNS | Geographic redundancy |
| One slow component blocks everything | Message queue | Decoupled; independent scaling |
| DB disk full; queries slow | Database sharding | Data distributed horizontally |
| No visibility into system health | Logging, monitoring, metrics | Early problem detection |

---

## 3. Back-of-the-Envelope Estimation

### Rules of Engagement

1. **State assumptions first** -- write them down before calculating
2. **Round aggressively** -- "99,987 / 9.1" becomes "100,000 / 10" = 10,000
3. **Label every number with units** -- "5" is ambiguous; "5 MB" is not
4. **Focus on process, not precision** -- interviewers evaluate structured thinking

### Power of 2: Data Volume Units

| Power | Approximate Value | Name | Short |
|-------|-------------------|------|-------|
| 10 | 1 Thousand | 1 Kilobyte | 1 KB |
| 20 | 1 Million | 1 Megabyte | 1 MB |
| 30 | 1 Billion | 1 Gigabyte | 1 GB |
| 40 | 1 Trillion | 1 Terabyte | 1 TB |
| 50 | 1 Quadrillion | 1 Petabyte | 1 PB |

### Latency Numbers Every Programmer Should Know

| Operation | Time (2020) | Order of Magnitude |
|-----------|-------------|-------------------|
| L1 cache reference | 1 ns | nanoseconds |
| L2 cache reference | 4 ns | nanoseconds |
| Main memory reference | 100 ns | nanoseconds |
| SSD random read | 16 us | microseconds |
| Read 1 MB from memory | 3 us | microseconds |
| Read 1 MB from SSD | 49 us | microseconds |
| Round trip within same datacenter | 500 us | microseconds |
| Disk seek | 2 ms | milliseconds |
| Read 1 MB from disk | 825 us | microseconds |
| Packet roundtrip CA to Netherlands | 150 ms | milliseconds |

**Key takeaways:**
- Memory is fast, disk is slow (100ns vs. 2ms)
- Avoid disk seeks if possible
- Compress data before sending over the network (compression is fast: ~2 us for 1KB)
- Cross-datacenter calls are expensive (150ms round trip)

### QPS Estimation Formula

| Metric | Formula | Notes |
|--------|---------|-------|
| DAU | MAU x DAU/MAU ratio | DAU/MAU typically 20%-60% |
| QPS | DAU x actions_per_user / 86,400 | 86,400 seconds in a day (~100K for rounding) |
| Peak QPS | QPS x 2 (up to 10x) | Systems must handle bursts, not just averages |
| Daily storage | DAU x actions x object_size | Label units at every step |
| N-year storage | daily_storage x 365 x years | Use appropriate unit (TB, PB) |
| Bandwidth | QPS x average_object_size | Result in MB/s or Gbps |
| Cache | 20% of daily read traffic | 80/20 rule heuristic |

**Handy constants:**

| Constant | Value | Rounded |
|----------|-------|---------|
| Seconds per day | 86,400 | ~100,000 |
| Seconds per month | ~2,500,000 | ~2.5M |
| Days per year | 365 | 365 |

### Worked Example: Twitter QPS and Storage

**Assumptions:** 300M MAU, 50% daily, 2 tweets/user/day, 10% contain media (1MB each), 5-year retention.

| Metric | Calculation | Result |
|--------|------------|--------|
| DAU | 300M x 50% | 150M |
| Tweet QPS | 150M x 2 / 86,400 | ~3,500 |
| Peak QPS | 3,500 x 2 | ~7,000 |
| Daily media storage | 150M x 2 x 10% x 1 MB | 30 TB/day |
| 5-year media storage | 30 TB x 365 x 5 | ~55 PB |

### Availability Numbers

| Availability | Nines | Downtime/Day | Downtime/Year |
|-------------|-------|--------------|---------------|
| 99% | Two | 14.40 min | 3.65 days |
| 99.9% | Three | 1.44 min | 8.77 hours |
| 99.99% | Four | 8.64 sec | 52.60 min |
| 99.999% | Five | 864 ms | 5.26 min |

Cloud providers (AWS, Google, Microsoft) typically set SLAs at 99.9% or above. Each additional nine requires exponentially more engineering effort.

---

## 4. Universal Component Reference

When to use each building block, what problem it solves, and what breaks if it is missing.

### Load Balancer

| Aspect | Detail |
|--------|--------|
| **Use when** | Multiple web servers; need failover and even load distribution |
| **Skip when** | Single server with minimal traffic |
| **How it works** | Users connect to LB's public IP; LB routes to web servers on private IPs; health checks detect failed servers |
| **If missing** | Single server is SPOF; no horizontal scaling; one failure = total outage |
| **Watch out for** | LB itself must be made redundant; configure health checks |

### Cache (Redis / Memcached)

| Aspect | Detail |
|--------|--------|
| **Use when** | Data read frequently, modified infrequently; need to reduce DB load |
| **Skip when** | Data changes frequently and consistency is critical; data must be persisted (cache is volatile) |
| **Strategy** | Read-through: check cache -> if miss, query DB -> store in cache -> return |
| **If missing** | Database overwhelmed by repeated reads; slow response times |
| **Watch out for** | Expiration policy (too short = excessive DB reloads; too long = stale data); single cache server is SPOF; need multiple across data centers |

### CDN (Content Delivery Network)

| Aspect | Detail |
|--------|--------|
| **Use when** | Serving static assets (images, CSS, JS, video) to geographically distributed users |
| **Skip when** | Small, localized user base; infrequently accessed assets |
| **How it works** | Static assets served via CDN URLs from edge servers near users; TTL via HTTP headers; versioning for invalidation (e.g., image.png?v=2) |
| **If missing** | Slow static content delivery; web servers wasted serving files |
| **Watch out for** | Cost (charged per transfer); TTL tuning; fallback to origin on CDN outage |

### Database Replication (Master-Slave)

| Aspect | Detail |
|--------|--------|
| **Use when** | Read-heavy workloads (most applications); need data redundancy and failover |
| **Skip when** | Very early stage with minimal traffic; write-heavy workloads where master is bottleneck |
| **How it works** | Writes to master only; reads distributed across slaves; slaves replicate from master |
| **If missing** | Master overloaded with reads; no failover; data loss risk |
| **Watch out for** | Replication lag (stale reads); master failover complexity (promoted slave may have missing data); recovery scripts needed |

### Database Sharding

| Aspect | Detail |
|--------|--------|
| **Use when** | Database too large for a single server; need to distribute data horizontally |
| **Skip when** | Data volume fits on one server; frequent cross-record joins are critical |
| **How it works** | Choose a shard key that distributes data evenly; hash function routes queries to correct shard |
| **If missing** | DB becomes bottleneck when data exceeds single-server capacity |
| **Watch out for** | Resharding complexity (use consistent hashing); celebrity/hotspot key problem; cross-shard joins require denormalization |

### Message Queue

| Aspect | Detail |
|--------|--------|
| **Use when** | Need to decouple components; have long-running or async tasks; want resilience to temporary consumer downtime |
| **Skip when** | All operations require synchronous immediate responses; system is simple enough for direct calls |
| **How it works** | Producers publish messages; consumers process them; queue buffers the gap; scale workers by queue depth |
| **If missing** | Tight coupling; slow components block everything; cannot scale parts independently |
| **Watch out for** | Message ordering and delivery guarantees; dead-letter queues for failures; added latency for async paths |

### Stateless Web Tier

| Aspect | Detail |
|--------|--------|
| **Use when** | Need horizontal web scaling; need autoscaling |
| **Skip when** | Single-server setup where state locality is acceptable |
| **How it works** | Move all session data to a shared store (Redis, Memcached, NoSQL); any server handles any request |
| **If missing** | Sticky sessions required; cannot add/remove servers freely; server failure loses user sessions |
| **Watch out for** | Requires shared session storage infrastructure; slight latency to fetch state |

### Multi-Data Center

| Aspect | Detail |
|--------|--------|
| **Use when** | International user base; need to survive full DC outage; low-latency globally |
| **Skip when** | Users concentrated in one region; cost constraints |
| **How it works** | geoDNS routes users to nearest DC; failover redirects to healthy DC; data replicated async across DCs |
| **If missing** | Single region failure = total outage; high latency for distant users |
| **Watch out for** | Data synchronization across DCs; deployment must cover all locations; automated failover required |

### SQL vs. NoSQL Decision

| Choose SQL (Relational) When | Choose NoSQL When |
|------------------------------|-------------------|
| Data is structured/relational | Data is unstructured (documents, key-value, graphs) |
| Need joins and complex queries | Only need serialize/deserialize |
| Need ACID transactions | Super-low latency required |
| 40+ years of proven reliability matters | Massive data volume with horizontal scaling needs |

**Default to SQL** unless you have a specific, justified reason for NoSQL.

---

## Quick-Reference: Failure Modes

| What Fails | Immediate Impact | Recovery |
|------------|-----------------|----------|
| Web server (with LB) | LB routes to remaining servers; no user impact if capacity is sufficient | Add new server to pool |
| Master DB | All writes fail | Promote slave to master; run data recovery scripts |
| Slave DB | Reads redirected to other slaves or master | Provision new slave; replicate from master |
| Cache server | Requests fall through to DB; potential thundering herd | Bring up new cache; warm it; overprovision memory |
| CDN outage | Static content unavailable from edge | Clients fall back to origin server |
| Data center outage | All services in that DC down | geoDNS redirects to healthy DC |
| Message queue | Async tasks stall; producers cannot publish | Restart queue; producers buffer or retry |
| Shard offline | Data on that shard inaccessible | Restore from replica; reroute via consistent hashing |
