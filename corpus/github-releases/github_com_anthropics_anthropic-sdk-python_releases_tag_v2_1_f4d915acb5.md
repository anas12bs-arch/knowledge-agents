---
title: "anthropics/anthropic-sdk-python v2.17.0 released"
url: "https://github.com/anthropics/anthropic-sdk-python/releases/tag/v2.17.0"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "anthropic-sdk-python"]
date: "2026-12-04T08:59:14Z"
metadata:
  repo: "anthropics/anthropic-sdk-python"
  version: "v2.17.0"
---

# anthropics/anthropic-sdk-python v2.17.0 released

> Source: github-releases | Category: changelog | 2026-12-04T08:59:14Z

## anthropics/anthropic-sdk-python — v2.17.0

### Features

* **api:** add the beta analytics list of projects in the new projects experience
* **api:** add the organization_url_fetch_disabled error code


### Bug Fixes

* **client:** do not retry a dropped response body when x-should-retry is false

  If the connection drops or times out while a response body is read, and the response had `x-should-retry: false`, the client now raises the error after one request instead of retrying. The error it raises is unchanged.

* **client:** name the host, cause and timeout in connection error messages
* **client:** raise APITimeoutError when a request hook replaces the request's extensions
* **client:** show middleware the client's default headers, including credentials

  `APIRequest.headers` now holds the SDK's headers, `default_headers` and credentials such as the `authorization` header built from `api_key` or `auth_token`, under the headers of the call. The client's header names are lowercase, and the call's keep their casing. Middleware that logs `request.headers` should redact credentials, matching names without regard to case.

  Middleware that writes `{"x-team": "mine", **request.headers}` now sends the client's `x-team`, if it has one. Put your header after `**request.headers` to override it.

  Middleware that only sets `authorization` when it's missing now keeps the client's key, and checks for a missing `authorization` header now pass. A case-sensitive check for `Authorization` still finds it missing. Don't forward `request.headers` to another client, because it now includes this client's key.

  Middleware can now remove `anthropic-workspace-id` and `anthropic-user-profile-id` by setting them to `omit`.

  On Bedrock, an `anthropic-beta` value in `default_headers` is sent as `anthropic_beta` when the client has middleware, and spaces around the values are trimmed.

* **client:** stop memory growing when types are created per request
* **client:** use the API's error message, not the whole response body, as the error message
* **credentials:** keep a base URL's password out of token endpoint errors
* **credentials:** match the loopback host exactly in the token endpoint https check

  A plain `http://` base URL is allowed for the token exchange only when its host is exactly `localhost`, `127.0.0.1` or `::1`. A URL that only starts that way, such as `http://localhost.example.com` or `http://localhost@example.com`, used to be accepted and now raises `CredentialsError`, so use `https://` for any other host. A loopback URL with a username, such as `http://user@localhost:8080`, used to be refused and is now accepted.

* **environments:** fail a `write` or `edit` that the memory store does not save

  In the environment worker, a `write` or `edit` of a memory file now uploads the content first. If the store refuses it, another session changed the memory, or the store does not confirm the upload within 30 seconds, the call returns an error with the reason. The file then stays as it was, unless the store saved an upload that it did not confirm: the next sync downloads that version.

  After the first download, each try of a background sync request now times out after 30 seconds, even if the client's `timeout` is longer.

* **environments:** upload a change to a memory file that follows a failed `write`
* **parse:** keep a field description that sits beside a `$ref`

  An enum or nested-model field written as `Field(description="...")` now keeps its description in the schema that `transform_schema()` returns, and so in the `output_config.format` of every method that takes a type as `output_format`. So does the docstring of a `RootModel` over an enum or a model. What is sent for such a type changes, so answers can change, and the change invalidates any prompt cache for that conversation thread.

  The SDK now sends these descriptions, so the API can reject one schema that it accepted before: a hand-written schema, passed through `transform_schema()`, whose `allOf` members give 
