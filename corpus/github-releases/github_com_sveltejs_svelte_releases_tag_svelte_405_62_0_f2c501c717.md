---
title: "sveltejs/svelte svelte@5.62.0 released"
url: "https://github.com/sveltejs/svelte/releases/tag/svelte%405.62.0"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "svelte"]
date: "2026-12-19T20:02:18Z"
metadata:
  repo: "sveltejs/svelte"
  version: "svelte@5.62.0"
---

# sveltejs/svelte svelte@5.62.0 released

> Source: github-releases | Category: changelog | 2026-12-19T20:02:18Z

## sveltejs/svelte — svelte@5.62.0

### Minor Changes

- feat: mark `EventDispatcher`, `hydrate`'s `events` option and `on:` properties in `svelte/elements` as deprecated ([#19717](https://github.com/sveltejs/svelte/pull/19717))

- feat: allow `$state` and `$derived` in computed class fields ([#19817](https://github.com/sveltejs/svelte/pull/19817))

- feat: deprecate actions (`use:`) in favour of attachments (`{@attach ...}`) ([#19743](https://github.com/sveltejs/svelte/pull/19743))

- feat: deprecate `compatibility.componentApi` and `SvelteComponent`, and warn about legacy component construction in expressions ([#19716](https://github.com/sveltejs/svelte/pull/19716))

- feat: warn about deprecated Svelte syntax in both legacy and runes mode ([#19713](https://github.com/sveltejs/svelte/pull/19713))

- feat: deprecate the unused `filename` option of `parse` and explicit requests for the legacy AST in `parse` and `compile` ([#19718](https://github.com/sveltejs/svelte/pull/19718))

- feat: deprecate `class:` directives in favour of the `class` attribute ([#19714](https://github.com/sveltejs/svelte/pull/19714))

- feat: deprecate `{#await ...}` blocks when `experimental.async` is enabled ([#19710](https://github.com/sveltejs/svelte/pull/19710))

- feat: deprecate legacy mode ([#19712](https://github.com/sveltejs/svelte/pull/19712))

- feat: add `onAnimationFrame` lifecycle function ([#14594](https://github.com/sveltejs/svelte/pull/14594))

### Patch Changes

- fix: prevent deferred block updates from replaying intros or replacing content during a parent outro ([#19588](https://github.com/sveltejs/svelte/pull/19588))

- fix: avoid effect loops through unchanged deriveds and stale derived reads after writes during async batch evaluation ([#19692](https://github.com/sveltejs/svelte/pull/19692))

- fix: make deriveds wait for async bindings they read, including through functions ([#19697](https://github.com/sveltejs/svelte/pull/19697))

- fix: support `let:` directives on `<svelte:element>` ([#19715](https://github.com/sveltejs/svelte/pull/19715))

- fix: allow comments alongside explicit default slots ([#19713](https://github.com/sveltejs/svelte/pull/19713))

- fix: allow non-configurable spread props to be overridden during server rendering ([#18820](https://github.com/sveltejs/svelte/pull/18820))

- fix: don't throw when server-rendering a `<svelte:element>` without a tag inside another element in dev ([#19296](https://github.com/sveltejs/svelte/pull/19296))

- fix: ignore `reset` events dispatched on non-form elements ([#19830](https://github.com/sveltejs/svelte/pull/19830))

- fix: support top-level `for await...of` in component instance scripts ([#19688](https://github.com/sveltejs/svelte/pull/19688))

- fix: hydrate `<svelte:element this="textarea">` with a `defaultValue` ([#19792](https://github.com/sveltejs/svelte/pull/19792))

- perf: reduce the memory allocated by each state update ([#19754](https://github.com/sveltejs/svelte/pull/19754))

- fix: keep declared options selected when `multiple` is set dynamically ([#19738](https://github.com/sveltejs/svelte/pull/19738))

- chore: fix bitmask collision ([#19720](https://github.com/sveltejs/svelte/pull/19720))

- fix: preprocess `<script>` and `<style>` closed with whitespace before the bracket ([#18823](https://github.com/sveltejs/svelte/pull/18823))

- fix: remove earlier classes when an object entry in a `class` array is `false` ([#19759](https://github.com/sveltejs/svelte/pull/19759))

- fix: respect cancelled native form resets in bindings ([#19056](https://github.com/sveltejs/svelte/pull/19056))

- fix: read `hydratable` values in a hydrating component after an `await` in its script or template ([#19698](https://github.com/sveltejs/svelte/pull/19698))

- fix: print comments in snippet type parameters once in `print` ([#19813](https://github.com/sveltejs/svelte/pull/19813))

- fix: preserve comment-like text in quoted CSS strings when merging style directives ([#19791](https://github.com/sveltejs/svelte/pull
