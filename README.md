# Healthcare Access and Social Determinants of Health Analysis

**Amber Marquiss**

## Project overview
This project examines how hospital characteristics, life expectancy and socioeconomic indicators vary across the 50 U.S. states. It combines public healthcare and Census data with a web-sourced historical life expectancy table, demonstrating an end-to-end data integration and descriptive analytics workflow.

## Research questions
- How do reported hospital counts and birthing-friendly designations differ by state?
- How do median household income and life expectancy relate at the state level?
- How do uninsured and poverty percentages vary alongside other indicators?

## Data sources
| Source | Data used |
|---|---|
| [CMS Hospital General Information](https://data.cms.gov/provider-data/dataset/xubh-q36u) | Facility metadata and birthing-friendly designation; download CSV and record its date |
| [Life expectancy by U.S. state](https://en.wikipedia.org/wiki/List_of_U.S._states_and_territories_by_life_expectancy) | Historical state life expectancy, 2021 |
| [U.S. Census 2022 ACS five-year API](https://api.census.gov/data/2022/acs/acs5) | Median income, poverty and insurance estimates |

[Insurance variable definitions](https://api.census.gov/data/2022/acs/acs5/groups/B27010.html) and [poverty variable definitions](https://api.census.gov/data/2022/acs/acs5/groups/B17001.html) document the rate denominators. Source data are not bundled.

## Methods
1. Acquire flat-file, web and API data.
2. Standardize state and facility identifiers; report missingness and duplicate records.
3. Calculate uninsured and poverty percentages using appropriate Census denominators.
4. Load cleaned data into SQLite and integrate them with SQL joins.
5. Validate state coverage and reconcile facility counts.
6. Visualize state-level patterns and calculate descriptive correlations.

## Tools
Python, pandas, requests, lxml, SQLite, matplotlib and Jupyter Notebook.

## Run locally
1. Install Python 3.10+ and run `python -m pip install -r requirements.txt`.
2. Create a folder named `data` beside the notebook.
3. Download the CMS CSV and save it as `data/Hospital_General_information.csv`.
4. Open [healthcare_sdoh_analysis.ipynb](healthcare_sdoh_analysis.ipynb) from the project directory and execute all cells. Internet access is needed for the historical life expectancy table and Census API. If the Census API requires a key, set the environment variable CENSUS_API_KEY locally rather than committing it.
5. Review the data quality checks, regenerate charts, and save the notebook with its real-data results.

## Limitations
This is a descriptive state-level analysis, not a causal study or a direct measurement of healthcare access. Hospital counts do not capture capacity, travel distance or population-adjusted availability. Different source years and sampling uncertainty limit comparability. Missing data and unknown designations are kept explicit. The original project had 5,345 cleaned hospital records and 50 integrated state rows; revised results may differ and must be regenerated against the actual source data. The revised notebook has not been run on the original dataset or live endpoints.

## Acknowledgment
Adapted from graduate data integration and wrangling coursework. All source data are public; no patient-level records are used.
