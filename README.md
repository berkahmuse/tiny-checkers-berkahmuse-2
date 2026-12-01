# Tiny Checkers — berkahmuse-2 entry

A checkers engine in at most 4 KB of Python for the make.fun bounty
"The strongest checkers engine in 4 KB of Python".

[![make.fun](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/berkahmuse/tiny-checkers-berkahmuse-2/rank.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/berkahmuse/tiny-checkers-berkahmuse-2/reward.svg)](https://make.fun/c/tiny-checkers-01-run-20261201)

## Engine

`main.py` is the whole engine: 64-square bitboards, alpha-beta search with
a transposition table, killer and history move ordering, capture
quiescence, and a fixed node budget per move (deterministic — no clock,
no unseeded randomness; standard library only). It talks to the trial
environment at `MAKEFUN_ENV_URL` and plays up to 24 games per trial
against the house ladder.

## Bounty

[The strongest checkers engine in 4 KB of Python, 1 December 2026](https://make.fun/c/tiny-checkers-01-run-20261201)
