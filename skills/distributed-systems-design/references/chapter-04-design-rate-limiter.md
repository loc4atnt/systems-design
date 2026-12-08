# Chapter 4: Design a Rate Limiter

## DECISION GATE
**This chapter applies when ANY are true:**
- [ ] System must control the rate of traffic sent by clients or services
- [ ] APIs need protection from Denial of Service (DoS) attacks
- [ ] Third-party API costs must be controlled by limiting outbound call volume
- [ ] System must prevent resource starvation from abusive or misbehaving clients
- [ ] Need to enforce usage quotas (e.g., max posts/sec, max accounts/day per IP)

**This chapter does NOT apply when:**
- [ ] Internal-only service with fully trusted callers and no cost concerns
- [ ] Single-user, single-process tool with no network exposure
- [ ] System is purely event-driven with built-in backpressure (e.g., message queue consumer)

## DETECTION CHECKLIST
Signs this chapter's knowledge is needed:
- [ ] Design exposes public APIs with no throttling mechanism
- [ ] No discussion of what happens when request volume exceeds capacity
- [ ] Third-party API calls are made with no call-volume governance
- [ ] Design has no strategy for bots, scrapers, or misbehaving clients
- [ ] Distributed system with multiple servers but no shared rate-limiting state
- [ ] HTTP responses never include rate-limit headers (X-Ratelimit-Remaining, etc.)
- [ ] No mention of HTTP 429 (Too Many Requests) handling

## PROBLEM -> COMPONENT FIT TABLE
| Problem/Requirement | Component/Technique | Why It Fits | Tradeoff |
|---------------------|---------------------|-------------|----------|
| Prevent DoS / abuse | Rate limiter middleware | Blocks excess calls before they reach API servers | Adds latency to every request; must be fast |
| Fast counter storage | Redis (INCR + EXPIRE) | In-memory, sub-ms latency, built-in TTL expiration | Additional infrastructure; data loss on restart |
| Flexible throttle rules | Rules engine (config on disk, cached in memory) | Decouples policy from code; operators can change rules without deploy | Rules must be loaded/cached; stale rules possible |
| Burst-tolerant limiting | Token bucket algorithm | Allows short bursts while enforcing average rate | Two parameters to tune (bucket size, refill rate) |
| Steady output rate | Leaking bucket algorithm | Processes requests at fixed rate via FIFO queue | Bursts fill queue with old requests; recent ones get dropped |
| Simple per-window cap | Fixed window counter | Easy to implement, memory efficient | Edge-of-window burst can allow 2x the quota |
| Exact rolling-window accuracy | Sliding window log | No edge-burst problem; precise counting | High memory: stores every timestamp |
| Balanced accuracy + efficiency | Sliding window counter | Smooths spikes using weighted previous-window average | Approximate; assumes even distribution in prior window |
| Multi-server coordination | Centralized Redis store | All rate limiter instances share one truth | Redis becomes a dependency; network hop per request |
| Global low-latency limiting | Multi-data-center edge servers | Route users to nearest edge; reduce round-trip | Requires eventual consistency across data centers |
| Handling rate-limited requests | Message queue (optional) | Preserves requests for later processing instead of dropping | Queue adds complexity; must handle backlog |

## IMPLEMENTATION CHECKLIST

### Before Starting (Scope the Problem)
- [ ] Client-side or server-side rate limiter?
- [ ] What throttle criteria? (user ID, IP address, API endpoint, other properties?)
- [ ] What is the scale? (startup vs. large company with massive traffic)
- [ ] Will it work in a distributed environment?
- [ ] Is it a separate service or embedded in application code / API gateway?
- [ ] Should users be informed when throttled? (HTTP 429 + headers)
- [ ] What are the rate-limiting rules? (requests per second/minute/day per entity)
- [ ] Hard rate limiting or soft rate limiting?

### High-Level Design Steps
- [ ] Step 1: Decide where to place the rate limiter (client, server, middleware, or API gateway)
  - Verify: Client-side is unreliable; server-side or middleware is preferred; API gateway if microservices already use one
- [ ] Step 2: Choose rate-limiting algorithm(s) based on requirements
  - Verify: Algorithm handles burst patterns, memory constraints, and accuracy needs
- [ ] Step 3: Design the counter storage layer (Redis with INCR/EXPIRE)
  - Verify: In-memory store chosen (not database); supports TTL-based expiration
- [ ] Step 4: Define rate-limiting rules and storage (YAML/config files on disk, cached in memory by workers)
  - Verify: Rules are decoupled from code; workers pull rules from disk and cache them
- [ ] Step 5: Define HTTP response behavior for throttled requests
  - Verify: Returns HTTP 429; includes X-Ratelimit-Remaining, X-Ratelimit-Limit, X-Ratelimit-Retry-After headers

### Deep Dive Steps
- [ ] Step 1: Address race conditions in distributed counter updates
  - Verify: Using Lua scripts or Redis sorted sets instead of naive read-then-write; locks avoided for performance
- [ ] Step 2: Solve synchronization across multiple rate limiter servers
  - Verify: Centralized Redis data store shared by all rate limiter instances (not sticky sessions)
- [ ] Step 3: Optimize performance for global users
  - Verify: Multi-data-center edge deployment; traffic routed to closest edge server
- [ ] Step 4: Choose consistency model for distributed counters
  - Verify: Eventual consistency accepted for rate limiting (not strong consistency)
- [ ] Step 5: Design monitoring to validate effectiveness
  - Verify: Can detect if rules are too strict (dropping valid requests) or algorithm is wrong for traffic pattern (e.g., flash sales)

### After Design (Wrap-Up)
- [ ] Discussed hard vs. soft rate limiting
- [ ] Mentioned rate limiting at different OSI layers (not just Layer 7 / HTTP)
- [ ] Covered client best practices: caching, backoff, understanding limits, exception handling
- [ ] Addressed single points of failure (what if Redis goes down?)
- [ ] Discussed monitoring and analytics for tuning rules and algorithms

## KEY CONCEPTS

### Rate Limiter
**Definition:** A component that controls the rate of traffic sent by a client or service. In HTTP, it limits the number of client requests allowed over a specified period. If the API request count exceeds the threshold, excess calls are blocked.
**When to use:** Any system with public-facing APIs, third-party API cost concerns, or shared resources vulnerable to abuse.
**When NOT to use:** Fully trusted internal services with no cost or capacity concerns.
**Correct usage:** Place server-side or in middleware/API gateway; use in-memory store (Redis) for counters; return HTTP 429 with rate-limit headers.
**Misuse indicators:** Implementing on client-side only; using a database for counter storage; no headers to inform clients of their quota.
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Prevents DoS and abuse | Adds latency to every request path |
| Reduces cost on third-party APIs | Requires additional infrastructure (Redis) |
| Protects servers from overload | Must be tuned: too strict drops valid traffic, too loose is ineffective |

### Rate Limiter Middleware
**Definition:** Instead of placing rate limiting logic inside API servers, a separate middleware component sits between clients and API servers, throttling requests before they reach the backend.
**When to use:** When you want to decouple rate limiting from business logic; when using microservices with an API gateway.
**When NOT to use:** When your tech stack already has built-in rate limiting; when you need full algorithm control and a third-party gateway limits your choices.
**Correct usage:** Middleware checks counter in Redis, forwards allowed requests, returns 429 for rejected ones. Optionally enqueues rejected requests to a message queue.
**Misuse indicators:** Rate limiting logic scattered across individual API server code; no centralized enforcement point.
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Clean separation of concerns | Additional network hop |
| Reusable across all API endpoints | Must be highly available (it's on the critical path) |

### Rate Limiting Rules
**Definition:** Configuration that defines throttle policies, typically written in YAML and stored on disk. Workers pull rules from disk and cache them in memory.
**When to use:** Always -- rules define the "what" of rate limiting (which domain, which key, what limit, what time unit).
**When NOT to use:** N/A -- every rate limiter needs rules.
**Correct usage:** Store rules on disk as config files; use worker processes to periodically load them into an in-memory cache; allow operators to update rules without code deploys.
**Misuse indicators:** Rules hardcoded in application code; no way to change limits without redeploying.
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Operators can tune limits without code changes | Stale cache if workers don't refresh frequently |
| Flexible per-domain, per-endpoint, per-action rules | Complexity of rule management at scale |

**Example rules (from Lyft's open-source rate limiter):**
- domain: messaging, key: message_type=marketing, limit: 5 per day
- domain: auth, key: auth_type=login, limit: 5 per minute

### Rate Limiter HTTP Headers
**Definition:** HTTP response headers that communicate rate limit status to clients.
**When to use:** Always, when rate limiting HTTP APIs.
**When NOT to use:** N/A.
**Correct usage:** Include these headers in every response:
- `X-Ratelimit-Remaining`: remaining allowed requests in the current window
- `X-Ratelimit-Limit`: how many calls the client can make per time window
- `X-Ratelimit-Retry-After`: seconds to wait before retrying (returned with 429 responses)
**Misuse indicators:** Returning 429 with no headers; clients have no way to know their quota or when to retry.

### Hard vs. Soft Rate Limiting
**Definition:** Hard rate limiting means the number of requests cannot exceed the threshold. Soft rate limiting means requests can exceed the threshold for a short period.
**When to use:** Hard -- for strict security or billing enforcement. Soft -- for best-effort limiting where occasional bursts are acceptable.
**When NOT to use:** Hard -- when brief spikes are tolerable and strict enforcement would hurt UX. Soft -- when strict enforcement is legally or financially required.

## ARCHITECTURE WALKTHROUGH

### Component Map
| Component | Role | Technology Options |
|-----------|------|-------------------|
| Rate limiter middleware | Intercepts requests, checks counters, allows or rejects | Custom middleware, API gateway (Kong, AWS API Gateway, Nginx) |
| Counter store | Stores request counts with TTL-based expiration | Redis (INCR + EXPIRE commands) |
| Rules storage | Persists rate-limiting configuration | YAML files on disk |
| Rules cache | In-memory copy of rules for fast access | In-memory cache populated by worker processes |
| Workers | Pull rules from disk, push to cache | Background worker processes |
| Message queue (optional) | Holds rate-limited requests for deferred processing | Kafka, RabbitMQ, SQS |
| API servers | Handle actual business logic | Application servers |

### Data Flow
1. Client sends HTTP request
2. Request hits rate limiter middleware first
3. Middleware loads applicable rules from the rules cache
4. Middleware fetches the current counter and last request timestamp from Redis
5. If counter < limit: request is forwarded to API servers; counter is incremented in Redis
6. If counter >= limit: middleware returns HTTP 429 (Too Many Requests) with X-Ratelimit-Retry-After header; request is either dropped or forwarded to a message queue for later processing
7. In parallel, worker processes periodically pull rules from disk and update the rules cache

### Data Model
| Table/Store | Fields | Purpose |
|-------------|--------|---------|
| Redis counters | key: `{user_id}:{endpoint}:{window}`, value: integer counter, TTL: window duration | Track request count per entity per time window |
| Rules (YAML on disk) | domain, descriptors (key, value), rate_limit (unit, requests_per_unit) | Define throttling policies |

## ALGORITHM/TECHNIQUE COMPARISON

### Token Bucket
**How it works:**
1. A bucket holds tokens up to a maximum capacity (bucket size)
2. A refiller adds tokens at a fixed rate (refill rate); if the bucket is full, extra tokens overflow and are discarded
3. Each incoming request consumes one token; if a token is available, the request proceeds; if no tokens remain, the request is dropped

**Parameters:**
| Parameter | Purpose | Typical Value |
|-----------|---------|---------------|
| Bucket size | Maximum number of tokens (burst capacity) | e.g., 4 tokens |
| Refill rate | Tokens added per unit time | e.g., 2 tokens/second or 4 tokens/minute |

**Pros:**
- Easy to implement
- Memory efficient
- Allows bursts of traffic for short periods (as long as tokens remain)

**Cons:**
- Two parameters (bucket size, refill rate) can be challenging to tune properly

**When to choose this:** When you need to allow short bursts while enforcing an average rate; when memory efficiency matters.
**Real-world usage:** Amazon, Stripe
**Example:** Bucket size = 4, refill rate = 4 per minute. At 1:00:00, bucket has 4 tokens. One request arrives and consumes 1 token (3 left). At 1:00:05, 3 requests arrive and consume 3 tokens (0 left). At 1:00:20, a request arrives but 0 tokens remain -- request is dropped. At 1:01:00, 4 tokens are refilled.

**Bucket allocation:** Number of buckets depends on rate-limiting rules. Different buckets for different API endpoints per user (e.g., 1 post/sec, 150 friends/day, 5 likes/sec = 3 buckets per user). Per-IP throttling = 1 bucket per IP. Global system limit = 1 shared global bucket.

### Leaking Bucket
**How it works:**
1. When a request arrives, check if the FIFO queue is full
2. If the queue is not full, add the request to the queue
3. If the queue is full, drop the request
4. Requests are pulled from the queue and processed at a fixed rate (outflow rate)

**Parameters:**
| Parameter | Purpose | Typical Value |
|-----------|---------|---------------|
| Bucket size | Queue size -- maximum number of requests held | Depends on capacity |
| Outflow rate | Number of requests processed per unit time | e.g., 10 requests/second |

**Pros:**
- Memory efficient given the limited queue size
- Requests processed at a fixed rate -- suitable for use cases requiring stable outflow

**Cons:**
- A burst of traffic fills the queue with old requests; recent requests will be rate limited even if the system has capacity later
- Two parameters that might not be easy to tune

**When to choose this:** When you need a stable, predictable processing rate regardless of input traffic patterns.
**Real-world usage:** Shopify

### Fixed Window Counter
**How it works:**
1. Divide the timeline into fixed-size time windows and assign a counter to each window
2. Each request increments the counter for the current window by one
3. Once the counter reaches the pre-defined threshold, new requests are dropped until a new time window starts

**Parameters:**
| Parameter | Purpose | Typical Value |
|-----------|---------|---------------|
| Window size | Duration of each fixed time window | e.g., 1 second, 1 minute |
| Threshold | Maximum requests allowed per window | e.g., 3 requests/second, 5 requests/minute |

**Pros:**
- Memory efficient
- Easy to understand
- Resetting available quota at the end of a unit time window fits certain use cases

**Cons:**
- Spike in traffic at the edges of a window can allow more requests than the quota (up to 2x the allowed rate)

**When to choose this:** When simplicity and memory efficiency are priorities and approximate enforcement is acceptable.
**Real-world usage:** Common in simple API rate limiters.
**Example:** System allows max 5 requests per minute. Window resets at the human-friendly round minute. 5 requests arrive between 2:00:30-2:01:00 (allowed, counter = 5). 5 more requests arrive between 2:01:00-2:01:30 (allowed, new window counter = 5). But in the rolling 1-minute window from 2:00:30 to 2:01:30, 10 requests went through -- twice the allowed rate.

### Sliding Window Log
**How it works:**
1. Keep a log (sorted set) of request timestamps, typically in Redis
2. When a new request arrives, remove all outdated timestamps (older than the start of the current rolling window)
3. Add the new request's timestamp to the log
4. If the log size <= allowed count, accept the request; otherwise reject it

**Parameters:**
| Parameter | Purpose | Typical Value |
|-----------|---------|---------------|
| Window size | Duration of the rolling window | e.g., 1 minute |
| Allowed count | Maximum requests permitted in the rolling window | e.g., 2 requests/minute |

**Pros:**
- Very accurate -- in any rolling window, requests will not exceed the rate limit
- No edge-of-window burst problem

**Cons:**
- Consumes a lot of memory because even rejected requests' timestamps might still be stored in the log

**When to choose this:** When accuracy is the top priority and you can afford the memory cost.
**Real-world usage:** Systems requiring strict, exact rate enforcement.
**Example:** Limit = 2 requests per minute. Request at 1:00:01 -- log = [1:00:01], size 1 <= 2, allowed. Request at 1:00:30 -- log = [1:00:01, 1:00:30], size 2 <= 2, allowed. Request at 1:00:50 -- log = [1:00:01, 1:00:30, 1:00:50], size 3 > 2, rejected (timestamp still stored). Request at 1:01:40 -- outdated timestamps (before 1:00:40) removed: [1:00:50, 1:01:40], size 2 <= 2, allowed.

### Sliding Window Counter
**How it works:**
1. Hybrid of fixed window counter and sliding window log
2. Calculate the request count in the rolling window using a weighted formula:
   - Requests in current window + requests in previous window * overlap percentage of the rolling window and previous window
3. If the calculated count < limit, accept; otherwise reject

**Parameters:**
| Parameter | Purpose | Typical Value |
|-----------|---------|---------------|
| Window size | Duration of each fixed window | e.g., 1 minute |
| Threshold | Maximum requests allowed per rolling window | e.g., 7 requests/minute |

**Pros:**
- Smooths out spikes in traffic because the rate is based on the average rate of the previous window
- Memory efficient

**Cons:**
- Only works for not-so-strict look-back windows; it is an approximation because it assumes requests in the previous window are evenly distributed
- However, according to Cloudflare experiments, only 0.003% of requests are wrongly allowed or rate limited among 400 million requests

**When to choose this:** When you need better accuracy than fixed window but cannot afford the memory cost of sliding window log; when approximate enforcement is acceptable.
**Real-world usage:** Cloudflare
**Example:** Limit = 7 requests/minute. Previous minute had 5 requests. Current minute (so far) has 3 requests. Current time is at 30% position in the current minute (70% overlap with previous window). Rolling count = 3 + 5 * 0.7 = 6.5, rounded down to 6. Since 6 < 7, the request is allowed.

### Summary Comparison Table
| Approach | Best For | Weakness | Real-World Usage |
|----------|----------|----------|-----------------|
| Token bucket | Burst-tolerant limiting with average-rate enforcement | Two parameters to tune | Amazon, Stripe |
| Leaking bucket | Stable, fixed-rate output processing | Bursts fill queue with stale requests; new requests dropped | Shopify |
| Fixed window counter | Simple, memory-efficient per-window caps | Edge-of-window bursts can allow 2x quota | Common in simple APIs |
| Sliding window log | Exact rolling-window accuracy | High memory usage (stores every timestamp) | Strict enforcement scenarios |
| Sliding window counter | Balanced accuracy + memory efficiency | Approximate (assumes even distribution in prior window) | Cloudflare |

## DESIGN REVIEW CRITERIA
When reviewing a system design, check:

### Completeness
- [ ] Rate limiter placement defined (server-side, middleware, or API gateway)?
- [ ] Rate-limiting algorithm chosen and justified?
- [ ] Counter storage defined (Redis or equivalent in-memory store)?
- [ ] Rate-limiting rules defined and externalized from code?
- [ ] HTTP 429 response with rate-limit headers specified?
- [ ] Strategy for rate-limited requests defined (drop vs. enqueue)?

### Correctness
- [ ] Race conditions addressed for concurrent counter updates (Lua script / sorted sets, not naive read-write)?
- [ ] Synchronization addressed for multi-server deployment (centralized Redis, not sticky sessions)?
- [ ] Algorithm matches traffic pattern (e.g., token bucket for bursts, leaking bucket for steady rate)?
- [ ] Edge-of-window burst problem acknowledged if using fixed window counter?

### Scalability
- [ ] Multi-data-center deployment discussed for global users?
- [ ] Eventual consistency model chosen for distributed counters?
- [ ] Can handle millions of users with multiple rate limiter servers sharing centralized Redis?

### Reliability
- [ ] High fault tolerance: system continues working if rate limiter (e.g., Redis) goes offline?
- [ ] Monitoring in place to detect if rules are too strict or algorithm is ineffective?
- [ ] Rules can be updated without code deploys?

## COMPONENT AUDIT TABLE
| Component | Must Have? | Purpose | Missing = What Breaks |
|-----------|-----------|---------|----------------------|
| Rate limiter middleware | Yes | Intercept and throttle requests before API servers | APIs exposed to DoS, abuse, cost overruns |
| Redis (counter store) | Yes | Fast in-memory counter with TTL | Database too slow for per-request counter checks; latency spikes |
| Rate-limiting rules (config) | Yes | Define throttle policies per domain/endpoint | No way to control what gets limited or how strictly |
| Rules cache | Yes | In-memory copy of rules for fast access | Every request reads from disk; unacceptable latency |
| Workers | Yes | Sync rules from disk to cache | Stale or missing rules in memory |
| HTTP rate-limit headers | Yes | Inform clients of quota and retry timing | Clients cannot self-regulate; blind retries cause more load |
| Message queue | Depends | Preserve rate-limited requests for deferred processing | Needed when dropping requests is unacceptable (e.g., orders) |
| Multi-DC edge servers | Depends | Reduce latency for geographically distributed users | High latency for distant users; needed at global scale |

## TRADEOFF EVALUATION
| Decision | Option A | Option B | Choose A When | Choose B When |
|----------|----------|----------|---------------|---------------|
| Where to place rate limiter | Server-side (in-app) | API gateway / middleware | Full algorithm control needed; tech stack supports it | Already using microservice gateway; limited engineering resources |
| Algorithm for bursty traffic | Token bucket | Leaking bucket | Short bursts are acceptable and desired | Steady, predictable output rate is required |
| Accuracy vs. memory | Sliding window log | Sliding window counter | Exact enforcement required; memory budget available | Approximate is fine; Cloudflare shows 0.003% error rate |
| Simplicity vs. edge-burst risk | Fixed window counter | Sliding window counter | Simplest implementation; edge bursts tolerable | Need to avoid 2x burst at window boundaries |
| Rate-limited request handling | Drop request | Enqueue to message queue | Requests are idempotent / retry-safe; simplicity preferred | Requests represent valuable work (orders, payments) that must not be lost |
| Multi-server sync | Sticky sessions | Centralized Redis | N/A (not recommended -- not scalable or flexible) | Always preferred for distributed rate limiting |
| Consistency model | Strong consistency | Eventual consistency | N/A (too expensive for rate limiting) | Always -- rate limiting tolerates slight inaccuracies |

## RED FLAGS
| Flag | Severity | Why It's Wrong | What to Do Instead |
|------|----------|----------------|-------------------|
| Client-side only rate limiting | High | Client requests can be easily forged by malicious actors; you may not control client implementation | Implement server-side or middleware rate limiting |
| Using a database for counters | High | Disk I/O is too slow for per-request counter lookups | Use in-memory cache (Redis) with INCR and EXPIRE |
| Naive read-then-write counter update | High | Race condition: concurrent requests read same value, both increment to same number, losing a count | Use Redis Lua scripts or sorted sets for atomic operations |
| Sticky sessions for multi-server sync | Medium | Not scalable, not flexible; breaks if server goes down | Use centralized Redis shared by all rate limiter instances |
| No rate-limit response headers | Medium | Clients have no visibility into quota; cannot self-regulate; blind retries amplify load | Always return X-Ratelimit-Remaining, X-Ratelimit-Limit, X-Ratelimit-Retry-After |
| Fixed window counter with strict SLA | Medium | Edge-of-window burst can allow 2x the allowed rate | Use sliding window log or sliding window counter |
| Hardcoded rate-limiting rules | Medium | Cannot adjust limits without code deploy; operators cannot respond to incidents quickly | Externalize rules to config files; cache in memory via workers |
| No monitoring after deployment | Medium | Cannot detect if rules are too strict (dropping valid requests) or too loose | Gather analytics; monitor dropped vs. allowed ratios; adjust rules/algorithm |

## COMMON MISTAKES
| Mistake | Why People Make It | Reality |
|---------|-------------------|---------|
| Jumping straight to an algorithm without scoping | Seems efficient | Interviewer wants to see you clarify: client vs. server? distributed? what throttle criteria? |
| Choosing only one algorithm for all cases | Simplicity | Different endpoints may need different algorithms; combine them |
| Ignoring distributed race conditions | Single-server mindset | At scale, multiple rate limiter instances will concurrently read/write counters |
| Forgetting about the rules layer | Focus on algorithm mechanics | The system needs externalized, configurable rules -- not just an algorithm |
| Not discussing what happens to rejected requests | Assumes "drop" is the only option | Some use cases require enqueuing for deferred processing (e.g., orders during overload) |
| Ignoring client-side best practices | Only thinking about server | Clients should cache, backoff, understand limits, and handle exceptions gracefully |

## SCALING TRIGGERS
| Current State | Bottleneck Signal | Add This | Result |
|---------------|-------------------|----------|--------|
| Single rate limiter server | Cannot handle traffic volume; single point of failure | Multiple rate limiter servers + centralized Redis | Horizontal scaling of rate limiter tier |
| Single Redis instance | Redis latency increases; risk of single point of failure | Redis cluster / replicas | Higher throughput and fault tolerance |
| Single data center | High latency for distant users | Multi-data-center edge deployment with eventual consistency | Lower latency globally; traffic routed to nearest edge |
| Fixed window counter | Burst at window edges exceeds SLA | Sliding window counter or sliding window log | Smoother rate enforcement across window boundaries |
| Rules hardcoded | Cannot adapt to changing traffic patterns (e.g., flash sales) | Externalized rules on disk + workers + cache | Operators can adjust limits without deploys |
| Drop-only for rejected requests | Lost orders/payments during overload | Message queue for deferred processing | Valuable requests preserved and processed later |

## FAILURE MODE ANALYSIS
| What Fails | Cascade Effect | Detection | Recovery |
|------------|---------------|-----------|----------|
| Redis down | Rate limiter cannot check counters; either all requests pass (fail-open) or all requests blocked (fail-closed) | Health checks on Redis; monitoring rate limiter error rates | Redis failover / cluster; decide fail-open policy to avoid total outage |
| Rate limiter middleware down | All requests either bypass limiting (if fail-open) or are blocked | Load balancer health checks; 5xx spike alerts | Multiple rate limiter instances behind load balancer; auto-restart |
| Rules cache stale / empty | Rate limiter applies wrong or no limits | Monitor cache freshness; alert on worker failures | Workers retry rule loading; fallback to default rules |
| Race condition on counter | Counter under-counts; more requests pass than allowed | Monitor actual request rate vs. configured limit | Switch to Lua scripts or Redis sorted sets for atomic operations |
| Clock skew across servers | Inconsistent window boundaries; inaccurate counting | NTP monitoring; time-sync alerts | Use centralized time source; NTP synchronization |

## TERMINOLOGY
| Term | Definition |
|------|-----------|
| Rate limiter | A component that controls the rate of traffic sent by a client or a service; limits the number of client requests allowed over a specified period |
| Token bucket | A rate-limiting algorithm where a bucket holds tokens refilled at a fixed rate; each request consumes a token; requests are dropped when the bucket is empty |
| Leaking bucket | A rate-limiting algorithm using a FIFO queue; requests are processed at a fixed outflow rate; new requests are dropped when the queue is full |
| Fixed window counter | A rate-limiting algorithm that divides time into fixed windows with a counter per window; requests are dropped when the counter reaches the threshold |
| Sliding window log | A rate-limiting algorithm that tracks timestamps of all requests in a rolling window using a sorted set; precise but memory-intensive |
| Sliding window counter | A hybrid algorithm that uses a weighted formula combining the current and previous window counts to approximate the rolling window request rate |
| HTTP 429 | "Too Many Requests" status code indicating a user has sent too many requests and is being rate limited |
| X-Ratelimit-Remaining | HTTP header indicating the remaining number of allowed requests within the current window |
| X-Ratelimit-Limit | HTTP header indicating how many calls the client can make per time window |
| X-Ratelimit-Retry-After | HTTP header indicating the number of seconds to wait before the client can make a request again without being throttled |
| Hard rate limiting | The number of requests cannot exceed the threshold under any circumstances |
| Soft rate limiting | Requests can exceed the threshold for a short period |
| API gateway | A fully managed middleware service that supports rate limiting, SSL termination, authentication, IP whitelisting, and serving static content |
| INCR (Redis) | Redis command that increases the stored counter value by 1 |
| EXPIRE (Redis) | Redis command that sets a timeout for a key; the key is automatically deleted when the timeout expires |
| Lua script (Redis) | A server-side script executed atomically in Redis; used to avoid race conditions in read-check-increment operations |

## RATIONALIZATION COUNTERS
| Excuse | Reality |
|--------|---------|
| "We don't need rate limiting -- our users are trustworthy" | Any public API can be abused by bots, scrapers, or accidental client bugs; rate limiting also protects against cost overruns on third-party APIs |
| "Client-side rate limiting is enough" | Client requests can be forged by malicious actors; you may not control the client implementation |
| "We'll just use a database for counters" | Disk-based storage is too slow for per-request counter lookups; in-memory stores (Redis) are necessary |
| "Race conditions won't happen at our scale" | Even moderate concurrency causes race conditions; two requests arriving simultaneously will cause counter under-count |
| "Sticky sessions solve the multi-server problem" | Sticky sessions are not scalable or flexible; a centralized data store (Redis) is the correct solution |
| "Fixed window counter is good enough" | Edge-of-window bursts can allow 2x the configured rate; discuss when you would need sliding window |
| "We don't need to tell clients they're rate limited" | Without headers (X-Ratelimit-Remaining, Retry-After), clients cannot self-regulate and will retry blindly, amplifying load |
| "Monitoring can wait until after launch" | Without monitoring, you cannot tell if rules are too strict (dropping valid traffic) or if the algorithm is wrong for your traffic pattern |

## SKILL CHAIN

### TRIGGERS (When to invoke this chapter's knowledge)
Invoke this when:
- [ ] User asks about designing a rate limiter or throttling system
- [ ] Design has public APIs with no abuse protection
- [ ] System calls third-party APIs with per-call costs and no call-volume governance
- [ ] Discussion of DoS protection, traffic shaping, or request throttling arises
- [ ] Distributed system design needs shared rate-limiting state
- [ ] Review reveals missing HTTP 429 handling or rate-limit headers

### PRODUCES (What state exists after applying)
After applying this:
- State: System has a rate limiter middleware with chosen algorithm, Redis-backed counters, externalized rules, HTTP 429 responses with rate-limit headers, and strategies for distributed race conditions and synchronization
- Artifacts: Component architecture (client -> rate limiter middleware -> API servers, with Redis and rules cache), algorithm selection rationale, rate-limiting rules configuration, HTTP response header specification

### NEXT CAPABILITY NEEDED
| If | Then Need | Because |
|----|-----------|---------|
| Rate-limited requests must be preserved | Message queue design (Chapter on messaging) | Dropped requests mean lost revenue for order/payment systems |
| System needs caching layer beyond rate-limit counters | Cache design (Chapter on caching) | Rate limiter uses Redis for counters; broader caching strategy needed for API responses |
| System must scale to millions of users globally | Consistent hashing / data partitioning | Redis cluster needs proper partitioning for global-scale counter storage |
| Need to design the API layer the rate limiter protects | API design / URL shortener / other system design chapters | Rate limiter is infrastructure; the APIs it protects need their own design |

## CSO KEYWORDS
rate limiter, rate limiting, throttling, token bucket, leaking bucket, fixed window counter, sliding window log, sliding window counter, API gateway, Redis, INCR, EXPIRE, HTTP 429, too many requests, X-Ratelimit-Remaining, X-Ratelimit-Limit, X-Ratelimit-Retry-After, DoS protection, denial of service, distributed rate limiting, race condition, Lua script, synchronization, middleware, request throttling, burst traffic, API throttle, backoff, retry logic, hard rate limiting, soft rate limiting, Cloudflare, Amazon, Stripe, Shopify, Lyft, edge servers, multi-data-center, eventual consistency
