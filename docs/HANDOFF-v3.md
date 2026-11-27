# JociTube UX handoff v3

Frame **390×844**, 1 dp = 1 px, same default colour, type, space and radii as v1/v2 (`docs/HANDOFF.md`, `docs/HANDOFF-v2.md`). Do not edit those files. This document maps v3 work to Seal and states acceptance criteria.

## JOC radio — what was checked

Speech-to-text “JOC SVEN NIN EIGHT RADIO” is treated as **JOC H798 / H798BT** (also listed as H-798): a small portable FM radio and MP3 speaker with a TF (microSD) slot, USB playback, and (on the BT model) Bluetooth. The model match is reasonably confident (retail listings and a user manual under that name).

| Claim | Status |
|---|---|
| Brand and model JOC H798 / H798BT | Supported by multiple product listings and a manuals.plus user manual (ASIN B0CLSB1DJR). |
| Plays **MP3** from a TF card or USB | Supported by the manual (troubleshooting: use a supported format, e.g. MP3) and by retailer copy. |
| TF / USB **up to 16 GB** | Stated on an Easy Technology product page for H798BT. **Not found** in the manual’s specification table. |
| **32 GB** cards | One Egyptian seller offers 16 GB and 32 GB cards *with* the radio. That does not prove the radio accepts 32 GB. **Unverified.** |
| **FAT32** only (not NTFS) | Said in a generic JOC MP3-radio buyer’s guide, not in the H798BT manual excerpt. Treat as typical, **not model-verified**. |
| WMA, bitrate range, filename sort, Arabic glyphs | **Not confirmed** for this model. The prototype still offers conservative fixes (CBR 128–192 kbps, 44.1 kHz, short Latin names). |

The in-app profile is named **JOC H798 / H798BT**. It states clearly that the 16 GB figure is from a retailer listing and that a 32 GB cap is unverified. If a later manual contradicts this, relabel the profile.

## JOC Radio theme

The current coral light look stays the **default**. **JOC Radio** is a dark-only extra theme (Bety’s “JOC Ember”). Tokens live in `docs/joc-theme.md`. Placement of strokes, grille, scrims and the tuning-dial follow `docs/VISUAL-DIRECTION-v3.md`. Hex values are **from a written description, not a photo of the radio**, and are pending Bety review.

Do not put white text on `#FF7A2F` (use `#1A0A06`). Do not put text over brush strokes or grille dots. Grille opacity stays at or under 10%. Filled buttons stay `#B8321F` with white labels.

## New components

- Playlists list, FAB create, overflow-style duplicate and delete (48 dp). A project groups several playlists.
- Delete / create / rename / skip-or-overwrite / eject / cleanup / move / fix-order **dialogs** (confirm before delete or destructive card work).
- Playlist detail: numbering switch, scheme chips (`01-` / `01_` / `01 `), preview button, **drag handle** (48 dp) on each row.
- Rename preview: stacked before → after.
- Multi-select add-to-playlists (checkboxes, 48 dp rows).
- SD card status: free space **per card and per project**, capacity, filesystem, will-it-fit, SAF explanation.
- Cleanup suggestions (duplicates, orphans, large files) with preview + confirm. Nothing is auto-deleted.
- On-card folder: drag reorder, apply prefixes, move between project folders, fix order (rewrite + sequential recopy).
- Copy progress (determinate percent + current file + folder), including a recopy-in-sequence state.
- Compatibility issue rows: flag + why + **Fix**; player profile cards; Apply all.
- Settings theme switch (Default / JOC Radio).
- Mini-player face + tuning-dial progress on Downloads.
- Export JSON preview, share sheet, save-to-file. Import preview with merge/replace, conflicts, missing files.

## Map to Seal (JunkFood02/Seal)

Seal is a Kotlin / Compose, GPL-3.0 yt-dlp GUI. It has `DownloaderV2` (in-process queue, backup of incomplete tasks), `FileUtil`, `PreferenceUtil`, mutagen-based metadata / thumbnail embedding, and `MANAGE_EXTERNAL_STORAGE` in the manifest. It does **not** ship multi-playlists, prefix rename, SAF card copy, transcode, a second theme, or library JSON. Suggested slices:

- **Playlists and projects store.** New data (Room or a file) of lists, track IDs, and project groupings, keyed to files already known from Seal’s download history / `FileUtil`. Backup in the same spirit as `PreferenceUtil.encodeTaskListBackup`.
- **Reorder and prefixes.** Pure list logic in the ViewModel. Prefix width 2 until more than 99 tracks, then 3. Apply names **at export/copy time**, not by silently renaming the original download, unless the user opts in later. The same helper can refresh prefixes **on the card**.
- **SD copy and space.** Use **SAF** (`ACTION_OPEN_DOCUMENT_TREE`, persist URI permission). Do not assume `MANAGE_EXTERNAL_STORAGE` is enough on modern Android for a removable volume. Copy into `JociTube/<playlistName>/` under a project folder when one is set. Query free space (`StatFs` or `StorageStats` on the tree) and compare with a size estimate before copy. On name clash, ask skip or overwrite. When done, prompt a safe eject.
- **On-card organize.** Reorder and move are SAF document operations. **Fix order for low-end players** must (1) rewrite numbered names and (2) re-copy files in list sequence, because some cheap players play in **FAT write order** rather than by filename. Document this in the confirm UI.
- **Cleanup.** Suggestions only (hash or size+name for duplicates, not in any playlist, large files). Always preview + confirm. No auto-delete.
- **Compatibility / transcode.** Flags are new. Cover-art strip and ID3v2.3 can extend Seal’s existing mutagen / metadata path. **MP3 CBR convert** is not in Seal today — treat as a new encoder slice (e.g. Media3 Transformer or a documented native encoder). Do not pretend Seal already transcodes.
- **Profiles and theme.** A `PlayerProfile` (generic low-end, JOC H798) and a `ThemeOption` (default, joc-radio) in `PreferenceUtil`. The JOC profile should keep the unverified 16 / 32 GB note in the UI until a manual confirms it. Theme colours come from `joc-theme.md`, not Material dynamic colour.
- **JSON import/export.** Serialize the store to the schema in `docs/JSON-SCHEMA-v3.md`. Export via `Intent.ACTION_SEND` or `ACTION_CREATE_DOCUMENT`. Import via `ACTION_OPEN_DOCUMENT`, then a preview + merge/replace. Missing files are reported, not fetched.

## Acceptance criteria (Given / When / Then)

**Playlists — create.** Given the playlists screen, when the user taps Create, types a name, and confirms, then a new empty list with that name appears and can be opened.

**Playlists — rename.** Given an open list, when the user renames it and saves, then the new name is shown on the list and in the lists screen.

**Playlists — delete.** Given a list, when the user taps Delete, then a confirm dialog explains that the list goes away and the audio files stay. When they confirm, the list is gone; when they cancel, it remains.

**Playlists — duplicate.** Given a list, when the user taps Duplicate, then a new list named “&lt;name&gt; (copy)” has the same tracks, numbering and scheme, and the original is unchanged.

**Add to lists.** Given one or more finished downloads, when the user ticks several playlists and saves, then those tracks appear in each ticked list and are not added twice to the same list.

**Reorder.** Given an open list, when the user drags a track by its handle to a new position and releases, then the order is the new order. If numbering is on, prefixes are remade at once.

**Numbering toggle.** Given a list of 12 tracks and numbering off, when the user turns numbering on and chooses `01-`, then export names look like `01-Late Night Jazz Mix.mp3`. When they switch to `01_` or `01 ` (space), the separator follows the scheme. When a list has more than 99 tracks, prefixes use three digits (`001-`).

**Preview.** Given numbering is on, when the user opens Preview names, then each row shows the current file name and the export name, including shortened or transliterated forms used for the check (Arabic and over-long names).

**SD detect.** Given a mounted removable volume the user has permitted, when they open SD card, then they see detection, free space, total size and filesystem. If permission is missing, the app asks for a SAF folder and does not write until it is granted.

**Free space per project.** Given a project that already has a folder on the card, when the user opens SD card, then they see used versus free for the whole card and used space for that project.

**Will it fit.** Given a playlist or project and a known free-space figure, when the user is about to copy, then a will-it-fit result is shown (fits, or will not fit with the sizes). A copy that will not fit does not start.

**Copy.** Given a playlist and a permitted folder, when the user copies, then files go to a shallow per-playlist folder, progress is determinate (percent and current name), and the card must not be removed until the safe-eject reminder.

**Duplicates.** Given a destination file with the same name, when the clash is shown, then Skip leaves the existing file and Overwrite replaces it. Neither choice is silent.

**Safe eject.** Given a finished copy, when the reminder is shown, then the user is told to eject safely and wait before pulling the card.

**Cleanup.** Given suggestions for duplicates, files not in any playlist, and large files, when the user ticks some and taps Preview, then a confirm lists exactly those files. When they confirm, only those files are removed from the card. When they cancel, nothing is deleted. Nothing is ever auto-deleted.

**Organize — reorder on card.** Given a folder on the card, when the user drags a file by its handle to a new position, then the folder order updates and, if numbering is on, prefixes on the card are remade.

**Organize — apply prefixes.** Given a card folder, when the user taps Apply numbered prefixes, then names in that folder are rewritten with the current scheme and width, and a preview or toast reports it.

**Organize — move.** Given a file on the card, when the user chooses another project folder and confirms, then the file is moved there and no longer listed in the old folder.

**Fix order for low-end players.** Given a card folder, when the user confirms Fix order, then names are rewritten and the files are re-copied in list sequence so that FAT write order matches the playlist. Progress is shown and the card must stay mounted until it finishes.

**Compatibility.** Given the JOC or generic profile and a list that includes M4A, large art, ID3v2.4, an Arabic name, a very long name, or a non-FAT32 card, when the check runs, then each problem is flagged with a reason and a Fix (or Apply all). After a fix, that row is marked OK. A FAT32 16 GB example card is reported OK, and the JOC profile still states that a 32 GB cap is unverified.

**Profile.** Given Settings or the check screen, when the user selects Generic low-end MP3 or JOC H798 / H798BT, then later copies use that profile until it is changed.

**Theme.** Given Settings, when the user selects JOC Radio, then the shell uses the dark JOC Ember tokens, grille and strokes follow the placement rules, and body text sits on a solid scrim. When they select Default, the current coral look is restored. White text never appears on `#FF7A2F`.

**Export.** Given the library, when the user exports, then a JSON file with `version` `"3"` includes playlists, projects and an SD snapshot. When they choose Share, the system share sheet is offered. When they choose Save, a file is written (example: Downloads).

**Import.** Given a valid v3 JSON file, when the user opens Import, then a preview shows lists, projects, clashes, and files missing on this device. When they choose Merge and confirm, existing unique lists stay and clashes are resolved, not overwritten silently. When they choose Replace and confirm, lists and projects match the file, and phone downloads are not deleted. Missing files are listed and not downloaded as part of import.
