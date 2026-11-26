# Seal UX spec

For DYV’s clickable HTML prototype at **390×844**. This pack is text only: no screens, SVGs, or PNGs. DYV draws the prototype.

## Goals

- Get a person from a search, a pasted URL, or a shared link to a finished file with as few decisions as possible.
- Audio first: **MP3 is the default and the first format**. MP4 (360p–1080p) is secondary.
- Make download progress, the save path, and network limits visible. Never fail silently.
- Look original: red-coral brand, **neutral site icons**, no third-party logos or wordmarks.
- Ship ethics and accessibility with the prototype, not as a later pass.

## Core flow

Paste or share-link auto-detect is a **variant entry** into the same download sheet, not a separate screen.

```mermaid
flowchart TD
  Home[Home: search bar + site icons]
  Results[Search results + download actions]
  Sheet[Download sheet]
  Queue[Downloads with progress]
  Settings[Settings]

  Home -->|"query submitted"| Results
  Results -->|"Download on a row"| Sheet
  Home -->|"variant: paste or shared URL detected"| Sheet
  Sheet -->|"confirm MP3 first, or MP4 360–1080p; playlist optional"| Queue
  Home --- Settings
  Queue --- Settings
  Settings -->|"save path, Wi-Fi only, yt-dlp update"| Settings
```

Default save path: `/sdcard/Music/YouTube Audio`.

## Must-fix notes for DYV’s prototype

1. Keep a persistent, obvious search field at the top of Home — do not bury it under site icons (Krug, *Don’t Make Me Think*).
2. Open the download sheet with **MP3 selected and listed first**; nest or visually demote MP4 360 / 480 / 720 / 1080p (Hick’s Law; progressive disclosure).
3. A pasted or shared URL must skip results and open the download sheet, via a dismissible “Link detected” chip — never a silent hijack (Krug; Nielsen: user control and freedom).
4. Running jobs on Downloads must show determinate progress, percent, and size — not an indeterminate spinner alone (Nielsen: visibility of system status; Norman: feedback).
5. Every primary control is at least **48×48 dp**, including result-row download icons, the playlist toggle, and settings switches (Fitts’s Law; Material / WCAG 2.5.5).
6. Pair every state colour with an icon and a text label: queued, downloading, complete, failed, blocked on cellular (WCAG 1.4.1 Use of Colour; Norman: signifiers).
7. If Wi-Fi only is on and the radio is cellular, do not start the job; say why and offer wait or a one-time override (Norman: constraints and feedback; Nielsen: error prevention).
8. The playlist toggle must show the item count and stay reversible until confirm — no silent multi-file download (Norman: mapping; Nielsen: user control and freedom).
9. Site marks are original and neutral — never copied platform logos or the YouTube wordmark (trademark ethics; Jakob’s Law is about familiar *patterns*, not borrowed marks).
10. Show the save path in Settings as the plain string `/sdcard/Music/YouTube Audio`, and repeat it on the download sheet before confirm (Nielsen: recognition rather than recall).

## Ethics and accessibility

- This is a personal-use media saver, not a YouTube or Google product. Do not imply affiliation, and do not market “download anything.”
- The person using the app is responsible for having the right to save the media. Do not include tips for bypassing official restrictions.
- Clipboard watch is **opt-in**. Auto-detect only after an explicit paste or a share intent; the “Link detected” chip is dismissible.
- State the storage-permission rationale in plain language when the path or first download needs access.
- Treat **yt-dlp update** as a trust action: show the current version, then the result of the update (success, already current, or failed).
- Touch targets: **48×48 dp** minimum, at least 8 dp apart.
- Colour contrast meets **WCAG 2.2 AA** (4.5:1 normal text, 3:1 large text and UI components). Ratios for the tokens are in `HANDOFF.md`.
- Do not use colour alone to convey state (WCAG 1.4.1).
- Icon-only actions have visible text or a TalkBack / `contentDescription` equivalent in the prototype (`aria-label` is fine in HTML).
- Announce download state changes (started, failed, complete), not every progress tick. Honour reduced motion.
- Primary titles may ellipsize; they must still reflow under large font scale without covering the confirm action.
