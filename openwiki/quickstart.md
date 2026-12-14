---
type: quickstart
title: Quickstart
description: Task-routing entry point for life-os-menubar. It says what the app is, gives the exact lint/test/build commands and the CODE_SIGNING_ALLOWED=NO caveat, and points to the wiki page to read for each kind of change.
tags: [quickstart, routing, build, test, lint, onboarding]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-14T08:08:51.687Z
sources:
  - id: openwiki-source-164e2da859b5277df81c7d94
    resource: repo://.github/workflows/ci.yml
  - id: openwiki-source-cadb943e5df3ea4197440dd0
    resource: repo://.psd/verify.json
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-16a6a536c0a5303df5e05c6c
    resource: repo://Package.swift
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
generated: { by: "openwiki/0.9.0", at: "2026-12-14T08:08:51.687Z" }
---

# Quickstart

## What this is

`life-os-menubar` is a native macOS menu bar app. It fronts a GitHub Issues repo as a task list: a cached, filterable panel, a count badge on the menu bar icon, task detail and actions, and a global quick-capture hotkey. GitHub stays the source of truth. The app ships **no default task repo**. The user chooses `owner/repo` in Settings, and until they do the panel shows a setup card ([decision 0005](decisions/0005-configurable-task-repo.md)).

The app is an accessory app (`LSUIElement`): it has no Dock icon and opens no window on launch.

The platform floor is **macOS 26 or later**, and the toolchain is Xcode 26 or later with Swift 6.2. The requirements live in the [README](../README.md#requirements), and [decision 0004](decisions/0004-macos-26-floor.md) explains why. `Package.swift` declares `.macOS(.v26)`.

## Layout in one screen

| Path | Role |
|------|------|
| `Sources/LifeOSMenubarCore/` | Library target. It has no AppKit or SwiftUI and holds all testable logic: models, GitHub clients, sync and storage, and view models. |
| `Sources/LifeOSMenubarApp/` | Executable target. AppKit and SwiftUI only. It depends on Core, `KeyboardShortcuts` and `NexusKit`. |
| `Tests/LifeOSMenubarCoreTests/` | swift-testing suites. They cover Core only; the App target is untested by design. |
| `Vendor/NexusKit/` | Vendored design system. It is read-only and refreshed by the recipe in `Vendor/NexusKit/VENDORED.md`. |
| `scripts/bootstrap-task-repo.sh` | Creates the required labels in a task repo. `--dry-run` only prints. |
| `Resources/Info.plist` | Sets `LSUIElement` to true, so the app is an accessory app with no Dock icon. |
| `LifeOSMenubar.xcodeproj` | Produces the shippable `.app`. `Package.swift` builds the same sources for fast `swift test`. |

For the full picture, read [Architecture overview](architecture/overview.md).

## Exact commands

Run these from the repo root. `.github/workflows/ci.yml` runs them in this order, and `.psd/verify.json` runs the same lint, build, and test commands (its `test` entry chains `swift test` and the Xcode `xcodebuild test` command).

```sh
# Lint: zero warnings, no suppressions
swift format lint --strict --recursive Sources Tests Package.swift

# Fast unit tests (SwiftPM)
swift test

# Full test run through the Xcode project (the authoritative test gate)
xcodebuild test \
  -project LifeOSMenubar.xcodeproj \
  -scheme LifeOSMenubar \
  -destination 'platform=macOS' \
  CODE_SIGNING_ALLOWED=NO

# Release build
xcodebuild build \
  -project LifeOSMenubar.xcodeproj \
  -scheme LifeOSMenubar \
  -configuration Release \
  -destination 'platform=macOS' \
  CODE_SIGNING_ALLOWED=NO
```

Auto-format with `swift format --in-place --recursive Sources Tests Package.swift`.

- **There is no separate typecheck.** In Swift the build is the typecheck, so `.psd/verify.json` has no `typecheck` command. It sets `strictness: block` and does not allow pre-existing failures.
- **Keep `CODE_SIGNING_ALLOWED=NO` on the gate commands.** The app target signs with the PSD Developer ID (team `87DL7L9GU6`, [decision 0006](decisions/0006-psd-developer-id-signing.md)). A runner or Mac without that certificate fails the build unless the flag is present. Debug builds are signed too, so Xcode's Run button needs the certificate as well. For local work without it, build from the command line with the flag, or switch the target to **Sign to Run Locally** in your checkout without committing that change.
- **Do not install an unsigned build.** An unsigned build is signed ad hoc, so the Keychain prompts again after every rebuild. Install steps and the signed build are in the [README](../README.md#install).
- There is no package-manager step. `KeyboardShortcuts` resolves through SwiftPM, and `NexusKit` is a local package under `Vendor/`.

CI skips runs where every changed file is Markdown, and its actions are SHA-pinned. The details are in [CI, signing, and release operations](operations/ci-and-release.md).

## Route by kind of change

```mermaid
flowchart TD
  A[What are you changing?] --> B{Area}
  B -->|Refresh, filter, close, status/priority| S[Issue sync and mutation]
  B -->|Labels or task-repo contract| L[Label contract]
  B -->|Sign-in or token| C[Credentials and auth]
  B -->|Panel, windows, colors, copy| U[App UI shell and Nexus]
  B -->|Workflows, signing, release| O[CI and release]
  B -->|Choosing or bootstrapping a repo| R[Task-repo setup]
```

| If you are changing... | Read first | Then |
|------------------------|------------|------|
| Refresh, delta sync, the cache, the menu bar count, filters, or close/status/priority mutations | [Issue sync and mutation flow](workflows/issue-sync-and-mutation.md) | [Sync and label contract](architecture/sync-and-label-contract.md) |
| Which file belongs in which Core layer, or the GraphQL-read and REST-mutation split | [Core layers and protocol seams](architecture/core-layers.md) | [GitHub API integration](integrations/github-api.md) |
| `status:*` and `priority:*` labels, `LabelRules`, repair defaults, required labels | [Label contract and the task-repo standard](concepts/label-contract.md) | [Glossary](glossary.md) |
| Sign-in (device flow or pasted token), Keychain, scopes, `read:project` degradation | [Credentials, token storage, and degradation](concepts/credentials-and-secrets.md) | [Authentication workflow](workflows/authentication-device-flow.md), [decision 0002](decisions/0002-oauth-device-flow.md) |
| Status item, panel, task detail, settings window | [App UI shell](architecture/app-ui-shell.md) | [Nexus design system rules](concepts/nexus-design-system.md) |
| Any color, font, spacing, or copy in the App target, or refreshing `Vendor/NexusKit` | [Nexus design system rules](concepts/nexus-design-system.md) | [decision 0003](decisions/0003-nexus-design-system.md) |
| Global hotkey or quick capture | [Quick capture flow](workflows/quick-capture.md) | [Hotkey and launch at login](integrations/keyboardshortcuts-and-launch-at-login.md) |
| Choosing the repo, `TaskRepositoryValidator`, the setup card, or the bootstrap script | [Configuring and bootstrapping a task repo](workflows/task-repo-setup.md) | [Label contract](concepts/label-contract.md) |
| Workflows, signing, branches, dependabot, or the PR evidence bar | [CI, signing, and release operations](operations/ci-and-release.md) | [Repo plumbing](architecture/repo-plumbing.md) |
| Adding or fixing tests | [Test strategy and suites](testing/test-strategy.md) | [Core layers](architecture/core-layers.md) |
| Why something is the way it is | [Decision records](decisions/index.md) | [Decision 0001: single main branch](decisions/0001-single-main-branch.md) |

By hierarchy folder:

- **Architecture** ([index](architecture/index.md)): [overview](architecture/overview.md), [core layers](architecture/core-layers.md), [UI shell](architecture/app-ui-shell.md), [sync and label contract](architecture/sync-and-label-contract.md), [repo plumbing](architecture/repo-plumbing.md).
- **Concepts:** [credentials](concepts/credentials-and-secrets.md), [label contract](concepts/label-contract.md), [Nexus design system](concepts/nexus-design-system.md).
- **Workflows:** [issue sync and mutation](workflows/issue-sync-and-mutation.md), [authentication](workflows/authentication-device-flow.md), [quick capture](workflows/quick-capture.md), [task-repo setup](workflows/task-repo-setup.md).
- **Integrations:** [GitHub API](integrations/github-api.md), [hotkey and launch at login](integrations/keyboardshortcuts-and-launch-at-login.md).
- **Operations:** [CI, signing, and release](operations/ci-and-release.md).
- **Testing:** [test strategy](testing/test-strategy.md).
- **Decisions:** [index](decisions/index.md), covering [single main branch](decisions/0001-single-main-branch.md), [OAuth device flow](decisions/0002-oauth-device-flow.md), [Nexus](decisions/0003-nexus-design-system.md), [macOS 26 floor](decisions/0004-macos-26-floor.md), [configurable task repo](decisions/0005-configurable-task-repo.md), and [PSD Developer ID signing](decisions/0006-psd-developer-id-signing.md).

## Invariants to keep in mind before editing

- **Views hold no business logic.** If a view needs logic, put it in a Core view model with a test. `AppDelegate` is the composition root.
- **Test-first for Core.** New Core behavior lands with a swift-testing test that failed before the change. Suppressions and disabled or deleted tests are not allowed.
- **Label contract.** Any mutation normalizes to exactly one `status:*` and one `priority:*`, and missing values are repaired to `status:inbox` and `priority:p2`. Local list and cache state change only after GitHub accepts the mutation.
- **No hardcoded owner or repo** anywhere in `Sources/`. A missing repo surfaces as `TaskRepositoryConfigurationError.notConfigured`.
- **Project v2 fields are read-only.** A token without `read:project` must degrade, not fail.
- **Secrets live only in the Keychain** (`KeychainTokenStore`). They never appear in a file, a default, or a log.
- **Design system tokens only.** Every color, font, spacing, radius, and motion value in the App target comes from NexusKit. Two exceptions are documented: the 1pt `line` hairline and the menu bar's template image. `.nexusTheme(family: .nexus)` is applied once per hosted tree in the window or popover controller, never inside a view. UI copy uses sentence case, no emoji, and verb-plus-object button labels, and a status color is always paired with a word or icon. See [Nexus design system rules](concepts/nexus-design-system.md).
- **Vendored code is read-only.** Never hand-edit `Vendor/`.
- **Workflow actions must be SHA-pinned.** A tag-pinned `uses:` fails at startup under org policy.

## Branching and PRs

`main` is the only long-lived branch and the default. Branch as `feature/<issue>-<slug>` or `fix/<slug>`, off `main`. CI runs on every PR to `main`.

A PR is reviewable only when its body shows:

1. The tracked issue it closes and a one-sentence purpose. One concern per PR.
2. Lint: `swift format lint --strict` exited 0 with zero warnings.
3. Tests: `swift test` and `xcodebuild test` output with the pass count, for the full suite.
4. Build: the Release `xcodebuild build` exited 0.
5. For any UI change, a screenshot of the panel or window actually running.
6. For a bug fix, the regression test and why it failed before.
7. Disclosure of AI assistance and its extent.

Assertions are not evidence. Paste the command and its result. See [AGENTS.md](../AGENTS.md) for the full evidence bar, and the user-facing task-repo contract in [the Life OS task-repo standard](../docs/life-os-repo-standard.md).
