# Case: Search Engine for a Product's Own Content

Full-text, faceted, and semantic search over content the product already owns: products in a catalogue, documents, tickets, messages, listings, code. Covers the index, relevance, the pipeline from the source database, sharding, hybrid lexical plus vector retrieval, and permissions. Not a web crawler: the corpus comes from our own systems.

**Contents:** When this applies · Scope questions · Scale sketch · Architecture · Key decisions · Deep dives (analysis and relevance, indexing pipeline and reindex, shards and tail latency, hybrid and vector retrieval, permissions and multi-tenancy) · Failure modes · Review checklist · Related

---

## When this applies

Use it when users type free text and expect ranked, typo-tolerant results with filters and counts, and `LIKE '%term%'` on the primary database has become slow or returns poor results.

**The smaller version.** Up to a few million rows and modest query rates (tens to low hundreds of queries per second), PostgreSQL does the job: a `tsvector` column with a GIN index for full-text search, `pg_trgm` for fuzzy and prefix matching, and pgvector (HNSW index) for embeddings. Results are transactionally consistent with the data, there is no pipeline to break, and permissions are a `WHERE` clause. Its limits are relevance tuning (no BM25 by default, though extensions exist), facet counts over large result sets, and language analysers for segmented languages. The parts below on analysers, relevance signals, permission filtering, pagination, and query limits still apply there. The pipeline, sharding, and reindex sections apply once search moves to a separate engine (Elasticsearch, OpenSearch, Solr, Vespa, Typesense, Meilisearch, or a managed service).

## Scope questions that change the design

1. Corpus size, document size, and growth? Update rate, and how fresh must results be (seconds, minutes, hourly)?
2. Which languages? Any that need word segmentation (Vietnamese, Chinese, Japanese, Thai) or heavy diacritic folding?
3. What does "relevant" mean here: text match, recency, popularity, margin, personalisation? Who owns tuning it?
4. Which filters and facets are required, and must facet counts be exact?
5. Are there per-document permissions or tenant boundaries? How often do they change?
6. Is semantic search (natural-language queries, "find similar") required, or is lexical enough?
7. Query rate, latency target (p99), and whether there is an autocomplete or search-as-you-type path with a much higher rate.

## Scale sketch

Assume 200 million documents, 5 KB of indexable text each, 5 million updates a day, 2,000 queries per second at peak, p99 target 200 ms.

- Source text: 200 million x 5 KB = 1 TB. Index plus stored fields is commonly 0.5x to 1.5x the source; take 1 TB per copy. One replica doubles it to 2 TB.
- Shard sizing: aim for roughly 10 to 50 GB per shard. Today 1 TB / 25 GB = 40 primary shards. After 3x growth the same 40 shards hold 75 GB each, past the comfortable range. Either size for growth up front (more, smaller shards now) or plan index-per-period or a reindex into more shards later.
- Indexing: 5 million / 86,400 = 58 updates per second average; at 10x peak, about 600 per second. Easy. A full rebuild at 5,000 documents per second takes 200 million / 5,000 = 40,000 s, about 11 hours. That number decides how painful mapping changes are.
- Fan-out: with 40 shards and no routing, 2,000 QPS becomes 80,000 shard-level queries per second.
- Tail latency: if each shard answers within 50 ms 99 percent of the time, the chance that at least one of 40 is slower is 1 - 0.99^40, about 33 percent. The query's p67 is roughly a shard's p99. Fewer shards per query, replicas with hedged requests, and routing are the levers.
- Vectors: 200 million x 768 dimensions x 4 bytes = 614 GB of raw float32, before graph overhead. In-memory HNSW at that size needs a fleet of large-memory nodes; int8 quantisation cuts it to about 154 GB.

## Architecture

```
Primary DB ──CDC / outbox──> Queue ──> Indexer (enrich, embed, ACL) ──> Search cluster
     ▲                          ▲                                     (index alias -> v7)
     │                          └── Backfill / reindex job ──────────>       │
App writes                                                                    │
                                                                              ▼
Client ──> Search API (parse, rate limit, ACL filter, rerank) ──> scatter-gather over shards
                         └──> Embedding service (query vectors)
```

| Component | Role | Notes |
|---|---|---|
| Source of truth | Primary database where content is written | Search never holds data that cannot be rebuilt from here |
| CDC / outbox | Emits a change event for every insert, update, delete | Debezium-style log tailing or a transactional outbox. Dual writes from the app drift |
| Queue | Buffers changes, absorbs bursts, allows replay | Partition by document ID so updates to one document stay ordered |
| Indexer | Loads the current document, denormalises, computes fields, embeds, writes to the engine | Idempotent: index "latest state by ID with version", not deltas |
| Search cluster | Inverted index, doc values for filters and facets, optional vector index | Shards and replicas; alias points at the live index version |
| Search API | Builds queries, enforces tenant and ACL filters, limits, pagination, reranking | The engine is never exposed directly to clients |
| Backfill job | Rebuilds a new index version from the source | Same indexer code path as live updates |

## Key decisions

| Decision | Options | Choose |
|---|---|---|
| Engine | PostgreSQL FTS vs. Elasticsearch/OpenSearch vs. Vespa vs. lightweight engines (Typesense, Meilisearch) vs. managed | Postgres until it measurably fails. Elasticsearch/OpenSearch for general use. Vespa for heavy ranking and vector workloads. Lightweight engines for small, typo-heavy product search |
| Feeding | App dual-writes vs. CDC/outbox to queue | CDC or outbox. Dual writes lose updates on partial failure |
| Freshness | Refresh every second vs. longer intervals vs. on demand | About 1 s default. Lengthen during bulk loads. Never refresh per write |
| Pagination | `from/size` offsets vs. search-after cursor vs. scroll/point-in-time | Search-after with a stable sort and tiebreaker. Cap offsets (for example at 1,000 to 10,000 results). Point-in-time for exports |
| Facet counts | Exact over all matches vs. approximate vs. counted on top N | Exact for low-cardinality fields; approximate or sampled for high-cardinality ones. Say which in the UI |
| Typo tolerance | Fuzzy edit distance vs. n-grams vs. spellcheck suggestion | Fuzzy with edit distance 1 to 2 scaled by term length, no fuzziness on the first character or two, exact matches boosted |
| Semantic search | None vs. vector only vs. hybrid | Hybrid when users write natural language. Vector-only loses exact matches on SKUs, names, and codes |
| Multi-tenancy | Index per tenant vs. shared index with tenant filter vs. hybrid | Shared index routed by tenant for many small tenants; dedicated indexes for the few large ones |

## Deep dives

### Analysis and relevance

An inverted index maps each term to the documents containing it, with positions and frequencies. What counts as a "term" is decided by the analyser, and most relevance bugs are analyser bugs.

- An analyser is a pipeline: character filters, tokeniser, token filters (lowercase, ASCII or diacritic folding, stemming, stop words, synonyms). The same analysis must run at index and query time, except for deliberate differences such as query-time synonyms.
- **Segmented languages need a real segmenter.** Chinese, Japanese, and Thai have no spaces between words; use a dictionary or model-based tokeniser (ICU, Kuromoji-style, or language plugins), with character n-grams as a recall-friendly fallback. Vietnamese is space-separated by syllable, while words are often two or more syllables, so whitespace tokenisation hurts precision; use a Vietnamese word segmenter. Index both with and without diacritics, since many users type without them, and rank exact-diacritic matches higher.
- Use multi-fields: the same text indexed as stemmed, exact, and n-gram variants, queried together with different weights.
- **BM25** is the default scoring: term frequency with saturation, inverse document frequency, and length normalisation. Then add field boosts (title over body), phrase and proximity boosts, and business signals (recency decay, popularity, stock, quality) through function scoring. Keep business signals bounded so they reorder good matches rather than surface bad ones.
- Synonyms: maintain them as data with an owner. Query-time synonyms can change without reindexing. Multi-word synonyms need graph-aware handling.
- Measure relevance with a judged query set (common and failing queries with graded results) and click-through and zero-result rates in production. Every boost change is checked against that set.

### Indexing pipeline and zero-downtime reindex

Search is a derived store. Design it so it can always be thrown away and rebuilt from the source of truth.

- Events carry the document ID and a version (row version, commit LSN, or updated-at). The indexer fetches current state and writes with external versioning, so out-of-order or replayed events cannot overwrite newer data with older.
- Deletes are events too. Soft-deleted or permission-revoked documents must leave the index promptly.
- Denormalise at index time: the category name, the seller rating, the ACL list. When a referenced entity changes (a category is renamed), fan out reindex events for affected documents, rate-limited.
- Lucene-style engines write immutable segments. A refresh makes new segments searchable (near-real-time, about a second); merges combine segments in the background and purge deleted documents. Heavy update rates create merge pressure, so batch writes with bulk requests.
- **Reindex with aliases.** Clients query alias `products`. To change mappings or analysers: create `products_v8`, backfill from the source while the live pipeline writes to both v7 and v8 (or replay the queue from a recorded position), verify counts and judged-query results, flip the alias atomically, keep v7 for rollback, then delete it.
- Alert on pipeline lag (event time to searchable time) and on count drift between source and index, checked by a periodic reconciliation job.

### Shards, routing, and tail latency

- A shard is a self-contained index. The primary shard count is fixed at index creation in most engines. Split and shrink operations exist in some but are constrained, so treat a shard count change as a reindex.
- Without routing, every query is scatter-gather: query all shards, each returns its top N, the coordinator merges. Deep pages are expensive because each shard must return `offset + size` candidates.
- **Route** by a key that most queries filter on (tenant, region, catalogue). A routed query hits one shard instead of all. Watch for skew: one huge tenant on one shard.
- Time-based data (logs, messages) fits index-per-period behind an alias: new periods get the right shard count, and old ones become read-only and can be force-merged or moved to cheaper nodes.
- Replicas add read throughput and availability, not write throughput (every replica indexes every write). Use adaptive replica selection or hedged requests to dodge slow nodes.
- Keep heavy aggregations and exports off the interactive cluster or behind strict limits. One expensive query can raise p99 for everyone.

### Hybrid and vector retrieval

Lexical search matches words; embeddings match meaning. Each fails where the other succeeds, so production systems usually combine them.

- **Hybrid retrieval**: run a BM25 query and an approximate nearest neighbour (ANN) query, apply the same filters to both, then merge. Reciprocal rank fusion (sum of `1 / (k + rank)` across lists, k commonly around 60) needs no score calibration and is a strong default. Weighted score blending needs normalisation and tuning.
- **Reranker**: take the top 50 to 200 fused candidates and rescore with a cross-encoder or learning-to-rank model. It is usually the biggest quality gain and adds tens of milliseconds or more, so bound the candidate count.
- **ANN index trade-offs.** HNSW gives high recall at low latency but lives in memory and is slow to build. IVF-style partitioning and disk-based graph indexes (DiskANN-style) cut memory at some cost in latency or recall. Quantisation (int8, product, or binary) shrinks vectors by 4x to 32x at some recall loss, often recovered by rescoring top candidates at full precision.
- **Filters with ANN** are tricky. Post-filtering the top K can return almost nothing for selective filters. Prefer engines that apply filters during graph traversal, and test with your most selective real filters.
- Embeddings are tied to a model version. Changing the model means re-embedding the corpus into a new index and flipping the alias, exactly like an analyser change.

### Permissions and multi-tenancy

- **Filter by ACL at query time, inside the engine.** Index each document with the principals allowed to see it (user IDs, group IDs, tenant ID). At query time, add a filter for the caller's principals. Post-filtering results in the app breaks pagination, leaks counts through facets, and can return empty pages.
- Groups keep ACL lists short. If a user belongs to thousands of groups, the filter grows large; cache it per user, or index at a coarser level (workspace or folder) and check fine-grained rules on the final page.
- Permission changes are index events and need a freshness target. Revocation should propagate in seconds to minutes, faster than ordinary content updates. Prioritise revocation events in the queue.
- Facets, suggestions, autocomplete, and "did you mean" must use the same filter, or they leak the existence of hidden content.
- Tenancy: shared indexes with mandatory tenant filter and routing for the long tail; dedicated indexes for large or regulated tenants. Enforce the tenant filter in the search API, never in client-supplied query bodies.

## Failure modes

| What fails | Effect | Mitigation |
|---|---|---|
| Pipeline stalls or lags | Stale results, deleted items still visible | Lag metric with alert, replayable queue, reconciliation job comparing counts |
| Out-of-order events | Older version overwrites newer | External versioning on writes; indexer fetches current state |
| Mapping or analyser change needed | Requires full rebuild | Alias-based reindex, measured rebuild time, keep previous index for rollback |
| Deep pagination or huge aggregation | Coordinator memory pressure, cluster-wide latency spike | Offset cap, search-after, aggregation bucket limits, query timeouts |
| Hot shard from skewed routing | One node saturated | Split large tenants into dedicated indexes, routing partitions |
| Node loss | Reduced capacity, recovery traffic | Replicas across zones, throttled recovery, capacity headroom for one node down |
| Post-filtered permissions | Leaked counts or snippets, empty pages | ACL filter inside the query, applied to facets and suggestions too |
| Abusive queries (leading wildcards, huge regexes, scraping) | CPU exhaustion | Disallow or rewrite expensive syntax, query length limits, per-user rate limits, timeouts |
| Embedding service down | Semantic leg fails | Fall back to lexical-only results rather than failing the query |

## Review checklist

- [ ] The search index can be fully rebuilt from the source of truth, and the rebuild time is known.
- [ ] Changes flow through CDC or an outbox, not dual writes, with versioned idempotent indexing.
- [ ] Clients query an alias, and reindexing is a documented zero-downtime procedure.
- [ ] Analysers are chosen per language, including segmentation for Vietnamese, Chinese, Japanese, or Thai where relevant.
- [ ] Shard count is sized from projected data with a stated target shard size, and routing is used where queries share a key.
- [ ] Pagination uses search-after or a cursor; offsets are capped.
- [ ] Permission and tenant filters are applied inside the query, including facets and suggestions.
- [ ] A judged query set and production metrics (zero-result rate, click-through) back every relevance change.
- [ ] Hybrid retrieval, if used, applies filters to both legs and falls back to lexical when the vector leg fails.
- [ ] Query cost limits exist: timeouts, offset caps, aggregation limits, banned expensive syntax, rate limits.

**Red flags:** search treated as the source of truth; app code writing to the database and the index separately; changing an analyser by updating mappings in place; `from=100000`; filtering permissions after the search returns; vector-only search for SKUs and names; one shard per tenant for thousands of tenants; exposing the engine's query DSL to clients; a separate search cluster for 50,000 rows that PostgreSQL could serve.

## Related

- `chapter-13-design-search-autocomplete.md`: prefix suggestions and the high-rate typeahead path.
- `chapter-09-design-web-crawler.md`: when the corpus comes from the open web instead.
- `patterns-data-consistency.md`: outbox, CDC, and derived-store consistency.
- `chapter-05-design-consistent-hashing.md`: routing and partitioning.
- `chapter-04-design-rate-limiter.md`: per-user query limits.
- `case-llm-serving-and-rag.md`: retrieval as the first stage of RAG.
- `case-object-storage.md`: indexing documents stored in buckets.
