---
type: "Reference"
title: "GitHub API integration"
openwiki_generated: true
verified:
  - by: openwiki/0.9.0
    at: 2026-11-30T08:08:37.846Z
sources:
  - id: openwiki-source-5739e2149bcc649979706c60
    resource: repo://Sources/LifeOSMenubarCore/GitHubIssueClient.swift
  - id: openwiki-source-35fdbdee8446336692ab02cb
    resource: repo://Sources/LifeOSMenubarCore/GitHubIssueDetailClient.swift
  - id: openwiki-source-7cf88f32dcaafd492d378f1a
    resource: repo://Sources/LifeOSMenubarCore/GitHubIssueMutationClient.swift
  - id: openwiki-source-bbca3453a896be49c55613aa
    resource: repo://Sources/LifeOSMenubarCore/GitHubProjectFieldClient.swift
  - id: openwiki-source-f20b7bc525fa88183315f6ff
    resource: repo://Sources/LifeOSMenubarCore/IssueSyncEngine.swift
  - id: openwiki-source-14a9eb65160e834d6b7168de
    resource: repo://Sources/LifeOSMenubarCore/ProjectFields.swift
  - id: openwiki-source-85398d5cdd35de9f7b3bcf8c
    resource: repo://Sources/LifeOSMenubarCore/TaskRepository.swift
  - id: openwiki-source-2650a2b6a846fa712f1ab529
    resource: repo://Tests/LifeOSMenubarCoreTests/GitHubIssueClientTests.swift
  - id: openwiki-source-7396950889c385e7721c8107
    resource: repo://Tests/LifeOSMenubarCoreTests/GitHubProjectFieldClientTests.swift
generated: { by: "openwiki/0.9.0", at: "2026-11-30T08:08:37.846Z" }
---


# GitHub API integration

The `LifeOSMenubarCore` module reaches GitHub through four small, independent clients. Each one builds its own `URLRequest`, sends it with an injected `URLSession`, and turns the result into domain types (`LifeOSIssue`, `GitHubComment`, `IssueProjectFields`). Reads use GraphQL at `https://api.github.com/graphql`. Writes use REST at `https://api.github.com`. For where these clients sit in the module, see [Core layers](../architecture/core-layers.md). For how the token is obtained and stored, see [Credentials and secrets](../concepts/credentials-and-secrets.md).

| Client | Protocol | Transport | Purpose |
| --- | --- | --- | --- |
| `GitHubGraphQLIssueClient` | `GitHubIssueFetching` | GraphQL `POST` | Full or delta list of issues with labels |
| `GitHubGraphQLIssueDetailClient` | `GitHubIssueDetailFetching` | GraphQL `POST` | One issue plus all of its comments |
| `GitHubGraphQLProjectFieldClient` | `GitHubProjectFieldFetching` | GraphQL `POST` | `Due Date` and `Defer Until` from Projects v2 |
| `GitHubRESTIssueClient` | `GitHubIssueMutating`, `GitHubIssueCreating` | REST `POST`/`PATCH` | Add comment, update labels/state, create issue |

Each client is a value-type struct that depends on a protocol, so callers and tests can substitute fakes. `IssueSyncEngine` takes a `GitHubIssueFetching` and an optional `GitHubProjectFieldFetching`. `AppDelegate` wires in the real `GitHubGraphQLProjectFieldClient` and `GitHubRESTIssueClient`. `TaskDetailView` defaults its mutation client to `GitHubRESTIssueClient`. The orchestration (when to fetch, merge and cache) lives in [issue sync and mutation](../architecture/sync-and-label-contract.md), not in these clients.

## Shared request conventions

All four clients set the same headers: `Accept: application/vnd.github+json`, `Content-Type: application/json`, `Authorization: Bearer <token>` and `X-GitHub-Api-Version: 2022-11-28`. GraphQL bodies are a JSON object of `query` plus `variables`. The endpoint and session are initializer parameters, which is how tests point a client at `https://example.test/graphql` with a `URLProtocol` stub.

### Token and repository are resolved per request

- **Token.** No client stores a token. Every call takes `token: String` as an argument and trims whitespace and newlines. A blank result throws that client's `emptyToken` error before any network I/O. The caller (sync engine, view model) decides where the token came from. See [Credentials and secrets](../concepts/credentials-and-secrets.md).
- **Repository.** Each client holds a `TaskRepositoryStoring` (default `UserDefaultsTaskRepositoryStore`) and calls `requireRepository()` on every operation. It does not capture a repository at construction, so changing the setting takes effect without rebuilding the composition root. If no repository is configured, `TaskRepositoryConfigurationError.notConfigured` is thrown and no request is sent. The app has no built-in default repository. A stored slug that no longer parses is also treated as unconfigured. The slug, parsed by `TaskRepository.parse`, accepts `owner/repo` or a pasted `github.com` URL, and it rejects characters GitHub does not allow, including `.` and `..` as names. That keeps REST path segments from acting as relative paths.

Tests cover both properties: a client sends the configured `acme/work-tasks` owner and name, and an unconfigured store never reaches the stub handler.

## GraphQL read paths

### Issue list (`GitHubGraphQLIssueClient.fetchIssues`)

The `LifeOSIssues` query asks for `repository(owner:, name:) { issues(first: 100, ...) }`. It orders by `UPDATED_AT ASC` and reads each node's `number`, `title`, `body`, `updatedAt`, `state` and up to 100 labels (`name`, `color`).

- **Full versus delta.** With `updatedAfter == nil` it requests `states: ["OPEN"]` and no `since` filter. With a watermark it requests `["OPEN", "CLOSED"]` and passes `filterBy: { since: $updatedAfter }`. The delta includes closed issues so the sync engine can drop them from its cache. The watermark is serialized as ISO-8601 with fractional seconds (for example `2026-07-27T19:30:00.000Z`).
- **Pagination.** A `repeat` loop follows `pageInfo.endCursor` until `hasNextPage` is false. If `hasNextPage` is true but `endCursor` is nil, it throws `missingPageCursor` rather than looping or truncating silently.
- **Result shape.** Nodes are keyed by issue number, so a repeated issue across pages keeps the last copy. The result is sorted by `number` ascending. A null `body` becomes an empty string.
- **Timestamps.** `updatedAt` is parsed with fractional seconds first, then without. An unparseable value throws `invalidUpdatedAt(value)`.
- **Missing repository.** `data.repository == null` (token cannot see the repo, or it does not exist) throws `missingRepository(repository: slug)`.

### Issue detail (`GitHubGraphQLIssueDetailClient.fetchIssueDetail`)

The `LifeOSIssueDetail` query fetches one `issue(number:)` with labels (first 100) and `comments(first: 100, after: $cursor)`. The loop pages through comments only. Each page re-reads the issue node, and the last one wins. Comments are deduplicated by GraphQL `id` and sorted by `createdAt`, with `id` as the tiebreaker, so ordering is deterministic. A missing issue (null `issue` or `repository`) throws `missingIssue`. A comment whose author is null (deleted account) gets the login `ghost`. Both `createdAt` and `updatedAt` must parse, or the call throws `invalidTimestamp`. Unlike the list query, the detail response requires a non-null `body`.

### Project v2 fields (`GitHubGraphQLProjectFieldClient.fetchProjectFields`)

This read path is separate from the issue list so a missing Projects permission cannot break issue sync. The `LifeOSProjectFields` query pages through open issues (`states: OPEN`, 100 per page). For each issue it reads up to 100 `projectItems` and requests two fields by name, aliased `dueDate` and `deferUntil`. The names are `"Due Date"` and `"Defer Until"`, and the query reads them through `... on ProjectV2ItemFieldDateValue { date }`. The query is read-only, and a test asserts it contains no mutation.

Behaviors that matter when changing it:

- **First value wins.** When an issue sits in several projects, the first non-nil `Due Date` and the first non-nil `Defer Until` across its project items are used. They are chosen independently.
- **Date validation.** Values are parsed by `ProjectDate(githubDate:)`, which requires strict `YYYY-MM-DD` and rejects impossible dates such as `2026-02-30`. A bad value throws `invalidDate`.
- **Missing scope is a result, not an error.** If any GraphQL error message, lowercased, contains `read:project`, or contains both `project` and `scope`, the client returns `ProjectFieldFetchResult.missingScope` immediately. That result has an empty field map and `access: .missingScope`. Other GraphQL errors throw `graphQLError`. A successful fetch returns `access: .available`, with every returned issue present in `fieldsByIssueNumber`, using empty `IssueProjectFields` when it has no dates.
- **Consumer behavior.** `IssueSyncEngine` applies the result after the issue fetch. With `.available`, each issue gets its fields or empty ones. With `.missingScope`, all issues have project fields cleared. The access value is persisted in the cache snapshot (`projectFieldAccess`) so the UI can explain why Today is empty. Because project-field errors other than missing scope propagate out of `fetchProjectFields`, they fail the whole refresh. The fetch happens after `fetchIssues` succeeds, and the cache is saved only after both.

## REST mutation paths (`GitHubRESTIssueClient`)

URLs are built by appending components to the base endpoint with `appendingPathComponent`, which percent-encodes each segment.

| Operation | Request | Body |
| --- | --- | --- |
| `addComment` | `POST /repos/{owner}/{repo}/issues/{n}/comments` | `{ "body": trimmed }` |
| `updateIssue` | `PATCH /repos/{owner}/{repo}/issues/{n}` | `{ "labels": [...], "state": "open"/"closed" }`, with `state` omitted when `nil` |
| `createIssue` | `POST /repos/{owner}/{repo}/issues` | `{ "title", "body"?, "labels" }` |

- **Local validation precedes I/O.** A blank comment (after trimming) throws `emptyComment`. A blank title throws `emptyTitle`. A blank body on creation is omitted rather than sent as an empty string. Validation of input happens first, then repository resolution, then the token check inside `makeRequest`. An unconfigured repository therefore surfaces before an empty token.
- **Labels are a full replacement.** `updateIssue` sends the complete label name list it is given. The caller is responsible for computing the desired set (see [label contract](../concepts/label-contract.md)). The client does not merge with existing labels.
- **Response mapping.** Any 2xx is accepted. The body is decoded into an `IssueResponse` or `CommentResponse` using snake_case keys (`updated_at`, `created_at`, `node_id`). The comment's `id` is the REST `node_id`, which is the same global ID that GraphQL returns as `id`, so a comment posted via REST matches the identity used by the detail fetch. A null `user` maps to `ghost`. State must be `"open"` or `"closed"`, or the call throws `invalidState`. Timestamps use the same fractional-then-plain parsing and throw `invalidTimestamp`.
- **Return values.** Mutations return the updated `LifeOSIssue` or the new `GitHubComment`, so callers can update local state from GitHub's authoritative response.

## Error mapping

Each client has its own `LocalizedError` enum with user-facing messages that point to Settings when the cause is configuration or credentials.

| Condition | GraphQL clients | REST client |
| --- | --- | --- |
| Blank token | `emptyToken` | `emptyToken` |
| Non-HTTP response | `invalidResponse` | `invalidResponse` |
| HTTP 401 | `rejected` | `rejected` |
| Other non-success status | `requestFailed(statusCode:)` | `requestFailed(statusCode:)` |
| GraphQL `errors[0]` | `graphQLError(message:)` (first error only) | n/a |
| Null repository / issue | `missingRepository(repository:)` (list, project fields); `missingIssue` (detail) | n/a |
| Cursor missing on next page | `missingPageCursor` | n/a |
| Unparseable timestamp or date | `invalidUpdatedAt`, `invalidTimestamp`, `invalidDate` | `invalidTimestamp`, `invalidState` |

Details that are easy to get wrong:

- **GraphQL success status is exactly `200`.** The REST client accepts any `200..<300`.
- **403, 404 and 5xx statuses are not specially mapped.** Only 401 becomes `rejected`. Every other failure carries its status code in `requestFailed`. Rate-limit and permission failures reported inside a 200 GraphQL body come through as `graphQLError` with GitHub's message (a test uses "API rate limit exceeded"). There is no retry, backoff or token-refresh logic in these clients. Credential renewal and the response to `rejected` belong to the layers above (see [Credentials and secrets](../concepts/credentials-and-secrets.md)).
- **List and detail check `errors` after decoding.** An `errors` array fails the call even when `data` is present. The project-field client inspects `errors` itself, because it must separate the missing-scope case first.
- **Decode failures** (malformed JSON, a missing required field) propagate as `DecodingError`, not as one of the typed client errors.

## Tests

`GitHubIssueClientTests` is the representative suite for the list client, and it uses the pattern the others share. A `URLProtocol` stub serves canned GraphQL JSON, the request body is decoded to assert query text and variables, and an `InMemoryTaskRepositoryStore` or fixture supplies the repository. The tests cover:

- Pagination across two pages, including whitespace-padded tokens and null bodies.
- Delta query variables (`states`, `updatedAfter`) and closed issues.
- `hasNextPage` without a cursor.
- Blank-token short-circuit.
- 401 versus other statuses, top-level GraphQL errors, invalid `updatedAt`, and a null repository.
- Configured-repository use and the refusal to guess one.

`GitHubProjectFieldClientTests` adds multi-page field reads, the missing-scope result, invalid dates and the read-only query check. `GitHubIssueMutationClientTests` covers the REST client in the same style.

## Extension points

- **New read.** Add a protocol plus a struct client in the same shape: trim token, `requireRepository()`, build the request with the shared headers, check status, decode, then check `errors`. Give it its own error enum.
- **New Project v2 field.** Add another aliased `fieldValueByName` selection and extend `IssueProjectFields`, `makeFields` and the sync engine's merge. Keep the missing-scope detection in front of other GraphQL errors.
- **Different host.** Pass a different `endpoint` and `session` to the initializers. This is how tests isolate the network.
