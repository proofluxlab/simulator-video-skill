# One Turn Becomes Three — Gear Ratio Spin — Example

**Format:** 1080×1920 (9:16) · 20 s · seamless loop (t=20 equals t=0) · black stage · [Working simulator: `one-turn-becomes-three.html`](one-turn-becomes-three.html)

## Mechanic

Spin — a big 36-tooth neon gear drives a small 12-tooth gear. The small gear spins exactly 3× faster in the opposite direction, so one big turn becomes three small turns. Marker teeth make every turn countable.

## Hook

"ONE TURN BECOMES THREE!" — shown at the top of the stage from frame 1, with the subtitle "36 TEETH → 12 TEETH".

## The Math

Both gears share one module, so tooth size matches: m = 2R/N = 600/36 = 200/12 = 50/3 ≈ 16.67 px. Centre distance is exactly R₁+R₂ = 300+100 = 400 px, so the pitch circles touch at the mesh point (740, 1020).

Angular speed scales inversely with tooth count:

ω₂ = ω₁ × N₁/N₂ = ω₁ × 36/12 = 3 × ω₁

In the 20 s loop the big gear makes exactly 3 clockwise turns (ω₁ = 3π/10 ≈ 0.9425 rad/s) and the small gear makes exactly 9 counter-clockwise turns (ω₂ = −9π/10 ≈ −2.8274 rad/s). Both markers return to their start pose at t=20 s, so the loop is seamless.

Tooth phase matters: with tooth 0 centred at angle 0 on both gears, the small gear needs the offset θ₂(t) = 13π/12 − 3·θ₁(t) so a small-gear gap — not a tooth — meets the big gear's tooth at the mesh point. Addendum 0.80m and dedendum 1.05m leave 0.25m ≈ 4.17 px radial clearance, so teeth mesh with visible backlash and zero overlap.

Tooth clicks: 36 teeth × 3 turns = 108 tooth passings per loop = 5.4 clicks/s. Every 12 clicks is exactly one small-gear turn; every 36 clicks is one big-gear turn.

## Agent Prompt

> Build a complete, zero-dependency, single-file HTML5 Canvas 2D web simulator (`one-turn-becomes-three.html`, all HTML/CSS/JS inline, zero external assets or CDNs) for "One Turn Becomes Three", a vertical 9:16 satisfying math short. Internal canvas 1080×1920 on pure black (#000000), CSS-scaled to fit the viewport at 9:16 with no cropping or scrollbars. The build/playback machine is a modest CPU-only computer and it must also run smoothly on a phone: pre-render each gear once to an offscreen canvas (glow/shadowBlur only there), and per frame only rotate + drawImage the sprites, draw text, and draw one pre-rendered mesh-spark sprite.
>
> Gears: big gear N₁=36 teeth, pitch radius R₁=300 px, centre (440, 1020), neon cyan #00E5FF; small gear N₂=12, R₂=100 px, centre (840, 1020), neon gold #FFD166. Shared module m=50/3≈16.67 px, addendum 0.80m, dedendum 1.05m. Trapezoid teeth: tooth angular thickness at the pitch circle 0.42τ (τ=2π/N), root half-angle 0.27τ, tip half-angle 0.13τ, tooth 0 centred at angle 0. Bake into each sprite: dashed pitch circle, hub ring, lightening holes, centre axle, and tooth 0 filled white with a glowing marker dot at (0.78R, 0) so turns are countable.
>
> Animation: requestAnimationFrame + performance.now(), t = elapsed % 20, frame-rate independent. θ₁(t) = (3π/10)·t clockwise; θ₂(t) = 13π/12 − 3·θ₁(t) counter-clockwise — the 13π/12 phase offset locks a small-gear gap onto the mesh point (740, 1020) at t=0; do not omit it. At t=20 s the big gear has made exactly 3.0 turns and the small gear exactly 9.0, markers back at start. Hookline "ONE TURN BECOMES THREE!" top-centre from frame 1; formula builds term by term — ω₂ = ω₁ × N₁/N₂ at 0.8 s, = ω₁ × 36/12 at 3.2 s, = 3 × ω₁ (gold) at 6.0 s — then holds and fades at the seam. Live counters "BIG TURNS 0.0 → 3.0" and "SMALL TURNS 0.0 → 9.0" in pill panels; the small counter races exactly 3× faster. A spark sprite at the mesh point pulses on every tooth click. Watermark "@proofluxlab" bottom-centre.
>
> Sound: original Web Audio synthesis only, zero audio files, AudioContext created/resumed only on first user gesture. Master gain → compressor → destination and → MediaStreamDestination for recording. Tooth click k=0..107 fires at t = k×20/108 (108 per loop, 5.4/s, never both k=0 and k=108): triangle oscillator, base frequency 1180 × 2^(min(8, floor(k/12))×2/12) Hz (pitch steps up a whole tone per small-gear turn), pitch envelope ×1.6 → ×1 over 18 ms, bandpass at 2× frequency Q=6, gain 0 → 0.22 in 2 ms then exponential decay to 0.0001 over 70 ms, slight alternating stereo pan, nodes disconnected on ended. Final warm chord (C4+E4+G4+C5 sines, lowpass 1200 Hz) once at t=19.92 s blooming across the loop seam.
>
> Controls (HTML, below canvas, ≥52 px touch height): Play/Pause (auto-plays visually, audio muted until first click), Replay (t=0, reset click tracker), Mute/Unmute, and Record 20 s WebM — reset to t=0, merge canvas.captureStream(60) with the audio destination stream, MediaRecorder with MIME fallback vp9/opus → vp8/opus → webm → mp4, 12 Mbps video / 192 kbps audio, live progress on the button, auto-stop at exactly 20.0 s, download the blob; show a toast if recording is unsupported.
>
> QA before output: single file, zero external requests/console errors; θ₂(0)=π+π/12 with a big tooth inside a small gap at (740, 1020) and zero overlap through the full rotation; counters 0.0→3.0 and 0.0→9.0 exactly 3× apart, formula complete by 6.4 s, markers identical at t=0 and t=20; AudioContext dormant until gesture, exactly 108 clicks per loop, chord once at the seam, Record downloads a synced 20 s file; shadowBlur never in the rAF loop; usable at 390×844 with no horizontal scroll.

## Scene Parameters

| Parameter | Value |
| --- | --- |
| Gears | Big 36 teeth R=300 px at (440, 1020) cyan · Small 12 teeth R=100 px at (840, 1020) gold |
| Module | m = 50/3 ≈ 16.67 px (same both gears), clearance 0.25m ≈ 4.17 px |
| Speeds | ω₁ = 3π/10 CW · ω₂ = −9π/10 CCW (exactly 3×, opposite) |
| Turns per loop | Big 3.0 · Small 9.0 |
| Phase offset | θ₂(0) = 13π/12 (gap meets tooth at mesh point) |
| Stage | 1080×1920, black (#000000) |
| Loop | 20.0 s, deterministic, t=20 equals t=0 |
| HUD | Hookline, formula build-up, BIG/SMALL TURNS counters, mesh spark |
| Watermark | @proofluxlab (bottom) |

## Sound Design

Original synthesized Web Audio clicks only — no audio files. One soft tooth-click per tooth passing the mesh point: 108 clicks per loop (5.4/s), pitch stepping up a whole tone at each completed small-gear turn (1180 → 2970 Hz), plus a warm C-major chord at the loop point. AudioContext is created/resumed only after a user gesture.

## Capture Settings

- Resolution: 1080×1920
- Frame rate: 60 fps
- Duration: exactly 20.0 s, starting at t=0
- Codec: H.264 MP4 (built-in Record button exports WebM; remux to MP4 if a platform rejects WebM)

## Caption + Hashtags

One turn becomes three! ⚙️ A 36-tooth gear drives a 12-tooth gear, so the small one spins exactly 3× faster: ω₂ = ω₁ × 36/12. Count the marker dots — 3 big turns, 9 small turns, perfect loop. #GearRatio #MathIsBeautiful #Satisfying #Simulator #ScienceTok #STEM #Loop #OddlySatisfying #proofluxlab
