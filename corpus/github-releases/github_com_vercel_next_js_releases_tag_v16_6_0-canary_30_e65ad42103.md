---
title: "vercel/next.js v16.6.0-canary.30 released"
url: "https://github.com/vercel/next.js/releases/tag/v16.6.0-canary.30"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "next.js"]
date: "2026-12-22T21:01:03Z"
metadata:
  repo: "vercel/next.js"
  version: "v16.6.0-canary.30"
---

# vercel/next.js v16.6.0-canary.30 released

> Source: github-releases | Category: changelog | 2026-12-22T21:01:03Z

## vercel/next.js — v16.6.0-canary.30

### Core Changes

- Spawn static workers through a fork server with Turbopack: #101586

### Misc Changes

- Turbopack: skip RSC proxies already loaded by the RSC entry before deriving their chunk groups: #103674
- Turbopack: resolve next/dynamic client metadata in the client context: #103571
- Split long-running Next.js test suites for file-level parallelism: #103355
- Replace arbitrary waitFor() calls with deterministic checks across test suites: #103637
- review: disallow e2e GC tests in test-public-behavior: #103655
- Move test-firefox-safari and test-switchyard-prod to Vercel CI: #103598
- docs: show where to await params for ISR with Cache Components: #102939
- docs(cache-handler): note that the handler class is constructed once per request: #99637
- Disable native cross-language LTO on macOS to fix canary builds: #103693
- test: fix incorrect onMiss deploy cache assumptions: #103696

### Credits 

Huge thanks to @sokra, @timneutkens, @aurorascharff, @leejpsd, @andrewimm, and @lubieowoce for helping!
