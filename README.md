# dusk-canyon-flight

[![make.fun · best-flight-game-20261220-1200](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![rank](https://make.fun/badge/best-flight-game-20261220-1200/solis1113x-beep/dusk-canyon-flight/rank.svg)](https://make.fun/bounty/best-flight-game-20261220-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![reward](https://make.fun/badge/best-flight-game-20261220-1200/solis1113x-beep/dusk-canyon-flight/reward.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)

Dusk Canyon Flight is an original offline browser flight game. From a chase
view behind a small propeller plane, thread 12 glowing rings through a
sunset canyon with stratified walls, a shimmering river and a departure
runway. Between the rings, collect arcs of stars (+50), dodge rock pillars
(clipping one costs a life) and drifting hot-air balloons (popping one
breaks your combo), and shave past obstacles for NEAR MISS +40 bonuses.
Ring passes burst with particles and chimes that rise with your combo;
boosting streaks speed lines past the wingtips. The lit instrument HUD
shows altitude, airspeed and heading on a compass tape, plus an artificial
horizon, course minimap with obstacle markers, progress bar, score, stars,
combo, timer and lives. Steer by dragging (touch, pen or mouse), with the
mouse, or with WASD / arrow keys; hold the on-screen BOOST / BRAKE buttons
(or Shift / Space) for speed control. P pauses, R restarts and M toggles
sound — engine hum, ring chimes, star sparkles, near-miss whooshes and
collision thuds, all synthesized offline with no external assets.

## Run it

```sh
node serve.ts
# then open http://localhost:8080
```

Or open `game/index.html` directly in a desktop browser — it is a single
self-contained file with no network requests. To produce the make.fun
dossier locally:

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

---

<sub>Entered on [make.fun](https://make.fun/bounty/best-flight-game-20261220-1200) for the “Make the best flight game” bounty.</sub>
