# User Stories Plan & Questions — Meeting Room Booking System

> **Instructions**: Answer by editing the `[Answer]:` tags or discuss with the conductor.
> **Source**: requirements.md + user-stories-assessment.md + affirmed team practices

---

## 1. Persona Development Approach

**Context**: The system has clear user types with different goals and permissions.

**Proposed Personas**:

| Persona | Role | Primary Goals | Pain Points |
|---------|------|---------------|-------------|
| **Employee (Booker)** | Any employee needing a meeting room | Find available room quickly, book with minimal friction, cancel when plans change | Double-bookings via chat, no visibility into room availability, manual coordination |
| **Admin (Room Manager)** | Facilities/IT admin managing room catalog and auditing | Maintain room catalog, review booking history, override cancellations | No audit trail, manual room management, no visibility into utilization |

**Question A**: Are these two personas sufficient, or should we add more?

```
A. Two personas (Employee, Admin) are sufficient for v1
B. Add "Executive/Manager" — needs priority booking or longer slots
C. Add "Receptionist/Front Desk" — books on behalf of others
D. Add "Facilities Manager" — distinct from Admin, focuses on room metadata/equipment
E. Custom — describe additional personas
```

[Answer]: A. Two personas (Employee, Admin) are sufficient for v1

**Question B**: Should personas include demographic/behavioral details beyond role?

```
A. Minimal — role, goals, pain points only (faster to write, sufficient for API-first)
B. Standard — add typical meeting patterns, tech comfort, device preferences
C. Rich — add quotas, department, location, accessibility needs
D. Custom — describe
```

[Answer]: A. Minimal — role, goals, pain points only (faster to write, sufficient for API-first)

---

## 2. Story Format & INVEST Compliance

**Context**: Team practices require testable requirements (M9) and GWT format (M13). Stories must follow INVEST criteria.

**Proposed Format**:
- **Story ID**: `US{epic}.{sequence}` (e.g., US1.1)
- **Format**: "As a [persona], I want [goal], so that [benefit]"
- **Acceptance Criteria**: GWT format with `AC{epic}.{story}.{criterion}` IDs (e.g., AC1.1.1)
- **Priority**: MoSCoW (Must/Should/Could/Won't)
- **Dependencies**: Explicit `depends_on` references

**Question**: Any modifications to the story format?

```
A. Accept proposed format as-is
B. Add story points / sizing field (T-shirt or Fibonacci)
C. Add "Definition of Ready" checklist per story
D. Add "Definition of Done" reference per story
E. Custom — describe
```

[Answer]: A. Accept proposed format as-is

---

## 3. Story Prioritization (MoSCoW)

**Context**: MVP boundary will be formally decided in Delivery Planning. Story priorities inform that decision. Pilot success criteria map to Must Have.

**Proposed Mapping**:

| Priority | Criteria | Pilot Criteria Covered |
|----------|----------|------------------------|
| **Must Have** | Core booking flow: auth, availability, book, cancel, overlap prevention | All 4 pilot criteria |
| **Should Have** | Admin room management, audit log access, rate limiting | Enhances pilot |
| **Could Have** | Booking conflict suggestions, extended room details, search/filter | Nice for v1 |
| **Won't Have (v1)** | Recurring meetings, notifications, waitlist, multi-tenancy | Explicitly out of scope |

**Question A**: Do you agree with this MoSCoW mapping?

```
A. Agree — proceed with proposed mapping
B. Move some Should Have to Must Have (specify which)
C. Move some Could Have to Should Have (specify which)
D. Add items to Won't Have that are currently Could/Should
E. Custom — describe different mapping
```

[Answer]: A. Agree — proceed with proposed mapping

**Question B**: Should the first Unit (walking skeleton) include ONLY Must Have stories?

```
A. Yes — walking skeleton = minimal Must Have vertical slice (auth → availability → book → cancel)
B. No — include 1-2 Should Have stories in first Unit for realism
C. Let Delivery Planning decide
D. Custom — describe
```

[Answer]: A. Yes — walking skeleton = minimal Must Have vertical slice (auth → availability → book → cancel)

---

## 4. Breakdown Approach

**Context**: Stories can be organized by feature, persona, workflow, or domain area.

**Options**:

| Approach | Pros | Cons |
|----------|------|------|
| **By Feature/Epic** (Auth, Rooms, Booking, Cancel, Admin) | Clear ownership, parallelizable | Cross-epic dependencies may be hidden |
| **By Persona** (Employee stories, Admin stories) | User-centric, good for UX | Splits cohesive flows (booking spans auth+rooms+book) |
| **By Workflow** (Happy path → edge cases → admin) | Mirrors user journey, good for vertical slices | Harder to assign to teams |
| **By Domain Area** (Availability, Booking, Cancellation, Auth) | Aligns with technical boundaries | May fragment user value |

**Question**: Which breakdown approach should we use?

```
A. By Feature/Epic — 6 epics: Auth, Room Catalog, Availability, Booking Creation, Cancellation, Admin/Audit
B. By Workflow — 3 flows: Happy Path (book), Edge Cases (conflicts, business hours), Admin
C. By Domain Area — 4 areas: Auth/Identity, Room/Availability, Booking/Cancellation, Admin/Audit
D. Hybrid — Feature epics, sequenced by workflow priority
E. Custom — describe
```

[Answer]: A. By Feature/Epic — 6 epics: Auth, Room Catalog, Availability, Booking Creation, Cancellation, Admin/Audit

---

## 5. Story Granularity & Count

**Context**: Workshop scope, 22 stages total. Construction splits into Units. Each Unit needs ~3-8 stories for a vertical slice.

**Question**: What level of granularity do you prefer?

```
A. Fine-grained — 15-20 stories (each acceptance criterion can be a story)
B. Medium — 10-14 stories (one story per user goal)
C. Coarse — 6-9 stories (one story per epic/flow)
D. Let the lead decide based on INVEST compliance
```

[Answer]: C. Coarse — 6-9 stories (one story per epic/flow)

---

## 6. Technical Stories vs User Stories

**Context**: Some requirements are technical (NFRs, constraints) but team practices (TDD for domain, 80% coverage) need testable stories.

**Question**: How should we handle NFRs and technical requirements?

```
A. Separate technical stories (e.g., "As a system, I enforce rate limiting...") — traceable to NFRs
B. Embed NFR acceptance criteria into user stories (e.g., "booking creates in <500ms" as AC)
C. Both — user stories for functional, technical stories for cross-cutting NFRs
D. No technical stories — NFRs covered in nfr-requirements stage only
E. Custom — describe
```

[Answer]: A. Separate technical stories (e.g., "As a system, I enforce rate limiting...") — traceable to NFRs

---

## 7. Edge Cases from Requirements Review

**Context**: The Product Lead review (R-01 to R-16) identified gaps that need story coverage.

**Key Edge Cases to Cover in Stories**:
- R-02: Business hours timezone (America/Los_Angeles? UTC? configurable?)
- R-03: Exclusion constraint (not unique constraint) for overlap prevention
- R-05: Boundary behavior (17:30–18:30 spanning business hours edge)
- R-06: Cancellation propagation SLA (100ms?)
- R-07: Admin authorization model (role=admin claim?)
- R-08: List bookings endpoints (GET /bookings, GET /bookings?user=...)
- R-11: Rate limit burst + Retry-After header
- R-12: TLS enforcement
- R-14: Single auth flow accepting email OR employee ID

**Question**: Should we create explicit stories for these edge cases now, or defer to later stages?

```
A. Create stories now — covers edge cases in Construction vertical slices
B. Defer to nfr-requirements / domain-design — keep user stories focused on user value
C. Hybrid — create stories for user-visible edge cases (R-02, R-05, R-08), defer technical ones (R-03, R-06, R-11, R-12)
D. Custom — describe
```

[Answer]: A. Create stories now — covers edge cases in Construction vertical slices

---

## 8. Acceptance Criteria Specificity

**Context**: Team practices require "happy path + at least two error/edge cases" (M6). Quality agent proposed TDD for domain with 3+ cases.

**Question**: How detailed should acceptance criteria be?

```
A. Detailed — each story has 4-6 GWT scenarios (happy + 3-5 edge/error)
B. Standard — each story has 2-3 GWT scenarios (happy + 1-2 edge/error)
C. Minimal — each story has 1-2 GWT scenarios (happy + 1 edge)
D. Follow M6 exactly — happy path + exactly 2 error/edge cases
E. Custom — describe
```

[Answer]: B. Standard — each story has 2-3 GWT scenarios (happy + 1-2 edge/error)

---

## Consolidated Summary Confirmation

**Does this story plan look correct before I generate personas and stories?**

- Looks correct
- Request changes

[Answer]: Looks correct