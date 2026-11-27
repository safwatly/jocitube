# JociTube v3: visual direction (Bety, Nov 27 2026)
Modi's ask: "artistic look, reddish fiery strokes, modern, JOC radio colours, black dotted metal speaker cover".
JOC portable radios (H011UR, H798BT and others) come in black x red ABS bodies with a metal dotted grille, a chrome trim and an amber analog tuning dial.

## A. "JOC Ember" (RECOMMENDED, dark by default like the radio body)
| Token | Hex | Use | Contrast |
|---|---|---|---|
| bg (radio body) | #121212 | app background | |
| surface | #1C1A19 | cards, sheet | |
| surface-2 | #262322 | inputs, chips | |
| joc-red (primary) | #D7262E | MP3 button, active states | white text 5.0:1 (AA) |
| ember orange | #FF6A2B | stroke mid, progress fill | 6.5:1 on bg |
| flame yellow | #FFB020 | stroke tips, highlights | |
| dial amber | #FFC04D | percent, size, numbers (LCD feel) | ~11:1 on bg |
| chrome | #BFC3C7 | icons, dividers, knob | |
| grille dot | #2E2C2B on #161515 | texture only | decorative |
| text | #F5F1EE | body | ~17:1 |
| text-muted | #A8A29E | meta | ~7.5:1 |
| error / done | #FF5449 / #4CC38A | always with icon + label | |

## Where the fiery strokes go (max 1-2 per screen)
1. Brush swipe under the JociTube wordmark in the top bar.
2. Brush swipe behind the active bottom-nav tab (replaces the M3 pill).
3. Progress bar fill as a flame gradient red > orange > yellow, rough brushed leading edge.
4. MP3 primary button: solid joc-red with one torn brush edge on the right.
5. Download-complete peak moment (Power of Moments, peak-end rule): a short flame flick across the row plus the "Saved" label. Respect reduced-motion.
Never behind body text or list rows. Strokes are SVG, aria-hidden.

## Where the black dotted metal grille goes
1. Top bar / header backdrop: dot grid, 2 px dots at 6 px pitch, 8-12% opacity, with a thin chrome bottom edge.
2. Download sheet header (above the format list), like the speaker face of the radio.
3. Mini-player / now-downloading card and the splash screen.
Text always sits on a solid scrim above the texture. Not behind lists or settings.

## Signature detail (Norman: mapping)
Progress shown as a tuning-dial scale (frequency-style ticks, amber needle) in the Downloads list. The needle position maps to percent, so it is both a signifier and decoration. Keep a numeric percent and size next to it.

## Alternatives
B. "Retro Dial" (light): cream #F3E9D8, radio red #B3261E (white 6.5:1), walnut #5A3A22, dial amber #C98A1B for accents only, grille dots #CDBFA8. Warm and nostalgic. Trade-off: strokes look less fiery on cream, it reads vintage rather than modern.
C. "Neon Ember" (dark, bold): #0B0B0C bg, #FF2D2D red, #FF7A00 orange with soft glow on strokes, grille at 14%. Most energetic. Trade-off: glow plus gradients cost readability and battery on OLED, and it gets loud fast. Use glow only on the active tab.
D. "Chrome Minimal": gunmetal #2B2D30, single red #D7262E, chrome #C9CDD2, grille across the whole header, strokes only on the splash and the complete moment. Cleanest and calmest. Trade-off: least "artistic", closest to a stock Material app.

Recommendation: A, with B as a light-theme companion later. Keep every v2 must-fix (48 dp targets, AA contrast, state = colour + icon + label).
