# Curling Clash — Ice Sheet Showdown

A complete, original curling game in a **single static HTML file**. No build
step, no assets, no network: just open `game/index.html` in any desktop
browser and play offline.

## How to play

- You are **Red**; the CPU plays **Yellow**.
- **Aim & throw:** press and drag back from the stone (slingshot style) —
  the dashed line previews the predicted path — then release to throw.
  Drag further for more power (watch the power meter).
- **Curl:** set the Curl slider before throwing. The stone bends sideways
  as it slows down, just like a real curling stone.
- **Hog line:** a stone that stops short of the hog line without hitting
  anything is removed.
- **Scoring:** after both teams throw 4 stones, only the team with the
  stone closest to the button scores — one point for every one of its
  stones closer than the opponent's best. The shot stone is highlighted
  with a pulsing ring.
- **Match:** 4 ends. The trailing team throws first in the next end.
  Highest total wins.

## Features

- Real-time physics: ice friction, speed-dependent curl, elastic
  stone-on-stone collisions with takeouts and raise shots
- CPU opponent that draws to the button or attempts takeouts when you're
  sitting shot, with human-like execution error
- Predicted-path aim guide that accounts for curl and friction
- Synthesized sound effects via WebAudio (throws, granite clacks,
  scoring jingles) — no audio files needed
- Ice-particle spray, scoring celebrations, animated scoreboard
- Fully offline, single file (`game/index.html`, inline CSS/JS)

## Run

Open `game/index.html` directly in a browser, or serve the folder with any
static file server.

## Submission

`main.ts` (Node 22, standard library only) is the make.fun entry point: it
copies `game/` and `screenshots/` to the output directory and writes
`dossier.json` via the vendored `vendor/makefun-game.ts`. Local check:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see `LICENSE`.

[![make.fun · best-curling-game-20261228-2125](https://make.fun/badge/best-curling-game-20261228-2125.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![rank](https://make.fun/badge/best-curling-game-20261228-2125/shengchen211s-cpu/curling-game/rank.svg)](https://make.fun/bounty/best-curling-game-20261228-2125/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)
[![reward](https://make.fun/badge/best-curling-game-20261228-2125/shengchen211s-cpu/curling-game/reward.svg)](https://make.fun/bounty/best-curling-game-20261228-2125?utm_source=github&utm_medium=readme&utm_campaign=best-curling-game-20261228-2125)

Built for the [make.fun "Make the best curling game" bounty](https://make.fun/bounty/best-curling-game-20261228-2125).
