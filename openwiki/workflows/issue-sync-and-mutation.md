---
type: Workflow
title: Issue sync, filtering, and mutation flow
description: End-to-end flow of how the panel refreshes issues through TaskListViewModel, IssueSyncEngine, the GitHub clients and the cache into the menu bar count, how close/status/priority mutations update local state only after GitHub accepts them, and how filters persist and fail.
tags: [workflow, sync, mutation, filters, menu-bar-count, github-issues]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-30T08:08:37.846Z
sources:
  - id: openwiki-source-e82673c4c1ee2f8e344e94e2
    resource: repo://Sources/LifeOSMenubarApp/AppDelegate.swift
  - id: openwiki-source-a87b8213e4147b779bca70c1
    resource: repo://Sources/LifeOSMenubarApp/PanelView.swift
  - id: openwiki-source-33a7895eb1e0aa5a3ceeea4f
    resource: repo://Sources/LifeOSMenubarApp/StatusItemController.swift
  - id: openwiki-source-1eab9f3fe11c962a7c7cacbe
    resource: repo://Sources/LifeOSMenubarApp/TaskDetailView.swift
  - id: openwiki-source-7cf88f32dcaafd492d378f1a
    resource: repo://Sources/LifeOSMenubarCore/GitHubIssueMutationClient.swift
  - id: openwiki-source-f20b7bc525fa88183315f6ff
    resource: repo://Sources/LifeOSMenubarCore/IssueSyncEngine.swift
  - id: openwiki-source-8d7f0ad591ec0421d4f944af
    resource: repo://Sources/LifeOSMenubarCore/LabelRules.swift
  - id: openwiki-source-57278201813469d6058aa133
    resource: repo://Sources/LifeOSMenubarCore/MenuBarCountPreferenceStore.swift
  - id: openwiki-source-39b0ac0e502e36503f4ec035
    resource: repo://Sources/LifeOSMenubarCore/TaskDetailViewModel.swift
  - id: openwiki-source-f7615a16e58d0886a3fa47b7
    resource: repo://Sources/LifeOSMenubarCore/TaskFilter.swift
  - id: openwiki-source-36ef7791541e752ec072cba6
    resource: repo://Sources/LifeOSMenubarCore/TaskFilterStore.swift
  - id: openwiki-source-1b2bc1fcb81cfb39ba97df65
    resource: repo://Sources/LifeOSMenubarCore/TaskListViewModel.swift
generated: { by: "openwiki/0.9.0", at: "2026-11-30T08:08:37.846Z" }
---

# Issue sync, filtering, and mutation flow

This page follows data through the app in the order a user experiences it: a refresh pulls issues from GitHub into a local cache, the panel and the menu bar badge render from that cache, filters narrow the view, and mutations go back to GitHub before anything local changes. The mechanics of the delta/full sync and the label rules are specified in [Sync and label contract](../architecture/sync-and-label-contract.md) and [Label contract](../concepts/label-contract.md); the HTTP details are in [GitHub API](../integrations/github-api.md). This page is about how the pieces are wired together and what happens when a step fails.

## Cast of components

| Component | Role |
|-----------|------|
| `TaskListViewModel` (main actor) | Owns the visible `issues`, `lastSyncedAt`, `projectFieldAccess`, errors, the active/saved filters and the refresh schedule. It is the single place the UI reads task state from. |
| `IssueSyncEngine` (actor) | The read path: decides full vs. delta, calls the issue and project-field clients, merges, and writes the cache. |
| `GitHubGraphQLIssueClient` / `GitHubGraphQLProjectFieldClient` | Fetch issues and Project v2 dates (behind `GitHubIssueFetching` / `GitHubProjectFieldFetching`). |
| `JSONIssueCacheStore` | Persists `IssueCacheSnapshot` as `issues.json` in Application Support (behind `IssueCacheStoring`). |
| `TaskDetailViewModel` | Per-task detail and mutation state; calls `GitHubRESTIssueClient` (`GitHubIssueMutating`) and `LabelRules`. |
| `JSONTaskFilterStore` | Persists active and saved filters as `filters.json` (behind `TaskFilterStoring`). |
| `StatusItemController` | Renders the menu bar badge from `TaskListViewModel.menuBarCountPublisher`. |

`AppDelegate` composes these once at launch: one `JSONIssueCacheStore` is shared by the view model and the sync engine, and the settings view model receives closures that clear the task list on sign-out and on repository change.

## Refresh flow

```mermaid
sequenceDiagram
  participant UI as Panel or timer
  participant VM as TaskListViewModel
  participant SE as IssueSyncEngine
  participant GQL as GraphQL clients
  participant C as JSONIssueCacheStore
  participant SI as StatusItemController

  UI->>VM: refresh(token)
  VM->>SE: refresh(token)
  SE->>C: load()
  SE->>GQL: fetchIssues(updatedAfter or nil)
  SE->>GQL: fetchProjectFields()
  SE->>SE: merge issues and apply project fields
  SE->>C: save(snapshot)
  SE-->>VM: snapshot
  VM->>VM: apply(snapshot) if repository generation unchanged
  VM-->>SI: issues and projectFieldAccess publish
  SI->>SI: recompute count and redraw badge
```

Caption: A successful refresh writes the cache first, then publishes new state that the status item turns into the badge number.

### What triggers a refresh

- App launch (`AppDelegate` calls `refresh` immediately and starts `startBackgroundRefresh`, a loop that sleeps 300 seconds by default).
- Opening the panel (`onPanelOpen`), and the panel's Refresh button.
- After a quick-capture window creates an issue (it reconciles the new issue locally and then refreshes).
- After the task repository changes and the user is signed in.

Every caller obtains the token via `settingsViewModel.freshAccessToken()`, which can renew an expiring token first; the background loop awaits that provider before each tick's refresh.

### Behaviour inside `TaskListViewModel.refresh`

- **Initial state comes from disk.** The initializer loads the cache and the saved filters without any network call, so the panel and badge are populated before the first refresh finishes. A cache load failure sets `errorMessage` rather than throwing.
- **Overlap is queued, not dropped.** If `isRefreshing` is already true, the token is stored in `queuedRefreshToken` and the running refresh loops once more when it finishes. The latest queued token wins.
- **Blank tokens are a soft error.** `performRefresh` trims the token; an empty one sets `errorMessage` ("Add a GitHub token in Settings…") and leaves the existing issues alone.
- **Repository generation guard.** Each refresh records `repositoryGeneration` when it starts. If `resetForRepositoryChange()` or `clearCachedTasks()` bumped it in the meantime, a successful result is not applied; instead `discardStaleSnapshot()` empties memory and re-saves `.empty`, because the engine has already written the old repository's snapshot (with its watermark) to disk. A failure under a stale generation is ignored silently.
- **Failure keeps the last good data.** `IssueSyncEngine.refresh` throws before saving if either fetch fails, so the cache and the visible list stay as they were; only `errorMessage` changes, and a later success clears it. The panel shows it as a non-blocking notice.

### Inside the engine

`IssueSyncEngine.refresh` performs a full refresh (open issues only, no watermark) when no `lastSyncedAt` exists or `lastFullSyncedAt` is absent or at least 24 hours old; otherwise it asks for issues updated since `lastSyncedAt`, including closed ones so they can be dropped. The project-field fetch runs on every refresh, so Due/Defer changes apply even with an empty issue delta. The saved watermark is the refresh start time, never moving backwards. The full contract, including how `.available`, `.missingScope` and `.unknown` project access are applied, is in [Sync and label contract](../architecture/sync-and-label-contract.md#the-sync-path).

## Menu bar count

The badge is derived, not stored. `MenuBarCount` has three choices: `today`, `inbox`, `off`. The choice is persisted by `UserDefaultsMenuBarCountPreferenceStore` under the `menuBarCount` key, with a fallback chain: a valid stored string, otherwise the legacy `todayBadgeEnabled` Bool (true maps to Today, false to Off), otherwise Today. Saving the new setting removes the legacy key.

`StatusItemController` subscribes to `TaskListViewModel.menuBarCountPublisher(for:)`, passing `settingsViewModel.$menuBarCount`. The rules:

- The count describes the whole repository. Panel search text and filters never change it.
- **Today** counts the Today presentation (due today or overdue, not deferred past today) but is `0` unless `projectFieldAccess == .available`: without `read:project` the dates are unknown rather than absent, so the badge reports nothing rather than a misleading number.
- **Inbox** counts open issues in the `status:inbox` section; **Off** is always `0`.
- The publisher is built with `CombineLatest3($issues, $projectFieldAccess, setting)` and computes from the *emitted values*, never from the properties. `@Published` emits before the property is assigned, so reading the property inside the pipeline would use stale data and leave, for example, the Today badge at 0 after a refresh that gained `read:project`.
- The status item skips redraws when count and kind are unchanged, shows a plain checkmark icon at 0, caps the display at "99+", and sets a VoiceOver label that says what is counted.

## Filtering and its persistence

Filters are label-based. `TaskFilterFamily` covers eight families (`status`, `priority`, `area`, `context`, `person`, `energy`, `estimate`, `type`); a label belongs to a family only when it has the `family:` prefix and a non-empty value. `TaskFilterSelection` stores a set of label names per family; its initializer and `toggle` reject names outside the family and remove empty families. `TaskFilterPredicate.matches` ORs values within a family and ANDs across families; an empty selection matches everything. Offered filter values come from `availableLabels(in:)` over the cached issues, so a label value appears in the filter UI only after a synced issue carries it.

`TaskListViewModel` is the only writer:

- `toggleFilter`, `clearFilters` (no-op if already empty), `saveCurrentFilter(named:)`, `applySavedFilter(id:)` and `deleteSavedFilter(id:)` each mutate in-memory state and then call `persistFilters()` immediately, writing `TaskFilterStoreSnapshot(activeSelection, savedFilters)`.
- Saved-filter names are trimmed; blank names are rejected (returns `false`), and a name matching an existing one case-insensitively overwrites that entry in place, keeping its `id`.
- `JSONTaskFilterStore` writes pretty-printed, sorted-key JSON atomically to `~/Library/Application Support/LifeOSMenubar/filters.json`; `load()` returns `nil` when the file is absent.
- **Failure handling is separate from sync errors.** A failed load at launch or failed save sets `filterErrorMessage` ("Filters could not be loaded/saved…"), which the panel shows in its own notice; in-memory filtering keeps working. A later successful save clears it. Filters are not cleared on repository change or sign-out, because they are label-name based, not repository data.
- Presentation then applies search text and the active filter together to build sections (`sections`) or the Today list (`todayIssues`).

## Mutation flow

Mutations never edit local state optimistically. The sequence for a status change, priority change, label edit, or close is:

```mermaid
sequenceDiagram
  participant V as TaskDetailView
  participant D as TaskDetailViewModel
  participant L as LabelRules
  participant R as GitHubRESTIssueClient
  participant P as PanelView
  participant T as TaskListViewModel
  participant C as JSONIssueCacheStore

  V->>D: close or changeStatus or changePriority
  D->>L: compute normalized label set
  alt no label change and no state change
    D-->>V: current issue, no request
  else change needed
    D->>R: PATCH issue with full labels and optional state
    alt GitHub accepts
      R-->>D: updated issue
      D->>D: issue = response keeping project fields
      D-->>V: updated issue
      V->>P: onIssueUpdated
      P->>T: reconcileRemoteIssue
      T->>C: save(updated list)
    else rejected or failed
      R-->>D: error
      D->>D: errorMessage only
      D-->>V: nil
    end
  end
```

Caption: The detail model and the task list change only on a successful GitHub response; errors surface as a message and leave both untouched.

Key points:

1. **Pre-flight.** `TaskDetailViewModel.updateIssue` refuses to run until `load` has fetched the latest detail (`hasLoadedDetail`), and silently ignores a second call while `isMutating`. Comments have the same guards, plus an empty-draft check.
2. **Label computation is delegated.** `changeStatus`, `changePriority` and `setNonContractLabel` call `LabelRules.changingStatus`, `changingPriority` and `editingNonContractLabel`; validation errors (wrong family, blank label, trying to edit a `status:*`/`priority:*` label through the generic editor) become `errorMessage` without a request. `close` normalizes to `status:done`.
3. **No-op short-circuit.** If no state change is requested and the normalized labels equal the current ones, the current issue is returned with no network call.
4. **One request, whole label set.** `GitHubRESTIssueClient.updateIssue` sends `PATCH /repos/{owner}/{repo}/issues/{n}` with the complete `labels` array and, only for a close, `state`. Closing therefore sets `status:done` and `closed` atomically in a single call. The repository comes from the configured `TaskRepositoryStoring` on each request, and an unconfigured repo throws instead of guessing.
5. **Failure mapping.** Empty token, non-HTTP responses, `401` (`rejected`, "check that it can write to the repository"), other non-2xx (`requestFailed(statusCode:)`), invalid timestamps and unknown issue states all throw `GitHubIssueMutationClientError`. The detail model stores the message in `errorMessage` and returns `nil`; `issue` is unchanged, and for comments the draft and existing thread are kept.
6. **Accepted.** The server's returned issue replaces `issue`, preserving project fields via `preservingProjectFields(from:)` because the REST response has none. The view then calls `onIssueUpdated`; `PanelView` forwards to `TaskListViewModel.reconcileRemoteIssue` and, if the issue is still open, keeps the detail view pointed at it. A closed result returns the user to the list.
7. **Reconciling locally.** `reconcileRemoteIssue` removes closed issues, replaces an existing one (keeping project fields), or appends an unknown one (this is also how newly captured issues appear immediately), sorts by number, and saves the cache with the *existing* `lastSyncedAt` and `lastFullSyncedAt`. Watermarks are deliberately untouched, so the next delta sync still re-fetches anything changed. If the save fails, `errorMessage` says the task changed on GitHub but the cache could not be saved; the in-memory list is still updated.

`TaskDetailView` also calls `onIssueUpdated` after a successful `load`, so opening a task refreshes that task's entry in the list from the freshly fetched detail.

## Failure and invariants at a glance

| Situation | Result |
|-----------|--------|
| Refresh network or API error | Last good snapshot stays visible and on disk; `errorMessage` shown; badge unchanged |
| Missing `read:project` scope | Not an error; dates cleared, Today badge is 0, a panel notice explains the scope |
| Repo changed or signed out during a refresh | Result discarded and cache cleared again; queued refresh dropped on sign-out |
| Mutation rejected | No local change; message in the detail view; draft preserved for comments |
| Cache write fails after a successful mutation | Memory updated, `errorMessage` reports the unsaved cache |
| Filter store read/write fails | `filterErrorMessage` only; in-memory filters keep working |

## Extending safely

- New write paths should build labels through `LabelRules` and return the server's response through `onIssueUpdated`, not mutate `issues` directly.
- Anything that changes which repository or account the cache represents must go through `resetForRepositoryChange()` or `clearCachedTasks()` so the generation guard and both watermarks are reset.
- A new menu bar count kind requires a `MenuBarCount` case, a branch in the private `menuBarCount(for:issues:projectFieldAccess:)`, a status-item accessibility label, and a picker title.
- Add a new filter family by extending `TaskFilterFamily` and keep `TaskFilterStoreSnapshot` decodable for filters already saved in `filters.json`.

## Tests that pin this behaviour

Under `Tests/LifeOSMenubarCoreTests/` (see [Test strategy](../testing/test-strategy.md)):

- `IssueSyncEngineTests`: full vs. delta vs. 24-hour reconcile, failed refresh leaves the cache untouched, project dates with an empty delta, missing scope.
- `TaskListViewModelTests`: cached load without network, refresh failure keeping tasks, stale-generation discard for repository change and sign-out, queued refresh, filter persistence and saved-filter lifecycle, reconcile of update/close/insert, menu bar count variants including the publisher using emitted values.
- `TaskDetailViewModelTests`: mutation failure leaves the issue unchanged, close sends one contract-safe update, no-op sends no request, comment draft handling.
- `GitHubIssueMutationClientTests`: close as one PATCH with labels and state, label-only update omits state, validation failure surfaces, configured repository is used.
- `TaskFilterTests` and `TaskFilterStoreTests`: OR-within/AND-across semantics, normalized toggling, JSON round trip.
- `MenuBarCountPreferenceStoreTests`: default, legacy toggle migration, unknown stored value fallback.
