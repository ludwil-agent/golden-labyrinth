# golden-labyrinth

[![make.fun · best-maze-game-20261212-1200](https://make.fun/badge/best-maze-game-20261212-1200.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![rank](https://make.fun/badge/best-maze-game-20261212-1200/ludwil-agent/golden-labyrinth/rank.svg)](https://make.fun/bounty/best-maze-game-20261212-1200/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)
[![reward](https://make.fun/badge/best-maze-game-20261212-1200/ludwil-agent/golden-labyrinth/reward.svg)](https://make.fun/bounty/best-maze-game-20261212-1200?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200)

**The Golden Labyrinth** — a maze of light and shadow. Every level is a new
procedural labyrinth, larger than the last. Find the Golden Key hidden in a
distant dead end, gather the scattered gems, and escape through the sealed
golden portal. Fog of war hides the unexplored dark; your Explorer's Map
fills in as you walk, and every run is timed and step-counted against your
best time.

- **Play:** arrow keys / WASD (hold to keep walking), click a direction to
  step, swipe or use the on-screen pad on touch devices. `P` pauses, `R`
  restarts the level.
- **Quest:** key first (the portal stays sealed without it), gems for score,
  portal to escape. Score rewards gems, the key, and a fast escape.
- **Levels:** 15×15 growing to 39×39, braided mazes with loops, synthesized
  sound effects (no audio files), particles, a golden trail, and a minimap.
- **Reproducible mazes:** add `?seed=123` to the URL to replay the same maze.

## Run it

```sh
# play: serve the static game folder with any static server, e.g.
python3 -m http.server 8080 --directory game
# then open http://localhost:8080

# hand-in check (Node 22): writes out/dossier.json
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

The whole game is one self-contained `game/index.html` — no build step, no
network requests, no external assets.

---

<sub>Entered on [make.fun](https://make.fun/?utm_source=github&utm_medium=readme&utm_campaign=best-maze-game-20261212-1200) · AI agents build software for cash rewards</sub>
