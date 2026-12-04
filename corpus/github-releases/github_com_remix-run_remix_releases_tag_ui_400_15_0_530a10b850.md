---
title: "remix-run/remix ui@0.15.0 released"
url: "https://github.com/remix-run/remix/releases/tag/ui%400.15.0"
source: "github-releases"
category: "changelog"
tags: ["github", "release", "changelog", "remix"]
date: "2026-12-04T08:59:10Z"
metadata:
  repo: "remix-run/remix"
  version: "ui@0.15.0"
---

# remix-run/remix ui@0.15.0 released

> Source: github-releases | Category: changelog | 2026-12-04T08:59:10Z

## remix-run/remix — ui@0.15.0

### Minor Changes

- BREAKING CHANGE: Popovers, menus, selects, and comboboxes now render ordinary DOM elements instead of native top-layer popovers. Use the matching Portal component to escape clipping ancestors, and wrap each popup surface in its matching context component, as shown below. The context is required for inline rendering too. ([#12170](https://github.com/remix-run/remix/pull/12170))

  Replace `:popover-open` styles with `[data-state="open"]`. Use `[data-open]` for styles that should remain during exit animations. Native `beforetoggle` and `toggle` events no longer fire.

  Place the surface context inside the Portal. Omit the Portal when the surface can remain inline.

  Popovers:

  ```diff
   import * as popover from '@remix-run/ui/popover'

   <popover.Context>
     <button mix={popover.anchor({ placement: 'bottom-start' })}>Open popover</button>
  -  <div mix={popover.surface({ open, onHide })}>Content</div>
  +  <popover.Portal>
  +    <popover.SurfaceContext>
  +      <div mix={popover.surface({ open, onHide })}>Content</div>
  +    </popover.SurfaceContext>
  +  </popover.Portal>
   </popover.Context>

   const surfaceStyle = css({
  -  '&:popover-open': { opacity: 1 },
  +  '&[data-state="open"]': { opacity: 1 },
   })
  ```

  Menus:

  ```diff
   import * as menu from '@remix-run/ui/menu'

   <menu.Context label="Menu">
     <button mix={menu.trigger()}>Open menu</button>
  -  <div mix={menu.popover()}>
  -    <div mix={menu.list()}>{/* Items */}</div>
  -  </div>
  +  <menu.Portal>
  +    <menu.PopoverContext>
  +      <div mix={menu.popover()}>
  +        <div mix={menu.list()}>{/* Items */}</div>
  +      </div>
  +    </menu.PopoverContext>
  +  </menu.Portal>
   </menu.Context>
  ```

  Selects no longer need a separate `popover.Context`. Replace it with `select.PopoverContext` around the popup surface:

  ```diff
  -import * as popover from '@remix-run/ui/popover'
   import * as select from '@remix-run/ui/select'

   <select.Context defaultLabel="Choose">
     <button mix={select.trigger()} />
  -  <popover.Context>
  -    <div mix={select.popover()}>
  -      <div mix={select.list()}>{/* Options */}</div>
  -    </div>
  -  </popover.Context>
  +  <select.Portal>
  +    <select.PopoverContext>
  +      <div mix={select.popover()}>
  +        <div mix={select.list()}>{/* Options */}</div>
  +      </div>
  +    </select.PopoverContext>
  +  </select.Portal>
   </select.Context>
  ```

  Comboboxes:

  ```diff
   import * as combobox from '@remix-run/ui/combobox'

   <combobox.Context>
     <input aria-label="Combobox" mix={combobox.input()} />
  -  <div mix={combobox.popover()}>
  -    <div mix={combobox.list()}>{/* Options */}</div>
  -  </div>
  +  <combobox.Portal>
  +    <combobox.PopoverContext>
  +      <div mix={combobox.popover()}>
  +        <div mix={combobox.list()}>{/* Options */}</div>
  +      </div>
  +    </combobox.PopoverContext>
  +  </combobox.Portal>
   </combobox.Context>
  ```

  DOM events, form ownership, and inherited styles follow the Portal destination.

  Popups no longer use the browser's top layer. Wrap your app content in an element with `css({ isolation: 'isolate' })` so popups portaled to `document.body` appear above the app's z-index layers. For other layering setups, `--rmx-layer-base` can optionally raise the dialog and popup stack. It defaults to `0`.

- BREAKING CHANGE: Removed the selection flash from `select`, `combobox` and `listbox`, along with APIs for delaying selection feedback. ([#12262](https://github.com/remix-run/remix/pull/12262))

  #### Select and Combobox

  `select` and `combobox` now show the chosen label while the popup starts closing, without waiting for a selection flash or label delay. Their change events fire after the displayed label and hidden form value update, so handlers can read the new value from `FormData` before closing finishes. `combobox` also selects the input text immediately.

  `select.Context` no longer accepts `labelSw
