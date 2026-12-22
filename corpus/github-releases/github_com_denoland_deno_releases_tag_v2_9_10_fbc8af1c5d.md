---
title: "denoland/deno v2.9.10 released"
url: "https://github.com/denoland/deno/releases/tag/v2.9.10"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "deno"]
date: "2026-12-22T21:01:07Z"
metadata:
  repo: "denoland/deno"
  version: "v2.9.10"
---

# denoland/deno v2.9.10 released

> Source: github-releases | Category: changelog | 2026-12-22T21:01:07Z

## denoland/deno — v2.9.10

### 2.9.10 / 2026.12.22

- feat(publish): run the jsr CLI for `deno publish` and `deno pack` (#37096)
- fix(core): keep tick/immediate/timer info backing stores (#37405)
- fix(ext/crypto): validate raw EC public keys on import (#37211)
- fix(ext/http): make native response handles GC-owned (#37404)
- fix(ext/node): ignore user-supplied cachedData in node:vm (#37410)
- fix(ext/node): preserve onread user buffer window on resizable ArrayBuffer
  (#37411)
- fix(node/http): stop freed HTTP parser from delivering pipelined requests
  (#37408)
- fix: keep cache and lockfile keys stable across url 2.5.9 (#37409)
- fix: track module provenance in the module map (#37406)
