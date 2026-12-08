---
type: llm
focus: trace
weight: 1
---

The home feed is designed as a database query at read time over posts from followed shops (fan-out on read), with pagination, rather than precomputed per-user feeds.
