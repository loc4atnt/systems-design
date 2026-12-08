# Case: Reservation and Flash Sale

Selling limited inventory to more buyers than it can serve: hotel rooms, seats, event tickets, appointment slots, limited-stock product drops. Covers steady booking over date ranges, demand spikes far beyond supply, holds that expire while the buyer pays, and keeping a fast counter honest against the database.

**Contents:** When this applies · Scope questions · Scale sketch · Architecture · Key decisions · Deep dives (preventing oversell, holds and payment, flash-sale admission and counters, availability reads, bots and overbooking) · Failure modes · Review checklist · Related

---

## When this applies

Use it when units are finite, two buyers can want the same unit at the same moment, and selling a unit twice (or failing to sell one that was free) has a real cost.

The work comes in two shapes, and the design differs:

- **Steady booking.** Hotels, rentals, clinics, restaurants. Inventory is per unit per date or time slot, often over ranges. Contention is low and spread out. The hard parts are correctness over ranges, holds, and a read-heavy search path.
- **Spike.** Concert on-sales, sneaker drops, limited flash sales. Demand is 100x to 10,000x supply, arrives within seconds, and nearly every request must fail. The hard part is shedding load before it reaches inventory, plus one or a few very hot items.

**The smaller version.** Steady booking is almost never a throughput problem. 1 million bookings a day is about 12 per second. One PostgreSQL primary with a standby handles it with plain transactions: a conditional `UPDATE` on a counter row, a unique or exclusion constraint for specific units, and a holds table with an expiry column. That holds up to the low thousands of booking writes per second in total, and a few hundred per second on any single hot row (each write holds the row lock for its transaction, roughly 1 to 5 ms). Everything here about oversell prevention, holds, idempotency, and stale reads still applies on one database. The in-memory counter, waiting room, and hot-key splitting are only for the spike shape. Do not build them for a booking site with a few hundred concurrent users.

## Scope questions that change the design

1. Fungible units (any of 200 standard rooms, any GA ticket) or specific units (seat 14C, room 412, Dr. Lee at 10:00)? Counters versus unit rows.
2. Single date, time slot, or date range? Ranges need all-or-nothing across nights.
3. What is the peak shape: steady, daily peaks, or announced on-sales? Expected demand-to-supply ratio at the peak?
4. How long may a hold last while the buyer pays? What happens if payment completes after the hold expired?
5. Is there a per-buyer limit? Are tickets named or transferable? How much do scalpers matter to the business?
6. Is overbooking acceptable as policy (airlines, hotels), or is every unit a promise (assigned seats, medical slots)?
7. Do other channels sell the same inventory (OTAs, box office, partners)? Who is the source of truth?

## Scale sketch

**Steady booking.** Assume 2 million bookings a day, peak 5x average, and a look-to-book ratio of 300 searches per booking.

- Bookings: 2,000,000 / 86,400 ≈ 23 per second, peak about 120 per second. Trivial for one database.
- Searches: 23 × 300 ≈ 7,000 per second, peak about 35,000. This is the load to design for, and it is reads.
- Inventory rows for counters: 100,000 properties × 20 room types × 365 days ≈ 730 million `(room_type, date)` rows. At about 50 bytes each that is about 37 GB before indexes. Large but ordinary; partition by date if old dates are kept.

**Spike.** Assume 10,000 tickets, 2 million people arriving in the first minute, each sending about 5 requests (page load, retries, refreshes).

- 2,000,000 × 5 / 60 ≈ 170,000 requests per second, against 10,000 units. Demand is 200x supply, so at least 99.5 percent of buy attempts must fail, and they should fail cheaply.
- If every attempt hits one database row at about 500 serial updates per second, the requests queue on the lock, connection pools exhaust in seconds, and the database stalls for every other product too.
- A single in-memory key doing an atomic scripted decrement handles tens of thousands of operations per second. Admitting about 2,000 buyers per second still sells 10,000 units in under a minute, allowing for buyers who drop out at payment. Admission rate is the knob, not raw capacity.

## Architecture

```
Client ──> CDN (static event page, waiting-room page)
  │
  ├─ browse ──> Search / availability API ──> Availability cache / index (seconds stale)
  │                                                          ▲
  └─ buy ──> Edge / WAF / bot checks ──> Waiting room        │
                                            │ admission token │
                                            ▼                 │
              Payment service <──── Booking service           │
                                      │         │             │
                          spike only  ▼         │             │
                          Inventory counter     │             │
                          (in-memory gate)      │             │
                                │ winners only  ▼             │ CDC / outbox
                                └──────> Inventory DB ────────┘
                                         (truth: inventory, holds, bookings)
                                                │
                            Hold-expiry sweeper · Reconciler · Notifications
```

| Component | Role | Notes |
|---|---|---|
| Waiting room | Queues arrivals and admits them at a fixed rate with signed tokens | Spike only. Protects everything behind it, not just inventory |
| Booking service | Creates holds, confirms bookings, enforces limits and idempotency | The only writer of holds and bookings |
| Inventory DB | Source of truth for capacity, holds, and confirmed bookings | Constraints here are the last line against oversell |
| Inventory counter | In-memory atomic gate for hot items | A filter in front of the DB, never the record |
| Availability cache / index | Serves search and "rooms left" from a copy | Allowed to be stale. The hold is the real check |
| Hold-expiry sweeper | Releases expired holds and returns units | Must be idempotent and race-safe with confirmation |
| Reconciler | Compares counter, holds, bookings, and payments | Finds leaked units and orphaned payments |

## Key decisions

| Decision | Options | Choose |
|---|---|---|
| Inventory model | Counter per item and date vs. one row per sellable unit | Counters for fungible units. Unit rows when the buyer picks a specific unit or units are booked by range. |
| Oversell prevention | Conditional decrement vs. pessimistic lock vs. optimistic version vs. constraint | Conditional decrement by default; see the deep dive. Always add a constraint as backstop. |
| Hold storage | DB row with `expires_at` vs. in-memory key with TTL | DB row is the truth. TTL keys only as an accelerator. |
| Hot-item gate | DB only vs. in-memory counter in front of DB | DB only unless measured peak per item exceeds a few hundred writes per second. |
| Load shedding | Rate limit vs. waiting room with admission tokens | Waiting room for announced on-sales. Rate limits alone reject randomly and invite retry storms. |
| Availability reads | Read primary vs. cache or index fed by CDC | Cache or index. Never put search load on the primary. |
| Overbooking | None vs. explicit sell limit above capacity | Only where no-shows are predictable and a recovery process exists. |

## Deep dives

### Preventing overselling

All four techniques serialise competing writes on the same unit. They differ in where the waiting happens and how they behave under contention.

- **Conditional decrement.** `UPDATE inventory SET available = available - :n WHERE item_id = :id AND available >= :n`, then check rows affected. One statement, no read-then-write gap. In PostgreSQL and MySQL InnoDB the update re-checks the condition against the latest committed row after waiting for the lock, so it is safe at the default isolation level. Choose for fungible counters. Best default.
- **Pessimistic lock.** `SELECT ... FOR UPDATE`, apply logic, update, commit. Choose when the decision spans several rows with logic that does not fit in a `WHERE` clause (a package of flight plus hotel, a multi-night stay with per-night rules). Lock rows in a fixed order (by date, then ID) to avoid deadlocks. Never hold the lock across a call to payment or any other network service.
- **Optimistic version.** Read with `version`, then `UPDATE ... WHERE id = ? AND version = ?`, retry on zero rows. Choose when conflicts are rare: appointment slots spread over many providers, edits to an existing booking. Under contention it turns into a retry storm where most writers lose and try again.
- **Constraints.** A `CHECK (available >= 0)` on counters. A unique index on `(event_id, seat_id)` for assigned seats, or on `slot_id` for single-person slots. For specific units booked by range, a PostgreSQL exclusion constraint: `EXCLUDE USING gist (room_id WITH =, stay WITH &&) WHERE (status IN ('held','confirmed'))`, with `stay` a `daterange` and the `btree_gist` extension enabled. The database then refuses overlapping bookings even if application code is wrong. Use a half-open range (`[check_in, check_out)`) so back-to-back stays do not collide.

Multi-night counter bookings must be all-or-nothing: decrement every `(room_type, date)` row in one transaction, check that rows affected equals the number of nights, and roll back otherwise.

### Holds, idempotency, and payment timeouts

Booking is two phases: **hold** (take the unit, record a hold with `expires_at`), then **confirm** (payment succeeded) or **release** (expired, cancelled, payment failed).

- **Hold length.** Typically 5 to 15 minutes for tickets and products. Longer holds protect slow payers but lock inventory away from everyone else during a spike. Show the countdown.
- **Guarded transitions.** Confirm is `UPDATE holds SET status = 'confirmed' WHERE id = ? AND status = 'held'`. Expire is the same with `status = 'expired'` and `expires_at < now()`, and returns the unit in the same transaction. Whichever runs second updates zero rows and does nothing.
- **Releasing reliably.** A sweeper runs every few seconds and expires due holds in small batches with `FOR UPDATE SKIP LOCKED`. Alternatively, derive availability instead of storing a counter: capacity minus confirmed minus holds whose `expires_at > now()`. Then a lagging sweeper delays cleanup but never blocks sales. This suits low-contention unit and slot booking; stored counters suit hot items. Do not rely on in-memory key expiry events to release units: those notifications are fire-and-forget and lost if no subscriber is connected.
- **Idempotent requests.** The client sends a key per intent (one click of "Reserve"). Store it with a unique constraint on `(user_id, request_key)` in the hold transaction, and return the existing hold on repeat. Add a partial unique index such as one active hold per user per event to enforce purchase limits in the database.
- **Payment interplay.** Set the payment session to expire before the hold does, with a margin of a minute or more. If the payment is in an unknown state (3-D Secure challenge, PSP timeout), extend the hold rather than release it. If a payment success still arrives for an expired hold, try to take a unit again. If none is left, refund automatically and tell the buyer. Never drop the payment silently; the reconciler should flag any captured payment without a booking.

### Flash-sale admission and in-memory counters

The goal is to make the 99 percent who will not get a unit fail at the edge, not in the database.

- **Static first.** The event page, assets, and waiting-room page come from a CDN. Only the queue and buy calls reach origin.
- **Waiting room.** Arrivals get a queue position. Everyone who arrives before the start is ordered randomly, so being 5 ms faster does not win; arrivals after the start join the back in order. The room admits at a fixed rate tuned to what the booking path can absorb.
- **Admission tokens.** An admitted user gets a short-lived signed token (user ID, event ID, expiry of a few minutes). The booking service verifies it without a lookup and records the token ID once (set-if-absent) so it cannot be replayed or shared.
- **Atomic counter.** Preload `stock:{item}` with the sellable quantity. A server-side script (for example a Redis Lua script, which runs atomically) checks the buyer has not already bought, checks stock is positive, decrements, records the buyer, and returns the result in one step. Only winners proceed to create a hold in the database, so the database sees roughly 10,000 writes instead of millions.
- **The database stays the truth.** The DB hold still uses a conditional decrement. If the counter and the DB disagree, the DB wins. In-memory stores usually replicate asynchronously, so a failover can lose recent decrements and let extra buyers past the gate; the DB check then rejects them (bad experience, but no oversell). The opposite failure, counter decremented but DB write failed, leaks units; the reconciler returns them.
- **Reconciliation.** During the sale, every few seconds compare `counter` with `capacity - active holds - confirmed` and correct the counter. When a hold expires, increment the counter as well as the DB. After the sale, discard the counter.
- **Hot keys.** One item is one key on one shard, served by one thread. If one key cannot keep up, split the stock into K sub-counters on different shards (`stock:{item}:0..K-1`, each with N/K), route buyers by hash, and try other buckets when one empties. Near the end some buckets are empty while others still have units, so sweep before declaring sold out. Another option is to give each app server a batch of units to sell locally and return leftovers.

### Availability reads versus booking writes

Search and availability are 100 to 1,000 times more frequent than bookings and tolerate being seconds stale. Booking is rare and must be exact. Keep them on separate paths.

- Feed a cache or search index from the inventory DB by CDC or outbox events. Seconds of lag are fine. Show "few left" rather than an exact count you cannot guarantee.
- For date ranges, precompute availability per `(item, date)` and let the index take the minimum over the stay.
- The hold is the only real check. A buyer who saw "available" and then fails gets a clear message and alternatives, not an error page.
- Seat maps go stale fast during a spike. Offer "best available" automatic assignment, which avoids the many-buyers-click-the-same-seat conflict, and refresh the map after any failed pick.
- When other channels sell the same inventory, give each channel an allocation or sync through a channel manager, and expect lag. Hold a small buffer back, or accept occasional overbooking and resolve it by policy.

### Bots, scalpers, and intentional overbooking

Bots are faster and more numerous than people. No single control stops them; layer several, and treat each as a signal, not proof.

- Require an account, verified by phone or payment instrument for high-demand sales. Enforce per-account and per-instrument limits in the database, not only in the UI.
- Pre-registration with a lottery for the right to buy removes the speed advantage entirely and spreads load.
- Challenges (CAPTCHA, proof of work) at waiting-room entry, not at checkout, so the cost lands before the token is issued.
- Device and behaviour signals, IP and ASN reputation, and velocity limits at the edge. Data-center IP ranges are a strong hint; residential proxies defeat IP limits, so do not rely on them alone.
- Named or non-transferable tickets and a capped official resale market reduce the reward for scalping, which works better than chasing bots.

**Overbooking** is a business decision, not a bug. Where no-shows are predictable (flights, hotels), sell above capacity: store `sell_limit = capacity × (1 + overbook_rate)` per item, set by revenue management, separate from physical capacity, and have the conditional decrement use `sell_limit`. Pair it with a defined recovery process (rebook, compensate). Never overbook assigned seats, single-person appointments, or anything where turning someone away is unacceptable.

## Failure modes

| What fails | Effect | Mitigation |
|---|---|---|
| Read-then-write without a lock | Two buyers get the last unit | Conditional decrement or lock, plus a constraint as backstop |
| Hold sweeper stops | Units locked away, sold out falsely | Alert on age of oldest expired-but-held hold; derived availability where it fits |
| Payment succeeds after hold expired | Charged with no booking | Payment session shorter than hold, re-acquire or auto-refund, reconciler |
| In-memory store fails over | Counter loses decrements or state | DB conditional decrement still enforces; reconcile counter from DB |
| Spike reaches the database | Lock queues, pool exhaustion, site-wide outage | Waiting room, admission tokens, counter gate, separate pool per item class |
| Client retries a timed-out reserve | Duplicate holds for one buyer | Idempotency key per intent, one active hold per user per item |
| Bots win the spike | Real customers shut out, resale at markup | Randomised pre-queue, lottery, verified accounts, per-buyer limits |
| Stale availability shown | Buyer picks a unit that is gone | Expected; fail gracefully at hold time with alternatives |

## Review checklist

- [ ] Every path that takes a unit is a single atomic statement or a short locked transaction, and a database constraint would catch an oversell anyway.
- [ ] Date-range bookings of specific units use an exclusion constraint or equivalent, with half-open ranges.
- [ ] Holds are rows with an expiry; release is idempotent and races safely with confirmation.
- [ ] No lock or transaction is held across a payment or other network call.
- [ ] Payment session expiry is shorter than the hold, and late payments on expired holds are re-acquired or refunded.
- [ ] Reserve requests carry an idempotency key; purchase limits are enforced in the database.
- [ ] Search and availability never read from the primary and are allowed to be stale; the final check happens at hold time.
- [ ] For spikes: load is shed at the edge with a waiting room and signed one-time admission tokens.
- [ ] Any in-memory counter is a gate with the database as source of truth, and a reconciler compares them.
- [ ] Overbooking, if any, is an explicit configured limit with a recovery process.

**Red flags:** `SELECT available` then `UPDATE` without a lock or condition; holding a row lock while calling the payment provider; holds released only by in-memory TTL events; the in-memory counter treated as the record of sales; a flash sale with no admission control in front of the database; exact "3 left" counts served from a cache and treated as a promise; overbooking that happens by accident rather than by policy.

## Related

- `case-payment-and-ledger.md`: payment state, unknown outcomes, refunds.
- `patterns-data-consistency.md`: isolation levels, outbox, CDC, sagas.
- `chapter-04-design-rate-limiter.md`: edge rate limits and per-client quotas.
- `patterns-reliability.md`: load shedding, timeouts, retries with backoff.
- `case-job-scheduler-and-workflow.md`: hold-expiry sweepers and delayed tasks.
- `case-leaderboard.md`: hot keys and sharded counters in in-memory stores.
