# LifePilot feature matrix

Evidence-based checkpoint, 14 December 2026. A local test pass is distinct from production acceptance.

| Scope | Current evidence | Outstanding |
|---|---|---|
| Original roadmap | [All 36 FRs, 9 NFRs and 8 QA scenarios](docs/TRACEABILITY.md) | Reconcile with original FRD before marking accepted |
| Existing 30 features | [Individual statuses 1–30](docs/FEATURE_ROADMAP_30.md) | Keep live provider, physical phone and sync checks open |
| M1 · Home and Planner | One summary, ordered reminders, compact dates, filter and action menus. Phone-width widget test in app/test/agenda_lock_test.dart | Device interaction and accessibility review |
| M1 · App lock | Platform authentication, secure setting, lock on return. Cancellation, re-lock, opt-in, disable and storage failure tests | Physical face, fingerprint and credential prompts. No browser lock |
| M1 · Voice | Tamil and Thanglish bill intent, Tamil speech text, history and local fallback tests | Installed speech engines and conversational coverage |
| Security | [Authentication](docs/AUTHENTICATION.md), account-scoped SQLite, secure mobile storage and opt-in app lock | Hosted identity, full security review, export/deletion and isolation acceptance |
| Subscription tracking | Recurring personal bills under Settings | Store entitlements are independent |
| G1, G2, G3, G4 Android, G4 iOS, G5 | [Gate criteria](docs/STORE_RELEASE.md) | All open |
| M2 · Autopilot | Read-only review of one-time reminders due within 24 hours, overdue items and same-minute conflicts in Flutter and preview. Tests verify inputs stay unchanged | Confirm intended scope against original. No autonomous changes or external actions |
| M2 · FR-005, QA-02 | Explicit Tamil/Thanglish morning and evening and AM/PM hints. Conflicting times trigger clarification. Spoken editor requires an explicit time and save confirmation | Device speech QA and complete scenario text |
| M3 · FR-033–035 | [Server receipt verification and event ledger](docs/STORE_VERIFICATION.md), account-scoped status, replay checks and expiry policies. Offline fixtures in backend/tests/test_billing.py | Live products, mobile purchase and restore, acknowledgement, hosted webhooks and production enforcement |
| M3 · NFR-03, 04, 08, 09 | Assistant requires consent, limits prompt size, masks email and long numbers, rejects credential cues and non-text provider actions. Scoped history tests in backend/tests/test_assistant.py | Redaction is best effort. External security, privacy and provider review remain open |
| M4 · Release evidence | 50 Flutter, 58 backend and 2 Node tests passed locally. Both Dart contract tools, analysis, formatting and Ruff passed. OpenAPI lists 46 paths. Android APK signature matched. [Evidence](docs/VERIFICATION.md) | Strict readiness check blocked by original acceptance, missing additions and nine checklist entries. Remote CI, iOS and devices unverified |
| M5 · Plan ahead projections and side preview | Six forecast tests passed for schedule anchors, gaps, duplicate checks, search, drafts and redacted calendar output. Opened the companion from All tools and Autopilot, checked Outlook, Find and 30-day Review, and closed a focus draft without saving. [Screenshot](docs/screenshots/plan-review-012.jpg). | Wire the native screen and verify account separation. Projections use device UTC anchors or browser-local calendar dates. Check Notifications for occurrence actions. |
| M6 · Native planner library | The 360 px Flutter test exercised review, pinning, search, saved search replay, template privacy and copying into an unsaved editor. The library test verified guest conversion retains data, restart, export, logout, stale-session rejection and deletion. The focused run passed all 13 tests. | Plan ahead lives under Home → All tools and Autopilot. The new Planner library group uses the existing encrypted device store. No migration. Calendar files need Android picker verification. Pinned items and templates are device-only. |
| M7 · Appearance and Settings | Six themes, ten accents, size, contrast, motion, dashboard switches, senior preset and grouped settings. Three appearance tests and the navigation test passed. Backend tests include account-scoped preferences. | Complete screen coverage, remaining advanced settings and physical accessibility QA |
| M7 · Firebase Android | Gradle processed the new configuration and checked library compatibility. Core/Auth integrated with Google, Apple, email registration, verification, reset, logout and account deletion. Separate local profiles. | Device authentication and delivery, Apple developer configuration, iOS, hosted token validation and cross-device sync |
| M7 · Intelligence upgrade | [Full additional requirements](docs/INTELLIGENCE_UPGRADE.md). Gmail read-only authorization stays separate. | Automatic ingestion, loan intelligence, dashboard, notification verification, household and cost-control work remain open |
| M8 · Compact Settings and device preferences | [Settings report](docs/SETTINGS_REPORT.md) and [full scope](docs/PREMIUM_SETTINGS.md). Searchable index, separate detail routes, scoped reminder filters, date and launch options, biometric timeout, manual Gmail review and password tools. v0.1.12+13 Firebase debug artifact verified for com.lifepilot.lifepilot on lifepilot-ai-6cb57. | Partial. Keep current identity and offline data. Test real provider flows, account separation, notification delivery and Gmail consent on device. Cloud sync, background automation, billing, iOS, release signing and the missing original 38 descriptions remain open. |
| M8.1 · Full-screen Settings verification | Android test APK releases/LifePilot-AI-v0.1.13.apk (version code 14). Flutter analysis clean, 71 Flutter tests and 5 companion tests passed. Gradle assembleDebug succeeded. Verified v2 signature, unchanged debug certificate, app ID, Firebase resources and packaged Flutter kernel hash against the final compilation. APK SHA-256 1B522CA1965068B6CE659C88C6FAE11A0E91B554A436027930A62950F43C451E. | Phone and provider QA pending. See docs/SETTINGS_REPORT.md for unfinished work and the flutter_tts Kotlin migration warning. |
| M9 · Sounds, Tools and readability | Settings → Sound stores one tone per account and reminder category. System default remains unchanged until a choice is made. Five bundled PCM tones and Silent are available. Tools and Autopilot use full pages with chevrons. Appearance includes font, display density and text scale. The browser preview has separate preferences. | Check physical Android and iOS audio, silent and quiet behavior, rescheduling, closed-app delivery and Apple compilation. Web audio requires browser permission to play and the foreground preview. No store release. |
| M10 · Family dashboard and Appearance pages | Family cards for tasks, groceries, expense totals and school fees. Pending deadlines and copyable shopping list. Appearance opens separate Themes, Colours, Fonts, Display size and Font size screens. Twelve explicit palettes plus System, RGB accents and 1,961 searchable Google Fonts family names. | The device board is local. Multi-device sharing needs hosted infrastructure. Google font files download on demand. Verify rendering, alert delivery and iOS on real devices. |

| M11 · My Vehicles | Owner-scoped vehicles, manual fines and bills, due dates, 30/7/1 alerts and fixed portal links. | See docs/VEHICLES.md for test coverage, phone checks and manual lookup limits. |
| M12 · Subscription reminders | 16 bundled service icons, custom renewals, Bills and Medicine shortcuts, editable type-aware messages with reset. | Test on-device delivery and review branding before distribution. No OTT account connection. |

| M13 · Daily trackers | Health and vehicle shortcuts regrouped. Android has manually saved CIBIL history, gold quotes, seven-day walking history, structured bills and shared EMI review, salary and delay scenarios. | See docs/DAILY_TRACKERS.md for supported sources, manual fallbacks and physical tests. |

| M13.1 · Companion Home | Added Gold Rate, Walking & Steps and Salary Day Planner tiles and owner-scoped local preview data. | Manual steps in browser. Phone app data remains separate. CIBIL partner access is unavailable. |

| M14 · Google login scan and gold estimates | Android optional read-only Gmail scan with category summaries on Home. Tomorrow’s estimate uses saved quotes. The vehicle shortcut shows saved numbers. | [Setup and phone checks](docs/LOGIN_SCAN.md). No authorised live CIBIL, gold or vehicle lookup configured. |

| M15 · India gold reference and credit report import | Latest available 22K and 24K market quotes from GoldPrice.Earth, cached with source time. Local Android score suggestions from a selected PDF or screenshot require review. | Authorised CIBIL partner access is missing. Physical picker, OCR, browser launch and offline refresh still need verification. |

## Additional feature intake

The following positions reserve all 38 requested additions. Their titles and criteria have not been supplied in this checkout. Do not infer a mapping to the 30-feature list.

| Position | Status |
|---|---|
| 01 | Awaiting original description and acceptance criteria |
| 02 | Awaiting original description and acceptance criteria |
| 03 | Awaiting original description and acceptance criteria |
| 04 | Awaiting original description and acceptance criteria |
| 05 | Awaiting original description and acceptance criteria |
| 06 | Awaiting original description and acceptance criteria |
| 07 | Awaiting original description and acceptance criteria |
| 08 | Awaiting original description and acceptance criteria |
| 09 | Awaiting original description and acceptance criteria |
| 10 | Awaiting original description and acceptance criteria |
| 11 | Awaiting original description and acceptance criteria |
| 12 | Awaiting original description and acceptance criteria |
| 13 | Awaiting original description and acceptance criteria |
| 14 | Awaiting original description and acceptance criteria |
| 15 | Awaiting original description and acceptance criteria |
| 16 | Awaiting original description and acceptance criteria |
| 17 | Awaiting original description and acceptance criteria |
| 18 | Awaiting original description and acceptance criteria |
| 19 | Awaiting original description and acceptance criteria |
| 20 | Awaiting original description and acceptance criteria |
| 21 | Awaiting original description and acceptance criteria |
| 22 | Awaiting original description and acceptance criteria |
| 23 | Awaiting original description and acceptance criteria |
| 24 | Awaiting original description and acceptance criteria |
| 25 | Awaiting original description and acceptance criteria |
| 26 | Awaiting original description and acceptance criteria |
| 27 | Awaiting original description and acceptance criteria |
| 28 | Awaiting original description and acceptance criteria |
| 29 | Awaiting original description and acceptance criteria |
| 30 | Awaiting original description and acceptance criteria |
| 31 | Awaiting original description and acceptance criteria |
| 32 | Awaiting original description and acceptance criteria |
| 33 | Awaiting original description and acceptance criteria |
| 34 | Awaiting original description and acceptance criteria |
| 35 | Awaiting original description and acceptance criteria |
| 36 | Awaiting original description and acceptance criteria |
| 37 | Awaiting original description and acceptance criteria |
| 38 | Awaiting original description and acceptance criteria |

### Gold rate update · 0.1.20+21

Automatic INR per gram rates, IST date rollover, manual refresh and optional local prices implemented. Browser feed verified. Android debug APK built, phone verification pending.

### Gold forecast · 0.1.21+22

Automatic next-day 22K and 24K scenario on detail page only. Home price text removed. Tested in browser with no user quotes required. 15 preview checks and 5 Flutter market tests passed.

### 0.1.22+23 · Gmail and EMI (partial)

Flutter review queue, same-thread update warnings, order/refund classification, loan import review, monthly instalment totals, user-confirmed history and optional follow-up. See HANDOFF.md for limits and outstanding checks. No change to store readiness.
Verified 0.1.22+23 debug APK releases/LifePilot-AI-v0.1.22.apk for com.lifepilot.lifepilot with the same v2 signer as 0.1.21. SHA-256 0F50811DF17DF1AC073C2D4E991BFFB4AC8D6CCF95FC8936712B30D8CC90047D. Flutter analysis clean, 105 Flutter tests and 15 preview checks passed. Device verification pending.

### 2026-12-14 – Gmail and EMI browser preview
Run scripts/start-gmail-preview.ps1 with the existing Firebase Android config. Open Home → Gmail & EMI. Preview now supports manual EMI records, partial payments, calendar, history and outstanding balances in Salary Day. The owner workspace stores instalments with version checks. Try sample uses temporary examples excluded from totals. Use test data only.
Gmail review uses a separate browser client setting and explicit read-only consent, checks the account before listing mail and reviews up to 20 matches from 90 days. No continuous sync. Real OAuth origin, Gmail API access, consent and inbox results remain unverified. Browser and Android storage remain separate. No new APK in this milestone. Preview tests passed 18/18.

### 2026-12-16 – Android reminder and startup changes
0.1.23+24 adds Set time, a short test preset, explicit resumption when editing paused or completed reminders, and opt-in Ring until I tap Stop. Alarm choice uses a per-owner task preference on this phone. The active device plan still filters quiet hours, silent tones and completed items, with the existing 60-alert and 90-day planner limits. Android AlarmClock entries store timestamps only and coalesce matching times. The lock screen hides reminder details. Stop dismisses ringing without completing an entire series. Exact timing denied falls back to standard notifications. Full-screen denial leaves notification controls. Check alarm volume and Android notification settings. Device QA still required including restart, denied permissions, locked screen, reschedule, logout and Stop.
Android sign-in prioritizes Firebase when initialized, retaining the local profile path. Existing guest sessions remain intact. Test actual authentication with the registered project on phone. Launch uses an adaptive icon, dark system background and centered animated LifePilot AI name and mark. Reduced motion skips the Flutter intro. Browser has a visual alarm preview only, with separate date and time controls. No cloud login or background ringing in this preview.
Verified debug APK releases/LifePilot-AI-v0.1.23.apk (com.lifepilot.lifepilot, 0.1.23+24) has the same v2 signing certificate as v0.1.22. SHA-256 B2A4409BAD9E9769D2C371EFBB7DECA62E46E833ABE76BF9E13ECA0DF7FBDD97. Dart analysis clean and 18 browser tests passed. Full Flutter run reached 105 before stalling in the vehicle permission test. After adding a native channel mock all 11 device API and vehicle tests passed together. Full suite rerun and real phone alarm, login, and splash QA remain pending. Side panel could not launch due to Windows error 32, local server returned HTTP 200.

### 2026-12-16 – Gmail dashboard and interview history (0.1.24+25)
Android opted-in dashboard and fresh manual scans follow matching Gmail pages in the selected range. Default 90 days. Select Review → Search history → All available history to include older matching invitations. Home refreshes on a return after five minutes with a prior successful enabled scan. Results are in memory and disappear on account change. No continuous closed-app service. Interview history uses explicit past event dates or cancellation, with unknown dates requiring review. Extracted dates do not establish exact meeting times. No automatic reminders or payments.
Web preview at /?screen=gmail uses the matching signed-in profile and a separate Google read-only permission. It groups results, checks page overlap, and refreshes visible sessions every five minutes while the access token is valid. Stop sync clears session data, separate from revoking the Google grant. The preview uses a local development database. Use test accounts for validation. Browser and Android do not share inbox data. Scope is relevant subject and snippet matches, excluding attachments and full mail bodies. No paid API added.
Pending live checks include OAuth origin, Gmail API availability, read-only consent on an approved Google account, sender and date accuracy, and device sign-in. No user mailbox was accessed during automated tests.
Verified releases/LifePilot-AI-v0.1.24.apk matches v0.1.23 signing certificate. Debug APK SHA-256 AC7933C11912AE60C44CA9B3E633A2211F45BCE3AFD353584F7334CCCFB340E0. Analysis clean. 10 Flutter Gmail/dashboard tests and 21 preview tests passed with synthetic mail. Live account and real phone verification pending.

### 2026-12-16 – Android background Gmail notifications
Version 0.1.25+26 adds an opt-in Background Gmail alerts switch in Home → Gmail overview after the user enables read-only scanning with their matching Firebase and Google profile. Native Android JobScheduler requests periodic execution every 15 minutes with network connectivity, persisted across restart. Android decides actual execution times. Force stop, restricted background activity, Doze, revoked consent and notification permissions can interrupt delivery. No server, paid push service or always-running process is required. Background work checks for new matches and posts notifications. The dashboard fetches details separately on opening.
The native job uses Google Identity silent authorization and verifies Gmail profile before listing. No bearer token, subject or email body is stored by the job. UID, run identifier, filters, timestamps, status and hashed message IDs are stored privately. New EMI, bill and interview messages trigger generic private notifications after opt-in. Old mail, OTP and credential matches, duplicate IDs, drafts, sent items, spam and trash are excluded. Quiet hours postpone checks. Only the broad notification category is shown, subject to Android channel settings. Disabling the job, disabling auto-scan, disconnecting Gmail and signing out clear the schedule. No saved reminders or payment state are changed by the job.
Verification includes MailPolicyTest.java with assertions enabled and 18 Flutter tests across mail_job, dashboard_scan, gmail_bill and vehicles. Device QA needed with a consented test account, app swiped away, reboot, airplane mode, multiple new emails, Google access revocation, quiet hours and sign-out. Verify Last checked in Home, notification delivery and no duplicate alerts. No mailbox accessed in automated tests.

### 2026-12-16 – Planner day overview and Gmail history controls
Planner → Day → All shows dated suggestions, unpaid saved bills and remaining EMI amounts for the selected local date. Unconfirmed Gmail matches are separate from saved totals. Matching source IDs and same-day saved titles suppress duplicates. History uses selectable chips. Undated and ambiguous messages still require manual review. The browser preview is at /?screen=planner. Visual inspection blocked by Windows browser automation error 32. Phone layout and background delivery require device testing.
Final debug APK releases/LifePilot-AI-v0.1.25.apk package com.lifepilot.lifepilot version code 26 matches v0.1.24 signer. SHA-256 B765BE91ECDDD2B1B99617E4776E63C4FECFE039F0E51F6D58E3A7A43E7C36A4. Verified packaged GmailJob, MailPolicy and service manifest. 16 final Flutter planner, Gmail and navigation tests and 22 preview tests passed. Final Dart analysis clean. No production signing or live Gmail delivery verified.


### 2026-12-16 – v0.1.26 Planner and Gmail review

Device Planner supports daily, weekly and monthly rows in Day, Week and Month, single-occurrence completion, snooze for due occurrences, and series controls. All retains series management. Gmail supports local receipt-relative deadlines, focused review from Planner, search and progressive results in Flutter. Browser preview supports relative dates and focused review. No automatic payment or calendar write.

### v0.1.27 Android Planner alarms
Default for new Android Planner entries, existing opt-ins preserved. Added native 30-second test, 10-minute Snooze, channel readiness, exact-access fallback, and APK component checks. See docs/NATIVE_NOTIFICATIONS.md for on-device acceptance. Hardware delivery, production signing and previous external gates remain open.

### v0.1.28 Planner and Gmail
Seven-day outlook and navigation, remaining amounts separate from mail suggestions, shared review editor with configurable Android alarm and exact source matching. Device delivery, external integrations, original 38-feature reconciliation and production gates remain open.

### v0.1.29
Android Gmail dashboard in-session incremental refresh, overlap and source deduplication, single interview or appointment clock prefill, and overdue balance review from Planner. Browser demo uses only sample data. See HANDOFF.md for limits and remaining real-device and external release gates.

### v0.1.30 Mobile and recharge milestone
Android verified email/password login supports an optional local Indian-number username. No SMS OTP. Matching Gmail read-only grant can be requested during password login. Mobile, TV/DTH, JioFiber and broadband renewal emails use the existing Bills permission. Browser Gmail sample entry removed. See HANDOFF.md for boundaries and live QA.

### v0.1.31 · Local bill automation
Implemented opt-in Android Gmail dashboard bill reminders and owner-scoped duplicate suppression, reviewed recharge and card text import, and saved-title queries in English, Tamil and Thanglish on Android and web. See HANDOFF.md for exclusions and device checks. No live mailbox, carrier, billing or production delivery claim.
v0.1.31+32 debug APK verified with the same signer as v0.1.30, package com.lifepilot.lifepilot, Gmail and alarm classes and manifest checked. SHA-256 EAA5780B7A4499E2593BDDAA3893F73F99A3702A3A24287DA260485B7DE6DD47. Dart analysis clean, 133 Flutter and 28 web tests passed.
