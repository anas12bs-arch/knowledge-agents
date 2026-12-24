---
title: "vitejs/vite v8.5.0-beta.0 released"
url: "https://github.com/vitejs/vite/releases/tag/v8.5.0-beta.0"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "vite"]
date: "2026-12-24T18:17:11Z"
metadata:
  repo: "vitejs/vite"
  version: "v8.5.0-beta.0"
---

# vitejs/vite v8.5.0-beta.0 released

> Source: github-releases | Category: changelog | 2026-12-24T18:17:11Z

## vitejs/vite — v8.5.0-beta.0

### Features

* add `experimental.importAttributes` ([#24466](https://github.com/vitejs/vite/issues/24466)) ([bc4e364](https://github.com/vitejs/vite/commit/bc4e364204405dba647256d709f79010c4708e8c))
* add `renderBundle` hook support ([#24461](https://github.com/vitejs/vite/issues/24461)) ([0554df9](https://github.com/vitejs/vite/commit/0554df9e4b702796e17ced5a6218c59524aa54ff))
* add import attributes support in build and optimize deps ([#24467](https://github.com/vitejs/vite/issues/24467)) ([3197086](https://github.com/vitejs/vite/commit/3197086f129c9a4220704010dcf256fc81e8c58b))
* **build:** implement `renderBuiltUrl` hook ([#24443](https://github.com/vitejs/vite/issues/24443)) ([59c950e](https://github.com/vitejs/vite/commit/59c950eda6208a157e054b9df2838661e081b5e4))
* **client:** add copy error button to overlay ([#22980](https://github.com/vitejs/vite/issues/22980)) ([#22981](https://github.com/vitejs/vite/issues/22981)) ([1bfb74f](https://github.com/vitejs/vite/commit/1bfb74f93b5c48ae44e5eddb4c6d5e91529ba028))
* **css:** emit named exports for JS keyword class names in CSS modules ([#22393](https://github.com/vitejs/vite/issues/22393)) ([1adaf58](https://github.com/vitejs/vite/commit/1adaf58864d409e424698bc4d3b8ac622be6b56f))
* **deps:** support sass v2 ([#24491](https://github.com/vitejs/vite/issues/24491)) ([df0641d](https://github.com/vitejs/vite/commit/df0641d1bc39c5d510719596d33c49130a04e226))
* **dev:** introduce `rawId` / `attributes` to unbundled-dev ([#24468](https://github.com/vitejs/vite/issues/24468)) ([75fd97c](https://github.com/vitejs/vite/commit/75fd97c9369847c43fc9d621bcd1ee99ed78f6e8))
* **dev:** route static import attributes through the dev server ([#24469](https://github.com/vitejs/vite/issues/24469)) ([b5bf94b](https://github.com/vitejs/vite/commit/b5bf94b4075766d231ec480c44a2e6f4fa2cbc11))
* **dev:** support built-in import attribute loaders ([#24470](https://github.com/vitejs/vite/issues/24470)) ([c8a32be](https://github.com/vitejs/vite/commit/c8a32be972153599a8fecef7db15b0bd4ecde007))
* **dev:** support dynamic import attributes in unbundled dev ([#24471](https://github.com/vitejs/vite/issues/24471)) ([42ad324](https://github.com/vitejs/vite/commit/42ad3246ea08eba17ead61d0cd038fdb58ff2d2a))
* **dynamicImportVars:** support import attributes ([#24473](https://github.com/vitejs/vite/issues/24473)) ([8f1fd91](https://github.com/vitejs/vite/commit/8f1fd916efba827799b40b3b4e5bf0267d03eac4))
* **glob:** add `with` option for import attributes ([#24472](https://github.com/vitejs/vite/issues/24472)) ([7cdc5ec](https://github.com/vitejs/vite/commit/7cdc5ece07adb2c9a25315db878a1d359f5b4375))
* **optimizer:** tag cache dir with `CACHEDIR.TAG` ([#23932](https://github.com/vitejs/vite/issues/23932)) ([5cda9ec](https://github.com/vitejs/vite/commit/5cda9eca141c08d60e039bd022621e1b13306a58))
* strip `defer` from `import defer` until browsers support them ([#24380](https://github.com/vitejs/vite/issues/24380)) ([fa4884d](https://github.com/vitejs/vite/commit/fa4884de4fdc7eb3b3e72c8e5b7a120f980051c0))
* **wasm:** recommend source phase imports and deprecate `.wasm?init` ([#24224](https://github.com/vitejs/vite/issues/24224)) ([2431bec](https://github.com/vitejs/vite/commit/2431bec4189b3d5fa62db7aad32158d1d6e9484f))

### Bug Fixes

* **build:** render dynamic import preloads before chunk hashing ([#24462](https://github.com/vitejs/vite/issues/24462)) ([fff0efb](https://github.com/vitejs/vite/commit/fff0efbe30d667aa3ee799b1166078365b27eb99))
* **bundled-dev:** respect `server.hmr` config ([#23784](https://github.com/vitejs/vite/issues/23784)) ([690cb74](https://github.com/vitejs/vite/commit/690cb74d7eb0e8fef467e9064998681091e39a45))
* **manifest:** key virtual entries by their id instead of resolving them against the cwd ([#24233](https://github.com/vitejs/vite/issues/24233)) ([2475ec6](https://github.com/vitejs/vite/commit/2475ec6d0395afc5b5ae6e2b334f7bdec1cf52a2))

### Performance Improvements

* **build:** skip
