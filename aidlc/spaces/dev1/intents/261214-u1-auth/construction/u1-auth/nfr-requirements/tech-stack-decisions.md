# Tech Stack Decisions — u1-auth (AuthUnit)

> **Stage**: NFR Requirements (Construction)
> **Unit**: u1-auth (AuthUnit)
> **Kind**: service
> **Derived from**: NFR Requirements Questions answers + Functional Spec + Rules + Requirements + Contract Summary

---

## Technology Selections

### TS1.1 — Language & Runtime
| Decision | Choice | Rationale |
|----------|--------|-----------|
| **Language** | TypeScript | Team familiarity, type safety for JWT claims, contract interfaces |
| **Runtime** | Node.js 20 LTS | LTS, native crypto (Web Crypto API), good bcrypt support |
| **Package Manager** | npm | Standard, lockfile integrity |

### TS1.2 — Framework
| Decision | Choice | Rationale |
|----------|--------|-----------|
| **Web Framework** | Fastify | High performance, low overhead, TypeScript native, plugin ecosystem |
| **Validation** | Zod | Schema validation, TypeScript inference, JWT payload validation |
| **Dependency Injection** | None (manual) | Simple unit, no complex DI needed |

### TS1.3 — Database
| Decision | Choice | Rationale |
|----------|--------|-----------|
| **Database** | PostgreSQL 16 | Q5 answer — relational, ACID, matches monolith; managed service (RDS/Cloud SQL) |
| **Driver** | `pg` (node-postgres) | Mature, TypeScript types, connection pooling built-in |
| **Migration Tool** | `node-pg-migrate` | TypeScript migrations, reversible, CI-friendly |
| **Connection Pool** | `pg.Pool` (10 connections pilot) | Built-in, configurable, metrics via `pool.totalCount` / `pool.idleCount` |

### TS1.4 — Authentication Libraries
| Decision | Choice | Rationale |
|----------|--------|-----------|
| **JWT** | `jose` (v5+) | Web Crypto API, no native deps, HS256, JWK support, active maintenance |
| **Password Hashing** | `bcryptjs` (pure JS) or `@node-rs/bcrypt` (native) | BR1.4 (bcrypt), cost 12; native preferred for performance |
| **Crypto** | Node.js `crypto` / Web Crypto API | HS256 signing, random secret generation |

### TS1.5 — Observability
| Decision | Choice | Rationale |
|----------|--------|-----------|
| **Metrics** | `prom-client` | Prometheus exposition, histogram support, Node.js standard |
| **Logging** | `pino` | Structured JSON, fast, child loggers, redaction support |
| **Tracing** | Not included (Q7) | Deferred; OpenTelemetry ready if needed later |

### TS1.6 — Configuration & Secrets
| Decision | Choice | Rationale |
|----------|--------|-----------|
| **Config** | Environment variables + `zod` validation | 12-factor, type-safe, fail-fast on missing/invalid |
| **Secrets** | Environment variables (JWT secret, DB password) | Injected at deploy; never in code/config files |
| **Feature Flags** | None (pilot) | Simple scope |

### TS1.7 — Testing
| Decision | Choice | Rationale |
|----------|--------|-----------|
| **Test Runner** | `vitest` | Fast, TypeScript native, Vitest UI, Vite integration |
| **Unit Tests** | `vitest` + `msw` (API mocking) | TDD for domain (team practice) |
| **Integration Tests** | `vitest` + Testcontainers (PostgreSQL) | Test-after for adapters (team practice) |
| **Coverage** | `v8` (built-in) | 80% line coverage floor (team practice) |

### TS1.8 — Development & Quality
| Decision | Choice | Rationale |
|----------|--------|-----------|
| **Linting** | `eslint` + `@typescript-eslint` | Team practice (deferred to Contract Design) |
| **Formatting** | `prettier` | Team practice |
| **Type Checking** | `tsc --noEmit` | Strict mode, CI gate |
| **Git Hooks** | `lefthook` | Pre-commit (lint, format, typecheck), pre-push (tests) |
| **CI** | GitHub Actions | Team practice (GitHub Flow) |

---

## Architecture Decisions

### ADR1 — JWT Library: `jose` over `jsonwebtoken`
- **Context**: Need HS256 signing/validation, modern crypto, TypeScript
- **Decision**: Use `jose` v5+
- **Consequences**: Web Crypto API (no native deps), smaller bundle, active maintenance; `jsonwebtoken` is legacy
- **Alternatives**: `jsonwebtoken` (deprecated crypto), `@tsndr/jose` (less mature)

### ADR2 — bcrypt: Native vs Pure JS
- **Context**: bcrypt cost 12 ~100ms; pilot 50 sessions, login burst at shift start
- **Decision**: Use `@node-rs/bcrypt` (Rust native, NAPI) for performance; fallback to `bcryptjs` if platform unsupported
- **Consequences**: 3-5x faster than pure JS; requires native build (prebuilt binaries for major platforms)
- **Alternatives**: `bcryptjs` (pure JS, slower), `argon2` (different algorithm, not BR1.4)

### ADR3 — Database: PostgreSQL with `pg` driver
- **Context**: Q5 answer; monolith uses PostgreSQL; ACID for user/refresh token
- **Decision**: `pg` driver with connection pool; no ORM (simple schema)
- **Consequences**: Manual SQL, full control, minimal overhead; migrations via `node-pg-migrate`
- **Alternatives**: Prisma (ORM, more overhead), `kysely` (query builder, good middle ground)

### ADR4 — Web Framework: Fastify
- **Context**: High-throughput token validation (500/sec), low latency target (10 ms p99)
- **Decision**: Fastify over Express
- **Consequences**: 2-3x throughput, lower latency, built-in validation, TypeScript first
- **Alternatives**: Express (larger ecosystem, slower), Hono (edge-focused), NestJS (heavy)

### ADR5 — No Distributed Tracing (Q7)
- **Context**: Q7 answer = Metrics + logs only
- **Decision**: Defer OpenTelemetry tracing to future phase
- **Consequences**: Simpler deployment, no collector; limited cross-service debugging
- **Alternatives**: Include traces now (adds complexity)

---

## Dependency Inventory (Production)

| Package | Version | License | Purpose |
|---------|---------|---------|---------|
| `fastify` | ^4.x | MIT | Web framework |
| `@fastify/rate-limit` | ^9.x | MIT | Rate limiting (config-driven) |
| `jose` | ^5.x | MIT | JWT sign/verify |
| `@node-rs/bcrypt` | ^1.x | MIT | Password hashing (native) |
| `pg` | ^8.x | MIT | PostgreSQL driver |
| `node-pg-migrate` | ^7.x | MIT | Migrations |
| `zod` | ^3.x | MIT | Schema validation |
| `prom-client` | ^15.x | MIT | Prometheus metrics |
| `pino` | ^8.x | MIT | Structured logging |
| `pino-pretty` | ^10.x | MIT | Dev log formatting |
| `dotenv` | ^16.x | BSD-3 | Env loading (dev only) |

### Dev Dependencies
| Package | Version | License | Purpose |
|---------|---------|---------|---------|
| `vitest` | ^1.x | MIT | Test runner |
| `@vitest/coverage-v8` | ^1.x | MIT | Coverage |
| `testcontainers` | ^10.x | MIT | Integration test DB |
| `msw` | ^2.x | MIT | API mocking |
| `eslint` | ^8.x | MIT | Linting |
| `@typescript-eslint/*` | ^7.x | MIT | TS linting |
| `prettier` | ^3.x | MIT | Formatting |
| `lefthook` | ^1.x | MIT | Git hooks |
| `typescript` | ^5.x | MIT | Type checking |

---

## Project Structure

```
u1-auth/
├── src/
│   ├── config/
│   │   ├── index.ts          # Zod-validated config
│   │   └── schema.ts         # Config schema
│   ├── domain/
│   │   ├── entities/
│   │   │   ├── User.ts
│   │   │   └── RefreshToken.ts
│   │   ├── services/
│   │   │   ├── AuthService.ts
│   │   │   ├── TokenService.ts
│   │   │   └── UserService.ts
│   │   ├── repositories/
│   │   │   ├── UserRepository.ts
│   │   │   └── RefreshTokenRepository.ts
│   │   └── errors/
│   │       └── AuthErrors.ts
│   ├── adapters/
│   │   ├── http/
│   │   │   ├── routes/
│   │   │   │   ├── auth.ts
│   │   │   │   └── config.ts
│   │   │   ├── schemas/
│   │   │   │   └── authSchemas.ts
│   │   │   └── middleware/
│   │   │       ├── authMiddleware.ts
│   │   │       └── rateLimitMiddleware.ts
│   │   ├── db/
│   │   │   ├── pool.ts
│   │   │   ├── queries/
│   │   │   │   ├── user.sql.ts
│   │   │   │   └── refreshToken.sql.ts
│   │   │   └── migrations/
│   │   └── observability/
│   │       ├── metrics.ts
│   │       ├── logger.ts
│   │       └── auditLogger.ts
│   ├── main.ts               # App entry point
│   └── app.ts                # Fastify setup
├── tests/
│   ├── unit/
│   │   ├── domain/
│   │   └── services/
│   ├── integration/
│   │   └── auth.test.ts
│   └── fixtures/
├── migrations/
│   ├── 001_create_users.ts
│   ├── 002_create_refresh_tokens.ts
│   └── 003_create_audit_logs.ts
├── package.json
├── tsconfig.json
├── eslint.config.js
├── prettier.config.js
├── lefthook.yml
├── vitest.config.ts
└── .env.example
```

---

## Configuration Schema

```typescript
// src/config/schema.ts
import { z } from 'zod';

export const configSchema = z.object({
  // Server
  PORT: z.coerce.number().default(3000),
  HOST: z.string().default('0.0.0.0'),
  NODE_ENV: z.enum(['development', 'test', 'production']).default('development'),

  // Database
  DATABASE_URL: z.string().url(), // postgresql://user:pass@host:5432/db
  DB_POOL_SIZE: z.coerce.number().default(10),
  DB_SSL: z.coerce.boolean().default(true),

  // JWT
  JWT_SECRET: z.string().min(32), // 256-bit base64 or hex
  JWT_ACCESS_TTL: z.string().default('15m'), // BR1.2
  JWT_REFRESH_TTL: z.string().default('7d'),
  JWT_ISSUER: z.string().default('meeting-room-booking'),
  JWT_AUDIENCE: z.string().default('meeting-room-booking-api'),

  // Bcrypt
  BCRYPT_COST: z.coerce.number().default(12), // BR1.4

  // Lockout
  LOCKOUT_MAX_ATTEMPTS: z.coerce.number().default(5), // Q6
  LOCKOUT_DURATION_MINUTES: z.coerce.number().default(15), // Q6

  // Rate Limit (default, admin can override)
  RATE_LIMIT_DEFAULT: z.coerce.number().default(10), // NFR2.3
  RATE_LIMIT_WINDOW_SECONDS: z.coerce.number().default(60),

  // Observability
  LOG_LEVEL: z.enum(['debug', 'info', 'warn', 'error']).default('info'),
  METRICS_ENABLED: z.coerce.boolean().default(true),
  AUDIT_LOG_RETENTION_DAYS: z.coerce.number().default(90), // Q4

  // Cache
  TOKEN_VALIDATION_CACHE_TTL_SECONDS: z.coerce.number().default(300), // 5 min
  USER_LOOKUP_CACHE_TTL_SECONDS: z.coerce.number().default(600), // 10 min
});

export type Config = z.infer<typeof configSchema>;
```

---

## Traceability

| Req ID | Source NFR | Status | Target Ref |
|--------|------------|--------|------------|
| TS1.1 | — | OK | Team practice (TypeScript) |
| TS1.2 | NFR1.1 (latency) | OK | Fastify for low latency |
| TS1.3 | NFR3.1, NFR3.2 | OK | Q5 (PostgreSQL), ACID |
| TS1.4 | NFR2.1, NFR2.6 | OK | BR1.1 (HS256), BR1.4 (bcrypt) |
| TS1.5 | NFR2.4 | OK | Q7 (Metrics + logs) |
| TS1.6 | NFR2.5, NFR2.6 | OK | 12-factor, secrets in env |
| TS1.7 | — | OK | Team practice (TDD domain, 80% coverage) |
| TS1.8 | — | OK | Team practice (ESLint, Prettier, GitHub Actions) |
| ADR1 | — | OK | Modern crypto, maintenance |
| ADR2 | NFR1.1 (latency) | OK | Native bcrypt for login burst |
| ADR3 | NFR3.1, NFR3.2 | OK | Q5, simple schema |
| ADR4 | NFR1.1 (latency) | OK | Fastify for 10 ms target |
| ADR5 | — | OK | Q7 (no traces) |

---

## Open Questions

- **OQ-T1**: Exact Node.js version pin (20.x LTS) — confirm in Contract Design
- **OQ-T2**: `@node-rs/bcrypt` platform support — verify prebuilt binaries for deploy target
- **OQ-T3**: Fastify plugin for rate limiting vs custom middleware — `@fastify/rate-limit` vs custom
- **OQ-T4**: Migration strategy for JWT secret rotation (Q3: 90 days) — overlapping secrets in config
- **OQ-T5**: Testcontainers vs local PostgreSQL for CI — decide in NFR Design

---

## Completion

:bar_chart: **Tech Stack Decisions Complete — u1-auth**

**Summary**: TypeScript/Node.js 20, Fastify, PostgreSQL (`pg`), `jose` (JWT), `@node-rs/bcrypt` (native), `prom-client`/`pino` (observability), `vitest` (testing), ESLint/Prettier (quality). 5 ADRs documented. Key drivers: Q1 (10 ms → Fastify), Q3 (90-day rotation → config), Q4 (90-day retention → audit), Q5 (PostgreSQL), Q6 (lockout config), Q7 (Metrics+logs), BR1.1–1.6, NFR1.1, NFR2.1–2.7.

**Review**: `aidlc/spaces/dev1/intents/261214-u1-auth/construction/u1-auth/nfr-requirements/tech-stack-decisions.md`