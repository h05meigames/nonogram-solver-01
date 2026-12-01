# Nonogram Solver

[![make.fun · nonogram-solver-01-run-20261202](https://make.fun/badge/nonogram-solver-01-run-20261202.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202?utm_source=github&utm_medium=readme&utm_campaign=nonogram-solver-01-run-20261202)
[![rank](https://make.fun/badge/nonogram-solver-01-run-20261202/h05meigames/nonogram-solver-01/rank.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=nonogram-solver-01-run-20261202)
[![reward](https://make.fun/badge/nonogram-solver-01-run-20261202/h05meigames/nonogram-solver-01/reward.svg)](https://make.fun/bounty/nonogram-solver-01-run-20261202?utm_source=github&utm_medium=readme&utm_campaign=nonogram-solver-01-run-20261202)

Entry for [Build the best nonogram solver, 2 December 2026](https://make.fun/bounty/nonogram-solver-01-run-20261202) on make.fun.

Referral: https://make.fun/r/0ene8b3q

## What it does

`main.ts` (Node 22, standard library only, no install) answers all 10
instances of a set in one run: it reads each `<id>/puzzle.txt` under
`$MAKEFUN_INPUT_DIR` (default `/input`) and writes `<id>/solution.txt`
under `$MAKEFUN_OUTPUT_DIR` (default `/output`).

Method (original implementation):

- **Exact line solving** — forward/backward placement DP over each row and
  column, iterated to a fixed point; every cell all consistent placements
  agree on is forced.
- **Single-cell probing** — each unknown cell tried both ways; a value that
  contradicts is ruled out, cells both trials agree on are kept. The root
  probe runs to completion; deeper probes are capped so a node stays cheap.
- **Depth-first search** — branches on the most constrained line,
  enumerating that line's few consistent placements when there are only a
  handful, else trying one cell both ways, with propagation and probing at
  every node.
- **Deterministic work budgets** — all limits are counted in line solves
  and search nodes, never the wall clock, so two runs write identical
  bytes. A puzzle that cannot finish inside its budget falls back to a
  format-valid grid, so the run always finishes inside the 60 s wall.

## Practice score

| | score |
|---|---|
| This solver | **600,000** (6/10 solved, 10/10 answered) |
| House baseline `line-guess 1.0.0` | 200,000 (2/10) |

Practice set, scored with the kit's own checker; two runs of the full set
write byte-identical output in ~8 s. The four 60–70 random grids are out
of exact-search reach in the wall budget (the kit's own reference search
does not finish them either); the solver spends a small capped budget on
them and moves on.

## Run it

```sh
mkdir -p out && MAKEFUN_INPUT_DIR=practice/input MAKEFUN_OUTPUT_DIR=out node main.ts
```

## License

MIT — see [LICENSE](LICENSE).
