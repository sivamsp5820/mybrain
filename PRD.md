# Product Requirements Document (PRD): MyBrain

## 1. Document Info & Scope Alignment

| Field | Value |
|-------|-------|
| **Product Name** | **MyBrain** |
| **Document Status** | Draft v1.0 (Ready for Founder Review) |
| **Created** | 2026-11-25 |
| **Target Platforms** | **Web App** (Desktop & Mobile Web) + **Android App** (Native Android) |
| **Product Mode** | Personal Daily Hub (Single-User Workspace, Synced Across Devices) |

### Confirmed Inputs vs. Proposed v1 Defaults
Because the user requested immediate PRD generation after confirming **`mybrain`** as a **personal daily hub** across **Web + Android**, items below distinguish confirmed intent from proposed v1 defaults:
- **Confirmed by User:** App name (`mybrain`), dual-platform delivery (Web App + Android App), personal daily hub positioning, calendar sync from Microsoft Teams, Google Meet, and other calendars, plus daily to-do management.
- **Proposed v1 Defaults (Review & Override in Section 13):**
  - **Sync Mode:** Read/aggregate external calendars in v1 (with one-click meeting join links + local RSVP/task blocking), deferring full two-way event creation/editing back to external providers to v1.1.
  - **"Other" Calendars in v1:** `.ics` / `webcal://` URL subscriptions + universal video-link extraction (Zoom, Webex, Jitsi, custom URLs) in v1; native CalDAV (Apple iCloud/Fastmail) in v1.1.
  - **Proposed Tech Stack:** Next.js App Router (TypeScript + Tailwind CSS) Web App + shared REST/OpenAPI 3.1 backend (PostgreSQL + encrypted token vault) + Native Android (Kotlin, Jetpack Compose, Material 3, Room, Hilt, WorkManager).

---

## 2. Problem Statement & Evidence Assumptions

### Problem Statement
Knowledge workers, founders, and developers frequently split their day across multiple incompatible ecosystems: corporate **Microsoft Teams / Outlook** calendars, personal or client **Google Calendar / Google Meet** accounts, external `.ics` feeds (coaching, family, community, Zoom calls), and a separate to-do app.

Checking multiple calendar apps and task lists every morning creates three recurring failures:
1. **Fragmented Context & Missed Calls:** Users miss or join meetings late because an invite arrived on a secondary Microsoft or Google account, or they lose time hunting for the Teams/Meet join URL across apps.
2. **Schedule vs. Task Disconnect:** A daily to-do list ignores how many hours are actually free between meetings, leading to overcommitted days and chronic unfinished-task guilt.
3. **Desktop–Mobile Friction:** Tasks captured on an Android phone during the day or reminders needed while away from the desk fall out of sync with the desktop workspace.

### Evidence & Validation Plan *(Unverified — User Opted to Draft Directly)*
- **Current Status:** Problem hypotheses are based on common multi-calendar + task-switching workflows rather than formal user interviews or analytics telemetry.
- **Cheapest Pre-Build Validation:** Dogfood the unified daily agenda + todo loop on your own Microsoft Teams + Google Meet accounts for 5 consecutive workdays using an early internal prototype and track missed transitions, manual app switches, and daily task completion rate.

---

## 3. Target User & Segment

### Primary Persona: Multi-Calendar Solo Operator / Developer / Consultant
- **Who:** An individual knowledge worker (initially the product owner) managing **2–5 calendar sources** (e.g., 1+ work Microsoft 365/Teams account, 1+ personal/client Google accounts, plus external feeds) alongside **5–15 daily action items**.
- **Environment:** Switches continuously between a **desktop/laptop browser (Web App)** during deep work and an **Android smartphone (Android App)** while commuting, stepping away from the desk, or checking notifications.
- **Usage Cadence:**
  - **Morning (2–3 min):** Review unified Today timeline, triage carried-over tasks, pick top daily priorities.
  - **Throughout the day:** Glance at next meeting + countdown, tap one-click **Join**, check off completed tasks, capture quick to-dos offline or online.
  - **Evening (1 min):** Review completed wins and roll remaining tasks to tomorrow or backlog.

---

## 4. Product Goals & Explicit Non-Goals

### v1 Goals
1. **Single Unified Daily View:** Display all meetings from Microsoft Teams/365, Google Meet/Calendar, and `.ics` subscriptions in one chronological timeline alongside today's to-do list on both Web and Android.
2. **Frictionless Meeting Join:** Extract and surface direct join buttons (Teams, Google Meet, Zoom, Webex, custom links) in the Web agenda, Android home widget, and Android pre-meeting notifications.
3. **Focused Daily To-Do Execution:** Provide fast task capture, priorities, morning carryover triage, recurring daily tasks, and optional time-slot placement between meetings.
4. **Offline-Resilient Cross-Device Sync:** Keep tasks and cached today/week agendas usable offline on Android (and resilient on Web), syncing cleanly without duplicate tasks or lost edits.

### Explicit Non-Goals (Out of Scope for v1)
- **Multi-Tenant Teams / Collaboration:** Shared team workspaces, delegating tasks to other users, org admin consoles, or billing/subscriptions.
- **Full Email Client or Chat Replacement:** Reading/replying to Teams chat messages, Slack, or Gmail/Outlook email threads.
- **Complex Project Management:** Gantt charts, story points, Kanban sprints, Jira/Linear bi-directional sync, or CRM pipelines.
- **Automated AI Scheduling Agents:** Autonomous AI rescheduling of external meetings with third-party attendees (manual drag/drop time-blocking only in v1).
- **iOS / Desktop Native Binaries:** Web App (responsive + PWA) and Native Android App cover all v1 targets.

---

## 5. Alternatives Considered ("Do Nothing" Baseline)

| Alternative | How Users Cope Today | Why It Falls Short for MyBrain |
|---|---|---|
| **Do Nothing (Native Apps Separately)** | Keep Outlook/Teams open for work, Google Calendar for Meet/personal, and Google Tasks / Todoist / Apple Notes for tasks. | Requires checking 3+ tabs/apps; easy to double-book across accounts; tasks have zero awareness of meeting load. |
| **Calendar Subscriptions via `.ics` Only** | Subscribe Outlook `.ics` into Google Calendar (or vice versa). | Refresh delays (often 12–24 hours in Google Calendar), broken/stripped private details, poor multi-account join UX, no unified daily task triage. |
| **Heavyweight Paid Tools (Motion / Sunsama / Morgen)** | SaaS daily planners with calendar integration. | High recurring subscription cost, inflexible opinions/AI upsells, variable Android widget/offline quality, and no personal ownership/customization of rules and integrations. |

---

## 6. Success Metrics & Measurement Plan

| Metric Type | Metric Name | v1 Target Threshold | Measurement Source |
|---|---|---|---|
| **North Star / Activation** | **Daily Hub Habit Rate** (days/week user opens `mybrain` as primary morning view and completes >= 1 task or meeting join) | **>= 5 of 7 days/week** sustained over first 4 weeks | App analytics (`daily_hub_session`, `task_completed`, `meeting_joined`) |
| **Core Value** | **Calendar Sync Freshness** (p95 time from external Teams/Google event update to visibility in `mybrain`) | **<= 60 seconds** (via webhooks/delta sync; `<= 15 min` for `.ics`) | Backend sync worker latency logs |
| **Core Value** | **One-Tap Join Coverage** (percentage of video meetings with an automatically extracted valid Join URL) | **>= 98%** across Teams, GMeet, and Zoom | Sync parser telemetry (`meeting_link_extracted` vs total events with conference keywords) |
| **Reliability (Web & Android)** | **Sync Error Rate & Crash-Free Sessions** | **< 0.5%** failed user syncs; **>= 99.5%** crash-free Android & Web sessions | Backend error logs + Play Vitals / Sentry |
| **Performance** | **Cold Launch & Time-to-Interactive** | Web LCP **< 2.0s**; Android cold start **< 1.5s** to cached Today view | Lighthouse / Web Vitals + Android Macrobenchmark / ARTEMIS |

---

## 7. Functional Requirements & User Stories

### Priority Key (RFC 2119)
- **MUST** (`P0` — Required for v1 MVP launch)
- **SHOULD** (`P1` — High value for v1 polish, launch if schedule permits)
- **MAY** (`P2` — Deferred to v1.1+)

### Epic A: Multi-Provider Calendar Sync

| ID | Requirement | Priority |
|---|---|---|
| **FR-1** | Users **MUST** be able to connect **multiple accounts** from **Microsoft 365 / Teams** (OAuth 2.0 via Microsoft Graph) and **Google Calendar / Meet** (OAuth 2.0), plus disconnect or re-authorize any account at any time. | `P0` |
| **FR-2** | Users **MUST** be able to add **other calendars** via standard **iCalendar (`.ics` / `webcal://`) subscription URLs** (covering Apple iCloud shared feeds, Zoom/external feeds, holiday calendars) with configurable refresh intervals (default 15 min). | `P0` |
| **FR-3** | The sync engine **MUST** perform incremental delta sync (Microsoft Graph `deltaLink` + webhook subscriptions; Google Calendar `syncToken` + watch channels) and normalize recurring events, all-day events, cancellations, updates, and IANA timezones accurately. | `P0` |
| **FR-4** | The event parser **MUST** extract native and embedded meeting links (`onlineMeeting.joinUrl` for Microsoft Teams, `hangoutLink` / `conferenceData` for Google Meet, plus URL patterns for Zoom, Webex, Jitsi, and custom meeting URLs in location/description) and classify provider badges (`Teams`, `Meet`, `Zoom`, `Other`). | `P0` |
| **FR-5** | Users **SHOULD** be able to toggle visibility, color labels, and notification preferences per connected calendar/sub-calendar (e.g., hide noisy holiday feeds from meeting alerts while keeping them on the day grid). | `P1` |
| **FR-6** | Two-way calendar writes (creating/rescheduling events back to Google/Microsoft) and native **CalDAV** (iCloud/Fastmail) **MAY** be added in v1.1 after read-sync reliability is proven. | `P2` |

### Epic B: Unified Today Hub & Meeting Experience

| ID | Requirement | Priority |
|---|---|---|
| **FR-7** | The home screen on both Web and Android **MUST** present a **Today Hub** combining: (a) Next-Up meeting countdown banner with one-tap **Join**, (b) Chronological day agenda highlighting **free gaps**, and (c) Today's to-do list. | `P0` |
| **FR-8** | Users **MUST** be able to switch across **Today**, **Upcoming (7-day / Week)**, and **Backlog / Inbox** views, with clear visual differentiation between external synced events and personal tasks. | `P0` |
| **FR-9** | When overlapping meetings occur across different accounts (e.g., Teams conflict with GMeet), the UI **MUST** display a non-destructive conflict indicator without hiding either event. | `P0` |
| **FR-10** | Clicking/tapping **Join** on Android **MUST** launch the corresponding native app intent (Microsoft Teams, Google Meet, Zoom) when installed, falling back gracefully to Custom Tabs / default browser. | `P0` |

### Epic C: Daily To-Do & Time-Blocking System

| ID | Requirement | Priority |
|---|---|---|
| **FR-11** | Users **MUST** be able to create, edit, complete, reorder, and delete daily to-dos with: title, optional notes, priority (`P1` High / `P2` Medium / `P3` Low), target date (default `Today`), optional duration estimate (e.g., `15m`, `30m`, `1h`), optional scheduled start time, and project/tag label. | `P0` |
| **FR-12** | Tasks **MUST** support lightweight subtasks/checklists and recurring schedules (`daily`, `weekdays`, `weekly`, `monthly`, custom interval) that generate the next occurrence upon completion or new day rollover. | `P0` |
| **FR-13** | Incomplete tasks from prior days **MUST** trigger a **Morning Rollover / Triage** prompt allowing one-tap **"Move to Today"**, **"Move to Tomorrow"**, **"Move to Backlog"**, or **"Archive/Drop"**. | `P0` |
| **FR-14** | Users **SHOULD** be able to drag or assign a daily to-do into an open gap on Today's timeline (local time-blocking inside `mybrain` showing total scheduled hours vs. remaining free hours). | `P1` |
| **FR-15** | Users **MUST** have rapid capture entry points: global keyboard shortcut + quick-add bar (`Cmd/Ctrl+K` / `N`) on Web, and an Android **Home Screen Widget** + quick-add floating action / share-intent target on Android. | `P0` |

### Epic D: Notifications, Widgets & Offline Cross-Device Sync

| ID | Requirement | Priority |
|---|---|---|
| **FR-16** | Android **MUST** deliver timely local/push pre-meeting reminders (configurable, default `10 min` and `1 min` before start) with an interactive **"Join Now"** action button directly in the notification shade, plus an optional daily morning summary notification. | `P0` |
| **FR-17** | Web **SHOULD** support optional browser notifications / Web Push for upcoming meetings and an active tab countdown indicator (`"in 4m: Design Review"`). | `P1` |
| **FR-18** | Both Web and Android **MUST** cache Today's agenda and to-do list locally so users can view schedules and create/complete/edit tasks offline; Android **MUST** persist via Room and reconcile via an idempotent mutation queue (`Idempotency-Key` + client UUIDs) when connectivity returns. | `P0` |

### Core User Stories & Acceptance Criteria

- **US-1 (Unified Multi-Account Morning Check):**
  - *As a user with a Microsoft Teams work account, a Google Meet personal account, and a shared `.ics` calendar, I want to see all today's events in one sorted timeline so I never miss a meeting on a secondary account.*
  - **AC-1 (Ref FR-1, FR-3, FR-7):** *Given* connected Microsoft, Google, and `.ics` accounts, *when* I open Today on Web or Android, *then* all non-declined events for my current local date appear sorted by start time within `< 1.5s` (from cache) and update within `<= 60s` of upstream changes.
- **US-2 (One-Tap Meeting Join):**
  - *As a user 2 minutes before a call, I want a single Join button on my Web header, Android widget, and notification so I don't hunt through emails or calendar apps.*
  - **AC-2 (Ref FR-4, FR-10, FR-16):** *Given* a synced event with a Teams, Meet, or Zoom URL, *when* I tap **Join** from Today view, notification, or widget, *then* the meeting opens directly in the native app (or browser fallback) in 1 interaction.
- **US-3 (Offline Task Capture & Sync Parity):**
  - *As a user commuting with spotty cellular reception, I want to add and check off daily tasks on my Android phone and see them accurately on my Web dashboard later.*
  - **AC-3 (Ref FR-11, FR-18):** *Given* my Android device is in airplane/offline mode, *when* I create 2 tasks and complete 1 existing task, *then* the changes persist immediately in local Room storage, survive app restart, and sync exactly once without duplicates when network returns.
- **US-4 (Guilt-Free Morning Carryover):**
  - *As a user starting a new day, I want yesterday's unfinished tasks surfaced for quick triage rather than piling up silently.*
  - **AC-4 (Ref FR-13):** *Given* 3 incomplete tasks scheduled for yesterday, *when* I open `mybrain` today, *then* a non-blocking Carryover banner lists those 3 items with 1-click actions to move to Today, Backlog, or dismiss.

---

## 8. Edge Cases & Failure Modes (EC-*)

| ID | Edge Case / Failure Mode | Required System Behavior |
|---|---|---|
| **EC-1** | **Revoked or Expired OAuth Refresh Token** (e.g., corporate Microsoft Entra ID password reset or IT policy expiry). | Mark that specific account as `Needs Reconnect` in UI, retain last cached events marked stale with timestamp, pause retry storms, and show 1-click Re-authorize CTA without breaking other connected accounts. |
| **EC-2** | **Recurring Event Single-Instance Exception / Cancellation.** | Handle `RRULE` exclusions, moved instances, and `status = cancelled` updates cleanly during delta sync without leaving ghost meetings. |
| **EC-3** | **Timezone Changes & DST Transitions.** | Store all timestamps in UTC alongside original IANA timezone; render in the device/user active local timezone with clear indicator when traveling across zones. |
| **EC-4** | **Offline Edit Conflict (Task edited on Web & Android while offline).** | Apply deterministic field-level or timestamp-based resolution (last-write-wins using server-received monotonic revision/updated_at, preferring completed=true or surfacing non-destructive conflict notice on notes). |
| **EC-5** | **Duplicate Events Across Synced Accounts** (e.g., user invited both their Microsoft and Google emails to the same meeting). | Detect identical external `iCalUID` / matching start+end+normalized join URL and offer visual grouping/de-duplication badge (`"Synced from 2 accounts"`). |
| **EC-6** | **Malformed or Unreachable `.ics` Feed.** | Enforce strict HTTP timeouts, size caps (e.g., 5 MB max), safe SSRF URL validation (block private/loopback IPs), and exponential backoff with per-feed error status. |

---

## 9. Non-Functional Requirements (Web + Android Parity)

- **NFR-1 Performance:** Web App LCP `< 2.0s`, INP `< 150ms`, CLS `< 0.05`. Android cold start `< 1.5s` to cached Today view; `60fps` Compose scrolling (`LazyColumn` with stable keys).
- **NFR-2 Reliability & Sync:** Idempotent API mutations (`Idempotency-Key` header + UUID v4/v7 primary keys); HTTP/DB timeouts on all external Graph/Google/ICS requests; graceful degradation on third-party API rate limits (`429 Retry-After` backoff).
- **NFR-3 Security & Privacy (OWASP Top 10 + MASVS):**
  - Single-user authentication via secure sessions / **OAuth 2.0 + PKCE** for Android.
  - External Google/Microsoft OAuth tokens encrypted at rest (**AES-256-GCM** envelope encryption) exclusively on the backend; clients never store third-party OAuth client secrets.
  - Android tokens stored in **Android Keystore / EncryptedSharedPreferences**; `network_security_config.xml` enforcing HTTPS; R8 obfuscation; no PII or tokens logged to `Logcat`.
  - Web CSP, strict CORS, parameterized DB queries, runtime schema validation (`Zod` / `kotlinx.serialization`), and SSRF protection on user-supplied `.ics` URLs.
- **NFR-4 Accessibility:** Web conforms to **WCAG 2.2 AA** (`>= 4.5:1` contrast, full keyboard navigation, `:focus-visible`, `320px` reflow). Android supports **TalkBack**, `48dp` minimum touch targets, dynamic font scaling, and edge-to-edge `WindowInsets`.
- **NFR-5 Google Play Release Compliance:** Android build targets **API 36** (minimum API 35+), declares explicit `android:exported` on all intent-filter components, sets `android:debuggable="false"` in release, and maintains **16 KB page-size alignment** for any native libraries.

---

## 10. System Architecture, API Contracts & Data Model (High-Level)

### Architecture Overview
```
┌───────────────────────────┐        ┌─────────────────────────────┐
│      Web App (Next.js)    │        │    Android App (Kotlin)     │
│  App Router, TS, Tailwind │        │  Compose M3, Room, Hilt     │
│  Command Palette, WebPush │        │  Widget, WorkManager, PKCE  │
└─────────────┬─────────────┘        └──────────────┬──────────────┘
              │         HTTPS / OpenAPI 3.1         │
              │    RFC 7807 Errors + Idempotency    │
              └──────────────────┬──────────────────┘
                                 ▼
              ┌─────────────────────────────────────┐
              │      MyBrain API & Sync Engine      │
              │  Auth, Tasks API, Unified Agenda,   │
              │  Encrypted Token Vault, Delta Sync  │
              └──────┬───────────────┬──────────────┘
                     │               │
       ┌─────────────▼───┐       ┌───▼─────────────────────────┐
       │   PostgreSQL    │       │  External Calendar Sync     │
       │ Users, Tasks,   │       │ - Microsoft Graph (Teams)   │
       │ Accounts, Events│       │ - Google Calendar (Meet)    │
       └─────────────────┘       │ - .ics / webcal Feeds       │
                                 └─────────────────────────────┘
```

### Core Domain Entities
1. **`User`**: `id`, `email`, `display_name`, `timezone`, `day_start_hour`, `created_at`
2. **`CalendarConnection`**: `id`, `user_id`, `provider` (`microsoft` | `google` | `ics`), `account_label`, `encrypted_refresh_token` / `feed_url`, `sync_cursor`, `status` (`active` | `needs_reauth` | `error`), `last_synced_at`
3. **`CalendarSource`**: `id`, `connection_id`, `external_calendar_id`, `name`, `color_hex`, `is_visible`, `notify_enabled`
4. **`CalendarEvent`**: `id`, `source_id`, `external_event_id`, `ical_uid`, `title`, `start_at_utc`, `end_at_utc`, `is_all_day`, `timezone`, `status`, `response_status`, `meeting_url`, `meeting_provider` (`teams` | `gmeet` | `zoom` | `webex` | `other` | `none`), `location`, `updated_at`
5. **`Task`**: `id` (client-generated UUID), `user_id`, `title`, `notes`, `status` (`todo` | `done` | `dropped`), `priority` (`p1` | `p2` | `p3`), `scheduled_date`, `scheduled_start_at`, `duration_minutes`, `recurrence_rule`, `tag`, `sort_order`, `completed_at`, `version`, `updated_at`, `deleted_at` (tombstone for offline sync)
6. **`Subtask`**: `id`, `task_id`, `title`, `is_done`, `sort_order`

---

## 11. Dependencies & Phased Delivery Assumptions

### External Dependencies
- **Microsoft Azure / Entra ID App Registration:** OAuth client credentials with Microsoft Graph `Calendars.Read` + `offline_access` + `User.Read` permissions (note: some corporate M365 tenants restrict third-party OAuth consent and require admin approval or an `.ics` fallback).
- **Google Cloud Console OAuth App:** Google Calendar API enabled (`calendar.readonly` + `userinfo.email`); Google verification required if moving beyond test users to public Play/Web release.
- **FCM (Firebase Cloud Messaging):** Optional/recommended for silent background sync triggers & meeting reminders on Android (complementing local `AlarmManager`/`WorkManager` scheduling).

### Proposed Phased Delivery Plan
1. **Phase 0 — Spec & Technical Design (`TRD.md` + OpenAPI 3.1):** Lock tech stack choices, design tokens, and OpenAPI schema.
2. **Phase 1 — Core Backend, Auth & Calendar Sync Engine:** PostgreSQL schema, user auth + PKCE, Microsoft Graph + Google Calendar + `.ics` sync workers, video-link parser, Tasks CRUD + delta sync endpoints.
3. **Phase 2 — Web App (Next.js + Playwright):** Unified Today Hub, command palette, calendar connection flows, daily to-dos + morning carryover, WCAG 2.2 AA & Playwright E2E suite.
4. **Phase 3 — Android App (Kotlin/Compose + ARTEMIS):** Offline-first Room DB, Today Hub + Join actions, quick-add + subtasks + carryover, Home Screen Widget, pre-meeting notifications, ARTEMIS E2E verification & Play release check.
5. **Phase 4 — Cross-Platform Parity & Hardening:** Offline conflict tests, security audit, performance benchmarks, and dogfood launch.

---

## 12. Open Questions & Risks

### Open Questions to Confirm Before Building (`TRD.md`)
1. **Corporate M365 Tenant Consent:** Does your work Microsoft Teams / Entra ID tenant allow personal OAuth app consent (`Calendars.Read`), or will we also need an Outlook published `.ics` / Power Automate bridge fallback for locked-down work tenants?
2. **Two-Way Calendar Writes in v1 vs. v1.1:** Is read-only sync of external calendars (with local time-blocking in `mybrain`) sufficient for v1, or must dragging a task onto the timeline immediately create a "Focus Time" event on your Google/Microsoft calendar?
3. **Other Calendar Sources:** Are `.ics` / `webcal://` links enough for "other" calendars in v1, or do you specifically need Apple iCloud **CalDAV** login in v1?
4. **Android Runtime Stack:** Confirm preference for **Native Kotlin + Jetpack Compose** (best widgets, AlarmManager/notifications, WorkManager, Material 3) vs. **React Native (Expo)** / **Flutter**.
5. **Hosting & Data Residency:** Self-hosted (Docker / VPS / local server) or managed cloud (Vercel + Supabase/Neon/Railway)?

### Key Risks & Mitigations
| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| **Corporate M365 blocks OAuth consent** | High | High | Support multiple connection modes: official Graph OAuth primary + `.ics` feed fallback + optional Outlook desktop sync bridge. |
| **Google OAuth restricted-scope verification delay** | Med | High | Start in Google OAuth "Testing" mode for personal/whitelisted emails (`<= 100` users) during v1 dogfooding; submit CASA/verification only if opening publicly. |
| **Android battery optimization kills background sync** | Med | Med | Combine `WorkManager` periodic sync + exact alarm (`SCHEDULE_EXACT_ALARM` or `USE_EXACT_ALARM`/inexact reminders per Play policy) for already-synced today events + instant foreground refresh on open. |
| **Timezone / recurring event drift across providers** | Med | Med | Normalize with vetted `RRULE` + IANA libraries and build deterministic unit test fixtures covering DST transitions and moved instances. |

---

## 13. PRD Completeness Checklist (Skill Gate)

- [x] **Problem statement** (with explicit evidence/validation status flagged)
- [x] **Target user and segment** (personal daily hub multi-calendar operator)
- [x] **Goals and explicit non-goals** (v1 scope boundaries clearly defined)
- [x] **User stories with acceptance criteria** (Given/When/Then + FR/NFR/EC IDs)
- [x] **Success metric + threshold + measurement source** (Section 6 metrics table)
- [x] **Alternatives considered / "do nothing" baseline** (Section 5 comparison)
- [x] **Scope, dependencies, and timeline assumptions** (Sections 1, 11)
- [x] **Open questions and risks** (Section 12)
