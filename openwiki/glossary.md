---
okf_version: "0.1"
type: "Reference"
openwiki_generated: true
title: "Glossary"
description: "Definitions of the task-model, label-contract, sync, and process terms used in life-os-menubar: contract labels, required labels, status sections, watermarks, full reconcile, and more."
tags: [glossary, labels, label-contract, sync, task-model]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-30T08:08:37.846Z
sources:
  - id: openwiki-source-f20b7bc525fa88183315f6ff
    resource: repo://Sources/LifeOSMenubarCore/IssueSyncEngine.swift
  - id: openwiki-source-8d7f0ad591ec0421d4f944af
    resource: repo://Sources/LifeOSMenubarCore/LabelRules.swift
  - id: openwiki-source-239109da73d53fe1203505e0
    resource: repo://Sources/LifeOSMenubarCore/LifeOSIssue.swift
  - id: openwiki-source-57278201813469d6058aa133
    resource: repo://Sources/LifeOSMenubarCore/MenuBarCountPreferenceStore.swift
  - id: openwiki-source-f7615a16e58d0886a3fa47b7
    resource: repo://Sources/LifeOSMenubarCore/TaskFilter.swift
generated: { by: "openwiki/0.9.0", at: "2026-11-30T08:08:37.846Z" }
---

# Glossary

Terms used in this repo's code, issues, and wiki. For how the label rules behave
end to end, see [Label contract](concepts/label-contract.md); for orientation,
start at the [quickstart](quickstart.md).

## Task model

**Task** — a GitHub issue in the task repo. The app never stores a task that does
not exist as an issue.

**Task repo** — the GitHub repo whose issues are the task list. Configured per
install as `owner/repo` (`TaskRepository`, stored in `UserDefaults`); there is no
default, and the clients throw `TaskRepositoryConfigurationError.notConfigured`
when none is set. What a conforming repo must contain is
[the task-repo standard](../docs/life-os-repo-standard.md); see
[decision 0005](decisions/0005-configurable-task-repo.md).

**Required label** — one of the thirteen label *definitions* a task repo must
already have (`LabelRules.requiredLabelNames`): the six `status:` section labels,
`status:done`, `priority:p0`–`priority:p3`, `type:task`, and `source:manual`.
The list is derived from `TaskStatusSection` so the panel and the list cannot
drift. `status:done` is not a panel section (a done task is closed) but closing a
task writes it. `TaskRepositoryValidator` checks the definitions before Settings
saves a repo; the app never creates them (the bootstrap script in `scripts/`
does, and a test holds it to this list).

**Contract label** — a label in the `status:` or `priority:` family
(`ContractLabelFamily`; a label only belongs to a family if something follows the
prefix, so a bare `status:` does not count). Exactly one of each must be present
on every task. `LabelRules` normalizes to that on every mutation, keeping the
first existing value of each family in place and repairing a missing one to
`LabelRules.defaultStatus` (`status:inbox`) / `LabelRules.defaultPriority`
(`priority:p2`). Contract labels can only be changed through their dedicated
status or priority control: the generic label editor rejects them with
`LabelRulesError.contractLabelRequiresDedicatedControl`.

**Non-contract label** — any other label. The families the filter UI understands
are `area`, `context`, `person`, `energy`, `estimate`, and `type`; the same
`TaskFilterFamily` enum also lists `status` and `priority`. Values are discovered
from the local cache, not hardcoded. `source:` is a required label definition
but not a filter family.

**Status section** — one of the six panel sections, in fixed order: Inbox, Next,
Active, Waiting, Scheduled, Someday (`TaskStatusSection`). Each maps to
`status:<name>`. Only open issues appear in the panel.

**Today** — the derived view of open tasks due today or overdue, excluding tasks
deferred to a later date. Drives the menu bar badge when Settings → Menu bar
count is Today (the other choices are Inbox and Off; `MenuBarCount`).

**Project fields** — the Due Date and Defer Until date fields on the GitHub
Project v2 items attached to open issues. Read-only; requires the `read:project`
token scope. See `ProjectFields`.

## Sync

**Snapshot** — `IssueCacheSnapshot`: the cached issue list plus the
`lastSyncedAt` and `lastFullSyncedAt` watermarks and the project-field access
level. Persisted as `issues.json` under
`~/Library/Application Support/LifeOSMenubar/`.

**Watermark** — `lastSyncedAt`, sent as `updatedAfter` so a refresh fetches only
changed issues.

**Delta refresh** — a watermarked fetch. Includes closed issues so closures can be
evicted from the cache.

**Full reconcile** — an unwatermarked fetch, run on first sync and at least every
24 hours (`IssueSyncEngine`'s `fullRefreshInterval`). Necessary because label
metadata changes (a repo-wide rename) need not bump an issue's `updatedAt`, so a
delta-only cache could stay stale forever.

**Project-field access** — `.available`, `.missingScope`, or `.unknown`. Decides
whether project dates are applied, cleared, or left untouched on merge.

## Repo and process

**DoD / verify gate** — the Definition of Done in `.psd/verify.json`: the build,
lint, and test commands that must pass. Mirrors CI.

**Evidence bar** — what a PR body must show for the change to be reviewable.
Defined in [AGENTS.md](../AGENTS.md).

**SHA pinning** — pinning a GitHub Action to a full commit SHA instead of a tag.
Required org-wide; a tag-pinned action makes the workflow run fail at startup.

**Accessory app** — a macOS app with `LSUIElement = true`: menu bar presence, no
Dock icon, no app switcher entry.

**Tier C / `c-experiment`** — the repo's org custom property. A single-maintainer
experiment, not a service with an SLA.
