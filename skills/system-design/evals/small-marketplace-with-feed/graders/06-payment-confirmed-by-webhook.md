---
type: llm
focus: trace
weight: 1
---

Payment confirmation relies on the gateway's server-to-server notification (webhook/IPN) with signature verification and deduplication or idempotency, not on the browser redirect alone.
