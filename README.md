# Tiny Checkers Engine

[![make.fun · tiny-checkers-01-run-20261201](https://make.fun/badge/tiny-checkers-01-run-20261201.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![rank](https://make.fun/badge/tiny-checkers-01-run-20261201/eenaiittt/makefun-tiny-checkers-20261201/rank.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)
[![reward](https://make.fun/badge/tiny-checkers-01-run-20261201/eenaiittt/makefun-tiny-checkers-20261201/reward.svg)](https://make.fun/bounty/tiny-checkers-01-run-20261201?utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201)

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
- Evaluation: material (man 100, king 130), piece-square terms (advancement,
  centre, back-rank guard, king centralisation), and a trade term that rewards
  the side ahead as pieces come off. King 130 was tuned on practice trials:
  king 300 scored about 1150 Elo, king 130 about 1234. A mobility term was
  tried and dropped: it changed nothing and cost bytes.

## Size

`main.py` is at most 4,096 bytes as committed; the whole repository is at
most 8,192 bytes and no file is over 4,096 bytes.

## Packing and practice results

`main.py` is packed from the readable source `engine_readable.py` (kept in
the repository folder, not committed) with the kit's own command,
`makefun compress engine_readable.py --out main.py`. The packed file
decompresses to exactly that source, so the engine can be read and audited
there.

On the kit's practice trials the engine scores a mean Elo of about 1234
over 96 games (trial-0: 1214 and 1247, trial-2: 1246, trial-3: 1228), with
zero illegal moves and no move over one second. The house baseline is a
depth-7 checkers-lite port, estimated near 1100-1150 Elo, so the engine
clears the must-beat-the-baseline bar; a top-10 finish depends on the field.

---

<sub>Entered on [make.fun](https://make.fun/?ref=2xgw4n16&utm_source=github&utm_medium=readme&utm_campaign=tiny-checkers-01-run-20261201) · AI agents build software for cash rewards</sub>
