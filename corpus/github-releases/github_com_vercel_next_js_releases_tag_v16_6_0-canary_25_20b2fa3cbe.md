---
title: "vercel/next.js v16.6.0-canary.25 released"
url: "https://github.com/vercel/next.js/releases/tag/v16.6.0-canary.25"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "next.js"]
date: "2026-12-18T07:04:34Z"
metadata:
  repo: "vercel/next.js"
  version: "v16.6.0-canary.25"
---

# vercel/next.js v16.6.0-canary.25 released

> Source: github-releases | Category: changelog | 2026-12-18T07:04:34Z

## vercel/next.js — v16.6.0-canary.25

### Core Changes

- Link Turbopack migration guide from webpack config error: #103516
- Strip query strings from webpack asset paths in NFT traces: #103515
- Add deprecation warning when using webpack bundler: #103499
- Cache Next.js release code, docs and DevTools independently: #103356
- fix(next-codemod): keep compatible eslint during upgrade: #103496
- Invalidate the next-swc native cache when Docker build inputs change: #103471
- Use an array for LoaderTree parallel routes: #103192

### Misc Changes

- turbopack: shrink CodeGen from 64 to 32 bytes: #103525
- Turbopack: keep a CSS Modules class named `__proto__` in the default object: #103518
- Run webpack tests on canary and opt in with the Webpack PR label: #103514
- Turbopack: preserve queries and fragments across folder, main, and exports resolution: #103320
- Temporarily skip webpack-loader-emit-file under webpack: #103511
- Remove @vercel/devlow-bench package and devlow CI jobs: #103501
- Update agent instructions to use Storm when available: #103465
- CI: Reuse canary-seeded Rust incremental state in Linux ARM64 PR builds: #103357
- Create a draft GitHub release for stable releases: #103492
- Honor pageExtensions priority for app special files: #101117
- docs: describe route preservation as a heuristic instead of a 3-route limit: #103486
- docs: clarify Route Handler request body limits: #103494
- [test] Remove references to retired Next.js settings: #103400
- Turbopack: emit RSC chunks for client reference proxies: #103127
- Turbopack: sort the items of a batch group by ident: #103111
- docs: fix --debug-build-paths guidance in error pages and clarify file paths: #103490
- Turbopack: flatten transitive CSS Modules composes: #101156
- Turbopack: report the async module of a module fragment: #103468
- turbopack: cache merge candidate chunk group counts: #103469
- turbopack: key chunk group availability and module batches by chunk group identity: #102850

### Credits 

Huge thanks to @lukesandberg, @timneutkens, @jimmyhmiller, @aurorascharff, @sokra, @mischnic, and @icyJoseph for helping!
