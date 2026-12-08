---
title: "anthropics/anthropic-sdk-python v2.18.0 released"
url: "https://github.com/anthropics/anthropic-sdk-python/releases/tag/v2.18.0"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "anthropic-sdk-python"]
date: "2026-12-08T11:17:31Z"
metadata:
  repo: "anthropics/anthropic-sdk-python"
  version: "v2.18.0"
---

# anthropics/anthropic-sdk-python v2.18.0 released

> Source: github-releases | Category: changelog | 2026-12-08T11:17:31Z

## anthropics/anthropic-sdk-python — v2.18.0

### Features

* **api:** add plugin_id to organization skills analytics
* **api:** add policy attestations and eligibility lists to beta user profiles

  The beta user profiles resource no longer sends a beta value by default and has the same fields as the generally available resource, plus policy_attestations. It keeps the enrollment URL method.

  Added: policy_attestations, eligibility list methods (list, retrieve, download), programs, enforcement_status, enforcement_actions and a filter on enforcement status when listing.

  Removed: trust_grants and its type, external_id and external_user_onboarded_at. Use programs, external_user_details.reference_id and external_user_details.onboarded_at.

  To read or write policy_attestations, pass the beta value platform-efs-attestation-2026-11-05. Each value is an object, or null to withdraw it. The eligibility list methods send that beta value themselves. Passing user-profiles-2026-08-18 or user-profiles-2026-09-04 returns that older format, which these types do not describe.

* **api:** add storage_capacity_reached error code on workspaces
* **api:** add typed errors for the eligibility list methods
* **api:** add user_profile_ids filter to list workspaces
* **middleware:** add `APIRequest.path`


### Bug Fixes

* **bedrock,vertex:** re-derive base_url when with_options changes region
* **client:** don't repeat renamed properties in repr() and to_json()

  A response property whose Python name differs from its API name, such as `from_`, is no longer also kept under its API name among the model's extra properties.

* **client:** fix stream and parse crashes on pydantic v1
* **client:** hide auth headers in debug logs
* **client:** hide sensitive values in repr()

  A property that the API marks as sensitive now prints `REDACTED` when you print a model. Read its value from the attribute.

* **client:** pick the variant by its discriminator for union responses
* **client:** raise API errors for raw responses when the client has middleware
* **client:** raise APIConnectionError when a connection drops while a response is read

  A connection that fails while the body of a `.with_streaming_response` or raw response is read used to raise the HTTP library's own error, such as `httpx2.ReadError`.
  It now raises `anthropic.APIConnectionError`, or its subclass `anthropic.APITimeoutError` for a timeout, with the original error as its `__cause__`. Both are also an `anthropic.APIError`.
  Code that catches `httpx2` errors around these reads should catch `anthropic.APIConnectionError` instead.
  If the connection drops while an error response's body is read, the client now raises the error for its status code.
  An error that your own code raises while a stream is read, such as in a wrapper around the response's body, is no longer turned into `APIConnectionError`.

* **client:** raise APIConnectionError when a token request loses its connection

  A connection that fails while the SDK gets a token or credentials now raises `APIConnectionError`, with the original error as its cause, and the request is retried as after any other connection error. This covers Google Cloud and Vertex, AWS and Bedrock, workload identity federation and saved logins.

  Code that catches a `google-auth` or `botocore` error for a lost connection should catch `APIConnectionError` instead. `except WorkloadIdentityError` still catches what it caught before.

* **environments:** protect memory folders and read-only directories from paths with another spelling

  On a disk that ignores letter case, the macOS default, a `write` to another spelling of a memory folder's `.anthropic-memory-store` file replaced it and stopped the memory sync. It now returns an error, as does a `write` or `edit` that spells the path of a memory folder, or of a directory in `read_only_roots`, in another way. A memory whose name is another spelling of `.anthropic-memory-store` is no longer synced.

  If the disk fails to look up a memory folder or 
