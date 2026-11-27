# JociTube UX spec v2

Clickable HTML prototype at **390×844** (`index-v2.html`). This is a behaviour-level copy of public SnapTube flows, not of SnapTube’s brand. The app name stays **JociTube**; the accent stays `#C43F36`. No SnapTube name, logo or assets.

Sources checked (public, lean — no app install, no mass video download): CHIP’s SnapTube walkthrough (home is an in-app browser; quality then path then Download); Xiaomi GetApps listing for `com.snaptube.premium` (download or floating control, then video/audio quality, MP3 and M4A); Ashampoo’s how-to (search, play, Download, video or audio, then confirm); SnapTube use-guide pages (search/URL bar, site icons, Night Mode under Settings, clipboard link identification); CNET and a 2018 user manual (bottom **My Files**, plus a **Me**/settings area); guides describing a Downloads section with **pause and resume**. One 2025 guide calls the in-page control a red download button; some store copy calls it yellow. JociTube uses its own coral FAB at the bottom right, as requested.

Example titles, sizes and URLs are placeholders. This is a personal-use media-saver concept, not a YouTube or SnapTube product.

## Flows

1. **Browse in-app.** Home has a top “Search or paste a link” field and a grid of platform tiles (YouTube, Instagram, Facebook, TikTok, and others). The field is the entry to an in-app browser, as SnapTube’s home search bar is. A tile or a keyword opens a simulated site or search page inside the app (no live web). Opening a watch page shows a fake player and a floating coral download button at the bottom right.
2. **Pick a format.** Tapping the floating button, or confirming a pasted/shared link, opens the same bottom sheet. Video resolutions with example sizes are listed first (1080p–360p), then MP3 and M4A. A row only selects. The sticky **Download** button starts the job, reflects the choice (“Download 1080p”), and shows the save path first.
3. **Clipboard.** A dismissible **Link detected** popup (not a silent hijack) offers Download or Not now. Settings has a “Detect copied links” switch (opt-in in a real app).
4. **Manage and play.** The Downloads tab shows determinate progress with pause and resume (progress is kept). **My files** lists finished items; tapping one opens an in-app player (play/pause). No auto-switch of tabs after confirm; a toast offers View.

## Screens and where the picker sits

| Route | Screen | Picker / key control |
|---|---|---|
| `#home` | Home: search/URL bar, 8 site tiles, “For you” example cards | Cards open the in-app watch page. Pasting a URL uses the clipboard popup. |
| `#browser` | In-app browser (address chrome, back, refresh). Watch mode or search-results mode | Floating download button, bottom right, on a watch page only. It opens the sheet. |
| `#sheet` | Modal bottom sheet over Home or Browser | The format and quality picker lives **only here**: Video (MP4 1080p–360p with sizes) then Audio (MP3, M4A), path, sticky Download. |
| `#clipboard` | Home plus **Link detected** popup | Popup is the entry; Download opens the same sheet. |
| `#downloads` | Downloads queue | Progress, percent and size; Pause on an active row; Resume on a paused row. |
| `#files` | My files | Tap a row to play. |
| `#player` | In-app player | Play/pause on the file; back returns to My files. |
| `#settings` | Settings | Night mode, clipboard detect, save path, Wi-Fi only. |
| `#night` | Home with night mode on | Same layout, dark tokens. The Settings switch also toggles night mode. |

Hash routes are for jumping and for screenshots. Add `?capture` to hide the desktop caption.

## How v2 differs from v1

v1 (`index.html`, `docs/UX-SPEC.md`) is unchanged. v2 is a second prototype of **layout and behaviour**:

- **Entry.** v1 sends search to a results list and uses a “Link detected” chip. v2 treats the top field as an in-app browser: tiles and queries open a simulated page; a copied link uses a **popup**.
- **Download affordance.** v1 uses a per-card download button. v2 uses a **floating coral button at the bottom right of the watch page**, which is the SnapTube-like path.
- **Sheet.** v1 is audio-first (MP3 128 preselected, MP4 demoted). v2 follows the public SnapTube order: **video resolutions with sizes first, then MP3 and M4A**, with 1080p preselected in the screenshot state. Brand colour stays `#C43F36` (SnapTube’s confirm control is often described as yellow; we do not copy that).
- **Navigation.** v1 is Home / Downloads / Settings. v2 adds a **Files** tab and an in-app player, matching the public “My Files” behaviour, and keeps a separate Downloads tab for pause/resume (described in download-manager guides).
- **Night mode.** v1 only follows `prefers-color-scheme`. v2 adds an in-app **Night mode** switch (SnapTube: Settings → Night Mode) and a `#night` route.
- **What stays.** JociTube wordmark, `#C43F36`, 48×48 targets, 8 dp gaps, example-only data, no third-party logos, no ads, save path `/sdcard/Music/YouTube Audio`, and Wi-Fi only.

## Ethics and accessibility

Same baseline as v1: no affiliation implied, no tips for bypassing official restrictions, clipboard watch is opt-in, 48×48 targets, icon-plus-label for download states, announce start/pause/resume/complete (not every tick), honour reduced motion. The in-app browser is a static mock — it does not load real sites.
