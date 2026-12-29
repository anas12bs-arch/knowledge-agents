---
title: "sveltejs/svelte svelte@5.63.1 released"
url: "https://github.com/sveltejs/svelte/releases/tag/svelte%405.63.1"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "svelte"]
date: "2026-12-29T23:55:07Z"
metadata:
  repo: "sveltejs/svelte"
  version: "svelte@5.63.1"
---

# sveltejs/svelte svelte@5.63.1 released

> Source: github-releases | Category: changelog | 2026-12-29T23:55:07Z

## sveltejs/svelte — svelte@5.63.1

### Patch Changes

- fix: emit a proper compile error instead of throwing for `bind:group` on an undeclared target ([#20056](https://github.com/sveltejs/svelte/pull/20056))

- fix: update `SvelteURL.origin` when a blob URL changes origin ([#20048](https://github.com/sveltejs/svelte/pull/20048))

- fix: hydrate server-rendered HTML regions when the client value is empty ([#19266](https://github.com/sveltejs/svelte/pull/19266))

- fix: avoid repeatedly scanning rejected trailing-comment gaps in nested expressions ([#19892](https://github.com/sveltejs/svelte/pull/19892))

- fix: reject invalid class and style directive shorthand names ([#20027](https://github.com/sveltejs/svelte/pull/20027))

- fix: call the action's `update` in `fromAction` when a `$state` argument is mutated in place ([#19939](https://github.com/sveltejs/svelte/pull/19939))

- fix: handle new array entries and object properties in springs ([#19918](https://github.com/sveltejs/svelte/pull/19918))

- fix: fall back to `defaultValue`/`defaultChecked` during server rendering when `value`/`checked` is null or undefined ([#19897](https://github.com/sveltejs/svelte/pull/19897))

- fix: update `bind:buffered`, `bind:seekable` and `bind:played` when a media element is emptied ([#19951](https://github.com/sveltejs/svelte/pull/19951))

- fix: resolve private reactive fields from enclosing classes ([#19945](https://github.com/sveltejs/svelte/pull/19945))

- perf: skip comment and parenthesis walks that cannot change an expression ([#19880](https://github.com/sveltejs/svelte/pull/19880))

- fix: warn about ARIA attributes prohibited by explicit and implicit roles ([#19840](https://github.com/sveltejs/svelte/pull/19840))

- chore: remove `aria-query` and `axobject-query` dependencies ([#19889](https://github.com/sveltejs/svelte/pull/19889))

- fix: don't warn about a missing `href` on `<a>` elements with a dynamic `id` or `name` ([#20146](https://github.com/sveltejs/svelte/pull/20146))

- fix: keep failed boundaries from retrying when error handler dependencies change ([#19968](https://github.com/sveltejs/svelte/pull/19968))

- fix: warn about classes declared inside top-level functions in `.svelte.js` and `.svelte.ts` modules ([#19729](https://github.com/sveltejs/svelte/pull/19729))

- fix: avoid rewriting unchanged DOM properties during unrelated template updates ([#19139](https://github.com/sveltejs/svelte/pull/19139))

- fix: preserve component updates when a derived cleans up an effect that was already unlinked ([#18815](https://github.com/sveltejs/svelte/pull/18815))

- fix: preserve text selected in server-rendered inputs before hydration ([#19935](https://github.com/sveltejs/svelte/pull/19935))

- fix: don't update the length of a `$state` array when a non-index string key is assigned ([#19929](https://github.com/sveltejs/svelte/pull/19929))

- fix: wait for async dependencies when choosing a snippet in `{@render}` ([#20062](https://github.com/sveltejs/svelte/pull/20062))

- perf: skip derived updates for source dependencies ([#19616](https://github.com/sveltejs/svelte/pull/19616))

- fix: omit `in undefined` from the component stack of errors in development ([#19822](https://github.com/sveltejs/svelte/pull/19822))

- fix: remove `xlink:*` attributes when their value is `null` or `undefined` ([#19932](https://github.com/sveltejs/svelte/pull/19932))

- fix: scope quoted keyframe names inside the quotes ([#19943](https://github.com/sveltejs/svelte/pull/19943))

- fix: drop removed listeners from the custom element queue ([#19957](https://github.com/sveltejs/svelte/pull/19957))

- fix: don't HTML-escape constant `class` values on elements with scoped styles ([#18935](https://github.com/sveltejs/svelte/pull/18935))

- fix: keep the scoping class during SSR when a literal `class={'...'}` is combined with `class:` directives ([#20063](https://github.com/sveltejs/svelte/pull/20063))

- fix: update `Spring` readers when the first `set` follows an initial `null` value ([#1992
