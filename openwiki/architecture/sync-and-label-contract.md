---
okf_version: "0.1"
type: "Reference"
openwiki_generated: true
title: "Sync and label contract"
description: "How the app keeps a local issue cache in step with GitHub (watermarked delta sync with a full reconcile at least every 24 hours), what the cache file stores, and the one status:* / one priority:* label contract with its repair defaults."
tags: [sync, cache, labels, github-issues, architecture]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-30T08:08:37.846Z
sources:
  - id: openwiki-source-e82673c4c1ee2f8e344e94e2
    resource: repo://Sources/LifeOSMenubarApp/AppDelegate.swift
  - id: openwiki-source-5739e2149bcc649979706c60
    resource: repo://Sources/LifeOSMenubarCore/GitHubIssueClient.swift
  - id: openwiki-source-7cf88f32dcaafd492d378f1a
    resource: repo://Sources/LifeOSMenubarCore/GitHubIssueMutationClient.swift
  - id: openwiki-source-6ad6a3a568c75ba7fa30b4cd
    resource: repo://Sources/LifeOSMenubarCore/IssueCacheStore.swift
  - id: openwiki-source-f20b7bc525fa88183315f6ff
    resource: repo://Sources/LifeOSMenubarCore/IssueSyncEngine.swift
  - id: openwiki-source-8d7f0ad591ec0421d4f944af
    resource: repo://Sources/LifeOSMenubarCore/LabelRules.swift
  - id: openwiki-source-70ad5ab5f69004a59faf162a
    resource: repo://Sources/LifeOSMenubarCore/QuickCaptureViewModel.swift
  - id: openwiki-source-39b0ac0e502e36503f4ec035
    resource: repo://Sources/LifeOSMenubarCore/TaskDetailViewModel.swift
  - id: openwiki-source-1b2bc1fcb81cfb39ba97df65
    resource: repo://Sources/LifeOSMenubarCore/TaskListViewModel.swift
  - id: openwiki-source-d6b8deb0b3656cd61aee1951
    resource: repo://Sources/LifeOSMenubarCore/TaskRepositoryValidator.swift
  - id: openwiki-source-002317e3987edc1d80e364af
    resource: repo://Tests/LifeOSMenubarCoreTests/IssueSyncEngineTests.swift
  - id: openwiki-source-a1233e7d734935c051b0a6ed
    resource: repo://Tests/LifeOSMenubarCoreTests/LabelRulesTests.swift
generated: { by: "openwiki/0.9.0", at: "2026-11-30T08:08:37.846Z" }
---

# Sync and label contract

Two mechanisms in `LifeOSMenubarCore` keep the panel trustworthy: `IssueSyncEngine` (with `JSONIssueCacheStore`) decides how the local cache is refreshed from GitHub, and `LabelRules` guarantees every task carries exactly one status label and one priority label. For where these sit in the module layering see [Core layers](core-layers.md); for the user-level flow see [Issue sync and mutation](../workflows/issue-sync-and-mutation.md); for the label vocabulary see [Label contract](../concepts/label-contract.md) and the [glossary](../glossary.md).

## The label contract

The app treats two label families as a contract every task must satisfy:

| Family | Prefix | Cardinality | Repair default |
|--------|--------|-------------|----------------|
| Status | `status:` | exactly one | `status:inbox` (`LabelRules.defaultStatus`) |
| Priority | `priority:` | exactly one | `priority:p2` (`LabelRules.defaultPriority`) |

A label belongs to a family only if it has the prefix *and* something after it (`ContractLabelFamily.contains`), so a bare `status:` is an ordinary label.

`LabelRules` repairs tasks; it does not create label *definitions*. The thirteen definitions a task repo must already carry are `LabelRules.requiredLabelNames` — the six status sections plus `status:done`, the four priorities `p0`–`p3`, `type:task`, and `source:manual`. The list is derived from `TaskStatusSection` so the panel sections and the requirement cannot drift. `TaskRepositoryValidator` checks them before Settings will save a repo, and `scripts/bootstrap-task-repo.sh` creates them. Without the definitions, repair still writes the names, but filtering and grouping show empty sections ([the task-repo standard](../../docs/life-os-repo-standard.md)).

### One normalization pass

`LabelRules` is the only place the cardinality rule lives, and every write path goes through it. `changingStatus`, `changingPriority` and `editingNonContractLabel` all funnel through one private `normalized(_:status:priority:)` pass that:

- keeps the **first** `status:*` / `priority:*` slot position and drops later duplicates,
- substitutes the requested override into that slot (otherwise keeps the first existing value),
- appends the default at the end when a family is missing entirely,
- preserves non-contract labels and their order.

So changing only the status of a task that lacks a priority also adds `priority:p2`, and changing only the priority of a task with no status adds `status:inbox`. Swapping to the value already present is an exact no-op (`LabelRulesTests`).

Guards: `changingStatus` / `changingPriority` throw `invalidStatusLabel` / `invalidPriorityLabel` when the target is not in the right family. `editingNonContractLabel` trims the name, rejects blanks (`emptyLabel`), and refuses any `status:*` / `priority:*` label (`contractLabelRequiresDedicatedControl`) — a contract label can only change through its dedicated control. This is why the detail view has separate status and priority pickers, and why its generic label list only shows labels where `LabelRules.family(for:)` is `nil`.

Callers: `TaskDetailViewModel` (`changeStatus`, `changePriority`, `setNonContractLabel`, and `close`, which normalizes to `status:done`) and `QuickCaptureViewModel`, which builds new issues from `defaultLabels` (`status:inbox`, `type:task`, `source:manual`) plus the selected `priority:*`.

Non-contract families (`area`, `context`, `person`, `energy`, `estimate`, `type` — `TaskFilterFamily`) are metadata used for filtering. Filter values are discovered from the labels in the local cache, so a new value appears after the next sync.

## Status sections

`TaskStatusSection` maps one-to-one onto the status labels and fixes the panel section order: `inbox`, `next`, `active`, `waiting`, `scheduled`, `someday`. `TaskListPresentation.sections` filters to open issues matching the search query and active filter, then buckets them by status label. Multiple values **within** a filter family are OR'd; different families and the search text are AND'd. `status:done` is not a section, because a done task is closed and leaves the panel.

## Cache semantics

`IssueCacheSnapshot` is the unit of persistence:

| Field | Meaning |
|-------|---------|
| `issues` | open issues only |
| `lastSyncedAt` | the delta watermark |
| `lastFullSyncedAt` | when the last full reconcile started |
| `projectFieldAccess` | `.available`, `.missingScope` or `.unknown` for Project v2 reads |

`JSONIssueCacheStore` (behind the `IssueCacheStoring` protocol, which tests replace with an in-memory store) writes `issues.json` under `~/Library/Application Support/LifeOSMenubar/` as ISO-8601, pretty-printed, sorted-key JSON using an atomic write, creating the directory if needed. `load()` returns `nil` when no file exists. Decoding is tolerant of older files: `lastSyncedAt`, `lastFullSyncedAt` and `projectFieldAccess` are optional on read (access defaults to `.unknown`). A snapshot with no `lastFullSyncedAt` is treated as due for a full sync.

The cache is keyed by issue number only, so it has no notion of which repository it belongs to. `TaskListViewModel` therefore owns the invalidation rules (see below).

## The sync path

`IssueSyncEngine` is an `actor`; `refresh(token:)` is the whole read path.

<!-- openwiki: mermaid parse failed and this diagram was converted to a text fence so it does not break rendering. Fix the diagram source and restore the mermaid fence. Parser error: Heuristic: an unescaped angle bracket inside a label breaks rendering; rephrase the label. -->
```text
flowchart TD
  A[load snapshot or .empty] --> B{lastSyncedAt nil or lastFullSyncedAt >= 24h old?}
  B -- yes --> C[full: fetch OPEN issues, no watermark]
  B -- no --> D[delta: fetch OPEN+CLOSED updated since lastSyncedAt]
  C --> E[keep only open issues]
  D --> F[merge: replace updated, drop closed, preserve project fields]
  E --> G[fetch Project v2 fields]
  F --> G
  G --> H[apply by access level]
  H --> I[sort by number, stamp watermarks, save]
```

1. Load the existing snapshot (or `.empty`).
2. Decide full vs. delta. A **full** refresh happens when there is no `lastSyncedAt`, or when `lastFullSyncedAt` is missing or at least `fullRefreshInterval` (default 24 h, injectable for tests) old. Otherwise `lastSyncedAt` is sent as the watermark.
3. Fetch issues through `GitHubIssueFetching` (GraphQL). A full fetch asks for `OPEN` issues only; a delta fetch (`updatedAfter` set) asks for `OPEN` and `CLOSED` and filters with `since`, so closures can be removed from the cache.
4. Fetch Project v2 fields if a `projectFieldClient` is configured. This happens on **every** refresh, even when the issue delta is empty, so date changes made in the project apply without an issue update.
5. Merge. Full: keep only `.open` from the response. Delta: start from the cached open issues, replace updated ones (keeping their already-known project fields via `preservingProjectFields(from:)`), add new ones, and remove anything that came back `.closed`.
6. Apply project fields by access level: `.available` overwrites each issue's fields (issues absent from the result get empty fields); `.missingScope` clears all of them; `.unknown` leaves them untouched. With no project client, issues are unchanged.
7. Sort by issue number and save. `lastSyncedAt` becomes the refresh *start* time (never moving backwards); `lastFullSyncedAt` is stamped only on a full refresh and otherwise carried over; `projectFieldAccess` takes the new result's value or the previous one when there is no project client.

The periodic full reconcile is the important subtlety: a watermark-only sync cannot see repo-wide label renames or other label-metadata edits that do not bump an issue's `updatedAt`, so without it the cache could stay stale indefinitely. Using the refresh start time as the watermark means issues updated during the fetch are re-fetched next time rather than missed.

### Failure posture

`refresh` throws before saving if either fetch fails, so a failed refresh leaves the last good snapshot untouched and no save happens (`failedRefreshLeavesExistingCacheUntouched`). The view model loads the cache in its initializer, so tasks stay visible through a network failure, and the error is surfaced as `errorMessage`. A missing Project scope is not a failure: normal issue refresh still works and stale dates are cleared.

## Scheduling and invalidation (`TaskListViewModel`)

- **Triggers:** panel open, a five-minute background loop (`startBackgroundRefresh`, default 300 s), the panel's Refresh action, after quick capture, and after a repository change. Each asks for a fresh token first.
- **Overlap:** a refresh requested while one is running is *queued* (latest token wins), not dropped, so a request made right after a repository change is not swallowed by the old repository's refresh.
- **Repository change:** `resetForRepositoryChange()` empties issues, clears both watermarks and project access, and saves `.empty`, bumping a generation counter. A refresh that finishes under an older generation has its snapshot discarded (`discardStaleSnapshot` clears the cache and watermarks again), otherwise the new repo would get a delta against the old repo's watermark and stale tasks would survive until the 24 h reconcile.
- **Sign-out:** `clearCachedTasks()` does the same for accounts, dropping queued tokens and saving `.empty`, so the next sign-in starts with a full fetch.
- **Local reconcile:** `reconcileRemoteIssue` applies a mutation result to the in-memory list and saves it, leaving watermarks unchanged.

## Mutations

Mutations go through REST (`GitHubIssueMutationClient`, PATCH for updates), not GraphQL.

- Every mutation sends the **complete normalized label set**, not a delta.
- Closing a task sends `status:done`, the normalized labels, and the closed state in **one** request.
- `updateIssue` skips the request when the labels are unchanged and no state change is requested, and refuses to run before the latest detail has loaded or while another mutation is in flight.
- Local state is updated only after GitHub accepts the change; there is no optimistic UI. The returned issue keeps its previously known project fields.
- Quick capture creates with the default labels plus `priority:*`. A failed create keeps the draft for retry; success resets it.

## Project v2 fields

Read-only. Each sync reads **Due Date** and **Defer Until** from the Project v2 items attached to open issues. The Today view is due today or overdue, minus anything deferred to a later date. Project reads need the `read:project` scope; without it sync, filtering, detail actions and quick capture keep working, `projectFieldAccess` becomes `.missingScope`, and the UI shows a remediation message. The app never sends a Project v2 mutation.

## Tests worth knowing

- `IssueSyncEngineTests`: initial full refresh keeps only open issues and stamps both watermarks; delta uses the watermark, merges and drops closed issues while leaving `lastFullSyncedAt`; full reconcile after 24 h + 1 s sends no watermark; failed refresh does not save; project dates apply with an empty issue delta; missing scope clears dates.
- `LabelRulesTests`: status swap removes every previous status and keeps other labels; missing/duplicate families are repaired with the defaults; same-value swaps are exact no-ops; contract labels are rejected by the generic editor.

## Safe-change notes

- Any new code path that writes labels must use `LabelRules`, not assemble label arrays by hand.
- Adding a required label means updating `TaskStatusSection` or `requiredLabelNames`, the bootstrap script and the repo standard together.
- Anything that changes which repo or account the cache represents must clear the watermarks as well as the issues.
