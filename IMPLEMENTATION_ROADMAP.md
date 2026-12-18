# Implementation roadmap

Recovered working order. Use [the matrix](FEATURE_MATRIX.md) for evidence and [handoff](HANDOFF.md) before coding.

1. Preserve the existing Phase 0 Flutter shell, reusable components, gallery, CI and API scaffold. Verify outstanding checks and keep the preview separate from production.
2. Complete P1 FR-001–010, 013–015 and 033–036. Prioritize continuity of account and reminder data, voice clarification and review, personal planning, private notifications, server-side identity and access, billing verification and administration. No paid access until trusted provider checks pass.
3. Keep existing P2 work intact. P2 covers FR-011–012, 016–024, 026–027 and 032. Gate new production activation on P1 acceptance and feature flags.
4. P3 covers FR-025 and 028–031. Preserve the phase boundary and feature flags.
5. Reconcile all 38 requested additions and Autopilot against the source when available. Carry NFR, QA, permissions and store checks through every phase. Record evidence per milestone and leave unverified rows open.
6. Require Android and iOS approval evidence for G1–G5. Follow [release dependencies](docs/RELEASE_DEPENDENCIES.md) and the [store checklist](docs/STORE_RELEASE.md).

## Execution order from the additional brief

Retain the gates above. Apply [the new specification](docs/INTELLIGENCE_UPGRADE.md) in this order.

1. Verify Firebase Android sign-in, verification, reset, deletion and logout on a device. Preserve guest and legacy device access. Finish Settings and appearance QA.
2. Extend explicit Gmail grants with bounded and incremental scans, classification, source references, consent, reconciliation and verified alerts.
3. Implement loan records, source-bound calculations and the intelligence dashboard. Do not infer payment status or fees.
4. Connect reviewed information to the assistant, Autopilot and household, with consent, server-enforced access and verified billing.
5. Carry the original backlog, security tests, 38-item reconciliation, Android and iOS store gates forward.

## M8 · Compact Settings

[M8 progress and acceptance gaps](docs/SETTINGS_REPORT.md). Next test clean installs and upgrades, provider sign-in and offline profile isolation. Verify permission revocation before expanding automation. Require scoped rules and emulator tests before any cloud data sync. Retain every prior release gate.
