# Patterns: Coordination Between Nodes

How nodes agree on who is leader, who owns what, what order things happened in, and which node may write. Coordination is the most expensive and most error-prone thing a distributed system does: it costs round trips on every operation, it stops progress when a majority is unreachable, and hand-written versions are almost always wrong in some failure case. The first move is to design it away. A single database already coordinates for you: row locks, unique constraints, sequences, and transactions are coordination primitives that are fast and correct, and inside one database transaction nearly everything in this file is unnecessary. Reach for the patterns below when several processes or machines must agree without a shared database, and then use a proven implementation rather than building one.

**Contents:** Pick by symptom · Avoiding coordination · Agreement (consensus, leader election, leases, distributed locks and fencing, advisory locks) · Membership (failure detection, split brain) · Time and order (clocks, ID generation, sequencer) · Routing (service discovery and config, sharding metadata and rebalancing) · Related

---

## Pick by symptom

| Symptom or requirement | Pattern | Section |
|---|---|---|
| Several instances run the same scheduled job | Leader election, or a DB lock / unique run row | Leader election, Advisory locks |
| Exactly one process must own a partition or shard at a time | Leases with fencing tokens | Leases, Fencing |
| "We use a Redis lock with a TTL" for correctness | Fencing tokens, or a consensus store | Distributed locks |
| Need a small, strongly consistent store for config, membership, leadership | etcd / ZooKeeper / Consul (consensus) | Consensus |
| Two nodes both think they are primary | Quorum, witness, fencing of the old primary | Split brain |
| Nodes flagged dead while merely slow; flapping | Tuned failure detection, suspicion before eviction | Failure detection |
| Events from different machines sort in the wrong order | Logical or hybrid clocks, not wall time | Clocks |
| Need unique, sortable IDs without a central counter | UUIDv7 / ULID or Snowflake-style | ID generation |
| Strict total order of operations at high rate (orders, bids) | Single-threaded sequencer | Sequencer |
| Clients need to find healthy instances; config must reach every node | Service discovery, config distribution | Discovery and config |
| Keys must move between shards without downtime | Routing table with versioned ownership | Sharding metadata |
| Coordination is the bottleneck | Partition ownership, commutative ops, escrow | Avoiding coordination |

---

## Avoiding coordination

### Design coordination away
**Problem.** Every agreement step costs latency and availability. Most designs coordinate far more than their invariants require.
**How it works.** Ask, per operation, whether the invariant really needs agreement:
- Partition ownership / single writer: route all writes for a key to one owner (a Kafka partition, a shard, an actor). The owner applies them in order locally with no cross-node agreement. Coordination happens only when ownership changes.
- Idempotence: make repeats harmless, and many "only once" coordination problems become "at least once", which needs none.
- Commutative operations: increments, set unions, and appends that can be applied in any order converge without ordering (CRDTs, see `patterns-data-consistency.md`).
- Escrow: split a global limit (stock of 1000, a rate limit) into per-node allowances that each node spends locally, rebalancing occasionally.
- Accept and reconcile: allow rare violations (overbooking by one) and correct them after, when the cost of an apology is lower than the cost of coordination.

Cheapest mechanism that holds the invariant, in rough order of cost:

| Invariant | Cheapest mechanism |
|---|---|
| Counter, like, view count | Commutative increments, merged later; no coordination |
| Each message processed once | At-least-once plus idempotent consumer |
| Unique username, one active subscription per user | Unique constraint in one database |
| Balance never negative, stock never oversold | Conditional update or row lock in one database; escrow if partitioned |
| One scheduler or partition owner at a time | Lease from a consensus store, with fencing |
| Strict global order across many writers | Single sequencer per domain, or a consensus log |
| Cross-region linearizable writes | Distributed SQL or consensus across regions; pays inter-region RTT per write |

**Review check.** Which invariant forces this coordination, and can a single owner or a commutative design satisfy it instead?

---

## Agreement

### Consensus (Raft, Paxos) in plain terms
**Problem.** Several replicas must agree on a sequence of decisions (who is leader, what the next log entry is) even when some crash or messages are lost.
**How it works.** A cluster of N nodes elects a leader. The leader appends each command to a replicated log and considers it committed once a majority (quorum) has persisted it. Any two majorities overlap, so a new leader always has every committed entry. A node that cannot reach a majority cannot commit anything.
- Sizes: 3 nodes tolerate 1 failure, 5 tolerate 2. Even sizes add cost without adding tolerance (4 tolerates 1, like 3). Spread nodes across failure domains (zones).
- Cost: every write is a round trip to a majority plus a durable disk write. Across regions, that is inter-region RTT on every write. Throughput is bounded by the leader.
- Use it through a product: etcd, ZooKeeper, or Consul for coordination data, or a database that embeds consensus (distributed SQL, Kafka with KRaft). Never implement Raft or Paxos yourself for production; the published algorithms are short and the failure cases are not.
**Use when.** You need a small amount of strongly consistent metadata: leadership, membership, configuration, shard maps, locks.
**Avoid when.** Storing bulk application data in a coordination store. Keep it to metadata (small values, low write rate).
**What clients see.** Writes are linearizable. Reads are only linearizable if they go through the leader with a quorum check: etcd does this by default and offers cheaper serializable (possibly stale) reads as an option; ZooKeeper serves reads from the local server, which may lag, unless the client issues `sync` first. Watches deliver changes in order but can be missed across reconnects, so clients re-read state after reconnecting.
**Pitfalls.** Two-node clusters (losing either stops progress). All replicas in one zone. Slow disks causing leader churn. Treating a consensus store as a general database or queue. Thousands of clients each holding watches and leases without testing the store under that load.
**Review check.** Which store provides consensus here, how many nodes, in which failure domains?

### Leader election
**Problem.** Exactly one instance should do something (run the scheduler, own a partition, accept writes for a shard).
**How it works.** Candidates try to create a key in a consensus store bound to a lease (etcd lease, ZooKeeper ephemeral node, Consul session). The winner is leader while it keeps renewing; others watch the key and retry when it disappears. Kubernetes controllers do this with Lease objects. The election also yields a monotonically increasing term or revision number; use it as a fencing token.
```
loop:
  lease = store.grant(ttl=10s)
  if store.create_if_absent("/svc/scheduler/leader", my_id, lease):   # returns revision R
     keep renewing lease in background; on renewal failure → stop work immediately
     do work, passing R as fencing token to every protected write
  else:
     watch "/svc/scheduler/leader" until deleted, then retry
```
**Use when.** Singleton work across a replicated service. **Avoid when.** A database row lock or a unique "job run" row would do (see Advisory locks); many jobs need "at most one per period", not a long-lived leader.
**Pitfalls.** The old leader keeps acting after a pause because it has not noticed it lost leadership. Leader does work without checking it is still leader before side effects. No fencing, so a deposed leader's late writes land.
**Review check.** What stops a deposed leader's in-flight writes from taking effect?

### Leases and clock drift
**Problem.** Ownership must expire if the owner dies, without waiting forever for a dead node.
**How it works.** A lease grants ownership for a duration (say 10 s). The holder renews well before expiry (for example every 3 s). If it cannot renew, it must stop acting before the issuer considers the lease expired. Durations are measured with monotonic clocks on each side, so what matters is bounded clock rate drift and bounded pauses, not synchronised wall clocks. The holder subtracts a safety margin for drift and network delay.
- Example: lease 10 s, renew every 3 s. The holder measures from when it sent the request (not when the reply arrived) and stops acting at about 8 s without a successful renewal. The issuer grants the lease to someone else only after 10 s plus its own margin.
- Choosing the duration: short leases fail over fast but renew often and are sensitive to pauses and network blips; long leases mean a longer outage when the holder dies. A few seconds to tens of seconds is typical.
**Pitfalls.** A GC pause, VM freeze, or stalled disk longer than the lease: the holder wakes up believing it still owns the lease. Measuring the lease with wall-clock time that can jump. Leases cannot protect a resource on their own for these reasons; pair them with fencing.
**Review check.** If the lease holder freezes for 30 s and then resumes, what happens?

### Distributed locks and fencing tokens
**Problem.** "Acquire lock, do work, release" across machines. A lock with a TTL in Redis or a database is not safe on its own: process A acquires, pauses (GC, swap, VM migration), the TTL expires, B acquires and writes, then A wakes and writes too. A clock jump on a lock server can expire a lock early in the same way.
**How it works.** Fencing tokens: each grant of the lock returns a number that strictly increases (etcd revision, ZooKeeper zxid, a database sequence). The client sends the token with every write to the protected resource. The resource remembers the highest token seen and rejects anything lower.
```
A: lock → token 33 ... pauses ...
B: lock → token 34 → write(token=34) accepted, storage records 34
A: resumes → write(token=33) rejected (33 < 34)
```
The protected resource must check the token, which usually means a conditional write (`UPDATE ... WHERE fence_token < ?`) or storage that supports it.
**Efficiency vs correctness.** Decide which you need.
- Efficiency lock: avoids duplicate work (two workers rendering the same thumbnail). An occasional double is harmless. A simple TTL lock in Redis or a database is fine.
- Correctness lock: a double would corrupt data or move money twice. Use a consensus-backed lock with fencing, or better, make the operation idempotent or enforce it with a database constraint so no lock is needed.
**Pitfalls.** Multi-node Redis lock algorithms used for correctness without fencing. Releasing a lock you no longer hold (always release by token or owner ID). Holding a lock across a long external call. Incrementing the token on every lease renewal instead of only when ownership changes, which makes the owner's own in-flight writes fail. Checking the token in a separate read before the write: the check and the write must be one atomic step (the same conditional statement, or the ownership row locked with `FOR SHARE` in the same transaction), otherwise a takeover can slip between them.
**Review check.** Is this lock for efficiency or correctness? If correctness, where is the fencing token checked?

### Database advisory locks: the simple option
**Problem.** Many teams need a distributed lock only because several app instances share one database.
**How it works.** Use the database: PostgreSQL `pg_try_advisory_xact_lock(key)` (released at transaction end) or `pg_advisory_lock` (session scope); MySQL `GET_LOCK(name, timeout)`; or a `SELECT ... FOR UPDATE SKIP LOCKED` row per job; or a unique row per `(job, period)` to guarantee one run. The database is already the coordination point, so no new system is added. Writes that go to the same database inside the same transaction as the lock are protected without fencing.
```sql
-- one worker claims each job; others skip locked rows instead of waiting
BEGIN;
SELECT id, payload FROM jobs
 WHERE status = 'ready' ORDER BY id LIMIT 10
 FOR UPDATE SKIP LOCKED;
-- process, then
UPDATE jobs SET status = 'done' WHERE id = ANY(:claimed_ids);
COMMIT;
```
For long-running work, claim with a `claimed_until` timestamp and a short transaction instead of holding the transaction open; then the claim behaves like a lease and needs the same care.
**Pitfalls.** Session-level advisory locks with a transaction-mode connection pooler (the lock stays on a pooled connection or moves between clients). Lock keys colliding across features (namespace them). Effects outside the database still need idempotence.
**Review check.** Does the lock protect work in the same database transaction, and is the pooler mode compatible?

---

## Membership

### Membership and failure detection
**Problem.** Nodes need to know which peers are alive. A crashed node, a slow node, and a network problem look identical from outside.
**How it works.** Nodes send heartbeats (or are probed); a node missing heartbeats for a timeout is suspected. Adaptive detectors such as phi-accrual compute a suspicion level from the observed distribution of heartbeat arrival times instead of a fixed timeout, so they adjust to normal jitter. Gossip spreads membership in large clusters; SWIM-style protocols add indirect probing (ask other nodes to probe the suspect) to cut false positives. See heartbeat and gossip in `techniques.md`.
**Why it is always a guess.** In an asynchronous network you cannot distinguish dead from slow. Every detector trades detection time against false positives. Short timeouts cause flapping and needless failovers; long ones extend outages.
**Tuning.** Set the timeout to several heartbeat intervals, not one. Separate "suspect" (stop routing new work) from "dead" (reassign ownership, re-replicate data), with a longer delay for the expensive action. Rate-limit automated evictions so a network event cannot evict half the cluster at once.
**Pitfalls.** Evicting a node on a single missed heartbeat. Failover actions that are more expensive than the outage they respond to (rebalancing terabytes because of a 5 s network blip). Treating "suspected dead" as "safe to take over" without fencing.
**Review check.** What happens if a node is declared dead but is actually still running and serving?

### Split brain, quorum, and witnesses
**Problem.** A partition splits a cluster and both sides keep accepting writes, producing divergent data that is painful to merge.
**How it works.** Only a side holding a majority may act. With two data centres, add a third-site witness (a small node that only votes) so one side can win. When failing over a primary, fence the old one: revoke its lease, block it at the network or storage layer, or rely on fencing tokens downstream. Database failover managers (for example Patroni for PostgreSQL, which uses etcd or similar) implement this pattern.
**Pitfalls.** Two-site clusters with automatic failover and no witness. Failover scripts that promote a replica without ensuring the old primary has stopped. Clients caching the old primary's address.
**Review check.** During a partition between the two sites, which side accepts writes, and how is the other stopped?

---

## Time and order

### Clocks and ordering
**Problem.** Ordering events across machines by wall-clock timestamp is wrong whenever clocks differ, and they always do.
**How it works.**
- Wall clock vs monotonic: wall time can jump backward or forward (NTP step, manual change, VM migration, leap-second handling). Use the monotonic clock for durations and timeouts; use wall time only for display and coarse ordering.
- NTP skew: a healthy NTP setup typically keeps machines within a few milliseconds of each other; misconfigured or overloaded hosts drift much further. Some clouds offer tighter sync and report error bounds.
- Lamport clocks: a counter incremented on each event and bumped to `max(local, received) + 1` on each message. Gives an order consistent with causality, but cannot tell concurrent from ordered.
- Vector clocks: detect concurrency exactly, at the cost of size per node (see `techniques.md`).
- Hybrid logical clocks (HLC): a physical timestamp plus a logical counter. Stays close to wall time, respects causality, fits in 64 bits. Used by several distributed SQL databases (CockroachDB, YugabyteDB).
```
on local event or send:  l' = max(l, physical_now); c = (l' == l) ? c + 1 : 0; l = l'
on receive (lm, cm):     l' = max(l, lm, physical_now)
                         c  = (l'==l && l'==lm) ? max(c, cm) + 1 : (l'==l) ? c + 1 : (l'==lm) ? cm + 1 : 0
                         l  = l'
timestamp = (l, c), compared lexicographically
```
- Bounded uncertainty (TrueTime-style): the clock API returns an interval guaranteed to contain true time. A transaction waits out the uncertainty before committing, which gives externally consistent order. Needs special time infrastructure (GPS, atomic clocks, or a cloud service that exposes error bounds).
**Pitfalls.** Last-writer-wins on wall clocks across nodes. Expiry, lease, or rate-limit logic using wall time. Assuming timestamps from different services are comparable to the millisecond.
**Review check.** Does any correctness decision compare timestamps taken on different machines?

### ID generation today
**Problem.** Unique IDs without a single point of contention, ideally sortable by creation time, without hurting index performance.
**How it works.**

| Scheme | Size | Properties | Choose when |
|---|---|---|---|
| Database sequence / auto-increment | 64-bit | Simple, ordered, compact; not gapless; reveals counts | Single primary, which is most systems |
| UUIDv7 (RFC 9562) | 128-bit | Millisecond timestamp prefix plus randomness; time-ordered, no coordination | Default when 128 bits is acceptable |
| ULID | 128-bit | Similar layout, 26-character Crockford base32 text form | Same, when a compact sortable string is wanted |
| Snowflake-style | 64-bit | Timestamp, worker ID, per-ms sequence | Must be 64-bit numeric and sortable; needs worker-ID assignment and clock-backward handling |
| UUIDv4 | 128-bit | Fully random | Unguessable tokens; avoid as a B-tree primary key at scale |

Random UUIDv4 keys insert at random positions in a B-tree: pages split everywhere, the working set is the whole index instead of its right edge, and write amplification and cache misses rise. Time-ordered IDs (v7, ULID, Snowflake, sequences) append near the end. In distributed SQL the opposite can apply: strictly sequential keys concentrate writes on one range, so check the database's guidance. Time-ordered IDs reveal creation time; use a separate random token where that matters. Detail and Snowflake layout: `chapter-07-design-unique-id-generator.md`, with corrections in `updates-since-the-classics.md`.
**Review check.** Does the ID scheme fit the index structure and the size constraint, and does it leak anything it should not?

### Sequencer / single-threaded ordering
**Problem.** Some domains need a strict total order at high throughput: an exchange's order book, auction bids, a ledger for one hot account.
**How it works.** Route all commands for one ordering domain (one instrument, one auction) to a single thread that processes them sequentially from an in-memory state, with no locks. Durability comes from a replicated input log written before or alongside processing; a backup replays the same log deterministically and can take over (with fencing). Throughput per domain is high because there is no contention, and you scale out by partitioning domains across sequencers.
**Use when.** Ordering is the product (matching engines, booking a single scarce resource) and one core can keep up with one domain.
**Pitfalls.** Non-determinism in the processing logic (wall time, random, hash iteration order) that breaks replay. A domain too hot for one thread. Doing I/O on the sequencing thread.
**Review check.** Is the processing deterministic given the input log, and how does a backup take over without both acting?

---

## Routing

### Service discovery and configuration distribution
**Problem.** Callers must find healthy instances that change constantly, and every node needs current configuration.
**How it works.** Discovery: a registry (Kubernetes Services and EndpointSlices, Consul, cloud service discovery) tracks instances from health checks; clients resolve through DNS, a sidecar or service mesh (xDS), or a client library. Configuration: store versioned config in a consistent store or config service; nodes watch or poll, validate before applying, and keep last known good if the source is unreachable (static stability). Roll out config changes in stages like code.

| Approach | How | Trade-off |
|---|---|---|
| Server-side load balancer | Clients call a stable address; the LB tracks instances | Simple clients; extra hop; LB is shared infrastructure to scale and protect |
| Client-side with DNS | Clients resolve a name to many addresses | No extra hop; DNS caching makes changes slow to propagate |
| Client library or mesh sidecar | Clients get live endpoint lists and balance themselves | Fast reaction, per-request policies (retries, outlier ejection); more moving parts per service |

**Pitfalls.** DNS caching that ignores TTLs, so traffic keeps going to dead instances. Config pushed to the whole fleet at once. A config service on the request path instead of cached locally.
**Review check.** If the registry or config service is down, do existing nodes keep working with the last known state?

### Sharding metadata, routing tables, and rebalancing
**Problem.** Something must know which shard owns which key, and ownership must move without losing or duplicating writes.
**How it works.** Keep the routing table (key range or hash slot → shard, with an epoch or version) in a consensus store or a metadata service. Clients or routers cache it; a shard receiving a request for a key it no longer owns rejects it with a redirect and the current version (as Redis Cluster does with hash slots). To move a range:
1. Copy a snapshot of the range to the new owner.
2. Stream changes made since the snapshot until it catches up.
3. Briefly block writes to the range, apply the tail, bump the epoch in the routing table, unblock at the new owner.
4. The old owner rejects requests carrying an old epoch (fencing).
Systems such as Vitess, Citus, and distributed SQL databases implement this; hand-rolling it is a large project.
When to move data: split a range that is too large or too hot, merge ranges that are tiny, and move ranges off overloaded nodes. Hot single keys cannot be fixed by splitting ranges; they need application changes (key salting, write batching, caching, or splitting the entity). Throttle moves and keep a manual pause switch. Hash-based placement and consistent hashing are covered in `techniques.md`.
**Pitfalls.** Routing caches with no invalidation path. Rebalancing that saturates disks and network during peak. Moving ownership without fencing the old owner.
**Review check.** During a range move, can both old and new owner accept a write for the same key?

---

## Related

- `patterns-reliability.md`: timeouts, health checks, static stability, multi-region failover.
- `patterns-data-consistency.md`: consistency models, CRDTs and conflict resolution, distributed SQL.
- `techniques.md`: consistent hashing, quorum, vector clocks, heartbeat, gossip.
- `chapter-07-design-unique-id-generator.md`: Snowflake layout and ID trade-offs.
- `updates-since-the-classics.md`: current ID defaults and terminology.
