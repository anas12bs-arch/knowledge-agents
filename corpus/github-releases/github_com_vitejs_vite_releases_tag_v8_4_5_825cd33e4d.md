---
title: "vitejs/vite v8.4.5 released"
url: "https://github.com/vitejs/vite/releases/tag/v8.4.5"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "vite"]
date: "2026-12-21T09:46:36Z"
metadata:
  repo: "vitejs/vite"
  version: "v8.4.5"
---

# vitejs/vite v8.4.5 released

> Source: github-releases | Category: changelog | 2026-12-21T09:46:36Z

## vitejs/vite — v8.4.5

### Features

* **css:** support es2026 build target for lightningcss ([#24533](https://github.com/vitejs/vite/issues/24533)) ([530dcb2](https://github.com/vitejs/vite/commit/530dcb2e2bd25f641d058c73b4bf23c0693d7b54))

### Bug Fixes

* **build:** close result on watch errors ([#24226](https://github.com/vitejs/vite/issues/24226)) ([3626087](https://github.com/vitejs/vite/commit/362608769eb5e89c004b333cdbabcd31b1d4a32f))
* **build:** skip directories when locating license files (fix [#24526](https://github.com/vitejs/vite/issues/24526)) ([#24530](https://github.com/vitejs/vite/issues/24530)) ([e7606b8](https://github.com/vitejs/vite/commit/e7606b866480ee91a45ffa1945b3ee1fabba80a1))
* **css:** preserve bare query flags during stylesheet HMR ([#24496](https://github.com/vitejs/vite/issues/24496)) ([ad574d1](https://github.com/vitejs/vite/commit/ad574d13e4fefa0f88694468a82ab565dd7ce5ac))
* **deps:** update all non-major dependencies ([#24529](https://github.com/vitejs/vite/issues/24529)) ([034c7fc](https://github.com/vitejs/vite/commit/034c7fc2648c9d7a4fa3eb38fab4839cb53a2655))
* **deps:** update rolldown-related dependencies ([#24490](https://github.com/vitejs/vite/issues/24490)) ([331f6e0](https://github.com/vitejs/vite/commit/331f6e00fa69ac73d62162a3086bd30fdf55b9d9))
* **dev:** enable sourcemap for native dynamic import vars plugin in dev ([#24538](https://github.com/vitejs/vite/issues/24538)) ([7cd712c](https://github.com/vitejs/vite/commit/7cd712cd3aefdfa731c233ca54ef103551557d3f))
* **dev:** forward `moduleType` to transform hooks from `this.load()` ([#24459](https://github.com/vitejs/vite/issues/24459)) ([7a9c074](https://github.com/vitejs/vite/commit/7a9c074fb4904d3da95be163f2fa3415350c2782))
* **glob:** only clear the current environment's glob matchers on buildStart ([#24367](https://github.com/vitejs/vite/issues/24367)) ([b4f527e](https://github.com/vitejs/vite/commit/b4f527e05879fa5c817e4969901593998dac1161))
* **resolve:** handle browser field false exclusion in resolvePackageEntry ([#24522](https://github.com/vitejs/vite/issues/24522)) ([4fb505c](https://github.com/vitejs/vite/commit/4fb505c78b5c95281fa25f1300155fb5e6fd2ad1))
* **scanner:** don't scan a file twice on Windows when it is also an entry ([#24481](https://github.com/vitejs/vite/issues/24481)) ([b59eb2e](https://github.com/vitejs/vite/commit/b59eb2e6a9d6296c934d781aac9a9b6bc0e7fc22))
* **server:** ignore directories in isFileReadable ([#24414](https://github.com/vitejs/vite/issues/24414)) ([2ac12eb](https://github.com/vitejs/vite/commit/2ac12eba2a23c2424092156227db8e1bef7a2c46))

### Performance Improvements

* **build:** avoid cloning hook options in `injectSsrFlag` ([#24512](https://github.com/vitejs/vite/issues/24512)) ([13e0aba](https://github.com/vitejs/vite/commit/13e0abace379572f8549dadff48dd02875c27f74))
* **build:** avoid quadratic entry chunk lookup in `vite:build-html` ([#24478](https://github.com/vitejs/vite/issues/24478)) ([9ec2b96](https://github.com/vitejs/vite/commit/9ec2b96c4844ed00171f19021079bff9fa7b0856))

### Miscellaneous Chores

* **deps:** update rolldown-related dependencies ([#24528](https://github.com/vitejs/vite/issues/24528)) ([6b1b977](https://github.com/vitejs/vite/commit/6b1b9770f7c99de3742e80e382eae2f5958a376a))

### Code Refactoring

* remove unused resolver functions / parameters ([#24537](https://github.com/vitejs/vite/issues/24537)) ([ca567c5](https://github.com/vitejs/vite/commit/ca567c5eb3afef7faabd194297367c060891c298))
* use `inlineChunks` instead of deprecated `experimentalInlineCommonChunks` ([#24493](https://github.com/vitejs/vite/issues/24493)) ([e0f3ec9](https://github.com/vitejs/vite/commit/e0f3ec9b32fbea0d86f9053f9bd06691fd4b0737))

### Tests

* **build:** add CSS reference assertions ([#24460](https://github.com/vitejs/vite/issues/24460)) ([25517bc](https://github.com/vitejs/vite/commit/25517bc10862ddcf6e72a56c4ad48d6d8e1ec3b8))
* pass timeout as number to `vi.waitFor` ([#24502](https://github.com/vitejs/vi
