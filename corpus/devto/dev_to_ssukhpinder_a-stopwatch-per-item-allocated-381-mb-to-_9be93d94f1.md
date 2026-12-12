---
title: "A Stopwatch Per Item Allocated 381 MB to Measure Nothing"
url: "https://dev.to/ssukhpinder/a-stopwatch-per-item-allocated-381-mb-to-measure-nothing-1jnn"
source: "devto"
category: "news"
tags: ["devto", "webdev", "tech-article"]
date: "2026-12-12T10:09:52Z"
metadata:
  tag: "webdev"
---

# A Stopwatch Per Item Allocated 381 MB to Measure Nothing

> Source: devto | Category: news | 2026-12-12T10:09:52Z

Wrapping every item in a hot loop in Stopwatch.StartNew() allocated 381 MB to produce a number that fits in a long. Here is why, and how the static GetTimestamp/GetElapsedTime pair times the same work with zero allocation.

Reactions: 0
