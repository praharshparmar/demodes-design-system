<p><img src="logo/svg/demodes-lockup.svg" alt="Demodes — The Sofology" height="64"></p>

# Demodes Design System

The brand and visual language for **Demodes — The Sofology**, a premium custom furniture house in Gujarat, India (founded 2016). Demodes makes bespoke sofas and furniture with architects and interior design studios.

> Crafted with intention. Made to last.

This repo holds only the **current** design files: the Letterhead White palette and the real logo. Retired versions are not kept (see [SOURCES.md](SOURCES.md)).

## Contents

| Path | What's in it |
|---|---|
| [`tokens/demodes.css`](tokens/demodes.css) | All tokens: palette (light and dark), type scale, spacing, shape, motion, base styles |
| [`tokens/tokens.json`](tokens/tokens.json) | The same tokens as JSON |
| [`components/`](components/) | Nav, hero, buttons, case tiles, stats strip, status pills, table, footer. Open `components.html` in a browser |
| [`logo/svg/`](logo/svg/) | Vector logo: full lockup, dm symbol, wordmark |
| [`logo/png/`](logo/png/) | Original raster logos, plus transparent versions for light and dark screens |
| [`app-icons/`](app-icons/) | Favicon and phone home-screen icons |
| [`letterhead/`](letterhead/) | A4 letterhead reference |
| [`docs/visual-foundations.md`](docs/visual-foundations.md) | Colour, type, spacing, layout, motion, iconography |
| [`docs/voice.md`](docs/voice.md) | Tone, casing, vocabulary, example copy |
| [`docs/logo.md`](docs/logo.md) | Logo files, anatomy, clear space, sizes, embedding |
| [`docs/documents-and-print.md`](docs/documents-and-print.md) | Letterhead, quotations, offer lists, vendor sheets, image standards |
| [`docs/app-ui.md`](docs/app-ui.md) | ERP and app screens: Poppins body, dark theme, status, patterns |

## Quick start

```html
<link rel="stylesheet" href="tokens/demodes.css">
<link rel="stylesheet" href="components/components.css">
```

Use the variables (`var(--accent)`, `var(--rule)` and so on) rather than hard-coded hex values, so a palette change only touches the tokens.

## The rules that matter most

- **Palette is Letterhead White.** Teak and cream are retired, so no brown anywhere. Brand Yellow `#FFDD22` appears only in the logo square and as thin letterhead rules.
- **Use the real logo.** Use the files in `logo/` and never redraw or retype them.
- **Serif first.** Cormorant Garamond and Cormorant at light weights. Poppins is for micro-labels and app working screens.
- **Sharp and flat.** Zero border-radius, no shadows except the hairline under the nav, no gradients in UI chrome.
- **Quiet voice.** Short sentences, no exclamation marks, no emoji. Say "Cases", not "portfolio".

## Studios

- **Ahmedabad:** 103, Binori Bsquare 1, Opp. Hathisingh wadi, Nr. Neptune House, Iscon Ambli BRTS Road, Ahmedabad 380054
- **Anand:** BF03, Bakrol Square, Nr. Vaibhav cinema, Bakrol Road, Vallabh Vidhyanagar, Anand 388001

demodes2016@gmail.com · +91 90334 33469 · [@demodesthesofology](https://instagram.com/demodesthesofology)
