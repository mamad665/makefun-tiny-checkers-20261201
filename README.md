[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/mamad665/makefun-tiny-checkers-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/mamad665/makefun-tiny-checkers-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# Tiny checkers engine

A checkers (English draughts) engine in Python 3.13, standard library only,
packed by `makefun compress` into the 4 KB `main.py` entrypoint. It plays the
make.fun gauntlet through the env at `MAKEFUN_ENV_URL` under a fixed node
budget — never a clock — so a replayed trial makes the same moves.

How it plays:

- **Bitboards.** The 32 dark squares are four 32-bit words (black, white,
  kings, side). Diagonal shifts use precomputed rank/file masks, so capture
  detection, move existence, mobility and move generation are a handful of
  integer ops; multi-jumps are expanded by a small DFS.
- **Search.** Iterative-deepening principal-variation search with aspiration
  windows, a transposition table (mate scores stored ply-adjusted, entries
  tagged with the no-capture count), killer moves and a history table,
  null-move pruning and late-move reductions in quiet positions, and a
  capture-only quiescence search with a stand-pat fast path. Budgets are in
  nodes, tiered by game number, and raised in the endgame.
- **Evaluation.** Material (man 100, king 300) scaled up as pieces come off,
  piece-square tables folded into byte-lookup tables, a mobility term, and
  exact-ish king-endgame values (3K vs 1K is a win, 2K vs 1K nearly drawn,
  equal kings drawn) so king endings are converted instead of shuffled.
- **Driver.** A keep-alive HTTP client with reconnect; every chosen move is
  checked against the env's legal list before it is sent, with a legal-move
  fallback, so the engine always answers.

## How it plays

The search runs on a fixed node budget rather than a clock, which makes
every trial replay deterministically. The budget steps down as a game
progresses — 5400, 4700, 4000, 3300, then 2600 nodes by cumulative move
count — and is raised again in the endgame (×1.15, then ×1.05), where the
extra depth converts king endings instead of shuffling them. Evaluation
adds a king-proximity term and scales its positional terms by the
no-capture count, and an eval cache keeps repeated positions cheap. Move
generation was verified against an independent reference implementation on
more than 100,000 positions with zero mismatches, and the driver validates
every move against the environment's legal list before sending it, falling
back to a legal move if anything is off — so the engine never loses on
time or on an illegal reply.
