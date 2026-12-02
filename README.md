# Programa email components

Working library of every Customer.io custom component in Programa's production workspace, plus the docs and patterns needed to build new ones consistently. Built mid-2026 during the HubSpot → Customer.io migration.

## Who this is for

- **Marketing team** — copy-paste components into Customer.io to use in emails
- **Designers / engineers** — reference for typography, colours, and component structure
- **Claude Code (or other AI assistants)** — load `CLAUDE.md` for full context to build new components consistently

## How to use a component

1. Pick a component file from `components/`.
2. Open the file, copy the entire contents.
3. In Customer.io: **Design Studio → Components → Create New**.
4. Set the Component Tag in the popup to match the filename (without extension), e.g. `footer` for `footer.component`.
5. Set the Section so it shows up in the Insert panel grouping.
6. Paste the code into the editor, save, publish.
7. The block now drag-and-drops into any email under `<main-layout>`.

## Component inventory

### Master layout
| File | Tag | What it does |
|---|---|---|
| `main-layout.component` | `<main-layout>` | The base `<x-base>` wrapper holding all global CSS, fonts, and the responsive utility class system. Every email sits inside this. |

### Header / hero
| File | Tag | What it does |
|---|---|---|
| `logo.component` | `<serge-logo>` | Logo header with theme-paired light/dark variants and configurable width. |
| `hero-simple.component` | `<simple-hero>` | Small category tag pill OR mono caps tag, serif heading, body paragraph. Tag font is configurable (Inter pill / Roboto Mono caps / None). |
| `display-hero.component` | `<display-hero>` | Editorial hero — two mono meta lines above an 82px Times serif headline, centred. |
| `image-hero.component` | `<image-hero>` | Full-bleed image hero with overlay, eyebrow, and centred serif title. Configurable overlay opacity slider. |

### Copy / text
| File | Tag | What it does |
|---|---|---|
| `text.component` | `<editorial-text-block>` | Title (Inter or Times serif) + body + optional CTA button. Toggles for show-title, centre-align, font choice. |
| `text-points.component` | `<feature-points-block>` | Title + body + bulleted or numbered list (1–6 points) + optional CTA. Marker style is bullets or numbers. |

### Image blocks
| File | Tag | What it does |
|---|---|---|
| `image-block.component` | `<image-block>` | Standalone image with configurable width, aspect ratio, border, border radius. Full-bleed and 1:1 square variants supported. Link is optional — a set link wraps the image in an `<a>`, an empty link renders a bare `<img>` (Outlook-safe). 4 bg themes (light/dark/blue/dark_blue). Synced to live CIO 2 Dec 2026. |
| `image-feature-list.component` | `<image-feature-list-block>` | Image card on top + title + body + 6-item feature list + Book a demo button. |

### Callouts
| File | Tag | What it does |
|---|---|---|
| `tip.component` | `<serge-tip>` | Compact card with accent bar, title, body text. For inline tips and callouts. |
| `banner-wrap.component` | `<serge-notice-wrap>` | Wrapper for high-contrast banner rows. Inverts theme on the inner card. |
| `banner-row.component` | `<serge-notice-row>` | Banner card with serif title and side image. Image position toggleable. |

### Testimonials / hosts
| File | Tag | What it does |
|---|---|---|
| `hosts-wrap.component` | `<hosts-wrap>` | Wrapper for repeatable testimonial / host cards. Sets shared theme. |
| `hosts-row.component` | `<hosts-row>` | Single host card with quote, image, avatar, monospace meta — OR with a CTA button instead of meta (`show_cta` toggle). |
| `half-image-testimonial-wrap.component` | `<serge-half-image-testimonial-wrap>` | Wrapper for half-image testimonial rows. |
| `half-image-testimonial-row.component` | `<serge-half-image-testimonial-row>` | 50/50 image + testimonial card with name + studio meta. Image position toggleable. |

### Products
| File | Tag | What it does |
|---|---|---|
| `two-products-and-details-wrap.component` | `<two-products-and-details-wrap>` | Wrapper for product row cards. Has a section title slot. |
| `two-products-and-details-row.component` | `<two-products-and-details-row>` | Side-by-side product cards (2 per row) with image, name, brand, price, variants. |
| `bento-trio-wrap.component` | `<bento-trio-wrap>` | Wrapper for the bento grid pattern. Two presets: Trio (3 cards in 1 row) and Quad (2×2 grid). |
| `bento-trio-row.component` | `<bento-trio-row>` | Row container inside the bento wrap. |
| `bento-trio-card.component` | `<bento-trio-card>` | Individual bento card with image + product name + brand title. |

### Content
| File | Tag | What it does |
|---|---|---|
| `webinar-details.component` | `<serge-webinar-details>` | 4-cell info card: Date / Time / Length / Cost. Each cell has a label + value slot. |

### Footers
| File | Tag | What it does |
|---|---|---|
| `footer.component` | `<footer-new>` | Main email footer — 5 social icon buttons, image-based Login + Get started, copyright + legal links row. |
| `editorial-footer.component` | `<editorial-footer>` | Narrow centred editorial footer — tagline + 5 social icons + copyright/unsubscribe. |

### ~Generic~ family

A parallel set of simplified blocks that live in Customer.io's `~Generic~` Insert section. They **coexist** with the originals above (they do not replace them) — existing templates keep referencing the original tags. Synced verbatim from the live CIO workspace, 2 Dec 2026.

| File | Tag | What it does | Forked from |
|---|---|---|---|
| `editorial-hero-generic.component` | `<editorial-hero-generic>` | Editorial hero — two mono meta lines + 82px Times headline (weight 400, not display-hero's 300). | `display-hero` |
| `simple-hero-generic.component` | `<simple-hero-generic>` | Tag pill + serif heading + body. `tag_font` feature removed (pill only, always shown). | `hero-simple` |
| `text-generic.component` | `<text-generic>` | Simple two-text block (optional serif heading + body). No button. `maxw-340 t-c` mobile classes. No `#root`. | `text` |
| `text-and-list-generic.component` | `<text-and-list-generic>` | Title + body + dynamic bullet list + themed CTA. 4 themes + bg override. Wrap of the row below. No `#root`. | `text-points` |
| `text-and-list-generic-item.component` | `<text-and-list-generic-item>` | Child list row — per-item marker + weight, reads theme via context. Lives in the wrap's `list` slot. | (new) |

> Note: `text-generic` and `text-and-list-generic` have no `#root` on their outer table (the originals do). They render in CIO, but if a generic block won't drag-and-drop, check `#root` first (see `CLAUDE.md` hard rules).

### Example template compositions

Real-world compositions of components into full email templates. Use these to understand how the library is actually used in production.

| File | Used for |
|---|---|
| `example-template-webinar.html` | Webinar invitations |
| `example-template-newsletter.html` | Weekly Update / Office Hours newsletter (highest send volume) |
| `example-template-product-launch.html` | Product Updates / launch announcements |
| `example-template-reactivation.html` | Win-back / reactivation offers |
| `example-template-editorial.html` | Made with Programa / customer studio features |
| `example-template-blog-article.html` | Business for Interior Designers Q&A series |
| `example-bento-quad-usage.txt` | Real usage of the Bento Quad pattern with populated content |
| `example-email-office-hours.html` | Full standalone HTML email (Office Hours 001 from Figma) |

### Documentation files

| File | What's in it |
|---|---|
| `image-block.notes.md` | Prop reference table for `image-block` (kept alongside the source for the prop docs) |

## Documentation

- `CLAUDE.md` — full context for AI-assisted builds. Read this first if using Claude Code.
- `docs/01-build-process.md` — the nine-step build process and hard rules.
- `docs/02-design-tokens.md` — colours, fonts, spacing, button styles, category-pill palettes, Figma image specs link.
- `docs/03-cio-syntax.md` — Customer.io Design Studio directive cheatsheet + full utility class list + definition vs usage syntax.
- `docs/04-known-issues.md` — every bug encountered and the fix that worked.
- `docs/05-new-component-brief.md` — template for briefing a new component build.
- `docs/06-cio-mcp-setup.md` — how to pair this repo with Customer.io's MCP server so Claude can read/write actual CIO broadcasts.
- `docs/07-composition-patterns.md` — how components are sequenced into full emails. The canonical pattern + rules per email type. Read this when building a new template.
- `.mcp.json.template` — sample Claude Desktop / Claude Code config for the CIO MCP server (no real credentials).

## Known dead markup in templates

The tag `<buttons-section></buttons-section>` appears in 5 templates but **does not exist as a component in the workspace** (confirmed by CIO's agent, 2026-06-17). Renders as empty. Cleanup recommended: remove from production templates. Annotated in the example template files.

## Briefing a new component

When you want to add a new component, the brief should include:

1. **Figma node URL** with `?node-id=X-Y` parameter pointing at the exact frame
2. **Component name and tag** (e.g. "Quote Card", tag `<quote-card>`)
3. **Section** for the CIO Insert panel grouping
4. **Editable parts** — what should marketers be able to change (text, images, colours, toggles)
5. **Responsive behaviour** — should anything hide or restyle on mobile

Drop this brief into a Claude Code session along with this repo and you should get a complete, paste-ready component back.

## Migration history

This library was built during the HubSpot → Customer.io migration. The campaigns being supported (by send volume):

- Weekly Update — newsletter cadence (~457k sends/quarter)
- Made with Programa — case studies (~250k sends/quarter)
- Product Updates — launches (~198k sends/quarter)
- Programa Academy — educational series (~142k sends/quarter)
- Marketing Your Business — designer business content (~141k sends/quarter)
- Partner Content — co-branded promos (~91k sends/quarter)
- Onboarding — lifecycle activation (~82k sends/quarter)
- Webinars — multi-touch invitation flow (~39k sends/quarter)
- Trial Ending — highest-CTR campaign (2.86% click-through)
