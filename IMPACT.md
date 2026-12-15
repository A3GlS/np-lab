# Impact

np-lab (on PyPI as `np-hard-lab`) is new and small. This page records what it has actually done, with the numbers and where each one comes from. No projections, no invented users.

## What it is

A Python library and command-line tool for ten classic NP-hard problems: SAT, TSP, subset sum, knapsack, vertex cover, max clique, independent set, graph coloring, Hamiltonian cycle and set cover. Each problem ships several algorithms, exact where an exact one is known and heuristic where none is, plus reductions between problems and scripts that time the algorithms against each other. Every one of the ten is reachable from the command line (`python -m nplab`). It does not claim to solve P vs NP; the README says so in its first paragraph.

## Who it is for

People learning and teaching algorithmic problem solving: students meeting NP-hardness for the first time, teachers who want runnable examples for a class, and self-learners who want to watch brute force hit a wall and then see a smarter algorithm push the wall back. The PyPI classifiers name `Intended Audience :: Education` and `Topic :: Education`.

## Measured state, 15 December 2026

| Fact | Value | Where it comes from |
| --- | --- | --- |
| PyPI release | `np-hard-lab` 0.7.0, published 15 December 2026 | https://pypi.org/pypi/np-hard-lab/json |
| Downloads, last month | 72 | https://pypistats.org/packages/np-hard-lab |
| Downloads, last week | 15 | https://pypistats.org/packages/np-hard-lab |
| Licence | MIT | `LICENSE`, PyPI metadata |
| Test suite | 830 tests, 99% line coverage (1501 statements, 20 missed) | `pytest -q --cov=nplab` on Python 3.10.12 |
| CI | every push and pull request, on Python 3.10, 3.11, 3.12 and 3.13: lint, type check, tests, backtest, benchmarks, package build | `.github/workflows/ci.yml` |
| Commits | 151 at the time of writing | `git rev-list --count HEAD` on `main` |
| Stars, forks, downstream dependents | 0, 1, none found | GitHub API; GitHub code search for `np-hard-lab` |

That last row is the honest part. The project is twelve days old: nobody depends on it and it has no stars. One outside pull request has been merged (#6, DIMACS header validation, by @jwalith4418-Mj, 15 December 2026), which is a first outside contribution but not yet outside review of the core solvers. PyPI download counts include mirrors, CI jobs and automated installs, so 72 in a month is not 72 people, and 15 in a week is a handful.

## What the benchmarks show

Everything below comes from scripts in `benchmarks/` and can be reproduced on your own machine. None of it is a claim about worst-case complexity.

- `benchmarks/verify.py` runs every solver on 100 random instances per problem and exits non-zero if two exact solvers disagree, a returned solution is invalid, a heuristic beats the true optimum, or a proven approximation bound is broken. It runs in CI on every push.
- Brute force stops being usable at roughly 20 variables (SAT), 10 cities (TSP) and 30 numbers (subset sum) on the machine that generated the charts in `docs/`. DPLL, Held-Karp and meet-in-the-middle push that wall out by orders of magnitude and then hit their own wall, which is the point: they are still exponential.
- On small random TSP instances, nearest neighbour averages about 6% above the optimum and 2-opt about 0.1%.
- The learned SAT solver selector picks the cheaper strategy on 89% of held-out formulas, but beats always-DPLL by only about 1% in total steps. The learned TSP edge scorer roughly ties greedy-edge at the sizes it was trained near and is worse at n=40. Both results are reported as they came out.

## What is missing

Not a roadmap, just the gaps a reader would find anyway: no dependent projects, no external review of the solvers themselves, and no published comparison against compiled solvers such as MiniSat or CaDiCaL. A first project that uses the package is the milestone that would move this page; the first outside contribution landed on 15 December 2026.
