---
title: "Switching a Node script to ES modules cost more than I expected"
url: "https://dev.to/alexgeorgiev17/switching-a-node-script-to-es-modules-cost-more-than-i-expected-358c"
source: "devto"
category: "news"
tags: ["devto", "javascript", "tech-article"]
date: "2026-12-11T19:19:06Z"
metadata:
  tag: "javascript"
---

# Switching a Node script to ES modules cost more than I expected

> Source: devto | Category: news | 2026-12-11T19:19:06Z

I converted a small Node app from CommonJS to ES modules and measured startup time rise from about 32ms to 52ms, plus 4.4MB more resident memory, before finding the four places the conversion genuinely broke something.

Reactions: 10
