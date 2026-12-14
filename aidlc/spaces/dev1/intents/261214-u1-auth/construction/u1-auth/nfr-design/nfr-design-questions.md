# NFR Design Questions — u1-auth (AuthUnit)

> Stage: nfr-design | Unit: u1-auth | Kind: service
> Source: performance-requirements.md, security-requirements.md, scalability-requirements.md, reliability-requirements.md, observability-requirements.md, tech-stack-decisions.md, functional-spec.md, contract-summary.md

These questions resolve the open questions left by NFR Requirements and pick the concrete design patterns for each NFR category. Answer each to shape the design artifacts (performance-design, security-design, scalability-design, reliability-design, observability-design, logical-components).

---

## Q1 — Token validation cache (performance; OQ-C5, SL2.3)

Should valid tokens be cached in-memory to skip repeated DB lookups, given validation must stay stateless (Contract 1)?

Options:
- LRU cache, TTL 5 min — SL2.3 default; stale role changes visible within 5 min
- LRU cache, TTL 60 s — tighter staleness window, more DB hits
- No cache — every validation hits DB (simplest, slowest; JWT verify is local anyway, only user re-check skipped)

**Answer:** LRU cache, TTL 5 min — SL2.3 default; stale role changes visible within 5 min

---

## Q2 — JWT secret rotation mechanism (security/reliability; OQ-S3, OQ-R3, OQ-T4)

Q3 in NFR Requirements chose 90-day rotation. How should rotation happen without downtime?

Options:
- Overlapping secrets window — accept tokens signed with current OR previous secret for 15 min after rotation (config list of valid secrets)
- Blue/green deploy per rotation — two full deployments, simpler config, slower rotation
- No rotation procedure in v1 — record 90-day policy, implement manual restart rotation later

**Answer:** Overlapping secrets window — accept tokens signed with current OR previous secret for 15 min after rotation (config list of valid secrets)

---

## Q3 — Lockout storage (security/scalability; OQ-S4, OQ-C2)

Where should failed-attempt counters live, given AuthUnit may run multiple replicas (SL2.1)?

Options:
- PostgreSQL `users` table columns — single source of truth, works multi-replica, adds DB writes on failed login
- In-process memory — fastest, but per-replica counters (lockout unreliable with >1 replica)
- Redis with TTL — distributed and self-expiring, but adds a new infrastructure dependency not in TS1.x stack

**Answer:** PostgreSQL `users` table columns — single source of truth, works multi-replica, adds DB writes on failed login

---

## Q4 — Audit log buffering when audit store is unavailable (reliability; OQ-R2, RL5.2)

When the audit persistence is down, how should auth audit events be handled?

Options:
- In-memory ring buffer, flush on recovery, drop after 1,000 events — RL5.2 default; may lose events under long outage
- Block the auth action (fail closed) — strongest audit guarantee, auth unusable during audit outage
- Fire-and-forget (drop immediately) — auth never impacted, weakest audit guarantee

**Answer:** In-memory ring buffer, flush on recovery, drop after 1,000 events — RL5.2 default; may lose events under long outage

---

## Q5 — Metrics/telemetry export path (observability; OQ-O2, OQ-O3)

Where do Prometheus metrics and structured logs go in this deployment?

Options:
- Pull model — `/metrics` endpoint scraped by an external Prometheus; logs to stdout (collected by platform)
- Push model — push metrics to a gateway/collector on interval
- Local file only — write metrics snapshot and logs to files, no external system (workshop-minimal)

**Answer:** Pull model — `/metrics` endpoint scraped by an external Prometheus; logs to stdout (collected by platform)

---

## Q6 — Health check endpoints (reliability; RL1.1, deployment integration)

Which health endpoints should AuthUnit expose?

Options:
- Liveness + readiness — `/health/live` (process up) and `/health/ready` (DB reachable); standard K8s-style probes
- Single `/health` — one endpoint checking DB; simpler but liveness conflated with dependencies
- None — rely on process monitoring only

**Answer:** Liveness + readiness — `/health/live` (process up) and `/health/ready` (DB reachable); standard K8s-style probes

---

## Q7 — Logical component isolation for auth (logical-components)

How should the AuthUnit's internal logical components be bounded for failure-domain purposes?

Options:
- Three components — TokenService (JWT sign/verify, pure), CredentialService (bcrypt, lockout, user lookup), TokenStore (refresh token persistence) — blast radius: TokenStore failure degrades refresh only
- Two components — TokenService + CredentialStore (merge persistence) — fewer seams, larger blast radius
- Single AuthComponent — matches current contract view (AuthServiceV1); simplest, no internal failure isolation

**Answer:** Three components — TokenService (JWT sign/verify, pure), CredentialService (bcrypt, lockout, user lookup), TokenStore (refresh token persistence) — blast radius: TokenStore failure degrades refresh only

---

## Consolidated Summary Confirmation

Please confirm the consolidated summary of your answers above is correct.

- Looks correct
- Request changes

[Answer]: Looks correct
