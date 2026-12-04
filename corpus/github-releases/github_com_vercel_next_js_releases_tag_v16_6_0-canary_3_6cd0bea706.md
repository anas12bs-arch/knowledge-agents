---
title: "vercel/next.js v16.6.0-canary.3 released"
url: "https://github.com/vercel/next.js/releases/tag/v16.6.0-canary.3"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "next.js"]
date: "2026-12-04T17:37:10Z"
metadata:
  repo: "vercel/next.js"
  version: "v16.6.0-canary.3"
---

# vercel/next.js v16.6.0-canary.3 released

> Source: github-releases | Category: changelog | 2026-12-04T17:37:10Z

## vercel/next.js — v16.6.0-canary.3

### Core Changes

- Fix Go module verification for the bundled Next.js SDK: #102830

### Misc Changes

- Split slowest e2e and dev tests across shards: #102832
- test: cover SSR-logged Server Component errors with fake frames: #102470
- Turbopack: tree-shake dependencies of unused local export-list exports: #102776
- Turbopack: tree-shake imports re-exported through local export lists: #102777
- docs: fix stale create-next-app flags and use cache timeout details: #102745
- docs: fill reference gaps for 16.5 changes: #102744
- docs: document adapter getCapabilities and Go proxy output: #102743
- docs: fix broken React issue link in the hydration error page: #102794
- docs: correct Turbopack loader API, magic comment, and ignoreIssue details: #102793
- turbo-tasks: fix clone_resolve_functor_impl signature after CachedTaskType change: #102818
- turbo-tasks: skip async argument resolution for Vc-free inputs: #102810
- turbo-tasks: store CachedTaskType and its argument in one allocation: #101366
- turbo-tasks: compare TraitMethod by trait type and index instead of address: #102812

### Credits 

Huge thanks to @timneutkens, @sokra, @mischnic, @icyJoseph, and @lukesandberg for helping!
