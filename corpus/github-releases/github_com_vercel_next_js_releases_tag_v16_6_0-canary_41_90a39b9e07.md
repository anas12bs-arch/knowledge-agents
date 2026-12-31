---
title: "vercel/next.js v16.6.0-canary.41 released"
url: "https://github.com/vercel/next.js/releases/tag/v16.6.0-canary.41"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "next.js"]
date: "2026-12-30T23:59:17Z"
metadata:
  repo: "vercel/next.js"
  version: "v16.6.0-canary.41"
---

# vercel/next.js v16.6.0-canary.41 released

> Source: github-releases | Category: changelog | 2026-12-30T23:59:17Z

## vercel/next.js — v16.6.0-canary.41

### Core Changes

- perf(next): optimize HTML streaming pipeline, inline Flight escaper, and pipeToNodeResponse: #103969
- perf(server): skip compression on static 304 responses and streamline router-server static dispatch: #104028
- perf(client): lazy-load server-action-reducer on ACTION_SERVER_ACTION: #104008
- perf(server): defer compression on small App Routes and optimize static App Route dispatch: #104015
- perf(client): use named React imports in App Router client runtime: #104007

### Misc Changes

- Turbopack: don't block the module graph on Google font file downloads: #104029
- Turbopack: trace the server NFTs while chunking endpoints: #104030
- test: temporarily skip e2e tests to unblock CI: #104018
- chore(ci): revoke Turborepo cache tokens after jobs: #104013

### Credits 

Huge thanks to @lukesandberg, @timneutkens, and @andresriancho for helping!
