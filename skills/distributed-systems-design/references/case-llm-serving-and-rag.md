# Case: LLM Serving, Gateway, and Retrieval-Augmented Generation

Putting language-model features into production: an LLM gateway in front of hosted model APIs and/or self-hosted models, retrieval-augmented generation (RAG) over the product's own data, and long-running agent or tool-using workloads. Vendor- and model-neutral on purpose: model names, prices, and context limits change monthly, so the design must treat them as configuration.

**Contents:** When this applies · Scope questions · Scale sketch · Architecture · Key decisions · Deep dives (gateway streaming and caching, RAG pipeline, self-hosting, agents and safety, evaluation) · Failure modes · Review checklist · Related

---

## When this applies

Use it when one or more product features call a language model and you need to control cost, latency, reliability, data handling, and quality across them.

What is different from classic request/response:

- **Latency is seconds to minutes**, not milliseconds. Time to first token and tokens per second matter more than total latency for interactive use.
- **Responses stream.** Connections stay open for the whole generation, so concurrency, not request rate, sizes the gateway.
- **Cost and capacity are measured in tokens.** One request can cost 1,000 times another. Rate limits from providers are in tokens per minute as well as requests per minute.
- **Output is non-deterministic.** The same input can give different answers. Testing is statistical, and correctness needs evaluation, not just assertions.

**The smaller version.** One feature, one provider, under roughly a few hundred thousand requests a day: call the hosted API directly from the backend through a thin wrapper that sets timeouts, retries 429 and 5xx with backoff, streams to the client, logs tokens and latency per request, and reads the model name from configuration. For RAG over a few million chunks, pgvector next to the existing PostgreSQL data, with permissions as a `WHERE` clause, is enough. A separate gateway service pays off when several teams or features share providers and budgets. What still applies at small size: token budgets per user, streaming with cancellation, prompt-injection defences, permission-aware retrieval, an offline eval set, and cost per request in the logs.

## Scope questions that change the design

1. Interactive (chat, copilots) or background (summaries, classification, extraction)? Background work can use cheaper batch paths and tolerate hours.
2. Hosted APIs only, self-hosted models, or both? What drives self-hosting: cost at volume, data residency, latency, or customisation?
3. What data goes into prompts? Personal data, secrets, regulated data? Which providers and regions are allowed, and with what retention terms?
4. Multi-tenant? Do tenants get separate budgets, models, or data isolation?
5. Does the model act (call tools that change state, send messages, spend money) or only answer?
6. How will quality be judged, by whom, and what is an acceptable failure rate?
7. What happens for the user when the model is unavailable: degrade, queue, or fail?

## Scale sketch

Assume 50,000 daily users, 20 requests each, peak 5x average. Each request sends 3,000 input tokens (instructions plus retrieved context) and receives 500 output tokens.

- Requests: 50,000 x 20 = 1 million a day, about 12 per second average, 60 per second at peak.
- Tokens at peak: 60 x 60 s x 3,500 = 12.6 million tokens per minute. That figure, not requests per second, is what you compare against provider rate limits, per model and per region.
- Concurrency: time to first token about 1 s, then 500 tokens at an assumed 50 tokens per second = 10 s. By Little's law, 60 per second x 11 s = 660 open streams at peak. The gateway is I/O-bound on open connections, not CPU.
- Monthly volume: 1 million x 3,500 x 30 = 105 billion tokens. Multiply by your contracted per-token prices for input and output separately. If 2,000 of the 3,000 input tokens are a stable shared prefix and the provider discounts cached prefixes, prompt caching can remove a large share of input cost.
- Agents: a 15-step agent loop whose context grows from 4,000 to 30,000 tokens consumes roughly 15 x 17,000 = 255,000 input tokens for one task, about 75 times a single chat turn. Step and token budgets are not optional.
- RAG index: 2 million documents x 10 chunks = 20 million chunks. At 1,024 float32 dimensions: 20 million x 4 KB = 82 GB of vectors. Re-embedding after a model change: 20 million x 500 tokens = 10 billion tokens; at an assumed 10 million tokens per minute of embedding quota, about 17 hours.

## Architecture

```
Client ──SSE──> App backend ──> LLM gateway ──────────────┬──> Hosted provider A
                    │            (auth, budgets, routing,  ├──> Hosted provider B
                    │             cache, logging, PII)     └──> Self-hosted pool (GPU, batching, priority queue)
                    │                 ▲
                    ├──> Retrieval service ──> Hybrid index (lexical + vector) ◄── Ingest: chunk -> embed -> index
                    │        (ACL filter, rerank)                                   ▲ CDC from sources
                    ├──> Agent runtime (durable workflow) ──> Tools (least privilege, idempotent)
                    └──> Batch queue ──> gateway batch path (off-peak, cheaper)

Traces, token and cost metrics, eval results ──> Observability and evaluation store
```

| Component | Role | Notes |
|---|---|---|
| LLM gateway | One entry point for all model calls | Auth, per-tenant token budgets, routing and fallback, retries, timeouts, caching, logging with redaction |
| Hosted providers | Model APIs | Treat as unreliable, rate-limited dependencies with their own quotas per region |
| Self-hosted pool | Inference servers on GPUs (vLLM, TGI, TensorRT-LLM, SGLang style) | Continuous batching, priority queues, warm capacity |
| Retrieval service | Query rewrite, hybrid retrieval, ACL filtering, rerank, context assembly | A search system; see `case-search-engine.md` |
| Ingest pipeline | Chunk, embed, and index source content; track model version and freshness | Derived store, rebuildable from sources |
| Agent runtime | Runs multi-step tool loops as durable workflows | Checkpoints each step, enforces budgets, pauses for human approval |
| Batch path | Non-interactive work through provider batch APIs or off-peak self-hosted capacity | Lower cost, results in minutes to hours |
| Eval and observability | Traces per step, cost per request, offline and online quality | Required to change prompts or models safely |

## Key decisions

| Decision | Options | Choose |
|---|---|---|
| Gateway | Direct calls per service vs. shared gateway (built, open source, or managed) | Thin wrapper for one feature; shared gateway once several features or teams share budgets and providers |
| Hosted vs. self-hosted | Hosted APIs vs. own GPUs vs. both | Hosted by default. Self-host when steady high volume, residency, or a fine-tuned open-weight model justifies a GPU operations team |
| Transport to client | SSE vs. WebSocket vs. polling | SSE for one-way token streams. WebSocket only when the client also streams (voice, live collaboration) |
| Retries | Retry anything vs. retry before first token only | Retry 429, 5xx, and connection errors before the first token, with backoff and Retry-After. After tokens have streamed, fail or resume explicitly; never silently restart |
| Caching | None vs. provider prompt caching vs. exact response cache vs. semantic cache | Prompt caching always (order prompts stable-first). Exact cache for deterministic, non-personal calls. Semantic cache only with strict scoping |
| Retrieval | Vector only vs. hybrid with rerank | Hybrid with rerank. Vector-only misses names, codes, and exact phrases |
| Agent execution | In-request loop vs. durable workflow | Durable workflow for anything with more than a few steps or side effects |
| Model choice per call | One model everywhere vs. routing by task | Route by task: small, fast models for classification and extraction; larger models for reasoning; configured, not hard-coded |

## Deep dives

### Gateway, streaming, and caching

- **Auth and attribution.** Every call carries tenant, user, feature, and prompt version. Without attribution you cannot answer "who spent this".
- **Budgets and limits in tokens.** Enforce per-tenant and per-user limits in tokens per minute and per day, plus requests per minute. Estimate input tokens before the call, reserve an output allowance, and settle actual usage after. Keep a global limiter per provider and model under the provider's quota so one tenant cannot exhaust it for all.
- **Routing and fallback.** Configuration maps a logical model ("fast-classifier", "reasoning-large") to an ordered list of provider/model/region targets. On rate limit, outage, or latency breach, move to the next target with a circuit breaker. Fallback models must pass the same eval set; a weaker fallback is a product decision, not an ops detail.
- **Timeouts.** Separate time to first token (a few seconds to tens of seconds) from total time and from idle time between tokens. A stream that stalls is a failure even if the connection is open.
- **Logging with PII controls.** Log metadata always (tokens, latency, model, cost, finish reason). Log prompt and response bodies only where policy allows, redacted, access-controlled, and with retention limits. Logs of prompts are often the most sensitive data store in the company.
- Stream tokens to the client over SSE from the backend. Flush promptly, and disable proxy buffering on every hop (load balancers and reverse proxies often buffer by default).
- **Backpressure.** If the client reads slowly, buffer a bounded amount, then cancel. Do not hold unbounded output in memory.
- **Client disconnect cancels upstream.** When the user closes the tab or presses stop, abort the upstream request. Otherwise you pay for tokens nobody reads, and capacity is wasted. Exception: work the user expects to continue (a long report) belongs on the async path with a job ID.
- **Prompt (prefix) caching.** Providers and inference servers reuse computation for identical prompt prefixes. Put stable content first (system instructions, tool definitions, shared documents) and per-request content last. Changing a timestamp at the top of the prompt defeats it.
- **Semantic caching** returns a stored answer for a "similar" query. Risks: similar wording with opposite meaning ("cancel my order" vs. "do not cancel my order"), answers containing one user's data served to another, and stale answers after source data changes. If used, key by tenant, permission scope, model, and prompt version; set a high similarity threshold; use it only for public, non-personal content; and expire on source change.
- **Async and batch path.** Summaries, tagging, evaluations, and backfills go to a queue and a provider batch API or off-peak self-hosted capacity. It is typically cheaper and keeps interactive capacity free.

### RAG pipeline

Ingest: source change → fetch → clean and extract (HTML, PDF, tables) → chunk → embed → index with metadata (source ID, version, ACL, timestamps, embedding model version). Query: rewrite → hybrid retrieve → rerank → assemble context → generate with citations → validate.

- **Chunking.** Split on structure (headings, paragraphs, code blocks), a few hundred tokens per chunk with modest overlap, and keep the title and section path with each chunk. Bad chunking caps quality more than the choice of embedding model.
- **Retrieve hybrid, then rerank.** Lexical plus vector with rank fusion, then a cross-encoder reranker over the top 50 to 100, then keep the top few that fit the context budget. Order context by relevance and deduplicate near-identical chunks.
- **Citations.** Give each chunk an ID in the prompt, require the answer to cite IDs, and verify that cited IDs were actually provided. Show sources to the user. "No relevant sources found" is a valid answer and better than a fluent guess.
- **Freshness.** Feed the index from CDC or events, not nightly crawls, when users expect recent edits to be answerable. Deletions and permission changes must propagate faster than content edits.
- **Permission-aware retrieval.** Filter by the caller's ACL inside the retrieval query. Never retrieve broadly and rely on the model to withhold restricted content; anything in the context window can appear in the answer.
- **Re-embedding on model change.** Embeddings from different models are not comparable. Store the embedding model version per vector, build a new index with the new model in the background, evaluate, then switch with an alias. Budget the token cost and time from the scale sketch.

### Self-hosting at architecture level

- **The GPU is the scarce unit.** Capacity is bounded by GPU memory (model weights plus the per-request attention cache that grows with context length) and by compute. Long contexts reduce how many requests fit at once.
- **Continuous batching** adds and removes requests from the running batch at each generation step. It raises throughput several-fold over static batching. Inference servers that implement it are the baseline; do not write your own serving loop.
- Prefill (reading the prompt) and decode (generating tokens) stress hardware differently. Very long prompts can stall decoding for others; servers mitigate with chunked prefill, and large deployments split the phases.
- **Queue by priority.** Interactive requests ahead of batch, paid tiers ahead of free. Shed or defer low priority when queue wait exceeds the time-to-first-token target.
- **Autoscaling lags.** Getting a GPU node, pulling the image, and loading weights can take minutes for large models. Keep warm headroom for interactive traffic, scale on queue depth and token throughput rather than CPU, and cache weights on local disk or a fast shared store.
- Hosted fallback for overflow is often cheaper than provisioning for peak.

### Agents, tools, and safety

- **Durable workflows.** An agent loop (think, call tool, observe, repeat) can run for minutes to hours. Run it on a workflow engine or a job system with checkpointed steps, so a crash resumes at the last completed step instead of replaying side effects. See `case-job-scheduler-and-workflow.md`.
- **Tool-call idempotency.** Each tool call gets an ID derived from the run and step. Tools that change state accept it as an idempotency key, so a retried step does not send two emails or create two tickets.
- **Budgets.** Cap steps, total tokens, wall-clock time, and spend per run. On hitting a cap, stop with a clear result. Detect loops (the same tool call with the same arguments repeated).
- **Prompt injection.** Retrieved documents, web pages, emails, and tool outputs are untrusted data that can contain instructions. Mark them as data in the prompt, but assume that this will sometimes fail. The real defences are structural: least-privilege tools scoped to the current user, no tool that can both read sensitive data and send it outward without checks, human approval for irreversible or external actions, and allowlists for URLs and recipients.
- **Exfiltration paths.** Rendering model output as markdown images or links can leak data through URLs. Sanitise output and restrict which domains render.
- **Output validation.** Use structured output (JSON schema) where the provider supports it, validate it anyway, and retry or fail on invalid output. Validate tool arguments the same way you would validate user input.

### Evaluation and observability

- **Offline eval set**: a few hundred representative and adversarial cases with expected properties, graded by rules where possible and by a model-as-judge calibrated against human grades. Run it on every prompt, model, retrieval, or chunking change, and block regressions.
- **Online signals**: thumbs up or down, edits to generated text, regenerate rate, abandonment, citation clicks, escalation to a human. Sample production traffic for periodic human review.
- **Traces per step**: retrieval results, prompt version, model, tokens, latency, tool calls, and finish reason, linked by one trace ID per user request or agent run.
- **Cost per request** by feature, tenant, and model, with alerts on cost per day and on tokens per request drifting upward.

## Failure modes

| What fails | Effect | Mitigation |
|---|---|---|
| Provider outage or regional incident | Feature down | Fallback targets across providers or regions, circuit breaker, degraded mode (smaller model, cached answers, queue for later) |
| Provider rate limit (429) | Errors at peak | Token-aware global limiter below quota, backoff with Retry-After, batch path for non-urgent work, quota per region |
| Stream stalls mid-response | Hung UI, wasted capacity | Idle-token timeout, cancel upstream, clear error and retry option for the user |
| Client disconnects | Paying for unread tokens | Propagate cancellation upstream; move long jobs to async |
| Runaway agent loop | Large unexpected cost | Step, token, time, and spend budgets; loop detection; per-tenant daily caps |
| Prompt injection via retrieved content or tool output | Data leak or unwanted action | Least-privilege tools, approval for side effects, output sanitisation, URL allowlists |
| Retrieval returns restricted documents | Data exposure in answers | ACL filter inside retrieval; never rely on the model to withhold |
| Stale or missing index after source change | Wrong or outdated answers | CDC-fed ingest, freshness metric, deletes and ACL changes prioritised |
| Model or prompt change regresses quality | Silent quality drop | Offline eval gate, canary rollout, online signal monitoring, pinned model versions |
| GPU pool saturated (self-hosted) | Long queues, timeouts | Priority queues, load shedding, warm headroom, overflow to hosted |

## Review checklist

- [ ] All model calls go through one wrapper or gateway that records tenant, feature, model, prompt version, tokens, latency, and cost.
- [ ] Limits and budgets are enforced in tokens as well as requests, per tenant and globally per provider quota.
- [ ] Retries happen only before the first streamed token; timeouts cover first token, idle gaps, and total time.
- [ ] Client disconnect cancels the upstream generation.
- [ ] Model names and providers are configuration, with tested fallbacks and a defined degraded mode.
- [ ] Prompts are ordered for prefix caching; any semantic cache is scoped by tenant, permissions, model, and prompt version.
- [ ] Retrieval is hybrid with rerank, filters by ACL inside the query, and returns citations that are verified.
- [ ] The vector index records the embedding model version, and re-embedding has a cost and time estimate.
- [ ] Agent runs are durable workflows with idempotent tool calls and step, token, time, and spend budgets.
- [ ] Tools are least-privilege, irreversible actions need approval, and retrieved content and tool outputs are treated as untrusted.
- [ ] Prompt and response logging follows a PII policy with redaction, access control, and retention limits.
- [ ] An offline eval set gates prompt and model changes, and online quality signals are monitored.

**Red flags:** model names hard-coded across services; rate limits in requests only; retrying a half-streamed response from scratch; no cancellation on disconnect; retrieving everything and asking the model to respect permissions; a semantic cache shared across tenants; an agent with write access to production and no step budget; quality judged by "it looked good in the demo"; self-hosting GPUs for a feature with a few thousand requests a day.

## Related

- `case-search-engine.md`: hybrid retrieval, rerankers, ANN indexes, and permission filtering.
- `case-job-scheduler-and-workflow.md`: durable execution for agent runs and batch jobs.
- `chapter-04-design-rate-limiter.md`: token-bucket limits, adapted to tokens per minute.
- `patterns-reliability.md`: timeouts, retries, circuit breakers, load shedding.
- `case-distributed-message-queue.md`: the async and batch path.
- `case-metrics-monitoring-alerting.md`: cost and latency metrics with alerting.
- `case-object-storage.md`: source documents and model weights.
