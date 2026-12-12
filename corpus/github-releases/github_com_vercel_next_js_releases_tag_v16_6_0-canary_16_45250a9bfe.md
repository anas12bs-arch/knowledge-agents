---
title: "vercel/next.js v16.6.0-canary.16 released"
url: "https://github.com/vercel/next.js/releases/tag/v16.6.0-canary.16"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "next.js"]
date: "2026-12-12T10:10:46Z"
metadata:
  repo: "vercel/next.js"
  version: "v16.6.0-canary.16"
---

# vercel/next.js v16.6.0-canary.16 released

> Source: github-releases | Category: changelog | 2026-12-12T10:10:46Z

## vercel/next.js — v16.6.0-canary.16

### Core Changes

- fix: default permanentRedirect to push in Server Actions: #103209
- Refresh Pages Router data when a change arrives during navigation: #103077
- Handle Pages Router HMR changes announced before hydration: #103078
- Per-route prerender-manifest.json: #102670

### Misc Changes

- Turbopack: don't emit raw worker source files from SSR builds: #103072
- Turbopack: narrow static namespace accesses in module fragments: #103118
- test: stop Playwright traces on the shared context: #101751
- docs: point staleTimes readers to stable Cache Components alternative: #103228
- Turbopack: fix canary build after ChunkItem::ty became a plain function: #103225
- Turbopack: create worker loaders late so self-spawning workers don't deadlock: #97956

### Credits 

Huge thanks to @jimmyhmiller, @icyJoseph, @sokra, @mischnic, and @aurorascharff for helping!
