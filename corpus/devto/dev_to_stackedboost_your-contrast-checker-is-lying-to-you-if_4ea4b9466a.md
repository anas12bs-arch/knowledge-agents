---
title: "Your contrast checker is lying to you if it parses colours with a regex"
url: "https://dev.to/stackedboost/your-contrast-checker-is-lying-to-you-if-it-parses-colours-with-a-regex-2f1a"
source: "devto"
category: "news"
tags: ["devto", "javascript", "tech-article"]
date: "2026-12-01T00:28:46Z"
metadata:
  tag: "javascript"
---

# Your contrast checker is lying to you if it parses colours with a regex

> Source: devto | Category: news | 2026-12-01T00:28:46Z

I wrote a WCAG contrast auditor, it found nine failures, and most of them were not real. The bug was mine: oklch() parsed as rgb() produces confident nonsense.

Reactions: 1
