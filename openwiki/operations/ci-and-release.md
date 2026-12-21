---
type: Operations guide
title: CI, signing, and release operations
description: Operational view of life-os-menubar delivery. It covers the CI gate commands, signing with the PSD Developer ID versus CODE_SIGNING_ALLOWED=NO, local build options, SHA-pinned actions, the security scan, Dependabot auto-merge, the OpenWiki and Claude review workflows, the branch rules, and the PR evidence bar.
tags: [ci, signing, developer-id, release, github-actions, dependabot, security-scan, openwiki, verify-gate, claude-code, branching]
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
  - id: openwiki-source-c1b04ad1debf204fb553c8e9
    resource: repo://LifeOSMenubar.xcodeproj/project.pbxproj
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
generated: { by: "openwiki/0.9.0", at: "2026-12-21T08:06:47.868Z" }
---

# CI, signing, and release operations

This is the "what do I run, and what happens when I push" page. For how the
quality pieces fit together (branching, AI review, CodeQL, Dependabot config) see
[Repo plumbing](../architecture/repo-plumbing.md). For why the app is signed the
way it is, see [decision 0006](../decisions/0006-psd-developer-id-signing.md). For
why the runner is `xcode-27`, see [decision 0004](../decisions/0004-macos-26-floor.md).

```mermaid
flowchart LR
  PR["PR to main"] --> CI["ci.yml: Swift validation, skipped if only Markdown changed"]
  PR --> SS["security-scan.yml"]
  PR --> DAM["dependabot-auto-merge.yml, Dependabot PRs only"]
  PUSH["push to main"] --> SS
  CRON["Monday 09:00 UTC cron"] --> SS
  CRON8["Monday 08:00 UTC cron"] --> OW["openwiki.yml"]
  PR --> CR["claude-review.yml, opened/synchronize/ready/reopened"]
  COMMENT["@claude in a comment, review or issue"] --> CL["claude.yml"]
  MAC["Agent session on a Mac"] --> VG[".psd/verify.json gate"]
```

The diagram shows which workflow each trigger starts. The local verify gate is
not a workflow; it runs in an agent session on a Mac.

## The gate commands

One set of four commands is the definition of "green". The same set appears in
`.github/workflows/ci.yml`, in `.psd/verify.json`, in
[AGENTS.md](../../AGENTS.md) and in the [README](../../README.md).

| Step | Command |
|------|---------|
| Lint | `swift format lint --strict --recursive Sources Tests Package.swift` |
| SwiftPM tests | `swift test` |
| Xcode tests | `xcodebuild test -project LifeOSMenubar.xcodeproj -scheme LifeOSMenubar -destination 'platform=macOS' CODE_SIGNING_ALLOWED=NO` |
| Release build | `xcodebuild build -project LifeOSMenubar.xcodeproj -scheme LifeOSMenubar -configuration Release -destination 'platform=macOS' CODE_SIGNING_ALLOWED=NO` |

`swift format --in-place --recursive Sources Tests Package.swift` auto-fixes lint.
There is no separate typecheck: in Swift the build is the typecheck, so
`.psd/verify.json` defines only `build`, `lint` and `test`. The `test` key chains
`swift test && xcodebuild test …`.

### CI workflow behaviour

`ci.yml` defines one job, `Swift validation`, on runner label `xcode-27` with a
20-minute timeout. The operational properties that matter:

- **Trigger:** `pull_request` against `main` only, with `paths-ignore: "**/*.md"`.
  A PR that changes only Markdown spends no macOS minutes. There is no `push`
  trigger, because a check does not re-run after the merge.
- **Required-check caveat:** a workflow skipped by `paths-ignore` reports no
  status. If "Swift validation" is ever made a required check, move the skip
  inside the job, or the check waits forever (the workflow header says so).
- **Concurrency:** a group keyed on workflow and ref cancels an in-progress run
  when a newer commit arrives.
- **Least privilege:** `permissions: contents: read`, and checkout uses
  `persist-credentials: false`.
- **Step order:** lint, `swift test`, `xcodebuild test`, Release build. A lint
  failure stops the run before any compile.

## Signing: Developer ID versus `CODE_SIGNING_ALLOWED=NO`

The Xcode app target signs in both Debug and Release with
`CODE_SIGN_IDENTITY = "Developer ID Application"`, `CODE_SIGN_STYLE = Manual` and
`DEVELOPMENT_TEAM = 87DL7L9GU6`. Release also sets
`CODE_SIGN_INJECT_BASE_ENTITLEMENTS = NO`, so the installed app does not carry
`get-task-allow`. Debug builds still do.

Signing exists so that the Keychain trusts every rebuild. A team-signed build has
a designated requirement that names the team and bundle identifier. An ad hoc
build is trusted only by its exact code hash, so it prompts after every rebuild
(see [decision 0006](../decisions/0006-psd-developer-id-signing.md)).

That leaves two build modes:

| Mode | When | Result |
|------|------|--------|
| Signed (no flag) | Installing on a Mac that has the PSD Developer ID certificate and private key in the login keychain | Stable Keychain trust. The first install asks once, and you choose **Always Allow**. |
| `CODE_SIGNING_ALLOWED=NO` | CI, CodeQL autobuild, the verify gate, any Mac or runner without the certificate | Builds and tests, but the output is ad hoc signed. Use it to test, not to install, because the Keychain prompts after every install. |

Failure signature: without the certificate and without the flag, the build stops
with `No signing certificate "Developer ID Application" found`. CI runners are not
expected to hold the PSD certificate, which is why every `xcodebuild` in `ci.yml`
carries the flag. [AGENTS.md](../../AGENTS.md) makes the same rule: keep
`CODE_SIGNING_ALLOWED=NO` on the gate commands. Dropping it from CI would fail the
build on a runner without the certificate.

### Local build options

- **Gate only:** run the four commands above as written, with the flag, on any
  Mac with Xcode.
- **Install a signed build:** check the identity with
  `security find-identity -v -p codesigning | grep 87DL7L9GU6`. Then build
  Release with `-derivedDataPath build` and no signing flag. Remove the old bundle
  and copy with `ditto`, because `cp -R` over an existing `.app` merges stale
  files:

  ```sh
  rm -rf /Applications/LifeOSMenubar.app
  ditto build/Build/Products/Release/LifeOSMenubar.app /Applications/LifeOSMenubar.app
  open /Applications/LifeOSMenubar.app
  ```

- **Xcode Run without the certificate:** Debug is signed too, so the Run button
  needs the certificate. Without it, build from the command line with the flag, or
  switch the target to **Sign to Run Locally** in your checkout and do not commit
  that change.
- **Check the signature:** `codesign -d -r- /Applications/LifeOSMenubar.app`
  should show a requirement naming `com.krishagel.LifeOSMenubar` and team OU
  `87DL7L9GU6`.

### Release scope

There is no notarized release. The build is signed with a Developer ID
certificate but has no hardened runtime or secure timestamp, and Debug builds
carry `get-task-allow`. A locally built app has no quarantine attribute, so
Gatekeeper does not block it, but it should not be expected to survive being
zipped and sent to another Mac. No workflow in `.github/workflows/` builds,
signs or publishes a release artifact; "release" here means a Release-configuration
build installed locally. Whoever picks up notarization starts from the existing
identity (decision 0006).

## Claude workflows

Two workflows wire Claude into pull requests. Neither runs on the macOS
`xcode-27` runner used by `ci.yml`. `claude.yml` is on-demand help that the
`@claude` mention starts. `claude-review.yml` is automatic review, and its
`claude-review` check is the one production repos require (see below).

- **`claude.yml` (Claude Code, on demand).** It starts on `issue_comment` created,
  `pull_request_review_comment` created, `issues` opened or assigned, and
  `pull_request_review` submitted. The single job `claude` runs only when the
  triggering text contains `@claude`: the comment body, the review body, or, for
  issues, the issue body or title. It checks out the repository with
  `fetch-depth: 1` and `persist-credentials: false`, then runs
  `anthropics/claude-code-action` (SHA-pinned, `# v1`) with the
  `CLAUDE_CODE_OAUTH_TOKEN` secret. Its permissions are read-only
  (`contents`, `pull-requests`, `issues`, `actions`) plus `id-token: write`. The
  `actions: read` grant lets Claude read CI results on a PR.
- **`claude-review.yml` (automatic PR review).** It starts on `pull_request`
  `opened`, `synchronize`, `ready_for_review` and `reopened`. The job
  `claude-review` calls the org reusable `reusable-claude-review.yml` and passes
  the `BEDROCK_API_KEY` secret, so the model runs through Bedrock. It is skipped
  when the actor is `dependabot[bot]`. A second job, `claude-review-dependabot`,
  carries the same name `claude-review` and calls the no-op
  `reusable-claude-review-skip.yml`. Production repos require a
  `claude-review / claude-review` check; the skipped job above reports only
  `claude-review`, so the no-op keeps that required context passing for Dependabot
  PRs. The
  `id-token: write` grant must come from the caller, because the org default token
  is read-only and a reusable cannot raise it. Dependabot-triggered callers cannot
  grant it, which would fail at startup, so the skip job exists.

`reviewers: ["claude[bot]"]` in `.psd/verify.json` refers to the bot that
`claude-review.yml` posts as.

## SHA-pinned actions

The org requires Actions to be pinned (`sha_pinning_required`). A tag-pinned
`uses:` fails the whole run at startup rather than failing a step. Every external
`uses:` here is a 40-character commit SHA with the version in a trailing comment,
for example `actions/checkout@3d3c42e5… # v7.0.1`. The org reusable workflows are
pinned the same way: tag `v1.22.4` for `reusable-security-scan.yml` and
`reusable-openwiki.yml`, and tag `v1.23.0` for the Dependabot auto-merge
reusable. Dependabot's `github-actions` ecosystem bumps these pins, so when you
add a workflow, pin by SHA from the start. Those bump PRs wait out the 7-day
cooldown for third-party actions; org reusables under `PSD401/.github` are
excluded from it (see Dependabot update schedule and cooldown below).

## Security scan

`security-scan.yml` calls the org reusable `reusable-security-scan.yml` with
`contents: read`. It runs on every PR, on push to `main`, on a Monday 09:00 UTC
cron, and on manual dispatch. It is the only workflow that keeps a `push`
trigger, so a direct push to `main` gets its secret scan immediately. CodeQL is
separate: it runs as org-enforced default setup, autobuilds with
`CODE_SIGNING_ALLOWED=NO`, and cannot be replaced by a repo-local workflow. See
[Repo plumbing](../architecture/repo-plumbing.md#security-scan-and-codeql) for the toolchain
constraint on vendored code.

## Dependabot auto-merge

`dependabot-auto-merge.yml` fires on every `pull_request`, but its job's `if`
limits it to PRs authored by `dependabot[bot]`. It calls the org reusable
`reusable-dependabot-auto-merge.yml` with `merge_method: squash` and
`psd_reusable_pins: true`, and grants only `contents: write` and
`pull-requests: write` to that job (top-level permissions are empty). The
workflow's header comment states the policy: auto-merge is enabled only when every
update is a patch to a development dependency, or a patch or minor bump of the
shared workflows in `PSD401/.github`. GitHub then merges once required checks
pass. Everything else, including a `KeyboardShortcuts` bump, waits for a person.
`Package.swift` pins that dependency with `exact:`, so such a PR must change
more than the resolved file and needs real review.

### Dependabot update schedule and cooldown

Dependabot is configured in `.github/dependabot.yml`. Both the `swift` and the
`github-actions` ecosystems open weekly update PRs on Monday. The config omits
`target-branch` on purpose: `main` is the default branch, and setting
`target-branch` would also disable Dependabot security updates for that ecosystem.

The `github-actions` ecosystem has a 7-day default cooldown, so a newly released
third-party action version waits 7 days before Dependabot opens a PR for it. The
`swift` ecosystem has no cooldown. The exclude list `PSD401/.github/*` removes the
org's own reusable workflow pins from the cooldown, so a bump to a
`PSD401/.github` reusable workflow opens as soon as its release is out. The
pattern is matched case-sensitively, so it is written with the same owner casing
as the `uses:` lines. Bumps that open this way are still gated by the auto-merge
policy above: a patch or minor bump of a shared workflow can merge once required
checks pass.

## OpenWiki workflow

`openwiki.yml` rebuilds the generated wiki. It runs on a Monday 08:00 UTC cron and
on manual dispatch, and has no push trigger. It calls the org reusable
`reusable-openwiki.yml` with `base_branch: main`. `GITHUB_TOKEN` is read-only
(`contents: read`, `pull-requests: read`); writes go through the `psd-automation`
GitHub App using `PSD_AUTOMATION_APP_PRIVATE_KEY`, and `BEDROCK_API_KEY` supplies
the model. Generated OpenWiki pages are regenerated, not hand-edited. Change the source
or docs and let the next run regenerate them; AGENTS.md says the same. Check the
workflow's completed runs before relying on automatic updates.

## The verify gate

`.psd/verify.json` is the machine-readable Definition of Done for agent sessions
that use the `psd-coding-system` plugin. Nothing in CI reads it. Its settings:

- `strictness: "block"`: the session cannot finish until the gate is green.
- `baseline.allow_preexisting_failures: false`: a red baseline is no excuse.
- `e2e_required: false`, `e2e_flows: []`: there is no browser surface. UI changes
  are evidenced by a screenshot (`screenshot_dir: ".verification"`).
- `reviewers: ["claude[bot]"]`: the review bot that posts on every PR. Do not add
  a login that only posts on request.
- `commit_learnings: false` and `auto_worktree: true`.

Two of the three commands are `xcodebuild`, so the gate can only be satisfied on
macOS with Xcode. An agent in a Linux container cannot reach green.

## Branching

`main` is the only long-lived branch and the default branch
([decision 0001](../decisions/0001-single-main-branch.md)). Cut work branches from
`main` as `feature/<issue>-<slug>` or `fix/<slug>`, and merge them through a PR
to `main`. `ci.yml` runs on every PR to `main`, and the Claude review job runs
on the same PR events.

## PR evidence bar

From [AGENTS.md](../../AGENTS.md#pr-evidence-bar), a PR is reviewable only when its
body shows:

1. The tracked issue it closes, and a one-sentence purpose. One concern per PR.
2. Lint output: `swift format lint --strict …` exited 0 with zero warnings.
3. `swift test` and `xcodebuild test` output with the pass count, for the full
   suite, not a subset.
4. The Release `xcodebuild build` exiting 0.
5. A screenshot of the running panel or window for any UI change.
6. For a bug fix, the regression test and why it failed before.
7. Disclosure of AI assistance and its extent.

Assertions are not evidence, so paste the command and its result. AGENTS.md also
forbids suppressions (`// swift-format-ignore`) and disabled or deleted tests
used to get green; weakening CI is an automatic blocker, so a PR that does any of
these is not reviewable regardless of its evidence.

## Change checklist

- Changing the runner or deployment target: update `ci.yml` `runs-on` in the same PR
  as every `MACOSX_DEPLOYMENT_TARGET` and `Package.swift` (decision 0004).
- Changing signing settings: re-check `codesign -d -r-` output and the Keychain
  behaviour. Do not drop `CODE_SIGNING_ALLOWED=NO` from CI.
- Editing a workflow: SHA-pin new actions, and remember that a PR which edits
  `claude-review.yml` gets no AI review comment, because the action requires the
  workflow to match the default branch.
- Adding a required check: avoid `paths-ignore` for it (see above).
