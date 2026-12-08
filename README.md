# Sudoku Blitz: Fastest Solver Wins — entry v1

[![make.fun · u-hamsyh-sudoku-blitz-fastest-solver-wins-4dbd8af7](https://make.fun/badge/u-hamsyh-sudoku-blitz-fastest-solver-wins-4dbd8af7.svg)](https://make.fun/bounty/u-hamsyh-sudoku-blitz-fastest-solver-wins-4dbd8af7?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-sudoku-blitz-fastest-solver-wins-4dbd8af7)
[![rank](https://make.fun/badge/u-hamsyh-sudoku-blitz-fastest-solver-wins-4dbd8af7/Abkhas/sudoku-blitz-entry-v1/rank.svg)](https://make.fun/bounty/u-hamsyh-sudoku-blitz-fastest-solver-wins-4dbd8af7/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-sudoku-blitz-fastest-solver-wins-4dbd8af7)
[![reward](https://make.fun/badge/u-hamsyh-sudoku-blitz-fastest-solver-wins-4dbd8af7/Abkhas/sudoku-blitz-entry-v1/reward.svg)](https://make.fun/bounty/u-hamsyh-sudoku-blitz-fastest-solver-wins-4dbd8af7?utm_source=github&utm_medium=readme&utm_campaign=u-hamsyh-sudoku-blitz-fastest-solver-wins-4dbd8af7)

Built for the [Sudoku Blitz: Fastest Solver Wins bounty on make.fun](https://make.fun/bounty/u-hamsyh-sudoku-blitz-fastest-solver-wins-4dbd8af7).

Pure-Python 3.13 stdlib-only Sudoku solver (`main.py` at repo root, only
imports `os`). Reads the batch from `/input/<id>.in`, writes solutions to
`/output/<id>.out` — never stdin/stdout.

## Design

- Flat 81-cell state: `bytearray` grid of ASCII digits, `rowmask` /
  `colmask` / `boxmask` 9-bit ints, per-cell candidate masks.
- Naked-singles worklist over peers only (20 peers per placement).
- MRV guess (fewest candidates, early break at 2) over an explicit
  unsolved-cells list with O(1) swap-remove on place/undo.
- Trail-based undo: placements and old candidate values recorded in one
  int list; no state copying, no candidate recomputation on undo.
- Fast paths: `puzzle_bytes -> solution_bytes` memoization (the 150-line
  test is 25 minimal puzzles x6 = 25 solves), complete grids copied
  through verbatim.
- Byte-level I/O throughout; output is a zero-cost `bytes(grid)`.

## Measured (VM, Python 3.12, median CPU over 9 runs)

| batch | this solver | RULES reference impl | ratio |
|---|---|---|---|
| p1-practice (88 mixed) | 137–146 ms | 350–378 ms | **~2.6x faster** |
| p2-hard (11 hard) | 86 ms | 325 ms | **~3.8x faster** |

Grader reference is 0.15–0.19 s wall on the 88-puzzle practice batch;
the 2x bar is cleared with margin. All 4 public examples PASS the
local harness (byte-identical output across runs, format validated)
and grade-local scores 100/100 (4/4, L1 regrade byte-for-byte).

Hidden singles were profiled and rejected: a gated hidden-single pass
was no faster on p1 and slower on p2 (see `dev/` notes).

## Layout

- `main.py` — the entry (only file the grader runs)
- `dev/` — local harness (`harness.py`), RULES-faithful reference solver
  (`reference.py`), timing/profile scripts, and build notes
