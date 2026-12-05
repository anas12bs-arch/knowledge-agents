---
title: "langchain-ai/langchain langchain==1.5.3.dev1 released"
url: "https://github.com/langchain-ai/langchain/releases/tag/langchain%3D%3D1.5.3.dev1"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "langchain"]
date: "2026-12-05T00:10:39Z"
metadata:
  repo: "langchain-ai/langchain"
  version: "langchain==1.5.3.dev1"
---

# langchain-ai/langchain langchain==1.5.3.dev1 released

> Source: github-releases | Category: changelog | 2026-12-05T00:10:39Z

## langchain-ai/langchain — langchain==1.5.3.dev1

Changes since langchain==1.5.2

release(langchain): 1.5.3.dev1
release(langchain): 1.6.0a1
refactor(langchain): drop loading="auto" from tool search
Merge byhow/langchain/tool-search-5-per-user-tools into ccurme/langchain/tool-search-8-native
Merge byhow/langchain/tool-search-4-search-only into byhow/langchain/tool-search-5-per-user-tools
Merge byhow/langchain/tool-search-3-dispatch into byhow/langchain/tool-search-4-search-only
Merge byhow/langchain/tool-search-2-embeddings into byhow/langchain/tool-search-3-dispatch
fix(langchain): stop widening embedding search below the score threshold
Merge byhow/langchain/tool-search-5-per-user-tools into ccurme/langchain/tool-search-8-native
fix(langchain): treat static searchable tool objects as names
Merge byhow/langchain/tool-search-5-per-user-tools into ccurme/langchain/tool-search-8-native
Merge byhow/langchain/tool-search-3-dispatch into byhow/langchain/tool-search-4-search-only
Merge byhow/langchain/tool-search-4-search-only into byhow/langchain/tool-search-5-per-user-tools
fix(langchain): name `call_tool` in the dispatch-mode search description
Merge byhow/langchain/tool-search-5-per-user-tools into ccurme/langchain/tool-search-8-native
Merge byhow/langchain/tool-search-1-core into byhow/langchain/tool-search-2-embeddings
Merge byhow/langchain/tool-search-3-dispatch into byhow/langchain/tool-search-4-search-only
Merge byhow/langchain/tool-search-4-search-only into byhow/langchain/tool-search-5-per-user-tools
Merge byhow/langchain/tool-search-2-embeddings into byhow/langchain/tool-search-3-dispatch
Merge origin/master into byhow/langchain/tool-search-1-core
test(langchain,langchain-classic): expect `anthropic_auth_token` in model dumps (#42251)
chore(langchain): merge upstream-only Anthropic snapshot
chore(langchain): merge upstream-only Anthropic snapshot
chore(langchain): merge upstream-only Anthropic snapshot
chore(langchain): merge upstream-only Anthropic snapshot
chore(langchain): merge upstream-only Anthropic snapshot
revert(langchain): leave the Anthropic snapshot fix to upstream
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
feat(langchain): add native and automatic tool search modes
feat(langchain): customize tool search results and tool name
feat(langchain): return `SearchHit` from tool retrievers
fix(langchain): share the per-call tool search catalog
feat(core): give every `BaseMessage` an id by default (#42073)
test(langchain): decouple configurable model tests from token defaults (#42227)
feat(langchain): search tools added per user in `ToolSearchMiddleware`
feat(langchain): add search-only loading to tool search
fix(langchain): let `call_tool` run a searchable tool that no search returned
fix(langchain): mark rejected `call_tool` calls as tool errors
feat(langchain): add dispatch loading to tool search
feat(langchain): add `score_threshold` to `EmbeddingToolRetriever`
fix(langchain): allow a searchable tool to be missing from one request
feat(langchain): add embedding retriever for tool search
fix(langchain): score a tool's name and description together in `BM25ToolRetriever`
do
