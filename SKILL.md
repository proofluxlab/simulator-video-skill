---
name: simulator-video
description: >
  Build satisfying, deterministic web simulators (physics toys, domino chains,
  liquid pours, bouncing balls, ASMR loops) and capture them as short vertical
  videos. Use when the user asks for a simulator video, satisfying loop, physics
  simulation clip, domino/ball/liquid animation for Reels, Shorts, or TikTok,
  or a recordable browser simulation in 1080x1920.
---

# Simulator Video Skill

Turn a one-line idea into a polished, recordable web simulator and a loopable
vertical video. The deliverable is always two things: a self-contained simulator
page and a clean 1080x1920 capture of it running.

## Workflow

1. **Pick one mechanic.** One verb only: bounce, pour, topple, merge, slice,
   stack, spin. If the idea needs two mechanics, split it into two videos.
2. **Lock the scene.** Fixed camera, one hero object group, a contrasting
   background, and a single accent palette (2-3 colors max).
3. **Make it deterministic.** Seed all randomness, use a fixed timestep
   (1/120 s substeps), and start the simulation from the same state every run
   so re-records match.
4. **Build the page.** Single HTML file, Canvas 2D or WebGL, no external
   assets. Stage size exactly 1080x1920 CSS pixels scaled to fit the screen,
   devicePixelRatio locked so captures are pixel-perfect.
5. **Add the hook.** First 0.5 seconds must show motion or a near-miss:
   a ball already falling, a domino already tipping, liquid already pouring.
   Never start on a static frame.
6. **Close the loop.** End state must visually match the start state, or cut
   on a full-screen event (splash, flash, all objects settled) so the replay
   feels seamless.
7. **Capture.** Record the canvas with `canvas.captureStream(60)` +
   `MediaRecorder`, or screen-record the stage. Export MP4/WebM at 1080x1920,
   30 or 60 fps, 7-15 seconds.
8. **Caption pack.** Deliver title, on-screen hook text (max 5 words),
   caption, and 5-8 hashtags with every video.

## Simulator Design Rules

- **Readable at thumbnail size:** hero objects at least 80 px wide on the
  1080-wide stage; no thin lines under 4 px.
- **Satisfying physics:** slight exaggeration beats realism — restitution
  0.85-0.95 for balls, gravity 1400-2000 px/s^2, generous squash-and-stretch
  of 5-10% on impact.
- **Sound-ready:** emit a soft click/pop event on every collision with volume
  scaled by impact force, so audio can be layered later even if the capture
  is silent.
- **No UI in frame:** hide cursors, buttons, and scrollbars during capture;
  controls live outside the stage or behind a keypress (Space = restart,
  R = re-seed, H = hide UI).
- **Safe zones:** keep action inside the center 1080x1420; top 250 px and
  bottom 500 px may be covered by platform UI.
- **Performance:** 60 fps sustained on a mid-range laptop; cap particles at
  ~600 and reuse object pools instead of allocating per frame.

## Video Capture Specs

| Setting | Value |
| --- | --- |
| Resolution | 1080 x 1920 (9:16) |
| Frame rate | 60 fps capture, 30 fps minimum export |
| Duration | 7-15 s, loopable |
| Hook | Motion visible in first 0.5 s |
| Text | Max 5 words on screen, bold, high contrast |
| Audio | Collision pops synced to impacts, -14 LUFS |

## QA Checklist

- [ ] First frame already shows motion or imminent action
- [ ] Loop point is invisible on three consecutive replays
- [ ] No cursor, UI chrome, or scrollbars in frame
- [ ] Action stays inside the safe zone
- [ ] Runs at a steady 60 fps; no visible stutter or tunneling
- [ ] Same seed reproduces the identical run
- [ ] Caption, hook text, and hashtags delivered with the video

## Examples

See `examples/` for ready-to-run briefs:

- `examples/bouncing-balls.md` — escalating bounce-count loop
- `examples/liquid-pour.md` — layered color pour and fill
- `examples/domino-chain.md` — timed domino wave with a payoff
