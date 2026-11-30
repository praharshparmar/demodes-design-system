# Documents and print

Rules for client documents, letters, offer lists and sheets. Print is always on white letterhead, even when the app is in dark mode.

## Letterhead

Reference: [`../letterhead/demodes-letterhead-a4.png`](../letterhead/demodes-letterhead-a4.png) (A4, 2481 × 3508).

- White page. Logo lockup at the top, a thin yellow rule under it.
- A thin yellow rule above the footer. The footer has the studio address, phone and email.
- Sharp corners, no shadows. Yellow only in the logo square and the rules.

## Client documents (quotation, sales order, offer list, letters)

- **Header on every page:** logo lockup on the left; document name and number on the right in Poppins capitals; thin yellow rule.
- **Footer on every page:** Ahmedabad and Anand studio addresses, email, phone, Instagram, "Crafted with intention. Made to last." and page `n / N`.
- **Type:** Cormorant Garamond headings, with one italic word per headline (for example "Sofa *Offer* List"). Body copy in Cormorant, or in Poppins on dense tables.
- **Nothing is split across pages.** Product rows, totals, terms and signature boxes move to the next page whole.
- **Images are shown whole** in a white 4:3 frame (`object-fit: contain`), never cropped.
- **Numbers:** Indian format with ₹ (₹1,71,500), lining numerals, dates as 24 Oct 2026, total also in words.
- **What each reader sees:** no cost, margin or commission on any client or vendor document.

## Offer and price lists

- A4 portrait, white page, 13 / 16 / 10 mm margins, one product per row.
- Page 1: eyebrow label, headline, a 1–2 line intro, then 3 rows. Later pages have 4 rows.
- Row: photo on the left (66 mm, 4:3 frame). On the right: "No. 01" label, product name (Cormorant Garamond 21pt), spec in italic, hairline, dimension and quantity, then price.
- **Offer price:** red `#C8102E` (token `--offer-red`), Cormorant Garamond 22pt, with the list price struck through in grey. This is a client-approved exception, used only here. No discount % tag.
- **Plain price list:** a single "Price" in text colour, with the word "Offer" removed everywhere.
- Last page: terms in 2 numbered columns, then the full footer.

## Vendor and workshop sheets

- Vendor sheets use the Order Sheet Builder header: logo, company address, phone, email and an order badge.
- The **Workshop theme** (Helvetica, black on white) is a print setting for floor copies that will be photocopied.

## Image standards

| Image | Size | Format |
|---|---|---|
| Photos | 1600–1800 px long edge, never upscaled | JPEG, quality 0.88–0.94 |
| Drawings | 2400 px, re-rendered from the PDF's vectors | PNG, lossless |
| Swatches | 600 px | JPEG or PNG |
| Logo | 900 px, or SVG | PNG or SVG |
