# Children of the Cornfield

A tiny browser game: drive at night up an endless corn-lined road toward Hemingford — which you will **never** reach ("Hemingford: 13.7 mi… still 13.7 mi"). Dodge sickle-wielding teens, run over bonus weirdos for points, survive as long as you can.

**Everything lives in one file:** `index.html` (inline CSS/JS, no external assets, no build step).

## How to play
- **Goal:** travel as far as possible. Score increases with distance; bonus targets add big points.
- **Hearts:** 3. Hitting a teen = crash (lose a heart, screen shake, brief invulnerability). 0 hearts = game over.
- **Bonus targets:**
  - **Malachai** (+500) — red-haired figure
  - **the Blue Man** (+300) — blue figure
  - **He Who Walks Behind the Rows** (+1000) — tall shadowy figure, rare, triggers a screen flash
- **Hemingford gag:** the distance counter creeps down, then jumps back up — it never drops below ~3 mi.
- Speed & spawn rate ramp up over time. Best score is kept in memory for the session only (no cookies/localStorage).

## Controls
| Platform | Control |
|---|---|
| PC | ← → / A D steer · ↑ W / ↓ S speed · P pause · Space start/restart |
| Phone | Drag anywhere to steer (or hold left/right half), tap to start |

## Running / hosting
Just open `index.html` in a browser, or drop the single file on any blog/host — it's fully self-contained (canvas art, WebAudio music, SVG-free).

## Music note
The main-atraction song is an **original composition**: a ~132 BPM eurodance loop (kick, offbeat hats, saw bass, supersaw lead arp) over an Am–F–C–G progression, scheduled with a lookahead scheduler for a seamless loop. The "vocal hook" uses the browser's `speechSynthesis` to chant parody lines timed to the music loop, plus an on-screen karaoke banner.

## Notes & quirks
- Audio starts on first user gesture (browser autoplay policy) — the START button unlocks the AudioContext.
- `speechSynthesis` voices vary by device (desktop vs. phone), so the chant sounds different across platforms — that's expected.
- `index.html` should stay under ~100 KB; check with `wc -c index.html`.