# JociTube UX spec v3

Clickable HTML prototype at **390×844** (`index-v3.html`). **Add-only:** v1 and v2 files are unchanged. v3 adds playlist management, optional numbered filenames, an SD-card copy flow, and a low-end player check. The name stays **JociTube**; the accent stays `#C43F36`.

## Why this exists

Modi asked (SMS) for multi-playlist management, optional numbered reordering with a prefix scheme so cheap players keep the order, SD / memory-card copy, and a compatibility check for “JOC SVEN NIN EIGHT RADIO” — read here as the **JOC H798 / H798BT** pocket FM radio with a TF (microSD) slot. See `HANDOFF-v3.md` for what is verified and what is not.

## Flows

1. **Playlists.** Create, rename, duplicate, or delete a list (delete asks for confirm; audio files on the phone are not deleted). Open a list, add finished downloads to one or more lists, and drag the handle to reorder tracks. After a reorder, prefixes are remade automatically when numbering is on.
2. **Numbered export names (optional, per list).** A toggle writes a zero-padded prefix on **exported** names (the phone copies are not renamed until you copy). Two digits (`01-`) when there are 99 tracks or fewer; three digits (`001-`) above 99. Scheme picker: `01-`, `01_`, or `01` plus a space. **Preview names** shows before → after.
3. **SD card.** The screen shows a detected card (example: 5.4 GB free of 16 GB, FAT32), a used-space bar, and a plain-language note that a real app must use **SAF** (Storage Access Framework) so the user grants a folder on the card. Copying a playlist writes a shallow folder per list (`/JociTube/StarGurus/`). Duplicates offer Skip or Overwrite. When the copy finishes, a **safe eject** reminder appears; do not pull the card out mid-copy.
4. **Compatibility check (before copy).** A **player profile** drives the flags. Each issue has a one-tap fix: convert to MP3 CBR 128–192 kbps at 44.1 kHz, strip large cover art, write ID3v2.3 tags, shorten long or non-Latin filenames (Arabic may show as boxes), use shallow folders, keep the file count per folder modest, and confirm FAT32. “Apply all” is available. Then **Copy to card**.

## Screens and routes

| Route | Screen |
|---|---|
| `#home` | Shortcuts to playlists, SD card, and the player check. (Browser and download sheet stay in v2.) |
| `#playlists` | All lists, with duplicate and delete. FAB creates a list. |
| `#create` / `#rename` / `#delete` | Dialogs on top of the lists or the open list. |
| `#playlist` | One list: numbering toggle, scheme picker, drag-to-reorder tracks, add, copy. |
| `#preview` | Before and after export names. |
| `#add` | Tick one or more lists, then add the selected files. |
| `#files` / `#downloads` / `#settings` | Library and the default player profile. |
| `#sdcard` | Detection, free space, filesystem, SAF note, copy and eject. |
| `#compat` | Profile + flags + one-tap fixes. |
| `#copy` | Determinate copy progress into a per-playlist folder. |
| `#conflict` | Skip or overwrite a duplicate name. |
| `#eject` | Safe-eject reminder after a finished copy. |

Add `?capture` when screenshotting. Files: `v3-01-playlists.png` … `v3-09-eject.png`.

## How v3 differs from v1 and v2

v1 is the audio-first downloader shell. v2 is the SnapTube-like browser, floating download button, and My files player. v3 does not replace those. It adds **library and card** tools: several playlists, filename prefixes for dumb sort order, SAF-aware card copy, and a player-profile check aimed at a pocket radio. Five-item navigation adds a **Lists** tab.

## Ethics

Still a personal-use saver, not a YouTube, SnapTube, or JOC product. Clipboard and folder access stay user-granted. Compatibility advice is to help files play on a device the user already owns, not to bypass licences. Example names and card figures are placeholders.
