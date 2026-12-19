---
title: "I rolled my search test harness back to November. 82 of 83 assertions stayed green."
url: "https://dev.to/jianzhujisuan/i-rolled-my-search-test-harness-back-to-november-82-of-83-assertions-stayed-green-2i0m"
source: "devto"
category: "news"
tags: ["devto", "javascript", "tech-article"]
date: "2026-12-19T22:48:42Z"
metadata:
  tag: "javascript"
---

# I rolled my search test harness back to November. 82 of 83 assertions stayed green.

> Source: devto | Category: news | 2026-12-19T22:48:42Z

My regression suite re-implements the browser's Chinese search matcher in Python. I replayed the old rules inside it: 82 of 83 assertions still passed while 423 of 3,453 real phrases got a different answer. A differential run against the shipped page — 3,453 queries in 0.68 s — is what actually pins the behaviour.

Reactions: 0
