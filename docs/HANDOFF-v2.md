# JociTube UX handoff v2

Frame **390×844**, 1 dp = 1 px, 4 dp grid. Safe areas: status 48, bottom navigation 80, gesture 34. Brand tokens match v1 (`docs/HANDOFF.md`). This file adds v2 components, routes and the night-mode toggle. Do not edit the v1 handoff.

## Colour

Light and dark tokens are unchanged from v1. Primary is `#C43F36` (on-primary `#FFFFFF`, 5.11:1). Dark / night primary is `#FFB4A8` on surface `#1A1615`.

Night mode in v2 is an **in-app switch** (and the `#night` route). It applies the same dark tokens by setting `html.night`, and does not rely only on `prefers-color-scheme`.

Scrim: `#1C1B1B` at 40% light, 60% night. The floating download button uses `primary` / `on-primary`. Do not use SnapTube yellow, or any third-party brand colour, for site tiles — tiles stay neutral letter marks.

## Type, space, radii

Same as v1: system/Roboto; title 22/28/600, title small 16/24/500, body 16/24/400, body small 14/20/400, label 14/20/500, label small 12/16/500. Space scale 4, 8, 12, 16, 24, 32, 48. Horizontal inset 16. Radii: sm 8, md 12, lg 16, xl 28 (sheet), full 999 (pills, FAB, site marks).

## Components (v2)

- Persistent search/URL field on Home (entry to the in-app browser).
- Site-icon grid, 48 dp neutral circles, 4 columns, text labels.
- In-app browser chrome: back, address, refresh. Watch page = 16:9 stage + metadata. Search mode = result rows. No live web.
- Floating download button: 56 dp, `primary`, bottom right, above the nav, only on a watch page. `aria-label` “Download this page”.
- Download sheet: handle, title, **Video** radios (1080p–360p + example sizes), **Audio** radios (MP3, M4A), save-path row, sticky “Download {choice}”.
- Clipboard popup: modal dialog “Link detected”, URL, Not now / Download. Not a banner chip.
- Downloads rows: thumb, title, determinate bar, percent and size, 48 dp Pause or Resume.
- My files rows: thumb, title, kind/label; tap opens the in-app player (stage, title, example scrubber, play/pause).
- Settings: Night mode switch, Detect copied links switch, save path, Wi-Fi only.
- Bottom navigation (4): Home, Downloads, Files, Settings. Badge on Downloads while jobs run.

## Routes

`#home` `#browser` `#sheet` `#clipboard` `#downloads` `#files` `#player` `#settings` `#night`

Screenshot file map: `v2-01-home.png` … `v2-09-night.png`. Open `index-v2.html?capture#…`.

## Compose hints (for a later Seal fork)

v1 already maps Home / Downloads / Settings to a `Scaffold` + `NavigationBar`. v2 adds:

- A fourth dest, Files, and a `ModalBottomSheet` whose first group is video quality, second is MP3/M4A (v1 had MP3 first).
- An in-app browser dest (`WebView` in a real app; this prototype is a static mock) with a `FloatingActionButton` end-and-bottom.
- `AlertDialog` for clipboard detect (gated by a Settings switch).
- `DownloaderV2` rows with Pause / Resume, not only cancel.
- A player dest for completed files.
- Night mode as a user setting that pins `darkColorScheme`, independent of system dark.

Dynamic colour stays off so the coral remains original. `minimumInteractiveComponentSize` 48 dp on every icon button, switch, FAB and nav item.
