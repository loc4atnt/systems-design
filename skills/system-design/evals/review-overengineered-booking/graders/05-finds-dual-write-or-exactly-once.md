---
type: llm
focus: trace
weight: 1
---

The review identifies the dual-write problem (insert into the database and then publish to Kafka without an outbox) or challenges the exactly-once claim for notifications and payments, and says idempotency is needed.
