---
title: "Spotify API 429 Retry-After: my circuit breaker re-armed the quota on boot"
url: "https://dev.to/iam-tech/spotify-api-429-retry-after-my-circuit-breaker-re-armed-the-quota-on-boot-4221"
source: "devto"
category: "news"
tags: ["devto", "python", "tech-article"]
date: "2026-12-16T07:53:59Z"
metadata:
  tag: "python"
---

# Spotify API 429 Retry-After: my circuit breaker re-armed the quota on boot

> Source: devto | Category: news | 2026-12-16T07:53:59Z

Spotify's 429 window re-arms if you keep calling while throttled. My fix saved the block to disk, then read it back in the wrong unit on every restart.

Reactions: 0
