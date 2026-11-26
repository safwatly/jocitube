# Seal UX handoff

Frame: **390×844**. Prototype at 1× (1 dp = 1 px). 4 dp grid. Safe areas: status bar 48, gesture / home indicator 34, bottom navigation 80. Colour tokens, type, space, radii, components, and Compose (Material 3) hints — no screens in this pack.

Primary is an **original red-coral**, not YouTube red (`#FF0000`) and not Material Red. Contrast checked with the WCAG 2.2 relative-luminance formula. AA bars: **4.5:1** normal text, **3:1** large text and UI components.

## Colour tokens

### Light

| Token | Hex | Use | Contrast |
|---|---|---|---|
| `primary` | `#C43F36` | Filled buttons, key icons, selected MP3 | 4.87:1 on `surface`; `on-primary` on `primary` 5.11:1 |
| `on-primary` | `#FFFFFF` | Text / icons on primary fills | 5.11:1 |
| `primary-container` | `#FFDAD4` | Selected chips, soft highlights | — |
| `on-primary-container` | `#3B0A06` | Text on primary container | 13.17:1 |
| `surface` | `#FFF8F6` | App background | — |
| `surface-container` | `#F7F2F0` | Bottom nav, sheets, cards | — |
| `surface-container-high` | `#F0EAE8` | Elevated rows, search field fill | — |
| `on-surface` | `#1C1B1B` | Titles, body | 16.37:1 on `surface`; 15.48:1 on `surface-container` |
| `on-surface-variant` | `#534341` | Secondary labels, metadata | 8.91:1 on `surface` |
| `outline` | `#806662` | Hairlines, unselected controls | 5.01:1 on `surface`; 4.73:1 on `surface-container` (UI ≥ 3:1) |
| `error` | `#BA1A1A` | Failed jobs, destructive text | 6.16:1 on `surface` |
| `success` | `#1B7F4E` | Complete (with a check icon) | 4.77:1 on `surface` |

### Dark

| Token | Hex | Use | Contrast |
|---|---|---|---|
| `primary` | `#FFB4A8` | Filled buttons, key icons, selected MP3 | 10.56:1 on `surface` |
| `on-primary` | `#3B0A06` | Text / icons on primary fills | 10.02:1 |
| `primary-container` | `#7A2D26` | Selected chips, soft highlights | — |
| `on-primary-container` | `#FFDAD4` | Text on primary container | 7.28:1 |
| `surface` | `#1A1615` | App background | — |
| `surface-container` | `#201A19` | Bottom nav, sheets, cards | — |
| `surface-container-high` | `#2B2221` | Elevated rows, search field fill | — |
| `on-surface` | `#F0DEDA` | Titles, body | 13.82:1 on `surface`; 13.22:1 / 11.94:1 on containers |
| `on-surface-variant` | `#D8C2BD` | Secondary labels, metadata | 10.58:1 on `surface`; 10.11:1 / 9.14:1 on containers |
| `outline` | `#A08C89` | Hairlines, unselected controls | 5.65:1 on `surface`; 5.40:1 / 4.88:1 on containers |
| `error` | `#FFB4AB` | Failed jobs (with an error icon) | 10.58:1 on `surface` |
| `success` | `#7FDBA8` | Complete (with a check icon) | 10.77:1 on `surface` |

Scrim behind the sheet: `#1C1B1B` at 40% in light, 60% in dark. Do not use `outline` for body text under 14 dp in light mode if a tighter grey is later introduced — the tokens above already clear 4.5:1.

## Type scale

System UI font (Roboto or the device default; in Compose, `MaterialTheme.typography`). Do not set a custom display face in the prototype.

| Name | Size / line / weight | Letter-spacing | M3 role |
|---|---|---|---|
| Title | 22 / 28 / 600 | 0 | `titleLarge` — screen titles |
| Title small | 16 / 24 / 500 | 0.15 | `titleMedium` — result titles, sheet heading |
| Body | 16 / 24 / 400 | 0.5 | `bodyLarge` — settings values, path, messages |
| Body small | 14 / 20 / 400 | 0.25 | `bodyMedium` — metadata, progress text |
| Label | 14 / 20 / 500 | 0.1 | `labelLarge` — buttons, nav, format chips |
| Label small | 12 / 16 / 500 | 0.5 | `labelMedium` — badges, site names, percent |

Minimum body size is 14. Titles ellipsize at 2 lines; metadata at 1.

## Spacing

4 dp base. Use only this scale: **4, 8, 12, 16, 24, 32, 48**.

- Screen horizontal inset: 16.
- Section gap: 24.
- Related items: 8; typography stack inside a row: 4.
- List row min height: 72 (thumbnail 56 + 8 vertical padding).
- Bottom navigation height: 80, including label.
- Sheet padding: 16, with 24 above the primary button.
- Target spacing: 8 between adjacent 48 dp hits.

## Radii

| Token | Value | Use |
|---|---|---|
| `sm` | 8 | Chips, text fields, small icons wells |
| `md` | 12 | Result rows, settings groups, progress cards |
| `lg` | 16 | Search bar, link-detected chip |
| `xl` | 28 | Modal bottom sheet (top corners) |
| `full` | 999 | Pills, avatar/site icons, circular icon buttons |

## Components

- Top search bar (persistent on Home; becomes the query field on Results).
- Neutral site-icon row (original geometry only).
- “Link detected” chip / banner (dismiss + Open sheet).
- Result row: 56 dp thumb, title, source, duration, 48 dp download action.
- Modal download sheet: handle, title, path line, **MP3 first**, MP4 quality list, playlist toggle with count, primary Confirm.
- Downloads row: thumb, title, state icon + label, determinate bar, percent and bytes, retry on failure.
- Settings rows: path (tappable, shows full string), Wi-Fi only switch, yt-dlp update (version + action).
- Bottom navigation: Home, Downloads, Settings. Badge on Downloads while jobs run.
- System-status snack / inline banner for cellular block and update result.

## Compose (Material 3) mapping, per screen

All screens sit in a `Scaffold` with `NavigationBar` (`Home`, `Downloads`, `Settings`). Colours from `ColorScheme` / `darkColorScheme` using the tokens above. `MaterialTheme.typography` as mapped in the type table. Dynamic colour is **off** so the coral stays original.

**Home.** `TopAppBar` is optional and title-only; the search control is a `DockedSearchBar` or prominent `SearchBar` pinned under the status bar — not a trailing icon. Site icons are a single-row `LazyRow` of 48 dp `Surface` + `Icon` (vector, not bitmaps of real logos). The paste / share variant is a `SuggestionChip` or `Card` (“Link detected”) that calls the same `ModalBottomSheet` as a result-row download. Do not route that path through Results.

**Search results.** Same `SearchBar` in an active / query state. A `LazyColumn` of `ListItem` (or a compact `Card` row) with `leadingContent` thumbnail, `headlineContent` / `supportingContent`, and `trailingContent` = `IconButton` 48 dp (`Icons.Filled.Download`) plus `contentDescription`. Ripple on the row may open detail later; the trailing button is what opens the sheet.

**Download sheet (also the paste/share entry).** `ModalBottomSheet` + `SheetState`. Format choice is a `Column` of `RadioButton` / `FilterChip`: **MP3 is index 0 and pre-selected**; an “Video (MP4)” group then lists 360p, 480p, 720p, 1080p. Playlist is a `Switch` or `FilterChip` with the item count in the label (`Playlist · 12 items`). Path is a read-only `ListItem` (`/sdcard/Music/YouTube Audio`) that deep-links to Settings. Confirm is a full-width `Button` / `FilledTonalButton` (“Download MP3” or “Download 720p”, reflecting the choice). `scrimColor` as specified.

**Downloads.** `LazyColumn` of progress `ListItem`s. `LinearProgressIndicator` determinate; `CircularProgressIndicator` only if the size is still unknown, and only with a text status. State uses `Icons` + a text label (`Downloading 42% · 8.1 MB`) — never a colour bar alone. Failed rows get a `TextButton` “Retry”. Completed rows may show a folder / play affordance. Bind percent changes to a `liveRegion` at coarse intervals.

**Settings.** `LazyColumn` of `ListItem`: (1) Save path — headline “Save to”, supporting `/sdcard/Music/YouTube Audio`, click opens a folder picker later (prototype can stub); (2) Wi-Fi only — `Switch`; (3) yt-dlp — supporting text shows the current version, trailing `TextButton` “Update”. A short supporting line under Wi-Fi only explains that downloads wait on cellular.

Use `minimumInteractiveComponentSize` (48 dp) on every `IconButton`, `Switch`, and nav item. Test both colour schemes at 390×844 and at font scale 1.5 before calling the prototype done.
