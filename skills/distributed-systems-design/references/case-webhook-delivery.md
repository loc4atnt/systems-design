# Case: Webhook Delivery

A platform sending outbound HTTP callbacks to customer-supplied endpoints when something happens: payment succeeded, order shipped, build finished. Covers the delivery pipeline, retries, per-endpoint isolation, signing, calling untrusted URLs safely, payload design, and the tools customers need. Ends with how to receive webhooks well.

**Contents:** When this applies · Scope questions · Scale sketch · Architecture · Key decisions · Deep dives (delivery contract, retries and isolation, signing, SSRF, delivery log and receiving) · Failure modes · Review checklist · Related

---

## When this applies

Use it when your system pushes events to endpoints you do not control, and customers build automation on them. The receivers are slow, flaky, misconfigured, sometimes malicious, and every one of them is your problem when deliveries back up.

**The smaller version.** A deliveries table in PostgreSQL, filled in the same transaction as the event, and one worker process that polls it with `FOR UPDATE SKIP LOCKED` and makes HTTP calls with a short timeout, carries a platform up to a few million deliveries a day (a few million / 86,400 is a few dozen per second) and a few thousand endpoints. Signing, SSRF protection, stable event IDs, the retry schedule, the delivery log, and the receiving-side advice all apply from the first endpoint. Per-endpoint isolation applies earlier than people expect: one endpoint that hangs for 30 seconds per call can occupy a small worker pool on its own, so add timeouts and a per-endpoint in-flight cap even at this size. The separate fan-out tier, per-endpoint queues, and an egress proxy fleet come later.

## Scope questions that change the design

1. How many events, event types, and subscribed endpoints? What is the average and worst fan-out per event?
2. What delivery latency do customers expect: seconds or minutes? Is anything time-critical?
3. Do customers expect ordering? For which objects?
4. How sensitive is the payload (PII, financial data)? Can it be thin, with details fetched by authenticated API?
5. Who are the receivers: developers on serverless platforms, or enterprises behind firewalls that need fixed source IPs and mTLS?
6. How long must we retry, and how long do we keep events for replay?
7. Data residency: must deliveries leave from a specific region?

## Scale sketch

Assume 20 million events a day, average fan-out 1.5 endpoints, peak 5x average, healthy endpoint latency 200 ms, timeout 10 seconds, 5 percent of endpoints down at any moment.

- Deliveries: 20,000,000 × 1.5 = 30 million a day ≈ 350 per second, peak about 1,750.
- Connections for healthy traffic (in-flight = rate × latency): 1,750 × 0.2 s = 350 concurrent requests.
- Connections wasted on dead endpoints: 5 percent of 1,750 ≈ 88 per second, each held for the full 10 s timeout = about 880 concurrent requests. Dead endpoints consume 2.5x the capacity of all healthy ones. This is why per-endpoint isolation and circuit breakers are the core of the design, not an optimisation.
- Retries: if each failing delivery is tried about 15 times before giving up, failing traffic would add 88 × 15 ≈ 1,300 attempts per second, more than first attempts at average load. Circuit breakers that pause dead endpoints remove most of this.
- Log storage: about 1.3 attempts per delivery × 30 million ≈ 40 million attempt rows a day. At about 1 KB each (headers, status, timing, truncated response) that is about 40 GB a day, 1.2 TB for 30 days of retention. Store each event payload once, reference it from attempts, and cap stored response bodies.

## Architecture

```
Product services ──(same txn)──> Outbox ──> Event bus
                                               │
                                               ▼
                                 Fan-out: match subscriptions (endpoint, event types)
                                               │  one delivery per (event, endpoint)
                                               ▼
                                 Delivery store, keyed by endpoint (due time, attempt, state)
                                               │
                                 Dispatcher: due retries, per-endpoint caps, breaker state
                                               │
                                               ▼
                                 Delivery workers ──> Egress proxy (SSRF filter, fixed IPs) ──> Customer endpoints
                                               │
                                               ▼
                                 Delivery log ──> Dashboard / API: logs, replay, test send, events list
```

| Component | Role | Notes |
|---|---|---|
| Outbox | Records the event in the same transaction as the business change | No event lost between commit and publish |
| Fan-out | Expands one event into one delivery per matching endpoint | Reads a cached subscription table; idempotent on `(event_id, endpoint_id)` |
| Delivery store | Pending deliveries grouped by endpoint with next attempt time | The unit of isolation is the endpoint |
| Dispatcher | Picks endpoints with due work, respects caps, rate limits, and breakers | Prevents one endpoint from consuming the worker pool |
| Delivery workers | Sign, send, record result, schedule retry | Short timeouts, no redirects, bounded response reads |
| Egress proxy | Enforces destination rules and gives stable source IPs | Defence in depth for SSRF; customers can allowlist the IPs |
| Delivery log and tools | Per-attempt record, replay, test send, events API | Turns support tickets into self-service |

## Key decisions

| Decision | Options | Choose |
|---|---|---|
| Payload | Thin (ID and type) vs. fat (full object snapshot) | Snapshot plus ID for convenience, and tell receivers to fetch current state when order or freshness matters. Thin for sensitive data. |
| Queue topology | One shared queue vs. per-endpoint queues or caps | Shared store keyed by endpoint with a per-endpoint in-flight cap. Per-endpoint queues for the largest customers. |
| Ordering | None vs. per-object sequence vs. strict FIFO per endpoint | No ordering guarantee, with a sequence number. Strict FIFO blocks everything behind one failure. |
| Signing | HMAC shared secret vs. asymmetric signature | HMAC with timestamp by default. Asymmetric when receivers should not hold a secret that could forge events. |
| Retry horizon | Minutes vs. hours to days | About 1 to 3 days with exponential backoff, then disable and notify. |
| Egress | Direct from workers vs. through an egress proxy | Proxy or locked-down network segment once you have untrusted customers. |

## Deep dives

### The delivery contract: IDs, ordering, payload

- **At-least-once.** A delivery can succeed and the response can be lost, so the same event will arrive twice. Each event has a stable ID that never changes across retries or manual replays. Receivers dedupe on it. Send a separate attempt ID or attempt number for debugging.
- **Ordering is not guaranteed.** Parallel workers and retries reorder events: `invoice.paid` can arrive before `invoice.created`. Include `created_at` and, per object, a monotonically increasing sequence or version so receivers can discard stale updates. Say plainly in the docs that receivers should fetch the current state from the API when order matters.
- **Strict ordering**, if a customer truly needs it, means one in-flight delivery per ordering key and head-of-line blocking: one failing event stops everything behind it. Offer it per object, not per endpoint, and only on request.
- **Thin versus fat.** A thin event (`id`, `type`, `created_at`, object ID) is small, never stale, and exposes no data if leaked, but costs the receiver an API call. A fat event (full object snapshot at event time) is convenient but can be stale on arrival, is larger, and spreads PII into logs on both sides. Many platforms send the snapshot and recommend fetching when it matters.
- **Versioning.** Pin each endpoint (or account) to the payload version in force when it was created, and make upgrades opt-in. Additive fields are allowed without a version bump; document that receivers must ignore unknown fields. Never change the meaning of an existing field in place.

### Retries, timeouts, and per-endpoint isolation

- **Success** is any 2xx within the timeout. Read and discard at most a small response body (tens of KB).
- **Timeouts.** Connect timeout of a few seconds, total timeout in the 5 to 30 second range. Shorter is kinder to your capacity; tell receivers to ack fast and process asynchronously.
- **What to retry.** Connection errors, timeouts, 429 (honour `Retry-After` within limits), and 5xx. For other 4xx, retrying usually wastes effort, but receivers misconfigure briefly during deploys, so many platforms retry every non-2xx. Pick one rule and document it. Treat 410 Gone as "disable this endpoint".
- **Schedule.** Exponential backoff with jitter over hours to days, for example: 30 s, 2 min, 10 min, 30 min, 1 h, 2 h, 4 h, then every 6 to 8 h until about 3 days have passed. Randomise each delay by about ±20 percent so a recovered endpoint is not hit by every pending retry at once.
- **Per-endpoint caps.** The dispatcher allows at most N concurrent requests per endpoint (often 5 to 20, customer-adjustable) and an optional rate limit per second. A slow endpoint then backs up only its own deliveries.
- **Circuit breaker.** After a run of consecutive failures (for example 10, or an error rate above a threshold over a few minutes), open the breaker for that endpoint: stop sending, keep accumulating deliveries, and send a single probe periodically. Close it on success and drain the backlog at the capped rate.
- **Quarantine lane.** Route endpoints with high latency or error rates to a separate, smaller worker pool so they cannot degrade healthy delivery latency.
- **Disable and notify.** After failing continuously for the retry horizon, disable the endpoint, email the owner and show it in the dashboard, and keep its undelivered events for the replay window. Warn before disabling, for example after 24 hours of failure.

### Signing payloads and rotating secrets

- **HMAC with timestamp.** Compute `HMAC-SHA256(secret, timestamp + "." + raw_body)` and send the timestamp, event ID, and signature in headers. The receiver recomputes over the raw bytes, compares in constant time, and rejects timestamps older than a tolerance (commonly 5 minutes) to block replay. Event-ID dedupe covers replays inside the window. The Standard Webhooks specification describes a header layout along these lines and is a reasonable default if you have no house style.
- **Per-endpoint secrets.** Generate a high-entropy secret per endpoint, show it once (or let the owner reveal it with re-authentication), and store it encrypted.
- **Rotation with overlap.** On rotation, keep the old secret valid for a window (for example 24 hours) and send one signature per active secret in the header, so receivers can switch at their own pace. Allow immediate revocation when a secret leaks.
- **Asymmetric option.** Sign with a private key (Ed25519 is a common choice) and publish the public keys with key IDs. Receivers can verify but cannot forge, there is no per-endpoint secret to leak, and rotation is publishing a new key. The cost is larger signatures and less familiar verification code for receivers.
- **Never** sign a re-serialised body. Sign exactly the bytes you send.

### Calling customer-supplied URLs safely (SSRF)

A webhook URL is an instruction from an untrusted party to make your servers send an HTTP request. Without controls it reaches your internal services and cloud metadata endpoints.

- **Block destinations** after DNS resolution, not by string matching on the URL: loopback (127.0.0.0/8, ::1), private ranges (10.0.0.0/8, 172.16.0.0/12, 192.168.0.0/16, fc00::/7), link-local (169.254.0.0/16, which includes the common cloud metadata address 169.254.169.254, and fe80::/10), carrier-grade NAT (100.64.0.0/10), 0.0.0.0/8, multicast and reserved ranges, and IPv4-mapped IPv6 forms of all of these. Also block your own public ranges and internal hostnames.
- **Resolve, validate, then connect to the validated IP.** Pin the connection to the address you checked, sending the original hostname for TLS SNI and the `Host` header. Re-resolving at connect time allows DNS rebinding: the name resolves to a public IP during the check and a private one during the request.
- **Redirects.** Do not follow them, or re-validate every hop with the same rules. Treating 3xx as failure is the simplest safe choice.
- **Restrict scheme and port.** HTTPS only in production, port 443 or a small allowlist.
- **Validate at registration and at every delivery.** DNS records change after registration.
- **Defence in depth.** Run workers in a network segment with no route to internal services, or send through an egress proxy that enforces the same rules (Stripe's open-source Smokescreen is one example). The proxy also gives fixed source IPs for customers to allowlist.
- **Use a real IP parser.** Hand-written checks miss decimal, octal, and shortened IPv4 notations.
- **Treat responses as untrusted.** Cap the bytes read, and escape anything shown in the dashboard.

### Delivery log, replay, and receiving webhooks well

**Sender tooling.** Most webhook support load is "did you send it, and what did my server say?" Answer it with:

- A per-attempt log: timestamp, endpoint, event ID, request headers, response status, latency, error class, truncated response body.
- Manual resend of one delivery and bulk replay of a time range after a customer outage, both reusing the original event ID.
- A test-send button that delivers a sample event of any type to a chosen endpoint, marked as a test.
- An events list API with a cursor ("events since X"), so receivers can reconcile anything they missed. This is the real fallback for at-least-once delivery that sometimes gives up.
- Rate limits toward receivers that customers can see and adjust, so a backlog drain does not overwhelm a recovering endpoint.

**Receiving side.** When your system consumes someone else's webhooks:

1. Verify the signature against the raw body before parsing, with a timestamp tolerance.
2. Store the raw event in an inbox table with a unique constraint on the provider's event ID. A duplicate insert means "already have it": return 2xx.
3. Return 2xx within a second or two. Do the work asynchronously from the inbox through a job queue.
4. Tolerate reordering: on each event, fetch the current object from the provider's API, or apply only if the version is newer than what you hold.
5. Reconcile periodically using the provider's events or list API, because senders eventually give up.

## Failure modes

| What fails | Effect | Mitigation |
|---|---|---|
| Customer endpoint hangs or is down | Worker pool consumed, everyone's deliveries delayed | Short timeouts, per-endpoint caps, circuit breaker, quarantine lane |
| Crash between commit and publish | Event never delivered | Transactional outbox, idempotent fan-out |
| Response lost after receiver processed it | Duplicate delivery | Stable event ID; receivers dedupe |
| Retries reorder events | Receiver applies stale state | Sequence or version per object; fetch current state |
| Endpoint recovers after long outage | Thundering backlog overwhelms it | Capped drain rate, jitter on retries |
| Malicious URL points inside the network | SSRF to internal services or metadata | Resolve-validate-pin, no redirects, egress proxy, isolated segment |
| Secret leaked | Forged events accepted by receiver | Rotation with overlap, immediate revocation, asymmetric option |
| Endpoint failing for days | Unbounded retries and storage | Disable after horizon, notify owner, events API for catch-up |

## Review checklist

- [ ] Events are written through an outbox; fan-out is idempotent per `(event_id, endpoint_id)`.
- [ ] Every event has a stable ID reused across retries and replays; docs tell receivers to dedupe and not rely on order.
- [ ] Retries use exponential backoff with jitter over a defined horizon, then disable and notify.
- [ ] One endpoint cannot consume more than its share of workers: timeouts, per-endpoint caps, circuit breaker.
- [ ] Payloads are signed over the raw body with a timestamp; secrets rotate with an overlap window.
- [ ] Outbound requests resolve, validate, and pin IPs, refuse private and metadata ranges, and do not follow redirects.
- [ ] Payload versions are pinned per endpoint, and changes are additive or opt-in.
- [ ] Customers have a delivery log, resend, bulk replay, test send, and an events list API.
- [ ] Metrics per endpoint: success rate, latency, backlog, oldest pending delivery, breaker state.
- [ ] As a receiver: verify, store raw, ack fast, process async, dedupe, reconcile.

**Red flags:** delivering inline in the request that created the event; one shared FIFO where a dead endpoint blocks others; no timeout or a 60-second one; following redirects from customer URLs; checking the URL string for "localhost" and calling that SSRF protection; a new event ID on every retry; promising ordered delivery; signing a re-serialised JSON body; a receiver that does all its processing before returning 200.

## Related

- `chapter-10-design-notification-system.md`: fan-out, retries, and delivery tracking for other channels.
- `case-job-scheduler-and-workflow.md`: leases, retries, dead letters, per-tenant fairness.
- `patterns-reliability.md`: timeouts, backoff with jitter, circuit breakers, bulkheads.
- `patterns-data-consistency.md`: transactional outbox, idempotent consumers.
- `chapter-04-design-rate-limiter.md`: rate limits toward receivers.
- `case-payment-and-ledger.md`: receiving PSP webhooks safely.
