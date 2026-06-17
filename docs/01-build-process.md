# Customer.io component build process

The rulebook for every custom component. Hard rules, not guidance.

## The nine steps

### 1. Collect component identity
- **Component tag** (kebab-case, e.g. `feature-points-block`). Must match the Component Tag set in the Customer.io workspace popup.
- **Label** (display name for the Insert panel)
- **Section** (group in the Insert panel)
- **Allowed parents** (default: `['x-section', 'x-box', 'main-layout']`)
- **Preset content** — what gets inserted when dropped (usually just `<tag></tag>`, or `<wrap><row></row></wrap>` for repeatable patterns)

The tag in `presets.content` must EXACTLY match the Component Tag in the workspace. Mismatch = silent renderer failure.

### 2. Determine the visual structure
Need at least one of:
- Figma node ID with `?node-id=X-Y`
- Reference screenshot
- Existing component to clone

From this, identify:
- Layout (vertical stack? side-by-side? grid?)
- Editable content (→ slots)
- Configurable styling (→ props)
- Responsive behaviour
- Hierarchy of standard components vs custom HTML

### 3. Convert to Design Studio architecture

Required file structure:

```
<script>
</script>
<style>   (optional, for scoped styles or media queries)
</style>
<template>
</template>
```

Hard rules:
- Exactly one `<script>`
- Exactly one `<template>`
- Outer wrapper element MUST have `#root` attribute
- Valid props schemas (use `Component.props.string()`, `.boolean()`, `.enum([...])`, `.number()`)
- Valid slot definitions (`Component.slots.text()`, `Component.slots.children([...])`)
- Only supported directives (`#if`, `#each`, `:style`, `:href`, `:class`, `:src`, `:alt`)

**Prefer CIO standard components** for outer layout when possible (`x-section`, `x-row`, `x-column`, `x-image`, `x-cta`, `x-heading-*`, `x-paragraph`). For custom card structures, use raw `<table>` (Sergey's pattern).

### 4. Identify editable properties

| Design element | Property type |
|---|---|
| Plain text | `text` |
| URL | `url` |
| Image source | `media` (with `accept: 'image/*'`) |
| Colour | `color` |
| Number (px) | `number` |
| Single choice | `select` (enum) |
| On/off | `switch` (boolean) |
| Multi-choice / position | `toggle` (enum, fewer options) |

Hard rules:
- Don't guess property types — use the table above.
- Every prop must include a `schema` with a default value.
- Per-theme variants (e.g. light/dark image versions) use paired props: `image_src_light`, `image_src_dark`.

### 5. Add slots for editable content

Text slot:

```js
title: {
  schema: Component.slots.text(),
  marks: ['bold', 'italic', 'underline', 'color', 'link', 'linebreak'],
}
```

Children slot (for wrap+row patterns):

```js
default: {
  schema: Component.slots.children(['my-row-component']),
}
```

Hard rules:
- Use `default` for the single primary slot in wrap components.
- Use unique names for multiple slots (e.g. `title`, `body`, `feature_1`, `feature_2`).
- Never mix text and component slots in the same component — pick one or the other.

### 6. Build editor-safe styling

Design Studio's email render path is restrictive. Therefore:
- **Inline styles only** (in `:style="..."` bindings, not `<style>` block — except for media queries, which are unreliable anyway)
- **Define style objects in `<script>`** to keep the template clean:

```js
const titleStyle = {
  font: '500 20px/28px Inter, Arial, sans-serif',
  color: t.text,
  padding: '0 0 12px',
};
```

Then in template: `<td :style="titleStyle">`.

- **For responsive behaviour, use CIO utility classes** (see `docs/03-cio-syntax.md` for the list). They tap into CIO's master stylesheet and work reliably across email clients.
- **Avoid custom `@media` queries** — they're unreliable in Outlook and can be stripped by CIO's transformer.

### 7. Validate against DS compatibility

Before saving, check:
- Outer wrapper element has `#root` attribute (without it, drop fails silently)
- Component Tag (workspace setting) matches the tag used in `presets.content`
- No broken closing tags (`</target>` instead of `</table>` will fail silently)
- All props have schemas with defaults
- No `props.X` references in script/template for props NOT defined in `defineProps` (dead refs always evaluate undefined)
- All slots have fallback content in `<slot>` tags
- Directives are supported (`#if`, `#each`, `:style`, etc.)
- Component name is kebab-case, not an HTML element, doesn't start with `x-`
- No literal backticks inside default-value strings (e.g. `default("\`#fff\`")` produces invalid CSS at render)
- For wrap+row patterns: the context key set in the wrap matches the key read in the row
- Bullet/special characters use Unicode escapes (`'•'`) not literal pasted characters (encoding-safe across copy-paste)
- Mobile responsiveness uses the CIO utility classes (at 851px breakpoint) — don't write custom `@media` queries

Common error: `keyValidator._parse is not a function` → malformed prop schema. Check every schema definition.

### 8. Output the full component file

Always deliver as a single copy-paste-ready file. No partial snippets. No "just change this line" without including the full file. The marketer pastes once.

### 9. Troubleshoot known failures

If something doesn't render or doesn't drag:
1. **Check `#root`** — missing this is the #1 cause of silent failures.
2. **Check tag name mismatch** — workspace Component Tag must equal `presets.content` tag.
3. **Skim every closing tag** — typos in `</table>` etc. cause silent render failure.
4. **Hard refresh the editor** (Cmd+Shift+R) — CIO caches the component list.
5. **Confirm Section is set** in workspace settings popup, otherwise component may not show in Insert panel.

See `docs/04-known-issues.md` for the full list with fixes.

## Hard constraints

- Follow Customer.io Design Studio documentation strictly.
- Don't invent unsupported APIs.
- Prefer existing component patterns in this repo over inventing new ones.
- Outer wrapper: always 834px max-width.
- Inner content: always 700px max-width.
- Padding pattern: `padding_top` and `padding_bottom` props default to `30px`, applied via inline style on the main padding `<td>`.
- Theme system: object `{ light, dark }` with all colour tokens. Resolved into a `t` const at the top of `<script>`. All inline styles reference `t.X` rather than hardcoded hex.
- Master responsive breakpoint is 851px (not 480 or 600 — that's CIO's docs default, overridden by Sergey's master layout). Narrow-mobile is 370px.
- Don't strip `Inter500` or `RobotoMono500` from font stacks — they're intentional weight triggers (see `docs/04-known-issues.md` #11).
- For wrap+row+card three-level patterns (Bento), use `Component.context.set/get` to broadcast layout state across levels (e.g. `bento-quad` boolean) AND theme state (e.g. `bento-theme`).
