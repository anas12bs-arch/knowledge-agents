---
title: "Tencent/WePocketModel ⭐519"
url: "https://github.com/Tencent/WePocketModel"
source: "github-trending"
category: "tool"
tags: ["github", "trending", "embedding", "embedding", "generation", "jev", "multimodal-models"]
date: "2026-12-02T14:02:20Z"
metadata:
  stars: "519"
  language: "Python"
---

# Tencent/WePocketModel ⭐519

> Source: github-trending | Category: tool | 2026-12-02T14:02:20Z

**Tencent/WePocketModel** — ⭐ 519

Language: Python | Topics: embedding, generation, jev, multimodal-models, unified-model, vision-language-model

A compact, unified multimodal model family with a single shared vision–language backbone, built for on-device and in-app intelligence.

<h1 align="center">Unified Pocket Models for In-App Multimodal Intelligence</h1>

<h3 align="center">WePocketModel (WePM)</h3>

<p align="center">
  <a href="https://arxiv.org/abs/2611.27365"><img src="https://img.shields.io/badge/Paper-Technical%20Report-EA4335" alt="Technical report (PDF)"></a>
  <a href="https://huggingface.co/collections/tencent/wepocketmodel"><img src="assert/hf_badge.png" width="199" height="20" alt="Hugging Face: WePocketModel"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/License-Apache%202.0-blue" alt="License: Apache 2.0"></a>
</p>

<p align="center">
  <strong><a href="https://github.com/Tencent/WePocketModel/blob/fb63792e3798bf35961d4fa42cdc96e94e8a9efd/README.md">WePM 1.0</a></strong>
</p>

<p align="center">
  <sub><a href="#model-introduction">Overview</a> &nbsp;·&nbsp; <a href="#quick-start">Get started</a> &nbsp;·&nbsp; <a href="#project-resources">Resources</a> &nbsp;|&nbsp; <a href="README_zh.md">中文</a> · English</sub>
</p>

## News

- **2026-12-01** · WePM now supports [LoRA fine-tuning](finetune/) for a single task, and our cumulative downloads have passed **15k**.

- **2026-11-25** · WePM 1.0 [2B](https://huggingface.co/tencent/WePocketModel1.0-2B-MLX) and [4B](https://huggingface.co/tencent/WePocketModel1.0-4B-MLX) now support MLX inference on Apple silicon.

- **2026-11-24** · WePM featured by [Syncedreview (JiQiZhiXin)](https://mp.weixin.qq.com/s/uh-WMe_btZcI2qzNl7WOww) and now available on [ModelScope](https://www.modelscope.ai/collections/WeChat-Vision/WePocketModel).

- **2026-11-23** · **WePM 1.0 is now open source.** Download the 2B and 4B [model weights](#model-weights) in Transformers and GGUF formats, try the [inference quick start](#quick-start), and read the [technical report](https://arxiv.org/abs/2611.27365).

## Model Introduction

On-device AI applications rarely depend on a single capability. A personal assistant may need multimodal retrieval to find local content, generation to understand and respond, and decision making to route the next action. Deploying a separate specialist for each path duplicates vision encoders and language backbones, increasing resident memory, system complexity and the cost of keeping intelligence always available on device.

**WePM** is a unified multimodal model family with **2B and 4B** variants, designed around a different principle: one compact vision–language backbone should support multiple capability families without sacrificing their individual quality. A single set of parameters provides:

- **Representation** — L2-normalized multimodal embeddings for image retrieval, text retrieval and candidate ranking.
- **Generation** — OCR, image captioning, visual question answering, summarization and assistant responses.
- **Decision** — typed outputs for option selection, ordinal scoring and binary judgment.

In BF16, the shared 4B backbone occupies approximately 8 GB of weight memory. More importantly, it replaces several independently resident
