---
title: "vercel/next.js v16.6.0-canary.11 released"
url: "https://github.com/vercel/next.js/releases/tag/v16.6.0-canary.11"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "next.js"]
date: "2026-12-10T10:03:43Z"
metadata:
  repo: "vercel/next.js"
  version: "v16.6.0-canary.11"
---

# vercel/next.js v16.6.0-canary.11 released

> Source: github-releases | Category: changelog | 2026-12-10T10:03:43Z

## vercel/next.js — v16.6.0-canary.11

### Core Changes

- docs: add <AgentsOnly> for guidance written for coding agents: #103132
- Turbopack cache seeding: compare worktree paths by filesystem identity: #103032
- Make every new segment a scroll target on navigation: #102084
- Allow loopback IP origins in dev and explain blocked HMR connections: #102896
- Fix Turbopack lazy dynamic imports owned by Pages Router _app: #103006
- Don't announce a dev server that loses the lock, and name the process on a busy port: #101903
- Fix DevTools badge cursor states: #103105
- next/font: update capsize metrics so newer Google Fonts get fallback faces: #103024

### Example Changes

- examples(with-mux-video): Replace Mux Player with Video.js: #101248

### Misc Changes

- skills: ask before installing companion skills and disclose agent feedback: #103117
- test/ci: fix canary failures in @next/third-parties, lazy-dynamic-imports, and Windows fnm install: #103124
- Turbopack: report the runtime Next.js version in panic links: #103113
- Parallelize long-running Turbopack integration tests: #103073
- Move Storm runner to Ubuntu ARM64: #103115
- docs: require route groups in revalidatePath page/layout patterns: #102982
- docs: call out React Hooks lint rules newly enabled by eslint-config-next@16: #103107
- docs: Turbopack rules `type`/`as`: #103098
- Turbopack: always apply `as` rule: #103097
- Turbopack: properly handle nested next/dynamic imports: #103033
- Revert "Process Turbopack rule-selected JS and TS modules like .js and .ts files": #103096
- Fix Storm shared snapshot workflow for public repo: #103074
- docs: clarify Suspense fallbacks on prerendered routes: #103059
- Turbopack: support turbopackAs and turbopackModuleType import attributes without turbopackLoader: #102363
- turbo-tasks: narrow CellKey to 31 bits and group keyed cell ref edges: #103036
- turbo-tasks-backend: encode cell ref edge sets grouped by task or by cell: #103035

### Credits 

Huge thanks to @aurorascharff, @icyJoseph, @jimmyhmiller, @lukesandberg, @timneutkens, @acdlite, @sokra, @schrockn, @Yash-Tamboli, @javierarams, @mischnic, @aharelick, and @stevef24 for helping!
