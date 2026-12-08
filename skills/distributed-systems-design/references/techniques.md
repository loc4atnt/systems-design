# Cross-Cutting Distributed Systems Techniques

A cross-reference of techniques that appear across multiple chapters. Organized by category with chapter citations and tradeoffs.

---

## 1. Data Partitioning

### Consistent Hashing

**What it is:** A hashing scheme where servers and keys are placed on a circular hash ring. Keys are assigned to the first server encountered clockwise. When servers are added or removed, only ~k/n keys are redistributed (vs. nearly all with modular hashing).

**When to use:** Any system that distributes data or requests across a dynamic pool of servers -- caches, databases, load balancers, crawlers.

**Chapters that reference it:**
- **Ch 1 (Scale Zero to Millions):** Mentioned as the solution for resharding when adding/removing database shards.
- **Ch 5 (Consistent Hashing):** Dedicated deep-dive. Introduces hash ring, virtual nodes (100-200 per server for 5-10% standard deviation), clockwise lookup, and affected-key redistribution. Real-world: Amazon Dynamo, Cassandra, Discord, Akamai, Google Maglev.
- **Ch 6 (Key-Value Store):** Used as the core data partitioning strategy. Keys hashed to ring, first N unique physical servers clockwise store replicas.
- **Ch 9 (Web Crawler):** URL space partitioned across downloader servers using consistent hashing for elastic scaling.
- **Ch 11 (News Feed):** Mentioned for mitigating the celebrity/hotkey problem in fan-out distribution.

**Key tradeoffs:**
- Pro: Minimal key redistribution on topology changes; supports heterogeneous servers via weighted virtual nodes.
- Con: More complex than modular hashing; virtual node metadata uses memory; requires tuning virtual node count.

### Sharding (Database Partitioning)

**What it is:** Splitting a large database into smaller pieces (shards) that each hold a subset of the data, distributed across multiple servers. Each shard shares the same schema but holds unique data.

**When to use:** When a single database server cannot hold all data or handle the write/read throughput.

**Chapters that reference it:**
- **Ch 1 (Scale Zero to Millions):** Introduced as the final scaling step. Choose sharding key carefully to avoid hot partitions and the celebrity problem.
- **Ch 8 (URL Shortener):** Database sharding needed when single DB cannot handle 365 billion records over 10 years.
- **Ch 11 (News Feed):** Database sharding by user_id for post storage at scale.
- **Ch 13 (Search Autocomplete):** Trie sharding with shard map manager based on historical data distribution (not naive alphabetic split).
- **Ch 14 (YouTube):** Metadata DB sharded and replicated for video metadata at scale.
- **Ch 15 (Google Drive):** Metadata DB supports sharding for file/user metadata.

**Key tradeoffs:**
- Pro: Scales database horizontally beyond single-server limits; distributes read and write load.
- Con: Resharding is complex; cross-shard joins are difficult; celebrity/hotspot key problem can overload a single shard; operational complexity increases significantly.

### Partition Keys

**What it is:** The column(s) used to determine which shard a piece of data belongs to. The choice of partition key directly affects data distribution evenness and query routing.

**Chapters that reference it:**
- **Ch 1:** Sharding key must distribute data evenly; avoid hot partitions.
- **Ch 6 (Key-Value Store):** Hash of the key determines position on the consistent hash ring.
- **Ch 12 (Chat System):** `channel_id` used as partition key for group messages -- all queries in a group operate within one channel.
- **Ch 13 (Search Autocomplete):** Prefix ranges assigned to shards based on historical query distribution, not alphabetical split.

**Key tradeoffs:**
- Pro: Good partition key ensures even distribution and efficient queries.
- Con: Bad partition key causes hot partitions, uneven load, and difficult resharding.

---

## 2. Replication & Consistency

### Master/Slave (Primary/Replica) Replication

**What it is:** A database replication model where one server (master) handles all writes while one or more servers (slaves) receive copies of data and handle read operations.

**When to use:** Applications with a much higher read-to-write ratio (most applications).

**Chapters that reference it:**
- **Ch 1 (Scale Zero to Millions):** Core scaling step. Writes to master, reads distributed across slaves. Detailed failover scenarios for both master and slave failures.
- **Ch 14 (YouTube):** Metadata DB uses master-slave replication with failover for video metadata.
- **Ch 15 (Google Drive):** Metadata DB has master-slave replication; slave promoted to master on failure.

**Key tradeoffs:**
- Pro: Better read performance; data preserved across multiple locations; high availability.
- Con: Replication lag causes stale reads; master failover is complex; promoted slave may have missing data.

### Quorum Consensus (N, W, R)

**What it is:** A coordination mechanism with parameters N (replicas), W (write acknowledgments required), and R (read responses required). If W + R > N, strong consistency is guaranteed because at least one node in every read overlaps with the write quorum.

**When to use:** Distributed key-value stores or databases needing tunable consistency per operation.

**Chapters that reference it:**
- **Ch 6 (Key-Value Store):** Central concept. Typical N=3, W=R=2 for strong consistency. W=1, R=N for fast writes; R=1, W=N for fast reads.

**Key tradeoffs:**
- Pro: Tunable -- adjust W and R for latency vs. consistency per use case.
- Con: Higher W or R increases latency (must wait for slowest replica); lower values risk stale reads or lost writes.

### Vector Clocks

**What it is:** A versioning mechanism using [server, version] pairs to track data item history across replicas. Detects whether one version is an ancestor of another (no conflict) or whether two versions are concurrent siblings (conflict requiring resolution).

**When to use:** Eventual consistency systems with concurrent writes on different replicas.

**Chapters that reference it:**
- **Ch 6 (Key-Value Store):** Core conflict resolution mechanism. Client reads conflicting versions, reconciles, writes back merged result. Used by Amazon Dynamo.

**Key tradeoffs:**
- Pro: Accurately detects conflicts; no data loss from concurrent writes.
- Con: Client must implement resolution logic; vector clock pairs grow with number of writing servers; requires pruning threshold.

### CAP Theorem

**What it is:** States that a distributed system cannot simultaneously provide more than two of: Consistency, Availability, and Partition Tolerance. Since network partitions are unavoidable, the practical choice is between CP (sacrifice availability) or AP (sacrifice consistency).

**When to use:** Framing the fundamental consistency/availability tradeoff for any distributed system design.

**Chapters that reference it:**
- **Ch 6 (Key-Value Store):** Central framework. CP for banking/financial systems; AP for social media, caching. "CA systems cannot exist in practice."
- **Ch 4 (Rate Limiter):** Eventual consistency chosen for distributed rate-limiting counters.

**Key tradeoffs:**
- CP: Strong consistency, correct data always, but writes blocked during partitions.
- AP: High availability, system always responds, but may return stale data requiring conflict resolution.

### Eventual Consistency

**What it is:** A consistency model where, given enough time, all replicas converge to the same state. Reads may temporarily return stale data, but the system remains available during partitions.

**When to use:** Systems prioritizing availability over immediate consistency -- social feeds, caching, notification systems.

**Chapters that reference it:**
- **Ch 4 (Rate Limiter):** Eventual consistency accepted for rate-limit counters across data centers.
- **Ch 6 (Key-Value Store):** Recommended model for highly available KV stores. Used by Dynamo and Cassandra.
- **Ch 11 (News Feed):** Feed delivery uses eventual consistency -- slight delay is acceptable for social content.

**Key tradeoffs:**
- Pro: Always available; low latency.
- Con: May return stale data; requires conflict resolution mechanism (vector clocks, last-write-wins).

---

## 3. Caching

### Cache-Aside / Read-Through Cache

**What it is:** A caching strategy where the application checks the cache first. On a cache miss, it queries the database, stores the result in the cache, then returns it. The cache sits alongside the database rather than in the data path.

**When to use:** Data read frequently but modified infrequently; high read-to-write ratios.

**Chapters that reference it:**
- **Ch 1 (Scale Zero to Millions):** Core caching pattern. Redis/Memcached for frequently read data. Discusses expiration policies, eviction (LRU), and SPOF risks.
- **Ch 8 (URL Shortener):** Cache for `<shortURL, longURL>` mappings. With 10:1 read-to-write ratio, cache absorbs most redirect lookups.
- **Ch 11 (News Feed):** Five-layer cache architecture (News Feed, Content, Social Graph, Action, Counters). Hot content gets dedicated cache tier.
- **Ch 14 (YouTube):** Metadata cache for video and user objects with high read:write ratio.
- **Ch 15 (Google Drive):** Metadata cache (Redis/Memcached) for frequent file metadata reads. Cache invalidated on DB write for strong consistency.

**Key tradeoffs:**
- Pro: Sub-millisecond read latency; dramatically reduces database workload.
- Con: Data can become stale; cache invalidation is complex; volatile memory means data loss on restart; single cache server is a SPOF.

### CDN Caching

**What it is:** A network of geographically dispersed edge servers that cache and serve static content (images, videos, CSS, JS) close to users, reducing latency and origin server load.

**When to use:** Serving static assets to geographically distributed users; video streaming at scale.

**Chapters that reference it:**
- **Ch 1 (Scale Zero to Millions):** Core component for static asset delivery. TTL configured via HTTP headers; object versioning for invalidation.
- **Ch 11 (News Feed):** CDN serves media content (images, videos) in feed items.
- **Ch 13 (Search Autocomplete):** Country-specific tries stored in CDNs for geo-aware suggestions.
- **Ch 14 (YouTube):** CDN is the primary video delivery mechanism. Cost optimization: popular videos on CDN, long-tail on origin servers. CDN cost ~$150K/day at 5M DAU.
- **Ch 15 (Google Drive):** Mentioned for file download latency reduction.

**Key tradeoffs:**
- Pro: Faster content delivery from edge servers near users; reduces load on origin servers.
- Con: Cost (charged per data transfer); cache invalidation complexity; TTL must be tuned.

### Cache Invalidation

**What it is:** The process of removing or updating stale cached data when the underlying source data changes. Methods include TTL-based expiration, explicit invalidation on write, and versioned URLs.

**When to use:** Any system with a caching layer where data freshness matters.

**Chapters that reference it:**
- **Ch 1:** TTL too long = stale content; too short = excessive origin fetches. CDN uses object versioning (e.g., `image.png?v=2`).
- **Ch 15 (Google Drive):** Cache invalidated on DB write to maintain strong consistency between metadata cache and master DB.

**Key tradeoffs:**
- Pro: Keeps cached data fresh; prevents serving outdated information.
- Con: Complexity of determining when and what to invalidate; risk of thundering herd on mass invalidation.

---

## 4. Communication

### WebSocket

**What it is:** A bidirectional, persistent communication protocol initiated via HTTP upgrade. Both client and server can send messages at any time over the same connection. Uses ports 80/443 to traverse firewalls.

**When to use:** Real-time bidirectional communication -- chat, gaming, live feeds.

**Chapters that reference it:**
- **Ch 12 (Chat System):** Primary protocol for message sending and receiving. ~10KB memory per connection. Requires service discovery (Zookeeper) for server assignment.
- **Ch 11 (News Feed):** Mentioned as option for real-time feed updates (push new posts without refresh).

**Key tradeoffs:**
- Pro: True bidirectional, low-latency communication; simplifies design when used for both send/receive.
- Con: Stateful connections complicate load balancing and horizontal scaling; requires efficient server-side connection management.

### Long Polling

**What it is:** Client sends an HTTP request; server holds the connection open until new data is available or a timeout is reached. Client immediately re-establishes the connection after receiving a response.

**When to use:** Server-to-client push when WebSocket is unavailable or overkill; infrequent, unidirectional notifications.

**Chapters that reference it:**
- **Ch 12 (Chat System):** Discussed as alternative to WebSocket. Drawbacks: sender/receiver may hit different servers; server can't detect client disconnect.
- **Ch 15 (Google Drive):** Chosen over WebSocket for file sync notifications because communication is unidirectional and infrequent. Used by Dropbox in production.

**Key tradeoffs:**
- Pro: Simpler than WebSocket for unidirectional push; fewer empty responses than polling.
- Con: Sender/receiver may connect to different servers; reconnection storm on server failure; inefficient for low-activity users.

### Message Queues

**What it is:** A durable component that supports asynchronous communication between producers and consumers. Decouples services so they can scale independently and remain functional even when counterparts are temporarily down.

**When to use:** Decoupling components for independent scaling; buffering async or long-running tasks; isolating failures between channels.

**Chapters that reference it:**
- **Ch 1 (Scale Zero to Millions):** Core component for decoupling. Producers publish even when consumers unavailable; scale workers based on queue size.
- **Ch 4 (Rate Limiter):** Optional message queue for preserving rate-limited requests (orders, payments) instead of dropping them.
- **Ch 10 (Notification System):** Separate queues per notification channel (iOS push, Android push, SMS, email). Channel isolation prevents cascading failures.
- **Ch 11 (News Feed):** Message queue between fanout service and fanout workers. Enables async fan-out processing.
- **Ch 12 (Chat System):** Per-recipient message sync queue (inbox model) for message delivery.
- **Ch 14 (YouTube):** Message queues between every stage of the video encoding pipeline. Enables parallel processing and independent scaling.

**Key tradeoffs:**
- Pro: Decouples producers and consumers; enables independent scaling; system resilient to temporary component failures; provides burst buffering.
- Con: Added latency for async tasks; complexity of message ordering and delivery guarantees; additional infrastructure to manage.

### HTTP (REST APIs)

**What it is:** Standard request/response protocol for client-server communication. Stateless, widely supported, and used for all non-real-time operations.

**Chapters that reference it:**
- **Ch 8 (URL Shortener):** POST for shortening, GET for redirecting. 301 vs 302 redirect semantics.
- **Ch 12 (Chat System):** HTTP with keep-alive for sender-side messages; separated from WebSocket for stateless services (login, profile).
- **Ch 14 (YouTube):** REST APIs for all non-streaming operations (metadata, upload URL generation).
- **Ch 15 (Google Drive):** REST APIs for upload, download, and revision listing. All require HTTPS with auth.

---

## 5. Data Storage

### SQL (Relational Databases)

**What it is:** Structured storage with tables, rows, and SQL support for joins. Provides ACID guarantees (Atomicity, Consistency, Isolation, Durability). Examples: MySQL, PostgreSQL.

**When to use:** Structured relational data; need for joins; strong consistency requirements; 40+ years of proven reliability.

**Chapters that reference it:**
- **Ch 1 (Scale Zero to Millions):** Default choice for most applications. SQL for structured relational data.
- **Ch 8 (URL Shortener):** Relational DB for `<id, shortURL, longURL>` mappings.
- **Ch 12 (Chat System):** Relational DB for generic data (user profiles, settings, friends lists). Not for chat history.
- **Ch 15 (Google Drive):** MySQL chosen for metadata (users, files, blocks, versions) specifically for ACID/strong consistency.

### NoSQL / Key-Value Stores

**What it is:** Non-relational databases optimized for simple key-based lookups with horizontal scaling. Types include key-value stores, document stores, column stores, and graph stores.

**When to use:** Super-low latency requirements; unstructured data; massive scale; simple put/get operations; write-heavy workloads.

**Chapters that reference it:**
- **Ch 1 (Scale Zero to Millions):** Choose NoSQL for specific justified reasons -- unstructured data, super-low latency, massive volume.
- **Ch 6 (Key-Value Store):** Dedicated deep-dive. LSM tree storage engine (commit log -> memtable -> SSTable). Used by Amazon Dynamo, Cassandra, BigTable.
- **Ch 12 (Chat System):** KV store (HBase for Facebook Messenger, Cassandra for Discord) for chat history. Horizontal scaling, low latency, handles long-tail data pattern.
- **Ch 13 (Search Autocomplete):** Trie DB can use KV store where key=prefix, value=top-k list.

### Blob Storage

**What it is:** Storage optimized for large binary objects (Binary Large Objects) like videos, images, and files. Highly durable and scalable. Example: Amazon S3.

**When to use:** Storing large binary files -- videos, raw uploads, file blocks.

**Chapters that reference it:**
- **Ch 14 (YouTube):** Amazon S3 for both original and transcoded video storage. Cross-region replication for durability.
- **Ch 15 (Google Drive):** Amazon S3 with cross-region replication for file block storage. Cold storage (S3 Glacier) for inactive data.

### Graph Databases

**What it is:** Databases optimized for storing and querying relationships between entities. Efficient for traversal operations like friend-of-friend queries.

**Chapters that reference it:**
- **Ch 11 (News Feed):** Graph DB (Neo4j, Amazon Neptune, JanusGraph) for friend/follower relationships and recommendations. Fanout service fetches friend IDs from graph DB.

**Key tradeoffs:**
- Pro: Optimized for relationship traversal and recommendations.
- Con: Specialized infrastructure; less mature tooling than relational DBs.

---

## 6. Load Management

### Load Balancing

**What it is:** A component that distributes incoming traffic evenly across multiple servers. Users connect to the load balancer's public IP; web servers use private IPs behind it.

**When to use:** Multiple servers serving traffic; need failover and even load distribution.

**Chapters that reference it:**
- **Ch 1 (Scale Zero to Millions):** Core infrastructure. Health checks detect failed servers; automatic failover.
- **Ch 8 (URL Shortener):** Load balancer in front of web servers for both shortening and redirect traffic.
- **Ch 10 (Notification System):** Load balancer in front of notification servers.
- **Ch 11 (News Feed):** Load balancer for web tier.
- **Ch 12 (Chat System):** Load balancer routes HTTP to stateless API servers. Chat servers use service discovery instead.
- **Ch 14 (YouTube):** Load balancer for API server tier.
- **Ch 15 (Google Drive):** Active-passive load balancer pair with heartbeat for failover.

**Key tradeoffs:**
- Pro: Automatic failover; easy to add capacity; improved security (servers behind private IPs).
- Con: Adds infrastructure to manage; LB itself must be made redundant; slight added latency.

### Rate Limiting

**What it is:** Controlling the rate of traffic from clients by limiting requests allowed over a specified period. Returns HTTP 429 (Too Many Requests) when threshold exceeded.

**When to use:** Public-facing APIs; protection against DoS/abuse; controlling third-party API costs; preventing notification fatigue.

**Chapters that reference it:**
- **Ch 4 (Rate Limiter):** Dedicated deep-dive. Five algorithms compared: token bucket (Amazon, Stripe), leaking bucket (Shopify), fixed window counter, sliding window log, sliding window counter (Cloudflare). Redis INCR+EXPIRE for counters.
- **Ch 10 (Notification System):** Per-user frequency caps to prevent notification fatigue and mass opt-outs.
- **Ch 11 (News Feed):** Rate limiting on post creation to prevent spam.
- **Ch 8 (URL Shortener):** Rate limiting recommended to prevent malicious mass-shortening.

**Key tradeoffs:**
- Pro: Prevents DoS and abuse; reduces cost; protects servers from overload.
- Con: Adds latency to every request; requires tuning (too strict drops valid traffic, too loose is ineffective); Redis dependency.

---

## 7. Unique Identification

### Twitter Snowflake ID

**What it is:** A 64-bit ID composed of: 1 sign bit + 41 timestamp bits + 5 datacenter bits + 5 machine bits + 12 sequence bits. Generates unique, time-sortable, numeric IDs without coordination between servers. Supports 4,096 IDs per millisecond per machine.

**When to use:** Systems needing 64-bit numeric, time-sortable IDs at high throughput in a distributed environment.

**Chapters that reference it:**
- **Ch 7 (Unique ID Generator):** Dedicated deep-dive. Compared against multi-master replication, UUID, and ticket server. Snowflake recommended for most distributed ID needs.
- **Ch 8 (URL Shortener):** Distributed unique ID generator required for base-62 conversion approach. Snowflake referenced.
- **Ch 12 (Chat System):** Message ID generation. Local sequence number generator preferred for per-channel ordering (simpler than global Snowflake).

**Key tradeoffs:**
- Pro: 64-bit, numeric, time-sortable; no coordination needed at runtime; 4M+ IDs/sec/machine.
- Con: Requires NTP clock synchronization; 69-year lifespan from epoch; datacenter/machine ID changes need careful review.

### UUID

**What it is:** A 128-bit universally unique identifier generated independently per server with extremely low collision probability.

**When to use:** When uniqueness is the only requirement; no constraints on size, sortability, or numeric format.

**Chapters that reference it:**
- **Ch 7 (Unique ID Generator):** Evaluated and rejected when requirements specify 64-bit, numeric, time-sortable IDs.

**Key tradeoffs:**
- Pro: Simple; no coordination; extremely low collision probability.
- Con: 128 bits (not 64-bit); not time-sortable; may be non-numeric.

### Hash-Based IDs (Base 62 / CRC32 / MD5 / SHA-1)

**What it is:** Using hash functions to generate short identifiers from input data. Base 62 converts numeric IDs to compact strings using [0-9, a-z, A-Z].

**Chapters that reference it:**
- **Ch 8 (URL Shortener):** Two approaches compared: base-62 conversion (collision-free but requires ID generator) vs. hash+collision resolution (no ID generator but requires DB checks). 62^7 = ~3.5 trillion supports 10-year capacity.

**Key tradeoffs:**
- Base 62: No collisions, but variable length and predictable sequential IDs.
- Hash+collision: Fixed length and unpredictable, but collision resolution is expensive.

---

## 8. Search & Indexing

### Trie (Prefix Tree)

**What it is:** A tree-like data structure designed for string retrieval where each node stores a character and has up to 26 children. Optimized for prefix-based lookups. With top-k caching at each node and prefix length limiting, achieves O(1) query time.

**When to use:** Prefix-based autocomplete/typeahead at scale with strict latency requirements (<100ms).

**Chapters that reference it:**
- **Ch 13 (Search Autocomplete):** Core data structure. Naive trie is O(p+c+c*log(c)); optimized trie with cached top-k at each node is O(1). Built offline by workers from aggregated analytics data. Sharded via shard map manager using historical data distribution.

**Key tradeoffs:**
- Pro: O(1) prefix lookup with optimizations; natural prefix grouping; can be sharded by prefix ranges.
- Con: High memory usage (top-k at every node); complex to serialize/persist; stale by aggregation window.

### Bloom Filter

**What it is:** A probabilistic data structure that tests whether an element might be in a set. Has false positives but never false negatives. Extremely space-efficient with O(1) lookup.

**When to use:** Avoiding unnecessary disk reads; speeding up existence checks before expensive DB queries.

**Chapters that reference it:**
- **Ch 6 (Key-Value Store):** Used in read path to identify which SSTable might contain a key, eliminating unnecessary disk I/O.
- **Ch 8 (URL Shortener):** Optional optimization to speed up collision checks in hash+collision resolution approach.
- **Ch 9 (Web Crawler):** Used in "URL Seen?" component to track visited URLs and prevent infinite loops. Space-efficient at billions of URLs.

**Key tradeoffs:**
- Pro: Extremely space-efficient; O(1) lookup; dramatically reduces unnecessary disk reads or DB queries.
- Con: False positives possible (extra reads, no data loss); cannot delete entries from standard bloom filter; requires tuning for expected dataset size.

### Inverted Index

**What it is:** A data structure mapping content (words, terms) to their locations in documents, enabling fast full-text search. (Referenced implicitly in search-related chapters.)

**Chapters that reference it:**
- **Ch 9 (Web Crawler):** Crawler produces raw content for search engine indexing pipeline. Inverted index mentioned as the next capability needed after crawling.

---

## 9. Reliability

### Failover

**What it is:** The process of automatically switching to a redundant server or component when the primary fails. Includes master-to-slave promotion for databases and load balancer health-check-based rerouting for web servers.

**When to use:** Every production system -- every component should have a failover strategy.

**Chapters that reference it:**
- **Ch 1 (Scale Zero to Millions):** Load balancer reroutes to healthy servers; slave promoted to master on master failure; multi-DC failover via geoDNS.
- **Ch 6 (Key-Value Store):** Coordinator failover (any node can be coordinator); cross-DC replication for DC-level failover.
- **Ch 14 (YouTube):** Every pipeline component has error recovery. Metadata DB master-slave failover. CDN provider handles edge failover.
- **Ch 15 (Google Drive):** Active-passive load balancer with heartbeat; metadata DB slave promotion; S3 cross-region replication.

### Heartbeat

**What it is:** A periodic signal sent by a component to indicate it is alive. Used for failure detection -- if heartbeats stop for a predefined period, the component is considered failed.

**When to use:** Distributed systems needing decentralized failure detection or presence tracking.

**Chapters that reference it:**
- **Ch 6 (Key-Value Store):** Part of gossip protocol. Each node maintains heartbeat counter; stale counters trigger failure marking.
- **Ch 12 (Chat System):** Client sends heartbeat every 5 seconds to presence server; offline after 30 seconds without heartbeat. Prevents flapping from intermittent disconnects.
- **Ch 15 (Google Drive):** Active-passive load balancer uses heartbeat to detect primary failure.

### Gossip Protocol

**What it is:** A decentralized failure detection method where each node maintains a membership list with heartbeat counters. Nodes periodically send heartbeats to random peers, which propagate to others. Stale counters trigger failure suspicion.

**When to use:** Large distributed systems needing decentralized, scalable failure detection without a single point of failure.

**Chapters that reference it:**
- **Ch 6 (Key-Value Store):** Core failure detection mechanism. Each node maintains membership list. Requires multiple independent confirmations before marking a node down. Used by Amazon Dynamo and Cassandra.

**Key tradeoffs:**
- Pro: Decentralized (no SPOF); scales well to large clusters.
- Con: Detection is eventual, not instant; false positives possible during transient network issues.

### Merkle Trees

**What it is:** A hash tree where non-leaf nodes are labeled with the hash of their children. Used for efficient inconsistency detection between replicas -- compare root hashes first, then traverse down to find only divergent data segments.

**When to use:** Detecting and repairing data divergence between replicas after permanent failures.

**Chapters that reference it:**
- **Ch 6 (Key-Value Store):** Anti-entropy mechanism for permanent failure handling. Synchronization is proportional to differences, not total data size. Used by Dynamo, Cassandra, BitTorrent.

**Key tradeoffs:**
- Pro: Data synchronized proportional to differences; logarithmic traversal to find inconsistencies.
- Con: Tree must be built and maintained for each replica; bucket size tuning needed.

### Hinted Handoff (Sloppy Quorum)

**What it is:** When a node is unavailable, a healthy stand-in node temporarily handles its requests and stores a "hint" that the data belongs elsewhere. When the original node recovers, the data is handed back.

**When to use:** Maintaining availability during transient node failures in AP systems.

**Chapters that reference it:**
- **Ch 6 (Key-Value Store):** Paired with sloppy quorum. First W healthy servers handle writes; data handed back on recovery. Used by Amazon Dynamo.

**Key tradeoffs:**
- Pro: Maintains availability during temporary outages; automatic recovery on node return.
- Con: Data temporarily on wrong server; slight inconsistency window; extra bookkeeping.

---

## 10. Estimation

### QPS Calculation

**What it is:** Estimating queries per second from DAU and per-user actions. Formula: `DAU * actions_per_user / 86,400`. Peak QPS is typically 2x-10x average.

**When to use:** Every system design interview to validate feasibility and size infrastructure.

**Chapters that reference it:**
- **Ch 2 (Back-of-Envelope Estimation):** Dedicated chapter. Worked example: Twitter -- 150M DAU, 2 tweets/day = ~3,500 QPS, peak ~7,000.
- **Ch 8 (URL Shortener):** 100M URLs/day = ~1,160 writes/sec; 10:1 ratio = ~11,600 reads/sec.
- **Ch 9 (Web Crawler):** 1B pages/month = ~400 pages/sec average; peak ~800.
- **Ch 12 (Chat System):** 50M DAU, ~2B messages/day.
- **Ch 13 (Search Autocomplete):** 10M DAU, 10 searches/day, 20 chars each = ~24,000 QPS; peak ~48,000.
- **Ch 14 (YouTube):** 5M DAU, CDN cost estimated at $150K/day.
- **Ch 15 (Google Drive):** 10M DAU, 2 uploads/day = ~240 QPS; peak ~480.

**Key tradeoffs:**
- Pro: Quick feasibility check; identifies order-of-magnitude issues early.
- Con: Imprecise by nature; depends on quality of assumptions.

### Storage Estimation

**What it is:** Projecting storage needs by calculating `daily_write_volume * retention_period`. Factor in replication (typically 3x) and compression.

**When to use:** Determining whether data fits on one server or requires distributed storage.

**Chapters that reference it:**
- **Ch 2 (Back-of-Envelope Estimation):** Twitter example: 30 TB/day media storage; ~55 PB over 5 years.
- **Ch 8 (URL Shortener):** 365 billion records over 10 years = 365 TB.
- **Ch 9 (Web Crawler):** 500 TB/month; 30 PB over 5 years.
- **Ch 12 (Chat System):** ~200 GB/day messages; ~73 TB/year.
- **Ch 14 (YouTube):** 150 TB/day for video uploads.
- **Ch 15 (Google Drive):** 500 PB total allocated storage for 50M users.

### Bandwidth Estimation

**What it is:** Calculating network throughput requirements: `QPS * average_object_size`. Used to determine whether network is the bottleneck.

**When to use:** Systems with large media payloads (video, images); CDN sizing; network capacity planning.

**Chapters that reference it:**
- **Ch 2 (Back-of-Envelope Estimation):** Key estimation type. Compression can reduce bandwidth needs significantly (~2-10us for 1KB).
- **Ch 14 (YouTube):** CDN bandwidth is the dominant cost factor ($0.02/GB, $150K/day at 5M DAU).

---

## Cross-Cutting Patterns (Appearing in 5+ Chapters)

| Technique | Chapters |
|-----------|----------|
| Load Balancer | 1, 8, 10, 11, 12, 14, 15 |
| Message Queue | 1, 4, 10, 11, 12, 14 |
| Cache (Redis/Memcached) | 1, 8, 10, 11, 14, 15 |
| CDN | 1, 11, 13, 14, 15 |
| Database Replication | 1, 14, 15 |
| Database Sharding | 1, 8, 11, 13, 14, 15 |
| Consistent Hashing | 1, 5, 6, 9, 11 |
| Rate Limiting | 4, 8, 10, 11 |
| Bloom Filter | 6, 8, 9 |
| QPS/Storage Estimation | 2, 8, 9, 12, 13, 14, 15 |
| Stateless Web Tier | 1, 8, 11, 14, 15 |
