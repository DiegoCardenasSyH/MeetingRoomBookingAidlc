# NFR Design Questions — u2-room (RoomUnit)

> **Unit**: u2-room (RoomUnit, `service`) — Room catalog management
> **Upstream**: nfr-requirements (NFR1.4, NFR1.5, NFR2.8–2.12, NFR3.3–3.5, NFR4.2, NFR-OBS-1–9), functional-spec.md, contract-summary.md
> **Context**: u2-room is simple CRUD on a small table inside the monolith; most patterns are inherited from the shared middleware. The prior stage's review left two alignment points (R-02 verification stance, R-03 in-process timeout wording) that are design decisions here; most other behaviour needs no new question.

---

## Q1. [Developer] How the NFR1.4 latency targets get verified (resolves review finding R-02)

NFR requirements' performance-requirements.md plans "a scripted load check with 50 concurrent users", but upstream ASM5 says pilot success is measured by manual testing, not an automated load test — and observability-requirements.md defers to the manual stance. Which stance governs u2-room's verification?

- **A. Manual verification (align with ASM5)** — drop the scripted load check; verify the NFR1.4 budgets by exercising the endpoints manually at pilot scale (same as the four pilot success criteria). Simplest, matches the workshop stance.
- **B. Small scripted check, superseding ASM5 for this unit** — keep one lightweight scripted check (e.g. a test-suite load helper, not a full load-test rig) as the unit's own verification; state the supersession explicitly in both files.
- **X. Other (please specify)**

**[Answer]:** **A. Manual verification (align with ASM5)** — drop the scripted load check; verify the NFR1.4 budgets by exercising the endpoints manually at pilot scale (same as the four pilot success criteria). Simplest, matches the workshop stance.

---

## Q2. [Developer] In-process token validation shape (resolves review finding R-03)

NFR2.8 currently carries Contract 1's "5s timeout, no retries" wording, which is HTTP-client language; `AuthServiceV1.validateToken` is an in-process synchronous call (Contract 5 mechanism). How should the design express it?

- **A. Direct call, exception surfaced as 401/403** — the design treats validateToken as a plain synchronous call; an auth failure throws and the room handler maps it to 401/403 (fail fast, no retry, no timeout wrapper). Reword NFR2.8/NFR3.3.1 to carry the intent, not the HTTP mechanism.
- **B. Explicit deadline wrapper** — wrap the call in an in-process deadline (e.g. cancellation token) mirroring the 5s budget, in case the auth implementation later becomes remote.
- **X. Other (please specify)**

**[Answer]:** **A. Direct call, exception surfaced as 401/403** — the design treats validateToken as a plain synchronous call; an auth failure throws and the room handler maps it to 401/403 (fail fast, no retry, no timeout wrapper). Reword NFR2.8/NFR3.3.1 to carry the intent, not the HTTP mechanism.

---

## Q3. [Operations] Metric collection mechanism for the room endpoints

NFR-OBS-1–4 name the metrics but not how they are collected. The monolith's shared middleware is the natural carrier.

- **A. Shared request-metrics middleware** — extend the monolith's existing per-request metrics middleware with a room-endpoint label (route tag); the deactivation-conflict counter is a named counter incremented in the room handlers. Collection mechanism is whatever the shared middleware already uses.
- **B. Log-derived only** — no metric instrumentation; derive counts from the structured request logs (NFR-OBS-5) at query time.
- **X. Other (please specify)**

**[Answer]:** **A. Shared request-metrics middleware** — extend the monolith's existing per-request metrics middleware with a room-endpoint label (route tag); the deactivation-conflict counter is a named counter incremented in the room handlers. Collection mechanism is whatever the shared middleware already uses.

---

## Consolidated Summary Confirmation

- Looks correct
- Request changes

[Answer]: Looks correct
