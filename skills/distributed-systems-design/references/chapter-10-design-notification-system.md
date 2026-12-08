# Chapter 10: Design a Notification System

## DECISION GATE
**This chapter applies when ANY are true:**
- [ ] System needs to send push notifications, SMS messages, or emails to users
- [ ] System must deliver time-sensitive alerts across multiple channels (mobile, SMS, email)
- [ ] Need to build or scale a multi-channel messaging/alerting platform
- [ ] System must handle millions of notifications per day with reliability guarantees
- [ ] Application requires user-configurable notification preferences and opt-out

**This chapter does NOT apply when:**
- [ ] System has no need to communicate with end users asynchronously
- [ ] Only in-app or synchronous messaging is required (e.g., chat)
- [ ] Notification volume is trivially small (hundreds per day) with a single channel

## DETECTION CHECKLIST
Signs this chapter's knowledge is needed:
- [ ] Design mentions "send notifications" or "alert users" without specifying delivery architecture
- [ ] No distinction between notification channels (push, SMS, email) in a multi-platform system
- [ ] Single notification server handling all sending logic (SPOF risk)
- [ ] No message queue between notification creation and third-party delivery
- [ ] No mention of retry mechanism for failed notification deliveries
- [ ] No deduplication strategy for preventing duplicate notifications
- [ ] No rate limiting on notification frequency per user
- [ ] No user opt-in/opt-out settings for notification channels
- [ ] No notification templates for consistent formatting
- [ ] No analytics or event tracking for notification lifecycle

## PROBLEM -> COMPONENT FIT TABLE
| Problem/Requirement | Component/Technique | Why It Fits | Tradeoff |
|---------------------|---------------------|-------------|----------|
| Send push to iOS devices | APNs (Apple Push Notification Service) | Apple's required channel for iOS push | Vendor lock-in; must manage device tokens |
| Send push to Android devices | FCM (Firebase Cloud Messaging) | Google's standard push service for Android | Not available in China; need alternatives like Jpush, PushY |
| Send SMS messages | Third-party SMS service (Twilio, Nexmo) | Commercial services handle carrier complexity | Per-message cost; delivery not guaranteed |
| Send emails at scale | Third-party email service (Sendgrid, Mailchimp) | Better delivery rate and built-in analytics | Cost; dependency on external provider |
| Decouple notification creation from delivery | Message queues (per notification type) | Buffers load spikes; isolates failures per channel | Added complexity; eventual consistency |
| Prevent data loss on failed delivery | Notification log database + retry mechanism | Persists notification data; enables retry | Storage cost; retry logic complexity |
| Avoid duplicate notifications | Dedupe mechanism using event ID | Checks if event was already seen before sending | Cannot guarantee exactly-once delivery in distributed systems |
| Reduce notification fatigue | Rate limiting per user | Caps notification frequency so users don't opt out entirely | Some legitimate notifications may be delayed or dropped |
| Consistent notification formatting | Notification templates | Preformatted with customizable parameters; reduces errors | Template management overhead |
| Understand notification effectiveness | Analytics service + event tracking | Tracks open rate, click rate, engagement | Additional infrastructure; data pipeline needed |
| Prevent spam / unauthorized sends | Authentication (appKey/appSecret) | Only verified clients can call notification APIs | Key management overhead |

## IMPLEMENTATION CHECKLIST

### Before Starting (Scope the Problem)
- [ ] What types of notifications are required? (push, SMS, email, or all three)
- [ ] Is this a real-time or soft real-time system? (slight delay acceptable under high load?)
- [ ] What devices are supported? (iOS, Android, laptop/desktop)
- [ ] What triggers notifications? (client applications, server-side scheduled jobs, or both)
- [ ] Can users opt out of notifications?
- [ ] What is the expected volume? (e.g., 10M push, 1M SMS, 5M emails per day)

### High-Level Design Steps
- [ ] Step 1: Identify the different notification types and their delivery channels
  - Verify: Each channel (iOS push, Android push, SMS, email) has a distinct third-party service identified
- [ ] Step 2: Design the contact info gathering flow
  - Verify: On app install or sign-up, device tokens, phone numbers, and emails are collected and stored in the database
- [ ] Step 3: Design the initial notification sending/receiving flow with a single notification server
  - Verify: Services 1..N call notification system, which routes to APNs/FCM/SMS service/Email service
- [ ] Step 4: Identify problems with the initial design (SPOF, scalability, performance bottleneck)
  - Verify: All three problems are explicitly called out
- [ ] Step 5: Improve the design by extracting DB/cache, adding horizontal scaling, and introducing message queues
  - Verify: Each notification type has its own message queue; workers pull from queues and send to third-party services

### Deep Dive Steps
- [ ] Step 1: Add reliability mechanisms -- notification log database for persistence, retry on failure
  - Verify: Workers persist to notification log; failed deliveries are re-queued with a retry limit
- [ ] Step 2: Add deduplication logic using event IDs to reduce duplicate notifications
  - Verify: Before sending, system checks if event ID has been seen; discards if duplicate
- [ ] Step 3: Add notification templates system for consistent formatting
  - Verify: Templates use parameterized placeholders (e.g., [ITEM NAME], [DATE])
- [ ] Step 4: Add notification settings table (user_id, channel, opt_in) and check before sending
  - Verify: System queries user opt-in status per channel before dispatching any notification
- [ ] Step 5: Add rate limiting to cap notifications per user
  - Verify: Frequency cap prevents user from receiving too many notifications
- [ ] Step 6: Add authentication and security (appKey/appSecret for push notification APIs)
  - Verify: Only authenticated/verified clients can call the notification APIs
- [ ] Step 7: Add monitoring for queued notifications and alerting when queue depth grows
  - Verify: Dashboard tracks queued message count; alerts trigger when workers fall behind
- [ ] Step 8: Add event tracking and analytics integration
  - Verify: Notification lifecycle events (start -> pending -> sent -> delivered -> click/unsubscribe -> error) are tracked

### After Design (Wrap-Up)
- [ ] Addressed single points of failure by using multiple notification servers with horizontal scaling
- [ ] Discussed retry mechanism and notification log for reliability
- [ ] Discussed security via appKey/appSecret authentication
- [ ] Discussed monitoring and tracking at every stage of notification flow
- [ ] Discussed user settings and opt-out respect
- [ ] Discussed rate limiting to prevent notification fatigue

## KEY CONCEPTS

### Notification Types (iOS Push, Android Push, SMS, Email)
**Definition:** Three types of notification formats: mobile push notification (iOS via APNs, Android via FCM), SMS message (via third-party services like Twilio/Nexmo), and Email (via services like Sendgrid/Mailchimp).
**When to use:** Any system that needs to alert or inform users across multiple platforms and channels.
**When NOT to use:** Systems that only need in-app real-time communication.
**Correct usage:** Each channel has its own delivery path, third-party service, and device/contact token. A user can have multiple devices, each with its own device token.
**Misuse indicators:** Treating all channels identically; not accounting for platform-specific requirements (e.g., APNs payload format).
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Reaches users on their preferred channel | Must integrate and maintain multiple third-party services |
| Redundancy -- if one channel fails, others still work | Cost increases with each additional channel |
| Higher engagement with multi-channel approach | Complexity of managing opt-in/opt-out per channel |

### Contact Info Gathering Flow
**Definition:** When a user installs the app or signs up, API servers collect user contact info (device tokens, phone numbers, email addresses) and store them in the database.
**When to use:** Any notification system that needs to reach users on their devices.
**When NOT to use:** Anonymous or session-only interactions.
**Correct usage:** Store email and phone number in the `user` table; store device tokens in a separate `device` table with a one-to-many relationship (one user, many devices).
**Misuse indicators:** Storing device tokens in the user table (limits to one device); not updating tokens when devices change.
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Enables targeting across all user devices | Must keep device tokens up to date |
| Centralized contact info for all channels | Privacy/compliance requirements for storing PII |

### Message Queues for Decoupling
**Definition:** Message queues remove dependencies between components and serve as buffers when high volumes of notifications are to be sent. Each notification type is assigned a distinct message queue so an outage in one third-party service will not affect other notification types.
**When to use:** When notification volume is high and you need to isolate failures between channels.
**When NOT to use:** Trivially small notification volume where synchronous sending suffices.
**Correct usage:** Separate queues per channel (iOS PN queue, Android PN queue, SMS queue, Email queue); workers pull from queues and send to third-party services; retry on error by re-queuing.
**Misuse indicators:** Single shared queue for all notification types; no retry mechanism on the queue.
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Channel isolation -- SMS outage does not block push | More queues to manage and monitor |
| Handles burst traffic via buffering | Adds latency (soft real-time, not hard real-time) |
| Enables independent scaling per channel | Requires monitoring queue depth for backlog detection |

### Notification Log and Retry Mechanism
**Definition:** The notification system persists notification data in a database (notification log) and implements a retry mechanism. Notifications can be delayed or re-ordered, but never lost.
**When to use:** Any notification system where data loss is unacceptable.
**When NOT to use:** Fire-and-forget notifications where loss is acceptable.
**Correct usage:** Workers write to notification log before/during sending; on third-party failure, re-queue the notification for retry up to a predefined number of times; alert developers if retries are exhausted.
**Misuse indicators:** No persistence layer; relying solely on in-memory queues; no retry limit (infinite retry loops).
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Prevents data loss | Additional storage and write overhead |
| Enables audit trail and debugging | Retry storms possible if not capped |

### Deduplication Mechanism
**Definition:** A dedupe mechanism that checks if a notification event has been seen before by its event ID. If seen, it is discarded; otherwise, the notification is sent. The distributed nature of the system means exactly-once delivery cannot be fully guaranteed.
**When to use:** Any distributed notification system to reduce duplicate sends.
**When NOT to use:** Systems where duplicate messages are harmless or already handled client-side.
**Correct usage:** Check event ID on arrival; discard duplicates; accept that at-least-once is the realistic guarantee.
**Misuse indicators:** Assuming exactly-once delivery without a dedupe check; no event ID on notification payloads.
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Reduces duplicate notifications significantly | Cannot guarantee 100% exactly-once in distributed systems |
| Simple to implement with event ID lookup | Requires storage for seen event IDs |

### Notification Templates
**Definition:** A preformatted notification that allows customization of parameters, styling, and tracking links. Avoids building every notification from scratch.
**When to use:** Large-scale notification systems sending millions of similarly formatted messages.
**When NOT to use:** Fully dynamic one-off notifications with no repeating structure.
**Correct usage:** Define templates with placeholders (e.g., `[ITEM NAME]`, `[DATE]`); render at send time.
**Misuse indicators:** Hardcoding notification text in application code; no template versioning.
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Consistent format across notifications | Template management and versioning overhead |
| Reduces error margin | Less flexibility for truly unique messages |
| Saves development time | Requires a template storage/retrieval system |

### Notification Settings (User Preferences)
**Definition:** A table storing per-user, per-channel opt-in preferences (user_id, channel, opt_in boolean). Before sending any notification, the system checks if the user is opted in for that channel.
**When to use:** Any notification system where users should control what they receive.
**When NOT to use:** Critical system alerts that must always be delivered regardless of preference.
**Correct usage:** Query notification_setting table before dispatching; respect opt-out; provide UI for users to manage preferences.
**Misuse indicators:** Sending notifications without checking user preferences; no opt-out mechanism.
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Respects user autonomy; improves trust | Some notifications may not reach users who opted out |
| Reduces spam complaints and uninstalls | Adds a DB lookup on every notification send path |

### Rate Limiting
**Definition:** Limiting the number of notifications a user can receive to avoid overwhelming them. Important because users who receive too many notifications may turn off notifications completely.
**When to use:** Any high-volume notification system.
**When NOT to use:** Low-volume systems or critical alerts that must always be delivered.
**Correct usage:** Define per-user frequency caps; enforce before enqueuing; prioritize important notifications.
**Misuse indicators:** No cap on notification frequency; users receiving dozens of notifications per hour.
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Prevents notification fatigue | May delay or suppress legitimate notifications |
| Reduces opt-out/uninstall rates | Requires defining and tuning frequency thresholds |

### Events Tracking and Analytics
**Definition:** Tracking notification lifecycle events (start -> pending -> sent -> delivered -> click / unsubscribe / error) for analytics. Metrics include open rate, click rate, and engagement.
**When to use:** Any notification system that needs to measure effectiveness and understand user behavior.
**When NOT to use:** Prototype or MVP where analytics is not yet a priority.
**Correct usage:** Integrate analytics service; track each state transition; build dashboards for key metrics.
**Misuse indicators:** Sending notifications with no visibility into delivery or engagement rates.
**Tradeoffs:**
| Pro | Con |
|-----|-----|
| Data-driven optimization of notification strategy | Additional infrastructure (analytics pipeline) |
| Visibility into failures and user behavior | Increased event volume and storage |

## ARCHITECTURE WALKTHROUGH

### Component Map
| Component | Role | Technology Options |
|-----------|------|-------------------|
| Service 1..N | Trigger notification sends via API calls | Microservices, cron jobs, distributed systems |
| Notification servers | Validate requests, fetch metadata, enqueue notifications | Custom service with horizontal auto-scaling |
| Authentication / Rate limit | Gate access and throttle notification frequency | appKey/appSecret; token-bucket or similar rate limiter |
| Cache | Store user info, device info, notification templates | Redis, Memcached |
| DB | Persist user data, device settings, notification settings | Relational DB (MySQL, PostgreSQL) |
| Message queues (iOS PN, Android PN, SMS, Email) | Buffer and decouple notification processing per channel | RabbitMQ, Kafka, Amazon SQS |
| Workers | Pull from queues and send to third-party services; handle retries | Worker pool with auto-scaling |
| Notification log | Persist every notification for reliability and audit | Database (append-heavy store) |
| Notification template store | Store preformatted notification templates | DB or file-based template store |
| Analytics service | Track notification lifecycle events and engagement | Custom analytics pipeline or third-party |
| APNs | Deliver push notifications to iOS devices | Apple Push Notification Service |
| FCM | Deliver push notifications to Android devices | Firebase Cloud Messaging (alternatives: Jpush, PushY) |
| SMS service | Deliver SMS messages | Twilio, Nexmo |
| Email service | Deliver emails | Sendgrid, Mailchimp |

### Data Flow
1. A service (1..N) calls the notification server API to send a notification
2. Notification server authenticates the request (appKey/appSecret) and applies rate limiting
3. Notification server validates inputs (emails, phone numbers, etc.)
4. Notification server fetches metadata (user info, device tokens, notification settings) from cache or DB
5. Notification server checks user opt-in setting for the target channel; skips if opted out
6. Notification server constructs the notification payload (using templates if applicable) and enqueues it to the appropriate message queue (iOS PN / Android PN / SMS / Email)
7. Workers pull notification events from their respective message queues
8. Workers persist the notification to the notification log database
9. Workers send the notification to the corresponding third-party service (APNs, FCM, SMS service, Email service)
10. On success: third-party service delivers to the user's device; event is tracked (sent -> delivered)
11. On failure: notification is re-queued for retry (up to a predefined number of times); if retries exhausted, alert developers
12. Analytics service tracks lifecycle events (start -> pending -> sent -> delivered -> click / unsubscribe / error)

### API Design
| Endpoint | Method | Parameters | Response |
|----------|--------|------------|----------|
| `/api/v1/sms/send` | POST | `{ "to": [{"user_id": 123456}], "from": {"phone": "..."}, "body": "..." }` | 200 OK / error |
| `/api/v1/email/send` | POST | `{ "to": [{"user_id": 123456}], "from": {"email": "..."}, "subject": "...", "content": [{"type": "text/plain", "value": "..."}] }` | 200 OK / error |
| `/api/v1/push/send` | POST | `{ "to": [{"user_id": 123456}], "payload": {"aps": {"alert": {...}, "badge": N}} }` | 200 OK / error |

### Data Model
| Table/Store | Fields | Purpose |
|-------------|--------|---------|
| `user` | user_id (bigint), email (varchar), country_code (integer), phone_number (integer), created_at (timestamp) | Store user contact info for SMS and email |
| `device` | id (bigint), device_token (varchar), user_id (bigint), last_logged_in_at (timestamp) | Store device tokens for push notifications; one-to-many with user |
| `notification_setting` | user_id (bigInt), channel (varchar: push/email/SMS), opt_in (boolean) | Per-user, per-channel opt-in preference |
| `notification_log` | notification_id, user_id, channel, status, payload, created_at, retry_count | Persistence for reliability, audit, and retry tracking |

## DESIGN REVIEW CRITERIA
When reviewing a system design, check:

### Completeness
- [ ] All three notification types addressed (push, SMS, email)?
- [ ] Contact info gathering flow defined (device tokens, phone numbers, emails)?
- [ ] Separate message queues per notification channel?
- [ ] Worker pools for processing each queue?
- [ ] Notification log database for persistence?
- [ ] Notification settings / user preferences table?
- [ ] Notification templates for consistent formatting?
- [ ] Analytics and event tracking integrated?
- [ ] Authentication layer (appKey/appSecret) on notification APIs?

### Correctness
- [ ] Device table has one-to-many relationship with user table (user can have multiple devices)?
- [ ] Deduplication uses event ID, not payload content?
- [ ] Rate limiting applied per user, not globally?
- [ ] Retry mechanism has a cap (predefined number of retries), not infinite?
- [ ] Opt-in check occurs before enqueuing, not after?

### Scalability
- [ ] Notification servers support horizontal auto-scaling?
- [ ] Database and cache are separated from the notification server?
- [ ] Each notification channel can scale independently (separate queues and worker pools)?
- [ ] Worker count can increase when queue depth grows?

### Reliability
- [ ] No single point of failure (multiple notification servers)?
- [ ] Notification data persisted before delivery attempt?
- [ ] Failed deliveries are retried via re-queuing?
- [ ] Alert sent to developers when retries are exhausted?
- [ ] Third-party service outage in one channel does not affect other channels?

## COMPONENT AUDIT TABLE
| Component | Must Have? | Purpose | Missing = What Breaks |
|-----------|-----------|---------|----------------------|
| Notification servers (multiple) | Yes | Accept API requests, validate, enqueue | SPOF; system goes down if single server fails |
| Message queues (per channel) | Yes | Decouple and buffer notification processing | Tight coupling; one channel failure cascades to all; no burst handling |
| Workers | Yes | Pull from queues and send to third-party services | Notifications sit in queue indefinitely |
| Cache | Yes | Fast lookup of user info, device tokens, templates | Every notification requires DB read; high latency under load |
| DB | Yes | Persist user data, settings, notification logs | No state persistence; data loss |
| Notification log | Yes | Data persistence and retry support | Lost notifications on failure; no audit trail |
| Authentication (appKey/appSecret) | Yes | Prevent unauthorized/spam notifications | Anyone can trigger notifications; spam flood |
| Rate limiter | Yes | Cap notification frequency per user | Users overwhelmed; mass opt-outs |
| Notification templates | Recommended | Consistent formatting, reduced errors | Inconsistent notifications; higher dev effort per message |
| Notification settings table | Yes | Respect user opt-in/opt-out preferences | Sending to users who opted out; legal/compliance risk |
| Analytics service | Recommended | Track delivery, open rates, engagement | No visibility into notification effectiveness |
| Dedupe mechanism | Yes | Prevent duplicate notifications | Users receive the same notification multiple times |

## TRADEOFF EVALUATION
| Decision | Option A | Option B | Choose A When | Choose B When |
|----------|----------|----------|---------------|---------------|
| Single notification server vs. multiple | Single server | Multiple servers with auto-scaling | Never in production (SPOF) | Always for production systems |
| Synchronous delivery vs. message queues | Direct send to third-party | Enqueue then worker processes | Trivial volume, prototype | Any production system with meaningful volume |
| Single shared queue vs. per-channel queues | One queue for all types | Separate queue per channel (iOS PN, Android PN, SMS, Email) | Simplicity is paramount and volume is low | Channel isolation needed; prevent cascading failures |
| Build email/SMS infra vs. third-party | Self-hosted SMTP / carrier integration | Sendgrid, Mailchimp, Twilio, Nexmo | Full control needed; massive scale justifies cost | Faster time to market; better deliverability out of the box |
| Exactly-once vs. at-least-once delivery | Exactly-once (extremely hard in distributed) | At-least-once with dedupe | Theoretically desirable but practically unachievable | Realistic choice; use dedupe to minimize duplicates |
| FCM vs. alternative push (Jpush, PushY) | FCM | Jpush / PushY | Targeting global Android users outside China | Targeting Chinese market where FCM is unavailable |

## RED FLAGS
| Flag | Severity | Why It's Wrong | What to Do Instead |
|------|----------|----------------|-------------------|
| Single notification server | Critical | Single point of failure; cannot scale | Use multiple servers with horizontal auto-scaling |
| No message queue between notification server and third-party services | High | Tight coupling; burst traffic causes failures; one channel outage blocks all | Introduce per-channel message queues |
| No retry mechanism for failed deliveries | High | Notifications silently lost when third-party service has transient errors | Implement retry with re-queuing and a retry cap |
| No notification log / persistence | High | No way to recover or audit lost notifications | Persist every notification to a log database |
| No deduplication | Medium | Users receive duplicate notifications, eroding trust | Implement event-ID-based dedupe check |
| No rate limiting | Medium | Users overwhelmed, leading to mass opt-out or app uninstall | Enforce per-user frequency caps |
| No user opt-out mechanism | High | Legal/compliance risk; terrible user experience | Add notification_setting table; check before every send |
| Assuming exactly-once delivery | Medium | Distributed systems cannot guarantee exactly-once | Design for at-least-once with dedupe |
| All notification processing in one server | High | Cannot scale DB, cache, and processing independently | Separate DB/cache; use dedicated workers per channel |
| No monitoring of queue depth | Medium | Undetected backlog; delayed notifications | Monitor queued message count; auto-scale workers |

## COMMON MISTAKES
| Mistake | Why People Make It | Reality |
|---------|-------------------|---------|
| Jumping straight to push notifications without discussing SMS and email | Push is most familiar | Interviewer expects coverage of all three channels |
| Designing with a single notification server | Simpler initial design | Must discuss SPOF and the path to horizontal scaling |
| Forgetting contact info gathering flow | Seems trivial | Shows understanding of the full lifecycle; device tokens are critical |
| Not separating queues by notification type | Seems like over-engineering | Channel isolation is crucial; one vendor outage should not block others |
| Claiming exactly-once delivery | Sounds better than at-least-once | Distributed systems fundamentally cannot guarantee exactly-once; acknowledge this and add dedupe |
| Ignoring notification settings/opt-out | Focused on the "sending" path | User preference respect is a core requirement, not an afterthought |
| Skipping analytics and event tracking | Not the "core" feature | Demonstrates maturity; interviewers value monitoring and observability discussion |

## SCALING TRIGGERS
| Current State | Bottleneck Signal | Add This | Result |
|---------------|-------------------|----------|--------|
| Single notification server | SPOF; any failure stops all notifications | Multiple notification servers + load balancer | Fault tolerance; horizontal scaling |
| DB and cache co-located with notification server | Hard to scale DB/cache independently; resource contention | Separate DB and cache into their own tiers | Independent scaling of compute, cache, and storage |
| Single queue for all channels | One slow vendor blocks all notifications | Per-channel message queues | Channel isolation; independent throughput |
| Fixed worker pool | Queue depth growing; delivery delays | Auto-scaling worker pool based on queue depth | Throughput matches demand |
| No caching | Every notification requires DB queries for user/device info | Add cache layer (Redis/Memcached) | Reduced DB load; lower latency |
| Growing notification volume | Workers cannot keep up; queue backlog | Add more workers; consider partitioned queues | Higher throughput |

## FAILURE MODE ANALYSIS
| What Fails | Cascade Effect | Detection | Recovery |
|------------|---------------|-----------|----------|
| Single notification server (initial design) | All notification processing stops | Health check failure; zero notifications sent | Redesign with multiple servers + auto-scaling |
| APNs outage | iOS push notifications not delivered | Delivery error responses from APNs; growing iOS PN queue | Retry from queue; notifications buffered until APNs recovers; other channels unaffected |
| FCM outage | Android push notifications not delivered | Delivery error responses from FCM; growing Android PN queue | Retry from queue; consider alternative services (Jpush, PushY) for critical markets |
| SMS third-party service down | SMS messages not delivered | Error responses from Twilio/Nexmo; SMS queue depth growing | Retry; failover to alternative SMS provider if configured |
| Email service down | Emails not delivered | Error responses from Sendgrid/Mailchimp; email queue depth growing | Retry from queue; emails buffered |
| Worker crash | Notifications in that worker's batch not processed | Queue messages remain unacknowledged; monitoring shows stalled queue | Other workers pick up unacknowledged messages; auto-scale replacement workers |
| Database down | Cannot fetch user info, device tokens, settings | DB connection errors; notification processing halts | Failover to DB replica; cache serves reads in interim |
| Cache failure | All lookups go to DB; increased latency | Cache miss rate spikes; DB load increases | Fallback to DB reads; restart/replace cache nodes |
| Message queue failure | Notifications cannot be enqueued or dequeued | Queue health metrics fail; notification pipeline stalls | Queue cluster failover; persist to notification log as backup |

## ESTIMATION TEMPLATE
| Metric | Assumption | Calculation | Result |
|--------|-----------|-------------|--------|
| Daily push notifications | Given in requirements | -- | 10 million / day |
| Daily SMS messages | Given in requirements | -- | 1 million / day |
| Daily emails | Given in requirements | -- | 5 million / day |
| Total daily notifications | Sum of all channels | 10M + 1M + 5M | 16 million / day |
| Average notifications per second | 16M / 86,400 | 16,000,000 / 86,400 | ~185 per second (avg) |
| Peak notifications per second | Assume 5x average | 185 * 5 | ~925 per second |

## TERMINOLOGY
| Term | Definition |
|------|-----------|
| APNs (Apple Push Notification Service) | Apple's remote service for propagating push notifications to iOS devices |
| FCM (Firebase Cloud Messaging) | Google's service for sending push notifications to Android devices |
| Provider | A component that builds and sends notification requests to APNs. Provides device token and JSON payload |
| Device token | A unique identifier used for sending push notifications to a specific device |
| Payload | A JSON dictionary containing a notification's content (title, body, badge, etc.) |
| Notification template | A preformatted notification with customizable parameters, styling, and tracking links |
| Notification setting | Per-user, per-channel preference (opt-in boolean) controlling whether a user receives a notification type |
| Notification log | A database that persists all notification data for reliability, retry, and audit purposes |
| Dedupe mechanism | Logic that checks an event ID to determine if a notification has already been processed, discarding duplicates |
| Workers | Servers that pull notification events from message queues and send them to third-party services |
| Event tracking | Tracking notification lifecycle states: start -> pending -> sent -> delivered -> click / unsubscribe / error |
| Soft real-time | System aims to deliver as soon as possible but slight delay under high load is acceptable |

## RATIONALIZATION COUNTERS
| Excuse | Reality |
|--------|---------|
| "We only need push notifications" | Interviewers expect you to address all three channels (push, SMS, email) and their differences |
| "A single server is fine for the initial design" | You must discuss why it is a SPOF and how to evolve to multiple servers with horizontal scaling |
| "We don't need message queues -- just send directly" | Direct sending couples your system to third-party availability and provides no burst buffering |
| "Exactly-once delivery is guaranteed" | Distributed systems cannot guarantee exactly-once; design for at-least-once with deduplication |
| "Users don't need opt-out" | Opt-out is a basic requirement for user trust and often a legal requirement |
| "Retry is unnecessary -- third-party services are reliable" | Third-party services have transient failures; retry with persistence is essential for no-data-loss guarantee |
| "Analytics can be added later" | Discussing event tracking and monitoring shows design maturity and is expected in interviews |
| "One queue for all notifications is simpler" | Per-channel queues provide failure isolation -- an SMS outage should not block email delivery |

## SKILL CHAIN

### TRIGGERS (When to invoke this chapter's knowledge)
Invoke this when:
- [ ] User asks about designing a notification, alerting, or messaging system
- [ ] System design requires sending push notifications, SMS, or emails to users at scale
- [ ] Existing design has no clear notification delivery architecture
- [ ] Design review reveals missing reliability, retry, or deduplication in a notification flow
- [ ] System needs multi-channel user communication (mobile + SMS + email)

### PRODUCES (What state exists after applying)
After applying this:
- State: A scalable, reliable notification system with per-channel message queues, worker pools, retry mechanisms, deduplication, rate limiting, user preference management, and analytics
- Artifacts: Component architecture diagram; data model (user, device, notification_setting, notification_log tables); API design; data flow description; failure mode analysis

### NEXT CAPABILITY NEEDED
| If | Then Need | Because |
|----|-----------|---------|
| Notification volume exceeds single-region capacity | Multi-region deployment / geo-distributed architecture | Latency and reliability for global users |
| Rate limiting needs sophisticated rules | Rate limiter design (Chapter 4) | Token bucket or sliding window algorithms for frequency capping |
| Message queue selection and tuning needed | Message queue deep dive (Kafka vs. RabbitMQ vs. SQS) | Different queues have different durability and throughput tradeoffs |
| Need to store and query billions of notification logs | Database sharding and partitioning | Single DB cannot handle the write volume of notification logs at massive scale |
| Real-time notification delivery tracking needed | WebSocket or SSE for live status updates | Push-based updates to dashboards and admin tools |

## CSO KEYWORDS
notification system, push notification, SMS, email, APNs, FCM, Firebase Cloud Messaging, Apple Push Notification Service, Twilio, Nexmo, Sendgrid, Mailchimp, message queue, notification template, notification settings, opt-in, opt-out, rate limiting, retry mechanism, notification log, deduplication, dedupe, event tracking, analytics, open rate, click rate, device token, payload, workers, third-party service, contact info gathering, soft real-time, horizontal scaling, SPOF, appKey, appSecret, notification delivery, multi-channel messaging, notification pipeline
