# Sources

Where each file came from, and what was left out because it is out of date. Checked 30 Nov 2026.

## Included

| In this repo | Source |
|---|---|
| Palette, voice and logo rules, logo SVGs | `demodes-design` Claude skill (Letterhead White, logo traced from `DM.psd`) |
| Full type, spacing and motion scale | Claude Design "Demodes Design System" (5 Oct 2026). Only the scale was kept, not its colours |
| Dark theme, status colours, app fonts and patterns | Demodes ERP `app/src/styles.css` and the UI look-and-feel blueprint (Nov 2026) |
| `logo/png/demodes-lockup-master.jpg`, `demodes-symbol.png`, `demodes-wordmark.png` | Original logo files (`DM.jpg`, `Demodes-Symbol-1.png`, `Demodes-Logo-1.png`) |
| `logo/png/demodes-lockup-on-light.png`, `-on-dark.png`, `app-icons/` | Demodes ERP `app/public` (prepared from `DM.jpg`, 9 Nov 2026) |
| `letterhead/demodes-letterhead-a4.png` | Original letterhead file |
| Document and offer-list rules | Approved offer-list settings (30 Sep and 8 Oct 2026) and ERP print layouts |
| `components/` | Rebuilt on the current tokens. The structure follows the Claude Design components |

## Left out (superseded)

- **Teak-and-cream palette**, with its gradient image placeholders. Retired by the client.
- **Claude Design Nav and Footer components.** They used a typed "Demodes" in place of the real logo, a dark footer and teak colours. Rebuilt in `components/`.
- **Older logo variant** (`Demodes-Logo-2.jpg`, `Demodes-Symbol.jpg`). These have bluer-charcoal lettering and a brighter yellow, and don't match the master `DM.psd`.
- **Duplicate copies** of the same files in other Claude Design projects ("Demodes Design System Files", 30 Jul 2026, and "Demodes logo vector files").
- **Sample product photos** from the Claude Design project. These are placeholders, not brand assets.

## Not yet in the repo

These live on the Owner's Mac, which was offline when this was checked:

- `DM.psd`, the master logo (also too large for a repo; keep it with the Owner).
- `HR/_design-system/demodes-palette-letterhead.css`, the canonical palette override. Its values are already in `tokens/demodes.css`; check them against this file.
- `Design System/Offer List Template/` (`style.css`, `logo.svg`, `build_offer_list.py`, `example-offer.json`).
- The furniture line-icon set (17 categories). The Claude Design copy could not be downloaded.
- The brand book PDF by Pomelli (10 MB, in Claude Design). It wasn't checked against the current palette.
