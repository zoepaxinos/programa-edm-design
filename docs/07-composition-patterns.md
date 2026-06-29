# Email composition patterns

How Programa's email components are sequenced into full emails. Reference for both humans and AI assistants building new templates.

## The canonical pattern

Every Programa email follows the same backbone. Specific email types pick different variants at each step, but the order is consistent.

```
1. Logo
2. Hero          (one of: simple-hero / display-hero / image-hero)
3. Image         (image-block, usually with show_border)
4. Primary copy  (one of: editorial-text-block / feature-points-block)
5. Secondary    (one or more of: bento-trio-wrap / hosts-wrap / image-block / text)
6. Tip           (optional — only if a callout adds real value)
7. Footer
```

### Step-by-step

**1. Logo** — `<serge-logo>`. Always the first block after `<main-layout>`.

- Default alignment: **left-aligned**.
- **Centred logo** is reserved for newsletter emails (Weekly Update, Office Hours) and "What's New" emails. The centred treatment signals "this is editorial / newsletter-style content" rather than a transactional or product comms email.
- Light/dark logo variants follow the email theme (see [Light vs dark theme](#light-vs-dark-theme) below).

**2. Hero** — always block 2. Pick the variant that matches the email's tone:

| Variant | When to use |
|---|---|
| `<image-hero>` | Promotional / attention-grabbing emails. Full-bleed image background with a soft dark overlay. Toggles: `full_width`, `show_eyebrow`. |
| `<display-hero>` | Newsletter / editorial content. Two mono eyebrows (category + date) above a big serif headline. |
| `<simple-hero>` | Most other emails. Small category-pill OR mono-caps tag, serif headline, byline. |

For `<simple-hero>`, the category pill colours are fixed per label (see [docs/02-design-tokens.md](./02-design-tokens.md#category-pill-palettes)).

**3. Image** — `<image-block>`, usually with `show_border` toggled on. Sits between the hero and the primary copy to give the email visual context. `full_width` and `square_ratio` (1:1) are reserved for special cases (full-bleed or square hero-style images).

**4. Primary copy** — one of:

| Variant | When to use |
|---|---|
| `<editorial-text-block>` (Text) | The message reads naturally as prose. No bulleted breakdown needed. |
| `<feature-points-block>` (Text Points) | The message has 1–6 distinct points that benefit from being broken out. |

Pick by whether dot points add clarity. Both blocks: title + byline + optional CTA.

**Heading font choice:**
- **Inter** for product-related communications.
- **Times New Roman** (the email-safe Rhymes Display substitute) for editorial-style communications.

**5. Secondary content section** — one or more of, picked for the email's needs:

| Variant | When to use |
|---|---|
| `<bento-trio-wrap>` (Trio preset) | Breaking out **3 points or 3 actions**, each with a 1:1 image + short headline + short byline. |
| `<bento-trio-wrap>` (Quad preset) | Breaking out **4 points or 4 actions**, same card structure as Trio in a 2×2 grid. |
| `<hosts-wrap>` | Customer testimonial or featured-designer profile. Image + name + studio/location + quote (or CTA). |
| `<half-image-testimonial-wrap>` | 50/50 image + testimonial. Use when the image is doing emotional work alongside the quote. |
| `<two-products-and-details-wrap>` | Scheduled product items — side-by-side product cards with name / brand / price (or material) / variants. |
| `<banner-wrap>` | High-contrast call-out for a new feature or new editorial piece. Theme-inverted card. Used rarely. |
| Second `<image-block>` | Additional visual context. |
| Second text block | Follow-up message or summary. |

Bento Trio vs Quad is picked by **point count**, not visual preference: 3 = Trio, 4 = Quad.

**6. Optional `<serge-tip>`** — only if the email genuinely needs a soft callout: a question prompt, a "need help?" signpost, or a pro tip. Usually placed near the bottom, just before the footer.

**7. Footer** — always last.

- **`<footer-new>`** is the default. ~95%+ of emails use this, including most editorial emails.
- **`<editorial-footer>`** is reserved for Made with Programa content and one-off promotional emails. When in doubt, use `<footer-new>`.

## Rules that apply to every email

- **CTAs: 1–2 maximum per email.** Each block with an optional CTA toggle counts. More than two dilutes intent.
- **Block 1 (logo) and last block (footer) are non-negotiable.** Every email has them.
- **Hero is always block 2.** Even in stripped-back emails, the hero slot isn't skipped — pick the simplest variant (`simple-hero`) instead.
- **Theme consistency.** If an email uses the dark theme, every block in that email uses dark — no mixing.

## Light vs dark theme

- **Light theme is the default** for nearly all emails: product comms, transactional, marketing, newsletters.
- **Dark theme is reserved for editorial emails** — Made with Programa, customer studio features, editorial content.
- When dark theme is used, it's applied to **every block in the email**, not per-component. The `theme` prop on each block should match.

## Image alt text

Usually omitted. If alt text is set, **repeat the surrounding headline** as the alt. There's no separate accessibility-focused alt-copy workflow today.

## Email-type variations

The `components/example-template-*.html` files in this repo are real production compositions. Open them to see the canonical pattern adapted for each campaign type:

| File | Used for |
|---|---|
| `example-template-webinar.html` | Webinar invitations — adds `<serge-webinar-details>` block for date/time/length/cost |
| `example-template-newsletter.html` | Weekly Update / Office Hours — uses `<display-hero>` + centred logo |
| `example-template-product-launch.html` | Product Updates / launch announcements |
| `example-template-reactivation.html` | Win-back / reactivation offers |
| `example-template-editorial.html` | Made with Programa / customer studio features — usually dark theme |
| `example-template-blog-article.html` | Business for Interior Designers Q&A series — uses `<simple-hero>` with Business pill |

Treat these as the source of truth for "how do we actually compose this type of email." Don't reinvent — start from the closest template.

## Deprecated patterns

- `<image-feature-list-block>` (Feature Card and Points) — replaced by composing `<image-block>` + `<feature-points-block>` as separate blocks. Component is kept in the repo for historical reference but should not be used in new emails. See the deprecation notice in `components/image-feature-list.component`.
