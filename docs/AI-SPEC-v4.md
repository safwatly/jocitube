# JociTube AI spec v4

A small, add-only slice (`index-v4.html`). v1, v2 and v3 files are unchanged. This mockup covers two optional assistant features only: natural-language YouTube search, and suggested organize-and-rename on an SD card. Frame **390×844**, default colours as in v1 (`#C43F36`). The JOC Radio theme stays in v3.

Modi approved (SMS): use AI to search YouTube and to organize files on the memory card.

## Rules

- **Off by default.** A Settings switch turns the features on. While it is off, no query, title or filename is sent, and Search / Organize show a gate that points to Settings.
- **Your endpoint, your key — or a local model.** The app talks to an OpenAI-compatible HTTP API. The user pastes their own key, or points at a local server such as Ollama (`http://127.0.0.1:11434/v1` in the example). JociTube does not ship a shared vendor key.
- **Privacy.** Only the typed query, titles and filenames may leave the phone. **Audio and video never leave the device.** The Settings screen states this in plain language. A local model keeps that text on the machine that runs it.
- **No silent file changes.** Organize shows a diff preview. The user applies or skips each item. Nothing is auto-deleted. Applied renames can be undone.

## 1. AI YouTube search

The user types a plain request, for example “quiet Quran recitations under 10 min”. The model turns that into:

- a **yt-dlp search query** (in the mock: `ytsearch10:Quran recitation quiet short`)
- **filters** such as duration under 10 minutes and audio-first

Results are listed in rank order. Each row has a short **Why** line that cites the filters (length, “quiet”, recitation). The user can then download with the existing v1/v2 sheet (not re-built here).

The model only sees the typed request and result titles needed to rank them. Media files are not uploaded.

## 2. AI organize on the SD card

Given the card tree and the user’s playlists, the model suggests:

- folder names (example: `/JociTube/Quran-mornings/`, `/JociTube/StarGurus/`)
- grouping and play order
- numbered prefixes (`01-`, widening to `001-` after 99 tracks, same scheme as v3)
- **Arabic to Latin** filenames so a JOC radio can display them (boxes are common with non-Latin names)

The screen is a **diff**: current path/name struck through, suggested path/name beneath, plus a why line. Each row can be selected or skipped. **Apply selected** writes only those rows. **Skip remaining** leaves the rest untouched. **Undo** restores the last applied batch. Cleanup-style deletion is out of scope here; unused files are suggested as “keep in place”, not delete.

## Screens and routes

| Route | Screen |
|---|---|
| `#home` | Shortcuts to search, organize and Settings. |
| `#settings` | AI off-by-default switch, privacy note, Your API / Local model, endpoint and key. |
| `#search` | Natural-language box, yt-dlp query + filters, ranked results with Why. Gated if AI is off. |
| `#organize` | Diff preview, apply/skip, undo. Gated if AI is off. |

Add `?capture` when screenshotting. Add `&ai=on` to open Search or Organize already enabled. Files: `v4-01-settings.png`, `v4-02-search.png`, `v4-03-organize.png`.

## Map to Seal

New, small slice on top of v3’s playlist and SAF card work. Do not fold this into `DownloaderV2`. Suggested pieces:

- `PreferenceUtil` flags: `aiEnabled` (default false), `aiBaseUrl`, encrypted user key, `aiBackend` (`openai_compatible` or `ollama`).
- A thin chat-completions client (no media parts). Time out and fail closed: if the call fails, show a retry, keep files as they are.
- Search: turn the model’s query + filters into a `ytsearch` / `yt-dlp` request already used by Seal, then re-rank titles with one follow-up or with a structured local sort.
- Organize: compute a suggested tree in memory, show the diff, then apply with the same SAF rename/move helpers as v3. Persist an undo log of the last batch (old URI ↔ new URI).

## Acceptance criteria (Given / When / Then)

**Off by default.** Given a fresh install, when the user opens Settings or Search, then “Use AI features” is off, Search and Organize show the off gate, and no request is sent.

**Turn on.** Given AI is off, when the user turns the switch on, then they are told that titles, filenames and the typed query may leave the phone, and Search and Organize become available.

**Turn off.** Given AI is on, when the user turns it off, then later searches and organize calls are blocked and nothing is sent.

**Your API.** Given the user chooses Your API, enters an OpenAI-compatible endpoint and their own key, when they search, then the client calls that endpoint with the query text only (no media).

**Local model.** Given the user chooses Local model and an Ollama-style endpoint, when they search or organize, then the client calls that local endpoint and the key is not required.

**Privacy copy.** Given Settings, when the screen is shown, then it states that only titles, filenames and the typed query can leave the phone, and that audio and video never leave the device.

**Search — translate.** Given AI is on and the user types “quiet Quran recitations under 10 min”, when they tap Search, then a yt-dlp search query and filters (duration under 10 minutes, audio-first) are shown.

**Search — why.** Given ranked results, when the list appears, then each row includes a Why line that refers to those filters or to the user’s wording.

**Organize — preview.** Given a card with mixed folders and at least one Arabic filename, when organize runs, then a diff shows current and suggested names, including Latin transliteration, folder grouping and numbered prefixes, before anything is written.

**Organize — apply or skip.** Given the preview, when the user skips one row and applies the rest, then only the applied rows change on the card. Skipped files stay as they were. No file is deleted.

**Organize — undo.** Given a batch was just applied, when the user taps Undo, then those files return to their previous names and folders.

**Failure.** Given the endpoint is unreachable or the key is rejected, when a search or organize is requested, then an error is shown, no files are renamed, and the user can retry or turn AI off.
