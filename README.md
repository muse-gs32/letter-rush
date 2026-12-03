# Letter Rush — 90-Second Anagram Blitz

[![make.fun · u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![rank](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/muse-gs32/letter-rush/rank.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)
[![reward](https://make.fun/badge/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01/muse-gs32/letter-rush/reward.svg)](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01?utm_source=github&utm_medium=readme&utm_campaign=u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01)

A small, complete word game you can play in the browser. No account, no
network, no build step: just open `game/index.html` (or serve the `game/`
folder) and play.

**Play it:** open `game/index.html` in any modern browser, or run
`node serve.ts` in this folder and visit `http://localhost:8080`.

## The game

You get **7 letters** and **90 seconds**. Spell as many real English words
as you can — every word must be built only from your rack letters, using each
letter at most as many times as it appears.

## Rules

- Words must be **3–7 letters** and in the dictionary (2,413 common words
  embedded in the page, so the game works fully offline).
- **Scoring by length:** 3 letters = 10, 4 = 20, 5 = 35, 6 = 55, 7 = 80.
- **Streak multiplier:** each valid word in a row raises your multiplier
  (+0.1 per word, up to ×2.0). One miss resets it to ×1.0.
- **BINGO:** use all 7 letters in a single word for +50 bonus, +5 seconds,
  and a fresh rack.
- **Hints:** 3 per game — each reveals the first letter and length of a word
  you haven't found yet in the current rack.
- **Shuffle** re-deals your rack order (same letters) when you're stuck.
- Your **high score** is saved in the browser (localStorage).

## Controls

- **Mouse / touch:** tap rack tiles to build a word, tap **Submit** (or tap a
  tile in the word box area via Backspace) — buttons for Submit, Clear,
  Shuffle, Hint, and sound on/off.
- **Keyboard:** type letters to pick them, **Enter** to submit,
  **Backspace** to undo a letter, **Esc** to clear the word.

## The wordplay at its heart

The twist is the rack itself: every rack is dealt from the letters of a real
7-letter word, so a **bingo always exists** — but finding it under the clock
is the chase. Short words are safe points; long words are worth far more
*and* feed the streak multiplier, so the best play is greedy in exactly the
way that feels risky: hunting 5–7 letter words while the timer burns. A
bingo resets the puzzle with a fresh rack and bonus time, so a great run
snowballs instead of stalling. Every game is a new rack, a new bingo to
hunt, and a new high score to beat.

## Files

- `game/index.html` — the whole game (HTML + CSS + JS + 2,413-word dictionary),
  zero dependencies, works offline.
- `main.ts` — the hand-in program: copies `game/` and `screenshots/` to
  `/output` and writes `/output/dossier.json` (run with `MAKEFUN_OUTPUT_DIR=out node main.ts`).
- `serve.ts` — tiny static server for local play (`node serve.ts`, port 8080).
- `screenshots/` — 3 real renders: title, mid-game, game over.
- `vendor/makefun-game.ts` — the dossier library, unchanged from the bounty kit.
- `LICENSE` — MIT.

Built for the make.fun bounty
[Build a Word Game People Want to Play](https://make.fun/bounty/u-janzen-madsen-2-build-a-word-game-people-want-to-1f4a2f01).
