---
type: llm
focus: trace
weight: 1
---

The design prevents a dispatcher or leader that was paused or partitioned and then replaced from still making assignments (fencing token, epoch check, or an equivalent guard at the write).
