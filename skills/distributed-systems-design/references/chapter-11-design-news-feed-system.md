# Chapter 11: Design a News Feed System

> **Scale note.** This chapter describes a feed at millions of daily users (fan-out pipelines, feed caches, the celebrity problem). A forum or social feed with thousands to tens of thousands of users does not need any of it: the home feed is a single indexed SQL query computed at read time. For that size use the `centralized-systems-design` skill (`reference-designs.md`, design 1). For what changes at each size, see `scale-tiers.md` in the `system-design` skill. Also read `updates-since-the-classics.md` alongside this chapter.

## DECISION GATE
**This chapter applies when ANY are true:**
- [ ] System needs to display an aggregated feed of content from multiple sources (friends, pages, groups)
- [ ] Users publish content that must be distributed to followers/friends in near real-time
- [ ] System requires a social feed with millions of daily active users
- [ ] Design involves fan-out of content to large numbers of recipients
- [ ] System must support both content publishing and content retrieval at scale

**This chapter does NOT apply when:**
- [ ] System is a simple blog or CMS with single-author content
- [ ] No social/follow graph exists (users do not subscribe to other users' content)
- [ ] Content is not time-ordered or aggregated from multiple producers
- [ ] System is a messaging/chat system (1:1 or small group, not broadcast)

## DETECTION CHECKLIST
Signs this chapter's knowledge is needed:
- [ ] Design involves a "feed", "timeline", or "stream" of aggregated content
- [ ] System must push or pull content updates from friends/followees to a user's view
- [ ] No fan-out strategy is discussed despite users having large follower counts
- [ ] Design has no caching layer for feed data despite high read frequency
- [ ] Celebrity/hotkey problem not addressed for users with millions of followers
- [ ] No distinction between feed publishing flow and feed retrieval flow
- [ ] Missing graph database or equivalent for friend/follower relationships
- [ ] No message queue between fanout service and workers

## PROBLEM -> COMPONENT FIT TABLE
| Problem/Requirement | Component/Technique | Why It Fits | Tradeoff |
|---------------------|---------------------|-------------|----------|
| Distribute posts to friends' feeds | Fanout service + message queue | Decouples publishing from delivery; workers process asynchronously | Added complexity; eventual consistency |
| Fast feed retrieval | News feed cache (pre-computed) | Pre-computed feed IDs avoid expensive on-the-fly aggregation | Memory cost; stale data for inactive users |
| Store friend/follower relationships | Graph database | Optimized for traversing relationships and friend recommendations | Specialized infrastructure; less mature tooling |
| Celebrities with millions of followers | Hybrid fan-out (push + pull) | Avoids hotkey problem by pulling celebrity content on read | More complex logic; two code paths |
| High read volume for feed content | Multi-layer cache (news feed, content, user, social graph, counters) | Each data type cached independently at appropriate granularity | Memory cost; cache invalidation complexity |
| Media content delivery (images, videos) | CDN | Stores and serves static media close to users for fast retrieval | CDN cost; cache invalidation lag |
| Spam and abuse prevention | Rate limiting on web servers | Limits posts per user per time period | May throttle legitimate power users |
| Authentication | auth_token on API requests | Validates user identity on every request | Token management overhead |
| Filtering unwanted content from feed | User settings filter in fanout service | Respects mute/block/privacy settings before pushing to feed | Extra lookup per friend during fanout |

## IMPLEMENTATION CHECKLIST

### Before Starting (Scope the Problem)
- [ ] Is this a mobile app, web app, or both?
- [ ] What are the important features? (publish post, view friends' posts, etc.)
- [ ] Is the feed sorted by reverse chronological order or ranked by relevance/score?
- [ ] How many friends can a user have? (e.g., 5000)
- [ ] What is the traffic volume? (e.g., 10 million DAU)
- [ ] Can the feed contain media files (images, videos), or just text?
- [ ] What are the latency requirements for feed retrieval?

### High-Level Design Steps
- [ ] Step 1: Identify the two core flows -- feed publishing and newsfeed building (retrieval)
  - Verify: Both flows are clearly separated with distinct components
- [ ] Step 2: Define the newsfeed APIs (feed publishing API, newsfeed retrieval API)
  - Verify: APIs use proper authentication (auth_token) and are RESTful
- [ ] Step 3: Design the feed publishing flow (user -> load balancer -> web servers -> post service + fanout service + notification service)
  - Verify: Post is persisted to DB and cache; fanout delivers to friends' feeds; notifications sent
- [ ] Step 4: Design the newsfeed building/retrieval flow (user -> load balancer -> web servers -> news feed service -> news feed cache)
  - Verify: Feed IDs retrieved from cache, then hydrated with user/post data from respective caches

### Deep Dive Steps
- [ ] Step 1: Add authentication and rate limiting to web servers
  - Verify: Only users with valid auth_token can post; post rate is limited per time period
- [ ] Step 2: Choose fan-out strategy (fan-out on write, fan-out on read, or hybrid)
  - Verify: Hybrid approach used -- push for normal users, pull for celebrities/high-follower accounts
- [ ] Step 3: Design the fanout service detail (graph DB lookup -> user cache filter -> message queue -> fanout workers -> news feed cache)
  - Verify: Friend IDs fetched from graph DB; filtered by user settings; sent via message queue; workers write <post_id, user_id> to news feed cache
- [ ] Step 4: Design the newsfeed retrieval detail (news feed cache -> hydrate with user cache + post cache -> return JSON)
  - Verify: Feed IDs resolved to full objects; media served from CDN; response is fully hydrated JSON
- [ ] Step 5: Design the cache architecture with 5 layers (News Feed, Content, Social Graph, Action, Counters)
  - Verify: Each layer serves a distinct data type; hot content has separate cache; only IDs stored in feed cache to limit memory

### After Design (Wrap-Up)
- [ ] Addressed scaling the database (vertical vs horizontal scaling, SQL vs NoSQL, master-slave replication, read replicas, consistency models, database sharding)
- [ ] Web tier is stateless
- [ ] Caching is used extensively across all layers
- [ ] Multiple data centers supported
- [ ] Components are loosely coupled with message queues
- [ ] Monitoring key metrics (QPS during peak hours, latency on feed refresh)

## KEY CONCEPTS

### Fan-out on Write (Push Model)
**Definition:** News feed is pre-computed during write time. A new post is delivered to friends' cache immediately after it is published.
**When to use:** For the majority of normal users with a bounded number of friends (e.g., up to 5000)
**When NOT to use:** For celebrities or users with millions of followers; for inactive users who rarely log in
**Correct usage:** Upon post creation, fanout service pushes new post ID to each friend's news feed cache via message queue and workers
**Misuse indicators:** Applied uniformly to all users including celebrities, causing hotkey problems and slow fanout
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| News feed generated in real-time, pushed to friends immediately | Slow and time-consuming if user has many friends (hotkey problem) |
| Fetching news feed is fast because it is pre-computed | Pre-computing feeds for inactive users wastes computing resources |

### Fan-out on Read (Pull Model)
**Definition:** The news feed is generated during read time. This is an on-demand model. Recent posts are pulled when a user loads her home page.
**When to use:** For celebrities or users with very large follower counts; for infrequently active users
**When NOT to use:** When low-latency feed retrieval is critical for the majority of users
**Correct usage:** When a user with many followers posts, do not fan out; instead, followers pull that content on demand when they load their feed
**Misuse indicators:** Applied to all users, making feed retrieval slow for everyone
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Does not waste resources on inactive users | Fetching feed is slow since it is not pre-computed |
| No hotkey problem since data is not pushed to friends | Higher read latency for every feed load |

### Hybrid Fan-out Approach
**Definition:** A combination of push and pull models that uses fan-out on write for the majority of users and fan-out on read for celebrities/high-follower users.
**When to use:** When the system has a mix of normal users and celebrities/high-follower accounts
**When NOT to use:** When all users have roughly equal, small follower counts (pure push is simpler)
**Correct usage:** Push model for normal users to keep feed retrieval fast; pull model for celebrity content to avoid system overload; consistent hashing to mitigate hotkey problem
**Misuse indicators:** No threshold defined for switching between push and pull; consistent hashing not applied
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Fast feed retrieval for most users | More complex implementation with two code paths |
| Avoids hotkey problem for celebrities | Must maintain celebrity/high-follower user classification |

### News Feed Cache Structure
**Definition:** The news feed cache stores <post_id, user_id> mappings rather than full post/user objects, to keep memory consumption small. A configurable limit bounds the number of entries per user.
**When to use:** Always, for the news feed cache layer
**When NOT to use:** N/A -- this is a best practice for feed caches
**Correct usage:** Store only IDs in the feed cache; hydrate with full objects from user cache and post cache at retrieval time
**Misuse indicators:** Storing entire user and post objects in the feed cache, leading to excessive memory consumption
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Small memory footprint per user's feed | Requires additional cache lookups to hydrate feed at read time |
| Cache miss rate is low since users mostly view latest content | Configurable limit may drop older posts that a user might want |

### Five-Layer Cache Architecture
**Definition:** Cache is divided into 5 layers: News Feed (stores IDs of news feeds), Content (stores post data with hot cache for popular content), Social Graph (stores follower/following relationships), Action (stores likes, replies, other actions), and Counters (stores like count, reply count, follower count, etc.).
**When to use:** For any news feed system at scale
**When NOT to use:** For a minimal prototype or very small-scale system
**Correct usage:** Each layer independently caches its own data type; hot content gets a dedicated cache tier within the Content layer
**Misuse indicators:** Single flat cache for all data types; no hot-cache separation for viral content
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Each data type cached at appropriate granularity | Complex cache infrastructure to manage |
| Hot content isolated to prevent cache eviction of normal content | Multiple cache lookups needed to assemble a complete feed item |

## ARCHITECTURE WALKTHROUGH

### Component Map
| Component | Role | Technology Options |
|-----------|------|-------------------|
| Load Balancer | Distribute traffic to web servers | Nginx, HAProxy, AWS ALB |
| Web Servers | Route requests to internal services; enforce authentication and rate limiting | Nginx, Express, Spring |
| Post Service | Persist posts in database and cache | Custom microservice |
| Fanout Service | Fetch friend IDs, filter by settings, dispatch to message queue | Custom microservice |
| Fanout Workers | Consume from message queue, write <post_id, user_id> to news feed cache | Worker pool / consumers |
| Notification Service | Inform friends of new content via push notifications | Firebase, APNs, custom |
| News Feed Service | Fetch feed IDs from cache, hydrate with user/post data, return JSON | Custom microservice |
| Graph Database | Store and query friend/follower relationships | Neo4j, Amazon Neptune, JanusGraph |
| Post DB | Persistent storage for post data | MySQL, PostgreSQL, Cassandra |
| User DB | Persistent storage for user profiles | MySQL, PostgreSQL |
| Post Cache | Cache layer for post content | Redis, Memcached |
| User Cache | Cache layer for user profile data | Redis, Memcached |
| News Feed Cache | Cache layer for pre-computed feed (post_id, user_id mappings) | Redis, Memcached |
| Message Queue | Decouple fanout service from fanout workers | Kafka, RabbitMQ, SQS |
| CDN | Serve media content (images, videos) for fast retrieval | CloudFront, Akamai, Cloudflare |

### Data Flow

#### Feed Publishing Flow
1. User publishes a post via `POST /v1/me/feed` with content and auth_token
2. Load balancer distributes the request to a web server
3. Web server authenticates the user (validates auth_token) and applies rate limiting
4. Post service persists the post in Post DB and Post Cache
5. Fanout service fetches friend IDs from Graph DB
6. Fanout service gets friends' data from User Cache, filters out muted/blocked users based on user settings
7. Fanout service sends friends list and new post ID to the Message Queue
8. Fanout workers consume from the Message Queue
9. Fanout workers store <post_id, user_id> entries in the News Feed Cache for each eligible friend
10. Notification service sends push notifications to inform friends of new content

#### Newsfeed Retrieval Flow
1. User sends a request to retrieve news feed via `GET /v1/me/feed`
2. Load balancer redistributes the request to a web server
3. Web server routes the request to the News Feed Service
4. News Feed Service gets a list of post IDs from the News Feed Cache
5. News Feed Service fetches complete user and post objects from User Cache and Post Cache to construct the fully hydrated news feed
6. The fully hydrated news feed is returned in JSON format back to the client for rendering
7. Media content (images, videos) is served from the CDN

### API Design
| Endpoint | Method | Parameters | Response |
|----------|--------|------------|----------|
| `/v1/me/feed` | POST | content (text of the post), auth_token (authentication) | Success/failure status |
| `/v1/me/feed` | GET | auth_token (authentication) | Fully hydrated news feed in JSON (username, profile picture, post content, post image, etc.) |

### Data Model
| Table/Store | Fields | Purpose |
|-------------|--------|---------|
| Post DB | post_id, user_id, content, media_urls, created_at | Persistent storage of all posts |
| User DB | user_id, username, profile_picture, settings | Persistent storage of user profiles |
| Graph DB | user_id, friend_id, relationship_type | Friend/follower relationships and recommendations |
| News Feed Cache | post_id, user_id | Pre-computed feed entries per user (mapping table) |
| Post Cache | post_id -> post object | Fast access to post content |
| User Cache | user_id -> user object | Fast access to user profiles |

## ALGORITHM/TECHNIQUE COMPARISON

### Fan-out on Write (Push)
**How it works:**
1. User publishes a new post
2. Fanout service fetches all friend IDs from graph database
3. Filters friends based on user settings (mute, block, privacy)
4. Sends friend list + post ID to message queue
5. Fanout workers write <post_id, user_id> to each friend's news feed cache

**Parameters:**
| Parameter | Purpose | Typical Value |
|-----------|---------|---------------|
| Max friends per user | Bounds the fan-out cardinality | 5000 |
| News feed cache limit | Max entries per user's cached feed | Configurable (e.g., 500-1000) |
| Worker pool size | Number of fanout workers consuming from queue | Scales with load |

**Pros:**
- Real-time feed generation; pushed to friends immediately
- Feed retrieval is fast (pre-computed)

**Cons:**
- Hotkey problem for users with many friends/followers
- Wastes resources pre-computing feeds for inactive users

**When to choose this:** Majority of users with bounded friend counts; when low read latency is paramount

### Fan-out on Read (Pull)
**How it works:**
1. User requests their news feed
2. System fetches recent posts from all friends on the fly
3. Aggregates and sorts by reverse chronological order
4. Returns the assembled feed

**Pros:**
- No wasted resources for inactive users
- No hotkey problem

**Cons:**
- Slow feed retrieval since feed is not pre-computed

**When to choose this:** Celebrity accounts with very large follower counts; users who are rarely active

### Summary Comparison Table
| Approach | Best For | Weakness | Real-World Usage |
|----------|----------|----------|-----------------|
| Fan-out on Write (Push) | Normal users with bounded friend count; low-latency reads | Hotkey problem with high-follower users; wastes resources for inactive users | Facebook (for normal users) |
| Fan-out on Read (Pull) | Celebrity/high-follower users; inactive users | Slow read-time aggregation | Twitter (historically for celebrities) |
| Hybrid (Push + Pull) | Systems with mixed user types (normal + celebrity) | More complex implementation | Facebook, Twitter (modern approach) |

## DESIGN REVIEW CRITERIA
When reviewing a system design, check:

### Completeness
- [ ] Load balancer present for web tier?
- [ ] Two distinct flows identified (feed publishing and feed retrieval)?
- [ ] Authentication and rate limiting on web servers?
- [ ] Post service for persisting posts to DB and cache?
- [ ] Fanout service with graph DB integration for friend lookup?
- [ ] Message queue between fanout service and fanout workers?
- [ ] News feed cache for pre-computed feed IDs?
- [ ] Notification service for push notifications?
- [ ] CDN for media content delivery?
- [ ] Cache architecture covering all data types (feed, content, social graph, actions, counters)?

### Correctness
- [ ] Fan-out strategy addresses the celebrity/hotkey problem (hybrid approach)?
- [ ] News feed cache stores only IDs, not full objects?
- [ ] Friend filtering respects mute/block/privacy settings?
- [ ] Feed retrieval hydrates IDs with data from user cache and post cache?
- [ ] Graph database used for friend relationships (not relational DB)?

### Scalability
- [ ] Can handle 10M+ DAU?
- [ ] Horizontal scaling path exists for web servers, fanout workers, and caches?
- [ ] Consistent hashing applied to distribute requests/data evenly?
- [ ] Database sharding strategy discussed?
- [ ] Read replicas for read-heavy workloads?

### Reliability
- [ ] No single point of failure (load balancer, replicated caches, DB replicas)?
- [ ] Message queue provides durability for fanout jobs?
- [ ] Multiple data center support discussed?
- [ ] Failover strategy for cache and database layers?

## COMPONENT AUDIT TABLE
| Component | Must Have? | Purpose | Missing = What Breaks |
|-----------|-----------|---------|----------------------|
| Load Balancer | Yes | Distribute traffic across web servers | Single server bottleneck; no horizontal scaling |
| Web Servers (with auth + rate limiting) | Yes | Route requests; enforce security | No authentication; spam/abuse vulnerability |
| Post Service | Yes | Persist posts to DB and cache | Posts not stored; data loss |
| Fanout Service | Yes | Distribute posts to friends' feeds | Friends never see new posts in their feed |
| Graph Database | Yes | Store friend/follower relationships | Cannot determine who to fan out to; slow relationship queries |
| Message Queue | Yes | Decouple fanout service from workers | Tight coupling; fanout blocks on slow workers; no retry on failure |
| Fanout Workers | Yes | Process fanout jobs asynchronously | Fanout service does all work synchronously; cannot scale independently |
| News Feed Cache | Yes | Store pre-computed feed IDs | Every feed request requires expensive DB queries; high latency |
| Post Cache | Yes | Fast access to post content | Every feed hydration hits the database; slow retrieval |
| User Cache | Yes | Fast access to user profiles | Feed hydration slow; DB overloaded |
| Notification Service | Recommended | Inform users of new content | Users must manually refresh to discover new posts |
| CDN | Recommended | Serve media content close to users | High latency for images/videos; origin server overloaded |

## TRADEOFF EVALUATION
| Decision | Option A | Option B | Choose A When | Choose B When |
|----------|----------|----------|---------------|---------------|
| Fan-out strategy | Fan-out on Write (Push) | Fan-out on Read (Pull) | Users have bounded friend counts; low read latency is critical | Users have millions of followers; many inactive users |
| Fan-out strategy | Pure Push or Pull | Hybrid (Push + Pull) | All users have similar, small follower counts | Mix of normal users and celebrities |
| Feed cache content | Store full objects | Store only IDs | Very small scale; simplicity preferred | At scale; memory is a constraint |
| Friend data store | Relational DB | Graph DB | Simple friend list with no recommendation needs | Need friend recommendations and relationship traversal |
| Database scaling | Vertical scaling | Horizontal scaling (sharding) | Early stage; traffic is manageable | High traffic; single DB cannot handle load |
| Consistency model | Strong consistency | Eventual consistency | Financial or critical data | Social feed where slight delay is acceptable |

## RED FLAGS
| Flag | Severity | Why It's Wrong | What to Do Instead |
|------|----------|----------------|-------------------|
| No fan-out strategy discussed | High | Cannot deliver posts to friends' feeds efficiently | Define push, pull, or hybrid approach with clear rationale |
| Pure push model for all users including celebrities | High | Hotkey problem; fanout to millions of followers will overload system | Use hybrid: push for normal users, pull for celebrities |
| Storing full post/user objects in news feed cache | Medium | Excessive memory consumption; cache becomes unmanageable | Store only <post_id, user_id> IDs; hydrate at read time |
| No message queue between fanout service and workers | High | Tight coupling; no buffering; cannot handle burst traffic | Add message queue (Kafka, RabbitMQ) to decouple and buffer |
| Single flat cache for all data types | Medium | Different data types have different access patterns and eviction needs | Use 5-layer cache: News Feed, Content, Social Graph, Action, Counters |
| No rate limiting on post creation | Medium | Vulnerable to spam and abusive content flooding | Add rate limiting on web servers |
| No CDN for media content | Medium | High latency for images/videos; origin servers overloaded | Serve media from CDN |
| Using relational DB for friend graph | Low | Slow traversal for friend-of-friend queries and recommendations | Use graph database (Neo4j, Neptune) |

## COMMON MISTAKES
| Mistake | Why People Make It | Reality |
|---------|-------------------|---------|
| Treating publishing and retrieval as a single flow | Seems simpler to combine | They have fundamentally different performance characteristics and must be designed separately |
| Not discussing the celebrity/hotkey problem | Overlooked edge case | Interviewers specifically look for awareness of this problem; it is a core design challenge |
| Ignoring user settings filtering during fanout | Focused on happy path | Muted/blocked users and privacy settings must be checked before pushing to feeds |
| Skipping the cache architecture discussion | Assumes "just add Redis" is sufficient | A news feed system requires a multi-layer cache strategy with distinct tiers for different data types |
| Not clarifying requirements first | Eager to start designing | Understanding scope (mobile/web, DAU, features, ordering) is critical before proposing architecture |
| Proposing only one fan-out strategy | Thinks one-size-fits-all | Hybrid is the recommended approach; discuss tradeoffs of push vs pull before converging |

## SCALING TRIGGERS
| Current State | Bottleneck Signal | Add This | Result |
|---------------|-------------------|----------|--------|
| Single DB for posts | Write latency increasing; DB CPU saturated | Database sharding by user_id | Write load distributed across shards |
| Single DB for reads | Read latency >200ms on feed hydration | Read replicas | Read load distributed; lower latency |
| No cache layer | Every feed request hits DB | Multi-layer cache (news feed, content, user, social graph, counters) | Most reads served from cache; DB load drops dramatically |
| Pure push fan-out | Celebrity posts cause queue backup and worker saturation | Hybrid fan-out (pull for celebrities) | Eliminates hotkey problem; workers handle only bounded fan-out |
| Single data center | High latency for geographically distant users | Multiple data centers | Lower latency globally; disaster recovery |
| Media served from origin | Origin server bandwidth saturated; slow image/video loads | CDN | Media served from edge locations; origin offloaded |
| Fanout service synchronous | Post publishing blocks until all friends' feeds updated | Message queue + fanout workers | Async processing; publishing returns immediately |

## FAILURE MODE ANALYSIS
| What Fails | Cascade Effect | Detection | Recovery |
|------------|---------------|-----------|----------|
| News Feed Cache down | All feed retrievals hit DB; massive latency spike; DB may crash under load | Cache hit rate drops to 0; DB CPU spikes; feed latency alerts | Restart cache nodes; warm cache from DB; use cache replicas |
| Fanout Service down | New posts not distributed to friends' feeds; feeds become stale | Message queue depth grows; no new entries in news feed cache | Restart fanout service; message queue retains pending jobs for replay |
| Message Queue down | Fanout service cannot dispatch jobs; post publishing backs up | Queue health check fails; fanout worker idle | Failover to replica queue; retry pending fanout jobs |
| Graph DB down | Cannot fetch friend IDs; fanout halts | Graph query errors spike; fanout service logs errors | Failover to graph DB replica; cache friend lists as fallback |
| Post DB down | New posts cannot be persisted; data loss risk | Write error rate spikes; post service health check fails | Failover to DB replica; replay writes from write-ahead log |
| CDN down | Media content (images, videos) fails to load; degraded feed experience | CDN health check fails; client-side media load errors | Fall back to origin server; switch CDN provider |
| Load Balancer down | All traffic blocked; complete outage | No traffic reaching web servers; external health check fails | Failover to standby LB; DNS-level failover |

## ESTIMATION TEMPLATE
| Metric | Assumption | Calculation | Result |
|--------|-----------|-------------|--------|
| DAU | Given | 10 million | 10M |
| Average friends per user | Given | 5000 (max) | 5000 |
| Posts per user per day | Estimated | ~2 posts/day for active users (10% of DAU) | 2M posts/day |
| Feed publishing QPS | 2M posts / 86400 seconds | 2,000,000 / 86,400 | ~23 QPS |
| Peak publishing QPS | 5x average | 23 * 5 | ~115 QPS |
| Fan-out writes per post (avg) | Average 200 friends per user | 23 * 200 | ~4,600 cache writes/sec |
| Feed retrieval QPS | 10M DAU, each loads feed ~10 times/day | 10M * 10 / 86,400 | ~1,157 QPS |
| Peak retrieval QPS | 5x average | 1,157 * 5 | ~5,787 QPS |
| News feed cache size per user | 500 entries * (8 bytes post_id + 8 bytes user_id) | 500 * 16 bytes | 8 KB/user |
| Total news feed cache | 10M users * 8 KB | 10M * 8 KB | ~80 GB |

## TERMINOLOGY
| Term | Definition |
|------|-----------|
| News Feed | The constantly updating list of stories in the middle of your home page, including status updates, photos, videos, links, app activity, and likes from people, pages, and groups that you follow |
| Fan-out | The process of delivering a post to all friends/followers |
| Fan-out on Write (Push Model) | News feed is pre-computed during write time; a new post is delivered to friends' cache immediately after it is published |
| Fan-out on Read (Pull Model) | News feed is generated during read time; an on-demand model where recent posts are pulled when a user loads their home page |
| Hotkey Problem | When a user with many friends/followers publishes a post, fetching the friend list and generating news feeds for all of them is slow and time-consuming, overloading certain keys/nodes |
| Consistent Hashing | A technique to distribute requests/data more evenly, useful for mitigating the hotkey problem |
| Feed Publishing | The flow where a user publishes a post and it is written to cache/database and populated to friends' feeds |
| Newsfeed Building | The flow where a user retrieves their news feed, which is assembled from cached data |
| Hydration | The process of taking feed IDs from the news feed cache and fetching complete user and post objects to construct a fully rendered feed |

## RATIONALIZATION COUNTERS
| Excuse | Reality |
|--------|---------|
| "We can just use push for everyone" | Celebrity/high-follower users will cause hotkey problems and massive fan-out delays; hybrid approach is necessary |
| "We don't need a graph database for friends" | A relational DB works at small scale, but graph DB is far more efficient for relationship traversal and friend recommendations at scale |
| "Caching is straightforward -- just use one Redis cluster" | A news feed system needs 5 distinct cache layers (feed, content, social graph, actions, counters) with different access patterns |
| "We can store full objects in the feed cache" | This explodes memory usage; store only IDs and hydrate at read time |
| "Inactive users' feeds don't matter" | Pre-computing feeds for inactive users wastes resources; this is why hybrid fan-out matters |
| "We don't need a message queue for fanout" | Without a queue, fanout is synchronous and blocking; queue provides buffering, retry, and decoupling |

## SKILL CHAIN

### TRIGGERS (When to invoke this chapter's knowledge)
Invoke this when:
- [ ] User asks about designing a news feed, social feed, timeline, or activity stream
- [ ] System must aggregate and display content from multiple followed sources
- [ ] Design involves distributing user-generated content to followers/friends
- [ ] Celebrity/hotkey problem needs to be addressed in a social platform
- [ ] Discussion of push vs pull models for content distribution

### PRODUCES (What state exists after applying)
After applying this:
- State: Complete news feed system with feed publishing flow, feed retrieval flow, hybrid fan-out strategy, multi-layer cache architecture, and API design
- Artifacts: Component architecture diagram, API definitions, data model, cache layer design, fan-out strategy decision

### NEXT CAPABILITY NEEDED
| If | Then Need | Because |
|----|-----------|---------|
| System needs ranked/algorithmic feed instead of chronological | Ranking/recommendation system design | Reverse chronological is simplest; real systems use ML-based ranking |
| System needs real-time updates (new posts appear without refresh) | WebSocket or long-polling design | Current design requires user to pull; real-time needs push to client |
| System needs to handle post deletion/editing | Cache invalidation strategy | Updating/deleting a post must propagate across all friends' cached feeds |
| Media upload/processing is complex | Media processing pipeline design | CDN serves media but upload, transcoding, and thumbnail generation need their own pipeline |
| System needs content moderation | Content moderation pipeline | Spam, hate speech, and policy violations must be detected before or after publishing |

## CSO KEYWORDS
news feed, social feed, timeline, activity stream, fan-out, fan-out on write, fan-out on read, push model, pull model, hybrid fan-out, hotkey problem, celebrity problem, feed publishing, feed retrieval, newsfeed building, graph database, news feed cache, post cache, user cache, social graph cache, cache architecture, message queue, fanout workers, content delivery network, CDN, rate limiting, authentication, reverse chronological order, feed hydration, Facebook news feed, Twitter timeline, Instagram feed
