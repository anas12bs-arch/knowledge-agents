---
title: "vercel/next.js v16.6.0-canary.23 released"
url: "https://github.com/vercel/next.js/releases/tag/v16.6.0-canary.23"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "next.js"]
date: "2026-12-17T06:19:11Z"
metadata:
  repo: "vercel/next.js"
  version: "v16.6.0-canary.23"
---

# vercel/next.js v16.6.0-canary.23 released

> Source: github-releases | Category: changelog | 2026-12-17T06:19:11Z

## vercel/next.js — v16.6.0-canary.23

### Core Changes

- Make @next/mcp public again and re-enable its deploy tests: #102467
- Don't publish a Turbopack dev route removed while compiling: #103325
- Ignore HMR changes and cleanup from replaced Turbopack change subscriptions: #103323
- Don't run after() callbacks from dev background validation renders: #103440
- Use Oxlint for repository JavaScript and TypeScript, keeping ESLint for MDX: #103427

### Misc Changes

- Use TypeScript 7 in create-next-app unless ESLint is enabled: #103445
- Bump to swc 87: #103436
- evals: Accept the existing shop frame while product details load: #103444
- CI: reuse the pnpm store path lookup: #103441
- Turbopack: convert worker snapshot tests to execution tests: #103437
- Reuse the shared Next.js install for matching test fixtures: #103398
- Expect native Go repeated-query tests to pass on Vercel: #103419

### Credits 

Huge thanks to @sokra, @kassens, @jimmyhmiller, @mischnic, @aurorascharff, @timneutkens, and @lukesandberg for helping!
