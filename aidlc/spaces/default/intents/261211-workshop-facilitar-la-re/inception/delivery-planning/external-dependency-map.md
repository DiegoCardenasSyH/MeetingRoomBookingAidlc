# External Dependency Map — Meeting Room Booking System

> **Stage**: Delivery Planning (Inception)
> **Scope**: Workshop (22 stages, splits into Units)
> **Purpose**: Map gated external dependencies to Bolts that consume them

---

## External Dependencies

| # | Dependency | Owner | ETA / Lead Time | Blocks Bolt(s) | Mitigation if Slips |
|---|------------|-------|-----------------|----------------|---------------------|
| **EXT-1** | **PostgreSQL database provisioning** (staging & production) | Infra/Platform team | Staging: 1-2 days<br>Prod: 3-5 days | **All Bolts (1-5)** — every Unit requires DB for persistence, constraints, queries | - Local development: testcontainers / local PostgreSQL<br>- Early unit tests: mock DB repository layer<br>- CI: testcontainers in pipeline<br>- Infrastructure as Code (Terraform/CloudFormation) for repeatable provisioning |
| **EXT-2** | **JWT signing key management** (secrets rotation, storage) | Security/Platform team | 1 day (dev keys: immediate) | **Bolt 1** (U4 needs token validation)<br>**Bolt 2** (U1 AuthUnit — key generation/signing)<br>**Bolts 3, 5** (U2, U5 admin endpoints) | - Dev: generate local keys at startup (HS256 or RS256)<br>- Staging/Prod: HashiCorp Vault, AWS Secrets Manager, or Kubernetes Secrets<br>- Key rotation: automated via secrets manager; zero-downtime rotation supported by refresh token flow |
| **EXT-3** | **Business hours configuration** (timezone, holidays, defaults) | Product/Admin team | At deploy (configurable at runtime) | **Bolt 1** (U4 validates business hours on booking/availability)<br>**Bolt 4** (U3 SchedulingUnit — business hours logic) | - Default: Mon-Fri 08:00-18:00 UTC (configurable via `PUT /config/business-hours`)<br>- Holiday calendar: separate config (`/config/business-hours/holidays`)<br>- Runtime configurable — no redeploy needed for changes<br>- Admin UI in Bolt 1 (config endpoints) |
| **EXT-4** | **Admin user provisioning** (initial admin accounts, SSO integration) | IT/Identity team | 1-2 days | **Bolt 2** (U1 AuthUnit — admin login)<br>**Bolt 3** (U2 RoomUnit — admin CRUD)<br>**Bolt 5** (U5 AuditUnit — admin queries) | - Dev: seed admin user in database migration/seed script<br>- Staging: manual admin creation via script<br>- Prod: SSO integration (OIDC/SAML) — deferred to future increment<br>- Fallback: local admin account with known credentials for bootstrap |
| **EXT-5** | **Rate limiting enforcement** (API Gateway / reverse proxy config) | Platform/Infra team | 1 day | **Bolt 1** (U4 booking endpoints — 10 req/min/user)<br>**Bolt 2** (U1 auth endpoints — rate limit config) | - Dev: in-memory rate limiter in application middleware<br>- Staging/Prod: API Gateway (AWS API Gateway, Kong, Envoy, NGINX)<br>- Config stored in ConfigComponent (U4), enforced at Gateway<br>- Headers: `X-RateLimit-Limit`, `X-RateLimit-Remaining`, `X-RateLimit-Reset` |
| **EXT-6** | **TLS termination & security headers** (HTTPS, CSP, HSTS, etc.) | Platform/Infra team | 1 day | **All Bolts** — all endpoints require HTTPS + security headers | - Dev: self-signed certs or `mkcert` for local HTTPS<br>- Staging/Prod: managed certs (ACM, Let's Encrypt) + reverse proxy<br>- Security headers: applied at reverse proxy / API Gateway level<br>- CSP policy: restrictive, allowlisted origins only |
| **EXT-7** | **Container registry & CI/CD pipeline** (image build, deploy to staging) | Platform/DevOps team | 2-3 days | **All Bolts** — deployment artifact needed for staging verification | - Dev: local Docker build / `docker compose up`<br>- CI: GitHub Actions / GitLab CI / Jenkins — build, test, push image<br>- CD: ArgoCD, Flux, or platform-native — deploy to staging on merge to `develop`<br>- Pipeline defined in CI Pipeline stage (Construction) |

---

## Dependency-to-Bolt Mapping

| Bolt | Primary Unit | External Dependencies | Internal Dependencies |
|------|--------------|----------------------|----------------------|
| **Bolt 1** | U4 BookingUnit (skeleton, mocked U2) | EXT-1 (DB), EXT-2 (JWT keys), EXT-3 (business hours), EXT-5 (rate limit), EXT-6 (TLS) | U3 (build-time), U5 (audit), U1 (token validation — stubbed for skeleton) |
| **Bolt 2** | U1 AuthUnit | EXT-1 (DB), EXT-2 (JWT keys — key gen), EXT-5 (rate limit on auth), EXT-6 (TLS) | — (foundational) |
| **Bolt 3** | U2 RoomUnit | EXT-1 (DB), EXT-2 (JWT for admin), EXT-6 (TLS) | Bolt 2 (U1 AuthUnit) |
| **Bolt 4** | U3 SchedulingUnit | EXT-1 (DB — for integration tests only, library has no runtime deps) | Bolt 1 (U4 consumes at build-time) |
| **Bolt 5** | U5 AuditUnit | EXT-1 (DB), EXT-2 (JWT for admin), EXT-6 (TLS) | Bolt 2 (U1 AuthUnit) |

---

## Critical Path Analysis

```
Critical Path: EXT-1 (DB) → Bolt 1 → Bolt 2 → Bolt 3 → Bolt 5
                        ↘ Bolt 4 (library, no runtime block)
```

- **EXT-1 (PostgreSQL)** is on the critical path for all Bolts. Must be available before Bolt 1 starts.
- **EXT-2 (JWT keys)** needed for Bolt 1 (token validation) and Bolt 2 (key generation). Dev keys unblock immediately.
- **EXT-3 (Business hours)** needed for Bolt 1 (validation) and Bolt 4 (logic). Defaults unblock; runtime config later.
- **EXT-4 (Admin users)** needed for Bolt 2, 3, 5 admin endpoints. Seed script unblocks dev/staging.
- **EXT-5, EXT-6 (Rate limit, TLS)** infrastructure concerns; can be added at staging deploy.

---

## Mitigation Summary

| Risk | Mitigation |
|------|------------|
| **DB not ready** | Testcontainers for local/CI; mock repositories for unit tests; IaC for repeatable provisioning |
| **JWT keys not provisioned** | Auto-generate dev keys; secrets manager for staging/prod |
| **Business hours not configured** | Sensible defaults (Mon-Fri 08-18 UTC); runtime config via admin API |
| **No admin users** | Seed script creates initial admin; SSO deferred |
| **Rate limiting / TLS not configured** | In-app middleware for dev; Gateway/Proxy for staging/prod |
| **CI/CD pipeline not ready** | Local Docker compose for integration verification; pipeline built in Construction CI Pipeline stage |

---

## External Dependency Tracking

| Dependency | Status | Owner | Target Date | Notes |
|------------|--------|-------|-------------|-------|
| EXT-1: PostgreSQL (staging) | Not started | Infra/Platform | Sprint 1 | Terraform module exists |
| EXT-1: PostgreSQL (prod) | Not started | Infra/Platform | Sprint 2 | RDS instance; backup policy needed |
| EXT-2: JWT keys (dev) | Ready | Dev team | Immediate | Auto-generated |
| EXT-2: JWT keys (staging/prod) | Not started | Security | Sprint 1 | Vault path: `secret/meeting-room-booking/jwt` |
| EXT-3: Business hours config | Ready | Product | At deploy | Defaults in code; admin UI in Bolt 1 |
| EXT-3: Holiday calendar | Not started | Product | Sprint 2 | Admin CRUD in Bolt 1 |
| EXT-4: Admin users (dev/staging) | Ready | Dev team | Sprint 1 | Seed script |
| EXT-4: Admin users (prod/SSO) | Deferred | IT/Identity | Future | OIDC/SAML integration |
| EXT-5: Rate limiting (dev) | Ready | Dev team | Sprint 1 | In-memory middleware |
| EXT-5: Rate limiting (staging/prod) | Not started | Platform | Sprint 2 | Kong/Envoy config |
| EXT-6: TLS (dev) | Ready | Dev team | Sprint 1 | `mkcert` |
| EXT-6: TLS (staging/prod) | Not started | Platform | Sprint 2 | ACM certs |
| EXT-7: CI/CD pipeline | Not started | DevOps | Sprint 1 | GitHub Actions + ArgoCD |

---

## Notes

- All external dependencies are **infrastructure/platform concerns** — no third-party API dependencies for v1 (per requirements: no external calendar integration, no notifications, no multi-tenancy).
- The workshop scope defers production-grade infrastructure to later increments. Staging environment sufficient for pilot validation.
- If any EXT item becomes a blocker, the serial Bolt execution allows pausing at the affected Bolt while the dependency is resolved.