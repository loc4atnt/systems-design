# Case: Distributed Message Queue / Event Log

Moving messages between producers and consumers through a durable, replicated broker. Covers replayable partitioned logs (Kafka, Redpanda, Pulsar, NATS JetStream streams) and per-message-ack queues (RabbitMQ, SQS, JetStream work queues), and how to configure and use either one correctly.

**Contents:** When this applies · Scope questions · Scale sketch · Architecture · Key decisions · Deep dives (replication and durability, delivery semantics, partitioning, consumers and failure handling, retention and schemas) · Failure modes · Review checklist · Related

---

## When this applies

Use it when services need to hand work or events to each other asynchronously, when several independent consumers need the same stream, or when a burst must be absorbed without overloading downstream systems.

**Buy, do not build.** Almost nobody should write a broker. Replication, leader election, log segment management, and consumer coordination take years to get right, and mature open-source and managed options exist. The design knowledge here is for choosing one, sizing it, configuring durability, and writing producers and consumers that behave under failure. Build only if the broker itself is your product.

**The smaller version.** Below a few hundred to low thousands of jobs per second, with one or two consumer types, a jobs table in the PostgreSQL you already run is enough. Workers claim rows with `SELECT ... FOR UPDATE SKIP LOCKED LIMIT n`, set `locked_until`, and delete or mark done on success. You get transactional enqueue with your business write for free, which is the hardest thing to get from a separate broker. A managed queue (SQS, Cloud Tasks) is the next step and needs no operations. Everything below about idempotent consumers, retries with backoff, poison messages, dead-letter handling, and visibility timeouts applies unchanged to the table. Partitions, replication settings, and consumer group rebalancing only matter once you run a real broker.

## Scope questions that change the design

1. Does each message represent work to be done once (a task), or a fact that several consumers read independently (an event)? This decides queue versus log.
2. Do consumers need to replay history (rebuild a projection, backfill a new service, reprocess after a bug)? How far back?
3. What ordering is required, and over what scope: global, per entity, or none? Global ordering caps you at one partition.
4. What is the cost of a lost message versus a duplicate versus a delayed one? This sets acks, replication, and consumer idempotency.
5. Throughput and message size, average and peak? Large payloads (over about 1 MB) belong in object storage with a pointer in the message.
6. How many consumer groups, and how fast is the slowest one? Its lag sets retention and disk.
7. Do we need delayed or scheduled delivery, priorities, or per-message TTL? Logs are weak at all three.
8. Single region or multi-region? Cross-region replication is asynchronous in practice and changes the failover story.

## Scale sketch

Assume an event log for 200,000 messages per second average, 3x peak, 1 KB per message, three consumer groups, 7-day retention, replication factor 3.

- Ingress: 200 MB/s average, 600 MB/s peak uncompressed.
- Producer-side batching with lz4 or zstd typically compresses JSON 3 to 5x. Assume 4x: 150 MB/s peak on the wire and on disk.
- Disk writes across the cluster: 150 MB/s x 3 replicas = 450 MB/s at peak. Replication traffic between brokers: 2 x 150 = 300 MB/s.
- Egress: 3 consumer groups x 150 MB/s = 450 MB/s peak. Mostly served from page cache when consumers are caught up. A lagging consumer reads from disk and competes with writes.
- Retention: 50 MB/s average compressed x 86,400 s = 4.3 TB per day. x 7 days = 30 TB. x 3 replicas = 91 TB of disk. With tiered storage keeping one day local: about 13 TB local, the rest in object storage at one copy (the object store does its own redundancy).
- Brokers: if one broker sustains 100 to 200 MB/s of combined replica writes with headroom, 450 MB/s needs 3 to 5 brokers. Plan 6 to 9 so that losing one broker, or a rolling restart, still leaves capacity. Disk and failure headroom decide this, not CPU.
- Partitions: the heaviest consumer handles 2,000 messages per second per instance. 600,000 / 2,000 = 300 instances, so at least 300 partitions for that topic. Round to 384 to leave growth room.

## Architecture

```
Producers ──(batch, compress, idempotent)──> Broker cluster
                                              │  topic T: partitions P0..Pn
                                              │  each partition: leader + followers on other brokers/zones
                                              │
              Controller quorum (Raft) <──────┤  metadata: topics, leaders, ISR, configs
                                              │
                                              ├──> Consumer group A (one partition -> one member)
                                              ├──> Consumer group B (independent offsets)
                                              └──> Tiered storage (object store, old segments)

Schema registry <── producers register / consumers fetch schemas by ID
Retry topics / DLQ <── consumers route failed messages
```

| Component | Role | Notes |
|---|---|---|
| Broker | Stores partition replicas as append-only segment files, serves reads and writes | Leader handles all writes for its partition. Spread leaders evenly |
| Controller quorum | Holds cluster metadata, elects partition leaders | Raft-based in current systems (Kafka KRaft, Redpanda, JetStream). No external coordinator to run |
| Producer client | Batches, compresses, chooses partition by key, retries | Idempotent mode dedupes retries per partition |
| Consumer group | Members share partitions; committed offsets record progress | Parallelism is capped by partition count |
| Schema registry | Stores versioned schemas, enforces compatibility | Messages carry a schema ID, not the schema |
| Tiered storage | Moves closed segments to object storage | Cheap long retention. Old reads are slower |
| Retry topics, DLQ | Hold messages that failed processing | Need an owner, alerts, and a replay tool |

## Key decisions

| Decision | Options | Choose |
|---|---|---|
| Model | Partitioned log vs. per-message-ack queue | Log when several consumers read the same events, replay matters, or per-key order matters. Queue when messages are independent tasks, you want per-message retry and delay, and nobody needs history |
| Product | Kafka / Redpanda vs. Pulsar vs. RabbitMQ vs. NATS JetStream vs. SQS / Pub/Sub | Managed cloud queue if it fits the semantics and you do not want operations. Kafka-compatible for high-throughput event streams. RabbitMQ for routing-heavy task queues. Pulsar when you want compute and storage separated and many topics |
| Producer acks | 0 vs. 1 (leader only) vs. all (in-sync replicas) | `all` with min in-sync 2 of 3 for anything you cannot afford to lose. `1` only for data you can regenerate |
| Unclean leader election | Allow out-of-sync replica to lead vs. stay unavailable | Disallow for business data. Allow only for telemetry where availability beats completeness |
| Ordering scope | Global vs. per key vs. none | Per key. Global order means one partition and one consumer |
| Partition key | Entity ID vs. tenant ID vs. random | The entity whose events must stay ordered. Never a low-cardinality field |
| Delivery | At-most-once vs. at-least-once vs. transactional | At-least-once plus idempotent consumers as the default. Broker transactions only for read-process-write inside the broker |
| Retention | Time / size vs. compaction vs. tiered | Time for event streams. Compaction for "latest value per key" topics. Tiered when replay windows exceed a few days |
| Enqueue with a DB write | Dual write vs. transactional outbox | Outbox. A dual write loses or invents messages on crash |

## Deep dives

### Replication and the durability-latency trade

Each partition has one leader and some followers. Followers fetch from the leader. The set of followers that are caught up within a time bound is the in-sync replica set (ISR).

- `acks=all` means the leader waits for every current ISR member before confirming. Combined with `min.insync.replicas=2` and replication factor 3, a confirmed write survives the loss of any one broker. If the ISR shrinks below 2, producers get errors instead of silent under-replication. That is the right failure.
- `acks=1` confirms once the leader has it. A leader crash before followers fetch loses the write. Latency gain is usually a few milliseconds within one region.
- Unclean leader election lets an out-of-sync replica become leader when all in-sync replicas are gone. The partition comes back, but writes the old leader had confirmed are lost and offsets may be reused. Keep it off for anything that matters.
- Spread replicas across availability zones (rack awareness). Cross-zone replication adds roughly 1 to 3 ms and real money in cloud transfer fees. Follower fetching from the nearest replica can cut consumer cross-zone traffic.
- Some brokers acknowledge after replication to memory and rely on replicas for durability rather than per-message fsync. Raft-based brokers typically fsync before acknowledging. Know which one you run before claiming durability on a correlated failure such as a whole-zone power loss.

### Delivery semantics and what "exactly-once" means

- **At-most-once:** commit the offset, then process. A crash loses the message. Acceptable for metrics you can drop.
- **At-least-once:** process, then commit. A crash between the two redelivers. This is the normal mode, and it means every consumer must tolerate duplicates.
- **"Exactly-once"** is exactly-once *effect*, assembled from three parts:
  1. An idempotent producer: the broker dedupes producer retries using a producer ID and per-partition sequence numbers. This stops duplicates caused by retried sends. It is on by default in recent Kafka clients.
  2. Transactions: a consumer-producer writes its outputs and its consumed offsets atomically, and downstream readers use `read_committed`. This covers read-from-topic, write-to-topic pipelines only.
  3. Idempotent consumers for any external side effect: database upserts keyed by message ID or business key, a processed-IDs table updated in the same transaction as the effect, or conditional writes. Broker transactions cannot cover an email, an HTTP call, or a write to another database.
- Anyone claiming exactly-once delivery to an external system without item 3 is wrong.

### Partitioning, ordering, and hot partitions

Order holds only within a partition. The producer hashes the key to pick a partition, so all events for one key land in one place and are consumed in order by one group member.

- Pick the key that defines the ordering you need (order ID, account ID). If nothing needs ordering, use no key and let the client spread batches.
- Hot partitions come from skewed keys: one tenant producing half the traffic, or a key like `country`. Symptoms are one partition with high lag while others idle. Fixes: a finer key (tenant plus entity), splitting a known hot key into sub-keys when its events do not need total order, or a dedicated topic for the giant tenant.
- Adding partitions changes the key-to-partition mapping for new messages. Per-key order breaks across the change. Over-provision partitions up front instead.
- Sizing: partitions >= max(peak produce rate / per-partition produce rate, peak consume rate / per-consumer rate). Per-partition write rates of roughly 5 to 50 MB/s are common, depending on hardware and message size. Consumer speed is usually the binding constraint.
- Do not go wild. Each partition costs file handles, memory, and leader election time. A few thousand partition replicas per broker is a comfortable range for most deployments. Raft-based controllers raised the cluster-wide ceiling, but per-broker cost remains.

### Consumers, lag, backpressure, and poison messages

- A consumer group assigns each partition to one member. A rebalance happens when members join, leave, or miss heartbeats. Use cooperative or incremental rebalancing so unaffected members keep their partitions, and static membership so a quick restart does not trigger a full shuffle.
- Processing time longer than the poll or session timeout makes the broker think the consumer died. It rebalances, another member reprocesses, and the cycle repeats. Bound batch size and processing time, or hand long work to a separate pool.
- Consumer lag (latest offset minus committed offset, also expressed as seconds behind) is the primary health metric. Alert on lag time and on lag that keeps growing, not on a fixed message count.
- Backpressure: a log absorbs bursts because producers do not wait on consumers. The risk moves to retention: if lag exceeds retention, messages are deleted unread. Size retention to the longest outage you expect to recover from, with margin.
- A poison message (one that always fails) blocks its whole partition in a log. Retry a few times in place with backoff, then publish it to a retry topic with a delay, then to a DLQ, and commit past it. If per-key order matters, park subsequent messages for the same key too, or accept the reorder explicitly.
- Queues handle this natively: a visibility timeout returns unacked messages, and a max-receive count moves them to a DLQ (SQS, RabbitMQ with dead-letter exchanges, JetStream max-deliver).
- Delayed or scheduled messages: SQS has delay up to 15 minutes, Pulsar and some RabbitMQ setups support delivery at a time, and logs generally do not. For delays of hours or days, store the job in a database with a due time and enqueue when due.

### Retention, compaction, tiered storage, and schemas

- Time or size retention deletes whole segments past the limit. Consumers must keep up within that window.
- Compaction keeps the latest message per key and drops older ones. A null value (tombstone) deletes the key after a grace period. Use it for changelog topics and "current state" feeds where a new consumer should bootstrap from the latest value per key.
- Tiered storage moves closed segments to object storage. Brokers hold only recent data, so they restart and rebalance faster, and months of retention become affordable. Reads of old data have higher latency.
- Schemas: register every topic's schema (Avro, Protobuf, JSON Schema) in a registry and enforce compatibility on publish. Backward compatibility (new readers read old data) is the usual default. Add fields with defaults. Never reuse or retype a field. Breaking changes go to a new topic with a migration period.

## Failure modes

| What fails | Effect | Mitigation |
|---|---|---|
| Broker dies | Its leaders move. Brief produce errors | Replication factor 3, `acks=all`, min in-sync 2, producer retries with idempotence |
| ISR shrinks to 1 | Writes rejected with min in-sync 2 | Alert on under-replicated partitions. Fix the slow follower (disk, network, GC) |
| All in-sync replicas lost | Partition offline, or data loss if unclean election is on | Keep unclean election off. Spread replicas across zones |
| Controller quorum loses majority | No leader changes or topic changes. Existing leaders may keep serving for a while | Three or five controllers in separate zones. Monitor quorum health |
| Consumer slower than producers | Lag grows, then data deleted past retention | Lag-time alerts, autoscale up to partition count, retention sized to recovery time |
| Rebalance storm | Throughput collapses, duplicates | Cooperative rebalancing, static membership, bounded processing time |
| Poison message | Partition stuck | Bounded retries, retry topic, DLQ with alert and replay tooling |
| Producer crash after DB commit | Event never published | Transactional outbox or CDC from the database log |
| Incompatible schema deployed | Consumers fail to deserialize | Registry compatibility checks in CI and at publish |
| Hot key | One partition lags, others idle | Finer key, split hot keys, per-partition lag dashboards |

## Review checklist

- [ ] The choice of log versus queue is justified by replay, fan-out, and ordering needs.
- [ ] Partition key is named, its cardinality and skew are estimated, and the required ordering scope is stated.
- [ ] Partition count is sized from consumer throughput with growth room, so it never needs to change.
- [ ] Durable topics use replication factor 3, `acks=all`, min in-sync 2, unclean leader election off, replicas across zones.
- [ ] Every consumer is idempotent, and the dedupe key is stated.
- [ ] Offsets are committed after processing, not before.
- [ ] Messages written alongside a DB change go through an outbox or CDC.
- [ ] Poison messages have bounded retries, a DLQ, an alert, an owner, and a replay path.
- [ ] Lag is alerted in time units, and retention exceeds the longest expected consumer outage.
- [ ] Schemas live in a registry with compatibility enforced.
- [ ] Payloads over about 1 MB go to object storage with a pointer.

**Red flags:** building a broker in-house; "exactly-once" with side effects outside the broker and no idempotency; global ordering requirement on a high-throughput topic; `acks=1` or unclean leader election on financial or order data; partition key with a handful of values; adding partitions to a keyed topic in production without a plan for order; a DLQ that nobody watches; long delays implemented by sleeping in the consumer.

## Related

- `patterns-data-consistency.md`: transactional outbox, CDC, idempotent consumers, sagas.
- `patterns-reliability.md`: retries with backoff, timeouts, load shedding.
- `patterns-coordination.md`: Raft, leader election, quorums.
- `case-job-scheduler-and-workflow.md`: delayed and scheduled work, long-running tasks.
- `case-webhook-delivery.md`: per-endpoint retry queues and DLQs.
- `case-realtime-event-aggregation.md`: the main consumer of high-volume event logs.
- `case-iot-telemetry-ingestion.md`: device ingestion in front of a log.
- `chapter-05-design-consistent-hashing.md`: why hash-mod-N placement remaps keys when the partition count changes.
