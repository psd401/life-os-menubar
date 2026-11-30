# Files

- [Decision 0001: single main branch](0001-single-main-branch.md) - Record of merging dev into main with a merge commit and deleting dev, so main is the default and only long-lived branch and CI runs on pull requests to it.
- [Decision 0002: OAuth device flow](0002-oauth-device-flow.md) - Why the OAuth device flow is the default GitHub sign-in, why token entry stays as an advanced least-privilege path, and how DeviceFlowClient.swift implements polling, refresh, and input hardening.
- [Decision 0003: Nexus design system](0003-nexus-design-system.md) - Why the app takes all colors, fonts, spacing, radii, and motion from the vendored NexusKit SwiftUI package, why that copy is read-only, and where the app deliberately deviates from Nexus macOS patterns.
- [Decision 0004: macOS 26 floor](0004-macos-26-floor.md) - Why the app's deployment floor is macOS 26 (Swift 6.2 tools, Xcode 26+), what had to move together to enforce it, and why CI runs on xcode-27 rather than macos-26.
- [Decision 0005: configurable task repo](0005-configurable-task-repo.md) - Why the app has no default task repository: owner/repo is a validated user setting resolved per request, an unconfigured install shows a first-run state, and the repo standard is documented rather than auto-provisioned.
- [0006 — Sign local builds with the PSD Developer ID](0006-psd-developer-id-signing.md) - Why the app target signs with the PSD Developer ID (team 87DL7L9GU6) in Debug and Release so Keychain trust survives rebuilds, and what that means for CI, Xcode Run, and local builds.
