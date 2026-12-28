---
title: "vercel/next.js v16.6.0-canary.38 released"
url: "https://github.com/vercel/next.js/releases/tag/v16.6.0-canary.38"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "next.js"]
date: "2026-12-28T02:30:48Z"
metadata:
  repo: "vercel/next.js"
  version: "v16.6.0-canary.38"
---

# vercel/next.js v16.6.0-canary.38 released

> Source: github-releases | Category: changelog | 2026-12-28T02:30:48Z

## vercel/next.js — v16.6.0-canary.38

### Core Changes

- Warn in Turbopack when root app/not-found is defined without a root layout: #103886
- fix(next-codemod): write Yarn resolutions to workspace root package.json: #103891
- Set cwd and NODE_ENV and fall back safely when next upgrade loads next.config: #103888
- fix(next-codemod): report clear error when react is aliased via npm:: #103890
- fix(next-codemod): avoid false warning after ESLint flat-config migration: #103892
- UTF-8 encode non-Latin-1 segments before btoa in segment-value-encoding: #103889
- Check Yarn major version in getNpxCommand to avoid invalid yarn dlx on Yarn 1: #103887
- perf(server): eliminate per-request ALS, path, Vary, revalidation, and tracing overheads on App Routes: #103899
- perf(next): remove dead weight from published next package (-28.5 MiB): #103904

### Misc Changes

- docs: clarify shared element morphs with Partial Prefetching: #103947
- CI: speed up Vercel CI and Windows unit tests (88x16 shards, fast switchyard/firefox-safari, 32c bootstrap): #103936
- test: update webpack --debug-prerender snapshots for client hook abort reasons: #103922
- CI: cache Chromium test toolchains in Turbo and use EC2 apt mirror: #103921

### Credits 

Huge thanks to @timneutkens and @aurorascharff for helping!
