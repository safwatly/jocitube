# JociTube: four looks

Bety, 27 Nov 2026. Tokens and switcher spec for DYV. Frame stays 390×844, 48 dp targets, WCAG (Web Content Accessibility Guidelines) 2.2 AA.

Default look: **JOC Ember** (`ember`). Cream (Retro Dial) is the only light look. There is no automatic system light/dark switch.

Ratios below were computed with the WCAG 2.2 relative-luminance formula. AA bars: **4.5:1** for normal text (including 14 dp metadata and percents), **3:1** for large text and UI components (icons, focus rings, hairline-adjacent marks).

## Ember source of truth

DYV already built the mockup from `/workspace/jocitube-ideas/joc-theme.md`. **Where Ember overlaps that file, `joc-theme.md` wins.** Do not restyle Ember to the older hexes in `VISUAL-DIRECTION-v3.md` look A.

| Token | Use this (joc-theme.md) | Superseded (VISUAL-DIRECTION-v3 A) |
|---|---|---|
| bg | `#0E0B0A` | `#121212` |
| surface | `#1C1614` | `#1C1A19` |
| surface-2 | `#2A211E` | `#262322` |
| text | `#F5E9DC` | `#F5F1EE` |
| text-muted | `#B9A79A` | `#A8A29E` |
| primary (button) | `#B8321F` | `#D7262E` |
| accent / flame | `#FF7A2F` | `#FF6A2B` |
| accent-2 | `#E0452B` | `#FFB020` (different role) |
| dial / numbers | `#FFB347` | `#FFC04D` |
| divider / metal | `#8E8A86` | `#BFC3C7` |
| error / success | `#FF8A7A` / `#7BD88F` | `#FF5449` / `#4CC38A` |
| grille | `#8E8A86` at 8% (within the 6–10% cap) | `#2E2C2B` on `#161515` at 8–12% |

The three alternates still take their named hexes from VISUAL-DIRECTION-v3 looks B, C and D. Surfaces and a few supporting colours were derived, and a handful of roles were adjusted so every text pair meets AA (see Contrast fixes).

## Token set

Every look exposes the same variables: `--bg`, `--surface`, `--surface-2`, `--text`, `--text-muted`, `--primary`, `--on-primary`, `--accent` (flame), `--on-accent`, `--accent-2`, `--dial`, `--divider` (metal), `--error`, `--on-error`, `--success`, `--focus-ring`, `--stroke-1`, `--stroke-2`, `--stroke-3`, `--grille-dot`, `--grille-opacity`, plus `--header`, `--on-header`, `--scrim`, `--primary-container`, `--on-primary-container`.

JSON also repeats the mockup's existing aliases (`--flame`, `--on-surface`, `--outline`, and so on) so a class block can be pasted into `index-v3.html`.

---

## 1. JOC Ember (`ember`) — default, dark

Dark radio body, cream type, and ember brush strokes. Source: joc-theme.md.

| Token | CSS variable | Hex | Use |
|---|---|---|---|
| bg | `--bg` | `#0E0B0A` | App background |
| surface | `--surface` | `#1C1614` | Cards, sheets, nav |
| surface-2 | `--surface-2` | `#2A211E` | Inputs, chips, raised rows |
| text | `--text` | `#F5E9DC` | Titles and body |
| text-muted | `--text-muted` | `#B9A79A` | Metadata, secondary labels |
| primary | `--primary` | `#B8321F` | Filled buttons |
| on-primary | `--on-primary` | `#FFFFFF` | Text and icons on primary fills |
| accent / flame | `--accent` | `#FF7A2F` | Links, active tab, progress, icons |
| on-accent | `--on-accent` | `#1A0A06` | Text on accent fills |
| accent-2 | `--accent-2` | `#E0452B` | Brush-stroke start / large decorative fills |
| dial / numbers | `--dial` | `#FFB347` | Percent, size, tuning-dial numbers |
| divider / metal | `--divider` | `#8E8A86` | Hairlines, inactive icons, chrome trim |
| error | `--error` | `#FF8A7A` | Errors, always with icon + label |
| on-error | `--on-error` | `#1A0A06` | Text on error fills |
| success | `--success` | `#7BD88F` | Done / Saved, always with icon + label |
| focus ring | `--focus-ring` | `#FF7A2F` | 2 dp :focus-visible ring |
| stroke 1 / 2 / 3 | `--stroke-1 … --stroke-3` | `#E0452B → #FF7A2F → #FFB347` | Brush / progress gradient |
| grille dot | `--grille-dot` | `#8E8A86` | Perforated-metal dots, 0.08 opacity, 2 dp on a 6 dp pitch |
| header | `--header` | `#0E0B0A` | Top bar / status background |
| on-header | `--on-header` | `#F5E9DC` | Top bar type and icons |
| scrim | `--scrim` | `rgba(14,11,10,0.72)` | Sheet overlay |

**Strokes** (max 1–2 per screen, SVG, `aria-hidden`): brush under the wordmark; brush behind the active tab (replaces the M3 pill); progress fill as `#E0452B` → `#FF7A2F` → `#FFB347` with a rough leading edge; one torn brush edge on the primary button; a short flick plus a "Saved" label on complete (respect reduced-motion). Never behind body text or list rows.

**Grille:** `#8E8A86` dots, 2 dp on a 6 dp pitch, **8%** opacity, on the top bar (with a thin metal bottom edge), the download-sheet header, the mini-player / now-downloading card, and the splash. Text sits on a solid scrim. No grille behind lists or Settings.

**Don'ts**
- No white text on `#FF7A2F` (2.60:1). Use `#1A0A06`.
- `#B8321F` is a filled-button colour, not a link or 14 dp label (3.28:1 on bg, 2.99:1 on surface). Use `--accent` for links and active text.
- `#E0452B` is stroke / large fill only on surface and surface-2 (4.31:1 and 3.79:1).
- No text over strokes, or over grille above 10% opacity.
- Never signal state with red or orange alone; pair it with an icon and a label.
- No copied radio brand logos.

---

## 2. Retro Dial (`cream`) — the only light look

Warm cream and walnut, nostalgic like a vintage portable. Named hexes from VISUAL-DIRECTION-v3 look B.

| Token | CSS variable | Hex | Use |
|---|---|---|---|
| bg | `--bg` | `#F3E9D8` | App background |
| surface | `--surface` | `#FBF6EE` | Cards, sheets, nav |
| surface-2 | `--surface-2` | `#E8DCC8` | Inputs, chips, raised rows |
| text | `--text` | `#2C1A10` | Titles and body |
| text-muted | `--text-muted` | `#5A3A22` | Metadata, secondary labels |
| primary | `--primary` | `#B3261E` | Filled buttons, also links |
| on-primary | `--on-primary` | `#FFFFFF` | Text and icons on primary fills |
| accent / flame | `--accent` | `#C98A1B` | Decorative only: strokes and dial needle, never text |
| on-accent | `--on-accent` | `#2C1A10` | Text on accent fills |
| accent-2 | `--accent-2` | `#8B3A1F` | Stroke mid (rust) |
| dial / numbers | `--dial` | `#5A3A22` | Percent, size, tuning-dial numbers |
| divider / metal | `--divider` | `#6B5B48` | Hairlines, inactive icons, chrome trim |
| error | `--error` | `#BA1A1A` | Errors, always with icon + label |
| on-error | `--on-error` | `#FFFFFF` | Text on error fills |
| success | `--success` | `#1F6B40` | Done / Saved, always with icon + label |
| focus ring | `--focus-ring` | `#B3261E` | 2 dp :focus-visible ring |
| stroke 1 / 2 / 3 | `--stroke-1 … --stroke-3` | `#B3261E → #8B3A1F → #C98A1B` | Vintage ink / progress gradient |
| grille dot | `--grille-dot` | `#CDBFA8` | Perforated-metal dots, 0.12 opacity, 2 dp on a 6 dp pitch |
| header | `--header` | `#F3E9D8` | Top bar / status background |
| on-header | `--on-header` | `#2C1A10` | Top bar type and icons |
| scrim | `--scrim` | `rgba(44,26,16,0.40)` | Sheet overlay |

**Strokes:** same placements as Ember, but quieter vintage ink, no glow. Gradient is radio red → rust → dial amber. Strokes will look less fiery on cream; that is the point, not a bug. Skip a loud flame progress bar — a solid red or rust bar is enough.

**Grille:** `#CDBFA8` at **12%** (a little higher so the texture reads on cream), same locations as Ember, plus a thin walnut/metal rule under the header. Decorative only — not an icon colour. Text on a solid cream scrim.

**Don'ts**
- `#C98A1B` is accents only (needle, stroke tip). It is 2.45:1 on cream, so it fails even as large text. Numbers use walnut `--dial` `#5A3A22`.
- No white text on dial amber. If you ever put a label on an amber fill, use `--on-accent` `#2C1A10`.
- No neon glow, no electric orange, no cool silver chrome.
- Keep the header cream with dark type so this is clearly the light look (dark status-bar icons).

---

## 3. Neon Ember (`neon`) — dark, bold

Bold black, hot red and orange, with a glow only on the active tab. Named hexes from VISUAL-DIRECTION-v3 look C.

| Token | CSS variable | Hex | Use |
|---|---|---|---|
| bg | `--bg` | `#0B0B0C` | App background |
| surface | `--surface` | `#151314` | Cards, sheets, nav |
| surface-2 | `--surface-2` | `#1E1919` | Inputs, chips, raised rows |
| text | `--text` | `#F5F2F0` | Titles and body |
| text-muted | `--text-muted` | `#A8A29E` | Metadata, secondary labels |
| primary | `--primary` | `#FF2D2D` | Filled buttons |
| on-primary | `--on-primary` | `#1A0A06` | Text and icons on primary fills |
| accent / flame | `--accent` | `#FF7A00` | Links, active tab, progress, icons |
| on-accent | `--on-accent` | `#1A0A06` | Text on accent fills |
| accent-2 | `--accent-2` | `#FF2D2D` | Same as primary; stroke start |
| dial / numbers | `--dial` | `#FFB347` | Percent, size, tuning-dial numbers |
| divider / metal | `--divider` | `#A8ADB3` | Hairlines, inactive icons, chrome trim |
| error | `--error` | `#FF8A7A` | Errors, always with icon + label |
| on-error | `--on-error` | `#1A0A06` | Text on error fills |
| success | `--success` | `#7BD88F` | Done / Saved, always with icon + label |
| focus ring | `--focus-ring` | `#FF7A00` | 2 dp :focus-visible ring |
| stroke 1 / 2 / 3 | `--stroke-1 … --stroke-3` | `#FF2D2D → #FF7A00 → #FFB347` | Brush / progress gradient |
| grille dot | `--grille-dot` | `#A8ADB3` | Perforated-metal dots, 0.14 opacity, 2 dp on a 6 dp pitch |
| header | `--header` | `#0B0B0C` | Top bar / status background |
| on-header | `--on-header` | `#F5F2F0` | Top bar type and icons |
| scrim | `--scrim` | `rgba(11,11,12,0.80)` | Sheet overlay |

**Strokes:** same placements as Ember, in `#FF2D2D` → `#FF7A00` → `#FFB347`. **Soft glow only on the active tab**, not on every stroke, not on the grille, and not on body chrome. (Glow plus full-screen gradients cost readability and OLED battery.)

**Grille:** `#A8ADB3` at **14%** on the header, sheet header, mini-player and splash only. Under body copy the texture stays off, or at most 10% under a solid scrim.

**Don'ts**
- No white text on `#FF2D2D` (3.71:1) or `#FF7A00` (2.61:1). Labels on those fills use `#1A0A06`.
- Do not lighten `--surface-2` above `#1E1919`, or `#FF2D2D` as text drops below 4.5:1 (it is 4.69:1 today).
- Do not glow the whole UI. One active-tab glow is the signature.
- Error is `#FF8A7A` (coral), not the same as primary neon red, and always with an icon + label.

---

## 4. Chrome Minimal (`chrome`) — dark, calm

Calm gunmetal and a single red, the quietest of the four. Named hexes from VISUAL-DIRECTION-v3 look D, with the background role adjusted (see Contrast fixes).

| Token | CSS variable | Hex | Use |
|---|---|---|---|
| bg | `--bg` | `#1A1C1E` | App background |
| surface | `--surface` | `#2B2D30` | Cards, sheets, nav |
| surface-2 | `--surface-2` | `#35383C` | Inputs, chips, raised rows |
| text | `--text` | `#F2F3F5` | Titles and body |
| text-muted | `--text-muted` | `#B4B8BE` | Metadata, secondary labels |
| primary | `--primary` | `#D7262E` | Filled buttons |
| on-primary | `--on-primary` | `#FFFFFF` | Text and icons on primary fills |
| accent / flame | `--accent` | `#FF7A7A` | Links, icons, progress, indicators on panels |
| on-accent | `--on-accent` | `#1A1C1E` | Text on accent fills |
| accent-2 | `--accent-2` | `#D7262E` | Same as primary; splash / Saved stroke only |
| dial / numbers | `--dial` | `#C9CDD2` | Percent, size, tuning-dial numbers |
| divider / metal | `--divider` | `#C9CDD2` | Hairlines, inactive icons, chrome trim |
| error | `--error` | `#FF8A80` | Errors, always with icon + label |
| on-error | `--on-error` | `#1A1C1E` | Text on error fills |
| success | `--success` | `#5FCB8A` | Done / Saved, always with icon + label |
| focus ring | `--focus-ring` | `#C9CDD2` | 2 dp :focus-visible ring |
| stroke 1 / 2 / 3 | `--stroke-1 … --stroke-3` | `#D7262E → #D7262E → #D7262E` | Single red, splash and Saved only |
| grille dot | `--grille-dot` | `#C9CDD2` | Perforated-metal dots, 0.10 opacity, 2 dp on a 6 dp pitch |
| header | `--header` | `#1A1C1E` | Top bar / status background |
| on-header | `--on-header` | `#F2F3F5` | Top bar type and icons |
| scrim | `--scrim` | `rgba(26,28,30,0.72)` | Sheet overlay |

**Strokes:** only on the splash and the Saved / complete moment, in the single red `#D7262E` (no orange, no gold tip, no torn button edge, no wordmark or tab swipe). Progress is a clean accent bar (`#FF7A7A` on cards), not a flame gradient.

**Grille:** `#C9CDD2` at **10%** across the **whole header**, with a thin chrome bottom edge. Optional very light grille on the splash. No grille on sheets, lists or Settings.

**Don'ts**
- `#D7262E` is a filled-button colour (white 4.99:1). It cannot be 14 dp text on a dark surface (maximum vs black is 4.21:1) and it fails 3:1 as an icon on gunmetal `#2B2D30` (2.77:1). Use `--accent` `#FF7A7A` for links, icons, progress and tab marks on cards.
- No orange, gold, cream type, torn brush edges, or glow.
- Do not add a second colourful accent. Chrome and one red family are the look.

---

## WCAG AA contrast tables

### Ember

| Foreground | Background | Ratio | Verdict | Notes |
|---|---|---|---|---|
| text `#F5E9DC` | bg `#0E0B0A` | 16.41:1 | AAA |  |
| text `#F5E9DC` | surface `#1C1614` | 14.96:1 | AAA |  |
| text `#F5E9DC` | surface-2 `#2A211E` | 13.16:1 | AAA |  |
| text-muted `#B9A79A` | bg `#0E0B0A` | 8.46:1 | AAA |  |
| text-muted `#B9A79A` | surface `#1C1614` | 7.71:1 | AAA |  |
| text-muted `#B9A79A` | surface-2 `#2A211E` | 6.79:1 | AA |  |
| on-primary `#FFFFFF` | primary `#B8321F` | 5.98:1 | AA | Filled button label |
| on-accent `#1A0A06` | accent `#FF7A2F` | 7.41:1 | AAA | Text on accent fills |
| on-error `#1A0A06` | error `#FF8A7A` | 8.41:1 | AAA | Label on error fills |
| dial `#FFB347` | bg `#0E0B0A` | 11.01:1 | AAA | Percent, size, numbers |
| dial `#FFB347` | surface `#1C1614` | 10.04:1 | AAA | Percent, size, numbers |
| dial `#FFB347` | surface-2 `#2A211E` | 8.83:1 | AAA | Percent, size, numbers |
| error `#FF8A7A` | bg `#0E0B0A` | 8.56:1 | AAA | Always with icon + label |
| success `#7BD88F` | bg `#0E0B0A` | 11.26:1 | AAA | Always with icon + label |
| error `#FF8A7A` | surface `#1C1614` | 7.81:1 | AAA | Always with icon + label |
| success `#7BD88F` | surface `#1C1614` | 10.27:1 | AAA | Always with icon + label |
| error `#FF8A7A` | surface-2 `#2A211E` | 6.87:1 | AA | Always with icon + label |
| success `#7BD88F` | surface-2 `#2A211E` | 9.04:1 | AAA | Always with icon + label |
| divider / metal `#8E8A86` | bg `#0E0B0A` | 5.72:1 | AA | Hairlines and inactive icons (UI 3:1) |
| divider / metal `#8E8A86` | surface `#1C1614` | 5.22:1 | AA | Hairlines and inactive icons (UI 3:1) |
| divider / metal `#8E8A86` | surface-2 `#2A211E` | 4.59:1 | AA | Hairlines and inactive icons (UI 3:1) |
| focus ring `#FF7A2F` | bg `#0E0B0A` | 7.54:1 | AAA | UI component 3:1 |
| focus ring `#FF7A2F` | surface `#1C1614` | 6.88:1 | AA | UI component 3:1 |
| accent / flame `#FF7A2F` | bg `#0E0B0A` | 7.54:1 | AAA | Links, active tab, icons |
| accent / flame `#FF7A2F` | surface `#1C1614` | 6.88:1 | AA | Links, active tab, icons |
| accent / flame `#FF7A2F` | surface-2 `#2A211E` | 6.05:1 | AA | Links, active tab, icons |
| accent-2 / ember `#E0452B` | bg `#0E0B0A` | 4.72:1 | AA | OK on bg; large fills and strokes |
| accent-2 / ember `#E0452B` | surface `#1C1614` | 4.31:1 | Fail body (AA large/UI only) | 4.31:1 — large or stroke only, not 14 dp text |
| accent-2 / ember `#E0452B` | surface-2 `#2A211E` | 3.79:1 | AA | 3.79:1 — stroke / large icon only |
| on-accent `#1A0A06` | accent-2 `#E0452B` | 4.64:1 | AA | Text on ember fills |
| primary as text `#B8321F` | bg `#0E0B0A` | 3.28:1 | Fail body (AA large/UI only) | Do not use as body text. 3.28:1 meets icon 3:1 on bg. Fill only. |
| primary as text `#B8321F` | surface `#1C1614` | 2.99:1 | Fail | Do not use as body text (2.99:1). Fill only. |
| white on accent `#FFFFFF` | accent `#FF7A2F` | 2.60:1 | Fail | Do not use; fails. Use on-accent |

### Retro Dial (cream)

| Foreground | Background | Ratio | Verdict | Notes |
|---|---|---|---|---|
| text `#2C1A10` | bg `#F3E9D8` | 13.83:1 | AAA |  |
| text `#2C1A10` | surface `#FBF6EE` | 15.46:1 | AAA |  |
| text `#2C1A10` | surface-2 `#E8DCC8` | 12.28:1 | AAA |  |
| text-muted `#5A3A22` | bg `#F3E9D8` | 8.46:1 | AAA |  |
| text-muted `#5A3A22` | surface `#FBF6EE` | 9.46:1 | AAA |  |
| text-muted `#5A3A22` | surface-2 `#E8DCC8` | 7.51:1 | AAA |  |
| on-primary `#FFFFFF` | primary `#B3261E` | 6.54:1 | AA | Filled button label |
| on-accent `#2C1A10` | accent `#C98A1B` | 5.65:1 | AA | Text on accent fills |
| on-error `#FFFFFF` | error `#BA1A1A` | 6.46:1 | AA | Label on error fills |
| dial `#5A3A22` | bg `#F3E9D8` | 8.46:1 | AAA | Percent, size, numbers |
| dial `#5A3A22` | surface `#FBF6EE` | 9.46:1 | AAA | Percent, size, numbers |
| dial `#5A3A22` | surface-2 `#E8DCC8` | 7.51:1 | AAA | Percent, size, numbers |
| error `#BA1A1A` | bg `#F3E9D8` | 5.37:1 | AA | Always with icon + label |
| success `#1F6B40` | bg `#F3E9D8` | 5.40:1 | AA | Always with icon + label |
| error `#BA1A1A` | surface `#FBF6EE` | 6.00:1 | AA | Always with icon + label |
| success `#1F6B40` | surface `#FBF6EE` | 6.03:1 | AA | Always with icon + label |
| error `#BA1A1A` | surface-2 `#E8DCC8` | 4.77:1 | AA | Always with icon + label |
| success `#1F6B40` | surface-2 `#E8DCC8` | 4.79:1 | AA | Always with icon + label |
| divider / metal `#6B5B48` | bg `#F3E9D8` | 5.43:1 | AA | Hairlines and inactive icons (UI 3:1) |
| divider / metal `#6B5B48` | surface `#FBF6EE` | 6.07:1 | AA | Hairlines and inactive icons (UI 3:1) |
| divider / metal `#6B5B48` | surface-2 `#E8DCC8` | 4.82:1 | AA | Hairlines and inactive icons (UI 3:1) |
| focus ring `#B3261E` | bg `#F3E9D8` | 5.43:1 | AA | UI component 3:1 |
| focus ring `#B3261E` | surface `#FBF6EE` | 6.08:1 | AA | UI component 3:1 |
| primary `#B3261E` | bg `#F3E9D8` | 5.43:1 | AA | Links and icons |
| primary `#B3261E` | surface `#FBF6EE` | 6.08:1 | AA | Links and icons |
| primary `#B3261E` | surface-2 `#E8DCC8` | 4.83:1 | AA | Links and icons |
| accent / amber as text `#C98A1B` | bg `#F3E9D8` | 2.45:1 | Fail | Fails even as large text. Decorative strokes and needle only. |
| accent / amber as text `#C98A1B` | surface `#FBF6EE` | 2.74:1 | Fail | Fails. Decorative only. |
| accent-2 / rust `#8B3A1F` | bg `#F3E9D8` | 6.41:1 | AA | Stroke mid; also passes as text if needed |
| on-primary-container `#2C1A10` | primary-container `#F0D4C4` | 11.82:1 | AAA |  |

### Neon Ember

| Foreground | Background | Ratio | Verdict | Notes |
|---|---|---|---|---|
| text `#F5F2F0` | bg `#0B0B0C` | 17.65:1 | AAA |  |
| text `#F5F2F0` | surface `#151314` | 16.60:1 | AAA |  |
| text `#F5F2F0` | surface-2 `#1E1919` | 15.59:1 | AAA |  |
| text-muted `#A8A29E` | bg `#0B0B0C` | 7.80:1 | AAA |  |
| text-muted `#A8A29E` | surface `#151314` | 7.34:1 | AAA |  |
| text-muted `#A8A29E` | surface-2 `#1E1919` | 6.89:1 | AA |  |
| on-primary `#1A0A06` | primary `#FF2D2D` | 5.20:1 | AA | Filled button label |
| on-accent `#1A0A06` | accent `#FF7A00` | 7.37:1 | AAA | Text on accent fills |
| on-error `#1A0A06` | error `#FF8A7A` | 8.41:1 | AAA | Label on error fills |
| dial `#FFB347` | bg `#0B0B0C` | 11.05:1 | AAA | Percent, size, numbers |
| dial `#FFB347` | surface `#151314` | 10.39:1 | AAA | Percent, size, numbers |
| dial `#FFB347` | surface-2 `#1E1919` | 9.76:1 | AAA | Percent, size, numbers |
| error `#FF8A7A` | bg `#0B0B0C` | 8.59:1 | AAA | Always with icon + label |
| success `#7BD88F` | bg `#0B0B0C` | 11.30:1 | AAA | Always with icon + label |
| error `#FF8A7A` | surface `#151314` | 8.08:1 | AAA | Always with icon + label |
| success `#7BD88F` | surface `#151314` | 10.63:1 | AAA | Always with icon + label |
| error `#FF8A7A` | surface-2 `#1E1919` | 7.59:1 | AAA | Always with icon + label |
| success `#7BD88F` | surface-2 `#1E1919` | 9.98:1 | AAA | Always with icon + label |
| divider / metal `#A8ADB3` | bg `#0B0B0C` | 8.71:1 | AAA | Hairlines and inactive icons (UI 3:1) |
| divider / metal `#A8ADB3` | surface `#151314` | 8.19:1 | AAA | Hairlines and inactive icons (UI 3:1) |
| divider / metal `#A8ADB3` | surface-2 `#1E1919` | 7.69:1 | AAA | Hairlines and inactive icons (UI 3:1) |
| focus ring `#FF7A00` | bg `#0B0B0C` | 7.53:1 | AAA | UI component 3:1 |
| focus ring `#FF7A00` | surface `#151314` | 7.08:1 | AAA | UI component 3:1 |
| accent / orange `#FF7A00` | bg `#0B0B0C` | 7.53:1 | AAA | Links, active tab, icons |
| accent / orange `#FF7A00` | surface `#151314` | 7.08:1 | AAA | Links, active tab, icons |
| accent / orange `#FF7A00` | surface-2 `#1E1919` | 6.65:1 | AA | Links, active tab, icons |
| primary as text `#FF2D2D` | bg `#0B0B0C` | 5.31:1 | AA | OK as link or icon; labels on the fill use on-primary |
| primary as text `#FF2D2D` | surface `#151314` | 4.99:1 | AA |  |
| primary as text `#FF2D2D` | surface-2 `#1E1919` | 4.69:1 | AA | Tightest red-as-text pair; do not lighten surface-2 |
| white on primary `#FFFFFF` | primary `#FF2D2D` | 3.71:1 | Fail body (AA large/UI only) | Do not use; 3.71:1 fails body. Use on-primary |
| white on accent `#FFFFFF` | accent `#FF7A00` | 2.61:1 | Fail | Do not use; 2.61:1 fails. Use on-accent |

### Chrome Minimal

| Foreground | Background | Ratio | Verdict | Notes |
|---|---|---|---|---|
| text `#F2F3F5` | bg `#1A1C1E` | 15.39:1 | AAA |  |
| text `#F2F3F5` | surface `#2B2D30` | 12.44:1 | AAA |  |
| text `#F2F3F5` | surface-2 `#35383C` | 10.61:1 | AAA |  |
| text-muted `#B4B8BE` | bg `#1A1C1E` | 8.58:1 | AAA |  |
| text-muted `#B4B8BE` | surface `#2B2D30` | 6.93:1 | AA |  |
| text-muted `#B4B8BE` | surface-2 `#35383C` | 5.91:1 | AA |  |
| on-primary `#FFFFFF` | primary `#D7262E` | 4.99:1 | AA | Filled button label |
| on-accent `#1A1C1E` | accent `#FF7A7A` | 6.77:1 | AA | Text on accent fills |
| on-error `#1A1C1E` | error `#FF8A80` | 7.49:1 | AAA | Label on error fills |
| dial `#C9CDD2` | bg `#1A1C1E` | 10.70:1 | AAA | Percent, size, numbers |
| dial `#C9CDD2` | surface `#2B2D30` | 8.64:1 | AAA | Percent, size, numbers |
| dial `#C9CDD2` | surface-2 `#35383C` | 7.38:1 | AAA | Percent, size, numbers |
| error `#FF8A80` | bg `#1A1C1E` | 7.49:1 | AAA | Always with icon + label |
| success `#5FCB8A` | bg `#1A1C1E` | 8.46:1 | AAA | Always with icon + label |
| error `#FF8A80` | surface `#2B2D30` | 6.05:1 | AA | Always with icon + label |
| success `#5FCB8A` | surface `#2B2D30` | 6.84:1 | AA | Always with icon + label |
| error `#FF8A80` | surface-2 `#35383C` | 5.16:1 | AA | Always with icon + label |
| success `#5FCB8A` | surface-2 `#35383C` | 5.83:1 | AA | Always with icon + label |
| divider / metal `#C9CDD2` | bg `#1A1C1E` | 10.70:1 | AAA | Hairlines and inactive icons (UI 3:1) |
| divider / metal `#C9CDD2` | surface `#2B2D30` | 8.64:1 | AAA | Hairlines and inactive icons (UI 3:1) |
| divider / metal `#C9CDD2` | surface-2 `#35383C` | 7.38:1 | AAA | Hairlines and inactive icons (UI 3:1) |
| focus ring `#C9CDD2` | bg `#1A1C1E` | 10.70:1 | AAA | UI component 3:1 |
| focus ring `#C9CDD2` | surface `#2B2D30` | 8.64:1 | AAA | UI component 3:1 |
| accent / light red `#FF7A7A` | bg `#1A1C1E` | 6.77:1 | AA | Links, icons, and indicators on panels |
| accent / light red `#FF7A7A` | surface `#2B2D30` | 5.47:1 | AA |  |
| accent / light red `#FF7A7A` | surface-2 `#35383C` | 4.67:1 | AA | Tightest accent-as-text pair (4.67:1) |
| primary as text `#D7262E` | bg `#1A1C1E` | 3.42:1 | Fail body (AA large/UI only) | Do not use as 14 dp text. Max vs black is 4.21:1. |
| primary as UI `#D7262E` | bg `#1A1C1E` | 3.42:1 | AA | OK as a splash stroke or large mark on the pit bg (3.42:1) |
| primary as UI `#D7262E` | surface `#2B2D30` | 2.77:1 | Fail | Fails on gunmetal (2.77:1). Use accent for icons and bars on cards. |
| primary as UI `#D7262E` | surface-2 `#35383C` | 2.36:1 | Fail | Fails (2.36:1). Use accent. |

---

## Contrast fixes

These are the pairs that missed AA in the source hexes, and what changed. Unlisted Ember tokens are unchanged from joc-theme.md.

1. **Ember, no hex changes.** White on flame `#FF7A2F` is 2.60:1 (already a joc-theme.md don't). Primary `#B8321F` as body text fails on bg (3.28:1) and surface (2.99:1); it stays the filled-button colour, and links use flame. Accent-2 `#E0452B` is 4.31:1 on surface and 3.79:1 on surface-2, so it stays stroke / large-fill only.

2. **Cream, dial amber is not for numbers.** `#C98A1B` on `#F3E9D8` is 2.45:1, below even the 3:1 large-text bar. VISUAL-DIRECTION already said "for accents only", so `--accent` stays `#C98A1B` for the needle and stroke tip, and `--dial` (percent and size) uses walnut `#5A3A22` (8.46:1 on bg). Body text is a derived warm black `#2C1A10`; muted text is the given walnut.

3. **Cream, success was darkened.** A typical light-theme green `#1B7F4E` is 4.16:1 on cream and 3.70:1 on surface-2. `--success` is `#1F6B40` (5.40:1 on bg, 4.79:1 on surface-2). Error `#BA1A1A` is kept (4.77:1 on surface-2, the tightest passing cream pair). Divider metal `#6B5B48` was derived so icons meet 4.5:1 on all three cream surfaces.

4. **Neon, dark labels on hot fills, not white.** White on `#FF2D2D` is 3.71:1; white on `#FF7A00` is 2.61:1. Both fills keep the given hexes; `--on-primary` and `--on-accent` are `#1A0A06` (5.20:1 and 7.37:1). Surface-2 is capped at `#1E1919` so neon red still clears 4.5:1 as a link (4.69:1).

5. **Chrome, gunmetal cannot be the page background if the signature red is to be used as a control.** `#D7262E` on `#2B2D30` is 2.77:1 (below UI 3:1), and that red never reaches 4.5:1 on any darker colour (4.21:1 vs black). **Fix:** `--bg` is a derived pit `#1A1C1E` (red is 3.42:1 there, enough for a splash stroke); the given gunmetal `#2B2D30` is `--surface`. `--primary` `#D7262E` stays the filled button (white 4.99:1). A lightened red `--accent` `#FF7A7A` is used for links, icons and bars on panels (4.67:1 on surface-2, the tightest passing chrome text pair). Numbers use chrome `#C9CDD2`, not amber.

Derived surfaces (not in the source one-liners, needed to complete the shared token set): cream `#FBF6EE` / `#E8DCC8`; neon `#151314` / `#1E1919`; chrome pit `#1A1C1E` and surface-2 `#35383C`.

---

## Switcher spec

**Placement.** Two entry points, one pattern (Krug: don't make people hunt).

1. **Settings → Appearance** (rename the current "Theme" block). Four full-width rows, min height 48 dp, preferably 56–72 dp. Each row has a 32 dp swatch (that look's `--bg` field with a `--primary` pip), the display name, the one-line mood as the subtitle, and — on the selected row only — a **check icon plus a visible "Selected" label**. Selection is not colour alone (WCAG 1.4.1; Norman: signifiers).
2. **Home top bar, trailing 48 dp palette icon**, accessible name "Appearance". It opens a bottom sheet or compact menu that uses the same four rows. The icon itself can be monochrome; the sheet carries the swatches. Keep it clear of the wordmark brush.

Do not show hex codes, "pending review", or prototype notes in the product UI.

**Behaviour.** Tap is instant live preview: swap the class on `<html>` so the whole phone, including Settings, updates immediately. No extra Apply step (Norman: feedback; Krug: don't make me think). Persist the id (`localStorage` key `jocitube-look` in the mockup; `PreferenceUtil` later). Default is `ember`. Four named choices and no fifth "system" item (Hick's Law).

**No automatic system switch.** Ignore `prefers-color-scheme`. Cream is the only light look; Ember, Neon and Chrome are dark. A later "Match system" control, if ever added, would toggle only between Ember and Cream — do not add it now.

**Motion.** 150–200 ms crossfade on `background-color`, `color`, `border-color` and `box-shadow` (180 ms ease is a good single value). Honour `prefers-reduced-motion: reduce`: instant swap, no fade, no stroke glow, no Saved flick.

**Migration from the current two-theme mockup.** `theme=joc` / class `theme-joc` maps to `ember` (keep `theme-joc` as an alias so old links still work). The previous coral "Default" (`#C43F36`) is retired as a look — do not keep it as a fifth chip. If a returning session was on "Default", map it to `cream` so we do not yank a light-theme user into Ember. First-time / no preference → `ember`.

---

## Notes for DYV

- Files: `/workspace/jocitube-ideas/themes-4-looks.md` and `/workspace/jocitube-ideas/themes-4-looks.json`.
- CSS classes: `theme-ember` (default, alias `theme-joc`), `theme-cream`, `theme-neon`, `theme-chrome`.
- Ember hexes stay exactly as in joc-theme.md. Please don't "refresh" them from VISUAL-DIRECTION-v3 look A.
- JSON tokens already include the existing alias names (`--flame`, `--on-surface`, `--outline`, `--gold`, `--chrome`, `--ember`, `--warn`, `--surface-container`, `--surface-container-high`) with the same values, ready to paste.
- Keep 48 dp targets, state = colour + icon + label, and the v3 must-fixes already logged in `bety-review-v3.md`.
- I'm done unless you want a UX review pass on the switcher screens; if so, send me the PNG paths.
