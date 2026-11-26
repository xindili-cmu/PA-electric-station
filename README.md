# Power Plants, PM2.5 Emissions and County Health in the U.S. and Pennsylvania

Individual course project, Fall 2025, Carnegie Mellon University, Heinz College. Author: Cindy Li.

The notebook [`EDA_final_project_20251118.ipynb`](EDA_final_project_20251118.ipynb) ([open in Colab](https://colab.research.google.com/github/xindili-cmu/PA-electric-station/blob/main/EDA_final_project_20251118.ipynb)) builds a national plant-level and county-level dataset from three federal sources and uses it to describe the U.S. generation fleet, its PM2.5 emissions, and how county health outcomes compare between counties with and without fossil fuel plants, with a case study of Pennsylvania.

## Data

| Source | Years | Used for |
|---|---|---|
| EIA Form 860: utility, plant and generator tables | 2024 | Plant locations, technology, capacity, operating and proposed generators |
| EPA eGRID PM2.5 emissions file (draft, plant level) | 2018–2021 | Plant PM2.5 emissions, emission rates and net generation |
| CDC PLACES county data | 2024 release (2022 estimates) | Age-adjusted prevalence of asthma, COPD, stroke and coronary heart disease |

All files are in this repository except the county shapefile, which the notebook downloads from the U.S. Census Bureau.

## Pipeline

1. Clean each EIA-860 table (header detection, duplicates, numeric types, U.S. coordinate bounds) and merge generators, plants and utilities.
2. Clean eGRID plant-level PM2.5 data, average 2018–2021 per plant, and link to EIA plants by ORIS plant code.
3. Filter CDC PLACES to the four outcomes (age-adjusted prevalence) and aggregate plants to the county level.
4. Compare counties with and without fossil plants (t-tests, Cohen's d, correlations), then analyze emissions by fuel type and state, proposed capacity, and Pennsylvania's fleet.

## Main findings

- Coal plants produce the largest share of power-sector PM2.5 despite their small number; emission intensity varies more with fuel mix than with fleet size (for example Kentucky and West Virginia versus Texas).
- In the ten states with the most proposed projects, solar and battery storage make up 60–80% of planned units.
- In unadjusted comparisons, counties that host fossil plants have slightly *lower* age-adjusted prevalence of all four conditions (0.3 to 0.9 percentage points). This is a descriptive pattern with no controls and should not be read as a health effect of the plants.

## Limitations

The health comparisons do not control for county characteristics such as income, age structure, smoking or rurality, use a crude exposure measure (whether a county hosts a fossil plant), and combine data from different years. See the Limitations section of the notebook.

## Running

Open the notebook in Google Colab and run all cells. To run locally, install `requirements.txt` and remove the `google.colab` import in the first code cell.
