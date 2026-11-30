# App screens (ERP, Route Desk, Dashboard tools)

The brand look, adapted for working screens people use all day. Live reference: `app/src/styles.css` in `demodes-erp`. Component examples: [`../components/components.html`](../components/components.html).

## Look

- **Same tokens** as the website and documents ([`../tokens/demodes.css`](../tokens/demodes.css)), kept in one place rather than copied into each tool.
- **Brand bar:** white top bar with the logo lockup and a thin yellow rule. Yellow appears nowhere else except the logo square and rules, and never as text.
- **Type:** Cormorant Garamond for page titles. Poppins for working-screen body text, tables and labels (add class `.app`). IBM Plex Mono with tabular figures for money and quantities (class `.figure`). Numerals are always lining.
- **Sharp corners everywhere.** No shadows beyond a 1px line, hairline rules `#e5e5e5`.
- **Icons:** thin single-stroke line icons on a 24px grid. No emoji, no icon library.

## Themes

- **Light and dark** follow the device, with a manual switch (`data-theme="light"` or `"dark"` on `<html>`). The dark values are in the tokens.
- On dark, the logo switches to `logo/png/demodes-lockup-on-dark.png` or the dm symbol.
- Print is always white letterhead.

## Status

- Late, due soon and done use `--status-late`, `--status-soon` and `--status-done`.
- **Always add a text label.** Colour is never the only signal.

## Patterns

- **Stats strip** on every list and hub: hairline-divided tiles, a large number and a small label. Each count opens the list behind it.
- **Status pills** on list rows.
- **Saving keeps you on the screen** and shows "Saved".
- **Confirm inside the page** before anything that can't be undone, showing the figures it will act on. Never use the browser's pop-up.
- **Required fields** carry a star. Errors show directly under the field.
- **Long forms:** lines show small, and one opens at a time. Totals and main buttons stay at the bottom.
- **Phone:** the main action stays reachable at the bottom. Phone numbers have Call and WhatsApp beside them.
- **Photos** enlarge on a tap wherever a product is judged by its picture.
