# JociTube "JOC Radio" theme (extra theme, dark only), by Bety

Note: I had no photo of Modi's JOC radio, so these colours come from his description: reddish fiery brush strokes on a black dotted metal speaker grille. Swap the hex values if a photo turns up.

## Visual direction (Norman: signifiers; Heath: a small peak moment)
- Base: a near-black grille. Background is #0E0B0A with a dot pattern of #8E8A86 dots at 6-10% opacity, about 2 dp dots on a 6 dp grid, like perforated metal. Keep it subtle behind text; it must never sit under body copy at more than 10%.
- Fire: two or three loose brush-stroke swashes (ember red to flame orange to gold) in the header and on the now-playing card only. Use them sparingly, like a radio's faceplate decal, never as a full-screen wallpaper.
- Metal: card edges get a 1 dp chrome hairline (#8E8A86 at 40%) and a faint top highlight, so cards read as knobs and panels.
- Type stays the app's current fonts. Headings in cream, accents in flame.
- Motion: on play, the strokes glow slightly (opacity 0.85 to 1, 600 ms ease). Respect reduced-motion.

## Tokens
| Token | Hex | Use |
|---|---|---|
| bg | #0E0B0A | grille black background |
| surface | #1C1614 | cards, sheets |
| surface-2 | #2A211E | raised cards, inputs |
| grille-dot / chrome | #8E8A86 | dot pattern, hairlines, inactive icons |
| text | #F5E9DC | primary text (warm cream) |
| text-muted | #B9A79A | secondary text |
| flame (accent) | #FF7A2F | links, active tab, progress, icons |
| gold | #FFB347 | highlights, "now playing", badges |
| ember | #E0452B | brush strokes, large decorative fills |
| primary-button | #B8321F | filled buttons (white label) |
| on-flame | #1A0A06 | text on flame or ember fills |
| error | #FF8A7A | error text, always with icon and label |
| success | #7BD88F | done states, always with icon and label |

## WCAG AA pairs (checked; AA = 4.5:1 for normal text, 3:1 for large text and UI)
| Foreground | Background | Ratio | Verdict |
|---|---|---|---|
| #F5E9DC text | #0E0B0A bg | 16.41 | AAA |
| #F5E9DC text | #1C1614 surface | 14.96 | AAA |
| #F5E9DC text | #2A211E surface-2 | 13.16 | AAA |
| #B9A79A muted | #0E0B0A bg | 8.46 | AAA |
| #B9A79A muted | #1C1614 surface | 7.71 | AAA |
| #FF7A2F flame | #0E0B0A bg | 7.54 | AAA |
| #FF7A2F flame | #1C1614 surface | 6.88 | AA |
| #FFB347 gold | #1C1614 surface | 10.04 | AAA |
| #1A0A06 on-flame | #FF7A2F flame | 7.41 | AAA |
| #FFFFFF | #B8321F primary-button | 5.98 | AA |
| #E0452B ember | #0E0B0A bg | 4.72 | AA (use for large text or icons only, to be safe) |
| #1A0A06 on-flame | #E0452B ember | 4.64 | AA |
| #8E8A86 chrome | #0E0B0A bg | 5.72 | AA (inactive icons are fine) |
| #FF8A7A error | #1C1614 surface | 7.81 | AAA |
| #7BD88F success | #1C1614 surface | 10.27 | AAA |

## Don'ts
- No white text on #FF7A2F (fails). Use #1A0A06 on flame.
- No text over the brush strokes or over the grille dots above 10% opacity.
- Never signal state with red/orange alone; pair it with an icon and a label (flame and error are close cousins).
- No copied radio brand logos; the "JOC" mark is our own wordmark.
