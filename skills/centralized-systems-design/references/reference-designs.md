# Reference Designs

Worked centralized designs to adapt. Each gives the sizing, the shape, the decisions that matter, the traps, and the first growth trigger. Sizes assume the product serves thousands to tens of thousands of daily users, which is where most real systems live. Start from the nearest design and change what the requirements change.

**Contents:**
1. Community forum / social feed (thousands to tens of thousands of users)
2. Online shop / small marketplace (Shopee-style, thousands to tens of thousands of users)
3. Multi-tenant B2B SaaS
4. Internal tool / back office
5. Content site on a headless CMS
6. Booking and scheduling
7. Device dashboard for a modest fleet
8. Document and approval workflow (e-signature, contracts)

Common to all: one application (web, worker, and scheduler process types from one codebase), one PostgreSQL primary with point-in-time recovery, object storage for files, a CDN in front, jobs in the database, and the reliability minimum from `reliability-ops.md`.

---

## 1. Community forum / social feed

A Facebook-group-style or forum product: users, groups or topics, posts, comments, reactions, follows, a home feed, notifications, image uploads.

**Sizing.** 30,000 daily active users. Each opens the feed 8 times and makes 2 writes (post, comment, or reaction) a day.

- Feed reads: 240,000 a day, about 3 per second average, 15 per second at a factor-5 peak.
- Total requests including images and API calls, about 50 per feed view: 12 million a day, 140 per second average, 700 at peak. Most are static and served by the CDN. The application sees perhaps 100 to 150 per second at peak.
- Writes: 60,000 a day, under 1 per second average, 5 to 10 at peak.
- Storage: 60,000 rows a day at about 1 KB is 22 GB a year for content. Images dominate: 10,000 uploads a day at 500 KB after resizing is about 1.8 TB a year, in object storage.

This is one or two percent of one database server.

**Shape.** Modules: identity, groups, posts (with comments and reactions), feed, notifications, media, moderation.

**The feed is a query, not a system.** At this size, compute the home feed when it is requested (fan-out on read):

```sql
SELECT p.* FROM posts p
JOIN follows f ON f.followee_id = p.author_id      -- or group memberships
WHERE f.follower_id = $1
  AND (p.created_at, p.id) < ($2, $3)              -- keyset cursor
ORDER BY p.created_at DESC, p.id DESC
LIMIT 20;
```

With indexes on `posts (author_id, created_at DESC, id DESC)` and `follows (follower_id)`, this is fast for users following tens of sources. For users following hundreds, the plain join reads every older post from every source before sorting, so bound it: restrict to a recent time window (widening it only when a page comes back short), or take the newest few posts per source with a lateral join and merge those. Check the plan with a heavy follower on realistic data. Precomputed per-user feeds, fan-out workers, and a feed cache are solutions to a problem that starts at millions of users and accounts with huge follower counts. Do not build them here.

**Decisions that matter.**

| Decision | Choice at this size |
|---|---|
| Feed ordering | Reverse chronological, or a simple score (recency plus engagement) computed in SQL or stored on the post and updated by a job |
| Counters (likes, comments) | A count column updated in the same transaction as the reaction row. If one post gets hot, buffer increments in a job. |
| Reactions | Table with a unique constraint on `(post_id, user_id)` so double taps are idempotent |
| Comments | Flat or two-level threads with `parent_id`. Deep trees add query cost for little product value. |
| Notifications | Row per notification written by a job. Deliver in-app by polling or server-sent events, plus push and email through a provider. |
| Images | Direct upload to object storage with a pre-signed URL, resize in a job, serve through the CDN |
| Search | Database full-text search over posts and groups |
| Unread state | Per-user "last seen" timestamp per feed or group, not a row per user per post |
| Chat, if included | WebSocket endpoints in the same app. Messages in one table with a per-conversation sequence number assigned in the insert transaction. Clients sync by "messages after sequence N" per conversation, which also handles several devices and reconnects. A client-generated message ID under a unique constraint makes resends idempotent. Presence is a heartbeat with expiry held in memory or a small table. Decide edit and delete rules early. |
| Account deletion and export | A job that removes or anonymises a user's content and a way to export it. Data-protection rules usually require both. |

**Traps.** Loading each post's author, counts, and "did I like this" with separate queries (N+1): fetch them in two or three batched queries per page. Offset pagination on an ever-growing feed. Sending a notification job per follower synchronously inside the post request. No moderation tools: reports, hiding, banning, and rate limits on posting are needed from the first public day. Storing images in the database or on the app server's disk. Serving private images (direct messages, closed groups) from public CDN URLs: those need short-lived signed URLs after an authorization check.

**First growth trigger.** Feed query p95 rising above a few hundred milliseconds for heavy users, or a few accounts or groups with hundreds of thousands of followers. First response: cache the first feed page per user for 30 to 60 seconds and denormalise counts. Precomputed feeds (fan-out on write) and a separate feed store come much later. See `distributed-systems-design` chapter 11 when daily users are in the millions.

---

## 2. Online shop / small marketplace

A Shopee-style product at small scale: buyers, one or several sellers, catalogue, search, cart, checkout, payment through a gateway, orders, shipping status, reviews, vouchers.

**Sizing.** 20,000 daily visitors, 1,000 orders a day, 50,000 products, a campaign day at 10 times normal.

- Page views: 20,000 × 15 is 300,000 a day, 3.5 per second average, about 20 at a normal peak, 200 on a campaign peak. Product and listing pages are cacheable.
- Orders: 1,000 a day is 0.01 per second average. At a campaign peak, perhaps 5 per second for a few minutes.
- Storage: orders and line items, a few GB a year. Product images in object storage.

A campaign-day peak of 5 orders per second is far below what one database handles. Overselling and payment correctness are the real design problems, and a single database is the best tool for both.

**Shape.** Modules: catalogue, search, cart, pricing and promotions, inventory, orders, payments, shipping, sellers, reviews, notifications.

**Decisions that matter.**

| Decision | Choice at this size |
|---|---|
| Stock | `UPDATE inventory SET available = available - $qty WHERE sku_id = $1 AND available >= $qty` inside the checkout transaction. Zero rows affected means sold out. A check constraint `available >= 0` backs it up. |
| When to reserve | Reserve at "place order", hold for the payment window (10 to 15 minutes), release by a job when payment fails or times out |
| Checkout | One transaction: validate prices and vouchers again, reserve stock, create the order and line items (with price snapshots), create the payment intent row, enqueue jobs. Then redirect to the payment gateway. |
| Payment | Hosted gateway page or fields, so card data never touches the server. Confirm by signed webhook: verify the signature, check the paid amount and currency against the order, deduplicate on your own payment reference (the one you sent, not only the gateway's transaction number), and answer with the code the gateway expects. Webhooks get lost, so a job every few minutes queries the gateway for orders still pending payment. A payment that arrives after the stock hold expired is refunded or re-reserved by rule, not left to chance. Idempotency key per order attempt. |
| Cash on delivery | Where it is common (much of Southeast Asia), it is a second path through the order state machine: stock is committed at order time with no payment hold, and the seller ledger is credited on delivery confirmation. Decide limits for new accounts, since unpaid refusals are the abuse case. |
| Settlement | A daily job matches paid orders against each gateway's settlement report and flags differences |
| Order state | Explicit state machine with a transitions table: pending payment → paid → packed → shipped → delivered, plus cancelled and refunded |
| Prices | Stored as integer minor units. Line items snapshot the price, name, and tax at purchase time. |
| Multi-seller order | One checkout creates one order per seller under a shared payment, so each seller ships and is paid separately |
| Vouchers with limited quantity | Same conditional-update pattern as stock |
| Cart | Database table for logged-in users, cookie or local storage for guests, merged at login |
| Search and listing | Database full-text search plus indexed filters (category, price, seller). Cache category pages at the CDN for 30 to 60 seconds. |
| Seller payouts | A ledger table per seller (credits on delivery, debits on payout and refund), settled by a scheduled job. Each ledger row carries its own unique reference, so partial refunds are possible and a payout cannot be recorded twice. |
| Stock on cached pages | Listing and product pages cached for a minute show slightly old stock. Show "low stock" loosely there, and let checkout be the real check. |

**Traps.** Checking stock with a `SELECT` and then updating in a second step (two buyers both pass the check). Trusting the price sent by the client instead of re-reading it at checkout. Treating the gateway's redirect back to the site as proof of payment instead of the webhook. Floating-point money. Sending emails and calling the shipping API inside the checkout request. No idempotency on "place order", so a double click creates two orders. Product pages that are not cacheable because they embed per-user data: load cart count and recommendations separately.

**For campaign days.** Cache listing and product pages at the CDN, pre-scale the stateless app tier, keep checkout to the one short transaction, rate-limit per account, and put a simple queue page in front if the expected burst exceeds what load testing showed. Have switches to turn off non-essential features (feed, recommendations, reviews) under load. Size the image bandwidth for the campaign day, since it is usually the largest number. Freeze deploys for the day before and the day of the campaign. Rehearse it.

**First growth trigger.** Search relevance complaints or catalogue beyond a few million items (add a search engine fed by an outbox). Read load on product pages hurting the primary (CDN, cache, then a read replica). Flash sales where demand is thousands of times the stock (see `distributed-systems-design` `case-reservation-and-flash-sale.md`). A marketplace at millions of daily users is covered in `case-ecommerce-marketplace.md` there.

---

## 3. Multi-tenant B2B SaaS

**Sizing.** 300 customer companies, 15,000 daily users, 2 million requests a day: 25 per second average, about 100 at peak. Contracts mention 99.9% uptime.

**Shape.** Shared tables with `tenant_id` and row-level security. Managed multi-zone database with automatic failover and point-in-time recovery. Two or three app instances. Single sign-on for larger customers. Per-tenant rate limits and job concurrency limits.

**Decisions that matter.** Tenant resolution (subdomain or organisation in the session) set once per request and applied to the database session. Roles and permissions per tenant. Audit log. Data export and deletion per tenant, since customers will ask. Plan limits and usage metering as a table updated by jobs. A customer-facing status page.

**Traps.** A query or a background job that forgets the tenant scope: jobs carry the tenant ID and set the scope before doing anything. One tenant's import starving the queue. Unique constraints that forget `tenant_id`. Per-tenant customisations implemented as code branches.

**First growth trigger.** A customer requiring a dedicated database or region: provision a second copy of the stack for them (still centralized, twice). A tenant several times larger than the rest: move it to its own database, possible because every row is keyed by tenant.

---

## 4. Internal tool / back office

**Sizing.** 50 to 500 staff users, a few thousand requests an hour. Load is irrelevant. Data correctness, permissions, and auditability are everything.

**Shape.** One app, one database, even one VM. Company single sign-on. Role-based permissions. Audit log on every change. Nightly backup plus point-in-time recovery if the data is hard to recreate.

**Decisions that matter.** RPO and RTO stated honestly (often "a day" and "a few hours"), which permits the simplest hosting. Imports and exports to spreadsheets as first-class features with validation and a dry-run mode. Optimistic locking on edit forms so two people do not silently overwrite each other.

**Traps.** Building it like a consumer product (caches, queues, multiple services). Skipping backups because "it is only internal". No audit trail, then a dispute about who changed what. Direct database edits by staff because the tool lacks an admin screen.

**First growth trigger.** Rarely load. Usually it becomes customer-facing, at which point revisit availability and security, not scale.

---

## 5. Content site on a headless CMS

**Sizing.** 100,000 page views a day, a dozen editors. Reads are nearly everything, and nearly all cacheable.

**Shape.** CMS (Strapi or similar) with PostgreSQL and object storage for media. A frontend that renders pages statically or on the server with caching. CDN in front of both pages and media. Publishing triggers a rebuild or a cache purge by webhook.

**Decisions that matter.** Where rendering happens (static generation with on-demand revalidation suits content that changes a few times a day). Cache invalidation on publish, by tag or path. Preview environment for editors. Image resizing at upload or through an image CDN. Keeping the CMS admin and API off the public internet or behind strict access control, with only the frontend public.

**Traps.** Public pages hitting the CMS API on every request with no cache. Default-open API permissions exposing draft or private content types. Editors uploading 10 MB images served unresized. Media on the server's disk, lost at redeploy.

**First growth trigger.** Traffic spikes are absorbed by the CDN. Growth pressure comes from product features (accounts, commerce, search), which belong in application modules beside the CMS, not inside it.

---

## 6. Booking and scheduling

**Sizing.** 40 locations, 6,000 bookings a day, peak 5 requests per second, SMS and email reminders.

**Shape.** Modules: resources and availability, bookings, customers, reminders, payments if prepaid.

**Decisions that matter.** Double booking is prevented by the database: an exclusion constraint on `(resource_id, time range)` for arbitrary intervals, or a unique constraint on `(resource_id, slot_start)` for fixed slots. The application catches the violation and offers another slot. Availability search may be slightly stale. The booking insert is the real check. Store times as absolute timestamps plus the location's time zone, and test daylight-saving changes. Holds with expiry while the customer pays. Reminders as jobs scheduled at booking time and checked against current state when they run (the booking may have moved). Recurring bookings stored as a rule plus generated instances for a rolling window.

**Traps.** Check-then-insert without a constraint. Local times stored without zone. Reminder jobs that fire for cancelled bookings. Calendar sync with external calendars treated as reliable and instant.

**First growth trigger.** A release where thousands compete for a few slots at one moment (see `case-reservation-and-flash-sale.md` in the distributed skill for waiting rooms and admission control). The booking core remains centralized.

---

## 7. Device dashboard for a modest fleet

**Sizing.** 3,000 devices reporting every 30 seconds: 100 messages per second, 8.6 million rows a day, about 3 billion a year. Row size 100 bytes raw: 300 GB a year before compression or downsampling.

**Shape.** One MQTT broker (or HTTPS ingestion for simple devices). An ingestion worker that batches inserts. PostgreSQL with a time-partitioned telemetry table (or a time-series extension with compression), plus a `device_state` table holding the latest values for the dashboard. Rules and alerts evaluated by jobs. Commands to devices through the broker with a pending-commands table for offline devices.

**Decisions that matter.** Batch inserts (hundreds of rows per statement) instead of one insert per message. Retention and downsampling from day one: raw for 30 to 90 days, hourly aggregates for years. This is what keeps the database small. Per-device credentials, revocable individually. Device timestamps kept alongside server receive time, since device clocks drift. Dashboards read `device_state` and aggregates, never scan raw history. Jittered reconnect in firmware so a broker restart does not bring every device back in the same second.

**Traps.** One row insert per message with an index on every column. No retention, so the table grows until operations hurt. Telemetry in the same table space as business data with no partitioning. A shared credential across all devices. Alert rules evaluated on every message synchronously.

**First growth trigger.** Tens of thousands of devices or sub-second reporting: the ingestion path becomes a hybrid component (broker cluster, stream, time-series store) while accounts, devices, and rules stay in the centralized core. See `case-iot-telemetry-ingestion.md` in the distributed skill.

---

## 8. Document and approval workflow

Contracts, e-signature, approvals, with files and an audit trail that may be examined legally.

**Sizing.** A few thousand documents a day at most. Load is small. Integrity, traceability, and file durability are the requirements.

**Shape.** Modules: documents (metadata and versions), workflow (state machine and assignments), signing (integration with a signature provider or certificate service), notifications, audit.

**Decisions that matter.** Files are immutable versions in object storage with versioning enabled and a content hash stored in the database. A new signature or edit creates a new version. It never overwrites. The workflow is an explicit state machine with a transitions table recording who, when, from where. The audit log is append-only, and the application's database user cannot update or delete it. Signing and verification calls go through an adapter and run in jobs with idempotency keys, since providers time out. Download links are short-lived and authorised per request. Retention and legal hold are explicit. Backups cover the database and the bucket together, and restores are tested for consistency between the two.

**Traps.** Overwriting a file in place. Storing only the latest state with no history. Trusting a client-side "signed" flag. Long-lived public URLs to documents. Signature verification inside the web request with no timeout.

**First growth trigger.** Almost never throughput. More often a customer requiring their own isolated instance or region, handled by deploying another copy of the stack.
