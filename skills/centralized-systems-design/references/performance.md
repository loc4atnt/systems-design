# Performance on One Node

How to size a centralized system, find what is slow, and extend its capacity without changing its shape.

**Contents:** Sizing method · Single-node envelope · Where the time goes · Measuring · The usual fixes · Caching ladder · Vertical scaling · Limits and timeouts · Spikes · Load testing · Review questions

---

## Sizing method

1. **Daily actions to requests per second.** Divide by 86,400. One million a day is about 12 per second.
2. **Apply the peak factor.** 3 to 5 for a normal daily cycle in one time zone. 10 to 30 for scheduled rushes (lunch ordering, payroll, enrolment). Far higher for flash sales and mass notifications.
3. **Split reads and writes.** Count database writes per action, including the ones nobody thinks about (audit rows, counters, session updates, job rows).
4. **Estimate storage.** Rows per day × average row size × retention, and roughly double it for indexes.
5. **Estimate media bandwidth** when the product shows images or video. Page views × images per view × image size is often the largest number in the whole system (20,000 visitors × 15 pages × 10 images × 100 KB is 300 GB a day). It decides that media must come from object storage through a CDN, never through the application.
6. **Compare with the envelope** below and aim for peak at 50 to 60 percent of capacity.

Example: 20,000 daily users, 60 actions each, peak factor 5. That is 1.2 million actions a day, 14 per second average, 70 per second at peak, perhaps 15 of them writes. This is around one percent of one database server. The design conversation should then be about correctness and operations, not scaling.

## Single-node envelope

On a current server (16 to 64 cores, NVMe storage, memory large enough to hold the hot data):

| Workload | Comfortable range |
|---|---|
| Simple indexed reads | 10,000 to 100,000 per second |
| Simple write transactions | 1,000 to 10,000 per second |
| Database size, routine operation | Up to about 1 TB; several TB with partitioning and care |
| App instance, typical CRUD | 200 to 2,000 requests per second on Node, Python, Ruby, PHP; several times more on Go, Java, .NET, Rust |
| Mostly idle WebSocket or SSE connections | 50,000 to 500,000 per tuned instance |

These are order-of-magnitude figures for triage. Complex queries, large rows, and many indexes reduce them substantially. Within about 3x of a limit, measure.

The most important single fact: **performance is good while the hot data and its indexes fit in memory, and falls off sharply when they do not.** Much of sizing a database server is sizing its memory to the working set.

## Where the time goes

In a typical business application, most request time is spent waiting on the database, and most database time is spent in a handful of queries. Application CPU is rarely the limit. So:

- Counting and fixing queries beats optimising code.
- Adding app instances does not help when the database is the bottleneck, and can hurt by opening more connections.
- A request that makes 200 small queries is slow even when each is fast.

## Measuring

Have these before guessing:

- **Query statistics** from the database (`pg_stat_statements` or the slow query log): total time per query shape. Sort by total time, not by slowest single run.
- **Request latency by endpoint** at the 50th, 95th, and 99th percentile, plus error rate. Averages hide the bad experiences.
- **Database host metrics:** CPU, memory, disk I/O wait, connections in use, replication lag.
- **A trace or query log for one request** to see how many queries it issues.

Optimise the endpoint that carries the most total time or the most user pain. Then re-measure.

## The usual fixes

In rough order of how often they are the answer:

1. **N+1 queries.** A list of 50 items that loads each item's related rows one by one. Load related data in one query (join or `WHERE id IN (...)`).
2. **Missing or wrong index.** A filter or sort that scans the table. Check the plan on realistic data.
3. **Unbounded results.** A list endpoint with no limit, or an export built in memory. Paginate by key, stream exports.
4. **Fetching too much.** Selecting wide rows or large JSON or text columns that the page does not use.
5. **Work in the request that belongs in a job.** See `background-work.md`.
6. **Chatty transactions.** Many round trips while holding locks. Combine statements, shorten the transaction.
7. **Counting.** `COUNT(*)` over large filtered sets on every page view. Cache it, estimate it, or drop the exact total from the UI.
8. **Hot row contention.** Every request updating the same counter or balance row. Buffer increments, or append and aggregate.

## Caching ladder

Caching trades freshness and complexity for speed. Every cache needs an answer to "how does it become correct again after the data changes?". Climb only as far as measurements require.

| Rung | What | Invalidation | Cost |
|---|---|---|---|
| 1 | **HTTP caching and CDN** for public pages, images, and API responses that are the same for everyone | Time-based, or purge by URL or tag on change | Lowest. Often removes most traffic from the origin. |
| 2 | **In-process memoisation** of configuration, permission sets, feature flags | Short TTL (seconds to a minute) | Trivial. Per-instance, so slightly inconsistent across instances. |
| 3 | **Summary tables and materialized views** for dashboards and counts | Refresh on a schedule, or update in the same transaction as the source | Stays inside the database, transactionally correct if updated in-transaction |
| 4 | **Shared cache** (Redis, Valkey, Memcached) for expensive per-user or per-entity results | TTL plus delete on write | A new system to run and a new class of bugs (stale data, stampedes) |

Notes:

- A cache hides a slow query. It does not fix it. Fix first, then cache what is still too slow or too frequent.
- When many requests miss the same key at once they all recompute it. Guard popular keys with a lock or serve stale while one request refreshes, and add jitter to expiry times.
- A cache must not be the only copy of anything. If losing it loses data, it is a database, and needs to be treated like one.
- The system must work, slower, with the cache empty. Otherwise a cache restart is an outage.

## Vertical scaling

Moving the database to a machine with twice the cores and memory is a configuration change and a brief failover. Re-architecting is months. Price them honestly:

- Cloud instance cost scales roughly linearly with size across a wide range. A database server at several times the current size is often cheaper than one engineer-month.
- The ceiling is high: machines with hundreds of cores and terabytes of memory are ordinary catalogue items.
- What vertical scaling does not fix: availability (still one primary), a single hot row, and operations that scale with data size (backup, restore, schema changes).

Scale the app tier horizontally (it is stateless) and the database vertically, until the database's size or write rate reaches the limits in `graduation.md`.

## Limits and timeouts

A small system usually goes down not from average load but from one unbounded thing. Put a bound on each:

- **Database:** `statement_timeout`, `idle_in_transaction_session_timeout`, `lock_timeout` in migrations, a connection limit with pool sizes that add up under it.
- **App:** request timeout, maximum request body size, maximum page size, connection-acquire timeout.
- **Outbound calls:** connect and read timeouts on every client. The default of "wait forever" is the usual cause of a third-party slowdown exhausting the pool.
- **Edge:** rate limits per IP and per account on login, signup, search, and anything expensive. The reverse proxy or CDN can do this without application code.
- **Uploads and exports:** size caps, and processing in jobs.

When overloaded, fail fast with a clear error (429 or 503 with `Retry-After`). Queueing requests indefinitely makes every request slow and then fails them all.

## Spikes

For load that is many times normal for a short period (ticket release, campaign, push notification to everyone):

- Shape the traffic before provisioning for it: stagger notifications, use a waiting room or queue page, pre-generate and CDN-cache the landing content.
- Protect the write path: the contested operation (claiming stock, a seat, a voucher) should be one short conditional update, and everything else on the page should be cacheable.
- Scale the stateless app tier up ahead of the event and down after.
- Rehearse with a load test at the expected peak.

## Load testing

Test when the estimate is within about 3x of a limit, before a known spike, or before promising a number to a customer.

- Use production-like data volume. An empty database proves nothing.
- Model realistic mixes of endpoints and think time, plus the worst realistic burst.
- Increase load in steps and find the knee: the point where latency climbs sharply. Capacity is somewhat below the knee.
- Watch the database, not only the app. Record which resource saturated first. That resource is the next thing to address.

## Review questions

- [ ] Is there a stated peak load, with the arithmetic, and how does it compare with one node?
- [ ] Which two or three queries will carry the most load, and what index serves each?
- [ ] Does the hot data set fit in the database server's memory?
- [ ] Is every cache justified by a measurement or a clearly predictable need, and is its invalidation stated?
- [ ] Does every list endpoint have a limit and key-based pagination?
- [ ] Are timeouts set on the database, on requests, and on every outbound call?
- [ ] What happens when load exceeds capacity: fast rejection or a slow collapse?
- [ ] Is there a known spike, and has it been shaped and rehearsed?
