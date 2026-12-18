# LifePilot handoff

## M1 · 14 December 2026

Start from the current files, including untracked work. Git main at 5be060c predates much of the implementation. Avoid resetting, cleaning or staging unrelated changes. Keep .env, device keys, local databases and tool caches private. No data migration is needed for M1.

Read [requirements](MASTER_REQUIREMENTS.md), [matrix](FEATURE_MATRIX.md), [roadmap](IMPLEMENTATION_ROADMAP.md), [progress](DEVELOPMENT_PROGRESS.md) and [issues](KNOWN_ISSUES.md). The originals were unavailable. Reconcile original documents when recovered. Preserve every unknown item as pending.

Run the Flutter tools with scripts/android-environment.ps1 and the mapped project drive on Windows. Use the project Python virtual environment for backend tests. Use disposable test databases. The browser preview runs separately on loopback port 4173.

## M2 · Local review and date clarification

Open Home → All tools → LifePilot Autopilot. The Flutter AI tab also links to this screen. Only current personal one-time reminders participate. Recurring alerts stay in Notifications. The review opens the normal editor and never writes on its own. This scope is provisional pending the original Autopilot specification.

All 50 Flutter tests passed and the two isolated companion tests passed. Re-run with `node --test scripts/preview_test.cjs`. Next P1 work covers subscription integrity and release evidence. No production gates have passed.

## M3 · Billing and AI privacy

See [the store verification notes](docs/STORE_VERIFICATION.md) and install backend[dev,billing] for complete coverage. The API is development-only. The signed APK remains device-only by default and does not sell a plan. Live credentials, human approvals and client purchase flows are outstanding. All 58 backend tests passed offline. Existing OpenAPI generation now updates only the API schema and preserves traceability notes.

## M4 · Last verified checkpoint

The last signed test artifact is [v0.1.11](releases/LifePilot-AI-v0.1.11.apk), build 12, verified with the previous signing key. The loopback service was restarted with the new routes. Health returned ok and anonymous billing access returned 401. No database reset or app uninstall is required.

Local results include 50 Flutter tests, 58 backend tests, two browser logic tests and both Dart contracts. The companion is open at http://127.0.0.1:4173/. Run `node scripts/release_check.cjs` for coverage. The strict `--release` mode correctly blocks release. See [the latest evidence](docs/VERIFICATION.md). Remote CI is unverified.

Next reconcile the original six documents, the 38 additional feature descriptions, Autopilot criteria and FRD PDF when supplied. Keep the original and reconstructed versions separate until merged. Complete the earliest unmet P1 acceptance case, including hosted authentication, on-device enrollment and permission checks. Then verify the store sandbox, purchase and restore flows, privacy review and Android/iOS delivery. Carry all unresolved FR, NFR, QA and store gates forward. This is a working-tree checkpoint with no Git reset, staging, commit, push or deployment.

## M5 · Plan ahead projections and side preview · 14 December 2026

Six forecast tests passed for schedule anchors, gaps, duplicate checks, search, drafts and redacted calendar output. Opened the companion from All tools and Autopilot, checked Outlook, Find and 30-day Review, and closed a focus draft without saving. [Screenshot](docs/screenshots/plan-review-012.jpg).

Wire the native screen and verify account separation. Projections use device UTC anchors or browser-local calendar dates. Check Notifications for occurrence actions.

## M6 · Native planner library · 14 December 2026

The 360 px Flutter test exercised review, pinning, search, saved search replay, template privacy and copying into an unsaved editor. The library test verified guest conversion retains data, restart, export, logout, stale-session rejection and deletion. The focused run passed all 13 tests.

Plan ahead lives under Home → All tools and Autopilot. The new Planner library group uses the existing encrypted device store. No migration. Calendar files need Android picker verification. Pinned items and templates are device-only.

## M7 · Firebase Android and Settings · 14 December 2026

Read [the additional brief](docs/INTELLIGENCE_UPGRADE.md) and [architecture decision](docs/ARCHITECTURE.md). The intake placeholders are independent. Android uses the current project lifepilot-ai-6cb57. Keep the ignored JSON local. Use Settings → Sign in with Google, Apple or email. Each Firebase UID opens an independent secure device profile. No guest migration or cloud sync. For local access after signing out choose Open offline profile or use the previous device credentials. Only the active profile receives device alerts. Check notifications after switching. Firebase provider tests require a real Android device. See [dependencies](docs/RELEASE_DEPENDENCIES.md).

## M8 · Compact Settings and device preferences · 14 December 2026

[Settings report](docs/SETTINGS_REPORT.md) and [full scope](docs/PREMIUM_SETTINGS.md). Searchable index, separate detail routes, scoped reminder filters, date and launch options, biometric timeout, manual Gmail review and password tools. v0.1.12+13 Firebase debug artifact verified for com.lifepilot.lifepilot on lifepilot-ai-6cb57.

Partial. Keep current identity and offline data. Test real provider flows, account separation, notification delivery and Gmail consent on device. Cloud sync, background automation, billing, iOS, release signing and the missing original 38 descriptions remain open.

## M8.1 · Full-screen Settings verification · 14 December 2026

Android test APK releases/LifePilot-AI-v0.1.13.apk (version code 14). Flutter analysis clean, 71 Flutter tests and 5 companion tests passed. Gradle assembleDebug succeeded. Verified v2 signature, unchanged debug certificate, app ID, Firebase resources and packaged Flutter kernel hash against the final compilation. APK SHA-256 1B522CA1965068B6CE659C88C6FAE11A0E91B554A436027930A62950F43C451E.

Phone and provider QA pending. See docs/SETTINGS_REPORT.md for unfinished work and the flutter_tts Kotlin migration warning.


## M9 · Sounds, Tools and readability

Settings → Sound stores one tone per account and reminder category. System default remains unchanged until a choice is made. Five bundled PCM tones and Silent are available. Tools and Autopilot use full pages with chevrons. Appearance includes font, display density and text scale. The browser preview has separate preferences.

Check physical Android and iOS audio, silent and quiet behavior, rescheduling, closed-app delivery and Apple compilation. Web audio requires browser permission to play and the foreground preview. No store release.


## M10 · Family dashboard and Appearance pages

Family cards for tasks, groceries, expense totals and school fees. Pending deadlines and copyable shopping list. Appearance opens separate Themes, Colours, Fonts, Display size and Font size screens. Twelve explicit palettes plus System, RGB accents and 1,961 searchable Google Fonts family names.

The device board is local. Multi-device sharing needs hosted infrastructure. Google font files download on demand. Verify rendering, alert delivery and iOS on real devices.

The catalogue is a snapshot from fonts.google.com/metadata/fonts. The Android loader caches the selected family in app support storage. Only HTTPS files on fonts.gstatic.com are accepted from the Google Fonts download manifest. Browser selections use Google Fonts CSS. Internet access is required the first time. Family totals include expenses only. School fees remain separate from spending totals. No example household was created.

## M11 · My Vehicles and M12 · Subscription reminders

LifePilot-AI-v0.1.16.apk is an Android debug test build. Home includes My Vehicles with isolated manual ledgers and local alerts, plus Subscriptions, Bills and Medicine. The subscription catalog has 16 bundled site icons and a custom option. Reminder text follows the title and type until edited. See [changed files, checks and limitations](docs/VEHICLES.md). Flutter analysis clean, 83 Flutter tests and 9 preview tests passed. Backend suite passed 60 tests and the extended reminder module passed 10. Test physical delivery and upgrades before release. Keep outstanding roadmap, identity, Autopilot and store gates open.

## M13 · Daily trackers, imported EMIs and revised Home

Android 0.1.17+18. See [implementation and device checklist](docs/DAILY_TRACKERS.md). Home & Vehicle holds vehicle entry and Health holds Medicine. Saved vehicle ledger items remain on Home. CIBIL, subscriptions and bills use compact shortcut cards. The local preview covers the navigation and manual CIBIL changes. Use the Android build for the complete tracker flow. Flutter analysis clean, 90 Flutter tests passed, 62 backend tests passed with a TestClient deprecation warning and 10 browser companion tests passed. The ₹5,000 example produced a ₹700 gap. Real OS prompts, shares, upgrades, browser launch and notification delivery need physical checks. No paid API or new signing configuration. Production gates remain open.

## M13.1 · Browser dashboard parity

The local preview now has all three additional Home cards. Use test data only. Gold accepts dated jeweller quotes and weight estimates. Walking supports manual totals, a goal and reminders. Salary projects cash using entered payments and unpaid dated vehicle bills. The companion uses its own account-scoped SQLite data, independent of Android. Health Connect, EMI document import and delay simulation remain Android features. No CIBIL partner access is configured. 11 preview tests and 12 backend reminder/dashboard tests passed. Android build unchanged.

## M14 · Android 0.1.18+19

See [Gmail setup and gold projection](docs/LOGIN_SCAN.md) and [daily trackers](docs/DAILY_TRACKERS.md). Home shows a session-only Gmail summary after explicit opt-in and matching account verification. Read-only scans use the existing filters and review process. The estimate is based on dated user quotes and is never used as the current rate. Home & Vehicle shows saved registrations. The local companion does not scan personal Gmail. Google account consent and physical device behavior need real testing. Production gates remain open.

## M15 · 0.1.19+20

This supersedes earlier notes about no market feed. The Android dashboard and browser companion read the [GoldPrice.Earth India endpoint](https://goldprice.earth/api/price/IND) using its [free public API](https://goldprice.earth/api). The indicative national rates have separate purity fields and an update time. The public quote is cached separately from user data. The app checks on opening and on resume after five minutes, with manual refresh in Gold. Manual local quotes and predictions stay independent. No user fields are sent to the price provider. Source coverage and freshness are provider-dependent.

CIBIL Score → Read score from PDF or screenshot uses the existing Android picker, PDF text reader and on-device Latin OCR. Choose a readable report or screenshot. Only the first 2,000 extracted characters are considered. A single distinct labelled score in range is suggested for review. The user chooses the check date. Only confirmed records are saved. No phone number, PAN or OTP input, browser capture or automatic credit enquiry. Direct retrieval needs a provider agreement and sanctioned integration details from [CIBIL or an authorised partner](https://www.cibil.com/official-partners). No such configuration was present.

Files include app/lib/daily/{hub,market,editor}.dart, app/pubspec.yaml, Android MainActivity.kt and DeviceFiles.kt, app/test/market_test.dart, preview/{market.js,daily.js,index.html} and scripts/preview_test.cjs. Check real network transitions, the file picker, OCR, protected PDFs and external site launch on a physical phone.

## 0.1.20+21 · India gold · 14 December 2026

Home → Today’s Gold Rate opens automatic India 22K and 24K per gram prices with an IST timestamp. GoldPrice.Earth supplies indicative market prices. Local jeweller prices and their forecast remain optional and separate. The calculator defaults to the feed. The browser starts the request independently of dashboard storage. Verified both rates in the live preview, 14 preview checks, 4 Flutter market tests, daily module analysis and debug APK package/version. Physical Android check pending.

## 0.1.21+22 · Automatic next-day gold estimate

Home shows only the gold icon and title. The detail screen requests India and world quotes from https://goldprice.earth/api and applies the world change_today_pct once to each available India market rate, assuming unchanged FX and premiums. This is a simple continuation scenario with no measured accuracy. Suppress estimates on fetch errors, stale responses, timestamps over an hour old and earlier IST days. Refresh retries both feeds. Optional local shop records are independent. Browser verified using both feeds. Physical Android testing pending.

## 0.1.22+23 · Gmail review and instalments

Flutter only. Review inbox merges successive pages and new-mail results by source ID within the current review. A full scan starts a fresh review. Changing filters discards the current queue. Later status messages flag earlier suggestions within the same Gmail thread based on internal timestamps. The app never marks a payment settled from mail. Matching is limited to retrieved headers and snippets. Different threads, disabled categories and unscanned pages may miss updates.

Home → Bills & EMI groups saved open instalments by due month and lists past-due totals. Each loan stores one current instalment. Enter verified terms under Loan terms & source. Only user-entered fixed fees and grace periods enter the EMI delay simulation. To archive a payment, confirm full payment, save, reopen, choose Start next instalment, enter the new due date and save. Deleting the loan deletes its attached history. Optional next-day 9 AM follow-up uses the existing device scheduler. Imported EMI records require review.

Verify Gmail consent, account changes, paging, cancellation and duplicate imports. On a phone test the optional follow-up, payment cancellation, reopening and editing the loan. The browser demo is separate and uses a development database. Pending work includes attachment consent and secure document vault, cross-thread reconciliation, background sync, comprehensive interview extraction, hosted household permissions, approved CIBIL lookup, billing verification, missing original 38 descriptions and all outstanding store gates.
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

Test Planner on a device with a daily task. Mark just today done, reopen, verify tomorrow is pending, and snooze a due repeat across midnight. Edit or pause under the series menu. Check Gmail review through a consented account with a dated bill, relative deadline, conflicting dates and an undated task. Browser preview uses separate data. Verify background delivery, upgrade and account isolation on hardware before distribution.

### v0.1.27 Android Planner alarms
Default for new Android Planner entries, existing opt-ins preserved. Added native 30-second test, 10-minute Snooze, channel readiness, exact-access fallback, and APK component checks. See docs/NATIVE_NOTIFICATIONS.md for on-device acceptance. Hardware delivery, production signing and previous external gates remain open.
Verified releases/LifePilot-AI-v0.1.27.apk (debug, code 28) with the v0.1.26 signer. SHA-256 DAF1AC8A29D41FB78A33F9019967BCB78567B8FA1A8E77CE35968869AC70632C. APK alarm and Gmail components checked. Flutter suite 119 passed initially, obsolete vehicle test channel mock corrected and all nine focused tests passed. Additional simulated alarm bridge test passed including private payload, edit and logout. No attached Android device. flutter_tts Kotlin migration warning remains.

### v0.1.28 Gmail review and Planner outlook

Planner → Day → All → Next 7 days shows the seven calendar days after the selected day. Only active days appear. Tap a date to see its breakdown. Open amounts count saved outstanding bills and EMIs only. Dated Gmail suggestions are counted separately and never treated as verified payments. Device calendars use repeat occurrences, including completed and snoozed state. The separate local browser preview uses saved task dates.

Gmail review opens the standard Planner editor on a dedicated Android route. A future email date suggests 09:00 local. If that time has passed or the date is unknown, the proposed reminder is 15 minutes ahead. The review displays the original date when available. Check the date and time before saving. Editing the alert does not change a lender's due date. Existing reminders are untouched. Alarm defaults follow v0.1.27, including permission and quiet-hour checks. Duplicate protection checks the complete source line on the current account, plus same-day matching bill titles. Gmail suggestions do not make or verify payments.

Device checks remaining include real OAuth consent and revocation, notification delivery after closing, lock-screen Stop and Snooze, and new profile isolation. The browser at /?screen=planner&v=28 uses a separate development session. No real mailbox was read during automated tests.
Verified v0.1.28+29 debug APK SHA-256 81CB68F2F58F09074343EF967BA1DBFC4637D94C84BD1A2C83C42DA386F34459. Signer matches v0.1.27, alarm and Gmail manifest/classes present. Dart analysis clean, 123 Flutter and 24 preview tests passed. Local HTTP served the updated code. Windows browser automation error 32 blocked visual inspection. flutter_tts Kotlin migration warning persists.

### v0.1.29 Gmail refresh, appointment times and past-due payments

Automatic Android dashboard refreshes within one authorized profile and filter set use the last successful scan start with a five-minute overlap, skip metadata for known IDs, and merge new messages in memory. Fresh sessions, changed filters, interactive scans and a 24-hour refresh use a full query. No new inbox persistence. On a temporary Gmail API failure after validation the last successful list stays available with the error. Access denial clears the results. Android background scheduling is unchanged. Gmail suggestions remain subject to explicit review.

A single recognized interview or appointment time can prefill review. IST uses India time. UTC/GMT and IST convert to local time. Unqualified times assume local time. Ambiguous or unsupported time formats need manual verification. A default time is only a proposed reminder. Today shows overdue saved bills and remaining EMIs separately. Android opens the saved record for editing. The preview opens its due date. No automatic payment status changes.

Read-only local walkthrough at /?screen=planner-demo&v=29 uses sample records isolated from the actual local workspace at /?screen=planner&v=29. Verified debug release file releases/LifePilot-AI-v0.1.29.apk (code 30), signer matches v0.1.28, SHA-256 FFA66AD0953B5F3C6EECFE99C46AD24B0B5EEEF5E6F189A1A7433F2207416E3B. Alarm and Gmail classes and manifest present. Dart analysis and 26 preview tests passed. Real Android alarm and Gmail consent, iOS and other release gates remain open. flutter_tts Kotlin migration warning persists.
v0.1.29 full Flutter suite completed with all 126 tests passing. 26 preview tests passed, including the isolated interactive sample. No phone, production mailbox or visual device verification.

### v0.1.30 Mobile sign-in on Android and real Gmail recharge detection

Use Settings → Sign in with email, mobile, Google or Apple. For the mobile shortcut, use a verified email/password account. Settings → My account → Mobile sign-in accepts an Indian number on this installation. Subsequent logins can use that number plus the existing password. The app resolves a device-local username from secure storage, then requires successful Firebase password authentication, verified email and matching UID. No password or plain mobile number is written by the alias feature. Remove or replace the shortcut in My account. A new phone or cleared storage requires email again. SMS OTP and SIM ownership verification are not enabled. No billing change.

Home → Gmail overview → Enable & scan Gmail requests an independent read-only matching Google account grant. Alternatively opt in while signing in with email or the linked username. Keep Bills selected for mobile, JioFiber and DTH suggestions and enable background mail alerts separately. Searches use the subject and snippet. New renewal dates can be reviewed in Planner and corrected before saving. Successful payment language alone does not create a due date. A duration alone cannot establish a reliable expiry. Provider names indicate message content only. No carrier API, device SMS inbox, linked-number lookup, payment or automatic subscription renewal is involved. Messages unavailable to Gmail and dates hidden in PDFs are outside this flow.

The browser connection page is /?screen=gmail&v=30. Its development account and storage are separate from Android. Removed sample routes from startup and the sample button in Gmail. Live Google OAuth and real inbox coverage require user consent and device testing. Do not collect passwords or OTPs in chat. Paid providers, production release gates and the earlier phone alarm acceptance remain open.
v0.1.30+31 debug APK SHA-256 D4FDECFFBBED97617ECAD71F579BE32BE7063FB6C14DC98BDE82DA851DFA0AA2. Signer matches v0.1.29 and configured Android OAuth SHA-1. Verified 129 Flutter tests, 27 web tests, Java mail policy, Dart analysis and packaged Gmail and alarm classes. Windows browser automation error 32 prevented visual confirmation. Real OAuth, email login and device delivery require device acceptance. flutter_tts Kotlin migration warning remains.

### v0.1.31 · Gmail reminders and shared bills

Home → Gmail overview → Enable & scan Gmail → Auto-add new bill reminders. A signed-in account and separate matching read-only Gmail grant are required. The switch starts off. Only dashboard scans consider messages received after opt-in. New future bill candidates require a single positive rupee amount and a parsed date within 90 days. The cap is 10 per scan. Turn off the switch to stop new imports. Disconnect clears consent. Previously saved reminders remain editable. Source hashes in the owner task store prevent the same mail returning after reminder deletion. Review the original sender, amount and date before acting. Heuristics cannot authenticate senders or guarantee coverage. No payment state changes.

Background mail alerts remain separate. The background worker and manual review page do not create automatic reminders. Life Inbox accepts user-shared text and selected PDFs. Bill notes use the detected amount in place of source text. Review the proposed time before saving. No device SMS inbox access, SIM verification, carrier lookup or automated Gmail attachment download. The assistant uses saved reminder titles to answer Jio, Airtel, TV, EMI and recharge questions. The browser preview has its own login and storage.

Device acceptance remains open. Verify the matching Gmail grant, switch persistence, a new matching notice, alert delivery after closing, duplicate prevention, disabling access, account isolation, exact alarm permissions, locked-screen Stop and reboot. Retain all prior release gates, including the missing original 38-item list.
v0.1.31+32 debug APK verified with the same signer as v0.1.30, package com.lifepilot.lifepilot, Gmail and alarm classes and manifest checked. SHA-256 EAA5780B7A4499E2593BDDAA3893F73F99A3702A3A24287DA260485B7DE6DD47. Dart analysis clean, 133 Flutter and 28 web tests passed.
