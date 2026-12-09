---
title: "langchain-ai/langchain langchain==1.5.3 released"
url: "https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.5.3"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "langchain"]
date: "2026-12-09T06:54:55Z"
metadata:
  repo: "langchain-ai/langchain"
  version: "langchain==1.5.3"
---

# langchain-ai/langchain langchain==1.5.3 released

> Source: github-releases | Category: changelog | 2026-12-09T06:54:55Z

## langchain-ai/langchain — langchain==1.5.3

Changes since langchain==1.5.2

release(langchain): 1.5.3 (#42354)
chore(langchain): allow `langgraph` 1.3 (#42353)
feat(core): raise `IncompleteStreamError` when a stream ends without a finish signal (#42321)
feat(langchain): time out stalled MCP calls and return failures to the model (#42249)
fix(openai): send `strict: false` on Responses tools when `strict` is unset (#42311)
chore(deps): bump filelock from 4.2.5 to 4.3.0 in /libs/langchain_v1 (#42295)
refactor: cleanups after Python 3.10 removal (#41860)
test(langchain,langchain-classic): expect `anthropic_auth_token` in model dumps (#42251)
feat(core): give every `BaseMessage` an id by default (#42073)
test(langchain): decouple configurable model tests from token defaults (#42227)
fix(core,langchain,langchain-classic,anthropic,openrouter): replace retiring Claude 4.5 models (#42053)
release(standard-tests): 1.2.0 (#41996)
release(text-splitters): 1.2.0 (#41998)
chore(langchain): require `langgraph` 1.2.16 or newer (#41959)
