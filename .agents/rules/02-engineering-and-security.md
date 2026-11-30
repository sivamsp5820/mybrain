---
trigger: always_on
description: "Security, secrets hygiene, boundary validation, parameterized queries, concurrency safety, error handling, database migrations, and Git conventions."
---

# Universal Engineering, Security & Data Rules

Distilled from `code-reviewer`, `security-review`, `senior-security`, `database-designer`, `env-secrets-manager`, `auth-implementation-patterns`, and engineering quality/security/git standards.

## 1. Security & Secrets Hygiene
- **Zero Hardcoded Secrets**: Never commit API keys, tokens, signing keystores (`*.jks`, `*.keystore`), passwords, or `.env` files. Commit `.env.example` templates with placeholder names only; verify `.gitignore` excludes secrets and build artifacts.
- **Runtime Boundary Validation**: Validate all external inputs (HTTP bodies, query params, URL/deep-link parameters, `.ics` URLs, WebSocket payloads, local DB imports) at system boundaries with strict schemas (e.g., Zod on Web/Node, `kotlinx.serialization` + explicit validators on Android).
- **Parameterized Queries Only**: Use parameterized queries or safe ORM builders (Prisma, Drizzle, SQLAlchemy, Room DAO `@Query` bind args). Never concatenate or interpolate user input into SQL or shell commands.
- **Least-Privilege Auth & Transport**: Enforce HTTPS/TLS everywhere, short-lived access tokens + secure refresh rotation, OAuth 2.0 with PKCE for public/mobile clients, RBAC/ownership checks on every endpoint, and least-privilege CORS + CSP headers.
- **Sanitized Errors & Logs**: Never leak stack traces, tokens, session cookies, or PII in API responses or logs (including browser console and Android `Logcat`).

## 2. Concurrency, Async & Resource Safety
- **Bounded I/O**: Enforce explicit timeouts, cancellation propagation, and retry/backoff policies on all HTTP calls, DB queries, and sockets.
- **No Unhandled Async**: Never leave fire-and-forget promises, background jobs, or coroutines without structured error handling and lifecycle cancellation.
- **Deterministic Cleanup**: Guarantee release of DB connections, file descriptors, streams, and listeners (`try...finally`, Kotlin `use {}`, `DisposableEffect`).
- **Bounded Memory**: Cap all in-memory caches and queues with size limits / LRU / TTL eviction.

## 3. Exception Handling & Domain Arithmetic
- **No Swallowed Errors**: No empty `catch` blocks. Catch specific error types and preserve `cause` when wrapping/re-throwing.
- **Expected vs Exceptional Flow**: Return typed `Result` / discriminated unions / sealed states for expected domain failures (validation, not found, offline) instead of throwing exceptions for control flow.
- **Exact Money/Precision Math**: Never use binary floating point (`float`/`double`/JS `number` decimals) for currency or exact measurements; use integer minor units or fixed-decimal types (`BigDecimal` / decimal strings).

## 4. Database & Migration Discipline
- **No N+1 Queries**: Use joins, batch loading, or DataLoaders; enforce pagination on all list queries and collection endpoints.
- **Expand-Contract Migrations**: Design schema migrations to be zero-downtime and backward-compatible across deployed Web and older Android app versions (expand -> backfill -> transition -> contract).
- **Indexes & Constraints**: Define foreign keys, unique constraints, and indexes matching hot query patterns (`database-designer`).

## 5. Git & Living Documentation
- **Conventional Commits**: Format commit messages as `<type>(<scope>): <description>` (`feat`, `fix`, `docs`, `refactor`, `test`, `chore`, `ci`), e.g. `feat(android): add offline note sync worker`.
- **Keep Docs Current**: Update architecture docs, API specs, and `.env.example` whenever interfaces or setup requirements change.
