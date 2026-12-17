---
title: "What happened when I pointed a Valkey replica at my Redis primary"
url: "https://dev.to/alexgeorgiev17/what-happened-when-i-pointed-a-valkey-replica-at-my-redis-primary-32i9"
source: "devto"
category: "news"
tags: ["devto", "devops", "tech-article"]
date: "2026-12-17T18:25:58Z"
metadata:
  tag: "devops"
---

# What happened when I pointed a Valkey replica at my Redis primary

> Source: devto | Category: news | 2026-12-17T18:25:58Z

I pointed a Valkey 9.2 replica at a live Redis 8.4 primary to see if a REPLICAOF migration actually works. It failed in all 3 trials, the reverse direction synced cleanly in under 6 seconds, and the usual DUMP/RESTORE workaround failed both ways too.

Reactions: 8
