# JociTube looks spec v5

Add-only slice (`index-v5.html`). v1–v4 files are unchanged. This mockup is the **four-look switcher** using Bety’s final tokens in `docs/themes-4-looks.md` and `docs/themes-4-looks.json` (keys `ember`, `cream`, `neon`, `chrome`). Do not use the older B–D hexes from `VISUAL-DIRECTION-v3.md` as the source of truth.

Default look: **JOC Ember**. There is no separate coral option. The old `joc` / `theme-joc` class maps to Ember. The old coral “Default” maps to Cream if a returning session had it. First visit is Ember.

## The four looks

| Id | Name | Mode | Notes |
|---|---|---|---|
| `ember` | JOC Ember | dark, default | Hexes from `joc-theme.md`. Cream type, `#B8321F` buttons with white labels, flame `#FF7A2F` with `#1A0A06` on fills. |
| `cream` | Retro Dial | light only | `#C98A1B` is decor only (strokes, dial needle). Numbers and percents use walnut `#5A3A22`. Active tab and links use radio red, not amber. |
| `neon` | Neon Ember | dark | Text on `#FF2D2D` or `#FF7A00` is `#1A0A06`, never white. Soft glow only on the active tab. |
| `chrome` | Chrome Minimal | dark | Background `#1A1C1E`. `#D7262E` is for filled buttons only. Icons and links use `#FF7A7A`. Grille on the header only. Strokes only on the Saved moment. |

The app ignores `prefers-color-scheme`. Cream is the only light look.

## Switcher

- **Settings → Appearance.** Four full-width rows (72 dp), each with a 32 dp swatch (`--bg` field and a `--primary` pip), the display name, a one-line mood, and — on the selected row — a check icon plus a visible “Selected” label.
- **Home top bar.** A trailing 48 dp palette icon, accessible name “Appearance”, opens a bottom sheet with the same four rows. The icon is monochrome; swatches live in the sheet. It sits clear of the wordmark brush.
- Tap previews instantly (class on `<html>`). No extra Apply step. The id is saved under `localStorage` key `jocitube-look`.
- Crossfade 180 ms on `background-color`, `color`, `border-color`, and `box-shadow`. `prefers-reduced-motion: reduce` makes the swap instant, with no fade, no tab glow, and no Saved flick.

## Screens

| Route | Screen |
|---|---|
| `#home` | Search field, palette icon, shortcuts. |
| `#downloads` | Mini-player, tuning dial, Saved, copy progress, primary button. |
| `#settings` | Appearance switcher. |
| `#sheet` | Home plus the Appearance bottom sheet. |

Add `?capture` when screenshotting, and `&look=ember|cream|neon|chrome`. Files: `v5-01-appearance-ember.png` … `v5-05-sheet-ember.png`.

## Ethics

No hex codes or review notes in the product UI. No copied radio logos. Library, SD, and AI tools stay in the v3/v4 mockups.
