# Chapter 7: Design a Unique ID Generator in Distributed Systems

## DECISION GATE
**This chapter applies when ANY are true:**
- [ ] System needs to generate unique IDs across multiple servers or services
- [ ] Auto-increment primary keys from a single database are insufficient at scale
- [ ] IDs must be globally unique without centralized coordination
- [ ] IDs must be sortable by time (roughly ordered)
- [ ] System must generate >10,000 IDs per second
- [ ] Distributed database or microservice architecture requires unique identifiers

**This chapter does NOT apply when:**
- [ ] Single-server deployment with a single database handling all ID generation
- [ ] No requirement for time-ordered or sortable IDs
- [ ] UUIDs (128-bit, non-numeric, non-sortable) fully satisfy the requirements
- [ ] ID generation rate is trivially low (e.g., <100/sec on one machine)

## DETECTION CHECKLIST
Signs this chapter's knowledge is needed:
- [ ] Design uses auto_increment in a distributed database setup
- [ ] No strategy for generating unique IDs across multiple nodes
- [ ] IDs are required to be both unique and time-sortable but no mechanism is described
- [ ] Single ticket server or single database is the sole source of IDs (single point of failure)
- [ ] Design mentions UUIDs but requirements call for 64-bit numeric sortable IDs
- [ ] No discussion of ID collision risk in a multi-server environment
- [ ] System needs to scale ID generation horizontally

## PROBLEM -> COMPONENT FIT TABLE
| Problem/Requirement | Component/Technique | Why It Fits | Tradeoff |
|---------------------|---------------------|-------------|----------|
| Unique IDs across distributed servers | Twitter Snowflake | Combines timestamp, datacenter, machine, and sequence into 64-bit ID; no coordination needed | 69-year timestamp limit; requires clock synchronization |
| Simple unique IDs, no sortability needed | UUID | 128-bit, generated independently per server, extremely low collision probability | Not 64-bit, not numeric, not time-sortable |
| Numeric auto-increment IDs at moderate scale | Ticket Server | Centralized auto_increment; simple to implement | Single point of failure; bottleneck at scale |
| Basic distributed ID without coordination | Multi-master replication | Uses DB auto_increment with step size = k (number of servers) | IDs not time-sorted across servers; hard to add/remove servers |
| Time-sortable 64-bit numeric IDs at high throughput | Snowflake (recommended) | 41-bit timestamp ensures time ordering; 12-bit sequence supports 4096 IDs/ms per machine | Depends on clock sync (NTP); epoch expires after ~69 years |

## IMPLEMENTATION CHECKLIST

### Before Starting (Scope the Problem)
- [ ] What are the characteristics of unique IDs? (unique, sortable, numeric?)
- [ ] Do IDs need to increment by exactly 1, or just be roughly time-ordered?
- [ ] Do IDs contain only numerical values?
- [ ] What is the bit-length requirement? (e.g., 64-bit)
- [ ] What is the scale? (e.g., 10,000 IDs per second)
- [ ] Are IDs ordered by date?
- [ ] How many datacenters and machines are involved?

### High-Level Design Steps
- [ ] Step 1: Enumerate candidate approaches (multi-master replication, UUID, ticket server, Snowflake)
  - Verify: Each approach is evaluated against requirements (uniqueness, 64-bit, numeric, time-sorted, throughput)
- [ ] Step 2: Eliminate approaches that fail key requirements
  - Verify: UUID fails 64-bit and sortability; multi-master fails time ordering; ticket server fails availability
- [ ] Step 3: Select Snowflake approach and define the 64-bit ID layout
  - Verify: All 64 bits are accounted for (1 sign + 41 timestamp + 5 datacenter + 5 machine + 12 sequence)
- [ ] Step 4: Define the epoch (custom epoch close to system launch date)
  - Verify: Epoch choice maximizes usable time range (~69 years from epoch)

### Deep Dive Steps
- [ ] Step 1: Assign datacenter IDs and machine IDs at startup
  - Verify: IDs are fixed at startup; changes require careful review to avoid ID conflicts
- [ ] Step 2: Implement timestamp generation (milliseconds since custom epoch)
  - Verify: Timestamps grow with time, making IDs sortable by time
- [ ] Step 3: Implement sequence number logic (increment per millisecond, reset to 0 each ms)
  - Verify: Sequence supports up to 4096 IDs per millisecond per machine
- [ ] Step 4: Handle clock synchronization across servers
  - Verify: NTP or equivalent solution is in place; understand clock drift risks
- [ ] Step 5: Consider section length tuning based on use case
  - Verify: Low concurrency = fewer sequence bits, more timestamp bits; high concurrency = more sequence bits

### After Design (Wrap-Up)
- [ ] Addressed clock synchronization problem (NTP as solution)
- [ ] Discussed section length tuning for different concurrency and longevity needs
- [ ] Discussed high availability (ID generator is mission-critical)
- [ ] Addressed epoch expiration (~69 years) and migration strategy
- [ ] Confirmed IDs are unique, numeric, 64-bit, time-sortable, and support >10K IDs/sec

## KEY CONCEPTS

### Multi-Master Replication
**Definition:** Uses databases' auto_increment feature, increasing the next ID by k (where k is the number of database servers) instead of by 1. Each server generates IDs in its own sequence (e.g., server 1: 1, 3, 5...; server 2: 2, 4, 6...).
**When to use:** Small-scale systems already using multiple database replicas where time-ordering is not required.
**When NOT to use:** When IDs must be time-sorted; when servers are frequently added or removed; multi-datacenter deployments.
**Correct usage:** Fixed number of database servers, each with a known offset and step size.
**Misuse indicators:** Attempting to add or remove servers without reconfiguring step sizes; expecting time-ordered IDs across servers.
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Leverages existing DB auto_increment | Hard to scale with multiple data centers |
| Simple to understand | IDs do not go up with time across multiple servers |
| Scales with number of DB servers | Does not scale well when a server is added or removed |

### UUID (Universally Unique Identifier)
**Definition:** A 128-bit number used to identify information in computer systems. Has a very low probability of collision -- "after generating 1 billion UUIDs every second for approximately 100 years would the probability of creating a single duplicate reach 50%."
**When to use:** When uniqueness is the only requirement; no need for time-ordering, numeric-only, or 64-bit constraint; when zero coordination between servers is essential.
**When NOT to use:** When IDs must be 64-bit; when IDs must be numeric only; when IDs must be time-sortable.
**Correct usage:** Each web server generates UUIDs independently with its own ID generator.
**Misuse indicators:** Using UUIDs when requirements specify 64-bit numeric sortable IDs; treating UUIDs as sortable by time.
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Simple to generate | IDs are 128 bits long (not 64-bit) |
| No coordination between servers needed | IDs do not go up with time |
| Easy to scale (each server generates its own) | IDs could be non-numeric |
| Extremely low collision probability | Not suitable when sortability is required |

### Ticket Server
**Definition:** A centralized server that uses a single database's auto_increment feature to generate unique sequential IDs. Developed by Flickr for generating distributed primary keys.
**When to use:** Small to medium-scale applications; when numeric sequential IDs are needed; when simplicity of implementation is valued.
**When NOT to use:** Large-scale systems where a single point of failure is unacceptable; when high availability is critical.
**Correct usage:** Single centralized database server issuing IDs to all web servers.
**Misuse indicators:** Relying on a single ticket server without redundancy; using for high-throughput systems where the centralized server becomes a bottleneck.
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Numeric IDs | Single point of failure |
| Easy to implement | Becomes bottleneck at scale |
| Works for small to medium-scale applications | Multiple ticket servers introduce data synchronization challenges |

### Twitter Snowflake
**Definition:** A divide-and-conquer approach that composes a 64-bit ID from multiple sections: 1 sign bit, 41 timestamp bits, 5 datacenter ID bits, 5 machine ID bits, and 12 sequence number bits. Designed by Twitter to generate unique, time-sortable, 64-bit numeric IDs at scale.
**When to use:** When IDs must be unique, numeric, 64-bit, time-sortable, and generated at high throughput (>10K/sec) in a distributed system.
**When NOT to use:** When simplicity is paramount and scale is trivial; when 69-year epoch limit is a concern without a migration plan.
**Correct usage:** Datacenter and machine IDs fixed at startup; timestamp from custom epoch; sequence resets every millisecond.
**Misuse indicators:** Changing datacenter/machine IDs at runtime without review (causes ID conflicts); not addressing clock synchronization; ignoring epoch expiration.
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| 64-bit numeric IDs | Requires clock synchronization (NTP) |
| Time-sortable (41-bit timestamp) | 69-year lifespan from epoch |
| Highly scalable (no coordination) | Datacenter/machine ID changes require careful review |
| 4096 IDs per millisecond per machine | Fixed bit allocation limits flexibility |
| Supports 32 datacenters x 32 machines | Clock skew can produce non-monotonic IDs |

## ARCHITECTURE WALKTHROUGH

### Component Map
| Component | Role | Technology Options |
|-----------|------|-------------------|
| ID Generator (per server) | Generates 64-bit Snowflake IDs locally | Custom implementation using bitwise operations |
| Timestamp source | Provides millisecond-precision time | System clock synchronized via NTP |
| Datacenter ID registry | Assigns unique 5-bit datacenter identifier | Configuration management (fixed at startup) |
| Machine ID registry | Assigns unique 5-bit machine identifier per datacenter | Configuration management (fixed at startup) |
| Sequence counter | Tracks per-millisecond ID count on each machine | In-memory counter, reset every millisecond |

### Data Flow
1. Application requests a new unique ID from the local ID generator
2. ID generator reads current timestamp (milliseconds since custom epoch)
3. If timestamp equals last timestamp, increment sequence number; if sequence overflows (>4095), wait for next millisecond
4. If timestamp is new (different millisecond), reset sequence number to 0
5. Compose 64-bit ID: sign bit (0) | timestamp (41 bits) | datacenter ID (5 bits) | machine ID (5 bits) | sequence (12 bits)
6. Return the 64-bit numeric ID to the application

### Data Model
| Table/Store | Fields | Purpose |
|-------------|--------|---------|
| ID generator state (in-memory) | last_timestamp, sequence, datacenter_id, machine_id | Tracks current state for ID composition |

## ALGORITHM/TECHNIQUE COMPARISON

### Multi-Master Replication
**How it works:**
1. Deploy k database servers
2. Each server auto-increments by k instead of 1
3. Server 1 generates IDs: 1, k+1, 2k+1, ... Server 2 generates: 2, k+2, 2k+2, ...

**Parameters:**
| Parameter | Purpose | Typical Value |
|-----------|---------|---------------|
| k (step size) | Number of database servers | Equal to number of DB servers (e.g., 2) |
| Offset | Starting value for each server | Server index (1, 2, ..., k) |

**Pros:**
- Leverages existing database auto_increment
- Scales with number of database servers

**Cons:**
- Hard to scale with multiple data centers
- IDs do not go up with time across multiple servers
- Does not scale well when a server is added or removed

**When to choose this:** Simple setups with a fixed number of database servers where time-ordering is not required.
**Real-world usage:** Basic multi-database deployments

### UUID
**How it works:**
1. Each web server has its own ID generator
2. Generator produces a 128-bit UUID independently
3. No coordination or synchronization between servers

**Parameters:**
| Parameter | Purpose | Typical Value |
|-----------|---------|---------------|
| UUID version | Determines generation algorithm | v4 (random), v1 (timestamp-based) |

**Pros:**
- Simple to generate
- No coordination between servers
- Easy to scale

**Cons:**
- 128 bits long (not 64-bit)
- Not time-sortable
- Could be non-numeric

**When to choose this:** When uniqueness is the only hard requirement; no constraints on size, sortability, or numeric format.
**Real-world usage:** General-purpose unique identifiers in many systems
**Example:** `09c93e62-50b4-468d-bf8a-c07e1040bfb2`

### Ticket Server
**How it works:**
1. Deploy a centralized database server (the Ticket Server)
2. Use the database's auto_increment feature
3. All web servers request IDs from this single Ticket Server

**Parameters:**
| Parameter | Purpose | Typical Value |
|-----------|---------|---------------|
| auto_increment step | ID increment per request | 1 |

**Pros:**
- Numeric IDs
- Easy to implement
- Works for small to medium-scale applications

**Cons:**
- Single point of failure
- Multiple ticket servers introduce synchronization challenges

**When to choose this:** Small to medium-scale applications where simplicity matters and SPOF risk is acceptable.
**Real-world usage:** Flickr

### Twitter Snowflake
**How it works:**
1. Divide a 64-bit ID into sections: sign (1 bit), timestamp (41 bits), datacenter ID (5 bits), machine ID (5 bits), sequence number (12 bits)
2. Set sign bit to 0
3. Compute timestamp as milliseconds since custom epoch
4. Use pre-assigned datacenter ID and machine ID
5. Increment sequence number for each ID within the same millisecond; reset to 0 on new millisecond
6. Combine all sections via bitwise operations into a single 64-bit integer

**Parameters:**
| Parameter | Purpose | Typical Value |
|-----------|---------|---------------|
| Sign bit | Reserved for future use | 0 (always) |
| Timestamp bits | Milliseconds since epoch for time-ordering | 41 bits (~69 years) |
| Datacenter ID bits | Identifies the datacenter | 5 bits (32 datacenters) |
| Machine ID bits | Identifies the machine within a datacenter | 5 bits (32 machines per DC) |
| Sequence bits | Per-millisecond counter | 12 bits (4096 IDs/ms/machine) |
| Custom epoch | Reference start time | Twitter default: 1288834974657 (Nov 04, 2010) |

**Pros:**
- Fits in 64 bits
- Numeric IDs
- Time-sortable (IDs increase with time)
- No coordination between servers needed at runtime
- High throughput: 4096 IDs per millisecond per machine

**Cons:**
- Depends on clock synchronization (NTP)
- 41-bit timestamp expires after ~69 years from epoch
- Datacenter/machine ID changes can cause ID conflicts

**When to choose this:** When all of: 64-bit, numeric, time-sortable, high throughput, distributed generation are required.
**Real-world usage:** Twitter

**Example:** Binary `0-00100010101001011010011011000101101011000-01010-01100-000000000000` decodes to: timestamp 297616116568 + epoch 1288834974657 = 1586451091225 ms = Apr 09 2020 16:51:31 UTC, datacenter 10, machine 12, sequence 0.

### Summary Comparison Table
| Approach | Best For | Weakness | Real-World Usage |
|----------|----------|----------|-----------------|
| Multi-master replication | Fixed DB server count, no time-ordering needed | Hard to scale; IDs not time-sorted; adding/removing servers is painful | Basic multi-DB setups |
| UUID | Zero-coordination uniqueness | 128-bit, non-numeric, not time-sortable | General-purpose identification |
| Ticket Server | Small/medium-scale, simple numeric IDs | Single point of failure; bottleneck at scale | Flickr |
| Twitter Snowflake | 64-bit, numeric, time-sorted, high-throughput distributed IDs | Clock sync dependency; 69-year epoch limit | Twitter |

## DESIGN REVIEW CRITERIA
When reviewing a system design, check:

### Completeness
- [ ] ID generation approach is explicitly chosen and justified?
- [ ] Bit layout is fully defined (all 64 bits accounted for)?
- [ ] Datacenter ID and machine ID assignment strategy is defined?
- [ ] Custom epoch is chosen and documented?
- [ ] Sequence number overflow handling is addressed (wait for next millisecond)?

### Correctness
- [ ] IDs are guaranteed unique across all servers (no overlapping datacenter+machine combinations)?
- [ ] Timestamp section ensures time-sortability?
- [ ] Sequence number resets correctly each millisecond?
- [ ] Epoch choice maximizes usable lifespan?

### Scalability
- [ ] Can handle >10,000 IDs per second? (Snowflake: 4096/ms/machine = 4,096,000/sec/machine)
- [ ] Can add datacenters and machines without ID conflicts?
- [ ] No centralized bottleneck in ID generation path?

### Reliability
- [ ] No single point of failure in the ID generation path?
- [ ] Clock synchronization mechanism (NTP) is in place?
- [ ] ID generator is treated as mission-critical with high availability?
- [ ] Datacenter/machine ID changes are guarded against accidental modification?

## COMPONENT AUDIT TABLE
| Component | Must Have? | Purpose | Missing = What Breaks |
|-----------|-----------|---------|----------------------|
| Timestamp source (NTP-synced) | Yes | Provides time component for ID | IDs not time-sortable; clock drift causes duplicates or out-of-order IDs |
| Datacenter ID | Yes | Distinguishes IDs across datacenters | ID collisions between datacenters |
| Machine ID | Yes | Distinguishes IDs across machines within a datacenter | ID collisions between machines |
| Sequence counter | Yes | Distinguishes multiple IDs generated in the same millisecond on the same machine | ID collisions within a millisecond |
| Custom epoch | Yes | Reference time for timestamp bits | Wastes bits on historical time, reducing usable lifespan |
| Clock synchronization (NTP) | Yes | Keeps server clocks aligned | Clock skew causes duplicate or non-monotonic IDs |

## TRADEOFF EVALUATION
| Decision | Option A | Option B | Choose A When | Choose B When |
|----------|----------|----------|---------------|---------------|
| ID generation approach | Snowflake (distributed, 64-bit) | UUID (128-bit, no coordination) | Need 64-bit, numeric, time-sortable IDs at scale | Uniqueness is the only requirement; size/sortability don't matter |
| ID generation approach | Snowflake (distributed) | Ticket Server (centralized) | High availability and throughput are critical; no SPOF acceptable | Small/medium scale; simplicity valued; SPOF risk acceptable |
| ID generation approach | Snowflake (distributed) | Multi-master replication | IDs must be time-sortable; servers may be added/removed | Fixed server count; time-ordering not required |
| Timestamp bits vs. sequence bits | More timestamp bits | More sequence bits | Low concurrency, long-term applications | High concurrency within single milliseconds |
| Epoch choice | Custom epoch (close to today) | Unix epoch (1970) | Maximize usable 69-year window | Not recommended -- wastes ~50 years of timestamp space |

## RED FLAGS
| Flag | Severity | Why It's Wrong | What to Do Instead |
|------|----------|----------------|-------------------|
| Using auto_increment in distributed DB without modification | High | Will produce duplicate IDs across servers | Use Snowflake, UUID, or multi-master with step size |
| Using UUID when 64-bit numeric sortable IDs are required | High | UUID is 128-bit, non-numeric, not time-sortable | Use Snowflake approach |
| Single ticket server with no failover | High | Single point of failure takes down all ID generation | Add redundant ticket servers or switch to Snowflake |
| No clock synchronization in Snowflake setup | High | Clock drift causes duplicate or out-of-order IDs | Implement NTP across all ID generation servers |
| Changing datacenter/machine IDs at runtime without review | High | Causes ID conflicts with other servers | Fix IDs at startup; require careful review for changes |
| Using Unix epoch (1970) as Snowflake epoch | Medium | Wastes ~50 years of the 69-year timestamp capacity | Choose a custom epoch close to the system's launch date |
| Not planning for epoch expiration | Medium | System will fail after ~69 years from epoch | Document migration strategy (new epoch or ID scheme) |

## COMMON MISTAKES
| Mistake | Why People Make It | Reality |
|---------|-------------------|---------|
| Jumping to auto_increment as the ID strategy | It works on a single server | auto_increment does not work in a distributed environment; a single DB is not large enough |
| Choosing UUID without checking requirements | UUID seems universally applicable | UUIDs are 128-bit, potentially non-numeric, and not time-sortable -- fails many interview requirements |
| Not discussing tradeoffs of each approach | Want to get to the "right" answer quickly | Interviewers want to see you evaluate alternatives and justify your choice |
| Ignoring clock synchronization | Assume all servers have the same clock | Multi-core and multi-machine setups experience clock drift; NTP is needed |
| Not mentioning section length tuning | Using default Snowflake layout as fixed | Bit allocation can be tuned: fewer sequence bits for low concurrency, more timestamp bits for longevity |

## SCALING TRIGGERS
| Current State | Bottleneck Signal | Add This | Result |
|---------------|-------------------|----------|--------|
| Single DB auto_increment | Cannot scale beyond one server; ID generation is centralized bottleneck | Snowflake ID generator on each server | Distributed ID generation, no coordination needed |
| Single ticket server | SPOF; all systems down when ticket server fails | Multiple ticket servers or migrate to Snowflake | Eliminates single point of failure |
| Snowflake with default bit layout | Sequence exhaustion (>4096 IDs/ms on one machine) | Redistribute bits: more sequence bits, fewer datacenter/machine bits | Higher per-machine throughput |
| Snowflake approaching 69-year epoch limit | Timestamp bits nearing overflow | New epoch or new ID scheme with migration plan | Extended system lifespan |

## FAILURE MODE ANALYSIS
| What Fails | Cascade Effect | Detection | Recovery |
|------------|---------------|-----------|----------|
| Clock drift on ID generator server | Duplicate IDs or non-monotonic IDs; data integrity issues | Monitor NTP sync status; alert on clock skew above threshold | Resync via NTP; halt ID generation if skew exceeds tolerance |
| Datacenter ID or machine ID collision (misconfiguration) | Duplicate IDs generated by two machines | Audit datacenter/machine ID assignments; detect duplicate IDs in downstream systems | Fix misconfiguration; deduplicate affected records |
| Sequence number overflow (>4096 IDs in 1ms) | ID generator blocks or produces duplicates | Monitor ID generation rate per millisecond | Wait for next millisecond (built-in); or redistribute bits for more sequence capacity |
| Single ticket server goes down | All dependent systems cannot generate IDs | Health checks on ticket server | Failover to backup ticket server; consider migrating to Snowflake |
| Epoch expiration (~69 years) | Timestamp bits overflow; IDs wrap around or become invalid | Monitor years remaining against epoch | Migrate to new epoch; update ID generation scheme |

## ESTIMATION TEMPLATE
| Metric | Assumption | Calculation | Result |
|--------|-----------|-------------|--------|
| Max IDs per ms per machine | 12-bit sequence | 2^12 | 4,096 IDs/ms |
| Max IDs per second per machine | 4096/ms | 4,096 x 1,000 | 4,096,000 IDs/sec |
| Max datacenters | 5-bit datacenter ID | 2^5 | 32 datacenters |
| Max machines per datacenter | 5-bit machine ID | 2^5 | 32 machines |
| Total machines supported | 32 DC x 32 machines | 32 x 32 | 1,024 machines |
| Timestamp lifespan | 41-bit timestamp in ms | 2^41 - 1 = 2,199,023,255,551 ms / (1000 x 3600 x 24 x 365) | ~69 years |
| System-wide max throughput | 1,024 machines x 4,096,000/sec | 1,024 x 4,096,000 | ~4.19 billion IDs/sec |

## TERMINOLOGY
| Term | Definition |
|------|-----------|
| auto_increment | Database feature that automatically generates a sequential integer for each new row |
| UUID | Universally Unique Identifier; a 128-bit number used to identify information in computer systems with very low collision probability |
| Ticket Server | A centralized server using a single database's auto_increment to generate unique sequential IDs (developed by Flickr) |
| Snowflake | Twitter's unique ID generation system that divides a 64-bit ID into sign bit, timestamp, datacenter ID, machine ID, and sequence number |
| Epoch | A reference point in time from which timestamps are measured (e.g., Unix epoch: Jan 1, 1970; Twitter Snowflake epoch: Nov 04, 2010) |
| Sequence number | A per-millisecond counter within a Snowflake ID that distinguishes multiple IDs generated in the same millisecond on the same machine |
| NTP (Network Time Protocol) | The most popular protocol for synchronizing clocks across servers in a distributed system |
| Clock synchronization | The problem of ensuring all servers in a distributed system agree on the current time |
| Multi-master replication | Database replication strategy where multiple servers can accept writes, each using auto_increment with a step size equal to the number of servers |

## RATIONALIZATION COUNTERS
| Excuse | Reality |
|--------|---------|
| "We can just use auto_increment in the database" | auto_increment does not work in a distributed environment; a single database server is not large enough at scale |
| "UUIDs are good enough for everything" | UUIDs are 128-bit, non-numeric, and not time-sortable -- they fail requirements for 64-bit sorted numeric IDs |
| "Clock synchronization is not a real problem" | Multi-core and multi-machine setups experience clock drift; NTP must be addressed or IDs can collide or become non-monotonic |
| "We don't need to discuss the bit layout" | The bit allocation (timestamp vs. sequence vs. machine bits) directly determines system capacity, lifespan, and throughput |
| "A single ticket server is fine" | A single ticket server is a single point of failure; all dependent systems go down when it fails |
| "69 years is long enough, no need to plan for it" | Always discuss epoch expiration and migration strategy; it shows foresight |

## SKILL CHAIN

### TRIGGERS (When to invoke this chapter's knowledge)
Invoke this when:
- [ ] User asks about designing a unique ID generator for distributed systems
- [ ] System requires globally unique, time-sortable, 64-bit numeric IDs
- [ ] Design review reveals auto_increment used across multiple databases without a strategy
- [ ] Discussion of Snowflake IDs, UUIDs, or ticket servers arises
- [ ] System needs to generate >10K IDs per second across multiple servers

### PRODUCES (What state exists after applying)
After applying this:
- State: A chosen ID generation strategy with defined bit layout, epoch, datacenter/machine assignment, and sequence logic
- Artifacts: ID format specification (bit layout diagram), capacity calculations, failure mode analysis, comparison table of approaches

### NEXT CAPABILITY NEEDED
| If | Then Need | Because |
|----|-----------|---------|
| IDs are used as database primary keys across shards | Database sharding strategy (consistent hashing) | ID generation feeds into data partitioning decisions |
| System requires high availability for ID generation | Fault tolerance and redundancy design | ID generator is mission-critical; downtime blocks all writes |
| IDs are used for ordering events | Distributed clock/ordering guarantees | Snowflake provides rough time-ordering but not strict causal ordering |
| System scale exceeds single-datacenter capacity | Multi-datacenter architecture design | Datacenter ID bits in Snowflake support this but the broader architecture must be planned |

## CSO KEYWORDS
unique ID generator, distributed ID, Snowflake ID, Twitter Snowflake, UUID, ticket server, multi-master replication, auto_increment, 64-bit ID, time-sortable ID, sequence number, datacenter ID, machine ID, epoch, clock synchronization, NTP, distributed systems, ID collision, high availability, scalability, bit layout, divide and conquer
