
# Notebooks

These notebooks contain the code for the paper *A Road Network Resilience Optimization Approach to Improve Healthcare Accessibility* by Van Veggel, Aardal, Den Hertog and Gromicho (Accepted for publication in Health Care Management Science). The case study is Timor-Leste.

## Order of running

The notebooks build on each other. Run them in this order:

1. **`Floodrisk analysis.ipynb`**
   Overlays the road network with fluvial and pluvial flood maps for a chosen return period (`RISK`, e.g. `'1in100'`). It splits roads into segments, marks segments that are at risk of flooding, and computes upgrade costs.
   *Output:* road network with flood risk and upgrade costs (`risk_analyzed_osm*.geojson`) and summary statistics (`results_floodrisk_analysis.csv`).

2. **`All-season accesibility analysis.ipynb`**
   Builds a road graph, connects households and healthcare facilities to it, and computes each household's travel distance to the nearest facility.
   *Output:* household file with distances (`..._distances_calculated.shp`) and accessibility statistics (`results_connectivity_analysis.csv`).

3. **`Dynamic Greedy Paths Clustered.ipynb`**
   The main method of the paper. It generates candidate paths from facilities to households that lack flood-resilient access within 5 km, clusters these paths by the at-risk road segments they use, and selects road upgrades with a dynamic greedy heuristic. It reports the share of households with flood-resilient access as a function of budget.
   *Output:* the chosen upgrades per iteration (`Results/solutions_dynamic_greedy_clustered.csv`) and figures.

## Main parameters

| Parameter | Notebook | Meaning |
|---|---|---|
| `RISK` | Floodrisk analysis | Flood return period |
| `THRESHOLD_*`, `COST_*` | Floodrisk analysis | Flood depth thresholds and upgrade costs per km |
| `KM_RANGE` | All | Maximum travel distance to a healthcare facility (km) |
| `K` | Dynamic Greedy | Number of path weightings between shortest and cheapest path |
| `BUDG_PERC` | Dynamic Greedy | Budget as a fraction of the total upgrade costs |

## Data

The data is not included in this repository. The notebooks use:

- road network data (OpenStreetMap / World Bank road edges)
- fluvial and pluvial flood maps for Timor-Leste (provided by FATHOM - global food mapping & water risk intelligence)
- the 2015 Timor-Leste census household locations 
- healthcare facility locations (WHO)
- administrative boundaries (GADM)

File paths in the notebooks are relative to the authors' folder structure. Adjust them to where you store the data.

## Requirements

Python 3.8 with geopandas, pandas (< 2.0), networkx, momepy, pandana, shapely, rasterio, swifter and matplotlib. The full environment is in `environment.yml`.
