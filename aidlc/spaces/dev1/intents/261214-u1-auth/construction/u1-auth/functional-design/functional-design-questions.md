# Functional Design Questions — u1-auth (AuthUnit)

> Stage: functional-design | Unit: u1-auth | Kind: service
> Source: unit-of-work.md, stories.md, requirements.md, components.md, contract-summary.md

The AuthUnit owns the `AuthComponent` (User entity) and delivers login, token refresh, token validation, and user identity management. Answer each question below to shape the functional design artifacts (entities.md, rules.md, functional-spec.md, traceability.json).

---

## Q1 — JWT signing algorithm

Which signing algorithm should the AuthUnit use for JWT access and refresh tokens?

Options:
- HS256 — symmetric secret key, shared between auth and validation (simplest for monolith)
- RS256 — asymmetric key pair, private key signs, public key validates (cleaner separation)

[Answer]: HS256

---

## Q2 — Access token expiry

How long should a JWT access token live before expiry?

Options:
- 15 minutes — short-lived, refresh token required for continued access
- 60 minutes — balanced for workshop pilot
- 24 hours — longer sessions, fewer refreshes

[Answer]: 15 minutes

---

## Q3 — Refresh token rotation

Should refresh tokens be rotated on each use (issue a new refresh token with each access token refresh)?

Options:
- Yes — rotate on each use, invalidating the previous refresh token (stronger security)
- No — single refresh token valid until its own expiry (simpler)

[Answer]: Yes

---

## Q4 — Password hashing algorithm

Which algorithm should the AuthUnit use to hash user passwords?

Options:
- bcrypt — widely supported, well-understood, good security
- argon2 — modern, memory-hard, resistant to GPU attacks
- scrypt — memory-hard, good resistance, widely available

[Answer]: bcrypt

---

## Q5 — Token revocation / blacklisting

Should the AuthUnit support token revocation (blacklisting compromised tokens before expiry)?

Options:
- Yes — maintain a revocation list checked on each token validation
- No — rely on short expiry and refresh rotation; no revocation list (simpler, workshop-appropriate)

[Answer]: No

---

## Q6 — Concurrent session limit

Should a user be limited to a maximum number of concurrent active sessions?

Options:
- Yes — limit to N concurrent sessions, oldest revoked when exceeded
- No — unlimited concurrent sessions per user (workshop scope)

[Answer]: No

---

## Consolidated Summary Confirmation

- Looks correct
- Request changes

[Answer]: Looks correct
