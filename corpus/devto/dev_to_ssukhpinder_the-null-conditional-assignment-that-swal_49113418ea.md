---
title: "The Null-Conditional Assignment That Swallowed My Side Effect"
url: "https://dev.to/ssukhpinder/the-null-conditional-assignment-that-swallowed-my-side-effect-2gg2"
source: "devto"
category: "news"
tags: ["devto", "programming", "tech-article"]
date: "2026-12-11T19:19:04Z"
metadata:
  tag: "programming"
---

# The Null-Conditional Assignment That Swallowed My Side Effect

> Source: devto | Category: news | 2026-12-11T19:19:04Z

C# 14 lets you write target?.Member = value. When the target is null the assignment short-circuits and the right-hand side never runs, which silently skips any side effect sitting there.

Reactions: 1
