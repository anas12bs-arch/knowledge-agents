---
title: "huggingface/transformers v5.27.0 released"
url: "https://github.com/huggingface/transformers/releases/tag/v5.27.0"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "transformers"]
date: "2026-12-08T11:17:40Z"
metadata:
  repo: "huggingface/transformers"
  version: "v5.27.0"
---

# huggingface/transformers v5.27.0 released

> Source: github-releases | Category: changelog | 2026-12-08T11:17:40Z

## huggingface/transformers — v5.27.0

# Release v5.27.0


## New Model additions

### Cohere ASR v2

<img width="1920" height="1080" alt="image" src="https://github.com/user-attachments/assets/4002be53-6291-49cf-b76a-702ee4769ee4" />

Cohere ASR v2 is a Conformer encoder-decoder speech recognition model from Cohere and the successor to Cohere ASR. It comes in two sizes, 2.15B parameters and a 0.45B "nano" version. It adds rotary position embeddings, QK normalization, SwiGLU feed-forward layers, RMSNorm, and grouped-query attention in the decoder. It transcribes 14 languages, with optional language detection, verbatim or clean transcript modes, long-audio chunking, and word-level timestamps at 10 ms or 80 ms resolution via CTC and word-boundary alignment heads.

**Links:** [Documentation](https://huggingface.co/docs/transformers/main/en/model_doc/cohere_asr_v2)
* Add Cohere ASR v2 (#51833) by @ebezzam in [#51833](https://github.com/huggingface/transformers/pull/51833)



## Breaking changes

* :rotating_light: Granite docling v2 naming (#51383) by @nassarofficial
* 🚨 Raise when Flash Attention would silently drop a mask overlay (#51564) by @albertvillanova
* 🚨 Experts: "auto" implementation, the default, picks batched_mm or grouped_mm on every forward (#51523) by @IlyasMoutawwakil
* 🚨 [CB] Measure forward passes to size the cache (#51031) by @remi-or


## Kernels

This release restores the MegaBlocks MoE kernel for MXFP4 GPT-OSS on CPU and XPU, which fixes CPU crashes and XPU slowness caused by the Triton-only path. It also fixes hub kernel initialization when `device_map` uses integer device indices (e.g. `{"": 1}`), and corrects the liquid_codec kernel tests so `causal_conv1d` width 7 runs in half precision.


* Restore MegaBlocks MoE kernel for MXFP4 GPT-OSS on CPU and XPU (#51614) by @jiqing-feng in [#51614]
* Fix hub kernel initialization when Accelerate supplies integer device… (#51810) by @sywangyi in [#51810]
* Load models on a GPU given by an integer index in `device_map` with kernels enabled (#51748) by @albertvillanova in [#51748]
* Fix liquid_codec kernels tests (causal_conv1d width 7 needs half precision) (#51736) by @eustlb in [#51736]


## Bugfixes and improvements

* [Cohere transcribe v2] Skip test_flash_attn_2_fp32_ln (#51838) by @ebezzam in [#51838]
* [Indexers] Pass the forward's kwargs to the indexers' and compressors' module-level functions (#51751) by @albertvillanova in [#51751]
* Fix default model entry for any-to-any pipeline (#51705) by @JeremyL691 in [#51705]
* Update CONTRIBUTING.md (#51741) by @Rocketknight1 in [#51741]
* Shard the Qwen3-VL, Emu3, LFM2 and LFM3 decoders under tensor parallelism (#51680) by @dacorvo in [#51680]
* Start the text after a video after the video's positions in Qwen2-VL, Qwen2.5-VL and Ernie-4.5-VL (#51634) by @THuynh-91 in [#51634]
* Resolve `output_router_logits` with decorator (#51551) by @zucchini-nlp in [#51551]
* [Masking] Avoid int32 intermediate allocation in build_selection_mask (#51828) by @eg-bole in [#51828]
* Fix CPU and disk offload of Qwen4-Exp and Qwen4 MoE (#51715) by @albertvillanova in [#51715]
* [WeatherNext2] Use `index_add` instead of `embedding_bag` when exporting (fix OpenVINO export) (#51775) by @ydshieh in [#51775]
* [Molmo3] Fix CPU/disk offload: pass patch features (not a weight) to the rotary embedding (#51774) by @ydshieh in [#51774]
* [CB] Separate varlen and decode batches (#51769) by @remi-or in [#51769]
* Extend accelerator test coverage to XPU (#51719) by @sywangyi in [#51719]
* [CB] Add the option for the pause to release memory (#51670) by @remi-or in [#51670]
* Fix qwen4 MTP (#51805) by @remi-or in [#51805]
* [docs] Fix six broken code examples in MIGRATION_GUIDE_V5.md (#51807) by @itsYoga in [#51807]
* Skip test_generate_with_mtp for Qwen4-MoE (#51733) by @tarekziade in [#51733]
* test(fastspeech2_conformer): change set_seed from 42 to 0 in test_training_integration (#50405) by @Ridham2509 in [#50405]
* Fix the defau
