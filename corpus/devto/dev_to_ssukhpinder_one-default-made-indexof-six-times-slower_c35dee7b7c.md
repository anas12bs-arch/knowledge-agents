---
title: "One Default Made IndexOf Six Times Slower"
url: "https://dev.to/ssukhpinder/one-default-made-indexof-six-times-slower-7jf"
source: "devto"
category: "news"
tags: ["devto", "programming", "tech-article"]
date: "2026-12-11T19:19:04Z"
metadata:
  tag: "programming"
---

# One Default Made IndexOf Six Times Slower

> Source: devto | Category: news | 2026-12-11T19:19:04Z

string.IndexOf(string) uses the current culture by default while Contains uses ordinal. For an ASCII substring search that never needed linguistic rules, that default did 6-7x the work.

Reactions: 0
