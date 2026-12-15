---
title: "vitejs/vite v8.4.4 released"
url: "https://github.com/vitejs/vite/releases/tag/v8.4.4"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "vite"]
date: "2026-12-15T17:02:13Z"
metadata:
  repo: "vitejs/vite"
  version: "v8.4.4"
---

# vitejs/vite v8.4.4 released

> Source: github-releases | Category: changelog | 2026-12-15T17:02:13Z

## vitejs/vite — v8.4.4

### Features

* point worker options and /public import errors at the source position ([#24451](https://github.com/vitejs/vite/issues/24451)) ([6a8f984](https://github.com/vitejs/vite/commit/6a8f984ec731699cf80df0c96f860bcc90f2ab90))

### Bug Fixes

* **asset:** watch imported assets in bundled mode ([#23944](https://github.com/vitejs/vite/issues/23944)) ([82f8375](https://github.com/vitejs/vite/commit/82f837530346f6525f562197c915a5af3b8cee44))
* **bundled-dev:** fallback page races ([#24365](https://github.com/vitejs/vite/issues/24365)) ([14b916a](https://github.com/vitejs/vite/commit/14b916a0e8bb6076b9852fc8cc45164fe317fb60))
* **deps:** update rolldown-related dependencies ([#24432](https://github.com/vitejs/vite/issues/24432)) ([9a95c18](https://github.com/vitejs/vite/commit/9a95c1878fb46f888150c3e456dfade2e2c5cc83))
* **glob:** enable sourcemap for native import glob plugin in dev ([#24441](https://github.com/vitejs/vite/issues/24441)) ([7394ece](https://github.com/vitejs/vite/commit/7394eced5cd0d543f6682fe66091a8931b7e8e1f))
* **server:** also apply `server.sourcemapIgnoreList` to `ignoreList` ([#24444](https://github.com/vitejs/vite/issues/24444)) ([bd5e13e](https://github.com/vitejs/vite/commit/bd5e13e2ef244921c6c5b4677dd6dc9e68be9d01))

### Code Refactoring

* **server:** use `environment.warmupRequest` in HTML pre-transform ([#24388](https://github.com/vitejs/vite/issues/24388)) ([d8e6228](https://github.com/vitejs/vite/commit/d8e6228a91303d3dcbf9e259fb6af7c1a487e9b3))

### Tests

* use for-loop consistently over `describe.for` and `describe.each` ([#24439](https://github.com/vitejs/vite/issues/24439)) ([c271288](https://github.com/vitejs/vite/commit/c271288a5bde1c9231fd65d1ebc4ee38f1709c8f))

