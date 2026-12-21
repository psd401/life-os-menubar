---
okf_version: "0.1"
type: "Reference"
openwiki_generated: true
title: "Repo plumbing"
description: "How quality is enforced on life-os-menubar: single-main branching, the macOS CI workflow, org reusable workflows (Claude review, security scan, Dependabot auto-merge, OpenWiki), Dependabot, SHA-pinning policy, CodeQL default setup and the .psd/verify.json gate."
tags: [ci, github-actions, dependabot, code-review, verify-gate, codeql, branching]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-21T08:06:47.868Z
sources:
  - id: openwiki-source-79b37831c9c81206da1d88ec
    resource: repo://.github/dependabot.yml
  - id: openwiki-source-164e2da859b5277df81c7d94
    resource: repo://.github/workflows/ci.yml
  - id: openwiki-source-a2f4abc06f837a45024baadd
    resource: repo://.github/workflows/claude-review.yml
  - id: openwiki-source-13781be5db8178fdbc9f2f9b
    resource: repo://.github/workflows/claude.yml
  - id: openwiki-source-0767dcdcf3570ba72e794f9b
    resource: repo://.github/workflows/dependabot-auto-merge.yml
  - id: openwiki-source-6d3ac2bdfb0e76882a670989
    resource: repo://.github/workflows/openwiki.yml
  - id: openwiki-source-2ec11422580d5c42b11b6396
    resource: repo://.github/workflows/security-scan.yml
  - id: openwiki-source-cadb943e5df3ea4197440dd0
    resource: repo://.psd/verify.json
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-16a6a536c0a5303df5e05c6c
    resource: repo://Package.swift
  - id: openwiki-source-e43d639ec54280e4f2a258d5
    resource: repo://scripts/bootstrap-task-repo.sh
  - id: openwiki-source-d1355db876bd43357f0307b6
    resource: repo://Tests/LifeOSMenubarCoreTests/TaskRepositoryTests.swift
generated: { by: "openwiki/0.9.0", at: "2026-12-21T08:06:47.868Z" }
---

# Repo plumbing

What enforces quality on this repo, and where each piece lives. The commands
below are the same ones listed in [AGENTS.md](../../AGENTS.md), `ci.yml`, and
`.psd/verify.json`; this page explains how those pieces fit together.

```mermaid
flowchart LR
  PR["Pull request to main"] --> CI["ci.yml: Swift validation (skipped for Markdown-only)"]
  PR --> REV["claude-review.yml (org reusable)"]
  PR --> SEC["security-scan.yml (org reusable)"]
  PR --> CQL["CodeQL default setup"]
  PR --> AM["dependabot-auto-merge.yml (Dependabot PRs only)"]
  LOCAL["Agent session on a Mac"] --> VG[".psd/verify.json gate"]
```

The pull-request checks that gate `main`, and the local verify gate that
agent sessions run before finishing. Each PR-triggered workflow is
independent; only the Swift validation job is skipped for Markdown-only
changes.

## Branches

`main` is the default branch and the only long-lived branch. `dev` held all of v1
and was merged into `main` (merge commit, history preserved) and deleted — see
[decision 0001](../decisions/0001-single-main-branch.md). Work branches are
`feature/<issue>-<slug>` or `fix/<slug>`, cut from `main`, merged by PR.

[AGENTS.md](../../AGENTS.md) states that CI runs on every PR to `main`. That
holds for any PR that changes a non-Markdown file: `ci.yml` filters with
`paths-ignore: "**/*.md"`, so a Markdown-only PR gets no "Swift validation"
status (see [CI](#ci) below). Other PR-triggered checks, such as CodeQL and
the security scan, still run.

## Workflows at a glance

| File | Trigger | Purpose |
|------|---------|---------|
| `ci.yml` | `pull_request` to `main`, except Markdown-only changes | Lint, SwiftPM tests, Xcode tests, Release build on `xcode-27` |
| `claude-review.yml` | PR opened, synchronize, ready for review, reopened | Calls the org reusable AI review (Dependabot gets a no-op) |
| `claude.yml` | `@claude` mention in comment, review, or issue | Interactive `anthropics/claude-code-action` on `ubuntu-latest` |
| `security-scan.yml` | PR, push to `main`, Monday 09:00 cron, manual | Calls the org reusable security scan |
| `dependabot-auto-merge.yml` | every PR; job runs only for `dependabot[bot]` | Calls the org reusable that enables squash auto-merge for safe bumps |
| `openwiki.yml` | Monday 08:00 cron, manual | Calls the org reusable that rebuilds the generated wiki against `main` |

Every external `uses:` is pinned to a commit SHA (see below). The org-level
reusables come from `PSD401/.github`; this repo only bumps their pins.

## CI

`.github/workflows/ci.yml` — `CI / Swift validation`, runner label `xcode-27`,
20-minute timeout. It triggers on `pull_request` targeting `main` only, with
`paths-ignore: "**/*.md"`: a change whose every file is Markdown skips it so docs
don't spend macOS runner minutes (psd-dev-standards standards/06). There is no
`push` trigger — a check doesn't re-run after the merge. A `concurrency` group
cancels an in-progress run when a newer commit lands on the same ref.

Because a workflow skipped by `paths-ignore` reports no status, "Swift
validation" must not become a required check unless the skip is moved inside the
job (the workflow's own header comment says so). CodeQL default setup is not
affected and still scans every PR. Four steps, in order:

1. `swift format lint --strict --recursive Sources Tests Package.swift`
2. `swift test`
3. `xcodebuild test … -destination 'platform=macOS' CODE_SIGNING_ALLOWED=NO`
4. `xcodebuild build -configuration Release … CODE_SIGNING_ALLOWED=NO`

The workflow requests only `contents: read` and checks out with
`persist-credentials: false`.

The app target signs with the PSD Developer ID identity
([decision 0006](../decisions/0006-psd-developer-id-signing.md)), which no
runner has. `CODE_SIGNING_ALLOWED=NO` is what lets a runner build and test the
app anyway; CodeQL's autobuild passes the same flag. Notarization is a separate
pipeline and out of scope here.

The runner is `xcode-27` (macOS 27 / Xcode 27), the toolchain the app is
developed against — see [decision 0004](../decisions/0004-macos-26-floor.md).
`macos-15` ships Xcode 16 and cannot build for macOS 26 at all. `macos-26`
(Xcode 26.6) failed on a vendored NexusKit preview file until NexusKit
`2cf8879` fixed it upstream; Xcode 26.6 now builds the app, and CodeQL's autobuild
(below) proves that on every PR. `xcode-27` is a preview label today; move to
the stable macOS 27 label when there is one.

### AI review

`claude-review.yml` is the org's caller template. It runs on PR `opened`,
`synchronize`, `ready_for_review`, and `reopened`, and calls the org reusable
`reusable-claude-review.yml` (pinned by SHA, tag `v1.22.4`) with the org
`BEDROCK_API_KEY` secret. The caller grants `id-token: write` itself, because the
org default token is read-only and a reusable cannot elevate. The reusable posts
one severity-tiered comment as `claude[bot]` (standards/03). The prompt and model
live in the reusable upstream; to change them, change it there — this repo only
bumps the pin.

Dependabot PRs cannot grant `id-token: write` to a reusable, so the
`claude-review` job is guarded with `github.actor != 'dependabot[bot]'`, and a
second job named `claude-review` runs for Dependabot instead. It calls
`reusable-claude-review-skip.yml`, a no-op, so the required
`claude-review / claude-review` check context still passes.

`claude-code-action` validates that the workflow file in the PR is
**identical to the copy on the default branch**, and skips itself when it is
not. A PR that edits `claude-review.yml` therefore gets no review posted —
the job logs "Skipping action due to workflow validation". That is a
deliberate safety measure, not a failure. Reviews resume on the next PR that
leaves the workflow alone.

`claude.yml` is separate: it responds to `@claude` mentions (issue comments,
review comments, reviews, and new or assigned issues) using
`anthropics/claude-code-action` directly and the `CLAUDE_CODE_OAUTH_TOKEN`
secret. It is not the review gate.

GitHub's Copilot code reviewer also reviews PRs here, but only when it is
requested (it reviewed #25 and #26). `.psd/verify.json`'s `reviewers` lists
only `claude[bot]`, which posts on every PR. Do not add a login that posts only
on request, or the watch-until-clean loop will spin waiting for it.

### Security scan and CodeQL

`security-scan.yml` calls the org reusable `reusable-security-scan.yml` on every
PR, on push to `main`, weekly on Monday, and on demand. It is the one check that
keeps a `push` trigger, so a direct push to the default branch gets its secret
scan at once.

CodeQL runs as GitHub default setup. The org's enforced "PSD Baseline -
Public" security configuration requires default setup and disallows advanced
setup (`allow_advanced: false`), so this repo cannot carry its own CodeQL
workflow or a `paths-ignore` config — standards/04 rule 1. Default setup
autobuilds Swift on GitHub's standard macOS runner with that image's default
Xcode (`macos-26-arm64`, Xcode 26.6, as of 2026-11-01), so everything the app
compiles, vendored code included, must build with that toolchain.

NexusKit at `4affbd15` did not: the `#Preview` at
`Vendor/NexusKit/Sources/NexusKit/NexusGallery2.swift:223` failed to type-check
on Xcode 26.6, and `Analyze (swift)` failed. Moving the scan to `xcode-27` was no
way out: Xcode 27 ships Swift 6.4, and CodeQL supports Swift up to 6.3. So the
fix went upstream — the Nexus artifact, then
[psd-dev-standards#194](https://github.com/psd401/psd-dev-standards/pull/194),
re-vendored here at `2cf8879`. The standing lesson: a NexusKit change that
compiles only on Xcode 27 breaks this repo's code scanning.

Autobuild still reports one "Detected build command failed" diagnostic. It
builds with `xcodebuild -target`, which does not produce SwiftPM resource
bundles, so the last step — copying `KeyboardShortcuts_KeyboardShortcuts.bundle`
and `NexusKit_NexusKit.bundle` — fails after every Swift file has compiled. The
analysis itself succeeds. This predates NexusKit: `main` at v1 shows the same
diagnostic for the KeyboardShortcuts bundle.

### Actions must be SHA-pinned

The `psd401` org sets `sha_pinning_required: true` on Actions. A workflow that
pins an action by tag (`actions/checkout@v7`) does not fail a step — the whole run
fails at startup with "This run likely failed because of a workflow file issue."
This is exactly how `claude.yml` was failing before this repo was standardized.

Pin the full 40-character commit SHA and leave the human-readable version in a
trailing comment:

```yaml
uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
```

Dependabot keeps pinned SHAs current, so the comment is the only thing a human
needs to read.

Allowed actions are restricted org-wide to a pattern list that includes
`anthropics/*` and GitHub-owned actions; an action outside it will also fail at
startup.

## Dependabot

`.github/dependabot.yml` covers two ecosystems, both weekly on Monday, both
labelled `dependencies`:

| Ecosystem | What it updates | Commit prefix |
|-----------|-----------------|---------------|
| `swift` | the remote SwiftPM dependency (`KeyboardShortcuts`), via `Package.resolved` | `chore(deps)` |
| `github-actions` | the pinned action SHAs in `.github/workflows/` | `chore(ci)` |

The `github-actions` entry sets a `cooldown` with `default-days: 7`, following
standards/04 rule 4, so a newly released third-party action SHA waits 7 days
before Dependabot proposes it. The `swift` entry has no cooldown. The same
`github-actions` entry carries an `exclude` list containing `"PSD401/.github/*"`:
per the config comment, the org's own reusable workflows in `PSD401/.github` skip
the cooldown, so their pin bumps open as soon as a release is out, while
third-party actions keep the 7-day wait. The comment notes that Dependabot names
each one `PSD401/.github/.github/workflows/<file>.yml` and that the pattern is
case-sensitive, so it is written the way the `uses:` lines write the owner
(`PSD401`, not `psd401`).

`target-branch` is deliberately **not** set. `main` is the default branch so it
would be redundant — and setting `target-branch` also turns off Dependabot
security updates for that ecosystem, which is a real loss for no gain.

Note that `Package.swift` pins `KeyboardShortcuts` with `exact:`, so a Dependabot
bump has to change `Package.swift` as well as the resolved files — review those
PRs rather than merging them blind.

Dependabot does **not** see NexusKit. It is a vendored local package
(`.package(path: "Vendor/NexusKit")`), not a resolved remote one, so refreshing
it is a manual step — the procedure and the recorded source commit are in
[`Vendor/NexusKit/VENDORED.md`](../../Vendor/NexusKit/VENDORED.md).

### Auto-merge

`dependabot-auto-merge.yml` runs on every PR but its job only fires when the PR
author is `dependabot[bot]`. It calls the org reusable
`reusable-dependabot-auto-merge.yml` with `merge_method: squash` and
`psd_reusable_pins: true`. Per the workflow's header comment, auto-merge is
enabled only when every update is a patch to a development dependency, or a patch
or minor bump of the shared workflows in `PSD401/.github` (standards/04 rule 4);
GitHub then merges once the required checks pass. Every other Dependabot PR —
including `KeyboardShortcuts` bumps — waits for a person.

## The OpenWiki workflow

`openwiki.yml` rebuilds the generated `openwiki/` pages on a Monday 08:00 cron or
manual dispatch, via the org reusable `reusable-openwiki.yml` with
`base_branch: main`. It has no push trigger (the reusable skips push runs unless
the caller passes `run_on_push: true`). `GITHUB_TOKEN` is read-only here; the
reusable writes through the `psd-automation` App using
`PSD_AUTOMATION_APP_PRIVATE_KEY`, and uses `BEDROCK_API_KEY` for the model. Don't
hand-edit generated wiki pages; change the source and let this regenerate them.

## The verify gate

`.psd/verify.json` is the machine-checkable Definition of Done, read by the
`psd-coding-system` plugin's gate script and its Stop hook. It mirrors CI:

| Key | Command |
|-----|---------|
| `build` | the Release `xcodebuild build` |
| `lint` | `swift format lint --strict …` |
| `test` | `swift test && xcodebuild test …` |

There is intentionally **no `typecheck`** command: in Swift the compile *is* the
typecheck, so a separate step would only duplicate `build`. The gate skips keys
that are not configured.

Other settings:

- `e2e_required: false`, `e2e_flows: []` — this is a native menu bar app with no
  browser surface, so there is no Playwright equivalent to run. UI changes are
  verified by a screenshot of the running app instead (see the PR evidence bar in
  [AGENTS.md](../../AGENTS.md)); `screenshot_dir` is `.verification`.
- `commit_learnings: false` — this is a public repo; agent session notes stay out
  of its history.
- `auto_worktree: true`.
- `baseline.allow_preexisting_failures: false` — a red baseline does not excuse a
  failing gate.
- `reviewers: ["claude[bot]"]` — see the Copilot note above.
- `strictness: "block"` — an agent session running the `psd-coding-system` plugin
  cannot finish until the gate is green.

**The gate is only satisfiable on macOS with Xcode installed** — two of its three
commands are `xcodebuild`. An agent working from a Linux container cannot run it
and will block with no path to green; that is the right answer for a macOS-only
app, but it means agent-assisted work on this repo has to happen on a Mac. For
anyone without the plugin the file is inert: nothing in CI reads
`.psd/verify.json`.

## Rules that keep the gate honest

From [AGENTS.md](../../AGENTS.md): lint must produce zero warnings with no
suppressions (`// swift-format-ignore` is banned); no tests may be disabled or
deleted to get green, and weakening CI is an automatic blocker; new Core logic
lands with a swift-testing test that failed first.

The PR evidence bar in AGENTS.md has seven items. A PR is reviewable only when
its body names the tracked issue it closes with a one-sentence purpose (one
concern per PR), and shows: the `swift format lint --strict …` result (exit 0,
zero warnings); the `swift test` and `xcodebuild test` output with the pass
count, for the full suite rather than a subset; the Release `xcodebuild build`
exit status; a screenshot of the running panel or window for UI changes; the
regression test and why it failed before, for bug fixes; and a disclosure of AI
assistance and its extent. The gate commands are the evidence: paste the command
and its result. Assertions are not evidence.

`scripts/bootstrap-task-repo.sh` is the one script in the repo's gate
surface. It is not run by CI. It creates the label set a task repo needs, and
its label list is checked against `LabelRules.requiredLabelNames` by
`BootstrapScriptContractTests` in `Tests/LifeOSMenubarCoreTests/TaskRepositoryTests.swift`.
That test runs inside the CI `swift test` step, so a label added to one side and
not the other fails the PR. The script's own behavior is documented in
[task repo setup](../workflows/task-repo-setup.md).

## Community health files

This repo carries only `LICENSE` (MIT) locally. `CONTRIBUTING.md`,
`SECURITY.md`, `CODE_OF_CONDUCT.md`, and the pull-request template all resolve
from the org-wide defaults in
[`psd401/.github`](https://github.com/psd401/.github) — GitHub falls back to that
repo for any member repo that has no local copy. Verified via
`gh api repos/psd401/life-os-menubar/community/profile`, whose `html_url` for each
file points into `psd401/.github`. Add a local copy only to say something that
differs from the org default.

## Repo properties

Set at the org level, not in the repo: `tier: c-experiment`,
`lifecycle: active`, `owner: krishagel`, `iac: none`, plus discovery topics.
Visibility is public; the license is MIT.

## See also

- [Architecture overview](overview.md) — the targets and layers these gates protect
- [CI and release](../operations/ci-and-release.md) — operational view of the same gates
- [Quickstart](../quickstart.md) — exact commands and branching summary
