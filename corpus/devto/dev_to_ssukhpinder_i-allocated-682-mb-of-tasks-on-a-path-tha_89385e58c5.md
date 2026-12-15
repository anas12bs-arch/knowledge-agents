---
title: "I Allocated 682 MB of Tasks on a Path That Never Went Async"
url: "https://dev.to/ssukhpinder/i-allocated-682-mb-of-tasks-on-a-path-that-never-went-async-lj0"
source: "devto"
category: "news"
tags: ["devto", "programming", "tech-article"]
date: "2026-12-15T17:01:25Z"
metadata:
  tag: "programming"
---

# I Allocated 682 MB of Tasks on a Path That Never Went Async

> Source: devto | Category: news | 2026-12-15T17:01:25Z

An async cache method that almost always completed synchronously was allocating a Task on every hit. Switching the return type to ValueTask took 682 MB down to zero.

Reactions: 0
