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
- Head commit ccf966f (main + master pushed, verified via GitHub API).
- grade-local (process driver, python3.13.9): **100/100, 4/4 cases, L1 regrade
  reproduced byte for byte** (result_sha256 3b5396b8...; node-version note only).
- Kit check with transcripts bundle: 16 passed / 1 failed / 6 skipped.
  Only failure: thinking_priced (0 usage rows — subagent rows are written when
  the run ends; the parent re-bundles with --muse-usage before submitting).
  thinking_reproduces 87.3% (918/1051 lines). thinking_fresh is a note only
  (harness was written before `makefun init` ran; not a rejection).
- Bundle: dev/transcripts.tar.gz, 321,820 B,
  sha256 8da68993e29daa463c375bd3a68dd64db830e92ecff77b70a08ad075e56ef899
  (2 sessions: builder 92 turns + parent 10 turns; prompt scheduled-origin).
- I/O fix (commit c55908e): main.py honors MAKEFUN_INPUT_DIR /
  MAKEFUN_OUTPUT_DIR with /input + /output fallback. The process driver
  mounts the case input at a temp dir via the env var, NOT at /input —
  hardcoding /input scored 0/4 on grade-local. In the real docker sandbox
  the vars equal /input and /output, so the fallback path is unchanged there.
- Python 3.13.9 (grader version) installed at ~/workspace/tools/python/
  (python-build-standalone 20251014); p1 128 ms CPU on 3.13 vs 135 ms on 3.12.
