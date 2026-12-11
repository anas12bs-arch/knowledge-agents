---
title: "crewAIInc/crewAI 1.15.52 released"
url: "https://github.com/crewAIInc/crewAI/releases/tag/1.15.52"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "crewAI"]
date: "2026-12-11T19:20:12Z"
metadata:
  repo: "crewAIInc/crewAI"
  version: "1.15.52"
---

# crewAIInc/crewAI 1.15.52 released

> Source: github-releases | Category: changelog | 2026-12-11T19:20:12Z

## crewAIInc/crewAI — 1.15.52

## What's Changed

### Features
- Add native async execution to JevDecisionTool
- Wire notebooks into rag data type discovery
- Graduate conversational agents and agent projects from experimental
- Add decision predicate guardrail
- Add deterministic comparison of persisted flow states
- Add `crewai flow states` to list a flow's persisted states
- Add Jev Score questions
- Add confidence-aware route selector for Jev Choice results
- Add hosted tool search with async tool execution on Responses
- Add read-only inspection of a persisted flow state
- Read base URL for serper, brave, serply, and tavily from the environment

### Bug Fixes
- Start a new conversation session from its own state
- Treat a non-UTF-8 eval config as absent, not fatal
- Count each ReAct tool call once toward max_usage_count
- Fall back to non-strict schemas for dict-valued fields
- Read file returns text for Word, Excel, and mislabeled text files
- Give a standalone Agent read_file for files its model can't take
- Honor an HTML page's meta charset in URLReadTool
- Preserve cleanup state and propagate flow memory reset failures
- Preserve loader metadata during ingestion
- Harden streamed Responses function calls
- Ensure consistent snapshots and conversational checkpoint support

### Refactoring
- Deduplicate cache-only removal in upload cleanup

### Documentation
- Fix Python examples that fail to parse

## Contributors

@AustinCLieu, @Bmohmand, @Jiaming07, @Kiko0301, @Rosman-Carino, @Vidit-Ostwal, @YAfe27, @adityasingh2400, @alanhuang05, @alanisnc, @alexmarchenko-crewai, @aryansahai22, @chang-amy, @github-actions[bot], @joaomdmoura, @keyiyu0331, @lorenzejay, @namupta-max, @sallyw02, @syahra712, @varun-projects, @willnhansen
