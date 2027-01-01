# simulator-video-skill

An agent skill that teaches AI coding agents to build deterministic,
satisfying web simulators and capture them as loopable 1080x1920 vertical
videos for Reels, Shorts, and TikTok.

Give your agent one line — "a domino chain that rings a bell" — and get back
a self-contained simulator page plus a clean, hook-first, seamlessly looping
vertical video with caption and hashtags.

## Features

- **One-mechanic design rules** — bounce, pour, topple, merge, slice, stack,
  or spin; never two mechanics in one video
- **Deterministic physics** — seeded randomness and fixed-timestep simulation
  so every re-record is identical
- **Hook-first structure** — motion in the first 0.5 seconds, payoff before
  the loop point
- **Platform-safe framing** — 1080x1920 stage with action kept inside the
  center safe zone
- **Sound-ready collisions** — impact-scaled pop/click events for ASMR audio
- **Caption pack** — hook text, caption, and hashtags delivered with every
  video

## Install / Usage

Clone the skill into your agent's skills directory:

```bash
git clone https://github.com/proofluxlab/simulator-video-skill.git
```

Then ask your agent, for example:

> Use the simulator-video skill. Build a liquid-pour simulator with three
> colored layers and a perfect final drop. 1080x1920, 12 seconds, loopable.

The agent follows `SKILL.md`: pick one mechanic, lock the scene, build a
single-file simulator, add the hook, close the loop, capture at 1080x1920,
and deliver the caption pack.

## Repository structure

```text
simulator-video-skill/
├── SKILL.md                     # The skill: workflow, rules, specs, QA
├── README.md                    # This file
└── examples/
    ├── bouncing-balls.md        # Escalating bounce-count loop
    ├── liquid-pour.md           # Layered color pour and fill
    ├── domino-chain.md          # Timed domino wave with a payoff
    ├── pendulum-wave.md         # 15 pendulums re-sync at second 30
    ├── pendulum-wave.html       # Working single-file pendulum simulator
    ├── binary-merge.md          # 16 circles merge into 1, area conserved
    ├── binary-merge.html        # Working single-file binary merge simulator
    ├── one-turn-becomes-three.md   # 1/3 turn becomes 3 turns, gear ratio math
    ├── one-turn-becomes-three.html # Working single-file gear simulator
    ├── every-cut-adds-more.md      # 5 cuts, 16 pieces, p = n(n+1)/2 + 1
    └── every-cut-adds-more.html    # Working single-file slice simulator
```

## Examples

| Example | Mechanic | Duration | Hook |
| --- | --- | --- | --- |
| [Bouncing Balls](examples/bouncing-balls.md) | Bounce | 10 s | "Wait for bounce 12" |
| [Liquid Pour](examples/liquid-pour.md) | Pour | 12 s | "The last drop is perfect" |
| [Domino Chain](examples/domino-chain.md) | Topple | 11 s | "Wait for the bell" |
| [Pendulum Wave](examples/pendulum-wave.md) ([simulator](examples/pendulum-wave.html)) | Swing / sync | 30 s | "They sync at second 30!" |
| [Binary Merge](examples/binary-merge.md) ([simulator](examples/binary-merge.html)) | Merge | 20 s | "16 circles become 1!" |
| [One Turn Becomes Three](examples/one-turn-becomes-three.md) ([simulator](examples/one-turn-becomes-three.html)) | Spin | 20 s | "One turn becomes three!" |
| [Every Cut Adds More](examples/every-cut-adds-more.md) ([simulator](examples/every-cut-adds-more.html)) | Slice | 20 s | "5 cuts, 16 pieces!" |

Each example includes the concept, a ready-to-paste agent prompt, scene
parameters, capture settings, and a caption pack.

## License

MIT — see `LICENSE` if present, otherwise treat examples as free to reuse
with credit to proofluxlab.
