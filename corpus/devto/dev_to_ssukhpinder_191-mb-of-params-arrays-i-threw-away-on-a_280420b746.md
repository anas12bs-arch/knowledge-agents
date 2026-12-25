---
title: "191 MB of params Arrays I Threw Away on Arrival"
url: "https://dev.to/ssukhpinder/191-mb-of-params-arrays-i-threw-away-on-arrival-4857"
source: "devto"
category: "news"
tags: ["devto", "programming", "tech-article"]
date: "2026-12-25T09:37:23Z"
metadata:
  tag: "programming"
---

# 191 MB of params Arrays I Threw Away on Arrival

> Source: devto | Category: news | 2026-12-25T09:37:23Z

A classic params int[] helper allocates a fresh array on every call with runtime arguments. Switching the parameter to params ReadOnlySpan<int> (C# 13+) drops 191 MB of garbage to zero.

Reactions: 0
