---
title: "I killed a SQLite writer mid-commit to see what would survive"
url: "https://dev.to/alexgeorgiev17/i-killed-a-sqlite-writer-mid-commit-to-see-what-would-survive-b38"
source: "devto"
category: "news"
tags: ["devto", "devops", "tech-article"]
date: "2026-11-28T18:16:20Z"
metadata:
  tag: "devops"
---

# I killed a SQLite writer mid-commit to see what would survive

> Source: devto | Category: news | 2026-11-28T18:16:20Z

I killed and corrupted a WAL-mode SQLite database on purpose: an uncommitted transaction vanished cleanly, but chopping 200 bytes off an otherwise-good WAL file threw away a whole 50-row commit instead of just the damaged part.

Reactions: 1
