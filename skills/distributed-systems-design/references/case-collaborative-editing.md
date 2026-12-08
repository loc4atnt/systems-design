# Case: Real-Time Collaborative Editing

Several people editing the same document, spreadsheet, whiteboard, or design canvas at once, seeing each other's changes and cursors within a fraction of a second, and never losing work to a conflict. Covers the merge model (OT, CRDT, or something simpler), routing editors to one owner per document, persistence, presence, offline catch-up, undo, permissions, and very large audiences.

**Contents:** When this applies · Scope questions · Scale sketch · Architecture · Key decisions · Deep dives (choosing a merge model, routing and single writer, persistence and history, reconnect offline and undo, presence audiences and permissions) · Failure modes · Review checklist · Related

---

## When this applies

Use it when two or more users can change the same object concurrently and the product promises that both changes survive, live, without a "someone else edited this" dialog.

**The smaller version.** Most "collaboration" is records and forms edited now and then by a few people. Optimistic versioning (a version column, reject the stale write with 409, show the user a diff to resolve) or field-level last-writer-wins is enough and costs a day to build. When you do need live co-editing of text or a canvas, a single Node.js (or similar) process running an off-the-shelf CRDT library (Yjs with a provider such as Hocuspocus or y-websocket, or Automerge) and saving snapshots to PostgreSQL or a bucket comfortably serves a few thousand concurrently open documents. Move to a fleet only when one process is measurably not enough. The parts below on persistence as updates plus snapshots, presence on a separate channel, reconnect, per-user undo, permission changes, and comments as separate data apply at any size. Routing, failover, and fan-out tiers are fleet concerns.

## Scope questions that change the design

1. What is being edited: plain text, rich text, structured data (spreadsheet cells, JSON), or a canvas of objects? Rich text and trees are much harder than flat maps.
2. How many concurrent editors per document, typically and at worst? How many viewers?
3. Is offline editing required (hours or days disconnected, then merge), or only brief network blips?
4. Does the server need to validate or reject edits (schema rules, per-section permissions), or is any merged result acceptable?
5. What history is needed: undo only, named versions, full replay, audit of who changed what?
6. Are there comments, suggestions (tracked changes), or approvals?
7. Data residency or end-to-end encryption? E2E rules out server-side merging and validation.

## Scale sketch

Assume 2 million daily users, 5 percent editing at peak: 100,000 concurrent editors across 40,000 open documents, plus 200,000 viewers.

- Edit traffic: clients batch keystrokes every 50 to 200 ms. An active editor averages about 2 update messages per second. Inbound: 100,000 x 2 = 200,000 messages per second.
- Fan-out: average 1.5 other editors per document gives 300,000 outbound edit messages per second, plus updates to viewers.
- Presence: cursors and selections change on every mouse move. Throttled to 4 per second per user, that is 400,000 messages per second, more than the edits. This is why presence gets its own coalescing, unpersisted channel.
- Connections: 300,000 WebSockets. At roughly 50,000 per gateway node (memory and file-descriptor bound, highly implementation-dependent), about 6 nodes, or 10 with headroom for a node loss and reconnect storms.
- Document memory: 40,000 open documents x about 1 MB of in-memory state each = 40 GB, spread across document servers.
- Storage: 200,000 updates per second x 200 bytes = 40 MB/s, about 3.5 TB a day if every update were kept forever. Snapshots and compaction keep this manageable: keep fine-grained updates for days or weeks, then only periodic versions.
- One viral document with 5,000 viewers and 20 updates per second would mean 100,000 messages per second from one owner. Coalescing viewer updates to twice a second drops it to 10,000.

## Architecture

```
Clients (local doc state, pending-op queue, offline store)
   │ WebSocket (edits)          │ WebSocket / pub-sub (presence)
   ▼                            ▼
Connection gateways ──lookup──> Routing table or hash ring (doc_id -> owner, lease, epoch)
   │
   ▼
Document servers: one actor per open document (the single writer)
   │   ├── orders / merges updates, checks permissions, acks, broadcasts to editors
   │   └── coalesced broadcast ──> viewer fan-out tier
   ▼
Update log (per doc, conditional append by epoch) ──> Snapshotter / compactor ──> Snapshot store
   │
   └──> Change events ──> search indexing, notifications, activity feed
Metadata DB: documents, permissions, comments, suggestions, named versions
```

| Component | Role | Notes |
|---|---|---|
| Client | Applies local edits instantly, keeps unacknowledged updates, merges remote ones | Optimistic UI is mandatory; waiting for the server on each keystroke feels broken |
| Connection gateway | Terminates WebSockets, authenticates, forwards to the document owner | Stateless apart from connections. Drains gracefully on deploy |
| Routing | Maps each document to exactly one owning server | Consistent hashing or a directory with leases and an epoch (fencing token) |
| Document actor | Single writer for one document: orders or merges, validates, persists, broadcasts | The scaling unit. One document is bounded by one actor's throughput |
| Update log | Durable append-only record of accepted updates per document | Conditional append on epoch and sequence rejects a stale owner |
| Snapshotter | Periodically writes full state and truncates or compacts the log | Load time is snapshot read plus replay of the tail |
| Presence channel | Cursors, selections, who is here | Ephemeral, lossy, throttled; never written to the log |
| Metadata DB | Permissions, comments, suggestions, versions | Separate from document content and its merge rules |

## Key decisions

| Decision | Options | Choose |
|---|---|---|
| Merge model | Optimistic versioning / LWW vs. locking vs. OT vs. CRDT | The simplest that meets the product. See the deep dive |
| Authority | Server-authoritative ordering vs. peer merge with server as relay and store | Server-authoritative when edits need validation or per-op permissions. CRDT relay when offline and peer merge matter |
| Routing | Consistent hash ring vs. directory (routing table) with leases | Directory with leases when you need controlled placement and live migration. Hash ring when simplicity matters and rebalancing churn is acceptable |
| Transport | WebSocket vs. SSE plus POST vs. WebRTC peer-to-peer | WebSocket. Peer-to-peer only for small sessions where a server copy is not needed |
| Persistence | Full document per save vs. update log plus snapshots | Update log plus snapshots |
| Granularity | One actor per document vs. per sub-document (page, sheet, frame) | Per document, splitting very large documents into independently owned parts |
| Comments and suggestions | Inside the document model vs. separate records anchored to positions | Separate records with stable anchors (CRDT item IDs or relative positions) |

## Deep dives

### Choosing a merge model

Start from the cheapest option that keeps users' work safe.

- **Optimistic versioning.** Every save carries the version it was based on; a stale save is rejected and the user resolves it. Right for records, settings, and documents with rare overlap.
- **Field-level last-writer-wins.** Merge per field or per object property; the latest write to a given property wins. Many canvas and design tools work this way: two people moving different shapes never conflict, and two people dragging the same shape converge on one position. Cheap, and server-authoritative ordering makes it deterministic.
- **Locking.** Lock a section, cell, or object while someone edits it. Simple and predictable for forms and structured content. Needs lease expiry so a closed laptop does not hold a lock forever.
- **Operational transformation (OT).** Clients send operations against a known revision; the server orders them and transforms each against concurrent ones before applying and broadcasting. Requires a central server per document. Mature for plain and rich text. Transformation functions for every pair of operation types are hard to get right, especially for trees and tables. The server is the authority, so validation and per-operation permission checks are natural. Long offline sessions are possible but costly to transform back in.
- **CRDTs.** Every element gets a unique ID, and merges are commutative, so any replica can merge in any order and converge. Works offline and peer-to-peer; the server becomes a relay and store, though it can still impose order. Costs: per-element metadata and tombstones for deleted content, which can make state several times larger than the visible text for heavily edited documents (modern libraries compress this well); harder server-side validation, because every merged state is "valid" by construction even when it breaks application invariants; and, in some algorithms, interleaving of concurrent inserts.
- **Choose when.** Records with rare overlap: optimistic versioning. Canvases and object graphs: LWW per property with server ordering. Text with always-online users and strict server control: OT or a CRDT used with a server as the single writer. Offline-first, local-first, or peer-to-peer: CRDT. In 2026 the practical default for new text editors is a mature CRDT library rather than a home-grown OT implementation.

### Routing and single writer per document

All editors of a document must reach the same owner, or ordering and fan-out break.

- Look up `doc_id -> owner` from a directory (Redis, etcd, or the database) or compute it with consistent hashing. Gateways cache the mapping and follow a redirect if it is stale.
- The owner holds a lease with an epoch number. Every append to the update log is conditional on that epoch (and the expected next sequence). A paused or partitioned old owner cannot write after a new owner takes over: its appends fail and it shuts the document down.
- Failover: the lease expires (seconds), a new owner loads snapshot plus tail, and clients reconnect and resend unacknowledged updates. Updates carry `(client_id, client_seq)` or CRDT IDs, so resends are idempotent.
- Unload idle documents after minutes without connections, after a final snapshot. Memory is spent only on open documents.
- One actor bounds one document's throughput. If a single document needs more, split it into sub-documents (pages, sheets, frames) with separate owners and a thin parent index.
- Deploys: drain a server by migrating its documents (snapshot, hand over the lease, redirect clients) rather than killing connections all at once.

### Persistence, snapshots, and history

- Persist each accepted update to the log before acknowledging it to the sender. Broadcast can happen in parallel, but an acknowledged update must survive a crash.
- Snapshot every N updates or M seconds, and on unload. Loading cost is snapshot size plus tail replay, so cap the tail.
- Compaction: after a snapshot, older updates can be merged or dropped according to the history policy. Keep fine-grained updates for a window (for "who typed this", version scrubbing), then keep only periodic or named versions.
- CRDT tombstones and history grow without bound in long-lived documents. Plan periodic garbage collection of deleted content where the library supports it, accepting that very old offline clients may then need a full resync.
- Store large embedded assets (images, files) in object storage and reference them by ID. Never inline them into the document state.
- Export change events (debounced, e.g. once the document has been quiet for a few seconds) to search indexing and notifications. Do not reindex on every keystroke.

### Reconnect, offline, and undo

- On reconnect the client sends its state vector or last acknowledged revision; the server returns only what it missed, plus the client's unacknowledged updates are resent. Fall back to a full snapshot when the gap is too large or history has been compacted past it.
- Offline: persist local updates in the browser's IndexedDB or the device's store. On return, merge (CRDT) or transform against everything that happened meanwhile (OT). Show the user that they are offline and what is pending.
- Reconnect storms after a gateway restart: jittered backoff on clients, and rate-limited document loading on servers.
- **Undo is per user.** Ctrl+Z undoes my last change, not my colleague's. Track the origin of each update; undo applies the inverse of my change, transformed or merged against everything since. If someone else has since deleted the text I typed, my undo may legitimately do nothing. Group undo steps by pause in typing, not per keystroke.
- Undo stacks are usually client-local and lost on reload. Version history covers the longer-term "restore" need.

### Presence, large audiences, permissions, and comments

- **Presence** is ephemeral: who is here, cursors, selections. Send it on a separate channel or message type, throttle it (a few updates per second), drop stale updates, and expire users who stop sending heartbeats. Never persist it or put it through the merge model.
- **Large audiences.** Editors get every update in real time. Viewers beyond a threshold (hundreds) receive coalesced updates (every 0.5 to 2 seconds) or periodic snapshots through a broadcast tier or CDN-backed pub/sub. Cap the number of simultaneous editors per document and show a clear message when it is reached.
- **Permission changes mid-session.** The owner checks the sender's current role on every incoming update, not only at connect. On revoke, push a permission event, downgrade the connection to read-only or close it, and reject further updates. Offline edits from a user who lost access are rejected on sync, and that client must be reset to the server state. Content already delivered to a device cannot be recalled.
- **Comments and suggestions** live outside the document state as separate records with anchors that survive edits (CRDT item IDs or relative positions). Their own lifecycle (resolve, reply, notify, permissions to comment but not edit) does not belong in the merge model. Suggestions (tracked changes) are proposed updates stored separately until accepted.

## Failure modes

| What fails | Effect | Mitigation |
|---|---|---|
| Two servers own one document | Divergent histories, lost edits | Lease with epoch, conditional appends that reject the stale owner |
| Document server crash | Editors disconnected briefly | Persist before ack, fast lease expiry, reload from snapshot plus tail, client resend |
| Gateway restart | Reconnect storm | Graceful drain, jittered client backoff, rate-limited document loads |
| Long offline client returns | Large merge, possibly past compaction | State-vector sync, full resync fallback, warn on very old offline edits |
| Unbounded history or tombstones | Slow loads, large memory | Snapshots, compaction policy, periodic GC of deleted content |
| Viral document | One actor saturated by fan-out | Viewer tier with coalesced broadcasts, editor cap, sub-document split |
| Presence flood | Bandwidth and CPU spent on cursors | Throttle, coalesce, separate channel, drop when overloaded |
| Revoked user keeps editing | Unauthorised changes | Per-update permission check, push revoke, reject offline edits on sync |
| Merge bug or bad client | Corrupt document for everyone | Server-side validation where possible, version history, restore to earlier snapshot |

## Review checklist

- [ ] The merge model is justified against simpler options (versioning, LWW, locking), not chosen by default.
- [ ] Every document has exactly one owner at a time, enforced by a lease with an epoch on log appends.
- [ ] Updates are persisted before acknowledgement, and resends are idempotent.
- [ ] Persistence is update log plus snapshots, with a stated compaction and history policy.
- [ ] Presence runs on a separate, throttled, unpersisted channel.
- [ ] Reconnect sends only missing updates, with a full-resync fallback and jittered backoff.
- [ ] Undo is per user and grouped sensibly.
- [ ] Permissions are checked per update, and revocation takes effect mid-session.
- [ ] Viewers beyond a threshold get coalesced updates, and editor count per document is capped.
- [ ] Comments and suggestions are separate records with anchors that survive edits.
- [ ] Large assets are stored outside the document state.

**Red flags:** saving the whole document on every keystroke; multiple servers accepting edits for one document without fencing; a home-grown OT implementation for rich text when a mature library exists; cursors written to the database; permissions checked only at connect; global undo; comments embedded in the text model; a CRDT fleet built for a form that two people edit once a week.

## Related

- `chapter-12-design-chat-system.md`: WebSocket gateways, presence, and fan-out.
- `chapter-15-design-google-drive.md`: file storage, sync, and sharing permissions.
- `chapter-05-design-consistent-hashing.md`: mapping documents to owners.
- `patterns-coordination.md`: leases, fencing tokens, and leader election.
- `patterns-data-consistency.md`: optimistic concurrency and conflict resolution.
- `case-object-storage.md`: snapshots and embedded assets.
