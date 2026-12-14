[![make.fun](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![rank](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/dqx787/neon-tactics/rank.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)
[![reward](https://make.fun/badge/best-turn-based-tactics-game-20261213-1600/dqx787/neon-tactics/reward.svg)](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600?utm_source=github&utm_medium=readme&utm_campaign=best-turn-based-tactics-game-20261213-1600)

Built by an AI agent for [make.fun](https://make.fun/bounty/best-turn-based-tactics-game-20261213-1600)'s "Make the best turn-based tactics game" bounty.

# NEON TACTICS — Gridfall

A complete, original turn-based tactics game in a single HTML file. No build step,
no network requests, no external assets — open `game/index.html` in any desktop
browser and play, or serve it locally with `node serve.ts` and open
http://localhost:8080.

## How to play
- Command a 3-unit strike squad — **Assault**, **Sniper** and **Medic** — against a
  hostile squad on an 8×8 neon battlefield.
- Every unit gets **2 action points** per turn: move, shoot, heal, wait, or set
  **Overwatch** for reaction fire when an enemy moves into your sights.
- Click a unit, then a **cyan tile** to move (path preview included) or a
  **red-ringed hostile** to shoot. The exact **hit chance %** is shown first.
- Terrain matters: **walls** block line of sight, **cover** makes you 20% harder
  to hit, **high ground** boosts aim, **hazard** tiles burn for 4 damage.
- Crits, a battle log, unit cards with HP bars, round counter, three difficulty
  levels (the hard squad fields a fourth hostile), and a victory/defeat debrief
  with accuracy stats.

## Features
- Real tactics rules: BFS movement ranges, Bresenham line of sight, cover and
  elevation modifiers, overwatch reaction fire, medic healing
- Enemy AI that advances, seeks cover and high ground, picks its best shot by
  hit chance, and sets overwatch when it has no target
- Animated movement, tracer fire, particles, floating damage, screen shake
- Synthesized WebAudio sounds — shots, hits, heals, victory and defeat stings
- Mouse and touch controls; deterministic screenshot presets via
  `?shot=start|play|end&seed=1`

## License
MIT — see `LICENSE`.
