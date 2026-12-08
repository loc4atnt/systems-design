# Chapter 2: Back-of-the-Envelope Estimation

## DECISION GATE
**This chapter applies when ANY are true:**
- [ ] System design interview requires capacity/performance estimation
- [ ] Need to estimate QPS, storage, bandwidth, cache, or number of servers
- [ ] Must justify whether a design can meet scale requirements
- [ ] Comparing design alternatives and need quantitative reasoning
- [ ] Interviewer asks "how many machines would you need?" or similar sizing questions

**This chapter does NOT apply when:**
- [ ] The system operates at trivially small scale with no growth expected
- [ ] Discussion is purely about API design or data modeling with no scale concerns
- [ ] Exact production metrics are already provided and no estimation is needed

## DETECTION CHECKLIST
Signs this chapter's knowledge is needed:
- [ ] Design discussion lacks any quantitative reasoning about scale
- [ ] No QPS or storage estimates have been stated
- [ ] Candidate is hand-waving about "it should scale" without numbers
- [ ] Data unit confusion (mixing up KB, MB, GB, TB)
- [ ] No peak-vs-average traffic distinction in the design
- [ ] Availability/SLA requirements have not been quantified
- [ ] Latency expectations are not grounded in real hardware numbers

## PROBLEM -> COMPONENT FIT TABLE
| Problem/Requirement | Component/Technique | Why It Fits | Tradeoff |
|---------------------|---------------------|-------------|----------|
| Need to estimate QPS from user counts | DAU-to-QPS conversion formula | Translates business metrics to engineering metrics | Requires assumptions about DAU/MAU ratio and actions per user |
| Need to size storage over time | Storage accumulation calculation | Projects daily write volume over retention period | Assumes constant growth; real growth is rarely linear |
| Need to estimate peak load | Peak QPS multiplier (2x-10x average) | Accounts for traffic spikes | Multiplier is a rough heuristic; actual peaks vary by domain |
| Need to judge feasibility of in-memory vs. disk | Latency reference numbers | Grounds decisions in real hardware performance | Numbers change over time as hardware improves |
| Need to define uptime commitment | Availability nines table | Translates SLA percentage to concrete downtime budget | Higher nines = exponentially more engineering effort |
| Need to convert between data units | Power-of-2 table | Prevents unit confusion in calculations | Must remember these are powers of 2, not powers of 10 |

## IMPLEMENTATION CHECKLIST

### Before Starting (Scope the Problem)
- [ ] Clarify: What are the Monthly Active Users (MAU)?
- [ ] Clarify: What is the DAU/MAU ratio? (typically 20%-60%)
- [ ] Clarify: What actions does each user perform per day? (reads, writes, uploads)
- [ ] Clarify: What is the average size of each object? (text, image, video)
- [ ] Clarify: What is the data retention period? (1 year, 5 years, forever)
- [ ] Clarify: What availability SLA is required? (99.9%? 99.99%?)
- [ ] Clarify: What are the latency requirements? (sub-100ms? sub-1s?)

### High-Level Design Steps
- [ ] Step 1: State all assumptions explicitly (MAU, DAU ratio, actions/user, object sizes)
  - Verify: Assumptions are written down and reasonable for the domain
- [ ] Step 2: Calculate QPS from DAU and actions per user
  - Verify: Formula is `DAU * actions_per_user / 86400` (seconds in a day)
- [ ] Step 3: Calculate Peak QPS (typically 2x average QPS)
  - Verify: Peak multiplier is stated and justified
- [ ] Step 4: Calculate storage requirements per day
  - Verify: Unit labels are present on every number; math uses consistent units
- [ ] Step 5: Project storage over retention period
  - Verify: Result is in an appropriate unit (TB, PB) and passes sanity check
- [ ] Step 6: Estimate bandwidth requirements
  - Verify: `QPS * average_object_size` gives throughput in MB/s or Gbps
- [ ] Step 7: Estimate cache requirements (if applicable)
  - Verify: Typically cache 20% of daily read traffic (80/20 rule)

### Deep Dive Steps
- [ ] Step 1: Distinguish read QPS vs. write QPS (read:write ratio)
  - Verify: Ratio is stated (e.g., 10:1 for read-heavy systems)
- [ ] Step 2: Factor in replication and redundancy for storage
  - Verify: Multiply raw storage by replication factor (typically 3x)
- [ ] Step 3: Consider compression ratios for network/storage
  - Verify: Compression is fast (~10 us for 1KB) and reduces transfer time

### After Design (Wrap-Up)
- [ ] Verify all numbers have units labeled
- [ ] Verify rounding was used appropriately (no false precision)
- [ ] Verify assumptions are documented and can be revisited
- [ ] Sanity-check final numbers against known systems of similar scale
- [ ] Mention what commonly asked estimations were covered: QPS, peak QPS, storage, cache, number of servers

## KEY CONCEPTS

### Power of Two (Data Volume Units)
**Definition:** Data volume units based on powers of 2. A byte is a sequence of 8 bits. An ASCII character uses one byte of memory (8 bits).
**When to use:** Every time you need to reason about data sizes in a system design estimation.
**When NOT to use:** N/A -- this is foundational knowledge, always applicable.
**Correct usage:** Use the power-of-2 table to convert between units and keep calculations consistent.
**Misuse indicators:** Confusing powers of 2 with powers of 10 (e.g., 1 GB = 1 billion bytes vs. ~1.07 billion bytes); mixing up KB and MB in calculations.

**Reference Table (Table 2-1):**

| Power | Approximate Value | Full Name | Short Name |
|-------|-------------------|-----------|------------|
| 10 | 1 Thousand | 1 Kilobyte | 1 KB |
| 20 | 1 Million | 1 Megabyte | 1 MB |
| 30 | 1 Billion | 1 Gigabyte | 1 GB |
| 40 | 1 Trillion | 1 Terabyte | 1 TB |
| 50 | 1 Quadrillion | 1 Petabyte | 1 PB |

### Latency Numbers Every Programmer Should Know
**Definition:** Reference latency values for common computer operations, originally published by Jeff Dean at Google (2010), updated over time as hardware improves.
**When to use:** When deciding between memory vs. disk, local vs. network, or whether compression is worthwhile.
**When NOT to use:** Do not treat these as exact current values; they are order-of-magnitude guides.
**Correct usage:** Use to compare relative costs of operations and justify architectural choices (e.g., "we should cache this because memory access is ~100ns vs. 10ms for disk seek").
**Misuse indicators:** Quoting these numbers as precise current benchmarks; ignoring that SSD and network speeds have improved significantly since 2010.

**Reference Table (Table 2-2 -- Original 2010 numbers):**

| Operation | Time |
|-----------|------|
| L1 cache reference | 0.5 ns |
| Branch mispredict | 5 ns |
| L2 cache reference | 7 ns |
| Mutex lock/unlock | 100 ns |
| Main memory reference | 100 ns |
| Compress 1KB with Zippy | 10,000 ns = 10 us |
| Send 2KB over 1 Gbps network | 20,000 ns = 20 us |
| Read 1 MB sequentially from memory | 250,000 ns = 250 us |
| Round trip within the same datacenter | 500,000 ns = 500 us |
| Disk seek | 10,000,000 ns = 10 ms |
| Read 1 MB sequentially from the network | 10,000,000 ns = 10 ms |
| Read 1 MB sequentially from disk | 30,000,000 ns = 30 ms |
| Send packet CA -> Netherlands -> CA | 150,000,000 ns = 150 ms |

**Updated 2020 Visualization Numbers (Figure 2-1):**

| Operation | Time |
|-----------|------|
| L1 cache reference | 1 ns |
| Branch mispredict | 3 ns |
| L2 cache reference | 4 ns |
| Mutex lock/unlock | 17 ns |
| Main memory reference | 100 ns |
| Compress 1KB with Zippy | 2,000 ns = 2 us |
| Send 2,000 bytes over commodity network | 44 ns |
| SSD random read | 16,000 ns = 16 us |
| Read 1 MB sequentially from memory | 3,000 ns = 3 us |
| Read 1 MB sequentially from SSD | 49,000 ns = 49 us |
| Disk seek | 2,000,000 ns = 2 ms |
| Read 1 MB sequentially from disk | 825,000 ns = 825 us |
| Round trip within same datacenter | 500,000 ns = 500 us |
| Packet roundtrip CA to Netherlands | 150,000,000 ns = 150 ms |

**Key Conclusions from Latency Numbers:**
1. Memory is fast but the disk is slow.
2. Avoid disk seeks if possible.
3. Simple compression algorithms are fast.
4. Compress data before sending it over the internet if possible.
5. Data centers are usually in different regions, and it takes time to send data between them.

**Time Unit Conversions:**
- 1 ns = 10^-9 seconds
- 1 us = 10^-6 seconds = 1,000 ns
- 1 ms = 10^-3 seconds = 1,000 us = 1,000,000 ns

### Availability Numbers
**Definition:** "High availability is the ability of a system to be continuously operational for a desirably long period of time. High availability is measured as a percentage, with 100% means a service that has 0 downtime. Most services fall between 99% and 100%."
**When to use:** When defining SLAs, choosing redundancy strategies, or evaluating system reliability requirements.
**When NOT to use:** N/A -- availability is always relevant for production systems.
**Correct usage:** Map the required availability percentage to its concrete downtime budget, then design redundancy accordingly.
**Misuse indicators:** Promising five-nines availability without the architecture to support it; not understanding the exponential cost increase between each additional nine.

**SLA Context:** A service level agreement (SLA) formally defines the level of uptime your service will deliver. Cloud providers Amazon, Google, and Microsoft set their SLAs at 99.9% or above. Uptime is traditionally measured in nines -- the more nines, the better.

**Availability Nines Table (Table 2-3):**

| Availability % | Nines | Downtime per Day | Downtime per Year |
|----------------|-------|------------------|-------------------|
| 99% | Two nines | 14.40 minutes | 3.65 days |
| 99.9% | Three nines | 1.44 minutes | 8.77 hours |
| 99.99% | Four nines | 8.64 seconds | 52.60 minutes |
| 99.999% | Five nines | 864.00 milliseconds | 5.26 minutes |
| 99.9999% | Six nines | 86.40 milliseconds | 31.56 seconds |

### Back-of-the-Envelope Estimation Process
**Definition:** "Back-of-the-envelope calculations are estimates you create using a combination of thought experiments and common performance numbers to get a good feel for which designs will meet your requirements" -- Jeff Dean, Google Senior Fellow.
**When to use:** During system design interviews or early-stage architecture planning to validate feasibility.
**When NOT to use:** When exact production capacity planning is needed (use load testing and benchmarking instead).
**Correct usage:** State assumptions, use round numbers, label units, and focus on the process not the precision.
**Misuse indicators:** Spending too long on exact arithmetic; not stating assumptions; omitting units.

**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Quick feasibility check | Imprecise by nature |
| Demonstrates structured thinking in interviews | Depends on quality of assumptions |
| Identifies order-of-magnitude issues early | Real-world traffic patterns are more complex |

## ESTIMATION TEMPLATE

### General QPS Estimation Formula
| Metric | Assumption | Calculation | Result |
|--------|-----------|-------------|--------|
| DAU | MAU and DAU/MAU ratio | MAU * DAU_ratio | DAU count |
| QPS | DAU and actions per user | DAU * actions_per_user / 86,400 | requests/sec |
| Peak QPS | Average QPS | QPS * peak_multiplier (typically 2x) | requests/sec |
| Daily storage | DAU, actions, object size | DAU * actions * object_size | bytes/day |
| N-year storage | Daily storage, retention | daily_storage * 365 * years | bytes total |

### Worked Example: Twitter QPS and Storage (from the book)

**Assumptions:**
- 300 million monthly active users (MAU)
- 50% of users use Twitter daily
- Users post 2 tweets per day on average
- 10% of tweets contain media
- Data is stored for 5 years

**Average tweet size:**
- tweet_id: 64 bytes
- text: 140 bytes
- media: 1 MB

| Metric | Assumption | Calculation | Result |
|--------|-----------|-------------|--------|
| DAU | 300M MAU, 50% daily | 300M * 50% | 150 million |
| Tweets QPS | 150M DAU, 2 tweets/day | 150M * 2 / 24 / 3600 | ~3,500 QPS |
| Peak QPS | 2x average | 2 * 3,500 | ~7,000 QPS |
| Daily media storage | 150M DAU, 2 tweets, 10% media, 1MB each | 150M * 2 * 10% * 1 MB | 30 TB/day |
| 5-year media storage | 30 TB/day, 5 years | 30 TB * 365 * 5 | ~55 PB |

### Handy Conversion Constants
| Constant | Value | Use For |
|----------|-------|---------|
| Seconds per day | 86,400 (~100,000 for rounding) | Converting daily counts to QPS |
| Seconds per month | ~2.5 million | Converting monthly counts to QPS |
| Days per year | 365 | Projecting daily storage to yearly |

## ALGORITHM/TECHNIQUE COMPARISON

### Rounding and Approximation
**How it works:**
1. Replace complex numbers with nearby round numbers
2. Simplify division and multiplication
3. Accept order-of-magnitude accuracy

**Example:** "99,987 / 9.1" becomes "100,000 / 10" = 10,000

**Pros:**
- Saves valuable interview time
- Reduces arithmetic errors
- Interviewers do not expect precision

**Cons:**
- Can compound rounding errors across many steps
- May mask borderline cases

**When to choose this:** Always during interviews. Precision is not expected.

### Unit Labeling Discipline
**How it works:**
1. Every number written down must include its unit
2. Convert all values to the same unit before operating on them
3. Final results should use the most readable unit (e.g., TB not bytes)

**Pros:**
- Eliminates ambiguity ("5" could be 5 KB or 5 MB)
- Catches unit mismatch errors early

**Cons:**
- Slightly more writing

**When to choose this:** Always. "5 MB" is always better than "5".

## DESIGN REVIEW CRITERIA
When reviewing a system design, check:

### Completeness
- [ ] QPS estimate provided for core operations?
- [ ] Peak QPS estimate provided (not just average)?
- [ ] Storage estimate provided with retention period?
- [ ] Bandwidth estimate derived from QPS and object size?
- [ ] Availability SLA stated and mapped to downtime budget?
- [ ] All assumptions explicitly written down?

### Correctness
- [ ] DAU derived from MAU using a stated ratio (not assumed equal)?
- [ ] QPS formula divides by 86,400 (seconds/day), not 24 (hours/day)?
- [ ] Storage uses correct units (not mixing MB and GB)?
- [ ] Peak QPS multiplier is reasonable (2x-10x, depending on domain)?
- [ ] Latency expectations match hardware reality (e.g., not expecting sub-ms disk seeks)?

### Scalability
- [ ] Estimation accounts for growth over the retention period?
- [ ] Numbers reveal whether single-server or distributed architecture is needed?
- [ ] Cache sizing follows a reasonable heuristic (e.g., 20% of daily traffic)?

### Reliability
- [ ] Availability nines requirement is stated?
- [ ] Downtime budget is calculated from the SLA?
- [ ] Replication factor is included in storage estimates?

## RED FLAGS
| Flag | Severity | Why It's Wrong | What to Do Instead |
|------|----------|----------------|-------------------|
| No units on numbers | High | "5" is ambiguous -- could be 5 KB or 5 MB, leading to 1000x errors | Always label: "5 MB" |
| Spending 5+ minutes on exact arithmetic | Medium | Wastes interview time; precision is not expected | Round to nearest power of 10 and simplify |
| No stated assumptions | High | Estimates are unjustifiable without assumptions | Write down every assumption before calculating |
| Confusing MB and GB (off by 1000x) | Critical | Leads to wildly wrong storage/bandwidth estimates | Use the power-of-2 table; double-check unit conversions |
| Only calculating average QPS, ignoring peak | Medium | Systems must handle bursts, not just averages | Always calculate peak QPS (typically 2x-10x average) |
| Using MAU as DAU | High | Overestimates concurrent load by 2x-5x | Apply DAU/MAU ratio (commonly 20%-60%) |
| Ignoring compression for network estimates | Low | Overestimates bandwidth needs | Note that compression is fast (~2-10 us for 1KB) and reduces transfer |

## COMMON MISTAKES
| Mistake | Why People Make It | Reality |
|---------|-------------------|---------|
| Jumping to calculation without stating assumptions | Feels faster | Interviewers want to see structured thinking; assumptions first |
| Performing exact long division by hand | Feels more rigorous | "Precision is not expected. Use round numbers and approximation." |
| Forgetting to label units | Seems obvious in the moment | Ambiguity compounds; you will confuse yourself mid-calculation |
| Not distinguishing read vs. write QPS | Simpler to combine | Read and write paths often have very different scaling strategies |
| Treating estimation as the final answer | It feels quantitative | Back-of-the-envelope is about process and order-of-magnitude, not exact planning |

## SCALING TRIGGERS
| Current State | Bottleneck Signal | Add This | Result |
|---------------|-------------------|----------|--------|
| Estimate shows QPS > 10K | Single server cannot handle load | Load balancer + multiple servers | Distribute request handling |
| Storage estimate > 1 TB/day | Single disk fills up fast | Distributed storage / sharding | Horizontal storage scaling |
| Latency requirement < 10ms but using disk | Disk seek = 2-10 ms | In-memory cache (Redis/Memcached) | Sub-millisecond reads |
| Cross-datacenter calls in hot path | 150ms round-trip CA-to-Netherlands | CDN or regional replicas | Reduce latency to local datacenter round-trip (~500 us) |
| SLA requires 99.99% uptime | Only 52.6 min/year downtime budget | Redundancy, failover, health checks | Meet four-nines availability |

## TRADEOFF EVALUATION
| Decision | Option A | Option B | Choose A When | Choose B When |
|----------|----------|----------|---------------|---------------|
| Memory vs. Disk storage | In-memory (RAM) | On-disk (HDD/SSD) | Data fits in memory and low latency required (100ns vs. 10ms) | Data too large for RAM or durability is primary concern |
| Compress before sending | Compress | Send raw | Data is compressible and network is the bottleneck (compression ~2-10 us, network send much longer) | Data is already compact or CPU is the bottleneck |
| Single server vs. distributed | Single server | Distributed system | QPS and storage fit on one machine | Estimation shows need exceeds single-machine capacity |

## COMPONENT AUDIT TABLE
| Component | Must Have? | Purpose | Missing = What Breaks |
|-----------|-----------|---------|----------------------|
| Written assumptions list | Yes | Foundation for all calculations | Estimates are unjustifiable; interviewer cannot evaluate reasoning |
| QPS estimate | Yes | Determines server and infrastructure count | Cannot size the system |
| Peak QPS estimate | Yes | Determines burst capacity | System fails under traffic spikes |
| Storage estimate | Yes | Determines storage infrastructure needs | Cannot plan for data growth |
| Availability/SLA target | Yes | Determines redundancy and failover requirements | No basis for reliability design |
| Bandwidth estimate | Depends | Determines network infrastructure | Needed when media/large payloads are involved |
| Cache estimate | Depends | Determines in-memory infrastructure | Needed for read-heavy systems |

## FAILURE MODE ANALYSIS
| What Fails | Cascade Effect | Detection | Recovery |
|------------|---------------|-----------|----------|
| Estimation uses wrong units (MB vs GB) | All downstream calculations off by 1000x | Review units on every intermediate result | Re-derive from assumptions with correct units |
| Assumptions are unrealistic (e.g., 100% DAU/MAU) | Over-provisioning or under-provisioning | Compare assumptions to industry benchmarks | Adjust ratio to realistic range (20%-60%) |
| Peak QPS not accounted for | System handles average but crashes on spikes | Monitor QPS during peak hours | Apply peak multiplier (2x minimum) to all capacity planning |

## TERMINOLOGY
| Term | Definition |
|------|-----------|
| Back-of-the-envelope estimation | Estimates created using thought experiments and common performance numbers to evaluate whether designs meet requirements |
| QPS (Queries Per Second) | Number of requests a system handles per second; derived from DAU and actions per user |
| Peak QPS | Maximum expected QPS during traffic spikes; typically 2x average QPS (can be higher) |
| DAU (Daily Active Users) | Number of unique users who use the service in a given day |
| MAU (Monthly Active Users) | Number of unique users who use the service in a given month |
| SLA (Service Level Agreement) | Agreement between service provider and customer that formally defines the level of uptime the service will deliver |
| Availability (nines) | Percentage of time a system is operational; measured in "nines" (e.g., 99.99% = "four nines") |
| Latency | Time delay for an operation to complete; measured in ns, us, or ms |

## RATIONALIZATION COUNTERS
| Excuse | Reality |
|--------|---------|
| "I don't need to estimate, I'll just scale horizontally" | Estimation tells you WHEN and HOW MUCH to scale; without it you're guessing |
| "These latency numbers are outdated so they don't matter" | The relative order of magnitude still holds: memory >> SSD >> disk >> network >> cross-continent |
| "Back-of-the-envelope doesn't need to be precise" | True, but it still needs to be structured: assumptions, formula, units, result |
| "99.9% availability is good enough for everything" | 99.9% = 8.77 hours downtime/year; payment systems or health platforms often need 99.99%+ |
| "I'll just memorize the formulas" | Interviewers test the PROCESS -- stating assumptions, showing work, labeling units -- not memorized answers |

## SKILL CHAIN

### TRIGGERS (When to invoke this chapter's knowledge)
Invoke this when:
- [ ] User asks to estimate QPS, storage, bandwidth, or server count for a system
- [ ] System design discussion needs quantitative justification for architecture decisions
- [ ] Need to compare latency of different storage/network options
- [ ] Need to define or evaluate an SLA/availability target
- [ ] Interview practice involves capacity estimation questions

### PRODUCES (What state exists after applying)
After applying this:
- State: Quantified estimates for QPS, peak QPS, storage, and bandwidth with documented assumptions
- Artifacts: Estimation table with assumptions, calculations, and labeled results; availability target with downtime budget

### NEXT CAPABILITY NEEDED
| If | Then Need | Because |
|----|-----------|---------|
| QPS estimate exceeds single-server capacity | Chapter on scaling (load balancing, horizontal scaling) | Need to distribute the load |
| Storage estimate exceeds single-machine capacity | Chapter on data partitioning / sharding | Need to distribute the data |
| Low-latency requirement identified | Chapter on caching | Need to serve from memory instead of disk/network |
| High availability requirement (99.99%+) | Chapter on reliability / replication | Need redundancy and failover mechanisms |
| System involves multiple data centers | Chapter on CDN or multi-region architecture | Cross-datacenter latency is 150ms+ |

## CSO KEYWORDS
back-of-the-envelope, estimation, capacity planning, QPS, queries per second, peak QPS, storage estimation, bandwidth estimation, power of two, data units, KB, MB, GB, TB, PB, latency numbers, availability, SLA, service level agreement, nines, uptime, downtime, DAU, MAU, daily active users, monthly active users, cache sizing, server count, Jeff Dean, rounding, approximation, units, compression, disk seek, memory reference, datacenter round trip, interview estimation, scalability basics
