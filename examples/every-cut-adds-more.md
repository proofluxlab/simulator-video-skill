# Every Cut Adds More — 5 Cuts, 16 Pieces

**Format:** 1080×1920 (9:16), 20 s seamless loop, pure black stage, watermark `@proofluxlab` bottom-centre.
**Simulator:** [`every-cut-adds-more.html`](every-cut-adds-more.html) — single-file, zero dependencies, open it in any browser.

## Mechanic
Slice. One glowing circle on a black stage is cut by five straight blades that land one by one. Each cut crosses every previous cut inside the circle, so each cut adds more pieces than the last: +1, +2, +3, +4, +5. The pieces are real regions — computed by clipping a 256-gon approximation of the disk against the half-planes of the cut lines (sign-combination regions) — and they ease slightly apart after each cut so the new pieces are countable.

## Hook
`5 CUTS, 16 PIECES!` at the top from frame 1, subtitle `EVERY CUT ADDS MORE`. The promise is on screen before the first cut lands, and the counters prove it: CUTS 0→5, PIECES 1→16.

## The Math
Maximum pieces of a circle from `n` straight cuts, when each new cut crosses every previous cut inside the circle and no three cuts pass through one point:

```text
p(n) = n(n+1)/2 + 1
```

The k-th cut is crossed by k−1 previous cuts, so it is split into k segments and adds exactly k new pieces. Starting from 1 piece, the increments are +1, +2, +3, +4, +5:

| Cuts n | 0 | 1 | 2 | 3 | 4 | 5 |
|---|---|---|---|---|---|---|
| Pieces p(n) | 1 | 2 | 4 | 7 | 11 | 16 |

So `p = 1 + 1 + 2 + 3 + 4 + 5 = 16`, and in closed form `p = n(n+1)/2 + 1`. The cut lines use a pentagram arrangement (disk centre (540, 980), radius 360 px; each line's normal angle −90° + 72°·j, signed distance 70 px from the centre, cut order j = 0, 2, 4, 1, 3), which guarantees every pair crosses inside the circle (max intersection distance ≈ 226.5 px < 360 px) and no three are concurrent. This is verified numerically in the simulator's code comments.

## Agent Prompt

The master prompt below was written with Gemini (pinned chat "Satisfying Web Simulator Prompt Master", Neon High), which validated the math with no corrections and proposed the pentagram cut geometry, then given to Antigravity, which built the single-file simulator.

```text
BUILD TASK: "Every Cut Adds More — 5 Cuts, 16 Pieces"
Create ONE complete file named exactly every-cut-adds-more.html. Do not create other files.

WHAT IT IS
A deterministic, satisfying math simulator for a vertical 9:16 short video: one glowing circle on a pure-black stage is sliced by 5 straight cuts that land one by one. Each cut adds more pieces than the last: +1, +2, +3, +4, +5, ending at 16 pieces. Live counters and a building formula prove it on screen.

HARD CONSTRAINTS
- Single self-contained HTML file, all CSS/JS inline, no CDNs, no external assets, zero dependencies.
- Canvas logical size 1080x1920 (9:16), CSS-scaled preserving aspect ratio, DPR capped at 2.
- Must run smoothly on a modest CPU-only computer (no dedicated GPU) and on a phone: precompute all piece geometry once; no shadowBlur in the frame loop (fake glow with stacked translucent strokes); no per-frame allocations in hot loops; requestAnimationFrame with clamped delta.
- Deterministic and frame-rate independent: state is a pure function of loop time t in [0,20) s; t=20 equals t=0 exactly. No Math.random in the render path.
- AudioContext only after a user gesture; all sound synthesized, no audio files.

MATH (exact — do not change)
- p(n) = n(n+1)/2 + 1; sequence n=0..5: 1, 2, 4, 7, 11, 16. The k-th cut is crossed by k-1 previous cuts, split into k segments, adds exactly k pieces.
- Pentagram cut geometry: centre C=(540,980), R=360; line normals theta_j = -90deg + 72deg*j (j=0..4), signed distance d=70 px from C; cut order j = 0, 2, 4, 1, 3. Verify numerically in comments: every pair intersects inside the disk (max distance about 70/cos(72deg)=226.5 px < 360), no two parallel, no three concurrent.
- REAL REGIONS: for each stage n=0..5, clip a 256-gon disk approximation against the half-planes of the first n cut lines for all 2^n sign combinations (Sutherland-Hodgman); keep non-empty polygons; region counts must be exactly 1,2,4,7,11,16. Stable colour identity per piece across stages, 16 distinct neon colours.

TIMELINE (20.0 s loop)
- 0.00-1.60: whole uncut glowing disk, gentle breathing pulse (4 s period). CUTS 0, PIECES 1.
- Cuts land at t = 2.0, 4.6, 7.2, 9.8, 12.4. Each: 0.45 s bright blade sweep clipped to the disk; counters increment; "+k" badge pops; sequence highlights; formula gains its next term; pieces ease apart (easeOutCubic, 0.8 s) up to 14 px total after all cuts, with bright edge strokes.
- 12.85-16.50: final hold, CUTS 5 / PIECES 16, full formula plus "p = n(n+1)/2 + 1", sequence fully highlighted.
- 16.50-18.50: pieces ease back together, cut lines fade in reverse order, counters step back down.
- 18.50-20.00: whole disk again, identical to t=0. Loop.

HUD (all on canvas so it records)
- Hook from frame 1: "5 CUTS, 16 PIECES!" ~92 px at y~150, cyan accent on "16"; subtitle "EVERY CUT ADDS MORE" ~44 px at y~225.
- Counter pills "CUTS n" / "PIECES p" at y~330; PIECES pops on increment.
- Formula at y~1520 builds term by term: p = 1 + 1 + 2 + 3 + 4 + 5 = 16, then "p = n(n+1)/2 + 1" in the final hold.
- Sequence strip "1 2 4 7 11 16" at y~1620, reached numbers bright, current circled.
- Watermark "@proofluxlab" bottom-centre y~1855, white at 55% opacity. Exactly that handle.

SOUND (Web Audio, synthesized, original)
- Per cut: filtered noise whoosh (bandpass 400->2400 Hz, 0.18 s) + ping rising per cut: 523, 587, 659, 784, 880 Hz; fifth cut adds a soft chord shimmer (880+1108+1318 Hz). Master gain ~0.5 with a compressor; mute toggles master gain; each sound fires exactly once per cut per loop pass.

CONTROLS
- Play/Pause, Replay, Mute/Unmute, Record 20 s WebM (canvas.captureStream(60) + audio MediaStreamDestination, MIME fallback vp9/opus -> vp8/opus -> webm -> default, auto-stop at exactly 20.0 s, download as every-cut-adds-more.webm). Keyboard: Space, R, M.

QA
1. Region counts exactly 1,2,4,7,11,16. 2. t=0 equals t=20. 3. Counters reach 5/16, formula ends "= 16". 4. Watermark exactly "@proofluxlab", hook visible from frame 1. 5. No external requests; works via file:// offline. 6. Record yields ~20 s WebM with audio. 7. No console errors.
```

## Scene Parameters

| Parameter | Value |
|---|---|
| Canvas | 1080×1920 logical, DPR capped at 2 |
| Loop | 20.0 s, seamless (t=20 = t=0) |
| Disk | centre (540, 980), radius 360 px |
| Cut lines | pentagram: normals −90° + 72°·j, offset 70 px, order j = 0, 2, 4, 1, 3 |
| Cut times | 2.0, 4.6, 7.2, 9.8, 12.4 s (0.45 s blade sweep each) |
| Pieces | real clipped regions, counts 1 → 2 → 4 → 7 → 11 → 16 |
| Separation | up to 14 px radially, easeOutCubic |
| Final hold | 12.85–16.50 s at 16 pieces |
| Reset | 16.50–18.50 s pieces rejoin, counters step down |

## Sound Design
Original synthesized Web Audio only — no audio files, AudioContext starts after a user gesture. Each cut fires a filtered noise whoosh (bandpass sweep 400→2400 Hz) plus a ping whose pitch rises per cut (523, 587, 659, 784, 880 Hz), so the ear hears the increments grow. The fifth cut adds a soft chord shimmer. Master gain ≈0.5 through a compressor; Mute toggles the master gain.

## Capture Settings
Use the built-in **Record 20 s WebM** button: it restarts the loop at t=0, records `canvas.captureStream(60)` plus the synthesized audio, auto-stops at exactly 20.0 s, and downloads `every-cut-adds-more.webm`. MIME fallback: `video/webm;codecs=vp9,opus` → `vp8,opus` → `video/webm` → browser default. Controls (Play/Pause, Replay, Mute/Unmute, Record) are HTML buttons outside the canvas, so they never appear in the recording.

## Caption + Hashtags

5 cuts. 16 pieces. Every cut adds more than the last 🔪✨ p = n(n+1)/2 + 1 — did you guess 16?

#math #satisfying #geometry #puzzle #oddlysatisfying #mathfacts #shorts
