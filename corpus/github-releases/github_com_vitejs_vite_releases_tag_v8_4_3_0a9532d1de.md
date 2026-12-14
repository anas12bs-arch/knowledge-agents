---
title: "vitejs/vite v8.4.3 released"
url: "https://github.com/vitejs/vite/releases/tag/v8.4.3"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "vite"]
date: "2026-12-14T23:36:03Z"
metadata:
  repo: "vitejs/vite"
  version: "v8.4.3"
---

# vitejs/vite v8.4.3 released

> Source: github-releases | Category: changelog | 2026-12-14T23:36:03Z

## vitejs/vite — v8.4.3

### Features

* **build:** support `chunkImportMap.include` of Rolldown ([#24124](https://github.com/vitejs/vite/issues/24124)) ([24d9285](https://github.com/vitejs/vite/commit/24d9285cf0efc6ec3a73eb3a47b64616acc3c1a9))
* **glob:** point parse errors at the offending argument ([#24362](https://github.com/vitejs/vite/issues/24362)) ([6f76348](https://github.com/vitejs/vite/commit/6f763486cb98fa467abca57560164c3e2411148d))

### Bug Fixes

* add PluginContext.markNotCacheable with a dummy implementation to fix type error ([#24383](https://github.com/vitejs/vite/issues/24383)) ([0151fb8](https://github.com/vitejs/vite/commit/0151fb81e3202bade6e8b62caeafa195f28150fb))
* **build:** escape inline chunk import maps ([#24392](https://github.com/vitejs/vite/issues/24392)) ([b021d81](https://github.com/vitejs/vite/commit/b021d811b97b565993924d8711a1162926ad4d52))
* **bundled-dev:** handle dev engine rejections after the server is closed ([#24281](https://github.com/vitejs/vite/issues/24281)) ([38cc8c9](https://github.com/vitejs/vite/commit/38cc8c97838c2744e3052dbf999025d40243f13b))
* **bundled-dev:** keep the query and hash on emitted asset URLs ([#24305](https://github.com/vitejs/vite/issues/24305)) ([60244e1](https://github.com/vitejs/vite/commit/60244e1fa209bfdfa215d1c2c7eda14a17c896cc))
* **bundled-dev:** run plugin transforms on `?url` CSS (fix [#22863](https://github.com/vitejs/vite/issues/22863)) ([#24302](https://github.com/vitejs/vite/issues/24302)) ([ca32469](https://github.com/vitejs/vite/commit/ca32469c959b7515390db3bb671c196584c6129d))
* **bundled-dev:** update `?init` wasm imports when the wasm file changes ([#24346](https://github.com/vitejs/vite/issues/24346)) ([61ee118](https://github.com/vitejs/vite/commit/61ee1180994bcfe246175e4b3f06bf01d4226770))
* **cli:** clear stale command locks held by inaccessible processes ([#24421](https://github.com/vitejs/vite/issues/24421)) ([0986a91](https://github.com/vitejs/vite/commit/0986a918bcc8a2e9233e94b06842918198e9eadb))
* **css:** omit generated CSS `?url` modules from sourcemaps ([#24435](https://github.com/vitejs/vite/issues/24435)) ([2931c57](https://github.com/vitejs/vite/commit/2931c57098f45865f488d5a1eb2cbca912834a28))
* **deps:** update all non-major dependencies ([#24431](https://github.com/vitejs/vite/issues/24431)) ([694a698](https://github.com/vitejs/vite/commit/694a698c9a8fb92dadbe17999474f5b4aa6a7339))
* **preview:** close the preview server when it fails to start ([#24322](https://github.com/vitejs/vite/issues/24322)) ([f640954](https://github.com/vitejs/vite/commit/f6409546af8c321e4c70bd8dbe2fa5391a529981))
* **server:** load errors were missing the module id ([#24308](https://github.com/vitejs/vite/issues/24308)) ([5213600](https://github.com/vitejs/vite/commit/5213600f6b99c1e2c2c27b931a5cbf985e5baf4b))
* **server:** resolve waitForRequestsIdle on close ([#24434](https://github.com/vitejs/vite/issues/24434)) ([3b79358](https://github.com/vitejs/vite/commit/3b79358d5d659fa7195ef7a5e992925849f5beeb))
* **worker:** isolate worker output by build environment (fix [#24405](https://github.com/vitejs/vite/issues/24405)) ([#24406](https://github.com/vitejs/vite/issues/24406)) ([1a87545](https://github.com/vitejs/vite/commit/1a875450cf274ed4427e778993e0ddfd704bd712))

### Code Refactoring

* vendor etag implementation ([#24037](https://github.com/vitejs/vite/issues/24037)) ([a94217f](https://github.com/vitejs/vite/commit/a94217f563098f90c9e8f2d80dfc4750823e1bf3))

