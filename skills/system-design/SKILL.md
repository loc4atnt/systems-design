---
name: system-design
description: "Entry point for system design and architecture work when the shape of the system is not settled. Assesses service requirements and existing infrastructure, sizes the load with quick numbers, decides whether the system should be centralized (one application, one primary database), distributed, or hybrid, then hands off to the centralized-systems-design or distributed-systems-design skill. Its purpose is to prevent both over-engineering and under-engineering. Use whenever the user asks to design, architect, plan, or review a system, backend, platform, or service; asks how to build or structure something; asks whether they need microservices, Kafka, Kubernetes, sharding, a cache, or a queue; asks 'will this scale' or 'is this over-engineered'; shares an architecture or design doc; or is choosing a stack. Use it even if they do not say 'system design' or have already named a technology. Skip it only when the topology is explicitly fixed or the question is about one specific technique."
---

# System Design: Triage and Routing

This skill is the front door for system design work. It does three things and then gets out of the way:

1. Gets the few facts that determine the shape of the system.
2. Decides the topology: **centralized**, **distributed**, or **hybrid**.
3. Hands off to the specialist skill with those facts, so the specialist does not ask again.

The reason this step exists on its own: choosing the topology is the most expensive decision in a design, and it is usually made by habit. A distributed design applied to a problem that fits on one machine costs a small team most of its velocity and adds failure modes it has no time to handle. A single-server design applied to a problem that needs to survive a zone outage fails in public. Neither specialist skill is neutral on this, so the decision is made here, with numbers, before either one is loaded.

Reply in the language the user is writing in.

## Step 0: What is being asked?

| The user wants | Do |
|---|---|
| A new design, or "how should we build X" | Steps 1 to 4 |
| A review of an existing design or diagram | Steps 1 to 4, reading the facts from the document first. Whether the topology fits the load is itself the first review finding. |
| An answer about one specific technique (consistent hashing, saga, `SKIP LOCKED`, how to do backups) | Skip triage. Load the specialist that owns it (table in Step 4). |
| A topology they have already decided ("we are on microservices, design the notification service") | Respect it. Load the matching specialist. Mention a mismatch only if the numbers they gave make it glaring, once, and move on. |

## Step 1: Assess the service requirements and the existing infrastructure

Over-engineering comes from designing before this step is done: without real requirements, every component looks like it might be needed, and without knowing what already runs, the design duplicates capacity that is already paid for. So assess both, and let them bound the design.

Take what the user already said, infer what is safe to infer, and ask only for what is missing and would change the decision. Ask in one batch, not one question at a time. If the user does not know, pick a reasonable assumption, say it out loud, and continue. A stated assumption is more useful than a stalled conversation. Anchor an assumed load to something concrete (the size of the community or customer base being addressed, a comparable product, the team's own launch target) and say which number, if wrong, would change the design.

**Service requirements** (what the system must do and how well):

1. **What it does.** The three or four core user actions, and which of them write data.
2. **Load, now and in 12 to 24 months.** Active users per day, the main actions per user, and the peak shape (steady, daily peak, or event spikes). Ask where the number comes from: measured, contracted, or hoped.
3. **Data.** How much, how fast it grows, and how bad it is to lose the last minute, hour, or day of it (RPO).
4. **Availability.** What an hour of downtime costs, and whether planned maintenance windows are acceptable (RTO).
5. **Latency and consistency.** Which actions must feel instant, and which must never show stale or conflicting data (money, stock, bookings).
6. **Geography and regulation.** Where users are, and whether data must stay in a country or tenant boundary.

**Existing infrastructure and team** (what the design has to work with):

7. **What already runs.** Hosting, database engine and version, cache, queue, storage, CDN, CI/CD, monitoring.
8. **How loaded it is.** Current utilisation of each. A database at 5 percent CPU is headroom, not a reason to add a cache.
9. **Who operates it.** Number of engineers, what they know well, whether anyone is on call.
10. **Constraints.** Budget, hosting mandate (cloud, on-premises, customer-hosted), deadlines.

When working inside a repository or with access to the environment, read items 7 to 10 from it before asking: compose and deployment files, infrastructure code, package manifests, CI configuration, environment variable lists, monitoring dashboards. Ask the user only for what cannot be found there.

Items 2, 3 and 4 are the ones the decision cannot be made without. For a review, extract all of these from the document and list any the document never states. A design doc with no load number and no availability target is a finding in itself, because nothing in it can be checked for fit.

## Step 2: Size it

Turn the load into numbers before forming an opinion. Two minutes of arithmetic removes most architecture arguments.

- Average requests per second = daily actions ÷ 86,400. Handy anchor: **1 million a day is about 12 per second.**
- Peak = average × peak factor. Use what the user tells you. Otherwise 3 to 5 for ordinary daily cycles, 10 or more for campaigns and events.
- Split reads from writes. Writes are what a single database primary limits.
- Storage per year = writes per day × bytes per record × 365, plus indexes (often as much again).
- Concurrent connections if anything is real-time.

Then compare with what one machine can do. Rough single-node envelope on current hardware: thousands of simple write transactions and tens of thousands of indexed reads per second on one PostgreSQL primary, a few terabytes of hot data, and a few thousand application requests per second per app instance. See `references/capacity-numbers.md` for the table, the assumptions behind it, and the availability each topology can honestly promise.

Product names mislead about size. "A news feed like Facebook" or "a marketplace like Shopee" describes features, not load. With thousands or tens of thousands of users those products are a single application and a single database, and the famous large-scale designs for them (fan-out pipelines, sharded order stores) would be pure cost. `references/scale-tiers.md` shows what the same product looks like at each size. Use it to place the user's system in a tier by its numbers, never by the product it resembles.

Show the arithmetic to the user. It is the evidence for the decision. Compute each figure once, in one table, with one peak factor, and quote it from that table everywhere else in the answer. Do not re-round it into a blanket claim in the summary: "each is under 10 percent" next to a table showing 11, 15 and 33 percent undermines both. When counting components, list them and count the list, so nothing is counted twice.

## Step 3: Decide the topology

**Default to centralized. Move to distributed only when a forcing function is present.** Local ACID transactions make correctness cheap, one deployable is something a small team can hold in their heads, and the path from centralized to distributed is well trodden while the reverse is a rewrite.

Forcing functions (any one is enough for the part of the system it touches):

| Forcing function | Rough threshold |
|---|---|
| **Write load or data size beyond one node** | Peak sustained writes in the many thousands per second, or hot data in the tens of terabytes, after vertical scaling, read replicas, and partitioning have been considered |
| **Availability beyond single-primary failover** | Must survive loss of a zone or region with seconds of downtime, or a stated target of 99.99% and above |
| **Geography** | Users on several continents who need fast writes, or data-residency rules that require regional copies |
| **Inherently distributed workload** | Hundreds of thousands of concurrent long-lived connections, large fan-out, device fleets, heavy media or data pipelines, global content delivery |
| **Isolation** | Regulatory or tenant isolation, untrusted code, or a component whose failure must not take the rest down |
| **Organization** | Many teams (roughly 30 to 50 engineers and up) blocked on one release train. This argues for service boundaries. It does not by itself argue for distributed data. |

Things that are not forcing functions: "we might get big", "microservices are best practice", "the investors expect it", a wish to use a particular technology, or scale numbers with no source. Treat hoped-for growth as a reason to keep clean seams (the centralized skill covers which ones are cheap), not as a reason to pay the distribution cost today.

Three outcomes:

- **Centralized.** No forcing function. One application, one primary database, optionally a standby and several stateless app instances. Using managed building blocks (object storage, CDN, email, a hosted database) does not make a design distributed in the sense that matters here. You are not the one making their nodes agree.
- **Distributed.** Forcing functions touch the core data path.
- **Hybrid.** A centralized core plus one or two distributed components, each justified by its own forcing function. This is the most common honest answer above small scale: a monolith with a real-time connection tier, or with a telemetry ingestion pipeline, or with a search cluster. Name which part is which and why.

Borderline cases, worked examples, and the common hybrid shapes are in `references/triage.md`. Read it when the numbers land near a threshold, when the user pushes back on the decision, or when reviewing a design whose topology looks mismatched.

Write the decision down in this form before handing off. It is the first section of whatever the specialist produces. Fill it in the user's own terms: "forcing function" and similar words are this skill's working vocabulary, not something to print. In a review, fold the decision into the opening verdict instead of pasting the block.

```
Topology decision: Centralized | Distributed | Hybrid (centralized core + <components>)
Because: <the forcing functions found, or "none found", with the numbers>
Assumptions: <anything assumed rather than given>
Revisit when: <the measurable trigger that would change this decision>
```

### The justification rule

The topology decision sets the overall shape. The same test then applies to every individual component, in whichever specialist skill does the detailed design:

> Each piece of infrastructure in the design names the requirement from Step 1 that it serves, and the simpler alternative (including "what already runs") that was considered and found insufficient.

A cache, queue, search cluster, extra service, or second region that cannot name its requirement is left out. It can be added later, when a measurement asks for it, at far lower cost than removing it would be. Ask the specialist's output to include this as a short table (component, requirement served, simpler alternative, why not enough). Have the design end its component list with a plain count: how many things the team must run and keep healthy themselves, and which needs are met by hosted services. For a small team that count is the most honest measure of whether a design is affordable.

The same rule cuts the other way: a stated requirement with no component serving it (an availability target with no redundancy, valuable data with no tested restore) is a gap to fill.

If the user disagrees with the decision, they may know something the numbers do not show (a contract, a compliance rule, a team they are about to hire). Ask what it is. If it is a forcing function, update the decision. If they simply prefer the other shape, say plainly what it will cost them and then help them build what they chose. It is their system.

## Step 4: Hand off

| Decision or question | Load |
|---|---|
| Centralized; simplifying an over-built design; monolith structure; single-database design; backups, deploys and operations for a small system | `centralized-systems-design` |
| Distributed; a specific large-scale component (feed, chat, queue, payments at scale, geo, streaming); partitioning, replication, consensus, cross-service consistency | `distributed-systems-design` |
| Hybrid | `centralized-systems-design` for the core first, then `distributed-systems-design` for each distributed component, in that order, so the core defines the interfaces the components plug into |

How to load a specialist:

1. Invoke it with the Skill tool by name. If skills are installed as a plugin the name carries a prefix (for example `systems-design:centralized-systems-design`). Use the name as it appears in the available skills list.
2. If it is not in the list but exists on disk as a sibling of this skill, read `../centralized-systems-design/SKILL.md` or `../distributed-systems-design/SKILL.md` and follow it.
3. If the needed specialist is not installed at all, say so in one line and continue with general knowledge, keeping the topology decision. When only the distributed skill is available and the decision was centralized, do not use it as a substitute. Its material assumes the forcing functions are present and will pull the design toward infrastructure the problem does not need.

Carry the facts from Step 1, the numbers from Step 2, and the decision block from Step 3 into the specialist's workflow. Both specialists begin with their own scoping step. Tell the user it is already done rather than asking again, and go straight to the first step that is not.

## Reference files

| File | Read when |
|---|---|
| `references/capacity-numbers.md` | Sizing in Step 2. What one node can do, peak factors, conversion anchors, availability by topology. |
| `references/scale-tiers.md` | The user names a well-known product type (social feed, forum, marketplace, chat, booking, device platform) or gives a user count. What that product needs at 1 thousand, 10 thousand, 100 thousand, 1 million, and 10 million+ daily users. |
| `references/triage.md` | The decision is close, contested, or you are reviewing a design for over- or under-engineering. Signals, worked examples, hybrid shapes. |
