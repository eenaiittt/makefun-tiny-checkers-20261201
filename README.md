# Tiny Checkers Engine

A strong English draughts (8x8 checkers) engine in one Python file of at most
4,096 bytes, written for make.fun's `tiny-checkers-01-run-20261201` bounty.

## How it plays

`main.py` is the whole engine: standard library only, no other file is read.
It talks to the env at `MAKEFUN_ENV_URL` (`POST /game`, `/move`, `/resign`)
and plays up to 24 games a trial against the house ladder.

- Bitboard board (32 dark squares), legal move generation with compulsory
  multi-jumps and crowning.
- Negamax alpha-beta with a transposition table, killer moves and a history
  heuristic; captures, crowning, killers and history order the moves.
- Principal variation search and late-move reductions; futility pruning at
  the frontier. Quiescence extends through every forced capture.
- Iterative deepening to a fixed node budget per move (never a clock), so a
  replay plays the same moves. Any tie-break randomness is seeded from
  `MAKEFUN_TRIAL_SEED`.
- Evaluation: material (man 100, king 300), piece-square terms (advancement,
  centre, back-rank guard, king centralisation), a trade term that rewards
  the side ahead as pieces come off, and a mobility term.

## Size

`main.py` is at most 4,096 bytes as committed; the whole repository is at
most 8,192 bytes and no file is over 4,096 bytes.
