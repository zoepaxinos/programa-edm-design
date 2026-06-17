# Customer.io Design Studio syntax cheatsheet

Quick reference for the Vue-like syntax used in custom components. Use this alongside the existing components in `components/` for working examples.

## File structure

```html
<script>
  // Config, slots, props, theme objects, computed values
</script>

<style>
  /* Optional. CIO transformers may strip <style> blocks during email rendering;
     prefer inline styles via :style binding. Some components use it for things
     the transformer permits (e.g. @import Google Fonts, scoped pseudo-class rules). */
</style>

<template>
  <!-- HTML markup with bindings and directives -->
</template>
```

## Config

```js
export const config = {
  label: 'Display name',                              // Shows in Insert panel
  allowedParents: ['x-section', 'x-box', 'main-layout'], // Where it can be dropped
  presets: [
    {
      icon: 'title',                                  // Material icon name
      label: 'Display name',                          // Same as label usually
      content: '<my-component></my-component>',       // What gets inserted on drop
      section: 'Copy',                                // Group in Insert panel
    },
  ],
};
```

For wrap+row patterns:

```js
content: '<my-wrap><my-row></my-row></my-wrap>',
```

For child components (rows that go inside wraps), `allowedParents` is set to the wrap's tag and `presets` is omitted (children are inserted via the wrap's preset, not independently):

```js
allowedParents: ['my-wrap'],
// No `presets`
```

### Presets with prop overrides

A preset can set prop values on the component at insertion time using `#set:propname="value"`:

```js
presets: [
  {
    label: 'Bento Quad (2x2)',
    content: '<bento-trio-wrap #set:quad_layout="true">...</bento-trio-wrap>',
    section: 'Content',
  },
],
```

This is how the Bento has two presets (Trio and Quad) using the same wrap with different default props.

## Slots — editable content

### Text slots

```js
export const slots = Component.defineSlots({
  title: {
    schema: Component.slots.text(),
    marks: ['bold', 'italic', 'underline', 'color', 'link', 'linebreak'],
  },
});
```

Marks control what inline formatting the marketer can apply. Common combos:
- Headings: `['bold', 'italic', 'underline', 'color', 'linebreak']` (no link)
- Body: `['bold', 'italic', 'underline', 'color', 'link', 'linebreak']`
- Small captions / list items: `['bold', 'italic']`
- Button text: `['bold']`

Render in template (DEFINITION syntax):

```html
<slot name="title">Default fallback text</slot>
```

### Children slots (wrap patterns)

```js
export const slots = Component.defineSlots({
  default: {
    schema: Component.slots.children(['my-row-component']),
  },
});
```

Render in template:

```html
<slot />
```

## Props — configurable styling

Each prop has a schema and a UI type:

```js
export const props = Component.defineProps({
  theme: {
    label: 'Color theme',
    schema: Component.props.enum(['light', 'dark']).default('light'),
    type: 'select',
    options: [
      { label: 'Light', value: 'light' },
      { label: 'Dark',  value: 'dark'  },
    ],
  },
  show_title: {
    label: 'Show title',
    schema: Component.props.boolean().default(true),
    type: 'switch',
  },
  marker_style: {
    label: 'Marker style',
    schema: Component.props.enum(['bullets','numbers']).default('bullets'),
    type: 'toggle',                                       // toggle = enum w/ few opts
    options: [
      { label: 'Bullets •',  value: 'bullets' },
      { label: 'Numbers 1.', value: 'numbers' },
    ],
  },
  padding_top: {
    label: 'Padding top (px)',
    schema: Component.props.number().default(30),
    type: 'number',
  },
  overlay_opacity: {
    label: 'Overlay opacity',
    schema: Component.props.number().default(20),
    type: 'slider',                                       // range slider
    min: 0,
    max: 80,
    step: 5,
    helpText: 'Dark overlay over the entire image (0 = none)',
  },
  button_link: {
    label: 'Button link',
    schema: Component.props.string().default('https://app.programa.design/'),
    type: 'url',
  },
  image_src: {
    label: 'Image',
    schema: Component.props.string().default(''),
    type: 'media',
    accept: 'image/*',
  },
  bg_color: {
    label: 'Background colour',
    schema: Component.props.string().optional(),
    type: 'color',
  },
  border_radius: {
    label: 'Border radius (px)',
    schema: Component.props.number().default(8),
    type: 'number',
    hidden: (props) => props.full_width,                  // conditional visibility
  },
});
```

**Conditional visibility:** `hidden: (props) => props.full_width` hides this prop from the right-hand panel when `full_width` is on. Useful for props that don't make sense in certain configurations.

Use props in template via `props.X`:

```html
<a :href="props.button_link" target="_blank">Click</a>
<img :src="props.image_src" :alt="props.image_alt" />
```

## Directives

### `#root` — REQUIRED

The outermost element in `<template>` must have `#root`:

```html
<template>
<table #root class="w-100p" width="834" ...>
  ...
</table>
</template>
```

Without `#root`, drag-and-drop fails silently.

### `#if` — conditional render

```html
<tr #if="props.show_button">
  <td>...</td>
</tr>
```

Expression can use props, computed consts, comparisons:

```html
<tr #if="n >= 3">
<tr #if="props.theme === 'dark'">
<tr #if="props.show_title && props.use_inter_title">
<a #if="hasLink" :href="props.image_link">  <!-- branch -->
<div #if="!hasLink">                          <!-- alt branch -->
```

### `#each` — loops

```html
<fragment #each="cell in cell_order">
  <th #if="cell === 'image'">...</th>
  <th #if="cell === 'gap'">...</th>
  <th #if="cell === 'content'">...</th>
</fragment>
```

When using `#each`, declare a placeholder `let cell = '';` in `<script>` to satisfy the editor's type checker.

### Style and attribute binding

```html
<td :style="myStyleObject">                    <!-- Object reference -->
<td :style="`padding:${X}px; color:${t.text};`"> <!-- Template literal -->
<td :class="{ 'l-white': props.theme === 'dark' }"> <!-- Conditional class -->
<a :href="props.url" target="_blank">
<img :src="props.src" :alt="props.alt" />
```

## Definition vs Insertion syntax — REMEMBER THE DIFFERENCE

These are two different worlds. Mixing them up is a common bug.

### Inside the component (DEFINITION — what the COMPONENT FILE looks like):

```html
<slot name="title">Default fallback text</slot>            <!-- defines an editable text region -->
<slot />                                                    <!-- defines the default children slot -->
```

### In email markup (INSERTION / USAGE — what an EMAIL TEMPLATE looks like):

```html
<my-component
  prop_name="string value"
  :bool_prop="true"            <!-- with colon = JS expression -->
  :number_prop="20"
  #set:other_prop="value"      <!-- alternative prop-set syntax -->
>
  <fragment #slot="title">Actual content for the title slot</fragment>
  <fragment #slot="body">Actual content for the body slot</fragment>
</my-component>
```

**Boolean-string gotcha:** without the `:` prefix, `prop="false"` is the **string** `"false"` (which is truthy). Always use `:prop="false"` or `:prop="true"` for booleans.

## Theme system pattern

```js
const themes = {
  light: { bg: '#fff', text: '#1A1916' },
  dark:  { bg: '#1A1916', text: '#fff' },
};

const currentTheme = themes[props.theme] || themes['light'];
const t = currentTheme;
```

For wrap+row patterns, the wrap broadcasts the theme via context:

```js
// In wrap component:
Component.context.set('my-theme-key', props.theme);

// In row component:
const ctx = Component.context.get('my-theme-key') || 'light';
const t = themes[ctx] || themes['light'];
```

## CIO master stylesheet — utility classes

Defined in `main-layout.component`. These trigger inside the 851px breakpoint (the master mobile breakpoint) unless noted otherwise.

### Width (mobile)
`w-50p` (50%) · `w-100p` (100%) · `w-a` (auto) · `w-2p` · `w-32p` · `w-7` · `w-8` · `w-10` · `w-15` · `w-130` · `w-135` · `w-176`

### Image width (mobile)
`wi-100p` (100%) · `wi-25` · `wi-75` · `wi-85` · `wi-100` · `wi-110` · `wi-122` · `wi-141` · `wi-144` · `wi-152` · `wi-155` · `wi-156`

Narrow-mobile-only (370px breakpoint): `wi-25-370` · `wi-45-370` · `wi-75-370`

### Image height (mobile)
`hi-30`

### Height (mobile)
`h-107` · `h-140` · `h-150` · `h-200`

### Padding (mobile)
`p-0`

`plr-0` · `plr-5` · `plr-15` · `plr-20` — left+right padding

`ptb-10` · `ptb-15` · `ptb-20` · `ptb-25` · `ptb-30` — top+bottom

`pt-5` · `pt-10` · `pt-15` · `pt-20` · `pt-25` · `pt-30` — top only

`pb-0` · `pb-5` · `pb-10` · `pb-15` · `pb-20` · `pb-25` · `pb-30` — bottom only

`pr-5` — right only

`pl-5` — left only

Narrow-mobile-only (370px): `plr-5-370` · `plr-10-370` · `plr-15-370`

### Font size (mobile)
`fs-8` · `fs-9` · `fs-10` · `fs-12` · `fs-14` · `fs-16` · `fs-17` · `fs-18` · `fs-20` · `fs-22` · `fs-23` · `fs-36` · `fs-44` · `fs-45`

### Line height (mobile)
`lh-13` · `lh-16` · `lh-20` · `lh-21` · `lh-22` · `lh-23` · `lh-24` · `lh-25` · `lh-27` · `lh-28` · `lh-37` · `lh-45` · `lh-48`

### Layout (mobile)
- `tflex` — `display:block; width:100%` (collapses table cells to vertical stack)
- `thold` — `display:table; width:100%` (table-row wrapper for thead/tfoot/trow trio)
- `thead` — `display:table-header-group; width:100%` (becomes the FIRST cell on mobile)
- `trow` — `display:table-row; width:100%` (collapsible spacer cell)
- `tfoot` — `display:table-footer-group; width:100%` (becomes the LAST cell on mobile)
- `t-c` — `float:none; margin:0 auto` (centre)
- `ta-c` — `text-align:center`
- `ta-l` — `text-align:left`
- `f-l` — `float:left`
- `hm` — `display:none; width:0; height:0; padding:0; font-size:0; line-height:0` — **hide on mobile**

### Borders (mobile)
- `bb-c` — `border-bottom:2px solid #EAEAEA`
- `bb-c-1` — `border-bottom:1px solid #EAEAEA`
- `bt-d-1` — `border-top:1px dashed #EEECE6`
- `b-r-n` — `border-right:none` (used to remove dividers when cells reflow)

### Max width (mobile)
`maxw-327` · `maxw-340` · `maxw-410` · `maxw-440`

### Link colour overrides
- `l-white` — link colour `#fff` (apply when parent is dark theme)
- `l-dark` — link colour `#000`
- `l-gray` — link colour `#8C8C8A` (used in editorial-footer and footer-new dark variant)

### Letter spacing (mobile)
`ls-0m3p` (0.3px) · `ls-m02p` (-0.2px)

### Animation (always-on, not breakpoint-gated)
- `active-i a:hover` — opacity 0.8 transition on `a` inside the class
- `active-t td:hover` — same on `td`
- `h-u a` — text-decoration none; `:hover` adds underline
- `ns span, .ns a` — colour inherit, no underline

## Standard components (built into CIO)

Prefer these over raw HTML where they fit:
- `<x-base>` — the email root (only used in master-layout)
- `<x-head>` — the `<head>` substitute (only used in master-layout)
- `<x-section>` — outer section container
- `<x-row>` — row container
- `<x-column>` — column container
- `<x-image>` — image element
- `<x-cta>` — call-to-action button
- `<x-heading-1>` through `<x-heading-6>` — semantic headings
- `<x-paragraph>` — body paragraph

For complex layouts that need explicit table-based structure (cards, half-image testimonials, etc.), raw `<table>` is the working pattern Sergey uses.

## Things to avoid

- `<ul>` and `<ol>` lists — unreliable in Outlook. Use `<table>` with bullet character `•` (encoded JS escape, encoding-safe) in a separate cell.
- Custom `<style>` block with `@media` queries — CIO may strip them. Use utility classes instead.
- Browser storage APIs (`localStorage`, `sessionStorage`) — not supported in email rendering.
- SVG images — supported in modern clients but Outlook on Windows can't render them. Use 2x PNGs instead.
- `object-fit: cover` for Outlook — supported in modern clients but Outlook will stretch. Either accept the trade-off or upload images already cropped to target dimensions.
- Literal backticks inside default-value strings — they become part of the string and produce invalid CSS. Real bug we hit in `image-hero`: `default("\`#ffffff\`")` should have been `default("#ffffff")`.
