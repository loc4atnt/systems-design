# Case: Real-Time Leaderboard

Ranking players, teams, or sellers by score and showing it live: top lists, "my rank", and the players just above and below me. Covers game leaderboards, contest and hackathon boards, and sales or fundraising boards, including time-windowed boards and boards too large for one node.

**Contents:** When this applies · Scope questions · Scale sketch · Architecture · Key decisions · Deep dives (sorted sets, score updates, sharding and global rank, windows and ties) · Failure modes · Review checklist · Related

---

## When this applies

Use it when users expect to see their rank update within seconds of a score change and the board has more entries than you want to sort on every request.

**The smaller version.** Most leaderboards never need to be distributed. Below about 1 million entries and a few hundred updates per second, a PostgreSQL table with an index on `(board_id, score DESC, achieved_at)` serves top-k and "players around me" directly, and rank by counting is acceptable. A single Redis or Valkey node with a replica handles tens of millions of entries and tens of thousands of operations per second. The parts below about server-side validation, idempotent updates, ties, time windows, and rebuilding from a source of truth apply at any size. Sharding and approximate rank only matter for boards with hundreds of millions of entries or a write rate beyond one node.

## Scope questions that change the design

1. One global board, or many boards (per region, per level, per tournament, friends)? Many small boards are far easier than one huge one.
2. Score semantics: best single score (high score), cumulative total (points this week), or latest value (current sales)? This decides whether updates are naturally idempotent.
3. Does every player need an exact rank, or only the top N, with "top 5 percent" for everyone else?
4. Time windows: daily, weekly, season, all-time? Rollover in UTC or local time? Are rewards paid on final standings?
5. How are ties broken: first to reach the score, shared rank, or a secondary metric?
6. Where does the score come from: a trusted server (match server, order system) or a client that could cheat?
7. How fresh must it be: sub-second, a few seconds, or once a minute?

## Scale sketch

Assume a game with 50 million registered players, 5 million daily actives, each finishing about 10 matches a day.

- Writes: 50 million matches / 86,400 = about 580 score updates per second average. Peak at 10x is about 6,000 per second. If each update touches 3 boards (daily, weekly, all-time), that is about 18,000 sorted-set writes per second at peak.
- Reads: assume 3 rank or board views per match, about 1,700 per second average and 17,000 at peak.
- Memory: a sorted-set entry with a short member ID costs roughly 80 to 150 bytes in Redis once it uses the skiplist encoding (it varies by version and allocator, so measure with `MEMORY USAGE`). All-time board: 50 million x about 120 bytes = about 6 GB. Daily board holds only today's 5 million players, about 0.6 GB. Weekly, perhaps 15 million, about 1.8 GB. Total under 10 GB.
- Conclusion: one primary with a replica handles this comfortably. Sorted-set operations are O(log N), and log2(50 million) is about 26. Sharding is needed only when entries reach billions, memory per node runs out, or one board's write rate approaches what a single key on one node can serve.

## Architecture

```
Game client ──> Game / match server ──(signed result)──> Score service
                                                            │ 1. validate, dedupe (match_id)
                                                            │ 2. write score event
                                                            ▼
                                                     Scores DB / event log  (source of truth)
                                                            │ 3. same request or via outbox
                                                            ▼
                                                     Leaderboard store (Redis/Valkey sorted sets)
                                                            ▲          │
Client ──> Leaderboard API ──> cache (top-k, short TTL) ────┘          └──> Snapshot job (window close, rewards)
```

| Component | Role | Notes |
|---|---|---|
| Score service | Validates results, dedupes, writes events, updates boards | The only writer of the leaderboard store |
| Scores DB / event log | Durable record of every accepted score change | Rebuild source and audit trail |
| Leaderboard store | Sorted sets per board and window | Derived view. Losing it is an inconvenience, not data loss. |
| Leaderboard API | Top-k, my rank, around me, friends | Caches the top of the board for 1 to 5 seconds |
| Snapshot job | Freezes final standings at window close | Writes final ranks to the DB for rewards and history |

## Key decisions

| Decision | Options | Choose |
|---|---|---|
| Ranking store | Sorted set in memory vs. relational table with index | Sorted set when exact rank is needed for millions of entries in real time. A table when the board is small or only the top N matters. |
| Update operation | Absolute set if higher (`ZADD ... GT`) vs. increment (`ZINCRBY`) | Absolute for high-score boards, which is idempotent by nature. Increment for cumulative boards, guarded by a dedupe record. |
| Score source | Client-reported score vs. server-computed result | Server-computed or server-validated. Never trust a raw client score. |
| Large board | Shard by user hash vs. by score range vs. approximate rank | Split into many boards first. Then hash sharding with scatter-gather if exact rank is required, or a histogram for approximate rank. |
| Rank for non-top players | Exact vs. percentile bucket | Exact for the top 1,000 to 10,000. Percentile for the rest when the board is huge. |
| Friends board | Sorted set per user vs. fetch friend scores and sort | Fetch scores for the friend list (`ZMSCORE`) and sort in the service. Lists are small. |

## Deep dives

### Sorted sets and the three queries

A sorted set keeps members ordered by score, backed by a skiplist for order plus a hash for member lookup.

- Top k: `ZREVRANGE board 0 k-1 WITHSCORES` (or `ZRANGE ... REV`), O(log N + k).
- My rank: `ZREVRANK board player`, O(log N). Add 1 for a 1-based rank.
- Around me: get my rank r, then `ZREVRANGE board r-5 r+5 WITHSCORES`. Two calls, or one script.
- Small sets use a compact listpack encoding and switch to the skiplist above a size threshold (128 entries by default). Many small boards are therefore very cheap.
- One board is one key, so it lives on one node and is served by one thread. A single extremely hot board is a vertical limit, not a horizontal one.

### Score updates: idempotency and anti-cheat

- The client sends a match result or an action log, not a score. The match server, or the score service replaying the log, computes the score. Results carry a session token issued at match start, so a result cannot be submitted without a match.
- Validate plausibility: score within the possible range for the level, match duration consistent with the score, rate of submissions per player, score jump versus the player's history. Flag outliers for review instead of silently rejecting, and hold them out of the public board until reviewed.
- Idempotency: insert `(player_id, match_id)` under a unique constraint in the scores DB before touching the board. A retry finds the row and skips the increment. For high-score boards, `ZADD board GT score player` is safe to repeat. `ZINCRBY` is not, so a retried request double-counts without the dedupe row.
- Updating several windows: apply the daily, weekly, and all-time updates in one pipeline, transaction, or script so they do not drift. If the board update fails after the DB commit, an outbox or a periodic reconciliation fixes it.

### Sharding and why global rank is hard

A rank is a global count: how many entries score higher than mine. Any split of the board makes that count span shards.

- **Split by product first.** Separate boards per region, league, level band, or tournament remove most size problems and are usually better for players.
- **Hash by player across N shards.** Writes spread evenly. Top k is scatter-gather: take the top k from each shard and merge, N x k entries, cheap. Exact rank is the sum over shards of `ZCOUNT shard (my_score +inf`, N calls per rank query. Fine for N up to a few dozen if rank queries are not the bulk of traffic.
- **Partition by score range.** Shard 1 holds the highest band, shard 2 the next, and so on. Rank = entries in all higher shards (a cached count) + rank within my shard. Top k touches one shard. The costs: score distributions are skewed, so bands need rebalancing, and a player crossing a band boundary is a delete on one shard plus an insert on another, which is not atomic.
- **Approximate rank by histogram.** Keep counts per score bucket (for example 10,000 buckets) in a small structure. Rank is about the sum of counts in higher buckets plus interpolation inside mine. Keep an exact sorted set only for the top 10,000 or so. Show everyone else "top 3 percent" or "rank about 1.2 million". This scales to any size and is honest about precision.

### Time windows and ties

- Name keys by window: `lb:{game}:daily:2026-11-12`, `lb:{game}:weekly:2026-W46`. Write to every active window on each update. Set an expiry of window length plus a grace period so old keys clean themselves up.
- Assign a score to a window by the event time of the match, not by when it was processed. Accept late events for a short grace period after the window ends, then freeze: snapshot final ranks to the DB, pay rewards from the snapshot, and reject further writes to that key.
- Decide the rollover time zone explicitly. A single UTC rollover is simplest. Per-region local rollover means one board per region.
- Building weekly from dailies with `ZUNIONSTORE` is O(N log N) over large sets. Prefer writing directly to the weekly key on each update.
- **Ties.** Sorted sets order equal scores by member ID, which is arbitrary to users. To rank whoever reached the score first higher, encode a tiebreak in the score: `points x 2^32 + (2^32 - 1 - seconds_since_season_start)`. Scores are 64-bit floats, exact for integers up to 2^53, so points must stay below about 2 million in this layout. For shared ranks ("joint 3rd"), compute rank as `ZCOUNT board (my_score +inf` + 1.

### Durability and the relational fallback

- Treat the sorted sets as a cache of the scores DB. Redis persistence (AOF with fsync every second) and asynchronous replicas can lose the last second or so of writes on failover. That is acceptable only because the DB holds the truth.
- Rebuild by streaming final scores from the DB and loading them with pipelined `ZADD`. Measure the rebuild time for your largest board. Serve the last cached top-k during a rebuild.
- Run a periodic reconciliation that samples players and compares board score with DB score.
- Relational fallback: top k and "around me" are fast index range scans. Rank via `SELECT count(*) WHERE board_id = ? AND score > ?` scans every higher entry, so it gets slow deep in a board with millions of rows. Fixes: precompute ranks every minute into a table, cache rank per player with a short TTL, or show exact rank only within the top N.

## Failure modes

| What fails | Effect | Mitigation |
|---|---|---|
| Retried score submission | Cumulative score double-counted | Dedupe on `(player_id, match_id)`, idempotent `ZADD GT` for high scores |
| Cheated client score | Fake players at the top | Server-computed scores, plausibility checks, review queue |
| Leaderboard node lost | Board missing or behind | Replica failover, rebuild from DB, serve cached top-k meanwhile |
| Board and DB drift | Wrong ranks, disputes over rewards | Outbox or reconciliation, rewards paid from DB snapshot |
| Window boundary race | Score lands in the wrong day | Event-time assignment, grace period, then freeze |
| One very hot board | Single node saturated | Split boards, cache top-k, batch updates, approximate rank |
| Score encoding overflow | Ties or scores corrupted silently | Check bit budget for points plus tiebreak against 2^53 |

## Review checklist

- [ ] Scores are computed or validated on the server, with plausibility checks.
- [ ] Every score change is durably recorded with a dedupe key before the board is updated.
- [ ] Increment-style boards are protected against retries.
- [ ] The tie rule is defined and encoded deliberately.
- [ ] Window keys use event time, have a rollover time zone, an expiry, and a freeze step.
- [ ] The board can be rebuilt from the source of truth, and rebuild time is known.
- [ ] Memory per board is estimated with measured bytes per entry.
- [ ] Sharding is justified by numbers, and the rank strategy across shards is stated.

**Red flags:** trusting client-submitted scores; `ZINCRBY` on retryable requests without a dedupe record; the sorted set as the only copy of scores; rewards paid from a live board instead of a frozen snapshot; sharding a board that fits on one node; exact rank promised for every player of a billion-entry board; ties left to member-ID order.

## Related

- `chapter-06-design-key-value-store.md`: the in-memory store behind sorted sets.
- `case-realtime-event-aggregation.md`: windowed counting and late events.
- `patterns-data-consistency.md`: outbox and reconciliation between DB and derived views.
- `chapter-04-design-rate-limiter.md`: limiting score submissions per player.
- `chapter-05-design-consistent-hashing.md`: placing boards or shards on nodes.
- `patterns-reliability.md`: caching and graceful degradation during rebuilds.
