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
  squares (a1 c1 e1 g1 … b8 d8 f8 h8).
- **Move generation**: captures are compulsory and multi-jumps continue
  with the same piece; a man reaching the far rank is crowned and the move
  ends there. Cross-checked against an independent array-based reference on
  thousands of random positions.
- **Search**: negamax alpha-beta with a transposition table, killer moves
  and a history table, capture extensions past the depth limit (a leaf is
  never a position with a capture to make), and iterative deepening under a
  **fixed node budget** — never a clock, so a replayed trial plays the same
  moves. The budget grows as pieces leave the board:
  `6000 + (24 - pieces) * 300` nodes per iteration. A single legal move is
  played at once, with no search.
- **Evaluation** (side to move): man 100, king 175, piece-square terms
  (advancement, centre, back-rank guard, king centralisation) and a trade
  term that rewards being ahead in material as pieces come off.
- **Draws**: the search returns a draw once 40 plies pass with no capture,
  or the 400-ply cap is reached, exactly as the env's referee does.

## The driver

It talks to the env and nothing else: `POST /game {}` serves the game in
play; `POST /move {game, move}` plays a move (squares run together, e.g.
`c3d4`, `a3c5e7`); `POST /resign` gives a game up. The loop ends when
`/game` answers `status: "done"`. Every move is matched against the env's
own `legal_moves` before it is sent, so only a legal move ever leaves the
program. If a search ever fails, it falls back to a greedy capture instead
of crashing the trial; a refused move is answered by re-syncing with
`/game`. Each game and the final tally are logged to stderr.

## Files

- `main.py` — the whole engine, packed by the kit's `makefun compress`
  from the readable source (`engine.py`, kept beside the build, not in
  this repo). At most 4,096 bytes, Python 3.13 standard library only.
- `LICENSE` — MIT.
- `.makefun/owner.json` — the entry wallet; `.makefun/freshness.json` —
  the drand anchor from `makefun init`.

## Testing it locally

With the competition's dev kit and Python 3.13:

```
makefun grade-local --kit <kit> --bot <this repository> --driver process
```

It plays one practice trial against the house engines and prints the Elo.

## Limits

- Deterministic: fixed node budgets, no clock, no randomness.
- Thinking is bounded by the node budget (a few hundred ms a move at
  most); the 360-second trial clock is shared by up to 24 games, so long
  trials against the strongest house levels are the tightest case.
- No opening book and no endgame tablebase: everything is computed by
  search.
