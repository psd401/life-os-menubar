---
type: Architecture
title: Core layers and protocol seams
description: How LifeOSMenubarCore is split into model, client, sync/storage and view-model layers, which protocols are the injection seams, why reads use GraphQL while mutations use REST, and where a new file belongs.
tags: [architecture, layers, protocols, dependency-injection, graphql, rest, view-models, sync]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-30T08:08:37.846Z
sources:
  - id: openwiki-source-e82673c4c1ee2f8e344e94e2
    resource: repo://Sources/LifeOSMenubarApp/AppDelegate.swift
  - id: openwiki-source-a87b8213e4147b779bca70c1
    resource: repo://Sources/LifeOSMenubarApp/PanelView.swift
  - id: openwiki-source-5739e2149bcc649979706c60
    resource: repo://Sources/LifeOSMenubarCore/GitHubIssueClient.swift
  - id: openwiki-source-7cf88f32dcaafd492d378f1a
    resource: repo://Sources/LifeOSMenubarCore/GitHubIssueMutationClient.swift
  - id: openwiki-source-bbca3453a896be49c55613aa
    resource: repo://Sources/LifeOSMenubarCore/GitHubProjectFieldClient.swift
  - id: openwiki-source-6ad6a3a568c75ba7fa30b4cd
    resource: repo://Sources/LifeOSMenubarCore/IssueCacheStore.swift
  - id: openwiki-source-f20b7bc525fa88183315f6ff
    resource: repo://Sources/LifeOSMenubarCore/IssueSyncEngine.swift
  - id: openwiki-source-14a9eb65160e834d6b7168de
    resource: repo://Sources/LifeOSMenubarCore/ProjectFields.swift
  - id: openwiki-source-70ad5ab5f69004a59faf162a
    resource: repo://Sources/LifeOSMenubarCore/QuickCaptureViewModel.swift
  - id: openwiki-source-f2941cda923bbf5e92919d9f
    resource: repo://Sources/LifeOSMenubarCore/SettingsViewModel.swift
  - id: openwiki-source-39b0ac0e502e36503f4ec035
    resource: repo://Sources/LifeOSMenubarCore/TaskDetailViewModel.swift
  - id: openwiki-source-1b2bc1fcb81cfb39ba97df65
    resource: repo://Sources/LifeOSMenubarCore/TaskListViewModel.swift
  - id: openwiki-source-85398d5cdd35de9f7b3bcf8c
    resource: repo://Sources/LifeOSMenubarCore/TaskRepository.swift
  - id: openwiki-source-d6b8deb0b3656cd61aee1951
    resource: repo://Sources/LifeOSMenubarCore/TaskRepositoryValidator.swift
  - id: openwiki-source-2650a2b6a846fa712f1ab529
    resource: repo://Tests/LifeOSMenubarCoreTests/GitHubIssueClientTests.swift
  - id: openwiki-source-73c2043697ffdc6a5b45a8d7
    resource: repo://Tests/LifeOSMenubarCoreTests/GitHubIssueMutationClientTests.swift
  - id: openwiki-source-1e535cd9211ba6c9f591e3db
    resource: repo://Tests/LifeOSMenubarCoreTests/IssueCacheStoreTests.swift
  - id: openwiki-source-002317e3987edc1d80e364af
    resource: repo://Tests/LifeOSMenubarCoreTests/IssueSyncEngineTests.swift
  - id: openwiki-source-295bcde83228580b85709764
    resource: repo://Tests/LifeOSMenubarCoreTests/TaskDetailViewModelTests.swift
  - id: openwiki-source-a519d2e90ca3e3e61d531c3f
    resource: repo://Tests/LifeOSMenubarCoreTests/TaskListViewModelTests.swift
generated: { by: "openwiki/0.9.0", at: "2026-11-30T08:08:37.846Z" }
---

# Core layers and protocol seams

`LifeOSMenubarCore` (`Sources/LifeOSMenubarCore`) holds every branch of
behavior in the app. It has no AppKit and no SwiftUI. The App target only
constructs these types and renders them (see the
[architecture overview](overview.md) for the target split and the composition
root). This page explains how Core is layered internally, where the
injection seams sit, and where new code should go.

## The layers

| Layer | Representative files | Responsibility |
|-------|----------------------|----------------|
| Model | `LifeOSIssue`, `IssueDetail`, `ProjectFields`, `TaskFilter`, `LabelRules`, `TaskRepository` | Value types (`Codable`, `Sendable`) and pure functions: section grouping, search and filter predicates, Today selection, label-swap rules, repo-slug parsing. No I/O. |
| Clients | `GitHubIssueClient`, `GitHubProjectFieldClient`, `GitHubIssueDetailClient`, `GitHubIssueMutationClient`, `GitHubTokenValidator`, `TaskRepositoryValidator`, `DeviceFlowClient` | One type per GitHub conversation. Each turns a token plus parameters into model values or a typed, `LocalizedError` failure. |
| Sync / storage | `IssueSyncEngine` (actor), `IssueCacheStore`, `TaskFilterStore`, `KeychainTokenStore`, `MenuBarCountPreferenceStore`, `UserDefaultsTaskRepositoryStore`, `LaunchAtLoginController` | Orchestrate fetches into a cache snapshot, and persist state (JSON files, Keychain, `UserDefaults`, login item). |
| View model | `TaskListViewModel`, `TaskDetailViewModel`, `QuickCaptureViewModel`, `SettingsViewModel` | `@MainActor` `ObservableObject`s that own UI-visible state and call clients and stores through protocols. |

Layers depend downward only. Clients and stores know about model types;
the sync engine knows about client and store protocols; view models know
about the sync engine, stores, and client protocols. Lower layers never refer
to a view model.

Presentation logic that has no I/O lives in the **model** layer as caseless
enums, not on the view models: `TaskListPresentation.sections` (in
`LifeOSIssue.swift`) builds the six fixed status sections, and
`TodayTaskPresentation.issues` (in `ProjectFields.swift`) selects due or overdue,
non-deferred tasks. `TaskListViewModel` exposes them through computed
properties, so the same functions back the panel, the Today list, and the
menu bar count.

```mermaid
flowchart TD
  App["App target: AppDelegate and views"] --> VM["View models, MainActor"]
  VM --> Sync["IssueSyncEngine actor"]
  VM --> CP["Client protocols"]
  VM --> SP["Store protocols"]
  Sync --> CP
  Sync --> SP
  CP --> GQL["GraphQL clients: reads"]
  CP --> REST["REST client: mutations"]
  SP --> Disk["JSON cache, Keychain, UserDefaults"]
  GQL --> Model["Model types and pure rules"]
  REST --> Model
  Sync --> Model
  VM --> Model
```

Dependencies point downward, and every arrow into the clients or stores crosses a protocol.

## Protocol seams

Every external dependency is a `Sendable` protocol, and the concrete type is
chosen only at the composition root (`AppDelegate`) or as a default argument.

| Seam (protocol) | Concrete implementation | Consumed by |
|-----------------|-------------------------|-------------|
| `GitHubIssueFetching` | `GitHubGraphQLIssueClient` | `IssueSyncEngine` |
| `GitHubProjectFieldFetching` | `GitHubGraphQLProjectFieldClient` | `IssueSyncEngine` (optional) |
| `IssueCacheStoring` | `JSONIssueCacheStore` | `IssueSyncEngine`, `TaskListViewModel` |
| `GitHubIssueDetailFetching` | `GitHubGraphQLIssueDetailClient` | `TaskDetailViewModel` |
| `GitHubIssueMutating` | `GitHubRESTIssueClient` | `TaskDetailViewModel` |
| `GitHubIssueCreating` | `GitHubRESTIssueClient` | `QuickCaptureViewModel` |
| `TaskFilterStoring` | `JSONTaskFilterStore` | `TaskListViewModel` |
| `TaskRepositoryStoring` | `UserDefaultsTaskRepositoryStore` | every GitHub client, `SettingsViewModel` |
| `TaskRepositoryValidating` | `TaskRepositoryValidator` | `SettingsViewModel` |
| `TokenStoring`, `GitHubTokenValidating`, `LaunchAtLoginControlling`, `MenuBarCountPreferenceStoring`, `DeviceFlowAuthorizing`, `GitHubTokenRefreshing` | Keychain, token validator, login item, `UserDefaults`, device-flow authorizer | `SettingsViewModel` |

Some details of how the seams are shaped matter when changing them:

- **Read and write are separate protocols.** `GitHubIssueMutating` (comment and
  update) and `GitHubIssueCreating` (create) are distinct, though one
  `GitHubRESTIssueClient` implements both. `TaskDetailViewModel` therefore
  cannot create issues, and `QuickCaptureViewModel` cannot edit them.
- **Optional collaborators.** `IssueSyncEngine` takes `projectFieldClient` as
  an optional, so the engine works without Project v2 data.
- **Closures for cross-layer effects.** Things Core cannot do itself are
  injected as closures. `SettingsViewModel` receives `verificationPageOpener`
  (opening a URL is AppKit's job), `onSignOut`, and `onRepositoryChange`;
  `AppDelegate` wires the last two to `TaskListViewModel.clearCachedTasks()` and
  `resetForRepositoryChange()` plus a refresh.
- **Clock injection.** `IssueSyncEngine`, `TaskListViewModel`, and
  `SettingsViewModel` take a `now` closure, and `TaskListViewModel` takes a
  `Calendar`, so time-dependent rules (the 24-hour full refresh, the Today
  cutoff, token-expiry margins) are testable.
- **The configured repo is resolved per request.** Clients hold a
  `TaskRepositoryStoring` and call `requireRepository()` on every call rather
  than capturing a slug at init. A saved change takes effect with no rebuild,
  and an unconfigured install fails fast with
  `TaskRepositoryConfigurationError.notConfigured` before any network call.
  `TaskRepositoryValidator` is the exception: it receives the candidate
  repository as an argument, because it validates a repo that is not yet saved.

## GraphQL for reads, REST for writes

| Concern | Transport | Type | Notes |
|---------|-----------|------|-------|
| Issue list and delta | GraphQL `POST /graphql` | `GitHubGraphQLIssueClient` | `first: 100` per page ordered by `UPDATED_AT` ascending; follows `pageInfo` cursors. |
| Project v2 due/defer dates | GraphQL | `GitHubGraphQLProjectFieldClient` | A missing `read:project` scope returns `.missingScope` rather than throwing. |
| Issue detail and comments | GraphQL | `GitHubGraphQLIssueDetailClient` | Pages through comments. |
| Token check | GraphQL viewer query | `GitHubTokenValidator` | Returns the login. |
| Add comment, update labels or state, create issue | REST | `GitHubRESTIssueClient` | `POST .../issues/N/comments`, `PATCH .../issues/N`, `POST .../issues`. |
| Repo label check | REST | `TaskRepositoryValidator` | Lists the repo's labels. |

Reads use GraphQL so one request can return an issue's labels together with
its fields, and so cursor pagination and the `since` filter apply. Writes use REST because
each is a single, simple resource call whose response (an issue or comment) is
mapped straight back into a model value. Both transports send the same
headers (`Accept: application/vnd.github+json`, `X-GitHub-Api-Version:
2022-11-28`, `Authorization: Bearer <trimmed token>`), and both reject an
empty token before any request.

Failure handling differs in shape, and callers should keep it that way:

- The GraphQL issue client treats only HTTP 200 as success. A 401 maps to
  `.rejected`, other statuses to `.requestFailed`, and a GraphQL `errors`
  entry to `.graphQLError` even when the HTTP status is 200. A missing
  `repository` node becomes `.missingRepository`, and `hasNextPage` with no
  `endCursor` becomes `.missingPageCursor`. A malformed `updatedAt` is an error
  and is not silently defaulted.
- The REST client accepts any 2xx, maps 401 to `.rejected`, and decodes the
  payload; an unknown `state` string throws `.invalidState`.
- Each client has its own error enum with user-presentable
  `errorDescription` text, which view models copy into `errorMessage`.
- The project-field client's missing-scope result is a value, not an
  error. This keeps one optional scope from breaking the whole refresh; the
  view model later turns it into `projectFieldMessage`.

The two transports are also why the model meets two state spellings:
`GitHubIssueState` is raw-valued `OPEN`/`CLOSED` (GraphQL), and the REST client
translates `open`/`closed` to and from it.

## The sync engine and cache

`IssueSyncEngine` is an `actor`, so a refresh and its cache write are
serialized away from the main actor. `refresh(token:)`:

1. Loads the existing `IssueCacheSnapshot` (or `.empty`).
2. Chooses a **full** refresh if there is no `lastSyncedAt`, or
   `lastFullSyncedAt` is missing or at least `fullRefreshInterval` (24 hours)
   old. Otherwise it does a **delta** refresh from `lastSyncedAt`.
3. Calls `fetchIssues(updatedAfter:)`. A full refresh passes `nil` and the
   client asks for `OPEN` issues only. A delta passes the watermark and asks for
   `OPEN` and `CLOSED`, so closures are observed.
4. Calls the optional project-field client, and applies the result:
   `.available` replaces every issue's dates, `.missingScope` clears them, and
   `.unknown` leaves them alone.
5. Saves a new snapshot and returns it. A full refresh keeps only open updates; a
   delta merges them into the cached open set, removing closed issues and keeping the
   existing project dates when an updated issue arrives without them
   (`preservingProjectFields`).

If any fetch throws, nothing is saved, so the previous cache stays intact. See
[Sync and the label contract](sync-and-label-contract.md) and
[Issue sync and mutation](../workflows/issue-sync-and-mutation.md) for the
end-to-end workflow.

`IssueCacheSnapshot` has a hand-written `Decodable` that uses
`decodeIfPresent` for the newer fields (`lastFullSyncedAt`,
`projectFieldAccess`), so an older `issues.json` still loads.
`JSONIssueCacheStore` writes atomically with ISO-8601 dates under
`~/Library/Application Support/LifeOSMenubar/issues.json`. A cache keyed only
by issue number is never repo-aware, which is why repository and account changes
must clear it (below).

## View-model responsibilities and invariants

All four view models are `@MainActor`, so UI state is mutated from one
isolation domain while the sync engine and clients run elsewhere.

**`TaskListViewModel`** owns the issue list, filters, sync status, and
menu bar count.

- Initialization loads the cached snapshot and saved filters synchronously, so
  the panel shows data with no network. Load failures become `errorMessage` or
  `filterErrorMessage`, not crashes.
- `refresh(token:)` is single-flight. A second call while one is running
  stores its token in `queuedRefreshToken` and returns; the running loop then
  runs once more. A refresh requested right after a repository change is
  therefore never swallowed.
- A `repositoryGeneration` counter guards against stale results.
  `resetForRepositoryChange()` and `clearCachedTasks()` bump it. If a refresh
  finishes under an older generation, its snapshot is discarded
  (`discardStaleSnapshot()` also clears the cache the engine just wrote and both
  watermarks), and its errors are ignored. Without the watermark reset, the
  next refresh would be a delta query asking the new repo only for changes
  since the old repo's sync.
- `clearCachedTasks()` (sign-out) also drops any queued refresh, because that
  token belongs to the account being signed out. An empty token on
  `refresh` only sets an error and does not clear cached tasks.
- A failed refresh keeps the cached list and shows a non-blocking
  `errorMessage`.
- `reconcileRemoteIssue(_:)` is how mutations reach the list without a
  re-fetch: a closed issue is removed, a known one replaced (keeping its
  project dates), an unknown one appended, and the cache is re-saved with the
  existing watermarks. `PanelView` calls it after a detail edit and after quick
  add, and `AppDelegate` calls it after the hotkey capture.
- `menuBarCountPublisher(for:)` builds the count from the values the
  `@Published` publishers emit, not from the properties, because `@Published`
  emits before the property is assigned. The Today count is `0` unless
  `projectFieldAccess == .available`, and the Inbox count ignores search and
  filters.
- `startBackgroundRefresh` loops on a 300-second sleep and awaits an async
  `tokenProvider`, because producing a token can require renewing it first.

**`TaskDetailViewModel`** loads detail through `GitHubIssueDetailFetching`
and mutates through `GitHubIssueMutating`. Mutations are refused until
`hasLoadedDetail` is true and while `isMutating` is set. Status, priority, and
label edits go through `LabelRules`, which repair the contract families, and
a label change that equals the current labels returns without sending a request.
Closing sends the `status:done` label and `state: .closed` in one PATCH. The
server response replaces the local issue, with project dates preserved because
the REST response has none. A failed mutation leaves the issue unchanged, and a
failed comment keeps the draft.

**`QuickCaptureViewModel`** creates issues via `GitHubIssueCreating` with the
contract defaults (`LabelRules.defaultStatus`, `type:task`, `source:manual`)
plus the chosen `priority:*`. The app builds two instances over one client so
the hotkey window and the panel composer keep separate drafts.

**`SettingsViewModel`** coordinates the credential (Keychain), token
validation, device-flow sign-in, repository validation, launch at login, and
the badge preference. It uses generation counters to discard an older
validation or sign-in that finishes after a newer one or after sign-out, and
serves `freshAccessToken()` to every request path, renewing an expiring
token inside a 15-minute margin.

## The composition root

`AppDelegate.applicationDidFinishLaunching` is the only place that
constructs concrete types. It builds `TaskListViewModel` first, because
`SettingsViewModel` needs closures that reach it. It shares one
`JSONIssueCacheStore` between the sync engine and the view model. It creates
`GitHubRESTIssueClient` once and hands it to both quick-capture view models,
while `TaskDetailView` defaults its own `GitHubGraphQLIssueDetailClient` and
`GitHubRESTIssueClient` through initializer parameters. There is no container;
a new collaborator is built here and passed down.

```mermaid
sequenceDiagram
  participant UI as PanelView
  participant TD as TaskDetailViewModel
  participant REST as GitHubRESTIssueClient
  participant TL as TaskListViewModel
  participant Cache as IssueCacheStoring
  UI->>TD: changeStatus or close
  TD->>TD: LabelRules computes labels
  TD->>REST: updateIssue (PATCH)
  REST-->>TD: updated LifeOSIssue
  TD-->>UI: updated issue
  UI->>TL: reconcileRemoteIssue
  TL->>Cache: save snapshot, same watermarks
```

A mutation is a REST call, and the result is merged into the list and cache rather than re-fetched.

## Where a new file belongs

- A new value type, parsing rule, or pure selection function with no I/O: model layer. Add a
  `Tests/LifeOSMenubarCoreTests` suite beside it.
- A new GitHub endpoint: a new client file with its own `Sendable` protocol, a
  typed error enum, and a `TaskRepositoryStoring` dependency resolved per request.
  Choose GraphQL for read paths that need pagination or nested data, and REST for single-resource writes. Add its
  protocol to the consuming view model's initializer, never a concrete type.
- New persisted state: a protocol plus a concrete store, injected like the
  others. Use `UserDefaults` for non-secret preferences and the Keychain only
  for the credential.
- Anything with a branch in it: Core, not the App target, because the App target is
  untested by design.
- Anything needing AppKit (opening URLs, windows, status item): the App target,
  passed into Core as a closure.

## Tests

Core tests (swift-testing, in `Tests/LifeOSMenubarCoreTests`) use two
techniques, matching the two kinds of seams:

- **Client tests** (`GitHubIssueClientTests`, `GitHubIssueMutationClientTests`,
  `GitHubProjectFieldClientTests`, `TaskRepositoryValidatorTests`, and others)
  inject a `URLSession` with a stub `URLProtocol` into the real client and
  assert the request body, headers, pagination, and error mapping. They also
  check each client sends the configured repository and refuses to run when none
  is set.
- **Engine and view-model tests** (`IssueSyncEngineTests`,
  `TaskListViewModelTests`, `TaskDetailViewModelTests`,
  `QuickCaptureViewModelTests`, `SettingsViewModelTests`) inject in-memory fakes
  for the protocols above. `TaskListViewModelTests` covers the race handling
  (a refresh in flight during a repository change or sign-out, a queued refresh,
  and the menu bar publisher). `IssueSyncEngineTests` covers full versus delta
  refresh, the 24-hour reconcile, a failed refresh leaving the cache untouched,
  and project-date merging.

See [Test strategy](../testing/test-strategy.md) for the wider approach and
[GitHub API integration](../integrations/github-api.md) for the wire-level
details of each endpoint.
