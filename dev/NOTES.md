# Sudoku Blitz v1 — build notes

## Timing (VM, Python 3.12, median CPU, 9 runs, interleaved A/B)
- main.py p1-practice (88 mixed): 137–146 ms; reference.py: 350–378 ms → 2.55–2.60x
- main.py p2-hard (11 hard): 86 ms; reference.py: 325 ms → ~3.8x
- f09-style synth (25 puzzles x6 = 150 lines): 61 ms CPU, deterministic, repeats consistent
- synth complete grids (88 complete + 10 one-dot): 29 ms CPU, matches expected exactly
- ex1 (T=1): ~30 ms CPU (startup-dominated); wall cap 0.9 s has huge headroom
- Reference impl = RULES-described: singles (naked+hidden) + MRV, rescan propagation,
  state copy on guess, no memoization. Grader reference wall is 0.15–0.19 s on p1;
  VM runs ~2x slower than the grader machine, so grader wall for this solver ≈ 70 ms.

## Design decisions (measured, not assumed)
- Trail records old candidate values (int-encoded) instead of recomputing 20 peers
  on undo: p1 232 ms → 175 ms.
- MRV scan over explicit unsolved-cells list (swap-remove on place/undo):
  p1 179 ms → 141 ms; p2 147 ms → 87 ms.
- Hidden singles REJECTED: gated (bestn>2) pass: p1 same, p2 slower (151–158 vs 137–143);
  root-only pass: p1 same, p2 slower (172 vs 147). Naked-singles-only + MRV wins.
- Micro-opts (bound append/pop, cached len in undo, cand-based MRV check): ~neutral.

## Per-puzzle breakdown (p1, in-process)
- Median puzzle 0.78 ms; top 10 hard puzzles (22–24 clues) = 47% of total time;
  top 20 = 68%. Hard-puzzle search is the whole game: ~84 search calls / 83 guess
  tries per solve on average.

## Kit / repo
- Kit level 166 (verified via x-makefun-kit-level header 8 Dec 23:53 WIB + fresh tarball
  sha256 75b9bdae0f8e35be678b3cc6a4e09b82009f75875d7490e2bd9dfea3d2f21a13)
- Kit at ~/workspace/kit-fresh/sudoku-blitz-kit (NOT in the repo)
- Anchor wallet 44gd2f3CHvX3oAF9cqpGUojb8HMZi9eGncfm2t8sC6P3, drand round 34648718
- Repo Abkhas/sudoku-blitz-entry-v1; main.py only imports os; repo well under 1 MiB.

## Status
- Build + measure + verify only. Fee ($0.90) NOT paid. NOT submitted.
  Submit decision after timing proof is verified (2x bar clears: YES, 2.6x on p1).
