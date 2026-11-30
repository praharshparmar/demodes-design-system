<p><img src="logo/demodes-lockup.svg" alt="Demodes — The Sofology" height="64"></p>

# Demodes Design System

The brand and visual language for **Demodes — The Sofology**, a premium custom furniture house in Gujarat, India (founded 2016). Demodes makes bespoke sofas and furniture with architects and interior design studios.

> Crafted with intention. Made to last.

## Contents

| Path | What's in it |
|---|---|
| [`tokens/demodes.css`](tokens/demodes.css) | CSS custom properties, base type and micro-label styles |
| [`tokens/tokens.json`](tokens/tokens.json) | The same tokens as JSON, for apps and tooling |
| [`logo/`](logo/) | Official logo SVGs: full lockup, dm symbol, wordmark |
| [`docs/visual-foundations.md`](docs/visual-foundations.md) | Colour, type, spacing, layout, motion, iconography |
| [`docs/voice.md`](docs/voice.md) | Tone, casing, vocabulary, example copy |
| [`docs/logo.md`](docs/logo.md) | Logo anatomy, clear space, minimum sizes, embedding |

## Quick start

```html
<link rel="stylesheet" href="tokens/demodes.css">
```

Use the variables (`var(--accent)`, `var(--rule)` and so on) rather than hard-coded hex values, so any later palette change only touches the tokens.

## The rules that matter most

- **Palette is Letterhead White.** Teak and cream are retired, so no brown anywhere. Brand Yellow `#FFDD22` appears only in the logo square and as thin letterhead rules.
- **Use the real logo.** Use the SVGs in `logo/` and never redraw or retype them.
- **Serif first.** Cormorant Garamond and Cormorant at light weights. Poppins 300 is only for uppercase micro-labels.
- **Sharp and flat.** Zero border-radius, no shadows except the hairline under the nav, no gradients in UI chrome.
- **Quiet voice.** Short sentences, no exclamation marks, no emoji. Say "Cases", not "portfolio".

## Studios

- **Ahmedabad:** 103, Binori Bsquare 1, Opp. Hathisingh wadi, Nr. Neptune House, Iscon Ambli BRTS Road, Ahmedabad 380054
- **Anand:** BF03, Bakrol Square, Nr. Vaibhav cinema, Bakrol Road, Vallabh Vidhyanagar, Anand 388001

demodes2016@gmail.com · +91 90334 33469 · [@demodesthesofology](https://instagram.com/demodesthesofology)

## Source

Mirrors the `demodes-design` Claude skill. The master logo file is `DM.psd`, and the canonical palette override is `HR/_design-system/demodes-palette-letterhead.css` in the Demodes folder. When the brand changes, update this repo and the skill together.
