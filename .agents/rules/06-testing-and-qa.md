---
trigger: model_decision
description: "Apply when writing, running, or auditing unit/integration tests, Playwright E2E tests, Web Design QA screenshots, API contract tests, or ARTEMIS Android verification."
---

# Testing, Visual QA & ARTEMIS Mobile Verification Rules

Distilled from `pw`, `e2e-testing`, `webapp-testing`, `ui-qa`, `design-qa`, `ui-visual-validator`, `frontend-design-direction`, `react-testing`, `kotlin-testing`, `api-test-suite-builder`, `tdd-guide`, `verification-loop`, `verifier`, and the globally configured **ARTEMIS** mobile testing MCP.

## 1. Web App Testing (`pw`, `webapp-testing`, `senior-qa`)
- **Playwright Golden Rules**:
  - Prioritize accessible locators: `getByRole()` -> `getByLabel()` -> `getByText()` -> `getByPlaceholder()` -> `getByTestId()`; use CSS/XPath only as a last resort.
  - **Zero `page.waitForTimeout()`**: Use web-first auto-retrying assertions (`expect(locator).toBeVisible()`, `expect(locator).toHaveText(...)`).
  - Isolate every test completely (fresh state/fixtures, `baseURL` from config, retries `2` in CI / `0` locally, traces `'on-first-retry'`).
  - Mock **external third-party** services only (Microsoft Graph / Google Calendar OAuth, external ICS hosts); never mock your own backend in E2E tests.
- **Design & Visual QA (`design-qa`, `ui-visual-validator`, `gemini-frontend-design`)**:
  - Inspect rendered screenshots across **desktop (opening viewport + scrolled below-the-fold)** and **mobile (`320x844` / `390x844`)** viewports, checking contrast, focus rings, reflow, empty/loading/error/partial states, and zero console errors.

## 2. API & Shared Contract Testing (`api-test-suite-builder`)
- Verify all REST/GraphQL/WebSocket endpoints against the OpenAPI 3.1 contract: happy paths, auth/RBAC denials (401/403), schema validation failures (400/422 RFC 7807), pagination boundaries, and idempotency/concurrency edge cases.

## 3. Android Testing & ARTEMIS Device Verification
- **Layered Android Test Pyramid**:
  - Fast JVM unit tests (`JUnit 5` + coroutine `runTest` + `Turbine` for `Flow`/`ViewModel`, or `Jest`/`flutter test`) covering business logic, offline sync, and error states.
  - Static checks (`ktlint`, `detekt`, Android Lint, or `tsc --noEmit` / `flutter analyze`) passing with zero errors.
  - Instrumented / UI tests (`Compose UI Test` / `Espresso` / `UIAutomator`) verified on real hardware or emulator.
- **ARTEMIS Live Exploration & Verification (`artemis` MCP)**:
  - **Check Environment First**: Run `adb devices -l` before device actions. If multiple devices/emulators are attached and target is ambiguous, **ask the user** which `device_serial` to use. If ARTEMIS errors or finds no device, call `mobile_diagnose` first (or `uv run --project /home/sivamsp/tools/artemis artemis doctor`).
  - **Explore Before Authoring**: Inspect live Android screens and UI hierarchies with `mobile_get_device_state` and `mobile_run_task` **before** writing UI test selectors — never guess resource IDs or screen transitions.
  - **Flash vs. Pro Routing**: Use **ARTEMIS Flash** (`explorer_mode="flash"`) for quick smoke checks and direct navigation; use **ARTEMIS Pro** (`explorer_mode="pro"`, `verification_level="checkpoints"|"strict"`) for multi-step flows, regression assertions, and trace/log diagnostics (`mobile_inspect_trace`).
  - **Dynamic-First Locators**: Author deterministic mobile tests using resource IDs, accessibility content descriptions, and text labels first; use absolute coordinates only as a `try/catch` fallback.
  - **Logcat & Device Diagnostics**: Capture device failures with `adb -s <serial> logcat -d -t 200` alongside UI traces rather than guessing causes.
