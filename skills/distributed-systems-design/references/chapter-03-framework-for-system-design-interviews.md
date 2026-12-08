# A Framework for System Design Interviews

## DECISION GATE
**This chapter applies when ANY are true:**
- [ ] You are preparing for or conducting a system design interview
- [ ] You need a structured approach to tackle an open-ended design problem
- [ ] You are unsure how to allocate time during a system design session
- [ ] You need to guide someone through the process of designing a system step-by-step
- [ ] You want to evaluate whether a candidate or colleague followed a sound design process

**This chapter does NOT apply when:**
- [ ] You are looking for a specific technical solution (e.g., caching, sharding) rather than process guidance
- [ ] You already have a well-practiced framework and need only domain-specific design content
- [ ] The task is a coding interview, not a system design interview

## DETECTION CHECKLIST
Signs this chapter's knowledge is needed:
- [ ] Engineer jumps straight into a solution without clarifying requirements
- [ ] Design discussion lacks structure or time management
- [ ] No questions asked before proposing architecture
- [ ] Candidate dives into low-level details before establishing a high-level blueprint
- [ ] No wrap-up discussion of bottlenecks, failure cases, or improvements
- [ ] Interviewer feedback indicates "not enough signal" or "unclear thought process"
- [ ] Design presented without seeking buy-in or collaboration from the interviewer

## PROBLEM -> COMPONENT FIT TABLE
| Problem/Requirement | Component/Technique | Why It Fits | Tradeoff |
|---------------------|---------------------|-------------|----------|
| Ambiguous, open-ended design problem | 4-step framework (scope, high-level, deep dive, wrap-up) | Provides structure to an inherently unstructured problem | Rigid adherence may feel formulaic; adapt to interviewer cues |
| Unknown requirements and constraints | Clarifying questions (Step 1) | Surfaces hidden requirements before committing to a design | Takes 3-10 minutes of limited interview time |
| Need to align with interviewer early | High-level blueprint with buy-in (Step 2) | Prevents wasted effort designing the wrong system | May feel slow, but avoids costly pivots later |
| Interviewer wants depth on specific areas | Prioritized deep dive (Step 3) | Shows expertise where it matters most to the interviewer | Must read interviewer cues to pick the right areas |
| Need to leave a strong final impression | Wrap-up discussion (Step 4) | Demonstrates critical thinking, awareness of limitations | Only 3-5 minutes available; must be concise |

## IMPLEMENTATION CHECKLIST

### Before Starting (Scope the Problem) -- Step 1: 3-10 minutes
- [ ] Ask: "What specific features are we going to build?"
  - Verify: You have a clear, bounded feature list written down
- [ ] Ask: "How many users does the product have?"
  - Verify: You know DAU, MAU, or similar scale metric
- [ ] Ask: "How fast does the company anticipate to scale up? What are the anticipated scales in 3 months, 6 months, and a year?"
  - Verify: You understand growth trajectory
- [ ] Ask: "What is the company's technology stack? What existing services might we leverage to simplify the design?"
  - Verify: You know platform constraints (mobile, web, both)
- [ ] Ask about content types, sorting/ordering, limits, and edge cases specific to the problem
  - Verify: Ambiguities are resolved or assumptions are written down
- [ ] Write down all assumptions on the whiteboard or paper
  - Verify: Interviewer has confirmed or acknowledged each assumption

### High-Level Design Steps -- Step 2: 10-15 minutes
- [ ] Step 1: Come up with an initial blueprint for the design
  - Verify: You have a coherent sketch before presenting it
- [ ] Step 2: Draw box diagrams with key components (clients, APIs, web servers, data stores, cache, CDN, message queue, etc.)
  - Verify: All major components are represented and connected
- [ ] Step 3: Ask the interviewer for feedback on the blueprint; treat them as a teammate
  - Verify: Interviewer has explicitly agreed or suggested adjustments
- [ ] Step 4: Do back-of-the-envelope calculations if appropriate to validate scale
  - Verify: Communicate with interviewer whether this is necessary before diving in
- [ ] Step 5: Walk through a few concrete use cases against the high-level design
  - Verify: Use cases expose no missing components or broken flows
- [ ] Step 6: Decide whether API endpoints and database schema are appropriate at this level
  - Verify: For large systems (e.g., "Design Google search"), stay high-level; for smaller scoped problems (e.g., "Design a poker game backend"), include API/schema detail

### Deep Dive Steps -- Step 3: 10-25 minutes
- [ ] Step 1: Identify and prioritize components to deep dive based on interviewer feedback
  - Verify: You are focusing on areas the interviewer cares about, not arbitrary choices
- [ ] Step 2: Dive into the most critical component first
  - Verify: Discussion demonstrates your ability to design scalable systems
- [ ] Step 3: Manage time -- avoid getting carried away with minute details
  - Verify: You are not spending excessive time on algorithmic details (e.g., EdgeRank) that don't show system design skill
- [ ] Step 4: For each deep-dive area, discuss tradeoffs and alternatives
  - Verify: You have presented at least two approaches where applicable

### After Design (Wrap-Up) -- Step 4: 3-5 minutes
- [ ] Identify system bottlenecks and discuss potential improvements
  - Verify: Never say "the design is perfect and nothing can be improved"
- [ ] Give a recap of the overall design
  - Verify: Especially important if you proposed multiple solutions during the session
- [ ] Discuss error cases (server failure, network loss, etc.)
  - Verify: At least one failure scenario is addressed
- [ ] Mention operational concerns: monitoring metrics, error logs, rollout strategy
  - Verify: You've shown awareness of production operations
- [ ] Discuss how to handle the next scale curve (e.g., 1M to 10M users)
  - Verify: You've shown forward-thinking about growth
- [ ] Propose refinements you would make with more time
  - Verify: Shows self-awareness of what was left incomplete

## KEY CONCEPTS

### The 4-Step Framework
**Definition:** A structured process for system design interviews consisting of: (1) Understand the problem and establish design scope, (2) Propose high-level design and get buy-in, (3) Design deep dive, (4) Wrap up.
**When to use:** Every system design interview, regardless of the specific problem.
**When NOT to use:** Never skip any step, though time allocation per step varies by problem scope and interviewer preference.
**Correct usage:** Follow the steps sequentially, adapting time allocation based on interviewer cues and problem complexity.
**Misuse indicators:** Skipping Step 1 entirely; spending all time in Step 3 without establishing Step 2 first; no wrap-up.
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Provides structure to open-ended problems | Can feel formulaic if followed too rigidly |
| Ensures all important aspects are covered | Requires reading interviewer cues to adjust time |
| Demonstrates process and collaboration skills | Must balance thoroughness with time constraints |

### Requirement Clarification (Step 1)
**Definition:** The practice of asking targeted questions to understand exact requirements, constraints, and scope before proposing any solution. "Do not jump right in to give a solution. Slow down. Think deeply and ask questions to clarify requirements and assumptions."
**When to use:** Always, at the very beginning of every system design interview.
**When NOT to use:** Never skip this. Even if requirements seem obvious, confirm them.
**Correct usage:** Ask about features, scale, users, technology stack, growth trajectory. Write down assumptions. Get interviewer confirmation.
**Misuse indicators:** Asking trivial or irrelevant questions to stall; asking too many questions without transitioning to design; not writing down assumptions.
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Prevents designing the wrong system | Uses 3-10 minutes of limited interview time |
| Shows collaboration and communication skills | Over-questioning can signal indecisiveness |
| Surfaces hidden constraints early | Must know when to stop and start designing |

### Collaborative Design (Step 2)
**Definition:** Developing a high-level design in partnership with the interviewer, treating them as a teammate rather than an evaluator. "Treat your interviewer as a teammate and work together. Many good interviewers love to talk and get involved."
**When to use:** Throughout the entire interview, but especially during high-level design.
**When NOT to use:** N/A -- collaboration is always appropriate.
**Correct usage:** Ask for feedback on your blueprint, bounce ideas, suggest multiple approaches, get explicit buy-in before deep diving.
**Misuse indicators:** Designing in silence; ignoring interviewer hints or suggestions; not seeking feedback.
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Interviewer may guide you toward what they want to see | Risk of appearing dependent if you ask too often without contributing |
| Demonstrates real-world teamwork skills | Must balance collaboration with showing independent thought |

### Time Management
**Definition:** Strategic allocation of the 45-minute (or 60-minute) interview across the four steps to maximize signal.
**When to use:** Throughout the entire interview.
**When NOT to use:** N/A.
**Correct usage:** Follow the recommended time allocation as a guideline; adjust based on interviewer cues.
**Misuse indicators:** Spending 30 minutes on Step 1; spending all time on deep dive without establishing high-level design; no time left for wrap-up.
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Ensures coverage of all four steps | Strict adherence may not fit every problem |
| Prevents rabbit-holing on a single component | Must dynamically adjust based on interviewer signals |

## DESIGN REVIEW CRITERIA
When reviewing a system design, check:

### Completeness
- [ ] Did the designer clarify requirements before starting?
- [ ] Is there a high-level blueprint with all major components identified?
- [ ] Were concrete use cases walked through against the design?
- [ ] Were back-of-the-envelope calculations performed (if appropriate)?
- [ ] Were bottlenecks and improvements discussed?
- [ ] Were error/failure cases addressed?
- [ ] Were operational concerns (monitoring, logging, rollout) mentioned?

### Correctness
- [ ] Does the design actually solve the stated requirements?
- [ ] Are the component connections logical (data flows make sense)?
- [ ] Do the scale estimates match the proposed architecture?
- [ ] Are assumptions explicitly stated and reasonable?

### Scalability
- [ ] Did the designer discuss how to handle the next scale curve?
- [ ] Is horizontal scaling possible for key components?
- [ ] Were back-of-the-envelope numbers used to validate scale fitness?

### Reliability
- [ ] Were failure scenarios discussed (server failure, network loss)?
- [ ] Are there single points of failure in the design?
- [ ] Is there a rollout/deployment strategy mentioned?

## TRADEOFF EVALUATION
| Decision | Option A | Option B | Choose A When | Choose B When |
|----------|----------|----------|---------------|---------------|
| API/schema detail level | Include API endpoints and DB schema in high-level design | Keep high-level design abstract | Problem is smaller-scoped (e.g., poker game backend) | Problem is very broad (e.g., "Design Google search") |
| Back-of-the-envelope calculations | Perform detailed calculations | Skip or do rough estimates | Scale is a critical constraint and interviewer agrees it's worthwhile | Time is limited and interviewer signals to move on |
| Deep dive area selection | Follow interviewer hints | Choose your own focus area | Interviewer gives clear signals about what to explore | Interviewer leaves it open-ended; pick your strongest area |
| Multiple approaches vs. single approach | Present multiple options with tradeoffs | Commit to one approach | You have time and can articulate tradeoffs clearly | Time is limited; commit and go deep |

## RED FLAGS
| Flag | Severity | Why It's Wrong | What to Do Instead |
|------|----------|----------------|-------------------|
| Jumping to solution without scoping | Critical | "Answering without a thorough understanding of the requirements is a huge red flag" | Spend 3-10 minutes asking clarifying questions first |
| Over-engineering | High | "Over-engineering is a real disease of many engineers as they delight in design purity and ignore tradeoffs" | Design for current requirements with clear extension points |
| Designing in silence | High | Interviewer cannot assess your thinking process; no collaboration signal | Think out loud, communicate continuously |
| Saying "my design is perfect" | High | "Never say your design is perfect and nothing can be improved. There is always something to improve upon." | Proactively identify bottlenecks and propose improvements |
| Getting stuck in unnecessary details | Medium | Wastes precious time; e.g., diving into Facebook EdgeRank algorithm during a system design interview | Stay at the appropriate level of abstraction; focus on system design, not algorithm minutiae |
| Narrow-mindedness or stubbornness | High | Interviewer specifically looks for these as red flags | Be open to feedback, suggest multiple approaches |
| Not asking for hints when stuck | Medium | Wasting time spinning wheels hurts more than asking for help | Ask for a hint; interviewers expect and welcome this |

## COMMON MISTAKES
| Mistake | Why People Make It | Reality |
|---------|-------------------|---------|
| Jumping straight to a solution | Engineers love solving hard problems fast; feels efficient | Interviewers want to see your process, not just the answer; "the interview is not a trivia contest" |
| Not asking clarifying questions | Fear of looking uninformed or wasting time | "The ability to ask good questions is also an essential skill, and many interviewers specifically look for this skill" |
| Going too deep on one component too early | Desire to show expertise in a specific area | Give the high-level design first, then drill down; prioritize critical components |
| Thinking in silence | Natural tendency when problem-solving under pressure | Communication is being evaluated; think out loud and bounce ideas off the interviewer |
| Treating the interview as finished after presenting the design | Feels like the main work is done | "You are not done until your interviewer says you are done. Ask for feedback early and often." |
| Being unprepared for typical interview questions | Over-reliance on general knowledge | Prepare for common system design problems in advance |
| Ignoring tradeoffs | Focused on "the best" solution | There is no single best answer; solutions for a startup differ from those for a company with millions of users |

## TIME ALLOCATION TEMPLATE
| Step | Activity | Time (45-min interview) | Key Actions |
|------|----------|------------------------|-------------|
| Step 1 | Understand the problem and establish design scope | 3 - 10 minutes | Ask clarifying questions; write down assumptions; confirm scope |
| Step 2 | Propose high-level design and get buy-in | 10 - 15 minutes | Draw box diagrams; walk through use cases; get interviewer agreement |
| Step 3 | Design deep dive | 10 - 25 minutes | Prioritize components with interviewer; dive into 2-3 critical areas |
| Step 4 | Wrap up | 3 - 5 minutes | Discuss bottlenecks, failures, operations, next scale curve, refinements |

## DOS AND DON'TS

### Dos
| Do | Why |
|----|-----|
| Always ask for clarification; do not assume your assumption is correct | Surfaces hidden requirements; shows collaboration |
| Understand the requirements of the problem | Prevents designing the wrong system |
| Recognize there is neither the right answer nor the best answer | A startup solution differs from an enterprise solution; context matters |
| Let the interviewer know what you are thinking; communicate constantly | Interviewer needs signal; silence gives none |
| Suggest multiple approaches if possible | Shows breadth of knowledge and ability to evaluate tradeoffs |
| Once you agree on the blueprint, go into details on each component; design the most critical components first | Demonstrates prioritization and depth |
| Bounce ideas off the interviewer; treat them as a teammate | Good interviewers want to collaborate |
| Never give up | Persistence and composure under pressure are evaluated |

### Don'ts
| Don't | Why |
|-------|-----|
| Don't be unprepared for typical interview questions | Preparation is baseline expectation |
| Don't jump into a solution without clarifying requirements and assumptions | Huge red flag; may design the wrong system |
| Don't go into too much detail on a single component in the beginning | High-level first, then drill down |
| If stuck, don't hesitate to ask for hints | Wasting time hurts more than asking for help |
| Don't think in silence | Communication is being evaluated |
| Don't think the interview is done once you give the design | "You are not done until your interviewer says you are done" |

## INTERVIEWER EVALUATION CRITERIA
| Signal | What It Demonstrates |
|--------|---------------------|
| Asking good clarifying questions | Ability to resolve ambiguity constructively |
| Collaborative design process | Ability to work as a teammate under pressure |
| Structured approach with clear steps | Engineering maturity and process discipline |
| Discussing tradeoffs | Awareness that no solution is perfect; practical engineering judgment |
| Identifying bottlenecks and improvements | Critical thinking and self-awareness |
| Handling feedback constructively | Coachability and lack of stubbornness |
| Time management across steps | Ability to prioritize and deliver under constraints |

## RATIONALIZATION COUNTERS
| Excuse | Reality |
|--------|---------|
| "I'll just start designing; the requirements are obvious" | Requirements are never obvious. "Answering without a thorough understanding of the requirements is a huge red flag." |
| "I don't need to ask questions; I know this system well" | "One of the most important skills as an engineer is to ask the right questions." Interviewers specifically look for this skill. |
| "My design is perfect" | "There is always something to improve upon." Saying this is a missed opportunity to show critical thinking. |
| "I'll skip the high-level and go straight to the interesting parts" | Without a high-level blueprint and buy-in, your deep dive may be on the wrong components entirely. |
| "I don't need to wrap up; the design speaks for itself" | The wrap-up is your chance to discuss bottlenecks, failures, operations, and next scale curve -- all high-signal topics. |
| "Over-engineering shows I'm thorough" | "Over-engineering is a real disease." Companies pay a high price for it. Show practical, balanced design. |
| "I should fill silence with more detail on this one component" | Time management is essential. Spending too long on one component means missing others. |

## SKILL CHAIN

### TRIGGERS (When to invoke this chapter's knowledge)
Invoke this when:
- [ ] User asks about how to approach a system design interview
- [ ] User is about to start designing a system and needs process guidance
- [ ] User's design lacks structure or skipped requirement clarification
- [ ] User needs to review whether a design process was sound
- [ ] User asks about time management during a design session
- [ ] User wants to know what interviewers look for in system design interviews

### PRODUCES (What state exists after applying)
After applying this:
- State: A structured 4-step process is established for tackling the design problem
- Artifacts: Clarified requirements list, written assumptions, high-level blueprint with buy-in, deep-dive on critical components, wrap-up with bottlenecks and improvements identified

### NEXT CAPABILITY NEEDED
| If | Then Need | Because |
|----|-----------|---------|
| Requirements are clarified and scope is set | Domain-specific design knowledge (e.g., news feed, URL shortener, chat system) | Step 1 is complete; need technical content for Steps 2-3 |
| Back-of-the-envelope calculations are needed | Chapter 2: Back-of-the-envelope Estimation | Scale validation requires estimation techniques |
| Design involves scaling from single server to distributed system | Chapter 1: Scale From Zero To Millions Of Users | Need scaling patterns and component knowledge |
| Specific system design problem identified | Corresponding chapter (e.g., Ch. 4-15) for that system | Each system has unique components and tradeoffs |

## CSO KEYWORDS
system design interview, framework, 4-step process, interview process, clarifying questions, high-level design, design deep dive, wrap-up, time management, dos and don'ts, interview tips, requirement clarification, design scope, buy-in, collaboration, over-engineering, red flags, system design approach, interviewer expectations, time allocation, design process, open-ended design, ambiguous requirements
