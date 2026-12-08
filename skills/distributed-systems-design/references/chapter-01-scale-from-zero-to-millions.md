# Chapter 1: Scale From Zero To Millions Of Users

> **Scale note.** This chapter lists scaling steps in the order they are usually needed. It is a map, not a to-do list: take a step only when a measurement or a stated requirement calls for it. Most systems stop after the first few. The ordered, cost-aware version of this ladder for small and mid-sized systems is in the `centralized-systems-design` skill (`graduation.md`). Also read `updates-since-the-classics.md` alongside this chapter.

## DECISION GATE
**This chapter applies when ANY are true:**
- [ ] System needs to grow from a single server to supporting millions of users
- [ ] Designing a new system and need to plan for scaling from day one
- [ ] Existing system is hitting performance or availability limits
- [ ] Need to choose between vertical and horizontal scaling strategies
- [ ] System must handle increasing traffic across multiple geographic regions
- [ ] Need a foundational architecture walkthrough for a system design interview

**This chapter does NOT apply when:**
- [ ] System is a single-user local application with no network requirements
- [ ] Designing a purely embedded or offline system
- [ ] Already operating at scale and need deep-dive into a specific component (e.g., only rate limiting or only consistent hashing)

## DETECTION CHECKLIST
Signs this chapter's knowledge is needed:
- [ ] Design has everything running on a single server (web, DB, cache)
- [ ] No load balancer present despite multiple web servers being needed
- [ ] Single database with no replication or failover strategy
- [ ] No caching layer despite repeated database reads
- [ ] Static assets served directly from web servers instead of CDN
- [ ] Session state stored on individual web servers (stateful web tier)
- [ ] No discussion of what happens when a server or database goes offline
- [ ] No message queue for decoupling long-running or async tasks
- [ ] No logging, monitoring, or metrics infrastructure mentioned
- [ ] No database sharding strategy despite large and growing data volume
- [ ] No multi-data-center strategy despite international user base

## PROBLEM -> COMPONENT FIT TABLE
| Problem/Requirement | Component/Technique | Why It Fits | Tradeoff |
|---------------------|---------------------|-------------|----------|
| Single server handling all traffic | Separate web tier and data tier | Allows independent scaling of each tier | Added network latency between tiers; operational complexity |
| Web server is a single point of failure | Load balancer + multiple web servers | Distributes traffic; failover if one server dies | Cost of additional servers; load balancer itself can become SPOF if not redundant |
| Single database with no redundancy | Database replication (master/slave) | Writes to master, reads distributed across slaves; data preserved if one node fails | Replication lag; complexity of failover promotion |
| High read volume hitting database | Cache layer (Redis/Memcached) | Serves frequently read data from memory; sub-millisecond latency | Data can become stale; cache invalidation complexity; volatile memory means data loss on restart |
| Slow static content delivery for geographically dispersed users | Content Delivery Network (CDN) | Serves static files from edge servers closest to users | Cost of CDN provider; cache invalidation complexity; TTL tuning needed |
| Session data stored on individual web servers | Stateless web tier + shared session store | Any server can handle any request; enables autoscaling | Additional infrastructure for shared store; slight latency to fetch session |
| Users in multiple geographic regions | Multiple data centers with geoDNS | Routes users to nearest DC; failover if one DC goes down | Data synchronization across DCs; deployment complexity; testing across locations |
| Tightly coupled components that cannot scale independently | Message queue | Decouples producers and consumers; buffer for async processing | Added latency for async tasks; message ordering and delivery guarantees add complexity |
| Database too large for a single server | Database sharding (horizontal scaling) | Distributes data across multiple servers | Resharding complexity; cross-shard joins difficult; celebrity/hotspot key problem |
| Need to choose between SQL and NoSQL | Relational (SQL) vs Non-relational (NoSQL) database | SQL for structured relational data; NoSQL for unstructured, super-low latency, or massive scale | SQL: harder to scale horizontally; NoSQL: no join support, less mature ecosystem |

## IMPLEMENTATION CHECKLIST

### Before Starting (Scope the Problem)
- [ ] What is the expected user base? (hundreds, thousands, millions?)
- [ ] What is the read-to-write ratio?
- [ ] What are the latency requirements?
- [ ] Is the user base geographically distributed?
- [ ] What types of data will be stored? (structured/relational vs unstructured?)
- [ ] Are there static assets (images, videos, CSS, JS) to serve?
- [ ] Are there long-running or async tasks?

### High-Level Design Steps
- [ ] Step 1: Start with a single server setup (web server + database on one machine)
  - Verify: DNS resolution works; request flow returns HTML/JSON correctly
- [ ] Step 2: Separate web tier and data tier onto different servers
  - Verify: Web server and database can be scaled independently
- [ ] Step 3: Choose database type (SQL vs NoSQL)
  - Verify: Choice matches data model (relational vs unstructured), latency, and scale needs
- [ ] Step 4: Add a load balancer in front of multiple web servers
  - Verify: Users connect to public IP of load balancer; web servers use private IPs; traffic re-routes if a server goes down
- [ ] Step 5: Add database replication (master-slave)
  - Verify: Writes go to master; reads distributed to slaves; failover works if master or slave goes offline
- [ ] Step 6: Add a cache layer
  - Verify: Read-through cache strategy works; expiration policy set; cache miss falls through to DB
- [ ] Step 7: Add a CDN for static assets
  - Verify: Static files served from CDN edge servers; TTL configured; fallback to origin works
- [ ] Step 8: Make web tier stateless (move session data to shared store)
  - Verify: Any web server can handle any user request; autoscaling works

### Deep Dive Steps
- [ ] Step 1: Add multiple data centers with geoDNS routing
  - Verify: Users routed to nearest DC; failover redirects all traffic to healthy DC; data synchronized across DCs
- [ ] Step 2: Add message queues for decoupling
  - Verify: Producers and consumers scale independently; system remains functional if consumer is temporarily down
- [ ] Step 3: Add logging, monitoring, metrics, and automation tools
  - Verify: Error logs aggregated centrally; host-level and business metrics collected; CI/CD pipeline operational
- [ ] Step 4: Scale the database via sharding
  - Verify: Sharding key distributes data evenly; no hot partitions; resharding strategy defined
- [ ] Step 5: Move non-relational data to NoSQL store
  - Verify: Reduces load on relational DB; appropriate data types moved

### After Design (Wrap-Up)
- [ ] Addressed single points of failure at every tier?
- [ ] Discussed failover scenarios for web servers, databases, cache, and data centers?
- [ ] Mentioned monitoring, logging, and alerting?
- [ ] Explained how system handles 10x traffic growth?
- [ ] Discussed tradeoffs made (SQL vs NoSQL, vertical vs horizontal scaling, cache consistency)?
- [ ] Bonus: Mentioned consistent hashing for resharding

## KEY CONCEPTS

### Vertical Scaling
**Definition:** Referred to as "scale up," means the process of adding more power (CPU, RAM, etc.) to your servers.
**When to use:** Traffic is low; simplicity is the main advantage.
**When NOT to use:** Large-scale applications; when failover/redundancy is required.
**Correct usage:** Use for early-stage applications or components that are hard to distribute.
**Misuse indicators:** Using vertical scaling as the sole strategy for a growing system; single server handling millions of users.
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Simple; no code changes needed | Hard limit on CPU/RAM for a single machine |
| No distributed system complexity | No failover or redundancy; single point of failure |
| | Overall cost is high; powerful servers are much more expensive |

### Horizontal Scaling
**Definition:** Referred to as "scale out," allows you to scale by adding more servers into your pool of resources.
**When to use:** Large-scale applications; when you need failover and redundancy.
**When NOT to use:** Very early stage when a single server suffices and complexity is unwarranted.
**Correct usage:** Add servers behind a load balancer; keep web tier stateless so any server can serve any request.
**Misuse indicators:** Adding servers without a load balancer; servers storing local state preventing even distribution.
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| No hard ceiling on capacity | Increased operational complexity |
| Built-in redundancy and failover | Requires stateless design or shared session storage |
| Cost-effective at scale | Need load balancing, service discovery |

### Load Balancer
**Definition:** A load balancer evenly distributes incoming traffic among web servers that are defined in a load-balanced set.
**When to use:** Multiple web servers serve traffic; need failover and even load distribution.
**When NOT to use:** Single server with minimal traffic.
**Correct usage:** Users connect to public IP of load balancer. Web servers use private IPs unreachable from the internet. Load balancer routes to healthy servers.
**Misuse indicators:** Users connecting directly to web server IPs; no health checks configured; load balancer itself is a single point of failure.
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Automatic failover if a server goes offline | Adds a layer of infrastructure to manage |
| Easy to add capacity by adding servers to the pool | Load balancer itself must be made redundant |
| Improved security; web servers hidden behind private IPs | Slight added latency |

### Database Replication (Master-Slave)
**Definition:** Database replication can be used in many database management systems, usually with a master/slave relationship between the original (master) and the copies (slaves). A master database generally only supports write operations. A slave database gets copies of the data from the master and only supports read operations.
**When to use:** Applications with a much higher ratio of reads to writes (most applications).
**When NOT to use:** Write-heavy workloads where a single master becomes the bottleneck (consider multi-master or other approaches).
**Correct usage:** All writes go to master; reads distributed across slaves; failover plan defined for both master and slave failures.
**Misuse indicators:** Reads going to master when slaves are available; no failover plan; no monitoring of replication lag.
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Better performance: more read queries in parallel | Replication lag can cause stale reads |
| Reliability: data preserved across multiple locations | Master failover is complex; promoted slave may not be up to date |
| High availability: system operates even if a database is offline | Requires data recovery scripts when promoting a new master |

### Cache
**Definition:** A cache is a temporary storage area that stores the result of expensive responses or frequently accessed data in memory so that subsequent requests are served more quickly.
**When to use:** Data is read frequently but modified infrequently; need to reduce database load and improve response time.
**When NOT to use:** Data changes frequently and consistency is critical; data needs to be persisted (cache is volatile memory).
**Correct usage:** Read-through cache strategy: check cache first, if miss then query DB, store result in cache, return to client. Set appropriate expiration policy.
**Misuse indicators:** No expiration policy (data stays forever and becomes stale); expiration too short (causes excessive DB reloads); single cache server with no redundancy (SPOF); caching write-heavy data.
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Sub-millisecond read latency | Data can become stale; consistency challenge |
| Reduces database workload significantly | Volatile memory: data lost on restart |
| Can be scaled independently | Single cache server is a SPOF; need multiple across data centers |
| | Expiration policy tuning required |

### Content Delivery Network (CDN)
**Definition:** A CDN is a network of geographically dispersed servers used to deliver static content. CDN servers cache static content like images, videos, CSS, JavaScript files, etc.
**When to use:** Serving static assets to geographically distributed users; need to reduce load on origin servers.
**When NOT to use:** Small, localized user base where CDN cost outweighs benefit; infrequently accessed assets where caching provides no benefit.
**Correct usage:** Static assets served via CDN URLs. TTL configured via HTTP headers. Fallback to origin on CDN outage. Object versioning used for invalidation (e.g., image.png?v=2).
**Misuse indicators:** Caching infrequently used assets (wasted cost); no TTL set; no fallback strategy for CDN outage; not using CDN vendor APIs or versioning for invalidation.
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Faster content delivery from edge servers near users | Cost: charged for data transfers in and out |
| Reduces load on origin servers | Cache invalidation complexity |
| | TTL must be tuned: too long = stale content, too short = repeated origin fetches |

### Stateless Web Tier
**Definition:** A stateless server keeps no state information. State data (e.g., user session data) is stored in a shared data store (relational DB, Memcached/Redis, NoSQL) and each web server in the cluster fetches state from that store.
**When to use:** When you need to horizontally scale the web tier; when you need autoscaling.
**When NOT to use:** Single-server setup where state locality is acceptable.
**Correct usage:** Move all session data out of web servers into a shared persistent store. HTTP requests from users can be sent to any web server.
**Misuse indicators:** Session data stored locally on web servers requiring sticky sessions; adding/removing servers breaks user sessions.
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Simpler, more robust, and scalable | Requires shared session storage infrastructure |
| Easy autoscaling: add/remove servers freely | Slight latency to fetch state from shared store |
| No sticky sessions needed | |

### Multi-Data Center Architecture
**Definition:** A multi-data center setup uses geoDNS to route users to the closest data center. geoDNS is a DNS service that allows domain names to be resolved to IP addresses based on the location of a user.
**When to use:** International user base; need high availability across regions; must survive a full data center outage.
**When NOT to use:** Small, single-region user base where latency is acceptable.
**Correct usage:** geoDNS routes users to nearest DC. In the event of a DC outage, all traffic redirected to healthy DC. Data replicated asynchronously across DCs.
**Misuse indicators:** No data synchronization strategy across DCs; no automated failover; inconsistent deployments across DCs.
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Lower latency for geographically distributed users | Data synchronization across DCs is challenging |
| Survives full data center outage | Testing and deployment must cover all locations |
| | Traffic redirection requires geoDNS or equivalent |

### Message Queue
**Definition:** A message queue is a durable component, stored in memory, that supports asynchronous communication. It serves as a buffer and distributes asynchronous requests. Input services (producers/publishers) create messages and publish them to the queue. Consumer services (subscribers) connect to the queue and perform actions defined by the messages.
**When to use:** Need to decouple components for independent scaling; have long-running or async tasks (e.g., photo processing); want the system to remain functional even if a consumer is temporarily down.
**When NOT to use:** All operations require synchronous, immediate responses; system is simple enough that direct calls suffice.
**Correct usage:** Producers publish to queue even when consumers are unavailable. Consumers read from queue even when producers are unavailable. Scale workers based on queue size.
**Misuse indicators:** Using message queue for synchronous request-response patterns; not monitoring queue depth; no dead-letter queue for failed messages.
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Decouples producers and consumers | Added latency for async tasks |
| Producer and consumer scale independently | Complexity of message ordering and delivery guarantees |
| System resilient to temporary component failures | Additional infrastructure to manage |

### Database Sharding
**Definition:** Sharding separates large databases into smaller, more easily managed parts called shards. Each shard shares the same schema, though the actual data on each shard is unique to the shard.
**When to use:** Database is too large for a single server; need to distribute data across multiple servers for performance and capacity.
**When NOT to use:** Data volume fits comfortably on a single server; cross-record joins are critical and frequent.
**Correct usage:** Choose a sharding key (partition key) that distributes data evenly. Use a hash function to route queries to the correct shard. Plan for resharding using consistent hashing.
**Misuse indicators:** Sharding key causes hot partitions (e.g., celebrity problem); no resharding strategy; frequent cross-shard joins needed.
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Scales database horizontally beyond single-server limits | Resharding data is complex when shards become unbalanced |
| Distributes read and write load | Celebrity/hotspot key problem can overload a single shard |
| | Cross-shard joins are hard; may require denormalization |
| | Operational complexity increases significantly |

## ARCHITECTURE WALKTHROUGH

### Component Map
| Component | Role | Technology Options |
|-----------|------|-------------------|
| DNS | Resolves domain names to IP addresses | Third-party DNS provider, geoDNS |
| Load Balancer | Distributes traffic across web servers; provides public IP endpoint | Nginx, HAProxy, AWS ELB, cloud LB |
| Web Servers | Handle HTTP requests, serve web/API traffic | Java, Python, Node.js application servers |
| Cache | Stores frequently accessed data in memory for fast reads | Redis, Memcached |
| CDN | Serves static content from edge servers near users | Amazon CloudFront, Akamai, Cloudflare |
| Master Database | Handles all write operations | MySQL, PostgreSQL, Oracle |
| Slave Databases | Handle read operations; replicated from master | MySQL, PostgreSQL, Oracle |
| Shared Session Store | Stores session/state data for stateless web tier | Redis, Memcached, NoSQL (DynamoDB, Cassandra) |
| Message Queue | Buffers async tasks; decouples producers and consumers | RabbitMQ, Kafka, Amazon SQS |
| Workers | Consume messages from queue and perform async processing | Background job servers |
| NoSQL Store | Stores non-relational data to reduce relational DB load | CouchDB, Cassandra, HBase, Amazon DynamoDB |
| Logging/Monitoring/Metrics | Tracks system health, errors, business metrics | ELK stack, Prometheus, Grafana, Datadog |
| Automation/CI-CD | Automates build, test, and deployment | Jenkins, GitHub Actions, CircleCI |

### Data Flow
1. User enters domain name in browser or mobile app
2. DNS resolves domain to load balancer's public IP address
3. User's browser/app sends HTTP request to load balancer
4. Load balancer routes request to one of the web servers (via private IP)
5. Web server checks cache for requested data
6. If cache hit: return data directly to client
7. If cache miss: query slave database for reads, store result in cache, return to client
8. For write operations: web server sends write to master database
9. Master replicates data to slave databases
10. Static assets (JS, CSS, images) are fetched from CDN, not web servers
11. For async tasks: web server publishes message to message queue
12. Worker processes consume messages from queue and perform processing

## ALGORITHM/TECHNIQUE COMPARISON

### Vertical Scaling (Scale Up)
**How it works:**
1. Identify the bottleneck (CPU, RAM, disk)
2. Upgrade the existing server with more powerful hardware
3. No architectural changes needed

**Pros:**
- Simple to implement
- No distributed system complexity
- Good for early-stage, low-traffic applications

**Cons:**
- Hard hardware limit; impossible to add unlimited CPU/RAM to a single server
- No failover or redundancy; server failure = complete outage
- High cost; powerful servers are much more expensive

**When to choose this:** Early-stage application, low traffic, simplicity is priority.
**Real-world usage:** stackoverflow.com ran on a single master database with 10M+ monthly unique visitors in 2013.

### Horizontal Scaling (Scale Out / Sharding for DB)
**How it works:**
1. Add more servers to the pool
2. Use a load balancer (web tier) or hash function (DB sharding) to distribute traffic/data
3. Keep servers stateless (web tier) or partition data by sharding key (DB tier)

**Pros:**
- No hard ceiling on capacity
- Built-in redundancy and failover
- Cost-effective at scale

**Cons:**
- Increased operational complexity
- Requires stateless design or shared storage
- For DB sharding: resharding, celebrity problem, cross-shard join challenges

**When to choose this:** Large-scale applications, need for redundancy, long-term growth expected.

### Summary Comparison Table
| Approach | Best For | Weakness | Real-World Usage |
|----------|----------|----------|-----------------|
| Vertical Scaling | Early stage, low traffic, simplicity | Hard hardware limit, no redundancy, expensive | Stack Overflow (single master DB, 2013) |
| Horizontal Scaling | Large scale, high availability, growth | Operational complexity, stateless requirement, sharding challenges | Most large-scale web services |

## DESIGN REVIEW CRITERIA
When reviewing a system design, check:

### Completeness
- [ ] Load balancer present for web tier?
- [ ] Database replication (master-slave) configured?
- [ ] Cache layer defined for frequently read data?
- [ ] CDN configured for static assets?
- [ ] Web tier is stateless (session data in shared store)?
- [ ] Message queue present for async/decoupled tasks?
- [ ] Logging, monitoring, and metrics infrastructure included?
- [ ] Database sharding strategy discussed for large data?

### Correctness
- [ ] Writes go to master DB, reads distributed to slaves?
- [ ] Cache expiration policy is neither too short nor too long?
- [ ] Sharding key distributes data evenly (no hot partitions)?
- [ ] CDN TTL is appropriate for content freshness requirements?
- [ ] geoDNS routes users to nearest data center?

### Scalability
- [ ] Can handle 10x current load by adding servers?
- [ ] Horizontal scaling path exists for both web and data tiers?
- [ ] Autoscaling configured for web tier based on traffic load?
- [ ] Database sharding or read replicas planned for data growth?
- [ ] Message queue allows independent scaling of producers and consumers?

### Reliability
- [ ] No single point of failure at any tier?
- [ ] Web server failover handled by load balancer?
- [ ] Database failover defined (slave promoted to master if master dies)?
- [ ] Cache redundancy across data centers (no single cache SPOF)?
- [ ] Multi-data center failover strategy defined?
- [ ] Data replicated across multiple locations for disaster recovery?

## COMPONENT AUDIT TABLE
| Component | Must Have? | Purpose | Missing = What Breaks |
|-----------|-----------|---------|----------------------|
| DNS | Yes | Resolves domain to IP | Users cannot reach the system |
| Load Balancer | Yes (at scale) | Distributes traffic, enables failover | Single server is SPOF; no horizontal scaling |
| Multiple Web Servers | Yes (at scale) | Handle traffic, provide redundancy | Single server failure = total outage |
| Master Database | Yes | Handles all write operations | No data persistence for writes |
| Slave Database(s) | Yes (at scale) | Handle read operations; data redundancy | Master overloaded with reads; no read failover |
| Cache (Redis/Memcached) | Yes (for high read volume) | Reduces DB load; sub-ms read latency | Database overwhelmed by repeated reads; slow response |
| CDN | Yes (for static assets) | Serves static content from edge | Slow static content delivery; web servers overloaded serving files |
| Shared Session Store | Yes (for horizontal web scaling) | Stateless web tier | Sticky sessions required; cannot freely add/remove servers |
| Message Queue | Depends | Decouples async processing | Tight coupling; long-running tasks block request handling |
| Multiple Data Centers | Depends | Geographic coverage; disaster recovery | Single region failure = total outage for all users |
| Database Sharding | Depends | Distributes data beyond single-server capacity | DB becomes bottleneck when data exceeds single-server capacity |
| Logging/Monitoring/Metrics | Yes | Detect errors, understand system health | Blind to failures; no visibility into performance or business metrics |
| Automation (CI/CD) | Yes (at scale) | Consistent deployments; early problem detection | Manual deployments; inconsistent environments; slow iteration |

## TRADEOFF EVALUATION
| Decision | Option A | Option B | Choose A When | Choose B When |
|----------|----------|----------|---------------|---------------|
| SQL vs NoSQL | Relational DB (MySQL, PostgreSQL) | Non-relational DB (CouchDB, Cassandra, DynamoDB) | Data is structured/relational; need joins; 40+ years of proven reliability | Super-low latency required; data is unstructured; only need serialize/deserialize; massive data volume |
| Vertical vs Horizontal Scaling | Vertical (scale up) | Horizontal (scale out) | Low traffic; early stage; simplicity preferred | Large scale; need redundancy; long-term growth |
| Stateful vs Stateless Web Tier | Stateful (session on server) | Stateless (shared session store) | Single server; no scaling needed | Need autoscaling; multiple web servers; horizontal scaling |
| Single DB vs Replication | Single database | Master-slave replication | Very early stage; minimal traffic | Need read scalability; high availability; data redundancy |
| Single DC vs Multi-DC | Single data center | Multiple data centers | Users concentrated in one region; cost constraints | International users; need disaster recovery; low-latency globally |
| Cache Expiration: Short vs Long TTL | Short TTL | Long TTL | Data changes frequently; freshness critical | Data is relatively stable; want fewer origin fetches |

## RED FLAGS
| Flag | Severity | Why It's Wrong | What to Do Instead |
|------|----------|----------------|-------------------|
| Everything on a single server | High | SPOF; no scaling path; one failure kills entire system | Separate web and data tiers; add load balancer and replication |
| No cache with high read:write ratio | High | Database overwhelmed with repeated reads; slow response times | Add Redis/Memcached with read-through cache strategy |
| Session data stored on web servers | High | Cannot horizontally scale; sticky sessions add overhead; server failure loses sessions | Move session data to shared store (Redis, NoSQL) |
| Static assets served from web servers | Medium | Wasted server resources; slow delivery for distant users | Use CDN for static content |
| Single database with no replication | High | No failover; data loss risk; read bottleneck | Add master-slave replication |
| No monitoring or logging | Medium | Blind to failures; cannot diagnose issues; no business insights | Add centralized logging, monitoring, and metrics |
| Sharding key causes hot partitions | High | One shard overwhelmed; uneven load distribution | Choose a key that distributes data evenly; consider consistent hashing |
| No CDN fallback strategy | Medium | CDN outage means static content unavailable | Clients should detect CDN failure and fall back to origin |
| Single cache server | Medium | SPOF; cache failure cascades to database | Multiple cache servers across data centers; overprovision memory |

## COMMON MISTAKES
| Mistake | Why People Make It | Reality |
|---------|-------------------|---------|
| Jumping straight to a complex architecture | Want to show off knowledge | Start simple (single server), then iteratively scale. Interviewers want to see the evolution. |
| Ignoring failover scenarios | Focus on happy path | Interviewers specifically want to hear: "What if X goes down?" for every component |
| Using vertical scaling as long-term strategy | It's simpler | Vertical scaling has a hard ceiling and no redundancy. Always discuss the horizontal scaling path. |
| Not discussing cache expiration policy | Seems like a minor detail | Incorrect TTL causes stale data (too long) or excessive DB load (too short). It's a critical design decision. |
| Choosing NoSQL by default | Trendy; "web scale" | Relational databases are the right choice for most applications. Only choose NoSQL for specific reasons. |
| Forgetting about data synchronization in multi-DC | Complex topic, easy to skip | Without data sync, failover to another DC means missing or stale data. Must discuss replication strategy. |
| Not considering the celebrity/hotspot key problem in sharding | Assumes even distribution | Uneven access patterns can overload a single shard. Must discuss mitigation (dedicated shards, further partitioning). |

## SCALING TRIGGERS
| Current State | Bottleneck Signal | Add This | Result |
|---------------|-------------------|----------|--------|
| Single server | Any single failure takes down entire system | Separate web tier and data tier | Independent scaling; reduced blast radius |
| Single web server | Server overloaded or offline = total outage | Load balancer + additional web servers | Traffic distributed; automatic failover |
| Single database | Read latency increasing; DB CPU maxed | Master-slave replication | Reads distributed across slaves; master handles writes only |
| High DB read load despite replication | Repeated identical queries hitting DB | Cache layer (Redis/Memcached) | Most reads served from memory; DB load reduced dramatically |
| Slow static content for distant users | High latency for images/CSS/JS | CDN | Static content served from nearest edge server |
| Stateful web servers preventing autoscaling | Cannot add/remove servers freely; sticky sessions required | Stateless web tier + shared session store | Autoscaling enabled; any server handles any request |
| Single data center | Regional outage = total outage; high latency for distant users | Multiple data centers with geoDNS | Geographic redundancy; lower latency; disaster recovery |
| Tightly coupled components | One slow component blocks everything; cannot scale parts independently | Message queue | Decoupled components; independent scaling; async processing |
| Single database at capacity | DB disk full; queries slow; cannot add more data | Database sharding | Data distributed across multiple servers; capacity scales horizontally |
| Relational DB handling non-relational data | Unnecessary load on RDBMS for data that doesn't need joins | Move non-relational data to NoSQL | Reduces RDBMS load; NoSQL scales more easily for those use cases |
| No visibility into system health | Outages discovered by users; no performance baselines | Logging, monitoring, metrics, automation | Early problem detection; data-driven decisions; faster deployments |

## FAILURE MODE ANALYSIS
| What Fails | Cascade Effect | Detection | Recovery |
|------------|---------------|-----------|----------|
| Single web server (with LB) | Load balancer routes traffic to remaining servers; no user impact if capacity sufficient | Health check failure detected by load balancer | Add new healthy server to pool; LB auto-routes |
| All web servers | Complete outage for all users | Load balancer reports no healthy backends; monitoring alerts | Bring up new servers; investigate root cause |
| Slave database goes offline (only slave) | Read operations directed to master temporarily; increased master load | Replication monitoring; connection failures | Provision new slave; replicate from master |
| Slave database goes offline (multiple slaves) | Reads redirected to remaining healthy slaves; if all down, reads go to master | Replication lag alerts; connection errors | Replace failed slaves; replicate from master |
| Master database goes offline | All writes fail; a slave must be promoted to new master | Write failures; replication stops | Promote a slave to master; provision new slave; run data recovery scripts for missing data |
| Cache server goes offline (single cache) | All requests fall through to database; potential database overload (thundering herd) | Cache connection timeouts; sudden DB load spike | Bring up new cache server; warm the cache; overprovision memory to buffer |
| CDN outage | Static content unavailable from edge | CDN health monitoring; user reports of missing assets | Clients fall back to requesting from origin server directly |
| Data center outage | All services in that DC unavailable | DC health monitoring; geoDNS health checks | geoDNS redirects all traffic to healthy data center |
| Message queue goes offline | Producers cannot publish; consumers have nothing to process; async tasks stall | Queue connection failures; consumer idle alerts | Restart queue; messages may be lost if not persisted; producers buffer or retry |
| Sharding: one shard offline | Data on that shard inaccessible; users mapped to that shard cannot read/write | Shard health monitoring; query timeouts for affected users | Restore shard from replica; reroute if using consistent hashing |

## TERMINOLOGY
| Term | Definition |
|------|-----------|
| DNS (Domain Name System) | A paid service provided by 3rd parties that resolves domain names (e.g., api.mysite.com) to IP addresses |
| Vertical Scaling (Scale Up) | Adding more power (CPU, RAM, etc.) to existing servers |
| Horizontal Scaling (Scale Out) | Adding more servers into your pool of resources |
| Load Balancer | A component that evenly distributes incoming traffic among web servers in a load-balanced set |
| Database Replication | Replicating data across multiple database servers, usually with a master/slave relationship |
| Master Database | The database that supports write operations (insert, delete, update) |
| Slave Database | A database that gets copies of data from the master and supports read operations |
| Cache | A temporary storage area that stores the result of expensive responses or frequently accessed data in memory |
| Read-Through Cache | Caching strategy where the web server checks cache first; on miss, queries DB, stores result in cache, returns to client |
| CDN (Content Delivery Network) | A network of geographically dispersed servers used to deliver static content |
| TTL (Time-to-Live) | An HTTP header that describes how long content is cached in the CDN or cache before expiring |
| Stateful Server | A server that remembers client data (state) from one request to the next |
| Stateless Server | A server that keeps no state information; state is fetched from a shared data store |
| geoDNS | A DNS service that allows domain names to be resolved to IP addresses based on the location of a user |
| Message Queue | A durable component, stored in memory, that supports asynchronous communication between producers and consumers |
| Sharding | Separating large databases into smaller, more easily managed parts called shards |
| Sharding Key (Partition Key) | One or more columns that determine how data is distributed across shards |
| Resharding | Updating the sharding function and redistributing data when shards become unbalanced or exhausted |
| Celebrity Problem (Hotspot Key) | Excessive access to a specific shard caused by popular data (e.g., celebrity data) all landing on the same shard |
| Denormalization | Adding redundant data to a table to avoid cross-shard joins after sharding |
| SPOF (Single Point of Failure) | A part of a system that, if it fails, will stop the entire system from working |
| LRU (Least Recently Used) | The most popular cache eviction policy; removes the least recently accessed items first |
| NoSQL | Non-relational databases grouped into key-value stores, graph stores, column stores, and document stores |
| RDBMS | Relational Database Management System; stores data in tables and rows with SQL support for joins |
| Autoscaling | Automatically adding or removing web servers based on traffic load |

## RATIONALIZATION COUNTERS
| Excuse | Reality |
|--------|---------|
| "We don't need a load balancer yet" | Without a load balancer, a single server failure takes down your entire system. Always discuss it. |
| "Vertical scaling is fine for now" | Vertical scaling has a hard ceiling and zero redundancy. Always mention its limitations and the horizontal scaling path. |
| "We don't need to discuss failures" | Failure handling is one of the most important evaluation criteria. Every component you add, discuss what happens when it fails. |
| "Cache isn't needed; the database can handle it" | For high read:write ratios, cache reduces DB load by orders of magnitude. Not using it is a red flag. |
| "We don't need multiple data centers" | If users are international or uptime SLA is high, multi-DC is essential. Always discuss when you would add it. |
| "NoSQL is always better for scale" | Relational databases work for most applications and have 40+ years of reliability. Choose NoSQL only for specific, justified reasons. |
| "Sharding is overkill" | Always discuss at what scale you would introduce sharding, even if current scale doesn't need it. |
| "Monitoring can be added later" | Without monitoring, you are blind to failures. It should be part of the design from the start at any meaningful scale. |

## SKILL CHAIN

### TRIGGERS (When to invoke this chapter's knowledge)
Invoke this when:
- [ ] User asks about designing any system that needs to scale
- [ ] Design has no clear scaling strategy or is single-server
- [ ] Need to walk through the progressive evolution of an architecture
- [ ] Reviewing a design for missing infrastructure components
- [ ] System must support growing from zero to millions of users
- [ ] Need a foundational understanding of web architecture components

### PRODUCES (What state exists after applying)
After applying this:
- State: A complete, progressively scalable architecture with web tier, data tier, caching, CDN, message queues, multi-DC support, and database sharding
- Artifacts: Component map, data flow, scaling triggers table, failure mode analysis, design review checklist

### NEXT CAPABILITY NEEDED
| If | Then Need | Because |
|----|-----------|---------|
| Need to implement database sharding with even distribution | Consistent Hashing (Chapter 5) | Consistent hashing solves the resharding problem when adding/removing shards |
| Need to estimate QPS, storage, bandwidth | Back-of-the-Envelope Estimation (Chapter 2) | Scaling decisions depend on concrete numbers |
| Need to design a specific system (URL shortener, chat, etc.) | Specific system design chapters | This chapter provides foundations; specific systems need domain-specific design |
| Need rate limiting to protect the system | Rate Limiter Design (Chapter 4) | High traffic systems need protection against abuse |
| Need unique ID generation across shards | Unique ID Generator (Chapter 7) | Sharded databases cannot rely on auto-increment across shards |

## CSO KEYWORDS
scaling, horizontal scaling, vertical scaling, load balancer, database replication, master-slave, cache, Redis, Memcached, CDN, content delivery network, stateless web tier, stateful vs stateless, session management, shared session store, data center, multi-data-center, geoDNS, message queue, async processing, producer consumer, database sharding, shard key, partition key, resharding, celebrity problem, hotspot key, denormalization, SQL vs NoSQL, relational database, non-relational database, SPOF, single point of failure, failover, redundancy, autoscaling, TTL, cache expiration, cache eviction, LRU, read-through cache, read replica, web tier, data tier, logging, monitoring, metrics, automation, CI/CD, scale from zero to millions
