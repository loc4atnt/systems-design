# Case: IoT Telemetry Ingestion and Device Management

Fleets of devices (sensors, meters, vehicles, appliances, industrial gateways) that send telemetry upstream and receive commands, configuration, and firmware downstream. Covers protocols, broker scaling, device identity, the ingestion pipeline, time-series storage, commands to offline devices, OTA updates, and reconnect storms.

**Contents:** When this applies · Scope questions · Scale sketch · Architecture · Key decisions · Deep dives (connections and protocol, identity and auth, pipeline and device shadow, time and late data, OTA rollout, reconnect storms) · Failure modes · Review checklist · Related

---

## When this applies

Use it when many devices you do not fully control hold long-lived connections or report on a schedule, the data is time-stamped measurements, and you also need to reach devices that may be asleep, offline, or on poor networks.

What makes this different from a web backend: the clients are firmware that is hard to change once shipped, they live for 5 to 15 years, their clocks and networks are unreliable, and they all react to the same event (an outage, a midnight timer) at the same moment. Decisions baked into firmware on day one, such as backoff behaviour, identity, and the update mechanism, are the ones you cannot fix later.

**The smaller version.** Below roughly 50,000 devices and a few thousand messages per second, one MQTT broker node (Mosquitto, EMQX, HiveMQ, or a managed IoT service) plus one PostgreSQL with TimescaleDB and a replica handles ingestion, latest state, and history. A managed service also removes most of the broker and connection-scaling work at almost any size, at a per-message price. At that scale, skip the separate stream and broker cluster. Everything about device identity, QoS semantics, device clocks, commands with expiry, OTA staging and rollback, and jittered reconnect backoff applies fully regardless of size. A fleet of 5,000 devices can still take down a small backend with a synchronised reconnect.

## Scope questions that change the design

1. How many devices, how often do they report, and how big is a message? Is reporting periodic, event-driven, or both?
2. What hardware and network: mains-powered gateway on Ethernet, battery sensor on NB-IoT or LoRaWAN, phone-class device on cellular? This decides the protocol and whether a connection can stay open.
3. Do we need downlink (commands, config) and how fast? Seconds for "unlock", hours for "change reporting interval"?
4. What happens when a device is offline for hours or days? Does it buffer locally, and how much?
5. Does the device have a secure element or TPM, and who provisions identities at manufacturing?
6. Single tenant, or a platform serving many customers with their own devices and data isolation?
7. Retention and resolution: raw data for how long, aggregates for how long, any regulatory retention (metering, medical)?
8. What is the cost of a lost reading versus a duplicate? Billing meters care about both. Temperature trends care about neither.

## Scale sketch

Assume 5 million devices, each sending a 200-byte message with about 10 metrics every 30 seconds over MQTT with TLS.

- Messages: 5,000,000 / 30 = about 167,000 messages per second, about 33 MB/s of payload before protocol and TLS overhead.
- Per day: 167,000 x 86,400 = about 14.4 billion messages, about 2.9 TB of raw payload. Time-series stores often compress telemetry 5 to 10x, so about 300 to 600 GB a day stored. Raw retention of 30 days is roughly 9 to 18 TB.
- Downsampled: hourly aggregates (min, max, avg, count) per metric cut the row count by about 120x versus 30-second data. Keep raw 30 to 90 days, hourly for years.
- Connections: 5 million concurrent. Per-connection memory varies widely by broker and TLS settings. If it is 20 to 50 KB, that is 100 to 250 GB of RAM across the cluster. If a node holds 200,000 to 1,000,000 connections (measure your broker, vendor numbers vary), that is about 5 to 25 broker nodes plus headroom for losing one.
- Keepalives: a 60-second keepalive means 5,000,000 / 60 = about 83,000 pings per second even when nobody sends data. Longer keepalives save battery and load but detect dead connections later, and NAT and carrier idle timeouts set an upper bound.
- Reconnect storm: if all 5 million reconnect within 30 seconds, that is about 167,000 TLS handshakes per second. At an assumed 1 to 2 ms of CPU per full handshake, that is 167 to 333 cores just for handshakes, before auth lookups and session restore. Spread over 10 minutes with jitter, it drops to about 8,300 per second, around 10 to 20 cores. This is why backoff with jitter is a capacity decision.

## Architecture

```
Devices / edge gateways
   │ MQTT over TLS (mutual TLS or token)          ▲ commands, config, OTA notices
   ▼                                              │
Load balancer (TCP, connection rate limits) ──> Broker cluster (sessions, topic ACLs)
                                                  │            ▲
                                                  ▼            │
                                    Stream (partitioned by device_id)   Command service ──> Command store (TTL)
                                                  │
              ┌──────────────────┬────────────────┼─────────────────┬────────────────────┐
              ▼                  ▼                ▼                 ▼                    ▼
       Time-series writer   Shadow updater   Rules / alerting   Cold archive        Fleet analytics
       (batched inserts)    (latest state)   (stream proc.)     (object storage)
              │                  │
              ▼                  ▼
       Time-series store    Shadow store (KV, per device: reported, desired, version)

Device registry + identity (CA, certs, revocation)        OTA service ──> CDN (signed firmware images)
```

| Component | Role | Notes |
|---|---|---|
| Load balancer | Spreads long-lived TCP connections, limits connection rate | TLS can terminate here or at the broker. Mutual TLS identity must reach the broker either way. |
| Broker cluster | Holds connections and sessions, routes by topic, enforces ACLs | Not a durable store. Hand data to the stream quickly. |
| Stream | Durable buffer between broker and consumers | Partition by device ID to keep per-device order. Absorbs consumer slowdowns. |
| Time-series writer | Batches inserts, handles late data | Batches of thousands of rows, not one insert per message |
| Shadow store | Latest reported state and desired state per device | Answers "what is the device doing now" without scanning history |
| Command service | Accepts commands, queues for offline devices, tracks acks | Every command has an ID, an expiry, and a result |
| Device registry | Identity, ownership, tenant, firmware version, cert status | Source of truth for who a device is and what it may do |
| OTA service | Rollout campaigns, cohorts, health gates | Images served from a CDN or object storage, never through the broker |

## Key decisions

| Decision | Options | Choose |
|---|---|---|
| Device protocol | MQTT vs. HTTP vs. CoAP (often via LwM2M) | MQTT for devices that can keep a TCP connection and need downlink. HTTP for infrequent reporters with spare power, or when proxies block anything else. CoAP over UDP for constrained, battery devices on low-power networks. |
| MQTT version | 3.1.1 vs. 5 | MQTT 5 for new fleets: session and message expiry, reason codes, shared subscriptions, flow control. Many old devices only speak 3.1.1, so brokers must support both. |
| Broker | Self-hosted cluster vs. managed IoT service | Managed until the per-message cost or a feature gap justifies running your own. Self-hosted connection scaling is real operational work. |
| Device auth | Per-device X.509 cert vs. per-device token vs. shared fleet secret | Per-device cert with the key in a secure element when hardware allows. Short-lived tokens signed by a device key otherwise. Never a shared fleet secret. |
| QoS for telemetry | 0 vs. 1 vs. 2 | QoS 1 plus idempotent writes for data that matters. QoS 0 for high-rate samples where the next one replaces a lost one. Avoid relying on QoS 2. |
| Latest state | Query the time-series store vs. separate shadow | Separate shadow in a key-value store, updated by the pipeline |
| Time-series store | Time-series DB (TimescaleDB, InfluxDB) vs. columnar (ClickHouse) vs. wide-column (Cassandra, ScyllaDB, Bigtable) | Time-series DB up to moderate cardinality. Columnar for heavy analytics over many devices. Wide-column keyed by `(device_id, time bucket)` for very high write rates with per-device reads. |
| Commands to offline devices | Broker persistent session vs. retained message vs. shadow desired state vs. command queue in DB | Desired state for configuration (convergent). A command store with expiry for one-off actions. Broker sessions only as a short-term buffer. |
| Firmware delivery | Through the broker vs. CDN download with signed manifest | CDN with a signed manifest, notified over MQTT |

## Deep dives

### Connections, protocol, and QoS

- An idle MQTT connection costs memory (socket buffers, TLS state, session) and periodic keepalives, not CPU. Size brokers by connections and memory first, by message rate second. Tune OS limits for file descriptors and ephemeral ports. Spread connections across nodes and plan for one node's connections to land on the rest when it fails.
- Topic design: `{tenant}/{device_id}/telemetry`, `{tenant}/{device_id}/cmd`, `{tenant}/{device_id}/cmd/result`. The broker ACL lets a device publish and subscribe only under its own ID. Wildcard subscriptions are for backend consumers, ideally through shared subscriptions or a bridge to the stream, not thousands of backend clients.
- **What QoS really guarantees.** QoS levels apply to one hop: device to broker, or broker to subscriber. QoS 0 is fire and forget. QoS 1 is at least once on that hop, so duplicates happen whenever an ack is lost. QoS 2 is exactly once on that hop only, costs a four-packet exchange, and is not supported by some managed brokers. None of them covers broker to stream to database. End-to-end correctness needs a message ID (device ID plus boot ID plus sequence number) and idempotent writes downstream.
- QoS 1 is only as strong as the device's outbound queue. If the queue lives in RAM and the device reboots, unacked messages are gone. Devices that must not lose data persist the queue to flash.
- Use last will messages and connect or disconnect events to drive presence, but debounce them. Flapping cellular links produce bursts of offline and online events.

### Device identity and auth

- Provision a unique identity per device at manufacturing: a key pair generated inside a secure element, with a certificate signed by your device CA. If the factory cannot do that, use a bootstrap credential that can only call a provisioning endpoint, which issues the real per-device certificate on first connect.
- The broker derives the device ID from the certificate subject or token claims, never from the client-supplied client ID. Otherwise one compromised device can impersonate others.
- Plan rotation before launch. Device certificates expire, and so do intermediate and root CAs. Devices must be able to fetch and install a new certificate (and new trust anchors) over the air well before expiry. A fleet whose CA expires with no rotation path is a fleet that goes dark on a known date.
- Revocation: keep a deny list in the registry that the broker checks at connect time, and disconnect revoked devices that are already connected. Classic certificate revocation lists and OCSP do not suit constrained devices or brokers handling millions of connects.
- Tokens: if devices use JWTs signed by a device key, keep them short-lived (minutes to an hour) and refresh on reconnect.

### Pipeline, device shadow, and storage

- The broker publishes to a stream as fast as possible. Consumers scale independently and can replay after a bug. When the stream is slow, prefer dropping QoS 0 telemetry over letting broker memory fill and disconnect everyone.
- The time-series writer batches. Partition storage by time (daily or hourly chunks) and by device or tenant inside. Retention is then dropping old partitions, which is cheap, instead of running `DELETE`, which is not.
- Cardinality matters more than volume. 5 million devices x 10 metrics is 50 million series. Stores that keep a per-series index in memory struggle with that, which is why monitoring systems like Prometheus are the wrong place for device telemetry. Columnar and wide-column stores handle high cardinality better.
- Downsample with continuous or scheduled aggregates (min, max, avg, count, last per interval). Keep count so averages can be re-aggregated correctly. Dashboards and long-range queries read aggregates, never raw rows.
- **Device shadow (twin).** One record per device with `reported` (what the device last said), `desired` (what the backend wants), `version`, and timestamps. The backend writes `desired`. The device gets the delta on connect and reports back. Apply a reported update only if its sequence is newer than the stored one, so a delayed message cannot roll state backwards.

### Device time, ordering, and late data

- Device clocks are wrong in predictable ways. Devices without a battery-backed clock boot at 1970 or at the firmware build date. Clocks drift by seconds a day. Some report local time with no timezone.
- Store both `device_time` and `ingest_time`. If `device_time` falls outside a plausible window (for example, earlier than the device's maximum buffering period before ingest, or more than a few minutes in the future), flag it and fall back to ingest time or a computed offset.
- Send server time to the device in an application message right after it connects, so it can correct its clock. Order a device's messages by `(boot_id, sequence)`, which does not depend on the clock at all.
- Late data is normal. A device offline for six hours uploads six hours of buffered readings at once. Writes must land in old time partitions, and aggregates for those windows must be recomputed. Stream jobs need a watermark with allowed lateness, plus a batch correction job for anything later than that. Some stores make writes into old, compressed partitions expensive, so check this before choosing one.

### OTA firmware rollout

- Sign images with a key kept in an HSM. The device verifies the signature and version before installing. Serve images from a CDN and notify devices with a small signed manifest over MQTT.
- Use A/B partitions (or a recovery partition). The device installs to the inactive slot, boots it, and must pass a health check (connects, reports, core functions work) within a few minutes, or the bootloader reverts automatically. Power loss mid-download must never brick the device.
- Stage the rollout: internal devices, then about 1 percent, 10 percent, 50 percent, 100 percent. Make each cohort diverse across hardware revision, region, carrier, and tenant. Gate each step on metrics compared with the previous firmware: reconnect rate, crash and reboot count, battery drain, error reports. Pause automatically when a gate fails.
- Rate-limit downloads so a campaign does not saturate cellular links or the CDN budget. Use delta updates when bandwidth is expensive.
- Anti-rollback: block downgrades below a security floor to stop attackers installing old vulnerable firmware, while still allowing rollback to the last good version above that floor.

### Reconnect storms

A broker restart, a load balancer change, a carrier outage, or a cloud region failover disconnects a large share of the fleet. When it recovers, every device reconnects at once, and each one also restores its session, syncs its shadow, and uploads buffered data.

- Device side, shipped from day one: exponential backoff with full jitter (wait a random time between 0 and min(cap, base x 2^attempt)), a cap of several minutes, and random jitter on scheduled reports too. Without it in the first firmware, you need a connection to fix it.
- Server side: limit new connections per second at the load balancer or broker and reject the excess quickly (MQTT 5 reason codes such as "server busy" or "quota exceeded") instead of accepting and timing out. Enable TLS session resumption so returning devices skip the full handshake. Cache auth decisions.
- Stagger the follow-up load: buffered uploads at a limited rate, shadow sync on demand, low-priority telemetry after high-priority alarms.
- Avoid self-inflicted storms: rolling broker restarts that drain a node slowly, never all at once, and no fleet-wide timers aligned to the same wall-clock minute.

## Failure modes

| What fails | Effect | Mitigation |
|---|---|---|
| Broker node dies | Its connections reconnect to the others at once | Headroom of at least one node, connection rate limits, jittered device backoff |
| Stream or TSDB slow | Broker memory fills, devices disconnected | Stream as buffer, shed QoS 0, alert on consumer lag |
| Duplicate messages (QoS 1 retries) | Double-counted meter readings | Message ID per device and sequence, idempotent upserts |
| Device clock reset | Data stored in 1970 or the future | Plausibility window, ingest-time fallback, sequence-based ordering |
| Offline device gets stale command | "Unlock" executed days later | Expiry on every command, desired state for config, ack tracking |
| Bad firmware release | Devices crash, drain battery, or go offline | Staged rollout with automatic gates, A/B partitions, health-check revert |
| Certificate or CA expiry | Large share of the fleet cannot connect | Rotation over the air well before expiry, expiry monitoring per cohort |
| Leaked device credential | Impersonation of that device | Per-device identity, ACLs bound to identity, deny list |
| Noisy tenant | Other tenants' ingestion slows | Per-tenant quotas on connections, messages, and bytes, separate cells for large tenants |
| Long offline period | Buffered data floods in on reconnect | Bounded edge buffer, prioritised and rate-limited upload, late-data handling |

## Review checklist

- [ ] Every device has a unique identity, and the broker binds topic permissions to that identity, not to a client-supplied ID.
- [ ] Certificate and CA rotation work over the air, with expiry dates monitored.
- [ ] Firmware has exponential backoff with full jitter on reconnect and jitter on scheduled reporting.
- [ ] End-to-end deduplication exists (device ID, boot ID, sequence), independent of MQTT QoS.
- [ ] The broker hands data to a durable stream. It is not the system of record.
- [ ] Both device time and ingest time are stored, with a plausibility check on device time.
- [ ] Late and out-of-order data land correctly, and affected aggregates are recomputed.
- [ ] Retention drops time partitions, and dashboards read downsampled data.
- [ ] Commands carry an ID, an expiry, and a result. Configuration uses desired state.
- [ ] OTA is signed, staged with metric gates, and uses A/B partitions with automatic revert.
- [ ] Multi-tenant quotas and data isolation (topic namespace, partition key, access control) are explicit.
- [ ] Edge gateways buffer to disk with a size bound and upload with priority and rate limits.

**Red flags:** one shared secret across the fleet; reconnect logic with a fixed retry interval; "QoS 2 gives us exactly once" for the whole pipeline; storing telemetry in the broker or querying latest state by scanning history; trusting device timestamps blindly; firmware pushed to the whole fleet at once or without a rollback path; deleting old rows instead of dropping partitions; no expiry on queued commands; using a metrics monitoring system as the per-device telemetry store.

## Related

- `case-distributed-message-queue.md`: the stream between broker and consumers.
- `case-metrics-monitoring-alerting.md`: time-series storage, downsampling, and alerting rules.
- `case-realtime-event-aggregation.md`: windowed aggregation with watermarks and late data.
- `patterns-reliability.md`: backoff with jitter, load shedding, admission control.
- `chapter-04-design-rate-limiter.md`: per-device and per-tenant quotas.
- `case-object-storage.md`: firmware images and cold telemetry archives.
- `case-job-scheduler-and-workflow.md`: orchestrating staged rollout campaigns.
- `chapter-12-design-chat-system.md`: holding many long-lived connections.
