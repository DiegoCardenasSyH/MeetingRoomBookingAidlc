# Logical Components — u1-auth (AuthUnit)

> **Stage**: NFR Design (Construction)
> **Unit**: u1-auth (AuthUnit)
> **Derived from**: NFR Design questions (Q7) + functional-spec.md + contract-summary.md + tech-stack-decisions.md project structure
> **Purpose**: component-level failure-domain map bridging NFR design decisions and Infrastructure Design

---

## Component Inventory

### LC1 — TokenService (pure, in-process)

| Aspect | Decision |
|--------|----------|
| **Responsibility** | JWT access/refresh token creation; HS256 signature and expiry verification; claim extraction (`sub`, `role`) |
| **Dependencies** | None at runtime — pure functions over `jose` (Web Crypto) and the `JWT_SECRETS` config (Q2 rotation list) |
| **Failure domain** | Cannot fail on DB/infra faults. Malformed/invalid input returns typed errors, never throws across the boundary |
| **Blast radius** | Zero infra coupling → validation survives every outage below (RD1.3) |
| **Isolation strategy** | No I/O of any kind; stateless; unit-testable without mocks (TDD domain layer, team practice) |

### LC2 — CredentialService (DB-dependent)

| Aspect | Decision |
|--------|----------|
| **Responsibility** | User lookup by employee_id/email; bcrypt verify (cost 12); lockout counter logic (PostgreSQL columns, Q3); password policy validation |
| **Dependencies** | PostgreSQL (users table); `@node-rs/bcrypt` |
| **Failure domain** | DB unavailable → login fails fast (503); lockout state frozen at last value |
| **Blast radius** | Login only. Refresh and validation continue (they do not consult credentials) |
| **Isolation strategy** | Owns the users-table access; TokenStore never reads users, keeping write paths separate |

### LC3 — TokenStore (DB-dependent, write-heavy)

| Aspect | Decision |
|--------|----------|
| **Responsibility** | Refresh token persistence: bcrypt hash storage, rotation (mark consumed + insert new in one TX), expiry lookup, `rotated_from` chain |
| **Dependencies** | PostgreSQL (refresh_tokens table) |
| **Failure domain** | DB unavailable → refresh fails (503); login and validation continue |
| **Blast radius** | Narrowest of the DB components: a TokenStore fault degrades refresh only |
| **Isolation strategy** | Owns refresh_tokens access exclusively; single-TX rotation is atomic so partial rotation is impossible (BR1.3 integrity) |

---

## Service Boundary Map

```mermaid
flowchart LR
    Client[Client / Gateway] --> GW[Auth HTTP adapter]
    GW --> TS[TokenService]
    GW --> CS[CredentialService]
    GW --> ST[TokenStore]
    CS --> DB[(PostgreSQL: users, lockout)]
    ST --> DB2[(PostgreSQL: refresh_tokens)]
    GW --> AUD[Audit logger: ring buffer Q4]
    GW --> MET["/metrics + /health (Q5, Q6)"]
    TS -.no I/O.-> TS
```

(Text fallback: Gateway → TokenService (pure); Gateway → CredentialService → users DB; Gateway → TokenStore → refresh_tokens DB; Gateway → audit ring buffer; Gateway → /metrics and /health endpoints.)

---

## Failure Domains & Blast Radius Mapping

| Fault | TokenService | CredentialService | TokenStore | Auth HTTP adapter | User-visible effect |
|-------|--------------|-------------------|------------|-------------------|---------------------|
| PostgreSQL down | OK | fail-fast 503 | fail-fast 503 | degraded | login/refresh down; **token validation still works** (cache/local verify) |
| Cache cold | OK | OK | OK | slower path | validation latency rises (DB fallback), no errors |
| Audit persistence down | OK | OK | OK | degraded (buffer Q4) | nothing user-visible; drops counted |
| bcrypt worker saturation | OK | degraded | OK | latency | login slow/503 under extreme burst (SC2.1) |
| Bad deploy (bad secret) | fail-fast at startup | — | — | fails to start | readiness never passes; old replicas keep serving |

---

## Shared Resource Identification

| Resource | Shared by | Contention risk | Design answer |
|----------|-----------|-----------------|---------------|
| PostgreSQL primary | CredentialService + TokenStore (all replicas) | pool exhaustion at burst | pool caps + 503 fail-fast (CD1.2); SC3.1 thresholds |
| `JWT_SECRETS` env | TokenService on every replica | config drift breaks validation | identical config enforced at deploy; Q2 window tolerates staggered rollouts within the 7-day overlap (SD1.2) |
| `/metrics` endpoint | platform Prometheus | negligible | internal-only bind |
| Audit ring buffer | adapter only | memory bounded (1,000 entries) | RD2.2 |

---

## Component Isolation Strategy

- **Pure/impure split** (Q7): TokenService's zero-dependency design is the deliberate isolation move — it guarantees the RBAC-critical validation path survives DB outages
- **DB access ownership**: each DB component owns exactly its tables; no cross-queries, so a schema change to refresh_tokens cannot break credential logic
- **Interface stability**: all three sit behind `AuthServiceV1` (Contract 1) — internal decomposition is invisible to BookingUnit/RoomUnit/AuditUnit
- **Testability seams**: TokenService pure-function tests (TDD); CredentialService/TokenStore integration tests against Testcontainers PostgreSQL (test-after, team practice)

---

## Bridge to Infrastructure Design

Infrastructure Design should provision for:

1. **One PostgreSQL instance** (multi-AZ managed) — shared by CredentialService + TokenStore
2. **N stateless AuthUnit replicas** (pilot: 2 × 0.5 core / 256 MB, SC3.2) — all components in one deployable
3. **Env-config surface**: `JWT_SECRETS` list (signing + rotation window, SD1.2), `DATABASE_URL`, and any additional secrets via the deployment secret manager (never baked images)
4. **Network**: `/metrics` and `/health/*` on internal interface; auth routes behind the gateway with TLS termination
5. **Log shipping**: stdout collection (Q5) wired to the platform log store with 90-day retention (Q4)

---

## Traceability

| Component | Source | Artifact |
|-----------|--------|----------|
| LC1 | Q7, SD1.1, CD2.1 | nfr-design questions, security-design.md, performance-design.md |
| LC2 | Q3, SD2.2, CD2.2 | nfr-design questions, security-design.md, performance-design.md |
| LC3 | Q7, SR1.4, CD2.3 | nfr-design questions, security-requirements.md, security-design.md, performance-design.md |
| Failure map | RD1.3, RD2.1 | reliability-design.md |
| Shared resources | CD1.2, SC2.2, RD2.2 | performance-design.md, scalability-design.md, reliability-design.md |

---

## Open Questions

- **OQ-LC1**: Deployment packaging (single image containing all three components, per monolith decision in contract-summary) — confirm in Infrastructure Design
