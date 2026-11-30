---
okf_version: "0.1"
type: "Decision record"
openwiki_generated: true
title: "Decision 0004: macOS 26 floor"
description: "Why the app's deployment floor is macOS 26 (Swift 6.2 tools, Xcode 26+), what had to move together to enforce it, and why CI runs on xcode-27 rather than macos-26."
tags: [decision, macos-26, deployment-target, ci, nexuskit]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-30T08:08:37.846Z
sources:
  - id: openwiki-source-164e2da859b5277df81c7d94
    resource: repo://.github/workflows/ci.yml
  - id: openwiki-source-c1b04ad1debf204fb553c8e9
    resource: repo://LifeOSMenubar.xcodeproj/project.pbxproj
  - id: openwiki-source-16a6a536c0a5303df5e05c6c
    resource: repo://Package.swift
  - id: openwiki-source-23775c3de52f3ab95a13cb8b
    resource: repo://README.md
  - id: openwiki-source-4dddd0db076a14b4e76a695e
    resource: repo://Vendor/NexusKit/VENDORED.md
generated: { by: "openwiki/0.9.0", at: "2026-11-30T08:08:37.846Z" }
---

# 0004 — Raise the deployment floor to macOS 26

**Date:** 2026-10-31 · **Status:** Implemented
([#19](https://github.com/psd401/life-os-menubar/issues/19))

## Context

Before this decision the app targeted macOS 15: `Package.swift` declared
`platforms: [.macOS(.v15)]`, the Xcode project set
`MACOSX_DEPLOYMENT_TARGET = 15.0`, and CI ran on the `macos-15` runner.

Adopting NexusKit ([0003](0003-nexus-design-system.md)) requires macOS 26 APIs
(its liquid-glass components are `@available(iOS 26.0, macOS 26.0, *)`, and the
package itself declares `platforms: [.iOS(.v26), .macOS(.v26)]` with
`swift-tools-version: 6.2`). That makes the floor a consequence of the design
decision rather than an independent choice — but it is a user-visible break, so
it is recorded on its own.

## Decision

Raise `MACOSX_DEPLOYMENT_TARGET` to 26.0 and `Package.swift` to the matching
platform when NexusKit lands. Do not ship a compatibility path for macOS 15.

## Alternatives rejected

- **Stay on macOS 15 and skip Nexus.** Rejected: being off the design-system
  standard is a worse outcome than a floor bump for an app with one install.
- **Conditional availability (`if #available(macOS 26)`) with a styled and an
  unstyled path.** Two visual code paths in views that have no test coverage, for
  the benefit of users who do not exist. This is the kind of configuration
  surface standard 02's "smallest system that works" tells us not to build.
- **Bump to macOS 26 now, ahead of NexusKit.** Pointless: the break buys nothing
  until the dependency that needs it arrives.

## Consequences

- Anyone on macOS 15 cannot run versions from #19 onward. The pre-Nexus commits
  on `main` remain buildable for macOS 15 if that is ever needed.
- **CI must move off the `macos-15` runner** to one that can build for macOS 26.
  `.github/workflows/ci.yml` selects the runner with `runs-on`; that line changes
  in the same PR as the deployment target, or CI fails. This is the easiest part
  of #19 to forget. See [CI and release](../operations/ci-and-release.md).
- **Every** `MACOSX_DEPLOYMENT_TARGET` entry in `project.pbxproj` and the
  `Package.swift` platform must move together; a mismatch produces an app that
  builds through SwiftPM and fails through Xcode, or vice versa. Do not trust a
  count from this page — run
  `grep -c MACOSX_DEPLOYMENT_TARGET LifeOSMenubar.xcodeproj/project.pbxproj`
  and change them all (six at the time of writing: Release at project level, plus
  Debug and Release for each of the three targets).

## As implemented

All six `MACOSX_DEPLOYMENT_TARGET` entries are `26.0`, alongside
`platforms: [.macOS(.v26)]` and `swift-tools-version: 6.2` in `Package.swift` —
the tools version is NexusKit's floor, not just the platform. The Release
`xcodebuild build` reports `--deployment-target 26.0`, which is how the move was
verified rather than assumed.

CI moved off `runs-on: macos-15` — that image ships Xcode 16 and cannot build
for macOS 26 at all, so leaving the line alone would have failed every check.

The first attempt was `macos-26`, and it failed, which is worth recording
because the obvious choice is the wrong one. The Xcode 26 type checker gave
up on one of NexusKit's canvas-preview files:

```
Vendor/NexusKit/Sources/NexusKit/NexusGallery2.swift:223:13: error: the
compiler is unable to type-check this expression in reasonable time; try
breaking up the expression into distinct sub-expressions
```

The same file compiled on the dev machine's Xcode 27.2. The file is vendored
(see `Vendor/NexusKit/VENDORED.md`: do not edit anything in that directory), so
"break up the expression" was not available: editing it would fork the design
system, and it is a `NexusGallery2` preview rather than anything the app calls,
so there was nothing to work around in our own code either.

CI therefore runs on **`xcode-27`** — macOS 27 with Xcode 27, the toolchain the
app is developed against. That label is currently a GitHub **preview** image;
move to the stable macOS 27 label when one exists.

The practical rule this leaves behind: **the CI runner has to match the
toolchain NexusKit compiles on, not merely the one that can target the
deployment floor.** Those are different constraints, and only the second one
is obvious from the deployment target.

The README's requirements block — the single copy of the floor — reads
macOS 26 / Xcode 26 / Swift 6.2 and links here for the reason.

### Update — 2026-11-01: fixed upstream

"Break up the expression" was not available *here*, but it was upstream.
CodeQL default setup autobuilds Swift on `macos-26-arm64` with Xcode 26.6, and
the org's enforced security configuration rules out any other CodeQL setup, so
the same type-check failure also failed `Analyze (swift)` on #26. The closure
was split in the Nexus design-system artifact, exported to
[psd-dev-standards#194](https://github.com/psd401/psd-dev-standards/pull/194),
and re-vendored at `2cf8879`. Xcode 26.6 now builds the app: `Analyze (swift)`
passed on #26 (run 41325447768). CI stays on `xcode-27`; the Xcode 26 minimum
in the README is now exercised by CodeQL's autobuild on every PR.
