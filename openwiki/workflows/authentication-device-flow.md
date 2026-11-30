---
type: workflow
title: "Authentication: OAuth device flow and pasted token"
description: How Settings signs a user in to GitHub, either through the OAuth device flow (code request, polling, Keychain write, refresh) or by pasting a fine-grained token, and how sign-out clears the credential and cached tasks.
tags: [authentication, oauth, device-flow, keychain, settings, github-token]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-30T08:08:37.846Z
sources:
  - id: openwiki-source-e82673c4c1ee2f8e344e94e2
    resource: repo://Sources/LifeOSMenubarApp/AppDelegate.swift
  - id: openwiki-source-7670bd573a475a410223ad10
    resource: repo://Sources/LifeOSMenubarApp/SettingsView.swift
  - id: openwiki-source-6b98ac04972fa575d18ee84d
    resource: repo://Sources/LifeOSMenubarApp/SettingsWindowController.swift
  - id: openwiki-source-fc8a2cf3b5cd68df696b9e24
    resource: repo://Sources/LifeOSMenubarCore/DeviceFlowClient.swift
  - id: openwiki-source-c8ccec3443cb5fbe528a5501
    resource: repo://Sources/LifeOSMenubarCore/GitHubCredential.swift
  - id: openwiki-source-966685e3d4397228b7412ff3
    resource: repo://Sources/LifeOSMenubarCore/KeychainTokenStore.swift
  - id: openwiki-source-f2941cda923bbf5e92919d9f
    resource: repo://Sources/LifeOSMenubarCore/SettingsViewModel.swift
  - id: openwiki-source-5dbb63d2ef037db2a31e1c3f
    resource: repo://Tests/LifeOSMenubarCoreTests/DeviceFlowAuthorizerTests.swift
generated: { by: "openwiki/0.9.0", at: "2026-11-30T08:08:37.846Z" }
---

# Authentication: OAuth device flow and pasted token

Life OS Menubar has two ways to obtain the one GitHub credential it uses. Both are driven from the Settings window and both end in the same `SettingsViewModel.store(_:)` call, which writes a single Keychain item.

- **Sign in with GitHub** is the primary path. It is an OAuth device flow with classic scopes `repo` and `read:project`.
- **Use a token instead** is the advanced path. The user pastes a fine-grained personal access token.

Why the device flow was chosen is recorded in [decision 0002](../decisions/0002-oauth-device-flow.md). How the secret is classified and stored is covered in [Credentials and secrets](../concepts/credentials-and-secrets.md). Once signed in, the user picks a task repository, which is covered in [Task repo setup](task-repo-setup.md).

## Components and ownership

| Piece | Responsibility |
|---|---|
| `SettingsView` (app target) | Renders sign-in state, shows the user code, owns the `signInTask`, and cancels it on "Cancel sign-in", on a new sign-in, on sign-out, and when the window disappears. |
| `SettingsViewModel` (Core) | State machine for the sign-in (`DeviceFlowState`) and token validation (`TokenValidationState`). It also owns the in-memory `credential`, refresh, and sign-out. |
| `GitHubDeviceFlowAuthorizer` | Wraps the HTTP client and a clock. It exposes `requestAuthorization()`, `waitForAccessToken(authorization:)`, and `refreshAccessToken(refreshToken:)`. |
| `GitHubDeviceFlowClient` | The three POSTs to github.com: device code, access token, and refresh. |
| `KeychainTokenStore` | Persists a `GitHubCredential` as one versioned JSON Keychain item. |
| `AppDelegate` | The composition root. It injects the real authorizer, a `NSWorkspace.shared.open` opener, and an `onSignOut` hook that calls `taskListViewModel.clearCachedTasks()`. |

Core has no AppKit. That is why the verification page opener and the sign-out hook are closures injected by the app target. Everything the authorizer touches is behind a protocol (`DeviceFlowRequesting`, `DeviceFlowClocking`, `DeviceFlowAuthorizing`, `GitHubTokenRefreshing`), so tests run without a network or real sleeping.

## Device-flow sign-in

```mermaid
sequenceDiagram
    participant U as User
    participant V as SettingsView
    participant M as SettingsViewModel
    participant A as DeviceFlowAuthorizer
    participant G as github.com
    participant K as Keychain
    U->>V: Sign in with GitHub
    V->>M: signInWithDeviceFlow
    M->>A: requestAuthorization
    A->>G: POST login/device/code
    G-->>M: user code and verification URL
    M->>V: awaitingApproval, open browser
    U->>G: types code and approves
    loop every interval seconds
        A->>G: POST oauth/access_token
        G-->>A: pending or slow_down
    end
    G-->>A: access token and refresh token
    A-->>M: GitHubTokenGrant
    M->>K: saveCredential
    M->>G: validateToken
    G-->>M: login
    M->>V: Signed in as login
```

The diagram shows the happy path of one device-flow sign-in, from button press to a validated login.

### Steps in order

1. `signInWithDeviceFlow()` first checks `isDeviceFlowAvailable`. If `GitHubOAuthApp.clientID` is empty, the state becomes `.failed` with the `clientIDMissing` text and nothing else happens. The view disables the button and shows the reason, and only the advanced token path remains.
2. It bumps `deviceFlowGeneration` and sets `.requestingCode`. The authorizer posts `client_id` and the space-joined scopes to `https://github.com/login/device/code`.
3. The client accepts the response only if it has non-empty device and user codes, an expiry and an interval, and a **`https`** verification URL. The URL is passed to the system to open, so this check is what stops a tampered response from launching another scheme's handler. `expires_in` and `interval` are clamped to 0–86,400 seconds at decode time.
4. The state becomes `.awaitingApproval(authorization)`, and the injected opener calls `NSWorkspace.shared.open` on the verification URL. The view shows the user code in selectable text with **Copy code**, **Open the GitHub page**, and **Cancel sign-in**. The device code is never shown.
5. `waitForAccessToken` polls (see below) until it gets a `GitHubTokenGrant` or throws.
6. The grant is turned into a `GitHubCredential` by `grant.credential(issuedAt: now())`. This pins the relative `expires_in` to an absolute expiry date, and a negative lifetime counts as already expired. The credential is then stored in the Keychain.
7. On success the state returns to `.idle` and `validateToken()` runs. It queries GitHub for the login, and Settings shows the "Signed in · @login" badge.

The OAuth client ID is deliberately a plain constant (`GitHubOAuthApp.clientID`) rather than a secret. A device-flow client ID authorizes nothing without a user approving a code on github.com.

### Polling rules

`GitHubDeviceFlowAuthorizer.waitForAccessToken` is a sleep-then-redeem loop with several guards:

- It sleeps before each poll. The first wait is the advertised interval, not zero.
- The interval is floored at 1 second, so a zero interval cannot spin against github.com.
- The loop runs while `elapsed + interval <= budget`. The budget is the code lifetime, but never less than the interval. If the loop runs out, the authorizer throws `expiredCode` even if GitHub never says `expired_token`.
- `authorization_pending` continues the loop.
- `slow_down` sets the new interval to the larger of GitHub's requested interval and `interval + 5`, clamped to the one-day ceiling. A server asking for an absurd interval therefore ends the loop with `expiredCode` instead of trapping on Int overflow.
- Any other OAuth `error` code is terminal and is thrown without retrying.

The access-token endpoint answers HTTP 200 while the grant is pending, so the client decides on the response body's `error` field rather than the status code. Requests send `Accept: application/json`, because GitHub otherwise replies form-encoded.

### Error states

Every failure becomes `DeviceFlowState.failed(message:)`, and the message is `DeviceFlowError.errorDescription`. The view shows it in a danger notice beside the sign-in button, so the user can retry immediately.

| Cause | `DeviceFlowError` | User-facing meaning |
|---|---|---|
| No client ID in the build | `clientIDMissing` | Sign-in unavailable, add a token instead |
| Code lifetime used up, or `expired_token` | `expiredCode` | Sign in again for a new code |
| User declined | `accessDenied` | Sign in again to retry |
| OAuth App lacks device flow | `deviceFlowDisabled` | Enable device flow on GitHub |
| Unknown client ID | `incorrectClientCredentials` | GitHub did not recognize the client ID |
| Bad device code or grant type | `incorrectDeviceCode`, `unsupportedGrantType` | Sign in again |
| Refresh token spent or expired | `badRefreshToken` | Sign in with GitHub again |
| Non-200 status | `requestFailed(statusCode:)` | HTTP status shown |
| Undecodable or incomplete body | `invalidResponse` | Invalid response |
| Anything else from GitHub | `unexpected(code:description:)` | Shows the description or code |

Cancellation is not an error. Cancelling the sign-in task throws `CancellationError` from the sleep, or `URLError.cancelled` from `URLSession`. Both are mapped back to `.idle` without a message.

If the Keychain write fails after GitHub granted a token, the state becomes `.failed` with `persistenceError`. Nothing is stored, and the previous credential stays in use.

### State lifecycle

```mermaid
stateDiagram-v2
    [*] --> idle
    idle --> requestingCode: signInWithDeviceFlow
    requestingCode --> awaitingApproval: code received
    requestingCode --> failed: request error
    awaitingApproval --> idle: stored, then validated
    awaitingApproval --> failed: denied, expired, or Keychain error
    awaitingApproval --> idle: cancelled
    failed --> requestingCode: sign in again
    idle --> idle: signOut
```

The diagram shows `DeviceFlowState` transitions. Token validity is a separate state, `TokenValidationState`.

Concurrency is handled with generation counters. A later `signInWithDeviceFlow()` or `signOut()` bumps `deviceFlowGeneration`. An earlier attempt that is still unwinding then sees a stale generation and returns without writing state, so it cannot overwrite the new attempt or resurrect a signed-out session.

## Writing the Keychain

`store(_:)` is the single write path for both sign-in methods. It saves through `TokenStoring.saveCredential`, and only if that succeeds does it:

- bump `credentialGeneration`,
- replace the in-memory `credential`,
- mirror the access token into `token`,
- clear `isSignInExpired` and `persistenceError`,
- reset `validationState` to `.idle`.

`KeychainTokenStore` keeps the access token, expiry, and refresh token together in one generic-password item. Service is `com.krishagel.LifeOSMenubar`, and the account name `github-personal-access-token` predates OAuth and is kept so earlier installs still resolve. A single item is needed because GitHub retires the old refresh token the moment it issues a new one, so a half-written pair would be unrecoverable. The item uses `kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly`. The write is an update, falling back to an add when the item is not found.

The stored bytes are versioned JSON (`version` 1). The reader also accepts the bare token string that earlier versions wrote, so a v1 personal access token stays signed in. It refuses a JSON object of a version it does not understand, rather than sending the JSON text as a bearer token.

## Token refresh

With token expiration on, which GitHub makes the default for newly registered OAuth Apps, an access token lasts about eight hours and comes with a refresh token. Keeping only the access token was an earlier bug that capped every sign-in at eight hours, so the full `GitHubTokenGrant` is stored.

Every request path (background refresh, panel, quick capture, repository change) calls `SettingsViewModel.freshAccessToken()` instead of reading `token`, which can hold an unsaved draft. That call runs `refreshCredentialIfNeeded()`:

- A credential needs refresh only if it has both an expiry and a refresh token, and the expiry is within `accessTokenRefreshMargin` (15 minutes).
- Only one refresh runs at a time, and later callers await it. The refresh task is unstructured so cancelling a caller cannot abandon a refresh GitHub has already answered.
- Before spending the refresh token, `renew` reloads the Keychain. An installed build and a development build share the same item, so if the other copy already renewed, its stored credential is adopted instead.
- The refresh posts `grant_type=refresh_token` with no client secret. On success the new pair is saved, and if that save fails the new token is still used for the session and `persistenceError` is set.
- Network failures, HTTP failures, and invalid responses keep the credential and retry on the next request. Only a real OAuth refusal (such as `bad_refresh_token`) counts. Even then the app first checks whether another process stored a newer pair. If none exists, it sets `isSignInExpired` and marks validation invalid with the "sign in again" message.
- `refreshSignInState()`, which runs each time the Settings window is shown, refreshes the credential first. If the sign-in is expired it skips validation, so the specific message is not replaced by a vaguer rejection.

A pasted token has no expiry or refresh token, so `needsRefresh` is always false for it.

## Advanced path: pasted fine-grained token

Under **Advanced → Use a token instead**, the user pastes a fine-grained personal access token into a `SecureField` bound to `viewModel.token`. The recommended permissions are Issues read and write on the task repository only. The UI says this is the narrowest access the app can run on.

"Save and validate token" calls `saveAndValidateToken()`:

1. `saveToken()` trims the text. An empty value sets `persistenceError` and stops.
2. It stores `GitHubCredential(accessToken:)` with no expiry or refresh token through the shared `store(_:)`, which makes `isSignedIn` true.
3. `validateToken()` checks the token against GitHub and sets `.valid(login:)` or `.invalid(message:)`.

Trade-off: fine-grained tokens cannot reach a user-owned Projects v2 project. On this path the Today view and the menu bar count stay off. When the sync engine reports `projectFieldAccess == .missingScope`, Settings shows a notice that tells the user to sign in with GitHub to grant `read:project`. In return, the `repo` scope that the device flow requests grants read and write access to every repository the account can reach, and the UI says so beside the sign-in button.

The advanced block is disabled while a device-flow sign-in is in progress (`requestingCode` or `awaitingApproval`), and the view says to finish or cancel the sign-in first. Both paths write the same Keychain item, and this prevents two writers racing, or a half-typed draft being overwritten by a completing sign-in.

Validation is also protected against stale results. `validateToken()` has its own `validationGeneration`. A result is dropped if a newer validation started, and if the field text changed under it the state resets to `.idle` so the spinner cannot stay forever.

## Sign-out

`signOut()` is shared by both paths. In order, it:

1. bumps `deviceFlowGeneration` and `validationGeneration`, so any in-flight sign-in or validation is abandoned,
2. deletes the Keychain item (a missing item is not an error),
3. bumps `credentialGeneration`, so a pending refresh cannot write a result back,
4. clears `credential`, `token`, `isSignInExpired`, `validationState`, `deviceFlowState`, and `persistenceError`,
5. calls `onSignOut`, which `AppDelegate` wires to `taskListViewModel.clearCachedTasks()`.

Step 5 matters. Tasks synced by the previous account must not stay on screen or on disk, where the next person on a shared Mac could see them. If the Keychain delete fails, only `persistenceError` is set and nothing else is cleared. The "Sign out" button appears only while `isSignedIn` is true, and cancelling an in-flight sign-in never removes a stored credential.

## Tests worth knowing

`DeviceFlowAuthorizerTests` uses a recording clock and a stub requester to assert the polling contract without sleeping:

- no client ID means unavailable and no request is made,
- the configured client ID and scopes are forwarded,
- the loop waits the advertised interval between polls (`[5, 5, 5]`),
- `slow_down` adds 5 seconds (`[5, 10]`) and honours a larger requested interval (`[5, 30]`),
- the loop stops with `expiredCode` once the lifetime is spent (`[5, 5]` for a 12-second code),
- a terminal error such as `accessDenied` propagates without retries,
- a zero interval becomes 1 second,
- `Int.max` values are clamped so the loop arithmetic cannot trap,
- refresh passes the client ID and refresh token, and is refused without a client ID.

`DeviceFlowClientTests` covers the HTTP layer. `SettingsViewModelTests` covers the view-model state transitions, `GitHubCredentialTests` covers the stored form, and `GitHubTokenValidatorTests` covers validation.

## Safe-change notes

- Keep every duration from GitHub going through `DeviceFlowSeconds.clamped`. The clamp exists to prevent Int-overflow crashes in the poll loop.
- Do not relax the `https` check on the verification URL.
- Route any new credential write through `store(_:)` so the generation counters, `token` mirror, and state resets stay consistent.
- To change scopes, edit `GitHubOAuthApp.scopes`. Dropping `read:project` turns off the Today view for OAuth sign-ins.
