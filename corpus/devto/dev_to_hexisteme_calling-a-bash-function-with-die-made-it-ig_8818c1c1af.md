---
title: "Calling a Bash Function With || die Made It Ignore set -e"
url: "https://dev.to/hexisteme/calling-a-bash-function-with-die-made-it-ignore-set-e-2097"
source: "devto"
category: "news"
tags: ["devto", "devops", "tech-article"]
date: "2026-12-17T06:18:34Z"
metadata:
  tag: "devops"
---

# Calling a Bash Function With || die Made It Ignore set -e

> Source: devto | Category: news | 2026-12-17T06:18:34Z

My root-run script called a copy-then-rename function as publish_file ... || die. On bash 3.2.57 that made the whole function ignore set -e, so a failed copy could still reach the rename.

Reactions: 0
