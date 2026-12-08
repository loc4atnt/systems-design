# Application Architecture: the Modular Monolith

How to structure one deployable so it stays understandable as it grows and can be split later along lines that already exist.

**Contents:** Shape · Finding module boundaries · Rules that keep modules honest · How modules talk · Entry points · Authentication and authorization · Files · Real-time · Integrating third parties · Running more than one instance · Building on a framework or CMS · Diagram to include · Mistakes

---

## Shape

```
            CDN / TLS / reverse proxy
                      │
        ┌─────────────┴─────────────┐
        │   App instance(s), stateless   │   ← same image, 1..N copies
        │  ┌────────┬────────┬────────┐ │
        │  │ Orders │Billing │Catalog │ │   ← modules: public interface + private internals
        │  └───┬────┴───┬────┴───┬────┘ │
        │      └── shared kernel ──┘     │   ← auth context, DB access, logging, job enqueue
        └──────────────┬────────────────┘
                       │
      ┌────────────────┼──────────────────┐
      ▼                ▼                  ▼
 Primary database   Object storage   Job workers (same codebase,
 (source of truth)  (files)          different process type)
```

One codebase produces every process type: web, worker, scheduler. They differ only in the entry command. This keeps a single version of the business logic and a single deploy.

## Finding module boundaries

A module is a business capability with its own data, not a technical layer. "Orders", "Billing", "Catalogue", "Identity", "Notifications" are modules. "Controllers", "Services", "Repositories" are layers inside a module.

Ways to find them:

- **Follow the nouns that have a lifecycle.** Things with states and their own rules (an order, an invoice, a booking) anchor a module.
- **Follow who changes it.** Features requested by different stakeholders tend to belong apart.
- **Follow the transactions.** Data that must change together atomically belongs in the same module. If two candidate modules need a transaction across them on every request, they are one module.
- **Follow the rate of change.** Volatile product logic should not be tangled with stable infrastructure such as identity.

Start with three to seven modules. A system with twenty modules on day one has guessed. It is easy to split a module later and hard to merge two that have grown apart.

## Rules that keep modules honest

1. **Each table has one owning module.** Only the owner writes it. Other modules do not join against it directly. They ask the owner.
2. **Each module exposes a small public interface** (functions or a service class) and keeps everything else private. Enforce it with whatever the language offers: packages, visibility, lint rules on import paths, or an architecture test.
3. **Dependencies point one way.** Draw the module graph. If it has a cycle, extract the shared concept or merge the modules.
4. **Cross-module foreign keys are references by ID.** A database foreign key across modules is acceptable in a monolith and useful for integrity, but treat it as a deliberate coupling and keep them few.
5. **The shared kernel stays small.** Authentication context, database access, logging, configuration, job enqueueing. Business rules do not live there.

These rules cost little and are the reason later extraction is an afternoon of plumbing instead of a rewrite.

## How modules talk

| Mechanism | Use for | Note |
|---|---|---|
| Direct call to the other module's public interface | Queries, and commands that must succeed together | Runs in the caller's transaction. This is the monolith's superpower, so use it. |
| In-process event, handled synchronously in the same transaction | "When an order is paid, reserve stock" where both must commit or neither | Keeps the modules decoupled in code while staying atomic |
| Event recorded in the database and handled by a background job | "When an order is paid, send the receipt" where the follow-up can lag and retry | The event row or job is written in the same transaction as the change (see `background-work.md`) |

Avoid HTTP calls between modules of the same application. They add failure modes and remove transactions for no gain.

## Entry points

- **HTTP API** for the product's own frontends. Keep handlers thin: authenticate, validate input, call a module, shape the response.
- **Admin and back-office UI.** Often the same app with stricter authorization. Give support and operations real tools early, because otherwise they will ask engineers to run SQL.
- **Inbound webhooks** from payment providers and partners. Verify the signature, store the raw event, return 2xx quickly, and process in a job. Deduplicate by the provider's event ID.
- **Scheduled tasks and CLI commands** for maintenance and imports.

API basics worth deciding once: consistent error format with stable codes, cursor-based pagination on anything that grows, idempotency keys on create and payment endpoints, a versioning approach (additive changes by default, a version prefix only when breaking), and request size limits.

## Authentication and authorization

- **Sessions.** For a first-party web app, server-side sessions with a secure, HTTP-only, same-site cookie are simple and revocable. Store sessions in the database or a signed cookie. Tokens (JWT) fit third-party API access and mobile clients, at the cost of harder revocation.
- **Do not build password handling from scratch.** Use the framework's or an identity provider. Offer single sign-on for business customers when they ask.
- **Authorization lives in one place per module**, expressed as policies ("can this user do this action on this record?") and called from every entry point. The classic leak is an endpoint that checks the user is logged in but not that the record is theirs.
- **Tenancy is part of authorization.** Every query is scoped by tenant. See `data.md` for enforcing this in the database.

## Files

Uploaded and generated files go to object storage, never to the app server's disk. Reasons: app instances stay stateless and replaceable, files survive a server loss, and file backup is separate from database backup.

- Store the object key and metadata in the database. The bytes live in the bucket.
- Upload directly from the browser with a short-lived pre-signed URL so large files do not pass through the app.
- Serve private files through short-lived signed URLs after an authorization check. Serve public files through the CDN.
- Scan and validate uploads (type, size) in a background job before treating them as usable.

## Real-time

A single application handles more real-time than expected.

- **Server-sent events** for server-to-client updates (notifications, live status, progress). Works over plain HTTP, reconnects automatically.
- **WebSockets** when the client also sends frequently (chat, collaborative cursors).
- **Fan-in between instances.** With more than one app instance, an event raised on instance A must reach clients connected to B. Use the database's notify mechanism (PostgreSQL `LISTEN/NOTIFY`) or a small pub/sub. Payloads carry an ID. Clients or instances fetch the current state.
- **Polling is fine** for dashboards that refresh every 10 to 30 seconds. It is the simplest thing that works.

Tens of thousands of mostly idle connections fit on one or two instances. Beyond that the connection tier becomes a separate component (see `graduation.md`).

## Integrating third parties

Wrap each external service (payments, SMS, email, maps, e-signature, accounting) in an adapter with an interface the rest of the code uses. Benefits: the provider can be swapped or doubled, tests can fake it, and its failures are handled in one place.

Rules for calls out:

- Never hold a database transaction open across a network call. Commit, then call, then record the result in a new transaction, with a job making the sequence reliable.
- Every call has a timeout. Every retry is safe because the request carries an idempotency key or the operation is naturally idempotent.
- A provider outage degrades one feature. It must not take down request handling. Calls made from jobs achieve this naturally.

## Running more than one instance

Going from one app instance to two is the cheapest availability improvement, and it exposes hidden assumptions. Check each:

| Assumption that breaks | Fix |
|---|---|
| In-memory sessions | Database or cookie sessions |
| In-memory cache treated as truth | Cache only what can be stale, or use a shared cache |
| Scheduler runs in the app process, so every instance fires each cron | Single scheduler process, or a database lock per run (see `background-work.md`) |
| Files written to local disk | Object storage |
| In-memory rate limiter or counters | Count in the database or shared cache, or accept per-instance limits |
| WebSocket broadcast only reaches local clients | Fan-in via database notify or pub/sub |
| Migrations run on every instance at boot | Run once as a separate release step |

Design for two instances from the start even when deploying one. It costs nothing early and makes zero-downtime deploys possible.

## Building on a framework or CMS

Many centralized systems sit on an opinionated framework or a headless CMS (Strapi, Directus, Payload, Django admin, Rails, Laravel). The same principles hold, with adjustments:

- Let the framework own what it is good at: content modelling, admin UI, CRUD, auth scaffolding. Put business rules in services or lifecycle hooks grouped by module, not scattered through controllers.
- Know what it does to the database. Generated schemas often lack the constraints and indexes the business rules need. Add them through migrations the framework tolerates.
- Custom endpoints and middleware must enforce ownership and tenancy explicitly. Generated CRUD routes are a common source of data leaks when permissions are left at defaults.
- Put a CDN and cache headers in front of public content delivery. CMS-backed sites are read-heavy, and caching at the edge is what makes them fast.
- Treat the CMS as one module of the system when the product has significant logic beyond content.

## Diagram to include

Every design should carry one diagram showing: clients, the edge (CDN, proxy), app process types, the database (and standby if any), object storage, external services, and arrows labelled with what flows. Text diagrams are fine. If the diagram needs more than about ten boxes, the system is probably not centralized any more or the diagram is at the wrong level.

## Mistakes

| Mistake | Consequence | Instead |
|---|---|---|
| Organising top-level folders by technical layer only | Every feature touches every folder, boundaries never form | Modules by business capability, layers inside |
| Any code querying any table | Hidden coupling, impossible to change a schema safely | Table ownership and public interfaces |
| Business rules in controllers or UI | Rules duplicated and inconsistent across entry points | Rules in the module, entry points thin |
| "Microservices" that share the monolith's database | Distributed costs with monolith coupling | One deployable until a boundary is ready to own its data |
| External call inside a transaction | Locks held for seconds, pool exhaustion during provider slowness | Commit first, call from a job |
| Generic "utils" or "common" module that everything imports | Becomes the real monolith inside the monolith | Small shared kernel, strict about what enters |
