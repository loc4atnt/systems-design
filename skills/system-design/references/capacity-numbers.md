# Capacity Numbers for Triage

Order-of-magnitude figures for deciding whether a workload fits one machine. They are for triage, not for capacity planning. Real capacity depends on query shape, row size, and hardware, so when a number lands within about 3x of a limit, recommend a load test rather than trusting the table.

**Contents:** Conversion anchors · Peak factors · What one node can do · Availability by topology · Worked sizing example · Reading the result

---

## Conversion anchors

| Per day | Average per second |
|---|---|
| 100 thousand | about 1 |
| 1 million | about 12 |
| 10 million | about 116 |
| 100 million | about 1,160 |
| 1 billion | about 11,600 |

- Seconds in a day: 86,400. In a month: about 2.6 million. In a year: about 31.5 million.
- 1 KB × 1 million = 1 GB. 1 KB × 1 billion = 1 TB.
- Requests per user per day for a typical business application: 20 to 200. For a content site: 5 to 30 page views. Ask rather than guess when it matters.
- Monthly active users are not daily active users. For business tools, daily is often 20 to 50 percent of monthly. For consumer apps, often 10 to 30 percent.

## Peak factors

| Traffic shape | Peak ÷ average |
|---|---|
| Global, round the clock | 1.5 to 2 |
| One country, office hours or evening peak | 3 to 5 |
| Scheduled events: lunch ordering, payroll day, class registration | 10 to 30 |
| Flash sale, ticket release, push notification to all users, TV mention | 50 to 1,000 or more, for seconds to minutes |

The last row is the one that breaks otherwise small systems. It is usually cheaper to shape that traffic (queue, waiting room, staggered notifications) than to provision for it.

## What one node can do

Assumes current server hardware: 16 to 64 cores, 64 to 512 GB of memory, NVMe storage. Much larger single machines exist (hundreds of cores, terabytes of memory) at a steep but linear price, and vertical scaling is usually the cheapest next step in engineering time.

| Component | Comfortable range on one node | What limits it first |
|---|---|---|
| PostgreSQL or MySQL, simple indexed reads | 10,000 to 100,000 per second | CPU, then connection handling |
| PostgreSQL or MySQL, simple write transactions | 1,000 to 10,000 per second, more with batching | WAL fsync, index maintenance, lock contention on hot rows |
| Relational database size | Routine up to about 1 TB. Workable to several TB with partitioning and care. | Backup and restore time, schema changes, vacuum or purge, not query speed |
| Application server, typical CRUD endpoints | 200 to 2,000 requests per second per instance on Node, Python, Ruby, PHP. Several times that on Go, Java, .NET, Rust. | Almost always the database behind it |
| In-memory cache (Redis, Valkey) | About 100,000 simple operations per second | Single-threaded command execution, memory |
| Idle or low-traffic WebSocket or SSE connections | 50,000 to 500,000 per tuned node | Memory per connection, file descriptors, then fan-out CPU |
| Full-text search inside PostgreSQL | Good up to a few million documents | Ranking quality and index update cost |
| Job queue in a database table | Hundreds to a few thousand jobs per second | Table bloat, polling overhead |
| SQLite (one file, one writer) | Very high read rates. Hundreds to low thousands of write transactions per second in WAL mode. | Single writer, one host |

How to use the table:

- Design for peak load at 50 to 60 percent of capacity, so there is room for a bad query, a retry storm, or a failover.
- Read load is the easy kind. Caching and read replicas extend it far without changing the topology.
- Write load and data size on the primary are what eventually force partitioning.
- If the estimate is under 10 percent of a row, the row is not the concern and the conversation should move on.

## Availability by topology

What each shape can honestly promise for the whole system, including human response time. Individual cloud components advertise more, but the system is the product of its parts plus deploys plus mistakes.

| Topology | Realistic availability | Downtime per year | Typical recovery from a hardware failure |
|---|---|---|---|
| One server, backups only | 99.5 to 99.9% | 9 to 44 hours | Hours: provision, restore, verify |
| One primary database plus warm standby, manual failover, two app instances | about 99.9% | about 9 hours | 10 to 60 minutes |
| Managed multi-zone database with automatic failover, several app instances behind a load balancer | 99.95 to 99.99% | 1 to 4 hours | 30 seconds to a few minutes |
| Multi-region active-passive | about 99.99% | under 1 hour | Minutes, plus the decision to fail over |
| Multi-region active-active | 99.99% and above | minutes | Seconds, at the price of cross-region consistency design |

An availability figure also has to match who responds. With nobody on call at night, one overnight software fault that waits six hours for the morning is 99.93 percent for the whole year by itself. Automatic failover covers hardware and zone faults, not a bad deploy or a full disk. Promise a number only if the stated on-call arrangement can keep it, and otherwise state the realistic figure and what it would take to improve it.

The first three rows are all centralized designs. Most products are well served by the third row. Moving to the last two is a forcing function for the distributed skill and should be backed by a stated cost of downtime.

Data loss tolerance (RPO) maps the same way: nightly backups lose up to a day; continuous log archiving loses seconds to minutes; synchronous replication to a standby loses nothing that was acknowledged.

## Worked sizing example

"A food-ordering app for one city. 200,000 registered users, 30,000 order on a normal day, most at lunch."

- Orders: 30,000 a day. Average 0.35 per second. Lunch peak with a factor of 20: 7 orders per second.
- Each order involves about 30 requests (browse, cart, pay, track): 900,000 requests a day, about 10 per second average, about 200 per second at peak.
- Writes at peak: order, payment, status updates, courier location. Say 10 writes per order spread over 30 minutes plus courier pings from 1,500 couriers every 5 seconds (300 per second). Courier pings dominate and do not need to be durable relational writes.
- Storage: 30,000 orders × 5 KB × 365 is about 55 GB a year including indexes.

Reading: 200 requests and a few dozen transactional writes per second at peak is a few percent of one node. Centralized. The courier location stream is the only part with a different shape. Keep it out of the transactional tables (in-memory latest position, sampled history), and it still fits one machine at this size. Revisit when there are several cities and tens of thousands of couriers.

## Reading the result

- **Well under the envelope, no availability or geography driver:** centralized. Say so with the numbers.
- **One dimension over, the rest far under:** hybrid. Distribute only the component that is over.
- **Core write path over, or a hard availability or geography requirement:** distributed.
- **No numbers available at all:** assume centralized, state the assumption, and name the measurement that would change it.
