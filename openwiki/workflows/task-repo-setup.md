---
type: workflow
title: Configuring and bootstrapping a task repo
description: How a user points Life OS Menubar at a GitHub task repository — owner/repo parsing, token-based validation of required labels, the first-run panel card, UserDefaults persistence, and the bootstrap-task-repo.sh script that creates the labels.
tags: [task-repository, settings, validation, bootstrap, labels, userdefaults, first-run]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-30T08:08:37.846Z
sources:
  - id: openwiki-source-e43d639ec54280e4f2a258d5
    resource: repo://scripts/bootstrap-task-repo.sh
  - id: openwiki-source-e82673c4c1ee2f8e344e94e2
    resource: repo://Sources/LifeOSMenubarApp/AppDelegate.swift
  - id: openwiki-source-a87b8213e4147b779bca70c1
    resource: repo://Sources/LifeOSMenubarApp/PanelView.swift
  - id: openwiki-source-5739e2149bcc649979706c60
    resource: repo://Sources/LifeOSMenubarCore/GitHubIssueClient.swift
  - id: openwiki-source-8d7f0ad591ec0421d4f944af
    resource: repo://Sources/LifeOSMenubarCore/LabelRules.swift
  - id: openwiki-source-f2941cda923bbf5e92919d9f
    resource: repo://Sources/LifeOSMenubarCore/SettingsViewModel.swift
  - id: openwiki-source-1b2bc1fcb81cfb39ba97df65
    resource: repo://Sources/LifeOSMenubarCore/TaskListViewModel.swift
  - id: openwiki-source-85398d5cdd35de9f7b3bcf8c
    resource: repo://Sources/LifeOSMenubarCore/TaskRepository.swift
  - id: openwiki-source-d6b8deb0b3656cd61aee1951
    resource: repo://Sources/LifeOSMenubarCore/TaskRepositoryValidator.swift
  - id: openwiki-source-77689e03211e23f7357a6606
    resource: repo://Tests/LifeOSMenubarCoreTests/SettingsViewModelRepositoryTests.swift
  - id: openwiki-source-d1355db876bd43357f0307b6
    resource: repo://Tests/LifeOSMenubarCoreTests/TaskRepositoryTests.swift
generated: { by: "openwiki/0.9.0", at: "2026-11-30T08:08:37.846Z" }
---

# Configuring and bootstrapping a task repo

The app has **no default task repository**. An unconfigured install is an explicit state, and the panel shows a setup card until the user saves a repository that passes validation. The app only *checks* label definitions; creating them is the job of `scripts/bootstrap-task-repo.sh`. The reasoning is in [decision 0005](../decisions/0005-configurable-task-repo.md), and the labels themselves are described in the [label contract](../concepts/label-contract.md). Sign-in, which supplies the token validation needs, is covered in [device-flow authentication](authentication-device-flow.md).

## End-to-end flow

1. The user creates a repo (or picks one) and runs the bootstrap script so the required labels exist.
2. The user signs in, so a token is in the Keychain.
3. In Settings → **Task repository**, they type `owner/repo` and click **Save and validate repository**.
4. `SettingsViewModel.saveAndValidateRepository()` parses, validates over REST, and only then persists.
5. The `onRepositoryChange` callback resets the cached task list and triggers a refresh.

```mermaid
sequenceDiagram
    participant U as User
    participant S as SettingsViewModel
    participant V as TaskRepositoryValidator
    participant G as GitHub REST
    participant D as UserDefaults store
    participant T as TaskListViewModel
    U->>S: save and validate "owner/repo"
    S->>S: TaskRepository.parse
    S->>S: require non-empty token
    S->>V: validate(token, repository)
    loop pages of 100 labels
        V->>G: GET repos/owner/repo/labels
        G-->>V: label names
    end
    V-->>S: report with missingLabels
    alt missing labels
        S-->>U: invalid, names every missing label
    else conforming
        S->>D: saveRepository
        S->>T: onRepositoryChange, resetForRepositoryChange
        S-->>U: valid(slug)
    end
```

Caption: the repository is written to the store only after parse, token check, and label validation all succeed.

## Parsing the slug

`TaskRepository.parse` (in `TaskRepository.swift`) accepts `owner/repo` and also a pasted GitHub URL: it strips `http(s)://`, `www.github.com/` or `github.com/`, a trailing `/`, and a trailing `.git`. After that it requires exactly two non-empty components separated by `/`.

- Owners may contain alphanumerics and `-`. Repository names may additionally contain `.` and `_`.
- `.` and `..` are rejected as names, because in an API path they would act as relative segments.
- Failures are `TaskRepositorySlugError.empty`, `.malformed`, or `.invalidCharacters`, each with a user-facing message that does not name any particular repository.

A parse failure is reported in Settings before any network call, and the validator is not invoked.

## Validation

`TaskRepositoryValidator.validate(token:repository:)` lists the repo's labels with `GET /repos/{owner}/{name}/labels`, 100 per page, using a bearer token, `Accept: application/vnd.github+json`, and `X-GitHub-Api-Version: 2022-11-28`. One call proves both halves: that the token can reach the repo, and which labels exist.

- Paging stops at the first page with fewer than 100 labels, with a hard cap of 100 pages as a loop guard.
- Label names are compared case-insensitively against `LabelRules.requiredLabelNames`. The report's `missingLabels` keep the contract's order (status, then priority, then the extras), not GitHub's.
- `TaskRepositoryValidationReport.isConforming` is true when nothing is missing.

HTTP failures map to distinct errors: 401 → `rejected` (token inactive), 403 → `forbidden`, 404 → `repositoryNotFound` (the message says the repo is missing *or* the token cannot see it), other non-2xx → `requestFailed(statusCode:)`. An empty or whitespace-only token throws `emptyToken` before any request. A malformed body is `invalidResponse`.

### What Settings does with the result

In `SettingsViewModel.saveAndValidateRepository()`:

- `repositoryState` moves through `TaskRepositoryState`: `.idle`, `.validating`, `.valid(slug:)`, `.invalid(message:)`.
- A missing token is rejected up front with the empty-token message, without calling the validator.
- If labels are missing, the state becomes `.invalid` with a message that lists every missing label and points at the bootstrap in `docs/life-os-repo-standard.md`. **The repo is not saved.**
- A thrown validation error (for example not found) also leaves the previously saved repository untouched.
- On success it saves to the store, normalizes `repositorySlug` to the canonical `owner/repo`, sets `isRepositoryConfigured`, sets `.valid`, and calls `onRepositoryChange(candidate)`.
- A generation counter (`repositoryValidationGeneration`) makes a stale, slower validation unable to overwrite a newer result. A test starts two validations and finishes them out of order to pin this.

`clearRepository()` removes the stored value, bumps the generation (abandoning any validation in flight), blanks the field, returns to `.idle`, and calls `onRepositoryChange(nil)`.

## Persistence

`UserDefaultsTaskRepositoryStore` implements `TaskRepositoryStoring` (`loadRepository`, `saveRepository`, `clearRepository`) by writing the `owner/repo` string under the `taskRepository` key in `UserDefaults`. A slug is not a secret (it appears in every API URL), so it is stored with preferences rather than in the Keychain next to the token.

- A stored value that no longer parses loads as *unconfigured* rather than throwing, so the first-run state — the one place that can fix it — appears.
- `requireRepository()` throws `TaskRepositoryConfigurationError.notConfigured` when nothing is stored. The GraphQL issue client, detail client, mutation client, and project-field client each call it **per request** instead of capturing a repo at construction, so a changed setting takes effect without rebuilding anything.
- Because the cache is keyed by issue number only, `AppDelegate` wires `onRepositoryChange` to `TaskListViewModel.resetForRepositoryChange()`. That clears issues, both sync watermarks, project-field access state, and the persisted cache. If the user is signed in, it then starts a refresh with a fresh access token.

## First-run setup card

`PanelView` checks `settingsViewModel.isRepositoryConfigured` first. When false, it shows a "Choose your task repository" card in place of the task list, detail view, and quick-add composer, since none of them could work. The card explains validation, points at `docs/life-os-repo-standard.md`, and has an **Open settings** button. `SettingsView` also shows a "No task repository is set yet" notice, an `owner/repo` field, and Save and Clear buttons. Save is disabled while the field is blank or a validation is running. The invalid reason gets its own full-width row, because a long missing-label list would truncate inside a badge.

## Bootstrapping with `scripts/bootstrap-task-repo.sh`

The script creates the label definitions via the GitHub CLI (`gh`, authenticated with write access):

```sh
scripts/bootstrap-task-repo.sh --repo owner/repo --dry-run   # print the gh commands only
scripts/bootstrap-task-repo.sh --repo owner/repo             # create labels
scripts/bootstrap-task-repo.sh --repo owner/repo --force     # also overwrite color and description
```

Behavior:

- `--repo` is required and must match `owner/repo` (letters, digits, `-` in the owner; plus `.` and `_` in the name). Unknown arguments print usage and exit non-zero.
- `--dry-run` prints one `gh label create …` line per label and contacts nothing. It does not even require `gh` to be installed; a real run does.
- A real run calls `gh label create` for each entry in its `LABELS` table. Existing labels are reported as `exists … (left as it is)` and left alone unless `--force` is given. This makes re-running safe.
- Any other failure is printed as `FAILED <label>: …`, counted, and makes the script exit 1 after the loop. Success ends by telling the user to enter the repo in Settings and validate.

The table holds thirteen `name|color|description` entries: the seven `status:*` labels (including `status:done`), `priority:p0`–`p3`, `type:task`, and `source:manual`.

### Coupling to `LabelRules`

The script's table is a hand-maintained copy of `LabelRules.requiredLabelNames`. `BootstrapScriptContractTests.bootstrapScriptCreatesExactlyTheRequiredLabels` guards against drift. It locates the script from `#filePath`, extracts every quoted line containing `|`, takes the part before the first `|` as the label name, and requires both set equality and equal counts with `LabelRules.requiredLabelNames`. This means:

- A label the script forgets would be rejected by the validator forever.
- An extra label in the script is noise in the user's repo and also fails the test.
- Colors and descriptions are **not** tested, and the extraction depends on the table lines staying quoted and `|`-delimited.

## Extension and change notes

- To add or rename a required label, change `TaskStatusSection` or `LabelRules.requiredLabelNames`, then the script's `LABELS`, then `docs/life-os-repo-standard.md` (which hardcodes the count and a by-hand `gh` list). The contract test fails if the first two disagree. See the [label contract](../concepts/label-contract.md).
- The app never creates labels or repos itself; keep that boundary unless decision 0005 is revisited.
- Tests: `TaskRepositoryTests` covers parsing, the store round trip, unparseable stored values, and `requireRepository`. `SettingsViewModelRepositoryTests` covers the save/validate state machine with stub validators and stores, including no-network-on-parse-failure, no-save-on-missing-labels, previous repo kept on error, clear, and stale-validation ordering.
