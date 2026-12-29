---
title: "vercel/next.js v16.6.0-canary.39 released"
url: "https://github.com/vercel/next.js/releases/tag/v16.6.0-canary.39"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "next.js"]
date: "2026-12-29T03:18:31Z"
metadata:
  repo: "vercel/next.js"
  version: "v16.6.0-canary.39"
---

# vercel/next.js v16.6.0-canary.39 released

> Source: github-releases | Category: changelog | 2026-12-29T03:18:31Z

## vercel/next.js — v16.6.0-canary.39

### Core Changes

- Allow ESM default re-exports in middleware/proxy export validation: #103882
- fix(next-codemod): skip JS files in types-react-codemod and warn on client imports in proxy: #103893
- Skip colocated test and mock files in Pages Router validator typegen: #103884
- Do not inject strictNullChecks when tsconfig explicitly sets strict: false: #103885
- test: fix remaining PR CI flaky tests: #103897
- Allow supportsResponseStreaming and additional config options in ApiRouteConfig: #103883

### Misc Changes

- CI: temporarily reduce Vercel CI Chromium shards from 88 to 37: #103965
- test: pause Playwright clock in segment-cache-revalidation and settle router-act: #103958
- docs: clarify Vitest runtime boundary and link E2E guidance: #103954

### Credits 

Huge thanks to @timneutkens and @aurorascharff for helping!
