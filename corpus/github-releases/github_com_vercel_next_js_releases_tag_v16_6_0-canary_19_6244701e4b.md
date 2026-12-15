---
title: "vercel/next.js v16.6.0-canary.19 released"
url: "https://github.com/vercel/next.js/releases/tag/v16.6.0-canary.19"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "next.js"]
date: "2026-12-15T17:02:10Z"
metadata:
  repo: "vercel/next.js"
  version: "v16.6.0-canary.19"
---

# vercel/next.js v16.6.0-canary.19 released

> Source: github-releases | Category: changelog | 2026-12-15T17:02:10Z

## vercel/next.js — v16.6.0-canary.19

### Core Changes

- Use TypeScript 7 for workspace builds and type checks: #103313
- Remove the Prettier fallback and format the repository with oxfmt: #103310
- Turbopack: hand worker threads to the request that created them: #103030
- [mcp] get_errors: also return build and server errors without a browser: #102897
- Run Next.js declaration emit, runtime bundling and docs conversion concurrently: #103311
- Publish Switchyard binaries in @next/swc-* packages: #103287
- Parse the cookies of a NextRequest when they are first read (-7.7% route handler CPU with 12 cookies): #101456
- [perf] Defer unused config diagnostics at startup: #101206
- [perf] Avoid loading test runner dependencies in the CLI: #101205
- [perf] Yield before preloading server entries: #101204
- [perf] Stream proxy responses with a reader loop: #101203
- Keep the navigation testing lock out of app server output without the testing API: #101466

### Example Changes

- docs: remove dead Docker guide links: #103307

### Misc Changes

- Turbopack: track webpack loader resolution and out-of-root loaders: #103322
- Use oxfmt by default without reformatting existing files: #103301
- Turbopack: trace transitive modules for webpack and PostCSS build dependencies: #103315
- Turbopack: resolve package-directory webpack loader build dependencies: #103245
- docs(turbo-tasks-backend): add README and documentation comments: #103214
- docs: add typedRoutes examples for query strings and helper functions: #103226
- docs: add AI models guide: #103151
- Add a Storm test concurrency skill: #103303

### Credits 

Huge thanks to @timneutkens, @jimmyhmiller, @lukesandberg, @sokra, @aurorascharff, @icyJoseph, @t-mdo, @cramforce, @richarddd, and @Timer for helping!
