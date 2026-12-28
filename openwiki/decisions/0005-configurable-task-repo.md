---
okf_version: "0.1"
type: "Reference"
openwiki_generated: true
title: "Decision 0005: configurable task repo"
description: "Why the app has no default task repository: owner/repo is a validated user setting resolved per request, an unconfigured install shows a first-run state, and the repo standard is documented rather than auto-provisioned."
tags: [decision, task-repo, configuration, validation, github]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-28T08:06:45.503Z
sources:
  - id: openwiki-source-9157c31c7407b97014266d1f
    resource: repo://docs/life-os-repo-standard.md
  - id: openwiki-source-e43d639ec54280e4f2a258d5
    resource: repo://scripts/bootstrap-task-repo.sh
  - id: openwiki-source-e82673c4c1ee2f8e344e94e2
    resource: repo://Sources/LifeOSMenubarApp/AppDelegate.swift
  - id: openwiki-source-5739e2149bcc649979706c60
    resource: repo://Sources/LifeOSMenubarCore/GitHubIssueClient.swift
  - id: openwiki-source-35fdbdee8446336692ab02cb
    resource: repo://Sources/LifeOSMenubarCore/GitHubIssueDetailClient.swift
  - id: openwiki-source-7cf88f32dcaafd492d378f1a
    resource: repo://Sources/LifeOSMenubarCore/GitHubIssueMutationClient.swift
  - id: openwiki-source-bbca3453a896be49c55613aa
    resource: repo://Sources/LifeOSMenubarCore/GitHubProjectFieldClient.swift
  - id: openwiki-source-966685e3d4397228b7412ff3
    resource: repo://Sources/LifeOSMenubarCore/KeychainTokenStore.swift
  - id: openwiki-source-f2941cda923bbf5e92919d9f
    resource: repo://Sources/LifeOSMenubarCore/SettingsViewModel.swift
  - id: openwiki-source-85398d5cdd35de9f7b3bcf8c
    resource: repo://Sources/LifeOSMenubarCore/TaskRepository.swift
  - id: openwiki-source-d6b8deb0b3656cd61aee1951
    resource: repo://Sources/LifeOSMenubarCore/TaskRepositoryValidator.swift
  - id: openwiki-source-d1355db876bd43357f0307b6
    resource: repo://Tests/LifeOSMenubarCoreTests/TaskRepositoryTests.swift
generated: { by: "openwiki/0.9.0", at: "2026-12-28T08:06:45.503Z" }
---

# 0005 — Make the task repo user-configurable and publish the repo standard

**Date:** 2026-10-31 · **Status:** Implemented 2026-11-01
([#21](https://github.com/psd401/life-os-menubar/issues/21))

**In short:** there is deliberately no default repository anywhere in the app.
A shipped default would point every new install at someone else's repo, so
"not configured" is an explicit state the UI handles. For the label rules the
repo must satisfy see the [label contract](../concepts/label-contract.md); for
the user-facing steps see [task repo setup](../workflows/task-repo-setup.md).

## Context

Historically (before this decision was implemented), the former
maintainer-specific default owner and repo was hardcoded as a default
parameter on every GitHub client. The four clients were
`GitHubIssueClient.swift`, `GitHubIssueDetailClient.swift`,
`GitHubIssueMutationClient.swift` and `GitHubProjectFieldClient.swift`, each
with an `owner` parameter defaulted to that value.

Two error messages named the former default repo in user-facing text, and
`KeychainTokenStore` uses `com.krishagel.LifeOSMenubar` as its service name.
That service identifier is functional and is not a person reference: it is
kept unchanged, as the consequences below explain.

The repo is now public. Anyone who clones it gets an app that points at a repo
they cannot read. Worse, the app assumes a task repo already shaped the right way
— the `status:` / `priority:` contract, the six status values, the filter label
families, and optionally Project v2 Due Date / Defer Until fields — and none of
that is written down anywhere a new user would find it.

## Decision

Two halves, and both are required for the app to be genuinely usable by someone
else:

1. **Configurable repo.** Owner and repo become a user setting, stored alongside
   the other preferences and threaded through the clients instead of defaulted.
2. **A written task-repo standard**, `docs/life-os-repo-standard.md`, covering the
   label families, the contract invariants, the optional Project v2 fields, and
   bootstrap commands that create a conforming repo from scratch. The acceptance
   bar is that a fresh repo built by following the doc works end to end with the
   app — not that the doc exists.

## Alternatives rejected

- **Configurable repo without the standard.** The app would accept any repo and
  then misbehave against one that lacks the contract labels. `LabelRules` repairs
  missing contract labels on write, but nothing creates the label *definitions*,
  so filtering and grouping would silently show empty sections.
- **Auto-provision the labels on first run.** Convenient, but it means the app
  writes schema into a user's repo on launch. A documented bootstrap the user
  runs deliberately is the smaller, more honest system.
- **Support multiple task repos in one install.** Out of scope for the epic; one
  repo per install until there is a reason for more.

## Consequences

- Every client's call sites change, and the clients stop carrying a default — a
  missing configuration becomes an explicit "not configured yet" state the UI has
  to handle rather than a silent fallback to someone else's repo.
- The two error strings that named the former default repo must become generic
  or interpolate the configured repo.
- The Keychain service name is a migration hazard: changing it orphans the
  already-stored token. Either keep the existing service string as-is, or migrate
  deliberately — do not rename it as drive-by cleanup.
- README's "change the defaults in the clients" workaround is removed once this
  lands.

## How it landed

- `TaskRepository` (`owner`/`name`, parsed from `owner/repo` or a pasted
  `github.com` URL) plus `TaskRepositoryStoring` /
  `UserDefaultsTaskRepositoryStore`, keyed `taskRepository`. The slug is not a
  secret, so it sits with the other preferences rather than in the Keychain.
- All four clients resolve the repo per request via `requireRepository()`, so a
  changed setting applies without rebuilding the composition root, and an
  unconfigured install fails with
  `TaskRepositoryConfigurationError.notConfigured` **before** any network call.
- `TaskRepositoryValidator` lists the repo's labels over REST. One request proves
  both halves: 404/403 means the token cannot reach the repo, and the body says
  whether it was bootstrapped. A repo that fails is never saved.
- The contradiction in #21 was resolved in favour of its Definition of Done: no
  hardcoded owner/repo anywhere in `Sources/`, so an **existing install with no
  configured repo gets the first-run state**, not a silent fallback to the
  former maintainer-specific default repo.
- The Keychain service name was left alone, exactly as the consequence above
  warned.
- Changing the repo clears the issue cache, which the original decision did not
  mention: the cache is keyed by issue number alone, so two repos' tasks would
  otherwise merge. `SettingsViewModel` calls `onRepositoryChange` after a
  successful save or a clear; `AppDelegate` wires it to
  `resetForRepositoryChange()` and, if signed in, an immediate refresh.
- A stored slug that no longer parses is treated as unconfigured rather than as
  an error, since the first-run state is the one place that can fix it.
- `docs/life-os-repo-standard.md` and `scripts/bootstrap-task-repo.sh`
  (`--dry-run` prints the `gh label create` commands without contacting GitHub).
  A swift-testing test asserts the script and `LabelRules.requiredLabelNames`
  declare the same thirteen labels, so the two cannot drift.
