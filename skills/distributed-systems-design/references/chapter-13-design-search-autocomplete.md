# Chapter 13: Design a Search Autocomplete System

## DECISION GATE
**This chapter applies when ANY are true:**
- [ ] System needs to suggest query completions as users type (typeahead / search-as-you-type)
- [ ] System must return top-k most frequently searched queries matching a prefix
- [ ] Need to design a prefix-based search suggestion service at scale
- [ ] Building a "design top k" or "design top k most searched queries" system

**This chapter does NOT apply when:**
- [ ] Full-text search with arbitrary substring matching is required (not prefix-only)
- [ ] Spell check or autocorrect is the primary concern rather than query suggestion
- [ ] The dataset is small enough for a simple SQL LIKE query with no latency concerns
- [ ] Suggestions are not frequency/popularity-based (e.g., purely personalized recommendations)

## DETECTION CHECKLIST
Signs this chapter's knowledge is needed:
- [ ] Design calls for returning suggestions as a user types each character
- [ ] Requirement mentions "autocomplete," "typeahead," or "search-as-you-type"
- [ ] System must serve prefix-matching results within 100ms latency
- [ ] Design must handle billions of queries per day for suggestion data
- [ ] Need to rank suggestions by popularity or frequency
- [ ] Design uses a relational database with `LIKE 'prefix%'` queries at scale (bottleneck signal)
- [ ] No trie or prefix-optimized data structure is present in the design
- [ ] Data gathering and query serving are not separated (coupled read/write paths)

## PROBLEM -> COMPONENT FIT TABLE
| Problem/Requirement | Component/Technique | Why It Fits | Tradeoff |
|---------------------|---------------------|-------------|----------|
| Fast prefix lookup at scale | Trie (prefix tree) data structure | Tree structure designed for string retrieval; prefix traversal is O(p) | Memory-intensive; requires careful serialization for persistence |
| Top-k results per prefix in O(1) | Cache top-k queries at each trie node | Eliminates subtree traversal and sorting at query time | Significant space overhead -- every node stores k entries; updates propagate to ancestors |
| Limit prefix search depth | Cap max prefix length (e.g., 50 chars) | Reduces "find prefix node" from O(p) to O(1) constant | Very long queries won't get unique suggestions |
| High read QPS (~24K-48K) | Trie Cache (distributed in-memory cache) | Keeps trie in memory for sub-millisecond reads | Requires weekly snapshot refresh; cache miss on cold start |
| Persistent trie storage | Trie DB (document store or key-value store) | Durable storage for trie rebuilds and cache replenishment | Added complexity of serialization; two storage option tradeoffs |
| Frequency data collection at scale | Analytics logs + Aggregators pipeline | Decouples write path from read path; batch processing is efficient | Suggestions are not real-time; stale by aggregation window (e.g., weekly) |
| Uneven data distribution across shards | Shard map manager | Analyzes historical data patterns to assign prefix ranges to shards evenly | Extra lookup hop; shard map must be maintained |
| Filtering inappropriate content | Filter layer between Trie Cache and API servers | Removes hateful/violent/explicit suggestions without rebuilding trie | Adds latency layer; filter rules must be maintained |
| Reduce backend request volume | Browser caching (cache-control: private, max-age=3600) | Autocomplete suggestions don't change frequently; saves round trips | Stale results for up to cache TTL |
| Reduce logging overhead | Data sampling (log 1 out of every N requests) | Dramatically reduces storage and processing for analytics | Less precise frequency counts; rare queries may be missed |

## IMPLEMENTATION CHECKLIST

### Before Starting (Scope the Problem)
- [ ] Is matching only at the beginning of a query, or also in the middle? (Answer: beginning only)
- [ ] How many autocomplete suggestions to return? (Typical: 5)
- [ ] How are suggestions ranked? (Popularity / historical query frequency)
- [ ] Is spell check or autocorrect in scope? (Typically no)
- [ ] What languages are supported? (English only initially; multi-language is extension)
- [ ] Are queries case-sensitive? (Typically no -- lowercase only)
- [ ] How many DAU? (Example: 10 million)
- [ ] Does the system need real-time trending query support?

### High-Level Design Steps
- [ ] Step 1: Identify the two core services -- data gathering service and query service
  - Verify: Write path (collecting query frequencies) is separated from read path (serving suggestions)
- [ ] Step 2: Design data gathering service with frequency table (query, frequency)
  - Verify: Frequency table updates on each new search query in the simplified version
- [ ] Step 3: Design query service that returns top 5 results matching a prefix
  - Verify: SQL approach works for small data: `SELECT * FROM frequency_table WHERE query LIKE 'prefix%' ORDER BY frequency DESC LIMIT 5`
- [ ] Step 4: Acknowledge high-level design limitations (SQL LIKE is too slow at scale) and transition to deep dive
  - Verify: Interviewer agrees with the direction before diving deeper

### Deep Dive Steps
- [ ] Step 1: Design the trie data structure with frequency info at each node
  - Verify: Each node stores character, children, and frequency; leaf nodes represent complete queries
- [ ] Step 2: Apply optimization -- limit max prefix length to reduce find-prefix from O(p) to O(1)
  - Verify: p is capped at a small constant (e.g., 50)
- [ ] Step 3: Apply optimization -- cache top-k queries at every trie node
  - Verify: Each node stores pre-computed top-k list; total lookup is O(1) + O(1) = O(1)
- [ ] Step 4: Redesign data gathering service as offline pipeline: Analytics Logs -> Aggregators -> Aggregated Data -> Workers -> Trie DB -> Trie Cache
  - Verify: Trie is rebuilt weekly (or at appropriate interval); real-time updates are not hitting the trie directly
- [ ] Step 5: Design query service flow: User -> Load Balancer -> API Servers -> Trie Cache (-> Trie DB on miss)
  - Verify: AJAX requests, browser caching (max-age=3600), and data sampling are included as optimizations
- [ ] Step 6: Define trie operations (create, update, delete)
  - Verify: Create from aggregated data; update via weekly replacement or node-level propagation; delete via filter layer
- [ ] Step 7: Design storage scaling with shard map manager
  - Verify: Sharding is not naive alphabetic (a-m, n-z) but uses historical data distribution analysis

### After Design (Wrap-Up)
- [ ] Discussed multi-language support (Unicode characters in trie nodes)
- [ ] Discussed country-specific tries stored in CDNs for geo-aware suggestions
- [ ] Discussed real-time trending queries (sharding, recency-weighted ranking, stream processing with Kafka/Spark/Storm)
- [ ] Addressed single points of failure (replicated trie cache, multiple API servers)
- [ ] Discussed monitoring and operational concerns

## KEY CONCEPTS

### Trie (Prefix Tree)
**Definition:** A trie (pronounced "try") is a tree-like data structure that can compactly store strings. The name comes from the word "retrieval," indicating it is designed for string retrieval operations.
**Properties:**
- A trie is a tree-like data structure
- The root represents an empty string
- Each node stores a character and has 26 children (one for each possible character)
- Each tree node represents a single word or a prefix string
**When to use:** Prefix-based lookups where you need to find all strings sharing a common prefix
**When NOT to use:** Substring search (not prefix-only); very small datasets where a hash map suffices
**Correct usage:** Store frequency info at nodes; cache top-k at each node for O(1) retrieval
**Misuse indicators:**
- Traversing entire subtree at query time instead of using cached top-k
- Updating trie in real-time on every query instead of batch rebuilds
- No frequency data stored in nodes
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| O(p) prefix lookup (O(1) with length limit) | High memory usage, especially with top-k caching at every node |
| Natural prefix grouping for autocomplete | Complex to serialize/persist and update |
| Can be sharded by prefix ranges | Rebuilding is expensive (done offline by workers) |

### Naive Trie Algorithm (Unoptimized)
**Definition:** The basic algorithm to get top k most searched queries from a trie.
**Steps:**
1. Find the prefix node. Time complexity: O(p) where p = length of prefix
2. Traverse the subtree from prefix node to get all valid children. Time complexity: O(c) where c = number of children
3. Sort the children and get top k. Time complexity: O(c log c)
**Total time complexity:** O(p) + O(c) + O(c log c)
**When to use:** Only for understanding the concept; too slow for production at scale
**When NOT to use:** Any production system -- traversing entire subtree is impractical for large tries

### Optimized Trie Algorithm
**Definition:** Two optimizations applied to the naive trie algorithm to achieve O(1) query time.
**Optimization 1 -- Limit max prefix length:** Users rarely type very long queries. Capping prefix length at a small constant (e.g., 50) reduces "find prefix" from O(p) to O(small constant) = O(1).
**Optimization 2 -- Cache top-k at each node:** Store the top k most frequently used queries at every node. Since k is small (5-10), this is feasible. Eliminates subtree traversal and sorting entirely.
**Optimized time complexity:** O(1) to find prefix + O(1) to return cached top k = O(1)
**Tradeoff:** Trading space for time -- storing top-k at every node requires significant memory, but fast response time is critical.

### Data Gathering Service (Offline Pipeline)
**Definition:** An offline pipeline that collects, aggregates, and processes search query data to build/rebuild the trie periodically.
**Components:**
1. **Analytics Logs** -- Raw search query data; append-only, not indexed
2. **Aggregators** -- Process raw logs into aggregated frequency data; aggregation interval depends on use case (real-time apps: shorter intervals; general search: weekly)
3. **Aggregated Data** -- Weekly frequency counts per query (query, time, frequency)
4. **Workers** -- Servers that perform async jobs to build trie data structure from aggregated data and store in Trie DB
5. **Trie DB** -- Persistent storage for the trie
6. **Trie Cache** -- Distributed in-memory cache; weekly snapshot of Trie DB
**When to use:** Any autocomplete system at scale where real-time updates are not required
**When NOT to use:** When suggestions must reflect real-time trending queries (e.g., breaking news on Twitter)
**Misuse indicators:** Updating trie on every query in real-time (kills query service performance); not separating read and write paths

### Trie DB Storage Options
**Definition:** Two approaches for persisting the trie data structure.
**Option 1 -- Document store:** Periodically serialize the entire trie and store as a document. MongoDB is a good fit. Simple but coarse-grained.
**Option 2 -- Key-value store:** Map every prefix to a key in a hash table; map the data on each trie node (top-k list) to the value. Enables fine-grained access.
**When to choose document store:** Simpler implementation; trie is rebuilt wholesale on a schedule
**When to choose key-value store:** Need fine-grained reads/writes; want to leverage existing KV infrastructure

### Trie Operations
**Create:** Trie is created by workers using aggregated data from Analytics Log/DB.
**Update -- Option 1:** Rebuild the trie weekly. New trie replaces the old one. Preferred for most use cases.
**Update -- Option 2:** Update individual trie nodes directly. When a node is updated, all ancestors up to root must also be updated (because ancestors cache top-k lists that may include the changed query). Acceptable only when trie is small.
**Delete:** A filter layer sits between Trie Cache and API servers to remove hateful, violent, sexually explicit, or dangerous suggestions. Unwanted suggestions are removed from the database asynchronously so the next trie rebuild excludes them.

### Shard Map Manager
**Definition:** A lookup service that maintains a mapping of which prefix ranges are stored on which shard, based on historical data distribution analysis.
**Why needed:** Naive alphabetic sharding (a-m on server 1, n-z on server 2) creates uneven distribution -- far more words start with 'c' than 'x'.
**How it works:** Analyzes historical query distribution to assign prefix ranges to shards evenly. Example: 's' alone gets one shard; 'u', 'v', 'w', 'x', 'y', 'z' combined share one shard.
**Scaling beyond 26:** Can shard on second or third character level. E.g., queries starting with 'a' split into 4 servers: 'aa-ag', 'ah-an', 'ao-au', 'av-az'.

### Query Service Optimizations
**AJAX requests:** Browsers send AJAX requests to fetch autocomplete results without refreshing the whole page.
**Browser caching:** Autocomplete suggestions cached in browser with `cache-control: private, max-age=3600`. Google uses this -- results cached for 1 hour.
**Data sampling:** For large-scale systems, logging every query is expensive. Only log 1 out of every N requests to reduce processing and storage.

## ARCHITECTURE WALKTHROUGH

### Component Map
| Component | Role | Technology Options |
|-----------|------|-------------------|
| Analytics Logs | Store raw search query data (append-only) | Log files, HDFS, S3 |
| Aggregators | Process raw logs into frequency counts | MapReduce, Spark, custom ETL |
| Aggregated Data | Store weekly query frequency counts | Data warehouse, columnar store |
| Workers | Build trie from aggregated data on schedule | Worker servers, job schedulers |
| Trie DB | Persistent trie storage | MongoDB (document store), key-value store |
| Trie Cache | In-memory distributed trie cache | Redis, Memcached, custom distributed cache |
| Filter Layer | Remove inappropriate suggestions | Custom rules engine in front of cache |
| API Servers | Serve autocomplete requests from trie cache | Application servers behind load balancer |
| Load Balancer | Distribute traffic across API servers | Nginx, AWS ALB |
| Shard Map Manager | Route prefix queries to correct shard | Lookup DB/service |

### Data Flow

**Data Gathering (Write Path):**
1. Users perform search queries
2. Analytics logs capture raw query data (append-only, not indexed)
3. Aggregators process logs into weekly frequency counts (query, time, frequency)
4. Workers build trie data structure from aggregated data
5. Workers store trie in Trie DB
6. Trie Cache takes weekly snapshot from Trie DB

**Query Service (Read Path):**
1. User types a character; client sends AJAX request (e.g., `search?q=di`)
2. Request hits load balancer
3. Load balancer routes to API servers
4. API servers query Trie Cache for top-k suggestions matching the prefix
5. On cache hit: return top-k results immediately
6. On cache miss: fetch from Trie DB, replenish cache, return results
7. Results pass through filter layer to remove inappropriate suggestions
8. Response returned to client; client caches results (max-age=3600)

### API Design
| Endpoint | Method | Parameters | Response |
|----------|--------|------------|----------|
| `GET /v1/search/autocomplete` | GET | `q` (partial query string) | Top 5 suggested query strings, sorted by frequency |

### Data Model
| Table/Store | Fields | Purpose |
|-------------|--------|---------|
| frequency_table (high-level) | query (string), frequency (integer) | Store query strings and their search frequency |
| analytics_log | query (string), time (timestamp) | Raw append-only log of all search queries |
| aggregated_data | query (string), time (week start), frequency (integer) | Weekly aggregated frequency counts |
| trie_db (document store) | serialized trie (blob) | Persist entire trie as serialized snapshot |
| trie_db (key-value store) | key: prefix (string), value: top-k list | Persist each trie node as a key-value pair |

## ALGORITHM/TECHNIQUE COMPARISON

### Naive SQL Approach
**How it works:**
1. Maintain a frequency table with (query, frequency) columns
2. On each autocomplete request, run: `SELECT * FROM frequency_table WHERE query LIKE 'prefix%' ORDER BY frequency DESC LIMIT 5`
3. Return results

**Pros:**
- Simple to implement
- Works with existing relational database infrastructure

**Cons:**
- Full table scan with LIKE query is slow at scale
- Database becomes bottleneck under high QPS

**When to choose this:** Small dataset, low traffic, prototype/MVP

### Trie with Cached Top-K
**How it works:**
1. Build trie offline from aggregated query frequency data
2. Each node stores the prefix character and a cached list of top-k queries
3. On autocomplete request, find prefix node in O(1), return cached top-k in O(1)

**Pros:**
- O(1) query time after both optimizations
- Scales horizontally via sharding
- Read path completely decoupled from write path

**Cons:**
- Complex to build and maintain
- High memory usage (top-k cached at every node)
- Suggestions are stale by the aggregation window (e.g., up to 1 week)

**When to choose this:** Large-scale production system with high QPS and strict latency requirements

### Summary Comparison Table
| Approach | Best For | Weakness | Real-World Usage |
|----------|----------|----------|-----------------|
| SQL LIKE query | Small datasets, prototypes | O(n) scan; DB bottleneck at scale | Early-stage products |
| Trie with cached top-k | Large-scale autocomplete (>10K QPS) | Memory-heavy; stale data; complex ops | Google, Facebook, Amazon |

## DESIGN REVIEW CRITERIA

### Completeness
- [ ] Trie data structure is present as core data structure?
- [ ] Data gathering pipeline is separate from query serving path?
- [ ] Trie Cache layer exists for in-memory reads?
- [ ] Persistent Trie DB for durability?
- [ ] Load balancer in front of API servers?
- [ ] Filter layer for inappropriate content?
- [ ] Shard map manager for storage scaling?
- [ ] Browser caching and AJAX discussed?
- [ ] Data sampling strategy for logging?

### Correctness
- [ ] Top-k queries are cached at each trie node (not computed at query time)?
- [ ] Prefix length is capped to bound lookup time?
- [ ] Trie updates happen offline (not on every query)?
- [ ] Sharding uses historical data distribution (not naive alphabetic split)?
- [ ] Trie node updates propagate to ancestor nodes (top-k lists)?
- [ ] Filter layer is between cache and API servers (not modifying trie directly)?

### Scalability
- [ ] Can handle ~24K QPS (10M DAU baseline) and peak ~48K QPS?
- [ ] Horizontal scaling via trie sharding with shard map manager?
- [ ] Can scale beyond 26 shards using multi-level prefix sharding?
- [ ] Data pipeline can handle 0.4GB new data daily?
- [ ] Trie cache is distributed across multiple servers?

### Reliability
- [ ] No single point of failure in query path (replicated cache, multiple API servers)?
- [ ] Cache miss falls back to Trie DB?
- [ ] Trie DB has persistence and backup?
- [ ] Weekly trie rebuild means old trie is available until new one is verified?
- [ ] Filter layer handles edge cases (new inappropriate terms)?

## COMPONENT AUDIT TABLE
| Component | Must Have? | Purpose | Missing = What Breaks |
|-----------|-----------|---------|----------------------|
| Trie data structure | Yes | Core data structure for prefix matching | Falls back to slow SQL LIKE queries; cannot meet latency SLA |
| Trie Cache | Yes | In-memory fast reads | Every query hits Trie DB; latency spikes, DB overload |
| Trie DB | Yes | Persistent trie storage | Cache loss = total data loss; no recovery path |
| Analytics Logs | Yes | Raw query data capture | No data to build frequency counts; suggestions never update |
| Aggregators | Yes | Process logs into usable frequency data | Raw logs are too large and unstructured to build trie from |
| Workers | Yes | Build trie from aggregated data | Trie never gets created or updated |
| Load Balancer | Yes | Distribute query traffic | Single API server is SPOF; cannot scale horizontally |
| API Servers | Yes | Serve autocomplete requests | No interface between users and trie cache |
| Filter Layer | Yes | Remove inappropriate suggestions | Hateful/violent/explicit content shown to users |
| Shard Map Manager | Depends | Route queries to correct shard based on data distribution | Needed when trie exceeds single server; naive sharding causes hot spots |
| Browser Cache | Recommended | Reduce redundant requests | 20x more requests hit backend (one per keystroke per query) |
| Data Sampling | Recommended | Reduce logging volume | Excessive storage and processing costs for analytics pipeline |

## TRADEOFF EVALUATION
| Decision | Option A | Option B | Choose A When | Choose B When |
|----------|----------|----------|---------------|---------------|
| Trie update strategy | Weekly full rebuild | Individual node updates | Trie is large; top suggestions stable; simplicity preferred | Trie is small; need faster propagation of frequency changes |
| Trie DB storage | Document store (MongoDB) | Key-value store | Simple serialization; trie rebuilt wholesale each cycle | Need fine-grained prefix-level reads/writes |
| Aggregation frequency | Weekly | Real-time (short intervals) | General search (Google keywords); suggestions stable | Real-time apps (Twitter); trending queries matter |
| Sharding strategy | Naive alphabetic (first char) | Shard map manager with historical analysis | Very small scale; uniform distribution acceptable | Production scale; must avoid hot partitions from uneven letter distribution |
| Space vs. time | Basic trie (traverse subtree) | Cached top-k at every node | Memory is extremely constrained | Latency SLA is strict (<100ms); memory is available |
| Query logging | Log every query | Data sampling (1 in N) | Small scale; need precise frequency data | Large scale; storage/processing cost is concern |

## RED FLAGS
| Flag | Severity | Why It's Wrong | What to Do Instead |
|------|----------|----------------|-------------------|
| Using SQL LIKE queries at scale for autocomplete | High | Full table scan; O(n) per query; DB becomes bottleneck | Use trie data structure with cached top-k |
| Updating trie in real-time on every user query | High | Billions of queries/day would destroy trie performance; updates slow down reads | Decouple data gathering; rebuild trie offline on a schedule |
| Traversing entire subtree at query time to find top-k | High | O(c) + O(c log c) is too slow for large tries | Cache top-k queries at each node for O(1) retrieval |
| Naive alphabetic sharding (a-m, n-z) | Medium | Uneven distribution -- 'c' has far more words than 'x' | Use shard map manager with historical data distribution analysis |
| No browser caching for autocomplete results | Medium | Every keystroke generates a backend request; 20x amplification | Set cache-control: private, max-age=3600 |
| No filter layer for inappropriate content | High | Hateful/violent/explicit suggestions shown to users | Add filter layer between Trie Cache and API servers |
| Coupled read and write paths | High | Write load (data gathering) degrades read performance (query serving) | Separate data gathering pipeline from query service |

## COMMON MISTAKES
| Mistake | Why People Make It | Reality |
|---------|-------------------|---------|
| Jumping to trie design without scoping requirements | Trie seems obvious for autocomplete | Must clarify: prefix-only matching, number of suggestions (5), ranking method (frequency), language, scale (DAU) |
| Ignoring the data gathering pipeline | Focus on the "interesting" trie part | Data gathering is half the system -- interviewers expect analytics logs, aggregation, and offline trie building |
| Not discussing trie optimizations | Basic trie seems sufficient | Unoptimized trie is O(p + c + c log c); interviewers want to see prefix length limiting and top-k caching |
| Assuming uniform data distribution for sharding | Simple alphabetic split seems fair | Letter frequency in English is highly uneven; must use historical analysis |
| Forgetting about inappropriate content filtering | Focus on happy path | Production systems must filter hateful/violent/explicit suggestions |
| Not mentioning browser caching | Focus on server-side only | Browser caching eliminates massive redundant traffic (Google uses max-age=3600) |

## SCALING TRIGGERS
| Current State | Bottleneck Signal | Add This | Result |
|---------------|-------------------|----------|--------|
| SQL frequency table | Query latency >100ms under load | Trie data structure | O(1) prefix lookup instead of O(n) table scan |
| Basic trie (traverse subtree) | Subtree traversal too slow for large tries | Top-k caching at every node | O(1) total query time |
| Single trie server | Trie too large to fit in memory on one server | Shard map manager + multiple shard servers | Distributed trie; each shard fits in memory |
| Real-time trie updates | Write load degrading read performance | Offline data gathering pipeline (weekly rebuild) | Read path isolated from write path |
| Every query logged | Storage/processing costs exploding | Data sampling (1 in N) | Dramatically reduced analytics overhead |
| Every keystroke hits backend | Backend QPS 20x search QPS | Browser caching (max-age=3600) | Most keystrokes served from local cache |
| Naive alphabetic sharding | Hot shards for common letters (s, c, t) | Historical distribution-based shard mapping | Even load across shards |
| Single region deployment | High latency for distant users | Country-specific tries in CDNs | Lower latency globally |

## FAILURE MODE ANALYSIS
| What Fails | Cascade Effect | Detection | Recovery |
|------------|---------------|-----------|----------|
| Trie Cache server down | Cache miss; requests fall through to Trie DB; increased latency and DB load | Health checks; cache hit ratio drops | Replenish cache from Trie DB snapshot; spin up replacement cache server |
| Trie DB unavailable | Cache misses cannot be replenished; new trie builds cannot be persisted | DB health monitoring; worker job failures | Failover to DB replica; cache continues serving from existing snapshot |
| Worker job fails | Trie not updated on schedule; stale suggestions | Job monitoring; alerting on missed schedules | Retry worker job; fall back to previous trie version |
| Aggregator pipeline failure | No new aggregated data; workers build trie from stale data | Pipeline monitoring; data freshness checks | Replay from analytics logs; fix pipeline and reprocess |
| Shard map manager unavailable | API servers cannot route prefix queries to correct shard | Health checks; latency spikes | Failover to cached shard map; replicate shard map manager |
| Filter layer down | Inappropriate suggestions shown to users | Filter health monitoring; content reports spike | Fail closed (return no results) or fail to cached filtered results; restore filter layer |
| Analytics log storage full | New queries not logged; future trie rebuilds miss recent data | Storage monitoring; disk usage alerts | Expand storage; enable log rotation; increase sampling rate |

## ESTIMATION TEMPLATE
| Metric | Assumption | Calculation | Result |
|--------|-----------|-------------|--------|
| Daily searches | 10M DAU, 10 searches/person/day | 10,000,000 x 10 | 100M searches/day |
| Avg query size | 4 words x 5 chars, ASCII (1 byte/char) | 4 x 5 x 1 | 20 bytes/query |
| Requests per search | 1 request per character typed (avg 20 chars) | 20 requests/search | 20 requests/search |
| QPS | 10M users x 10 queries x 20 chars / 86,400 sec | 10M x 10 x 20 / 86400 | ~24,000 QPS |
| Peak QPS | QPS x 2 | 24,000 x 2 | ~48,000 QPS |
| New daily storage | 20% of queries are new | 10M x 10 x 20 bytes x 20% | 0.4 GB/day |

## TERMINOLOGY
| Term | Definition |
|------|-----------|
| Autocomplete | Feature that predicts and suggests completions for a partially typed query; also called typeahead, search-as-you-type, or incremental search |
| Trie (prefix tree) | A tree-like data structure that can compactly store strings, designed for string retrieval operations. Name comes from "retrieval" |
| Prefix | The initial substring typed by the user, used to look up matching queries in the trie |
| Frequency table | A table with two fields -- query (the search string) and frequency (the number of times it has been searched) |
| Data gathering service | The write-path subsystem that collects user queries, aggregates them, and builds the trie offline |
| Query service | The read-path subsystem that serves autocomplete suggestions from the trie cache |
| Trie Cache | A distributed cache system that keeps the trie in memory for fast reads; takes weekly snapshots from Trie DB |
| Trie DB | Persistent storage for the trie; can be a document store (MongoDB) or key-value store |
| Shard map manager | A lookup service that maintains mappings of prefix ranges to shards based on historical data distribution |
| Filter layer | A component between Trie Cache and API servers that removes inappropriate (hateful, violent, explicit) suggestions |
| Data sampling | Logging only 1 out of every N requests to reduce storage and processing overhead |
| Aggregators | Components that process raw analytics logs into structured frequency data at a configurable interval |
| Workers | Servers performing asynchronous jobs to build the trie data structure at regular intervals |

## RATIONALIZATION COUNTERS
| Excuse | Reality |
|--------|---------|
| "A simple database query with LIKE is fast enough" | At 24K+ QPS with millions of rows, SQL LIKE causes full table scans and will not meet the 100ms latency requirement |
| "We can update the trie in real-time as queries come in" | Billions of daily queries would overwhelm the trie with writes; top suggestions are stable enough for batch rebuilds |
| "Alphabetic sharding is fair enough" | English letter frequency is highly uneven -- 'c', 's', 't' have far more entries than 'x', 'z'; you will create hot partitions |
| "We don't need to worry about inappropriate content" | Production autocomplete must filter hateful/violent/explicit suggestions; this is a legal and brand safety requirement |
| "Browser caching isn't necessary for autocomplete" | Without browser caching, every keystroke hits the backend -- that's a 20x amplification of search QPS |
| "The basic trie algorithm traversing subtrees is fine" | O(c + c log c) for subtree traversal is unacceptable at scale; caching top-k at each node reduces this to O(1) |
| "We don't need to discuss the data pipeline" | The data gathering service is half the system architecture; skipping it signals an incomplete design |

## SKILL CHAIN

### TRIGGERS (When to invoke this chapter's knowledge)
Invoke this when:
- [ ] User asks about designing autocomplete, typeahead, or search-as-you-type
- [ ] User asks about "design top k" or "top k most searched queries"
- [ ] Design requires prefix-based query suggestions at scale
- [ ] System needs to suggest completions with sub-100ms latency
- [ ] Reviewing a design that uses SQL LIKE for prefix matching at high QPS

### PRODUCES (What state exists after applying)
After applying this:
- State: A complete autocomplete system with separated data gathering pipeline and query service, trie-based storage with O(1) lookups, distributed caching, content filtering, and storage sharding
- Artifacts: Component architecture (analytics logs -> aggregators -> workers -> trie DB -> trie cache -> API servers), API design, data model, estimation calculations, scaling strategy with shard map manager

### NEXT CAPABILITY NEEDED
| If | Then Need | Because |
|----|-----------|---------|
| Trie DB uses key-value store | Chapter 6: Design a Key-Value Store | Need to understand KV store internals for trie persistence |
| Need real-time trending queries | Stream processing knowledge (Kafka, Spark Streaming, Storm) | Weekly batch rebuild cannot surface breaking news queries |
| Multi-language support needed | Unicode encoding and internationalization patterns | Trie nodes must handle Unicode characters beyond 26 English letters |
| System requires rate limiting on autocomplete API | Chapter 4: Design a Rate Limiter | Protect backend from abuse or excessive client requests |
| Need to scale globally across regions | CDN and geo-routing knowledge | Country-specific tries stored in CDNs reduce cross-region latency |

## CSO KEYWORDS
autocomplete, typeahead, search-as-you-type, incremental search, trie, prefix tree, top k, top-k queries, search suggestions, query frequency, data gathering service, query service, trie cache, trie DB, prefix matching, shard map manager, filter layer, browser caching, data sampling, analytics logs, aggregators, workers, document store, key-value store, AJAX, cache-control, max-age, Unicode, multi-language, trending queries, stream processing, design top k most searched queries
