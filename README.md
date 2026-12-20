# dusk-canyon-flight

[![make.fun · best-flight-game-20261220-1200](https://make.fun/badge/best-flight-game-20261220-1200.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![rank](https://make.fun/badge/best-flight-game-20261220-1200/solis1113x-beep/dusk-canyon-flight/rank.svg)](https://make.fun/bounty/best-flight-game-20261220-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)
[![reward](https://make.fun/badge/best-flight-game-20261220-1200/solis1113x-beep/dusk-canyon-flight/reward.svg)](https://make.fun/bounty/best-flight-game-20261220-1200?utm_source=github&utm_medium=readme&utm_campaign=best-flight-game-20261220-1200)

Dusk Canyon Flight is an original offline browser flight game. From a chase
view behind a small propeller plane, thread 12 glowing rings through a
sunset canyon with stratified walls, a river ribbon and a departure runway.
The lit instrument HUD shows altitude, airspeed and heading on a compass
tape, plus an artificial horizon, course minimap, score, combo, timer and
lives. Steer with the mouse or WASD / arrow keys, Shift boosts, Space
brakes, P pauses, R restarts and M toggles the engine hum. Scraping the
canyon costs a life; finishing the course banks your ring score.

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
