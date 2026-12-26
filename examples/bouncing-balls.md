# Example: Bouncing Balls — Escalating Bounce Loop

## Concept

A single glossy ball drops into a neon ring arena. Every bounce spawns a
smaller echo ball and raises the pitch of the pop sound. At bounce 12 the
arena fills with a synchronized rainbow cascade, then everything collapses
back into the original ball — a seamless loop.

## Prompt to give the agent

> Use the simulator-video skill. Build a bouncing-ball simulator: one ball
> drops into a circular arena, each bounce spawns an echo ball and plays a
> rising pop. After 12 bounces, cascade all balls in a rainbow wave and reset
> to the starting frame. 1080x1920, 10 seconds, loopable, hook text:
> "Wait for bounce 12".

## Scene parameters

| Parameter | Value |
| --- | --- |
| Stage | 1080 x 1920, dark navy background `#0B1026` |
| Arena | Ring radius 420 px, stroke 18 px, cyan glow |
| Ball | Radius 90 px start, -6 px per echo, restitution 0.92 |
| Gravity | 1600 px/s^2, fixed timestep 1/120 s |
| Seed | 42 (deterministic spawn angles) |
| Palette | Cyan, magenta, amber, lime on navy |

## Capture settings

- 1080x1920, 60 fps, 10 s, MP4
- First frame: ball already mid-fall, 200 px above the ring floor
- Loop cut: on the cascade flash frame
- Audio: sine pop per bounce, 300 Hz + 40 Hz per bounce index, -14 LUFS

## Caption pack

- **Hook text:** Wait for bounce 12
- **Caption:** The pitch rise makes it impossible to stop watching.
- **Hashtags:** #satisfying #simulator #physics #loop #asmr #oddlysatisfying
