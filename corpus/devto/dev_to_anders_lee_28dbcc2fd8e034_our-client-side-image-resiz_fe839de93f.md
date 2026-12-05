---
title: "Our client-side image resizer had a silent HEIC fallback, and Playwright caught it alongside a hidden mobile CTA"
url: "https://dev.to/anders_lee_28dbcc2fd8e034/our-client-side-image-resizer-had-a-silent-heic-fallback-and-playwright-caught-it-alongside-a-2345"
source: "devto"
category: "news"
tags: ["devto", "javascript", "tech-article"]
date: "2026-12-05T16:33:18Z"
metadata:
  tag: "javascript"
---

# Our client-side image resizer had a silent HEIC fallback, and Playwright caught it alongside a hidden mobile CTA

> Source: devto | Category: news | 2026-12-05T16:33:18Z

A real-input Playwright test on our photo-upload web app caught two bugs that HTTP-200 smoke checks missed: createImageBitmap silently passing raw HEIC files to the server, and a mobile hero CTA sitting at y=1268 px.

Reactions: 0
