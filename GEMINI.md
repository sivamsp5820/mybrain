# MyBrain Workspace Rules & Dual-Platform Engineering Protocol

Welcome to **MyBrain** — a dual-platform application built for **both Web (`web`) and Android (`android`)** with shared contracts, consistent UX, and production-grade engineering discipline distilled from globally installed Antigravity skills.

---

## 1. Dual-Platform Scope & Parity Mandate

Every product capability in this repository MUST be designed **API-first and contract-first** so the **Web App** and **Android App** remain consistent in domain logic, auth, validation, and data models while honoring each platform's native UX conventions:
- **Web App**: Responsive desktop & mobile web (Next.js App Router / React / TypeScript / Tailwind), SSR/RSC where appropriate, WCAG 2.2 AA accessibility, Playwright E2E + Design QA.
- **Android App**: Native Android (Kotlin + Jetpack Compose + Material 3 + Coroutines/Flow + Room + Hilt) or cross-platform mobile (React Native / Expo or Flutter if explicitly chosen), offline-resilient, OWASP MASVS hardened, Google Play release compliant, verified on device/emulator via **ARTEMIS MCP** & ADB.
- **Shared Layer**: Canonical OpenAPI 3.1 / schema contracts, RFC 7807 error envelopes, shared domain terminology, and aligned design tokens.

---

## 2. Mandatory Superpowers & Skill Gate

1. **The 1% Rule (`using-superpowers`)**: If there is even a 1% chance a skill in `.agents/skills/` applies to your task, invoke (`read_file` its `SKILL.md`) **BEFORE** asking clarifying questions, exploring code, or writing edits. Announce: `Using [skill-name] to [purpose]`.
2. **Process Before Domain**: Always run process skills (`brainstorming`, `writing-plans`, `spec-driven-workflow`, `systematic-debugging`, `test-driven-development`, `verification-before-completion`) before implementation skills.
3. **Brainstorm & Spec First (`brainstorming`, `spec-driven-workflow`)**: Explore approaches, edge cases, and contracts across both Web and Android before writing code.
4. **Zero Hallucination (`strict-api`, `zero-hallucination-coder`, `karpathy-coder`)**: Never invent APIs, package names, or framework methods. Verify installed versions, keep changes surgical, and reject speculative over-engineering.
5. **Evidence Before Completion (`verification-before-completion`)**: Never claim done without fresh verification output (typecheck, lint, unit/E2E tests, Web visual check, Android build/ARTEMIS verification).

---

## 3. Antigravity Harness & Tool Conventions

- **Subagents**: Use `invoke_subagent` (`TypeName: 'self'` for full-capability edits/commands, `'research'` for read-only exploration).
- **Progress & Task Tracking**: Use `update_steps` / `update_focus` for live status and markdown task artifacts when executing multi-step plans (`manage_task` is strictly for background shell processes).
- **MCP Servers Configured Globally**:
  - **`artemis`**: Live Android device/emulator state (`mobile_get_device_state`), autonomous UI verification (`mobile_run_task`), diagnostics (`mobile_diagnose`), trace inspection (`mobile_inspect_trace`).
  - **`stitch`**: UI design & prototyping integration.
- **Turn Efficiency**: Batch independent reads, searches, and writes in parallel; chain dependent shell commands with `&&`.

---

## 4. Modular Workspace Rules & Skills Catalog

Detailed, always-active rulebooks live in `.agents/rules/`:
- [01-superpowers-workflow.md](file:///home/sivamsp/Projects/mybrain/.agents/rules/01-superpowers-workflow.md) — Skill gate, brainstorming, TDD, debugging, bounded autonomy, Karpathy discipline
- [02-engineering-and-security.md](file:///home/sivamsp/Projects/mybrain/.agents/rules/02-engineering-and-security.md) — Security, concurrency, error handling, database, secrets, git conventions
- [03-multi-platform-api-and-sync.md](file:///home/sivamsp/Projects/mybrain/.agents/rules/03-multi-platform-api-and-sync.md) — API-first shared contracts, monorepo boundaries, offline sync & parity
- [04-web-app-standards.md](file:///home/sivamsp/Projects/mybrain/.agents/rules/04-web-app-standards.md) — TypeScript, React/Next.js, intentional UI design, WCAG 2.2 AA, Web security
- [05-android-app-standards.md](file:///home/sivamsp/Projects/mybrain/.agents/rules/05-android-app-standards.md) — Android architecture (Kotlin/Compose & cross-platform), OWASP MASVS, Google Play rules
- [06-testing-and-qa.md](file:///home/sivamsp/Projects/mybrain/.agents/rules/06-testing-and-qa.md) — Playwright Golden Rules, Design QA, API contract tests, ARTEMIS mobile testing

Curated Web + Android skills from global installations are linked in `.agents/skills/` and registered in `.agents/skills.json`.
