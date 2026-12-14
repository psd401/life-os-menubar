---
type: Concept
title: Nexus design system rules
description: How the App target consumes NexusKit tokens, where the theme is applied, the vendoring and refresh policy for Vendor/NexusKit, the copy rules, the accessibility chrome wrapper, and the documented exceptions to "tokens only".
tags: [nexus, nexuskit, design-system, swiftui, vendoring, accessibility, theming]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-14T08:08:51.687Z
sources:
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-16a6a536c0a5303df5e05c6c
    resource: repo://Package.swift
  - id: openwiki-source-33ee8fe081f15f72b0b9aec1
    resource: repo://Sources/LifeOSMenubarApp/LifeOSMenubarMain.swift
  - id: openwiki-source-3f1790ccc8d870054d54d7bb
    resource: repo://Sources/LifeOSMenubarApp/NexusChrome.swift
  - id: openwiki-source-3a0ac59be334d578b573803d
    resource: repo://Sources/LifeOSMenubarApp/PanelController.swift
  - id: openwiki-source-a87b8213e4147b779bca70c1
    resource: repo://Sources/LifeOSMenubarApp/PanelView.swift
  - id: openwiki-source-2ea413cdd2988dc04ff355e9
    resource: repo://Sources/LifeOSMenubarApp/QuickCaptureView.swift
  - id: openwiki-source-8d0cccb82ec9f8fc73d8165a
    resource: repo://Sources/LifeOSMenubarApp/QuickCaptureWindowController.swift
  - id: openwiki-source-7670bd573a475a410223ad10
    resource: repo://Sources/LifeOSMenubarApp/SettingsView.swift
  - id: openwiki-source-6b98ac04972fa575d18ee84d
    resource: repo://Sources/LifeOSMenubarApp/SettingsWindowController.swift
  - id: openwiki-source-33a7895eb1e0aa5a3ceeea4f
    resource: repo://Sources/LifeOSMenubarApp/StatusItemController.swift
  - id: openwiki-source-1eab9f3fe11c962a7c7cacbe
    resource: repo://Sources/LifeOSMenubarApp/TaskDetailView.swift
  - id: openwiki-source-8576a762a2d28ad855870278
    resource: repo://Vendor/NexusKit/Package.swift
  - id: openwiki-source-0ad04b3370f88a2ed7db0bc7
    resource: repo://Vendor/NexusKit/Sources/NexusKit/Nexus.swift
  - id: openwiki-source-877ccb29b8891328720b121a
    resource: repo://Vendor/NexusKit/Sources/NexusKit/NexusFonts.swift
  - id: openwiki-source-4dddd0db076a14b4e76a695e
    resource: repo://Vendor/NexusKit/VENDORED.md
generated: { by: "openwiki/0.9.0", at: "2026-12-14T08:08:51.687Z" }
---

# Nexus design system rules

Life OS Menubar uses the PSD **Nexus** design system through **NexusKit**, a SwiftUI
package vendored at `Vendor/NexusKit/`. This page collects the rules a contributor
must follow when touching UI in the App target. The *why* is in
[decision 0003](../decisions/0003-nexus-design-system.md); how the shell is built
is in [App UI shell](../architecture/app-ui-shell.md).

## What NexusKit is here

- A **local SwiftPM package** (`.package(path: "Vendor/NexusKit")` in the root
  `Package.swift`, and an `XCLocalSwiftPackageReference` in the Xcode project). The
  App target depends on it; Core must not (the design system is presentation only).
- Its manifest declares `swift-tools-version: 6.2`, `platforms: [.iOS(.v26), .macOS(.v26)]`,
  Swift 6 language mode, and bundles `Fonts` as a copied resource. That platform
  line is the source of the app's macOS 26 deployment floor
  ([decision 0004](../decisions/0004-macos-26-floor.md)).
- `Nexus.swift` is the token core: `NexusTheme` and `NexusPalette` (five themes:
  `nexus`, `commons`, `dark`, `commons-dark`, `high-contrast`), the `\.nexus`
  environment value, `NexusFont`, `NexusSpace`, `NexusRadius`, `NexusSize`,
  `NexusMotion`, and `.nexusGlass(in:)`. Sibling files add components (`NexusBadge`,
  `NexusFlowLayout`, `NexusMark`, charts, data grids, agent surfaces).
- The package ships far more than this app uses. Agent-pattern components
  (companion, plan preview, activity log and so on) are deliberately out of scope
  because the app has no agent.

## Token rule

Every color, font, spacing, radius, size, and motion value in the App target comes
from NexusKit: `NexusFont`, `NexusSpace`, `NexusRadius`, `NexusSize`, `NexusMotion`,
and the palette read through `@Environment(\.nexus)`. No raw hex, font family, or
pixel value where a token exists. Examples in the code: the popover width is
`NexusSize.panelWidth`; the quick-capture width is `NexusSize.railWidth + NexusSpace.s24`;
inputs use `NexusSize.macControl`; status chips are `NexusBadge` with a tone.

Where Nexus has no token, the app names a single constant rather than scattering
literals (for example `PanelMetrics.height`, since Nexus has no panel-height token,
and geometry constants for the settings window).

### Documented exceptions

Only two places keep raw values on purpose, each explained at its call site:

1. **The 1pt hairline** on `line` borders and strokes. NexusKit's own components use
   the same literal and there is no stroke-width token.
2. **`StatusItemBadgeRenderer`** in `StatusItemController.swift`. It draws a macOS
   *template* image: the system masks it and tints it to the menu bar, so the black
   is a mask, not a color choice, and a Nexus color would be discarded and break in a
   light menu bar. Its 9pt digits and bubble geometry are menu-bar metrics, since
   Nexus has no menu-bar scale; only the icon box maps to a token (`NexusSize.iconSm`).

Anything else that looks like a raw value is a deviation to fix, not a precedent.

## Theme application point and font registration

```mermaid
flowchart TD
  Main["LifeOSMenubarMain.main: NexusFonts.register()"] --> Hosts
  subgraph Hosts["Hosts apply the theme once per tree"]
    P["PanelController: NSHostingController(rootView.nexusTheme)"]
    S["SettingsWindowController: NSHostingView(... .nexusTheme)"]
    Q["QuickCaptureWindowController: NSHostingView(... .nexusTheme)"]
  end
  Hosts --> Env["NexusThemeModifier resolves family + colorScheme + contrast"]
  Env --> Views["Child views read palette via @Environment(\\.nexus)"]
```

- **Fonts first.** `LifeOSMenubarMain.main()` calls `NexusFonts.register()` before
  `NSApplication` runs. It registers the bundled Newsreader, Public Sans, IBM Plex
  Mono and Caveat TTFs for the process (idempotent). Skipping it is a silent failure:
  `NexusFont` names fonts by family, and an unregistered family falls back to the
  system font with no error.
- **Theme at the host, never inside the view.** `.nexusTheme(family: .nexus)` is
  applied in `PanelController`, `SettingsWindowController`, and
  `QuickCaptureWindowController`, once per hosted SwiftUI tree. `NexusThemeModifier`
  reads `colorScheme` and `colorSchemeContrast`, resolves a `NexusTheme` (increased
  contrast in light mode selects `high-contrast`; dark selects `dark`), and writes the
  palette into the environment of its **children**, along with tint, foreground ink,
  and a `surfaceCanvas` background. A view that applied the modifier to itself would
  still read the default light palette. The default for `\.nexus` is the light `nexus`
  palette.
- Because palette resolution happens in the environment, views follow system light/dark
  and contrast changes without any app code.

## Glass chrome: use `nexusChrome`, not `nexusGlass`

NexusKit's `.nexusGlass(in:)` swaps to a solid `surfaceRaised` fill with a `line`
border only under **Reduce Transparency**. The Nexus macOS guideline also requires the
swap under **Increase Contrast**, and macOS lets the two be toggled independently.
`Sources/LifeOSMenubarApp/NexusChrome.swift` therefore defines an app-owned modifier,
`.nexusChrome(in:)`:

- If `colorSchemeContrast == .increased` **or** `accessibilityReduceTransparency` is
  on, it draws the solid branch (`palette.surfaceRaised` in the shape plus a 1pt
  `palette.line` stroke), deliberately identical to NexusKit's own fallback.
- Otherwise it defers to `.nexusGlass(in:)`.

Rules: views call `.nexusChrome(in:)` for floating glass and never `.nexusGlass`
directly. Current users are the panel header and footer rows, the task-detail header
control, and the quick-capture ask row. Glass is for controls and navigation; content
(task rows, text areas) stays on solid "paper" surfaces. The wrapper exists only
because `Vendor/NexusKit/` cannot be edited; the file's comment says to drop it and go
back to `.nexusGlass` once NexusKit reads `colorSchemeContrast` upstream.

## Vendoring and refresh policy

`Vendor/NexusKit/` is a **verbatim copy** of `design-system/nexus/apple/NexusKit` in
the internal `psd401/psd-dev-standards` repo. The authoritative record (source
commit, vendoring date, recipe) is
[`Vendor/NexusKit/VENDORED.md`](../../Vendor/NexusKit/VENDORED.md).

- **Never hand-edit anything under `Vendor/`.** Changes flow one way: design-system
  artifact → `psd-dev-standards` → this repo. A local edit forks the design system,
  the failure the shared package exists to prevent. `VENDORED.md` is the only file in
  the directory this repo owns.
- **Workarounds live in app code.** When NexusKit behaves in a way the app cannot
  accept, the fix is an app-owned wrapper (`nexusChrome`) or a documented deviation,
  or an upstream change followed by a re-vendor.
- **Refresh recipe.** Sparse-clone `psd-dev-standards` (`design-system/nexus`), record
  `git rev-parse HEAD`, remove `Vendor/NexusKit/Sources`, `Package.swift` and
  `README.md`, copy the upstream package contents over, update the source-commit row in
  `VENDORED.md`, then re-run the verify gate: a recursive `diff` of the upstream
  directory against `Vendor/NexusKit` (excluding `VENDORED.md`) must be empty.
- **Dependabot does not track it.** It is a local path package, not a resolved remote
  one, so refreshes are manual. A refresh can change the platform floor (see
  [decision 0004](../decisions/0004-macos-26-floor.md)) and must be checked against
  CI; the Xcode 26.6 type-check failure in `NexusGallery2.swift` was fixed upstream in
  `psd-dev-standards#194` and re-vendored, which is the intended path for such
  breakage.

## Writing-copy rules

UI copy follows the Nexus writing rules (restated in `AGENTS.md`):

- **Sentence case**, no emoji.
- **Buttons are verbs with objects**: `Add task`, `Close task`.
- **A status color is always paired with a word or an icon.** The tone color only
  reinforces the meaning. This is why status verdicts are `NexusBadge` labels such as
  `Signed in · @login`, `Not valid`, and the section count badges, never a bare colored
  dot. `NexusBadge` tones follow Nexus semantics: the task sections map inbox to
  `attention` (work that needs a decision), active to `flow`, next and scheduled to
  `info`, and waiting and someday to neutral; settings verdicts use `success`/`danger`.
  Degraded notices are not badges: `PanelNotice` and the task-detail warning draw the
  `warningInk` text on `warningSoft` with a warning-triangle icon, so the icon and the
  sentence carry the meaning and the color only reinforces it.
- Controls whose visible content is only an icon or number need an accessibility label.

## Documented deviations from Nexus macOS patterns

These are forced rather than chosen, and are recorded in decision 0003 and at the
call sites:

- **Panel host** stays `NSStatusItem` + `NSPopover` (keyboard-first focus), not
  `MenuBarExtra`; the visuals still follow `MacMenuBarExtra`.
- **Quick capture** stays an activating, floating titled window rather than a
  `.nonactivatingPanel`, so the title field takes first responder when the hotkey fires.
- **Quick capture stays opaque.** `NexusThemeModifier` always ends with a
  `surfaceCanvas` background, so a see-through bar would require editing a vendored
  file. Glass is applied only to the ask row.

## Checklist for UI changes

1. Pull every value from a Nexus token; if none exists, use a single named constant
   with a comment explaining why.
2. Apply `.nexusTheme` at the host controller, not in the view.
3. Use `.nexusChrome(in:)` for glass; keep content on solid surfaces.
4. Follow the copy rules and pair status colors with words or icons.
5. Do not touch `Vendor/`; refresh via `VENDORED.md` and record the new commit.
6. There are no automated tests for the App target, so include screenshots in the PR
   (light, dark, and Increase Contrast / Reduce Transparency where chrome is involved).
