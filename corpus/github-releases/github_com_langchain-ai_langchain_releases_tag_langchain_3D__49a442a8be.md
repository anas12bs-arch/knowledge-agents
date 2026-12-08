---
title: "langchain-ai/langchain langchain==1.5.3.dev2 released"
url: "https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.5.3.dev2"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "langchain"]
date: "2026-12-08T22:26:14Z"
metadata:
  repo: "langchain-ai/langchain"
  version: "langchain==1.5.3.dev2"
---

# langchain-ai/langchain langchain==1.5.3.dev2 released

> Source: github-releases | Category: changelog | 2026-12-08T22:26:14Z

## langchain-ai/langchain — langchain==1.5.3.dev2

Changes since langchain==1.5.2

release(langchain): 1.5.3.dev2
Merge byhow/langchain/tool-search-5-per-user-tools into ccurme/langchain/tool-search-8-native
Merge byhow/langchain/tool-search-4-search-only into byhow/langchain/tool-search-5-per-user-tools
Merge byhow/langchain/tool-search-3-dispatch into byhow/langchain/tool-search-4-search-only
Merge byhow/langchain/tool-search-2-embeddings into byhow/langchain/tool-search-3-dispatch
Merge byhow/langchain/tool-search-1-core into byhow/langchain/tool-search-2-embeddings
Merge master into byhow/langchain/tool-search-1-core
docs(langchain): clarify empty catalog in `prepare_request` by mode
feat(langchain): add `prepare_request` hook to `ToolSearchMiddleware`
fix(langchain): pass native tool search through when nothing is deferred
fix(openai): send `strict: false` on Responses tools when `strict` is unset (#42311)
chore(deps): bump filelock from 4.2.5 to 4.3.0 in /libs/langchain_v1 (#42295)
release(langchain): 1.5.3.dev1
release(langchain): 1.6.0a1
refactor(langchain): drop loading="auto" from tool search
Merge byhow/langchain/tool-search-5-per-user-tools into ccurme/langchain/tool-search-8-native
Merge byhow/langchain/tool-search-4-search-only into byhow/langchain/tool-search-5-per-user-tools
Merge byhow/langchain/tool-search-3-dispatch into byhow/langchain/tool-search-4-search-only
Merge byhow/langchain/tool-search-2-embeddings into byhow/langchain/tool-search-3-dispatch
fix(langchain): stop widening embedding search below the score threshold
refactor: cleanups after Python 3.10 removal (#41860)
Merge byhow/langchain/tool-search-5-per-user-tools into ccurme/langchain/tool-search-8-native
fix(langchain): treat static searchable tool objects as names
Merge byhow/langchain/tool-search-5-per-user-tools into ccurme/langchain/tool-search-8-native
Merge byhow/langchain/tool-search-3-dispatch into byhow/langchain/tool-search-4-search-only
Merge byhow/langchain/tool-search-4-search-only into byhow/langchain/tool-search-5-per-user-tools
fix(langchain): name `call_tool` in the dispatch-mode search description
Merge byhow/langchain/tool-search-5-per-user-tools into ccurme/langchain/tool-search-8-native
Merge origin/master into byhow/langchain/tool-search-1-core
Merge byhow/langchain/tool-search-1-core into byhow/langchain/tool-search-2-embeddings
Merge byhow/langchain/tool-search-3-dispatch into byhow/langchain/tool-search-4-search-only
Merge byhow/langchain/tool-search-4-search-only into byhow/langchain/tool-search-5-per-user-tools
Merge byhow/langchain/tool-search-2-embeddings into byhow/langchain/tool-search-3-dispatch
test(langchain,langchain-classic): expect `anthropic_auth_token` in model dumps (#42251)
chore(langchain): merge upstream-only Anthropic snapshot
revert(langchain): leave the Anthropic snapshot fix to upstream
chore(langchain): merge upstream-only Anthropic snapshot
chore(langchain): merge upstream-only Anthropic snapshot
chore(langchain): merge upstream-only Anthropic snapshot
chore(langchain): merge upstream-only Anthropic snapshot
chore(langchain): merge unified catalog into native tool search
refactor(langchain): use one callable tool catalog
chore(langchain): merge refreshed dynamic tool search
test(langchain): run sync tool search outside the event loop
chore(langchain): merge refreshed search-only tool search
chore(langchain): merge refreshed dispatch tool search
chore(langchain): merge refreshed embedding tool search
chore(langchain): merge refreshed tool search core
test(langchain): expect the Anthropic auth token field
chore(langchain): merge upstream into tool search core
test(langchain): share provider-side tool search cases across modes
refactor(langchain): use graph runtime for searchable tool callbacks
feat(langchain): support custom search-only results
feat(langchain): support custom search results in dispatch mode
feat(langchain): merge scored search and support shared embedding indexes
feat(langchain): add scored tool search and result customization
feat
