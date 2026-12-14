---
title: "anthropics/anthropic-sdk-python v2.21.0 released"
url: "https://github.com/anthropics/anthropic-sdk-python/releases/tag/v2.21.0"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "anthropic-sdk-python"]
date: "2026-12-14T23:36:08Z"
metadata:
  repo: "anthropics/anthropic-sdk-python"
  version: "v2.21.0"
---

# anthropics/anthropic-sdk-python v2.21.0 released

> Source: github-releases | Category: changelog | 2026-12-14T23:36:08Z

## anthropics/anthropic-sdk-python — v2.21.0

### Features

* **api:** add `skill_id`, `message_batch_id` and similar fields to delete responses and deprecate their `id`
* **api:** add allow_on_chats_and_sessions to Project tag keys
* **api:** add chat and session tags to the usage and cost reports
* **api:** add Claude Meetings to the product filter of the usage and cost reports
* **api:** add named resource IDs such as session_id to webhook event data and deprecate data.id
* **api:** add read-only repositories to Claude Tag Bundles
* **api:** add support for plugins and plugin marketplaces outside beta

  The beta plugins methods and commands no longer send the
  ce-plugins-2026-09-01 beta header, which the API no longer needs.

  In the SDK libraries, for beta callers: the errors and details types for
  plugin_name_taken, registration_pending, scan_failed, scan_pending,
  skill_name_taken and unsupported_charset lose their Beta prefix and move out of
  the beta namespace. Plugin types that were nested under each use are now shared
  named types. An installation setting's target no longer has an
  organization_member variant. Names for the gitlab
  marketplace source and the cli component type now follow each language's
  spelling of GitLab and CLI.

  content_scan.reason is now an enum, and its values change from kebab-case to
  snake_case: credential-exposure becomes credential_exposure. Code that
  compares the old strings stops matching, with no error.

  In the SDK libraries and the CLI, the beta method and command that write a
  plugin's installation setting are renamed from set to update, the name they
  have outside beta.

  Names with the word sha now follow each language's spelling of SHA: commit_sha
  and last_sync_read_sha on plugin marketplaces, and sha on the beta Managed
  Agents commit checkout.

* **api:** add telemetry_destination_id to the telemetry destination delete response and deprecate id
* **api:** add the mcp_server_name_invalid error code
* **api:** filter the API key list by type and principal, list Admin API keys, and add `key_type`
* **api:** read, update and delete Admin API keys
* **api:** report automatic approvals of spend-limit increases
* **client:** add the refusal category to OpenTelemetry spans
* **types:** accept a plain map for a custom tool's input schema


### Bug Fixes

* **api:** accept null traces when creating telemetry destinations
* **api:** document the storage_quota_exceeded error on Skills uploads
* **aws:** fall back to the AWS profile's region in `AnthropicAWS` and `AnthropicBedrockMantle`

  With no `aws_region` argument and no `AWS_REGION` or `AWS_DEFAULT_REGION` variable, `AnthropicAWS`, `AnthropicBedrockMantle` and their async clients now use the region of the AWS profile (`aws_profile`, `AWS_PROFILE` or the default profile), as `AnthropicBedrock` already does. They used to raise `No AWS region was provided`, and still do when the profile has no region or doesn't exist. The lookup needs `boto3`. A client that needs no region, such as one with an API key and its own `base_url`, doesn't read the profile.

* **bedrock:** convert streams to SSE on clients that have middleware
* **files:** stop modifying the headers passed in a file tuple
* **parsing:** accept `cache_control`, `container`, `inference_geo`, `user_profile_id` and `workspace_id` in `messages.parse()`
* **parsing:** accept a JSON schema whose `type` is a list of types

  `transform_schema()`, and so `messages.parse()` and `output_format`, raised `AssertionError` on a schema such as `{"type": ["string", "null"]}`. The list is now sent as written, and the schema's other keywords are handled as they are for each type in the list. A type name the SDK doesn't know is also sent as written, for the API to reject, where it used to raise `AssertionError`.

* **tools:** say which arguments are invalid when a function tool rejects its input

  When Claude calls a `beta_tool` or `beta_async_tool` function with input that doesn't fit the function's signature, the erro
