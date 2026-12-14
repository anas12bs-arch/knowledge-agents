---
title: "I Copied Ten Million Ints Twenty-Three Times to Store Them Once"
url: "https://dev.to/ssukhpinder/i-copied-ten-million-ints-twenty-three-times-to-store-them-once-3a2f"
source: "devto"
category: "news"
tags: ["devto", "webdev", "tech-article"]
date: "2026-12-14T23:35:13Z"
metadata:
  tag: "webdev"
---

# I Copied Ten Million Ints Twenty-Three Times to Store Them Once

> Source: devto | Category: news | 2026-12-14T23:35:13Z

Building a 10-million-item List<int> with Add in a loop allocated 128 MB to store 38, because the backing array doubles 23 times on the way up. EnsureCapacity does it in one allocation.

Reactions: 1
