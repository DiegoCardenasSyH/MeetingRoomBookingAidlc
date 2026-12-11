# External Dependency Map — Meeting Room Booking System

> **Stage**: Delivery Planning (Inception)
> **Scope**: External blockers mapped to Bolts, with mitigations

---

## External Dependencies

| # | Dependency | Owner | ETA / Lead Time | Blocks Bolt(s) | Mitigation if Slips |
|---|------------|-------|-----------------|----------------|---------------------|
| **EXT-1** | PostgreSQL database provisioning (staging & prod) | Infra/Platform team | 1-2 days (staging)<br>3-5 days (prod) | **All Bolts** (U1-U5 require DB) | • Local development: testcontainers / Docker Compose<br>• Early unit tests: in-memory DB (SQLite) or mocked repositories<br>• CI: ephemeral test DB per pipeline run |
| **EXT-2** | JWT signing key management (generation, rotation, storage) | Security/Platform team | 1 day (dev keys)<br>Ongoing (rotation) | **Bolt 2 (U1 AuthUnit)**<br>All protected endpoints | • Dev: generate local keys via script, store in `.env`<br>• Staging/Prod: inject via secrets manager (AWS Secrets Manager, HashiCorp Vault, K8s secrets)<br>• Key rotation: automated via CI/CD pipeline |
| **EXT-3** | Business hours configuration (timezone, holidays, day overrides) | Product/Admin team | At deploy (initial)<br>Ongoing (holiday updates) | **Bolt 3 (U3 SchedulingUnit)**<br>**Bolt 1 (U4 BookingUnit)** | • Default: Mon-Fri 08:00-18:00 UTC (configurable via env)<br>• Runtime config via `ConfigComponent` (U4) — no redeploy needed<br>• Holiday calendar: admin CRUD endpoint (US6.1) — Bolt 4 adds this |
| **EXT-4** | Admin user provisioning (identity source, SSO integration) | IT/Identity team | 1-2 days (dev seeding)<br>Weeks (SSO integration) | **Bolt 2 (U1 AuthUnit)** — admin login<br>**Bolt 4 (U2 RoomUnit)** — admin CRUD<br>**Bolt 5 (U5 AuditUnit)** — admin queries | • Dev: seed admin user in DB migration/script<br>• Staging: local admin accounts (no SSO)<br>• Prod: SSO (OIDC/SAML) — **deferred to post-v1** (out of scope per CON1, CON4) |
| **EXT-5** | Room catalog seed data (5-10 rooms with capacity, location) | Facilities/Admin team | At deploy | **Bolt 4 (U2 RoomUnit)** — seed script | • Dev: hardcoded seed in migration<br>• Staging/Prod: CSV import script run at deploy<br>• Room CRUD (admin) allows post-deploy changes |
| **EXT-6** | TLS certificates & HTTPS termination | Infra/Platform team | 1 day (staging, Let's Encrypt)<br>1-2 days (prod, cert procurement) | **All Bolts** (NFR2.7, US6.3) | • Dev: self-signed cert or HTTP (localhost exception)<br>• Staging: Let's Encrypt via cert-manager<br>• Prod: managed cert (ACM, Cloudflare, etc.) — terminating at load balancer / reverse proxy |
| **EXT-7** | Rate limiting infrastructure (API Gateway, Redis for distributed) | Infra/Platform team | 1-2 days (local Redis)<br>3-5 days (managed Redis/ Gateway config) | **Bolt 2 (U1 AuthUnit)** — config storage<br>**All booking endpoints** — enforcement | • Dev: in-memory rate limiter (no Redis)<br>• Staging: Redis via Docker Compose<br>• Prod: managed Redis (ElastiCache) + API Gateway enforcement<br>• Config stored in `ConfigComponent` (U4), enforced at edge |

---

## Dependency-to-Bolt Impact Matrix

| Bolt | EXT-1 (DB) | EXT-2 (JWT Keys) | EXT-3 (Biz Hours) | EXT-4 (Admin Users) | EXT-5 (Room Seed) | EXT-6 (TLS) | EXT-7 (Rate Limit) |
|------|------------|------------------|-------------------|---------------------|-------------------|-------------|---------------------|
| **Bolt 1 (U4)** | Required | Required (auth) | Required (validation) | — | Mocked | Required (prod) | Required (booking endpoints) |
| **Bolt 2 (U1)** | Required | **Critical** | — | **Critical** (admin login) | — | Required | Config only |
| **Bolt 3 (U3)** | — | — | **Critical** (config) | — | — | — | — |
| **Bolt 4 (U2)** | Required | Required (admin auth) | — | Required (admin CRUD) | **Critical** (seed) | Required | — |
| **Bolt 5 (U5)** | Required | Required (admin auth) | — | Required (admin queries) | — | Required | — |

---

## Critical Path Dependencies

```
EXT-1 (DB) ──────────────────────────────────────────► All Bolts
    │
    ├─► EXT-2 (JWT Keys) ──► Bolt 2 (U1) ──► Bolt 4 (U2), Bolt 5 (U5)
    │                                  │
    │                                  └─► Bolt 1 (U4 auth)
    │
    ├─► EXT-3 (Biz Hours) ──► Bolt 3 (U3) ──► Bolt 1 (U4), Bolt 4 (U2)
    │
    ├─► EXT-4 (Admin Users) ──► Bolt 2 (U1) ──► Bolt 4 (U2), Bolt 5 (U5)
    │
    ├─► EXT-5 (Room Seed) ──► Bolt 4 (U2) ──► Bolt 1 (U4 mock replacement)
    │
    ├─► EXT-6 (TLS) ─────────────────────────► All Bolts (prod only)
    │
    └─► EXT-7 (Rate Limit) ──► Config in Bolt 2/4, Enforcement all booking endpoints
```

**Critical path**: DB provisioning (EXT-1) → JWT keys (EXT-2) → Bolt 2 (U1) → Bolts 4 & 5
**Parallelizable**: EXT-3, EXT-5, EXT-6, EXT-7 can be prepared independently

---

## Mitigation Summary

| Risk | Mitigation |
|------|------------|
| **DB not ready** | Develop against testcontainers/SQLite; mock repos for unit tests; CI spins up ephemeral DB |
| **JWT keys delayed** | Local dev keys generated by script; secrets manager integration deferred to staging deploy |
| **Business hours config missing** | Sensible defaults (Mon-Fri 08-18 UTC); runtime config via admin endpoint (no code deploy) |
| **Admin users not provisioned** | Seed script creates local admin; SSO integration explicitly out of scope for v1 |
| **Room seed data missing** | Hardcoded dev seed; CSV import script for staging/prod |
| **TLS certs delayed** | Self-signed for dev; Let's Encrypt automation for staging; managed cert for prod |
| **Rate limit infra delayed** | In-memory limiter for dev; Redis via Docker Compose for staging; managed Redis for prod |

---

## Out of Scope (No External Dependency)

| Item | Reason |
|------|--------|
| External calendar integration (Google, Outlook, CalDAV) | Explicitly OUT per CON2 |
| Email / notification service | Explicitly OUT per CON9 |
| Multi-tenancy / SSO identity provider | Explicitly OUT per CON1, CON4 |
| Reporting / analytics database | Explicitly OUT |
| Mobile push notification service | Explicitly OUT per CON4 |

---

## Completion

:calendar: **External Dependency Map complete**

7 external dependencies identified. Critical path: DB → JWT Keys → AuthUnit → RoomUnit/AuditUnit. All have local/dev mitigations to unblock Construction. SSO, notifications, external calendars explicitly out of scope.