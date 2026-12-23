---
title: "vercel/next.js v16.6.0-canary.31 released"
url: "https://github.com/vercel/next.js/releases/tag/v16.6.0-canary.31"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "next.js"]
date: "2026-12-23T00:58:46Z"
metadata:
  repo: "vercel/next.js"
  version: "v16.6.0-canary.31"
---

# vercel/next.js v16.6.0-canary.31 released

> Source: github-releases | Category: changelog | 2026-12-23T00:58:46Z

## vercel/next.js — v16.6.0-canary.31

### Core Changes

- Clarify prerender debug hints for intercepted routes: #103751
- perf(server): optimize dynamic route matching, path decoding, and query param normalization: #103709
- Trace dev compilation in both bundlers and flush traces while running: #103455
- Record OpenTelemetry SDK spans in Request Insights and preserve dev validation traces: #102424
- Share a sink-neutral Span with Request Insights: #102322
- Document fixes for reads that suspend inside a Suspense fallback: #103736
- Turbopack: don't repeat every route's chunk list in the Pages Router _buildManifest.js: #103697
- Turbopack: don't emit empty client middleware manifest in Pages Router builds: #103687
- perf(app-route): avoid redundant allocations, ALS frames, and ResponseCache bypass on dynamic requests: #103638

### Misc Changes

- docs: cross-link URL state and pending feedback guidance from navigation references: #103750
- CI: download pinned vercel/sccache directly and harden Datadog CI: #103627
- ci: make webpack and non-adapter deploy tests opt-in on manual runs: #103725
- docs: prevent auth redirects from looping after session revocation: #103582

### Credits 

Huge thanks to @aurorascharff, @timneutkens, @wbinnssmith, @sokra, and @icyJoseph for helping!
