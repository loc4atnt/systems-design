# Chapter 6: Design a Key-Value Store

## DECISION GATE
**This chapter applies when ANY are true:**
- [ ] System needs to store and retrieve data by unique keys (put/get operations)
- [ ] Need to distribute data across multiple servers for scale
- [ ] System requires high availability and low latency for reads/writes
- [ ] Need a non-relational, schema-free data store
- [ ] Data can be modeled as simple key-value pairs (values < 10 KB)
- [ ] System must support tunable consistency (not strictly one model)
- [ ] Need automatic scaling as data or traffic grows

**This chapter does NOT apply when:**
- [ ] Data requires complex relational queries (joins, multi-table transactions)
- [ ] Single-server deployment with small dataset that fits in memory permanently
- [ ] Strong ACID transactions are a non-negotiable requirement across all operations
- [ ] Data model is inherently relational with complex schema dependencies

## DETECTION CHECKLIST
Signs this chapter's knowledge is needed:
- [ ] Design stores data as key-value pairs but has no partitioning strategy
- [ ] No replication strategy discussed despite requiring high availability
- [ ] Consistency model is not defined or discussed
- [ ] No failure handling strategy (temporary or permanent failures)
- [ ] Single node stores all data with no plan for horizontal scaling
- [ ] No conflict resolution mechanism for concurrent writes across replicas
- [ ] Design mentions "distributed database" but lacks CAP theorem analysis
- [ ] No discussion of how nodes discover each other or detect failures

## PROBLEM -> COMPONENT FIT TABLE
| Problem/Requirement | Component/Technique | Why It Fits | Tradeoff |
|---------------------|---------------------|-------------|----------|
| Store big data across servers | Consistent hashing | Distributes data evenly, minimizes data movement on node add/remove | Added complexity; requires virtual nodes for balance |
| High availability reads | Data replication (N replicas) | Copies data to N servers so reads survive node failures | Storage overhead; potential consistency lag |
| High availability writes | Versioning + vector clocks | Allows concurrent writes on different replicas without blocking | Client must handle conflict resolution; vector clocks grow |
| Tunable consistency | Quorum consensus (W, R, N) | Lets you dial latency vs. consistency per use case | Stronger consistency = higher latency; weaker = stale reads |
| Detect node failures | Gossip protocol | Decentralized, efficient; no single point of failure in detection | Eventual detection (not instant); some network overhead |
| Handle temporary failures | Sloppy quorum + hinted handoff | Maintains availability during transient outages | Temporarily inconsistent; handoff adds recovery complexity |
| Handle permanent failures | Anti-entropy with Merkle trees | Efficiently detects and syncs only divergent data between replicas | Tree construction cost; periodic background process |
| Handle data center outage | Cross-data center replication | Data survives entire DC going offline | Higher write latency for cross-DC replication; network cost |
| Efficient disk reads | Bloom filter + SSTables | Bloom filter avoids unnecessary disk reads; SSTables provide sorted access | Bloom filters have false positives; SSTables require compaction |

## IMPLEMENTATION CHECKLIST

### Before Starting (Scope the Problem)
- [ ] What is the expected data size? (fits on one server or requires distribution?)
- [ ] What is the size of key-value pairs? (< 10 KB typical for this design)
- [ ] What are the read/write ratio and QPS requirements?
- [ ] What consistency level is required? (strong, eventual, tunable?)
- [ ] What are the latency requirements? (low latency prioritized?)
- [ ] Must the system remain available during network partitions? (AP vs CP)
- [ ] Is automatic scaling required? (nodes added/removed based on traffic)
- [ ] What are the durability requirements?

### High-Level Design Steps
- [ ] Step 1: Start with single-server key-value store (in-memory hash table)
  - Verify: Supports put(key, value) and get(key) operations correctly
- [ ] Step 2: Identify capacity limits and decide to go distributed
  - Verify: Single server cannot hold all data even with compression and disk overflow
- [ ] Step 3: Apply CAP theorem analysis -- choose CP or AP based on requirements
  - Verify: Explicitly stated which guarantee is sacrificed and why (e.g., banking = CP, social media = AP)
- [ ] Step 4: Design data partitioning with consistent hashing
  - Verify: Data distributes evenly; virtual nodes handle heterogeneity; minimal data movement on node changes
- [ ] Step 5: Design data replication across N servers on the hash ring
  - Verify: N replicas chosen from unique physical servers; replicas placed in distinct data centers for reliability

### Deep Dive Steps
- [ ] Step 1: Define quorum parameters (N, W, R) for tunable consistency
  - Verify: W + R > N for strong consistency; W=1 or R=1 for low latency; parameters match use case
- [ ] Step 2: Choose consistency model (strong, eventual, weak)
  - Verify: Eventual consistency chosen if high availability needed; reconciliation mechanism defined
- [ ] Step 3: Design conflict resolution with vector clocks
  - Verify: Vector clocks detect ancestor vs. sibling relationships; client-side reconciliation defined; threshold set for clock pruning
- [ ] Step 4: Implement failure detection via gossip protocol
  - Verify: Each node maintains membership list with heartbeat counters; stale heartbeats trigger failure marking after confirmation from multiple nodes
- [ ] Step 5: Design temporary failure handling with sloppy quorum and hinted handoff
  - Verify: Healthy servers temporarily handle requests for downed nodes; data handed back when node recovers
- [ ] Step 6: Design permanent failure handling with Merkle trees
  - Verify: Key space divided into buckets; hash trees built per bucket; only divergent buckets synchronized
- [ ] Step 7: Design write path (commit log -> memory cache -> SSTable flush)
  - Verify: Writes are durable (commit log first); memory cache improves write speed; SSTables flushed when threshold reached
- [ ] Step 8: Design read path (memory cache -> bloom filter -> SSTables)
  - Verify: Memory cache checked first; bloom filter avoids unnecessary SSTable scans; result returned to client

### After Design (Wrap-Up)
- [ ] Addressed single points of failure? (decentralized design, no master node)
- [ ] Discussed data center outage handling? (cross-DC replication)
- [ ] Discussed monitoring? (heartbeat counters, membership list health)
- [ ] Mentioned real-world systems? (Dynamo, Cassandra, BigTable)
- [ ] Summarized goal-to-technique mapping (Table 6-2 from the book)

## KEY CONCEPTS

### CAP Theorem
**Definition:** CAP theorem states it is impossible for a distributed system to simultaneously provide more than two of these three guarantees: Consistency, Availability, and Partition Tolerance.
- **Consistency:** All clients see the same data at the same time no matter which node they connect to.
- **Availability:** Any client which requests data gets a response even if some of the nodes are down.
- **Partition Tolerance:** The system continues to operate despite network partitions (communication breaks between nodes).

**When to use:** Always apply when designing any distributed system. It frames the fundamental tradeoff.
**When NOT to use:** Single-server systems where partitions cannot occur.
**Correct usage:** Since network partitions are unavoidable in real distributed systems, CA systems cannot exist in practice. Choose between CP (sacrifice availability) or AP (sacrifice consistency).
**Misuse indicators:**
- Claiming a system is "CA" in a distributed context
- Not explicitly choosing between CP and AP
- Ignoring partition tolerance as a requirement

**Tradeoffs:**
| Pro | Con |
|-----|-----|
| CP: Strong consistency, correct data always | Writes blocked during partitions; reduced availability |
| AP: High availability, system always responds | May return stale data; requires conflict resolution |

### Consistent Hashing (Data Partition)
**Definition:** A technique where servers are placed on a hash ring. Keys are hashed to the ring and stored on the first server encountered clockwise. Virtual nodes map multiple ring positions to each physical server for even distribution.
**When to use:** When data must be split across multiple servers with minimal redistribution on node changes.
**When NOT to use:** Small datasets that fit on a single server.
**Correct usage:** Use virtual nodes; number of virtual nodes proportional to server capacity (heterogeneity). Walk clockwise to find the responsible server.
**Misuse indicators:**
- No virtual nodes, leading to uneven distribution
- Not accounting for heterogeneous server capacities
- All virtual nodes for one server clustered together on the ring

**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Automatic scaling: servers added/removed with minimal data movement | More complex than simple modular hashing |
| Heterogeneity: higher-capacity servers get more virtual nodes | Virtual node metadata adds memory overhead |
| Even distribution with sufficient virtual nodes | Requires careful tuning of virtual node count |

### Data Replication
**Definition:** Data is replicated asynchronously over N servers. After a key is mapped to a position on the hash ring, walk clockwise and choose the first N unique physical servers to store data copies.
**When to use:** Any system requiring high availability or fault tolerance.
**When NOT to use:** Ephemeral data where loss is acceptable (e.g., short-lived caches).
**Correct usage:** Choose unique physical servers (not virtual nodes of the same server). Place replicas in distinct data centers for reliability against correlated failures (power outage, natural disaster).
**Misuse indicators:**
- All replicas on the same physical server or in the same data center
- N replicas but no mechanism to keep them in sync
- Replication factor not configurable

**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Survives node and data center failures | Storage multiplied by N |
| Enables parallel reads from multiple replicas | Replicas may diverge, requiring reconciliation |

### Quorum Consensus
**Definition:** A coordination mechanism using parameters N (number of replicas), W (write quorum -- number of ACKs needed for a successful write), and R (read quorum -- number of responses needed for a successful read). A coordinator acts as proxy between client and nodes.
**When to use:** When tunable consistency is needed -- different operations may need different consistency levels.
**When NOT to use:** Systems that always need strong consistency (use a consensus protocol like Paxos/Raft instead).
**Correct usage:**
- If R = 1 and W = N: optimized for fast reads
- If W = 1 and R = N: optimized for fast writes
- If W + R > N: strong consistency guaranteed (typically N = 3, W = R = 2)
- If W + R <= N: strong consistency not guaranteed

**Misuse indicators:**
- W + R <= N but claiming strong consistency
- W = 1 and R = 1 with no awareness of staleness risk
- Not tuning W/R based on actual read/write patterns

**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Tunable: adjust W, R for latency vs. consistency | Higher W or R increases latency (wait for slowest replica) |
| W = 1 or R = 1 gives very low latency | Low quorum values risk stale reads or lost writes |

### Consistency Models
**Definition:** A consistency model defines the degree of data consistency across replicas.
- **Strong consistency:** Any read returns the most recently written value. Client never sees stale data. Achieved by forcing replicas to agree before responding.
- **Weak consistency:** Subsequent read operations may not see the most updated value.
- **Eventual consistency:** Given enough time, all updates are propagated and all replicas converge. Recommended model for highly available key-value stores (used by Dynamo and Cassandra).

**When to use:** Choose eventual consistency for high availability systems; strong consistency for systems where correctness trumps availability (e.g., banking).
**When NOT to use:** Do not use strong consistency if the system must remain available during partitions.
**Correct usage:** Eventual consistency with versioning and vector clocks for conflict resolution.
**Misuse indicators:**
- Using eventual consistency but no conflict resolution mechanism
- Using strong consistency but complaining about availability during partitions
- No explicit consistency model chosen

**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Strong: always correct | Blocks operations during failures; higher latency |
| Eventual: always available, low latency | May return stale data; client must reconcile conflicts |

### Vector Clocks (Inconsistency Resolution)
**Definition:** A vector clock is a [server, version] pair associated with a data item. Represented as D([S1, v1], [S2, v2], ..., [Sn, vn]) where D is the data item, Si is a server, and vi is a version counter. When data item D is written to server Si: increment vi if [Si, vi] exists; otherwise create new entry [Si, 1].
**When to use:** When concurrent writes can occur on different replicas and conflicts must be detected and resolved.
**When NOT to use:** Systems with a single writer or systems using strong consistency with leader-based replication.
**Correct usage:**
- Version X is an ancestor of Y (no conflict) if every counter in X is <= the corresponding counter in Y
- Version X is a sibling of Y (conflict exists) if any counter in X is less than its counterpart in Y while another is greater
- Client reads conflicting versions, reconciles, and writes back the merged result

**Misuse indicators:**
- No threshold set for vector clock length (clocks grow unboundedly)
- Server-side automatic resolution without client awareness
- Ignoring sibling detection

**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Accurately detects conflicts and ancestor relationships | Adds complexity to client (must implement resolution logic) |
| No data loss from concurrent writes | [server: version] pairs can grow rapidly; need pruning threshold |
| Pruning threshold keeps size manageable | Pruning oldest pairs may cause inaccurate conflict detection (acceptable per Amazon/Dynamo) |

### Gossip Protocol (Failure Detection)
**Definition:** A decentralized failure detection method where each node maintains a membership list containing member IDs and heartbeat counters. Each node periodically increments its heartbeat counter and sends heartbeats to a random set of nodes, which propagate to others. If a heartbeat counter has not increased for a predefined period, the member is considered offline.
**When to use:** Distributed systems where centralized failure detection is a bottleneck or single point of failure.
**When NOT to use:** Very small clusters (< 3 nodes) where direct health checks suffice.
**Correct usage:**
- Each node maintains membership list with heartbeat counters and timestamps
- Heartbeats propagated randomly; stale counters trigger failure suspicion
- Requires at least two independent sources confirming failure before marking a node down

**Misuse indicators:**
- Trusting a single node's report that another is down
- All-to-all multicasting instead of random gossip (inefficient at scale)
- No timeout threshold defined for heartbeat staleness

**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Decentralized; no single point of failure | Detection is eventual, not instantaneous |
| Scales well to large clusters | Some network overhead from periodic heartbeat propagation |
| Simple to implement | False positives possible during transient network issues |

### Sloppy Quorum and Hinted Handoff (Temporary Failures)
**Definition:** Instead of enforcing strict quorum, the system chooses the first W healthy servers for writes and first R healthy servers for reads on the hash ring, ignoring offline servers. If a server is unavailable, another server temporarily processes its requests. When the down server recovers, changes are pushed back to achieve consistency (hinted handoff).
**When to use:** When availability must be maintained during transient node failures.
**When NOT to use:** When strict consistency is required and stale data is unacceptable.
**Correct usage:** Temporary stand-in server stores a "hint" that the data belongs to the downed server and hands it back upon recovery.
**Misuse indicators:**
- No mechanism to hand data back after recovery
- Stand-in server permanently takes over instead of temporarily assisting

**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Maintains availability during temporary outages | Data temporarily on wrong server; slight inconsistency window |
| Automatic recovery when node returns | Extra storage and bookkeeping on stand-in server |

### Merkle Trees (Permanent Failure Handling / Anti-Entropy)
**Definition:** A hash tree where every non-leaf node is labeled with the hash of its children's labels/values. Used for inconsistency detection and minimizing data transferred during replica synchronization.
**How to build:**
1. Divide key space into buckets (e.g., 4 buckets for keys 1-12)
2. Hash each key in a bucket using a uniform hashing method
3. Create a single hash node per bucket (hash of all key hashes in the bucket)
4. Build tree upward: parent nodes are hashes of their children, up to the root

**When to use:** When replicas may have permanently diverged and need efficient synchronization.
**When NOT to use:** Small datasets where full comparison is cheap.
**Correct usage:** Compare root hashes first. If they match, replicas are in sync. If not, traverse down to find divergent buckets and synchronize only those. In real-world systems, a possible configuration is one million buckets per one billion keys (1000 keys per bucket).
**Misuse indicators:**
- Comparing all data instead of using tree traversal
- No bucket granularity (single giant hash)
- Rebuilding entire tree instead of updating incrementally

**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Data synchronized is proportional to differences, not total size | Tree must be built and maintained for each replica |
| Efficient: only divergent buckets transferred | Bucket size tuning needed for optimal performance |
| Logarithmic traversal to find inconsistencies | Initial tree construction has computational cost |

### Bloom Filter
**Definition:** A probabilistic data structure used to determine whether an element might be in a set. Used in the read path to efficiently identify which SSTable might contain a given key.
**When to use:** When you need to avoid unnecessary disk reads across multiple SSTables.
**When NOT to use:** When false positives are unacceptable.
**Correct usage:** Check bloom filter before scanning SSTables on disk; eliminates most unnecessary I/O.
**Misuse indicators:**
- Reading all SSTables sequentially without bloom filter check
- Relying on bloom filter as definitive (it has false positives, never false negatives)

**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Dramatically reduces unnecessary disk reads | False positives possible (extra reads, no data loss) |
| Very memory efficient | Cannot delete entries from a standard bloom filter |

## ARCHITECTURE WALKTHROUGH

### Component Map
| Component | Role | Technology Options |
|-----------|------|-------------------|
| Coordinator node | Acts as proxy between client and key-value store nodes | Any node on the ring (decentralized) |
| Hash ring | Distributes keys across nodes using consistent hashing | Custom implementation with virtual nodes |
| Storage engine | Persists data on each node (commit log + memory cache + SSTables) | Cassandra-style LSM tree, LevelDB, RocksDB |
| Replication module | Copies data to N nodes on the hash ring | Built into node logic |
| Conflict resolution | Detects and resolves versioning conflicts via vector clocks | Application-level or client-side resolution |
| Failure detection | Gossip protocol for decentralized health monitoring | Custom gossip implementation |
| Failure repair | Hinted handoff (temporary) and Merkle trees (permanent) | Built into node logic |
| Client API | Simple interface: get(key) and put(key, value) | REST, gRPC, native client libraries |

### Data Flow

**Write Path:**
1. Client sends put(key, value) to coordinator node
2. Coordinator identifies N replica nodes on the hash ring (clockwise walk)
3. Coordinator sends write to all N replicas
4. Each replica: persists write to commit log on disk (durability)
5. Each replica: saves data to in-memory cache (memtable)
6. When memory cache is full or reaches threshold, data is flushed to SSTable on disk
7. Coordinator waits for W acknowledgments before returning success to client

**Read Path (data in memory):**
1. Client sends get(key) to coordinator node
2. Coordinator sends read to R replica nodes
3. Each replica checks memory cache first
4. If found in memory, returns data to coordinator
5. Coordinator returns result after R responses received

**Read Path (data not in memory):**
1. Replica checks memory cache -- data not found
2. Replica checks bloom filter to identify which SSTable might contain the key
3. Bloom filter indicates candidate SSTables
4. Replica reads from the identified SSTable(s) on disk
5. Returns result data to coordinator

### API Design
| Endpoint | Method | Parameters | Response |
|----------|--------|------------|----------|
| put(key, value) | PUT | key (string), value (opaque blob) | Success/failure acknowledgment |
| get(key) | GET | key (string) | Value associated with key, or not found |

### Data Model
| Table/Store | Fields | Purpose |
|-------------|--------|---------|
| Commit log | Sequential write entries | Durability -- recovers data after crashes |
| Memory cache (Memtable) | Key-value pairs (sorted) | Fast in-memory writes and reads |
| SSTable | Sorted key-value pairs on disk | Persistent sorted storage; immutable once written |
| Bloom filter | Bit array per SSTable | Quick membership test to avoid unnecessary disk reads |
| Vector clock metadata | [server, version] pairs per data item | Conflict detection and resolution |
| Membership list | Member ID, heartbeat counter, timestamp | Gossip protocol failure detection |

## ALGORITHM/TECHNIQUE COMPARISON

### Consistent Hashing (Data Partitioning)
**How it works:**
1. Place servers on a hash ring using a hash function
2. Hash each key onto the same ring
3. Walk clockwise from the key's position to find the first server -- that server owns the key
4. Use virtual nodes: each physical server maps to multiple positions on the ring

**Parameters:**
| Parameter | Purpose | Typical Value |
|-----------|---------|---------------|
| Number of virtual nodes | Controls distribution evenness | Proportional to server capacity |
| Hash function | Maps keys/servers to ring positions | MD5, SHA-1, or similar |

**Pros:**
- Minimal data movement when nodes are added/removed
- Automatic scaling
- Heterogeneity support via virtual node count

**Cons:**
- More complex than modular hashing
- Virtual node metadata overhead

**When to choose this:** Any distributed key-value store that needs elastic scaling.
**Real-world usage:** Amazon Dynamo, Apache Cassandra

### Quorum Consensus (Consistency Tuning)
**How it works:**
1. Configure N (total replicas), W (write quorum), R (read quorum)
2. On write: coordinator sends to all N replicas, returns success after W ACKs
3. On read: coordinator queries all N replicas, returns after R responses
4. If W + R > N, at least one node has the latest data in every read

**Parameters:**
| Parameter | Purpose | Typical Value |
|-----------|---------|---------------|
| N | Number of replicas | 3 |
| W | Write acknowledgments required | 2 (for strong consistency with R=2) or 1 (for fast writes) |
| R | Read responses required | 2 (for strong consistency with W=2) or 1 (for fast reads) |

**Pros:**
- Tunable consistency per operation
- Simple mathematical guarantee: W + R > N = strong consistency

**Cons:**
- Higher quorum values increase latency
- Must wait for slowest replica in the quorum

**When to choose this:** When different operations need different consistency guarantees.
**Real-world usage:** Amazon Dynamo, Apache Cassandra

### Vector Clocks (Conflict Resolution)
**How it works:**
1. Each data item carries a vector clock: D([S1, v1], [S2, v2], ...)
2. When server Si writes data item D: if [Si, vi] exists, increment vi; otherwise add [Si, 1]
3. To detect conflict: if all counters in version X <= corresponding counters in Y, X is ancestor (no conflict)
4. If any counter in X > its counterpart in Y while another is <, X and Y are siblings (conflict)
5. Client reads both siblings, reconciles, and writes merged result back

**Parameters:**
| Parameter | Purpose | Typical Value |
|-----------|---------|---------------|
| Clock length threshold | Limits vector clock size by removing oldest pairs | Application-dependent |

**Pros:**
- Precise conflict detection (ancestor vs. sibling)
- No data loss from concurrent writes

**Cons:**
- Client complexity for conflict resolution
- Vector clock size grows with number of servers that write the data
- Pruning oldest entries may reduce reconciliation accuracy

**When to choose this:** Eventual consistency systems with concurrent writes.
**Real-world usage:** Amazon Dynamo

**Example:**
1. Client writes D1 to Sx -> D1([Sx, 1])
2. Client reads D1, updates to D2, writes to Sx -> D2([Sx, 2])
3. Client reads D2, updates to D3, writes to Sy -> D3([Sx, 2], [Sy, 1])
4. Another client reads D2, updates to D4, writes to Sz -> D4([Sx, 2], [Sz, 1])
5. D3 and D4 are siblings (conflict). Client reconciles and writes D5 to Sx -> D5([Sx, 3], [Sy, 1], [Sz, 1])

### Gossip Protocol (Failure Detection)
**How it works:**
1. Each node maintains a membership list (member ID, heartbeat counter, timestamp)
2. Each node periodically increments its own heartbeat counter
3. Each node sends heartbeats to a random subset of other nodes
4. Receiving nodes update their membership lists with latest info
5. If a heartbeat has not increased beyond a threshold period, the member is marked offline
6. Failure info is propagated to other nodes via subsequent heartbeat messages

**Pros:**
- Decentralized -- no single point of failure
- Scales efficiently (each node talks to a few, not all)
- Eventually consistent view of cluster membership

**Cons:**
- Not instant detection (propagation delay)
- Potential false positives during transient network issues

**When to choose this:** Large distributed systems needing decentralized failure detection.
**Real-world usage:** Amazon Dynamo, Apache Cassandra

### Merkle Tree (Anti-Entropy / Replica Sync)
**How it works:**
1. Divide key space into buckets (e.g., 1M buckets for 1B keys)
2. Hash each key in each bucket
3. Create one hash per bucket (hash of all key-hashes)
4. Build binary tree upward: each parent = hash of children
5. Compare root hashes of two replicas; if equal, they are in sync
6. If root hashes differ, traverse left then right children to find divergent buckets
7. Synchronize only the divergent buckets

**Pros:**
- Synchronization proportional to differences, not total data size
- Logarithmic traversal depth
- Efficient verification of large datasets

**Cons:**
- Tree construction and maintenance overhead
- Must be rebuilt or updated when data changes

**When to choose this:** Detecting and repairing divergence between replicas after permanent failures.
**Real-world usage:** Amazon Dynamo, Apache Cassandra, BitTorrent

### Summary Comparison Table
| Approach | Best For | Weakness | Real-World Usage |
|----------|----------|----------|-----------------|
| Consistent hashing | Data partitioning with elastic scaling | Virtual node overhead; tuning required | Dynamo, Cassandra |
| Quorum consensus (N/W/R) | Tunable consistency | Higher quorums = higher latency | Dynamo, Cassandra |
| Vector clocks | Conflict detection in eventual consistency | Client complexity; clock growth | Dynamo |
| Gossip protocol | Decentralized failure detection | Eventual (not instant) detection | Dynamo, Cassandra |
| Sloppy quorum + hinted handoff | Availability during temporary failures | Temporary inconsistency | Dynamo |
| Merkle trees | Efficient replica synchronization | Tree build/maintenance cost | Dynamo, Cassandra |
| Bloom filter | Avoiding unnecessary disk reads | False positives | Cassandra, BigTable, LevelDB |

## DESIGN REVIEW CRITERIA

### Completeness
- [ ] Data partitioning strategy defined? (consistent hashing with virtual nodes)
- [ ] Replication strategy defined? (N replicas, cross-data center placement)
- [ ] Consistency model explicitly chosen? (strong, eventual, weak)
- [ ] Quorum parameters (N, W, R) specified?
- [ ] Conflict resolution mechanism defined? (vector clocks or equivalent)
- [ ] Failure detection mechanism defined? (gossip protocol)
- [ ] Temporary failure handling defined? (sloppy quorum + hinted handoff)
- [ ] Permanent failure handling defined? (anti-entropy with Merkle trees)
- [ ] Write path described? (commit log -> memtable -> SSTable)
- [ ] Read path described? (memtable -> bloom filter -> SSTable)
- [ ] Data center outage handling addressed? (cross-DC replication)

### Correctness
- [ ] W + R > N if strong consistency is claimed?
- [ ] Replicas placed on unique physical servers (not just virtual nodes)?
- [ ] Replicas distributed across data centers?
- [ ] Vector clock pruning threshold set to prevent unbounded growth?
- [ ] Gossip protocol requires multiple independent confirmations before marking node down?
- [ ] Hinted handoff includes mechanism to push data back to recovered node?
- [ ] Coordinator node is not a single point of failure? (any node can be coordinator)

### Scalability
- [ ] Can handle 10x data growth? (add nodes to hash ring, data redistributes automatically)
- [ ] Horizontal scaling path exists? (consistent hashing enables adding nodes)
- [ ] Virtual nodes allow heterogeneous server capacities?
- [ ] No single bottleneck node? (fully decentralized design)

### Reliability
- [ ] No single point of failure? (every node has same responsibilities)
- [ ] Survives node failure? (sloppy quorum + hinted handoff)
- [ ] Survives permanent node loss? (Merkle tree anti-entropy + re-replication)
- [ ] Survives data center outage? (cross-DC replication)
- [ ] Data durability ensured? (commit log written before ACK)

## COMPONENT AUDIT TABLE
| Component | Must Have? | Purpose | Missing = What Breaks |
|-----------|-----------|---------|----------------------|
| Consistent hashing (with virtual nodes) | Yes | Data partitioning and distribution | Uneven data distribution; massive data movement on node changes |
| Data replication (N replicas) | Yes | High availability and fault tolerance | Single node failure causes data loss |
| Quorum consensus (N, W, R) | Yes | Tunable consistency for reads/writes | No control over consistency vs. latency tradeoff |
| Vector clocks | Yes (for AP systems) | Conflict detection for concurrent writes | Silent data loss or last-write-wins inaccuracies |
| Gossip protocol | Yes | Decentralized failure detection | No awareness of node failures; requests sent to dead nodes |
| Sloppy quorum + hinted handoff | Yes | Availability during temporary failures | System blocks during transient outages |
| Merkle trees (anti-entropy) | Yes | Replica synchronization after permanent failures | Replicas permanently diverge; data inconsistency grows |
| Commit log | Yes | Write durability | Data loss on node crash before memtable flush |
| Memory cache (memtable) | Yes | Fast writes and reads | All I/O hits disk; unacceptable latency |
| SSTables | Yes | Persistent sorted storage | No durable on-disk storage |
| Bloom filter | Recommended | Efficient SSTable lookup | Unnecessary disk reads; slow read path |
| Cross-DC replication | Depends | Survive data center outages | Entire DC outage causes data unavailability |

## TRADEOFF EVALUATION
| Decision | Option A | Option B | Choose A When | Choose B When |
|----------|----------|----------|---------------|---------------|
| CP vs AP | CP (consistency + partition tolerance) | AP (availability + partition tolerance) | Data correctness is critical (banking, financial) | Availability is critical; stale reads acceptable (social media, caching) |
| Strong vs eventual consistency | Strong consistency | Eventual consistency | Cannot tolerate stale reads; W + R > N | High availability needed; can handle conflict resolution |
| Fast reads vs fast writes | R=1, W=N | W=1, R=N | Read-heavy workload | Write-heavy workload |
| Balanced consistency | W=2, R=2, N=3 | W=1, R=1, N=3 | Need strong consistency guarantee | Need lowest possible latency, accept staleness |
| Conflict resolution | Vector clocks (client-side) | Last-write-wins (timestamp) | Concurrent writes common; data loss unacceptable | Simplicity preferred; some data loss acceptable |
| Failure detection | All-to-all multicasting | Gossip protocol | Very small cluster (< 5 nodes) | Large cluster; decentralized operation needed |
| Replica sync | Full data comparison | Merkle tree-based sync | Tiny datasets | Large datasets; minimize data transfer |

## RED FLAGS
| Flag | Severity | Why It's Wrong | What to Do Instead |
|------|----------|----------------|-------------------|
| No CAP analysis for distributed KV store | High | Cannot make informed consistency/availability decisions | Explicitly choose CP or AP and justify |
| Claiming CA system in distributed context | High | CA is impossible when network partitions can occur (and they always can) | Choose CP or AP |
| W + R <= N but claiming strong consistency | High | Mathematically, reads may not overlap with writes | Set W + R > N or acknowledge eventual consistency |
| All replicas in same data center | High | Correlated failure (power, network, disaster) loses all copies | Place replicas across distinct data centers |
| No conflict resolution with eventual consistency | High | Concurrent writes silently overwrite each other | Implement vector clocks or equivalent |
| Single coordinator node | Medium | Single point of failure | Any node can act as coordinator (decentralized) |
| No commit log in write path | High | Node crash before memtable flush = permanent data loss | Always write to commit log first |
| No bloom filter in read path | Medium | Unnecessary SSTable disk scans degrade read performance | Add bloom filter to each SSTable |
| Trusting single node's failure report | Medium | False positives cause unnecessary failovers | Require multiple independent confirmations (gossip protocol) |

## COMMON MISTAKES
| Mistake | Why People Make It | Reality |
|---------|-------------------|---------|
| Jumping straight to distributed design without single-server baseline | Want to show distributed systems knowledge | Start simple, then explain why distribution is needed |
| Not choosing a consistency model explicitly | Assume it's obvious or can be decided later | Consistency model drives the entire design (replication, conflict resolution, quorum) |
| Ignoring the write path internals | Focus only on high-level architecture | Write path (commit log -> memtable -> SSTable) is critical for durability and performance |
| Forgetting cross-data center replication | Focus on node-level failures only | Data center outages are real; replicas must span DCs |
| Using all-to-all multicasting for failure detection | Seems simple and reliable | O(N^2) messages; does not scale. Use gossip protocol instead |
| Not setting vector clock pruning threshold | Assume clocks stay small | Clocks grow with number of writing servers; must prune oldest pairs |
| Confusing replication count (N) with quorum (W, R) | Parameters seem similar | N is total copies; W and R are acknowledgment thresholds. They serve different purposes |

## SCALING TRIGGERS
| Current State | Bottleneck Signal | Add This | Result |
|---------------|-------------------|----------|--------|
| Single server KV store | Data exceeds memory/disk capacity | Consistent hashing (distribute across multiple servers) | Data partitioned; each server holds a subset |
| Distributed but single replica | Node failure = data unavailability | Data replication (N=3) | Reads/writes survive node failures |
| Replicated but single data center | DC-level failures cause full outage | Cross-data center replication | Survives entire DC going offline |
| Strong consistency causing timeouts | Write latency too high during partitions | Switch to eventual consistency + vector clocks | Writes always accepted; conflicts resolved later |
| Read latency high on disk | SSTables scanned sequentially | Bloom filter | Eliminates unnecessary SSTable scans |
| Replicas diverging after node replacement | New node has no data | Merkle tree anti-entropy | Efficient sync of only divergent data |

## FAILURE MODE ANALYSIS
| What Fails | Cascade Effect | Detection | Recovery |
|------------|---------------|-----------|----------|
| Single node goes down temporarily | Reads/writes to that node's keys affected | Gossip protocol detects stale heartbeat | Sloppy quorum routes to healthy node; hinted handoff syncs on recovery |
| Single node permanently lost | Data on that node at risk if replicas insufficient | Gossip protocol + prolonged absence | Anti-entropy via Merkle trees; re-replicate to new node |
| Network partition between nodes | Replicas cannot sync; stale data possible | Gossip protocol detects communication break | CP: block writes to maintain consistency. AP: accept writes, reconcile later with vector clocks |
| Entire data center outage | All nodes in DC unavailable | Cross-DC health monitoring | Route traffic to other DCs; data available from cross-DC replicas |
| Memory cache (memtable) lost on crash | Recent writes not yet flushed to SSTable | Node restart detects incomplete state | Replay commit log to restore memtable state |
| Coordinator node fails | Client request unserviced | Client-side detection (timeout) | Client connects to any other node (any node can be coordinator) |

## TERMINOLOGY
| Term | Definition |
|------|-----------|
| Key-value store | A non-relational database where each unique identifier (key) is stored with its associated value |
| CAP theorem | States it is impossible for a distributed system to simultaneously provide more than two of: Consistency, Availability, Partition Tolerance |
| Consistency (CAP) | All clients see the same data at the same time no matter which node they connect to |
| Availability (CAP) | Any client which requests data gets a response even if some nodes are down |
| Partition Tolerance (CAP) | The system continues to operate despite network partitions |
| CP system | Key-value store supporting consistency and partition tolerance while sacrificing availability |
| AP system | Key-value store supporting availability and partition tolerance while sacrificing consistency |
| Consistent hashing | Technique where servers and keys are placed on a hash ring; keys stored on first server encountered clockwise |
| Virtual node | Multiple hash ring positions mapped to a single physical server for even distribution |
| Quorum | Minimum number of nodes that must agree for an operation to be considered successful |
| N, W, R | N = number of replicas; W = write quorum size; R = read quorum size |
| Vector clock | A [server, version] pair list associated with a data item used to detect conflicts between concurrent writes |
| Gossip protocol | Decentralized failure detection where nodes share heartbeat counters with random peers |
| Heartbeat counter | A monotonically increasing counter each node maintains to signal liveness |
| Sloppy quorum | Relaxed quorum that uses the first W/R healthy servers instead of the designated ones |
| Hinted handoff | Temporary server stores data for a downed server and hands it back upon recovery |
| Anti-entropy | Protocol for comparing and synchronizing replicas to repair divergence |
| Merkle tree | Hash tree where non-leaf nodes are hashes of their children; used for efficient inconsistency detection |
| SSTable | Sorted-String Table -- a sorted, immutable list of key-value pairs stored on disk |
| Memtable | In-memory data structure (sorted) for fast writes; flushed to SSTable when full |
| Commit log | Append-only file on disk where writes are persisted first for durability |
| Bloom filter | Probabilistic data structure that efficiently tests whether a key might exist in an SSTable |
| Coordinator | A node that acts as proxy between the client and the key-value store |

## RATIONALIZATION COUNTERS
| Excuse | Reality |
|--------|---------|
| "We don't need to discuss CAP theorem" | CAP analysis is the foundation of every distributed KV store design; interviewers expect it |
| "Eventual consistency is too complicated" | It is the recommended model for highly available systems; Dynamo and Cassandra use it |
| "We can just use last-write-wins instead of vector clocks" | Last-write-wins silently drops data; vector clocks preserve all concurrent writes for proper resolution |
| "Failure handling is an ops concern, not a design concern" | Failure handling (gossip, hinted handoff, Merkle trees) is core to the system architecture |
| "Replicating to other data centers is overkill" | Data center outages happen; cross-DC replication is expected in production distributed systems |
| "A single coordinator node is fine" | Any single point of failure is a design flaw; any node should be able to serve as coordinator |
| "We don't need to discuss the write/read path internals" | The commit log -> memtable -> SSTable pipeline demonstrates understanding of durability and performance |

## SKILL CHAIN

### TRIGGERS (When to invoke this chapter's knowledge)
Invoke this when:
- [ ] User asks about designing a key-value store or distributed hash table
- [ ] System needs simple put/get operations at scale
- [ ] Design requires distributing data across multiple servers with replication
- [ ] Discussion involves CAP theorem tradeoffs
- [ ] System needs tunable consistency or eventual consistency
- [ ] Design involves conflict resolution for concurrent writes
- [ ] Need to handle node failures in a distributed storage system

### PRODUCES (What state exists after applying)
After applying this:
- State: A fully designed distributed key-value store with partitioning, replication, consistency, conflict resolution, failure handling, and read/write paths
- Artifacts: Architecture diagram (hash ring with nodes), component map, quorum parameter selection, write/read path diagrams, goal-to-technique summary table

### NEXT CAPABILITY NEEDED
| If | Then Need | Because |
|----|-----------|---------|
| System needs complex queries beyond get/put | Relational database or document store design | Key-value stores only support simple operations |
| Need to design the consistent hashing in detail | Chapter 5: Design Consistent Hashing | This chapter assumes consistent hashing knowledge |
| System requires rate limiting on the KV store API | Chapter on Rate Limiter design | Protect the store from abuse |
| Need to scale the system globally | Multi-region architecture patterns | Cross-DC replication needs careful latency management |
| Need to add a caching layer in front of the KV store | Caching design patterns (Redis, Memcached) | Reduce read load on the distributed store |

## CSO KEYWORDS
key-value store, distributed hash table, CAP theorem, consistency, availability, partition tolerance, CP system, AP system, consistent hashing, virtual nodes, data partitioning, data replication, quorum consensus, N W R parameters, write quorum, read quorum, strong consistency, weak consistency, eventual consistency, vector clock, versioning, conflict resolution, gossip protocol, heartbeat, failure detection, sloppy quorum, hinted handoff, anti-entropy, Merkle tree, hash tree, SSTable, memtable, commit log, bloom filter, write path, read path, LSM tree, Amazon Dynamo, Cassandra, BigTable, distributed database, decentralized architecture, replica synchronization, cross-data center replication, coordinator node
