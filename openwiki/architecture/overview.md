---
okf_version: "0.1"
type: "Architecture overview"
openwiki_generated: true
title: "Architecture overview"
description: "How Life OS Menubar is split into a testable Core library and an untested AppKit/SwiftUI executable, with vendored NexusKit, the AppDelegate composition root, on-disk and Keychain state, and how SwiftPM and the Xcode project build the same sources."
tags: [architecture, swiftpm, xcode, composition-root, core-library, nexuskit, persistence]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-14T08:08:51.687Z
sources:
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-c1b04ad1debf204fb553c8e9
    resource: repo://LifeOSMenubar.xcodeproj/project.pbxproj
  - id: openwiki-source-16a6a536c0a5303df5e05c6c
    resource: repo://Package.swift
  - id: openwiki-source-50842deb412639561f11a334
    resource: repo://Resources/Info.plist
  - id: openwiki-source-e43d639ec54280e4f2a258d5
    resource: repo://scripts/bootstrap-task-repo.sh
  - id: openwiki-source-e82673c4c1ee2f8e344e94e2
    resource: repo://Sources/LifeOSMenubarApp/AppDelegate.swift
  - id: openwiki-source-33ee8fe081f15f72b0b9aec1
    resource: repo://Sources/LifeOSMenubarApp/LifeOSMenubarMain.swift
  - id: openwiki-source-5739e2149bcc649979706c60
    resource: repo://Sources/LifeOSMenubarCore/GitHubIssueClient.swift
  - id: openwiki-source-35fdbdee8446336692ab02cb
    resource: repo://Sources/LifeOSMenubarCore/GitHubIssueDetailClient.swift
  - id: openwiki-source-7cf88f32dcaafd492d378f1a
    resource: repo://Sources/LifeOSMenubarCore/GitHubIssueMutationClient.swift
  - id: openwiki-source-bbca3453a896be49c55613aa
    resource: repo://Sources/LifeOSMenubarCore/GitHubProjectFieldClient.swift
  - id: openwiki-source-6ad6a3a568c75ba7fa30b4cd
    resource: repo://Sources/LifeOSMenubarCore/IssueCacheStore.swift
  - id: openwiki-source-f20b7bc525fa88183315f6ff
    resource: repo://Sources/LifeOSMenubarCore/IssueSyncEngine.swift
  - id: openwiki-source-966685e3d4397228b7412ff3
    resource: repo://Sources/LifeOSMenubarCore/KeychainTokenStore.swift
  - id: openwiki-source-8d7f0ad591ec0421d4f944af
    resource: repo://Sources/LifeOSMenubarCore/LabelRules.swift
  - id: openwiki-source-57278201813469d6058aa133
    resource: repo://Sources/LifeOSMenubarCore/MenuBarCountPreferenceStore.swift
  - id: openwiki-source-f2941cda923bbf5e92919d9f
    resource: repo://Sources/LifeOSMenubarCore/SettingsViewModel.swift
  - id: openwiki-source-36ef7791541e752ec072cba6
    resource: repo://Sources/LifeOSMenubarCore/TaskFilterStore.swift
  - id: openwiki-source-1b2bc1fcb81cfb39ba97df65
    resource: repo://Sources/LifeOSMenubarCore/TaskListViewModel.swift
  - id: openwiki-source-85398d5cdd35de9f7b3bcf8c
    resource: repo://Sources/LifeOSMenubarCore/TaskRepository.swift
  - id: openwiki-source-d6b8deb0b3656cd61aee1951
    resource: repo://Sources/LifeOSMenubarCore/TaskRepositoryValidator.swift
  - id: openwiki-source-d1355db876bd43357f0307b6
    resource: repo://Tests/LifeOSMenubarCoreTests/TaskRepositoryTests.swift
generated: { by: "openwiki/0.9.0", at: "2026-12-14T08:08:51.687Z" }
---

# Architecture overview

## Two targets, one dependency edge

| Target | Path | Contains | Tested |
|--------|------|----------|--------|
| `LifeOSMenubarCore` | `Sources/LifeOSMenubarCore` | Models, GitHub clients, OAuth device flow, sync engine, stores, view models. No AppKit, no SwiftUI. | Yes — `Tests/LifeOSMenubarCoreTests`, swift-testing suites |
| `LifeOSMenubar` | `Sources/LifeOSMenubarApp` | AppKit/SwiftUI shell: status item, panel, detail, settings, quick capture. Depends on Core, `KeyboardShortcuts`, and NexusKit. | No — by design |

Two directories sit outside both targets. `scripts/bootstrap-task-repo.sh` is a
`gh`-driven bootstrap that creates the label definitions a task repo needs; its
`--dry-run` flag prints the plan without writing. `Vendor/NexusKit/` is the
read-only design system (see below).

The split exists so the whole task-management behavior is testable without a
running UI. Anything with a branch in it belongs in Core; the App target is
composition and presentation only. The App target is deliberately untested, so
putting logic there means putting it beyond the test gate. Core is a SwiftPM
`library` product; the App is an `executable` product. The test target depends
on Core only.

### SwiftPM vs Xcode

`Package.swift` (swift-tools 6.2, platform `.macOS(.v26)`) and
`LifeOSMenubar.xcodeproj` build the same source directories. They are two build
descriptions of one tree, not two copies of it:

- **Xcode project** — produces the shippable `.app`. It builds Core as a static
  library (`libLifeOSMenubarCore.a`), links it into the app, uses
  `Resources/Info.plist` (`GENERATE_INFOPLIST_FILE = NO`), and references
  `Vendor/NexusKit` as a local Swift package. It also carries the
  `LifeOSMenubarCoreTests` bundle, so `xcodebuild test` is the authoritative test
  gate.
- **SwiftPM** — what makes `swift test` fast, and what `swift format lint` is
  pointed at (`Package.swift` is linted along with `Sources` and `Tests`).

Both must stay green; the exact commands and CI wiring are in
[repo-plumbing.md](repo-plumbing.md). The gate commands keep
`CODE_SIGNING_ALLOWED=NO` because the app target signs with the PSD Developer ID
([decision 0006](../decisions/0006-psd-developer-id-signing.md)), which runners
do not have.

Two dependencies:

- `sindresorhus/KeyboardShortcuts`, pinned to an exact version in
  `Package.swift` (Dependabot bumps it), used only for the global quick-capture
  hotkey.
- **NexusKit**, vendored at `Vendor/NexusKit/` as a local SwiftPM package — the
  Nexus design system's SwiftUI tokens and components. It is a verbatim copy of
  `design-system/nexus/apple/NexusKit` from `psd401/psd-dev-standards`;
  [`Vendor/NexusKit/VENDORED.md`](../../Vendor/NexusKit/VENDORED.md) records the
  source commit and the refresh procedure. **Nothing in that directory is ever
  hand-edited** — changes flow one way, from the design system down. NexusKit is
  also where the macOS 26 floor comes from
  ([decision 0004](../decisions/0004-macos-26-floor.md)).

The App target takes every color, font, spacing, radius, and motion value from
NexusKit (`NexusFont`, `NexusSpace`, `NexusRadius`, `NexusSize`, `NexusMotion`,
and the palette on `@Environment(\.nexus)`). `LifeOSMenubarCore` does not import
NexusKit and must not: the design system is presentation, and Core has no
presentation in it. See [App UI shell](app-ui-shell.md) for the presentation side.

## Core, by layer

```
Model      LifeOSIssue · LifeOSIssueDetail · ProjectFields · TaskFilter · LabelRules
           TaskRepository · GitHubCredential
Clients    GitHubGraphQLIssueClient · GitHubGraphQLIssueDetailClient · GitHubRESTIssueClient
           GitHubGraphQLProjectFieldClient · GitHubTokenValidator · TaskRepositoryValidator
           GitHubDeviceFlowClient / GitHubDeviceFlowAuthorizer (OAuth device flow + token refresh)
Sync       IssueSyncEngine (actor)
Storage    JSONIssueCacheStore · JSONTaskFilterStore · KeychainTokenStore
           UserDefaultsTaskRepositoryStore · UserDefaultsMenuBarCountPreferenceStore
           LaunchAtLoginController
ViewModel  TaskListViewModel · TaskDetailViewModel · SettingsViewModel · QuickCaptureViewModel
```

Every client sits behind a protocol (`GitHubIssueFetching`,
`GitHubProjectFieldFetching`, `IssueCacheStoring`, `TokenStoring`,
`TaskRepositoryStoring`, …) so tests inject a fake and no test ever touches the
network. Reads go through GitHub's **GraphQL** endpoint
(`https://api.github.com/graphql`); mutations and issue creation go through
**REST** (`https://api.github.com`, `GitHubRESTIssueClient`). View models are
`@MainActor`; the sync engine is an `actor`.

`IssueSyncEngine` owns the refresh path for the issue cache. Each refresh
loads the snapshot, asks for issues updated after the `lastSyncedAt` watermark,
and merges them into the cached open issues. It performs a full reconcile
instead when there is no watermark yet or `lastFullSyncedAt` is 24 hours old or
more; the full reconcile drops closed issues and rebuilds the set. The snapshot
is saved only after the fetch succeeds, so a failed refresh leaves the cache
unchanged. Layer details are in [Core layers](core-layers.md).

## The App target's composition root

`LifeOSMenubarMain` is the `@main` entry. Its `main()` first calls
`NexusFonts.register()` — the bundled Newsreader, Public Sans and IBM Plex Mono
families must be registered before anything renders, or `NexusFont` silently falls
back to the system font — then installs `AppDelegate` on `NSApplication.shared`
and runs it.

`AppDelegate` is the single place anything is constructed.
`applicationDidFinishLaunching` sets the activation policy to `.accessory`, then
builds, in dependency order:

1. `JSONIssueCacheStore`, `IssueSyncEngine` (with the GraphQL issue and project
   field clients), `JSONTaskFilterStore`, and `TaskListViewModel`. The task list
   is built first because the settings view model needs to reach it.
2. `SettingsViewModel`, handed the Keychain token store, token validator, launch
   at login controller, and `GitHubDeviceFlowAuthorizer`. Core holds no AppKit,
   so the things that need it arrive as closures: `verificationPageOpener` opens
   the device-flow page via `NSWorkspace`; `onSignOut` clears the cached tasks;
   `onRepositoryChange` calls `resetForRepositoryChange()` and, if signed in,
   triggers a refresh.
3. `SettingsWindowController`, and one shared `GitHubRESTIssueClient` for
   creating issues. It backs **two independent** `QuickCaptureViewModel`
   instances — one for the global-hotkey `QuickCaptureWindowController`, one for
   the panel's composer — so opening the hotkey window never wipes a half-typed
   panel draft. A created issue is reconciled into the list immediately
   (`reconcileRemoteIssue`) and then a refresh follows.
4. `PanelController` + `PanelView` (with `TaskDetailView` inside), and
   `StatusItemController` — the menu bar item and its count badge (Today, Inbox
   or off, per Settings). Opening the panel focuses the quick-add title field and
   refreshes. The badge renderer is deliberately outside the Nexus palette: the
   image is a **template** image, so its black is a mask macOS tints to match the
   menu bar.

It then registers `KeyboardShortcuts.onKeyUp(for: .quickCapture)` to show the
capture window, starts background refresh, and kicks a first refresh.

Every request path calls `settingsViewModel.freshAccessToken()` rather than
reading a stored token: with token expiration on, GitHub rejects an access token
eight hours after issuing it, and asking for a fresh one renews it first.

There is no DI container and no service locator: if a new collaborator is
needed, it is constructed here and passed down. `AppDelegate` retains the
controllers and view models it needs for the app's lifetime and calls
`stopBackgroundRefresh()` in `applicationWillTerminate`.

`Resources/Info.plist` sets `LSUIElement = true`, which is what makes the app an
accessory with no Dock icon. `applicationShouldTerminateAfterLastWindowClosed`
returns `false` so closing the panel does not quit.

## On-disk state

| Location | Written by | Contents |
|----------|-----------|----------|
| `~/Library/Application Support/LifeOSMenubar/issues.json` | `JSONIssueCacheStore` | The task cache snapshot (issues, `lastSyncedAt`, `lastFullSyncedAt`, project-field access); written atomically |
| `~/Library/Application Support/LifeOSMenubar/filters.json` | `JSONTaskFilterStore` | Active and saved filters |
| `UserDefaults` key `taskRepository` | `UserDefaultsTaskRepositoryStore` | The configured task repo as `owner/repo` |
| `UserDefaults` key `menuBarCount` | `UserDefaultsMenuBarCountPreferenceStore` | `today`, `inbox` or `off`; the legacy `todayBadgeEnabled` Bool is read as a fallback |
| macOS Keychain, service `com.krishagel.LifeOSMenubar`, account `github-personal-access-token` | `KeychainTokenStore` | The GitHub credential — **nowhere else** |

The Keychain item is one generic-password entry holding the access token plus,
for an expiring sign-in token, its refresh token and expiry, so a refresh
replaces all three in a single write (GitHub retires the old refresh token the
moment it issues a new one). It is stored with
`kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly`. The account name predates
OAuth sign-in and is kept so an earlier version's item is still found.

All of it is reconstructible from the task repo plus a token. Nothing here is a
system of record.

## How the task repo reaches the clients

There is **no default repository anywhere in `Sources/`**
([decision 0005](../decisions/0005-configurable-task-repo.md),
[#21](https://github.com/psd401/life-os-menubar/issues/21)). All four GitHub
issue/project clients take a `TaskRepositoryStoring` (defaulting to
`UserDefaultsTaskRepositoryStore()`) and resolve the configured repo with
`requireRepository()` on **every request**, which has two consequences worth
knowing:

- Saving a new repo in Settings takes effect immediately — the clients are not
  rebuilt, and nothing caches the slug.
- An unconfigured install throws `TaskRepositoryConfigurationError.notConfigured`
  before any network call. `PanelView` shows a setup card for that state instead
  of an empty task list, and `SettingsView`'s "Task repository" section is where
  it gets fixed. A stored slug that no longer parses is treated as unconfigured
  rather than as an error.

The slug is in every API URL the app sends, so it is not a secret and does not
belong in the Keychain.

`TaskRepositoryValidator` is what Settings calls before saving: it lists the
repo's labels over REST, which proves access and conformance in one request, and
a repo that fails is never written to the store. The required label set is
`LabelRules.requiredLabelNames`, derived from `TaskStatusSection` plus
`status:done`, the four priorities, `type:task`, and `source:manual`, and
documented in [the task-repo standard](../../docs/life-os-repo-standard.md).
The bootstrap script in `scripts/` is held to this list by a test
(`BootstrapScriptContractTests`), so the script and the app cannot drift apart.

Changing the repo also clears the issue cache
(`TaskListViewModel.resetForRepositoryChange()`): the cache is keyed by issue
number only, so the old repo's tasks would otherwise sit beside the new repo's,
and the delta watermark would suppress the fetch that could correct it.

The Keychain service string is still `com.krishagel.LifeOSMenubar`. It is
deliberately **not** renamed: it is an identifier, not a task-repo default, and
changing it orphans every already-stored token (decision 0005).

## See also

- [Core layers](core-layers.md)
- [App UI shell](app-ui-shell.md)
- [Sync and the label contract](sync-and-label-contract.md)
- [Repo plumbing](repo-plumbing.md)
- [Quickstart](../quickstart.md)
- [The Life OS task-repo standard](../../docs/life-os-repo-standard.md)
- [Decisions](../decisions/index.md)
