---
title: "vercel/next.js v16.6.0-canary.35 released"
url: "https://github.com/vercel/next.js/releases/tag/v16.6.0-canary.35"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "next.js"]
date: "2026-12-25T02:52:18Z"
metadata:
  repo: "vercel/next.js"
  version: "v16.6.0-canary.35"
---

# vercel/next.js v16.6.0-canary.35 released

> Source: github-releases | Category: changelog | 2026-12-25T02:52:18Z

## vercel/next.js — v16.6.0-canary.35

### Core Changes

- refactor(server): unify sendResponse with preset-header writeHead and deduplicate lazy Response helpers: #103811
- Run Switchyard under Go's race detector in CI: #101792
- Lint Switchyard's Go code in CI: #102266
- Fix golangci-lint findings in Switchyard's Go code: #103528
- switchyard: separate picking a handler from forwarding to route.go workers: #103806
- switchyard: give each part of the Go code its own folder: #103805
- switchyard: send route.go requests with a body directly: #102115
- switchyard: send direct route.go requests in apps with a basePath: #102114
- fix(server): fix edge-case bugs in recent server performance fast paths: #103808
- perf(server): pre-index immutable App Page .rsc and segment prefetches in router-server: #103795
- perf(app-route): combine request AsyncLocalStorage, class-based stores, and sync warm execution: #103711
- perf(server): add lazy Web Response/Request fast paths and coalesced stream delivery: #103710
- Fix Rspack React 18 builds failing on next/image's named 'use' import: #103800
- fix(server): keep promoted build seeds on the static-route fast path across restarts: #103794

### Misc Changes

- Turbopack: process the WebAssembly loader as the module: #101182
- turbo-tasks-backend: don't store empty outdated dependency sets: #103707
- docs: fix samples that break the React Hooks lint rules: #103853
- Move React 18 Turbopack tests to nightly releases and fix Webpack default React on canary: #103849
- Move default-React test-turbopack-dev and test-turbopack-production to Vercel CI: #103802
- Move test-cache-components-dev and test-cache-components-prod to Vercel CI: #103786
- [ci] Run one Turbopack dev test shard on a self-hosted ARM runner: #103747
- turbo-tasks: make State mutations atomic with persistence: #99267
- turbopack-go: map Go 1.27 diagnostics back to source files: #103778
- Skip module federation webpack-remote rendering tests on React 18: #103801
- Add public repository publishing guidance for agents: #103798

### Credits 

Huge thanks to @lukesandberg, @timneutkens, @jamiboym, @aurorascharff, @Timer, @andrewimm, and @wbinnssmith for helping!
