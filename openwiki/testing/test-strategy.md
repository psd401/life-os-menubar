---
type: Concept
title: Test strategy and suites
description: How the Core-only swift-testing suites are organised, how fakes and stores are injected, the shared task-repo fixture, the test-first and no-suppression rules, the SwiftPM versus xcodebuild gates, and which suite guards which invariant.
tags: [testing, swift-testing, fixtures, fakes, ci-gates, label-contract]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-28T08:06:45.503Z
sources:
  - id: openwiki-source-164e2da859b5277df81c7d94
    resource: repo://.github/workflows/ci.yml
  - id: openwiki-source-cadb943e5df3ea4197440dd0
    resource: repo://.psd/verify.json
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-c1b04ad1debf204fb553c8e9
    resource: repo://LifeOSMenubar.xcodeproj/project.pbxproj
  - id: openwiki-source-6a81f23eddf826763b057033
    resource: repo://LifeOSMenubar.xcodeproj/xcshareddata/xcschemes/LifeOSMenubar.xcscheme
  - id: openwiki-source-16a6a536c0a5303df5e05c6c
    resource: repo://Package.swift
  - id: openwiki-source-e43d639ec54280e4f2a258d5
    resource: repo://scripts/bootstrap-task-repo.sh
  - id: openwiki-source-2650a2b6a846fa712f1ab529
    resource: repo://Tests/LifeOSMenubarCoreTests/GitHubIssueClientTests.swift
  - id: openwiki-source-73c2043697ffdc6a5b45a8d7
    resource: repo://Tests/LifeOSMenubarCoreTests/GitHubIssueMutationClientTests.swift
  - id: openwiki-source-002317e3987edc1d80e364af
    resource: repo://Tests/LifeOSMenubarCoreTests/IssueSyncEngineTests.swift
  - id: openwiki-source-a1233e7d734935c051b0a6ed
    resource: repo://Tests/LifeOSMenubarCoreTests/LabelRulesTests.swift
  - id: openwiki-source-a519d2e90ca3e3e61d531c3f
    resource: repo://Tests/LifeOSMenubarCoreTests/TaskListViewModelTests.swift
  - id: openwiki-source-e77c03c537b93db35e09adae
    resource: repo://Tests/LifeOSMenubarCoreTests/TaskRepositoryFixtures.swift
  - id: openwiki-source-d1355db876bd43357f0307b6
    resource: repo://Tests/LifeOSMenubarCoreTests/TaskRepositoryTests.swift
generated: { by: "openwiki/0.9.0", at: "2026-12-28T08:06:45.503Z" }
---

# Test strategy and suites

All automated tests live in one target, `LifeOSMenubarCoreTests`. It depends only on `LifeOSMenubarCore`, the library that holds every piece of testable logic. The App target (AppKit and SwiftUI) has no tests by design. Views are meant to hold no business logic, so anything that needs a test belongs in a Core view model or client. See [Core layers](../architecture/core-layers.md) for the layering this relies on, and [Label contract](../concepts/label-contract.md) for the invariant the most important suites protect.

Declared in `Package.swift`:

```swift
.testTarget(
  name: "LifeOSMenubarCoreTests",
  dependencies: ["LifeOSMenubarCore"],
  path: "Tests/LifeOSMenubarCoreTests"
)
```

The Xcode project defines a matching `LifeOSMenubarCoreTests.xctest` target that the shared `LifeOSMenubar` scheme builds and runs. The same sources are therefore exercised by both SwiftPM and Xcode.

## Framework and conventions

- Suites use **swift-testing** (`import Testing`, `@Test`, `#expect`, `#require`, `#expect(throws:)`), not XCTest. Each suite is a `struct`. Suites that touch `@MainActor` view models are marked `@MainActor` (for example `TaskListViewModelTests`).
- Tests use `@testable import LifeOSMenubarCore`, so internal initialisers, such as the injectable `now:` and `calendar:` parameters on the sync engine and view models, are reachable.
- **Time is injected, never read.** `IssueSyncEngine(…, now: { refreshTime })` and `TaskListViewModel(…, now:, calendar:)` take a closure and a fixed `Calendar` (for example `America/Los_Angeles`). Watermark, 24-hour reconcile and "Today" count tests are therefore deterministic.
- Tests are named as behaviour sentences, such as `failedRefreshLeavesExistingCacheUntouched`.

## Fake injection patterns

The collaborators that the sync engine, the GitHub clients and the view models depend on sit behind protocols, so tests build real objects from fakes. Nothing mocks the type under test.

| Pattern | Used for | Example |
|---------|----------|---------|
| **Actor spy or stub** conforming to a fetching protocol | `GitHubIssueFetching`, `GitHubProjectFieldFetching` behind `IssueSyncEngine` | `IssueFetcherSpy` records `receivedWatermarks`. `ViewModelIssueFetcher` counts calls. `ProjectFieldFetcherStub` returns a canned `ProjectFieldFetchResult`. |
| **Lock-guarded in-memory store** (`final class … @unchecked Sendable` with an `NSLock`) | `IssueCacheStoring`, `TaskFilterStoring`, `TaskRepositoryStoring` | `InMemoryIssueCacheStore` also counts `saveCallCount`. `ViewModelCacheStore` and `ViewModelFilterStore` back the view-model tests. |
| **`URLProtocol` stub** on an ephemeral `URLSession` | The real REST and GraphQL clients (`GitHubRESTIssueClient`, issue, detail, project-field and validator clients, device flow) | `MutationURLProtocolStub.handler` asserts method, path, `Authorization` header and decoded body, then returns a canned `HTTPURLResponse`. |
| **Hand-resumed continuation** | Races inside a refresh | `ControlledIssueFetcher` suspends a fetch until the test calls `finish(with:)`, so a repository change can land mid-refresh. |
| **Throwaway `UserDefaults` suite** | `UserDefaultsTaskRepositoryStore` | A fresh `suiteName` per test, because `.standard` belongs to the developer's installed app. |

The reasons behind these patterns:

- **Stores are reference types on purpose.** `InMemoryTaskRepositoryStore` has reference semantics so a test can change or clear the configured repo after handing the store to a client. That is how "repo changes mid-flight" and "unconfigured install" are tested.
- **Network clients are tested through `URLSession`, not through protocol fakes.** The client suites build a real client whose `URLSessionConfiguration.ephemeral.protocolClasses` is the stub. Request construction (REST path, headers, trimmed body, label arrays) is then asserted on the wire shape. The stubs hold a static `handler`, so every `URLProtocol`-based suite is declared `@Suite(.serialized)` (device flow, issue, detail, mutation, project-field, token validator and repository validator). Without serialisation, parallel tests would overwrite each other's handler.
- **Unwanted network is a test failure.** A handler that must not run calls `Issue.record("An unconfigured install must not reach GitHub.")` and throws. See the `notConfigured` tests in the mutation client suite.

### Shared fixtures

`TaskRepositoryFixtures.swift` is the only shared fixture file.

- `TaskRepositoryFixture` exposes `owner` (`octocat`), `name` (`tasks`), `slug`, a `repository` and a pre-populated `store`. Every client test points at this repo.
- It is **deliberately not a real owner's repo**. The app no longer ships a default owner or repo, and a hardcoded owner/repo pair of the former default in a test would be indistinguishable from a leftover default. Client tests build expected paths from `TaskRepositoryFixture.slug`. `TaskRepositoryTests` also asserts that slug error messages never mention the former default owner.
- `InMemoryTaskRepositoryStore` (described above) lives here because every client suite needs it. Suite-private doubles (spies, in-memory caches) are `private` in the file that uses them, and small issue builders such as `syncTestIssue` and `viewModelTestIssue` are file-private helpers. Do not promote a double to a shared file unless more than one suite needs it.

## Which suite guards which invariant

| Invariant | Guarding suite | What it pins |
|-----------|----------------|--------------|
| One `status:*` and one `priority:*` after any mutation; missing values repaired to `status:inbox` and `priority:p2`; no-op swap leaves labels unchanged | `LabelRulesTests` | `changingStatus`, `changingPriority` and `editingNonContractLabel` drop every earlier family label, keep other labels in place, add the missing family's default, and reject contract labels sent through the non-contract editor with `contractLabelRequiresDedicatedControl`. |
| The required-label list is complete | `TaskRepositoryTests.requiredLabelsCoverEveryStatusSectionPlusDoneAndTheContractExtras` | `LabelRules.requiredLabelNames` covers every `TaskStatusSection`, `status:done`, `priority:p0…p3`, `type:task` and `source:manual`. |
| **The bootstrap script and `LabelRules` cannot drift** | `BootstrapScriptContractTests.bootstrapScriptCreatesExactlyTheRequiredLabels` (declared in `TaskRepositoryTests.swift`) | Reads `scripts/bootstrap-task-repo.sh` relative to `#filePath`, extracts every quoted `name\|color\|description` line, and requires `Set(declared) == Set(LabelRules.requiredLabelNames)` with equal counts. A label the script forgets would be rejected by the app forever, and an extra one is noise in the user's repo. |
| The validator accepts exactly the required labels (case-insensitive, paginated) | `TaskRepositoryValidatorTests` | Builds its fake label pages from `LabelRules.requiredLabelNames` rather than a copy of the list, so changing the list changes the test inputs. |
| Delta sync, watermarks and full reconcile | `IssueSyncEngineTests` | First refresh sends a `nil` watermark. Later refreshes send `lastSyncedAt`, merge updates and drop closed issues. A refresh more than 24 hours after `lastFullSyncedAt` performs a full reconcile. A failed refresh leaves the cache untouched (`saveCallCount == 0`). |
| Project v2 fields are read-only enrichment that degrades | `IssueSyncEngineTests`, `GitHubProjectFieldClientTests` | Dates merge onto every open cached issue even when the issue delta is empty. A `.missingScope` result clears stale dates but the normal issue refresh still succeeds. |
| Cache first, failures non-blocking, sign-out clears | `TaskListViewModelTests` | Cached tasks show without a request. A failed refresh keeps the cache and sets `errorMessage`. An empty token alone does not drop cached tasks. `clearCachedTasks()` empties both the list and the on-disk cache. Background refresh waits for the token provider. The menu bar count follows Today and project access. |
| No default task repo | The `notConfigured` tests in the issue, detail, mutation and project-field client suites, plus `UserDefaultsTaskRepositoryStoreTests` | Each client throws `TaskRepositoryConfigurationError.notConfigured` and sends no request when no repo is configured. An unparseable stored value counts as unconfigured. |
| Repo slug parsing | `TaskRepositoryTests` | Rejects empty slugs, malformed slugs, illegal characters, and `.` or `..` repo names (which would become path segments). Accepts a full GitHub URL. |
| REST mutations only after normalised labels | `GitHubIssueMutationClientTests` | Asserts the PATCH or POST body, covering the label array, `state: closed` in the same patch, a label-only update that omits `state`, and a trimmed title that must be non-empty before any request is sent. |
| Secrets and auth flow | `GitHubCredentialTests`, `DeviceFlowClientTests`, `DeviceFlowAuthorizerTests`, `GitHubTokenValidatorTests` | Credential handling, device-flow polling and token validation. See [credentials and secrets](../concepts/credentials-and-secrets.md). |

Other suites cover parsing and presentation: `MarkdownLineParserTests`, `TaskFilterTests`, `TaskFilterStoreTests`, `TaskListPresentationTests`, `ProjectFieldsTests`, `MenuBarCountPreferenceStoreTests`, the detail, quick-capture and settings view-model suites, and `IssueCacheStoreTests`.

### Why the bootstrap check is a Swift test

The script is shell and cannot import Swift, and `LabelRules.requiredLabelNames` is the single source of truth. Rather than generate one from the other, the test parses the script text. It relies on the script's own layout: the `LABELS=(` array, one quoted `"name|color|description"` entry per line, with `|` as the delimiter because status and priority names contain colons. **If you reformat that array** (for example, split an entry across lines or drop the quotes), the test will report a mismatch even though the labels are unchanged. Keep the layout, or update the parser in the test in the same change.

## Rules for writing tests

- **Test-first for Core logic.** New Core behaviour lands with a swift-testing test that failed before the change. A bug fix carries a regression test and the PR explains why it failed before.
- **No suppressions.** No `// swift-format-ignore`, no disabled or deleted tests to get green, and no weakened CI. Weakening CI is an automatic blocker. A search of `Tests/` finds no `.disabled`, `.enabled` or `withKnownIssue` traits. Lint is `--strict`, so any warning fails.
- **No hardcoded owner or repo** in tests. Use `TaskRepositoryFixture`.
- **Add Core tests, not App tests.** If a change needs logic in a view, move the logic into a Core view model and test it there.
- **No real network, Keychain or developer `UserDefaults`.** Use `URLProtocol` stubs, in-memory stores and unique `UserDefaults` suites.

## Gates: SwiftPM versus xcodebuild

Run these from the repository root. They are the same commands CI and `.psd/verify.json` use.

| Gate | Command | Role |
|------|---------|------|
| Lint | `swift format lint --strict --recursive Sources Tests Package.swift` | Zero warnings. Fix with `swift format --in-place …`. |
| Fast unit tests | `swift test` | SwiftPM runs `LifeOSMenubarCoreTests` against `LifeOSMenubarCore` only. It is the quickest feedback loop and never builds the App target. |
| Authoritative test run | `xcodebuild test -project LifeOSMenubar.xcodeproj -scheme LifeOSMenubar -destination 'platform=macOS' CODE_SIGNING_ALLOWED=NO` | Builds the whole app through the Xcode project (App target and NexusKit included) and runs the same test bundle. It catches Xcode-project drift that SwiftPM cannot see, such as a source file missing from the `.pbxproj`. |
| Release build | `xcodebuild build … -configuration Release … CODE_SIGNING_ALLOWED=NO` | Confirms the shippable `.app` compiles. |

Notes:

- There is no separate typecheck step. In Swift the build is the typecheck, so `.psd/verify.json` configures none.
- Keep `CODE_SIGNING_ALLOWED=NO` on the Xcode gate commands. The app target signs with the PSD Developer ID, and a runner or Mac without that certificate fails otherwise.
- A new test file under `Tests/LifeOSMenubarCoreTests` is picked up automatically by SwiftPM (the path is a directory). It must also be a member of the Xcode project's test target, or `xcodebuild test` will skip it while `swift test` still passes. Confirm that both gates report the same pass count. The PR evidence bar below asks for the full-suite counts from both.
- CI (`.github/workflows/ci.yml`, job `Swift validation`) runs lint, `swift test`, `xcodebuild test` and the Release build in that order. It is skipped for Markdown-only changes. See [CI and release](../operations/ci-and-release.md) for runner and signing details.

## PR evidence bar

`AGENTS.md` sets the evidence a pull request must show before it is reviewable:

1. The tracked issue it closes and a one-sentence purpose. One concern per PR.
2. Lint: `swift format lint --strict …` exited 0, with zero warnings.
3. Tests: `swift test` and `xcodebuild test` output with the pass count for the full suite, not a subset.
4. Build: the Release `xcodebuild build` exited 0.
5. For any UI change, a screenshot of the panel or window actually running.
6. For a bug fix, the regression test and why it failed before the fix.
7. Disclosure of AI assistance and its extent.

"Assertions are not evidence": paste the command and its result. The gate commands above are the ones this bar refers to.

## Extending the suite

1. Put the new logic in Core behind a protocol if it does I/O.
2. Write the failing test first, injecting fakes through the initialiser, with `now:` and `calendar:` where time matters.
3. For a new GitHub client, copy the `URLProtocol` pattern with `@Suite(.serialized)`, point it at `TaskRepositoryFixture.store`, and add a `notConfigured` case.
4. If you change the required labels, change `LabelRules`, then `scripts/bootstrap-task-repo.sh`, then `docs/life-os-repo-standard.md`. `BootstrapScriptContractTests` fails if the first two disagree.
5. Run both `swift test` and the `xcodebuild test` gate before opening a PR.
