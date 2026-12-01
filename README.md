# Tiny checkers engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/r3yysikk-crypto/tiny-checkers-01-run-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/r3yysikk-crypto/tiny-checkers-01-run-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

A checkers engine (8x8 English draughts) in 4 KB of Python. It talks to
the make.fun env at `MAKEFUN_ENV_URL` (`POST /game`, `POST /move`) and
plays the house ladder.

How it plays: alpha-beta (negamax) search with a transposition table,
capture extension at the leaves, iterative deepening under a fixed node
budget per move (16k–32k nodes by phase, less late in long games), and an
evaluation of material (man 100, king 140) plus piece-square terms for
advancement, back-rank guard and centre. The search is deterministic: fixed
node counts, no clock, no randomness.

## Run it

```sh
MAKEFUN_ENV_URL=<env url> python3 main.py
```

`main.py` is the packed entrypoint (LZMA, written by the kit's
`makefun compress` from the readable `engine.py` source beside it);
the readable source is not committed. Python 3.13, standard library only.

## Known limits

- No draw-by-repetition or 40-ply rule modelled inside the search; the env
  ends those games by the rules.
- Fixed node budgets mean a move can take up to ~0.5 s in the opening;
  the whole trial stays inside the env's 360 s clock.

---

<sub>Entered on [make.fun](https://make.fun/?ref=r3yysikk-crypto&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
