---
title: "huggingface/transformers v5.25.1 released"
url: "https://github.com/huggingface/transformers/releases/tag/v5.25.1"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "transformers"]
date: "2026-12-04T08:59:22Z"
metadata:
  repo: "huggingface/transformers"
  version: "v5.25.1"
---

# huggingface/transformers v5.25.1 released

> Source: github-releases | Category: changelog | 2026-12-04T08:59:22Z

## huggingface/transformers — v5.25.1

# Patch release v5.25.1

A mix of very different issues, some tokenizers, modeling, and kernels. See the full list below:

- Honor tokenizer-configured control-token sanitization in chat templates (#51599) by @younggyoseo
- Fix Gemma 4 per-layer inputs under tensor parallelism (#51566) by @dacorvo
- Fix activate_past_recording default value (#51640) by @Cyrilvallez 
- [kernels] Use mamba-ssm v6 and flash-attn4 v2 (#51587) by @kashif 
- [Kernels] Adjust kernels compat (#51621) by @vasqu

**Full Changelog**: https://github.com/huggingface/transformers/compare/v5.25.0...v5.25.1
