---
title: "A 1 px checkerboard downscales to 128. Half its light is 188."
url: "https://dev.to/wisly/a-1-px-checkerboard-downscales-to-128-half-its-light-is-188-m89"
source: "devto"
category: "news"
tags: ["devto", "python", "tech-article"]
date: "2026-12-01T16:22:41Z"
metadata:
  tag: "python"
---

# A 1 px checkerboard downscales to 128. Half its light is 188.

> Source: devto | Category: news | 2026-12-01T16:22:41Z

Every resampler I tried averages the encoded values instead of the light, so a 50/50 black-and-white pattern comes out at 128 where the correct answer is 188. The gap is a function of the pair being averaged, it can only go one way, and it lands in a two-pixel band along every edge.

Reactions: 0
