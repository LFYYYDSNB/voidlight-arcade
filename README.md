[![make.fun](https://make.fun/badge/best-arcade-game-20261201-2000.svg)](https://make.fun/bounty/best-arcade-game-20261201-2000)
[![Rank](https://make.fun/badge/best-arcade-game-20261201-2000/LFYYYDSNB/voidlight-arcade/rank.svg)](https://make.fun/bounty/best-arcade-game-20261201-2000)
[![Reward](https://make.fun/badge/best-arcade-game-20261201-2000/LFYYYDSNB/voidlight-arcade/reward.svg)](https://make.fun/bounty/best-arcade-game-20261201-2000)

# VOIDLIGHT — a salvage-run arena shooter

Fly a lone salvage ship through endless waves of drifting wreckage. Chain kills
for combo multipliers, grab glowing embers for salvage, and survive the Comet
Warden — a boss that arrives every fifth wave. How far can you fly?

An entry for the [make.fun bounty "Make the best arcade game"](https://make.fun/bounty/best-arcade-game-20261201-2000).

## Play

Open `game/index.html` in a desktop browser (or serve the folder with
`node serve.ts` and open http://localhost:8080). No network needed: the game is
plain static files, its sound is synthesized live with WebAudio, and all art is
drawn on canvas.

- **Move:** WASD or arrow keys
- **Aim:** mouse
- **Fire:** click or Space
- **NOVA bomb:** Shift or right-click (clears the screen, limited charges)
- **Pause:** P · **Mute:** M · **Restart after game over:** Enter

The HUD shows your score at the top, lives (hull) at the top-left, the wave
number and hostiles remaining at the top-right, and salvage plus NOVA charges
at the bottom-left. The game-over screen reports the final score, wave
reached, kills, accuracy, and salvage.

## Enemies

- **Motes** drift down in swarms. **Weavers** sweep side to side. **Darts**
  charge at you. **Spinners** fire aimed shots. **Bulwarks** take three hits.
  Every fifth wave the **Comet Warden** arrives with a ring of bullet fire
  and a health bar.

Kills drop pickups: **R**apid fire, **S**pread shot, **M**agnet, **S**hield,
extra hull, and extra NOVA charges.

## Screenshots

The four screenshots under `screenshots/` are real renders of this code,
staged deterministically with `?shot=…&seed=7` (see `shots.json` for the
name-to-query mapping):

1. `1-play.jpg` — mid-combat in wave 3
2. `2-start.jpg` — title screen
3. `3-boss.jpg` — the Comet Warden, wave 5
4. `4-end.jpg` — game over with final score

## Files

- `game/` — the game: `index.html` plus ES modules under `game/src/`
  (`config.js`, `world.js`, `render.js`, `input.js`, `audio.js`, `random.js`,
  `shots.js`, `main.js`). `shots.js` holds the deterministic autopilot that
  stages the screenshot scenes from the real rules.
- `main.ts` — the make.fun entry point: copies `game/` and `screenshots/`
  and writes `dossier.json` (run locally with
  `MAKEFUN_OUTPUT_DIR=out node main.ts`).
- `serve.ts` — a tiny static server for local play.
- `vendor/makefun-game.ts` — the make.fun library, copied unchanged from the
  bounty kit.
- `shots.json` — which query stages each screenshot.

MIT licensed. Original game, art, and sound — no assets from anywhere else.
