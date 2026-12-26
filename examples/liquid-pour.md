# Example: Liquid Pour — Layered Fill

## Concept

A glass vessel fills with three stacked liquid layers — teal, coral, gold —
poured one after another with wobbling surfaces and rising bubbles. The final
layer reaches the brim exactly as a single drop falls, sending a perfect
ripple across the surface before the vessel drains in reverse for the loop.

## Prompt to give the agent

> Use the simulator-video skill. Build a liquid-pour simulator: a glass
> vessel fills with three colored layers poured in sequence, each with a
> wobbling surface and bubbles. End with one drop ripple at the brim, then
> drain in reverse to loop. 1080x1920, 12 seconds, hook text:
> "The last drop is perfect".

## Scene parameters

| Parameter | Value |
| --- | --- |
| Stage | 1080 x 1920, soft cream background `#FFF6E9` |
| Vessel | 560 px wide, 980 px tall, rounded bottom, 10 px glass stroke |
| Layers | Teal `#14B8A6`, coral `#FB7185`, gold `#F59E0B`, equal thirds |
| Pour stream | 26 px wide, slight sine wobble, droplet particles at impact |
| Surface | Spring wobble, damping 0.92, amplitude decays in ~1.2 s |
| Bubbles | 40 per layer, rise 60-120 px/s, pop at surface |

## Capture settings

- 1080x1920, 60 fps, 12 s, MP4
- First frame: stream already falling toward the empty vessel
- Loop cut: drain completes and stream restarts in the same frame
- Audio: soft pour noise per layer, gentle glug on the final drop, -14 LUFS

## Caption pack

- **Hook text:** The last drop is perfect
- **Caption:** Three layers, zero spills, one perfect ripple.
- **Hashtags:** #satisfying #liquid #simulator #asmr #loop #oddlysatisfying
