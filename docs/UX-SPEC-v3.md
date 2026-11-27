# JociTube UX spec v3

Clickable HTML prototype at **390×844** (`index-v3.html`). **Add-only:** v1 and v2 files are unchanged. v3 adds playlist management, optional numbered filenames, an SD-card copy flow, a low-end player check, a **JOC Radio** theme, JSON import/export, and on-card organize tools. The name stays **JociTube**. The default accent stays `#C43F36`.

## Why this exists

Modi asked (SMS) for multi-playlist management, optional numbered reordering with a prefix scheme so cheap players keep the order, SD / memory-card copy, a compatibility check for “JOC SVEN NIN EIGHT RADIO” — read here as the **JOC H798 / H798BT** pocket FM radio with a TF (microSD) slot — plus a JOC Radio look, JSON share between devices, free-space / project space, and organizing files on the card. See `HANDOFF-v3.md` for what is verified and what is not.

## Flows

1. **Playlists.** Create, rename, duplicate, or delete a list (delete asks for confirm; audio files on the phone are not deleted). A **project** (example: Cairo study kit) groups several playlists. Open a list, add finished downloads to one or more lists, and drag the handle to reorder tracks. After a reorder, prefixes are remade automatically when numbering is on.
2. **Numbered export names (optional, per list).** A toggle writes a zero-padded prefix on **exported** names (the phone copies are not renamed until you copy). Two digits (`01-`) when there are 99 tracks or fewer; three digits (`001-`) above 99. Scheme picker: `01-`, `01_`, or `01` plus a space. **Preview names** shows before → after.
3. **SD card.** The screen shows a detected card (example: 5.4 GB free of 16 GB, FAT32), a used-versus-free bar **per card** and **per project**, a **will it fit** check before copying a playlist or project, and a plain-language note that a real app must use **SAF** (Storage Access Framework). Copying a playlist writes a shallow folder per list (`/JociTube/StarGurus/`). Duplicates offer Skip or Overwrite. When the copy finishes, a **safe eject** reminder appears.
4. **Cleanup suggestions.** Duplicates, files not in any playlist, and large files can be ticked. Cleanup always shows a preview and asks for confirm. **Nothing is auto-deleted.**
5. **Organize on the card.** In a card folder you can drag to reorder, apply or refresh the numbered prefix scheme on the card, move a file between project folders, or run **Fix order for low-end players**. That action rewrites names and then **re-copies the files in list sequence**. Some cheap players ignore the filename and play in **FAT write order**, so a recopy is required. This is noted in the confirm copy.
6. **Compatibility check (before copy).** A **player profile** drives the flags. Each issue has a one-tap fix: convert to MP3 CBR 128–192 kbps at 44.1 kHz, strip large cover art, write ID3v2.3 tags, shorten long or non-Latin filenames (Arabic may show as boxes), use shallow folders, keep the file count per folder modest, and confirm FAT32. “Apply all” is available. Then **Copy to card**.
7. **JOC Radio theme (optional, dark only).** Settings keeps the current look as **Default**. **JOC Radio** (JOC Ember) uses Bety’s tokens in `docs/joc-theme.md`. Hex values are **from a written description, not a photo of the radio**, and are pending Bety review. Stroke placement, grille opacity, solid scrims under text, and the tuning-dial progress idea follow `docs/VISUAL-DIRECTION-v3.md`. Never put white text on `#FF7A2F` (use `#1A0A06`). Never put text over the brush strokes or over the grille dots.
8. **Import and export JSON.** Export playlists, projects, and an SD file-tree snapshot (schema `docs/JSON-SCHEMA-v3.md`, `version` `"3"`). Share through the system share sheet or save to a file. Import shows a preview, a merge or replace choice, name clashes, and files missing on this device.

## Screens and routes

| Route | Screen |
|---|---|
| `#home` | Shortcuts to playlists, SD card, the player check, and share library. (Browser and download sheet stay in v2.) |
| `#playlists` | Project + all lists, with duplicate and delete. FAB creates a list. |
| `#create` / `#rename` / `#delete` | Dialogs on top of the lists or the open list. |
| `#playlist` | One list: numbering toggle, scheme picker, drag-to-reorder tracks, add, copy. |
| `#preview` | Before and after export names. |
| `#add` | Tick one or more lists, then add the selected files. |
| `#files` / `#downloads` / `#settings` | Library, now-playing + tuning-dial progress, theme and default player profile. |
| `#sdcard` | Detection, free space per card and per project, will-it-fit, SAF note, copy, organize, cleanup, eject. |
| `#cleanup` | Suggestions with preview and confirm. |
| `#cardfiles` | Files on the card: drag reorder, apply prefixes, move, fix order. |
| `#move` / `#fixorder` | Confirm dialogs on the card-folder screen. |
| `#compat` | Profile + flags + one-tap fixes. |
| `#copy` | Determinate copy (or sequential recopy) into a per-playlist folder. |
| `#conflict` | Skip or overwrite a duplicate name. |
| `#eject` | Safe-eject reminder after a finished copy. |
| `#export` / `#share` | JSON preview; share sheet or save to a file. |
| `#import` | Incoming preview, merge or replace, conflicts, missing files. |

Add `?capture` when screenshotting. Add `&theme=joc` for the JOC Radio theme. Default-theme files: `v3-01-playlists.png` … `v3-09-eject.png` (unchanged). Newer shots: `v3-10-theme-settings.png` … `v3-18-cleanup.png`.

## How v3 differs from v1 and v2

v1 is the audio-first downloader shell. v2 is the SnapTube-like browser, floating download button, and My files player. v3 does not replace those. It adds **library and card** tools: several playlists and projects, filename prefixes for dumb sort order, SAF-aware card copy, free-space and on-card organize, a player-profile check aimed at a pocket radio, an optional JOC Radio theme, and JSON share. Five-item navigation adds a **Lists** tab. The default theme is unchanged.

## Theme rules (JOC Radio)

- Tokens: see `docs/joc-theme.md`. Background `#0E0B0A`, flame `#FF7A2F`, buttons `#B8321F` with white labels, cream text `#F5E9DC`, on-flame `#1A0A06`.
- Fiery SVG strokes (max one or two per screen): under the wordmark, as a swipe under the active nav tab (not behind the label), a flame gradient on progress with a rough leading edge, a torn edge on the right of filled buttons (label stays clear of it), and a short flick on a Saved row. Respect `prefers-reduced-motion`.
- Black dotted grille (2 px dots, 6 px pitch, about 9% opacity, never above 10%) on the header and the mini-player face only. Chrome hairline under the header. **Text always sits on a solid scrim.** Not behind lists or settings.
- Downloads progress uses a **tuning-dial** (ticks + gold needle mapped to percent) plus a numeric percent and size.

## Ethics

Still a personal-use saver, not a YouTube, SnapTube, or JOC product. Clipboard and folder access stay user-granted. Compatibility advice is to help files play on a device the user already owns, not to bypass licences. Example names and card figures are placeholders. No copied radio logos.
