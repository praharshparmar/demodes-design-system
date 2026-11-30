# Visual foundations

## Colour: Letterhead White

The teak-and-cream palette is retired. Don't use brown or teak anywhere. Tokens live in [`../tokens/demodes.css`](../tokens/demodes.css) and [`../tokens/tokens.json`](../tokens/tokens.json).

| Token | Value | Use |
|---|---|---|
| `--bg` | `#FFFFFF` | white page, dominant |
| `--surface` | `#f7f7f7` | cards, row hover |
| `--surface-deep` | `#ececec` | pressed states |
| `--accent-light` | `#575757` | micro-labels, table headers |
| `--accent` | `#3a3532` | numerals, links, active |
| `--accent-dark` | `#1c1814` | hover, emphasis |
| `--text` | `#1c1814` | headings, body |
| `--muted` | `#6f6f6f` | captions, secondary copy |
| `--rule` | `#e5e5e5` | hairline dividers |
| `--img-placeholder` | `#f7f7f7` | flat light hero until photography is supplied |

Brand Yellow `#FFDD22` appears only in the dm square and as thin letterhead rules (under the brand bar, above the footer, under the hero). Never use yellow text on a light background. Logo Charcoal `#5B5C5B` is the logo stroke colour.

**Check:** after producing a visual, render it and scan for stray brown (hue 12–48°, saturation > 0.28, value 60–215). The target is zero, apart from anti-aliasing on soft-black text.

## Typography

- Display: Cormorant Garamond, weights 300/400. Body: Cormorant, weights 300/400. Both from Google Fonts.
- Micro-labels (`.label`, `th`, `.tag`, `.chip`, `.id`, stat captions): Poppins 300, uppercase. Tracking: `.label` 0.26em, `th` 0.18em, `.tag`/`.chip` 0.12em.
- Never set a heading or body copy in the sans.
- One italic word per headline.
- Hero `clamp(56px, 6vw, 96px)`; section display `clamp(40px, 4.5vw, 72px)`; body `clamp(15px, 1.1vw, 18px)` at weight 300.
- Line-height 1.8 for body, 1.05 for display.

## Spacing and shape

- Very generous whitespace: 120px+ vertical section padding.
- 1440px max width, 1200px content column.
- Zero border-radius anywhere.
- No drop shadows, except a hairline `0 1px 0 rgba(0,0,0,0.06)` under the nav.
- No gradients or patterns in UI chrome.

## Layout

- **Nav:** fixed, about 56px, ultra-light uppercase type, 0.12em tracking, full logo lockup about 40px high.
- **Hero:** full viewport height, flat light placeholder until photography arrives, minimal overlay text, yellow rule underneath.
- **Cases grid:** large numbered tiles, 2 columns on desktop, 1 on mobile. Tiles are flat (no shadow, no radius) with text below.
- **Footer:** white, yellow top rule, 2 columns with the Ahmedabad and Anand studio addresses side by side, logo 48–56px high.

## Motion

- CSS-only fade-up on scroll with staggered delays.
- Case tile hover: image `scale(1.03)` over 600ms ease; title underline reveal.
- Link hover: underline reveal, colour shift to `--accent`.
- No bounces or spring physics.

## Imagery

Architectural, quiet, natural light. Full-bleed on hero and case tiles.

## Iconography

- Custom thin-stroke (about 2px), single-line, geometric furniture icons, no fill.
- Categories: sofa, chair, center table, side table, dining table, dining chair, barstool, bed, coffee table, console table, pouf, lounger, recliner chair, recliner sofa, swing, outdoor furniture, nightstand.
- No third-party icon libraries, no emoji, no Unicode symbols as icons.
- For UI chrome with no existing asset (arrows, close, menu), draw a thin inline SVG and flag the substitution to the Demodes team.
