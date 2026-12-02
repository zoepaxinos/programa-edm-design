# Programa email components — Claude Code context

You are helping the Programa marketing team build custom email components for **Customer.io's Design Studio**. This repo contains every working component in Programa's production CIO workspace, the build process, the design tokens, and the known gotchas. Use it as your source of truth for any new component design brief.

## What this repo is

Programa migrated email from HubSpot to Customer.io in mid-2026. Components are written in Customer.io's Vue-like Design Studio syntax. Each component lives in `components/` as a single file containing `<script>`, optional `<style>`, and `<template>` sections.

Marketers paste these into the Customer.io code editor to register them, then drag-and-drop into emails or edit them as instances inline.

## What to read first

When asked to build a new component, read these in order:

1. `docs/01-build-process.md` — the nine-step process and hard rules
2. `docs/02-design-tokens.md` — brand colours, fonts, spacing, button styles, category-pill palettes, Figma image specs
3. `docs/03-cio-syntax.md` — directive cheatsheet, slot/prop syntax, full utility class list, insertion vs definition syntax
4. `docs/04-known-issues.md` — every bug encountered during the build-out and its fix
5. `docs/07-composition-patterns.md` — how components are sequenced into full emails. The canonical pattern + email-type variations
6. `components/` — every existing component as a reference. **Each `.component` file starts with a header comment block that describes what the block is for, when to use it, and how it relates to sibling blocks.** Read the header before reusing.
7. `components/example-template-*.html` — six real-world template compositions showing how the library composes together.

When asked to build a new full email (not a component, but a composition of existing components):

- Start with `docs/07-composition-patterns.md` to pick the right sequence.
- Open the matching `components/example-template-*.html` and start from there — don't build from scratch.

When asked to read, edit, or update an actual Customer.io broadcast / draft / campaign:

8. `docs/06-cio-mcp-setup.md` — how Claude pairs with Customer.io's MCP server. The repo gives you the component conventions; the MCP gives you read/write access to the actual CIO data. You need both.

## How to build a new component

1. **Read the brief.** Marketer will typically point at a Figma node and describe the intent.
2. **Pull the Figma design** via the Figma MCP (`get_design_context`, `get_variable_defs`, `get_screenshot`).
3. **Identify the closest existing pattern** in `components/`. Reuse its structure.
4. **Apply the hard rules from `docs/01-build-process.md`**:
   - `#root` on the outer `<table>`
   - `config.label` + `allowedParents: ['x-section', 'x-box', 'main-layout']` + `presets` (with `icon`, `section`)
   - Component tag in `presets.content` must match the Component Tag set in the Customer.io workspace settings popup
   - Outer wrapper at 834px max-width, inner content at 700px max-width
   - Theme system: object `{ light, dark }` resolved into a `t` const for use in inline styles
   - Use CIO utility classes for mobile responsiveness — the master breakpoint is **851px**, narrow mobile is 370px
5. **Test for the silent-failure causes**:
   - Missing `#root` on outer table
   - Broken closing tag (`</target>` instead of `</table>` — a real bug we hit)
   - Component tag mismatch between code and workspace
   - Backticks inside default-value strings (e.g. `default("\`#ffffff\`")` — happened in `image-hero`)
6. **Deliver as a single copy-paste block**, written to a file in `components/`. Do not split across snippets.

## Design conventions

### Typography

- **Headings** — Inter Medium 20px/28px (Inter) OR Times New Roman 400 32px/40px (when an "editorial" serif feel is wanted)
- **Body** — Inter Regular 16px/24px
- **Meta / captions** — Lucida Console / monospace 12px/20px uppercase

Standard font stacks (use these verbatim):

```
'Inter', Arial, sans-serif
'Times New Roman', Times, serif
'Lucida Console', Monaco, monospace
```

**`Inter500` and `RobotoMono500` weight-triggers.** The master-layout CSS defines attribute selectors:

```css
[style*="Inter500"]    { font-weight: 500 !important; }
[style*="RobotoMono500"] { font-weight: 500 !important; }
```

So writing `font:700 12px/20px Lucida Console, Monaco, monospace, RobotoMono500;` actually renders weight 500 (the trigger overrides the explicit 700). These look like bogus font names but are intentional weight controls — **don't remove them.**

The Programa brand uses Rhymes Display in Figma but it is NOT loaded as a web font in Customer.io — Times New Roman is the safe email substitute. Cormorant Garamond is an alternative if a thin/light weight is wanted.

### Colour

- Light theme bg: `#FFFFFF`. Dark theme bg: `#1A1916`.
- Light body text: `#1A1916`. Dark body text: `#FFFFFF`.
- Muted/meta text: `#7B736C` light, `#959493` dark.
- Footer subtle text: `#AAA59C`.
- Card bg: `#FCFBF9` light, `#2B2926` dark.
- Card border: `rgba(26,26,26,0.08)` light, `rgba(255,255,255,0.08)` dark.
- Yellow accent button: `#FDFFA2` with border `rgba(229,225,146,0.8)`.

### Buttons

White / dark / yellow variants documented in `docs/02-design-tokens.md`. Standard pattern: rounded 6 or 8px, subtle shadow border via `box-shadow: 0 1px 2px 0 rgba(0,0,0,0.12), 0 0.75px 0 0 rgba(255,255,255,0.4)`, Inter 16px text, padding `6px 10px`, line-height `22px`.

### Spacing

Padding props (`padding_top`, `padding_bottom`) default to `30px`. Inner content rhythm uses 12px between elements within a content group, 20px between content groups.

## CIO workspace gotchas (read before debugging)

- **Drag-and-drop fails silently** when `#root` is missing on outer `<table>` element.
- **`<main-layout>` accepts anything** via `Component.slots.any()` — it does NOT restrict children. If a drop fails, the cause is in the component being dropped, not in `main-layout`.
- **`componentType: 'block'` is undocumented but optional** — Sergey's working components don't use it. Don't add unless CIO support explicitly says to.
- **CIO's preview pane doesn't simulate mobile** for `@media` queries — drag-and-drop view appears desktop-only. Real test sends are the only way to confirm mobile rendering.
- **Custom `@media` queries are unreliable** — prefer CIO's built-in utility classes (defined in `main-layout.component`) which tap into the master stylesheet at 851px breakpoint.
- **Component tag = code tag = workspace tag.** The Component Tag set in CIO's popup must match the tag used in `presets.content` and in any `<my-tag>` references. Mismatch = silent renderer failure. Copying an existing component appends `-copy` automatically — rename manually.

## CIO syntax — the essential cheatsheet

### Inside the component (DEFINITION):

```html
<slot name="title">Default fallback text</slot>            <!-- editable text region -->
<slot />                                                    <!-- default children slot -->
<tr #if="props.show_button">…</tr>                          <!-- conditional render -->
<fragment #each="cell in cell_order">…</fragment>           <!-- loop -->
<td :style="myStyleObject">                                 <!-- style binding -->
<td :class="{ 'l-white': props.theme === 'dark' }">         <!-- conditional class -->
<a :href="props.url" target="_blank">                       <!-- attribute binding -->
```

### In email markup (INSERTION / USAGE):

```html
<my-component
  prop_name="string value"
  :bool_prop="true"            <!-- with colon = JS expression -->
  :number_prop="20"            <!-- with colon = JS expression -->
  #set:other_prop="value"      <!-- alternative prop-set syntax -->
>
  <fragment #slot="title">Actual content for the title slot</fragment>
  <fragment #slot="body">Actual content for the body slot</fragment>
</my-component>
```

**Boolean-string gotcha:** without the `:` prefix, `prop="false"` is the **string** `"false"` (truthy). Always use `:prop="false"` for booleans.

## Advanced patterns in the library

- **Wrap + row pattern** — for repeatable child cards sharing a parent theme. Wrap uses `Component.slots.children([row-tag])` and `Component.context.set('key', value)`. Row reads `Component.context.get('key')`. See `hosts-wrap` / `hosts-row`, `banner-wrap` / `banner-row`, etc.
- **Wrap + row + card (three levels)** — Bento pattern. Wrap broadcasts layout + theme context, row arranges cards, card renders the actual content. See `bento-trio-wrap` / `bento-trio-row` / `bento-trio-card`.
- **Theme inversion in callouts** — banner-row inverts the parent theme (light parent → dark card, dark parent → light card) for high-contrast attention. See `banner-row`.
- **Conditional prop visibility** — `hidden: (props) => props.full_width` hides a prop from the right-hand panel based on other prop values. See `image-block`, `image-hero`.
- **Type:slider** — `type: 'slider'` with `min`, `max`, `step`, `helpText` renders a range slider. See `image-hero` overlay opacity.
- **Conditional Google Fonts load** — `<link #if="useMonoTag" href="...">` loads a web font only when needed. See `simple-hero`.
- **globalStyles references** — `:pill_bg="globalStyles.colors.pillbusinessbg_4c0692c2dae8"` binds a prop to a CIO workspace-level token. The four category-pill palettes (Webinar / Business / New / Industry update) live as globalStyles tokens — see `docs/02-design-tokens.md` for the full token IDs and `example-template-blog-article.html` for the binding pattern.

## File naming

Component files use the `.component` extension (or `.notes.md` for prop-only documentation). The file name should match the Component Tag in CIO. Tags should be lowercase kebab-case, multi-word. Avoid `x-` prefix (reserved for CIO standard components).

## When to stop and ask the user

- Brand asset URLs (icon images, logos) not in this repo
- Whether a new component should be a single block or a wrap + row pattern
- Section assignment in CIO workspace settings (set in the popup, not code)
- Whether to use legacy `serge-` prefixed components or the newer non-prefixed equivalents (see "Legacy duplicates" below)

## Legacy duplicates in production

Some components exist in **both** a `serge-` prefixed legacy version AND a non-prefixed current version, used side by side in templates:

- `<simple-hero>` AND `<serge-simple-hero>`
- `<display-hero>` AND `<serge-display-hero>`
- `<editorial-footer>` AND `<serge-editorial-footer>`

Templates sometimes use both. Treat the non-prefixed versions as the canonical current ones. Cleanup is a Sergey conversation, not a Claude Code one.

## Editing Customer.io data — pair this repo with the CIO MCP server

If the user asks you to read/edit an actual broadcast, draft, or campaign in Customer.io (not just build a new component), you need:

- **This repo** for component conventions (so you know what valid markup looks like)
- **Customer.io's MCP server** for access to the actual CIO workspace (so you can read/write the data)

Without the MCP, you can only produce paste-ready component code — you can't apply it to a real CIO broadcast. Without this repo, the MCP gives you raw access but you'd be guessing at the right markup shape (a real failure mode — see `docs/06-cio-mcp-setup.md` for an example).

If you find yourself reasoning about `body_json`, `bodySource`, `envelopeDetails`, or other CIO-internal field names, the user likely has the MCP installed already. Confirm by asking what tools you have access to, and if the MCP is connected, use it. If they ask about installing the MCP, point them at `docs/06-cio-mcp-setup.md`.

## What's in `components/`

Twenty-four production components, five `~Generic~`-family components, six example template compositions, and one prop-reference notes file. See `README.md` for the human-facing index of what each one does.

Components by section:
- **Header / hero**: `logo`, `simple-hero`, `display-hero`, `image-hero`
- **Copy / text**: `text`, `text-points`
- **Image**: `image-block`, `image-feature-list`
- **Callout**: `tip`, `banner-wrap` + `banner-row`
- **Testimonial / hosts**: `hosts-wrap` + `hosts-row`, `half-image-testimonial-wrap` + `half-image-testimonial-row`
- **Product**: `two-products-and-details-wrap` + `two-products-and-details-row`, `bento-trio-wrap` + `bento-trio-row` + `bento-trio-card`
- **Content**: `webinar-details`
- **Footer**: `footer`, `editorial-footer`
- **Master layout**: `main-layout` (the base `<x-base>` wrapper holding global CSS and the slot for everything)
- **~Generic~ family** (coexist with originals, not replacements): `editorial-hero-generic` (↔ `display-hero`), `simple-hero-generic` (↔ `hero-simple`), `text-generic` (↔ `text`), `text-and-list-generic` + `text-and-list-generic-item` (↔ `text-points`). Synced from live CIO 2 Dec 2026. Note: `text-generic` and `text-and-list-generic` have no `#root` on the outer table.
