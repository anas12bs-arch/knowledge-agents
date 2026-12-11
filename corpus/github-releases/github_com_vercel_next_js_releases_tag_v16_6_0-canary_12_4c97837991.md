---
title: "vercel/next.js v16.6.0-canary.12 released"
url: "https://github.com/vercel/next.js/releases/tag/v16.6.0-canary.12"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "next.js"]
date: "2026-12-11T03:05:34Z"
metadata:
  repo: "vercel/next.js"
  version: "v16.6.0-canary.12"
---

# vercel/next.js v16.6.0-canary.12 released

> Source: github-releases | Category: changelog | 2026-12-11T03:05:34Z

## vercel/next.js — v16.6.0-canary.12

### Core Changes

- Use auto as default Turbopack plugin runtime strategy: #103150
- Clarify ESLint guidance for Route Handlers that redirect off-site: #103171
- Give Instant Insights entries their own request ID: #102274
- Rename internal Open Graph image metadata field: #103176
- Remove experimental.collapseAdapterRoutes flag: #102797
- fix(standalone): do not copy *.nft.json trace files into standalone output: #102507
- Support opengraph-video file convention in metadata api: #101761
- Fix Turbopack worker thread Node.js version checks: #103144

### Misc Changes

- turbopack: talk to Node.js child processes over stdin instead of loopback TCP: #103155
- docs: clarify when the create task dialog resets its form: #103191
- turbopack: use plain_function for chunk item and resolve plugin trait accessors: #103190
- turbopack: make AssetContext::resolve_asset a plain function instead of a task: #103179
- turbo-tasks: add #[turbo_tasks::plain_function] for trait methods that run in the caller's task: #103188
- docs: drop deprecated baseUrl from module path alias examples: #103177
- Defer Turbopack source transforms until content reads: #103086
- turbo-tasks: schedule invalidated tasks after propagating their dirty state: #103106
- chore(docs): update `htmlLimitedBots` documentation: #103080
- docs: explain Suspense fallbacks around static content: #103084
- [turbopack] Fix standalone turbopack-core builds: #103149

### Credits 

Huge thanks to @lukesandberg, @aurorascharff, @wbinnssmith, @mischnic, @Stanzilla, @icyJoseph, @huozhi, @sokra, and @styfle for helping!
