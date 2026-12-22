# The Clockmaker's Study

[![make.fun bounty](https://make.fun/badge/best-escape-room-game-20261221-1600.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600?utm_source=github&utm_medium=readme&utm_campaign=best-escape-room-game-20261221-1600)
[![rank](https://make.fun/badge/best-escape-room-game-20261221-1600/david1021427/best-escape-room-game/rank.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600/leaderboard)
[![reward](https://make.fun/badge/best-escape-room-game-20261221-1600/david1021427/best-escape-room-game/reward.svg)](https://make.fun/bounty/best-escape-room-game-20261221-1600)
A one-room escape room game for the browser, built for make.fun's
"Make the best escape room game" bounty. Pure static files, no build step,
no network requests: open `game/index.html` in a desktop browser and play.

## The room

You wake in a clockmaker's study at night. One room, three locks, and every
clue hidden in plain sight:

1. **The desk drawer** — locked, with a small brass keyhole. Something in
   the room doesn't lie flat.
2. **The safe dial** — three numbers. The drawer holds a note about counting
   the bookshelf by colour: red, then blue, then green.
3. **The exit keypad** — three digits and a keycard reader. The wall clock
   stopped long ago, and the door remembers the time.

Click anything that catches your eye — the window, the portrait, the cat.
Found items go into your inventory; the lock list tracks your progress.
A timer runs while you play, and the Hint button always knows the next step.

## Layout

- `game/index.html` — the whole game (inline SVG room, CSS, and JS; sound is
  synthesized with WebAudio, so there are no asset files at all).
- `screenshots/` — renders of the game: the room, the safe dial, the exit
  keypad, and the escape. `?shot=safe|keypad|escaped` on the game URL stages
  each of those states.
- `main.ts` — the hand-in program (Node 22, standard library only): copies
  `game/` and `screenshots/` to the output directory and writes
  `dossier.json` with the vendored library in `vendor/makefun-game.ts`.

## Run the hand-in locally

```sh
mkdir -p out && MAKEFUN_OUTPUT_DIR=out node main.ts
```

MIT licensed.
