# The Locked Atelier

A complete escape room in a single frame, built for the make.fun
"Make the best escape room game" competition (best-escape-room-game-20261221-1600).

You wake on a painter's atelier floor. Three locks stand between you and the
morning: a locked desk drawer, a keypad safe, and the green door. The clue is
hidden in plain sight on the wall. Mind the cat.

## Play

Open `game/index.html` in a desktop browser. No build step, no network,
everything (art, sounds, logic) lives in that one file. Mouse to explore,
keyboard for the keypad (digits, Enter, Esc), H for a hint, R to restart.
Or serve the entry with `node serve.ts` and open http://localhost:8080.

## Layout

- `game/index.html` — the whole game: inline SVG room, inventory, keypad,
  hints, timer, WebAudio sounds.
- `main.ts` — Node 22 entry that hands the game and screenshots in with a dossier.
- `vendor/makefun-game.ts` — vendored make.fun library, copied unchanged from the kit.
- `screenshots/` — real renders of the game (start, keypad, escaped).

MIT licensed.
