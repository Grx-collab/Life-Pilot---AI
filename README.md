# LifePilot AI

A Flutter iOS/Android foundation with an on-device preview and a separate local browser workspace.

## Current state

- Exactly five bottom tabs: Home, Planner, AI, Family, Settings.
- Reference-inspired charcoal surfaces, blue glow, active navigation icons and central AI button.
- Browser workspace: real SQLite-backed task CRUD, completion, snooze/reschedule, calendar views/filters, preferences, profile display name, export and local workspace deletion.
- Flutter: five routed screens, glass library/gallery, persistent appearance/language, and a default on-device profile with encrypted local reminders and money records. Native rendering/device validation and production account sync remain pending.
- The current test APK includes opt-in app lock, local voice conversations and a read-only Autopilot review. The companion supports a separate local household and account model. Production sign-in, remote notifications, cloud AI, cross-device sync and store payments still require setup and verification.

Start with [handoff](HANDOFF.md), the [current feature matrix](FEATURE_MATRIX.md) and [known issues](KNOWN_ISSUES.md).

See [feature status](docs/FEATURE_STATUS.md), the [30-feature build plan](docs/FEATURE_ROADMAP_30.md), [verification](docs/VERIFICATION.md), and [screenshots](docs/SCREENSHOTS.md).
The external accounts and remaining release work are listed in [release dependencies](docs/RELEASE_DEPENDENCIES.md).

## Run the live local workspace (Windows PowerShell)

```powershell
python -m venv .venv
.\.venv\Scripts\python.exe -m pip install -e './backend[dev,billing]'
$env:LIFEPILOT_LOCAL_WORKSPACE='1'
$env:APP_ENV='development'
.\.venv\Scripts\python.exe -m uvicorn lifepilot.main:app --host 127.0.0.1 --port 4173 --no-access-log
```

Open http://127.0.0.1:4173. Use non-sensitive development data only. SQLite is not encrypted. Never expose this service publicly. The development API is disabled unless explicitly enabled and refuses production mode. Sessions last 24 hours; export before clearing cookies or the session expires. This is a device-local development identity, not production authentication.

## Flutter

Validated against stable Flutter 3.50.2 / Dart 3.14.2. The local SDK lives in `.tools/flutter` (ignored by Git).

```powershell
cd app
..\.tools\flutter\bin\flutter.bat pub get
..\.tools\flutter\bin\flutter.bat analyze
..\.tools\flutter\bin\flutter.bat devices
..\.tools\flutter\bin\flutter.bat run -d <android-emulator-id>
```

On this Windows PC, dot-source `scripts/android-environment.ps1` before Flutter/Android commands. It creates an `L:` alias for the project because the Android NDK does not support spaces in the SDK path. A normal debug APK opens a default on-device profile without the PC server; `app/build/app/outputs/flutter-apk/app-debug.apk` is the build output. On macOS, install Flutter 3.50.2 and Xcode, open Simulator, then run `flutter pub get` and `flutter run -d <simulator-id>` from `app`. iOS deployment target is 15.0. Application IDs are provisional.

### Connect an Android debug build to the local backend

Start the loopback backend above, then forward its port with Android SDK platform tools:

```powershell
adb reverse tcp:4173 tcp:4173
cd app
..\.tools\flutter\bin\flutter.bat run --dart-define=LOCAL_WORKSPACE=true --dart-define=WORKSPACE_URL=http://127.0.0.1:4173
```

The explicit `LOCAL_WORKSPACE=true` flag switches the Flutter client to the PC development service. Without that flag, the app uses its on-device profile. These stores are separate; PC account data is not automatically copied to the phone. Only debug builds with the explicit flag connect; release builds cannot enable the local API. Android cleartext access is allowed only for localhost/127.0.0.1 in the debug manifest. iOS Simulator transport/keychain setup and native iOS behavior still need validation on macOS.

Run pure Dart client checks without the native renderer:

```powershell
cd app
..\.tools\flutter\bin\dart.bat run tool/workspace_contract_check.dart
# With the local service running, test a separate isolated workspace:
..\.tools\flutter\bin\dart.bat run tool/workspace_contract_check.dart --live
```

The native local planner source and API contracts were exercised. Production account sync remains Coming Soon.

## Backend checks

Android/iOS app-closed local notification setup and device test steps: [NATIVE_NOTIFICATIONS.md](docs/NATIVE_NOTIFICATIONS.md). The app queues up to 60 future alerts; reopen to refill. Android SDK 37 and macOS/Xcode device validation remain required.

Google/Apple sign-in, Gmail bill review and email verification/recovery setup: [IDENTITY_SETUP.md](docs/IDENTITY_SETUP.md). Provider credentials are not configured by default; no real account or mailbox connection is claimed.

```powershell
.\.venv\Scripts\python.exe -m pytest backend/tests
.\.venv\Scripts\ruff.exe check backend
.\.venv\Scripts\ruff.exe format --check backend
```

## Local infrastructure

Copy `.env.example` to `.env` and choose a development password. Run `docker compose --env-file .env -f infra/compose.yaml up --build`. PostgreSQL and Redis are provisioned but not yet used by the local SQLite companion. Production migrations, recurrence workers and authenticated APIs remain pending.

## Delivery gate

Flutter analysis, formatting, widget and golden tests passed at the v0.1.11 checkpoint. Run `node scripts/release_check.cjs` to verify tracking coverage and add `--release` to check for open requirements. The strict check is expected to block release until [all gates](docs/STORE_RELEASE.md) and scope acceptance are documented.
