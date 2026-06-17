# Known issues and fixes

Bugs encountered during the Programa Customer.io build-out. Each entry describes the symptom, root cause, and fix.

## 1. Component won't drag onto a page

**Symptom:** Component shows in Insert panel but drop into `<main-layout>` is rejected. Drop cursor shows no drop zone.

**Root cause:** Missing `#root` attribute on the outermost template element.

**Fix:**
```html
<template>
<table #root class="w-100p" ...>
```

`#root` tells Design Studio which element is the component's render root. Without it, the editor doesn't know how to insert the component into the canvas.

## 2. Component renders correctly but tag isn't recognised

**Symptom:** Component pastes in fine, no errors, but instances of the tag in the email don't render properly (e.g. shows blank, or renders a different component).

**Root cause:** Tag name in `presets.content` doesn't match the **Component Tag** field in the Customer.io workspace settings popup.

**Fix:** Open the component's settings popup in CIO (pencil icon next to the component name). Make sure the Component Tag field exactly matches the tag in `presets.content`.

Specific gotcha: when you **copy** an existing component, CIO appends `-copy` to the Component Tag automatically. Your `presets.content` code references the new tag name, but the workspace registration is `<old-tag>-copy`. Rename the Component Tag manually.

## 3. Silent render failure with no error message

**Symptom:** Component appears to save but doesn't render in the preview. No console errors. No visible problem in the code.

**Root cause:** A typo in a closing tag. Specifically: `</target>` instead of `</table>` somewhere in the template causes silent failure.

**Fix:** Skim every closing tag in the template before saving. Pattern-match on the opening tag — every `<table>` needs `</table>`, every `<tr>` needs `</tr>`, every `<td>` needs `</td>`.

## 4. `keyValidator._parse is not a function`

**Symptom:** Console error in CIO editor.

**Root cause:** Malformed or missing prop schema. Usually one of the props is missing `schema:` or has an invalid schema definition.

**Fix:** Check every prop in `Component.defineProps({...})`. Each one needs:
```js
my_prop: {
  label: 'Label',
  schema: Component.props.string().default('value'),   // ← this line must exist
  type: 'text',
}
```

## 5. `<main-layout>` rejecting a child component (misdiagnosis)

**Symptom:** Custom component fails to drop. CIO support sometimes suggests `<main-layout>` has restricted children.

**Root cause:** Misdiagnosis. Programa's `<main-layout>` uses `Component.slots.any()` which accepts ANY child component. The actual failure is usually one of #1, #2, #3 above.

**Fix:** Don't edit `<main-layout>` to add allowed children. Fix the dropped component's `#root`, tag name, or closing tags instead.

## 6. Bullet character renders as `Ã¢ÂÂ¢`

**Symptom:** List bullets show as mangled characters in the rendered email.

**Root cause:** Character encoding mismatch — the bullet character `•` (UTF-8 bytes `E2 80 A2`) was read as Latin-1, producing `Ã¢€¢` or similar.

**Fix:** Use the JavaScript Unicode escape `'•'` instead of literal `•`. The escape is pure ASCII in source, so it can't get re-corrupted by copy-paste:

```js
const markers = ['•','•','•','•','•','•'];
```

## 7. Buttons render stretched / text spread out

**Symptom:** Login or Get started button image renders wider than its content, with text letter-spaced out.

**Root cause:** The `width` attribute on the `<img>` is larger than the natural image dimensions, causing the image to stretch horizontally.

**Fix:** Reduce the `width` attribute to a value smaller or equal to the natural image dimension.

## 8. Mobile rendering doesn't change in CIO preview

**Symptom:** Toggling the mobile/phone icon in CIO's preview pane doesn't show any difference in layout, even though `@media` queries are defined.

**Root cause:** CIO's preview pane doesn't actually apply mobile `@media` queries — it just narrows the iframe.

**Fix:**
- Send a real test email to your phone to verify mobile behaviour.
- Prefer CIO's built-in utility classes (defined in `main-layout.component` at the 851px breakpoint) over custom `@media` queries — they're more reliable.

## 9. Wrong `@media` breakpoint

**Symptom:** Custom `@media (max-width: 480px)` or `(max-width: 600px)` rules don't trigger when expected.

**Root cause:** Programa's master layout uses **851px** as the breakpoint, NOT 480 or 600. CIO's docs default is 600px but Sergey's master layout overrides that.

**Fix:** Use `@media only screen and (max-width: 851px)` if you must write custom media queries. There's also a narrow-mobile breakpoint at **370px** for very small phones (used for `plr-X-370` and `wi-X-370` utility classes).

## 10. Image and card mismatch in half-image testimonial

**Symptom:** Image is shorter than the testimonial card next to it, leaving empty space below the image.

**Root cause:** Image has explicit pixel height (229px), but the card height varies based on whether the `studio` meta slot is filled or empty.

**Fix:** Currently hardcoded at 229px in production. If you want this configurable per-instance, add an `image_height` prop to the row component.

## 11. `Inter500` and `RobotoMono500` are NOT bogus font names

**Symptom:** You see `font-family: ...Inter500` or `...RobotoMono500` in a `font:` shorthand and assume it's a typo or leftover.

**Root cause:** Misunderstanding. These ARE weight triggers, NOT font names. The `main-layout` defines:

```css
[style*="Inter500"]      { font-weight: 500 !important; }
[style*="RobotoMono500"] { font-weight: 500 !important; }
```

So writing `font:700 12px/20px Lucida Console, Monaco, monospace, RobotoMono500;` actually renders weight 500 — the trigger overrides the explicit 700.

**Fix:** Do NOT remove these. They're intentional. If you want a different weight, change the explicit weight in the `font:` shorthand AND remove the trigger.

## 12. `Component Tag` already exists

**Symptom:** Can't create new component because tag is in use.

**Root cause:** A `-copy` suffix or earlier draft of the same tag exists in the workspace.

**Fix:** Either rename the new component's tag, or delete the old one in Design Studio → Components → (find tag) → Delete.

## 13. Drag works in Visual editor but tag in HTML doesn't render

**Symptom:** Pasting `<my-component></my-component>` into HTML view shows empty space.

**Root cause:** Either the tag name is wrong (see #2), or the component hasn't been Published (just Saved).

**Fix:** Open the component in Design Studio. Click **Publish** at the top right. Components must be published to render in emails.

## 14. Backtick characters inside string defaults

**Symptom:** Background colour or text colour doesn't apply. Falls back to transparent / default.

**Root cause:** Default value string contains literal backticks. Example from `image-hero`:

```js
text_color: { schema: Component.props.string().default("`#ffffff`") },
const themes = { light: { bg: "`#ffffff`" }, dark: { bg: "`#1A1916`" } };
```

The backticks become part of the string, so the rendered CSS is `background:\`#ffffff\`;` — invalid, browser falls back.

**Fix:** Remove the backticks from default strings:

```js
text_color: { schema: Component.props.string().default("#ffffff") },
const themes = { light: { bg: "#ffffff" }, dark: { bg: "#1A1916" } };
```

## 15. Wrap + row context key mismatch

**Symptom:** A wrap+row pattern's theme prop on the wrap has no effect on the row — row always renders in its default theme.

**Root cause:** Wrap sets one context key, row reads a different one. Real bug in `bento-trio-wrap` / `bento-trio-card`:

```js
// In bento-trio-wrap:
Component.context.set('product-theme', props.theme);

// In bento-trio-card:
const ctx = Component.context.get('bento-theme') || 'light';   // ← reads different key
```

**Fix:** Use the same context key in both wrap and row. Naming convention: match the family name (e.g. `bento-theme` for the bento family, `hosts-theme` for the hosts family).

## 16. Malformed preset HTML

**Symptom:** Preset inserts unpredictable nesting or fails.

**Root cause:** Missing closing tag in the preset's `content` string. Real bug in `hosts-wrap`:

```js
content: '<hosts-wrap><hosts-row><hosts-row></hosts-wrap>',   // missing </hosts-row>s
```

**Fix:**

```js
content: '<hosts-wrap><hosts-row></hosts-row><hosts-row></hosts-row></hosts-wrap>',
```

## 17. Dead `tag_font_weight` reference in `simple-hero`

**Symptom:** Cosmetic only. The mono tag font weight always defaults to 300, regardless of intent.

**Root cause:** The code references `props.tag_font_weight ?? 300` but `tag_font_weight` is NOT defined in `defineProps`. So it always evaluates undefined → defaults to 300.

**Fix:** Either add `tag_font_weight` to `defineProps` with the desired type and default, OR hardcode the weight in the `tagStyle` template literal.

## 18. `<buttons-section>` is dead markup

**Symptom:** No visible buttons appear in the email header where `<buttons-section></buttons-section>` is in the template.

**Root cause:** A component named `buttons-section` does not exist in the workspace. The tag references nothing and renders as empty.

**Fix (confirmed by CIO agent 2026-06-17):**
- Either remove the `<buttons-section>` tags from all production templates.
- Or build a real `buttons-section` component (probably a Login + Get started header row, mirroring the footer pattern).

Affected templates: newsletter, product launch, reactivation, editorial, blog article (always 2× in a row right after `<serge-logo>`).

## 19. Legacy `serge-` prefixed components alongside non-prefixed equivalents

**Symptom:** Templates use both `<serge-display-hero>` AND `<display-hero>`, both `<serge-simple-hero>` AND `<simple-hero>`, both `<serge-editorial-footer>` AND `<editorial-footer>` — sometimes in the same email.

**Root cause:** Sergey's original components used a `serge-` prefix. Newer versions dropped the prefix. Both exist in the workspace; templates haven't been cleaned up.

**Fix:** Treat the non-prefixed versions as the canonical current ones. Decide with Sergey which prefix-set to keep, delete the others, update templates to use the survivors only. Not blocking but worth tidying.

## 20. CIO's preview pane shows missing slot content as fallback text

**Symptom:** Default slot fallback text shows in production emails because the marketer forgot to fill the slot.

**Root cause:** Slots have fallback content (`<slot name="title">Bring projects to life</slot>`) that displays when the slot is empty. If a marketer drops a component but doesn't edit the slot, the fallback renders.

**Fix:** Either set defaults to obviously-placeholder strings (e.g. "Add your title here") OR validate slots before sending tests. There's no schema-level "required slot" enforcement that we know of in CIO.

## Anti-patterns Claude Code should avoid

- **Don't remove `Inter500` or `RobotoMono500`** from font stacks — they're weight triggers (issue #11)
- **Don't write custom `@media` queries** — use CIO's utility classes (issues #8, #9)
- **Don't use `<ul>` / `<ol>`** for lists — use `<table>` with bullet character (issue #6)
- **Don't forget `#root`** on the outer `<table>` — silent drag failure (issue #1)
- **Don't paste from chat without checking closing tags** — silent render failure (issue #3)
- **Don't use string `"false"` for booleans** in template insertion — use `:prop="false"` (definition vs insertion gotcha)
