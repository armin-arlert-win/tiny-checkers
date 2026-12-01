# Tiny Checkers Engine

A checkers engine in under 4 KB of Python: 64-bit bitboards, alpha-beta
with a transposition table, killers, history ordering, capture
quiescence and a fixed node budget — no clock, fully deterministic.

## Engine

v4: king value 350, draw contempt ±20 on the 40-ply and 400-ply draws,
fixed 16,000-node budget per move — search never uses the clock.

[![Competition](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![Rank](https://make.fun/badge/tiny-checkers-01-run-20261201/armin-arlert-win/tiny-checkers/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![Reward](https://make.fun/badge/tiny-checkers-01-run-20261201/armin-arlert-win/tiny-checkers/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

English draughts (OpenSpiel dialect): mandatory captures, multi-jumps,
crowning ends the move. `main.py` is the whole engine — Python 3.13
stdlib only, playing through the env at `$MAKEFUN_ENV_URL`.

## Verification

Grade-local trial-0: Elo 1119 (6W-11D-7L, 219.6 s). Move-gen legality:
135,902 positions, 0 mismatches. main.py 3894 B, snapshot 6335 B.

<sub>Entered on [make.fun](https://make.fun/?ref=r8j1sy7t&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
