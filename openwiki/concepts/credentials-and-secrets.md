---
type: concept
title: Credentials, token storage, and degradation
description: How Life OS Menubar models the GitHub credential (access token, optional expiry and refresh token), stores it only in one Keychain item, validates it, renews it, and degrades when the token lacks read:project. Also lists what must never be logged or persisted elsewhere and separates runtime secrets from the GitHub Actions secrets used by CI workflows.
tags: [credentials, keychain, security, oauth, github-token, read-project, degradation]
verified:
  - by: openwiki/0.9.0
    at: 2026-12-28T08:06:45.503Z
sources:
  - id: openwiki-source-a2f4abc06f837a45024baadd
    resource: repo://.github/workflows/claude-review.yml
  - id: openwiki-source-13781be5db8178fdbc9f2f9b
    resource: repo://.github/workflows/claude.yml
  - id: openwiki-source-6d3ac2bdfb0e76882a670989
    resource: repo://.github/workflows/openwiki.yml
  - id: openwiki-source-e82673c4c1ee2f8e344e94e2
    resource: repo://Sources/LifeOSMenubarApp/AppDelegate.swift
  - id: openwiki-source-7670bd573a475a410223ad10
    resource: repo://Sources/LifeOSMenubarApp/SettingsView.swift
  - id: openwiki-source-fc8a2cf3b5cd68df696b9e24
    resource: repo://Sources/LifeOSMenubarCore/DeviceFlowClient.swift
  - id: openwiki-source-c8ccec3443cb5fbe528a5501
    resource: repo://Sources/LifeOSMenubarCore/GitHubCredential.swift
  - id: openwiki-source-bbca3453a896be49c55613aa
    resource: repo://Sources/LifeOSMenubarCore/GitHubProjectFieldClient.swift
  - id: openwiki-source-1e28076454ceec633fae52f4
    resource: repo://Sources/LifeOSMenubarCore/GitHubTokenValidator.swift
  - id: openwiki-source-f20b7bc525fa88183315f6ff
    resource: repo://Sources/LifeOSMenubarCore/IssueSyncEngine.swift
  - id: openwiki-source-966685e3d4397228b7412ff3
    resource: repo://Sources/LifeOSMenubarCore/KeychainTokenStore.swift
  - id: openwiki-source-14a9eb65160e834d6b7168de
    resource: repo://Sources/LifeOSMenubarCore/ProjectFields.swift
  - id: openwiki-source-f2941cda923bbf5e92919d9f
    resource: repo://Sources/LifeOSMenubarCore/SettingsViewModel.swift
  - id: openwiki-source-1b2bc1fcb81cfb39ba97df65
    resource: repo://Sources/LifeOSMenubarCore/TaskListViewModel.swift
  - id: openwiki-source-fcddfb8a68139432fa2de536
    resource: repo://Tests/LifeOSMenubarCoreTests/GitHubCredentialTests.swift
generated: { by: "openwiki/0.9.0", at: "2026-12-28T08:06:45.503Z" }
---

# Credentials, token storage, and degradation

The app holds exactly one secret: a GitHub credential. It is modelled by `GitHubCredential`, persisted by `KeychainTokenStore` as one Keychain item, and handed to every GitHub client as an opaque bearer string. The only other credential-like value in the codebase is the OAuth App client ID (`GitHubOAuthApp.clientID`), which is public by design. A device-flow client ID authorizes nothing without a user approving a code, so it ships as a plain constant (see [decision 0002](../decisions/0002-oauth-device-flow.md)).

Related pages: [Authentication device flow](../workflows/authentication-device-flow.md) (how a credential is obtained) and [GitHub API integration](../integrations/github-api.md) (how it is spent).

## Credential kinds

`GitHubCredential` has three fields: `accessToken`, optional `accessTokenExpiresAt`, and optional `refreshToken`. Which fields are set distinguishes the kinds in practice:

| Kind | Produced by | Expiry | Refresh token | `isRefreshable` |
| --- | --- | --- | --- | --- |
| Device-flow token with expiration (default) | `GitHubTokenGrant.credential(issuedAt:)` | set, about 8 hours | set | true |
| Device-flow token without expiration | same | nil | nil | false |
| Pasted personal access token (advanced path) | `SettingsViewModel.saveToken()` | nil | nil | false |
| Bare token string from an earlier app version | decoded by `init?(storedData:)` | nil | nil | false |

- `GitHubTokenGrant` carries GitHub's *relative* lifetime. `credential(issuedAt:)` pins it to a clock, and a negative lifetime is clamped to zero, so it reads as "already expired" and renews at once instead of trusting a past date.
- `needsRefresh(at:margin:)` is true only for a refreshable credential whose expiry is within `margin` of now, or already past. Non-expiring credentials never need refresh.
- The two sign-in paths (OAuth device flow, pasted token) both end in `SettingsViewModel.store(_:)`. Settings treats both as "signed in", because `isSignedIn` means "a credential is stored", not "the device flow produced one".

## Keychain-only storage

`KeychainTokenStore` implements `TokenStoring` (`loadCredential`, `saveCredential`, `deleteCredential`). Key properties:

- **One generic-password item.** Service `com.krishagel.LifeOSMenubar`, account `github-personal-access-token`. The account name predates OAuth and is kept so that the item an earlier version wrote is the item the current version reads.
- **Access class** `kSecAttrAccessibleAfterFirstUnlockThisDeviceOnly`. It is readable after first unlock (so background refresh works) and is not migrated to other devices or backups.
- **Atomic pair.** The access token, expiry and refresh token are stored together as one versioned JSON value (`StoredCredential`, version 1, dates as seconds since 1970). The store documents why: GitHub retires the old refresh token the moment it issues a new one, so a half-written pair would be unrecoverable. `saveCredential` does `SecItemUpdate`, falling back to `SecItemAdd` only on `errSecItemNotFound`.
- **Missing vs. broken.** `loadCredential` returns `nil` for no item. A stored value that cannot be decoded throws `KeychainError(errSecDecode)`, and so does any other Keychain failure. `deleteCredential` treats "not found" as success.
- **Decode rules in `GitHubCredential.init?(storedData:)`.**
  - Any JSON object is read as the structured format. If it has an unsupported `version` or an empty token, it is refused (`nil`).
  - It is deliberately *not* treated as a bare token. Otherwise JSON from a newer app version would be sent to GitHub as a bearer token.
  - Anything that is not a JSON object is read as a trimmed UTF-8 bare token. This keeps a v1 personal access token signed in with no forced re-authentication.

## Where the token lives at runtime

`SettingsViewModel` owns the in-memory copy. It loads the credential from the store at init and surfaces a load failure as `persistenceError` with an empty token.

- `credential` is what the Keychain holds. `token` mirrors its access token, except while the user types a replacement into the advanced field. The draft can be unsaved.
- Request paths do **not** read `token`. They call `freshAccessToken()`, which renews the credential if needed and returns the stored access token, or `""` when signed out. `AppDelegate`, the panel, quick capture and the background refresh loop all go through it.
- `credentialGeneration` is bumped on every store, sign-out and adoption of a new credential. A refresh that finishes after a sign-out or new sign-in sees a stale generation and discards its result.

### Refresh behaviour

The refresh margin is `accessTokenRefreshMargin` = 15 minutes. It is deliberately longer than the 5-minute background refresh, so the background loop renews the token before a request can find it expired.

1. **One refresh at a time.** A refresh token works only once, so a concurrent second spend would be refused and misread as an expired sign-in. Callers that arrive mid-refresh await the in-flight task. The task is unstructured so cancelling a caller cannot abandon a refresh GitHub has already answered.
2. **Shared Keychain item.** An installed build and a development build share the item. Before spending a refresh token, `renew` re-reads the Keychain. If the stored access token differs from the in-memory one, another copy already renewed, so it adopts that credential. Tokens are compared, not whole credentials, because stored expiries can differ by a rounding step.
3. **Save, then adopt.** On success the new pair is saved and adopted. If the Keychain write fails, the new token is still used, because the old pair is already retired. `persistenceError` is set and only the next launch is affected.
4. **Failure classes.** `isRefusal` separates two cases:
   - Transient failures (offline, GitHub server errors, `DeviceFlowError.requestFailed` or `.invalidResponse`) keep the credential and retry on the next request.
   - An OAuth refusal such as `bad_refresh_token` sets `isSignInExpired` and an invalid `validationState`. Before it does, the code checks the Keychain once more: if a sibling copy raced and stored a valid pair, it adopts that instead.
5. **Ending the expired state.** `isSignInExpired` ends only on a new sign-in, a saved token, or sign-out. `refreshSignInState()` skips validation while it is set, so the user sees "sign in again" rather than a vaguer "GitHub rejected this token".

### Sign-out

`signOut()` deletes the Keychain item and clears the in-memory credential and token. It bumps the device-flow and validation generations so in-flight sign-ins are abandoned, then calls `onSignOut`. `AppDelegate` wires that to `taskListViewModel.clearCachedTasks()`, so tasks synced by the departing account do not stay on screen or on disk (the cited reason is a shared Mac). If the Keychain delete fails, only `persistenceError` is set and nothing else changes.

## Token validation

`GitHubTokenValidator.validate(token:)` trims the token and rejects an empty one before any request. It then POSTs `query ViewerLogin { viewer { login } }` to `https://api.github.com/graphql` with `Authorization: Bearer …` and `X-GitHub-Api-Version: 2022-11-28`, and returns the viewer login.

Error mapping:
- HTTP 401 becomes `.rejected`.
- Other non-200 statuses become `.requestFailed(statusCode:)`.
- The first GraphQL error becomes `.graphQLError`.
- A missing or empty login becomes `.invalidResponse`.

Validation proves only that the token authenticates. It does not check scopes or repository access. Repository access is checked separately when the task repository is saved (see [decision 0005](../decisions/0005-configurable-task-repo.md)), and project scope is discovered lazily during sync (below).

`SettingsViewModel.validateToken()` uses a generation counter so a superseded validation cannot write its result. If the token text changes underneath a finished validation, the state is reset to `.idle` so a spinner is not left running. Both validators and clients treat the token as a trimmed opaque string.

## Scope handling and the `read:project` degrade

The device flow asks for the classic scopes `repo` and `read:project` (`GitHubOAuthApp.scopes`). The user-owned Projects v2 data behind the Today view is reachable only with `read:project`. A fine-grained token's Projects permission is organization-only, so on the pasted-token path Today is off by design. The Settings copy says `repo` is broad: it grants read and write on every repository the account can reach.

Degradation is **lazy and message-based**, not scope-introspected:

1. `GitHubGraphQLProjectFieldClient.fetchProjectFields(token:)` pages through open issues' Project v2 items ("Due Date" and "Defer Until" date fields) for the configured task repository.
2. If any GraphQL error message, lowercased, contains `read:project`, or contains both `project` and `scope`, it returns `ProjectFieldFetchResult.missingScope` immediately. That is a normal result with `access: .missingScope`, not a thrown error.
3. `IssueSyncEngine.applyingProjectFields` handles the three access states:
   - `.missingScope` clears project fields on every issue.
   - `.available` replaces them from the fetch.
   - `.unknown` (no project client) leaves them untouched.
4. The snapshot's `projectFieldAccess` is persisted in the issue cache. If a refresh gets no project result, it keeps the previous value.
5. Effects on the UI:
   - `TaskListViewModel.projectFieldMessage` explains that Today dates are unavailable because the token lacks `read:project`.
   - The menu bar **Today** count is 0 unless access is `.available`.
   - Settings shows a notice telling the user to sign in with GitHub to grant `read:project`.
   - Everything else, including inbox, issue lists, issue creation, and the inbox count, keeps working.

Other project-field failures remain real errors: 401 becomes `.rejected`, other statuses become `.requestFailed`, and a missing repository, missing pagination cursor, or unparseable date each throw. A scope-message mismatch (for example, GitHub rewording the error) would surface as a generic `.graphQLError` instead of degrading, so the matching in `isMissingProjectScope` is the place to adjust.

## What must never be logged or persisted elsewhere

- **Keychain only.** The access token, refresh token and expiry live only in the Keychain item above. The Settings UI states "The token is stored only in your macOS Keychain." `UserDefaults` is used for the task repository, menu-bar-count preference and similar non-secret settings. Do not add tokens to it, to the issue cache snapshot, or to filter stores.
- **No logging.** There are no `print` or `Logger` calls in `Sources`. Do not add any that include a token, refresh token, `Authorization` header, or a request or response body from the token endpoints.
- **Error text.** `KeychainError` and the validator and client errors expose OS messages, HTTP status codes and GraphQL messages, never the token. Keep it that way: these strings reach `persistenceError` and `validationState`, which are shown in the UI.
- **Do not send unreadable data as a token.** Preserve the refuse-unknown-JSON rule in `init?(storedData:)`.
- **No client secret.** The refresh and device-flow requests use only the public client ID and no client secret. Do not move the client ID into secret handling, and do not add a client secret.
- **Cleared on sign-out.** Sign-out removes both the Keychain item and the task cache synced under that account.
- **Duration clamping.** Untrusted `expires_in` and `interval` values from GitHub are clamped at the decode boundary (`DeviceFlowSeconds`) so arithmetic on them cannot trap.

## Runtime secrets and CI secrets

The app's secret handling and the repository's CI secrets are separate systems:

- **Runtime (the app).** The only secret the app holds is the GitHub credential described above, in one Keychain item. The rule that the token lives only in the macOS Keychain, and never in a `.env`, a plist, a default, or a log line, is stated in the Secrets rule of [AGENTS.md](../../AGENTS.md). This page describes how the app implements it and does not add to it.
- **CI (GitHub Actions).** `CLAUDE_CODE_OAUTH_TOKEN`, `BEDROCK_API_KEY` and `PSD_AUTOMATION_APP_PRIVATE_KEY` are GitHub Actions secrets. They are referenced only by the workflow files under `.github/workflows/`. They never enter the app, the Keychain, `UserDefaults`, or this wiki. The wiring of each workflow is in [CI and release](../operations/ci-and-release.md).

Do not confuse the two. Adding or rotating a CI secret does not touch `KeychainTokenStore`, and the GitHub credential is not a GitHub Actions secret.

## Tests worth knowing

- `GitHubCredentialTests`: lifetime pinning, negative lifetime, the refresh-margin boundary, no refresh without a refresh token, the stored-form round trip, bare-token backward compatibility, and refusal of unreadable JSON or non-credential data.
- `SettingsViewModelTests`: sign-in, refresh, sign-out and validation state transitions, using injected store, validator and clock fakes.
- `GitHubTokenValidatorTests`: the 401, status and GraphQL error mappings.
- `GitHubProjectFieldClientTests` and `IssueSyncEngineTests`: the `.missingScope` result and its effect on cached issues.
- `DeviceFlowClientTests` and `DeviceFlowAuthorizerTests`: the refresh request shape, mapping of refusals to an expired sign-in, and polling behaviour.
- `KeychainTokenStore` itself has no dedicated test file. Its behaviour is exercised only through the `TokenStoring` fakes.
