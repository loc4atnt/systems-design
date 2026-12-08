# Case: Metrics, Monitoring, and Alerting Platform

Collecting numeric time series from infrastructure and applications, storing them cheaply for months, answering dashboard queries, and turning them into pages that wake the right person. Covers the Prometheus model and its horizontally scaled descendants (Mimir, Thanos, Cortex, VictoriaMetrics), SaaS platforms (Datadog, Grafana Cloud, cloud-native monitoring), and the alerting pipeline on top.

**Contents:** When this applies · Scope questions · Scale sketch · Architecture · Key decisions · Deep dives (cardinality, write path and storage, query cost and tenant isolation, alerting and meta-monitoring, SLO burn-rate alerts) · Failure modes · Review checklist · Related

---

## When this applies

Use it when you are building or reviewing the platform that tells you whether everything else is working: many services and hosts, several teams, retention beyond a few weeks, and on-call people who depend on its alerts.

**The smaller version.** Below one to a few million active series, in one region, a single Prometheus server (or two identical ones scraping the same targets for redundancy) with Alertmanager and Grafana is enough. It needs tens of gigabytes of RAM and local disk for 15 to 30 days of data. A SaaS is the other good answer if you price it at your real cardinality first. What still applies at that size: cardinality discipline, SLO burn-rate alerts instead of raw thresholds, alert grouping and routing, a dead man's switch, and running the monitoring outside the failure domain it watches. Distributors, ingesters, object storage, compaction, and per-tenant limits are what the scaled-out version adds.

## Scope questions that change the design

1. How many active series now and in two years? Series count, not hosts or requests, sets cost.
2. Who emits metrics, and are they long-lived (services, nodes) or short-lived (batch jobs, functions, edge devices)? This decides pull versus push.
3. Retention per resolution: how long at full resolution, how long downsampled? Capacity planning wants a year or more. Debugging needs days at full resolution.
4. How many teams or customers share it? Multi-tenancy brings isolation, limits, and cost attribution.
5. What availability does alerting need, and what is it allowed to depend on (same cluster, same cloud account, same SSO)?
6. Are logs and traces in scope, or only metrics? Are we standardising on OpenTelemetry?
7. Do services have SLOs, or will alerts be thresholds on resource metrics?

## Scale sketch

Assume 5,000 application pods and 500 nodes, 15-second scrape interval.

- Active series: pods average 2,000 series each (application, runtime, sidecar) = 10 million. Nodes average 3,000 each (node and container metrics) = 1.5 million. Total about 12 million.
- Ingest: 12 million / 15 s = 800,000 samples per second.
- Storage: time-series compression typically gets to about 1 to 2 bytes per sample. At 1.5 bytes: 800,000 x 1.5 = 1.2 MB/s, about 104 GB a day, about 38 TB a year at full resolution for one deduplicated copy in object storage.
- Retention tiers: 15-second data for 30 days is about 3 TB. A 5-minute downsample has 20x fewer points, but each point usually keeps several aggregates (count, sum, min, max), so expect roughly 4 to 5x savings, not 20x. Keep 5-minute data for a year and 1-hour data for longer.
- Ingester memory: with replication factor 3, ingesters hold 36 million in-memory series. At a few KB per series (assume 5 KB for labels, index, and open chunks): 180 GB of RAM across the ingester tier, for example 12 ingesters with 32 GB each and headroom.
- Churn: each pod restart creates new series because the `pod` label changes. Two full deploys a day create 20 million new series, and the in-memory head holds old and new until the next block cut. Active series can double during a big rollout. Size for the peak, not the steady state.

## Architecture

```
Apps (/metrics or OTel SDK) ──scrape / OTLP──> Agent or Collector per node/cluster
                                                (WAL buffer, relabel, drop, batch)
                                                     │ remote write / OTLP
                                                     ▼
                                     Distributor / gateway (auth, tenant limits, validation)
                                                     │ hash(tenant, series) -> 3 ingesters
                                                     ▼
                                     Ingesters (in-memory head + WAL, cut ~2h blocks)
                                                     │ upload blocks
                                                     ▼
                                     Object storage <── Compactor (merge, dedup, downsample, retention)
                                                     ▲
Query frontend (split, cache, limits) ──> Queriers ──┘ (recent data from ingesters, old from store)

Ruler (recording + alerting rules) ──> Alertmanager cluster ──> routes ──> pager / chat / tickets
Meta-monitoring in a separate failure domain + dead man's switch ──> external paging service
```

| Component | Role | Notes |
|---|---|---|
| Agent / Collector | Scrapes or receives, relabels, drops unwanted series, buffers to a local WAL, forwards | First and cheapest place to cut cardinality. Survives short central outages |
| Distributor | Authenticates tenant, enforces rate and series limits, shards series to ingesters | Stateless. Some designs put a durable log here to decouple ingest from storage |
| Ingester | Holds recent samples in memory with a WAL, compresses into chunks, flushes blocks | Stateful. Replicated 3x. Rolling restarts need care |
| Object storage | Long-term blocks | Cheap, durable. Query latency depends on index caching |
| Compactor | Merges blocks, removes replica duplicates, downsamples, applies retention | Falls behind quietly. Monitor its backlog |
| Query frontend / queriers | Split by time, shard, cache results, enforce query limits | Main defence against expensive dashboards |
| Ruler | Evaluates recording and alerting rules on an interval | Evaluate on recent data so alerting does not depend on long-term storage |
| Alertmanager | Dedups, groups, inhibits, silences, routes notifications | Run as an HA cluster. Escalation lives in the on-call tool |

## Key decisions

| Decision | Options | Choose |
|---|---|---|
| Collection | Pull (scrape) vs. push (OTLP, remote write, StatsD) | Pull for long-lived services with service discovery: the server controls load and gets a free liveness signal. Push for short-lived jobs, serverless, devices behind NAT, and cross-network senders. Most platforms do both: a local agent pulls, then pushes to the central store |
| Build vs. buy | SaaS vs. self-hosted scaled Prometheus vs. single Prometheus | Single server while it fits. SaaS if the bill at your cardinality is acceptable. Self-host the scaled version when cost or data residency demands it and you can staff it |
| Histograms | Fixed-bucket vs. native / exponential | Exponential (sparse) histograms where supported: better accuracy, far fewer series. Fixed buckets need deliberate bucket choice |
| Alert source | Raw resource thresholds vs. SLO burn rate on symptoms | Burn rate on user-facing symptoms for pages. Resource thresholds for tickets or capacity planning |
| Alert evaluation location | Central global store vs. close to the data per region | Per region close to the data, global view for dashboards only |
| Signal type | Metrics vs. logs vs. traces | Metrics for alerting and trends: aggregated, cheap per event, bounded labels. Logs for per-event detail: cost scales with volume. Traces, sampled (head-based for cost, tail-based to keep errors and slow requests), for cross-service latency. Link them with trace IDs in logs and exemplars on histograms |
| Instrumentation standard | Vendor SDKs vs. OpenTelemetry | OpenTelemetry SDKs, OTLP, semantic conventions, and the Collector to batch, filter, and route. It keeps the backend swappable. Check counter temporality: Prometheus-style stores expect cumulative, some SDKs and vendors default to delta |
| Long-term resolution | Keep raw forever vs. downsample | Raw for days to weeks, downsampled tiers beyond |

## Deep dives

### Cardinality is the cost driver

A series is a metric name plus a unique set of label values. Every distinct combination is a separate series with its own memory, index entry, and storage. Cost scales with active series and churn, not with traffic.

Worked example: a latency histogram with 12 buckets produces 12 bucket series plus `_sum` and `_count`, so 14 series per label set. Labels: 40 routes x 2 methods actually used x 6 status codes x 50 pods = 24,000 label sets. 24,000 x 14 = 336,000 series for one metric in one service.

- Add `customer_id` with 10,000 values and the upper bound becomes 3.4 billion. Even if only 1 percent of combinations occur, that is 34 million series from one label. Unbounded values (user IDs, request IDs, full URLs, error messages, timestamps) never go in labels. They belong in logs and traces.
- Use status class (2xx, 4xx, 5xx) instead of exact codes: halves the count here.
- Aggregate away `pod` with recording rules or agent-side aggregation for long-term storage. Keep per-pod detail at short retention only.
- Use templated routes (`/users/{id}`), never raw paths.
- Track series per metric and per team. Enforce a per-service series budget and reject or drop at the agent when it is exceeded. Review new labels like schema changes.

### Write path, compression, and retention tiers

- Agents buffer to a local write-ahead log so a central outage of minutes loses nothing. Size that buffer for the longest outage you want to ride through.
- Distributors hash `(tenant, series labels)` to pick ingesters, replicated 3x so one ingester loss neither drops data nor blocks writes. Queries and the compactor dedupe the replicas.
- Ingesters keep the latest samples in memory, append to a WAL for crash recovery, and cut immutable blocks (commonly two hours) to object storage.
- Compression uses the regularity of the data. Timestamps arrive at near-fixed intervals, so storing the change in the delta (delta-of-delta) is usually zero and takes about a bit. Values change slowly, so XOR with the previous value leaves mostly zero bits, which encode compactly. Together these reach about 1 to 2 bytes per sample instead of 16.
- The compactor merges small blocks into larger ones, builds downsampled copies, and deletes data past retention. If it falls behind, queries get slower and storage grows. Alert on its backlog.
- Counters must be downsampled in a way that preserves resets, or rates computed from downsampled data will be wrong.

### Query cost and tenant isolation

A dashboard panel showing p99 latency by route over 30 days, on the 336,000-series histogram above at 15-second resolution, touches 336,000 x 172,800 = 58 billion samples. One careless panel with a 30-second refresh can saturate a cluster.

- **Recording rules** precompute common aggregations. Aggregating to route level leaves 40 x 2 x 6 x 14 = 6,720 series, about 1.2 billion samples for 30 days raw, and about 4.8 million at 1-hour resolution.
- **Automatic resolution selection:** long ranges read downsampled blocks.
- **Query frontend:** split long ranges into day-sized pieces run in parallel, shard by series, and cache results for completed time ranges.
- **Limits per query and per tenant:** maximum series touched, samples fetched, time range at full resolution, concurrency, and a timeout. Return a clear error naming the limit hit.
- Watch the slowest queries and the dashboards that issue them. A few panels usually account for most of the load.
- **Tenant isolation:** identify the tenant on every write and read (a header set by the gateway, never by the client alone). Enforce per-tenant limits: ingestion rate and burst, maximum active series in total and per metric, label count and length, query series, samples, and concurrency, and rule-group counts. Shuffle sharding assigns each tenant a small random subset of ingesters and queriers, so one noisy tenant degrades only a few others. Attribute cost by tenant and team from series counts so the people adding labels see the bill.

### Alerting pipeline and who monitors the monitor

- The ruler evaluates alert expressions on a fixed interval (commonly 15 seconds to 1 minute). A `for` duration requires the condition to hold before firing, which filters blips.
- Alertmanager receives alerts from every ruler replica and **dedups** them. It **groups** related alerts (by cluster and alert name, for example) so 200 failing pods produce one notification. It **inhibits** symptoms when a cause is firing (cluster unreachable suppresses per-pod alerts). It honours **silences** for planned maintenance, with an expiry and an owner. It **routes** by team and severity to a pager, chat, or ticket queue. **Escalation** (secondary on-call, manager) belongs in the on-call tool.
- Every page should be actionable, urgent, and linked to a runbook. Alerts that are routinely ignored train people to ignore pages.
- The monitoring system must be more available than what it monitors and must not share its failure domain. Run it in a separate cluster or account from production. Do not route alerts through the service mesh, DNS, message queue, or database it watches. Keep break-glass access to dashboards for when SSO is down.
- **Who monitors the monitor:** an always-firing "watchdog" alert sends a heartbeat to an external dead man's switch service that pages if heartbeats stop. A small meta-monitoring instance in another region scrapes the platform's own health (ingest rate, rule evaluation failures, notification failures, compactor backlog). External synthetic probes check user-facing endpoints from outside your network. Test the paging path end to end on a schedule.

### SLOs, error budgets, and burn-rate alerts

- An SLI is a ratio of good events to valid events (requests under 300 ms and not 5xx, divided by all requests). An SLO sets a target over a window, for example 99.9 percent over 30 days.
- The error budget is what the target allows: 0.1 percent of requests, or 0.001 x 30 x 24 x 60 = 43.2 minutes of total outage equivalent.
- Burn rate is the observed error ratio divided by the allowed error ratio. A burn rate of 1 spends exactly the budget over the window. A burn rate of 10 spends it in 3 days.
- Worked example: page if the last hour would consume 2 percent of a 30-day budget. The hour is 1/720 of the window, so the threshold is a burn rate of 0.02 x 720 = 14.4, which means an error ratio of 1.44 percent at a 99.9 percent SLO.
- Pair a long window with a short one (for example 1 hour and 5 minutes) and require both to exceed the threshold. The long window gives significance. The short window makes the alert stop soon after recovery.
- Use a fast, high-burn condition to page and a slow, low-burn condition over hours to open a ticket.
- Why not raw thresholds: "CPU above 80 percent" pages for things users never notice, and "error rate above 1 percent" ignores how much budget remains and fires on three failed requests at 3 a.m. Add a minimum request count for low-traffic services.

## Failure modes

| What fails | Effect | Mitigation |
|---|---|---|
| Cardinality explosion from a new label | Ingester memory exhausted, ingest rejected for everyone | Per-tenant and per-metric series limits, agent-side drop rules, cardinality dashboards |
| Deploy-driven churn | Active series spike, ingester OOM | Size for churn peaks, limit per-pod labels in long-term storage |
| Central ingest outage | Gaps in data, missed alerts | Agent WAL buffering, per-region rule evaluation |
| Monitoring shares the production failure domain | Blind exactly when production is down | Separate cluster or account, external dead man's switch |
| Alertmanager or pager integration broken | Alerts fire, nobody is notified | Watchdog heartbeat to external service, scheduled end-to-end page tests |
| Expensive query | Queriers saturated, dashboards time out | Query limits, recording rules, downsampled reads, result caching |
| Compactor backlog | Slow queries, storage growth | Alert on backlog, scale compactors |
| Alert storm | On-call overwhelmed, real cause buried | Grouping, inhibition, symptom-based SLO alerts |
| Ruler evaluation failures | Alerts silently stop | Alert on rule evaluation failures and missed iterations |

## Review checklist

- [ ] Active series are estimated with worked math, including churn from deploys and autoscaling.
- [ ] No unbounded label values. Per-service series budgets and agent-side drop rules exist.
- [ ] Pull versus push is chosen per source, with liveness detection for push sources.
- [ ] Retention tiers are defined per resolution, with downsampling that handles counter resets.
- [ ] Query limits, recording rules, and result caching protect the query path.
- [ ] Paging alerts are SLO burn-rate alerts on user-facing symptoms, with long and short windows.
- [ ] Alerts are grouped, inhibited, routed by team and severity, and link to runbooks.
- [ ] The monitoring stack runs outside the failure domain it watches, and a dead man's switch pages through an external service.
- [ ] Rule evaluation failures and notification failures are themselves alerted on.
- [ ] Instrumentation uses OpenTelemetry or another backend-neutral standard.
- [ ] Multi-tenant deployments enforce per-tenant ingest, series, and query limits.

**Red flags:** user IDs, request IDs, or raw URLs as labels; monitoring hosted in the same cluster it monitors with no external heartbeat; paging on CPU or memory thresholds; alerting evaluated only on the long-term store; no limits on query cost; one global Alertmanager route that pages everyone; building a distributed metrics platform for a few hundred thousand series.

## Related

- `case-realtime-event-aggregation.md`: exact, billing-grade aggregation, which this platform deliberately is not.
- `case-distributed-message-queue.md`: durable logs in front of ingest, consumer lag as a key metric.
- `case-iot-telemetry-ingestion.md`: high-volume device time series with push collection.
- `case-object-storage.md`: the long-term block store underneath.
- `chapter-10-design-notification-system.md`: delivering pages and messages reliably.
- `chapter-05-design-consistent-hashing.md`: sharding series across ingesters.
- `patterns-reliability.md`: failure domains, redundancy, load shedding.
- `chapter-02-back-of-envelope-estimation.md`: estimating series, samples, and storage.
