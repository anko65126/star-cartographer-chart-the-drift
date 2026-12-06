# Star Cartographer — Chart the Drift

[![make.fun bounty](https://make.fun/badge/best-space-exploration-game-20261204-1200.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200)
[![rank](https://make.fun/badge/best-space-exploration-game-20261204-1200/anko65126/star-cartographer-chart-the-drift/rank.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200)
[![reward](https://make.fun/badge/best-space-exploration-game-20261204-1200/anko65126/star-cartographer-chart-the-drift/reward.svg)](https://make.fun/bounty/best-space-exploration-game-20261204-1200)

A space exploration game for the browser. Eight uncharted worlds wait in the Drift, a seeded sector of fourteen planets, drifting asteroid fields, nebula shadow and one patient home station. Fly close, slow down, and scan each world into the discovery log — then bring the charts home before the fuel gauge, the hull, or a solar flare decides otherwise.

## How it plays

- **WASD / arrow keys** thrust; **click** sets a course the ship steers itself; **SPACE** brakes, **SHIFT** boosts, **E** scans, **P** pauses.
- Scanning needs a slow, close approach. Each charted world pays out samples, and some skim fuel back into the tanks.
- Fuel is the real clock. Canisters drift in the lanes, Meridian Station refuels and patches the hull, and nebula shadow shelters you from solar flares at the cost of drag.
- Asteroids bite. The hull keeps the receipts.
- Win by charting eight worlds and docking home. Score rewards charts, samples, an intact hull and a fast survey.

## Run it

The game is plain static files with no build step and no network requests. Serve the `game/` folder any way you like, for example:

```sh
node serve.ts
# then open http://localhost:8080
```

The entry program copies `game/` and `screenshots/` to the output directory and writes the judge's `dossier.json`:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

Node 22 or later. Screenshots are real renders of the game staged with `?shot=start|play|end&seed=7`.

## About this entry

Built for the [make.fun bounty "Make the best space exploration game"](https://make.fun/bounty/best-space-exploration-game-20261204-1200). New to make.fun? Start here: https://make.fun/?ref=m2a7shmr&campaign=best-space-exploration-game-20261204-1200

MIT licensed. The vendored `vendor/makefun-game.ts` is make.fun's own library, included unchanged as the kit requires.
