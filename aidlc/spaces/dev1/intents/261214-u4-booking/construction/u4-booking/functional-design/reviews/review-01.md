## Review

**Verdict:** NOT-READY
**Reviewer:** aidlc-architecture-reviewer-agent
**Date:** 2026-12-14T20:56:36Z
**Iteration:** 1
**Verdict Dictated:** no

### Findings

| ID | Severity | Location | Finding | Required action | Status |
|---|---|---|---|---|---|
| R-01 | Major | aidlc/spaces/dev1/intents/261214-u4-booking/construction/u4-booking/functional-design/functional-spec.md > Workflow 2: Cancel Booking, step 6 | The design specifies HTTP 200 on cancellation, but the approved Contract 7 OpenAPI spec (contract-summary.md, DELETE /bookings/{bookingId}) specifies `204: Booking cancelled`. The stories (AC5.1.1, AC5.2.2) say 200. The design follows the stories but never acknowledges or resolves the contradiction with the approved contract, so an implementer cannot know which status to emit. | Resolve the 200-vs-204 mismatch explicitly in functional-spec.md: either state that the contract is corrected to 200 (and record the contract change) or align the design to 204, naming the decision source. | New |
| R-02 | Major | aidlc/spaces/dev1/intents/261214-u4-booking/construction/u4-booking/functional-design/rules.md > BR3.3 (and functional-spec.md > Workflow 1, step 6) | The design returns a 409 with a `suggestions` field (up to 3 nearest free slots), but Contract 7's 409 response is the plain RFC 7807 ProblemDetails schema with no `suggestions` field. The contract is the approved source for response shapes, so the extra field has no contract backing and clients built from the OpenAPI spec will not receive it. | Add the `suggestions` extension to the contract's 409 response (or record the contract amendment in this design with the owning contract reference), so the response shape has one authoritative source. | New |
| R-03 | Major | aidlc/spaces/dev1/intents/261214-u4-booking/construction/u4-booking/functional-design/rules.md > BR4.4 | The design states the admin-only rate-limit update path "exists outside this unit's v1 surface (gateway config)", but the approved Contract 7 defines `PUT /config/rate-limit` (admin) on this unit. The design silently drops a contract-defined endpoint without noting the contradiction. | Reconcile BR4.4 and functional-spec.md Workflow 5 with the contract: either implement PUT /config/rate-limit as defined or explicitly record that the endpoint is deferred/dropped for v1, with the decision and its source. | New |
| R-04 | Minor | aidlc/spaces/dev1/intents/261214-u4-booking/construction/u4-booking/functional-design/functional-spec.md > Workflow 2: Cancel Booking, step 3 | The optional `{reason}` body on DELETE /bookings/{id} (Q4 answer B, BR2.4) has no corresponding requestBody in Contract 7's DELETE operation — an implementer following the OpenAPI spec alone would not accept a body. | Note the contract gap for the optional DELETE body alongside the BR2.4 rule, or record the contract amendment, so the body shape has contract backing. | New |
| R-05 | Minor | aidlc/spaces/dev1/intents/261214-u4-booking/construction/u4-booking/functional-design/functional-spec.md > Workflow 1: Create Booking, step 3 | The idempotency logic covers sequential replays, but does not specify the response when two requests with the same Idempotency-Key race past the lookup and hit the `idempotency_key` unique constraint at insert (BR1.5 / entities.md). A constraint violation would surface as a 500-class error instead of the specified 200/409. | Specify the behaviour for a lost idempotency race: on unique-constraint violation for the same key, re-read the stored booking and apply the same-payload/different-payload decision, mapping to 200 or 409 accordingly. | New |

### Validation Tool Results

| Tool | Result | Interpretation |
|---|---|---|
| aidlc engine sensor-traceability --stage functional-design | PASS: `{"pass":true,"gaps":[],"orphans":[],"findings_count":0}` — all 34 upstream AC IDs covered with OK or justified N/A rows; reverse N/A entries (BR2.4, BR4.3, BR4.4) carry reasons; all BRx.y targets resolve to rules.md | Traceability is structurally complete; AC4.5.2 and AC6.2.1–3 N/A rows are consistent with Q3 and the u1-auth hand-off |
| Mermaid syntax check (inspection, functional-spec.md) | PASS — `stateDiagram-v2` (Booking) and `erDiagram` (derived entity relationships) parse by inspection; all referenced nodes/entities are declared; both diagrams carry text fallbacks (`<!-- Text fallback: ... -->`) | Diagrams are valid and have text fallbacks as required |

### Summary

The design is internally coherent and traceability-clean (sensor passes, entities/rules carry their YAML source-of-truth blocks, workflows and state machines live in functional-spec.md with derived ER and rules-summary views, Q&A decisions are honoured, and the spec stays technology-agnostic apart from the contract-sanctioned PostgreSQL exclusion constraint). What blocks it is contract discipline: three places where the design diverges from the approved Contract 7 shapes — the cancellation status code, the 409 `suggestions` field, and the dropped rate-limit PUT — without acknowledging or resolving the contradiction, plus two minor unspecified edge behaviours.
