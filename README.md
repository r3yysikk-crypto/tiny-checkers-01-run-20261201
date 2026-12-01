# Tiny checkers engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/r3yysikk-crypto/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/r3yysikk-crypto/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine (8x8 English draughts) in 4 KB of Python. It talks to
the make.fun env at `MAKEFUN_ENV_URL` (`POST /game`, `POST /move`) and
plays the house ladder.

How it plays: alpha-beta (negamax) search with a transposition table,
capture extension at the leaves, killer moves + history ordering,
iterative deepening under a fixed node budget per move (20k–40k nodes by
phase, less late in long games), and an evaluation of material (man 100,
king 130) plus piece-square terms (man advance/centre/back-rank, king
centre-seeking) and a trade-when-ahead term. The search knows the draw
rules: 40 plies without a capture and the 400-ply cap both score as draws.
The search is deterministic: fixed node counts, no clock, no randomness.

## Run it

```sh
MAKEFUN_ENV_URL=<env url> python3 main.py
```

`main.py` is the packed entrypoint (LZMA, written by the kit's
`makefun compress` from the readable `engine.py` source beside it);
the readable source is not committed. Python 3.13, standard library only.

## Known limits

- Fixed node budgets mean a move can take up to ~0.5 s in the opening;
  the whole trial stays inside the env's 360 s clock.

---

<sub>Entered on [make.fun](https://make.fun/?ref=r3yysikk-crypto&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
