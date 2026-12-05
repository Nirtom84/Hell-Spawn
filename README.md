# Hellspawn

*A grimdark action-roguelike.*

The Gate split at vespers and the pit walked out whole. You are the last of the Ashen Order — blade quenched in hellfire, soul already forfeit. Nine layers. Nine legions. No way back.

**[Play it live →](https://hellspawn.nirtom.com)**

## What it is

A top-down action-roguelike built with [Three.js](https://threejs.org/). Survive endless waves of demons, level up mid-run, and barter with the Merchant of Ash for boons between waves. Every boss is "Malphas, the Rendered King," and he gets meaner every five waves.

Everything you see is generated at runtime — there are no external model, texture, or audio files. Characters, terrain, textures, particles, and sound are all built procedurally in code.

## Features

- Fast melee combat: 3-hit combo, dodge-roll with i-frames, and three skills (Whirlwind, Soul Nova, Infernal Leap)
- 6 demon types plus a recurring boss, each with its own AI behavior
- A roguelite boon system — 30+ upgrades across Offense/Body/Motion/Mind/Mastery trees, picked after every wave and level-up
- Cinematic rendering pipeline: MSAA, SSAO, bloom, and a custom color-grade/vignette/film-grain post-process shader
- Full touch support — virtual joystick, tap-to-attack, and on-screen ability buttons for mobile
- Procedurally generated ground textures, blood decals, rune circles, and particle effects — no asset files
- Procedural audio via the Web Audio API — no sound files either

## Controls

| Input | Action |
|---|---|
| **LMB** | Strike (or walk toward cursor if nothing's in range) |
| **RMB** | Roll (brief invulnerability) |
| **WASD** | Walk |
| **Q** | Whirlwind |
| **E** | Soul Nova |
| **R** | Infernal Leap |
| **1** | Quaff blood vial |
| **Esc** | Pause |
| **M** | Mute |

On touch devices, a virtual joystick and ability buttons appear automatically.

## Tech

- [Three.js](https://threejs.org/) r160, loaded via CDN import map — no bundler, no build step
- A single static HTML file (`public/index.html`)
- Deployed as a [Cloudflare Worker](https://workers.cloudflare.com/) serving static assets, auto-deployed via [Workers Builds](https://developers.cloudflare.com/workers/ci-cd/builds/) on every push to `main`

## Running it locally

No build step — just serve the `public/` folder with anything that speaks static HTTP:

```bash
cd public && python3 -m http.server 8080
```

Then open `http://localhost:8080`.
