# New component brief template

Use this template when briefing Claude Code (or any AI) to build a new component. Filling in every section dramatically improves the quality of the first draft.

## Brief format

Copy this template, fill in each section, paste into Claude Code along with this repo.

---

### 1. Component identity

- **Component name (display label):** [e.g. "Quote Card"]
- **Component tag (kebab-case, must be unique):** [e.g. `quote-card`]
- **Section in Insert panel:** [e.g. "Testimonial", "Copy", "Hero", "Callout", "Footer"]
- **Icon (Material Icons name):** [e.g. `format_quote`, `title`, `image`]

### 2. Visual source

- **Figma URL with `?node-id=X-Y`:** [paste full URL with node parameter]
- **Or screenshot:** [attach]
- **Reference component in this repo (closest match):** [e.g. "Similar to `text-points.component` but no list"]

### 3. Layout

- **Vertical stack / side-by-side / grid:**
- **Outer wrapper width:** 834px (standard)
- **Inner content width:** 700px (standard, unless brief overrides)
- **Number of distinct content rows:**
- **Anything floats or overlaps?**

### 4. Editable content (→ slots)

List each piece of text the marketer should be able to edit on the canvas:

- [ ] **title** — what's the default text? Which inline marks allowed (bold/italic/link)?
- [ ] **body** — what's the default text? Which marks?
- [ ] **button_text** — default text?
- [ ] ...

### 5. Configurable styling (→ props)

List each control that should appear in the right-hand panel:

- [ ] **theme** — light/dark toggle?
- [ ] **show_X** — toggles to hide/show parts of the component?
- [ ] **image** — needs media upload?
- [ ] **image_alt** — alt text?
- [ ] **button_link** — URL?
- [ ] **colour overrides** — any colour prop?
- [ ] **padding_top / padding_bottom** — always include for layout flexibility
- [ ] **font choice** — Inter vs Times option?
- [ ] **alignment** — left vs centre toggle?
- [ ] ...

### 6. Theme tokens

Which colour tokens does this component use? Reference `docs/02-design-tokens.md`. Examples:

- Background: `bg` light `#FFFFFF` / dark `#1A1916`
- Text: `text` light `#1A1916` / dark `#FFFFFF`
- Card background: `card_bg` light `#FCFBF9` / dark `#2B2926`
- Border: `card_border` light `rgba(26,26,26,0.08)` / dark `rgba(255,255,255,0.08)`

### 7. Responsive behaviour

- **What should change on mobile?**
  - Tighter padding?
  - Hide any element?
  - Stack side-by-side layouts vertically? (use `thead` / `tfoot` / `trow` classes)
  - Shrink fonts? (use `fs-X lh-Y` mobile classes)
- **What's the mobile breakpoint?** CIO defaults to 600px.

### 8. Edge cases / variations

- **Is this a wrap+row pattern** (repeatable child cards)? → Build two components: wrap with `Component.slots.children([...])` + row with `allowedParents: ['wrap-tag']` and theme reading from context.
- **Are there per-instance variations** beyond what props can handle? → If yes, document them.
- **Outlook-safe?** Most cards work in Outlook; `object-fit:cover`, `border-radius` on `<img>`, and `box-shadow` won't render — accept the graceful degradation.

### 9. Acceptance criteria

What does "done" look like?

- [ ] Drops into `<main-layout>` via drag-and-drop without error
- [ ] All slots are editable inline on the canvas
- [ ] All props are visible and functional in the right-hand panel
- [ ] Light and dark themes both render correctly
- [ ] Looks correct in CIO's preview pane
- [ ] Looks correct in a real test send to Gmail
- [ ] Looks correct in a real test send to iOS Mail
- [ ] Looks correct in Outlook (graceful degradation OK)

---

## Example brief: Quote Card

For reference, here's what a filled-in brief looks like:

### 1. Component identity

- **Component name:** Quote Card
- **Component tag:** `quote-card`
- **Section:** Testimonial
- **Icon:** `format_quote`

### 2. Visual source

- **Figma URL:** `https://www.figma.com/design/RJTFhk5zmNlDhAeyCPPakV/Email-Re-design-Briefing?node-id=2608-2456`
- **Reference component:** Similar to `tip.component` but with a quote at the top, centred, and an author byline at the bottom

### 3. Layout

- Vertical stack, single content column
- Outer wrapper 834px, inner 700px (standard)
- 2 content rows: quote (large), author byline (small, monospace)

### 4. Editable content (slots)

- **quote** — default: `"Programa transformed how we run our studio."` — marks: bold, italic, color, linebreak
- **author** — default: `Sarah, Studio Foundr` — marks: bold, italic

### 5. Configurable styling (props)

- **theme** — light/dark select
- **padding_top / padding_bottom** — default 30
- **show_quotation_marks** — switch, default true (toggles decorative " around the quote)

### 6. Theme tokens

- Background: `bg`
- Quote text: `text`
- Author byline: `subtle_text`

### 7. Responsive

- Tighter padding on mobile (use `plr-15-370` class)
- Quote font scales down (use `fs-18 lh-26` mobile class on the quote td)

### 8. Edge cases

- Not a wrap+row pattern — single instance per insert
- Outlook will render the quotation marks as text (fine)

### 9. Acceptance criteria

- All standard checks (see template above)
- Quotation marks toggle works
