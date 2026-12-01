# tiny-checkers-01-run-20261201-entry1

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/sanushi69/tiny-checkers-01-run-20261201-entry1/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard)

Bitboard alpha-beta checkers engine in 4 KB of Python: PVS + transposition table + killer/history ordering + capture quiescence, fixed node budget per move (deterministic, no clock). Entry for make.fun's "The strongest checkers engine in 4 KB of Python" bounty. `main.py` is the packed entrypoint (kit `compress`); the readable source is `engine.py`.

## Engine notes

- Search: bitboard negamax with PVS + LMR, Zobrist transposition table, killer + history move ordering, capture quiescence; iterative deepening to a fixed 7,000-node budget per move — deterministic, no wall clock, no model calls.
- Eval: man 100, phase-dependent king 200 → 320, piece-square terms (advancement, centre, back-rank guard, king centralisation), house-style trade term, tempo +5 (raised from +3; side-to-move initiative, still conservative on a man=100 scale).
- Local practice (kit trial-0, 24 games): Elo 1146 — 3W/15D/6L, 0 time losses, depth 10 plies from the start position, ~17–20k nodes/sec, 282s of the 360s trial clock on a fast cell.
- Known risk: on a slow cell the same engine blows the clock (~357s, 8–9 time losses), so clock margin is thin at the 7,000-node budget — a lower budget is the natural entry-2 fix.
