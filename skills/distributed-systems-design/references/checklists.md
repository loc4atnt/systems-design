# System Design Checklists

Consolidated from all 15 chapters into reusable tools for any design problem.

---

## 1. Universal Design Review Checklist

Use this master checklist to audit ANY system design for completeness, correctness, and production-readiness.

### Completeness -- Are all required components present?

- [ ] **Load balancer** in front of web/API servers?
- [ ] **Multiple web/API servers** (not a single server)?
- [ ] **Database** with replication (master-slave or equivalent)?
- [ ] **Cache layer** (Redis/Memcached) for frequently read data?
- [ ] **CDN** for static assets or media content?
- [ ] **Message queue** for async/decoupled processing?
- [ ] **Logging, monitoring, and metrics** infrastructure?
- [ ] **Rate limiting** on public-facing APIs?
- [ ] **Authentication and authorization** on all endpoints?
- [ ] **Notification mechanism** for relevant events (push, email, SMS)?
- [ ] All **API endpoints** defined with method, parameters, and response?
- [ ] **Data model** defined (tables, fields, relationships)?
- [ ] **Back-of-envelope estimation** performed (QPS, storage, bandwidth)?

### Scalability -- Can the system grow?

- [ ] **Horizontal scaling path** exists for web tier (stateless servers)?
- [ ] **Database scaling** strategy discussed (read replicas, sharding)?
- [ ] **Cache scaling** strategy (distributed cache, not single node)?
- [ ] Can handle **10x current load** by adding servers?
- [ ] **Autoscaling** mentioned for compute tier?
- [ ] **Consistent hashing** used where data/requests are distributed?
- [ ] **Sharding key** chosen and justified (even distribution, no hotspots)?
- [ ] **Message queue** allows independent scaling of producers and consumers?

### Reliability -- Will it survive failures?

- [ ] **No single point of failure** at any tier?
- [ ] **Web server failover** handled by load balancer?
- [ ] **Database failover** defined (slave promoted to master)?
- [ ] **Cache failover** (multiple cache nodes, not single SPOF)?
- [ ] **Multi-data center** strategy for disaster recovery?
- [ ] **Data replicated** across multiple locations?
- [ ] **Retry mechanism** with limits for failed operations?
- [ ] **Graceful degradation** when a dependency is down?

### Data Management -- Is data handled correctly?

- [ ] **Storage choice justified** (SQL vs NoSQL vs blob storage)?
- [ ] **Partitioning/sharding strategy** defined for large datasets?
- [ ] **Replication strategy** defined (N replicas, cross-DC)?
- [ ] **Consistency model** explicitly chosen (strong, eventual, tunable)?
- [ ] **Data retention** and archival strategy (cold storage)?
- [ ] **Deduplication** where applicable?
- [ ] **Backup and recovery** plan?

### API Design -- Are APIs well-defined?

- [ ] **RESTful** endpoints with proper HTTP methods?
- [ ] **Versioning** in the API path (e.g., `/v1/`)?
- [ ] **Pagination** for list endpoints?
- [ ] **Rate limiting headers** returned (X-Ratelimit-Remaining, Retry-After)?
- [ ] **Authentication** on every request (auth_token, API key)?
- [ ] **Error responses** with meaningful status codes (400, 401, 404, 429, 500)?

### Security -- Is the system protected?

- [ ] **Authentication** layer (auth_token, appKey/appSecret)?
- [ ] **Rate limiting** to prevent abuse and DoS?
- [ ] **Encryption in transit** (HTTPS/TLS)?
- [ ] **Encryption at rest** where required?
- [ ] **Pre-signed URLs** for direct-to-storage uploads?
- [ ] **Input validation** on all API endpoints?
- [ ] **No secrets in client code** (all sensitive logic server-side)?

### Operations -- Is the system observable?

- [ ] **Monitoring** for key metrics (QPS, latency, error rates, queue depth)?
- [ ] **Alerting** when thresholds are breached?
- [ ] **Centralized logging** for debugging?
- [ ] **Health checks** on every component?
- [ ] **CI/CD pipeline** for deployments?

---

## 2. Scoping Questions Checklist

Universal clarifying questions to ask before designing ANY system. Spend 3-10 minutes on this.

### Scale

- [ ] How many **DAU** (Daily Active Users)?
- [ ] How many **MAU** (Monthly Active Users)? What is the DAU/MAU ratio?
- [ ] What are the **read and write QPS**? What is the read:write ratio?
- [ ] What is the **anticipated growth** (3 months, 6 months, 1 year)?
- [ ] How much **data** will be stored? For how long (retention period)?
- [ ] What is the **peak traffic** pattern (2x? 10x average)?

### Features

- [ ] What **specific features** are in scope for this design?
- [ ] What features are explicitly **out of scope**?
- [ ] Is this a **mobile app, web app, or both**?
- [ ] What **content types** are involved (text, images, video, files)?

### Constraints

- [ ] What are the **latency requirements** (sub-100ms? sub-1s?)?
- [ ] What **consistency model** is needed (strong? eventual? tunable)?
- [ ] What **availability SLA** is required (99.9%? 99.99%?)?
- [ ] Is there a **geographic distribution** requirement (multi-region)?

### Non-Functional Requirements

- [ ] **Reliability**: Can we lose data? (usually no)
- [ ] **Availability**: What downtime is acceptable?
- [ ] **Durability**: How many copies of data?
- [ ] **Security**: Encryption? Authentication? Compliance?
- [ ] Is the user base **geographically distributed**?
- [ ] What **existing infrastructure** can we leverage (cloud, CDN, message queues)?

### Write Down Assumptions

- [ ] All assumptions **documented** before calculating?
- [ ] Interviewer has **confirmed or acknowledged** each assumption?

---

## 3. Back-of-Envelope Estimation Template

Reusable calculation framework. Always label units. Always round.

### Step 1: State Assumptions

| Assumption | Value |
|------------|-------|
| MAU | ___ |
| DAU/MAU ratio | ___% (typically 20%-60%) |
| Actions per user per day | ___ |
| Average object size | ___ bytes |
| Data retention period | ___ years |
| Availability SLA | ___% |

### Step 2: Calculate QPS

| Metric | Formula | Result |
|--------|---------|--------|
| DAU | MAU x DAU_ratio | ___ |
| Average QPS | DAU x actions_per_user / 86,400 | ___ req/sec |
| Peak QPS | Average QPS x 2 (or up to 10x) | ___ req/sec |
| Read QPS | QPS x read_ratio | ___ req/sec |
| Write QPS | QPS x write_ratio | ___ req/sec |

### Step 3: Calculate Storage

| Metric | Formula | Result |
|--------|---------|--------|
| Daily storage | DAU x actions x object_size | ___ GB/day |
| Monthly storage | Daily x 30 | ___ TB/month |
| N-year storage | Daily x 365 x N | ___ TB or PB |
| With replication (3x) | N-year storage x 3 | ___ TB or PB |

### Step 4: Calculate Bandwidth

| Metric | Formula | Result |
|--------|---------|--------|
| Incoming (write) | Write QPS x average_object_size | ___ MB/s |
| Outgoing (read) | Read QPS x average_object_size | ___ MB/s |

### Step 5: Calculate Cache

| Metric | Formula | Result |
|--------|---------|--------|
| Daily read data | Read QPS x 86,400 x average_object_size | ___ GB/day |
| Cache size (80/20 rule) | Daily read data x 20% | ___ GB |

### Handy Constants

| Constant | Value |
|----------|-------|
| Seconds per day | 86,400 (~100,000 for rounding) |
| Seconds per month | ~2.5 million |
| Days per year | 365 |

### Availability Reference

| Availability | Downtime/Year |
|-------------|---------------|
| 99% (two nines) | 3.65 days |
| 99.9% (three nines) | 8.77 hours |
| 99.99% (four nines) | 52.60 minutes |
| 99.999% (five nines) | 5.26 minutes |

### Latency Reference (Order of Magnitude)

| Operation | Latency |
|-----------|---------|
| L1 cache reference | ~1 ns |
| Main memory reference | ~100 ns |
| SSD random read | ~16 us |
| Read 1 MB from memory | ~3 us |
| Read 1 MB from SSD | ~49 us |
| Read 1 MB from disk | ~825 us |
| Datacenter round trip | ~500 us |
| Cross-continent round trip | ~150 ms |

---

## 4. Component Selection Decision Tree

When to add each component to your design, based on the problem signals.

### Cache (Redis / Memcached)

Add when:
- Read:write ratio is high (>5:1)
- Same data queried repeatedly
- Latency requirement is sub-10ms for reads
- Database CPU is a bottleneck on reads

Do NOT add when:
- Data changes on every request
- Write-heavy workload with no repeated reads
- Strong consistency is required and cache invalidation is unacceptable

Configuration: Read-through strategy. Set TTL (not too short, not too long). Use LRU eviction. Multiple cache nodes (no single SPOF).

### CDN

Add when:
- Serving static assets (images, CSS, JS, video) to geographically distributed users
- Media/video streaming is a core feature
- Origin servers are bandwidth-constrained

Do NOT add when:
- Small, single-region user base
- All content is dynamic with no static assets
- Content is infrequently accessed (CDN cost > benefit)

Configuration: Set appropriate TTL. Use object versioning for invalidation. Have fallback to origin on CDN outage.

### Message Queue (Kafka / RabbitMQ / SQS)

Add when:
- Components need to be decoupled for independent scaling
- Async processing is needed (transcoding, notifications, fanout)
- System must handle burst traffic (queue as buffer)
- One component being slow/down should not block others

Do NOT add when:
- All operations require synchronous immediate response
- System is simple enough for direct calls
- Latency of even a few ms is unacceptable

Configuration: Separate queues per concern (e.g., per notification channel). Monitor queue depth. Set up dead-letter queue for failed messages.

### Database Sharding

Add when:
- Single database cannot handle the data volume or write throughput
- Storage estimate exceeds single-server capacity (~1-10 TB)
- Write QPS exceeds single-master capacity

Do NOT add when:
- Data fits comfortably on a single server
- Cross-record joins are frequent and critical
- Read replicas alone can solve the bottleneck

Configuration: Choose sharding key that distributes evenly. Use consistent hashing. Plan for resharding. Watch for celebrity/hotspot key problem.

### Load Balancer

Add when:
- More than one web/API server exists (always at scale)
- Need failover when a server goes down
- Need to distribute traffic evenly

Configuration: Use health checks. Web servers use private IPs. Consider redundant (active-passive) load balancers.

### Database Replication (Master-Slave)

Add when:
- Read-heavy workload (most applications)
- Need data redundancy and failover
- Single database is a SPOF

Configuration: Writes to master, reads distributed to slaves. Define failover plan (promote slave to master). Monitor replication lag.

### Rate Limiter

Add when:
- Public-facing APIs exist
- Need protection from DoS, abuse, or bots
- Third-party API costs must be controlled
- Users should not overwhelm the system

Configuration: Server-side or middleware (not client-side). Use Redis for counters. Return HTTP 429 with rate-limit headers. Externalize rules.

### Consistent Hashing

Add when:
- Data/requests must be distributed across a dynamic set of servers
- Servers are added/removed and you need minimal data redistribution
- Building a distributed cache, sharded database, or load balancer

Configuration: Use virtual nodes (100-200 per server). Clockwise lookup. Affected-key detection for add/remove operations.

### WebSocket

Add when:
- Real-time bidirectional communication is needed (chat, live updates)
- Server must push data to clients without polling

Do NOT add when:
- Communication is request-response only
- Notifications are infrequent and unidirectional (use long polling instead)

### Notification Service (Push/SMS/Email)

Add when:
- Users need to be informed of events asynchronously
- System has multiple notification channels (mobile push, SMS, email)

Configuration: Separate queues per channel. Retry with limits. Notification log for persistence. Deduplication by event ID. User opt-in/opt-out settings. Rate limiting per user.

### Bloom Filter

Add when:
- Need space-efficient membership testing (URL dedup, collision checking, SSTable lookup)
- False positives are acceptable but false negatives are not

Do NOT add when:
- Exact membership testing is required
- Dataset is small enough for a hash set

### Graph Database

Add when:
- Friend/follower relationships need traversal
- Friend-of-friend recommendations are a feature

Do NOT add when:
- Simple flat friend lists with no relationship queries

---

## 5. Red Flags Master List

Top anti-patterns consolidated from all 15 chapters, organized by category.

### Architecture Anti-Patterns

| Red Flag | Severity | Found In |
|----------|----------|----------|
| Everything on a single server | Critical | Ch. 1, 12, 15 |
| No load balancer despite multiple servers | High | Ch. 1, 8, 11 |
| Single point of failure at any tier | High | Ch. 1, 6, 7, 10 |
| Stateful web servers (session stored locally) | High | Ch. 1 |
| Designing in silence (not collaborating with interviewer) | High | Ch. 3 |
| Jumping to solution without clarifying requirements | Critical | Ch. 3, every chapter |
| Over-engineering beyond current requirements | High | Ch. 3 |
| Saying "my design is perfect, nothing to improve" | High | Ch. 3 |

### Data Layer Anti-Patterns

| Red Flag | Severity | Found In |
|----------|----------|----------|
| No cache despite high read:write ratio | High | Ch. 1, 8, 11 |
| Single database with no replication | High | Ch. 1, 6 |
| Using relational DB for everything at scale (chat history, KV store) | High | Ch. 6, 12 |
| Sharding key causes hot partitions (celebrity problem) | High | Ch. 1, 5, 11 |
| No CAP analysis for distributed data store | High | Ch. 6 |
| Claiming a CA system in a distributed context | High | Ch. 6 |
| W + R <= N but claiming strong consistency | High | Ch. 6 |
| All replicas in same data center | High | Ch. 6 |
| No conflict resolution with eventual consistency | High | Ch. 6 |
| No commit log in write path (data loss on crash) | High | Ch. 6 |
| Using `hash(key) % N` with dynamic server pool | Critical | Ch. 5 |
| Consistent hashing without virtual nodes | High | Ch. 5 |
| SQL LIKE queries at scale for prefix matching | High | Ch. 13 |
| Re-uploading entire file on every edit (no delta sync) | High | Ch. 15 |
| Using NoSQL for metadata requiring ACID guarantees | High | Ch. 15 |

### API and Protocol Anti-Patterns

| Red Flag | Severity | Found In |
|----------|----------|----------|
| Client-side only rate limiting | High | Ch. 4 |
| No rate-limit response headers (HTTP 429) | Medium | Ch. 4 |
| Using database for rate-limit counters (too slow) | High | Ch. 4 |
| Naive read-then-write counter update (race condition) | High | Ch. 4 |
| Using HTTP polling for real-time chat | High | Ch. 12 |
| Video streaming through API servers instead of CDN | Critical | Ch. 14 |
| No pre-signed URLs for large file uploads | Medium | Ch. 14 |

### Scaling Anti-Patterns

| Red Flag | Severity | Found In |
|----------|----------|----------|
| No monitoring or logging | Medium | Ch. 1, 3 |
| Vertical scaling as the only strategy | High | Ch. 1 |
| Pure push fan-out for celebrity users (hotkey problem) | High | Ch. 11 |
| Entire URL frontier in memory (web crawler) | High | Ch. 9 |
| Single-server crawler for billion-page crawl | High | Ch. 9 |
| No browser caching for autocomplete results | Medium | Ch. 13 |
| Updating trie in real-time on every query | High | Ch. 13 |
| Naive alphabetic sharding (a-m, n-z) | Medium | Ch. 13 |
| All videos served from CDN regardless of popularity | Medium | Ch. 14 |

### Reliability Anti-Patterns

| Red Flag | Severity | Found In |
|----------|----------|----------|
| No retry mechanism for failed operations | High | Ch. 10, 14 |
| No notification log/persistence layer | High | Ch. 10 |
| No deduplication for notifications/messages | Medium | Ch. 10 |
| Assuming exactly-once delivery in distributed systems | Medium | Ch. 10 |
| No offline support for mobile clients | Medium | Ch. 15 |
| No sync conflict resolution for shared files | Medium | Ch. 15 |
| Marking user offline on every TCP disconnect (presence flapping) | Medium | Ch. 12 |
| Using created_at for message ordering instead of unique message ID | Medium | Ch. 12 |

### Missing Component Anti-Patterns

| Red Flag | Severity | Found In |
|----------|----------|----------|
| No politeness enforcement in web crawler | Critical | Ch. 9 |
| No robots.txt compliance in web crawler | Critical | Ch. 9 |
| No URL/content deduplication in web crawler | High | Ch. 9 |
| No DNS cache in web crawler | Medium | Ch. 9 |
| No filter layer for inappropriate autocomplete suggestions | High | Ch. 13 |
| No video transcoding (serving only original format) | Critical | Ch. 14 |
| Single notification queue for all channels (no isolation) | High | Ch. 10 |
| No user opt-out mechanism for notifications | High | Ch. 10 |
| No encryption for files stored in cloud | High | Ch. 15 |

---

## Quick Reference: The 4-Step Interview Framework

| Step | Time (45 min) | Key Actions |
|------|---------------|-------------|
| 1. Scope | 3-10 min | Ask clarifying questions (Section 2 above). Write down assumptions. |
| 2. High-level design | 10-15 min | Draw box diagrams. Walk through use cases. Get interviewer buy-in. |
| 3. Deep dive | 10-25 min | Prioritize 2-3 components based on interviewer cues. Discuss tradeoffs. |
| 4. Wrap up | 3-5 min | Identify bottlenecks. Discuss failures. Mention monitoring. Propose improvements. |

**Always**: Think out loud. Treat interviewer as teammate. Never say the design is perfect.
