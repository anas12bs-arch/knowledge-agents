---
title: "anthropics/anthropic-sdk-python v2.24.0 released"
url: "https://github.com/anthropics/anthropic-sdk-python/releases/tag/v2.24.0"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "anthropic-sdk-python"]
date: "2026-12-22T01:44:33Z"
metadata:
  repo: "anthropics/anthropic-sdk-python"
  version: "v2.24.0"
---

# anthropics/anthropic-sdk-python v2.24.0 released

> Source: github-releases | Category: changelog | 2026-12-22T01:44:33Z

## anthropics/anthropic-sdk-python — v2.24.0

### Features

* **api:** add claude-opus-5-6, claude-sonnet-5-6, the schema_enforcement_failed stop reason, and thinking titles (beta)
* **api:** add resource-named ID fields to more delete responses and deprecate `id`
* **api:** add support for Academy enrollments
* **api:** add the cmek_not_approved error code to message creation
* **api:** remove the endpoint that deletes Admin API keys
* **client:** accept `webhook_key` on the Google Cloud client


### Chores

* **internal:** check every resource that the Vertex and Bedrock Mantle clients lack


### Documentation

* **api:** note that adjacent AI research can trigger frontier_llm refusals
* **api:** say which credentials can read a compliance review item
* **api:** update the frontier_llm refusal category description
