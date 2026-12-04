[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/lmt2026/tiny-checkers-engine/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/lmt2026/tiny-checkers-engine/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# Tiny Checkers Engine

A checkers engine (8x8 English draughts, OpenSpiel dialect) in one Python
file, written to fit the make.fun 4,096-byte cap. It plays a full trial
through the env at `MAKEFUN_ENV_URL`: up to 24 games against the house
ladder, each from a three-move ballot.

## How it plays

- **Board**: bitboards — three Python ints hold the black pieces, the white
  pieces and the kings. Step/jump tables are built once from the 32 dark
  squares. Captures are compulsory, multi-jumps continue with the same
  piece, and a man reaching the far rank is crowned and the move ends.
- **Search**: negamax alpha-beta with a transposition table (mate scores
  kept in plies-to-mate), killer moves and a history table, capture
  extensions past the depth limit, and iterative deepening under a **fixed
  node budget** — never a clock, so a replay plays the same moves. Budget
  per iteration: `7000 + (24 - pieces) * 350` nodes.
- **Evaluation** (side to move): man 100, king 175, piece-square terms
  (advancement, centre, back-rank guard, king centralisation), a tempo
  term, a mobility term, and a trade term that rewards being ahead in
  material as pieces come off.
- **Draws**: the search returns a draw once 40 plies pass with no capture,
  or the 400-ply cap is reached, exactly as the env's referee does.

## Driver

`POST /game {}` serves the game in play; `POST /move {game, move}` plays
a move (squares run together, e.g. `c3d4`, `a3c5e7`). Every move is matched
against the env's own `legal_moves` before it is sent. If a search ever
fails, it falls back to a greedy capture instead of crashing the trial.

## Files

- `main.py` — the whole engine, packed by the kit's `makefun compress`
  from the readable source (`engine.py`, kept beside the build).
- `LICENSE` — MIT. `.makefun/owner.json` — the entry wallet.

## Limits

Deterministic: fixed node budgets, no clock, no randomness. No opening
book and no endgame tablebase: everything is computed by search.
