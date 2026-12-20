---
title: "sveltejs/svelte svelte@5.63.0 released"
url: "https://github.com/sveltejs/svelte/releases/tag/svelte%405.63.0"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "svelte"]
date: "2026-12-20T20:44:36Z"
metadata:
  repo: "sveltejs/svelte"
  version: "svelte@5.63.0"
---

# sveltejs/svelte svelte@5.63.0 released

> Source: github-releases | Category: changelog | 2026-12-20T20:44:36Z

## sveltejs/svelte — svelte@5.63.0

### Minor Changes

- feat: warn about autoplaying `<audio>` and `<video>` elements that are not muted ([#19871](https://github.com/sveltejs/svelte/pull/19871))

- feat: add `$state.deep` and `$derived.deep` for explicitly deep reactive state and derived values ([#19750](https://github.com/sveltejs/svelte/pull/19750))

### Patch Changes

- fix: analyze block binding defaults and wait for their async dependencies ([#19858](https://github.com/sveltejs/svelte/pull/19858))

- fix: reject await expressions in synchronous block and derived destructuring patterns ([#19852](https://github.com/sveltejs/svelte/pull/19852))

- fix: reject uncalled runes passed as function arguments ([#19856](https://github.com/sveltejs/svelte/pull/19856))

- fix: warn about every string that contains bidirectional control characters ([#19887](https://github.com/sveltejs/svelte/pull/19887))

- perf: visit each derived once when marking reactions after a write ([#19862](https://github.com/sveltejs/svelte/pull/19862))

- fix: preserve nullish and async derived overrides during server rendering ([#19854](https://github.com/sveltejs/svelte/pull/19854))

- fix: check every `<track>` of a `<video>` for captions in `a11y_media_has_caption` ([#19876](https://github.com/sveltejs/svelte/pull/19876))

- fix: keep form bindings in sync when a control is named `elements` ([#19844](https://github.com/sveltejs/svelte/pull/19844))

- fix: keep assignments to inherited keys like `toString` on state proxies ([#19735](https://github.com/sveltejs/svelte/pull/19735))

- fix: defer class derived expressions that reference later declarations ([#19857](https://github.com/sveltejs/svelte/pull/19857))

- fix: evaluate nested destructuring defaults once and in binding order ([#19851](https://github.com/sveltejs/svelte/pull/19851))

- perf: keep acorn's parser options in fast mode ([#19885](https://github.com/sveltejs/svelte/pull/19885))

- perf: strip TypeScript-only properties in one pass per node ([#19882](https://github.com/sveltejs/svelte/pull/19882))

- fix: evaluate private reactive field assignment and update receivers once ([#19853](https://github.com/sveltejs/svelte/pull/19853))

- fix: preserve optional chaining through private reactive fields ([#19855](https://github.com/sveltejs/svelte/pull/19855))

- perf: avoid repeated dependency checks when reading shared disconnected deriveds and avoid allocating a Set for effect self-invalidation ([#19870](https://github.com/sveltejs/svelte/pull/19870))

- fix: detect focus inside shadow roots for `bind:focused` ([#19772](https://github.com/sveltejs/svelte/pull/19772))

- fix: respect constructor parameters shadowing runes in class field assignments ([#19850](https://github.com/sveltejs/svelte/pull/19850))

- fix: preserve store subscriptions started during cleanup ([#19861](https://github.com/sveltejs/svelte/pull/19861))

- fix: track `bind:focused` on `<svelte:window>`, `<svelte:document>` and `<svelte:body>` ([#19842](https://github.com/sveltejs/svelte/pull/19842))

- perf: stop copying the AST around identifiers that don't change ([#19884](https://github.com/sveltejs/svelte/pull/19884))

- fix: avoid single-keyframe `animate()` call in zero-duration outros ([#19845](https://github.com/sveltejs/svelte/pull/19845))
