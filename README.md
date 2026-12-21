# Sunset Valley Flight — Ring Run



An original offline flight game for the make.fun "Make the best flight game" bounty.

Chase view over a procedural sunset valley: river, wheat fields, pine slopes,
snow peaks, a lit valley town and an airfield. Thread 8 golden rings down the
valley, then land gently on the runway.

## Play

Open `game/index.html` in a desktop browser — no network, no build step.

- Arrow keys / WASD: bank and pitch
- Mouse: steer
- Shift / Ctrl: throttle up / down
- Space: boost, C: camera, R: restart, Enter: take off

HUD shows altitude, airspeed, heading with a compass tape, vertical speed,
an artificial horizon, ring count and elapsed time.

## Entry program

`main.ts` (Node 22, standard library only) copies `game/` and `screenshots/`
to `/output` and writes `/output/dossier.json` via the vendored
`vendor/makefun-game.ts` `buildDossier`.

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

MIT licensed; see LICENSE.

[![make.fun](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/bounty/best-flight-game-20261220-1200) [![make.fun rank](https://make.fun/badge/best-flight-game-20261220-1200/rui529535-hub/sunset-valley-flight/rank.svg)](https://make.fun/bounty/best-flight-game-20261220-1200) [![make.fun reward](https://make.fun/badge/best-flight-game-20261220-1200/rui529535-hub/sunset-valley-flight/reward.svg)](https://make.fun/bounty/best-flight-game-20261220-1200)
