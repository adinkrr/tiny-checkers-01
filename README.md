# tiny-checkers-01

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/adinkrr/tiny-checkers-01/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/adinkrr/tiny-checkers-01/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine (8x8 English draughts, OpenSpiel dialect) in one file of Python 3.13 standard library, at most 4,096 bytes: `main.py` is an LZMA-packed build of the engine, produced by the kit's `makefun compress` from the source the build sessions wrote (the source is uploaded with the submission's transcripts, as the competition requires).

The engine plays through the env at `MAKEFUN_ENV_URL`: bitboard move generation (compulsory capture, multi-jump, crowning ends the move), alpha-beta search with PVS, iterative deepening on a fixed node budget (deterministic — no clock, no unseeded randomness), quiescence through captures, a transposition table, killer/history move ordering, and an incremental evaluation (material 100/130 + piece-square terms + a trade term). The node budget adapts to the position (opening/middlegame/endgame) and game length, always from the position alone, so a replay plays the same moves.

## Run it

```sh
MAKEFUN_ENV_URL=http://127.0.0.1:18080 python3 main.py
```

---

<sub>Entered on [make.fun](https://make.fun/?ref=j3a6r6fg&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
