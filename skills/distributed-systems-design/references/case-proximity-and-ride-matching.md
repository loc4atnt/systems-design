# Case: Proximity Search and Ride Matching

Location-based services: finding things near a point (restaurants, stores, friends who opted in) and matching moving supply to demand in real time (ride hailing, food and parcel delivery dispatch, field technicians). Covers geospatial indexing, high-frequency location ingestion, live location fan-out, dispatch, and ETA.

**Contents:** When this applies · Scope questions · Scale sketch · Architecture · Key decisions · Deep dives (geospatial indexes, moving-object ingestion and storage, dispatch consistency, hot cells, regional partitioning) · Failure modes · Review checklist · Related

---

## When this applies

Use it when a query is "what is near this point" or "who should serve this request based on where everyone is right now", and the answer must reflect positions that change every few seconds or a catalogue of places too large to scan.

Treat these as two different problems. **Static places** (businesses, stations, listings) change rarely, are read heavily, and need ranking and filtering alongside distance. It is a search and caching problem. **Moving objects** (drivers, couriers, friends) change every few seconds, matter only while fresh, and are written far more often than any one of them is read. It is an in-memory, write-heavy, ephemeral-state problem. Most designs that go wrong apply the first problem's tools to the second.

**The smaller version.** One PostgreSQL with PostGIS and a GiST index answers "places within 2 km, sorted by distance" over tens of millions of rows in milliseconds, and read replicas scale it further. For moving objects, a single Redis or Valkey node using its GEO commands comfortably absorbs a few thousand to tens of thousands of updates per second. Below roughly 10,000 concurrently moving objects pinging every 5 seconds (about 2,000 updates per second) and a single metro area, one database plus one in-memory store is enough. Everything below about staleness and TTL, the offer lock in dispatch, a separate ETA step, and hot cells still applies at that size. Regional partitioning, stream-based ingestion, and cell-level fan-out only matter when the update rate, number of cities, or blast radius demand them.

## Scope questions that change the design

1. Static places, moving objects, or both? If both, design them as separate subsystems that share a cell-ID scheme.
2. How fresh must a position be? "Driver is 2 minutes away" tolerates 5 to 10 seconds of staleness. Collision avoidance or live sports tracking does not.
3. Is the match one-to-one and exclusive (one driver, one rider), one-to-many (courier batching several orders), or non-exclusive (show me nearby friends)? Exclusivity is what brings consistency requirements.
4. Greedy match on each request, or batch requests over a short window and optimise globally? Batching improves fleet efficiency but adds seconds of latency.
5. Straight-line distance or real travel time? Rivers, one-way streets, and highways make the nearest driver by distance a bad match surprisingly often.
6. How many cities or regions, and do trips cross region boundaries? What are the data residency rules for location history?
7. Privacy: who may see whose location, at what precision, and how long is history kept? Friend location features need opt-in, coarsening, and fast revocation.
8. Where are the predictable hot spots (airports, stadiums, train stations) and is there a product rule for them already (for example a driver queue at the airport)?

## Scale sketch

Assume 500,000 drivers online at peak across many cities, pinging every 4 seconds, 10 million trips a day, and 3 million rider apps open at peak.

- Location writes: 500,000 / 4 = 125,000 updates per second at peak. At about 150 bytes per ping on the wire, that is roughly 19 MB/s of ingress.
- Live state: 500,000 drivers x about 200 bytes (position, heading, status, timestamp, cell ID) = about 100 MB. It fits in memory on one machine. Partitioning is for write throughput, fan-out, and blast radius, not for size.
- History: if the average is half of peak, 62,500 x 86,400 = about 5.4 billion pings a day, about 540 GB a day at 100 bytes stored. Keep full traces only where they are needed (on-trip, for fares and disputes) and sample or drop the rest.
- Matching: 10 million trips / 86,400 = about 116 requests per second average, peak 3 to 5x, so about 500 per second. Each request pulls 10 to 100 candidates from nearby cells and asks for real ETAs on the best 10 or so: about 5,000 ETA computations per second. ETA, not the index lookup, is the expensive step.
- Map view ("cars near me"): 3 million apps refreshing every 5 seconds = 600,000 reads per second. Serving each read with its own geo query is wasteful. If about 50,000 cells are active, building one snapshot per cell per second is 50,000 builds per second, and every rider read becomes a cache hit.

## Architecture

```
Driver app ──(ping every 3-5 s)──> Location gateway ──> Stream (partitioned by region)
                                                             │
                     ┌───────────────────────────┬───────────┴──────────────┐
                     ▼                           ▼                          ▼
          Live location index           Trace store (on-trip        Supply/demand aggregator
          (in memory, per region,       pings, durable, cheap)      (per cell, feeds pricing)
           cell → drivers, TTL)
              │            │
              │            └──> Pub/sub ──> Push gateway (WebSocket) ──> Rider app (trip view)
              ▼
Rider app ──> Dispatch service (one owner per region) ──> ETA / routing service
                     │
                     ▼
              Trip DB (offers, assignments, trips; durable)

Place search:  Client ──> Places API ──> Cache by cell ──> Geo index (PostGIS or search engine) ──> Places DB
```

| Component | Role | Notes |
|---|---|---|
| Location gateway | Authenticates, validates, rate-limits pings | Drops out-of-order pings by device sequence, rejects impossible jumps |
| Stream | Decouples ingestion from consumers | Partition by region so each region's consumers see all of its drivers |
| Live location index | Cell → set of drivers with last-seen time | Ephemeral. Rebuilds itself within one ping interval after a restart |
| Dispatch service | Picks candidates, sends offers, records assignment | Single owner per region (or cell set) so offers do not race |
| ETA / routing | Travel time on a road graph with live traffic | Separate service with its own scaling and caching |
| Pub/sub + push gateway | Streams the assigned driver's position to the rider | Channel per trip, not per cell |
| Trip DB | Durable record of offers, assignments, trips | The only place where "who is assigned to whom" is authoritative |
| Places stack | Read-optimised geo index plus business data | Different store, cache, and update path from moving objects |

## Key decisions

| Decision | Options | Choose |
|---|---|---|
| Spatial index for static places | PostGIS (R-tree via GiST) vs. search engine geo fields vs. custom cell index | PostGIS when the data lives in a relational DB and filters are simple. A search engine (OpenSearch, Elasticsearch) when ranking mixes text, category, rating, and distance. |
| Spatial index for moving objects | Disk DB with R-tree vs. in-memory cell index (geohash, S2, H3) | In-memory cell index. Disk R-trees pay index maintenance and row churn on every ping. |
| Cell scheme | Geohash vs. S2 vs. H3 vs. quadtree | See the deep dive. H3 when you aggregate per area (surge, demand heat maps). S2 for polygon covering and geofences. Geohash when you need a string prefix in an existing store. |
| Location transport | HTTP POST per ping vs. persistent connection (WebSocket, MQTT, gRPC stream) | Persistent connection once you have offers and commands to push back. HTTP is fine for low-frequency updates. |
| Location durability | Replicate live state vs. treat it as soft state | Soft state. Drivers re-ping within seconds. Make offers and trips durable instead. |
| Match strategy | Greedy nearest-ETA per request vs. batched assignment every few seconds | Greedy at low density or when latency matters most. Batched (bipartite matching) when density is high and fleet efficiency is worth 2 to 5 seconds. |
| Ranking metric | Straight-line distance vs. road ETA | Straight-line to prefilter, road ETA to decide. Never decide on distance alone in a real road network. |
| Rider map of nearby cars | Push every update vs. poll cell snapshot | Poll a per-cell snapshot every few seconds, positions coarsened. Push only for the assigned driver. |
| Partitioning | Hash of driver ID vs. geography (city, coarse cell) | Geography. Queries are spatial, and a city is a natural failure and ownership boundary. |

## Deep dives

### Geospatial indexes: what each one is good at

All of them turn two dimensions into something a normal index can handle. They differ in cell shape, how neighbours are found, and how they cover arbitrary regions.

- **Geohash.** Interleaves latitude and longitude bits into a base-32 string. Shared prefix roughly means nearby, so a sorted key range or a prefix lookup finds a cell. Length 5 is about 5 km x 5 km, length 6 about 1.2 km x 0.6 km, length 7 about 150 m x 150 m. The catch: two points a metre apart can sit on opposite sides of a cell boundary with no shared prefix, so every query must also search the 8 neighbouring cells. Cells shrink in width toward the poles. Choose it when your store only offers sorted keys (Redis GEO stores a 52-bit geohash as a sorted-set score) or you want something easy to debug.
- **Quadtree.** Recursively splits a square into four until each leaf holds at most N items, so dense downtowns get small cells and empty areas stay large. Good for static data with very uneven density, usually built in memory per server. Poor for moving objects because splits and merges churn constantly.
- **S2.** Projects the sphere onto a cube and orders cells along a Hilbert curve, giving 64-bit cell IDs at 30 levels with good locality. Its strength is covering an arbitrary polygon (a city boundary, a delivery zone, an airport geofence) with a small set of cells at mixed levels. Choose it for geofencing, region covering, and when you want integer IDs that range-scan well.
- **H3.** Hexagonal cells at 16 resolutions. Every neighbour of a hexagon is the same distance away, which makes "k rings around me" and per-area aggregation clean. Resolution 7 is about 5 km² per cell, 8 about 0.7 km², 9 about 0.1 km². Hexagons do not nest exactly, so a parent's children only approximately cover it. Choose it for supply and demand counts, surge pricing, heat maps, and dispatch candidate search.
- **PostGIS / R-tree.** Indexes bounding boxes in a balanced tree. Handles points, lines, and polygons, supports radius queries (`ST_DWithin`) and nearest-neighbour ordering. The right default for static places and anything relational. The wrong tool for 100,000 position updates per second, because each update rewrites a row and its index entry.

Pick a cell size so that a typical query touches 1 to 20 cells and a typical cell holds tens to hundreds of objects. Query the ring of cells that covers the search radius, then filter candidates by exact distance.

### Moving objects: ingestion, TTL, and fan-out

- **Pings.** The device sends position, accuracy, heading, speed, a device timestamp, and a per-session sequence number. The gateway drops pings whose sequence is older than the last accepted one, rejects jumps that imply impossible speed (a common GPS spoofing signal), and discards very low accuracy fixes. Adapt the rate: every 3 to 5 seconds while available or on trip, much less while stationary or offline, to save battery and ingress.
- **Live index.** Store `driver → (lat, lng, cell, status, last_seen)` and `cell → set of drivers`. On each ping, if the cell changed, remove from the old cell and add to the new one. Most stores cannot expire individual members of a set or geo index, so staleness needs its own mechanism: keep a per-region sorted set of `driver → last_seen` and sweep members older than 2 to 3 ping intervals, or always filter by `last_seen` at query time. A driver whose app crashed must not keep receiving offers.
- **Durable history.** Write on-trip pings to an append-only trace store (a wide-column store or object storage in batches) for fare calculation, disputes, and safety. Snap them to roads (map matching) before computing distance travelled. Raw GPS zigzags inflate distance.
- **Fan-out.** The rider watching an assigned driver subscribes to a channel for that trip. The location consumer publishes each accepted ping to that channel, and a WebSocket gateway pushes it. Fan-out per ping is small (one rider, maybe a support tool). For "nearby friends", fan-out is (friends online) x (update rate), so send coarsened positions, cap the rate per subscriber, and compute distance on the server so precise coordinates are not shipped to every friend. For the map of nearby cars, serve a cell snapshot rebuilt every second or two rather than pushing raw updates to millions of clients.

### Dispatch: one driver, one offer

The core invariant: a driver is offered to at most one request at a time, and a request ends up with at most one assigned driver.

```
AVAILABLE → OFFERED(request_id, expires_at) → ASSIGNED(trip_id) → ON_TRIP → AVAILABLE
               │
               └→ AVAILABLE (declined or offer expired)
```

- Make the offer with a conditional write: `SET driver:{id}:offer {request_id} NX PX 15000` in Redis, or `UPDATE drivers SET state='OFFERED', offer=? WHERE id=? AND state='AVAILABLE'` in a database. Zero rows or a failed `NX` means another request got there first, so move to the next candidate.
- The offer is a lease. If the driver neither accepts nor declines within 10 to 20 seconds, it expires on its own and the driver returns to the pool. No cleanup job has to remember it.
- Acceptance is a second guarded transition (`OFFERED(request_id)` to `ASSIGNED`) written to the durable trip DB. A late accept for an offer that already expired must fail.
- The simplest way to avoid races is a single writer: route every request in a region (or set of cells) to one dispatcher instance. It then reads the live index, picks candidates, and makes offers without contention. Use leader election with fencing tokens so a paused old leader cannot keep making offers.
- Candidate selection: search rings of cells outward until you have enough available drivers, compute straight-line distance, take the best 10 to 20, ask the ETA service for travel times, then rank by ETA plus business factors (vehicle type, rating, acceptance rate, fairness across drivers).
- Batched matching collects requests and free drivers over a window of a few seconds and solves a min-cost assignment. It beats greedy at high density because the nearest driver for one rider is often the only good driver for another. Keep the window short and fall back to greedy when the batch is small.

### Hot cells and uneven density

An airport, a stadium after a match, or a festival puts thousands of drivers or requests in a few cells.

- Queries on that cell return too many candidates and the cell's key becomes a hot spot. Cap candidates per cell, sort cheaply by last-seen and distance, and use a finer resolution for known hot zones.
- Many airports already use a product rule: drivers join a first-in, first-out virtual queue inside a geofence, and dispatch takes from the queue head. This replaces a geo query with a queue and is fairer.
- Demand spikes (everyone leaving a concert) flood dispatch for one region. Batch matching helps. So does admission control on new requests with an honest "high demand" message instead of timeouts.
- Read hot spots on the map view are solved by the per-cell snapshot cache: one build serves every reader of that cell.

### Regional partitioning

- Partition by geography. Map each city or metro area (or a coarse cell such as an H3 resolution 3 or 4 cell) to a shard that owns its live index and its dispatcher. Keep the mapping in a config service, not hard-coded, so a busy city can be split later.
- Trips rarely cross metro areas, but searches near a boundary do. Have the query layer fan out to adjacent shards when the search ring crosses a boundary, and assign each request to the shard of its pickup point.
- A shard failure affects one region. Live location rebuilds from incoming pings within one or two intervals. Dispatch state and trips come from the durable trip DB. This is why live location does not need synchronous replication but offers and assignments do.
- Run the trip DB and the region's services in the same cloud region as its users. Location history may be subject to residency rules, which makes geographic partitioning a compliance requirement as well as a performance one.

## Failure modes

| What fails | Effect | Mitigation |
|---|---|---|
| Ingestion lag or stream backlog | Matching uses positions from 30+ seconds ago, wrong drivers picked | Alert on end-to-end ping age, filter candidates by `last_seen`, shed history writes before live-index writes |
| Driver app dies without going offline | Offers sent to a ghost driver, rider waits | Staleness sweep after 2 to 3 missed pings, short offer leases |
| Two dispatchers offer the same driver | Double assignment, one rider stranded | Conditional offer write, single writer per region, fencing tokens on leader change |
| Late accept after offer expired | Driver drives to a rider who was reassigned | Guarded `OFFERED → ASSIGNED` transition checks request ID and expiry |
| ETA service slow or down | Dispatch stalls | Timeout and fall back to straight-line distance times a city-specific factor, cache ETAs between cell pairs |
| Hot cell at a venue | Slow queries, hot key, unfair dispatch | Finer cells, candidate caps, venue queue, admission control |
| GPS spoofing or drift | Fake proximity, inflated fares | Speed and jump checks, accuracy thresholds, map matching, fraud scoring on traces |
| Region shard outage | No matching in that city | Fast failover to a standby that rebuilds from pings, trips recovered from the durable DB |
| Device clock wrong | Out-of-order positions accepted | Order by per-session sequence and server receive time, not device time alone |

## Review checklist

- [ ] Static places and moving objects are handled by different stores and update paths.
- [ ] Every live position has a last-seen time, and stale entries are excluded at query time or swept.
- [ ] Queries search neighbouring cells, not just the cell containing the point.
- [ ] Offers use a conditional write or lease, with an expiry, so a driver can only be offered to one request.
- [ ] Every guarded update in the accept transaction has its row count checked, and the transaction aborts if any is zero (a rider who cancelled must not end up with an assigned driver).
- [ ] The freshness cutoff for "available" is longer than the slowest ping interval an idle driver uses, and the same cutoff is used everywhere.
- [ ] Assignment is recorded durably with a guarded transition. Live location is treated as soft state.
- [ ] Final ranking uses road ETA, with a defined fallback when the ETA service is unavailable.
- [ ] Partitioning is geographic, boundary queries fan out to neighbours, and one region can fail alone.
- [ ] Known hot zones (airports, venues) have an explicit plan.
- [ ] Location history has a retention limit, access control, and a residency decision.
- [ ] Ping rate adapts to driver state, and pings carry a sequence number.

**Red flags:** writing every ping to a relational row with a spatial index at high volume; no TTL or last-seen filter on live positions; choosing the nearest driver by straight-line distance; offers without a lease or conditional write; replicating ephemeral location durably while offers sit only in memory; pushing every location update to every client viewing the map; one global dispatcher for all cities.

## Related

- `chapter-05-design-consistent-hashing.md`: mapping cells or regions to shards.
- `chapter-06-design-key-value-store.md`: the in-memory store behind the live index.
- `chapter-12-design-chat-system.md`: persistent connections, WebSocket gateways, presence.
- `patterns-coordination.md`: leases, leader election, fencing tokens for dispatch ownership.
- `case-realtime-event-aggregation.md`: per-cell supply and demand counts for pricing.
- `case-reservation-and-flash-sale.md`: holding a scarce resource with an expiring claim.
- `case-search-engine.md`: ranking places by text, filters, and distance.
- `case-iot-telemetry-ingestion.md`: high-rate ingestion from many devices.
