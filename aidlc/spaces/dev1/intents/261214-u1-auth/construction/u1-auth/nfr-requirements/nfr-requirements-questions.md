# NFR Requirements Questions — u1-auth (AuthUnit)

> Stage: nfr-requirements | Unit: u1-auth | Kind: service
> Source: functional-spec.md, rules.md, requirements.md, contract-summary.md

The AuthUnit delivers authentication & authorization (login, refresh, token validation, user identity). Answer each question to shape the NFR requirements artifacts (performance, security, scalability, reliability, observability, tech-stack-decisions, traceability.json).

---

## Q1 — Token validation latency target

What is the maximum acceptable latency for `AuthComponent.validateToken(token)` on protected endpoints?

Options:
- 5 ms — sub-millisecond to single-digit latency for in-process validation
- 10 ms — low-latency target suitable for high-throughput auth validation
- 25 ms — moderate target with room for logging and auditing overhead

**Answer:** 10 ms

---

## Q2 — Concurrent auth sessions

How many concurrent authenticated sessions should the AuthUnit support for the pilot?

Options:
- 50 concurrent sessions — matches NFR1.3 (50 concurrent users)
- 100 concurrent sessions — headroom for growth beyond pilot
- 500 concurrent sessions — production-scale capacity

**Answer:** 50 concurrent sessions

---

## Q3 — JWT signing key rotation

How often should the HS256 signing key be rotated?

Options:
- Every 30 days — regular rotation, limits exposure window
- Every 90 days — quarterly rotation, lower operational overhead
- Never (single long-lived key) — simplest, key compromise requires full re-issuance

**Answer:** Every 90 days

---

## Q4 — Auth log retention

How long should authentication audit logs (login, refresh, validation failures) be retained?

Options:
- 90 days — compliance-friendly retention window
- 1 year — longer retention for audit purposes
- Indefinitely — no deletion, full history retained

**Answer:** 90 days

---

## Q5 — Database for auth data

Which database technology should the AuthUnit use for User and RefreshToken storage?

Options:
- PostgreSQL — relational, ACID, matches the monolith's existing DB choice (per components.md)
- Redis — in-memory, fast, but volatile without persistence config
- SQLite — file-based, simplest, single-process only

**Answer:** PostgreSQL

---

## Q6 — Failed login lockout

Should the AuthUnit lock out an account after N failed login attempts?

Options:
- Yes — lock after 5 failed attempts for 15 minutes (brute-force protection)
- No — no lockout; rely on rate limiting and short token expiry (simpler, workshop scope)

**Answer:** Yes

---

## Q7 — Observability for auth

Which observability signals should the AuthUnit emit?

Options:
- Metrics only — login success/failure counts, token validation latency histogram
- Metrics + logs — metrics plus structured log events for each auth action
- Metrics + logs + traces — full observability with distributed tracing context

**Answer:** Metrics + logs

---

## Consolidated Summary Confirmation

Please confirm the consolidated summary of your answers above is correct.

- Looks correct
- Request changes

[Answer]: Looks correct
