# Chapter 9: Design a Web Crawler

## DECISION GATE
**This chapter applies when ANY are true:**
- [ ] System needs to systematically discover and download web pages at scale
- [ ] Building a search engine indexing pipeline
- [ ] Need to archive or monitor web content over time
- [ ] Designing a data-collection system that traverses hyperlinked documents
- [ ] System must crawl billions of pages per month

**This chapter does NOT apply when:**
- [ ] Content is pushed to you (e.g., via webhooks, feeds, or APIs) rather than pulled
- [ ] Only a small, known set of URLs needs to be fetched (simple HTTP client suffices)
- [ ] Single-page or single-site scraping with no link-following required

## DETECTION CHECKLIST
Signs this chapter's knowledge is needed:
- [ ] Design involves following hyperlinks to discover new content
- [ ] System must respect robots.txt and politeness constraints
- [ ] Need to handle billions of URLs without duplication
- [ ] Design lacks a URL frontier or crawl-scheduling component
- [ ] No strategy for detecting duplicate content across pages
- [ ] Crawler overwhelms target hosts with too many concurrent requests
- [ ] No discussion of BFS traversal or URL prioritization
- [ ] Design has no mechanism for re-crawling to maintain freshness

## PROBLEM -> COMPONENT FIT TABLE
| Problem/Requirement | Component/Technique | Why It Fits | Tradeoff |
|---------------------|---------------------|-------------|----------|
| Discover new pages by following links | BFS traversal with FIFO queue | Explores web level-by-level; avoids unbounded depth of DFS | Naive BFS ignores priority and floods single hosts |
| Avoid overwhelming target hosts | Politeness module (back queues) | Ensures only one page at a time per host with delay between requests | Reduces crawl throughput per host |
| Crawl important pages first | Prioritizer (front queues) | Routes URLs into priority-ranked queues; high-priority queues selected more often | Adds complexity; priority computation (PageRank, traffic) is expensive |
| Avoid re-downloading same URL | "URL Seen?" with Bloom filter / hash set | Space-efficient membership test prevents infinite loops and redundant work | Bloom filter has false positives (small miss rate acceptable) |
| Avoid storing duplicate page content | "Content Seen?" with content hashing | Compares hashes instead of character-by-character; 29% of web is duplicate | Hash collisions possible but extremely rare |
| Translate URLs to IP addresses efficiently | DNS Resolver cache | DNS lookups take 10-200ms and block threads; caching eliminates repeated lookups | Cache can serve stale IPs; needs periodic refresh via cron |
| Scale to billions of pages | Distributed crawl across multiple servers | Partitions URL space so each downloader handles a subset | Coordination overhead; need consistent hashing for rebalancing |
| Validate downloaded pages | Content Parser (separate component) | Malformed HTML wastes storage and causes downstream errors | Adds latency to pipeline |
| Store massive volume of pages | Content Storage (disk + memory hybrid) | Disk for bulk; memory for popular/hot content | Disk is slow; memory is limited |
| Handle dynamic JavaScript content | Server-side rendering | Pre-renders pages before parsing to capture dynamically generated links | Resource-intensive; adds processing time |
| Detect and escape spider traps | Max URL length + manual blacklisting | Infinite directory structures produce unbounded URLs | No automatic solution; requires human verification |

## IMPLEMENTATION CHECKLIST

### Before Starting (Scope the Problem)
- [ ] What is the main purpose? (search engine indexing, archiving, mining, monitoring)
- [ ] How many pages per month? (e.g., 1 billion)
- [ ] What content types? (HTML only, or also images, PDFs, video)
- [ ] Should newly added or edited pages be re-crawled?
- [ ] How long must crawled content be stored? (e.g., 5 years)
- [ ] How to handle duplicate content? (ignore duplicates)
- [ ] What are the politeness/legal requirements? (robots.txt compliance, crawl rate)

### High-Level Design Steps
- [ ] Step 1: Define seed URLs as the starting point for the crawl
  - Verify: Seeds are chosen by locality (country) or topic (shopping, sports, etc.) to maximize link coverage
- [ ] Step 2: Design the URL Frontier to manage URLs to be downloaded
  - Verify: Frontier acts as a FIFO queue feeding the HTML Downloader
- [ ] Step 3: Design the HTML Downloader to fetch pages via HTTP
  - Verify: Downloader resolves DNS, respects robots.txt, and downloads HTML content
- [ ] Step 4: Add Content Parser to validate downloaded HTML
  - Verify: Malformed pages are rejected before entering the pipeline
- [ ] Step 5: Add "Content Seen?" deduplication via content hashing
  - Verify: Duplicate content (same hash) is discarded; new content flows to storage and link extraction
- [ ] Step 6: Add Link Extractor to parse hyperlinks from HTML pages
  - Verify: Relative paths are converted to absolute URLs
- [ ] Step 7: Add URL Filter to exclude unwanted URLs (blacklisted sites, certain extensions, error links)
  - Verify: Filtered URLs never enter the frontier
- [ ] Step 8: Add "URL Seen?" check via Bloom filter or hash table
  - Verify: Already-visited URLs are not re-added to the frontier; prevents infinite loops
- [ ] Step 9: Feed new, unseen URLs back into the URL Frontier (completing the loop)
  - Verify: Crawl loop is closed -- seed URLs -> download -> parse -> extract -> filter -> frontier

### Deep Dive Steps
- [ ] Step 1: Choose BFS over DFS for traversal
  - Verify: DFS rejected because web depth can be very large; BFS explores breadth-first via FIFO queue
- [ ] Step 2: Design URL Frontier with front queues (priority) and back queues (politeness)
  - Verify: Front queues rank URLs by PageRank/traffic/update frequency; back queues ensure one-host-at-a-time with delay
- [ ] Step 3: Implement politeness via host-to-queue mapping and per-host worker threads
  - Verify: Queue router maps each hostname to a dedicated FIFO queue (b1..bn); each worker thread downloads only from its assigned queue with a delay between requests
- [ ] Step 4: Implement priority via Prioritizer component feeding priority-ranked front queues (f1..fn)
  - Verify: Front queue selector biases toward higher-priority queues; output feeds into back queue router
- [ ] Step 5: Design hybrid storage for URL Frontier (disk + in-memory buffers)
  - Verify: Majority of URLs on disk; in-memory buffers for enqueue/dequeue; buffers flushed periodically
- [ ] Step 6: Implement robots.txt caching in HTML Downloader
  - Verify: robots.txt downloaded once per site and cached; rules checked before each page fetch
- [ ] Step 7: Implement distributed crawl across multiple servers
  - Verify: URL space partitioned; each downloader responsible for a subset of URLs
- [ ] Step 8: Add DNS cache updated by cron jobs
  - Verify: DNS lookups avoided for previously resolved domains; cache refreshed periodically
- [ ] Step 9: Design for geographic locality
  - Verify: Crawl servers placed close to target hosts to reduce download latency
- [ ] Step 10: Set short timeouts for unresponsive hosts
  - Verify: Crawler moves on after timeout; does not block on slow servers
- [ ] Step 11: Add content deduplication with hashing/checksums
  - Verify: ~30% of web pages are duplicates; hash comparison catches them efficiently

### After Design (Wrap-Up)
- [ ] Discussed server-side rendering for JavaScript-heavy sites
- [ ] Discussed anti-spam filtering for low-quality and spam pages
- [ ] Discussed database replication and sharding for data layer reliability
- [ ] Discussed horizontal scaling with stateless servers
- [ ] Discussed availability, consistency, and reliability tradeoffs
- [ ] Discussed analytics and monitoring for crawl fine-tuning
- [ ] Addressed spider traps (max URL length, manual blacklisting)
- [ ] Addressed data noise (advertisements, code snippets, spam URLs)

## KEY CONCEPTS

### BFS Traversal
**Definition:** Breadth-first search is the standard traversal algorithm for web crawlers, implemented by a first-in-first-out (FIFO) queue. The web is modeled as a directed graph where web pages are nodes and hyperlinks (URLs) are edges.
**When to use:** Any web crawling system that follows links to discover new pages.
**When NOT to use:** When only a fixed, known set of URLs needs downloading (no link following).
**Correct usage:** Use a FIFO queue; augment with priority and politeness via the URL Frontier.
**Misuse indicators:**
- Using DFS instead (depth can be very deep, risk of spider traps)
- Using a plain FIFO with no prioritization or politeness enforcement
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Explores pages level-by-level, limiting depth | Naive BFS treats all URLs equally (no priority) |
| Simple to implement with a FIFO queue | Without politeness, floods same-host URLs in parallel |

### URL Frontier
**Definition:** A data structure that stores URLs to be downloaded. It is an important component to ensure politeness, URL prioritization, and freshness. It contains two modules: front queues (manage prioritization) and back queues (manage politeness).
**When to use:** Any crawler that needs to manage download order, respect host limits, or prioritize important pages.
**When NOT to use:** Trivially small crawls where a simple queue suffices.
**Correct usage:** Front queues rank by priority (PageRank, traffic, update frequency); back queues enforce one-host-at-a-time via host-to-queue mapping with worker threads and inter-request delays.
**Misuse indicators:**
- Single flat queue with no host-awareness (leads to impolite crawling)
- All URLs treated at same priority (wastes crawl budget on low-value pages)
- Entire frontier in memory (not scalable; hundreds of millions of URLs in production)
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Enforces politeness and priority simultaneously | Complex two-tier queue architecture |
| Hybrid disk/memory storage scales to hundreds of millions of URLs | Disk I/O can become bottleneck without in-memory buffers |

### Politeness
**Definition:** A web crawler should avoid sending too many requests to the same hosting server within a short period. Sending too many requests is considered "impolite" or even treated as a denial-of-service (DOS) attack.
**When to use:** Always -- every production crawler must enforce politeness.
**When NOT to use:** Never skip politeness in production.
**Correct usage:** Download one page at a time from the same host. Add a delay between two download tasks. Maintain a mapping from website hostnames to download (worker) threads. Each worker thread has a separate FIFO queue and only downloads URLs from that queue.
**Misuse indicators:**
- Multiple threads downloading from the same host concurrently
- No delay between requests to the same host
- No host-to-queue mapping
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Avoids being blocked or causing DOS on target sites | Reduces per-host throughput |
| Maintains good relationship with web hosts | Increases total crawl time for a single domain |

### Content Deduplication ("Content Seen?")
**Definition:** A data structure that eliminates data redundancy by detecting whether new content has previously been stored. Online research reveals that 29% of web pages are duplicated content. An efficient approach is to compare hash values of web pages rather than character-by-character comparison.
**When to use:** Any crawler storing page content where duplicates waste storage and processing.
**When NOT to use:** When every fetched page must be stored regardless (e.g., change-tracking archives).
**Correct usage:** Compute a hash/checksum of each downloaded page; compare against stored hashes; discard if match found.
**Misuse indicators:**
- Character-by-character comparison (too slow at scale)
- No deduplication at all (wastes ~30% storage)
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Eliminates ~30% redundant storage | Hash collisions theoretically possible (extremely rare) |
| Fast comparison via hash lookup | Requires maintaining a hash index |

### URL Deduplication ("URL Seen?")
**Definition:** A data structure that keeps track of URLs that have been visited before or are already in the Frontier. Helps avoid adding the same URL multiple times, which can increase server load and cause potential infinite loops.
**When to use:** Every crawler must track visited URLs.
**When NOT to use:** Never skip this -- mandatory component.
**Correct usage:** Bloom filter or hash table to check membership before adding a URL to the frontier.
**Misuse indicators:**
- No URL deduplication (causes infinite loops, redundant downloads)
- Using an exact-match database lookup for every URL (too slow at billions scale)
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Bloom filter is extremely space-efficient | Bloom filter has false positives (some URLs skipped unnecessarily) |
| Prevents infinite crawl loops | Hash table requires more memory but has no false positives |

### Robots.txt (Robots Exclusion Protocol)
**Definition:** A standard used by websites to communicate with crawlers. It specifies what pages crawlers are allowed to download. Before attempting to crawl a web site, a crawler should check its corresponding robots.txt first and follow its rules.
**When to use:** Always -- compliance is both ethical and practical (sites may block non-compliant crawlers).
**When NOT to use:** Never skip in production.
**Correct usage:** Download and cache robots.txt for each site; check rules before fetching any page; refresh cache periodically.
**Misuse indicators:**
- Fetching robots.txt on every single page request (wasteful)
- Ignoring robots.txt entirely
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Legal/ethical compliance; avoids being blocked | Some valuable content may be disallowed |
| Caching reduces overhead | Stale cache may miss updated rules |

### Distributed Crawling
**Definition:** To achieve high performance, crawl jobs are distributed into multiple servers, and each server runs multiple threads. The URL space is partitioned into smaller pieces so each downloader is responsible for a subset of the URLs.
**When to use:** When crawl volume exceeds what a single machine can handle (billions of pages).
**When NOT to use:** Small-scale crawls that fit on a single server.
**Correct usage:** Partition URL space; use consistent hashing so downloader servers can be added/removed without full redistribution.
**Misuse indicators:**
- Single-server design for billion-page crawl
- No consistent hashing for load distribution (adding/removing servers reshuffles everything)
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Linearly scales throughput with more servers | Coordination overhead; network partitions |
| Consistent hashing enables elastic scaling | Requires shared URL Frontier or partitioned frontier |

## ARCHITECTURE WALKTHROUGH

### Component Map
| Component | Role | Technology Options |
|-----------|------|-------------------|
| Seed URLs | Starting points for the crawl | Curated list by locality or topic |
| URL Frontier | Stores URLs to be downloaded; manages priority and politeness | Custom two-tier queue (front + back), hybrid disk/memory |
| HTML Downloader | Fetches web pages via HTTP | Multi-threaded downloader, distributed across servers |
| DNS Resolver | Translates URLs to IP addresses | Local DNS cache updated by cron jobs |
| Content Parser | Validates downloaded HTML; rejects malformed pages | Separate component to avoid slowing crawl servers |
| Content Seen? | Detects duplicate page content via hashing | Hash/checksum comparison (e.g., Rabin fingerprinting) |
| Content Storage | Stores HTML content | Disk for bulk storage, memory for popular content |
| Link Extractor | Parses hyperlinks from HTML; converts relative to absolute URLs | HTML parser library |
| URL Filter | Excludes blacklisted sites, unwanted extensions, error links | Configurable rule engine |
| URL Seen? | Tracks visited/enqueued URLs to prevent duplicates and loops | Bloom filter or hash table |
| URL Storage | Persists already-visited URLs | Database or key-value store |

### Data Flow
1. Seed URLs are added to the URL Frontier
2. HTML Downloader fetches a list of URLs from the URL Frontier
3. HTML Downloader gets IP addresses from the DNS Resolver and downloads pages
4. Content Parser parses HTML pages and checks for malformed content
5. Parsed and validated content is passed to the "Content Seen?" component
6. "Content Seen?" checks if the HTML page is already in Content Storage
   - If duplicate: page is discarded
   - If new: content is stored and passed to Link Extractor
7. Link Extractor extracts links from HTML pages
8. Extracted links are passed to URL Filter
9. After filtering, links are passed to the "URL Seen?" component
10. "URL Seen?" checks if the URL has already been processed
    - If seen: URL is discarded
    - If new: URL is added to the URL Frontier
11. Cycle repeats from step 2

### Data Model
| Table/Store | Fields | Purpose |
|-------------|--------|---------|
| URL Frontier (front queues) | url, priority_score, queue_id | Priority-ranked queues for URL scheduling |
| URL Frontier (back queues) | url, hostname, queue_id | Per-host FIFO queues for politeness |
| Host-to-Queue Mapping | hostname, queue_id | Maps each host to its dedicated back queue |
| Content Storage | url, content_hash, html_body, crawl_timestamp | Stores downloaded HTML pages |
| URL Storage | url, content_hash, last_crawled | Tracks all visited URLs |
| Robots.txt Cache | hostname, rules, last_fetched | Cached robots.txt per domain |
| DNS Cache | hostname, ip_address, ttl, last_updated | Cached DNS resolutions |

## ALGORITHM/TECHNIQUE COMPARISON

### DFS (Depth-First Search)
**How it works:**
1. Start at a seed URL
2. Follow the first link found on each page, going deeper before exploring siblings
3. Backtrack when a dead end is reached

**Pros:**
- Low memory usage (only stores current path)

**Cons:**
- Depth of the web can be very deep -- risk of getting stuck
- Easily trapped by spider traps (infinite directory structures)
- Does not discover breadth of content efficiently

**When to choose this:** Almost never for web crawling.

### BFS (Breadth-First Search)
**How it works:**
1. Start with seed URLs in a FIFO queue
2. Dequeue a URL, download the page, extract all links
3. Enqueue newly discovered links at the back of the queue
4. Repeat until queue is empty or crawl budget exhausted

**Pros:**
- Explores web level-by-level, naturally limiting depth
- Commonly used by web crawlers in practice

**Cons:**
- Naive BFS does not prioritize URLs (all treated equally)
- Naive BFS can flood a single host (most links on a page point to same domain)

**When to choose this:** Default choice for web crawlers; augment with URL Frontier for priority and politeness.

### Summary Comparison Table
| Approach | Best For | Weakness | Real-World Usage |
|----------|----------|----------|-----------------|
| DFS | Deep exploration of narrow sites | Can get stuck in infinite depth; spider traps | Rarely used for general crawling |
| BFS | Broad discovery of web content | No priority; can be impolite without frontier | Standard for search engine crawlers (with frontier augmentation) |

## DESIGN REVIEW CRITERIA
When reviewing a system design, check:

### Completeness
- [ ] Seed URL selection strategy defined?
- [ ] URL Frontier present with both priority and politeness modules?
- [ ] HTML Downloader with DNS resolution?
- [ ] Content Parser for validation?
- [ ] Content deduplication ("Content Seen?") via hashing?
- [ ] Link Extractor with relative-to-absolute URL conversion?
- [ ] URL Filter for blacklisted/unwanted URLs?
- [ ] URL deduplication ("URL Seen?") via Bloom filter or hash table?
- [ ] Content Storage with disk + memory hybrid?
- [ ] Robots.txt compliance and caching?

### Correctness
- [ ] BFS chosen over DFS with justification?
- [ ] Politeness enforced: one host at a time per worker thread with delay?
- [ ] URL Frontier has two tiers: front queues (priority) and back queues (politeness)?
- [ ] Content hashing used (not character-by-character comparison)?
- [ ] DNS cache refreshed periodically (not stale indefinitely)?

### Scalability
- [ ] Distributed crawl across multiple servers?
- [ ] URL space partitioned among downloaders?
- [ ] URL Frontier uses hybrid disk/memory (not all in-memory)?
- [ ] Consistent hashing for adding/removing downloader servers?
- [ ] Horizontal scaling path defined for download workers?

### Reliability
- [ ] Consistent hashing distributes load and handles server failures?
- [ ] Crawl states and data saved to storage for crash recovery?
- [ ] Exception handling: crawler handles errors gracefully without crashing?
- [ ] Data validation in place to prevent system errors?
- [ ] Short timeouts for unresponsive hosts?

## COMPONENT AUDIT TABLE
| Component | Must Have? | Purpose | Missing = What Breaks |
|-----------|-----------|---------|----------------------|
| Seed URLs | Yes | Starting points for crawl | Crawler has nowhere to begin |
| URL Frontier | Yes | Manages download scheduling, priority, politeness | Crawler is impolite, unordered, and floods hosts |
| HTML Downloader | Yes | Fetches pages from the internet | No content is retrieved |
| DNS Resolver / Cache | Yes | Translates URLs to IPs efficiently | DNS lookups block threads (10-200ms each); massive slowdown |
| Content Parser | Yes | Validates HTML; rejects malformed pages | Bad HTML wastes storage and causes downstream errors |
| Content Seen? | Yes | Deduplicates page content via hashing | ~30% redundant storage; wasted processing |
| Content Storage | Yes | Persists downloaded HTML | No durable page storage |
| Link Extractor | Yes | Extracts hyperlinks for continued crawling | Crawler cannot discover new pages beyond seeds |
| URL Filter | Yes | Excludes unwanted URLs | Crawler wastes resources on blacklisted/irrelevant pages |
| URL Seen? | Yes | Prevents duplicate URL processing | Infinite loops; redundant downloads; server overload |
| URL Storage | Yes | Persists visited URL set | Cannot track what has been crawled |
| Politeness module (back queues) | Yes | One-host-at-a-time with delay | Treated as DOS attack; blocked by websites |
| Prioritizer (front queues) | Yes | Crawls important pages first | Wastes crawl budget on low-value pages |
| Robots.txt cache | Yes | Respects site crawl rules | Legal/ethical violations; blocked by sites |
| Distributed crawl servers | Depends | Parallelizes crawl across machines | Needed when single server cannot handle volume |

## TRADEOFF EVALUATION
| Decision | Option A | Option B | Choose A When | Choose B When |
|----------|----------|----------|---------------|---------------|
| Traversal algorithm | BFS | DFS | Almost always for web crawling (default) | Never for general web crawling (depth too large) |
| URL dedup structure | Bloom filter | Hash table | Memory is constrained; small false-positive rate acceptable | Need zero false positives; memory is available |
| Content dedup method | Hash comparison | Character-by-character | Always at scale (billions of pages) | Extremely small, exact-match required scenarios |
| URL Frontier storage | All in-memory | Hybrid disk + memory buffers | Frontier is small (millions of URLs or fewer) | Frontier is large (hundreds of millions+); production crawlers |
| Crawl architecture | Single server | Distributed multi-server | Small-scale crawl; prototype | Billions of pages; production search engine |
| Content storage | All disk | Disk + memory (hot content in memory) | Budget-constrained; latency not critical | Need low-latency access to popular content |
| DNS resolution | Live lookup every time | Cached with periodic cron refresh | Tiny crawl with few domains | Production crawl; DNS is 10-200ms bottleneck |
| Spider trap handling | Max URL length only | Max URL length + manual blacklist | Automated-only approach acceptable | Known problematic sites need explicit exclusion |

## RED FLAGS
| Flag | Severity | Why It's Wrong | What to Do Instead |
|------|----------|----------------|-------------------|
| No politeness enforcement | Critical | Crawler floods hosts; treated as DOS attack; gets blocked | Implement back queues with host-to-worker mapping and inter-request delay |
| Using DFS for web crawling | High | Web depth is unbounded; gets stuck in spider traps | Use BFS with URL Frontier |
| No URL deduplication | High | Infinite loops; same pages downloaded repeatedly | Add "URL Seen?" with Bloom filter or hash table |
| No content deduplication | Medium | ~30% wasted storage and processing | Add "Content Seen?" with hash comparison |
| Entire URL Frontier in memory | High | Not scalable; hundreds of millions of URLs in production | Use hybrid disk + memory buffer approach |
| No robots.txt compliance | Critical | Legal/ethical violation; crawler will be blocked | Cache and check robots.txt before every fetch |
| Single-server architecture for billion-page crawl | High | Cannot meet throughput requirements | Distribute across multiple servers with consistent hashing |
| No DNS caching | Medium | DNS lookups (10-200ms) block threads; major bottleneck | Maintain DNS cache updated by cron jobs |
| No content parsing/validation | Medium | Malformed HTML wastes storage and breaks downstream | Add Content Parser as separate validation component |
| No URL filtering | Low-Medium | Wastes crawl budget on blacklisted/irrelevant content | Add URL Filter for unwanted extensions, domains, error links |

## COMMON MISTAKES
| Mistake | Why People Make It | Reality |
|---------|-------------------|---------|
| Jumping to solution without scoping | Web crawler seems straightforward | Scale matters enormously: school project vs. billion-page production system are completely different designs |
| Treating URL Frontier as a simple FIFO queue | BFS uses a FIFO queue | Production frontiers need two tiers: front queues for priority and back queues for politeness |
| Ignoring politeness | Focused on throughput | Without politeness, crawler is treated as DOS attack and blocked |
| Forgetting content deduplication | Assume all pages are unique | 29% of web pages are duplicates; massive waste without dedup |
| Character-by-character content comparison | Seems like the obvious correctness check | Far too slow at scale; use hash/checksum comparison |
| Putting everything in memory | Simpler architecture | URL Frontier alone can have hundreds of millions of entries; disk + memory hybrid required |
| Not discussing spider traps | Not an obvious concern | Infinite directory structures can trap crawlers indefinitely; need max URL length and manual intervention |
| Single DNS resolver without caching | DNS seems like a solved problem | DNS is synchronous, takes 10-200ms, and blocks threads; caching is essential |

## SCALING TRIGGERS
| Current State | Bottleneck Signal | Add This | Result |
|---------------|-------------------|----------|--------|
| Single-server crawler | Cannot reach target pages/month; CPU/network saturated | Distributed crawl across multiple servers | Linear throughput increase with server count |
| Live DNS lookups | Threads blocked waiting for DNS (10-200ms per lookup) | DNS cache with cron-based refresh | Eliminates DNS latency for known domains |
| URL Frontier all in memory | Memory exhaustion; OOM errors | Hybrid disk + memory buffers for frontier | Scales to hundreds of millions of URLs |
| Single FIFO queue | Important pages not crawled promptly; hosts overwhelmed | Two-tier URL Frontier (front priority + back politeness queues) | High-value pages crawled first; hosts not flooded |
| No content dedup | Storage growing faster than expected; ~30% waste | Content hashing ("Content Seen?") | ~30% storage reduction |
| Content on disk only | High latency for popular pages | Memory cache for hot/popular content | Reduced access latency for frequently accessed pages |
| Fixed set of crawl servers | Adding/removing servers causes full URL redistribution | Consistent hashing for URL partitioning | Elastic scaling; minimal redistribution on topology change |
| Stale crawled content | Index serves outdated pages | Freshness strategy: recrawl based on update history, prioritize important pages | Content stays current |

## FAILURE MODE ANALYSIS
| What Fails | Cascade Effect | Detection | Recovery |
|------------|---------------|-----------|----------|
| DNS Resolver down | All URL resolution fails; crawl halts | DNS lookup timeouts; no new pages downloaded | Use DNS cache as fallback; switch to backup DNS resolver |
| Downloader server crashes | Subset of URL space not being crawled | Monitoring: no progress on assigned URL partition | Consistent hashing redistributes URLs to remaining servers; reload crawl state from storage |
| URL Frontier disk full | Cannot enqueue new URLs; crawl stalls | Disk space monitoring; queue depth alerts | Add storage; purge low-priority URLs; scale frontier storage |
| Content Storage failure | Downloaded pages lost | Storage health checks; write failure alerts | Replication ensures redundancy; re-crawl lost URLs |
| Spider trap encountered | Crawler stuck generating infinite URLs for one site | Unusually high URL count for single domain; URL length growing | Max URL length cutoff; manual blacklist of trap domain |
| Target host unresponsive | Worker thread blocked indefinitely | Request timeout monitoring | Short timeout; crawler moves to next URL; retries later |
| Bloom filter false positive spike | Valid URLs skipped; incomplete crawl | Crawl coverage monitoring; known URLs not appearing in results | Rebuild Bloom filter with larger capacity; lower false-positive rate |
| robots.txt cache stale | Crawler accesses newly disallowed pages or misses newly allowed pages | Periodic cache TTL checks | Refresh robots.txt cache on schedule |

## ESTIMATION TEMPLATE
| Metric | Assumption | Calculation | Result |
|--------|-----------|-------------|--------|
| Pages per month | Given requirement | -- | 1 billion pages/month |
| QPS (average) | 1B pages / 30 days / 24 hrs / 3600 sec | 1,000,000,000 / 2,592,000 | ~400 pages/sec |
| Peak QPS | 2x average | 400 * 2 | ~800 pages/sec |
| Average page size | Typical HTML page | -- | 500 KB |
| Monthly storage | 1B pages * 500 KB | 1,000,000,000 * 500 KB | 500 TB/month |
| 5-year storage | 500 TB * 12 months * 5 years | 500 * 60 | 30 PB |

## TERMINOLOGY
| Term | Definition |
|------|-----------|
| Web crawler | A robot or spider used by search engines to discover new or updated content on the web by downloading pages and following links |
| Seed URLs | Starting points for the crawl process; selected by locality or topic to maximize link coverage |
| URL Frontier | Data structure that stores URLs to be downloaded; manages prioritization (front queues) and politeness (back queues) |
| Front queues | Priority-ranked queues in the URL Frontier; managed by a Prioritizer component that scores URLs by PageRank, traffic, or update frequency |
| Back queues | Per-host FIFO queues in the URL Frontier that enforce politeness; each queue mapped to one hostname via a mapping table |
| Politeness | Constraint that a crawler should not send too many requests to the same host in a short period; enforced via per-host queues and inter-request delays |
| BFS (Breadth-First Search) | Graph traversal algorithm commonly used by crawlers; explores pages level-by-level using a FIFO queue |
| DFS (Depth-First Search) | Graph traversal algorithm that follows links deeply before backtracking; not recommended for web crawling due to unbounded depth |
| Content Seen? | Deduplication component that compares content hashes to detect duplicate pages (~29% of web is duplicate) |
| URL Seen? | Deduplication component (Bloom filter or hash table) that tracks visited URLs to prevent infinite loops and redundant downloads |
| Robots.txt | Robots Exclusion Protocol; a file on websites specifying what pages crawlers are allowed to download |
| Spider trap | A web page that causes a crawler to enter an infinite loop, e.g., via infinite deep directory structures |
| DNS Resolver | Component that translates URLs to IP addresses; cached locally to avoid 10-200ms lookup latency |
| Consistent hashing | Technique for distributing URLs among downloader servers; allows adding/removing servers with minimal redistribution |
| Content Storage | Storage system for HTML content; uses disk for bulk and memory for popular content |
| URL Storage | Persistent store of already-visited URLs |
| Bloom filter | Space-efficient probabilistic data structure for set membership testing; has false positives but no false negatives |
| Queue router | Component that ensures each back queue only contains URLs from the same host |
| Prioritizer | Component that computes URL priority based on PageRank, traffic, update frequency, etc. |
| Server-side rendering | Pre-rendering JavaScript-heavy pages on the server to capture dynamically generated links before parsing |

## RATIONALIZATION COUNTERS
| Excuse | Reality |
|--------|---------|
| "A simple FIFO queue is enough for the frontier" | Production frontiers need two tiers: front queues for priority and back queues for politeness; a flat FIFO is impolite and wastes crawl budget |
| "We don't need politeness -- we control the crawl rate" | Without per-host enforcement, BFS naturally floods same-domain links; websites will block you or treat it as DOS |
| "DFS is fine since we can set a depth limit" | BFS is the standard for web crawlers; even with depth limits, DFS explores narrow paths instead of discovering breadth of content |
| "We can skip content deduplication" | 29% of web pages are duplicates; you are wasting ~30% of storage and processing without it |
| "We don't need to discuss robots.txt" | Robots.txt compliance is a fundamental ethical and practical requirement; non-compliant crawlers get blocked |
| "Single server is enough" | At 1B pages/month, you need ~400 QPS average and 30 PB over 5 years; single server cannot handle this |
| "DNS is fast, no need to cache" | DNS lookups are 10-200ms and synchronous, blocking threads; caching is essential for performance |
| "Spider traps won't happen" | The web is full of traps; infinite directory structures are common; need max URL length and manual blacklisting |

## SKILL CHAIN

### TRIGGERS (When to invoke this chapter's knowledge)
Invoke this when:
- [ ] User asks about designing a web crawler, spider, or scraping system
- [ ] System needs to systematically discover and download web content at scale
- [ ] Design involves following hyperlinks to discover new pages
- [ ] Need to build a search engine indexing pipeline
- [ ] Designing a web archiving or web monitoring system
- [ ] Discussion involves URL scheduling, crawl politeness, or content deduplication

### PRODUCES (What state exists after applying)
After applying this:
- State: Complete web crawler architecture with URL Frontier (priority + politeness), HTML Downloader, content/URL deduplication, distributed crawl design, and robustness measures
- Artifacts: Component diagram, data flow (11-step crawl loop), URL Frontier two-tier design, back-of-envelope estimates, politeness and priority queue architecture

### NEXT CAPABILITY NEEDED
| If | Then Need | Because |
|----|-----------|---------|
| Crawled content needs to be searchable | Search/indexing system design | Crawler produces raw content; need inverted index and ranking |
| Distributing URLs across downloader servers | Consistent hashing (Chapter 5) | Need to partition URL space with minimal redistribution on scale changes |
| Content storage grows to petabytes | Distributed storage / sharding | Single storage node cannot hold 30 PB |
| Need to rank crawled pages | PageRank or relevance scoring | Prioritizer needs a ranking signal for front queues |
| JavaScript-heavy sites not yielding links | Server-side / dynamic rendering | Static HTML parsing misses dynamically generated links |
| Spam pages polluting crawl results | Anti-spam / content quality filtering | Finite crawl budget should not be wasted on low-quality pages |

## CSO KEYWORDS
web crawler, spider, bot, crawling, BFS, breadth-first search, DFS, depth-first search, URL frontier, seed URLs, politeness, robots.txt, robots exclusion protocol, content deduplication, URL deduplication, bloom filter, content seen, URL seen, HTML downloader, DNS resolver, DNS cache, link extractor, URL filter, content parser, content storage, distributed crawl, consistent hashing, spider trap, web scraping, search engine indexing, web archiving, web mining, web monitoring, PageRank, URL prioritization, crawl freshness, crawl scheduling, queue router, back queue, front queue, prioritizer, server-side rendering, dynamic rendering
