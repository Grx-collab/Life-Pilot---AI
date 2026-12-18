# Known issues and external blockers

- Missing source documents include the original FRD PDF, the six requested handoff files and the 38 additional feature descriptions. The new Markdown files are reconstructed working notes. Preserve new and existing evidence when reconciling originals.
- Android now has Firebase Core/Auth and matching Google OAuth client configuration. Provider sign-in and email delivery still need phone verification. Apple developer configuration, Gmail approval, development SMTP, cloud AI, store products, hosted backend and push remain unverified. See [setup](docs/IDENTITY_SETUP.md) and [release dependencies](docs/RELEASE_DEPENDENCIES.md). Do not paste secrets into chat or commit local credentials.
- Real device checks are pending for biometric prompts, speech recognition and playback, closed-app alerts, OCR, share flows, photo picker and Health Connect. Face unlock depends on the enrolled phone methods. iOS needs Xcode and signing.
- The browser preview uses a different local account and development SQLite. Use only non-sensitive data there. The APK uses local device data by default. No automatic transfer occurs.
- Only navigation and key labels have broad language coverage. The saved-reminder assistant has limited intents. Tamil audio requires an installed compatible voice.
- Production release checks remain open. A debug build does not satisfy store signing or release acceptance.
