---
title: "vercel/next.js v16.6.0-canary.26 released"
url: "https://github.com/vercel/next.js/releases/tag/v16.6.0-canary.26"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "next.js"]
date: "2026-12-19T01:19:29Z"
metadata:
  repo: "vercel/next.js"
  version: "v16.6.0-canary.26"
---

# vercel/next.js v16.6.0-canary.26 released

> Source: github-releases | Category: changelog | 2026-12-19T01:19:29Z

## vercel/next.js — v16.6.0-canary.26

### Core Changes

- Move precompiled, test-unit, and native-ts config tests to Vercel CI: #103591
- Isolate Go test inputs and synchronize flaky Turbopack tests: #103560
- Move lint jobs and typechecking to Vercel CI: #103565
- dev: log wall-clock timestamps in the development log file: #103569
- Fix custom 500 adapter output in compile mode: #103575
- Use the project’s package manager for agent feedback: #103567
- Set up Vercel CI: #103433
- Skip the importModule asset conflict test in Webpack dev: #103526

### Example Changes

- docs: register Testing Library cleanup in Vitest guide setup: #103568

### Misc Changes

- turbopack: create fewer cells per ecmascript analysis: #103542
- skills(next-bundle-optimizer): use clearer report wording and remove sandbox escape guidance: #103595
- CI: limit Go build parallelism in concurrent Turbopack test jobs: #103593
- Turbopack: read the environment once for replacing well-known values: #103316
- turbopack: warn when debug-only env overrides are set: #103533
- docs: update usePathname rewrite example to avoid set-state-in-effect: #103573
- docs: use native resolve.tsconfigPaths in Vitest guide: #103570
- Identify webpack test failures in canary Slack alerts: #103552
- Remove redundant Tailwind CSS rename: #103559
- turbopack: add the chunk groups of a chunk group content to its availability in one task: #103524
- Turbopack: treat TextDecoder and TextEncoder as pure constructors: #103538
- turbopack: remove TURBOPACK_TEMP_DISABLE_DUPLICATE_MODULES_CHECK env var: #103532
- Pin @vercel/og in the image-generation test to avoid minimumReleaseAge install failures: #103537
- Turbopack: document and test namespace member calls losing `this` with scope hoisting: #102813

### Credits 

Huge thanks to @lukesandberg, @wbinnssmith, @timneutkens, @jimmyhmiller, @aurorascharff, and @mischnic for helping!
