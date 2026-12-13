---
title: "sveltejs/svelte svelte@5.61.0 released"
url: "https://github.com/sveltejs/svelte/releases/tag/svelte%405.61.0"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "svelte"]
date: "2026-12-13T02:02:27Z"
metadata:
  repo: "sveltejs/svelte"
  version: "svelte@5.61.0"
---

# sveltejs/svelte svelte@5.61.0 released

> Source: github-releases | Category: changelog | 2026-12-13T02:02:27Z

## sveltejs/svelte — svelte@5.61.0

### Minor Changes

- feat: read latest values in teardown functions with `$state.eager(...)` ([#19500](https://github.com/sveltejs/svelte/pull/19500))

### Patch Changes

- fix: defer scheduling effects in pending batches until they are processed ([#19572](https://github.com/sveltejs/svelte/pull/19572))

- fix: detach nested `$effect.root` instead of destroying it when a block effect re-runs ([#19657](https://github.com/sveltejs/svelte/pull/19657))

- fix: preserve direct effect self-invalidation when sibling deriveds are connected ([#19645](https://github.com/sveltejs/svelte/pull/19645))

- fix: relax `Bindings` generic in `Component` to prevent giant unions ([#19638](https://github.com/sveltejs/svelte/pull/19638))

- fix: prevent an effect teardown from running twice when it destroys its own root ([#19577](https://github.com/sveltejs/svelte/pull/19577))

- chore: warn that `flushSync` will become a no-op in invalid positions in Svelte 6 ([#19647](https://github.com/sveltejs/svelte/pull/19647))

- fix: reject `fork().commit()` with `fork_timing` when called inside an effect or blocked flush context ([#19659](https://github.com/sveltejs/svelte/pull/19659))

- fix: preserve unused selector comment endings when removing functional global selectors ([#19655](https://github.com/sveltejs/svelte/pull/19655))

- fix: guard against null batch in `schedule_effect` ([#18863](https://github.com/sveltejs/svelte/pull/18863))

- fix: remove unnecessary spaces from element/component tags when migrating ([#19568](https://github.com/sveltejs/svelte/pull/19568))

- fix: avoid false reactivity loss warnings for eager and pending reads ([#19653](https://github.com/sveltejs/svelte/pull/19653))

- fix: scope keyframe names followed by `!important` with no space in between ([#19582](https://github.com/sveltejs/svelte/pull/19582))

- fix: prevent branch traversal markers from leaking across flushes and keep detached `$effect.root`s updating ([#19646](https://github.com/sveltejs/svelte/pull/19646))

- chore: ignore `flushSync` in async mode at invalid positions ([#19532](https://github.com/sveltejs/svelte/pull/19532))

- perf: allocate batch callback maps only when needed ([#19603](https://github.com/sveltejs/svelte/pull/19603))

- fix: unskip re-selected branches after eager block runs in sync mode ([#19656](https://github.com/sveltejs/svelte/pull/19656))
