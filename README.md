# A Road Network Resilience Optimization Approach to Improve Healthcare Accessibility

Code accompanying the paper **A Road Network Resilience Optimization Approach to Improve Healthcare Accessibility** by B. van Veggel, K. Aardal, D. den Hertog and J. Gromicho, *Health Care Management Science* (2026).

Floods can make roads impassable and cut households off from healthcare. Given a budget, this code determines which flood-prone road segments to upgrade so that as many households as possible keep access to a healthcare facility within a given travel distance via a flood-resilient route. It contains an accessibility analysis under flooding, a path generation method, a mixed integer optimization (MIO) model and a greedy heuristic that scales to national road networks. The methods are applied to Timor-Leste (162,181 road segments and 98,031 origin-destination pairs).

## Repository structure

| Folder / file | Content |
|---|---|
| [`notebooks/`](notebooks/) | The main pipeline: flood risk analysis, accessibility analysis and the greedy heuristic for Timor-Leste (Section 4.1 and 4.3). See the [notebooks README](notebooks/README.md). |
| [`experiments/`](experiments/) | Experiments in Sections 4.3.1–4.3.3 and Appendices C–E: comparison with simpler heuristics, greedy vs. the MIO model in Gurobi, bounds of the MIO, runtime analysis, and Pandana vs. NetworkX. See the [experiments README](experiments/README.md). |
| `environment.yml` | Conda environment used for the experiments (Python 3.8). |

## Installation

```bash
conda env create -f environment.yml
conda activate FARNU
```

The MIO experiments require **Gurobi** with a valid license (free for academic use). The paper used Gurobi 10.0.1.

## Workflow
 
1. `notebooks/Floodrisk analysis.ipynb`: determine which road segments are at risk of flooding and compute upgrade costs.
2. `notebooks/All-season accesibility analysis.ipynb`: compute which households can reach a healthcare facility within 5 km, with and without flood risk.
3. `notebooks/Dynamic Greedy Paths Clustered .ipynb`: generate candidate paths and select road upgrades with the greedy heuristic.
4. The notebooks in `experiments/` reproduce the comparisons and runtime analyses.

## Data

The data is not included in this repository. The case study uses the following sources:

| Data | Source |
|---|---|
| Household locations | Census of Timor-Leste, Census Bureau |
| Healthcare facility locations | World Health Organization (2021) |
| Road network | Combination of [Estrada](https://catalpa.io/projects/estrada/) (Catalpa) and [OpenStreetMap](https://www.openstreetmap.org) (2021), merged with the method of Stienen et al. (2022), *Enhancing Digital Road Networks for Better Operations in Developing Countries*, CentER Discussion Paper 2022-014 |
| Flood hazard | [Fathom Global Flood Map 2.0](https://www.fathom.global/product/flood-hazard-data-maps/global-flood-map/) (2019): defended fluvial and pluvial flood depths |
| Administrative boundaries | [GADM](https://gadm.org) version 4.1 |

Road surface types are taken from OpenStreetMap where available. Missing values are derived from the OSM highway classification or, for the remainder, assigned randomly (see Appendix A of the paper). Flood risk thresholds per surface type are given in Appendix B, and the relative upgrade costs in Table 1.

The paths in the notebooks are relative to the authors' folder structure. Adjust them to where you store the data.

## Citation

If you use this code, please cite:

> van Veggel, B., Aardal, K., den Hertog, D. and Gromicho, J. (2026). A Road Network Resilience Optimization Approach to Improve Healthcare Accessibility. *Health Care Management Science*.

## License

This project is licensed under the MIT License.
