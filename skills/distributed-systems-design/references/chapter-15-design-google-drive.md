# Chapter 15: Design Google Drive

## DECISION GATE
**This chapter applies when ANY are true:**
- [ ] System must store and sync files across multiple devices
- [ ] Need to design a cloud file storage/sharing service (Google Drive, Dropbox, OneDrive, iCloud)
- [ ] System requires file upload, download, and synchronization at scale
- [ ] Need to handle large file transfers with bandwidth optimization
- [ ] System must notify clients of file changes in near real-time
- [ ] Need to support file versioning and revision history

**This chapter does NOT apply when:**
- [ ] System only needs a simple key-value store without file semantics
- [ ] No requirement for multi-device file synchronization
- [ ] Real-time collaborative editing is the primary concern (e.g., Google Docs OT/CRDT)
- [ ] Files are write-once and never updated (pure append-only storage)

## DETECTION CHECKLIST
Signs this chapter's knowledge is needed:
- [ ] Design mentions "file storage" or "cloud drive" without block-level splitting
- [ ] No delta sync strategy for large file updates (re-uploading entire files)
- [ ] Missing deduplication strategy leading to wasted storage
- [ ] No notification mechanism for cross-device file sync
- [ ] No conflict resolution strategy when multiple users edit the same file
- [ ] Files stored as monolithic objects instead of blocks
- [ ] No distinction between metadata flow and file upload flow
- [ ] Missing offline support or offline backup queue
- [ ] No compression or encryption at the block level
- [ ] Storage cost not addressed despite large file volumes

## PROBLEM -> COMPONENT FIT TABLE
| Problem/Requirement | Component/Technique | Why It Fits | Tradeoff |
|---------------------|---------------------|-------------|----------|
| Large file uploads consume bandwidth | Block servers with delta sync | Only modified blocks are transferred, not the whole file | Added complexity of block splitting, ordering, and reassembly |
| File data durability and availability | Amazon S3 with cross-region replication | Industry-leading durability, scalability, and availability | Vendor lock-in; cost at scale |
| Fast metadata lookups | Metadata cache (e.g., Redis/Memcached) | Reduces DB load for frequent metadata reads | Cache invalidation complexity for strong consistency |
| Strong consistency for file metadata | Relational database (MySQL) | ACID properties natively supported | Harder to scale horizontally than NoSQL |
| Notify clients of file changes | Notification service (long polling) | Server pushes changes to connected clients efficiently | Each client holds an open connection; server must manage many connections |
| Offline client support | Offline backup queue | Queues changes so offline clients sync when back online | Additional infrastructure; queue must be replicated |
| Storage cost optimization | Deduplication, compression, cold storage | Eliminates redundant blocks, reduces size, archives inactive data | Dedup requires hash computation; cold storage has retrieval latency |
| Sync conflicts between users | First-write-wins + conflicted copy | Simple conflict resolution; user can merge manually | User must resolve conflicts; not fully automatic |
| Bandwidth optimization | Compression (gzip, bzip2) per block | Significantly reduces data transferred over network | CPU cost for compression/decompression |
| Security for stored files | Block-level encryption before cloud upload | Data encrypted at rest in cloud storage | Key management overhead; encryption/decryption CPU cost |

## IMPLEMENTATION CHECKLIST

### Before Starting (Scope the Problem)
- [ ] Clarify core features: upload, download, file sync, notifications, sharing, revisions?
- [ ] Mobile app, web app, or both?
- [ ] Supported file formats? (Any type vs. specific types)
- [ ] Do files need to be encrypted at rest?
- [ ] What is the file size limit? (e.g., 10 GB)
- [ ] How many users? (e.g., 10M DAU, 50M signed up)
- [ ] What is the free storage quota per user? (e.g., 10 GB)
- [ ] Non-functional requirements: reliability (no data loss), fast sync, low bandwidth, scalability, high availability
- [ ] Is real-time collaborative editing in scope? (Typically out of scope)

### High-Level Design Steps
- [ ] Step 1: Start with a single-server mental model (web server + DB + file storage)
  - Verify: Understand the baseline before scaling
- [ ] Step 2: Identify the 3 core APIs (upload, download, get file revisions)
  - Verify: Simple upload and resumable upload both addressed; all APIs use HTTPS with auth
- [ ] Step 3: Move away from single server -- separate web servers, metadata DB, and file storage
  - Verify: Each component can scale independently
- [ ] Step 4: Replace local file storage with Amazon S3 (cloud storage with cross-region replication)
  - Verify: Files replicated in at least 2 geographic regions for durability
- [ ] Step 5: Add load balancer in front of API servers
  - Verify: Traffic evenly distributed; failover works when a server goes down
- [ ] Step 6: Define sync conflict resolution strategy
  - Verify: First-write-wins; conflicted copy created for the losing write; user can merge or override
- [ ] Step 7: Draw complete high-level architecture with all components (block servers, cloud storage, cold storage, load balancer, API servers, metadata DB, metadata cache, notification service, offline backup queue)
  - Verify: All components from Figure 15-10 present

### Deep Dive Steps
- [ ] Step 1: Design block servers -- file splitting, compression, encryption, delta sync
  - Verify: Max block size defined (e.g., 4MB per Dropbox reference); only modified blocks transferred on update
- [ ] Step 2: Define strong consistency model for metadata
  - Verify: Relational DB chosen for ACID; cache invalidation on DB write to keep cache consistent with master
- [ ] Step 3: Design metadata database schema (user, device, workspace, file, file_version, block tables)
  - Verify: File_version rows are read-only for integrity; blocks can reconstruct any version in correct order
- [ ] Step 4: Design upload flow (parallel metadata update + block upload)
  - Verify: File status transitions from "pending" to "uploaded"; notification service informed at both stages
- [ ] Step 5: Design download flow (notification-driven pull)
  - Verify: Client fetches metadata first, then downloads only needed blocks from block servers
- [ ] Step 6: Choose notification mechanism (long polling vs. WebSocket)
  - Verify: Long polling chosen because communication is unidirectional (server to client) and notifications are infrequent
- [ ] Step 7: Design storage optimization (deduplication, intelligent versioning, cold storage)
  - Verify: Dedup by block hash; version limit with preference for recent versions; cold storage for inactive data
- [ ] Step 8: Address failure handling for every component
  - Verify: Every component has a recovery strategy (see Failure Mode Analysis)

### After Design (Wrap-Up)
- [ ] Discussed alternative: direct client-to-cloud upload bypassing block servers (faster but loses centralized chunking/encryption)
- [ ] Mentioned extracting online/offline logic into a separate presence service
- [ ] Addressed all single points of failure
- [ ] Discussed tradeoffs of design choices (long polling vs. WebSocket, relational vs. NoSQL, server-side vs. client-side chunking)

## KEY CONCEPTS

### Block-Level Storage (Block Servers)
**Definition:** A technology to store data files on cloud-based environments. A file can be split into several blocks, each with a unique hash value, stored in the metadata database. Each block is treated as an independent object and stored in cloud storage (S3). To reconstruct a file, blocks are joined in a particular order.
**When to use:** Large files that are updated frequently; need to minimize bandwidth on sync
**When NOT to use:** Very small files where block overhead exceeds benefit; write-once archival data
**Correct usage:** Split files into blocks (e.g., max 4MB each); compress each block; encrypt each block; upload to cloud storage; on update, use delta sync to transfer only modified blocks
**Misuse indicators:** Re-uploading entire files on every edit; no compression or encryption at block level; blocks too large (no bandwidth savings) or too small (too much metadata overhead)
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Delta sync saves enormous bandwidth | Complexity of splitting, ordering, reassembly |
| Enables deduplication across files/users | Metadata overhead for tracking all blocks |
| Enables per-block compression and encryption | Block servers become a critical processing component |

### Delta Sync
**Definition:** When a file is modified, only modified blocks are synced instead of the whole file using a sync algorithm.
**When to use:** Files that are edited frequently; large files where re-uploading is expensive
**When NOT to use:** Small files where the overhead of diffing exceeds the savings
**Correct usage:** Compare block hashes to identify changed blocks; transfer only those blocks
**Misuse indicators:** Transferring all blocks on every update; no hash-based change detection
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Dramatically reduces bandwidth usage | Requires maintaining block-level hashes and ordering |
| Faster sync for large file edits | Sync algorithm adds complexity |

### Deduplication
**Definition:** Eliminating redundant blocks at the account level to save space. Two blocks are identical if they have the same hash value.
**When to use:** Many users storing similar or identical files; shared documents
**When NOT to use:** All files are unique with no overlapping content
**Correct usage:** Hash each block; before storing, check if hash already exists in storage; if so, reference existing block
**Misuse indicators:** Storing duplicate blocks without hash comparison; dedup scope too narrow (per-file instead of per-account or global)
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Significant storage savings | Hash computation overhead |
| Reduces cloud storage costs | Small risk of hash collision (mitigated with strong hash) |

### Notification Service (Long Polling)
**Definition:** A publisher/subscriber system that allows data to be transferred from the notification service to clients as certain events happen. Notifies relevant clients when a file is added/edited/removed elsewhere so they can pull the latest changes.
**When to use:** Clients need to be informed of file changes for sync; notifications are infrequent with no burst of data
**When NOT to use:** Real-time bi-directional communication needed (use WebSocket instead); high-frequency updates like a chat application
**Correct usage:** Each client establishes a long poll connection; on detecting file changes, close connection so client connects to metadata server for latest changes; client immediately re-establishes long poll
**Misuse indicators:** Using WebSocket when communication is unidirectional; polling at fixed intervals instead of long polling (wastes resources)
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Simple server-to-client push | Each client holds an open connection (resource cost) |
| Well-suited for infrequent notifications | Reconnection storm if notification server fails (1M+ connections per machine) |
| Dropbox uses this approach in production | Not suitable for high-frequency bi-directional communication |

### Sync Conflict Resolution
**Definition:** When two users modify the same file or folder at the same time, the first version that gets processed wins, and the version that gets processed later receives a conflict. The system presents both copies to the losing user, who can merge or override.
**When to use:** Multiple users can edit the same file; concurrent modifications are possible
**When NOT to use:** Single-user system; files are never shared
**Correct usage:** First-write-wins; create a conflicted copy for the second write (e.g., "filename_user2_conflicted_copy_2019-05-01"); let user resolve
**Misuse indicators:** Silently overwriting one user's changes; no conflict detection at all
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Simple to implement | User must manually resolve conflicts |
| No data loss -- both versions preserved | Can lead to many conflicted copies if edits are frequent |

### Resumable Upload
**Definition:** Upload mechanism for large files where the upload can be resumed if interrupted by network issues, achieved by: (1) sending an initial request to retrieve a resumable URL, (2) uploading data and monitoring upload state, (3) resuming if upload is disturbed.
**When to use:** Large file uploads; unreliable network conditions; mobile clients
**When NOT to use:** Small files where simple upload suffices
**Correct usage:** Use resumable upload API; track upload progress; resume from last successful byte on interruption
**Misuse indicators:** Using simple upload for large files; no resume capability on network failure
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Handles network interruptions gracefully | More complex API than simple upload |
| Essential for large files on mobile | Requires server-side state to track partial uploads |

## ARCHITECTURE WALKTHROUGH

### Component Map
| Component | Role | Technology Options |
|-----------|------|-------------------|
| User (Client) | Browser or mobile app that interacts with the system | Web browser, iOS app, Android app |
| Block servers | Split files into blocks, compress, encrypt, and upload to cloud storage; handle delta sync | Custom service (Dropbox uses 4MB max block size) |
| Cloud storage | Stores file blocks as objects | Amazon S3 (with same-region and cross-region replication) |
| Cold storage | Archives inactive data not accessed for long periods | Amazon S3 Glacier |
| Load balancer | Distributes requests evenly among API servers | Nginx, AWS ELB |
| API servers | Handle all requests except uploading: auth, user profiles, file metadata updates | Stateless web servers behind load balancer |
| Metadata database | Stores metadata for users, files, blocks, versions, workspaces, devices | MySQL (relational DB for ACID/strong consistency) |
| Metadata cache | Caches frequently accessed metadata for fast retrieval | Redis, Memcached |
| Notification service | Informs clients of file changes via long polling | Custom pub/sub service; long polling connections |
| Offline backup queue | Stores file change info for clients that are offline, synced when client comes back online | Message queue (replicated) |

### Data Flow

**Upload Flow (two parallel paths):**
1. Client 1 sends a request to API servers to add file metadata
2. API servers store new file metadata in Metadata DB with upload status "pending"
3. API servers notify the notification service that a new file is being added
4. Notification service notifies relevant clients (e.g., Client 2) that a file is being uploaded
5. (In parallel) Client 1 uploads file content to block servers
6. Block servers split file into blocks, compress each block, encrypt each block
7. Block servers upload encrypted blocks to cloud storage (S3)
8. Cloud storage triggers upload completion callback to API servers
9. API servers change file status to "uploaded" in Metadata DB
10. API servers notify the notification service that file status is "uploaded"
11. Notification service notifies relevant clients that the file is fully uploaded

**Download Flow:**
1. Notification service informs Client 2 that a file is changed somewhere else
2. Client 2 sends a request to API servers to fetch metadata
3. API servers query Metadata DB for change metadata
4. Metadata returned to API servers, then to Client 2
5. Client 2 sends requests to block servers to download needed blocks
6. Block servers download blocks from cloud storage
7. Cloud storage returns blocks to block servers
8. Block servers return blocks to Client 2
9. Client 2 reconstructs the file from downloaded blocks

**Offline Flow:**
1. If Client A is offline, changes are saved to the offline backup queue
2. When Client A comes back online, it pulls the latest changes from the queue

### API Design
| Endpoint | Method | Parameters | Response |
|----------|--------|------------|----------|
| `/api/v1/files/upload?uploadType=simple` | POST | data: file content | Upload confirmation |
| `/api/v1/files/upload?uploadType=resumable` | POST | data: file content (resumable) | Resumable URL, then upload in chunks |
| `/api/v1/files/download` | GET | path: download file path (e.g., "/recipes/soup/best_soup.txt") | File content (blocks) |
| `/api/v1/files/list_revisions` | GET | path: file path, limit: max revisions to return | List of file versions |

All APIs require user authentication and use HTTPS. SSL protects data transfer between client and backend servers.

### Data Model
| Table/Store | Fields | Purpose |
|-------------|--------|---------|
| user | user_id (bigint), user_name (varchar), created_at (timestamp) | Basic user information (username, email, profile photo) |
| device | device_id (uuid), user_id (bigint), last_logged_in_at (timestamp) | Device info; push_id for mobile push notifications; user can have multiple devices |
| workspace | id (bigint), owner_id (bigint), is_shared (boolean), created_at (timestamp) | User's root namespace/directory |
| file | id (bigint), file_name (varchar), relative_path (varchar), is_directory (boolean), latest_version (bigint), checksum (bigint), workspace_id (bigint), created_at (timestamp), last_modified (timestamp) | Everything related to the latest file state |
| file_version | id (bigint), file_id (bigint), device_id (uuid), version_number (bigint), last_modified (timestamp) | Version history of a file; rows are read-only to preserve revision integrity |
| block | block_id (bigint), file_version_id (bigint), block_order (int) | Tracks blocks belonging to a file version; correct order enables file reconstruction |

## ALGORITHM/TECHNIQUE COMPARISON

### Long Polling (Chosen)
**How it works:**
1. Client establishes a long poll connection to the notification service
2. Connection stays open until server has new data or timeout is reached
3. When file changes are detected, server closes the connection with change info
4. Client processes changes, then immediately re-establishes long poll connection

**Pros:**
- Simple unidirectional server-to-client communication
- Well-suited for infrequent notifications (file sync events)
- Proven at scale (Dropbox uses long polling)

**Cons:**
- Each online client holds an open connection (1M+ connections per notification server)
- If server goes down, all connections lost; reconnection storm is slow
- Not ideal for high-frequency bi-directional data

**When to choose this:** Notification is server-to-client only; events are infrequent with no burst of data

### WebSocket (Alternative)
**How it works:**
1. Client and server establish a persistent bi-directional connection
2. Either side can send messages at any time
3. Connection stays open for continuous communication

**Pros:**
- True bi-directional real-time communication
- Lower latency for frequent messages

**Cons:**
- Overkill for unidirectional, infrequent notifications
- More resource-intensive server-side

**When to choose this:** Real-time bi-directional communication (e.g., chat applications)

### Summary Comparison Table
| Approach | Best For | Weakness | Real-World Usage |
|----------|----------|----------|-----------------|
| Long polling | Infrequent, unidirectional notifications (file sync) | Reconnection storm on server failure; open connection per client | Dropbox |
| WebSocket | Real-time bi-directional communication (chat) | Overkill for file sync notifications | Chat apps, gaming |

### Storage Optimization Techniques

### De-duplicate Data Blocks
**How it works:**
1. Compute hash of each block
2. Check if hash already exists in storage
3. If yes, reference existing block instead of storing duplicate
**When to choose this:** Multiple users store similar files; shared documents

### Intelligent Version Backup
**How it works:**
1. Set a limit on number of versions stored per file
2. When limit reached, oldest version replaced by newest
3. For heavily edited files, keep only valuable versions (weight toward recent versions)
**When to choose this:** Files are edited frequently; storage costs are a concern

### Cold Storage
**How it works:**
1. Identify data not accessed for months or years
2. Move inactive data to cold storage (e.g., Amazon S3 Glacier)
3. Retrieve from cold storage on demand (with higher latency)
**When to choose this:** Large volume of archived/inactive files; need to reduce storage costs
**Real-world usage:** Amazon S3 Glacier

## DESIGN REVIEW CRITERIA
When reviewing a system design, check:

### Completeness
- [ ] Block servers present for file splitting, compression, encryption, and delta sync?
- [ ] Cloud storage (S3) used instead of local file storage?
- [ ] Cross-region replication configured for durability?
- [ ] Cold storage tier for inactive data?
- [ ] Load balancer in front of API servers?
- [ ] Metadata database (relational) with proper schema?
- [ ] Metadata cache layer for fast reads?
- [ ] Notification service for cross-device sync?
- [ ] Offline backup queue for disconnected clients?
- [ ] Resumable upload API for large files?
- [ ] Sync conflict resolution strategy defined?

### Correctness
- [ ] Strong consistency enforced for metadata (relational DB + cache invalidation on write)?
- [ ] File_version rows are immutable/read-only for revision integrity?
- [ ] Block ordering maintained so files can be correctly reconstructed?
- [ ] Upload flow has two parallel paths: metadata update and block upload?
- [ ] File status transitions correctly: pending -> uploaded?
- [ ] Delta sync only transfers modified blocks, not entire files?

### Scalability
- [ ] API servers are stateless and horizontally scalable behind load balancer?
- [ ] Cloud storage (S3) handles file storage scaling automatically?
- [ ] Metadata DB supports replication and sharding?
- [ ] Notification service can handle 1M+ long poll connections per server?
- [ ] Block servers can be added to handle upload/download throughput?

### Reliability
- [ ] No single point of failure for any component?
- [ ] Files replicated across at least 2 geographic regions?
- [ ] Metadata DB has master-slave replication with failover?
- [ ] Offline backup queue is replicated?
- [ ] Load balancer has active-passive failover with heartbeat?

## COMPONENT AUDIT TABLE
| Component | Must Have? | Purpose | Missing = What Breaks |
|-----------|-----------|---------|----------------------|
| Block servers | Yes | Split, compress, encrypt files into blocks; delta sync | Entire files re-uploaded on every edit; no compression/encryption; massive bandwidth waste |
| Cloud storage (S3) | Yes | Durable, scalable file block storage with replication | Data loss risk; storage doesn't scale; no cross-region redundancy |
| Cold storage | Recommended | Archive inactive data at lower cost | Storage costs grow unbounded for inactive files |
| Load balancer | Yes | Distribute traffic; failover for API servers | Single server bottleneck; no fault tolerance for API tier |
| API servers | Yes | Handle auth, metadata, user profile, all non-upload operations | No request processing; system non-functional |
| Metadata DB (relational) | Yes | Store file/user/block/version metadata with ACID guarantees | No strong consistency; file versions become inconsistent; no way to reconstruct files |
| Metadata cache | Recommended | Speed up frequent metadata reads | Higher latency on metadata lookups; increased DB load |
| Notification service | Yes | Inform clients of file changes for sync | Clients don't know when files change; no cross-device sync; must rely on manual refresh |
| Offline backup queue | Yes | Queue changes for offline clients | Offline clients miss file changes; data sync gaps when reconnecting |

## TRADEOFF EVALUATION
| Decision | Option A | Option B | Choose A When | Choose B When |
|----------|----------|----------|---------------|---------------|
| Notification mechanism | Long polling | WebSocket | Notifications are infrequent and unidirectional (file sync) | Real-time bi-directional communication needed (chat) |
| Database type for metadata | Relational (MySQL) | NoSQL | Strong consistency (ACID) is required; file metadata has relational structure | Extreme write throughput needed; eventual consistency acceptable |
| File upload path | Via block servers (server-side chunking) | Direct client-to-cloud | Need centralized chunking/compression/encryption logic; security matters | Want faster uploads (single hop); willing to implement chunking on every client platform |
| Upload type | Simple upload | Resumable upload | Small file size; reliable network | Large file size; unreliable network; mobile clients |
| Storage tier | S3 (hot storage) | S3 Glacier (cold storage) | Files are actively accessed | Files inactive for months/years; lower cost acceptable with retrieval latency |
| Conflict resolution | First-write-wins + conflicted copy | Operational transformation / CRDT | File-level sync (not real-time co-editing); simplicity preferred | Real-time collaborative editing needed (Google Docs) |

## RED FLAGS
| Flag | Severity | Why It's Wrong | What to Do Instead |
|------|----------|----------------|-------------------|
| Re-uploading entire file on every edit | High | Wastes massive bandwidth, especially for large files | Use block servers with delta sync -- only transfer modified blocks |
| No encryption for stored files | High | Security requirement explicitly stated; data at rest must be encrypted | Encrypt each block before uploading to cloud storage |
| Using NoSQL for metadata without addressing consistency | High | File metadata requires strong consistency; NoSQL lacks native ACID | Use relational DB or programmatically enforce ACID in NoSQL |
| No notification service; clients poll on timer | Medium | Wasteful polling; delayed sync; poor user experience | Use long polling or WebSocket for event-driven notifications |
| No offline support | Medium | Users lose changes or miss updates when temporarily disconnected | Add offline backup queue to store pending changes |
| Storing files on local server disk | High | Single point of failure; doesn't scale; no replication | Use cloud storage (S3) with cross-region replication |
| No file versioning | Medium | Cannot recover from accidental edits or deletions | Store file_version records; keep block history for reconstruction |
| No deduplication | Low-Medium | Wastes storage when users store identical or similar files | Deduplicate at block level using hash comparison |

## COMMON MISTAKES
| Mistake | Why People Make It | Reality |
|---------|-------------------|---------|
| Jumping straight to the final architecture | Seems efficient; want to impress | Start simple (single server), then scale step by step. Interviewers want to see the evolution. |
| Ignoring the distinction between metadata flow and file upload flow | Seems like one operation | They are two parallel paths: metadata goes to API servers/DB, file content goes to block servers/cloud storage |
| Choosing WebSocket for notifications | WebSocket seems more modern | Long polling is better here: communication is unidirectional and infrequent. WebSocket is overkill. |
| Not discussing sync conflicts | Assumes single-user or no concurrent edits | Multiple users editing the same file is a real scenario. Must have a conflict resolution strategy. |
| Putting chunking/encryption logic on the client | Seems to reduce server load | Client can be hacked/manipulated; logic must be replicated across iOS, Android, Web (error-prone). Centralize in block servers. |
| Forgetting about offline clients | Assumes always-connected users | Mobile users go offline frequently. Offline backup queue is essential. |
| Not separating file storage from metadata storage | Seems simpler to keep together | They have different scaling, consistency, and durability requirements. Decouple them. |

## SCALING TRIGGERS
| Current State | Bottleneck Signal | Add This | Result |
|---------------|-------------------|----------|--------|
| Single server with local disk | Storage space running out (10 MB free of 1 TB) | Shard file storage across multiple servers by user_id | Distributes storage load |
| Sharded local storage | Worried about data loss from server outage | Amazon S3 with cross-region replication | Industry-leading durability and availability |
| Single web server | Server overloaded; single point of failure | Load balancer + multiple API servers | Even traffic distribution; fault tolerance |
| Single database | DB is bottleneck; single point of failure | Master-slave replication + sharding | Read scalability via slaves; write scalability via sharding |
| No caching | High metadata read latency; heavy DB load | Metadata cache (Redis/Memcached) | Faster metadata reads; reduced DB pressure |
| All files in hot storage | Storage costs growing rapidly | Move inactive files to cold storage (S3 Glacier) | Significantly lower storage costs for archived data |
| Notification service on single server | 1M+ connections; server failure loses all connections | Multiple notification servers | Distribute connection load; reduce blast radius of failure |

## FAILURE MODE ANALYSIS
| What Fails | Cascade Effect | Detection | Recovery |
|------------|---------------|-----------|----------|
| Load balancer | Traffic cannot reach API servers | Heartbeat monitoring between active and passive LB | Secondary LB becomes active; heartbeat detects failed LB |
| Block server | File uploads/downloads stall | Health checks; pending job monitoring | Other block servers pick up unfinished or pending jobs |
| Cloud storage (S3) | Files unavailable in one region | S3 health monitoring; request failures | Fetch files from replicated region (cross-region replication) |
| API server | Some requests fail | Load balancer health checks | Load balancer redirects traffic to other API servers (stateless) |
| Metadata cache | Slower metadata reads; increased DB load | Cache hit rate monitoring; latency alerts | Access other cache replicas; bring up replacement cache server |
| Metadata DB master | No writes to metadata | Master health monitoring | Promote a slave to new master; bring up new slave |
| Metadata DB slave | Reduced read capacity | Slave health monitoring | Route reads to other slaves; bring up replacement slave |
| Notification service | All long poll connections on that server lost; clients not notified of changes | Connection count monitoring; server health checks | Clients must reconnect to different notification server; reconnection is slow (1M+ connections per server) |
| Offline backup queue | Offline clients cannot receive queued changes | Queue health monitoring | Queues are replicated; consumers re-subscribe to backup queue |

## ESTIMATION TEMPLATE
| Metric | Assumption | Calculation | Result |
|--------|-----------|-------------|--------|
| Total signed up users | Given | - | 50 million |
| DAU | Given | - | 10 million |
| Free space per user | Given | - | 10 GB |
| Total space allocated | 50M users x 10 GB | 50,000,000 * 10 GB | 500 Petabytes |
| Files uploaded per user per day | Given | - | 2 |
| Average file size | Given | - | 500 KB |
| Read:write ratio | Given | - | 1:1 |
| QPS for upload API | 10M DAU * 2 uploads / 86400 sec | 20,000,000 / 86,400 | ~240 QPS |
| Peak QPS | QPS * 2 | 240 * 2 | ~480 QPS |

## TERMINOLOGY
| Term | Definition |
|------|-----------|
| Block storage (block-level storage) | A technology to store data files on cloud-based environments by splitting files into blocks, each with a unique hash value |
| Block server | Server that splits files into blocks, compresses each block, encrypts each block, and uploads them to cloud storage |
| Delta sync | When a file is modified, only modified blocks are synced instead of the whole file |
| Namespace | The root directory of a user; each namespace contains all uploaded files for that user |
| Cold storage | A computer system designed for storing inactive data, meaning files not accessed for a long time (e.g., Amazon S3 Glacier) |
| Resumable upload | Upload mechanism that can resume from the point of interruption if the network is disturbed |
| Sync conflict | Occurs when two users modify the same file or folder at the same time; resolved by first-write-wins and creating a conflicted copy |
| Offline backup queue | A queue that stores file change information for clients that are offline, to be synced when the client comes back online |
| Long polling | Notification technique where the client holds an open connection to the server; server sends data when available or on timeout; client immediately re-establishes connection |
| Metadata database | Stores metadata of users, files, blocks, versions; actual file content is in cloud storage |
| ACID | Atomicity, Consistency, Isolation, Durability -- properties of relational databases that ensure strong consistency |

## RATIONALIZATION COUNTERS
| Excuse | Reality |
|--------|---------|
| "We can just re-upload the whole file each time" | For a 1GB file where 1 block changed, you'd waste ~1GB of bandwidth. Delta sync is essential at scale. |
| "NoSQL is simpler for metadata" | File metadata has strong relational structure (users, files, versions, blocks) and requires ACID guarantees. Relational DB is the right fit. |
| "WebSocket is better than long polling" | For unidirectional, infrequent notifications, long polling is simpler and sufficient. WebSocket adds unnecessary complexity. |
| "We don't need to handle offline clients" | Mobile users frequently lose connectivity. Without an offline backup queue, they miss file changes entirely. |
| "Encryption can be done on the client" | Client-side encryption requires implementing the same logic on iOS, Android, and Web -- error-prone and insecure since clients can be manipulated. Centralize in block servers. |
| "Deduplication isn't worth the effort" | With 50M users and 500PB of storage, even small dedup rates save petabytes of storage cost. |
| "File conflicts are rare, we can ignore them" | With 10M DAU and shared files, conflicts are inevitable. Interviewers expect a conflict resolution strategy. |

## SKILL CHAIN

### TRIGGERS (When to invoke this chapter's knowledge)
Invoke this when:
- [ ] User asks about designing a cloud file storage service (Google Drive, Dropbox, OneDrive, iCloud)
- [ ] System needs to sync files across multiple devices
- [ ] Design requires file upload/download with versioning
- [ ] Need to optimize bandwidth for large file transfers
- [ ] System must notify clients of file changes across devices
- [ ] Need to handle file conflict resolution for shared documents

### PRODUCES (What state exists after applying)
After applying this:
- State: Complete cloud file storage architecture with block-level storage, metadata management, notification-based sync, and failure handling
- Artifacts: Component architecture diagram, API definitions (upload/download/revisions), database schema (6 tables), upload sequence diagram, download sequence diagram, failure recovery matrix

### NEXT CAPABILITY NEEDED
| If | Then Need | Because |
|----|-----------|---------|
| Real-time collaborative editing required | Operational Transformation or CRDT knowledge | Google Docs-style editing is explicitly out of scope for this design |
| System needs rate limiting on upload APIs | Rate limiter design (Chapter 4) | Prevent abuse of upload endpoints |
| Need to generate unique file/block IDs at scale | Unique ID generator design (Chapter 7) | Distributed ID generation for blocks and file versions |
| Need to design the notification service in detail | Chat/messaging system design (Chapter 12) | Long polling and pub/sub patterns explored in depth |
| Need CDN for file downloads | CDN and caching strategies | Reduce download latency for geographically distributed users |

## CSO KEYWORDS
google drive, dropbox, cloud storage, file sync, file synchronization, block storage, block server, delta sync, deduplication, file upload, file download, resumable upload, file versioning, revision history, notification service, long polling, offline sync, offline backup queue, sync conflict, conflict resolution, metadata database, cold storage, S3, cloud drive, file sharing, compression, encryption, block-level storage, namespace, file storage system design
