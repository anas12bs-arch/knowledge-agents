---
title: "vercel/next.js v16.6.0-canary.33 released"
url: "https://github.com/vercel/next.js/releases/tag/v16.6.0-canary.33"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "next.js"]
date: "2026-12-23T20:04:39Z"
metadata:
  repo: "vercel/next.js"
  version: "v16.6.0-canary.33"
---

# vercel/next.js v16.6.0-canary.33 released

> Source: github-releases | Category: changelog | 2026-12-23T20:04:39Z

## vercel/next.js — v16.6.0-canary.33

### Core Changes

- Isolate config loading for Request Insights server discovery: #103764
- Turbopack: add Module Federation remote consumption: #97625
- test: fix remaining flaky PR test suites: #103772
- perf(server): memoize RouteModule.prepare lookups, avoid empty rewrite clones, and lazy-init AfterContext: #103639
- Reuse filesystem route matches and share static response delivery in next start: #103760
- Speed up Vercel CI tests, tighten cache inputs, and fix passedTestKey: #103729
- Remove unused precompiled dependencies: #103732
- Fix nx-handling: pass distDir in router-server App Route fast path: #103759
- Don't claim fork-server worker kills when sending the signal failed: #103777
- Resolve installed SWC WASM package before downloading: #103752
- fix(typescript): stop inserting deprecated esModuleInterop on TypeScript 7+: #103761

### Misc Changes

- turbopack-node: make operations overlap in the process pool test: #103783
- Clarify localDev access in the MCP package quick start: #103589
- test: drop route-cache file checks for build-time routes served by the static route index: #103779
- ci: retry canary runs cancelled by a job timeout: #100059

### Credits 

Huge thanks to @wbinnssmith, @sokra, @timneutkens, @Timer, @aurorascharff, @devjiwonchoi, @andrewimm, and @lukesandberg for helping!
