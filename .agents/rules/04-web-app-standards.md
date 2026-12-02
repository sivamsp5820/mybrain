---
trigger: model_decision
description: "Apply when designing, building, styling, auditing, or reviewing MyBrain Web App UI, TypeScript, React/Next.js, Tailwind, accessibility, or web security."
---

# Web App Standards (TypeScript, React / Next.js & Gemini Frontend Design)

Distilled from `gemini-frontend-design`, `frontend-design-direction`, `frontend-a11y`, `frontend-patterns`, `react-patterns`, `react-performance`, `typescript-patterns`, `accessibility`, `nextjs-developer`, `nextjs-app-router-patterns`, `react-expert`, `typescript-pro`, `tailwind-design-system`, `frontend-security-coder`, and `a11y-audit`.

## 1. TypeScript Discipline
- Enable `"strict": true`, `"noUncheckedIndexedAccess": true`, and `"isolatedModules": true`.
- Never use unverified `any` or unsafe `as` casts; model state machines with discriminated unions + exhaustive `never` checks, and validate external payloads at runtime.
- Prefer `as const` objects over TypeScript `enum`; keep `type` imports explicit (`import type`).

## 2. React & Next.js Architecture
- **App Router & RSC First**: Use `app/` router conventions; keep components Server Components by default and push `'use client'` to the smallest interactive leaf boundary.
- **Explicit Boundaries & Caching**: Provide `loading.tsx`, `error.tsx`, and React Error Boundaries on async segments; configure explicit `cache` / `next.revalidate` policies.
- **State & Effects Hygiene**: Clean up subscriptions/event listeners/timers in `useEffect`; never use array indexes as `key` on dynamic lists; avoid creating inline callbacks/objects inside hot lists passed to `memo` children.
- **Server-Side Secrets**: Never expose secret environment variables (`NEXT_PUBLIC_*` is strictly public) or direct database credentials to client bundles.

## 3. Gemini Frontend Design & App UI Discipline
- **Open Into Live Workspace (`gemini-frontend-design`)**: MyBrain's web app is a daily productivity tool — open directly into the live Today Hub / workspace rather than pushing controls behind a marketing hero banner. (For any separate marketing/landing page, avoid generic `50/50` hero splits, bleed cleanly to `y = 0`, and cap hero copy at `<= 25` words with one primary CTA.)
- **Intentional Palette & Typography**: Explore distinct, high-contrast palettes beyond generic warm-beige/terracotta or dark slate-neon defaults. Use `<= 2` font families (`font-variant-numeric: tabular-nums` for countdowns/timers/counts instead of a 3rd monospace font), `<= 3` body font-size scale steps (`4` max for dense dashboards/agenda views), zero `< 13px` text above the fold, consistent body copy sizing, and sentence-case UI labels.
- **Zero Decorative Clutter**: Start sections directly with `<h1>`/`<h2>` — no `.eyebrow`/`.kicker` labels, decorative non-interactive chips/badges, `01`/`02` numbering on non-sequential content, synthetic `"LIVE"`/`"SCROLL"` cues, button walls, or nested card-in-card cages. Reserve status pills strictly for functional semantic indicators.
- **Motion & Copy**: Lead headings with user benefits, avoid em-dashes in generated UI copy, animate explicit CSS properties (`140ms–240ms`, never `transition: all`), and honor `@media (prefers-reduced-motion: reduce)`.
- **Responsive & All-State Coverage (`frontend-design-direction`)**: Verify `320px–390px` mobile web through `1440px+` desktop with zero horizontal overflow. Every interactive surface must implement real `loading`, `empty`, `error` (recovery path), `partial` (stale sync), `success`, and `permission` (re-auth) states — never inert `() => {}` handlers or placeholder copy.

## 4. Web Accessibility (WCAG 2.2 AA) & Security
- **Accessibility (`frontend-a11y`, `a11y-audit`)**: Maintain `>= 4.5:1` contrast (`>= 3:1` large text/UI), `<label htmlFor>` pairing, `aria-describedby` + `role="alert"` errors, native `<button>`/`<a>` semantics, visible `:focus-visible`, modal focus restoration, `aria-live` status updates, `>= 24x24px` (`44x44px` target) touch targets, and `prefers-reduced-motion`.
- **XSS & Injection Prevention**: Never pass unsanitized user HTML (including calendar event descriptions!) to `dangerouslySetInnerHTML`; enforce strict CSP, safe URL schemes (`https:`/`http:`/`msteams:` only as allowlisted, reject `javascript:`), and CSRF/SameSite cookie protections.
- **SEO & Metadata**: Use `generateMetadata` / `metadata` exports and `next/image` (or properly sized/lazy-loaded assets) for web pages.
