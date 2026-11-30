# AGENTS.md — MyBrain Dual-Platform (Web App + Android App)

Cross-tool instructions for agents operating in `/home/sivamsp/Projects/mybrain`.

## Project Target
This repository builds **MyBrain** across **both Web and Android**:
- **Web App**: Modern TypeScript/React/Next.js frontend + API/backend services.
- **Android App**: Native Android (Kotlin + Jetpack Compose + Material 3) or approved cross-platform runtime, sharing API contracts and domain models with Web.

## Authoritative Rules & Skills
- Primary Antigravity protocol: [GEMINI.md](file:///home/sivamsp/Projects/mybrain/GEMINI.md)
- Modular domain rules: `.agents/rules/*.md`
- Workspace-curated skills: `.agents/skills/*/SKILL.md` (manifest: `.agents/skills.json`)

## Non-Negotiable Principles
1. **Skill-First Gate**: Check `.agents/skills/` before planning, coding, debugging, or reviewing.
2. **Contract-First Parity**: Define OpenAPI / typed schemas and error contracts before parallel Web & Android work.
3. **No Hallucinated APIs or Silent Assumptions**: Verify versions/exports (`strict-api`); stop and ask on breaking schema/API/auth changes or >30% ambiguity.
4. **Surgical & Verified**: Follow Red-Green-Refactor TDD, keep diffs minimal (`karpathy-coder`), and run full typechecks, tests, Web visual/Playwright checks, and Android/ARTEMIS verification before claiming completion.
