---
title: "huggingface/transformers v5.27.1 released"
url: "https://github.com/huggingface/transformers/releases/tag/v5.27.1"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "transformers"]
date: "2026-12-11T19:20:10Z"
metadata:
  repo: "huggingface/transformers"
  version: "v5.27.1"
---

# huggingface/transformers v5.27.1 released

> Source: github-releases | Category: changelog | 2026-12-11T19:20:10Z

## huggingface/transformers — v5.27.1

# Patch release v5.27.1

This patch fixes a few issues for Inkling 2 and other minor problems. See the full list below:

- Keep the Inkling 2 Loop message gates' down_proj out of quantization (#51740) by @qgallouedec 
- Move Inkling 2's relative bias and dynamic conv into named functions (#51374) by @kashif 
- Pass position_ids to the attention masks of gpt-oss, AFMoE, GraniteMoeHybrid, OPT, XGLM and BioGPT (#51756) by @qgallouedec 
- Fix Trainer leaking gradients across epochs with IterableDataset and gradient accumulation (#51449) by @Kaif10 

