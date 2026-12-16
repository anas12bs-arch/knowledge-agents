---
title: "vercel/next.js v16.6.0-canary.21 released"
url: "https://github.com/vercel/next.js/releases/tag/v16.6.0-canary.21"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "next.js"]
date: "2026-12-16T07:54:48Z"
metadata:
  repo: "vercel/next.js"
  version: "v16.6.0-canary.21"
---

# vercel/next.js v16.6.0-canary.21 released

> Source: github-releases | Category: changelog | 2026-12-16T07:54:48Z

## vercel/next.js — v16.6.0-canary.21

### Core Changes

- Stop invalidating all Turbo tasks on next, @next/mcp, and @next/third-parties edits: #103403
- Cache Next.js release code, bundled docs, and DevTools independently: #103404
- Use Rspack native extractSourceMap instead of source-map-loader: #103402
- fix(next/image): Validate PNG chunks before resizing with Sharp: #103395
- fix(next/image): Limit PNG input dimensions before resizing with Sharp: #103394
- fix(next/image): Sanitize EXIF before passing to Sharp: #103393
- fix(next/image): Bypass TIFF image optimization: #103392
- fix(segment-cache): keep prefetch requests on the current origin: #103391
- fix(server): cancel response bodies for HEAD requests: #103390
- Default `ImageResponse` to `resvg` instead of `sharp`: #103389
- Reject a distDir that overlaps a served static root: #103388
- Test every value of a repeated query key in Proxy matchers: #103387
- Fix platform header leak in Server Action redirect chains: #103386
- Add a pathname fallback to App Router route announcements: #103379
- Trim per-route prerender manifests with the minimalModeOnly adapter capability: #102981
- Explain the removal of next lint: #103370
- Default experimental.reportSystemEnvInlining to "warn": #102587

### Misc Changes

- test: use toContainEqual for static-route validation matcher: #103410
- Classify namespace member accesses and analyze this-usage of exports: #99717
- Turbopack: skip serializing interning task cells: #103251
- Turbopack: track cached CommonJS loader build dependencies: #103401
- test: wait for ensure-static redbox errors: #103383
- Turbopack: Only use bundled root certs when the Linux system store is empty: #103396
- chore: Upgrade rustls-webpki: #103385
- Stabilize Turbopack production tests under parallel load: #103309
- Measure inline constants by rendered size: #98369
- docs: document missing next dev options for source maps and Fast Refresh: #103372
- CI: skip empty changed-test shards and pair native TypeScript config modes: #103305
- Run 10 Turbopack production test files in parallel per CI shard: #103302
- test: Refactor env-var-info test fixtures: #102356

### Credits 

Huge thanks to @lukesandberg, @timneutkens, @jimmyhmiller, @jamiboym, @aurorascharff, @mischnic, @sokra, and @mohitkale for helping!
