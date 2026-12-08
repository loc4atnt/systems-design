# Chapter 8: Design a URL Shortener

## DECISION GATE
**This chapter applies when ANY are true:**
- [ ] System needs to convert long URLs into short, shareable aliases
- [ ] System must handle URL redirection at scale (thousands of redirects per second)
- [ ] Need a service similar to tinyurl.com, bit.ly, or similar URL shortening platforms
- [ ] System requires a unique short identifier for each resource/record

**This chapter does NOT apply when:**
- [ ] URLs are only used internally and length does not matter
- [ ] No need for redirection or aliasing of resources
- [ ] System operates at trivially small scale with no growth expected

## DETECTION CHECKLIST
Signs this chapter's knowledge is needed:
- [ ] Design discussion involves mapping long identifiers to short ones
- [ ] Need to generate globally unique short keys at high throughput
- [ ] System has a very high read-to-write ratio (e.g., 10:1) for lookups
- [ ] Discussion of hash functions, base conversion, or collision handling arises
- [ ] Design requires 301/302 HTTP redirect semantics
- [ ] No caching layer despite read-heavy redirect workload

## PROBLEM -> COMPONENT FIT TABLE
| Problem/Requirement | Component/Technique | Why It Fits | Tradeoff |
|---------------------|---------------------|-------------|----------|
| Generate short unique keys | Base 62 conversion with unique ID generator | Collision-free; deterministic mapping from ID to short string | Depends on a distributed unique ID generator; short URL length grows with ID |
| Generate short unique keys (alt) | Hash + collision resolution (CRC32/MD5/SHA-1) | No dependency on ID generator; fixed-length output | Collisions possible; requires DB lookup to resolve; expensive per-request check |
| High-volume redirects (read-heavy) | Cache layer (e.g., Redis/Memcached) | 10:1 read-to-write ratio; cache absorbs most redirect lookups | Cache invalidation complexity; memory cost |
| Persistent URL storage | Relational database (url table) | Simple schema; durable; supports indexed lookups on shortURL | Scaling requires replication and sharding |
| Reduce server load on redirects | 301 Permanent Redirect | Browser caches the redirect; subsequent requests skip the server | Lose analytics visibility on repeat visits |
| Track analytics on redirects | 302 Temporary Redirect | Every click hits the server, enabling click tracking | Higher server load |
| Fast collision checking | Bloom filter | Space-efficient probabilistic check before DB query | False positives possible; adds complexity |
| Distribute unique ID generation | Distributed unique ID generator (e.g., Snowflake) | Generates globally unique IDs across multiple servers | Added infrastructure complexity |

## IMPLEMENTATION CHECKLIST

### Before Starting (Scope the Problem)
- [ ] Clarify traffic volume: how many URLs shortened per day? (e.g., 100 million/day)
- [ ] Clarify read-to-write ratio (e.g., 10:1)
- [ ] Clarify shortened URL length requirement (as short as possible)
- [ ] Clarify allowed character set (e.g., [0-9, a-z, A-Z] = 62 characters)
- [ ] Clarify whether shortened URLs can be deleted or updated
- [ ] Clarify service lifetime for storage estimation (e.g., 10 years)
- [ ] Confirm the two core use cases: URL shortening and URL redirecting
- [ ] Confirm non-functional requirements: high availability, scalability, fault tolerance

### High-Level Design Steps
- [ ] Step 1: Define the two REST API endpoints
  - Verify: POST for shortening and GET for redirecting are both specified with parameters and responses
- [ ] Step 2: Choose redirect strategy (301 vs 302)
  - Verify: Decision is justified based on whether analytics or reduced server load is the priority
- [ ] Step 3: Sketch high-level architecture (client, load balancer, web servers, cache, database)
  - Verify: Read path (redirect) and write path (shorten) are both represented
- [ ] Step 4: Define the hash function requirements
  - Verify: Each longURL maps to one hashValue; each hashValue maps back to its longURL

### Deep Dive Steps
- [ ] Step 1: Choose hash value length using base 62 capacity analysis
  - Verify: 62^7 = ~3.5 trillion >= 365 billion (10-year requirement); length = 7
- [ ] Step 2: Choose between hash + collision resolution vs. base 62 conversion
  - Verify: Tradeoffs documented; chosen approach justified for the use case
- [ ] Step 3: Design the URL shortening flow in detail
  - Verify: Handles duplicate longURL detection, unique ID generation, base 62 conversion, and DB save
- [ ] Step 4: Design the URL redirecting flow in detail
  - Verify: Cache check before DB lookup; handles cache miss gracefully; returns longURL to client
- [ ] Step 5: Design the data model (relational DB table)
  - Verify: Table has id (PK), shortURL, longURL columns
- [ ] Step 6: Address the distributed unique ID generator dependency
  - Verify: Reference to a proven approach (e.g., Snowflake from Chapter 7)

### After Design (Wrap-Up)
- [ ] Discussed rate limiting to prevent abuse (malicious mass-shortening)
- [ ] Discussed web server scaling (stateless tier, horizontal scaling)
- [ ] Discussed database scaling (replication and sharding)
- [ ] Discussed analytics integration (click tracking, referrer analysis)
- [ ] Discussed availability, consistency, and reliability trade-offs

## KEY CONCEPTS

### Base 62 Conversion
**Definition:** A technique that converts a numeric ID into a compact string using 62 characters: [0-9, a-z, A-Z]. The mappings are 0-0, ..., 9-9, 10-a, 11-b, ..., 35-z, 36-A, ..., 61-Z.
**When to use:** When you have a unique numeric ID generator and want a deterministic, collision-free short string.
**When NOT to use:** When you cannot guarantee globally unique numeric IDs, or when you need fixed-length short URLs regardless of ID size.
**Correct usage:** Generate a unique ID (e.g., via distributed ID generator), then repeatedly divide by 62 and map remainders to characters. Example: 11157 in base 10 = 2 x 62^2 + 55 x 62^1 + 59 x 62^0 = [2, T, X] = "2TX".
**Misuse indicators:** Using sequential IDs without obfuscation (security concern: next URL is predictable); not accounting for growing URL length as IDs increase.
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| No collisions because ID is unique | Short URL length is not fixed; grows with ID |
| Easy to determine next available short URL | Depends on a unique ID generator |
| Simple, fast conversion | Sequential IDs are predictable (security concern) |

### Hash + Collision Resolution
**Definition:** Apply a well-known hash function (CRC32, MD5, SHA-1) to the longURL, take the first 7 characters of the output, and check the database for collisions. If a collision exists, append a predefined string to the input and re-hash until no collision is found.
**When to use:** When you do not have or want a separate unique ID generator; when fixed-length short URLs are required.
**When NOT to use:** When collision resolution overhead is unacceptable; when you need guaranteed O(1) write performance.
**Correct usage:** Hash the longURL, take first 7 chars, check DB. On collision, append predefined string to longURL and re-hash. Use a bloom filter to speed up existence checks.
**Misuse indicators:** Not handling collisions at all; checking DB on every request without a bloom filter optimization; using the full hash output instead of truncating.
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Fixed short URL length | Collisions are possible and must be resolved |
| No dependency on a unique ID generator | Expensive DB queries to check for collisions |
| Cannot predict next short URL (more secure) | Impossible to determine next available short URL |

### 301 vs 302 Redirect
**Definition:** A 301 redirect indicates the URL has "permanently" moved; the browser caches the response and subsequent requests bypass the shortening service. A 302 redirect indicates a "temporary" move; subsequent requests still hit the shortening service first.
**When to use:** Use 301 when reducing server load is the priority. Use 302 when analytics (click rate, source tracking) are important.
**When NOT to use:** Do not use 301 if you need to track every click. Do not use 302 if you want to minimize server traffic.
**Correct usage:** Choose based on business requirements; document the trade-off explicitly in the design.
**Misuse indicators:** Defaulting to one without considering analytics vs. load implications.
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| 301: Reduces server load; browser caches redirect | 301: Loses analytics on repeat visits |
| 302: Enables full click analytics and tracking | 302: Higher server load; every request hits service |

### Bloom Filter
**Definition:** A space-efficient probabilistic data structure used to test whether an element is a member of a set. It can have false positives but no false negatives.
**When to use:** To speed up collision checks in the hash + collision resolution approach, avoiding expensive DB queries on every shortening request.
**When NOT to use:** When exact membership testing is required (bloom filters have false positives).
**Correct usage:** Check the bloom filter before querying the database; only query DB if the bloom filter indicates potential membership.
**Misuse indicators:** Relying solely on the bloom filter without a DB fallback; not tuning the filter size for the expected number of entries.
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Extremely space-efficient | False positives possible |
| O(1) lookup time | Cannot delete elements (standard bloom filter) |
| Reduces unnecessary DB queries | Requires tuning for expected dataset size |

## ARCHITECTURE WALKTHROUGH

### Component Map
| Component | Role | Technology Options |
|-----------|------|-------------------|
| Load Balancer | Distributes incoming requests across web servers | Nginx, AWS ALB, HAProxy |
| Web Servers | Handle API requests for shortening and redirecting | Stateless application servers (Node.js, Java, Go) |
| Cache | Store hot <shortURL, longURL> mappings for fast redirect lookups | Redis, Memcached |
| Database | Persist <id, shortURL, longURL> mappings | Relational DB (MySQL, PostgreSQL) |
| Unique ID Generator | Generate globally unique numeric IDs for base 62 conversion | Snowflake, Twitter's ID generator, UUID-based |

### Data Flow

**URL Shortening Flow:**
1. Client sends POST request with longURL to `api/v1/data/shorten`
2. Load balancer routes to a web server
3. Web server checks if longURL already exists in the database
4. If yes, return the existing shortURL
5. If no, generate a new unique ID via the distributed ID generator
6. Convert the ID to a shortURL using base 62 conversion
7. Save the new row (id, shortURL, longURL) to the database
8. Return shortURL to the client

**URL Redirecting Flow:**
1. User clicks a short URL link (e.g., https://tinyurl.com/zn9edcu)
2. Load balancer forwards the GET request to a web server
3. Web server checks the cache for the shortURL
4. If found in cache, return the longURL directly
5. If not in cache, fetch the longURL from the database
6. If not in the database, the shortURL is invalid
7. Return the longURL to the user via HTTP redirect (301 or 302)

### API Design
| Endpoint | Method | Parameters | Response |
|----------|--------|------------|----------|
| `api/v1/data/shorten` | POST | `{longUrl: longURLString}` | shortURL |
| `api/v1/shortUrl` | GET | shortUrl (path parameter) | HTTP redirect (301/302) with longURL in Location header |

### Data Model
| Table/Store | Fields | Purpose |
|-------------|--------|---------|
| url (relational DB) | `id` (PK, auto increment / unique ID), `shortURL`, `longURL` | Persistent mapping of short URLs to long URLs |
| Cache (Redis/Memcached) | key: `shortURL`, value: `longURL` | Hot data for fast redirect lookups |

## ALGORITHM/TECHNIQUE COMPARISON

### Hash + Collision Resolution
**How it works:**
1. Apply a hash function (CRC32, MD5, or SHA-1) to the longURL
2. Take the first 7 characters of the hash output
3. Check if this 7-character shortURL already exists in the database
4. If no collision, save the mapping and return the shortURL
5. If collision, append a predefined string to the longURL and re-hash from step 1
6. Repeat until no collision is found

**Parameters:**
| Parameter | Purpose | Typical Value |
|-----------|---------|---------------|
| Hash function | Generates hash from longURL | CRC32, MD5, SHA-1 |
| Hash output truncation length | Length of shortURL | 7 characters |
| Predefined collision string | Appended to input on collision | Implementation-specific |

**Pros:**
- Fixed short URL length
- No dependency on external ID generator
- Short URLs are not predictable

**Cons:**
- Collisions must be resolved (potentially multiple DB lookups)
- Expensive per-request database checks
- Cannot determine the next available short URL

**When to choose this:** When you need fixed-length URLs and do not have a unique ID generator infrastructure.

**Example:** Hashing `https://en.wikipedia.org/wiki/Systems_design`:
- CRC32 produces `5cb54054` (8 hex chars, still > 7)
- MD5 produces `5a62509a84df9ee03fe1230b9df8b84e` (32 hex chars)
- SHA-1 produces `0eeae7916c06853901d9ccbefbfcaf4de57ed85b` (40 hex chars)
- All are longer than 7 chars, so truncation is required; truncation introduces collision risk

### Base 62 Conversion
**How it works:**
1. Accept a longURL as input
2. Check if the longURL already exists in the database; if yes, return existing shortURL
3. Generate a new globally unique numeric ID
4. Convert the numeric ID to base 62 by repeatedly dividing by 62 and mapping remainders to characters [0-9, a-z, A-Z]
5. Save (id, shortURL, longURL) to the database
6. Return the shortURL

**Parameters:**
| Parameter | Purpose | Typical Value |
|-----------|---------|---------------|
| Character set | Defines base 62 encoding alphabet | [0-9, a-z, A-Z] (62 chars) |
| ID generator | Produces globally unique numeric IDs | Distributed Snowflake-style generator |
| Hash value length (n) | Number of base 62 characters | 7 (supports 62^7 = ~3.5 trillion URLs) |

**Pros:**
- No collisions because each ID is unique
- Simple and fast conversion
- Easy to find next available short URL

**Cons:**
- Short URL length grows as IDs increase
- Requires a distributed unique ID generator
- Sequential IDs are predictable (security concern)

**When to choose this:** When you have a reliable unique ID generator and want guaranteed collision-free operation.

**Example:** Input longURL: `https://en.wikipedia.org/wiki/Systems_design`
- Unique ID generator returns: 2009215674938
- Base 62 conversion: 2009215674938 -> "zn9edcu"
- Short URL: `https://tinyurl.com/zn9edcu`
- Saved to DB: id=2009215674938, shortURL=zn9edcu, longURL=https://en.wikipedia.org/wiki/Systems_design

**Conversion walkthrough (simpler example):** Convert 11157 (base 10) to base 62:
- 11157 / 62 = 179 remainder 59 -> X
- 179 / 62 = 2 remainder 55 -> T
- 2 / 62 = 0 remainder 2 -> 2
- Result: "2TX" -> short URL: `https://tinyurl.com/2TX`

### Summary Comparison Table
| Approach | Best For | Weakness | Real-World Usage |
|----------|----------|----------|-----------------|
| Hash + collision resolution | Fixed-length URLs without ID generator dependency | Collision overhead; expensive DB checks | Systems without centralized ID generation |
| Base 62 conversion | High-throughput, collision-free shortening | Requires unique ID generator; variable-length URLs; predictable | tinyurl, bit.ly-style services |

## DESIGN REVIEW CRITERIA
When reviewing a system design, check:

### Completeness
- [ ] Both API endpoints defined (POST shorten, GET redirect)?
- [ ] Redirect strategy chosen and justified (301 vs 302)?
- [ ] Hash function approach selected with collision handling explained?
- [ ] Data model defined with id, shortURL, longURL columns?
- [ ] Cache layer present for read-heavy redirect workload?
- [ ] Load balancer in front of web servers?
- [ ] Unique ID generator addressed (if base 62 approach chosen)?

### Correctness
- [ ] Hash value length is 7 (62^7 = ~3.5 trillion >= 365 billion requirement)?
- [ ] Base 62 character set is exactly [0-9, a-z, A-Z] = 62 characters?
- [ ] Collision resolution strategy correctly appends and re-hashes (not just re-tries same input)?
- [ ] URL shortening flow checks for existing longURL before generating new shortURL?
- [ ] URL redirecting flow checks cache before database?

### Scalability
- [ ] Web tier is stateless and horizontally scalable?
- [ ] Database scaling strategy discussed (replication, sharding)?
- [ ] Cache scales with read traffic growth?
- [ ] Unique ID generator can scale across distributed nodes?

### Reliability
- [ ] No single point of failure in the architecture?
- [ ] Database replication for durability?
- [ ] Cache miss handled gracefully (fallback to DB)?
- [ ] Rate limiting to prevent abuse?

## COMPONENT AUDIT TABLE
| Component | Must Have? | Purpose | Missing = What Breaks |
|-----------|-----------|---------|----------------------|
| Load Balancer | Yes | Distribute requests across web servers | Single server bottleneck; no horizontal scaling |
| Web Servers (stateless) | Yes | Handle shortening and redirect logic | No request processing |
| Cache (Redis/Memcached) | Yes | Fast lookups for read-heavy redirect traffic | 10x more DB load; high redirect latency |
| Relational Database | Yes | Persistent storage of URL mappings | Data loss; no durable storage |
| Unique ID Generator | Yes (for base 62) | Generate collision-free IDs | Cannot create short URLs without collisions |
| Bloom Filter | Optional | Speed up collision checks in hash approach | More expensive DB queries on every write |
| Rate Limiter | Recommended | Prevent malicious mass-shortening | Vulnerable to abuse; resource exhaustion |
| Analytics Service | Optional | Track clicks, referrers, geographic data | No business intelligence on link usage |

## TRADEOFF EVALUATION
| Decision | Option A | Option B | Choose A When | Choose B When |
|----------|----------|----------|---------------|---------------|
| Redirect type | 301 (Permanent) | 302 (Temporary) | Reducing server load is priority; analytics not critical | Analytics and click tracking are important |
| Hash approach | Hash + collision resolution | Base 62 conversion | No unique ID generator available; need fixed-length URLs | Have reliable ID generator; want collision-free operation |
| Storage | In-memory hash table | Relational database | Prototype or very small scale | Production system with durability requirements |
| Collision optimization | Direct DB check | Bloom filter + DB check | Low write volume; simple implementation | High write volume; need to reduce DB load on writes |

## RED FLAGS
| Flag | Severity | Why It's Wrong | What to Do Instead |
|------|----------|----------------|-------------------|
| No cache layer with 10:1 read-to-write ratio | High | Database will be overwhelmed by redirect traffic | Add Redis/Memcached cache for <shortURL, longURL> lookups |
| Using full hash output as shortURL | High | URLs will be far too long (32-40 hex chars) | Truncate to 7 characters and handle collisions |
| No collision handling with hash approach | High | Different longURLs will map to same shortURL, causing data corruption | Implement append-and-rehash loop or switch to base 62 |
| In-memory hash table for production storage | High | Data lost on server restart; memory limits at scale | Use relational database with proper schema |
| No unique ID generator with base 62 approach | High | Cannot guarantee unique shortURLs across distributed servers | Implement distributed ID generator (e.g., Snowflake) |
| Not checking if longURL already exists before shortening | Medium | Same longURL gets multiple shortURLs, wasting storage | Check DB for existing mapping first; return existing shortURL |
| Using 301 redirect without considering analytics needs | Medium | Lose ability to track clicks and referrer data | Evaluate analytics requirements; consider 302 |
| Predictable sequential short URLs | Medium | Users can enumerate and scrape all URLs in the system | Add obfuscation or use hash approach instead |

## COMMON MISTAKES
| Mistake | Why People Make It | Reality |
|---------|-------------------|---------|
| Jumping straight to hash function design without scoping | Seems like the core of the problem | Interviewers want to see you clarify requirements, estimate scale, and define APIs first |
| Ignoring the read-to-write ratio | Focused on the write (shortening) path | Redirects are 10x more frequent; the read path needs more optimization (cache) |
| Not discussing 301 vs 302 tradeoff | Seems like a minor HTTP detail | It is a key design decision that reflects understanding of analytics vs. performance |
| Choosing hash approach without discussing collision handling | Hash functions seem straightforward | Collisions are inevitable with truncation; resolution strategy is critical |
| Forgetting the distributed unique ID generator | Assuming a simple auto-increment ID works | In a distributed system, auto-increment across multiple servers causes conflicts |
| Not calculating hash value length | Assuming any short length works | Must prove 62^n >= total URLs (365 billion); n=7 is the minimum |

## SCALING TRIGGERS
| Current State | Bottleneck Signal | Add This | Result |
|---------------|-------------------|----------|--------|
| Single database | Read latency increasing; DB CPU saturated | Read replicas + cache layer | Redirect reads served from cache/replicas; DB handles writes |
| Single web server | Request queue growing; response times increasing | Load balancer + multiple stateless web servers | Horizontal scaling of request handling |
| Single-node ID generator | ID generation becomes bottleneck; single point of failure | Distributed ID generator (Snowflake) | Multiple nodes generate unique IDs independently |
| All data in one DB | Storage exceeds single-node capacity; write throughput limited | Database sharding | Data distributed across multiple DB nodes |
| No cache | DB overwhelmed by read traffic (11,600 QPS reads) | Redis/Memcached cache | Most redirects served from memory; sub-millisecond latency |
| No rate limiting | Malicious users flooding shortening endpoint | Rate limiter (per IP or per API key) | Abuse prevented; resources protected |

## FAILURE MODE ANALYSIS
| What Fails | Cascade Effect | Detection | Recovery |
|------------|---------------|-----------|----------|
| Cache server down | All redirect traffic hits the database; latency spike | Cache hit rate drops to 0; DB CPU spikes | Failover to cache replica; DB handles load temporarily |
| Database server down | Cannot create new short URLs; redirects fail on cache miss | DB connection errors; write failures | Failover to DB replica; promote replica to primary |
| Unique ID generator down | Cannot create new short URLs (base 62 approach) | Shortening requests fail; error rate spikes | Failover to backup ID generator node |
| Load balancer down | All traffic drops; total service outage | Health check failures; no incoming traffic | DNS failover to standby load balancer |
| Web server crash | Reduced capacity; other servers handle more load | Health check failures; load balancer stops routing to it | Auto-scaling replaces the failed server |

## ESTIMATION TEMPLATE
| Metric | Assumption | Calculation | Result |
|--------|-----------|-------------|--------|
| Write QPS | 100 million URLs generated per day | 100M / 24 / 3600 | ~1,160 writes/sec |
| Read QPS | 10:1 read-to-write ratio | 1,160 x 10 | ~11,600 reads/sec |
| Total records (10 years) | 100M URLs/day for 10 years | 100M x 365 x 10 | 365 billion records |
| Storage (10 years) | Average URL length = 100 bytes | 365 billion x 100 bytes | 365 TB |
| Hash value length | 62 possible characters; need >= 365 billion unique values | Find smallest n where 62^n >= 365 billion; 62^7 = ~3.5 trillion | n = 7 characters |

## TERMINOLOGY
| Term | Definition |
|------|-----------|
| URL shortening | Given a long URL, return a much shorter URL that acts as an alias |
| URL redirecting | Given a shorter URL, redirect the user to the original long URL |
| hashValue | The short string (7 characters from [0-9, a-z, A-Z]) appended to the domain to form the short URL |
| Base 62 conversion | Converting a numeric ID into a string using 62 characters (digits + lowercase + uppercase letters) |
| Hash + collision resolution | Applying a hash function (CRC32/MD5/SHA-1) to a URL, truncating to 7 chars, and resolving collisions by appending a predefined string and re-hashing |
| 301 redirect | Permanent redirect; browser caches the mapping and skips the shortening service on subsequent requests |
| 302 redirect | Temporary redirect; browser sends every request to the shortening service, enabling analytics |
| Bloom filter | A space-efficient probabilistic data structure to test set membership; used to speed up collision detection |
| Distributed unique ID generator | A system that generates globally unique numeric IDs across multiple servers (e.g., Snowflake) |

## RATIONALIZATION COUNTERS
| Excuse | Reality |
|--------|---------|
| "We don't need caching for this" | With 10:1 read-to-write ratio and 11,600 reads/sec, the database will be crushed without a cache layer |
| "Hash collisions are too rare to worry about" | At 365 billion URLs, collisions with 7-character truncation are virtually guaranteed; resolution is mandatory |
| "Auto-increment ID is fine for the ID generator" | In a distributed multi-server environment, auto-increment causes ID conflicts; you need a distributed ID generator |
| "301 vs 302 doesn't matter" | It directly determines whether you can track analytics and how much server load you take; it is a key design decision |
| "We can just use an in-memory hash table" | Memory is limited and expensive; 365 TB of data cannot fit in memory; a relational database with caching is required |
| "The short URL length doesn't need calculation" | You must prove 62^n supports 365 billion URLs; picking an arbitrary length may be insufficient or wasteful |

## SKILL CHAIN

### TRIGGERS (When to invoke this chapter's knowledge)
Invoke this when:
- [ ] User asks about designing a URL shortener, link shortener, or similar aliasing service
- [ ] Design involves mapping long identifiers to short, unique, human-readable keys
- [ ] Discussion requires choosing between hashing vs. base conversion for ID generation
- [ ] System has a very high read-to-write ratio with redirect/lookup workload
- [ ] Need to evaluate 301 vs 302 redirect semantics

### PRODUCES (What state exists after applying)
After applying this:
- State: Complete URL shortener design with API endpoints, data model, hash function strategy, caching layer, and redirect flow
- Artifacts: API design (2 endpoints), data model (url table), hash value length calculation, architecture diagram with load balancer/web servers/cache/DB, URL shortening flow, URL redirecting flow

### NEXT CAPABILITY NEEDED
| If | Then Need | Because |
|----|-----------|---------|
| Base 62 conversion chosen | Distributed unique ID generator design (Chapter 7) | Base 62 requires globally unique numeric IDs |
| Abuse prevention needed | Rate limiter design (Chapter 4) | Malicious users may flood the shortening endpoint |
| Database cannot handle write load | Database sharding strategy | Single DB becomes write bottleneck at scale |
| Analytics required on clicks | Event streaming / analytics pipeline | Need to process and store click events at scale |
| System must be globally distributed | CDN and geo-routing | Users in different regions need low-latency redirects |

## CSO KEYWORDS
url shortener, url shortening, tinyurl, bit.ly, short link, link shortener, base 62, base62 conversion, hash collision, collision resolution, CRC32, MD5, SHA-1, 301 redirect, 302 redirect, permanent redirect, temporary redirect, bloom filter, unique id generator, snowflake id, hash function, short url, url mapping, url redirect, read-heavy system, cache layer, distributed id generation, url alias
