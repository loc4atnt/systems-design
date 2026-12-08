# Scale Tiers: the Same Product at Different Sizes

A product type does not determine an architecture. Its load does. This file shows what familiar products need at each size, so that "like Facebook" or "like Shopee" gets translated into the tier the user's numbers actually put them in.

**Contents:** How to use this · The tiers in general · Social feed / forum · E-commerce / marketplace · Chat and messaging · Booking and ticketing · Device and telemetry platform · What moves a system up a tier · What does not

---

## How to use this

1. Get daily active users (DAU) and the main actions per user (Step 1 of the skill).
2. Do the arithmetic (Step 2). Do not skip to the table on user count alone: 10,000 users who each stream sensor data every second are a larger system than a million who log in monthly.
3. Find the tier. Design for the current tier with the seams that make the next one reachable. Do not design for a tier two levels up.
4. Route: tiers 1 to 3 are normally `centralized-systems-design`. Tier 4 is usually a hybrid. Tier 5 is `distributed-systems-design`.

Tier boundaries are fuzzy by a factor of about three in either direction. Team size, the cost of downtime, and unusual per-user activity all shift them. When a system sits on a boundary, choose the lower tier and name the trigger for moving up.

## The tiers in general

Assumes a typical interactive application: 20 to 100 requests per user per day, one or two of them writes, a daily peak 3 to 5 times the average.

| Tier | Daily active users | Peak requests/s (app) | Peak writes/s | Typical shape | Team that can run it |
|---|---|---|---|---|---|
| 1 | Up to about 1,000 | Under 10 | Under 1 | One small server or PaaS app, one database, backups | 1 to 3 engineers |
| 2 | 1,000 to 10,000 | 10 to 50 | 1 to 5 | Same, with a managed database, CDN, object storage, a jobs table, basic monitoring | 2 to 5 |
| 3 | 10,000 to 100,000 | 50 to 500 | 5 to 50 | Two or three stateless app instances, managed multi-zone database with failover, CDN doing most of the read work, in-database queue and search, possibly a small cache | 3 to 15 |
| 4 | 100,000 to 1 million | 500 to 5,000 | 50 to 500 | Still one primary database for transactions, now on a large machine, with read replicas, a shared cache, and one or two specialised components (search engine, real-time tier, analytics store) | 10 to 50 |
| 5 | Above 1 million, heading to tens of millions | 5,000 to 100,000+ | 500 to 10,000+ | Partitioned data, multiple services owned by separate teams, event streaming, multi-zone or multi-region | 50+ |

Two things to notice. First, tiers 1 to 3, where the user count runs from hundreds to a hundred thousand a day, are all centralized, and the database is nowhere near its limit in any of them. What changes between them is redundancy and operations, not topology. Second, the write rate at which a single primary truly runs out (thousands per second, sustained) does not arrive until tier 5 for ordinary products.

## Social feed / forum

Posts, comments, reactions, follows or groups, home feed, notifications, media.

| Tier | What the feed is | Media | Notifications | Search | Added in this tier, and the pressure that justifies it |
|---|---|---|---|---|---|
| 1 to 2 (up to 10k DAU) | A SQL query: posts from followed sources, keyset pagination, an index on author and time | Object storage and CDN | Rows written by a job, polled by the client | Database full-text | Nothing beyond the baseline |
| 3 (10k to 100k) | Same query. Cache the first page per user for 30 to 60 s if feed latency is measured as high. Counts denormalised onto posts. | Same, with resizing jobs | Server-sent events for in-app, push provider for mobile | Database full-text | Second app instance and database failover: an outage is now visible to many users |
| 4 (100k to 1M) | Query still works for most users. Precompute feeds only for the heaviest readers, or cache feed ID lists. Read replicas for feed reads. | Same | A dedicated notification worker pool | Search engine fed by an outbox, once relevance or volume demands | Shared cache and read replicas: feed reads dominate primary load. Search engine: in-database search no longer good enough. |
| 5 (1M+) | Fan-out on write for ordinary accounts, fan-out on read for very large accounts, feed store separate from the post store | Dedicated media pipeline | Notification system with per-channel queues | Search cluster | Fan-out pipeline and partitioned post storage: a single query per feed view no longer meets latency, and write volume exceeds one primary |

Detailed designs: tiers 1 to 3 in `centralized-systems-design` (`reference-designs.md`, design 1). Tier 5 in `distributed-systems-design` (`chapter-11-design-news-feed-system.md`).

## E-commerce / marketplace

Catalogue, search, cart, checkout, payment, orders, shipping, reviews, promotions.

Orders are far rarer than page views. A shop with 20,000 daily visitors may take 1,000 orders a day, which is one order every 90 seconds on average. Even a campaign peak is a few orders per second. The hard part at every tier is correctness (no overselling, no double charging), which a single transactional database solves best.

| Tier | Catalogue and search | Checkout and stock | Payments | Added in this tier, and the pressure that justifies it |
|---|---|---|---|---|
| 1 to 2 (up to 10k DAU, up to about 500 orders/day) | Tables and database full-text search. Product pages cached at the CDN. | One transaction: conditional stock decrement, order rows, payment intent. Hold stock for the payment window. | Hosted gateway, webhook confirmation, idempotency key | Nothing beyond the baseline |
| 3 (10k to 100k DAU, up to a few thousand orders/day) | Same. Category pages cached 30 to 60 s. | Same transaction. Per-account rate limit. | Same, plus a seller ledger and payout job if multi-seller | Database failover and a second app instance: downtime now costs real revenue. A queue page for campaign bursts, if a burst is planned. |
| 4 (100k to 1M DAU, tens of thousands of orders/day) | Search engine fed by an outbox. Read model or cache for product pages. | Still one transactional database for inventory and orders, on a large machine. Hot items may use an in-memory counter in front, reconciled with the database. | Second gateway for failover. Reconciliation job against settlement reports. | Search engine: catalogue size and relevance. Cache and replicas: read load on product pages. First service extractions if several teams are queueing on releases. |
| 5 (1M+ DAU, campaign days at 10 to 50x) | Search cluster, recommendation service, heavily denormalised read path | Checkout as a saga across inventory, voucher, payment, and order services. Orders partitioned. Waiting room and load shedding for campaigns. | Payment platform with a double-entry ledger | Service decomposition: many teams. Partitioned orders: data size and write peaks. Regional deployment: availability and latency. |

Detailed designs: tiers 1 to 3 in `centralized-systems-design` (`reference-designs.md`, design 2). Tier 5 in `distributed-systems-design` (`case-ecommerce-marketplace.md`, with `case-reservation-and-flash-sale.md` and `case-payment-and-ledger.md`).

## Chat and messaging

Concurrent connections matter more than daily users here. A rough guide: 10 to 20 percent of daily users online at peak.

| Tier | Connections at peak | Shape |
|---|---|---|
| 1 to 2 (up to 10k DAU) | Up to about 2,000 | WebSocket or SSE endpoints inside the main app. Messages in a table indexed by conversation and time. Database notify to fan in across instances. |
| 3 (10k to 100k) | 2,000 to 20,000 | Same, on two or three instances. A small pub/sub (or database notify) between them. Push provider for offline users. |
| 4 (100k to 1M) | 20,000 to 200,000 | Hybrid: a separate connection tier, pub/sub for routing, message table partitioned by time. Core accounts and settings stay in the main database. |
| 5 (1M+) | 200,000+ | Distributed: gateway fleet, presence service, partitioned message store. See `chapter-12-design-chat-system.md`. |

## Booking and ticketing

Steady booking load is small at every realistic size. What changes the design is contention, not user count.

| Situation | Shape |
|---|---|
| Steady bookings, any tier up to hundreds of thousands a day | Centralized. A constraint in the database prevents double booking. |
| Release events where demand far exceeds supply for minutes | Hybrid by time: a waiting room or queue in front of the same centralized booking core |
| Many independent venues or tenants at very large total volume | Partition by venue or tenant. Each partition remains simple. |

See `centralized-systems-design` (`reference-designs.md`, design 6) and `distributed-systems-design` (`case-reservation-and-flash-sale.md`).

## Device and telemetry platform

Size by messages per second, not users.

| Messages per second | Shape |
|---|---|
| Up to about 1,000 (for example 30,000 devices every 30 s) | Centralized: one broker, batched inserts into a time-partitioned table, retention and downsampling |
| 1,000 to 20,000 | Hybrid: broker cluster or managed IoT service, a stream or queue, a time-series store. Accounts, devices, and rules stay in the core database. |
| Above 20,000 | Distributed ingestion pipeline. See `case-iot-telemetry-ingestion.md`. |

## What moves a system up a tier

- Measured load crossing the ranges above, or a signed commitment that brings it.
- An availability or recovery requirement that the current redundancy cannot meet. This can push a tier-1 system to tier-3 redundancy with no change in load.
- A per-user activity profile far above the assumption (streaming, telemetry, heavy real-time).
- Team growth to the point where one release train blocks people daily.

## What does not

- The product being the same kind of product as a famous large one.
- A growth target without a trend behind it.
- A technology the team would like to learn.
- A single slow page, which is nearly always a query to fix.
