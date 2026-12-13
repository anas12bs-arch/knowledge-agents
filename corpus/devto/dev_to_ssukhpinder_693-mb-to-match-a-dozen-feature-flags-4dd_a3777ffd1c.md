---
title: "693 MB to Match a Dozen Feature Flags"
url: "https://dev.to/ssukhpinder/693-mb-to-match-a-dozen-feature-flags-4ddd"
source: "devto"
category: "news"
tags: ["devto", "programming", "tech-article"]
date: "2026-12-13T15:28:40Z"
metadata:
  tag: "programming"
---

# 693 MB to Match a Dozen Feature Flags

> Source: devto | Category: news | 2026-12-13T15:28:40Z

A .ToLowerInvariant() I wrote to normalise dictionary keys was quietly allocating a string on every lookup. Switching to StringComparer.OrdinalIgnoreCase dropped 693 MB of garbage to zero.

Reactions: 1
