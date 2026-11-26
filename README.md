# JociTube

JociTube is a **clickable HTML mockup** (not an app) of a [Seal](https://github.com/JunkFood02/Seal) / yt-dlp fork concept. It explores a SnapTube-like flow — persistent search and paste, site shortcuts, an audio-first download sheet, and a downloads queue with visible progress — on a 390×844 phone frame.

**Status: mockup only.** This repository is a visual prototype. It does not download media, ship an Android app, or imply affiliation with YouTube, SnapTube, or Google.

**Credits:** UX by Bety, build by DYV.

## Screens

Open `index.html` in a browser. On a desktop you will see the 390×844 frame. Hash routes (also used for the screenshots below): `#home`, `#clipboard`, `#results`, `#sheet`, `#downloads`, `#settings`. Add `?capture` to hide the desktop caption when screenshotting.

| Home | Search results | Download sheet |
| :---: | :---: | :---: |
| ![Home](01-home.png) | ![Search results](02-results.png) | ![Download sheet](03-sheet.png) |

| Downloads | Settings |
| :---: | :---: |
| ![Downloads](04-downloads.png) | ![Settings](05-settings.png) |

- **Home** — typographic JociTube wordmark, persistent “Search or paste a link” field, neutral letter site tiles, example trending cards.
- **Results** — list rows with a download action that opens the sheet.
- **Sheet** — MP3 first and preselected, MP4 demoted, save path `/sdcard/Music/YouTube Audio` shown before confirm, playlist toggle with item count.
- **Downloads** — determinate progress with percent and size; every state has an icon and a label; one job held on cellular with a one-time “Download anyway”.
- **Settings** — save path, Wi-Fi only, default MP3, yt-dlp update (example version), collapsed Advanced.

Titles, file sizes, the yt-dlp version and “last checked” times are example placeholder data only. There are no third-party logos or ads. Design tokens and must-fixes are in `docs/UX-SPEC.md` and `docs/HANDOFF.md`.

## License note

This mockup is original prototype HTML, CSS, JS and screenshots. It is not a fork of Seal and is not itself released under Seal’s license.

A **real JociTube app** would be a **GPL-3.0** fork of [Seal](https://github.com/JunkFood02/Seal) (GNU General Public License v3.0). That would mean publishing source, keeping attribution, and following GPL-3.0 terms for the application code. Do not treat this repository as that app or as a Seal release.
