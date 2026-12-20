---
title: "vercel/next.js v16.6.0-canary.27 released"
url: "https://github.com/vercel/next.js/releases/tag/v16.6.0-canary.27"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "next.js"]
date: "2026-12-20T01:32:20Z"
metadata:
  repo: "vercel/next.js"
  version: "v16.6.0-canary.27"
---

# vercel/next.js v16.6.0-canary.27 released

> Source: github-releases | Category: changelog | 2026-12-20T01:32:20Z

## vercel/next.js — v16.6.0-canary.27

### Core Changes

- Remove legacy git-clone tests from agents-md-e2e.test.js: #103626
- Fix concurrent read-modify-write race in DevTools config middleware: #103623
- Use fake timers in adaptive export crash-recovery unit tests: #103625
- Lower the default image pixel limit to 8,192 x 8,192 and use a quarter of it for AVIF: #103602
- fix(next/image): reduce chance of image optimizer cache keys collisions: #103600

### Misc Changes

- Move Rust and Turbopack CI jobs to Vercel CI: #103620
- Fix keep-alive socket, live fetch, and navigation flakes in test suites: #103628
- Use our static analaysis about binding liveness to optimize re-exports too: #98898
- Optimize constant ESM import bindings: #98603
- Turbopack: keep all imports of modules with a direct eval in unused import removal: #103596
- Turbopack: attribute local bindings read by call-free declarations in unused import removal: #103547
- Turbopack: track unused imports through non-function top-level declarations: #103546
- Turbopack: don't treat export specifiers as top-level uses in unused import removal: #103545
- Turbopack: add execution tests for unused import removal of non-function declarations: #103544

### Credits 

Huge thanks to @timneutkens, @bgw, @lukesandberg, and @styfle for helping!
