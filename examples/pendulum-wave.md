# Pendulum Wave Sync — Example

**Format:** 1080 × 1920 (9:16) · **Duration:** 30 s · **Loop:** seamless (frame at t = 30 ≡ t = 0) · **Stage:** black
**Working simulator:** [`pendulum-wave.html`](pendulum-wave.html) — single self-contained file, no external assets.

## Mechanic

15 neon pendulums of slightly different lengths hang in a row on a black vertical stage. They are released together, drift apart into travelling wave patterns (single wave, double wave, checkerboard…), then — exactly at second 30 — snap back into perfect sync. The payoff is guaranteed by the math, not by luck.

## Hook (first 0.5 s)

Bold hookline at the top from frame 1: **"THEY SYNC AT SECOND 30!"** All 15 bobs start perfectly aligned, with the timer at `00.00s / 30.00s` and the formula on screen. The viewer stays to check the promise.

## The Math

A pendulum's period is **T = 2π√(L/g)** — longer string, slower swing.

Give pendulum *i* (0–14) a whole number of swings in the same total time:

- Swing counts: **N = 30, 31, 32, … 44** swings in **30.0 s**
- Period of each: **T = 30 / N** seconds (1.000 s down to 0.682 s)
- Length of each: **L = g · (T / 2π)²** (g = 9.81 m/s²), mapped to pixels for display

Because every count is a whole number, at t = 30 s every pendulum has completed an exact number of swings and all are back at the release angle together. In between, the slightly different periods phase-shift into wave patterns. Position is computed from elapsed time only — `θ(t) = θmax · cos(2πt / T)` — so there is zero accumulated drift and the loop is exact.

## Agent Prompt (ready to paste)

> Build a complete, single-file HTML5 simulator called "Pendulum Wave Sync" that runs smoothly in any modern desktop or mobile browser.
>
> - **Format & stage:** ONE self-contained `.html` file (inline CSS/JS, zero external assets). Use HTML5 Canvas with a fixed **1080 × 1920 (9:16)** stage, pure black background, CSS-scaled to fit any phone or desktop screen with no cropping or scrollbars.
> - **Physics & math:** 15 neon pendulums of slightly different lengths; all strings and bobs clearly legible. Total cycle is exactly **30.0 s**. Pendulum *i* (0–14) completes **Nᵢ = 30 + i** whole swings (30–44) in 30.0 s, so its period is **Tᵢ = 30 / Nᵢ**. Derive each length from **T = 2π√(L/g)**, i.e. **Lᵢ = g·(Tᵢ/2π)²**, mapped visually to pixels.
> - **Deterministic timing:** derive everything from elapsed time only: `t = elapsed % 30`, `θᵢ(t) = maxAngle · cos(2πt / Tᵢ)`. No per-frame angle accumulation, zero drift. Perfectly aligned at t = 0, drifting into wave patterns, re-syncing at t = 30 with a subtle glow pulse, then seamlessly looping.
> - **Visuals & HUD:** distinct neon hue per pendulum, glowing bobs, subtle motion trails, pivot markers. Bold centered hookline at top: **"THEY SYNC AT SECOND 30!"** HUD shows elapsed timer `00.00s / 30.00s`, swing-count progress (30–44), and the formula **T = 2π√(L/g)**. Small watermark **"@proofluxlab"** at the bottom.
> - **Audio (original, synthesized):** Web Audio API only — a unique pentatonic pitch per pendulum, soft pluck (sine/triangle oscillator + exponential decay + master gain) triggered as each bob crosses center. No audio files, no copyrighted audio. Create/resume the `AudioContext` only after a user gesture.
> - **Controls:** compact Play/Pause, Replay (reset to t = 0), and Mute controls that never obstruct the pendulums.
>
> **QA checklist:** exact alignment at t = 0 and t = 30 · seamless loop with no visible jump · audio starts only after user gesture, no clipping · fits phone and desktop without cropping · deterministic — same frame at the same t every run.

## Scene Parameters

| Parameter | Value |
|---|---|
| Pendulums | 15, in a horizontal row |
| Swing counts (30 s) | 30, 31, 32, … 44 (whole numbers) |
| Periods T = 30/N | 1.000 s → 0.682 s |
| Lengths L = g(T/2π)² | ≈ 0.248 m → 0.115 m, scaled to px |
| Colors | 15 neon hues across the spectrum (red → violet), glowing bobs |
| Stage | 1080 × 1920, pure black |
| Duration / loop point | 30.0 s, loop at t = 30 ≡ t = 0 |
| Frame rate | 60 fps, deterministic from elapsed time |
| Hookline | "THEY SYNC AT SECOND 30!" (top, from frame 1) |
| HUD | Timer, swing counts, T = 2π√(L/g) |
| Watermark | @proofluxlab, small, bottom |

## Sound Design

Original synthesized audio only (Web Audio, no samples): each pendulum gets its own soft pentatonic pluck pitch, triggered as its bob crosses center, with a short exponential decay through a master gain. Early on the plucks land together; mid-video they scatter into a shimmering pattern; at second 30 they land as one chord — the audio payoff matches the visual sync.

## Capture Settings

Record one full loop starting at t = 0: **1080 × 1920, 60 fps, exactly 30.0 s**, H.264 MP4. Start capture on the aligned frame so the loop point is invisible. Keep the hookline, HUD, and watermark inside the safe area.

## Caption + Hashtags

> 15 pendulums. 15 different lengths. One promise: they ALL sync at second 30. ⏱️ The math? T = 2π√(L/g) — each one finishes a whole number of swings (30, 31, 32… 44) in the same 30 seconds. Wait for the re-sync… 👀
>
> #PendulumWave #Physics #MathIsBeautiful #Satisfying #Simulator #ScienceTok #STEM #Loop #OddlySatisfying #proofluxlab
