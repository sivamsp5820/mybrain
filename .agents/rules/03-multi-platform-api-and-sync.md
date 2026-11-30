---
trigger: always_on
description: "API-first contract parity between MyBrain Web and Android, monorepo package boundaries, unified design tokens, and offline sync rules."
---

# Multi-Platform Architecture, API Contracts & Sync Rules

Distilled from `multi-platform-apps-multi-platform`, `api-designer`, `api-design-principles`, `monorepo-navigator`, `monorepo-architect`, and `ui-design-system`.

## 1. Contract-First Web + Android Parity
- **Single Source of Truth**: Define resource models, endpoints, WebSocket events, and validation rules in an **OpenAPI 3.1** specification (or shared typed contract package) *before* implementing Web and Android consumers in parallel.
- **Consistent Wire Format**: Pick one JSON casing convention across the API (typically `camelCase` or `snake_case`) and apply it consistently across backend DTOs, Web TypeScript types, and Android Kotlin `@SerialName` / TypeScript models.
- **RFC 7807 Errors**: Return machine-parseable `application/problem+json` error payloads (`type`, `title`, `status`, `detail`, `errors[]`) so both Web and Android clients map validation and network errors uniformly.
- **Pagination & Versioning**: Paginate every collection endpoint (prefer cursor-based pagination for mobile feeds/sync); version APIs explicitly (`/v1/...`) and preserve backward compatibility for older Android app builds already in users' hands.

## 2. Monorepo & Workspace Boundaries
When structuring Web, Android, Backend, and Shared packages in one repository:
- **Clear Directory Ownership**: Separate platform apps cleanly (e.g., `apps/web`, `apps/android`, `apps/api` or `web/`, `android/`, `server/`) and keep cross-platform specs/contracts/tokens in `packages/` or `shared/`.
- **Pure Shared Contracts**: Keep shared schema/type/token packages free of Node-only or browser-only runtime dependencies so every target builds cleanly and independently.
- **Scoped Commands**: Run targeted workspace/module builds and tests (`--filter`, module Gradle tasks) rather than rebuilding unrelated targets unnecessarily.

## 3. Unified Design Tokens & UX Parity
- **Canonical Tokens**: Maintain shared color, typography, spacing (8pt grid), radius, and semantic state tokens (`ui-design-system`) mapped cleanly to Web CSS/Tailwind variables and Android Material 3 `ColorScheme` / `Typography` / `Shapes`.
- **Feature & State Parity**: Every interactive screen on both Web and Android MUST handle all required states explicitly: `loading`, `empty`, `populated`, `error` (with retry), `offline/stale`, `submitting/busy`, and `permission`.

## 4. Offline Resilience & Sync Discipline
- **Idempotent Writes**: Support client-generated UUIDs or `Idempotency-Key` headers on create/sync mutations so mobile retries after flaky cellular drops never duplicate records.
- **Conflict & Sync Strategy**: Explicitly specify sync behavior (timestamps/version vectors/last-write-wins or conflict UI) and optimistic UI rollback paths before implementing offline storage on Web (IndexedDB/SW) or Android (Room/DataStore).
