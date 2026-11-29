---
title: "Node can finally mask WebSocket frames without a native addon"
url: "https://dev.to/alexgeorgiev17/node-can-finally-mask-websocket-frames-without-a-native-addon-1aef"
source: "devto"
category: "news"
tags: ["devto", "webdev", "tech-article"]
date: "2026-11-29T12:47:56Z"
metadata:
  tag: "webdev"
---

# Node can finally mask WebSocket frames without a native addon

> Source: devto | Category: news | 2026-11-29T12:47:56Z

Node 26.12 added http.websocketMask() and websocketUnmask(), and ws quietly adopted them weeks later. I measured the builtin against ws's old JS fallback: up to 50x faster at realistic frame sizes, slower below about 32 bytes, with its own documented refusals.

Reactions: 5
