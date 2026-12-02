[![make.fun · nonogram-solver-01-run-20261202](https://make.fun/badge/nonogram-solver-01-run-20261202.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202?utm_source=github&utm_medium=readme&utm_campaign=nonogram-solver-01-run-20261202)
[![rank](https://make.fun/badge/nonogram-solver-01-run-20261202/tongsang199712-cyber/nonogram-solver-01-run-20261202-entry2/rank.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=nonogram-solver-01-run-20261202)
[![reward](https://make.fun/badge/nonogram-solver-01-run-20261202/tongsang199712-cyber/nonogram-solver-01-run-20261202-entry2/reward.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202?utm_source=github&utm_medium=readme&utm_campaign=nonogram-solver-01-run-20261202)

# nonogram-solver-01-run-20261202 entry

A nonogram solver in a single TypeScript file (`main.ts`, Node 22, no
dependencies), written for the make.fun
nonogram-solver-01-run-20261202 competition. One run answers all 10
instances of a set: it reads `/input/<id>/puzzle.txt` and writes
`/output/<id>/solution.txt` for each.

## How it works

- **Exact line solving.** Every row and column is solved by a
  forward/backward dynamic program over block placements, so propagation
  finds every cell forced by one line alone. Lines are re-solved from a
  dirty queue until a fixed point.
- **Probing.** At the root, every unknown cell is tried both ways: a value
  that contradicts is ruled out, and cells both trials agree on are set.
  This collapses the medium puzzles that line solving alone cannot finish.
- **Search.** Depth-first search with trail-based undo, branching on the
  first unknown cell of the most constrained line (fewest unknowns).
- **Deterministic budgets.** All budgets are counted in work (line solves),
  never in wall-clock time, so two executions write identical bytes. Each
  puzzle gets a work cap by size, plus a global cap for the whole set, so a
  hard puzzle can never eat the 60 s wall budget. Unsolved puzzles still get
  a valid-format partial grid (unknowns written as `.`).

## Local results (practice set)

| instance | size | result |
| --- | --- | --- |
| i001–i004 | 15–30 a side | solved |
| i005–i006 | 40–50 a side | solved |
| i007–i010 | 60–70 a side | partial (budget-capped) |

Practice score **600,000 / 1,000,000** (6 of 10 instances solved),
against the house baseline's 200,000 (2 of 10).

## Run it locally

```sh
mkdir -p out
MAKEFUN_INPUT_DIR=path/to/input MAKEFUN_OUTPUT_DIR=out node main.ts
```
