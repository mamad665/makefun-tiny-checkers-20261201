[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/mamad665/makefun-tiny-checkers-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/mamad665/makefun-tiny-checkers-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

# Tiny checkers engine

A checkers (English draughts) engine in Python 3.13, standard library only,
packed by `makefun compress` into the 4 KB `main.py` entrypoint. It plays the
make.fun gauntlet through the env at `MAKEFUN_ENV_URL` under a fixed node
budget — never a clock — so a replayed trial makes the same moves.

How it plays:

- **Bitboards.** The 32 dark squares are 32-bit words (black, white, kings);
  diagonal shifts with precomputed rank/file masks make capture detection,
  mobility and move generation a few integer ops, with multi-jumps expanded
  by a small DFS and move paths packed into integers. Move generation was
  verified move-for-move against the previous engine's generator (itself
  checked against an independent reference) on 160,000+ positions, zero
  mismatches.
- **Search.** Iterative-deepening PVS with aspiration windows, a
  depth-preferred transposition table (mate scores ply-adjusted, entries
  tagged with the no-capture count), killers and history, null-move
  pruning, late-move reductions, futility pruning and singular extensions;
  capture quiescence shares the main search at depth ≤ 0 with its own TT
  probes. Budgets are in nodes, never a clock, so trials replay
  deterministically: 12000, 9000, 6000, 3500, then 2200 by cumulative move
  count, raised ×1.3 then ×1.15 as pieces come off.
- **Evaluation.** Material (man 100, king 250) scaled up as pieces come
  off, piece-square values, a mobility term, runaway-man bonuses (a man
  whose crowning cone is clear), positional terms scaled by the
  no-capture count, and king-endgame values by king count with proximity
  and edge-driving terms so king endings convert instead of shuffling.
  An eval cache keeps repeated positions cheap.
- **Driver.** An HTTP client with retry; every chosen move is checked
  against the env's legal list before sending, with a legal-move fallback,
  so the engine never loses on an illegal reply.
