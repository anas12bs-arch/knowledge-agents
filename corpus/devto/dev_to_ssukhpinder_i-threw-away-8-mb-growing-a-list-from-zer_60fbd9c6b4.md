---
title: "I Threw Away 8 MB Growing a List From Zero"
url: "https://dev.to/ssukhpinder/i-threw-away-8-mb-growing-a-list-from-zero-djk"
source: "devto"
category: "news"
tags: ["devto", "webdev", "tech-article"]
date: "2026-12-20T12:56:58Z"
metadata:
  tag: "webdev"
---

# I Threw Away 8 MB Growing a List From Zero

> Source: devto | Category: news | 2026-12-20T12:56:58Z

I already knew how many items were coming, but a plain new List<T>() still reallocated its backing array 20 times and allocated twice the memory. A quick before/after on pre-sizing.

Reactions: 1
