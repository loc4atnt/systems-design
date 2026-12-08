# Case: Payment System and Ledger / Wallet

Moving money between a payer, a payee, and external rails (card networks, banks, PSPs such as Stripe, Adyen, VNPay, MoMo). Covers pay-in, pay-out, refunds, an internal ledger, and stored-balance wallets.

**Contents:** When this applies · Scope questions · Scale sketch · Architecture · Key decisions · Deep dives (idempotency, state machine, ledger, wallet transfers, reconciliation) · Failure modes · Review checklist · Related

---

## When this applies

Use it when the system initiates, records, or settles money movement and a wrong or duplicated movement has a real cost.

**The smaller version.** Payments are rarely a throughput problem: 1 million payments a day is about 12 per second. A single PostgreSQL primary with a hot standby runs the entire ledger of most businesses, and ACID transactions make the hard parts (atomic double-entry, idempotency keys with a unique index) nearly free. Everything below about idempotency, state machines, the ledger, and reconciliation still applies on one database. Only the parts about cross-service consistency and sharding are distributed-specific. Reach for those when the write volume, team boundaries, or regulatory isolation actually demand it, and say which one it is.

## Scope questions that change the design

1. Do we hold funds (wallet, marketplace escrow) or only pass them through a PSP? Holding funds brings licensing, safeguarding, and a real ledger.
2. Which rails and which regions? Cards, bank transfer, QR, e-wallets each have different confirmation timing (synchronous, webhook minutes later, file next day).
3. Do we ever touch raw card numbers? If yes, PCI DSS scope explodes. Prefer hosted fields or redirect so card data never reaches our servers.
4. Single currency or multi-currency? FX adds rate snapshots, rounding rules, and per-currency accounts.
5. What is the refund, partial refund, and chargeback policy?
6. Volume and peak shape (flash sales, payday)? What is the acceptable time from "paid" to "order confirmed"?
7. Who needs the books: finance close, auditors, regulators? What retention?

## Scale sketch

Assume 5 million payments a day, peak 10x average.

- Average 58 payments per second, peak about 600 per second.
- Each payment produces about 3 to 6 ledger entries and 5 to 10 state transitions: roughly 30 million ledger rows a day, 11 billion a year. At 200 bytes a row that is about 2 TB a year before indexes. This, not request rate, is what eventually forces partitioning or archiving.
- PSP calls dominate latency (200 ms to 2 s) and failure rate (0.1 to 2 percent time out or return ambiguous results). Design for the ambiguous result first.

## Architecture

```
Client ──> API gateway ──> Payment service ──> PSP adapter ──> PSP / bank
                               │    ▲                              │
                               │    └──── webhook receiver <───────┘
                               ▼
                         Payment DB (orders, attempts, state)
                               │ outbox
                               ▼
                         Event bus ──> Ledger service ──> Ledger DB (append-only)
                               │                               │
                               └──> Notifications, fulfilment   └──> Reconciliation <── settlement files
```

| Component | Role | Notes |
|---|---|---|
| Payment service | Owns the payment state machine and idempotency | The only writer of payment state |
| PSP adapter | One per provider; normalises APIs, errors, and webhooks | Also the anti-corruption layer and the place to add provider failover |
| Webhook receiver | Verifies signature, stores raw event, acks fast, processes async | PSPs retry and reorder; treat events as at-least-once and unordered |
| Ledger service | Append-only double-entry record of every money movement | Source of truth for balances |
| Reconciliation | Compares our records with PSP and bank settlement files | The safety net that finds what every other mechanism missed |
| Risk / fraud | Sync score before authorisation, async review after | Must fail in a defined direction (usually block high-value, allow low-value) |

## Key decisions

| Decision | Options | Choose |
|---|---|---|
| Card data | Hosted fields / redirect vs. direct API | Hosted unless you are a PSP. Removes most PCI scope. |
| Consistency between payment and ledger | Same DB transaction vs. outbox + consumer vs. 2PC | Same transaction if they share a database. Outbox when they are separate services. Avoid 2PC across services. |
| Wallet-to-wallet transfer across shards | Single-shard transaction vs. saga vs. TCC | Keep both accounts on one shard when you can. Otherwise a saga with a pending/hold state. |
| Balance storage | Derived from ledger on read vs. materialised balance row | Materialised row updated in the same transaction as the entries, plus periodic re-derivation as a check. |
| Money type | Integer minor units vs. decimal vs. float | Integer minor units plus an explicit currency code. Never floating point. |
| Retry of an ambiguous PSP call | Blind retry vs. query-then-retry with the same idempotency key | Always the second. |

## Deep dives

### Idempotency end to end

A timeout does not mean failure. The request may have succeeded and the reply was lost, so every hop must be safe to repeat.

- The client generates an idempotency key per user intent (one click of "Pay"), not per HTTP attempt, and sends it on every retry.
- The server stores `(merchant_id, idempotency_key) → request_hash, status, response` under a unique constraint, in the same transaction that creates the payment. A repeat with the same key returns the stored response. A repeat with the same key and a different body is rejected (422).
- A repeat that arrives while the first attempt is still running gets 409 or waits. It must not start a second attempt.
- Pass a key derived from our payment attempt ID to the PSP so their side deduplicates too.
- Keep keys at least as long as any retry or webhook window (24 hours to several days).

### Payment state machine

Model the payment as an explicit state machine and persist every transition.

```
CREATED → AUTHORISING → AUTHORISED → CAPTURING → CAPTURED → (REFUNDING → REFUNDED | PARTIALLY_REFUNDED)
              │               │            │
              └→ FAILED       └→ VOIDED    └→ CAPTURE_UNKNOWN → (resolved by status query or webhook)
```

- Transitions are guarded: `UPDATE ... SET state = 'CAPTURED' WHERE id = ? AND state = 'CAPTURING'`. Zero rows updated means someone else moved it, so re-read rather than overwrite.
- Have an explicit unknown state for timeouts. A background resolver queries the PSP until it gets a definitive answer. Never map a timeout to FAILED: the customer may have been charged.
- Webhooks and synchronous responses race. Both go through the same guarded transition function, so whichever arrives second becomes a no-op.

### Double-entry ledger

Every movement is a set of entries that sum to zero across accounts: debit the customer's funding account, credit the merchant payable, credit the fee revenue account.

- Append-only. Corrections are new reversing entries, never updates or deletes. This is what makes the books auditable.
- Entries for one movement are written atomically and carry the same `transaction_id`. Enforce "sum of entries = 0 per transaction per currency" in code and in a periodic checker.
- Give each account a type (asset, liability, revenue, expense) so finance can produce a trial balance directly from the ledger.
- Money in flight gets its own accounts (PSP clearing, pending payout). A non-zero clearing balance that never drains is the signal that something is stuck.

### Wallet transfers without double spending

Within one database: one transaction, lock both balance rows in a consistent order (lowest account ID first) to avoid deadlock, check the balance, write entries, update balances. A `CHECK (balance >= 0)` constraint is a cheap last line of defence.

Across shards or services, in order of preference:

1. **Co-locate.** Shard by a key that keeps counterparties together where the product allows it.
2. **Saga with holds.** Debit A into a pending/hold account, credit B, then release the hold. Each step is idempotent and has a compensating step. The intermediate state is visible, so the product must tolerate "pending".
3. **TCC (try / confirm / cancel).** The same idea with explicit reserve semantics and timeouts.
4. **Distributed SQL** (Spanner, CockroachDB, TiDB, YugabyteDB) gives cross-shard ACID at a latency cost and may remove the need for 2 and 3.

Hot accounts (a platform fee account, a big merchant) serialise every transaction that touches them. Batch their entries, or split them into sub-accounts that are summed periodically.

### Reconciliation

Assume every mechanism above will eventually miss something.

- Daily (or more often): match our captured payments against PSP settlement reports and bank statements by PSP reference, amount, and currency.
- Classify mismatches: missing on our side, missing on theirs, amount differs, duplicate. Auto-resolve the known patterns (timing differences), queue the rest for a human.
- Run internal reconciliation too: payment DB versus ledger, and stored balances versus the sum of entries.
- Alert on the unreconciled amount and its age, not only on the count.

## Failure modes

| What fails | Effect | Mitigation |
|---|---|---|
| PSP call times out | Unknown whether the customer was charged | Unknown state, status query with the same key, webhook as second source |
| Webhook lost, duplicated, or out of order | Payment stuck or processed twice | Store raw event, dedupe on event ID, guarded transitions, polling fallback |
| Crash between DB commit and event publish | Ledger never hears about the payment | Transactional outbox, relay publishes at-least-once, consumers idempotent |
| Ledger consumer lags | Balances stale | Monitor lag, show "pending", never authorise spending from a stale balance |
| PSP outage | No pay-ins | Second PSP behind the adapter with routing rules, circuit breaker, queue non-urgent payouts |
| Double submit by user | Two charges | Idempotency key per intent, disable the button, server-side dedupe regardless |
| Bad deploy writes wrong amounts | Corrupt books | Append-only ledger makes it reversible, reconciliation detects it, zero-sum invariant checker |

## Review checklist

- [ ] Every mutating endpoint and every outbound PSP call carries an idempotency key, and the dedupe record is written in the same transaction as the effect.
- [ ] Timeouts map to an unknown state with a resolver, not to failure.
- [ ] Money is integer minor units with a currency. No floats anywhere, including analytics exports.
- [ ] Ledger is append-only and double-entry, with an automated zero-sum check.
- [ ] Cross-service updates use an outbox or saga. No dual writes ("write DB, then publish") without one.
- [ ] Webhook handler verifies signatures, dedupes, and tolerates reordering.
- [ ] Reconciliation exists against external reports, with an owner for exceptions.
- [ ] Card data never touches our servers, or the PCI scope is explicitly accepted.
- [ ] Balance checks and debits happen atomically (row lock or conditional update), with ordering to prevent deadlock.
- [ ] Refunds and chargebacks are modelled as first-class flows, not as "set status = refunded".

**Red flags:** floats for money; "exactly-once delivery" claimed without idempotent consumers; retrying a timed-out charge with a new key; balances updated without ledger entries; deleting or editing ledger rows; treating the PSP's synchronous response as final without webhooks or reconciliation; sharding the ledger before measuring that one node is not enough.

## Related

- `patterns-data-consistency.md`: outbox, saga, TCC, CDC, isolation levels.
- `patterns-reliability.md`: timeouts, retries with backoff, circuit breakers.
- `chapter-07-design-unique-id-generator.md`: ID schemes for payment and entry IDs.
- `case-reservation-and-flash-sale.md`: holding inventory while payment completes.
