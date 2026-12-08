# Reliability and Operations for a Centralized System

A centralized system has one database, so its trustworthiness comes down to: can it be restored, how fast, and how do we know when it is unhealthy. This file covers the minimum that every such system needs and how to size the rest to the stated requirements.

**Contents:** Start from RPO and RTO · Backup and redundancy tiers · What a backup must include · Restore drills · Hosting choice · Deploys · Monitoring and alerts · Security baseline · Routine maintenance · Runbook · Review questions

---

## Start from RPO and RTO

Two numbers drive every choice here. Get them from whoever owns the business risk, in plain language.

- **RPO (recovery point objective):** how much recent data may be lost. "If we lost the last hour of orders, what would happen?"
- **RTO (recovery time objective):** how long the system may be down. "If it were down for the afternoon, what would that cost?"

Answers are often looser than engineers assume for internal tools (a day, a few hours) and tighter for anything customer-facing with money involved (minutes). Size the solution to the answer. Paying for a five-minute RTO on a tool used twice a week is over-engineering. Running a shop with nightly backups only is under-engineering.

## Backup and redundancy tiers

| Tier | Setup | RPO | RTO | Fits |
|---|---|---|---|---|
| 1 | Nightly logical dump or volume snapshot, copied off the server | Up to 24 h | Hours | Internal tools, prototypes, data that can be re-entered |
| 2 | Continuous log archiving with point-in-time recovery (PITR), plus periodic base backups | Seconds to minutes | 30 min to hours (grows with database size) | The sensible minimum for any production system with customer data |
| 3 | Tier 2 plus a warm standby replica, manual promotion | Seconds | 10 to 30 min including the decision | Customer-facing systems with business-hours support |
| 4 | Managed database with a multi-zone standby and automatic failover, plus PITR | Near zero (synchronous) to seconds | 30 s to a few minutes | Systems with an uptime commitment |
| 5 | Tier 4 plus a replica or backup copy in a second region | Seconds to minutes | Tens of minutes, plus the decision to switch | Regulatory or contractual disaster-recovery requirements |

Notes:

- **A replica is not a backup.** A mistaken `DELETE` or a bad migration replicates instantly. PITR is what recovers from human and software error, which is the more common kind.
- A managed database service gives tiers 2 to 4 as settings. For a small team this is usually the best money spent on the system.
- Keep at least one backup copy in a different account or provider from the primary, so a compromised or deleted account does not take the backups with it.
- Encrypt backups and control who can read them. A backup is a full copy of the data.
- State retention: for example daily for 30 days, monthly for a year.

Tier 5 is still a centralized design. Needing both regions live at once is the point where it becomes a distributed one.

## What a backup must include

The database is not the whole system. A recovery plan covers:

- Database (data and the ability to replay to a point in time).
- Uploaded and generated files in object storage: enable versioning and, where the files matter, cross-region or cross-account replication.
- Secrets and configuration: environment variables, API keys, certificates, encryption keys. Losing the key that encrypts a column loses the column.
- Infrastructure definition: enough scripts or infrastructure-as-code to rebuild the servers without archaeology.
- The application: the repository and the exact deployed version.

## Restore drills

An untested backup is a hope. Schedule a drill (quarterly is reasonable, and after any change to the backup setup):

1. Restore the latest backup into a fresh environment.
2. Recover to a chosen point in time.
3. Start the application against it and check a few known records.
4. Record how long it took. That is the real RTO. Compare with the requirement.

Automating a weekly restore-and-verify job is cheap and catches silent backup failures. Alert when a backup fails or is older than expected.

## Hosting choice

Choose the least operational surface that meets the requirements.

| Option | Good for | Watch out for |
|---|---|---|
| Managed app platform (PaaS) plus managed database | Small teams without operations specialists. Deploys, TLS, scaling, and logs come built in. | Cost per unit of compute is higher; fewer knobs |
| One or two virtual machines with containers and a reverse proxy, plus managed database | Teams comfortable with Linux who want lower cost and full control | The team owns patching, deploys, and monitoring |
| Everything on one VM including the database | Internal tools and tight budgets | Backups, upgrades, and recovery are all manual. Tier 2 backups are still required. |
| Managed container service | Several process types with autoscaling needs | More moving parts than a PaaS |
| Kubernetes | Organisations that already run a platform team and many services | Not justified by one deployable. Operating the cluster becomes a job. |
| On-premises or customer-hosted | Data residency or customer mandate | Plan remote access, monitoring, and upgrades as part of the design |

Keep the database on a managed service unless there is a specific reason not to. It is the component where mistakes are least recoverable.

## Deploys

Goals: no downtime for users, and a fast way back.

- **Two or more app instances behind a proxy**, replaced one at a time (rolling), with a health check gating traffic. On a single host, start the new version beside the old and switch the proxy (blue/green).
- **Graceful shutdown.** On a stop signal the instance stops accepting new requests, finishes in-flight ones within a timeout, and exits. Workers finish or checkpoint their job.
- **Migrations run once, as a separate step, before the new code**, and are backward compatible with the old code still running (expand, migrate, contract: see `data.md`).
- **Rollback is redeploying the previous image.** Because migrations were backward compatible, old code still works on the new schema.
- **Feature flags** for risky changes, so code can ship dark and be turned off without a deploy.
- **Staging** that resembles production in shape (same database engine and version, same process types), fed with realistic or anonymised data.
- **One-command, automated deploys.** A deploy that needs a checklist will eventually be done wrong at a bad moment.

## Monitoring and alerts

A minimum kit that a small team can maintain:

| Signal | Why | Alert when |
|---|---|---|
| External uptime check on a real user path (login page, an API call that touches the database) | The only check that sees what users see, including DNS, TLS, and network | Fails from two locations for 2 to 3 minutes |
| Error tracking with stack traces and release version | Find and fix what is breaking | New error type, or error rate jumps |
| Request rate, error rate, latency percentiles per endpoint | The health of the service | Error rate or p95 latency beyond a threshold for several minutes |
| Database: CPU, memory, connections in use, slow queries, replication lag, oldest transaction age | Most incidents start here | Connections near the limit, lag growing, long-running transaction |
| **Disk space** on every volume | A full disk stops the database, and it is the most preventable outage there is | 80% and 90% |
| Backup success and age | Silent failure is the norm | Missed or failed backup |
| Job queue: age of oldest pending job, dead-job count | Shows background work has stalled | Age beyond the tolerance |
| TLS certificate and domain expiry | Entirely predictable outages | 30 and 7 days before |
| Business signals: orders or bookings per hour, payments stuck in pending, signups, messages sent | Catch failures that leave every technical metric green (a broken checkout button, a payment provider silently rejecting) | Falls well below the usual level for that hour, or pending items older than the expected window |
| Structured, centralised logs with a request ID | Diagnosis | Not alerted; searchable |

Alert only on what needs a human to act. Send alerts somewhere a person will see within the RTO. If nobody is on call at night, say so in the design and make sure the stated RTO and any availability figure reflect it: one overnight fault that waits six hours for the morning is 99.93 percent for the year on its own, whatever the database's failover time is.

## Security baseline

Not a full security design, but the floor that every centralized system should meet:

- TLS everywhere, including between app and database when they are on different hosts.
- Only the web ports exposed publicly. Database, admin tools, and internal dashboards are not reachable from the internet. Administrative access goes through a VPN, bastion, or identity-aware proxy.
- Secrets in a secret manager or the platform's secret store, never in the repository. Rotate on staff departure and suspected exposure.
- The application's database user has only the privileges it needs. Migrations use a separate, more privileged user.
- Passwords handled by the framework or an identity provider with a modern hashing algorithm. Multi-factor authentication for administrators.
- Rate limits on login, signup, password reset, and any endpoint that sends messages or costs money.
- Authorization checked on every endpoint for the specific record (ownership and tenant), not only "is logged in".
- Input validated at the boundary. Parameterised queries only. Output encoded. File uploads validated and stored outside the web root.
- Operating system, runtime, and dependencies patched on a schedule, with automated dependency alerts.
- An audit log of administrative and sensitive actions.
- Personal data minimised, with a retention period and a deletion path.

## Routine maintenance

Put these on a calendar. They are how a single-database system stays healthy for years.

- Restore drill (quarterly).
- Database minor upgrades (as released) and major version upgrades (planned, rehearsed on a copy).
- Review slow queries and unused indexes (monthly).
- Check table and index bloat and the growth of the largest tables (monthly).
- Review disk, memory, and connection headroom against the growth path (quarterly).
- Rotate credentials and review access (twice a year).
- Dependency and base-image updates (continuously or monthly).

## Runbook

A one-page runbook is worth more than a long document nobody opens. It should let someone who did not build the system:

1. Tell whether it is up, and where to look (dashboards, logs).
2. Roll back the last deploy.
3. Restart each process type.
4. Promote the standby or restore from backup, step by step, with the commands.
5. Reach the people and vendors who can help.

## Review questions

- [ ] Are RPO and RTO stated, by someone who owns the business risk?
- [ ] Which backup tier is in place, and does it meet them? Is point-in-time recovery available?
- [ ] When was a restore last tested, and how long did it take?
- [ ] Are files, secrets, and infrastructure definitions part of the recovery plan?
- [ ] Is at least one backup copy outside the primary account or provider?
- [ ] Can a deploy happen without downtime, and be rolled back in minutes?
- [ ] Is there an external uptime check, a disk-space alert, and a backup-failure alert?
- [ ] Who receives alerts, and does their availability match the RTO?
- [ ] Is the database unreachable from the public internet?
- [ ] Is there a runbook that someone else could follow?
