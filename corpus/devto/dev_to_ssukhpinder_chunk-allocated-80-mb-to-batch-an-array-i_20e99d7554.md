---
title: "Chunk() Allocated 80 MB to Batch an Array I Already Had"
url: "https://dev.to/ssukhpinder/chunk-allocated-80-mb-to-batch-an-array-i-already-had-59f9"
source: "devto"
category: "news"
tags: ["devto", "programming", "tech-article"]
date: "2027-01-01T07:58:15Z"
metadata:
  tag: "programming"
---

# Chunk() Allocated 80 MB to Batch an Array I Already Had

> Source: devto | Category: news | 2027-01-01T07:58:15Z

Enumerable.Chunk() allocates a fresh array for every batch. On 10 million rows that was 80 MB of garbage to slice up data I already had in memory. Here is the measured cost and the span-window fix.

Reactions: 0
