# Experiments

These notebooks reproduce the experiments in Section 4.3 and the appendices of *A Road Network Resilience Optimization Approach to Improve Healthcare Accessibility* (Van Veggel, Aardal, Den Hertog and Gromicho, Health Care Management Science).

They all build on the output of the notebooks in the main notebooks folder (flood risk analysis and accessibility analysis). Run those first.

## Overview

| Notebook | Paper section | Figures / tables |
|---|---|---|
| `Max coverage vs. knapsack vs. random greedy paths clustered - experiment.ipynb` | 4.3.1 Comparison with simpler heuristics | Fig. 13 |
| `Clustered Greedy vs. Branch and Bound .ipynb` | 4.3.2 Comparison with MIO model solutions | Table 3, Fig. D4, Fig. D5 |
| `testing bounds of MIO.ipynb` | Appendix C | Fig. C1, Fig. C2, Fig. C3 |
| `Dynamic Greedy Paths Clustered applied to Smaller Areas.ipynb` | 4.3.3 Runtime analysis | Fig. 14, Table E3 |
| `Path generation test, pandana vs networkx.ipynb` | 2.2 / 4.2 | Speed comparison of Pandana (contraction hierarchies) and NetworkX (Dijkstra) for path generation |

## Description

**Comparison with simpler heuristics.** Compares the dynamic greedy heuristic with three alternatives: a knapsack greedy heuristic (relevance ratios computed once, never updated), a household-focused greedy heuristic (paths ordered by number of dependent households), and adding paths in random order. The resulting coverage–cost trade-off curves are shown in Fig. 13.

**Greedy vs. branch-and-bound.** Solves the MIO model with Gurobi (1% optimality tolerance, 3-hour time limit) and runs the greedy heuristic on 76 randomly selected healthcare facility areas (5 km), each for three budgets (20%, 50% and 70% of the total upgrade costs in the area): 228 cases in total. It compares objective values, budget spent and running times (Table 3, Figs. D4 and D5).

**Bounds of the MIO.** Solves the MIO model for increasingly large areas around a randomly selected healthcare facility, for low, mid and high budgets. It shows how running time and MIP gap grow with the number of decision variables (Figs. C1–C3).

**Runtime analysis.** Applies the heuristic to increasingly smaller parts of Timor-Leste (factor 1/2 per step) and records the path generation time and greedy running time (Fig. 14, Table E3).

**Pandana vs. NetworkX.** Benchmarks path generation with contraction hierarchies (Pandana) against Dijkstra's algorithm (NetworkX), as mentioned in Section 4.2.

## Requirements

The Gurobi notebooks (`Clustered Greedy vs. Branch and Bound` and `testing bounds of MIO`) need a Gurobi license; free academic licenses are available. The paper used Gurobi 10.0.1. See the main README for the other requirements.
