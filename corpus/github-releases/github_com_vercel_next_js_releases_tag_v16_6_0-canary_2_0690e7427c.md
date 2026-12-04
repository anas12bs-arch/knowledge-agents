---
title: "vercel/next.js v16.6.0-canary.2 released"
url: "https://github.com/vercel/next.js/releases/tag/v16.6.0-canary.2"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "next.js"]
date: "2026-12-04T08:59:07Z"
metadata:
  repo: "vercel/next.js"
  version: "v16.6.0-canary.2"
---

# vercel/next.js v16.6.0-canary.2 released

> Source: github-releases | Category: changelog | 2026-12-04T08:59:07Z

## vercel/next.js — v16.6.0-canary.2

### Core Changes

- dev: skip source map URLs for server-side React fake functions: #101522
- docs: add file uploads and file serving to backend-for-frontend guide: #100362
- Ship the bundled docs as Markdown, not the website's MDX: #102509
- Let Go route Vary override Proxy's Vary: #102603
- fix(dev): serialize route watcher scans: #102735

### Misc Changes

- docs: explain case-insensitive source matching: #102779
- Keep Node.js assets out of Go proxy adapter output: #102806
- Use emitted source map URLs in the dev validation worker: #102762
- Run Go route and proxy tests on Vercel deployments: #102602
- Turbopack: pass source maps between webpack loader rules: #101159
- docs: note that useOffline treats browser-blocked requests as offline: #102741
- Experiment: surface forwarded browser warnings in development: #102785
- Add getOptions full support for webpack loaders: #100541
- Remove the generator lookup from Next.js agent rules: #102780
- turbo-tasks-fs: retry on EMFILE/ENFILE (too many open files): #101799
- Turbopack: rewrite CSS url() matched by a `type: 'asset'` rule: #102635
- turbo-tasks-backend: inflate large dependency sets before invalidation lookups: #102306
- next-core: read tsconfig compiler options through one typed projection: #100981
- test: poll failed deploy build logs until the build failure is reported: #102718
- Turbopack: rewrite url() references inside CSS image-set(): #102636
- docs: clarify that cross-deploy reuse applies to every use cache function: #102754
- docs: describe use cache keys and persistence across deploys in 16.5: #102726
- docs: recommend plain anchors for Route Handlers and downloads: #102390

### Credits 

Huge thanks to @aurorascharff, @timneutkens, @lukesandberg, @sokra, @deveshasawa28, @jimmyhmiller, and @icyJoseph for helping!
