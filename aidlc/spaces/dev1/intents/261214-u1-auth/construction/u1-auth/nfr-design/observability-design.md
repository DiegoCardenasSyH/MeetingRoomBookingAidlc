# Observability Design — u1-auth (AuthUnit)

> **Stage**: NFR Design (Construction)
> **Unit**: u1-auth (AuthUnit)
> **Derived from**: observability-requirements.md + tech-stack-decisions.md + NFR Design questions (Q5, Q6)

---

## Telemetry Collection Architecture

### OD1.1 — Export Path (Q5: pull model)

- **Metrics**: `prom-client` exposes `GET /metrics` (Prometheus text format) — scraped by an external Prometheus server; endpoint unauthenticated but bound to the internal interface only (never public), excluded from rate limiting
- **Logs**: structured JSON to stdout via `pino` (TS1.5) — collected by the platform log shipper; no file writing, no external push from app code
- **Traces**: not included (Q7 in requirements); log records carry `request_id` for cross-referencing, ready to upgrade to OpenTelemetry if ever needed

### OD1.2 — Instrumentation Points

| Component | Instrumentation |
|-----------|-----------------|
| TokenService | validation latency histogram, validation result counter |
| CredentialService | login/refresh latency histograms, login result counter, lockout counters/gauge |
| TokenStore | refresh result counter, DB pool gauges |
| Audit pipeline | buffered-event gauge, dropped-events counter |
| Health probes | readiness result logged on state change only (not per probe) |

---

## Metrics Design

### OD2.1 — Metric Catalogue (concretized from OB2.1)

All Prometheus; names lower_snake_case with `auth_` prefix:

| Metric | Type | Labels | SLO linkage |
|--------|------|--------|-------------|
| `auth_login_total` | counter | result={success,failure,locked}, role | RL6.1 login success rate |
| `auth_refresh_total` | counter | result={success,expired,consumed,reused} | RL6.1 refresh success rate |
| `auth_token_validation_total` | counter | result={success,invalid,expired,malformed} | RL6.1 validation success rate |
| `auth_token_validation_latency_seconds` | histogram | — | PR1.1 p99 ≤ 10 ms |
| `auth_login_latency_seconds` | histogram | — | PR1.2 p95 ≤ 200 ms |
| `auth_refresh_latency_seconds` | histogram | — | PR1.3 p95 ≤ 150 ms |
| `auth_lockout_total` | counter | reason={failed_attempts} | SL/RL6.2 lockout spike |
| `auth_lockout_active` | gauge | — | — |
| `auth_db_pool_usage` | gauge | state={active,idle} | SC3.1 pool threshold |
| `auth_cache_hit_ratio` | gauge | cache={token_validation} | SC3.1 cache threshold |
| `auth_audit_buffered` | gauge | — | OD3.2 lag |
| `auth_audit_dropped_total` | counter | — | audit integrity (RD2.2) |

- Histogram buckets per OB2.2 (validation: 1 ms–100 ms; login: 50 ms–1 s; refresh: 50 ms–500 ms)

### OD2.2 — SLI/SLO Queries

PromQL as specified in OB2.3, e.g. validation p99:
`histogram_quantile(0.99, rate(auth_token_validation_latency_seconds_bucket[5m]))` — target < 0.01 s.

---

## Logging Design

### OD3.1 — Structured Log Schema (from OB3.1, JSON via pino)

```json
{
  "timestamp": "2026-12-14T10:30:45.123Z",
  "level": "INFO",
  "service": "auth-unit",
  "event": "auth.login",
  "employee_id": "emp-123",
  "role": "employee",
  "result": "success",
  "ip_hash": "sha256(ip+salt)",
  "user_agent": "Mozilla/5.0...",
  "latency_ms": 145,
  "request_id": "req-abc123"
}
```

- **Redaction enforced in pino config**: `password`, `refreshToken`, `accessToken`, `secret` fields stripped at the serializer (SR3.3); never rely on call-site discipline alone
- **Event catalogue**: per OB3.2 (`auth.login`, `auth.refresh`, `auth.token_validation` at DEBUG with sampling, `auth.lockout`, `auth.lockout_expired`, `auth.config_changed`, `auth.error`, `auth.audit_overflow`)

### OD3.2 — Log Audit Buffer Visibility (Q4 consequence)

- When the audit ring buffer overflows, one WARN `auth.audit_overflow` log per minute plus the `auth_audit_dropped_total` counter keeps the loss measurable and alertable (pairs with RD2.2)

### OD3.3 — Correlation

- `request_id` (gateway-generated or AuthUnit-generated UUID) attached to every log line and audit event; the login/refresh response headers echo it for support triage
- No distributed tracing (Q7): correlation across units relies on `request_id` propagation in in-process call context

---

## Alerting Rules & Escalation

### OD4.1 — Alerts (concretized from OB6.x, thresholds set below SLO breach per operation guardrails)

| Alert | Condition | Severity | Escalation |
|-------|-----------|----------|------------|
| AuthLoginDown | login success < 99% for 2 min | page (critical) | on-call; runbook: DB, bcrypt, deploy |
| AuthValidationDown | validation success < 99.9% for 2 min | page (critical) | on-call; runbook: secret config, clock sync |
| AuthValidationLatencyHigh | validation p99 > 10 ms for 5 min | ticket | profile CPU/GC |
| AuthLockoutSpike | lockouts > 20/min for 5 min | ticket | possible brute force — security review |
| AuthDBPoolExhausted | pool usage > 90% for 2 min | ticket | pool/replica scaling |
| AuthAuditDropped | `auth_audit_dropped_total` increases | ticket | audit integrity review |
| AuthCacheHitLow | cache hit < 80% for 15 min | ticket | TTL/invalidation review |

- Escalation: page → on-call engineer; ticket → next business day. Runbooks live with the deployment (operation phase); each names DB, secret, and deploy checks (per operation-phase guardrail: escalation path documented at deployment)

---

## Dashboards

- **Auth overview** (OB5.1): login success rate, validation p50/p95/p99, lockouts, throughput, error mix
- **Security** (OB5.2): failed logins by employee, lockout timeline, validation failure types, audit-drop counter
- **Capacity** (OB5.3): latency heatmaps, pool usage, cache hit ratio, CPU (from platform metrics)
- Panel specs derive 1:1 from the OD2.1 catalogue; built in operation phase observability setup

---

## SLI/SLO Tracking

| SLI | SLO | Window | Source |
|-----|-----|--------|--------|
| Login success rate | > 99.5% | 5 min rolling | RL6.1 |
| Validation success rate | > 99.9% | 5 min rolling | RL6.1 |
| Validation p99 | < 10 ms | 5 min rolling | PR1.1 |
| Login p95 | < 200 ms | 5 min rolling | PR1.2 |
| Availability (synthetic probes) | 99.9% monthly | 30-day | RL1.1 |

---

## Traceability

| Design | Source Req | Source Q | Artifact |
|--------|-----------|----------|----------|
| OD1.1 | OB1.1 | Q5, Q7 | observability-requirements.md |
| OD1.2 | OB2.1 | — | observability-requirements.md |
| OD2.1 | OB2.1–2.3, RL6.1 | Q1 | observability-requirements.md, reliability-requirements.md |
| OD3.1 | OB3.1–3.4, SR3.3 | Q4 | observability-requirements.md, security-requirements.md |
| OD3.2 | RL5.2 | Q4 | reliability-requirements.md |
| OD3.3 | OB2.3 | — | observability-requirements.md |
| OD4.1 | OB6.1–6.2, RL6.2 | — | observability-requirements.md, reliability-requirements.md |
| OD5 | OB5.1–5.3 | — | observability-requirements.md |
| OD6 | RL6.1 | — | reliability-requirements.md |

---

## Open Questions

- **OQ-OD1**: Prometheus scrape config and retention — Infrastructure Design / observability setup (operation phase)
- **OQ-OD2**: DEBUG sampling rate for `auth.token_validation` (OB3.3: 10%) — tune after first load test
