---
okf_version: "0.1"
type: "Reference"
openwiki_generated: true
title: "Decision 0002: OAuth device flow"
description: "Why the OAuth device flow is the default GitHub sign-in, why token entry stays as an advanced least-privilege path, and how DeviceFlowClient.swift implements polling, refresh, and input hardening."
tags: [decision, oauth, device-flow, authentication, github, keychain]
verified:
  - by: openwiki/0.9.0
    at: 2026-11-30T08:08:37.846Z
sources:
  - id: openwiki-source-e82673c4c1ee2f8e344e94e2
    resource: repo://Sources/LifeOSMenubarApp/AppDelegate.swift
  - id: openwiki-source-fc8a2cf3b5cd68df696b9e24
    resource: repo://Sources/LifeOSMenubarCore/DeviceFlowClient.swift
  - id: openwiki-source-c8ccec3443cb5fbe528a5501
    resource: repo://Sources/LifeOSMenubarCore/GitHubCredential.swift
  - id: openwiki-source-f2941cda923bbf5e92919d9f
    resource: repo://Sources/LifeOSMenubarCore/SettingsViewModel.swift
generated: { by: "openwiki/0.9.0", at: "2026-11-30T08:08:37.846Z" }
---

# 0002 — OAuth device flow by default, token entry as the advanced path

**Date:** 2026-10-31 · **Amended:** 2026-11-01, 2026-11-19 · **Status:** Accepted,
implemented ([#18](https://github.com/psd401/life-os-menubar/issues/18))

> **Amended 2026-11-19 — device-flow tokens expire.** The "no refresh
> machinery" consequence below was wrong when it shipped. Since GitHub's
> [2026-08-14 change](https://github.blog/changelog/2026-08-14-multiple-redirect-uris-and-token-refresh-for-oauth-apps/),
> token expiration is on by default for every new OAuth App, and the psd401
> "Life OS Menubar" app (registered 2026-11-01) has it on: each sign-in returns
> an access token that lasts 8 hours plus a refresh token. The app kept only
> the access token, so every sign-in stopped working 8 hours later with
> "GitHub rejected this token" while Settings still showed it signed in. The
> app now stores the refresh token and renews the access token before it
> expires. Opting the OAuth App out of expiration was rejected: it would leave
> a non-expiring token with the `repo` scope in the Keychain, and GitHub is
> moving every integration toward expiring tokens.

> **Amended 2026-11-01.** The original decision removed token entry outright.
> It is kept, as a deliberately advanced least-privilege path, because a
> fine-grained token scoped to Issues on one repository is narrower than any
> classic scope the device flow can ask for. The reasoning below is otherwise
> unchanged; the rejected-alternatives and consequences sections are updated to
> match the two-path design and what was verified about GitHub Apps.

## Context

v1 asks the user to create a fine-grained personal access token, copy it, and
paste it into Settings. `SettingsViewModel` validates it with
`GitHubTokenValidator` and `KeychainTokenStore` saves it to the Keychain.

That works, and the token never leaves the Keychain, but it has real problems:

- The user has to understand fine-grained token scoping to get a working token,
  and the `read:project` scope requirement is easy to miss — which is why the app
  needs a whole remediation path for a token that can read issues but not
  Projects.
- A pasted token is a long-lived credential in the user's clipboard and probably
  in a password manager note or a terminal history.
- GitHub's own guidance is that applications should not ask users for PATs, even
  single-user applications.

Set against that, a fine-grained token is the only way to run this app on
*narrow* access. The Today view needs user-owned Projects v2, and only a classic
scope can reach it, so the device flow has to ask for `repo` — which grants read
and write on every repository the signed-in account can reach, private and
organization repositories included. For a user who would rather give up Today
than hand over that much, pasting a token scoped to Issues read/write on one
repository is strictly better.

## Decision

Two paths, with a clear default.

1. **Default — the OAuth device flow**, requesting the `repo` and `read:project`
   scopes. The app shows a code, the user approves it in a browser, and the app
   stores the resulting token in the Keychain exactly as it does today.
2. **Advanced — token entry**, kept for a **fine-grained personal access token
   scoped to Issues read and write on the one task repository**. This is the
   least-privilege option. Fine-grained tokens expose Projects as an
   organization-only permission, so a user-owned project is unreachable on this
   path: Today and the menu bar count stay off, and Settings says so plainly
   rather than looking broken.

The breadth of `repo` is stated in the UI next to the choice and in the README
next to both paths. An informed choice needs the blast radius in front of it,
not in a decision record.

The device flow is the right OAuth variant here specifically because this is a
native app with no server and no custom URL scheme to defend: there is no client
secret to hide and no redirect to intercept. The client ID is public by design
and ships as a single constant in `GitHubOAuthApp`; it is not a secret, so
standard 04 rule 15a does not apply to it.

## Alternatives rejected

- **Remove token entry, device flow only.** The original form of this decision.
  Rejected on amendment: it would force every user onto `repo`, with no narrower
  option at all.
- **Authorization code flow with PKCE and a custom URL scheme.** More moving
  parts (scheme registration, redirect handling) for no gain over the device flow
  in a menu bar app.
- **A GitHub App instead of an OAuth app.** Verified 2026-10-31: a GitHub App
  cannot access user-owned Projects v2 at all, which rules it out for the Today
  view regardless of how well installation-scoped tokens would otherwise fit.

## Consequences

- **No forced re-authentication.** A v1 personal access token already in the
  Keychain keeps working: to every client in the app a token is an opaque
  bearer string, so a stored credential stays valid until the user signs out.
  This is why `SettingsViewModel.isSignedIn` keys off "a credential is stored"
  rather than "the device flow produced one".
- **Refresh, single-flight.** *(Amended 2026-11-19; the original said OAuth
  App tokens do not expire and no refresh path was needed.)* A device-flow
  sign-in stores the access token, its expiry, and the refresh token as one
  Keychain item. Every request asks `SettingsViewModel.freshAccessToken()`,
  which renews the token when it is within 15 minutes of expiry. That is longer
  than the 5-minute background refresh, so an awake app renews before any
  request can find the token expired. A refresh token works once, so one
  refresh runs at a time and concurrent requests wait for it. Before spending
  the refresh token, the app re-reads the Keychain item, because another copy
  of the app (a development build, say) may already have renewed it. If GitHub
  refuses the refresh token (`bad_refresh_token`, after six months unused or a
  revocation), Settings says "sign in again". A network failure keeps the
  credential, and the app retries on the next request. A pasted personal access
  token has no refresh token and is never refreshed.
- **Two support paths, not one.** The `read:project` remediation message earns
  its keep: it is now the expected steady state of the advanced path, not just a
  misconfiguration.
- **One manual prerequisite.** An OAuth App has to be registered under the
  psd401 org with device flow enabled before sign-in can work; its client ID is
  the `GitHubOAuthApp.clientID` constant. If that constant is empty,
  `GitHubDeviceFlowAuthorizer.isAvailable` is false, Settings disables sign-in
  and says why, and token entry is the only path. The registration steps are in
  the README.
- **Where the credential lives.** See
  [Credentials and secrets](../concepts/credentials-and-secrets.md) for the
  wider storage rules.
- `KeychainTokenStore` stays the only persistence for the credential; this
  decision changes how the token is *obtained*, not where it lives. The item
  now holds versioned JSON (access token, expiry, refresh token). A bare token
  string written by an earlier version still reads as a non-expiring
  credential.

## How the decision is implemented

`Sources/LifeOSMenubarCore/DeviceFlowClient.swift` holds the whole flow.
`GitHubDeviceFlowClient` makes the three HTTP calls (device code, device-code
redemption, refresh) behind the `DeviceFlowRequesting` protocol, and
`GitHubDeviceFlowAuthorizer` runs the polling loop on top of it. Both the client
and the clock (`DeviceFlowClocking`) are injectable, so the tests in
`DeviceFlowAuthorizerTests` and `DeviceFlowClientTests` run without a network or
real sleeping.

```mermaid
sequenceDiagram
  participant S as SettingsViewModel
  participant A as GitHubDeviceFlowAuthorizer
  participant G as github.com
  S->>A: requestAuthorization()
  A->>G: POST /login/device/code (client_id, scope)
  G-->>A: device_code, user_code, https verification_uri
  S->>S: open verification page, show user code
  loop until approved or budget spent
    A->>A: sleep(interval)
    A->>G: POST /login/oauth/access_token (device_code)
    G-->>A: authorization_pending / slow_down / grant
  end
  A-->>S: GitHubTokenGrant
  S->>S: store credential in Keychain, validate
```

Behaviours that follow from the decision:

- **Requests are form-encoded POSTs asking for JSON.** GitHub answers
  form-encoded unless `Accept: application/json` is sent. It also answers HTTP
  200 while a grant is still pending, so the body's `error` field, not the
  status code, decides the outcome.
- **Polling is bounded.** The interval has a one-second floor, and the total
  wait is capped by the authorization's `expires_in`. A server that kept
  answering `authorization_pending` ends in `DeviceFlowError.expiredCode` instead
  of polling forever. On `slow_down` the interval grows by at least five
  seconds, or to whatever GitHub requests if that is larger.
- **Untrusted numbers are clamped.** `expires_in` and `interval` pass through
  `DeviceFlowSeconds.clamped` (0 to 86,400), so a bad response cannot trigger an
  integer-overflow trap in the poll arithmetic.
- **The verification URL must be `https`.** The URL is handed to the system to
  open, so a response with any other scheme is rejected as `invalidResponse`.
- **Refresh sends no client secret.** A device-flow token refreshes with only
  `client_id`, `grant_type=refresh_token`, and the refresh token. In refresh
  responses the OAuth `error` is read before the HTTP status. A spent or revoked
  refresh token (`bad_refresh_token`) therefore reads as "sign in again", not as
  a retryable HTTP failure. `SettingsViewModel` treats only OAuth refusals as
  ending the session; transport errors, non-200 statuses, and malformed bodies
  keep the credential for a later retry.
- **Sign-in attempts are generation-guarded.** `signInWithDeviceFlow()` bumps a
  generation counter so a newer attempt wins over an older one still unwinding.
  Cancelling the task, whether it surfaces as `CancellationError` or
  `URLError.cancelled`, returns the state to idle rather than showing a failure.
- **A failed Keychain write keeps the previous credential.** The sign-in reports
  the persistence error. A failed write after a *refresh* still uses the new
  token in memory, because GitHub has already retired the old pair.
