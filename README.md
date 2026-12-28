# Android APK

#presagechallenge #androiddev

## Lumen Pause (app.lumenpause) — SmartSpectra Round 2 Submission

- **Device & OS:** Samsung Galaxy A16 (SM-A165M), Android 17 (on-device edge validation via Termux + ADB).
- **Verified APK Build:** v0.1.3 (versionCode=5, targetSdk=36, minSdk=28, last updated 2026-12-27 23:46:01 CST).
- **SHA-256:** `142e9dc9f2dbd697c01fa28f1c5e3a215aadfa612b1044d329fe97b90a1436ae`
- **Privacy & Permissions:** CAMERA (ONE_TIME granted), POST_NOTIFICATIONS, ACCESS_LOCAL_NETWORK; telemetry and raw image output remain disabled in code (`enableTelemetry = false`, `imageOutputEnabled = false`).
- **In-flight Engineering Note:** Consent gating lives in `sandbox/app.mjs` (`#consent-checkbox`). Local branch work for the next iteration prepares `WebChromeClient.onPermissionRequest` in `MainActivity.kt` and camera permission reporting inside the developer diagnostics panel (`cameraPermissionState()`).

## Documentation & Compliance
- [Repository Map](docs/repos.md)
- [Compliance, Legal & Third-Party Notices](docs/compliance/README.md)
