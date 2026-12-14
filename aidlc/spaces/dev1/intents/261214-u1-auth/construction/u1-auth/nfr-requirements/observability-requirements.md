# Observability Requirements — u1-auth (AuthUnit)

> **Stage**: NFR Requirements (Construction)
> **Unit**: u1-auth (AuthUnit)
> **Kind**: service
> **Derived from**: NFR Requirements Questions answers + Functional Spec + Rules + Requirements + Contract Summary

---

## Observability Scope

### OB1.1 — Selected Observability Signals (Q7 Answer)
- **Metrics**: ✅ Login success/failure counts, token validation latency histogram
- **Logs**: ✅ Structured log events for each auth action
- **Traces**: ❌ Not included (Q7: Metrics + logs only)

### OB1.2 — Rationale
- **Workshop scope**: Minimal viable observability
- **Metrics + logs**: Sufficient for debugging, alerting, audit
- **Traces**: Deferred to future (distributed tracing setup complexity)

---

## Metrics Requirements

### OB2.1 — Core Metrics (Prometheus Format)

| Metric Name | Type | Labels | Description |
|-------------|------|--------|-------------|
| `auth_login_total` | Counter | `result` (success\|failure), `role` (employee\|admin) | Total login attempts |
| `auth_refresh_total` | Counter | `result` (success\|failure\|expired\|consumed) | Total refresh attempts |
| `auth_token_validation_total` | Counter | `result` (success\|invalid\|expired\|malformed) | Total token validations |
| `auth_token_validation_latency_seconds` | Histogram | — | Latency of `validateToken` (target p99 ≤ 0.01s) |
| `auth_login_latency_seconds` | Histogram | — | Latency of login endpoint |
| `auth_refresh_latency_seconds` | Histogram | — | Latency of refresh endpoint |
| `auth_lockout_total` | Counter | `reason` (failed_attempts\|manual) | Account lockouts triggered |
| `auth_lockout_active` | Gauge | — | Currently locked accounts |
| `auth_rate_limit_config` | Gauge | — | Current rate limit (req/min) |
| `auth_db_pool_usage` | Gauge | `state` (active\|idle) | DB connection pool usage |
| `auth_cache_hit_ratio` | Gauge | `cache` (token_validation\|user_lookup) | Cache hit ratio |

### OB2.2 — Histogram Buckets
- **Validation latency**: `[0.001, 0.002, 0.005, 0.01, 0.02, 0.05, 0.1]` (seconds) — p99 target 0.01s
- **Login latency**: `[0.05, 0.1, 0.2, 0.5, 1.0]` (seconds) — p95 target 0.2s
- **Refresh latency**: `[0.05, 0.1, 0.2, 0.5]` (seconds) — p95 target 0.15s

### OB2.3 — SLI Metrics (for Alerting)
| SLI | Metric Expression | Target |
|-----|-------------------|--------|
| Login availability | `rate(auth_login_total{result="success"}[5m]) / rate(auth_login_total[5m])` | > 99.5% |
| Validation availability | `rate(auth_token_validation_total{result="success"}[5m]) / rate(auth_token_validation_total[5m])` | > 99.9% |
| Validation latency p99 | `histogram_quantile(0.99, rate(auth_token_validation_latency_seconds_bucket[5m]))` | < 0.01s |
| Login latency p95 | `histogram_quantile(0.95, rate(auth_login_latency_seconds_bucket[5m]))` | < 0.2s |

---

## Logging Requirements

### OB3.1 — Structured Log Format (JSON)
```json
{
  "timestamp": "2026-12-14T10:30:45.123Z",
  "level": "INFO",
  "service": "auth-unit",
  "trace_id": "optional-if-tracing-enabled",
  "span_id": "optional",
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

### OB3.2 — Log Events
| Event | Level | Fields | When |
|-------|-------|--------|------|
| `auth.login` | INFO/WARN | employee_id, role, result, ip_hash, user_agent, latency_ms | Every login attempt |
| `auth.refresh` | INFO/WARN | employee_id, result (success/expired/consumed), ip_hash, latency_ms | Every refresh |
| `auth.token_validation` | DEBUG | result (success/invalid/expired/malformed), latency_ms | Every validation (high volume → DEBUG) |
| `auth.lockout` | WARN | employee_id, reason, attempt_count | Lockout triggered |
| `auth.lockout_expired` | INFO | employee_id | Lockout expired |
| `auth.config_changed` | INFO | config_key, old_value, new_value, admin_id | Rate limit config change |
| `auth.error` | ERROR | error_type, message, stack_trace (internal only) | Unexpected errors |

### OB3.3 — Log Retention
- **Retention**: 90 days (Q4 answer)
- **Storage**: Centralized logging (e.g., CloudWatch, Loki, Elasticsearch)
- **Sampling**: Token validation at DEBUG (10% sample in production); others 100%

### OB3.4 — Log Sanitization
- **Never log**: Passwords, refresh tokens (plaintext), JWT secrets, full IP addresses
- **Hash**: IP addresses with salt (`sha256(ip + salt)`) for correlation without PII
- **Redact**: Any field containing sensitive data in error messages

---

## Audit Logging (Separate from Application Logs)

### OB4.1 — Audit Events (Per Contract 4)
| Event Type | Fields |
|------------|--------|
| `BookingCreated` | bookingId, roomId, userId, startTime, endTime, idempotencyKey |
| `BookingCancelled` | bookingId, roomId, userId, startTime, endTime, cancelledBy, reason? |

### OB4.2 — Auth-Specific Audit Events
| Event | Fields |
|-------|--------|
| `UserLogin` | employeeId, role, ipHash, userAgent, success |
| `TokenRefresh` | employeeId, success, rotatedFrom? |
| `TokenValidationFailure` | employeeId?, errorType, ipHash |
| `AccountLockout` | employeeId, attemptCount |
| `ConfigChange` | adminId, configKey, oldValue, newValue |

### OB4.3 — Audit Retention
- **Retention**: 90 days (Q4 answer, aligned with application logs)
- **Storage**: Same as application logs, separate index/table
- **Access**: Admin only (FR6.3)

---

## Dashboard Requirements

### OB5.1 — Auth Overview Dashboard
- **Panels**:
  - Login success rate (5m, 1h, 24h)
  - Validation latency p50/p95/p99 (5m)
  - Active lockouts (gauge)
  - Token validation throughput (req/sec)
  - Error rate by type (invalid/expired/malformed)

### OB5.2 — Security Dashboard
- **Panels**:
  - Failed login rate by employee_id (top 10)
  - Lockout frequency over time
  - Token validation failures by type
  - Geographic distribution of login attempts (from IP hash)

### OB5.3 — Performance Dashboard
- **Panels**:
  - Login/refresh/validation latency heatmaps
  - DB pool usage
  - Cache hit ratios
  - bcrypt CPU time (if available)

---

## Alerting Requirements

### OB6.1 — Critical Alerts (Page)
| Alert | Condition | Runbook |
|-------|-----------|---------|
| AuthLoginDown | Login success rate < 99% for 2 min | Check DB, bcrypt, deployment |
| AuthValidationDown | Validation success rate < 99.9% for 2 min | Check JWT secret, clock sync |

### OB6.2 — Warning Alerts (Ticket)
| Alert | Condition | Runbook |
|-------|-----------|---------|
| AuthValidationLatencyHigh | Validation p99 > 10 ms for 5 min | Profile, check GC, CPU |
| AuthLockoutSpike | Lockouts > 20/min for 5 min | Check for brute force attack |
| AuthDBPoolExhausted | Pool usage > 90% for 2 min | Increase pool, check query perf |
| AuthCacheHitRatioLow | Token validation cache hit < 80% | Check cache TTL, invalidation |

---

## Traceability

| Req ID | Source NFR | Status | Target Ref |
|--------|------------|--------|------------|
| OB1.1 | — | OK | Q7 (Metrics + logs) |
| OB2.1 | NFR1.1, NFR1.2 | OK | Q1 (10 ms), NFR1.2 |
| OB2.2 | NFR1.1, NFR1.2 | OK | Q1 |
| OB2.3 | NFR2.1, NFR2.3 | OK | NFR2.1, NFR2.3 |
| OB3.1 | NFR2.4 (audit logging) | OK | Q4 (90 days), Q7 |
| OB3.2 | NFR2.4 | OK | Q7, FR6.1–6.2 |
| OB3.3 | NFR4.1 | OK | Q4 (90 days) |
| OB3.4 | NFR2.5, NFR2.6 | OK | NFR2.5, NFR2.6 |
| OB4.1 | NFR2.4, Contract 4 | OK | Contract 4 |
| OB4.2 | NFR2.4 | OK | Q7, FR6.1–6.2 |
| OB4.3 | NFR4.1 | OK | Q4 (90 days) |
| OB5.1 | — | OK | Derived |
| OB5.2 | — | OK | Derived |
| OB5.3 | — | OK | Derived |
| OB6.1 | — | OK | Derived |
| OB6.2 | — | OK | Derived |

---

## Open Questions

- **OQ-O1**: Exact logging library / framework (structured JSON) — decide in NFR Design
- **OQ-O2**: Centralized logging destination (CloudWatch, Loki, Elasticsearch) — infra decision
- **OQ-O3**: Metrics export format (Prometheus / OpenTelemetry) — align with platform
- **OQ-O4**: IP hash salt rotation — periodic? per deploy?
- **OQ-O5**: DEBUG log sampling rate for token validation — 10% default, tune?

---

## Completion

:bar_chart: **Observability Requirements Complete — u1-auth**

**Summary**: Metrics (10 core + SLI), structured JSON logging (7 event types), audit events (5 auth-specific), 3 dashboards, 6 alerts. Q7 selected Metrics + logs (no traces). 90-day retention (Q4). Key drivers: Q1 (10 ms validation), Q4 (90-day retention), Q7 (Metrics + logs), NFR1.1–1.2, NFR2.1–2.7.

**Review**: `aidlc/spaces/dev1/intents/261214-u1-auth/construction/u1-auth/nfr-requirements/observability-requirements.md`