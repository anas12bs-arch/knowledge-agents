---
title: "vercel/next.js v16.6.0-canary.10 released"
url: "https://github.com/vercel/next.js/releases/tag/v16.6.0-canary.10"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "next.js"]
date: "2026-12-09T06:54:49Z"
metadata:
  repo: "vercel/next.js"
  version: "v16.6.0-canary.10"
---

# vercel/next.js v16.6.0-canary.10 released

> Source: github-releases | Category: changelog | 2026-12-09T06:54:49Z

## vercel/next.js — v16.6.0-canary.10

### Core Changes

- replace immediate queue with intrusive linked list: #103064
- Omit sourcesContent from next-server runtime bundle source maps: #103079
- Remove test-only HMR socket-close logs from dev hot reloaders: #103009
- Don't drop server component changes made while there are compilation errors (Turbopack dev): #102852
- Reload a stylesheet that was removed and added again while HMR updates were held (Turbopack dev): #102854
- Name the third-party package in sync IO prerender errors: #102471
- fix(next/image): Don't use minimumCacheTTL for a failed image revalidation: #102999
- Clarify the unrendered segment diagnostic: #102986
- Report segments hidden by browser-only rendering: #102983
- Document PrerenderManifestRuntime fields: #102704
- Turbopack cache seeding: only seed genuine git linked worktrees: #102882

### Misc Changes

- turbo-tasks-backend: encode task id edge sets as sorted LEB128 gaps: #103034
- Turbopack: scope-hoist ESM module fragments: #102849
- test(turbo-tasks): make test_waiting_tasks deterministic: #103066
- Add Storm shared snapshot workflow and switch to bin CLI + storm-sdk: #103021
- Turbopack: fold typeof constants to eliminate dead imports: #99282
- docs: recommend io() for random values and timestamps in Caching guide: #103061
- Route agent-generated bug reports to Next.js agent feedback: #102951
- Turbopack: treat throw statements as early exits during analysis: #101052
- Bump to swc 86: #103045
- test: avoid version collision in agentic-upgrade-prompts test: #103031

### Credits 

Huge thanks to @lukesandberg, @lubieowoce, @sokra, @jimmyhmiller, @mischnic, @aurorascharff, @schrockn, @icyJoseph, @33modeling, and @timneutkens for helping!
