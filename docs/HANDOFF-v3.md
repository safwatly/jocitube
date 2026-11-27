# JociTube UX handoff v3

Frame **390×844**, 1 dp = 1 px, same colour, type, space and radii as v1/v2 (`docs/HANDOFF.md`, `docs/HANDOFF-v2.md`). Do not edit those files. This document maps v3 work to Seal and states acceptance criteria.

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

## New components

- Playlists list, FAB create, overflow-style duplicate and delete (48 dp).
- Delete / create / rename / skip-or-overwrite / eject **dialogs** (confirm before delete).
- Playlist detail: numbering switch, scheme chips (`01-` / `01_` / `01 `), preview button, **drag handle** (48 dp) on each row.
- Rename preview: two-column before → after.
- Multi-select add-to-playlists (checkboxes, 48 dp rows).
- SD card status: free space, capacity, filesystem, SAF explanation.
- Copy progress (determinate percent + current file + folder).
- Compatibility issue rows: flag + why + **Fix**; player profile cards; Apply all.

## Map to Seal (JunkFood02/Seal)

Seal is a Kotlin / Compose, GPL-3.0 yt-dlp GUI. It has `DownloaderV2` (in-process queue, backup of incomplete tasks), `FileUtil`, `PreferenceUtil`, mutagen-based metadata / thumbnail embedding, and `MANAGE_EXTERNAL_STORAGE` in the manifest. It does **not** ship multi-playlists, prefix rename, SAF card copy, or transcode. Suggested slices:

- **Playlists store.** New data (Room or a file) of lists and track IDs, keyed to files already known from Seal’s download history / `FileUtil`. Backup in the same spirit as `PreferenceUtil.encodeTaskListBackup`.
- **Reorder and prefixes.** Pure list logic in the ViewModel. Prefix width 2 until more than 99 tracks, then 3. Apply names **at export/copy time**, not by silently renaming the original download, unless the user opts in later.
- **SD copy.** Use **SAF** (`ACTION_OPEN_DOCUMENT_TREE`, persist URI permission). Do not assume `MANAGE_EXTERNAL_STORAGE` is enough on modern Android for a removable volume. Copy into `JociTube/<playlistName>/`. On name clash, ask skip or overwrite. When done, prompt a safe eject (`MediaStorage` / volume eject or a clear reminder if the API is unavailable).
- **Compatibility / transcode.** Flags are new. Cover-art strip and ID3v2.3 can extend Seal’s existing mutagen / metadata path. **MP3 CBR convert** is not in Seal today — treat as a new encoder slice (e.g. Media3 Transformer or a documented native encoder). Do not pretend Seal already transcodes.
- **Profiles.** A `PlayerProfile` (generic low-end, JOC H798) stored in `PreferenceUtil`. The JOC profile should keep the unverified 16 / 32 GB note in the UI until a manual confirms it.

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

**Copy.** Given a playlist and a permitted folder, when the user copies, then files go to a shallow per-playlist folder, progress is determinate (percent and current name), and the card must not be removed until the safe-eject reminder.

**Duplicates.** Given a destination file with the same name, when the clash is shown, then Skip leaves the existing file and Overwrite replaces it. Neither choice is silent.

**Safe eject.** Given a finished copy, when the reminder is shown, then the user is told to eject safely and wait before pulling the card.

**Compatibility.** Given the JOC or generic profile and a list that includes M4A, large art, ID3v2.4, an Arabic name, a very long name, or a non-FAT32 card, when the check runs, then each problem is flagged with a reason and a Fix (or Apply all). After a fix, that row is marked OK. A FAT32 16 GB example card is reported OK, and the JOC profile still states that a 32 GB cap is unverified.

**Profile.** Given Settings or the check screen, when the user selects Generic low-end MP3 or JOC H798 / H798BT, then later copies use that profile until it is changed.
