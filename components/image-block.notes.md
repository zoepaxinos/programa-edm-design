# image-block — prop reference

> **Source code not in repo yet** — Pax to export from CIO.
> This file documents the prop schema only. Once the source is in, replace this file with the actual `.component` file.

## Usage example

```html
<image-block
  image_src="https://userimg-assets.customeriomail.com/images/client-env-215503/01KV4MH0TNCK9QKC3M2VMDYMHC.png"
  :show_border="true"
  image_link="https://app.programa.design/projects">
</image-block>
```

## Props

| Prop | Type | Default | Notes |
|---|---|---|---|
| `image_src` | media picker | placeholder 700×320 | Image URL |
| `image_alt` | string | — | Alt text |
| `image_link` | string | — | Makes image clickable |
| `full_width` | boolean | `false` | Expands to 834px full width (instead of 700px content width) |
| `square_ratio` | boolean | `false` | 1:1 ratio (height matches width) |
| `image_height` | number (px) | `320` | Hidden when `square_ratio` is on |
| `border_radius` | number (px) | `8` | — |
| `show_border` | boolean | `false` | Adds `1px solid rgba(0,0,0,0.08)` border |
| `padding_top` | number (px) | `30` | — |
| `padding_bottom` | number (px) | `30` | — |

**Combination note:** `full_width: true` + `square_ratio: true` = 834×834px square (corner case to know about for full-bleed square hero images).

## Boolean prop syntax in insertion

In email markup, pass booleans with the colon prefix (`:prop="false"`) — that tells the parser the value is a JS expression, not a string. Without the colon, `"false"` would be the **string** `"false"`, which is truthy.

Correct:
```html
<image-block :full_width="true" :square_ratio="false" :show_border="true">
```

Wrong (booleans become strings, always evaluate as truthy):
```html
<image-block full_width="true" square_ratio="false" show_border="true">
```
