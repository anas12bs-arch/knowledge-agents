---
title: "sveltejs/svelte svelte@5.64.0 released"
url: "https://github.com/sveltejs/svelte/releases/tag/svelte%405.64.0"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "svelte"]
date: "2026-12-30T18:37:39Z"
metadata:
  repo: "sveltejs/svelte"
  version: "svelte@5.64.0"
---

# sveltejs/svelte svelte@5.64.0 released

> Source: github-releases | Category: changelog | 2026-12-30T18:37:39Z

## sveltejs/svelte — svelte@5.64.0

### Minor Changes

- feat: add `$derived.deep.by` ([#19947](https://github.com/sveltejs/svelte/pull/19947))

### Patch Changes

- fix: remove the `value` attribute of `<progress>`, `<meter>` and `<li>` when the value is null or undefined instead of setting it to `0` ([#19923](https://github.com/sveltejs/svelte/pull/19923))

- fix: don't crash on out-of-range escape sequences in CSS identifiers ([#20174](https://github.com/sveltejs/svelte/pull/20174))

- fix: hydrate `{@html ...}` content that contains empty comments ([#20077](https://github.com/sveltejs/svelte/pull/20077))

- fix: scope keyframes when a tab or newline follows `@keyframes`, or whitespace precedes the colon of an `animation` declaration ([#19673](https://github.com/sveltejs/svelte/pull/19673))

- fix: recognize capture event handlers in accessibility checks ([#20108](https://github.com/sveltejs/svelte/pull/20108))

- fix: recognize mixed-case media types in `MediaQuery` ([#20176](https://github.com/sveltejs/svelte/pull/20176))

- fix: prevent `derived` stores with more than 32 inputs from emitting inconsistent intermediate values ([#20167](https://github.com/sveltejs/svelte/pull/20167))

- fix: compute CSP script hashes on server runtimes without a global `Buffer` ([#19592](https://github.com/sveltejs/svelte/pull/19592))

- fix: treat CSS attribute selector `i`/`s` flags case-insensitively ([#20093](https://github.com/sveltejs/svelte/pull/20093))

- fix: allow comments at the end of `{const ...}` and `{let ...}` declaration tags ([`8d9eda8`](https://github.com/sveltejs/svelte/commit/8d9eda86e4e18409d1ec40594bd114fdfb9487d1))

- fix: correct legacy svelte-ignore mapping for module script reactive declarations ([#19971](https://github.com/sveltejs/svelte/pull/19971))

- fix: re-evaluate `out:` transitions after a previous outro was interrupted ([#20112](https://github.com/sveltejs/svelte/pull/20112))

- fix: preserve legacy component instance methods (`$on`, `$set`, `$destroy`) with HMR enabled ([#19485](https://github.com/sveltejs/svelte/pull/19485))

- perf: treeshake state proxies from apps that don't need them ([#20163](https://github.com/sveltejs/svelte/pull/20163))

- fix: update `bind:paused` when a playing media element loses its source ([#20084](https://github.com/sveltejs/svelte/pull/20084))

- fix: synchronize opaque URL pathnames when clearing the query or fragment ([#18973](https://github.com/sveltejs/svelte/pull/18973))

- fix: keep the quotes around a single expression in a `class` attribute value in `print` ([#19231](https://github.com/sveltejs/svelte/pull/19231))

- fix: assign to private fields in dev when the assignment is used as an expression ([#19983](https://github.com/sveltejs/svelte/pull/19983))

- fix: don't crash during SSR when calling the function returned from `createBubbler` ([#20113](https://github.com/sveltejs/svelte/pull/20113))

- fix: respect disabled intros around dynamic elements ([#19991](https://github.com/sveltejs/svelte/pull/19991))

- fix: keep CSS selectors that match when `null` contributes an empty string to an interpolated attribute ([#20145](https://github.com/sveltejs/svelte/pull/20145))

- fix: don't duplicate markup when migrating a `<svelte:component>` that shares a line with its block ([#19998](https://github.com/sveltejs/svelte/pull/19998))

- fix: pass `+0` to the `SvelteMap.getOrInsertComputed` callback for a `-0` key ([#20023](https://github.com/sveltejs/svelte/pull/20023))

- fix: allow event listeners in environments without HTMLMediaElement ([#20165](https://github.com/sveltejs/svelte/pull/20165))

- fix: render an empty `value` for `<option>` elements with a nullish `value` during SSR ([#19999](https://github.com/sveltejs/svelte/pull/19999))

- fix: preserve __proto__ as an own property in rest props ([#20004](https://github.com/sveltejs/svelte/pull/20004))

- perf: skip the server renderer's cleanup walk when no callbacks were registered ([#19617](https://github.com/sveltejs/svelte/pull/19617))

- fix: 
