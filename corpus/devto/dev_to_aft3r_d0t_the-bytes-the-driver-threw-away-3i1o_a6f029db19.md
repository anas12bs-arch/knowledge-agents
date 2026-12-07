---
title: "The bytes the driver threw away"
url: "https://dev.to/aft3r_d0t/the-bytes-the-driver-threw-away-3i1o"
source: "devto"
category: "news"
tags: ["devto", "programming", "tech-article"]
date: "2026-12-07T11:25:26Z"
metadata:
  tag: "programming"
---

# The bytes the driver threw away

> Source: devto | Category: news | 2026-12-07T11:25:26Z

An ESP32 upload at window 8 was no faster than window 4 and lost data. The cause: a 4 KB USB driver ring buffer that drops packets when full, silently.

Reactions: 1
