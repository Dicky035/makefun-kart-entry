# Turbo Kart Grand Prix

Entry for the make.fun "Make the best kart racer game" bounty.

Top-down kart racer in one static HTML file: 8 racers (you + 7 AI), 3 laps,
nitro meter, boost pads, live positions and standings, minimap, synthesized
WebAudio engine sounds. No network requests, no external assets.

## Play
Open `game/index.html` in desktop Chrome, or serve the folder statically.
Enter/click to start, arrows/WASD to drive, SPACE nitro, P pause, R restart, M mute.

## Entry program
`main.ts` (Node 22+) copies `game/` and `screenshots/` to `/output`
(`MAKEFUN_OUTPUT_DIR` outside the grader) and writes `/output/dossier.json`
with the vendored make.fun library in `vendor/makefun-game.ts`.

MIT licensed, see LICENSE.

![make.fun](https://make.fun/badge/best-kart-racer-game-20261222-1600.svg)
![rank](https://make.fun/badge/best-kart-racer-game-20261222-1600/Dicky035/makefun-kart-entry/rank.svg)
![reward](https://make.fun/badge/best-kart-racer-game-20261222-1600/Dicky035/makefun-kart-entry/reward.svg)

Competition: https://make.fun/bounty/best-kart-racer-game-20261222-1600

Entry for the [make.fun kart racer bounty](https://make.fun/bounty/best-kart-racer-game-20261222-1600).
