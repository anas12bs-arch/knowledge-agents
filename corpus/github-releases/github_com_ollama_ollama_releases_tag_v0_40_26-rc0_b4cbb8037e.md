---
title: "ollama/ollama v0.40.26-rc0 released"
url: "https://github.com/ollama/ollama/releases/tag/v0.40.26-rc0"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "ollama"]
date: "2026-12-24T04:47:26Z"
metadata:
  repo: "ollama/ollama"
  version: "v0.40.26-rc0"
---

# ollama/ollama v0.40.26-rc0 released

> Source: github-releases | Category: changelog | 2026-12-24T04:47:26Z

## ollama/ollama — v0.40.26-rc0

## What's Changed
* mlxrunner: isolate the scoring scratch cache test from host memory pressure by @jmorganca in https://github.com/ollama/ollama/pull/20734
* openai: buffer streamed Responses API text and reasoning by item by @jmorganca in https://github.com/ollama/ollama/pull/20733
* parsers: preserve explicit Glimmer calls to undeclared tools by @jmorganca in https://github.com/ollama/ollama/pull/20728
* openai: accept blank tool call arguments by @milennalim in https://github.com/ollama/ollama/pull/20595
* docs: clarify cloud model authentication by @ParthSareen in https://github.com/ollama/ollama/pull/20763
* nemochonk: address review follow-ups by @jaingaurav in https://github.com/ollama/ollama/pull/20663
* integration: reuse setupVisionModel for text and OCR tests by @jaingaurav in https://github.com/ollama/ollama/pull/20726
* mlxrunner: reject CUDA startup without a visible GPU by @jaingaurav in https://github.com/ollama/ollama/pull/20777
* integration: skip missing CUDA device errors on Windows hosts without NVIDIA GPUs by @jaingaurav in https://github.com/ollama/ollama/pull/20778
* Fix macOS installer app launch path by @BeauDevCode in https://github.com/ollama/ollama/pull/16640
* agent: add native agent runtime to Ollama by @ParthSareen in https://github.com/ollama/ollama/pull/20443
* cmd: save and load chats as JSON in ollama run -x by @ParthSareen in https://github.com/ollama/ollama/pull/20819
* integration: use the default temperature for Qwen 3.5 2B chat tests by @jaingaurav in https://github.com/ollama/ollama/pull/20784
* cmd: improve input, rendering, and text selection in ollama run -x by @ParthSareen in https://github.com/ollama/ollama/pull/20860
* cmd: handle split escape sequences and unify permission colors in ollama run -x by @ParthSareen in https://github.com/ollama/ollama/pull/20863
* ci: skip standalone macOS MLX tests for isolated CLI changes by @ParthSareen in https://github.com/ollama/ollama/pull/20861
* parsers: rewrite Muse Glimmer tool calling by @jmorganca in https://github.com/ollama/ollama/pull/20855

## New Contributors
* @BeauDevCode made their first contribution in https://github.com/ollama/ollama/pull/16640

**Full Changelog**: https://github.com/ollama/ollama/compare/v0.40.25...v0.40.26-rc0
