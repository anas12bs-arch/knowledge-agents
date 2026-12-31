---
title: "Every Batch of 1,000 Got Its Own Array"
url: "https://dev.to/ssukhpinder/every-batch-of-1000-got-its-own-array-31n1"
source: "devto"
category: "news"
tags: ["devto", "programming", "tech-article"]
date: "2026-12-31T12:20:35Z"
metadata:
  tag: "programming"
---

# Every Batch of 1,000 Got Its Own Array

> Source: devto | Category: news | 2026-12-31T12:20:35Z

Enumerable.Chunk() allocates a fresh array for every batch. On a throwaway-batch loop over 10 million items that was 38 MB of garbage I never needed. Here's what it costs and the one case where I'd hand-roll a reused buffer instead.

Reactions: 0
