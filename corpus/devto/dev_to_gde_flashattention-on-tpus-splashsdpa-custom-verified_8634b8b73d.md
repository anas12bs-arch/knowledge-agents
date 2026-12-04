---
title: "FlashAttention on TPUs (splash_sdpa), Custom Verified Pallas Kernels & XProf in TorchTPU (Part 4)"
url: "https://dev.to/gde/flashattention-on-tpus-splashsdpa-custom-verified-pallas-kernels-xprof-in-torchtpu-part-4-44ki"
source: "devto"
category: "news"
tags: ["devto", "python", "tech-article"]
date: "2026-12-04T17:36:14Z"
metadata:
  tag: "python"
---

# FlashAttention on TPUs (splash_sdpa), Custom Verified Pallas Kernels & XProf in TorchTPU (Part 4)

> Source: devto | Category: news | 2026-12-04T17:36:14Z

Eliminate O(S^2) attention HBM bottlenecks on Google TPUs with torch.tpu.ops.splash_sdpa (6.39x faster at 4K, 1.2 GiB vs OOM at 8K), author custom differentiable Pallas kernels verified with pallas.verifier.verify, control 6-pass MXU float32 precision, and capture XProf hardware traces.

Reactions: 9
