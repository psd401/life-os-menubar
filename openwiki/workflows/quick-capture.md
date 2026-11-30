---
type: workflow
title: Quick capture flow
description: End-to-end flow from the global quick-capture hotkey through QuickCaptureWindowController, QuickCaptureView and QuickCaptureViewModel to a GitHub issue created with the default status, type, source and priority labels, including how failures keep the draft.
tags: [quick-capture, global-hotkey, issue-creation, labels, viewmodel, error-handling]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-30T08:08:37.846Z
sources:
  - id: openwiki-source-e82673c4c1ee2f8e344e94e2
    resource: repo://Sources/LifeOSMenubarApp/AppDelegate.swift
  - id: openwiki-source-a87b8213e4147b779bca70c1
    resource: repo://Sources/LifeOSMenubarApp/PanelView.swift
  - id: openwiki-source-2ea413cdd2988dc04ff355e9
    resource: repo://Sources/LifeOSMenubarApp/QuickCaptureView.swift
  - id: openwiki-source-8d0cccb82ec9f8fc73d8165a
    resource: repo://Sources/LifeOSMenubarApp/QuickCaptureWindowController.swift
  - id: openwiki-source-7cf88f32dcaafd492d378f1a
    resource: repo://Sources/LifeOSMenubarCore/GitHubIssueMutationClient.swift
  - id: openwiki-source-8d7f0ad591ec0421d4f944af
    resource: repo://Sources/LifeOSMenubarCore/LabelRules.swift
  - id: openwiki-source-70ad5ab5f69004a59faf162a
    resource: repo://Sources/LifeOSMenubarCore/QuickCaptureViewModel.swift
  - id: openwiki-source-f2941cda923bbf5e92919d9f
    resource: repo://Sources/LifeOSMenubarCore/SettingsViewModel.swift
  - id: openwiki-source-1b2bc1fcb81cfb39ba97df65
    resource: repo://Sources/LifeOSMenubarCore/TaskListViewModel.swift
  - id: openwiki-source-d8ca2495f1c4dd422869f7cd
    resource: repo://Tests/LifeOSMenubarCoreTests/QuickCaptureViewModelTests.swift
generated: { by: "openwiki/0.9.0", at: "2026-11-30T08:08:37.846Z" }
---

# Quick capture flow

Quick capture creates a new task (a GitHub issue in the configured task repository) without opening the menu bar panel. A global hotkey opens a small floating window, the user types a title, optional notes and a priority, and the app creates the issue with a fixed set of default labels. The same view model type also backs the quick-add composer inside the panel, so the label and failure rules are shared.

## Participants

| Piece | Layer | Role |
| --- | --- | --- |
| `KeyboardShortcuts.onKeyUp(for: .quickCapture)` | `AppDelegate` | Registers the global hotkey and calls `showCapture()`. See [Hotkey and launch at login](../integrations/keyboardshortcuts-and-launch-at-login.md). |
| `QuickCaptureWindowController` | `LifeOSMenubarApp` (AppKit) | Owns the floating `NSWindow`, its lifecycle, and the hand-off of a created issue. |
| `QuickCaptureView` | `LifeOSMenubarApp` (SwiftUI) | Title field, notes editor, priority picker, error row, and Create / Discard buttons. |
| `QuickCaptureViewModel` | `LifeOSMenubarCore` | Draft state, submit rules, default labels, error message. Holds no AppKit. |
| `GitHubIssueCreating` / `GitHubRESTIssueClient` | `LifeOSMenubarCore` | Protocol the view model depends on, and its REST implementation that POSTs to `repos/{owner}/{repo}/issues`. |
| `SettingsViewModel.freshAccessToken()` | `LifeOSMenubarCore` | Supplies the token, renewing it first if it is about to expire. |
| `TaskListViewModel.reconcileRemoteIssue(_:)` | `LifeOSMenubarCore` | Merges the created issue into the local list and cache. |

The split follows the app's layering: the view model is `@MainActor` and testable in `LifeOSMenubarCore` against a stub `GitHubIssueCreating`, while the window and SwiftUI view live in the app target. See [App UI shell](../architecture/app-ui-shell.md) for the surrounding menu bar structure.

## Sequence

```mermaid
sequenceDiagram
  participant U as User
  participant KS as KeyboardShortcuts
  participant WC as QuickCaptureWindowController
  participant V as QuickCaptureView
  participant VM as QuickCaptureViewModel
  participant C as GitHubRESTIssueClient
  participant T as TaskListViewModel

  U->>KS: press hotkey, release key
  KS->>WC: showCapture()
  WC->>VM: prepareForNewCapture() if window hidden
  WC->>VM: requestTitleFocus()
  U->>V: type title, notes, pick priority
  U->>V: Return or Create task
  V->>VM: submit(token: tokenProvider())
  VM->>C: createIssue(token, title, body, labels)
  alt success
    C-->>VM: LifeOSIssue
    VM->>VM: reset draft, clear error
    VM-->>V: created issue
    V->>WC: created(issue)
    WC->>T: reconcileRemoteIssue(issue), then refresh
    WC->>WC: close()
  else failure
    C-->>VM: throws
    VM->>VM: set errorMessage, keep draft
    VM-->>V: nil, window stays open
  end
```

Sequence of a quick capture from hotkey press to either a closed window with a new task or an open window showing an error.

## Opening the window

`AppDelegate.applicationDidFinishLaunching` builds one `QuickCaptureWindowController` and registers the hotkey handler with a weak reference to it. The handler fires on key-up and calls `showCapture()`.

`showCapture()` does the following:

1. If the window is **not** already visible, it calls `viewModel.prepareForNewCapture()` (reset title, body and priority, clear the error) and re-centers the window. If the window is already visible, the draft is left alone, so pressing the hotkey again just refocuses what the user was typing.
2. It orders the window front as key and calls `NSApplication.shared.activate(ignoringOtherApps: true)`. The app runs with the `.accessory` activation policy, so explicit activation is needed for the capture field to receive keyboard focus from whatever app is frontmost.
3. It calls `viewModel.requestTitleFocus()`, which increments the `@Published titleFocusRequest` counter. `QuickCaptureView` observes that counter with `onChange` and moves focus to the title field. A counter is used instead of relying on `onAppear` so repeated hotkey presses on an already-hosted view still refocus.

Window configuration is deliberate (it follows the Nexus `MacQuickAsk` floating-bar pattern, with two deviations recorded in [decision 0003](../decisions/0003-nexus-design-system.md)): the window is titled but with hidden, transparent chrome and is movable by background, uses `.floating` level, and has `.moveToActiveSpace` and `.fullScreenAuxiliary` collection behavior so it appears over the current Space and over full-screen apps. It stays an activating window, not a non-activating panel, so the title field can take first responder immediately, and it stays opaque rather than translucent because `.nexusTheme` paints its canvas background. See [Nexus design system](../concepts/nexus-design-system.md).

## The draft and submit rules

`QuickCaptureViewModel` publishes `title`, `body`, `priority` (a `QuickCapturePriority`, default `.p2`), `isSubmitting`, `errorMessage` and `titleFocusRequest`. The SwiftUI view binds directly to `title`, `body` and `priority`.

- **`canSubmit`** is true only when the trimmed title is non-empty and no submit is in flight. The Create button is disabled otherwise. Pressing Return in the title field calls the same `submit()` path, guarded by `canSubmit`.
- **Title trimming.** `submit(token:)` trims whitespace and newlines from the title before sending. A whitespace-only title never reaches the client: the view model sets `errorMessage` to the `GitHubIssueMutationClientError.emptyTitle` description ("Enter a title before creating the task.") and returns `nil`.
- **Re-entrancy.** If `isSubmitting` is already true, `submit` returns `nil` immediately. `isSubmitting` is reset with `defer`, so it clears on both success and failure.
- **Body.** The notes text is passed through as `body`. `GitHubRESTIssueClient.createIssue` trims it again and omits the `body` field from the JSON entirely when it is empty, so a title-only capture sends no body. The panel composer binds only the title and never touches `body`, so its submits always send an empty body.
- **Token.** The view obtains the token through `tokenProvider`, which `AppDelegate` wires to `settingsViewModel.freshAccessToken()`. That renews an expiring credential first and returns an empty string when signed out.

## Default labels

Every captured issue is created with these labels, in order:

```
status:inbox, type:task, source:manual, priority:<selected>
```

`QuickCaptureViewModel.defaultLabels` is `[LabelRules.defaultStatus, "type:task", "source:manual"]`, and `submit` appends `priority.labelName` (`priority:p0` to `priority:p3`). The picker's default is `P2`, matching `LabelRules.defaultPriority` (`priority:p2`). A priority chosen in the picker replaces the default rather than being added to it, so exactly one priority label is sent. These names are part of the label contract described in [Label contract](../concepts/label-contract.md); `LabelRules.requiredLabelNames` lists the label definitions the task repository must already contain, and issue creation does not create missing label definitions.

## Success path

On success the view model resets the draft (empty title and notes, priority back to `.p2`), clears `errorMessage`, and returns the created `LifeOSIssue`. `QuickCaptureView` then calls its `created` closure, and the controller's `finishCapture(with:)`:

1. Calls the `onCreated` closure wired in `AppDelegate`, which runs `taskListViewModel.reconcileRemoteIssue(issue)` (inserting or replacing the issue in the in-memory list, sorting by number, and saving the cache) and then starts a background `refresh` with a fresh token.
2. Closes the window.

Reconciling first means the new task appears in the panel immediately, without waiting for the network refresh to complete.

## Failure handling

Any error thrown by the client is caught in `submit`; the view model sets `errorMessage` to `error.localizedDescription` and returns `nil`. Nothing else changes:

- The **draft is preserved** (title, notes and priority), so the user can retry or edit.
- The window **stays open** and `QuickCaptureView` shows the message in a red-tinted row with a warning glyph and an accessibility label of "Creation error: …".
- `isSubmitting` returns to false, re-enabling the fields and button.
- `onCreated` is not called, so the task list and cache are untouched.

The localized messages come from `GitHubIssueMutationClientError` and related repository errors:

| Condition | Source | User-facing meaning |
| --- | --- | --- |
| Empty or whitespace token (signed out) | `emptyToken` | Add a GitHub token in Settings before changing a task. |
| HTTP 401 | `rejected` | GitHub rejected this token; check it can write to the repository. |
| Other non-2xx status | `requestFailed(statusCode:)` | GitHub rejected the task change with the HTTP status. |
| Non-HTTP response | `invalidResponse` | GitHub returned an invalid mutation response. |
| No task repository configured | `TaskRepositoryStoring.requireRepository()` | Thrown before any request is sent. |
| Unparseable timestamp or state in the response | `invalidTimestamp`, `invalidState` | The issue may exist on GitHub, but the app reports a failure. |

Because the failure path never clears the draft, a retry after a failure that actually created the issue (for example a decode error on the response) could create a duplicate. There is no idempotency key.

## Cancel and close semantics

- **Escape**, the **Discard capture** button (`.cancelAction`), and `onExitCommand` all call `cancelCapture()`. The window subclass routes `cancelOperation` to the same handler.
- `cancelCapture()` is a no-op while `isSubmitting`; otherwise it calls `viewModel.cancel()` (reset draft, clear error) and closes the window.
- `windowShouldClose` returns `!viewModel.isSubmitting`, so the window cannot be closed (for example with the close button) mid-request. `windowWillClose` also calls `viewModel.cancel()`, which itself ignores calls while submitting. Closing by any route therefore discards an unsent draft, and the next hotkey press starts clean.
- Since the draft is discarded on close, an error is only ever visible while the window stays open. Reopening always shows an empty form.

## Relationship to the panel composer

`AppDelegate` creates **two** `QuickCaptureViewModel` instances that share one `GitHubRESTIssueClient`: one for the capture window and one for the `QuickAddComposerView` in the panel. The separation is intentional: opening the hotkey window must not wipe a half-typed panel draft, and vice versa. The composer differs in behavior: title only, a "Added #N to Inbox" confirmation, focus kept in the field after success or failure, and `reconcileRemoteIssue` without the follow-up refresh. It still inherits the same defaults, trimming, and draft-preserving failure semantics because they live in the view model.

## Tests

`Tests/LifeOSMenubarCoreTests/QuickCaptureViewModelTests.swift` exercises the view model against an actor stub of `GitHubIssueCreating` that records calls:

- `successfulCaptureUsesDefaultsAndClearsDraft`: title trimmed, labels exactly `status:inbox, type:task, source:manual, priority:p2`, draft reset, no error.
- `selectedPriorityOverridesDefault`: `priority:p0` is last and `priority:p2` is absent.
- `failurePreservesDraftAndSurfacesError`: `nil` result, title, notes and priority retained, `errorMessage` set, `isSubmitting` false.
- `emptyTitleCannotBeSubmitted`: `canSubmit` is false, the client is never called, and the `emptyTitle` message is shown.
- `titleOnlySubmitSendsAnEmptyBody`: the panel-composer case, with labels asserted against `LabelRules` constants so the two tests cannot drift.
- `requestTitleFocusAdvancesTheFocusRequestCounter` and `cancelRestoresFreshCaptureDefaults`.

The window controller and SwiftUI views have no unit tests here; the AppKit behavior (activation, floating level, close guards) is verified only by running the app.

## Extending the flow

- **Changing default labels or adding fields:** edit `QuickCaptureViewModel.defaultLabels` or `submit`, and keep `LabelRules.requiredLabelNames` and the label contract in sync so the repository validator still covers every label sent.
- **Adding another input** (for example a due date) needs a new published property, a reset in `resetDraft()`, UI in `QuickCaptureView`, and a client change, since `GitHubIssueCreating.createIssue` currently takes only token, title, body and labels.
- **Changing the hotkey** is a Settings concern; the capture flow only reacts to the `.quickCapture` name.
