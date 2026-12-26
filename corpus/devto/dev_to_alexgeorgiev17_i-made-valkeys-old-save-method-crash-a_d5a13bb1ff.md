---
title: "I made Valkey's old save method crash a container on purpose"
url: "https://dev.to/alexgeorgiev17/i-made-valkeys-old-save-method-crash-a-container-on-purpose-1pb5"
source: "devto"
category: "news"
tags: ["devto", "devops", "tech-article"]
date: "2026-12-26T14:32:38Z"
metadata:
  tag: "devops"
---

# I made Valkey's old save method crash a container on purpose

> Source: devto | Category: news | 2026-12-26T14:32:38Z

I ran the same heavy write load against Valkey 9.2's old fork-based save and its new forkless one. One got the container OOM-killed, the other finished the save in 14 seconds.

Reactions: 2
