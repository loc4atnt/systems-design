# Case: Real-Time Event Aggregation

Turning a high-volume stream of events into counts and metrics that are minutes or seconds fresh. Covers ad click and impression counting, product analytics, and usage metering for billing, built from an ingestion tier, a durable log, a stream processor (Flink, Kafka Streams, Spark Structured Streaming, Beam), and an OLAP store (ClickHouse, Druid, Pinot, BigQuery).

**Contents:** When this applies · Scope questions · Scale sketch · Architecture · Key decisions · Deep dives (event time and windows, exactly-once in practice, hot keys, reconciliation and recomputation, serving and approximation) · Failure modes · Review checklist · Related

---

## When this applies

Use it when events arrive faster than a transactional database can absorb row by row, people need aggregates within seconds to minutes, and the numbers drive money or decisions (advertiser spend, usage bills, live dashboards, budget pacing).

**The smaller version.** Below roughly 10,000 events per second, with one to five minutes of freshness acceptable, skip the streaming pipeline. Batch-insert raw events into a single ClickHouse node (or PostgreSQL with time partitioning at the low end) and run SQL rollups every minute from a scheduler, or use ClickHouse materialized views that aggregate on insert. One ClickHouse server comfortably ingests well over 100,000 rows per second in batches and scans billions of rows in seconds. At that size, everything below about event time versus ingest time, dedup by event ID, late data, keeping raw events, recomputation, reconciliation, approximate distinct counts, and invalid-traffic filtering still applies. Watermarks, checkpointed operator state, and shuffle skew are the streaming-specific parts. Adopt them when freshness or volume actually demands it.

## Scope questions that change the design

1. Are the numbers billing-grade (invoices, advertiser charges, quota enforcement) or directional (dashboards)? Billing-grade needs dedup guarantees, reconciliation, and an auditable recomputation path.
2. How fresh must results be: seconds, one minute, fifteen minutes? Each step down roughly multiplies cost and complexity.
3. Which dimensions do people filter and group by, and how many distinct values does each have? High-cardinality dimensions decide between pre-aggregation and query-time aggregation.
4. How late can events arrive? Server-side events are seconds late. Mobile and offline clients can be hours or days late.
5. Do we need distinct counts (unique users, reach)? Exact distinct counts do not sum across windows or shards.
6. How long is raw data kept, and can a past period be restated after fraud is found or a bug fixed?
7. Who queries: internal dashboards, customer-facing API, both? Customer-facing means per-tenant isolation and predictable latency.

## Scale sketch

Assume an ad platform with 10 billion events a day (impressions plus clicks), 500 bytes each, peak 3x average, 1-minute aggregates by `(ad_id, country, device_type)`.

- Average 10^10 / 86,400 ≈ 116,000 events per second. Peak about 350,000 per second.
- Log ingress at peak: 350,000 x 500 B = 175 MB/s before compression.
- Raw volume: 10^10 x 500 B = 5 TB a day as JSON. Columnar formats (Parquet, ClickHouse) commonly compress event data 5 to 10x, so 0.5 to 1 TB a day. Thirteen months of raw retention: about 200 to 400 TB in object storage. Affordable, and it is what makes recomputation possible.
- Pre-aggregation: peak minute has 350,000 x 60 = 21 million events. Assume 500,000 distinct dimension combinations are active in a minute. That is a 42x reduction, and at most 500,000 x 1,440 = 720 million rows a day at 1-minute grain. Roll up to hourly after a few days.
- Add `user_id` as a dimension and distinct combinations approach the event count. Pre-aggregation then saves nothing. This is the arithmetic behind keeping high-cardinality dimensions out of rollups.
- Dedup state: a 1-hour dedup window at average rate holds 116,000 x 3,600 ≈ 420 million event IDs. At about 50 bytes each in an embedded state store, that is about 21 GB spread across processor tasks. Fine on local SSD with RocksDB-style state. A Bloom filter would need only about 500 MB at 1 percent false positives, but every false positive silently drops a real event, which billing cannot accept.

## Architecture

```
SDKs / ad servers / services  (event_id, event_time, batched)
        │
        ▼
Ingestion API ──(validate, enrich, stamp ingest_time)──> Durable log (keyed by entity)
                                                          │                 │
                                                          ▼                 ▼
                                               Stream processor      Raw archiver ──> Object store
                                      (invalid filter, dedup, window,       (Parquet, by event hour)
                                       aggregate, checkpoint state)               │
                                                          │                       ▼
                                                          ▼              Batch recompute / backfill
                                          Aggregate store (OLAP) <──────── corrected partitions
                                                          │                       │
                                                          ▼                       ▼
                                                      Query API          Reconciliation report
```

| Component | Role | Notes |
|---|---|---|
| Ingestion API | Validates schema, authenticates, stamps ingest time, writes to the log | Stateless. Acks only after the log confirms. Clients retry with the same event ID |
| Durable log | Buffers and orders events per key, allows replay | Retention at least as long as the longest processor outage plus margin |
| Stream processor | Filters, dedups, windows, aggregates, emits results | State checkpointed to object storage. Parallelism up to the partition count |
| Raw archiver | Writes every event, valid or not, to the lake | Separate consumer group, so it keeps going when aggregation breaks |
| Aggregate store | Serves rollups and, where needed, near-raw events | ClickHouse, Druid, Pinot for low-latency; BigQuery or Snowflake for ad hoc |
| Batch recompute | Rebuilds aggregates from raw for backfill, restatement, reconciliation | Same logic as the stream, ideally the same code |
| Invalid-traffic filter | Flags bots, duplicates, impossible sequences | Sync rules in the stream, slower models later, results restate aggregates |

## Key decisions

| Decision | Options | Choose |
|---|---|---|
| Time basis | Processing time vs. event time | Event time for anything reported or billed. Processing time only for operational "what is happening now" views |
| Window type | Tumbling vs. sliding (hopping) vs. session | Tumbling for counts and billing. Sliding for moving averages and alerting. Session for user-behaviour analytics |
| Late events | Drop vs. update the window vs. side output to batch | Update within an allowed lateness, side output beyond it, batch picks it up |
| Architecture | Lambda (separate batch and stream code) vs. kappa (stream only, replay to recompute) | One codebase for both modes (Flink, Beam, Spark), run as a stream for freshness and as a batch over the lake for reconciliation and backfill |
| Serving | Pre-aggregate at ingest vs. aggregate at query time | Pre-aggregate known, low-cardinality dashboards and billing. Query-time over near-raw data for exploratory analytics |
| Sink semantics | Delta increments vs. absolute window values | Absolute values keyed by `(window, key)` with upsert. Increments double-count on replay |
| Distinct counts | Exact vs. HyperLogLog | HLL for dashboards and reach. Exact (from raw, in batch) for anything billed |
| Store | ClickHouse vs. Druid / Pinot vs. BigQuery / Snowflake | ClickHouse for flexible SQL and low cost. Druid or Pinot for many concurrent low-latency user-facing queries. Warehouse when latency of seconds is fine and nobody wants to run servers |

## Deep dives

### Event time, windows, watermarks, and late events

Processing time is when the processor sees the event. Event time is when it happened. They diverge under client batching, network delay, retries, and processor backlog. Counting by processing time makes a 20-minute outage show up as a dip followed by a spike, and moves revenue between billing periods.

- **Tumbling** windows are fixed and non-overlapping, so each event lands in exactly one. **Sliding** windows of size S advancing by step D put each event in S/D windows, multiplying state and output. **Session** windows close after a gap of inactivity per key and merge when a late event bridges two sessions.
- A **watermark** is the processor's claim that no events older than time T are still expected. When it passes a window's end, the window fires. A common policy is "max event time seen minus a bound", for example 30 seconds to a few minutes for server events.
- The bound trades freshness for completeness. A tight bound fires early and pushes more events into the late path. A loose bound delays every result.
- Watermarks advance only as fast as the slowest input partition. An idle partition stalls everything, so configure idle-source detection.
- Late events: within an allowed lateness, update the window and emit a corrected result (the sink must accept upserts). Beyond it, send them to a side output stored with the raw data, and let the batch job fold them in. Never drop them silently. Count them, because a rising late rate means a client or pipeline problem.
- Clamp absurd client timestamps (future dates, years in the past) to ingest time and flag them.

### Exactly-once in practice

The pipeline gets duplicates from three places: client retries, producer retries into the log, and processor replay after a failure. Handle each.

- **Client and producer duplicates:** every event carries an ID minted at creation (a UUIDv7 or similar) and reused on every retry. The processor dedups on that ID within a window that covers the retry horizon, typically minutes to hours, held in keyed state.
- **Processor replay:** the processor periodically checkpoints operator state and input offsets together (Flink does this with barriers flowing through the graph). On failure it restores the last checkpoint and replays input from the stored offsets. State is then exactly-once. Output may still be emitted twice.
- **Sink:** make the replayed output harmless. Either a transactional sink that commits on checkpoint completion (adds latency equal to the checkpoint interval, typically 10 seconds to a few minutes), or an idempotent upsert of absolute values keyed by `(window_start, dimension key)`. The second is simpler and works with most OLAP stores.
- Do not write `count = count + n` to an external store from a stream. A replay double-counts and nothing can detect it.
- Some OLAP stores dedup only eventually (for example on background merges). Queries that need exact results must use the store's dedup-at-query option or aggregate over the latest version explicitly.

### Hot keys and skew

Aggregation shuffles by key, so one viral ad, one huge tenant, or a null dimension value sends a large share of traffic to one task. That task falls behind, its backpressure stalls the whole job, and checkpoints time out.

- **Local pre-aggregation:** each upstream task combines events per key for a short interval (a mini-batch of about a second) before the shuffle. This cuts shuffle volume by orders of magnitude for skewed keys.
- **Two-stage aggregation (salting):** stage one keys by `(key, hash(event_id) mod N)` and computes partial results. Stage two keys by `key` and merges the N partials. This works only for mergeable aggregates: count, sum, min, max, HLL sketches. It does not work for exact medians or exact distinct counts.
- Pick N from measured skew. Salting every key wastes work. Salt only keys detected as hot, or keep N small (8 to 64).
- Watch per-task input rate and state size, not just job-level throughput. Skew shows up as one task at 100 percent while the average looks healthy.
- Map null and "unknown" dimension values deliberately. They are often the hottest key in the job.

### Raw retention, recomputation, and reconciliation

The stream result is a fast estimate produced by complex code under failure. Keep the inputs so you can prove or correct it.

- Archive every raw event, including ones flagged invalid, to object storage partitioned by event-time hour. This is cheap (see the scale sketch) and is the only way to backfill a new metric, fix a bug, or answer a dispute.
- Run a batch job over the raw data for each closed period (hourly or daily), using the same filtering and dedup logic. Compare it with the stream totals per tenant and period. Investigate differences above a threshold (for example 0.1 percent) and alert on any systematic drift.
- Billing-grade numbers come from the reconciled batch result. The stream result is labelled "estimated" in the product until the period closes. Contracts and invoices should say when a period is final.
- Invalid traffic is often only detectable hours later (click farms, coordinated bot patterns). Store validity as a flag, not a deletion. When it changes, recompute the affected partitions and restate. Advertisers and auditors expect a restatement trail.
- Lambda versus kappa: running two separate codebases for batch and speed layers guarantees the numbers drift because the logic drifts. Pure kappa (recompute only by replaying the log) needs log retention as long as any restatement window. The practical middle in 2026 is one set of transformation code run in both modes, with the lake as the replay source.

### Serving: OLAP stores, pre-aggregation, and approximation

- **Pre-aggregation** (rollups at ingest, Druid or Pinot rollup, ClickHouse aggregating materialized views) makes known queries fast and cheap, but fixes the dimensions. A new dimension means a backfill.
- **Query-time aggregation** over near-raw columnar data keeps every question answerable and costs more per query. Product analytics with arbitrary filters usually needs this, with sampling or approximate functions for interactive speed.
- Many systems use both: rollups for dashboards and billing, near-raw tables with shorter retention for exploration.
- **HyperLogLog** estimates distinct counts in fixed memory. Standard error is about 1.04 divided by the square root of the register count, so 16,384 registers (roughly 12 to 16 KB) give about 0.8 percent. Sketches merge, so per-minute sketches roll up into hourly and daily unique counts, which exact counts cannot do.
- **Count-min sketch** estimates per-item frequency and only overestimates. With width w and depth d, the error is at most about (e / w) x total count with probability about 1 minus e^-d. Use it for heavy-hitter and top-K detection, not for reported numbers.
- Quantile sketches (t-digest, DDSketch, KLL) give mergeable percentiles for latency-style metrics.
- Approximate numbers are fine for dashboards when the UI says so. They are not fine for anything invoiced.

## Failure modes

| What fails | Effect | Mitigation |
|---|---|---|
| Processor crash | Results pause, then replay | Checkpoint state and offsets together, idempotent or transactional sink |
| Sink writes increments | Double counts after replay | Write absolute window values with upsert |
| Client retries | Duplicate events | Event ID minted at creation, dedup state covering the retry window |
| Watermark too tight | Many late events, undercounted windows | Measure lateness distribution, tune the bound, allowed lateness plus side output |
| Idle partition | Watermark stalls, no output | Idle-source detection |
| Hot key | One task lags, checkpoints time out | Local pre-aggregation, salted two-stage aggregation |
| Processor down longer than log retention | Events lost to aggregation | Raw archiver as a separate consumer, recompute from the lake, retention sized to recovery time |
| Logic bug shipped | Wrong numbers for days | Raw data retained, batch recompute of affected partitions, reconciliation alert |
| Fraud detected later | Charged for invalid traffic | Validity flags, restatement job, period finality policy |
| High-cardinality dimension added | Rollup tables explode, queries slow | Cardinality review before adding dimensions, query-time path for those |

## Review checklist

- [ ] Every event has an ID minted at creation and an event timestamp. Dedup on the ID is explicit, with a stated window.
- [ ] Aggregation uses event time, with a stated watermark bound, allowed lateness, and a late-event path that does not drop data.
- [ ] Sinks are idempotent (absolute values keyed by window and dimensions) or transactional with checkpoints.
- [ ] Raw events, including invalid ones, are archived and partitioned by event time, with retention covering any restatement window.
- [ ] A batch recomputation exists, shares logic with the stream, and is reconciled against stream results with an alert threshold.
- [ ] Billing numbers come from reconciled closed periods, and the product labels open-period numbers as estimates.
- [ ] Hot keys are handled (pre-aggregation or salting), and per-task skew is monitored.
- [ ] Dimension cardinality is estimated before choosing pre-aggregation.
- [ ] Approximate structures are used only where the error is acceptable and disclosed.
- [ ] Invalid-traffic filtering has a sync stage and a slower restating stage.

**Red flags:** counting by processing time for anything billed; `count = count + n` sinks fed by a replayable stream; dropping late events without counting them; no raw data retained; two separate codebases for batch and stream with no reconciliation; summing exact daily uniques into a monthly unique count; HLL estimates on an invoice; a streaming pipeline built for a few hundred events per second.

## Related

- `case-distributed-message-queue.md`: the durable log, partitioning, consumer lag, exactly-once building blocks.
- `case-metrics-monitoring-alerting.md`: operational metrics, which trade exactness for cost differently.
- `case-iot-telemetry-ingestion.md`: device ingestion feeding the same pipeline shape.
- `case-leaderboard.md`: real-time ranking over aggregated scores.
- `patterns-data-consistency.md`: idempotency, CDC, outbox.
- `patterns-reliability.md`: backpressure and load shedding.
- `chapter-02-back-of-envelope-estimation.md`: estimating volume and storage.
- `chapter-07-design-unique-id-generator.md`: event ID schemes.
- `case-payment-and-ledger.md`: turning metered usage into charges and reconciling them.
