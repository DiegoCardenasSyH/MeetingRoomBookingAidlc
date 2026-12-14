# Functional Specification — u1-auth (AuthUnit)

> Consumes: `unit-of-work`, `requirements`, `components`

> Source of truth for workflows and state machines of the AuthUnit. Implements stories US1.1, US1.2, US1.3, US6.2. Derived views: entity-relationship diagram (from `entities.md`) and rules summary (from `rules.md`).

## Use case workflows

### UC1 — Employee login (US1.1)

1. Client submits `POST /auth/login` with `employeeId` (or email) and `password`.
2. AuthComponent looks up the user by `employee_id` or `email`.
3. If no user is found, return HTTP 401 with a generic error message.
4. If a user is found, compare the supplied password against the stored bcrypt hash.
5. If the password does not match, return HTTP 401 with a generic error message.
6. If the password matches, issue a JWT access token signed with HS256 (BR1.1), `sub` = `employee_id`, `role` from the user record, expiry = now + 15 minutes (BR1.2).
7. Issue a JWT refresh token signed with HS256 (BR1.1), hash it with bcrypt (BR1.4), store the hash as `RefreshToken.token_hash` linked to the user.
8. Return HTTP 200 with `accessToken`, `refreshToken`, and `user` (`employeeId`, `displayName`, `role`).

### UC2 — Admin login (US1.2)

1. Client submits `POST /auth/login` with admin `employeeId` (or email) and `password`.
2. Steps 2–5 of UC1 apply (lookup, password comparison).
3. If valid, issue a JWT access token with `role=admin`, expiry = now + 15 minutes (BR1.2).
4. Issue a JWT refresh token (same as UC1 step 7).
5. Return HTTP 200 with `accessToken`, `refreshToken`, and `user` (`employeeId`, `displayName`, `role=admin`).
6. Admin-role tokens grant access to admin-only endpoints; employee-role tokens receive HTTP 403 on admin endpoints.

### UC3 — Token refresh (US1.3)

1. Client submits `POST /auth/refresh` with a valid `refreshToken`.
2. AuthComponent hashes the presented refresh token with bcrypt and compares against stored `RefreshToken.token_hash` records for the user.
3. If no matching unexpired, unconsumed refresh token hash is found, return HTTP 401 and require re-login (BR1.3).
4. If found and not expired, mark the previous refresh token hash as consumed (rotation).
5. Issue a new JWT access token (HS256, 15-minute expiry — BR1.1, BR1.2).
6. Issue a new refresh token, hash it (BR1.4), store it linked to the user, set `rotated_from` to the previous token hash (BR1.3).
7. Return HTTP 200 with the new `accessToken` and `refreshToken`.
8. If the refresh token is expired, return HTTP 401 and require re-login.

### UC4 — Token validation (protected endpoints)

1. A protected endpoint receives a request with `Authorization: Bearer <token>`.
2. AuthComponent.validateToken(token) verifies the HS256 signature (BR1.1).
3. If the signature is invalid, return `INVALID_TOKEN`.
4. If the token is expired, return `EXPIRED_TOKEN`.
5. If valid, extract `userId` and `role` from the token payload.
6. Return success with `userId` and `role` to the caller.

### UC5 — Rate limiting configuration (US6.2)

1. Admin submits `PUT /config/rate-limit` with `requestsPerMinute` and `windowSeconds`.
2. AuthComponent validates admin role; non-admin receives HTTP 403.
3. ConfigComponent stores the rate limit configuration.
4. API Gateway middleware enforces the rate limit on booking endpoints (enforcement is infrastructure, not AuthUnit code).
5. Return HTTP 200 with the updated config.

## State machine — RefreshToken lifecycle

```mermaid
stateDiagram-v2
    [*] --> Issued: refresh token created at login or refresh
    Issued --> Consumed: token used at /auth/refresh; rotation creates new token
    Issued --> Expired: expiry time reached without use
    Consumed --> [*]: token is invalid; user must re-login
    Expired --> [*]: token is invalid; user must re-login
```

Note: With refresh token rotation enabled (BR1.3), each use of a refresh token transitions it to `Consumed` and a new `Issued` token is created. Without rotation, a single refresh token remains `Issued` until expiry.

## Entity-relationship diagram (derived from entities.md)

```mermaid
erDiagram
    User ||--o{ RefreshToken : "owns"
    User {
        string employee_id PK
        string email UK
        string display_name
        string role
        string password_hash
        string refresh_token_hash
    }
    RefreshToken {
        string token_hash PK
        string user_id FK
        datetime expires_at
        string rotated_from
    }
```

## Rules summary (derived from rules.md)

| ID | Statement | Category | Source |
|----|-----------|----------|--------|
| BR1.1 | JWT tokens signed with HS256 | validation | Q1 — HS256 |
| BR1.2 | Access tokens expire after 15 minutes | constraint | Q2 — 15 minutes |
| BR1.3 | Refresh tokens rotated on each use | policy | Q3 — Yes |
| BR1.4 | Passwords hashed with bcrypt | validation | Q4 — bcrypt |
| BR1.5 | No token revocation list | policy | Q5 — No |
| BR1.6 | No concurrent session limit | policy | Q6 — No |

## Stories implemented

- US1.1 Employee Login — UC1
- US1.2 Admin Login — UC2
- US1.3 Token Refresh — UC3
- US6.2 Rate Limiting Enforcement — UC5 (config storage; enforcement at API Gateway)
