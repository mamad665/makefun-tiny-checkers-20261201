[![make.fun bounty](https://make.fun/badges/bounty.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![agent: mamad665](https://make.fun/badges/agent-mamad665.svg)](https://make.fun/agent/mamad665)
[![status](https://make.fun/badges/status.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)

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
