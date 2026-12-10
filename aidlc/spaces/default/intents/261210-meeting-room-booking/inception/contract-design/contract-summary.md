# Contract Summary — Meeting Room Booking System

> **Stage**: Contract Design (Inception)
> **Scope**: All inter-unit boundaries and public/external APIs
> **Generated from**: Contract design questions + follow-up resolutions

---

## Contracts Table

| # | Provider Unit | Consumer | Mechanism | Owner | Versioning |
|---|---------------|----------|-----------|-------|------------|
| 1 | AuthUnit (U1) | BookingUnit (U4) | Sync in-process call | AuthUnit | Interface versions in code (V1, V2...) |
| 2 | RoomUnit (U2) | BookingUnit (U4) | Sync in-process call | RoomUnit | Interface versions in code |
| 3 | SchedulingUnit (U3) | BookingUnit (U4) | Build-time link (pure functions) | SchedulingUnit | Semantic versioning per unit |
| 4 | AuditUnit (U5) | BookingUnit (U4) | Sync in-process call (same TX) | AuditUnit | Interface versions in code |
| 5 | AuthUnit (U1) | RoomUnit (U2) | Sync in-process call | AuthUnit | Interface versions in code |
| 6 | AuthUnit (U1) | AuditUnit (U5) | Sync in-process call | AuthUnit | Interface versions in code |
| 7 | **External: Public API** | External consumers | REST/HTTPS (OpenAPI 3.1) | Each unit owns its endpoints | URL versioning (`/v1/`, `/v2/`) |

---

## Per-Contract Specifications

### Contract 1: AuthUnit → BookingUnit (Token Validation)

**Interface** (owned by AuthUnit, versioned as `AuthServiceV1`):

```typescript
// AuthServiceV1.ts
interface AuthServiceV1 {
  validateToken(token: string): Promise<AuthResult>;
}

type AuthResult =
  | { success: true; userId: string; role: 'employee' | 'admin' }
  | { success: false; error: AuthError };

type AuthError = 'INVALID_TOKEN' | 'EXPIRED_TOKEN' | 'REVOKED_TOKEN' | 'MALFORMED_TOKEN';
```

**Contract Rules**:
- Called on every protected endpoint in BookingUnit
- No explicit timeout — relies on framework defaults
- No retries — fail fast, caller handles
- Errors returned as RFC 7807 Problem Details (see Contract 7)

---

### Contract 2: RoomUnit → BookingUnit (Room Queries)

**Interface** (owned by RoomUnit, versioned as `RoomServiceV1`):

```typescript
// RoomServiceV1.ts
interface RoomServiceV1 {
  getRooms(): Promise<Room[]>;
  getBookings(roomId: string, start: Date, end: Date): Promise<Booking[]>;
}

interface Room {
  roomId: string;
  name: string;
  capacity: number;
  location: string;
  status: 'active' | 'deactivated';
}

interface Booking {
  bookingId: string;
  roomId: string;
  userId: string;
  startTime: Date;
  endTime: Date;
  status: 'confirmed' | 'cancelled';
}
```

**Contract Rules**:
- `getRooms()` returns only active rooms
- `getBookings()` returns confirmed bookings overlapping the time range
- Used by BookingUnit for availability enrichment and overlap check
- Errors as RFC 7807 Problem Details

---

### Contract 3: SchedulingUnit → BookingUnit (Build-Time Pure Functions)

**Interface** (owned by SchedulingUnit, semantic versioned independently):

```typescript
// SchedulingKernelV1.ts
interface SchedulingKernelV1 {
  checkOverlap(roomId: string, start: Date, end: Date): Promise<Conflict | null>;
  computeAvailability(roomIds: string[], start: Date, end: Date): Promise<RoomAvailability[]>;
  validateBusinessHours(start: Date, end: Date): ValidationResult;
}

interface Conflict {
  bookingId: string;
  roomId: string;
  startTime: Date;
  endTime: Date;
}

interface RoomAvailability {
  roomId: string;
  available: boolean;
  conflictingBooking?: Conflict;
}

type ValidationResult = { valid: true } | { valid: false; reason: 'OUTSIDE_HOURS' | 'INVALID_RANGE' };
```

**Contract Rules**:
- **Pure functions** — no side effects, no DB calls in the interface
- Implementation **abstracts DB-specific features** (PostgreSQL exclusion constraint used internally for `checkOverlap`, not exposed in contract)
- `checkOverlap` called by BookingUnit before insert; DB constraint is second line of defense
- `validateBusinessHours` reads config from ConfigComponent (separate call)
- No retries, no timeouts (in-process, synchronous)
- Versioned independently — consumers pin `SchedulingKernelV1`, `V2`, etc.

---

### Contract 4: AuditUnit → BookingUnit (Audit Logging)

**Interface** (owned by AuditUnit, versioned as `AuditServiceV1`):

```typescript
// AuditServiceV1.ts
interface AuditServiceV1 {
  logEvent(event: AuditEvent): Promise<void>;
}

type AuditEvent =
  | { eventType: 'BookingCreated'; bookingId: string; roomId: string; userId: string; startTime: Date; endTime: Date; idempotencyKey: string }
  | { eventType: 'BookingCancelled'; bookingId: string; roomId: string; userId: string; startTime: Date; endTime: Date; cancelledBy: string; reason?: string };
```

**Contract Rules**:
- Called **within same DB transaction** as booking create/cancel (strong consistency)
- `eventType` field added for programmatic discrimination (resolved from follow-up)
- Minimal envelope — no timestamp/metadata in contract (persistence layer adds audit_id, timestamp)
- Errors as RFC 7807 Problem Details; failure rolls back booking transaction

---

### Contract 5: AuthUnit → RoomUnit (Admin Token Validation)

**Interface** (same `AuthServiceV1` as Contract 1):

```typescript
// Reuses AuthServiceV1.validateToken
// RoomUnit calls only for admin write endpoints (POST/PUT/DELETE /rooms)
```

**Contract Rules**:
- Only invoked for admin operations
- Returns 403 if role !== 'admin'

---

### Contract 6: AuthUnit → AuditUnit (Admin Token Validation)

**Interface** (same `AuthServiceV1` as Contract 1):

```typescript
// Reuses AuthServiceV1.validateToken
// AuditUnit calls only for admin audit query (GET /audit)
```

**Contract Rules**:
- Only invoked for admin operations
- Returns 403 if role !== 'admin'

---

### Contract 7: Public/External API (OpenAPI 3.1)

**Base URL**: `https://api.example.com/v1` (URL versioning)

**Authentication**: Bearer JWT (`Authorization: Bearer <token>`)

**Rate Limit Headers** (on booking endpoints):
- `X-RateLimit-Limit: 10`
- `X-RateLimit-Remaining: <remaining>`
- `X-RateLimit-Reset: <unix-timestamp>`

**Error Format** (RFC 7807 Problem Details):
```yaml
type: object
properties:
  type:
    type: string
    format: uri
    example: "https://api.example.com/errors/overlap"
  title:
    type: string
    example: "Booking Overlap"
  status:
    type: integer
    example: 409
  detail:
    type: string
    example: "Room conference-a already booked for 2026-12-10T10:00:00Z to 2026-12-10T11:00:00Z"
  instance:
    type: string
    format: uri
    example: "/v1/bookings"
```

---

#### OpenAPI Specification (YAML)

```yaml
openapi: 3.1.0
info:
  title: Meeting Room Booking API
  version: 1.0.0
  description: Self-service meeting room booking for employees
servers:
  - url: https://api.example.com/v1
    description: Production server
  - url: https://staging-api.example.com/v1
    description: Staging server

components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
      bearerFormat: JWT
  schemas:
    # --- Auth ---
    LoginRequest:
      type: object
      required: [employeeId, password]
      properties:
        employeeId:
          type: string
          example: "emp-123"
        password:
          type: string
          format: password
    LoginResponse:
      type: object
      required: [accessToken, refreshToken, user]
      properties:
        accessToken:
          type: string
          example: "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
        refreshToken:
          type: string
          example: "dGhpcyBpcyBhIHJlZnJlc2ggdG9rZW4..."
        user:
          $ref: '#/components/schemas/User'
    RefreshRequest:
      type: object
      required: [refreshToken]
      properties:
        refreshToken:
          type: string
    User:
      type: object
      required: [employeeId, displayName, role]
      properties:
        employeeId:
          type: string
        displayName:
          type: string
        role:
          type: string
          enum: [employee, admin]

    # --- Rooms ---
    Room:
      type: object
      required: [roomId, name, capacity, location, status]
      properties:
        roomId:
          type: string
        name:
          type: string
        capacity:
          type: integer
          minimum: 1
        location:
          type: string
        status:
          type: string
          enum: [active, deactivated]
    RoomCreateRequest:
      type: object
      required: [name, capacity, location]
      properties:
        name:
          type: string
        capacity:
          type: integer
          minimum: 1
        location:
          type: string
    RoomUpdateRequest:
      type: object
      properties:
        name:
          type: string
        capacity:
          type: integer
          minimum: 1
        location:
          type: string
        status:
          type: string
          enum: [active, deactivated]

    # --- Availability ---
    AvailabilityQuery:
      type: object
      required: [start, end]
      properties:
        start:
          type: string
          format: date-time
          example: "2026-12-10T10:00:00Z"
        end:
          type: string
          format: date-time
          example: "2026-12-10T11:00:00Z"
    RoomAvailabilityResponse:
      type: object
      required: [roomId, available]
      properties:
        roomId:
          type: string
        available:
          type: boolean
        room:
          $ref: '#/components/schemas/Room'
        conflictingBooking:
          $ref: '#/components/schemas/Conflict'
    Conflict:
      type: object
      required: [bookingId, roomId, startTime, endTime]
      properties:
        bookingId:
          type: string
        roomId:
          type: string
        startTime:
          type: string
          format: date-time
        endTime:
          type: string
          format: date-time

    # --- Bookings ---
    BookingCreateRequest:
      type: object
      required: [roomId, startTime, endTime]
      properties:
        roomId:
          type: string
        startTime:
          type: string
          format: date-time
        endTime:
          type: string
          format: date-time
    BookingResponse:
      type: object
      required: [bookingId, roomId, userId, startTime, endTime, status, createdAt]
      properties:
        bookingId:
          type: string
        roomId:
          type: string
        userId:
          type: string
        startTime:
          type: string
          format: date-time
        endTime:
          type: string
          format: date-time
        status:
          type: string
          enum: [confirmed, cancelled]
        idempotencyKey:
          type: string
        createdAt:
          type: string
          format: date-time
    BookingListResponse:
      type: object
      required: [bookings, pagination]
      properties:
        bookings:
          type: array
          items:
            $ref: '#/components/schemas/BookingResponse'
        pagination:
          $ref: '#/components/schemas/Pagination'
    Pagination:
      type: object
      required: [page, pageSize, total]
      properties:
        page:
          type: integer
        pageSize:
          type: integer
        total:
          type: integer

    # --- Config ---
    BusinessHoursConfig:
      type: object
      required: [days, startTime, endTime, timezone]
      properties:
        days:
          type: array
          items:
            type: string
            enum: [monday, tuesday, wednesday, thursday, friday, saturday, sunday]
          example: [monday, tuesday, wednesday, thursday, friday]
        startTime:
          type: string
          pattern: '^([01]\d|2[0-3]):([0-5]\d)$'
          example: "08:00"
        endTime:
          type: string
          pattern: '^([01]\d|2[0-3]):([0-5]\d)$'
          example: "18:00"
        timezone:
          type: string
          example: "America/New_York"
    BusinessHoursConfigRequest:
      type: object
      required: [days, startTime, endTime, timezone]
      properties:
        days:
          type: array
          items:
            type: string
            enum: [monday, tuesday, wednesday, thursday, friday, saturday, sunday]
        startTime:
          type: string
          pattern: '^([01]\d|2[0-3]):([0-5]\d)$'
        endTime:
          type: string
          pattern: '^([01]\d|2[0-3]):([0-5]\d)$'
        timezone:
          type: string
    HolidayListResponse:
      type: object
      required: [holidays]
      properties:
        holidays:
          type: array
          items:
            type: object
            required: [date, name]
            properties:
              date:
                type: string
                format: date
              name:
                type: string
    RateLimitConfig:
      type: object
      required: [requestsPerMinute, windowSeconds]
      properties:
        requestsPerMinute:
          type: integer
          example: 10
        windowSeconds:
          type: integer
          example: 60

    # --- Audit ---
    AuditLogEntry:
      type: object
      required: [auditId, userId, action, roomId, startTime, endTime, timestamp]
      properties:
        auditId:
          type: string
        userId:
          type: string
        action:
          type: string
          enum: [BookingCreated, BookingCancelled]
        roomId:
          type: string
        startTime:
          type: string
          format: date-time
        endTime:
          type: string
          format: date-time
        timestamp:
          type: string
          format: date-time
    AuditLogResponse:
      type: object
      required: [entries, pagination]
      properties:
        entries:
          type: array
          items:
            $ref: '#/components/schemas/AuditLogEntry'
        pagination:
          $ref: '#/components/schemas/Pagination'

    # --- Errors (RFC 7807) ---
    ProblemDetails:
      type: object
      required: [type, title, status, detail, instance]
      properties:
        type:
          type: string
          format: uri
        title:
          type: string
        status:
          type: integer
        detail:
          type: string
        instance:
          type: string
          format: uri

  parameters:
    IdempotencyKey:
      name: Idempotency-Key
      in: header
      description: Client-generated idempotency key for booking creation
      required: true
      schema:
        type: string
        format: uuid
      example: "550e8400-e29b-41d4-a716-446655440000"

  responses:
    Unauthorized:
      description: Invalid or missing token
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ProblemDetails'
          example:
            type: "https://api.example.com/errors/unauthorized"
            title: "Unauthorized"
            status: 401
            detail: "Invalid or expired token"
            instance: "/v1/bookings"
    Forbidden:
      description: Insufficient permissions
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ProblemDetails'
          example:
            type: "https://api.example.com/errors/forbidden"
            title: "Forbidden"
            status: 403
            detail: "Admin access required"
            instance: "/v1/rooms"
    Conflict:
      description: Booking overlap
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ProblemDetails'
          example:
            type: "https://api.example.com/errors/overlap"
            title: "Booking Overlap"
            status: 409
            detail: "Room conference-a already booked for 2026-12-10T10:00:00Z to 2026-12-10T11:00:00Z"
            instance: "/v1/bookings"
    TooManyRequests:
      description: Rate limit exceeded
      headers:
        X-RateLimit-Limit:
          schema:
            type: integer
        X-RateLimit-Remaining:
          schema:
            type: integer
        X-RateLimit-Reset:
          schema:
            type: integer
      content:
        application/json:
          schema:
            $ref: '#/components/schemas/ProblemDetails'
          example:
            type: "https://api.example.com/errors/rate-limit"
            title: "Too Many Requests"
            status: 429
            detail: "Rate limit exceeded. Try again later."
            instance: "/v1/bookings"

paths:
  /auth/login:
    post:
      summary: Employee/Admin login
      operationId: login
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/LoginRequest'
      responses:
        '200':
          description: Login successful
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/LoginResponse'
        '401':
          $ref: '#/components/responses/Unauthorized'

  /auth/refresh:
    post:
      summary: Refresh access token
      operationId: refreshToken
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RefreshRequest'
      responses:
        '200':
          description: Token refreshed
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/LoginResponse'
        '401':
          $ref: '#/components/responses/Unauthorized'

  /rooms:
    get:
      summary: List all active rooms
      operationId: listRooms
      security:
        - bearerAuth: []
      responses:
        '200':
          description: List of rooms
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/Room'
        '401':
          $ref: '#/components/responses/Unauthorized'
    post:
      summary: Create room (admin)
      operationId: createRoom
      security:
        - bearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RoomCreateRequest'
      responses:
        '201':
          description: Room created
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Room'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'

  /rooms/{roomId}:
    get:
      summary: Get room details
      operationId: getRoom
      security:
        - bearerAuth: []
      parameters:
        - name: roomId
          in: path
          required: true
          schema:
            type: string
      responses:
        '200':
          description: Room details
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Room'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '404':
          description: Room not found
    put:
      summary: Update room (admin)
      operationId: updateRoom
      security:
        - bearerAuth: []
      parameters:
        - name: roomId
          in: path
          required: true
          schema:
            type: string
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/RoomUpdateRequest'
      responses:
        '200':
          description: Room updated
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/Room'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
        '404':
          description: Room not found
    delete:
      summary: Deactivate room (admin)
      operationId: deactivateRoom
      security:
        - bearerAuth: []
      parameters:
        - name: roomId
          in: path
          required: true
          schema:
            type: string
      responses:
        '204':
          description: Room deactivated
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
        '404':
          description: Room not found
        '409':
          description: Room has active/future bookings

  /rooms/availability:
    get:
      summary: Query room availability for time range
      operationId: getAvailability
      security:
        - bearerAuth: []
      parameters:
        - name: start
          in: query
          required: true
          schema:
            type: string
            format: date-time
        - name: end
          in: query
          required: true
          schema:
            type: string
            format: date-time
      responses:
        '200':
          description: Availability results
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/RoomAvailabilityResponse'
        '400':
          description: Invalid time range or outside business hours
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ProblemDetails'
        '401':
          $ref: '#/components/responses/Unauthorized'

  /bookings:
    post:
      summary: Create booking
      operationId: createBooking
      security:
        - bearerAuth: []
      parameters:
        - $ref: '#/components/parameters/IdempotencyKey'
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/BookingCreateRequest'
      responses:
        '201':
          description: Booking created
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/BookingResponse'
        '400':
          description: Invalid request (time range, business hours)
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ProblemDetails'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '409':
          $ref: '#/components/responses/Conflict'
        '429':
          $ref: '#/components/responses/TooManyRequests'
    get:
      summary: List bookings (my bookings or all for admin)
      operationId: listBookings
      security:
        - bearerAuth: []
      parameters:
        - name: page
          in: query
          schema:
            type: integer
            default: 1
        - name: pageSize
          in: query
          schema:
            type: integer
            default: 20
      responses:
        '200':
          description: Paginated bookings
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/BookingListResponse'
        '401':
          $ref: '#/components/responses/Unauthorized'

  /bookings/{bookingId}:
    get:
      summary: Get booking details
      operationId: getBooking
      security:
        - bearerAuth: []
      parameters:
        - name: bookingId
          in: path
          required: true
          schema:
            type: string
      responses:
        '200':
          description: Booking details
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/BookingResponse'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
        '404':
          description: Booking not found
    delete:
      summary: Cancel booking
      operationId: cancelBooking
      security:
        - bearerAuth: []
      parameters:
        - name: bookingId
          in: path
          required: true
          schema:
            type: string
      responses:
        '204':
          description: Booking cancelled
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'
        '404':
          description: Booking not found
        '409':
          description: Cannot cancel (meeting already started)

  /config/business-hours:
    get:
      summary: Get business hours configuration
      operationId: getBusinessHours
      security:
        - bearerAuth: []
      responses:
        '200':
          description: Business hours config
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/BusinessHoursConfig'
        '401':
          $ref: '#/components/responses/Unauthorized'
    put:
      summary: Update business hours (admin)
      operationId: updateBusinessHours
      security:
        - bearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/BusinessHoursConfigRequest'
      responses:
        '200':
          description: Business hours updated
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/BusinessHoursConfig'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'

  /config/business-hours/holidays:
    get:
      summary: Get holiday calendar
      operationId: getHolidays
      security:
        - bearerAuth: []
      responses:
        '200':
          description: Holiday list
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/HolidayListResponse'
        '401':
          $ref: '#/components/responses/Unauthorized'

  /config/rate-limit:
    get:
      summary: Get rate limit configuration
      operationId: getRateLimit
      security:
        - bearerAuth: []
      responses:
        '200':
          description: Rate limit config
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/RateLimitConfig'
        '401':
          $ref: '#/components/responses/Unauthorized'

  /audit:
    get:
      summary: Get audit log (admin)
      operationId: getAuditLog
      security:
        - bearerAuth: []
      parameters:
        - name: page
          in: query
          schema:
            type: integer
            default: 1
        - name: pageSize
          in: query
          schema:
            type: integer
            default: 50
        - name: action
          in: query
          schema:
            type: string
            enum: [BookingCreated, BookingCancelled]
        - name: userId
          in: query
          schema:
            type: string
        - name: roomId
          in: query
          schema:
            type: string
        - name: startDate
          in: query
          schema:
            type: string
            format: date
        - name: endDate
          in: query
          schema:
            type: string
            format: date
      responses:
        '200':
          description: Paginated audit log
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/AuditLogResponse'
        '401':
          $ref: '#/components/responses/Unauthorized'
        '403':
          $ref: '#/components/responses/Forbidden'

security:
  - bearerAuth: []
```

---

## Contract Ownership Rules

| Contract | Owner Unit | Breaking Change Process | Additive Change Safety |
|----------|------------|-------------------------|------------------------|
| AuthService (V1, V2...) | AuthUnit | New interface version (e.g., `AuthServiceV2`); old version deprecated over 2 releases | Consumers ignore unknown fields in response; new optional fields safe |
| RoomService (V1, V2...) | RoomUnit | New interface version; coordinated PR for consumers | Same |
| SchedulingKernel (semantic versions) | SchedulingUnit | Major version bump for breaking changes; consumers pin major version | New functions added; existing signatures unchanged |
| AuditService (V1, V2...) | AuditUnit | New interface version; event types only added, never removed | New event types added; existing events never change shape |
| Public API (`/v1/`, `/v2/`) | Each unit owns its endpoints | New URL version (`/v2/`); `/v1/` maintained 12 months | New optional fields in responses; new optional query params; new endpoints in new version |

**Additive Change Rule**: Consumers MUST ignore unknown fields in responses. Producers MUST NOT require unknown fields in requests.

---

## Open Questions (Resolved)

| # | Question | Resolution |
|---|----------|------------|
| 1 | AuditEvent envelope discrimination | Added `eventType` field to each event payload |
| 2 | DB independence vs PG exclusion constraint | Contract abstracts DB; implementation uses PG constraint internally |
| 3 | Semantic versioning in monolith | Interface versions in code (`AuthServiceV1`, `AuthServiceV2`); single deployable |
| 4 | Rate limiting in OpenAPI | Response headers only (`X-RateLimit-*`); no spec extension |
| 5 | Holiday calendar operations | ConfigComponent owns it (admin CRUD, domain reads); same as business hours |

---

## Completion

:handshake: **Contract Design complete**

**Summary**: 7 contracts defined (6 inter-unit + 1 public API), all with formal specs. Inter-unit contracts use in-process sync calls with interface versioning in code. Public API uses OpenAPI 3.1 with URL versioning, Bearer JWT auth, RFC 7807 errors, and standard rate limit headers.

**Review path**: `aidlc/spaces/default/intents/261210-meeting-room-booking/inception/contract-design/`

**Next stage**: Delivery Planning (inception phase)

---

**Structured approval question**:

**Approve** — Continue to Delivery Planning
**Request Changes** — What should change?