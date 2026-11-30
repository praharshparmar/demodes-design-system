# Logo

Always use these files; never redraw, retype or approximate the logo. The master is `DM.psd` (kept by the Owner, not in this repo).

## Files

| File | What it is | Use |
|---|---|---|
| `logo/svg/demodes-lockup.svg` | Full lockup, vector trace (`viewBox 0 0 2014 644`) | Default for web and HTML: brand bar, footer, covers, social |
| `logo/svg/demodes-symbol.svg` | dm square only (`viewBox 0 0 644 644`) | Favicon, avatar, small spaces, dark or photo backgrounds |
| `logo/svg/demodes-wordmark.svg` | Wordmark only (`viewBox 704 146 1310 342`) | Where the yellow square would clash or already appears |
| `logo/png/demodes-lockup-master.jpg` | Original lockup, 4079 × 1268, white background | Print and documents when a raster is needed |
| `logo/png/demodes-lockup-on-light.png` | Lockup, transparent, charcoal lettering | Apps and screens on light backgrounds |
| `logo/png/demodes-lockup-on-dark.png` | Lockup, transparent, light lettering, dm square unchanged | Apps and screens on dark backgrounds |
| `logo/png/demodes-symbol.png` | dm square, 3204 × 3204 | High-resolution symbol |
| `logo/png/demodes-wordmark.png` | Wordmark, 6445 × 1633, transparent | High-resolution wordmark |
| `app-icons/` | favicon 64, apple-touch 180, icons 192 and 512 | Web app and phone home-screen icons |

All three SVGs are the same artwork; only the `viewBox` differs. Don't change the path or the colours.

## Anatomy

- **dm square:** solid Brand Yellow `#FFDD22`, perfect square, sharp corners. The "dm" is one continuous monoline in `#5B5C5B`: a circle for the d, joined arches for the m, round stroke ends.
- **Wordmark:** DEMODES in large geometric monoline capitals, with THE SOFOLOGY underneath at about one-third of its cap height, left-aligned with DEMODES.
- The square and wordmark are vertically centred on each other, with a gap of about 0.11× the square's width.

## Rules

- Clear space on all sides: at least ¼ of the square's width.
- Minimum size: lockup 120px wide on screen or 30mm in print; symbol 24px.
- Don't recolour, stretch, rotate, outline or add shadows, and don't place the lockup on busy photography. On dark or photo backgrounds, use the symbol, or `demodes-lockup-on-dark.png` in apps.
- Never typeset the wordmark in Cormorant or any other font.

## Embedding

- **HTML:** paste the SVG inline. Size it by height with `width: auto`: about 40px in the nav, 48–56px in the footer.
- **Docx, pptx, PDF, email:** use `demodes-lockup-master.jpg`, or convert the SVG to a PNG about 2000px wide (for example with `cairosvg`).
- **Large-format print or signage:** ask for the original vector from `DM.psd`; don't enlarge these files.

## About the yellow

The yellow sampled from the logo files varies slightly: `#FFDD22` (DM.psd), `#FDDE21` (DM.jpg, used in the ERP) and `#FFDD21` (symbol PNG). These differ by 1–2 points from compression and sampling and look the same. Use the token `--brand-yellow: #FFDD22` everywhere.
