---
title: "What happens to MongoDB writes when the primary dies"
url: "https://dev.to/alexgeorgiev17/what-happens-to-mongodb-writes-when-the-primary-dies-4c9g"
source: "devto"
category: "news"
tags: ["devto", "devops", "tech-article"]
date: "2026-12-05T16:33:19Z"
metadata:
  tag: "devops"
---

# What happens to MongoDB writes when the primary dies

> Source: devto | Category: news | 2026-12-05T16:33:19Z

I killed a MongoDB primary mid-write with SIGKILL and measured a write outage of roughly 10.4 seconds across three trials, while asking the same primary to step down gracefully produced no failed writes at all.

Reactions: 6
