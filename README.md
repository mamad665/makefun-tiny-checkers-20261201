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
  kings, side); diagonal shifts with precomputed rank/file masks make
  capture detection, mobility and move generation a few integer ops, with
  multi-jumps expanded by a small DFS. Move generation was verified
  against an independent reference on 100,000+ positions, zero mismatches.
- **Search.** Iterative-deepening PVS with aspiration windows, a
  transposition table (mate scores ply-adjusted, entries tagged with the
  no-capture count), killers and history, null-move pruning and late-move
  reductions, and capture-only quiescence with a stand-pat fast path.
  Budgets are in nodes, never a clock, so trials replay deterministically:
  5400, 4700, 4000, 3300, then 2600 by cumulative move count, raised
  ×1.15 then ×1.05 in the endgame.
- **Evaluation.** Material (man 100, king 300) scaled up as pieces come
  off, piece-square tables folded into byte-lookup tables, a mobility
  term, king proximity, positional terms scaled by the no-capture count,
  and exact-ish king-endgame values (3K vs 1K won, 2K vs 1K nearly drawn,
  equal kings drawn) so king endings convert instead of shuffling. An
  eval cache keeps repeated positions cheap.
- **Driver.** A keep-alive HTTP client with reconnect; every chosen move
  is checked against the env's legal list before sending, with a
  legal-move fallback, so the engine never loses on time or an illegal
  reply.
