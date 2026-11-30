---
okf_version: "0.1"
type: "Decision record"
title: "Decision 0001: single main branch"
description: "Record of merging dev into main with a merge commit and deleting dev, so main is the default and only long-lived branch and CI runs on pull requests to it."
tags: [decision, branching, git, ci, repo-lifecycle]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-30T08:08:37.846Z
sources:
  - id: openwiki-source-164e2da859b5277df81c7d94
    resource: repo://.github/workflows/ci.yml
  - id: openwiki-source-2ec11422580d5c42b11b6396
    resource: repo://.github/workflows/security-scan.yml
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
generated: { by: "openwiki/0.9.0", at: "2026-11-30T08:08:37.846Z" }
---

# 0001 — Single `main` branch; `dev` merged and deleted

**Date:** 2026-10-31 · **Status:** Implemented ([#17](https://github.com/psd401/life-os-menubar/issues/17))
· **Driver:** psd-dev-standards 01 (repo lifecycle), 06 (CI/CD enforcement)

## Context

v1 shipped entirely on `dev` (phases #2–#7, PRs #8–#15). `main` was the default
branch but held only the Claude workflows, the README stub, and the MIT LICENSE
added when the repo was transferred to `psd401` and made public. The two branches
had diverged: `main` was 6 commits ahead and 21 behind.

That split is actively harmful once the repo is public and standardized:

- The default branch is what a visitor clones. Anyone following the README got a
  repo with no app in it.
- CI triggered on `dev` only, so nothing validated the default branch.
- Two long-lived branches means every future PR needs a base-branch decision.

## Decision

`main` is the default and the only long-lived branch. `dev` was merged into
`main` with a **merge commit** (`--no-ff`) so v1's history is preserved and
reachable from `main`, then deleted. CI triggers moved from `dev` to `main`.

## Alternatives rejected

- **Fast-forward or reset `main` to `dev`.** Would have discarded the LICENSE and
  Claude-workflow commits that exist only on `main`.
- **Squash the merge.** Collapses 21 commits of v1 history into one and leaves
  `dev` not an ancestor of `main`. The history is the record of how the label
  contract and sync path were arrived at; it is worth keeping.
- **Keep `dev` as an integration branch.** A one-maintainer, tier-C experiment
  does not have the release cadence that justifies a second long-lived branch.

## Consequences

- Every PR bases on `main`. Branch names are `feature/<issue>-<slug>` or
  `fix/<slug>`, cut from `main` (rule stated in `AGENTS.md`).
- The workflows now key off `main`: `.github/workflows/ci.yml` runs on
  `pull_request` to `main` (skipped for Markdown-only changes, and not re-run
  on push), and `security-scan.yml` additionally runs on push to `main`. See
  [repo plumbing](../architecture/repo-plumbing.md) for the full workflow table.
- Local clones that tracked `dev` need `git remote prune origin` and a
  re-checkout of `main`.
- Deleting a base branch **closes** any PR targeting it; GitHub does not
  retarget them. `gh pr list --state open --json baseRefName` returned no open
  PRs before `dev` was deleted, so nothing was lost — but that check is the
  precondition, not a formality.
- No release branch exists. When signing and distribution arrive, tags on `main`
  are the intended mechanism, not a branch.
