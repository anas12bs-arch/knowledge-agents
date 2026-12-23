---
title: "The 30 seconds Compose made me wait for an already-fine container"
url: "https://dev.to/alexgeorgiev17/the-30-seconds-compose-made-me-wait-for-an-already-fine-container-42e3"
source: "devto"
category: "news"
tags: ["devto", "programming", "tech-article"]
date: "2026-12-23T14:22:33Z"
metadata:
  tag: "programming"
---

# The 30 seconds Compose made me wait for an already-fine container

> Source: devto | Category: news | 2026-12-23T14:22:33Z

Adding a healthcheck to gate a Compose depends_on added a flat 30 seconds to my app's startup, even though the dependency passed on its first try. Setting the interval to 1 second cut that to about 2.4 seconds.

Reactions: 14
