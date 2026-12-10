**Collaborator:** aidlc-devsecops-agent
## Contribution

### Security Assessment of Draft Practices

The draft practices provide a solid foundation but require DevSecOps-specific augmentations for the meeting-room-booking system. Below is my assessment across key security control areas.

---

### 1. Lint / Format Tooling (Code Style Section)

**Current draft**: Defers to project configs; suggests Prettier + ESLint for TypeScript/Node.js as likely stack.

**Recommendation**: Lock in specific tooling now to avoid drift. For a greenfield TypeScript/Node.js booking API:

| Tool | Purpose | Config Location | CI Gate |
|------|---------|-----------------|---------|
| **ESLint** | Linting (security + style) | `.eslintrc.js` + `eslint-plugin-security` | `lint` job — blocks PR on any error |
| **Prettier** | Formatting | `.prettierrc` | `format` job — blocks PR on diff |
| **TypeScript strict mode** | Type safety | `tsconfig.json` (`strict: true`) | `typecheck` job — blocks PR |
| **eslint-plugin-security** | AST-level security rules (eval, regex DOS, non-literal require, etc.) | In ESLint config | Part of `lint` job |
| **eslint-plugin-no-secrets** | Secret pattern detection in source | In ESLint config | Part of `lint` job |

**Mandated rule addition**:
- **ALWAYS** run `eslint --max-warnings=0` and `prettier --check` in CI before merge (extends M1, F1)
- **ALWAYS** enable TypeScript `strict: true`, `noImplicitAny: true`, `strictNullChecks: true` (defense in depth)

---

### 2. SAST (Static Application Security Testing)

**Gap in draft**: No SAST tool or pipeline integration specified.

**Recommendation for workshop scope** (pragmatic, zero-cost where possible):

| Tool | Integration | Rationale |
|------|-------------|-----------|
| **GitHub CodeQL** (or **Semgrep** if self-hosted) | CI job on every PR + scheduled weekly scan | Free for public repos; CodeQL covers TypeScript/JavaScript well; Semgrep has excellent community rulesets for Node.js |
| **ESLint security plugin** (above) | Every PR (fast feedback) | Catches low-hanging fruit instantly (eval, unsafe regex, path traversal) |
| **npm audit / `audit-ci`** | Every PR + scheduled | Dependency vulnerability baseline |

**Pipeline placement**:
```
PR opened → lint/format/typecheck → unit tests → SAST (CodeQL/Semgrep) → dependency scan → build
```
SAST failures **block merge** for `high`/`critical` findings; `medium`/`low` warn but can be triaged with a 30-day SLA.

**Mandated rule addition**:
- **ALWAYS** run SAST on every PR; critical/high findings block merge
- **ALWAYS** run scheduled SAST weekly on `main` branch
- **NEVER** suppress SAST findings without documented risk acceptance (ADR-linked)

---

### 3. DAST (Dynamic Application Security Testing)

**Gap in draft**: No DAST mentioned.

**Recommendation for workshop scope**:
- **Defer full DAST** to post-MVP (scope `feature`/`mvp`); too heavy for `workshop`/`poc`
- **Lightweight alternative**: Run **OWASP ZAP baseline scan** against staging after each deployment (non-blocking, produces report for triage)
- **API contract fuzzing**: Use **Schemathesis** or **Postman collection + newman** with fuzzing profiles against OpenAPI spec in CI (catches input validation gaps per P2, M2)

**Mandated rule addition**:
- **ALWAYS** fuzz API endpoints against OpenAPI spec in CI (covers P2, M2 validation)
- **ALWAYS** run OWASP ZAP baseline scan on staging deployments (non-blocking, report to Security Hub / artifact)

---

### 4. Secret Scanning & Management

**Current draft**: M1 (env vars / secrets manager), F1 (never hardcode).

**Gaps**:
- No pre-commit / pre-push secret scanning
- No CI secret scanning
- No secrets manager decision (evidence.md gap #6)

**Recommendation**:

| Layer | Tool | Config |
|-------|------|--------|
| **Pre-commit** | `git-secrets` + `truffleHog` / `gitleaks` | `.pre-commit-config.yaml` — blocks commit on detection |
| **CI** | `gitleaks` / `truffleHog` + GitHub Secret Scanning (if GitHub) | Blocks PR on any detected secret |
| **Runtime** | **AWS Secrets Manager** (if AWS) or **HashiCorp Vault** | Application reads at startup; no secrets in env vars in production |
| **Rotation** | Automatic rotation for DB credentials, API keys | 90-day max TTL; rotation documented in runbook |

**Mandated rule additions**:
- **ALWAYS** run `gitleaks` in pre-commit and CI (blocks on any secret pattern match)
- **ALWAYS** use a secrets manager in production (AWS Secrets Manager / Vault) — never plain env vars for secrets
- **ALWAYS** rotate secrets on 90-day cadence; document in runbook (M26)
- **NEVER** commit `.env` files or any file matching `*.env*` (add to `.gitignore` globally)

---

### 5. Dependency / Supply Chain Scanning

**Gap in draft**: No SCA (Software Composition Analysis) or supply-chain controls.

**Recommendation for workshop scope**:

| Control | Tool | CI Integration |
|---------|------|----------------|
| **Vulnerability scanning** | `npm audit` + `audit-ci` (or **Snyk** / **GitHub Dependabot**) | Every PR; fail on `high`/`critical` with 30-day SLA for `medium` |
| **License compliance** | `license-checker` or **FOSSA** | Every PR; block on GPL/AGPL/unknown unless approved |
| **SBOM generation** | `syft` (CycloneDX/SPDX) | Every build; artifact stored for 1 year |
| **Provenance / SLSA** | **SLSA Level 1** (build provenance via GitHub Actions attestations) | Every release build |
| **Pinning** | `npm ci` + lockfile (`package-lock.json`) | Mandatory; `package-lock.json` committed |
| **Private registry** | npm registry with 2FA / token rotation | If private packages used |

**Mandated rule additions**:
- **ALWAYS** generate SBOM (CycloneDX) on every build; store as artifact
- **ALWAYS** run SCA on every PR; critical/high CVEs block merge
- **ALWAYS** pin dependencies via lockfile; `package-lock.json` committed
- **ALWAYS** enable Dependabot / Renovate for automated PR updates
- **NEVER** use unpinned dependencies (`*`, `latest`, `^` without lockfile)
- **NEVER** introduce GPL/AGPL dependencies without legal review

---

### 6. Booking-System-Specific Security Requirements

The domain rules (P1–P8) are strong but need explicit **authorization** and **authentication** rules:

| # | Rule | Type | Rationale |
|---|------|------|-----------|
| **S1** | ALWAYS authenticate every API request (JWT / session cookie with HttpOnly, Secure, SameSite=Strict) | MANDATED | No anonymous booking/cancellation |
| **S2** | ALWAYS authorize cancellation — only booking owner or admin can cancel | MANDATED | Prevents unauthorized cancellation (core requirement) |
| **S3** | ALWAYS enforce RBAC: `employee` (book/cancel own), `admin` (manage rooms, view all, cancel any) | MANDATED | Least privilege per role |
| **S4** | ALWAYS rate-limit booking endpoints (e.g., 10 req/min per user) | MANDATED | Prevents booking spam / DoS (extends P7) |
| **S5** | ALWAYS log authz decisions (allow/deny) with user, resource, action, timestamp | MANDATED | Audit trail for shared resource (extends P4) |
| **S6** | NEVER expose stack traces or internal errors to clients — return generic error codes | FORBIDDEN | Information leakage prevention |
| **S7** | ALWAYS use parameterized queries / ORM — never string-concatenate SQL | MANDATED | SQL injection prevention (defense in depth for P1) |
| **S8** | ALWAYS set security headers: CSP, HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy | MANDATED | Browser-level protections |

---

### 7. Supply-Chain Controls for Workshop Scope

Workshop scope implies limited operational maturity. Controls should be **proportionate**:

| Control | Workshop Scope | MVP/Feature Scope |
|---------|----------------|-------------------|
| SBOM | ✅ Required | ✅ Required |
| SCA (vuln scan) | ✅ Required (npm audit) | ✅ Required (Snyk/Dependabot) |
| License check | ✅ Warn only | ✅ Block on copyleft |
| SLSA provenance | ⚠️ Optional (document build steps) | ✅ Level 1 (attestations) |
| Image signing (if containerized) | ❌ Skip | ✅ Cosign/Notary |
| Dependency review action | ✅ GitHub native | ✅ Required |
| Malware scanning (socket.dev) | ❌ Skip | ⚠️ Evaluate |

---

## Positions

| Item | Position | Comment |
|------|----------|---------|
| **Code Style: "Defer to project configs"** | **OBJECT** | Too vague for security. Must mandate specific security-relevant linting (eslint-plugin-security, no-secrets) and TypeScript strict mode. |
| **M1 / F1 (Secrets management)** | **AGREE** | Strong baseline. Needs augmentation: pre-commit + CI secret scanning, secrets manager decision, rotation policy. |
| **P1 (DB-level overlap prevention)** | **AGREE** | Correct. Add S7 (parameterized queries) as defense in depth. |
| **P2 (Time range validation at API boundary)** | **AGREE** | Correct. Add S2/S3 (authz) and S6 (no stack traces). |
| **P4 (Audit log booking create/cancel/modify)** | **AGREE** | Strong. Extend with S5 (authz decision logging). |
| **P6 (Opaque room refs)** | **AGREE** | Good. Prevents enumeration. |
| **P7 (Pagination)** | **AGREE** | Good. Add S4 (rate limiting) as complementary control. |
| **Testing Posture: "Test-after, 80% for feature"** | **AGREE** | Acceptable for workshop. Add: security tests (authz, input validation) count toward coverage. |
| **Deployment: "Staging on merge, prod manual"** | **AGREE** | Appropriate. Add: SAST/SCA gates before staging deploy. |
| **Missing: SAST/DAST** | **OBJECT** | Critical gap. Must add CodeQL/Semgrep + API fuzzing in CI. |
| **Missing: Supply chain / SCA** | **OBJECT** | Critical gap. Must add npm audit + SBOM + lockfile pinning. |
| **Missing: AuthN/AuthZ rules** | **OBJECT** | Core domain requirement (cancellation authz) not addressed. Add S1–S3. |
| **Missing: Security headers / CSP** | **OBJECT** | Baseline web security missing. Add S8. |
| **Missing: Rate limiting** | **OBJECT** | DoS protection for booking endpoints missing. Add S4. |

---

### Summary of Required Additions to `discovered-rules.md`

**Mandated (ALWAYS)**:
- M28: ALWAYS run ESLint with `eslint-plugin-security` and `eslint-plugin-no-secrets` in CI; zero warnings allowed
- M29: ALWAYS run TypeScript in strict mode (`strict: true`, `noImplicitAny: true`, `strictNullChecks: true`)
- M30: ALWAYS run SAST (CodeQL or Semgrep) on every PR; critical/high findings block merge
- M31: ALWAYS run API contract fuzzing (Schemathesis/newman) against OpenAPI spec in CI
- M32: ALWAYS run `gitleaks`/`truffleHog` in pre-commit and CI; any secret detection blocks
- M33: ALWAYS use secrets manager (AWS Secrets Manager / Vault) in production; no plain env vars for secrets
- M34: ALWAYS rotate secrets on 90-day max cadence; document in runbook
- M35: ALWAYS generate SBOM (CycloneDX) on every build; retain 1 year
- M36: ALWAYS run SCA (npm audit / Dependabot / Snyk) on every PR; critical/high CVEs block merge
- M37: ALWAYS pin dependencies via lockfile; `package-lock.json` committed
- M38: ALWAYS authenticate every API request (JWT/session with HttpOnly, Secure, SameSite=Strict)
- M39: ALWAYS authorize cancellation — only booking owner or admin
- M40: ALWAYS enforce RBAC: `employee` (own bookings), `admin` (all rooms/bookings)
- M41: ALWAYS rate-limit booking endpoints (e.g., 10 req/min per user)
- M42: ALWAYS log authz decisions (allow/deny) with user, resource, action, timestamp
- M43: ALWAYS set security headers: CSP, HSTS, X-Frame-Options, X-Content-Type-Options, Referrer-Policy
- M44: ALWAYS use parameterized queries / ORM — never string-concatenate SQL

**Forbidden (NEVER)**:
- F13: NEVER commit `.env` files or any `*.env*` pattern (enforce in `.gitignore`)
- F14: NEVER suppress SAST/SCA findings without documented risk acceptance (ADR-linked)
- F15: NEVER expose stack traces or internal errors to clients — generic error codes only
- F16: NEVER use unpinned dependencies (`*`, `latest`, `^` without lockfile)
- F17: NEVER introduce GPL/AGPL dependencies without legal review
- F18: NEVER allow anonymous access to booking/cancellation endpoints

---