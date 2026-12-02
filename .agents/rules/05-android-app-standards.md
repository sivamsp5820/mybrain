---
trigger: model_decision
description: "Apply when designing, building, securing, testing, or releasing the MyBrain Android App (Kotlin/Compose, Room, WorkManager, widgets, MASVS security, or Play release)."
---

# Android App Standards (Kotlin / Compose, Cross-Platform, Security & Play Release)

Distilled from `mobile-developer`, `android-clean-architecture`, `compose-multiplatform-patterns`, `kotlin-specialist`, `kotlin-coroutines-flows`, `kotlin-patterns`, `kotlin-testing`, `mobile-security-coder`, `mobile-release`, `react-native-expert`, `react-native-architecture`, and `flutter-expert`.

## 1. Native Android Architecture (Default: Kotlin + Jetpack Compose)
*(If the workspace selects React Native/Expo or Flutter instead, apply `react-native-expert` / `flutter-expert` alongside sections 2–4 below.)*
- **Unidirectional Data Flow (MVVM / MVI)**: Separate UI (`@Composable` screens), state holder (`@HiltViewModel` + `StateFlow<UiState>`), domain use cases, and repository/data sources (`Retrofit`/`Ktor` + `Room`).
- **State Modeling**: Represent UI states with Kotlin `sealed interface` / `sealed class` (`Loading`, `Content`, `Error`, `Empty`) and immutable `@Immutable` / `@Stable` data models.
- **Structured Concurrency**: Launch work in `viewModelScope` or injected scopes; never use `GlobalScope` or `runBlocking` in production code. Collect flows lifecycle-safely via `collectAsStateWithLifecycle()`.
- **Compose Performance & Lifecycle**:
  - Always provide stable `key = { it.id }` in `LazyColumn` / `LazyRow` / `LazyVerticalGrid`.
  - Hoist state; use `rememberSaveable` for transient UI state that must survive configuration changes and process death.
  - Handle **edge-to-edge / WindowInsets** (`Scaffold` padding, IME/keyboard insets) and **Android predictive back navigation** properly.
  - Enforce Material 3 dynamic/themed tokens, min `48dp x 48dp` touch targets, and `contentDescription` / semantics for TalkBack.

## 2. Cross-Platform Mobile Guardrails (If Using React Native / Flutter)
- **React Native / Expo**: Use `FlatList`/`SectionList` with `memo` + `useCallback` (never `ScrollView` for large lists), `SafeAreaView`, `KeyboardAvoidingView`, Android hardware back handling, and `Reanimated` instead of `setTimeout` animations.
- **Flutter**: Use `const` constructors aggressively, immutable Riverpod `Notifier` / `Bloc` state (never `setState` for app-wide state), `compute()` for heavy CPU work, and clean `flutter analyze`.

## 3. Android Security (OWASP MASVS)
- **Secure Local Storage**: Store auth tokens, session secrets, and encryption keys in **Android Keystore** / `EncryptedSharedPreferences` / encrypted SQLite (SQLCipher) — never plain `SharedPreferences` or unencrypted shared external storage (`/storage/emulated/0`).
- **Network Security**: Enforce HTTPS everywhere via `network_security_config.xml`; never enable global `android:usesCleartextTraffic="true"` in release manifests. Add certificate pinning where threat models require it.
- **Mobile OAuth & Deep Links**: Use **OAuth 2.0 + PKCE** via Custom Tabs; validate App Links (`android:autoVerify="true"`), sanitize all incoming `Intent` extras and URI parameters, and never trust unvalidated external intents.
- **WebView Hardening** *(if WebViews are used)*: Disable JavaScript by default; enable only for allowlisted HTTPS origins, disable `setAllowFileAccess(false)` / `setAllowUniversalAccessFromFileURLs(false)`, and never expose privileged `@JavascriptInterface` bridges to untrusted origins.
- **Release Hardening**: Enable **R8/ProGuard** shrinking & obfuscation, strip debug logging, protect sensitive screens with `FLAG_SECURE` when displaying secrets/PII, and exclude sensitive local files from cloud backup (`android:allowBackup="false"` or explicit backup rules).

## 4. Google Play & Build Release Gates (`mobile-release`)
Before declaring any Android release build shippable:
- **Target API Level**: Target **API 36 (Android 16)** for phone/tablet new apps & updates (per Google Play's Aug 31, 2026 rule; minimum API 35+ for availability).
- **Manifest Safety**: Explicitly declare `android:exported="true|false"` on every `<activity>`, `<service>`, and `<receiver>` with an `<intent-filter>` (mandatory on API 31+). Release builds MUST have `android:debuggable="false"`.
- **16 KB Page Size Alignment**: Ensure native `.so` libraries and packaging align to **16 KB memory pages** (required for Play updates targeting API 35+ from Feb 1, 2027); verify with `zipalign -c -P 16 -v 4 <app.apk>` and `mobile-release` scripts.
- **Permissions & Data Safety**: Audit every declared permission (`POST_NOTIFICATIONS`, foreground service types, exact/inexact alarms, etc.) and keep Play Data Safety disclosures synchronized.
- **Artifact Hygiene**: Never commit built `*.apk`, `*.aab`, `build/`, or signing keystores to Git.
