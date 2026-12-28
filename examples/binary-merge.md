# Binary Merge — 16 Circles Become 1 — Example

**Format:** 1080×1920 (9:16) · 20 s · seamless loop (t=20 equals t=0) · black stage · [Working simulator: `binary-merge.html`](binary-merge.html)

## Mechanic

Merge — 16 neon circles merge pairwise in stages 16 → 8 → 4 → 2 → 1, hold as one giant glowing circle, then split back to the original 16 so the loop is seamless.

## Hook

"16 CIRCLES BECOME 1!" — shown at the top of the stage from frame 1.

## The Math

Total area is conserved. Each merge doubles a circle's area, so its radius multiplies by √2: 68 → 96.17 → 136 → 192.33 → 272 px. With A = πr², the final circle satisfies 16·π·r² = π·(4r)².

## Agent Prompt

> Build a complete, zero-dependency, single-file HTML5 Canvas 2D web simulator (binary_merge_16_to_1.html, all HTML/CSS/JS inline, zero external assets or CDNs) for "Binary Merge — 16 Circles Become 1".
>
> 1. Target Hardware & Viewport Constraints — CPU-Only / Mobile-Friendly: the build and playback machine is a modest CPU-only computer and must also view smoothly on a smartphone—no GPU, WebGL, or heavy CSS/Canvas blur filters. Achieve crisp neon glow cheaply with layered translucent strokes/radial gradients in Canvas 2D at a smooth 60fps. Stage & Scaling: internal canvas resolution locked to 1080x1920 (9:16) on a pure black background (#000000). Scale the canvas purely via CSS (aspect-ratio: 9 / 16, fit inside 100vw x 100dvh with overflow: hidden) so it displays completely on both phones and desktops with zero cropping and zero scrollbars.
>
> 2. Exact Geometry & Conserved-Area Math — Starting Grid (t = 0.0s): 16 neon circles arranged in a centered 4x4 grid around (540, 1020) with center-to-center spacing S = 220px and starting radius r = 68px (distinct vibrant neon palette: cyan #38f2ff, electric blue #4d8dff, violet #b06bff, magenta #ff3b9a blending smoothly as pairs merge into warm radiant cyan-gold at the climax). Binary Merge Stages (alternating horizontal, vertical, horizontal, vertical): 16 -> 8 radius r -> r * Math.SQRT2 (68.0 -> 96.17px); 8 -> 4 radius r*Math.SQRT2 -> 2r (96.17 -> 136.0px); 4 -> 2 radius 2r -> 2r*Math.SQRT2 (136.0 -> 192.33px); 2 -> 1 radius 2r*Math.SQRT2 -> 4r (192.33 -> 272.0px). Every resting stage strictly satisfies count * pi * r_stage^2 = 16 * pi * r^2 = pi * (4r)^2.
>
> 3. Deterministic 20.0s Seamless Loop (t = elapsed % 20) — Compute ALL positions, radii, colors, HUD states, and flash rings purely from t = ((elapsed % 20) + 20) % 20 (no cumulative physics drift, no Math.random()). Use smooth cubic ease-in-out for motion into merge points: 0.00s-3.40s (16 -> 8) glide 0.20s-2.20s, merge at t=2.20s with expanding neon flash ring + radius pop to r*sqrt(2), hold until 3.40s; 3.40s-6.80s (8 -> 4) vertical glide 3.60s-5.60s, merge at 5.60s flash + pop to 2r, hold until 6.80s; 6.80s-10.20s (4 -> 2) horizontal glide 7.00s-9.00s, merge at 9.00s flash + pop to 2*sqrt(2)*r, hold until 10.20s; 10.20s-13.80s (2 -> 1) glide 10.40s-12.40s, merge at 12.40s double flash ring + pop to 4r (272px); 13.80s-16.80s finale hold, single giant circle pulses with soft luminous aura at (540,1020) highlighting 16*pi*r^2 = pi(4r)^2; 16.80s-20.00s seamless reverse split (1->2 at 16.8s, 2->4 at 17.6s, 4->8 at 18.4s, 8->16 at 19.2s) returns all 16 circles to exact 4x4 starting coordinates, radius r=68px, zero flash alpha by t=20.00s so frame t=20 is pixel-identical to t=0.
>
> 4. On-Canvas Visuals, HUD & Watermark — Draw all text on the 1080x1920 canvas inside safe margins (x: 90..990, y: 160..1760): hookline top-center y=210px visible from frame 1, bold 66px white: "16 CIRCLES BECOME 1!"; stage counter HUD y=310px: "16 -> 8 -> 4 -> 2 -> 1" with current count highlighted; formula y=395px: "A = pi*r^2 • r x sqrt(2) per merge" plus live readout below (total area = 16*pi*r^2, 100% conserved, updating per stage); timer HUD top-right x=960px y=130px monospace 00.0s / 20.0s plus subtle 3px top progress bar; watermark bottom-center y=1790px small "@proofluxlab" 26px rgba(255,255,255,0.55).
>
> 5. Original Procedural Web Audio (Gesture-Gated) — Synthesize original Web Audio API pops only (zero audio files). Do NOT instantiate or resume AudioContext until user clicks/taps any control or canvas. Clean soft glossy pop (pitch-swept sine/triangle + harmonic shimmer, soft compressor) when t crosses merge forward while playing/unmuted: Stage 1 2.20s ~293.7Hz D4; Stage 2 5.60s ~370.0Hz F#4; Stage 3 9.00s ~440.0Hz A4; Stage 4 12.40s ~587.3Hz D5 warm chord; reverse splits gentle descending plucks D5->A4->F#4->D4 lower volume.
>
> 6. Non-Obstructive Controls — Compact translucent control bar (Play/Pause, Replay, Mute/Unmute) outside or docked at bottom edge (height <=48px), never overlaps circles, HUD, or watermark on portrait phones or landscape desktops. Auto-play visually on load; subtle muted-tap-for-sound state until first gesture unlocks audio.
>
> 7. Mandatory QA Checklist — 1 Single-file offline, zero external requests, zero console errors. 2 Radii r, r*sqrt(2), 2r, 2*sqrt(2)*r, 4r (68, 96.17, 136, 192.33, 272px), total area 16*pi*r^2, zero pre-merge overlap. 3 render(0) and render(20) identical, replay resets without drift. 4 Desktop 1280x720 and mobile 390x844 zero scrollbars/cropping, hookline frame 1, controls never cover circles/watermark. 5 AudioContext dormant until gesture, rising pops once per merge, mute silences, lightweight CPU no WebGL/heavy blur.

## Scene Parameters

| Parameter | Value |
| --- | --- |
| Circles | 16 in a 4×4 grid, spacing 220 px, centered (540, 1020) |
| Radii by stage | 68 → 96.17 → 136 → 192.33 → 272 px (×√2 per merge) |
| Palette | Cyan / electric blue / violet / magenta → cyan-gold finale |
| Stage | 1080×1920, black (#000000) |
| Loop | 20.0 s, deterministic, 60 fps, t=20 equals t=0 |
| HUD | Hookline, counter 16 → 8 → 4 → 2 → 1, formula, timer |
| Watermark | @proofluxlab (bottom) |

## Sound Design

Original synthesized Web Audio pops only — no audio files. Pitch rises per merge stage: D4 → F#4 → A4 → D5, with softer descending plucks on the reverse splits. AudioContext is created/resumed only after a user gesture.

## Capture Settings

- Resolution: 1080×1920
- Frame rate: 60 fps
- Duration: exactly 20.0 s, starting at t=0
- Codec: H.264 MP4

## Caption + Hashtags

16 circles become 1! 🟣 Every merge doubles the area, so the radius grows by √2 each time: 16 → 8 → 4 → 2 → 1, and the total area never changes. Watch it split back for a perfect loop. #BinaryMerge #MathIsBeautiful #Satisfying #Simulator #ScienceTok #STEM #Loop #OddlySatisfying #proofluxlab
