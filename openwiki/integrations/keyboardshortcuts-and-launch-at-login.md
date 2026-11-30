---
type: integration
title: "System integrations: hotkey and launch at login"
description: How the app registers its global quick-capture hotkey through the KeyboardShortcuts SwiftPM package, how launch-at-login is managed through ServiceManagement, and how LSUIElement plus the accessory activation policy keep it a menu bar-only app.
tags: [keyboardshortcuts, launch-at-login, servicemanagement, lsuielement, global-hotkey, macos]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-30T08:08:37.846Z
sources:
  - id: openwiki-source-d75b628ef846d86c5dbfb571
    resource: repo://Package.resolved
  - id: openwiki-source-16a6a536c0a5303df5e05c6c
    resource: repo://Package.swift
  - id: openwiki-source-50842deb412639561f11a334
    resource: repo://Resources/Info.plist
  - id: openwiki-source-e82673c4c1ee2f8e344e94e2
    resource: repo://Sources/LifeOSMenubarApp/AppDelegate.swift
  - id: openwiki-source-57475fc42da01ba2f9e36537
    resource: repo://Sources/LifeOSMenubarApp/KeyboardShortcutsNames.swift
  - id: openwiki-source-8d0cccb82ec9f8fc73d8165a
    resource: repo://Sources/LifeOSMenubarApp/QuickCaptureWindowController.swift
  - id: openwiki-source-7670bd573a475a410223ad10
    resource: repo://Sources/LifeOSMenubarApp/SettingsView.swift
  - id: openwiki-source-bd1262413aa0720d406da00c
    resource: repo://Sources/LifeOSMenubarCore/LaunchAtLoginController.swift
  - id: openwiki-source-f2941cda923bbf5e92919d9f
    resource: repo://Sources/LifeOSMenubarCore/SettingsViewModel.swift
  - id: openwiki-source-b8b7b59034bdd151db41577e
    resource: repo://Tests/LifeOSMenubarCoreTests/SettingsViewModelTests.swift
generated: { by: "openwiki/0.9.0", at: "2026-11-30T08:08:37.846Z" }
---

# System integrations: hotkey and launch at login

The app touches three macOS-level facilities outside its own windows: a **global keyboard shortcut** for quick capture, a **login item** so it starts at login, and **accessory (menu bar only) behavior**. Each is small, and they sit at different layers. The shortcut is wired in the AppKit target, launch-at-login lives in `LifeOSMenubarCore` behind a protocol, and the accessory behavior comes from both the bundle plist and a runtime call.

## Summary of the pieces

| Concern | Mechanism | Where |
| --- | --- | --- |
| Global hotkey | `KeyboardShortcuts` SwiftPM package, pinned to `3.1.0` | `Package.swift`, `Package.resolved`, `AppDelegate.swift` |
| Hotkey name | `KeyboardShortcuts.Name.quickCapture` | `KeyboardShortcutsNames.swift` |
| Hotkey UI | `KeyboardShortcuts.Recorder` in Settings | `SettingsView.swift` |
| Login item | `SMAppService.mainApp` via `LaunchAtLoginController` | `LifeOSMenubarCore` |
| No Dock icon | `LSUIElement = true` and `.accessory` activation policy | `Resources/Info.plist`, `AppDelegate.swift` |

## The KeyboardShortcuts dependency

`Package.swift` declares `https://github.com/sindresorhus/KeyboardShortcuts` with `exact: "3.1.0"`. `Package.resolved` pins the same version (revision `772133d9…`). Only the executable target `LifeOSMenubar` (`Sources/LifeOSMenubarApp`) links the product. `LifeOSMenubarCore` does not depend on it, so the core library and its tests stay free of the hotkey package. The other non-system dependency is the vendored `NexusKit`, which is unrelated to this page. The package is exact-pinned, so a version bump is a deliberate edit to `Package.swift` and `Package.resolved`.

### Shortcut names

`KeyboardShortcutsNames.swift` extends `KeyboardShortcuts.Name` with one name:

```swift
static let quickCapture = Self("quickCapture")
```

No default `Shortcut` is supplied. The string `"quickCapture"` is the key under which the library stores the user's chosen binding , so renaming it discards any saved shortcut. Until the user records a shortcut in Settings, the hotkey is unbound. To add another global shortcut, declare another `Name` in this file, add a `Recorder` for it in Settings, and register a handler in `AppDelegate`.

### Registration and control flow

<!-- openwiki: mermaid parse failed and this diagram was converted to a text fence so it does not break rendering. Fix the diagram source and restore the mermaid fence. Parser error: Heuristic: an unescaped angle bracket inside a label breaks rendering; rephrase the label. -->
```text
flowchart LR
  Settings["SettingsView<br/>KeyboardShortcuts.Recorder"] -->|stores binding| Store[(KeyboardShortcuts<br/>persisted name quickCapture)]
  Store --> Lib[KeyboardShortcuts library]
  Lib -->|key up, any app focused| Handler["AppDelegate<br/>onKeyUp handler"]
  Handler --> QC["QuickCaptureWindowController<br/>showCapture()"]
```

- **Recording.** The General section of `SettingsView` shows `KeyboardShortcuts.Recorder("Quick capture shortcut", name: .quickCapture)`. The library owns persistence and the recording UI, and the app has no custom storage for it.
- **Registration.** `AppDelegate.applicationDidFinishLaunching` calls `KeyboardShortcuts.onKeyUp(for: .quickCapture)` once, after the window controllers have been built. The closure captures `quickCaptureWindowController` weakly and calls `showCapture()`. Because the handler looks up the binding by name, changes made in the recorder take effect without re-registering.
- **Firing on key-up.** The handler uses `onKeyUp`, not key-down. The capture window opens when the key is released.
- **Effect.** `QuickCaptureWindowController.showCapture()` resets the draft with `prepareForNewCapture()` and centers the window, but only when the window is not already visible. It then makes the window key, calls `NSApplication.shared.activate(ignoringOtherApps: true)`, and requests title focus. An accessory app is not frontmost by default, so the explicit activation is what gives the capture field keyboard focus when the hotkey is pressed from another app. A second press while the window is open therefore refocuses it without wiping what the user has typed. The capture window's draft is a separate `QuickCaptureViewModel` from the panel's quick-add composer, so the hotkey cannot disturb a half-typed panel draft. For the full capture flow, see [Quick capture](../workflows/quick-capture.md).

## Launch at login

### Abstraction

`LaunchAtLoginController.swift` lives in `LifeOSMenubarCore` and imports `ServiceManagement`. It defines:

- `LaunchAtLoginControlling`, a `@MainActor` protocol with `isEnabled: Bool` and `setEnabled(_:) throws`.
- `LaunchAtLoginController`, the production implementation, whose initializer takes an `SMAppService` defaulting to `.mainApp`. This registers the app's own bundle as the login item, so no helper bundle is needed.

The protocol lets `SettingsViewModel` be tested with a spy instead of the real service.

### Semantics

- `isEnabled` is true only when `service.status == .enabled`. `.requiresApproval`, `.notRegistered` and `.notFound` all read as off.
- `setEnabled(true)` is idempotent. If the status is already `.enabled` it returns without registering. Otherwise it calls `register()`, which can throw.
- `setEnabled(false)` calls `unregister()` only for `.enabled` and `.requiresApproval`. For `.notFound`, `.notRegistered`, and any unknown future status it does nothing.

### Wiring and failure handling

`AppDelegate` constructs `LaunchAtLoginController()` and passes it into `SettingsViewModel`. The view model reads `isEnabled` at init to seed `isLaunchAtLoginEnabled`. The Settings toggle ("Launch Life OS Menubar at login") binds to `isLaunchAtLoginEnabled` and calls `setLaunchAtLoginEnabled(_:)`.

`setLaunchAtLoginEnabled` calls the controller, then **re-reads** `controller.isEnabled` rather than trusting the requested value. On success it clears `launchAtLoginError`. On failure it still resyncs `isLaunchAtLoginEnabled` from the real status and stores `error.localizedDescription` in `launchAtLoginError`, which Settings shows as a warning notice under the toggle. This keeps the toggle truthful when registration fails or lands in `.requiresApproval`, because the toggle shows what the system reports.

Tests in `SettingsViewModelTests` use `LaunchAtLoginControllerSpy`. They check that the initial state is loaded from the controller and that toggling forwards the requested state and reflects the result. `SettingsViewModelRepositoryTests` supplies a no-op controller. No test exercises `SMAppService` itself, so real registration needs a manual check on a signed, installed build.

## Accessory behavior

Two settings make the app menu bar-only:

1. `Resources/Info.plist` sets `LSUIElement` to `true`, so the app has no Dock icon and no app menu from launch. The project builds with `GENERATE_INFOPLIST_FILE = NO` and uses this plist (see [architecture overview](../architecture/overview.md)).
2. `AppDelegate.applicationDidFinishLaunching` calls `NSApplication.shared.setActivationPolicy(.accessory)` as its first step. This keeps the policy consistent when the executable runs outside a bundle, for example via `swift run`, where the plist is not applied.

`applicationShouldTerminateAfterLastWindowClosed` returns `false`, so closing the Settings or capture windows does not quit the app. The only exits are the panel's quit action (`NSApplication.shared.terminate(nil)`) or the system. `applicationWillTerminate` stops background refresh.

Consequences to keep in mind when changing windows:

- Windows of an accessory app are not shown or focused automatically. Any window that must take keyboard input, such as capture and settings, needs an explicit `NSApplication.activate`, as `showCapture()` does.
- The menu bar status item and panel are the primary entry points. See [App UI shell](../architecture/app-ui-shell.md) for the status item, panel, and window controllers.
- Because there is no Dock icon, launch-at-login and the hotkey are the main ways a user reaches the app without opening the menu bar item.

## Operating notes and pitfalls

- Registering a login item through `SMAppService.mainApp` depends on the app running from a properly signed bundle, so behavior under `swift run` is not representative. See the [signing decision](../decisions/0006-psd-developer-id-signing.md).
- The deployment floor is macOS 26 (`.macOS(.v26)` in `Package.swift`). See the [macOS 26 floor decision](../decisions/0004-macos-26-floor.md).
- The app has no shortcut conflict handling of its own. Anything beyond that comes from the `KeyboardShortcuts` library.
- If a user clears the shortcut in Settings, the `onKeyUp` registration stays in place but nothing fires. The capture window is then still reachable through the panel's quick-add composer.
