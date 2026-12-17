---
title: "remix-run/remix ui@0.16.0 released"
url: "https://github.com/remix-run/remix/releases/tag/ui%400.16.0"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "remix"]
date: "2026-12-17T06:19:14Z"
metadata:
  repo: "remix-run/remix"
  version: "ui@0.16.0"
---

# remix-run/remix ui@0.16.0 released

> Source: github-releases | Category: changelog | 2026-12-17T06:19:14Z

## remix-run/remix — ui@0.16.0

### Minor Changes

- `anchor()` from `@remix-run/ui/anchor` now accepts `preferStablePlacement: true` to keep a floating surface on its resolved placement across updates while it still fits, flipping again only if that side overflows. This prevents resizing surfaces such as filtered suggestion lists from jumping back and forth across their anchor while open. Calling cleanup and running `anchor()` again starts from the requested `placement`. ([#12551](https://github.com/remix-run/remix/pull/12551))

  `@remix-run/ui/combobox` enables `preferStablePlacement` by default so filtering an open list near the bottom of the viewport no longer flips it back below the input.

  ```tsx
  import { anchor } from '@remix-run/ui/anchor'

  let cleanup = anchor(surface, input, {
    placement: 'bottom-start',
    preferStablePlacement: true,
  })
  ```

- Added `@remix-run/ui/autocomplete` with providers and mixins for free-text inputs with popup suggestions and consumer-owned filtering. ([#12524](https://github.com/remix-run/remix/pull/12524))

  Use `autocomplete.Context` with `onQueryChange(query, signal)` for synchronous or async search with automatic cancellation of superseded requests, alongside `autocomplete.input()`, `autocomplete.clear()`, `autocomplete.popover()`, `autocomplete.list()`, and `autocomplete.option()`.

- Added `@remix-run/ui/button` with the `button()` mixin for accessible button behavior on native `<button>` elements and other elements. ([#12482](https://github.com/remix-run/remix/pull/12482))

  `button()` detects the element type to apply the right semantics and keyboard activation automatically, adds `data-disabled` for consistent styling, and supports `focusableWhenDisabled` so disabled buttons can stay in the tab order and receive hover events (such as during loading states or alongside tooltips) while blocking interaction.

  ```tsx
  import { css, on } from 'remix/component'
  import { button } from '@remix-run/ui/button'

  function SaveButton() {
    return () => (
      <button
        disabled={pending}
        mix={[
          button({ focusableWhenDisabled: true }),
          on('click', save),
          css({ '&[data-disabled]': { opacity: 0.5 } }),
        ]}
      >
        {pending ? 'Saving…' : 'Save changes'}
      </button>
    )
  }
  ```

- Added `@remix-run/ui/tooltip` with providers and mixins for hover and focus tooltips. ([#12278](https://github.com/remix-run/remix/pull/12278))

  `tooltip.Context` and `tooltip.GroupContext` coordinate hover delays, immediate keyboard `:focus-visible` opening, warm group transitions, and dismiss handling across `tooltip.trigger()`, `tooltip.popup()`, and `tooltip.arrow()`.

### Patch Changes

- Bumped `@remix-run/*` dependencies:
  - [`component@1.5.0`](https://github.com/remix-run/remix/releases/tag/component@1.5.0)
