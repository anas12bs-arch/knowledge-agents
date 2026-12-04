---
title: "crewAIInc/crewAI 1.15.48 released"
url: "https://github.com/crewAIInc/crewAI/releases/tag/1.15.48"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "crewAI"]
date: "2026-12-04T08:59:24Z"
metadata:
  repo: "crewAIInc/crewAI"
  version: "1.15.48"
---

# crewAIInc/crewAI 1.15.48 released

> Source: github-releases | Category: changelog | 2026-12-04T08:59:24Z

## crewAIInc/crewAI — 1.15.48

## What's Changed

### Features
- Keep tool calls and results across conversational turns (#10026)
- Pause a conversation turn for approval before listed tools run (#10030)
- Let load_skill read a skill's reference files (#10029)
- Sign each MCP HTTP request with an httpx.Auth (#10028)

### Bug Fixes
- Fix build tool schemas whose property names start with an underscore (#10138)
- Resolve traversal issue by treating only .. path segments (#10091)
- Fix unique generation of tool-call IDs (#10046)
- Bump semver to >=3.1.3 to address dependency vulnerability (GHSA-3qgw-g8j9-rcg4) (#10127)

### Documentation
- Update documentation to indicate that a pending tool confirmation needs persistent flow storage (#10108)

## Contributors

@bballhaus, @iris-clawd, @joaomdmoura, @lorenzejay
