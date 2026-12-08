# Chapter 5: Design Consistent Hashing

## DECISION GATE
**This chapter applies when ANY are true:**
- [ ] System must distribute data/requests across multiple servers
- [ ] Need to add or remove servers without massive data redistribution
- [ ] Building a distributed cache, CDN, or load balancer
- [ ] Need to partition data horizontally (sharding) across a cluster
- [ ] System requires elastic scaling (auto-scaling server pools)

**This chapter does NOT apply when:**
- [ ] Single-server deployment with no growth expected
- [ ] Data fits entirely in one node and will continue to do so
- [ ] Static server pool that never changes (simple modular hashing suffices)
- [ ] Problem does not involve distributing data or requests across nodes

## DETECTION CHECKLIST
Signs this chapter's knowledge is needed:
- [ ] Design uses `hash(key) % N` to assign keys to servers
- [ ] Adding/removing a server causes most keys to be remapped
- [ ] Cache miss storms occur when the server pool changes
- [ ] Uneven data distribution across servers (hot partitions)
- [ ] Design mentions sharding but does not specify a partitioning strategy
- [ ] System needs to handle server failures gracefully without full redistribution

## PROBLEM -> COMPONENT FIT TABLE
| Problem/Requirement | Component/Technique | Why It Fits | Tradeoff |
|---------------------|---------------------|-------------|----------|
| Distribute data across N servers | Consistent hashing (hash ring) | Only k/n keys remapped on resize (vs. nearly all with modular hashing) | More complex than simple modulo |
| Uneven partition sizes after node changes | Virtual nodes | Spread each server across many ring positions for uniform distribution | More memory to store virtual node mappings |
| Hot partition / celebrity data problem | Virtual nodes + consistent hashing | Distributes data more evenly, mitigating hotspots | Tuning virtual node count is required |
| Server pool changes frequently (elastic scaling) | Consistent hashing | Minimal key redistribution on add/remove | Requires ring maintenance logic |
| Need balanced load across heterogeneous servers | Weighted virtual nodes | Assign more virtual nodes to more powerful servers | Increased ring complexity |

## IMPLEMENTATION CHECKLIST

### Before Starting (Scope the Problem)
- [ ] How many servers are in the pool (current and projected)?
- [ ] How frequently do servers get added or removed?
- [ ] What is the key space? What hash function will be used?
- [ ] Is even data distribution critical or acceptable to be approximate?
- [ ] Are servers homogeneous or heterogeneous in capacity?

### High-Level Design Steps
- [ ] Step 1: Define the hash space and form a hash ring
  - Verify: Hash function output range is well-defined (e.g., SHA-1: 0 to 2^160 - 1); ring wraps from max back to 0
- [ ] Step 2: Map servers onto the ring using the hash function applied to server IP or name
  - Verify: Each server has a deterministic, unique position on the ring
- [ ] Step 3: Map keys onto the ring using the same hash function (no modular operation)
  - Verify: Keys are placed on the ring independently of the number of servers
- [ ] Step 4: Define the lookup rule -- go clockwise from key position to find the first server
  - Verify: Every key maps to exactly one server; wrap-around at ring boundary works correctly

### Deep Dive Steps
- [ ] Step 1: Introduce virtual nodes to solve uneven partition sizes
  - Verify: Each physical server is represented by multiple virtual nodes on the ring; standard deviation of load distribution decreases as virtual node count increases
- [ ] Step 2: Tune the number of virtual nodes per server
  - Verify: With 100-200 virtual nodes, standard deviation is between 5%-10% of mean; balance between memory usage and distribution evenness
- [ ] Step 3: Implement affected-key detection for add/remove operations
  - Verify: When adding a server, only keys between the new node and the next node anticlockwise are redistributed; when removing, only keys between the removed node and the next node anticlockwise are redistributed to the next clockwise server

### After Design (Wrap-Up)
- [ ] Confirmed that adding a server redistributes only a fraction of keys (approximately k/n)
- [ ] Confirmed that removing a server redistributes only the keys owned by that server
- [ ] Discussed virtual node count tradeoff (balance vs. memory)
- [ ] Mentioned real-world usage: Amazon Dynamo, Apache Cassandra, Discord, Akamai CDN, Google Maglev

## KEY CONCEPTS

### The Rehashing Problem
**Definition:** When using `serverIndex = hash(key) % N` to distribute keys across N servers, changing N (adding or removing a server) causes most keys to be remapped to different servers, resulting in a storm of cache misses.
**When to use:** This is the *problem* that consistent hashing solves. Recognize it when a design uses modular hashing with a changing server pool.
**When NOT to use:** N/A -- this is the anti-pattern to avoid, not a technique to apply.
**Correct usage:** Identify this problem and replace it with consistent hashing.
**Misuse indicators:** Using `hash % N` in a system where N changes (servers added/removed).
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Simple to implement | Nearly all keys remapped when N changes |
| Works well when N is fixed | Cache miss storms on server pool changes |

### Hash Ring
**Definition:** A circular hash space where the output range of a hash function (e.g., SHA-1, range 0 to 2^160 - 1) is connected end-to-end to form a ring. Both servers and keys are mapped onto this ring using the hash function.
**When to use:** Whenever you need to distribute data across a dynamic set of servers.
**When NOT to use:** Static, fixed-size server pools where simple modulo hashing is sufficient.
**Correct usage:** Map servers by hashing their IP/name onto the ring. Map keys by hashing the key. To look up which server owns a key, go clockwise from the key's position until a server is found.
**Misuse indicators:** Using a modular operation on the hash ring (defeats the purpose); not wrapping the ring at the boundary.
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Only k/n keys remapped on server add/remove | More complex than modular hashing |
| Decouples key placement from number of servers | Basic approach can lead to uneven partitions |

### Virtual Nodes (Replicas)
**Definition:** A technique where each physical server is represented by multiple positions (virtual nodes) on the hash ring. For example, server 0 might be represented as s0_0, s0_1, s0_2 at different ring positions. Each server is responsible for multiple partitions (segments) of the ring.
**When to use:** Always -- the basic consistent hashing approach without virtual nodes has significant partition imbalance issues. Virtual nodes are essentially required for production use.
**When NOT to use:** Only when memory for storing virtual node mappings is extremely constrained (unlikely in practice).
**Correct usage:** Assign each server a configurable number of virtual nodes. More virtual nodes = more even distribution. With 100 virtual nodes, standard deviation is ~10% of mean; with 200 virtual nodes, ~5% of mean.
**Misuse indicators:** Using too few virtual nodes (poor balance); using too many (wasted memory); not mapping virtual nodes back to physical servers correctly.
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| More balanced data distribution | More space needed to store virtual node data |
| Standard deviation decreases with more virtual nodes | Increased complexity in ring management |
| Can weight servers differently by varying virtual node count | Lookup may be slightly slower with very large rings |

### Server Lookup (Clockwise Walk)
**Definition:** To determine which server a key is stored on, go clockwise from the key's hash position on the ring until the first server (or virtual node) is found.
**When to use:** Every key lookup in a consistent hashing scheme.
**When NOT to use:** N/A -- this is the fundamental lookup mechanism.
**Correct usage:** Efficiently implemented using a sorted list/tree of server positions and binary search to find the next server clockwise.
**Misuse indicators:** Linear scan instead of binary search; not handling the wrap-around case (key hashes near the end of the ring must wrap to the first server).
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| O(log N) lookup with sorted data structure | Requires maintaining sorted structure on ring changes |

### Finding Affected Keys
**Definition:** When a server is added, the affected range starts from the new node and moves anticlockwise around the ring until another server is found. Keys in that range are redistributed to the new server. When a server is removed, the affected range starts from the removed node and moves anticlockwise until another server is found. Keys in that range are redistributed to the next clockwise server.
**When to use:** Every time a server is added or removed from the ring.
**When NOT to use:** N/A -- this is the redistribution mechanism.
**Correct usage:** Only move the keys in the affected arc; do not rehash or redistribute unaffected keys.
**Misuse indicators:** Redistributing all keys instead of just the affected range; not correctly identifying the anticlockwise boundary.
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Minimal data movement | Must identify and migrate affected keys |
| Only a fraction of keys are redistributed | Temporarily increased load during migration |

## ALGORITHM/TECHNIQUE COMPARISON

### Modular Hashing (hash % N)
**How it works:**
1. Compute hash(key) using a hash function
2. Apply modulo: serverIndex = hash(key) % N
3. Route key to server at serverIndex

**Parameters:**
| Parameter | Purpose | Typical Value |
|-----------|---------|---------------|
| N | Number of servers in pool | Variable |
| Hash function | Maps keys to integers | MD5, SHA-1, etc. |

**Pros:**
- Extremely simple to implement
- Even distribution when N is fixed
- O(1) lookup

**Cons:**
- When N changes, nearly all keys are remapped
- Causes cache miss storms on server pool changes
- Not suitable for dynamic server pools

**When to choose this:** Only when the server pool is completely static and will never change.
**Real-world usage:** Simple static deployments.
**Example:** 4 servers, 8 keys. key0 (hash 18358617 % 4 = 1) -> server 1. When server 1 goes offline, hash % 3 remaps most keys: key0 (18358617 % 3 = 0) -> server 0. Most keys change servers.

### Consistent Hashing (Basic -- no virtual nodes)
**How it works:**
1. Create a hash ring from the hash function output range (e.g., 0 to 2^160 - 1 for SHA-1)
2. Map each server onto the ring by hashing its identifier (IP or name)
3. Map each key onto the ring by hashing the key (no modulo)
4. For each key, walk clockwise to find the first server -- that server owns the key

**Parameters:**
| Parameter | Purpose | Typical Value |
|-----------|---------|---------------|
| Hash function | Maps servers and keys to ring positions | SHA-1 (range 0 to 2^160 - 1) |
| Number of servers | Physical servers on the ring | Variable |

**Pros:**
- Only k/n keys remapped on add/remove (k = total keys, n = total servers)
- Simple concept

**Cons:**
- Uneven partition sizes when servers are added/removed (one server can get a partition 2x the size of another)
- Non-uniform key distribution possible (most keys could land on one server)

**When to choose this:** Rarely on its own -- always prefer with virtual nodes.
**Real-world usage:** Theoretical foundation; not used without virtual nodes in practice.

### Consistent Hashing with Virtual Nodes
**How it works:**
1. Create a hash ring as above
2. For each physical server, create multiple virtual nodes (e.g., s0_0, s0_1, ..., s0_k) and hash each onto the ring
3. Map keys onto the ring; walk clockwise to find the first virtual node; map that virtual node back to its physical server
4. On server add/remove, only add/remove that server's virtual nodes

**Parameters:**
| Parameter | Purpose | Typical Value |
|-----------|---------|---------------|
| Virtual nodes per server | Controls distribution evenness | 100-200 for ~5-10% standard deviation |
| Hash function | Maps virtual nodes and keys to ring | SHA-1 |

**Pros:**
- Highly balanced data distribution
- Standard deviation decreases as virtual node count increases
- Handles heterogeneous servers (assign more virtual nodes to stronger servers)
- Minimal key redistribution on server changes

**Cons:**
- More memory to store virtual node mappings
- Slightly more complex implementation

**When to choose this:** Whenever consistent hashing is needed (i.e., always use virtual nodes).
**Real-world usage:** Amazon Dynamo, Apache Cassandra, Discord, Akamai CDN, Google Maglev.

### Summary Comparison Table
| Approach | Best For | Weakness | Real-World Usage |
|----------|----------|----------|-----------------|
| Modular hashing (hash % N) | Static server pools | Nearly all keys remapped on pool change | Simple static deployments |
| Basic consistent hashing | Conceptual understanding | Uneven partitions, non-uniform key distribution | Rarely used alone |
| Consistent hashing + virtual nodes | Dynamic, scalable distributed systems | More memory for virtual node data | Amazon Dynamo, Cassandra, Discord, Akamai, Maglev |

## DESIGN REVIEW CRITERIA
When reviewing a system design, check:

### Completeness
- [ ] Partitioning/sharding strategy is explicitly defined?
- [ ] Hash function is specified (e.g., SHA-1, MD5, xxHash)?
- [ ] Virtual nodes are used (not just basic consistent hashing)?
- [ ] Key redistribution mechanism on server add/remove is described?
- [ ] Affected-key detection logic is defined (anticlockwise walk)?

### Correctness
- [ ] No modular hashing (hash % N) used with a dynamic server pool?
- [ ] Clockwise lookup rule is correctly implemented with wrap-around?
- [ ] Virtual nodes map back to the correct physical server?
- [ ] Redistribution only affects the keys in the arc between the changed node and the next anticlockwise node?

### Scalability
- [ ] Virtual node count is tunable to balance distribution vs. memory?
- [ ] Can handle adding servers without redistributing most keys?
- [ ] Can handle heterogeneous servers via weighted virtual node counts?
- [ ] Ring data structure supports efficient lookup (O(log N) via sorted structure)?

### Reliability
- [ ] Server removal only redistributes that server's keys to the next clockwise server?
- [ ] No single point of failure in the ring metadata management?
- [ ] Handles the case where multiple servers fail simultaneously?

## COMPONENT AUDIT TABLE
| Component | Must Have? | Purpose | Missing = What Breaks |
|-----------|-----------|---------|----------------------|
| Hash ring | Yes | Maps servers and keys to a circular hash space | No consistent hashing -- falls back to modular hashing with its redistribution problems |
| Virtual nodes | Yes | Ensures even data distribution across servers | Uneven partitions; some servers get 2x+ the load of others |
| Clockwise lookup | Yes | Determines which server owns a given key | Cannot route requests/data to correct server |
| Affected-key detection | Yes | Identifies which keys to redistribute on server changes | Either redistribute too many keys or miss keys that need moving |
| Ring metadata store | Yes | Stores the sorted list of (virtual) node positions | Cannot perform lookups; system is non-functional |

## TRADEOFF EVALUATION
| Decision | Option A | Option B | Choose A When | Choose B When |
|----------|----------|----------|---------------|---------------|
| Hashing strategy | Modular (hash % N) | Consistent hashing | Server pool is permanently fixed; simplicity is paramount | Servers are added/removed; cache miss storms are unacceptable |
| Virtual node count | Few (e.g., 10-50) | Many (e.g., 100-200+) | Memory is extremely constrained; rough balance is acceptable | Even distribution is critical; memory is available |
| Hash function | SHA-1 (cryptographic) | xxHash/MurmurHash (non-crypto) | Need cryptographic properties | Need speed; distribution quality is sufficient |
| Virtual node weighting | Uniform count per server | Weighted by server capacity | All servers are identical | Heterogeneous servers with different CPU/memory/disk |

## RED FLAGS
| Flag | Severity | Why It's Wrong | What to Do Instead |
|------|----------|----------------|-------------------|
| Using hash % N with a dynamic server pool | Critical | Nearly all keys remapped on any server change; cache miss storms | Use consistent hashing with virtual nodes |
| Consistent hashing without virtual nodes | High | Uneven partition sizes; non-uniform key distribution; some servers overloaded | Add virtual nodes (100-200 per server) |
| No discussion of what happens when a server is added/removed | High | Ignores the core problem consistent hashing solves | Describe the affected key range and redistribution process |
| Not specifying a hash function | Medium | Different hash functions have different distribution properties | Choose and specify: SHA-1 for proven uniformity, or xxHash/MurmurHash for speed |
| Assuming perfectly even distribution without virtual nodes | High | Basic consistent hashing has partition imbalance by design | Acknowledge the tradeoff; use virtual nodes to mitigate |

## COMMON MISTAKES
| Mistake | Why People Make It | Reality |
|---------|-------------------|---------|
| Using modular hashing for a distributed cache | It's simple and intuitive | Adding/removing one server remaps nearly all keys, causing a cache miss storm |
| Skipping virtual nodes | "Basic consistent hashing is good enough" | Without virtual nodes, partition sizes can vary by 2x or more; load is unbalanced |
| Not explaining the rehashing problem first | Jump straight to the solution | Interviewers want to see you understand *why* consistent hashing exists before *how* it works |
| Forgetting to mention real-world systems | Seems like extra detail | Citing Amazon Dynamo, Cassandra, Discord shows practical knowledge |
| Confusing the hash ring direction | Inconsistent clockwise vs. anticlockwise | Lookup goes clockwise; affected-key detection goes anticlockwise from the changed node |

## SCALING TRIGGERS
| Current State | Bottleneck Signal | Add This | Result |
|---------------|-------------------|----------|--------|
| Modular hashing (hash % N) | Cache miss storms on server pool changes | Consistent hashing with virtual nodes | Only k/n keys redistributed on changes |
| Basic consistent hashing (no virtual nodes) | Uneven load; some servers at capacity while others idle | Virtual nodes (100-200 per server) | Standard deviation of load drops to 5-10% of mean |
| Uniform virtual node count | Some servers have more capacity than others | Weighted virtual nodes | Higher-capacity servers handle proportionally more keys |
| Single ring metadata location | Ring metadata is a bottleneck or SPOF | Replicated/distributed ring metadata | Ring lookups remain available during partial failures |

## FAILURE MODE ANALYSIS
| What Fails | Cascade Effect | Detection | Recovery |
|------------|---------------|-----------|----------|
| A server goes offline | Keys owned by that server become unavailable; clients get cache misses for those keys | Health checks / heartbeat monitoring | Keys in the affected arc (between the failed server and the next anticlockwise server) are redistributed to the next clockwise server |
| Multiple adjacent servers fail | Larger arc of keys becomes unavailable; the surviving adjacent server absorbs a disproportionate load | Monitoring load distribution across servers | Add replacement servers; virtual nodes help spread the extra load |
| Ring metadata becomes stale | Clients route to wrong servers; cache misses increase | Monitor cache hit rate; compare ring versions across clients | Propagate updated ring metadata to all clients |
| Hash function collision | Two servers or virtual nodes map to the same ring position | Rare with good hash functions; detect via collision counting | Use a collision-resistant hash function; handle ties deterministically |

## ESTIMATION TEMPLATE
| Metric | Assumption | Calculation | Result |
|--------|-----------|-------------|--------|
| Keys remapped (modular hashing, remove 1 of N servers) | N servers, K total keys | Nearly all keys rehashed | ~K keys redistributed |
| Keys remapped (consistent hashing, remove 1 of N servers) | N servers, K total keys | Only keys on the removed server's arc | ~K/N keys redistributed |
| Virtual node memory overhead | 200 virtual nodes per server, 100 servers | 200 * 100 entries in sorted structure | 20,000 ring entries (negligible) |
| Standard deviation with 100 virtual nodes | Even key distribution | Research result | ~10% of mean |
| Standard deviation with 200 virtual nodes | Even key distribution | Research result | ~5% of mean |

## TERMINOLOGY
| Term | Definition |
|------|-----------|
| Consistent hashing | "A special kind of hashing such that when a hash table is re-sized and consistent hashing is used, only k/n keys need to be remapped on average, where k is the number of keys, and n is the number of slots. In contrast, in most traditional hash tables, a change in the number of array slots causes nearly all keys to be remapped." |
| Hash space | The full range of output values of a hash function (e.g., 0 to 2^160 - 1 for SHA-1) |
| Hash ring | The hash space connected end-to-end to form a circle, where the maximum value wraps back to 0 |
| Partition | The hash space between adjacent servers on the ring; the segment of the ring a server is responsible for |
| Virtual node (replica) | A representation of a physical server at a specific position on the hash ring; each physical server has multiple virtual nodes to improve distribution |
| Rehashing problem | The problem where changing the number of servers in `hash(key) % N` causes most keys to be remapped to different servers |
| Affected range | The arc of the ring whose keys must be redistributed when a server is added or removed; found by walking anticlockwise from the changed node to the next server |
| Server lookup | The process of finding which server owns a key by walking clockwise from the key's ring position to the first server/virtual node encountered |

## RATIONALIZATION COUNTERS
| Excuse | Reality |
|--------|---------|
| "We don't need consistent hashing -- our server pool is stable" | Server pools change due to failures, scaling events, and maintenance. Even "stable" pools experience occasional changes that cause full redistribution with modular hashing. |
| "Basic consistent hashing without virtual nodes is fine" | Without virtual nodes, partition sizes can vary dramatically (2x or more). Production systems universally use virtual nodes. |
| "Virtual nodes add too much complexity" | The implementation is straightforward (hash server_name + index), and the memory overhead for 100-200 virtual nodes per server is negligible. The distribution benefit is significant. |
| "We can just rehash everything when a server changes" | Rehashing everything causes a thundering herd of cache misses and can bring down backend databases. Consistent hashing avoids this by redistributing only k/n keys. |
| "This is just a caching optimization, not core design" | Consistent hashing is foundational to distributed systems -- used in databases (Dynamo, Cassandra), CDNs (Akamai), and load balancers (Maglev). It's a core architectural component. |

## SKILL CHAIN

### TRIGGERS (When to invoke this chapter's knowledge)
Invoke this when:
- [ ] System design involves distributing data or requests across multiple servers
- [ ] Design uses hash-based partitioning or sharding
- [ ] Candidate mentions adding/removing servers from a pool
- [ ] Design involves distributed caching (e.g., Memcached, Redis cluster)
- [ ] Load balancing with sticky sessions or consistent routing is needed
- [ ] System needs to handle server failures without full data redistribution

### PRODUCES (What state exists after applying)
After applying this:
- State: A hash ring with virtual nodes is defined; servers and keys are mapped onto it; lookup and redistribution rules are specified
- Artifacts: Hash ring design, virtual node configuration, lookup algorithm, affected-key redistribution procedure

### NEXT CAPABILITY NEEDED
| If | Then Need | Because |
|----|-----------|---------|
| Data must be replicated across nodes | Replication strategy (Chapter on replication) | Consistent hashing determines placement, but replication determines durability |
| Need to handle concurrent writes to the same key | Conflict resolution / consistency model | Multiple replicas may receive writes; need to reconcile |
| System requires caching layer | Cache design (eviction policy, TTL, write-through vs. write-back) | Consistent hashing distributes cache entries, but cache behavior must be defined |
| Database sharding is needed | Data model + sharding key selection | Consistent hashing is the mechanism, but choosing what to shard on is a separate decision |
| Need to scale beyond single data center | Multi-datacenter replication | Consistent hashing works within a datacenter; cross-DC requires additional coordination |

## CSO KEYWORDS
consistent hashing, hash ring, virtual nodes, vnodes, data partitioning, sharding, distributed cache, load balancing, key distribution, rehashing problem, server pool, horizontal scaling, cache miss storm, hash space, clockwise lookup, partition, Amazon Dynamo, Apache Cassandra, Discord, Akamai CDN, Google Maglev, SHA-1, modular hashing, key redistribution, affected keys, hash function, distributed systems, elastic scaling
