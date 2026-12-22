# Socioeconomic and Geographical Determinants of Population Change across the Maldives' Inhabited Islands

**Author:** Vladislava Zamyatina  
**Course:** Population and Development – Python Mentor Seminar, HSE University

## Research question

How are geographical distance from Malé, initial demographic characteristics and socioeconomic indicators associated with population change among administrative island localities between 2014 and 2022?

## Data and research design

The sample contains 186 administrative island localities across 20 atolls with positive population in both census years. The capital, non-administrative islands and L. Gaadhoo (uninhabited in 2022) are excluded. The census uses resident population by place of enumeration. Each island is equally weighted.

| Input file | Source and content |
|---|---|
| `P3.xlsx` | Maldives Bureau of Statistics, Population and Housing Census 2022, Table P3: resident population by place of enumeration and island, 2014–2022 |
| `EC3_090423.xlsx` | Table EC3: resident population aged 15+ by economic activity status, administrative islands, 2022 |
| `ED19.xlsx` | Table ED19: highest educational attainment among Maldivian residents aged 15+ who ever attended an educational institution, 2022 |
| `islands.csv` | Maldives island registry: island names and geographical coordinates; snapshot with June 2026 update dates |

Official census tables: [Maldives Bureau of Statistics – Census 2022](https://statisticsmaldives.gov.mv/census-2022/).  
Geographical registry: [Maldives island registry downloads](https://mv-islands.vercel.app/downloads).

The notebook harmonizes island names, checks unique matches and missing values, computes the total percentage population change (not annual growth) and calculates great-circle distance to Malé. Employment is the employed share of Maldivian residents aged 15+, and higher education is degree or above among Maldivian residents aged 15+ who ever attended and have known attainment. The foreign share and initial population size are measured in 2014.

## Method

Descriptive statistics, distance-tertile comparisons, plots, Pearson correlations and three nested OLS models with HC3 robust standard errors on a common sample. Distance is scaled to 100 km; baseline population is log-transformed. Model checks include residual plots, VIF, Cook's distance, a sensitivity sample of islands with at least 500 residents in 2014 and an additional atoll-clustered standard-error check.

The design identifies associations, not causal effects. Employment and education are measured at the end of the period; population change is not a direct measure of migration. Distances are not travel times. The geographical registry is newer than the censuses; its conflict flags are not independently resolved. Clustered inference is cautious because there are only 20 atolls.

## Repository structure

- `maldives_analysis_final.ipynb` — analysis from original files to tables, figures and models.
- `requirements.txt` — Python package versions used for verification.
- `data/` — directory for the four raw inputs listed above.
- `outputs/` — generated cleaned data, statistical tables and figures.

The research article PDF should be added before submission.

## Reproduce the analysis

1. Download the four input files from the sources above (use the same versions as the original analysis) and place them in `data/`.
2. From the repository directory, install Python dependencies: `python -m pip install -r requirements.txt`.
3. Open the notebook in Jupyter or Google Colab and run all cells from top to bottom. In Colab, upload the four input files directly to the runtime (or to its `data/` folder) before running.
4. The notebook rebuilds the analytical dataset and all tables and figures in `outputs/`.

## Coding assistance

ChatGPT assisted with Python code construction, debugging and reproducibility checks. The author should review the code, methodological decisions and interpretation of the results before submission.
