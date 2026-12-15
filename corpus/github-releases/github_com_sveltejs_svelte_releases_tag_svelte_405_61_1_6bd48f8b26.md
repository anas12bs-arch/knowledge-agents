---
title: "sveltejs/svelte svelte@5.61.1 released"
url: "https://github.com/sveltejs/svelte/releases/tag/svelte%405.61.1"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "svelte"]
date: "2026-12-15T17:02:12Z"
metadata:
  repo: "sveltejs/svelte"
  version: "svelte@5.61.1"
---

# sveltejs/svelte svelte@5.61.1 released

> Source: github-releases | Category: changelog | 2026-12-15T17:02:12Z

## sveltejs/svelte — svelte@5.61.1

### Patch Changes

- fix: render newly inserted each items with awaited component props or snippet arguments ([#19667](https://github.com/sveltejs/svelte/pull/19667))

- fix: stop checking derived dependencies after an error boundary destroys their owner ([#19518](https://github.com/sveltejs/svelte/pull/19518))

- fix: wait for an awaited value used as a `style:` directive shorthand ([#19100](https://github.com/sveltejs/svelte/pull/19100))

- perf: tree-shake fork and batch-view bookkeeping out of apps that don't use `experimental.async` ([#19446](https://github.com/sveltejs/svelte/pull/19446))

- fix: parse comments, strings and regular expressions containing brackets in `{#each}`, `{#await}`, `{@const}` and `{#snippet}` patterns, and keep optional markers in their types ([#19686](https://github.com/sveltejs/svelte/pull/19686))

- fix: keep `$effect.pending` when used as a variable initializer ([#18996](https://github.com/sveltejs/svelte/pull/18996))

- fix: restore component context after awaits inside instance script expressions ([#19674](https://github.com/sveltejs/svelte/pull/19674))

- fix: avoid retaining deriveds that read `$state.eager()` or `$effect.pending()` ([#18971](https://github.com/sveltejs/svelte/pull/18971))

- fix: make `flushSync` a no-op in `$effect` in async mode ([#19649](https://github.com/sveltejs/svelte/pull/19649))

- fix: more accurate context preservation in derived/template await expressions ([#19570](https://github.com/sveltejs/svelte/pull/19570))

- fix: run action updates after pending markup changes in synchronous mode ([#19612](https://github.com/sveltejs/svelte/pull/19612))

- fix: initialize boundary branches in their batch view so async deriveds update correctly ([#19683](https://github.com/sveltejs/svelte/pull/19683))

- fix: keep offscreen branches selected by a pending batch alive and up to date ([#19672](https://github.com/sveltejs/svelte/pull/19672))

- fix: read the value of a `$derived` used as a `class:` or `style:` directive shorthand during SSR ([#19100](https://github.com/sveltejs/svelte/pull/19100))

- fix: recover from hydration mismatches in content that hydrates after an `await` ([#19214](https://github.com/sveltejs/svelte/pull/19214))

- fix: don't re-run effects in an outgoing `{#if}` branch when a later update to the same state lands while the new branch is pending ([#19574](https://github.com/sveltejs/svelte/pull/19574))

- fix: preserve `$state.snapshot()` when used as a variable initializer during server rendering ([#18996](https://github.com/sveltejs/svelte/pull/18996))

- fix: preserve reaction dependencies across untracked nested reads ([#19507](https://github.com/sveltejs/svelte/pull/19507))
