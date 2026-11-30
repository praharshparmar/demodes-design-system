# Logo

The SVGs in [`../logo/`](../logo/) are traced from the master file, `DM.psd`. Always use them; never redraw, retype or approximate the logo.

| File | `viewBox` | Use |
|---|---|---|
| `demodes-lockup.svg` | `0 0 2014 644` | Default. Brand bar, footer, cover slides, letterheads, social posts |
| `demodes-symbol.svg` | `0 0 644 644` | Favicon, avatar, small spaces, watermark, dark or photo backgrounds |
| `demodes-wordmark.svg` | `704 146 1310 342` | Where the yellow square would clash or already appears nearby |

All three are the same artwork; only the `viewBox` differs. Don't change the path or the colours.

## Anatomy

- **dm square:** solid `#FFDD22`, perfect square, sharp corners. The "dm" is one continuous monoline in `#5B5C5B`: a circle for the d, joined arches for the m, round stroke ends.
- **Wordmark:** DEMODES in large geometric monoline capitals, with THE SOFOLOGY underneath at about one-third of its cap height, left-aligned with DEMODES.
- The square and wordmark are vertically centred on each other, with a gap of about 0.11× the square's width.

## Rules

- Clear space on all sides: at least ¼ of the square's width.
- Minimum size: lockup 120px wide on screen or 30mm in print; symbol 24px.
- Don't recolour, stretch, rotate, outline or add shadows, and don't place the lockup on busy photography. On dark or photo backgrounds, use the symbol on its own.
- Never typeset the wordmark in Cormorant or any other font.

## Embedding

- **HTML:** paste the SVG inline. Size it by height with `width: auto`: about 40px in the nav, 48–56px in the footer.
- **Docx, pptx, PDF, email:** convert to a high-resolution PNG first (for example with `cairosvg`, about 2000px wide for the lockup).
- **Large-format print or signage:** use the original vector from `DM.psd`, not this trace.
