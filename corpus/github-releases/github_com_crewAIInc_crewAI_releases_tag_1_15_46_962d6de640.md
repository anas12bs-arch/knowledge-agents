---
title: "crewAIInc/crewAI 1.15.46 released"
url: "https://github.com/crewAIInc/crewAI/releases/tag/1.15.46"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "crewAI"]
date: "2026-11-30T11:59:16Z"
metadata:
  repo: "crewAIInc/crewAI"
  version: "1.15.46"
---

# crewAIInc/crewAI 1.15.46 released

> Source: github-releases | Category: changelog | 2026-11-30T11:59:16Z

## crewAIInc/crewAI — 1.15.46

## What's Changed

### Features
- Add Jev Choice decision tool
- Create a temporary account when deploy or evals need a login
- Answer human feedback in chat and skip classification for exact options
- Give conversational agents a typed state
- Let chat callers set listed state fields
- Record how the saved login renews or ends
- Evaluate without the sharing question when logged in
- Explain why the login opens a browser and record how it ends
- Keep the crewai login signed in with a refresh token
- Add Flow.install_persistence for late-bound backends
- Offer crewai login when a signed-out crewai eval needs an account
- Name the flow method on ArtifactCreatedEvent

### Bug Fixes
- Stop mutating caller headers and record api_key
- Record a trace decline only when a person was asked
- Read Bedrock Converse usage keys in UsageMetrics.from_provider_dict
- Report deploy list API errors instead of no crews
- Exit non-zero when an API response is rejected
- Send seed and penalty settings in the request config
- Honor timeout and max_retries in the native provider
- Read DB2_CONNECTION_STRING when connection_string is omitted
- Accept the documented api_key in BraveSearchTool
- Exit 1 when a crewai tool command fails
- Refuse hidden files in save_artifact
- Hide artifact fields when the artifacts skill section is skipped
- Keep result columns in schema order

### Documentation
- Attach with URL, link people with share_url

## Contributors

@Kiko0301, @PresetyX, @Rosman-Carino, @Vidit-Ostwal, @abhishekacharya200, @alexmarchenko-crewai, @gabemilani, @joaomdmoura, @lucasgomide, @yihongkun
