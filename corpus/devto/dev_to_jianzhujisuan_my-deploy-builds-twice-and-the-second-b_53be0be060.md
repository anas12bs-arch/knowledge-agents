---
title: "My deploy builds twice, and the second build wipes the list of pages to announce"
url: "https://dev.to/jianzhujisuan/my-deploy-builds-twice-and-the-second-build-wipes-the-list-of-pages-to-announce-4e2l"
source: "devto"
category: "news"
tags: ["devto", "python", "tech-article"]
date: "2026-12-13T02:01:51Z"
metadata:
  tag: "python"
---

# My deploy builds twice, and the second build wipes the list of pages to announce

> Source: devto | Category: news | 2026-12-13T02:01:51Z

Twelve consecutive builds, five of them no-ops, 3,703 reported page changes and 35 real ones. The change list was a work queue written by the same function that produced the artifact — so the rebuild erased it before the notifier ever read it. The union fix, and the ten-line test that would have caught it.

Reactions: 1
