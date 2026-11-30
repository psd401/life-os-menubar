---
type: Concept
title: Label contract and the task-repo standard
description: What a GitHub repo must contain to be a Life OS task repo (13 required labels, optional Project v2 date fields), how LabelRules.requiredLabelNames is the single source of truth, how task labels are normalized and repaired, and what the app does when no repo is configured.
tags: [label-contract, task-repo, labels, validation, project-v2, bootstrap]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-30T08:08:37.846Z
sources:
  - id: openwiki-source-9157c31c7407b97014266d1f
    resource: repo://docs/life-os-repo-standard.md
  - id: openwiki-source-e43d639ec54280e4f2a258d5
    resource: repo://scripts/bootstrap-task-repo.sh
  - id: openwiki-source-5739e2149bcc649979706c60
    resource: repo://Sources/LifeOSMenubarCore/GitHubIssueClient.swift
  - id: openwiki-source-7cf88f32dcaafd492d378f1a
    resource: repo://Sources/LifeOSMenubarCore/GitHubIssueMutationClient.swift
  - id: openwiki-source-bbca3453a896be49c55613aa
    resource: repo://Sources/LifeOSMenubarCore/GitHubProjectFieldClient.swift
  - id: openwiki-source-8d7f0ad591ec0421d4f944af
    resource: repo://Sources/LifeOSMenubarCore/LabelRules.swift
  - id: openwiki-source-239109da73d53fe1203505e0
    resource: repo://Sources/LifeOSMenubarCore/LifeOSIssue.swift
  - id: openwiki-source-14a9eb65160e834d6b7168de
    resource: repo://Sources/LifeOSMenubarCore/ProjectFields.swift
  - id: openwiki-source-f2941cda923bbf5e92919d9f
    resource: repo://Sources/LifeOSMenubarCore/SettingsViewModel.swift
  - id: openwiki-source-85398d5cdd35de9f7b3bcf8c
    resource: repo://Sources/LifeOSMenubarCore/TaskRepository.swift
  - id: openwiki-source-d6b8deb0b3656cd61aee1951
    resource: repo://Sources/LifeOSMenubarCore/TaskRepositoryValidator.swift
generated: { by: "openwiki/0.9.0", at: "2026-11-30T08:08:37.846Z" }
---

# Label contract and the task-repo standard

Life OS Menubar uses the issues of one GitHub repository as its task list. That repository has to follow a small standard: a fixed set of label definitions, plus optional Project v2 date fields. The app **validates** the standard and **repairs individual tasks** against it. It never creates label definitions in the repository. That is a deliberate bootstrap step, described in [decision 0005](../decisions/0005-configurable-task-repo.md) and the [task-repo setup workflow](../workflows/task-repo-setup.md). The human-facing version of the standard is `docs/life-os-repo-standard.md`. For how labels flow through sync and mutation, see [Sync path and the label contract](../architecture/sync-and-label-contract.md). Terms are defined in the [glossary](../glossary.md).

## What a task repo must contain

- **A repository** the token can read, with issues enabled. Nothing else about it matters: no code, branches, or README. Private is recommended. Exactly one repository is configured per install.
- **Thirteen label definitions**, matched by name case-insensitively. Colors and descriptions are free.

| Group | Labels |
|-------|--------|
| Status sections (panel order) | `status:inbox`, `status:next`, `status:active`, `status:waiting`, `status:scheduled`, `status:someday` |
| Terminal status | `status:done` (not a panel section; a done task is closed, but closing writes the label) |
| Priority | `priority:p0`, `priority:p1`, `priority:p2`, `priority:p3` |
| Extras | `type:task`, `source:manual` |

- **Optional Project v2 date fields** named exactly `Due Date` and `Defer Until`. They drive the Today view. The app reads them and never mutates a Project. Without them, or without a token that can read Projects, sync, filtering, detail actions and quick capture still work, and only Today is empty or unavailable.
- **Optional label families** such as `area:`, `context:`, `person:`, `energy:` and `estimate:`. These are not part of the contract. Their filter chips are discovered from the labels that issues actually carry.

## `LabelRules.requiredLabelNames` is the single source of truth

The required set is one Swift array in `LabelRules.swift`. It is built as:

1. `TaskStatusSection.allCases.map(\.labelName)`, the six panel sections,
2. plus `status:done`,
3. plus `priority:p0` to `priority:p3`,
4. plus `type:task` and `source:manual`.

Deriving the status part from `TaskStatusSection` means the panel's sections and the required list cannot drift apart. Adding a section automatically adds a required label. Two other places consume the list or restate it:

- `TaskRepositoryValidator` filters the list against what the repo has, so the order of its report follows the contract order (status, then priority, then extras), not GitHub's order.
- `scripts/bootstrap-task-repo.sh` keeps its own `LABELS` table (name, color, description) that is written to match `requiredLabelNames`. It is a hand-maintained copy, so changing the Swift array means updating the script and `docs/life-os-repo-standard.md` too. The repo standard doc also hardcodes the count "thirteen".

## Normalization and repair of task labels

`LabelRules` enforces the cardinality rule: every task has **exactly one `status:*` and exactly one `priority:*` label**. A label belongs to a family only if it has the prefix and something after it. A bare `status:` does not count (`ContractLabelFamily.contains`).

All write paths go through one private `normalized(_:status:priority:)` pass, reached through three public entry points.

| Entry point | Effect |
|-------------|--------|
| `changingStatus(in:to:)` | Requires a `status:*` argument, otherwise throws `invalidStatusLabel`. Substitutes it into the status slot. |
| `changingPriority(in:to:)` | The same for `priority:*` (`invalidPriorityLabel`). |
| `editingNonContractLabel(in:label:isSelected:)` | Adds or removes an ordinary label. It trims whitespace and rejects empty names (`emptyLabel`). It rejects any `status:*` or `priority:*` name (`contractLabelRequiresDedicatedControl`). |

The normalization pass:

- keeps the first status label and the first priority label in the position where they first appeared, and drops duplicates,
- takes the requested override if there is one. Otherwise it keeps the existing label, or falls back to the **default** if the family is absent: `status:inbox` and `priority:p2`,
- appends a default at the end if the family was missing entirely,
- preserves all other labels and their order.

So a task with no status or priority label is repaired on its next write, not reported as an error. This repairs *tasks*. It never creates a label definition. If the repo lacks the definition, GitHub can still accept the write, but filtering and sections will not behave as intended, which is why validation exists. Contract labels can change only through their dedicated controls, which is why the task detail has separate status and priority pickers rather than a free-form label editor.

## Validating a repository

`TaskRepositoryValidator` lists labels via `GET /repos/{owner}/{repo}/labels` with `per_page=100`. It follows pages until a short page, with a guard of 100 pages. It lowercases both sides and returns a `TaskRepositoryValidationReport` whose `missingLabels` is the ordered difference from `requiredLabelNames`. `isConforming` means the list is empty.

The one call proves reachability and conformance at once. HTTP errors map to distinct user-facing errors:

| Status | Error |
|--------|-------|
| empty token | `emptyToken` |
| 401 | `rejected` |
| 403 | `forbidden` |
| 404 | `repositoryNotFound` ("does not exist, or this token cannot see it") |
| other non-2xx | `requestFailed` |
| undecodable body | `invalidResponse` |

```mermaid
flowchart TD
  A["Settings: Save and validate repository"] --> B["TaskRepository.parse"]
  B -->|"bad slug"| X["invalid state with message"]
  B --> C["TaskRepositoryValidator.validate"]
  C -->|"HTTP or token error"| X
  C --> D{"missingLabels empty?"}
  D -->|"no"| Y["invalid: lists missing labels, points to bootstrap"]
  D -->|"yes"| E["store saveRepository"]
  E --> F["valid, onRepositoryChange(repo)"]
```

Control flow of `SettingsViewModel.saveAndValidateRepository`: a repository is stored only after it passes every check.

The key ordering invariant is in `SettingsViewModel.saveAndValidateRepository`: the repository is written to the store **only after** the report conforms. A failing or non-conforming repo is never saved, so the app never syncs against one it would misread. A generation counter discards results from a superseded validation. The missing-labels message names each missing label and points at the bootstrap. `clearRepository` removes the stored value and reports the repository as unconfigured.

Slugs are parsed by `TaskRepository.parse`. It accepts `owner/repo` and also a pasted `github.com` URL, with or without `https://`, `www.`, a trailing slash, or `.git`. It rejects empty input, anything that is not exactly two non-empty parts, characters GitHub does not allow, and the names `.` and `..`.

## Bootstrapping

`scripts/bootstrap-task-repo.sh --repo owner/repo [--dry-run] [--force]` runs `gh label create` once per entry in its `LABELS` table:

- `--dry-run` prints the commands and contacts nothing. `gh` is not required in that mode.
- A label that already exists is reported as `exists` and left alone. With `--force`, color and description are overwritten.
- Any other failure is printed as `FAILED`, counted, and makes the script exit non-zero.
- The `--repo` value must match an `owner/repo` pattern, or the script exits with an error.

The app and the script are intentionally separate. Creating labels needs write access, and the app asks for the least it can. A fine-grained token with Issues read and write on that one repository is enough for everything except Today.

## Not-configured behavior

There is **no default repository anywhere in the app**. A shipped default would point every new install at someone else's repo. An unconfigured install is therefore an explicit state:

- `TaskRepositoryStoring.requireRepository()` throws `TaskRepositoryConfigurationError.notConfigured`: "No task repository is configured. Open Settings and enter your task repo as owner/repo."
- The issue, issue-detail, mutation and project-field clients all call `requireRepository()` **per request**, not at construction. Saving or clearing the setting takes effect without rebuilding the composition root.
- `UserDefaultsTaskRepositoryStore` keeps the slug as a plain `owner/repo` string in `UserDefaults` (key `taskRepository`), not in the Keychain, because a slug is not a secret. A stored value that no longer parses is treated as **unconfigured**, not as an error, so the first-run state is shown, which is the one place that can fix it.
- `SettingsViewModel.isRepositoryConfigured` drives the UI. The panel checks it to show the first-run state, and Settings uses it for the clear control and for guidance.

## Project v2 fields in the contract

`GitHubGraphQLProjectFieldClient` reads the `Due Date` and `Defer Until` date field values by exact name from the first 100 project items of each open issue, paginating issues 100 at a time. Per issue, the first non-empty value across its project items wins. A malformed date throws `invalidDate`. If GraphQL errors mention `read:project` (or both "project" and "scope"), the client returns `ProjectFieldFetchResult.missingScope` instead of failing, so sync degrades gracefully. `ProjectDate` parses only strict `YYYY-MM-DD` calendar-valid dates.

`TodayTaskPresentation` then includes an open issue only if its due date is today or earlier and its `deferUntil` is not later than today. It sorts by due date, then by priority rank from the `priority:pN` label, then by most recent update, then by issue number.

## Where to look when changing the contract

- Adding or renaming a required label: change `TaskStatusSection` or `LabelRules.requiredLabelNames`, then `scripts/bootstrap-task-repo.sh`, `docs/life-os-repo-standard.md`, and the label-contract text in the [sync architecture page](../architecture/sync-and-label-contract.md).
- Tests: `LabelRulesTests` (normalization), `TaskRepositoryTests` (slug parsing and store), `TaskRepositoryValidatorTests` (pagination, ordering and HTTP errors), `SettingsViewModelRepositoryTests` (save-only-when-conforming), `ProjectFieldsTests` and `GitHubProjectFieldClientTests` (dates and scope).
