---
title: "babysor/UniversalThroat ⭐36835"
url: "https://github.com/babysor/UniversalThroat"
source: "github-trending"
category: "tool"
tags: ["github", "trending", "wasm", "audio", "beatbox", "bioacoustics", "browser"]
date: "2026-12-28T20:47:53Z"
metadata:
  stars: "36835"
  language: "Rust"
---

# babysor/UniversalThroat ⭐36835

> Source: github-trending | Category: tool | 2026-12-28T20:47:53Z

**babysor/UniversalThroat** — ⭐ 36835

Language: Rust | Topics: audio, beatbox, bioacoustics, browser, dsp, fdtd

A voice you can play — real-time 3D physical vocal tract in Rust & WASM.

<div align="center">

**English** · [简体中文](docs/README_ZH.md) · [日本語](docs/README_JA.md)
&nbsp;&nbsp;|&nbsp;&nbsp;
[Live 3D Studio](#live-preview) · [Modalities](#modalities) · [Species](#species) · [Benchmarks](#benchmarks) · [Architecture](#architecture) · [Quick Start](#quick-start) · [REST API](#rest-api)

<br />

<a href="https://storage.googleapis.com/noiz_video_public/universal-throat/Universal-Throat-Atlas-Web.mp4">
  <img src="docs/banner.jpg" alt="Universal Throat — Plate I: Mock a Throat to Speak (Click to Watch Film, Sound On)" width="100%" />
</a>

<br />

<h3>A real-time 3D physical vocal tract in Rust, WASM SIMD128 &amp; WebGPU.</h3>

Clone any voice in 5 seconds **right in your browser** (zero Python, zero server, zero recorded samples), sculpt its anatomy like a character creator, speak **EN / ZH / JA &amp; IPA**, sing, beatbox, and morph across ages, emotions, and **8 living species** — **100% offline**.

[**Would you recognize your cat singing a tune it’s never heard?**](https://noizai.github.io/universal-throat/?mode=cat) Try three voices on one melody with a synthetic example or a few local meows. [What the test measures](docs/whose-meow.md)

[**♫ 2026 Office Party · Sing in Mandarin**](https://noizai.github.io/universal-throat/?mode=party) · Tap to sing. Hold the button to bring in the choir, or shuffle to the next joke.

<br />

[![Try Live 3D Studio](https://img.shields.io/badge/Try_Live_3D_Studio-No_Install-0E7C66?style=for-the-badge&logo=googlechrome&logoColor=white)](https://noizai.github.io/universal-throat/)
&nbsp;
[![Watch Film](https://img.shields.io/badge/Watch_Film-Sound_On-C4452D?style=for-the-badge&logo=youtube&logoColor=white)](https://storage.googleapis.com/noiz_video_public/universal-throat/Universal-Throat-Atlas-Web.mp4)
&nbsp;
[![Quick Start](https://img.shields.io/badge/Quick_Start-CLI_%26_Web-181715?style=for-the-badge&logo=rust&logoColor=white)](#quick-start)
&nbsp;
[![REST API](https://img.shields.io/badge/REST_API-OpenAI_Compatible-3A5BC7?style=for-the-badge&logo=fastapi&logoColor=white)](#rest-api)

<br />

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/assets/kpi-strip-en-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="docs/assets/kpi-strip-en-light.svg" />
  <img alt="Universal Throat Key Metrics: UTMOSv2 3.693, Seed-TTS EN 2.09% norm WER, ~700 B Voice Clone, 0 B Audio Alloc, 11.81 MB Pure-Physics EN (21.8 MB total)" src="docs/assets/kpi-strip-en-light.svg" width="100%" />
</picture>

</div>

---

<a id="live-preview"></a>
## Live 3D Physical Airway

Modern TTS treats voice as a statistical distribution over waveforms or discrete tokens — requiring massive servers and breaking on out-of-distribution phonemes, extreme pitch glides, or non-human tracts. **Universal Throat** simulates the **organ itself** — lungs, dynamic zipper glottis or dual-voice avian syrinx, soft-tissue walls, side cavities, tongue, jaw, and lips — solved deterministically in real time 
