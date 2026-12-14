---
type: architecture
title: App UI shell (AppKit + SwiftUI)
description: How the LifeOSMenubar app target turns Core view models into a menu bar status item with a count badge, a popover panel with task detail, a settings window, and a global-hotkey quick-capture window. Covers the controller/view split, where the Nexus theme is applied, and the rule that views hold no business logic.
tags: [appkit, swiftui, menubar, nexus, status-item, quick-capture, settings, architecture]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-14T08:08:51.687Z
sources:
  - id: openwiki-source-8037e2358a2c4f9b2c722a11
    resource: repo://AGENTS.md
  - id: openwiki-source-e82673c4c1ee2f8e344e94e2
    resource: repo://Sources/LifeOSMenubarApp/AppDelegate.swift
  - id: openwiki-source-57475fc42da01ba2f9e36537
    resource: repo://Sources/LifeOSMenubarApp/KeyboardShortcutsNames.swift
  - id: openwiki-source-33ee8fe081f15f72b0b9aec1
    resource: repo://Sources/LifeOSMenubarApp/LifeOSMenubarMain.swift
  - id: openwiki-source-3f1790ccc8d870054d54d7bb
    resource: repo://Sources/LifeOSMenubarApp/NexusChrome.swift
  - id: openwiki-source-3a0ac59be334d578b573803d
    resource: repo://Sources/LifeOSMenubarApp/PanelController.swift
  - id: openwiki-source-a87b8213e4147b779bca70c1
    resource: repo://Sources/LifeOSMenubarApp/PanelView.swift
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
  - id: openwiki-source-70ad5ab5f69004a59faf162a
    resource: repo://Sources/LifeOSMenubarCore/QuickCaptureViewModel.swift
  - id: openwiki-source-1b2bc1fcb81cfb39ba97df65
    resource: repo://Sources/LifeOSMenubarCore/TaskListViewModel.swift
generated: { by: "openwiki/0.9.0", at: "2026-12-14T08:08:51.687Z" }
---

# App UI shell (AppKit + SwiftUI)

The `LifeOSMenubar` target (`Sources/LifeOSMenubarApp`) is the presentation layer
over `LifeOSMenubarCore`. It owns four surfaces: a **status item** with a count
badge, a **panel** (an `NSPopover` hosting the task list and task detail), a
**settings window**, and a **quick-capture window** opened by a global hotkey.
Everything stateful or branching lives in Core view models; this target
composes them and draws them. See the [architecture overview](overview.md) for
the target split and [decision 0003](../decisions/0003-nexus-design-system.md)
for why the surfaces look the way they do.

## Controller/view split

Each surface has the same two-part shape:

| Surface | AppKit controller (owns the host) | SwiftUI root view |
|---------|-----------------------------------|-------------------|
| Menu bar item | `StatusItemController` | none — draws an `NSImage` |
| Panel | `PanelController` (`NSPopover`) | `PanelView` → `TaskDetailView` |
| Settings | `SettingsWindowController` (`NSWindow`) | `SettingsView` |
| Quick capture | `QuickCaptureWindowController` (`NSWindow`) | `QuickCaptureView` |

- **Controllers** own window/popover lifecycle, activation policy, focus, and
  placement — the things SwiftUI cannot express. They are `@MainActor`, take
  their collaborators through `init`, and expose a small verb (`toggle`,
  `showSettings`, `showCapture`).
- **Views** are SwiftUI value types that observe a Core view model
  (`@ObservedObject` / `@StateObject`), render its state, and forward user
  intent as closures or method calls. They get the access token by calling an
  injected `tokenProvider` closure at the moment of each request rather than
  capturing a token, so a long-open detail view keeps working past token expiry.

### Views hold no business logic

This is a repository rule (`AGENTS.md`): Views hold no business logic; if logic
is needed, it belongs in a Core view model with a test. The App target has no
test target by design, so logic here would sit outside the test gate. In practice the views
contain only presentation decisions — which sub-view to show, tones and
accessibility labels, layout, focus. Examples of where the line falls:

- `PanelView` picks between the repository-setup card, `TaskDetailView`, and the
  task list based on `settingsViewModel.isRepositoryConfigured` and a local
  `selectedIssue`. The sections, Today list, filters, counts, and error
  messages all come from `TaskListViewModel`.
- `TaskDetailView` calls `changeStatus`, `changePriority`,
  `setNonContractLabel`, `close`, and `addComment` on `TaskDetailViewModel`, then
  reports the returned issue upward via `onIssueUpdated`. Contract-label rules
  stay in Core (`ContractLabelFamily`, `LabelRules`).
- `QuickCaptureView` and the panel's inline composer both just bind to a
  `QuickCaptureViewModel` and call `submit(token:)`.

Local `@State` is limited to ephemeral UI state: the selected issue, the
All/Today segmented mode, filter-section expansion, the saved-filter name draft,
the close-confirmation dialog, and the "copied code" flag.

## Composition and wiring

`LifeOSMenubarMain` registers the bundled Nexus fonts (`NexusFonts.register()`)
before anything renders, then installs `AppDelegate`. `AppDelegate` is the only
place the shell's collaborators are constructed (see the
[overview](overview.md#the-app-targets-composition-root)); it sets the
activation policy to `.accessory` and passes closures that bridge UI events to
Core:

- `openSettings` and `quit` closures go into `PanelView`; `NSWorkspace.shared.open`
  is supplied to `SettingsViewModel` as the verification-page opener because Core
  holds no AppKit.
- `onPanelOpen` (given to `StatusItemController`) asks the quick-add view model to
  focus its title field and triggers a refresh with a freshly renewed token.
- `onCreated` on the capture window reconciles the new issue into
  `TaskListViewModel` and then refreshes.
- `KeyboardShortcuts.onKeyUp(for: .quickCapture)` calls
  `QuickCaptureWindowController.showCapture()`.

There are **two** `QuickCaptureViewModel` instances sharing one
`GitHubRESTIssueClient`: one for the panel's inline composer and one for the
hotkey window. Their drafts are independent on purpose, so opening the hotkey
window never wipes a half-typed panel title.

```mermaid
flowchart TD
  Main["LifeOSMenubarMain: NexusFonts.register"] --> AD["AppDelegate: builds stores, clients, view models"]
  AD --> SIC["StatusItemController"]
  AD --> PC["PanelController (NSPopover)"]
  AD --> SWC["SettingsWindowController"]
  AD --> QWC["QuickCaptureWindowController"]
  PC --> PV["PanelView / TaskDetailView"]
  SWC --> SV["SettingsView"]
  QWC --> QV["QuickCaptureView"]
  PV --> VM["Core view models"]
  SV --> VM
  QV --> VM
  VM -->|"menuBarCountPublisher"| SIC
  HK["KeyboardShortcuts .quickCapture"] -->|"onKeyUp"| QWC
  SIC -->|"toggle"| PC
```

Controllers are built by `AppDelegate`, views are hosted by controllers, and the count flows from Core to the status item through a Combine publisher.

## Status item and count badge

`StatusItemController` creates an `NSStatusItem` and wires the button's action to
toggle the panel. `PanelController.toggle(anchoredTo:)` returns whether the panel
was opened, and only an open triggers `onPanelOpen`.

The badge is driven entirely by Core: the controller subscribes to
`TaskListViewModel.menuBarCountPublisher(for:)`, fed with
`SettingsViewModel.$menuBarCount`, and receives `(count, kind)` where `kind` is
`MenuBarCount` (`today`, `inbox`, or `off`). The publisher combines `issues`,
`projectFieldAccess`, and the setting using the *emitted* values, since
`@Published` emits before the property is assigned. The count ignores the
panel's search and filters, and Today reports 0 without `read:project` because
due dates are then unknown. Settings explains what the number counts, since the
badge is a bare numeral.

Rendering behavior in the controller:

- `updateBadge` skips redundant updates (same count and kind), switches the item
  between `squareLength` (no badge) and `variableLength` (badge), swaps the
  image, and sets an accessibility label that says what is counted ("due today",
  "in Inbox").
- With a count of 0 (including `off`), the image is the `checkmark.circle` SF
  Symbol. With a positive count it draws the symbol plus a pill containing the
  number, capped at "99+".
- The image is a **template image**: macOS tints it to the menu bar, and the
  number is cut out of the pill with `destinationOut` compositing. So
  `StatusItemBadgeRenderer` is the one place deliberately outside the Nexus
  palette; its black is a mask, not a color, and its 9pt digits and badge
  geometry are menu-bar metrics with no Nexus token (only the icon box uses
  `NexusSize.iconSm`).
- One caveat when changing it: the accessibility description set on the
  rendered image hard-codes "due today" regardless of kind, but the button's own
  label from `accessibilityLabel(count:kind:)` is what distinguishes Today from
  Inbox.

## Panel and task detail

`PanelController` wraps an `NSPopover` with `.transient` behavior (it closes on
outside click) and a fixed content size, `PanelMetrics.width` (the Nexus
`panel-width` token) by `PanelMetrics.height` (620, the single named constant
because Nexus has no token for panel height). `toggle` closes if shown;
otherwise it shows the popover below the status button and makes its window key
so the keyboard works immediately. The popover keeps one hosting controller for
its whole life, so views cannot rely on `onAppear` to detect "panel opened".
That is why `QuickCaptureViewModel.titleFocusRequest` exists: the status item's
`onPanelOpen` bumps it and the composer's `.onChange` refocuses the title field.

`PanelView` has three mutually exclusive states:

1. **Repository setup** — shown when no task repository is configured, with a
   single "Open settings" action instead of an empty list.
2. **Task detail** — when `selectedIssue` is set.
3. **Task list** — header, inline quick-add composer, All/Today picker, search,
   collapsible filter controls with saved filters, warning notices
   (refresh error, filter error, missing project-field scope), the scrolling
   sections, and a footer with refresh, "Updated …" time, and an overflow menu
   for settings and quit.

The inline composer is deliberately title-only so every task it creates carries
the contract defaults; success is reported inside the composer rather than by
revealing the new row, because the row may be hidden by Today mode, search, or
filters, and resetting those would discard view state the user chose (filters
persist to disk). Fuller overrides belong to the capture window.

`TaskDetailView` owns a `TaskDetailViewModel` through `@StateObject`, loads
detail in `.task`, and offers status, priority, and non-contract-label menus,
a confirmation-guarded "Close task" (which replaces the status with
`status:done` and closes the issue), a Markdown-ish body and comment renderer,
and a comment composer (Cmd-Return posts). Actions are disabled until detail has
loaded or while a mutation is in flight. Every successful change is pushed up
through `onIssueUpdated`, which `PanelView` forwards to
`taskListViewModel.reconcileRemoteIssue`, keeping the list consistent without a
refetch. Closing the issue returns to the list. See
[sync-and-label-contract](sync-and-label-contract.md) for the label rules these
menus enforce.

## Settings window

`SettingsWindowController` builds one `NSWindow` (titled, closable,
miniaturizable) and reuses it for the app's life (`isReleasedWhenClosed = false`).
Because the app is an accessory app with no Dock icon, `showSettings()` first
promotes the activation policy to `.regular` so the window can be brought to the
front and take focus, and `windowWillClose` restores `.accessory` — but only
if this controller was the one that promoted it. It then:

- clears first responder on the next run-loop turn, because otherwise SwiftUI
  focuses the first focusable control, which can be the shortcut recorder; a
  focused recorder is already recording, so the next chord (for example Cmd-W)
  would become the quick-capture shortcut and the global hotkey would be paused;
- calls `viewModel.refreshSignInState()` on every show, since the hosted view is
  built once and a `.task` would only run the first time. This keeps the
  signed-in badge honest after a token is revoked or expires between visits.

`SettingsView` is a grouped `Form`: GitHub sign-in (device flow, with code copy
and cancel), task repository entry with save-and-validate, an "Advanced"
disclosure for pasting a fine-grained token, and General (the
`KeyboardShortcuts.Recorder` bound to `.quickCapture`, the menu bar count
picker, and launch at login). The token field is disabled while a device-flow
sign-in is pending because both paths write the same Keychain item. Leaving the
view cancels an in-flight sign-in but never touches a stored credential; only
"Sign out" removes one. Status verdicts are always a word plus color (`NexusBadge`).
Sign-in, repository validation, and persistence errors all come from
`SettingsViewModel` state; the view only renders them.

## Quick-capture window and global hotkey

The hotkey name is declared once in `KeyboardShortcutsNames.swift`
(`KeyboardShortcuts.Name.quickCapture`) and shared by two consumers:
`AppDelegate` registers `onKeyUp` for it, and `SettingsView` hosts the recorder
for it. The library persists the user's chosen shortcut. See
[decision 0003](../decisions/0003-nexus-design-system.md) for the window's
deviations from the Nexus `MacQuickAsk` pattern.

`QuickCaptureWindowController` configures a floating, centered, borderless-looking
window (hidden title, transparent titlebar, movable by background,
`.floating` level, `moveToActiveSpace` + `fullScreenAuxiliary` so it appears over
full-screen apps on the current Space). It deliberately stays an **activating,
opaque** window: the title field must take first responder the moment the hotkey
fires, and Nexus's theme paints the canvas behind its content unconditionally, so
translucency would require editing vendored code. Glass is applied only to the ask
row.

Lifecycle:

```mermaid
sequenceDiagram
  participant User
  participant HK as Global hotkey
  participant WC as QuickCaptureWindowController
  participant VM as QuickCaptureViewModel
  participant AD as AppDelegate closures
  User->>HK: press shortcut
  HK->>WC: showCapture()
  WC->>VM: prepareForNewCapture (only if hidden)
  WC->>WC: activate app, make key
  WC->>VM: requestTitleFocus()
  User->>WC: Return or Create task
  WC->>VM: submit(token: tokenProvider())
  VM-->>WC: created issue
  WC->>AD: onCreated(issue)
  AD->>AD: reconcile into task list then refresh
  WC->>WC: close()
```

A press of the hotkey creates the issue, hands it to the task list, and closes the window.

- `showCapture()` resets the draft only when the window was not already visible,
  so pressing the hotkey while the window is open keeps what was typed.
- Escape (`cancelOperation`) and "Discard capture" call `cancelCapture`, which
  does nothing while a submit is in flight; `windowShouldClose` likewise refuses
  to close during submission, so a pending create cannot be orphaned.
- `windowWillClose` calls `viewModel.cancel()`, so closing by any route clears the
  draft state.
- Success calls `onCreated` (reconcile + refresh in `AppDelegate`) and then
  closes.

## Applying the Nexus theme

`.nexusTheme(family: .nexus)` is applied **once per hosted SwiftUI tree, in the
window/popover controller that creates the host, never inside the view itself**:

- `PanelController`: on the root view inside the `NSHostingController`.
- `SettingsWindowController` and `QuickCaptureWindowController`: on the root of
  the `NSHostingView`.

The reason is that the modifier writes the resolved palette into the environment
of its *children*. A view that applied it to itself would still read the default
palette. Every view below reads `@Environment(\.nexus)` and so follows system
color scheme and contrast automatically.

The design-system rule in `AGENTS.md` is that every color, font, spacing, radius,
and motion value in the App target comes from NexusKit (`NexusFont`, `NexusSpace`,
`NexusRadius`, `NexusSize`, `NexusMotion`, and the palette on `@Environment(\.nexus)`),
with no raw hex, font family, or pixel value where a token exists. The two
documented exceptions are the 1pt `line` hairline and the menu bar template image.
Dimensions that have no token are held as named constants with a comment saying
why: `PanelMetrics.height` (620), `SettingsMetrics.width` and `height`, and
`QuickCaptureMetrics.width`, which is built from the `rail-width` token plus
`s24`. The menu bar badge in `StatusItemBadgeRenderer` uses menu-bar metrics
(9pt digits, a 14pt bubble) for the same reason. Two spots fall short of the
named-constant pattern: the quick-capture window height is a literal `360` in
`QuickCaptureWindowController`, and the badge's black is a template mask rather
than a palette color. Treat these as the places to look first when auditing the
token rule.

### `nexusChrome` instead of `nexusGlass`

`NexusChrome.swift` defines `.nexusChrome(in:)`, which is what views must use for
floating glass instead of NexusKit's `.nexusGlass(in:)`. NexusKit's version only
falls back to a solid surface under Reduce Transparency, but the Nexus macOS
guideline also requires the swap under Increase Contrast, and the two settings are
independent. The app-owned modifier checks both `colorSchemeContrast` and
`accessibilityReduceTransparency` and uses a solid `surfaceRaised` fill with a 1pt
`line` stroke if either is on, delegating to `.nexusGlass` otherwise. It exists
because `Vendor/NexusKit/` is never hand-edited; it can be dropped once NexusKit
reads contrast upstream. The panel header and footer, the detail header, and the
capture ask row use it, while task rows and content stay on solid "paper".

## Invariants and change guidance

- Add a new collaborator in `AppDelegate` and pass it down; there is no container.
- Put any non-trivial decision in a Core view model and test it there.
- Apply `nexusTheme` at the host, and use `nexusChrome` for glass.
- Take every color, font, spacing, radius, and motion value from NexusKit tokens.
  When a dimension has no token, add a named constant with a comment, as
  `PanelMetrics` and `SettingsMetrics` do, rather than a literal in a view or
  controller.
- Keep one `PanelMetrics` height; the detail, setup, and list states all use the
  same frame so the popover does not resize between them.
- Pair every status color with a word or icon (notices, badges, tones), and keep
  accessibility labels on controls whose visible text is only an icon or number.
- Do not rely on `onAppear` for popover-open behavior; use the focus-request
  counter pattern.
- The shell has no automated tests. UI changes are validated manually (the repo's
  evidence bar asks for screenshots); the testable behavior behind each surface is
  covered in `Tests/LifeOSMenubarCoreTests` (for example `QuickCaptureViewModelTests`,
  `TaskListViewModelTests`, `SettingsViewModelTests`, `TaskDetailViewModelTests`).
