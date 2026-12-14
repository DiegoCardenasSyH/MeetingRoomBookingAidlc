# Business Rules — u1-auth (AuthUnit)

> Consumes: `requirements`

## Source-of-truth business rules

```yaml
rules:
  - id: BR1.1
    statement: JWT access and refresh tokens shall be signed with the HS256 algorithm using a symmetric secret key shared between auth issuance and token validation.
    category: validation
    applies_to: AuthComponent (token issuance and validation)
    trigger: A JWT access or refresh token is created or validated
    logic: IF a token is being issued THEN sign it with HS256 using the shared secret; IF a token is being validated THEN verify its HS256 signature with the same shared secret
    violation_behaviour: Token issuance fails; token validation returns INVALID_TOKEN
    source: Q1 (JWT signing algorithm) — answer: HS256
  - id: BR1.2
    statement: JWT access tokens shall expire 15 minutes after issuance.
    category: constraint
    applies_to: AuthComponent (access token issuance)
    trigger: An access token is issued on login or refresh
    logic: IF an access token is issued THEN set its expiry to issuance time + 15 minutes
    violation_behaviour: Access tokens accepted past 15 minutes constitute a rule violation
    source: Q2 (access token expiry) — answer: 15 minutes
  - id: BR1.3
    statement: Refresh tokens shall be rotated on each use; issuing a new access token invalidates the previous refresh token.
    category: policy
    applies_to: AuthComponent (token refresh)
    trigger: A valid refresh token is presented at POST /auth/refresh
    logic: IF a valid refresh token is presented THEN issue a new access token and a new refresh token, hash and store the new refresh token, mark the previous refresh token hash as consumed/invalid
    violation_behaviour: Reuse of an already-consumed refresh token is rejected; the rotation chain is broken and the user must re-login
    source: Q3 (refresh token rotation) — answer: Yes
  - id: BR1.4
    statement: User passwords shall be hashed with bcrypt before storage; plaintext passwords shall never be persisted.
    category: validation
    applies_to: AuthComponent (user registration, login, password storage)
    trigger: A user password is provided (login, registration, or password change)
    logic: IF a password is provided THEN hash it with bcrypt and store only the hash; never store or log the plaintext value
    violation_behaviour: Any plaintext password found in storage or logs constitutes a rule violation
    source: Q4 (password hashing algorithm) — answer: bcrypt
  - id: BR1.5
    statement: The AuthUnit shall not maintain a token revocation list or blacklist; compromised tokens are handled through short expiry and refresh rotation.
    category: policy
    applies_to: AuthComponent (token validation)
    trigger: A token is validated
    logic: IF a token is presented for validation THEN check its signature and expiry only; do not consult a revocation list
    violation_behaviour: No revocation check is performed; a compromised token remains valid until expiry
    source: Q5 (token revocation / blacklisting) — answer: No
  - id: BR1.6
    statement: Users shall not be limited to a maximum number of concurrent active sessions.
    category: policy
    applies_to: AuthComponent (session management)
    trigger: A user authenticates and obtains tokens
    logic: IF a user logs in THEN issue tokens regardless of how many active sessions the user already has
    violation_behaviour: No session limit is enforced; multiple concurrent sessions per user are permitted
    source: Q6 (concurrent session limit) — answer: No
```

## Rules summary

| ID | Statement (abbreviated) | Category | Applies To | Source |
|----|------------------------|----------|------------|--------|
| BR1.1 | JWT tokens signed with HS256 | validation | Token issuance & validation | Q1 — HS256 |
| BR1.2 | Access tokens expire after 15 minutes | constraint | Access token issuance | Q2 — 15 minutes |
| BR1.3 | Refresh tokens rotated on each use | policy | Token refresh | Q3 — Yes |
| BR1.4 | Passwords hashed with bcrypt | validation | Password storage | Q4 — bcrypt |
| BR1.5 | No token revocation list | policy | Token validation | Q5 — No |
| BR1.6 | No concurrent session limit | policy | Session management | Q6 — No |
