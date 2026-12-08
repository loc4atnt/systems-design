# Chapter 12: Design a Chat System

> **Scale note.** This chapter describes chat at millions of users (a fleet of connection servers, presence service, partitioned message store). Up to roughly 20,000 concurrent connections, chat is WebSocket or SSE endpoints inside the main application with messages in an indexed table. For that size use the `centralized-systems-design` skill (`architecture.md`, Real-time). For what changes at each size, see `scale-tiers.md` in the `system-design` skill. Also read `updates-since-the-classics.md` alongside this chapter.

## DECISION GATE
**This chapter applies when ANY are true:**
- [ ] System requires real-time messaging between users (1:1 or group)
- [ ] System needs persistent bidirectional communication (WebSocket)
- [ ] System must support online/offline presence indicators
- [ ] System must sync messages across multiple devices for the same user
- [ ] System resembles Facebook Messenger, WhatsApp, WeChat, Slack, or Discord
- [ ] System needs push notifications for offline users

**This chapter does NOT apply when:**
- [ ] Communication is strictly request/response with no real-time requirement
- [ ] System only needs email-style asynchronous messaging with no presence
- [ ] System is a broadcast/streaming platform with no peer-to-peer messaging
- [ ] No requirement for message history or persistence

## DETECTION CHECKLIST
Signs this chapter's knowledge is needed:
- [ ] Design mentions "chat," "messaging," "instant messaging," or "real-time communication"
- [ ] Design uses HTTP polling for real-time message delivery instead of WebSocket
- [ ] Design has no distinction between stateless services (login, profile) and stateful services (chat connections)
- [ ] Design lacks a message sync mechanism for multi-device users
- [ ] Design has no presence/online-status system or uses naive connect/disconnect toggling
- [ ] Design stores chat history in a relational database without considering KV stores
- [ ] Design has no service discovery to assign users to chat servers
- [ ] Design puts everything on a single server with no discussion of scaling
- [ ] Group chat design fans out messages without per-recipient message queues

## PROBLEM -> COMPONENT FIT TABLE
| Problem/Requirement | Component/Technique | Why It Fits | Tradeoff |
|---------------------|---------------------|-------------|----------|
| Real-time bidirectional messaging | WebSocket | Persistent, full-duplex connection; both client and server can send at any time | Stateful connections require careful server-side resource management |
| Sender-side message delivery | HTTP with keep-alive | Client-initiated; simple, well-understood protocol for sending | Only works sender->server; cannot push to receiver |
| Server-to-client push (naive) | Polling | Simple to implement | Wastes resources; most polls return empty; high latency |
| Server-to-client push (better) | Long Polling | Holds connection until data available; fewer empty responses | Sender/receiver may hit different servers; server can't detect disconnects; still inefficient for low-activity users |
| Server-to-client push (best) | WebSocket | True bidirectional; no wasted requests | Must manage persistent connections at scale |
| Assigning users to chat servers | Service Discovery (Zookeeper) | Registers available chat servers; picks best one by geo/capacity | Adds operational complexity; Zookeeper itself must be highly available |
| Chat history storage | Key-Value Store (HBase, Cassandra) | Horizontal scaling, low latency, handles long-tail data well | Less flexible querying than relational DB |
| Generic data (profiles, settings) | Relational Database | Robust, reliable, supports replication/sharding | Not ideal for massive append-heavy chat history |
| Offline user notification | Push Notification (3rd-party) | Reaches users even when app is not running | Depends on third-party (APNs, FCM); not guaranteed delivery |
| Message ordering | Unique, sortable Message ID (local sequence generator) | Ensures ordering within a channel without global coordination | IDs only unique within a channel, not globally |
| Online status tracking | Presence Servers + Heartbeat | Avoids flapping from intermittent disconnects | Heartbeat interval creates a delay window before offline detection |
| Online status fanout (small groups) | Publish-Subscribe per friend pair | Each friend pair has a channel; easy real-time updates | Does not scale to large groups (100K members = 100K events per status change) |
| Multi-device message sync | cur_max_message_id per device | Each device tracks its own watermark; fetches only new messages from KV store | Each device must maintain its own state |
| Group message delivery | Per-recipient message sync queue (inbox) | Each recipient checks own inbox; simple read path | Stores a copy per recipient; expensive for large groups |

## IMPLEMENTATION CHECKLIST

### Before Starting (Scope the Problem)
- [ ] Clarify: 1-on-1 chat, group chat, or both?
- [ ] Clarify: Mobile app, web app, or both?
- [ ] Clarify: Scale -- how many DAU? (e.g., 50 million DAU)
- [ ] Clarify: Group member limit? (e.g., max 100 people)
- [ ] Clarify: What features are in scope? (text only? attachments? voice/video?)
- [ ] Clarify: Message size limit? (e.g., 100,000 characters)
- [ ] Clarify: Is end-to-end encryption required?
- [ ] Clarify: How long to store chat history? (e.g., forever)
- [ ] Clarify: Online presence indicator needed?
- [ ] Clarify: Multiple device support needed?
- [ ] Clarify: Push notifications needed?

### High-Level Design Steps
- [ ] Step 1: Identify the communication protocol between clients and servers
  - Verify: HTTP for sender side is acceptable; WebSocket chosen for receiver side (and ideally both sides for simplicity)
- [ ] Step 2: Separate system into three categories -- stateless services, stateful services, third-party integration
  - Verify: Stateless services (auth, user profile, group management) sit behind a load balancer over HTTP; stateful chat service uses WebSocket; push notification is third-party
- [ ] Step 3: Identify key server components -- chat servers, presence servers, API servers, notification servers, KV store
  - Verify: Each component has a clear, single responsibility
- [ ] Step 4: Choose storage layer -- relational DB for generic data, key-value store for chat history
  - Verify: KV store chosen for chat messages due to horizontal scaling, low latency, write-heavy pattern, long-tail data access
- [ ] Step 5: Define data models for 1:1 messages and group messages
  - Verify: 1:1 message table uses message_id as primary key; group message table uses (channel_id, message_id) as composite primary key with channel_id as partition key

### Deep Dive Steps
- [ ] Step 1: Design service discovery (Zookeeper) to assign users to optimal chat servers
  - Verify: Flow covers login -> load balancer -> API server -> service discovery -> chat server assignment -> WebSocket connection
- [ ] Step 2: Design 1-on-1 chat message flow end-to-end
  - Verify: Covers: User A sends to Chat server 1 -> ID generator assigns message_id -> message sync queue -> KV store persistence -> if recipient online, forward via Chat server 2 over WebSocket; if offline, push notification
- [ ] Step 3: Design message synchronization across multiple devices
  - Verify: Each device maintains cur_max_message_id; new messages are those where recipient_id matches current user AND message_id > cur_max_message_id
- [ ] Step 4: Design small group chat message flow
  - Verify: Message copied to each group member's message sync queue (inbox model); recipient reads from own inbox; works well for small groups (WeChat caps at 500)
- [ ] Step 5: Design online presence system -- login, logout, disconnection, heartbeat, and status fanout
  - Verify: Heartbeat mechanism used (e.g., every 5 seconds) with timeout threshold (e.g., 30 seconds) to avoid flapping; pub-sub model for friend status updates; large group optimization discussed
- [ ] Step 6: Design message_id generation strategy
  - Verify: IDs are unique and sortable by time; local sequence number generator preferred over global (simpler, sufficient for per-channel ordering)

### After Design (Wrap-Up)
- [ ] Addressed single points of failure (multiple chat servers, replicated KV stores)
- [ ] Discussed scaling path for chat servers, presence servers, and KV stores
- [ ] Mentioned monitoring and alerting for connection counts, message latency
- [ ] Bonus: Extend to support media files (photos, videos) -- compress, cloud storage, thumbnails
- [ ] Bonus: End-to-end encryption
- [ ] Bonus: Caching messages on client side to reduce server load
- [ ] Bonus: Improve load time -- geographically distributed network to cache user data/channels closer to users
- [ ] Bonus: Error handling -- message resend retry, idempotency for duplicate detection

## KEY CONCEPTS

### WebSocket
**Definition:** WebSocket is the most common solution for sending asynchronous updates from server to client. It is initiated by the client, bidirectional, and persistent. It starts life as an HTTP connection and is "upgraded" via a well-defined handshake to a WebSocket connection. Through this persistent connection, a server can send updates to a client.
**When to use:** Any system requiring real-time bidirectional communication between client and server (chat, gaming, live feeds).
**When NOT to use:** Simple request/response APIs with no real-time push requirement; systems where HTTP long polling is sufficient (very low message volume).
**Correct usage:** Use WebSocket for both sending and receiving in chat systems to simplify the design. Use ports 80/443 to traverse firewalls. Manage connections efficiently on the server side since they are persistent and stateful.
**Misuse indicators:** Using WebSocket for stateless operations (login, signup, profile updates) that work fine with HTTP; failing to account for connection management overhead at scale.
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| True bidirectional, low-latency communication | Stateful -- harder to load balance and scale horizontally |
| Works through most firewalls (ports 80/443) | Requires efficient server-side connection management |
| Simplifies client/server implementation when used for both send/receive | Each connection consumes ~10K memory on the server |

### Polling
**Definition:** A technique where the client periodically asks the server if there are messages available. Depending on polling frequency, it could be costly, consuming server resources to answer a question that returns "no" most of the time.
**When to use:** Prototyping or very simple systems with low traffic.
**When NOT to use:** Production chat systems at scale; any system where low latency matters.
**Correct usage:** Only as a fallback when WebSocket is not supported.
**Misuse indicators:** Using polling as the primary message delivery mechanism in a chat system.
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Simple to implement | Wastes server resources on empty responses |
| Stateless | High latency (depends on polling interval) |
| Works everywhere | Does not scale well |

### Long Polling
**Definition:** In long polling, a client holds the connection open until there are actually new messages available or a timeout threshold has been reached. Once the client receives new messages, it immediately sends another request to the server, restarting the process.
**When to use:** When WebSocket is not available; systems with moderate real-time requirements.
**When NOT to use:** Systems requiring true real-time bidirectional communication; systems where sender and receiver must connect to the same server.
**Correct usage:** As an intermediate solution between polling and WebSocket.
**Misuse indicators:** Relying on long polling at scale; not accounting for sender/receiver routing mismatch.
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Fewer empty responses than polling | Sender and receiver may connect to different servers (stateless HTTP routing) |
| Lower latency than polling | Server cannot tell if client has disconnected |
| | Inefficient if user rarely chats (still makes periodic connections after timeouts) |

### Service Discovery (Zookeeper)
**Definition:** The primary role of service discovery is to recommend the best chat server for a client based on criteria like geographical location and server capacity. Apache Zookeeper is a popular open-source solution that registers all available chat servers and picks the best one for a client based on predefined criteria.
**When to use:** When you have multiple chat servers and need to route users to the optimal one.
**When NOT to use:** Single-server deployments; systems where any server can serve any user equally.
**Correct usage:** Login flow: User logs in -> load balancer -> API server -> service discovery picks best chat server -> server info returned to client -> client opens WebSocket to assigned chat server.
**Misuse indicators:** Not using service discovery and randomly assigning chat servers; ignoring geographical proximity or server load.
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Optimal server assignment by geo/capacity | Adds infrastructure complexity (Zookeeper cluster must be HA) |
| Prevents server overload | Additional latency at connection setup |
| Enables horizontal scaling of chat servers | |

### Message Sync Queue (Per-Recipient Inbox)
**Definition:** Each recipient has a dedicated message sync queue acting as an inbox. For group chat, the message from the sender is copied into each group member's queue. Each client only needs to check its own inbox to get new messages.
**When to use:** Small group chats (up to ~500 members, as WeChat does).
**When NOT to use:** Very large groups (100K+ members) where storing a copy per member is too expensive.
**Correct usage:** One queue per recipient; fan-out on write from the sender's chat server to each member's queue.
**Misuse indicators:** Using a single shared queue for all recipients; using this pattern for very large groups.
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Simplifies read path -- each client reads from its own inbox | Storage cost -- one copy per recipient |
| Decouples sender from receivers | Not scalable for very large groups |

### Heartbeat Mechanism (Presence)
**Definition:** Periodically, an online client sends a heartbeat event to presence servers. If presence servers receive a heartbeat event within a certain time (say x seconds), the user is considered online. Otherwise, the user is marked offline. This avoids flapping caused by intermittent disconnects (e.g., user going through a tunnel).
**When to use:** Any system with online/offline presence indicators.
**When NOT to use:** Systems where presence is not a feature.
**Correct usage:** Client sends heartbeat every N seconds (e.g., 5 seconds); server marks offline after no heartbeat for x seconds (e.g., 30 seconds).
**Misuse indicators:** Marking user offline immediately on every TCP disconnect; using too-short timeout (causes flapping); using too-long timeout (stale online indicators).
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Tolerates brief network interruptions | Delay between actual disconnect and offline detection |
| Simple to implement | Consumes bandwidth with periodic heartbeats |
| Reliable status tracking | Must tune interval and timeout parameters |

### Online Status Fanout (Pub-Sub)
**Definition:** Presence servers use a publish-subscribe model where each friend pair maintains a channel. When a user's online status changes, the event is published to all friend-pair channels, which are subscribed to by the respective friends.
**When to use:** Small friend lists or small groups (WeChat's 500-member cap).
**When NOT to use:** Large groups with 100K+ members -- each status change generates 100K events.
**Correct usage:** For small groups, use pub-sub per friend pair. For large groups, fetch online status on demand (when user enters group or manually refreshes).
**Misuse indicators:** Broadcasting presence updates to all members of a 100K-member group in real time.
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Real-time status updates for friends | Does not scale for very large groups |
| Simple pub-sub model | Each status change = N events for N friends |

### Key-Value Store for Chat History
**Definition:** A key-value store (e.g., HBase for Facebook Messenger, Cassandra for Discord) is recommended for chat message storage due to its horizontal scaling, low latency, and ability to handle the long-tail data pattern of chat systems.
**When to use:** Chat systems with massive data volumes (60 billion messages/day for Facebook+WhatsApp), where recent chats are accessed frequently but random access to old messages must also be supported.
**When NOT to use:** Systems with complex relational queries on chat data; very small-scale systems where a relational DB suffices.
**Correct usage:** Store chat messages in KV store; store generic data (user profiles, settings, friends list) in relational databases.
**Misuse indicators:** Storing all chat history in a relational DB at scale; ignoring the ~1:1 read-to-write ratio for 1:1 chat.
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Easy horizontal scaling | Less flexible querying than relational DB |
| Very low latency for recent data access | Requires careful schema design (partition keys) |
| Handles long-tail data well | |
| Proven at scale (Facebook, Discord) | |

## ARCHITECTURE WALKTHROUGH

### Component Map
| Component | Role | Technology Options |
|-----------|------|-------------------|
| Chat Servers | Facilitate real-time message sending/receiving via WebSocket | Custom servers with WebSocket support |
| Presence Servers | Manage online/offline status and heartbeat processing | Custom servers with KV store backend |
| API Servers | Handle stateless operations: login, signup, profile changes | Standard REST API servers behind load balancer |
| Notification Servers | Send push notifications to offline users | APNs (Apple), FCM (Google) |
| Key-Value Store | Store chat history (messages) | HBase (Facebook), Cassandra (Discord) |
| Relational Database | Store generic data: user profiles, settings, friends lists | MySQL, PostgreSQL |
| Service Discovery | Recommend best chat server for each client | Apache Zookeeper |
| ID Generator | Generate unique, time-sortable message IDs | Snowflake-like generator or local sequence number generator |
| Message Sync Queue | Per-recipient inbox for message delivery | Message queue (per user) |
| Load Balancer | Route HTTP requests to stateless API servers | Nginx, HAProxy, cloud LB |

### Data Flow

**1-on-1 Chat Flow:**
1. User A sends a chat message to Chat server 1 (via WebSocket)
2. Chat server 1 obtains a message_id from the ID generator
3. Chat server 1 sends the message to the message sync queue
4. The message is stored in a key-value store
5a. If User B is online, the message is forwarded to Chat server 2 (where User B is connected) and delivered via WebSocket
5b. If User B is offline, a push notification is sent from push notification (PN) servers
6. Chat server 2 forwards the message to User B over the persistent WebSocket connection

**Multi-Device Sync Flow:**
1. User A has two devices (phone and laptop), each with a WebSocket connection to Chat server 1
2. Each device maintains a `cur_max_message_id` tracking the latest message ID on that device
3. New messages are those where: recipient_id = current user ID AND message_id > cur_max_message_id
4. Each device independently fetches new messages from the KV store

**Group Chat Flow:**
1. User A sends a message to Chat server 1
2. Chat server 1 copies the message to each group member's message sync queue (one queue per recipient)
3. Each recipient reads from their own inbox (message sync queue)
4. Recipients connected via WebSocket receive the message in real time; offline recipients get push notifications

**Service Discovery Flow:**
1. User A tries to log in to the app
2. The load balancer sends the login request to API servers
3. After authentication, service discovery (Zookeeper) finds the best chat server for User A based on geo/capacity
4. Server info is returned to User A
5. User A connects to the assigned chat server through WebSocket

**Online Presence Flow:**
1. On login: WebSocket connection established -> presence server saves {status: online, last_active_at: timestamp} to KV store
2. On logout: API server -> presence server -> KV store updated to {status: offline}
3. On disconnection: Heartbeat mechanism -- client sends heartbeat every 5 seconds; if no heartbeat within 30 seconds, status changed to offline
4. Status fanout: Presence servers publish status changes to friend-pair channels (pub-sub); friends subscribed to those channels receive real-time updates

### API Design
| Endpoint | Method | Parameters | Response |
|----------|--------|------------|----------|
| /api/v1/messages (1:1) | POST (via WebSocket) | from_user_id, to_user_id, content | message_id, created_at |
| /api/v1/messages/group | POST (via WebSocket) | from_user_id, channel_id, content | message_id, created_at |
| /api/v1/messages/sync | GET | user_id, device_id, cur_max_message_id | List of new messages |
| /api/v1/login | POST | username, password | auth_token, chat_server_info |
| /api/v1/presence/heartbeat | POST (via WebSocket) | user_id | ack |

### Data Model
| Table/Store | Fields | Purpose |
|-------------|--------|---------|
| message (1:1 chat) | **message_id** (bigint, PK), message_from (bigint), message_to (bigint), content (text), created_at (timestamp) | Stores 1-on-1 chat messages; message_id is primary key for ordering |
| group_message | **channel_id** (bigint, PK part), **message_id** (bigint, PK part), user_id (bigint), content (text), created_at (timestamp) | Stores group chat messages; channel_id is partition key since all queries operate within a channel |
| user_presence (KV store) | user_id -> {status, last_active_at} | Tracks online/offline status and last activity timestamp |
| user_profile (relational DB) | user_id, username, profile_data, settings | Generic user data stored in relational DB |

## ALGORITHM/TECHNIQUE COMPARISON

### Polling
**How it works:**
1. Client sends HTTP request to server asking "any new messages?"
2. Server responds immediately (yes with messages, or no)
3. Connection closed
4. Client waits a fixed interval, then repeats

**Parameters:**
| Parameter | Purpose | Typical Value |
|-----------|---------|---------------|
| Poll interval | How often client checks for new messages | 1-10 seconds |

**Pros:**
- Simple to implement
- Stateless
- Works with any HTTP server

**Cons:**
- Wastes server resources answering "no" most of the time
- Higher latency (up to poll_interval delay)
- Does not scale well

**When to choose this:** Never for production chat systems; only for prototyping.

### Long Polling
**How it works:**
1. Client sends HTTP request to server
2. Server holds the connection open until new messages are available OR timeout is reached
3. Server responds with messages (or empty on timeout)
4. Connection closed
5. Client immediately sends a new request

**Parameters:**
| Parameter | Purpose | Typical Value |
|-----------|---------|---------------|
| Timeout threshold | Max time to hold connection open | 30-60 seconds |

**Pros:**
- Fewer wasted requests than polling
- Lower average latency than polling

**Cons:**
- Sender and receiver may connect to different servers (HTTP is stateless; round-robin LB breaks affinity)
- Server has no good way to tell if a client has disconnected
- Inefficient for low-activity users (still reconnects after every timeout)

**When to choose this:** When WebSocket is not supported by infrastructure or client.

### WebSocket
**How it works:**
1. Client initiates HTTP connection with `GET /ws` upgrade request
2. Server acknowledges and upgrades to WebSocket protocol
3. Bidirectional persistent connection is established
4. Both client and server can send messages at any time
5. Connection remains open until explicitly closed

**Parameters:**
| Parameter | Purpose | Typical Value |
|-----------|---------|---------------|
| Memory per connection | Server resource cost | ~10KB per connection |
| Port | Network port used | 80 (ws) or 443 (wss) |

**Pros:**
- True bidirectional communication
- Low latency (no request/response overhead)
- Simplifies design when used for both send and receive
- Works through firewalls (uses standard HTTP ports)

**Cons:**
- Stateful connections complicate load balancing and horizontal scaling
- Server must efficiently manage many persistent connections
- Requires service discovery to route users to specific servers

**When to choose this:** Any production chat system or real-time messaging application.
**Real-world usage:** Facebook Messenger, WhatsApp, WeChat, Discord

### Message ID Generation

#### auto_increment (MySQL)
**Pros:** Simple, built-in
**Cons:** NoSQL databases usually do not support this feature

#### Global 64-bit sequence number generator (Snowflake)
**Pros:** Globally unique, sortable by time
**Cons:** Complex to implement; introduces a centralized dependency

#### Local sequence number generator
**Pros:** Easy to implement; IDs only need to be unique within a channel; sufficient for maintaining message ordering within one-on-one or group channels
**Cons:** IDs are not globally unique -- only unique within a channel

### Summary Comparison Table
| Approach | Best For | Weakness | Real-World Usage |
|----------|----------|----------|-----------------|
| Polling | Prototyping only | Wastes resources; high latency | Early chat apps |
| Long Polling | Fallback when WebSocket unavailable | Sender/receiver server mismatch; no disconnect detection | Legacy systems |
| WebSocket | Production real-time chat | Stateful connections; server memory management | Facebook Messenger, WhatsApp, Discord |

## DESIGN REVIEW CRITERIA

### Completeness
- [ ] WebSocket chosen for real-time bidirectional messaging?
- [ ] Stateless services (auth, profile) separated from stateful services (chat)?
- [ ] Service discovery present to assign clients to chat servers?
- [ ] Both 1:1 and group chat message flows defined?
- [ ] Message sync mechanism for multi-device users defined?
- [ ] Online presence system with heartbeat mechanism defined?
- [ ] Push notification integration for offline users?
- [ ] Key-value store chosen for chat history?
- [ ] Relational DB used for generic data (user profiles, settings)?
- [ ] Message ID generation strategy defined (unique + time-sortable)?
- [ ] Per-recipient message sync queue (inbox) for group chat?

### Correctness
- [ ] Message_id used for ordering (not created_at, which can collide)?
- [ ] Group message table uses channel_id as partition key?
- [ ] Heartbeat mechanism used for presence (not naive connect/disconnect)?
- [ ] Large group presence handled differently from small group (on-demand fetch vs. pub-sub)?
- [ ] cur_max_message_id tracked per device, not per user?

### Scalability
- [ ] Chat servers can scale horizontally with service discovery?
- [ ] KV store supports horizontal scaling for chat history?
- [ ] Connection count estimated (~10K memory per connection; 1M concurrent = ~10GB)?
- [ ] Group chat fanout cost considered (copy per recipient acceptable for max 100 members)?
- [ ] Presence fanout bottleneck addressed for large groups?

### Reliability
- [ ] No single point of failure (multiple chat servers, replicated KV stores)?
- [ ] Offline message delivery via push notifications?
- [ ] Message persistence in KV store before delivery attempt?
- [ ] Heartbeat timeout handles intermittent network issues gracefully?

## COMPONENT AUDIT TABLE
| Component | Must Have? | Purpose | Missing = What Breaks |
|-----------|-----------|---------|----------------------|
| Chat Servers | Yes | Real-time message relay via WebSocket | No real-time messaging capability |
| Presence Servers | Yes (if presence required) | Track online/offline status | No online indicators; users cannot see who is available |
| API Servers | Yes | Handle stateless operations (login, signup, profile) | No authentication, no user management |
| Load Balancer | Yes | Route HTTP requests to API servers | Single point of failure for stateless services |
| Service Discovery (Zookeeper) | Yes | Assign users to optimal chat servers | Random/unbalanced server assignment; no geo-awareness |
| Key-Value Store | Yes | Store chat history | No message persistence; lost messages on server restart |
| Relational Database | Yes | Store user profiles, settings, friends lists | No user data management |
| Push Notification Servers | Yes | Notify offline users | Offline users never receive messages until next login |
| Message Sync Queue | Yes | Per-recipient inbox for message delivery | No reliable message delivery path; especially breaks group chat |
| ID Generator | Yes | Generate unique, sortable message IDs | Cannot determine message ordering |

## TRADEOFF EVALUATION
| Decision | Option A | Option B | Choose A When | Choose B When |
|----------|----------|----------|---------------|---------------|
| Communication protocol | WebSocket | Long Polling | Need true bidirectional real-time communication (recommended) | WebSocket not supported by client/infrastructure |
| Chat history storage | Key-Value Store | Relational DB | High message volume, need horizontal scaling, long-tail data (recommended for chat) | Very small scale, need complex relational queries |
| Message ID generation | Global Snowflake ID | Local sequence number per channel | Need globally unique IDs across all channels | Only need ordering within a channel (simpler, recommended) |
| Presence fanout | Pub-Sub per friend pair | On-demand fetch | Small friend/group size (<500 members) | Large groups (100K+ members) |
| Group message delivery | Per-recipient inbox (fan-out on write) | Shared channel read (fan-out on read) | Small groups (max ~500 members, WeChat approach) | Very large groups where storage cost of per-recipient copy is prohibitive |
| Stateless vs stateful | Separate stateless (HTTP) and stateful (WebSocket) services | All WebSocket | Clear separation of concerns; stateless services easy to scale independently (recommended) | Extremely simple system with few features |

## RED FLAGS
| Flag | Severity | Why It's Wrong | What to Do Instead |
|------|----------|----------------|-------------------|
| Using polling for message delivery in production | High | Wastes server resources; most responses are empty; high latency | Use WebSocket for bidirectional real-time communication |
| Single server design without acknowledging scaling needs | High | Single point of failure; interviewer expects distributed thinking | Start simple but immediately discuss multi-server design with service discovery |
| Storing all chat history in relational DB at scale | High | Relational DBs don't handle long-tail chat data well; indexes grow large; random access expensive | Use key-value store (HBase, Cassandra) for chat messages |
| Using created_at for message ordering | Medium | Two messages can have the same timestamp | Use unique, sortable message_id for ordering |
| Marking user offline on every TCP disconnect | Medium | Causes presence flapping in unreliable networks (tunnels, elevators) | Use heartbeat mechanism with timeout threshold |
| Broadcasting presence to 100K-member groups | High | Each status change = 100K events; does not scale | Fetch presence on demand for large groups |
| No service discovery for chat server assignment | Medium | Users randomly assigned to servers; no geo-awareness or load balancing | Use Zookeeper or equivalent for intelligent server assignment |
| No push notification for offline users | Medium | Offline users never learn about new messages | Integrate third-party push notification (APNs, FCM) |

## COMMON MISTAKES
| Mistake | Why People Make It | Reality |
|---------|-------------------|---------|
| Designing group chat when interviewer means 1:1 (or vice versa) | Assumptions about scope | Always clarify: 1:1, group, or both? The architectures differ significantly |
| Putting everything on a single server | Seems simpler to explain | Single server = single point of failure; interviewers expect distributed design discussion |
| Using HTTP for receiving messages | HTTP is the default web protocol | HTTP is client-initiated; cannot push from server to client without polling/long-polling/WebSocket |
| Ignoring the data layer choice | Focus on application logic only | Storage is critical: KV store for chat history, relational DB for generic data |
| Not discussing message ID generation | Seems trivial | Message ordering is fundamental; auto_increment doesn't work in NoSQL; need a strategy |
| Treating presence as a simple boolean toggle | Seems straightforward | Intermittent disconnects cause flapping; heartbeat mechanism is essential |
| Using same presence fanout strategy for all group sizes | One-size-fits-all thinking | Pub-sub works for small groups but breaks at 100K members; need on-demand fetch for large groups |

## SCALING TRIGGERS
| Current State | Bottleneck Signal | Add This | Result |
|---------------|-------------------|----------|--------|
| Single chat server | Single point of failure; cannot handle all connections | Multiple chat servers + service discovery (Zookeeper) | Horizontal scaling; geo-aware assignment; fault tolerance |
| Single KV store | Storage/throughput limits on chat history | Replicated/sharded KV store cluster | Higher throughput; fault tolerance; more storage |
| No push notifications | Offline users miss messages until next login | Push notification servers (APNs/FCM) | Offline users notified immediately |
| Naive presence (connect/disconnect) | Presence flapping in unreliable networks | Heartbeat mechanism with timeout | Stable online/offline indicators |
| Pub-sub presence for large groups | 100K events per status change | On-demand presence fetch | Presence scales for large groups |
| Single message queue | Queue becomes bottleneck for high-traffic users | Per-recipient message sync queue | Each recipient independently reads from own inbox |
| 1M concurrent connections on one server (~10GB RAM) | Memory pressure; connection limits | Add more chat servers; use service discovery for load distribution | Distribute connections across servers |

## FAILURE MODE ANALYSIS
| What Fails | Cascade Effect | Detection | Recovery |
|------------|---------------|-----------|----------|
| Chat server goes down | All WebSocket connections on that server lost; users cannot send/receive | Service discovery detects server unavailability; heartbeat failures | Users reconnect; service discovery assigns new chat server; undelivered messages retrieved from KV store |
| KV store node fails | Chat history reads/writes to that partition fail | Replication lag alerts; read/write error rates spike | Failover to replica; re-replicate data to new node |
| Presence server fails | Online status not updated; stale presence indicators | Heartbeat processing stops; status updates stale | Restart presence server; users re-establish heartbeat; statuses refresh |
| Push notification service fails | Offline users not notified of new messages | Delivery receipt tracking; notification failure rate monitoring | Retry notifications; messages still stored in KV store for retrieval on next login |
| Service discovery (Zookeeper) fails | New users cannot be assigned to chat servers; existing connections unaffected | Zookeeper health checks; new connection failure rate | Zookeeper ensemble quorum recovery; cache last-known server assignments |
| ID generator fails | Cannot assign message_ids; messages cannot be ordered or stored | Message send failures; error rate monitoring | Redundant ID generators; pre-allocated ID ranges |
| Message sync queue full | New messages for that recipient dropped or delayed | Queue depth monitoring; consumer lag alerts | Scale queue; increase consumer throughput |

## ESTIMATION TEMPLATE
| Metric | Assumption | Calculation | Result |
|--------|-----------|-------------|--------|
| DAU | Given | -- | 50 million |
| Concurrent users | ~2% of DAU online at any time | 50M * 0.02 | ~1 million |
| Memory for connections | 10K per WebSocket connection | 1M * 10KB | ~10 GB (fits on one modern server, but single point of failure) |
| Messages per day | ~40 messages/user/day avg | 50M * 40 | 2 billion messages/day |
| Message storage per day | Avg message ~100 bytes | 2B * 100 bytes | ~200 GB/day |
| Message storage per year | 200 GB/day * 365 | -- | ~73 TB/year |
| Group chat fanout | 100 members max, avg 50 | 1 message = 50 copies | 50x storage amplification per group message |

## TERMINOLOGY
| Term | Definition |
|------|-----------|
| WebSocket | A bidirectional, persistent communication protocol initiated by the client via HTTP upgrade; allows server to push data to client |
| Polling | Client periodically asks server if there are new messages; simple but wasteful |
| Long Polling | Client holds connection open until server has new data or timeout; reduces empty responses vs. polling |
| Service Discovery | A system (e.g., Zookeeper) that registers available servers and recommends the best one for a client based on geo/capacity |
| Message Sync Queue | A per-recipient queue (inbox) that collects messages from all senders for that recipient |
| cur_max_message_id | A per-device variable tracking the latest message ID seen on that device; used for multi-device synchronization |
| Presence Server | A server responsible for managing online/offline status of users and communicating status via WebSocket |
| Heartbeat | A periodic signal sent by the client to the presence server to indicate the client is still online |
| Fanout | The process of distributing a message or event to multiple recipients (e.g., presence status change to all friends) |
| Stateless Service | A service that does not maintain client connection state (e.g., API server for login/signup); horizontally scalable behind load balancer |
| Stateful Service | A service that maintains persistent client connections (e.g., chat server with WebSocket); requires service discovery for routing |
| Key-Value Store | A NoSQL database optimized for simple key-based lookups with horizontal scaling (e.g., HBase, Cassandra) |
| Channel | A group or conversation context; channel_id is used as partition key in group message tables |

## RATIONALIZATION COUNTERS
| Excuse | Reality |
|--------|---------|
| "We can just use HTTP polling for simplicity" | Polling wastes massive server resources at scale (50M DAU) and introduces unacceptable latency for a chat app |
| "A single server can handle 1M connections" | Technically possible (~10GB RAM), but single point of failure is a deal breaker; always design for multiple servers |
| "We can use a relational database for everything" | Relational DBs don't handle the long-tail access pattern and massive write volume of chat history; KV stores are proven at Facebook/Discord scale |
| "created_at timestamp is fine for message ordering" | Two messages can have identical timestamps; you need a unique, sortable message_id |
| "We can just mark users offline when they disconnect" | Intermittent network issues (tunnels, elevators) cause constant online/offline flapping; heartbeat mechanism is essential |
| "Presence fanout is simple -- just broadcast to everyone" | Works for small groups, but a 100K-member group generates 100K events per status change; need on-demand fetch for large groups |
| "We don't need push notifications" | Without push notifications, offline users have no idea they received messages until they manually open the app |
| "Message IDs can just be auto-incremented" | NoSQL databases (recommended for chat) typically don't support auto_increment; need Snowflake or local sequence generators |

## SKILL CHAIN

### TRIGGERS (When to invoke this chapter's knowledge)
Invoke this when:
- [ ] User asks about designing a chat system, instant messaging app, or real-time messaging platform
- [ ] User asks about WebSocket vs polling vs long polling
- [ ] User asks about online presence / online status indicators
- [ ] User asks about message synchronization across multiple devices
- [ ] User asks about designing a system like Facebook Messenger, WhatsApp, WeChat, Slack, or Discord
- [ ] System design includes real-time 1:1 or group messaging as a core feature
- [ ] Review reveals a messaging system using HTTP polling instead of WebSocket
- [ ] Review reveals chat history stored only in a relational database

### PRODUCES (What state exists after applying)
After applying this:
- State: Complete chat system architecture with stateless services (HTTP), stateful chat service (WebSocket), service discovery, presence system, message sync queues, KV store for messages, and push notification integration
- Artifacts: Component map, data models (1:1 message table, group message table), message flow diagrams for 1:1 and group chat, presence flow (login/logout/disconnect/heartbeat/fanout), multi-device sync mechanism, API endpoints

### NEXT CAPABILITY NEEDED
| If | Then Need | Because |
|----|-----------|---------|
| Need to design the push notification system in detail | Chapter 10: Design a Notification System | Push notification is a third-party integration critical for offline message delivery |
| Need to generate globally unique, time-sortable IDs | Chapter 7: Design a Unique ID Generator in Distributed Systems | Message_id generation at scale requires Snowflake or similar |
| Need to handle media attachments (photos, videos) | Blob/object storage design | Chat may extend beyond text to support file sharing |
| Need end-to-end encryption | Encryption/security design patterns | E2E encryption is a common follow-up requirement |
| Need to scale the data layer further | Database sharding and replication patterns | KV store cluster management at massive scale |

## CSO KEYWORDS
chat system, instant messaging, real-time messaging, WebSocket, polling, long polling, presence, online status, heartbeat, message sync, group chat, 1:1 chat, one-on-one chat, message queue, inbox, fanout, service discovery, Zookeeper, key-value store, HBase, Cassandra, push notification, message ID, Snowflake, cur_max_message_id, multi-device sync, stateful service, stateless service, persistent connection, bidirectional communication, chat server, presence server, Facebook Messenger, WhatsApp, WeChat, Discord, Slack
