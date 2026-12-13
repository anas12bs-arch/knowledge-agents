---
title: "640 MB of Logs I Never Printed"
url: "https://dev.to/ssukhpinder/640-mb-of-logs-i-never-printed-46m3"
source: "devto"
category: "news"
tags: ["devto", "programming", "tech-article"]
date: "2026-12-13T15:28:40Z"
metadata:
  tag: "programming"
---

# 640 MB of Logs I Never Printed

> Source: devto | Category: news | 2026-12-13T15:28:40Z

In prod our Debug level is off, yet a plain LogDebug call in a hot loop still boxes its arguments into an array on every call. I measured 640 MB of garbage for five million messages that were never printed, and what the [LoggerMessage] source generator does about it.

Reactions: 1
