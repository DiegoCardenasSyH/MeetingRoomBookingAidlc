# Entities — u1-auth (AuthUnit)

> Consumes: `unit-of-work`, `components`

## Source-of-truth entity model

```yaml
entities:
  - name: User
    owning_component: AuthComponent
    identifier: employee_id
    description: Represents an employee or admin who can authenticate and book meeting rooms.
    attributes:
      - name: employee_id
        logical_type: string
        required: true
        unique: true
        allowed_values: []
        default: null
        min: null
        max: null
        constraints: [Unique across all users; immutable after creation]
      - name: email
        logical_type: string
        required: true
        unique: true
        allowed_values: []
        default: null
        min: null
        max: null
        constraints: [Valid email format; unique across all users]
      - name: display_name
        logical_type: string
        required: true
        unique: false
        allowed_values: []
        default: null
        min: 1
        max: 100
        constraints: []
      - name: role
        logical_type: string
        required: true
        unique: false
        allowed_values: [employee, admin]
        default: employee
        min: null
        max: null
        constraints: [Must be one of the allowed values]
      - name: password_hash
        logical_type: string
        required: true
        unique: false
        allowed_values: []
        default: null
        min: null
        max: null
        constraints: [bcrypt hash; never stored in plaintext]
      - name: refresh_token_hash
        logical_type: string
        required: false
        unique: false
        allowed_values: []
        default: null
        min: null
        max: null
        constraints: [bcrypt hash of current refresh token; null when no active refresh session]
    references: []
    entity_level_constraints:
      - employee_id is the natural key; no two users share the same employee_id
      - email is unique; no two users share the same email
      - role determines authorization scope for admin-only endpoints
  - name: RefreshToken
    owning_component: AuthComponent
    identifier: token_hash
    description: Represents a refresh token used to obtain new access tokens without re-login.
    attributes:
      - name: token_hash
        logical_type: string
        required: true
        unique: true
        allowed_values: []
        default: null
        min: null
        max: null
        constraints: [bcrypt hash of the refresh token value; unique per user]
      - name: user_id
        logical_type: string
        required: true
        unique: false
        allowed_values: []
        default: null
        min: null
        max: null
        constraints: [References User.employee_id; cascade delete when user is removed]
      - name: expires_at
        logical_type: datetime
        required: true
        unique: false
        allowed_values: []
        default: null
        min: null
        max: null
        constraints: [Must be in the future; after expiry the token cannot be used]
      - name: rotated_from
        logical_type: string
        required: false
        unique: false
        allowed_values: []
        default: null
        min: null
        max: null
        constraints: [References RefreshToken.token_hash of the previous token in a rotation chain]
    references:
      - entity: User
        owned_by: AuthComponent
        relationship: Each refresh token belongs to exactly one user; a user may have multiple refresh tokens
    entity_level_constraints:
      - token_hash is unique; no two refresh tokens share the same hash
      - rotated_from forms a rotation chain; each use invalidates the previous token
```

## Entity set summary

The AuthUnit defines two entities:

- **User** — the identity of an employee or admin. Holds authentication credentials (bcrypt password hash, optional refresh token hash) and the role that drives authorization. Keyed by `employee_id`. Email is unique. Role is `employee` or `admin`, defaulting to `employee`.
- **RefreshToken** — a refresh token issued alongside an access token. Holds the bcrypt hash of the token value, its expiry, and an optional `rotated_from` link to the previous token in a rotation chain. Belongs to one `User`. When refresh token rotation is enabled (confirmed), each refresh use issues a new token and invalidates the previous one.
