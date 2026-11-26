# JociTube suggestions

Merged from Bety (UX), Judi (content and learning), Kira (strategy) and DYV (architecture). Ranked by impact (high first), then effort (low first). Overlaps are folded into one row and credited to everyone who raised them.

## Do first

1. **Fork Seal, not a new app.** Keep Kotlin/Compose, `DownloaderV2` and yt-dlp. Ship GPL-3.0 on F-Droid and signed GitHub releases (Obtainium), never Google Play, with no ads, no trackers and no account. (DYV, Kira)
2. **Data and Wi-Fi guard.** Before a playlist or 1080p job, show estimated size and which network will be used. Hold downloads when Wi-Fi-only is on and the radio is cellular; offer a one-time “Download anyway”. Optional monthly data meter. (Bety, Judi, DYV)
3. **yt-dlp update and self-heal.** Use Seal’s existing STABLE/NIGHTLY updater in Settings, with a clear success / already current / failed result. When extraction fails, offer “Update the downloader and retry?” A “site broke?” self-test can follow. (Bety, Kira, DYV)
4. **One-tap “Same as last time”.** Long-press a download icon to reuse the last format, quality and folder. (Bety)
5. **Open shared links in the download sheet.** Reuse Seal’s share and view intents. Clipboard detection, if added later, stays opt-in and must not auto-start a download. (DYV)

## Marketing (Kyty): pending

Kyty’s marketing ideas are waiting on Modi’s OK and are not ranked here.

## Full ranked list

| # | Idea | Why | Impact | Effort | From |
|---|------|-----|--------|--------|------|
| 1 | Data and Wi-Fi guard (size preview, hold on cellular, one-time override; optional data meter) | Stops surprise mobile-data use; Seal already has a metered-network gate to hang this on. | H | L | Bety, Judi, DYV |
| 2 | One-tap “Same as last time” | Repeat downloads shouldn’t re-ask the same questions. | H | L | Bety |
| 3 | Arabic/English tagging and folders (`Language/Channel`, ID3, RTL-safe Arabic) | A mixed Arabic/English library is unusable when files are untagged. | H | L | Judi |
| 4 | F-Droid + signed GitHub releases, never Google Play | Play bans this category; Seal already ships on F-Droid. | H | L | Kira, DYV |
| 5 | Stay GPL-clean, with a first-run permitted-use / ToS note | Seal is GPL-3.0; a clean legal stance protects a sideloaded app. | H | L | Kira, DYV |
| 6 | No ads, no trackers, no account, offline-first | That’s the gap versus adware clones, and it matches a local-first app. | H | L | Kira |
| 7 | yt-dlp update + self-heal (and later a “site broke?” test) | Extractor breakage is the main operational risk; Seal already has the update path. | H | L | Bety, Kira, DYV |
| 8 | Reuse share/view intents for “Link detected”; clipboard later, opt-in only | Share is already in Seal; clipboard is new and must stay user-controlled. | H | L | DYV |
| 9 | Fork Seal rather than start a new app | A greenfield app would rebuild the queue, updater, share entry and F-Droid packaging. | H | M | DYV |
| 10 | Playlist → audiobook mode (chapters, M4B or M3U, cover art) | Long lectures and book readings become resumable books. | H | M | Judi |
| 11 | Learning queues / courses (order, progress, Markdown export) | Matches how playlists are already used as programs and bootcamps. | H | M | Judi |
| 12 | Satisfying finish (Play, Open folder, batch summary) | The end of a download colours how the whole app feels. | M | L | Bety |
| 13 | Voice-friendly Lecture / Music presets (e.g. Opus mono 48–64 kbps, optional silence trim) | Talk audio shrinks sharply; show the estimated size before saving. | M | L | Judi |
| 14 | Save subtitles and transcripts (.srt / .lrc, AR/EN) | Lets people follow, quote and search lectures. | M | L | Judi |
| 15 | Real tests on the existing GitHub Actions builds (reproducible F-Droid builds later) | CI already builds a release; behaviour is almost untested. | M | M | DYV |
| 16 | Smart Library shelves (“Not played yet”, by channel, from playlists) | Downloads pile up; shelves make the library findable again. | M | M | Bety |

WorkManager is not a first step: only consider it later if process death still drops Seal’s `DownloaderV2` queue (DYV).

## Release slices

- **v1 — audio first, for the Moto.** Fork Seal. Default to MP3, save under `/sdcard/Music/YouTube Audio`, and file playlists into folders. Ship the Do first list plus Arabic/English tags. Wi-Fi-only and a size preview are the default, to avoid another high-data bill. F-Droid and signed GitHub only; no Play, no ads.
- **v2 — video and richer playback.** 360p–1080p in the demoted sheet, finish notifications, Lecture/Music presets, subtitles/transcripts, playlist → audiobook.
- **Later.** Learning queues, library shelves, opt-in clipboard, stronger tests/CI, official reproducible F-Droid builds. WorkManager only if needed.
