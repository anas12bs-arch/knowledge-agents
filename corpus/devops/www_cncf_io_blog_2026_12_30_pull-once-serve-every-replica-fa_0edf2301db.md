---
title: "[cncf] Pull once, serve every replica: faster vLLM model loading with MatrixHub"
url: "https://www.cncf.io/blog/2026/12/30/pull-once-serve-every-replica-faster-vllm-model-loading-with-matrixhub/"
source: "devops"
category: "infrastructure"
tags: ["devops", "infrastructure", "cloud", "kubernetes", "cncf"]
date: "2026-12-30T23:58:39Z"
metadata:
  {}
---

# [cncf] Pull once, serve every replica: faster vLLM model loading with MatrixHub

> Source: devops | Category: infrastructure | 2026-12-30T23:58:39Z

Pull once, serve every replica: faster vLLM model loading with MatrixHub

When a vLLM cluster scales out, every new GPU node downloads the same model from the public Hugging Face Hub. It is one of the most common startup bottlenecks in self-hosted inference: the weights of a...
