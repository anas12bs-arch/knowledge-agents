---
title: "I Rebuilt JsonSerializerOptions on Every Call to See If It Still Hurt"
url: "https://dev.to/ssukhpinder/i-rebuilt-jsonserializeroptions-on-every-call-to-see-if-it-still-hurt-706"
source: "devto"
category: "news"
tags: ["devto", "programming", "tech-article"]
date: "2026-12-21T09:45:54Z"
metadata:
  tag: "programming"
---

# I Rebuilt JsonSerializerOptions on Every Call to See If It Still Hurt

> Source: devto | Category: news | 2026-12-21T09:45:54Z

The folklore says newing up a JsonSerializerOptions per call is 100x slower. I measured it on .NET 10, and the real cost was hiding somewhere I wasn't looking.

Reactions: 0
