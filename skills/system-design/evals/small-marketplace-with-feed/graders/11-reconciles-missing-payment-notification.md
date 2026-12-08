---
type: llm
focus: trace
weight: 1
---

The design handles a lost or late payment notification by actively querying the gateway for orders still pending payment (a reconciliation or polling job), not only by waiting for the webhook.
