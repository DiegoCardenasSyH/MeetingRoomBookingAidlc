# Infrastructure Design Questions — u4-booking (BookingUnit)

> Stage: infrastructure-design | Unit: u4-booking (BookingUnit) | Kind: service
> Source: nfr-design artifacts (performance-, security-, scalability-, reliability-, observability-design, logical-components), components.md, functional-spec.md, contract-summary.md
> Context: u4-booking is a module inside the same `apps/api` monolith deployable as u1-auth (D-1/D-4 in-process contracts). The platform decisions were already made and answered for u1-auth (docker-compose on a single VM, staging only, self-hosted PostgreSQL container with nightly `pg_dump` backups, self-hosted Prometheus + Loki + Grafana + Alertmanager, no CI platform — local builds, plain `.env` secrets, no cross-region DR). Those are project-level decisions, not unit-level ones, so they are not re-asked here.

---

## Q1 — Inheritance of the shared platform decisions

u4-booking adds the booking/config/availability endpoints, the booking tables (exclusion constraint, idempotency unique index) in the shared PostgreSQL, the config TTL cache, the `GET /metrics` counters, and `/health` — all inside the existing deployable, database, metrics stack, and logging stack. Does u4-booking inherit the u1-auth platform decisions as-is, with no unit-specific infrastructure of its own?

Options:
- A. Inherit as-is — no unit-specific infrastructure; booking observability rides the shared Prometheus/Loki stack, the booking tables live in the same self-hosted PostgreSQL container with volume backups, and `/metrics` + `/health` are internal-only like u1-auth's (this also settles the auth policy the NFR review flagged: no public anonymous path on either)
- B. Inherit with one exception (say which) — e.g., a dedicated booking dashboard, a separate container, or a different exposure for `/metrics`
- X. Other (please specify)

[Answer]: A. Inherit as-is — no unit-specific infrastructure; booking observability rides the shared Prometheus/Loki stack, the booking tables live in the same self-hosted PostgreSQL container with volume backups, and `/metrics` + `/health` are internal-only like u1-auth's (this also settles the auth policy the NFR review flagged: no public anonymous path on either)

---

## Q2 — Rate-limit enforcement mechanism (NFR2.3 / BR4.4)

The NFR design places rate-limit enforcement at the gateway (BR4.4), with this unit serving the config. The deployed gateway is the thin reverse proxy on the VM (u1-auth spec: TLS, headers, rate limiting at this layer). A thin proxy can limit by IP or globally, but the requirement is **10 req/min per user** — which needs the JWT identity, which only the app has.

Options:
- A. App-edge enforcement in the shared auth middleware: the unit-level middleware chain (which already runs `AuthServiceV1.validateToken` on every request) also enforces the per-user limit, consuming the config this unit serves; the proxy keeps only a coarse global/IP-level limit as a flood guard. **Deviation from BR4.4's literal "gateway" reading, recorded**: in this deployment the app edge *is* the last gate before handlers
- B. Proxy-side JWT parsing (e.g., caddy/nginx plugin) to enforce per-user limits at the gateway — keeps BR4.4 literal, adds proxy complexity and a second JWT-validation mechanism (which the NFR design Q1 answer ruled out for this unit, but the proxy is not this unit)
- C. Defer enforcement entirely for the pilot — config is served, headers/429s are not emitted anywhere yet; record the gap
- X. Other (please specify)

[Answer]: A. App-edge enforcement in the shared auth middleware: the unit-level middleware chain (which already runs `AuthServiceV1.validateToken` on every request) also enforces the per-user limit, consuming the config this unit serves; the proxy keeps only a coarse global/IP-level limit as a flood guard. **Deviation from BR4.4's literal "gateway" reading, recorded**: in this deployment the app edge *is* the last gate before handlers

---

## Q3 — Booking schema migration mechanics

This unit owns the booking-side schema: `bookings` table with the `(room_id, tsrange)` exclusion constraint, the `(idempotency_key)` unique index, and the config tables. Tech-stack D2 chose plain SQL migration files checked into the unit. In the docker-compose deployment (no CI platform), when do migrations run?

Options:
- A. Explicit migration step at deploy: `docker compose exec app npm run migrate` (or equivalent) is a documented, manual step of every deploy, after the new image is up and before traffic — deterministic, visible, matches the no-CI reality
- B. Run-on-startup: the app container applies pending migrations on boot before listening — fewer manual steps, but a failed migration loops the container and the exclusion-constraint DDL runs implicitly
- X. Other (please specify)

[Answer]: A. Explicit migration step at deploy: `docker compose exec app npm run migrate` (or equivalent) is a documented, manual step of every deploy, after the new image is up and before traffic — deterministic, visible, matches the no-CI reality

---

## Q4 — Booking dashboard timing (OBS-u4.3 dashboard requirement)

The observability design requires a staging dashboard showing bookings created/cancelled over time, failure counts by class, and health status. u1-auth deferred dashboards to the operation-phase observability setup ("dashboards built in operation-phase observability setup").

Options:
- A. Same as u1-auth: record the dashboard specification in monitoring-design now, build it in the operation phase — one dashboard effort, consistent sequencing
- B. Provision the booking dashboard now as a checked-in Grafana dashboard JSON next to the compose file — visible during the workshop itself
- X. Other (please specify)

[Answer]: A. Same as u1-auth: record the dashboard specification in monitoring-design now, build it in the operation phase — one dashboard effort, consistent sequencing

---

## Consolidated Summary Confirmation

- Looks correct
- Request changes

[Answer]: Looks correct
