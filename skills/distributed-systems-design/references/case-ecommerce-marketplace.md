# Case: E-commerce Marketplace

A multi-seller online marketplace of the kind run by Shopee, Lazada, Tokopedia, or Amazon's third-party marketplace: buyers, sellers, catalogue, search, cart, checkout, payment, orders, logistics, reviews, promotions, chat with the seller, and notifications. Covers when to keep it centralized, how it decomposes at scale, the checkout saga, multi-seller orders, pricing and vouchers, campaign days, and order data growth.

**Contents:** When this applies · Scope questions · Scale sketch · Architecture · Key decisions · Deep dives (product read path and freshness, checkout saga, multi-seller orders and order data, pricing and vouchers, campaign days) · Failure modes · Review checklist · Related

---

## When this applies

Use it when many independent sellers list products, buyers check out across sellers in one cart, and the platform sits between them for payment, delivery, and disputes. A single-brand shop is the same design without the seller centre and order splitting.

**The smaller version. Read this first.** A shop or marketplace with thousands to tens of thousands of daily users is a centralized system. Take 50,000 daily active users, each making about 50 API calls a day: 2.5 million calls a day, about 30 per second on average, about 300 per second at a 10x evening or promotion peak. Take 3,000 orders a day: 0.035 orders per second on average, about 0.35 per second at a 10x peak, and still only one or two per second during a 50x flash promotion. One application and one PostgreSQL primary (with a standby and tested backups) does catalogue, cart, checkout, stock, and orders with ordinary transactions: the checkout decrements stock with a conditional `UPDATE`, inserts the order, and records the voucher use in one transaction, so there is no saga and no oversell. Use PostgreSQL full-text search (`tsvector`, `pg_trgm`) for search, object storage plus a CDN for product images, a hosted payment gateway with webhooks, and a jobs table polled with `FOR UPDATE SKIP LOCKED` for emails, image resizing, and payment-status checks. This design lives in the sibling skill `centralized-systems-design` (see its `references/reference-designs.md`). Everything in this file below this paragraph is for the scale where forcing functions appear. If a user with this load asks for microservices, Kafka, or sharding, show the arithmetic and what those would cost them, recommend against it, and then respect their decision.

**What changes at each size.** Add each piece only when its named pressure is measured, not predicted.

| Size | What the load looks like | What is added and why | What still stays simple |
|---|---|---|---|
| Up to 50k DAU | Under ~300 req/s peak, under ~2 orders/s even on a promo | Nothing beyond the monolith above. Maybe a managed cache for sessions | One app, one primary, transactional checkout, DB search, jobs table |
| 50k to 500k DAU | ~300 to 3,000 req/s peak; tens of orders/s on promos; catalogue reads dominate | Cache for product pages when product reads dominate primary CPU. One or two read replicas for browse and order history. A search engine (OpenSearch, Typesense, Meilisearch) when DB search relevance, facets, or word segmentation fall short or search queries dominate the database. A queue for async work when the jobs table becomes the bottleneck | Still a modular monolith with one write primary. Checkout is still one transaction |
| 500k to 5M DAU | ~3k to 30k req/s peak; hundreds of orders/s on campaigns; several product teams | Separate services along team lines when deploy contention and ownership disputes slow delivery (search, seller centre, and catalogue usually leave first). Outbox and CDC to feed search and read models. A waiting room and in-memory stock gate for flash-sale items. A seller-side read model when seller dashboards load the order DB | Orders and payments can still sit on one large primary. One region. Short synchronous call chains |
| 5M+ DAU and campaign days | 30k+ req/s normal peak, 10x to 50x that in the first minutes of a double-day sale; thousands of orders/s | Sharded order storage when one primary's write rate or size runs out. Regional or per-country deployments for latency and data residency. Degraded-mode switches, capacity rehearsals, a fraud platform | The ledger is often still modest in volume. Each service owns one database. Most pages are still served from cache |

## Scope questions that change the design

1. Daily active users, orders a day, and the peak-to-average ratio on the biggest campaign day? This one answer picks the tier above.
2. One country or several? Separate currencies, tax rules, logistics partners, and data residency often mean one deployment per country.
3. Does the platform hold buyer funds until delivery (escrow) and pay sellers later, or do sellers take payment directly? Escrow brings a ledger and payouts.
4. Cash on delivery? It changes the order state machine, fraud exposure, and when stock is committed.
5. Who ships: the platform's own logistics, integrated carriers, or sellers themselves? How many carrier integrations?
6. Flash sales and limited vouchers: how many units, how many buyers in the first minute?
7. How many engineering teams? Service boundaries follow teams more than load.

## Scale sketch

Assume 10 million DAU, 2 million orders a day normally, 200 million active listings, and a campaign day with 10x the orders and a midnight spike.

- API calls: 10M users × 100 calls / 86,400 ≈ 11,600 per second average, about 35,000 at the daily peak. Campaign first minutes: 10x to 50x average, roughly 100,000 to 500,000 per second at the edge. The edge and caches absorb most of it.
- Product page views: 10M × 20 / 86,400 ≈ 2,300 per second, about 7,000 at peak. With a 95 percent cache hit rate the origin sees a few hundred per second; on a campaign it sees thousands.
- Orders: 2M / 86,400 ≈ 23 per second, about 70 at peak. Campaign: 20M orders, and if 5 percent land in the first 10 minutes that is 1M / 600 ≈ 1,700 per second, with the first minute higher (assume 3,000 to 10,000).
- Writes per order: order, sub-orders, items, stock, voucher, payment, and later 10 or more state transitions. At 5,000 orders per second the synchronous path alone is 30,000 to 50,000 row writes per second. That, not storage, forces splitting inventory and orders off one primary.
- Order data: about 5 KB per order with items and history: 10 GB a day, about 4 TB a year plus campaign days and indexes. Multi-year retention for disputes and tax pushes this past one comfortable node.
- Listings: 200M × 5 KB ≈ 1 TB of listing documents. Images: 200M × 8 images × a few hundred KB across sizes is hundreds of TB, served only through a CDN.

## Architecture

```
Buyer app / web ──> CDN (images, static, cached pages) ──> Edge / WAF / bots ──> API gateway
                                                                                     │
      ┌──────────────┬──────────────┬───────────────┬────────────────────────────────┤
      ▼              ▼              ▼               ▼                                ▼
 Product page     Search         Cart          Checkout                        Reviews, chat,
 read service     service        service       orchestrator                    recommendations
      │              │                              │
      ▼              ▼                              ├──> Promotion / pricing, vouchers
 Product read     Search                            ├──> Inventory (stock, holds)
 model + cache    index                             ├──> Payment ──> PSP
      ▲              ▲                              └──> Order service ──> Order DB (sharded)
      │              │                                                        │
      └──────┬───────┘                                                        │ outbox / CDC
             │ projectors                                                     ▼
 Seller ──> Catalogue DB ──outbox / CDC──> Event bus <────────────────────────┘
 centre                                       │
                                              └──> Logistics · Notifications · Fraud · Payouts (ledger)
                                                   · Seller order read model · Analytics
```

| Component | Role | Notes |
|---|---|---|
| Catalogue | Source of truth for listings, attributes, SKUs, media | Tolerates staleness downstream. Writes are seller edits, low rate |
| Product page read service | Serves a denormalised product document per listing | Cache and CDN in front. Never joins live services per request |
| Search | Keyword, facet, and ranking over listings | Fed by CDC. See `case-search-engine.md` |
| Cart | Per-buyer list of SKU and quantity | Durable, keyed by buyer. Prices in the cart are display only |
| Promotion / pricing | Computes the final price: list price, campaign price, vouchers, shipping | Strongly consistent for voucher quotas; price rules can be cached |
| Inventory | Available and reserved stock per SKU | Strongly consistent. The oversell boundary |
| Checkout orchestrator | Runs the order-placement saga | Owns idempotency and compensation |
| Order service | Parent orders, per-seller sub-orders, state machine | Strongly consistent. Sharded at the top tier |
| Payment and payouts | Pay-in, escrow, seller settlement | See `case-payment-and-ledger.md` |
| Logistics | Shipment creation, carrier labels, tracking webhooks | Carrier APIs are slow and flaky; always async |
| Reviews, recommendations | Ratings, review text, personalised feeds | Stale is fine. First to switch off under load |
| Messaging, notifications | Buyer-seller chat, push, email, SMS | See chapters 12 and 10 |

Consistency split: inventory, order, payment, and voucher quotas need strong consistency and owning databases with transactions. Catalogue pages, search, reviews, ratings, sold counts, and recommendations tolerate seconds to minutes of staleness and are served from copies.

## Key decisions

| Decision | Options | Choose |
|---|---|---|
| When to split into services | Monolith vs. modular monolith vs. services | Modular monolith until team count and deploy contention force a split. Split by domain, with each service owning its data. |
| Product page data | Call catalogue, pricing, inventory, reviews per request vs. denormalised read model | Read model rebuilt from events, plus cheap live overlays (price, stock badge) fetched separately and allowed to fail. |
| Cart storage | Client-side only vs. in-memory store vs. durable key-value or sharded SQL | Durable store keyed by buyer ID, cache optional. Guest cart on the client, merged at login. |
| When stock is reserved | Add to cart vs. order placement vs. payment success | Order placement, with a hold that expires if unpaid. Adding to cart never reserves. Cash on delivery commits at placement. |
| Checkout coordination | 2PC vs. choreography by events vs. orchestrated saga | Orchestrated saga with explicit compensation. Choreography only for post-order side effects. |
| Multi-seller order shape | One order vs. parent order plus per-seller sub-orders | Parent plus sub-orders. Sellers, shipments, cancellations, and payouts are per sub-order. |
| Order shard key | Order ID vs. buyer ID vs. seller ID | Buyer ID, with the shard encoded in the order ID. Seller queries go to a separate read model. |
| Search freshness | Dual write vs. CDC / outbox vs. nightly batch | CDC or outbox for updates, periodic full rebuild as a safety net. |
| Price at checkout | Trust the cart price vs. re-price on server | Always re-price on the server; show any change before payment. |

## Deep dives

### Product page read path and listing freshness

Product pages are the bulk of traffic and the most cacheable thing in the system. Treat them as a read model, not a query.

- The catalogue, owned by the seller centre, is the write path: seller edits, low rate, validated, moderated, written to the catalogue database. Each change emits an event through an outbox.
- A projector builds one product document per listing: title, attributes, variants, images, seller summary, rating summary, sold count. It is stored in a key-value store or document cache and served with CDN caching for anonymous users.
- Fast-changing fields (current price, stock badge, voucher eligibility) are a separate small call, cached for seconds, and the page renders without them if it fails. Do not let a pricing hiccup blank the product page.
- The same events feed the search index. Target seconds to a minute of lag. A seller who changes a price sees it in seller centre at once; buyers may see the old price in search briefly, and checkout re-prices anyway.
- Delisted, banned, or out-of-stock items must leave search quickly: give those events priority over attribute edits, and filter at query time by a fast status check as a backstop.
- Hot products on campaign day cause stampedes when a cache entry expires. Use request coalescing, stale-while-revalidate, and pre-warming of the campaign item list before midnight.
- Relevance, analysers, sharding, and reindexing are covered in `case-search-engine.md`.

### Checkout as an orchestrated saga

Placing an order touches inventory, vouchers, pricing, payment, and orders, each owned by a different service at this tier. There is no shared transaction, so the orchestrator runs a saga.

1. **Quote.** Re-price every line on the server: current price, campaign price, platform and seller vouchers, shipping per seller. Return a quote with an ID and a short expiry. If the total differs from what the cart showed, show it and require confirmation.
2. **Reserve stock** for every SKU with a conditional decrement into a hold with `expires_at` (10 to 30 minutes for online payment). All-or-nothing across lines; release partial holds if any line fails.
3. **Reserve vouchers** (claim one use against the quota and the per-user limit) in the same pattern.
4. **Create the order** in `PENDING_PAYMENT` with the full price snapshot, the holds, and the voucher claims.
5. **Take payment** through the payment service. Online payment completes asynchronously by webhook.
6. **On success:** commit holds to sold, consume voucher claims, move the order to `PAID`, emit events. **On failure or expiry:** release holds and voucher claims, cancel the order.

Rules that keep it correct:

- One idempotency key per buyer intent (one press of "Place order"), stored with the parent order under a unique constraint. Every step is keyed by the order ID so retries are no-ops.
- Every step has a compensating step, and compensation is itself idempotent and retried until it succeeds.
- Persist saga state. A crashed orchestrator resumes from the last recorded step; a sweeper finds sagas stuck past their deadline. A durable workflow engine (Temporal and similar) or a state table plus jobs both work; see `case-job-scheduler-and-workflow.md`.
- A payment that succeeds after the hold expired re-acquires stock or is refunded automatically. Never leave a captured payment without an order. Hold and admission mechanics are in `case-reservation-and-flash-sale.md`.
- Keep the synchronous part short: quote, reserve, create, hand off to payment. Logistics, notifications, analytics, and seller alerts react to events afterwards.

### Multi-seller orders, state, and order data growth

A cart with items from three sellers becomes one parent order (what the buyer paid) and three sub-orders (what each seller fulfils). Each sub-order has its own shipment, state, cancellation, return, and payout.

```
PENDING_PAYMENT → PAID → TO_SHIP → SHIPPED → DELIVERED → COMPLETED → (payout released)
      │             │       │                    │
      └→ CANCELLED  └→ CANCELLED (refund)        └→ RETURN_REQUESTED → RETURNED → REFUNDED
```

- State lives on the sub-order. The parent's status is derived for display ("2 of 3 shipped").
- Cash on delivery skips `PAID`: placed goes straight to `TO_SHIP`, and payment is recorded at delivery. Failed delivery returns stock.
- Transitions are guarded updates (`WHERE state = 'SHIPPED'`), so carrier webhooks, seller actions, and timers racing each other cannot corrupt the state.
- Timers drive much of the flow: auto-cancel unpaid orders, auto-cancel if the seller does not ship within N days, auto-complete N days after delivery if the buyer does nothing. These are scheduled jobs.
- Discounts are allocated to lines when the order is created, including which part the platform funds and which part the seller funds. Partial refunds and seller payouts then need no re-calculation.
- Escrow: buyer money is held as a platform liability until completion plus the return window, then released to the seller minus commission and fees, usually in batched payouts. That is a ledger problem; see `case-payment-and-ledger.md`.

**Order data growth.** Shard orders by buyer ID once one primary's write rate or size runs out: the buyer's "My orders" page is the hottest order query and stays on one shard. Embed the shard number in the order ID so lookups by order ID route without a directory. Sellers need the opposite access pattern (all sub-orders for my shop, filtered by state), so feed a separate seller order read model by CDC, partitioned by seller ID. Very large sellers become hot partitions there; give them sub-partitions by time. Move orders older than a year or two to cheaper archive storage, still queryable for disputes and tax.

### Pricing, promotions, and vouchers

- A voucher with a limited quantity is an inventory problem. Claim it with a conditional decrement on a quota row, enforce "one per user" with a unique index on `(voucher_id, user_id)`, reserve at checkout, consume at payment, release on cancel. The same oversell rules apply.
- A popular platform voucher on campaign night is a hot key. Use the same gate as flash-sale stock (in-memory counter in front, database as truth) and split it into sub-quotas if one key cannot keep up.
- Price consistency between listing, cart, and checkout: listing and cart show cached prices for display; the quote at checkout is the only price that counts; the order stores that snapshot forever. A buyer must never pay a price they were not shown.
- Promotion rules (stacking, minimum spend, seller versus platform vouchers, per-category limits) live in one pricing service. Duplicating rule logic in the client or cart produces totals that disagree.
- Scheduled price changes for campaigns are written ahead with an effective time, and the read model and search are pre-built for midnight, not computed at midnight.
- Promotions attract abuse. New-user and campaign vouchers get farmed by multi-accounting: bind limits to verified phone, payment instrument, device, and delivery address, not only to account. Sellers place fake orders on their own listings to buy rank and reviews: allow reviews only from completed orders, and score orders by shared devices, addresses, and payment instruments. Scrapers copy prices and stock: rate limits and bot rules at the edge. Score asynchronously and hold payouts or vouchers on suspicion rather than blocking checkout synchronously.

### Campaign days

Double-day sales (11.11, 12.12) and payday sales bring 10x to 50x normal traffic, concentrated in the first minutes. Autoscaling that reacts in minutes is too slow. Plan it as an event.

- **Capacity rehearsal.** Load test the real production path weeks ahead at 1.5x to 2x the forecast, find the bottleneck, fix it, repeat. Tell the payment providers and carriers the expected peak; their limits are often the real ceiling.
- **Pre-warm and pre-scale.** Scale fleets and databases ahead of time, warm caches with the campaign item list, push campaign pages to the CDN, freeze non-essential deploys.
- **Admission and load shedding.** A waiting room and admission tokens for flash-sale items. Per-user and per-device rate limits. Shed by priority: checkout and payment first, product pages next, browse and search after, recommendations and history last.
- **Degraded modes** behind feature flags, rehearsed in advance: turn off recommendations, live stock counts, review loading, order history beyond recent, seller analytics, and non-urgent notifications. Each switch has an owner and a trigger metric.
- **Bulkheads.** Separate connection pools and capacity for flash-sale inventory, so one hot item cannot exhaust what the whole catalogue needs.

## Failure modes

| What fails | Effect | Mitigation |
|---|---|---|
| Stock checked then decremented without a condition | Oversell | Conditional decrement, holds, database constraint as backstop |
| Payment succeeds, order never confirmed | Charged without an order | Persisted saga state, webhook plus status polling, reconciler, auto-refund |
| Voucher claimed twice in parallel checkouts | Budget overspent | Unique `(voucher_id, user_id)`, conditional quota decrement |
| Cart price trusted at checkout | Buyer pays a stale or tampered price | Server re-prices into a quote; order stores the snapshot |
| Hot product cache expires at midnight | Stampede on catalogue database | Coalescing, stale-while-revalidate, pre-warming |
| Recommendations slow | Product page latency rises | Timeouts, render without them, switch off under load |
| Carrier API down | Shipments not created, sellers cannot ship | Async with retry queue, second carrier, manual label fallback |
| Seller dashboards query order shards | Scatter-gather overloads order DB | Seller read model by seller ID |
| Fake orders, voucher farming, scraping | Ranking fraud, promotion loss, price copying | Verified-purchase reviews, device and phone limits, graph signals on shared devices and addresses, bot rules at the edge |

## Review checklist

- [ ] The current and forecast DAU and orders a day are written down, and the design matches that tier. No sharding or service split without a named, measured pressure.
- [ ] Below roughly 50k DAU, checkout is one database transaction in one application.
- [ ] Stock and limited vouchers use conditional decrements and holds with expiry; adding to cart reserves nothing.
- [ ] The server re-prices at checkout and the order stores the price snapshot and discount allocation.
- [ ] Checkout has an idempotency key per intent, persisted saga state, and idempotent compensation.
- [ ] Multi-seller carts become per-seller sub-orders with their own state, shipment, and payout.
- [ ] Product pages come from a denormalised read model and cache; failure of a side widget does not break the page.
- [ ] Search and read models are fed by outbox or CDC, with a rebuild path and fast removal of delisted items.
- [ ] Seller-side order queries do not scatter across buyer-sharded order storage.
- [ ] Campaign days have a rehearsal, pre-scaling, admission control, priority shedding, and tested degraded-mode switches.

**Red flags:** microservices, Kafka, or sharding for a shop with a few thousand orders a day; reserving stock on add to cart; trusting the cart price; checkout via synchronous calls with no compensation; product pages assembled from five live services per request; stock counts in a cache treated as the truth; one order row for a multi-seller cart; seller queries against buyer-sharded orders; meeting a campaign day with autoscaling alone.

## Related

- `chapter-01-scale-from-zero-to-millions.md`: caches, replicas, and when each is added.
- `case-reservation-and-flash-sale.md`: oversell prevention, holds, waiting rooms, stock counters.
- `case-payment-and-ledger.md`: payment state, escrow ledger, refunds, seller payouts.
- `case-search-engine.md`: indexing pipeline, relevance, sharding.
- `patterns-data-consistency.md`: outbox, CDC, sagas, idempotency.
- `patterns-reliability.md`: load shedding, bulkheads, timeouts, degraded modes.
- `case-job-scheduler-and-workflow.md`: saga orchestration, order timers, hold sweepers.
- `chapter-04-design-rate-limiter.md`: per-user and per-device limits.
- `chapter-10-design-notification-system.md`: order and campaign notifications.
- `chapter-12-design-chat-system.md`: buyer-seller chat.
- `chapter-11-design-news-feed-system.md`: personalised home feeds and recommendations.
- `case-webhook-delivery.md`: carrier and PSP callbacks, events to seller integrations.
- `case-realtime-event-aggregation.md`: live sales dashboards and sold counts.
