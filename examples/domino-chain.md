# Example: Domino Chain — Timed Wave Payoff

## Concept

Sixty pastel dominoes snake down the frame in an S-curve. A marble rolls in
and tips the first one; the wave accelerates downhill, splits around a heart
shape, rejoins, and the final domino knocks a bell that rings as confetti
bursts. Dominoes then stand back up in reverse order for the loop.

## Prompt to give the agent

> Use the simulator-video skill. Build a domino-chain simulator: 60 dominoes
> in an S-curve, tipped by a rolling marble, wave splits around a heart and
> rejoins, final domino rings a bell with a confetti burst, then all dominoes
> reset in reverse. 1080x1920, 11 seconds, hook text: "Wait for the bell".

## Scene parameters

| Parameter | Value |
| --- | --- |
| Stage | 1080 x 1920, warm gray background `#F4F1EA` |
| Dominoes | 60 pieces, 46 x 150 px, spacing 62 px along the S-curve |
| Colors | Pastel gradient pink -> violet -> blue along the chain |
| Physics | Rigid-body rotation about base edge, fixed timestep 1/120 s |
| Wave timing | First tip at 0.4 s, bell ring at 8.5 s, reset 9-11 s |
| Payoff | Bell scale-pop + 120-piece confetti burst, gravity 900 px/s^2 |

## Capture settings

- 1080x1920, 60 fps, 11 s, MP4
- First frame: marble already rolling, 150 px from the first domino
- Loop cut: last domino stands, marble re-enters in the same frame
- Audio: wooden click per domino, pitch rises along the chain, bell at payoff

## Caption pack

- **Hook text:** Wait for the bell
- **Caption:** 60 dominoes, one marble, zero mistakes.
- **Hashtags:** #domino #satisfying #simulator #chainreaction #asmr #loop
