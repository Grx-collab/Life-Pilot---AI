# LifePilot AI requirements register

Reconstructed on 14 December 2026 from the project README, the original Flutter implementation brief, existing docs and current user requests. The six requested handoff files were absent from this checkout and its local history. Retain this register as a reconciliation aid when the originals arrive. The original FRD PDF and the 38-feature specification have not been recovered.

- Preserve existing profiles, encrypted local data, SQLite account ownership, edits and device-only use without a PC. Use one Flutter app, iOS 15+ and Android API 26+. Keep exactly Home, Planner, AI, Family and Settings.
- Preserve all FR-001 through FR-036, NFR-01 through NFR-09 and QA-01 through QA-08 in [traceability](docs/TRACEABILITY.md). Missing acceptance text remains unresolved. Retain the existing [30-feature plan](docs/FEATURE_ROADMAP_30.md) independently of the 38 additions.
- Keep the blue glass design, accessible light/dark/system themes, nested Settings, photos, Tamil/English/Thanglish voice and text, approved reminder drafts, recurrence, notifications and user-controlled privacy.
- Keep personal and household data scoped. Require authorization, encryption, redacted errors and logs, explicit AI consent, private lock-screen defaults, export/deletion and confirmation before any mutation proposed by the assistant. Treat imported content as data.
- Preserve subscription tracking and separately require real Play/StoreKit purchases, verified receipts, restore, server-owned entitlements, deduplicated event delivery, cancellation, expiry and revocation. No client-granted paid access.
- LifePilot Autopilot is requested. The available brief supports suggestions for personal planning with explicit review. Other automatic actions require reconciliation with the missing scope.
- All [store gates](docs/STORE_RELEASE.md) remain mandatory. A signed debug APK is only a test artifact.

## Additional requirements · 14 December 2026

Keep the [automatic intelligence, authentication and Settings brief](docs/INTELLIGENCE_UPGRADE.md) in full alongside the original roadmap. It prioritizes affordable managed authentication, separate read-only Gmail consent, rule-based extraction, verified loan terms, interview planning, accessibility, explicit source review, cost limits and permission controls. Do not infer that this replaces the 38 missing original descriptions.

## M8 · Compact Settings

Follow [the premium settings brief](docs/PREMIUM_SETTINGS.md) with the subsequent compact navigation request. Each row opens a dedicated page with a Back action. Keep Accessibility and Personalization separate from Appearance. Retain the registered package and verified Firebase project. No paid upgrade authorized.
