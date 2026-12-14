# Infrastructure Design Questions — u2-room (RoomUnit)

> Stage: infrastructure-design | Unit: u2-room (RoomUnit) | Kind: service
> Source: nfr-design artifacts (performance-, security-, scalability-, reliability-, observability-design, logical-components), components.md, functional-spec.md, contract-summary.md
> Context: u2-room is a module inside the same `apps/api` monolith deployable as u1-auth (D-1). The platform decisions for that deployable were already made and answered for u1-auth (docker-compose on a single VM, staging only, self-hosted PostgreSQL container, self-hosted Prometheus + Loki, no CI platform — local builds, plain `.env` secrets, no cross-region DR). Those are project-level decisions, not unit-level ones, so they are not re-asked here.

---

## Q1 — Inheritance of the shared platform decisions

u2-room adds room endpoints, the `RoomServiceV1` in-process interface, a room route label on the shared metrics middleware, and a deactivation-conflict counter — all inside the existing deployable, database, metrics stack, and logging stack. Does u2-room inherit the u1-auth platform decisions as-is, with no unit-specific infrastructure of its own?

Options:
- A. Inherit as-is — no unit-specific infrastructure; room observability rides the shared Prometheus/Loki stack and the room table lives in the same self-hosted PostgreSQL container with volume backups
- B. Inherit with one exception (say which) — e.g., an extra container, a separate database, or a dedicated dashboard beyond the shared one
- X. Other (please specify)

**Answer:** A. Inherit as-is — no unit-specific infrastructure; room observability rides the shared Prometheus/Loki stack and the room table lives in the same self-hosted PostgreSQL container with volume backups

---

## Q2 — Alert routing for the room alerts

The two room alert rules from observability-design.md (sustained 5xx rate > 1% over 5 min; p95 latency over budget for 10 min) need a destination. At workshop scale with self-hosted Prometheus, who or what receives them?

Options:
- A. Prometheus Alertmanager to a shared team channel (e.g., chat webhook) — same destination as any alerts u1-auth configured
- B. Dashboard-only — alerts fire into Alertmanager but no external routing; a person watches the shared dashboard at workshop scale
- C. Skip Alertmanager for now — thresholds are recorded in monitoring-design but wired later
- X. Other (please specify)

**Answer:** A. Prometheus Alertmanager to a shared team channel (e.g., chat webhook) — same destination as any alerts u1-auth configured

---

## Consolidated Summary Confirmation

- Looks correct
- Request changes

[Answer]: Looks correct
