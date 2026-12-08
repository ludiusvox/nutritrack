# Changelog

## v1.37.2 (versionCode 48)

### Security
- Release signing credentials moved out of the tracked `android/app/build.gradle` into a machine-local, gitignored `android/keystore.properties` (template: `android/keystore.properties.example`). Release builds now fail loudly with setup instructions when credentials are missing; debug builds are unaffected.
- CSV export formula-injection hardening: fields beginning with `=`, `+`, `-`, `@` (including whitespace-prefixed) are neutralized, and fields containing commas/quotes are properly quoted.
- `usesCleartextTraffic` disabled in the Android manifest — the app makes no plaintext HTTP calls.
- Repo hygiene: release keystores, build artifacts (APK/AAB/ZIP), IDE metadata, and a dead scaffold tree (`src/app/`) untracked from git (files remain on disk / in GitHub Releases).

### Fixes
- `DashboardView` now imports `Capacitor` — fixes a runtime crash when rendering log entries with captured photos.
- Corrected `package_name`/`custom_url_scheme` strings to the real application id (`com.nutritrack.official`).
- Web page title set to "NutriTrack" (was the AI Studio default).

## v1.37.1 (versionCode 47)

- Daily calorie reset fix and weekly activity reset logic (Monday midnight).

## v1.37.0

- Rock-solid daily reset and stats harvesting engine.

## v1.36.0

- Standardized weekly activity reset to Monday at Midnight.