---
title: "vitejs/vite v8.4.6 released"
url: "https://github.com/vitejs/vite/releases/tag/v8.4.6"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "vite"]
date: "2026-12-24T18:17:11Z"
metadata:
  repo: "vitejs/vite"
  version: "v8.4.6"
---

# vitejs/vite v8.4.6 released

> Source: github-releases | Category: changelog | 2026-12-24T18:17:11Z

## vitejs/vite — v8.4.6

### Bug Fixes

* **asset:** cache built URLs by inlining policy ([#24384](https://github.com/vitejs/vite/issues/24384)) ([e2abf05](https://github.com/vitejs/vite/commit/e2abf053df53b730d45fc763ce84a24589a34a6f))
* **asset:** check the loaded module when deciding whether to inline an entry asset ([#24278](https://github.com/vitejs/vite/issues/24278)) ([46e06b1](https://github.com/vitejs/vite/commit/46e06b19a2c4052e51b7a40f60644c0a1e2eccda))
* **bundled-dev:** don't lose an update when a page connects after it ([#24560](https://github.com/vitejs/vite/issues/24560)) ([d36ac00](https://github.com/vitejs/vite/commit/d36ac00297d4a52420d3e6c19b62656422ff0529))
* **config:** preserve `true` when merging `preview.allowedHosts` ([#24589](https://github.com/vitejs/vite/issues/24589)) ([4ad9d18](https://github.com/vitejs/vite/commit/4ad9d1814565a4238e6d4096c097e224074b86a1))
* **css:** hit the same-dir fast path in rebaseUrls on Windows ([#24510](https://github.com/vitejs/vite/issues/24510)) ([3a69deb](https://github.com/vitejs/vite/commit/3a69deb7a5901cf89840f162af8829bdc556e839))
* **deps:** update rolldown-related dependencies ([#24590](https://github.com/vitejs/vite/issues/24590)) ([e4ab1de](https://github.com/vitejs/vite/commit/e4ab1de14b3ebcdf5c8de68c64635295c165b9a1))
* **dev:** don't inject `require()` into files without import or export ([#24555](https://github.com/vitejs/vite/issues/24555)) ([e911e79](https://github.com/vitejs/vite/commit/e911e790d353f6849e5861cdea657f1ced694362))
* **dev:** lower standard decorators by default ([#24557](https://github.com/vitejs/vite/issues/24557)) ([f123b1d](https://github.com/vitejs/vite/commit/f123b1dcfd4c7a2c18c0e3a317f330989190c4ea))
* **wasm:** handle reserved export names ([#24549](https://github.com/vitejs/vite/issues/24549)) ([52ae00d](https://github.com/vitejs/vite/commit/52ae00d49dfed4435783c44792503f85e5b84f6a))

### Code Refactoring

* **bundled-dev:** remove client IDs from HMR ([#24579](https://github.com/vitejs/vite/issues/24579)) ([290ee08](https://github.com/vitejs/vite/commit/290ee08d0669e6f06d74998b7c5676d4c24e5a86))

### Tests

* **build:** fix flaky watch mode `closeBundle` test ([#24574](https://github.com/vitejs/vite/issues/24574)) ([073b941](https://github.com/vitejs/vite/commit/073b941dd08ccbc0c4211bd43e5b3f6c2c47de76))
* **resolve:** cover link targets with 8.3 short names ([#24256](https://github.com/vitejs/vite/issues/24256)) ([615bd3b](https://github.com/vitejs/vite/commit/615bd3b3586c1f5fe4d7f32cda7837577e1735af))

