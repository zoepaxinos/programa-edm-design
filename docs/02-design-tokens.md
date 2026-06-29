# Design tokens

Brand colours, fonts, spacing, and reusable styling tokens for Programa email components.

## Image specs (Figma)

Per-block image dimensions, ratios, and crop guides live in Figma:

**https://www.figma.com/design/kMcAkZMyDVt8lsnzy8HZLG/Onboarding-Emails?node-id=4104-25938**

Refer to that file when you need the exact pixel dimensions for hero images, bento card images, hosts images, etc.

## Responsive breakpoints

| Breakpoint | Behaviour | Defined in |
|---|---|---|
| **851px** | Master mobile breakpoint. All `w-*`, `wi-*`, `h-*`, `p*`, `fs-*`, `lh-*`, `t-c`, `tflex`, `thold`, `thead`, `trow`, `tfoot`, `ta-*`, `hm`, `maxw-*`, `bb-*`, `bt-*`, `b-r-n`, `f-l`, `ls-*` classes activate | `main-layout` `@media only screen and (max-width:851px)` |
| **370px** | Narrow mobile (small phones). `plr-X-370`, `wi-X-370` classes activate | `main-layout` `@media only screen and (max-width:370px)` |

Do NOT write custom `@media` queries — use the utility classes defined in `main-layout`. They're more reliable than custom queries (CIO transformers can strip custom `<style>` blocks).

## Colour palette

### Text colours

| Token | Light | Dark | Used for |
|---|---|---|---|
| Primary text | `#1A1916` | `#FFFFFF` | Headings, body |
| Muted text | `#7B736C` | `#959493` or `#8C8C8A` | Meta, captions, secondary info |
| Subtle text (footer) | `#AAA59C` | `#AAA59C` | Footer copyright + legal links |
| Subtle (mid) | `#5A534C` | — | Feature list secondary text, webinar details labels |
| Footer copyright dark | — | `#484745` | Editorial footer copyright in dark theme |

### Background colours

| Token | Light | Dark | Used for |
|---|---|---|---|
| Page background | `#FFFFFF` | `#1A1916` | Outer wrapper |
| Body background | `#F0EFED` | — | Master layout body bg in production templates |
| Card background | `#FCFBF9` | `#2B2926` | Tip cards, host cards, testimonial cards, webinar details |
| Yellow accent | `#FDFFA2` | `#FDFFA2` | "Get started" button |

### Category pill palettes

`<simple-hero>` uses a category tag pill. There are **four canonical category labels** — exactly these, no others — each with a fixed three-tone palette. Pills are wired up via CIO global-style tokens (created 2026-06-29 in the workspace's color group).

**The component takes 3 props for the pill:** `pill_bg`, `pill_border`, `pill_text` — pass the matching trio of tokens for the chosen category.

#### Webinar (Purple)

| Role | Hex | CIO token reference |
|---|---|---|
| `pill_bg` | `#DDD6FE` | `globalStyles.colors.pillwebinarbg_b610507f2582` |
| `pill_border` | `#C4B5FD` | `globalStyles.colors.pillwebinarborder_d4ffd8876184` |
| `pill_text` | `#5B21B6` | `globalStyles.colors.pillwebinartext_4d27f9359c0c` |

#### Business (Blue)

| Role | Hex | CIO token reference |
|---|---|---|
| `pill_bg` | `#DBEAFE` | `globalStyles.colors.pillbusinessbg_4c0692c2dae8` |
| `pill_border` | `#93C5FD` | `globalStyles.colors.pillbusinessborder_f331054dc2c9` |
| `pill_text` | `#1E3A8A` | `globalStyles.colors.pillbusinesstext_06562bc49560` |

#### New (Green)

| Role | Hex | CIO token reference |
|---|---|---|
| `pill_bg` | `#D1FAE5` | `globalStyles.colors.pillnewbg_0655a54d346f` |
| `pill_border` | `#A7F3D0` | `globalStyles.colors.pillnewborder_076f9900ede4` |
| `pill_text` | `#064E3B` | `globalStyles.colors.pillnewtext_ab70dac1f09d` |

#### Industry update (Orange)

| Role | Hex | CIO token reference |
|---|---|---|
| `pill_bg` | `#FFEDD5` | `globalStyles.colors.pillindustrybg_ee6d23355775` |
| `pill_border` | `#FED7AA` | `globalStyles.colors.pillindustryborder_26180d267778` |
| `pill_text` | `#9A3412` | `globalStyles.colors.pillindustrytext_ac9d00b26951` |

**Usage pattern** (in email markup, pass all three tokens for the chosen category):

```html
<simple-hero
  :pill_bg="globalStyles.colors.pillbusinessbg_4c0692c2dae8"
  :pill_border="globalStyles.colors.pillbusinessborder_f331054dc2c9"
  :pill_text="globalStyles.colors.pillbusinesstext_06562bc49560"
>
  <fragment #slot="tag">Business</fragment>
  <!-- ...other slots -->
</simple-hero>
```

Hex values match Tailwind's 100 / 300 / 800–900 shades for each colour family. Marketers pick the category label; the three colours are determined. Don't invent new categories or remix the colours — the four labels above are the brand's category-tag system, shared with the marketing website.

**Why use the tokens, not the hex values?** A colour change in the CIO Design Studio Style settings propagates to every email automatically. Hex values in markup don't.

### Borders

| Token | Light | Dark | Used for |
|---|---|---|---|
| Card border | `rgba(26,26,26,0.08)` | `rgba(255,255,255,0.08)` | Subtle ring around cards |
| Image border | `#E3E3E3` or `rgba(0,0,0,0.08)` | `rgba(255,255,255,0.08)` | Image card borders |
| Button border | `rgba(0,0,0,0.12)` | `rgba(255,255,255,0.10)` | All button outlines |
| Yellow button border | `rgba(229,225,146,0.8)` | — | Yellow "Get started" button |
| Divider line | `#EEECE6` | — | Horizontal rules between sections |
| Webinar card border | `#EAEAEA` | — | Webinar details card and internal dividers |

## Typography

### Font stacks

Use these verbatim:

```css
/* Primary sans-serif */
font-family: Inter, Arial, sans-serif;

/* Serif (editorial headings) */
font-family: 'Times New Roman', Times, serif;

/* Monospace (meta, captions) */
font-family: 'Lucida Console', Monaco, monospace;

/* Weight-trigger variant (see below) */
font-family: Lucida Console, Monaco, monospace, RobotoMono500;
font-family: Helvetica, Arial, sans-serif, Inter500;
```

**`Inter500` and `RobotoMono500` are weight triggers.** The master layout defines:

```css
[style*="Inter500"]      { font-weight: 500 !important; }
[style*="RobotoMono500"] { font-weight: 500 !important; }
```

So a `font:` shorthand that includes one of these will have its weight overridden to 500. Useful for forcing medium weight onto inline-styled elements regardless of what the `font:` shorthand says.

The Programa brand uses Rhymes Display in Figma but it is NOT loaded as a web font in Customer.io. Times New Roman is the safe email substitute. Cormorant Garamond is an alternative if a thin/light weight is needed — must be loaded via `@import url('https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@300;400;500&display=swap')`.

### Font weights

- 300 — Light (rarely used; only for serif display headings)
- 400 — Regular (body text, list items, footer text)
- 500 — Medium (headings, button text, emphasis, meta labels)
- 600 — Semibold (numbered list markers in text-points)
- 700 — Bold (button image alt fallback colour, occasional caption bold)

### Type scale

| Token | Size / line-height | Weight | Used for |
|---|---|---|---|
| Display serif XL | 82px/76px | 300 | Editorial hero (display-hero), Cormorant when used |
| H3 serif | 64px/95% | 400 | Image-hero title |
| H4 serif | 44px/45px | 400 | Simple hero serif title |
| H5 serif | 36px/37px | 400 | Banner row title |
| H2 serif | 32px/40px | 400 | Text-points "times" title variant |
| H2 sans | 20px/28px | 500 | Section titles (Inter Medium), text-points "inter" title |
| Body | 16px/24px | 400 | Paragraphs (Inter Regular) |
| Body sm | 16px/22px | 400 | Quote text in half-image testimonial |
| Tip body | 14px/20px | 400 | Compact body in tip cards and hosts card name |
| Tip title | 14px/20px | 500 | Tip card title, host name_top |
| Meta sm | 12px/20px uppercase | 400 / 500 / 700 | Footer details, captions, byline (Lucida Console) |
| Meta xs | 12px/15px | 500 | Two-products row metadata |
| Card label | 10px/15px uppercase | 700 | Bento product name |

## Spacing scale

Use these consistent spacing values; don't introduce arbitrary numbers.

| Token | Value | Used for |
|---|---|---|
| spacing-2 | 2px | Tight horizontal gaps (between social icons, between buttons) |
| spacing-4 | 4px | Inline list item separation |
| spacing-6 | 6px | Small padding (button vertical) |
| spacing-8 | 8px | Inner card section separation |
| spacing-10 | 10px | Half-image gap |
| spacing-12 | 12px | Standard content rhythm; inner content gap; legal link separation |
| spacing-16 | 16px | Tag-to-heading, heading-to-body gap |
| spacing-18 | 18px | Webinar details cell vertical padding; text-points list-to-button gap |
| spacing-20 | 20px | Section-to-section gap; horizontal padding inside outer wrappers |
| spacing-30 | 30px | Default component vertical padding (top/bottom) |
| spacing-32 | 32px | Major section gap; image-hero inner padding |
| spacing-40 | 40px | Display-hero meta separator |
| spacing-55 | 55px | Hero-to-content / major content blocks |
| spacing-60 | 60px | Default footer padding bottom |

## Border radius

| Token | Value | Used for |
|---|---|---|
| radius-4 | 4px | Social icon button containers |
| radius-6 | 6px | Buttons, cards, images (default radius across the library) |
| radius-8 | 8px | Get-started yellow button; default image-block radius; product card radius |
| radius-10 | 10px | Dark welcome cards |
| radius-50px | 50px | Tip card accent bar (pill rounding) |

## Outer / inner widths

Every block uses the same widths:

- **Outer wrapper:** `<table width="834" style="max-width:834px">` — fills the email viewport
- **Inner content:** `<table width="700" style="max-width:700px">` — content sits within the outer wrapper with 20px side padding on desktop
- **Image-block / image-hero full_width:** when `full_width="true"`, the inner content becomes 834px (bleeds to the outer wrapper) and side padding drops to 0
- **Editorial footer:** narrower 475px inner content for centred footer copy
- **Hosts image cell:** 328px desktop
- **Half-image testimonial image cell:** 344px desktop, 229px tall
- **Bento card:** 206px square (Trio) or 340px square (Quad)
- **Two-products card:** 336px desktop

## Shadow / button styling

### Subtle white button (Login, generic CTA)

```css
background: #ffffff;
border: 1px solid rgba(0,0,0,0.12);
border-radius: 6px;
padding: 6px 10px;
font: 400 16px/22px Inter, Arial, sans-serif;
color: #1A1916;
box-shadow: 0 1px 2px 0 rgba(0,0,0,0.12), 0 0.75px 0 0 rgba(255,255,255,0.4);
```

### Yellow primary button (Get started)

```css
background: #FDFFA2;
border: 1px solid rgba(229,225,146,0.8);
border-radius: 6px;
padding: 6px 10px;
font: 400 16px/22px Inter, Arial, sans-serif;
color: #1A1916;
box-shadow: 0 1px 2px 0 rgba(0,0,0,0.12), 0 0.75px 0 0 rgba(255,255,255,0.4);
```

### Dark CTA button (dark theme variant)

```css
background: #1A1916;
border: 1px solid rgba(255,255,255,0.10);
border-radius: 8px;
padding: 6px 10px;
line-height: 22px;
font-family: 'Inter', sans-serif;
font-size: 16px;
font-weight: 400;
color: #ffffff;
box-shadow: 0 1px 2px 0 rgba(0,0,0,0.12), 0 0.75px 0 0 rgba(255,255,255,0.4);
```

## Theme object template

Every component should define themes like this:

```js
const themes = {
  light: {
    bg:          '#ffffff',
    text:        '#1A1916',
    subtle_text: '#AAA59C',
    card_bg:     '#FCFBF9',
    card_border: 'rgba(26,26,26,0.08)',
    // ...component-specific tokens
  },
  dark: {
    bg:          '#1A1916',
    text:        '#ffffff',
    subtle_text: '#AAA59C',
    card_bg:     '#2B2926',
    card_border: 'rgba(255,255,255,0.08)',
    // ...component-specific tokens
  },
};

const currentTheme = themes[props.theme] || themes['light'];
const t = currentTheme;
```

For wrap+row patterns, the wrap broadcasts the theme via context:

```js
// In wrap:
Component.context.set('my-theme-key', props.theme);

// In row:
const ctx = Component.context.get('my-theme-key') || 'light';
const t = themes[ctx] || themes['light'];
```

Note: a real bug we hit was the wrap using one context key (`product-theme`) and the row reading a different one (`bento-theme`). Test that keys match across wrap/row pairs.

## Workspace-level global styles

CIO supports workspace-level global tokens that components can reference:

```html
:pill_bg="globalStyles.colors.bluelight_k7uq2qeuydlh"
:pill_border="globalStyles.colors.blue_vc92guyew2fw"
```

Each token has an auto-generated ID. Marketers set these in CIO → Design Studio → Styles. Useful when you want a colour to be brand-controlled across many emails rather than hardcoded per-component.

`example-template-blog-article.html` shows real usage.
