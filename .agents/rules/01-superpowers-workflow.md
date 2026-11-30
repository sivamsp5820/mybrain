---
trigger: always_on
description: "Superpowers skill gate, brainstorming/spec-first planning, Karpathy surgical discipline, strict API verification, TDD, debugging, and bounded autonomy."
---

# Superpowers, Craft & Bounded Autonomy Rules

Distilled from `using-superpowers`, `brainstorming`, `writing-plans`, `executing-plans`, `test-driven-development`, `systematic-debugging`, `verification-before-completion`, `spec-driven-workflow`, `karpathy-coder`, `zero-hallucination-coder`, and `strict-api`.

## 1. Mandatory Skill Invocation Gate
- **1% Rule**: If there is even a 1% chance a skill in `.agents/skills/` applies, read its `SKILL.md` **before** clarifying questions, codebase exploration, or edits.
- **Announcement**: State `Using [skill-name] to [purpose]` and follow its workflow.
- **Process Over Domain**: Invoke process skills (`brainstorming`, `spec-driven-workflow`, `writing-plans`, `systematic-debugging`, `test-driven-development`) before domain skills (`nextjs-developer`, `kotlin-specialist`, `mobile-developer`, `gemini-frontend-design`, etc.).

## 2. Think, Spec & Brainstorm Before Coding
- **Brainstorming Gate**: For any new feature, architecture choice, or UI flow, explore alternatives and get design approval before scaffolding or writing product code (`docs/superpowers/specs/` or project plan).
- **Spec-Driven Contracts**: Define functional requirements, acceptance criteria (Given/When/Then), edge cases, API contracts, and explicit Out-of-Scope boundaries before coding.
- **Explicit Assumptions**: Surface unknowns and platform choices (e.g., Web stack, Android native Kotlin vs RN/Flutter, sync strategy) instead of silently guessing.

## 3. Simplicity, Surgical Diffs & Strict API Discipline
- **YAGNI Ladder (`karpathy-coder`, `zero-hallucination-coder`)**: Reuse stdlib, native platform APIs, and confirmed installed dependencies before adding abstractions or new packages.
- **Strict API (`strict-api`)**: Never invent methods, imports, flags, or SDK behaviors. Verify package versions and actual exports first; tag unconfirmed assumptions clearly rather than guessing.
- **Surgical Changes**: Touch only files and lines required by the task. No drive-by refactors, speculative configurability, or `// TODO` stubs left behind in production code.

## 4. Execution, TDD & Debugging Loop
- **Red-Green-Refactor (`test-driven-development`, `tdd-workflow`)**: Write failing automated tests first, confirm they fail for the expected reason, implement minimal passing code, then refactor safely.
- **Systematic Debugging (`systematic-debugging`)**: Reproduce with a test or log trace, isolate root cause, fix minimally, and verify — never guess-and-patch symptoms.
- **Plan Execution (`writing-plans`, `iterative-plan-executor`, `continuous-loop-coder`)**: Track multi-phase plans in `PROJECT_PLAN.md` (`[ ]`, `[/]`, `[x]`); self-heal build/lint/test failures in-place before marking any task `[x]`.
- **Verification Before Completion (`verification-before-completion`, `verification-loop`)**: Never report "done" or "passing" without running fresh verification commands in the current turn and inspecting full output.

## 5. Bounded Autonomy & Escalation Checkpoints
Proceed autonomously when requirements and tests are clear. **STOP and ask** (with concrete options + a recommendation) when encountering:
- Ambiguity > 30% on product behavior or platform architecture.
- Breaking changes to shared Web/Android API contracts or persisted schemas.
- Destructive database migrations on existing tables/data.
- Authentication, authorization, encryption, or PII handling changes.
- Physical hardware/device interactions requiring manual user action or ambiguous multi-device selection.
