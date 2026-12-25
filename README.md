
# Socioeconomic and Geographical Determinants of Population Change across the Maldives' Inhabited Islands

Vladislava Zamyatina, HSE University,
Population and Development, 2026.

## Research question

How are geographical and socioeconomic characteristics associated with population change across the inhabited islands of the Maldives between 2014 and 2022?

## Data

The study covers 186 islands across 20 atolls.

The following datasets are used:

- [P3 — Population, 2014–2022](https://statisticsmaldives.gov.mv/mbs/wp-content/uploads/2023/07/P3.xlsx)
- [EC3 — Employment, 2022](https://statisticsmaldives.gov.mv/mbs/wp-content/uploads/2023/09/EC3_090423.xlsx)
- [ED19 — Education, 2022](https://statisticsmaldives.gov.mv/mbs/wp-content/uploads/2023/09/ED19.xlsx)
- [Maldives Island Registry](https://mv-islands.vercel.app/downloads)

Population, employment and education data are obtained from the Maldives Bureau of Statistics. Geographical data are taken from the island registry (June 2026 data).

## Methods

- Data cleaning and merging
- Descriptive statistics and visualization
- Pearson correlation analysis
- OLS regression with HC3 robust standard errors
- Model diagnostics and sensitivity analysis

## Repository

- `maldives_analysis.ipynb` — Python analysis
- `requirements.txt` — required libraries
- `README.md` — project description
- `Maldives_article.pdf` — research article

## Reproducibility

Download the three census tables and the geographical CSV file. Save the original geographical file as `islands.csv`.

Open the notebook in Google Colab, upload the four input files and run all cells.

Tables and figures are automatically saved in the `outputs` folder.

## AI assistance

ChatGPT was used to assist with Python code, debugging and data processing in the analysis notebook. The notebook was executed in Google Colab, and its results were compared with a separate run.
