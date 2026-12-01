# Final README

# Renewable Energy and Electricity Demand in Great Britain: An Analysis of Wind and Solar Generation Patterns

## 1. Project Overview

This project examines hourly electricity demand and renewable electricity generation in Great Britain using the Great Britain (`GB_GBN`) subset of the Open Power System Data (OPSD) time-series dataset.

It investigates:

- Variation in actual and forecast electricity demand
- Wind and solar generation patterns
- Contributions of wind and solar to combined renewable generation
- Relationships between renewable generation and electricity demand
- Relationships between renewable generation and day-ahead electricity prices
- Accuracy of forecast electricity demand

The intended users include grid operators, energy planners, policymakers, researchers and energy analysts.

The findings are descriptive and correlational. They do not establish causation or provide forecasts for future conditions.

## 2. Dataset Source and Provenance

The original source is the OPSD **Time Series** data package:

- Dataset DOI: https://doi.org/10.25832/time_series/2020-10-06
- Package date: 2020-10-06
- Granularity: hourly
- Geographic scope: Great Britain (`GB_GBN`)
- Time coverage: 31 December 2014 23:00 UTC to 30 September 2020 23:00 UTC

### Dataset dimensions

The raw, OPSD-derived Excel dataset has:

- 50,401 rows
- 16 original columns
- One UTC timestamp column
- Fifteen demand, price, capacity, generation and profile variables

The processed CSV currently stored at `data/processed/cleaned_data.csv` has:

- 50,401 rows
- 22 columns
- The same 16 original variables
- Six generated validity or outlier flags:
  - `flag_price_negative`
  - `flag_price_high`
  - `flag_price_iqr`
  - `flag_solar_profile_gt1`
  - `flag_solar_gt_capacity`
  - `flag_load_low`

The six flag columns are project-generated columns and are not original OPSD variables.

The raw 16-column dataset is used by Week 1–3 raw-data notebooks. The 22-column CSV is produced by `03_members1_2_3_5.ipynb` and used by notebooks that explicitly read `data/processed/cleaned_data.csv`. Other notebooks expect or generate 16-column versions, so the group has not yet established one agreed final processed-dataset format.

OPSD combines and standardises electricity-system data from sources such as the ENTSO-E Transparency Platform and national reporting providers.

## 3. Repository Structure

```text
renewable-energy-gb-g2/
├── README.md
├── LICENSE
├── .gitignore
├── data/
│   ├── raw/
│   │   ├── GB_GBN SPECIFIC DATASET.xlsx
│   │   └── README.md
│   └── processed/
│       └── cleaned_data.csv
├── docs/
│   ├── 01_member1_Project_Proposal_and_Dataset_Documentation.md
│   ├── 02_member1_data_dictionary.md
│   ├── 02_memeber2_data_dictionary_detailed.md
│   └── 04_member4_category_share (2).md
├── notebooks/
│   ├── 01_foundations (2).ipynb
│   ├── 01_member5_dataset_validation.ipynb
│   ├── 01_member6_dataset_schema.ipynb
│   ├── 02_member2_exploration.ipynb
│   ├── 02_member4_data_validity.ipynb
│   ├── 02_member5_reusable_functions.ipynb
│   ├── 03_member1_missing_values.ipynb
│   ├── 03_member2_data_types.ipynb
│   ├── 03_member3_outliers.ipynb
│   ├── 03_member4_questions.ipynb
│   ├── 03_member5.ipynb
│   ├── 03_members1_2_3_5.ipynb
│   ├── 04_member2_timeseries.ipynb
│   ├── 04_member3_Histogram.ipynb
│   ├── 04_member4_Category_Share_Chart.ipynb
│   └── 04_member5_relationship.ipynb
├── report/
|   ├── 02_member3_missing_values.md
│   ├── 02_member4__quality_audit.md
│   ├── 03_member2_data_types_documentation.md
│   ├── 04_member3_Histogram_interpretation.md
|   ├── 04_member5_findings_summary.md  
|   └── 05_member3_background_methodology.pdf
├── screenshots/
│   ├── 01_member5_dataset_validation_output.png
│   └── README.md
├── visuals/
│   ├── 04_member1_demand_vs_renewables.png
│   ├── 04_member2_timeseries_demand_renewables.png
│   ├── 04_member3_actual_demand_Histogram.png
│   ├── 04_member4_category_share_wind_solar.png
│   └── 04_member5_renewables_vs_demand_scatter.png
└── weekly_submissions/
    └── week_1/
        └── README.md
```

`visuals/` contains five PNG visualisation files.

## 4. Installation and Dependencies

Python 3 and Jupyter Notebook are required.

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install pandas numpy matplotlib openpyxl jupyter
```

Primary libraries:

- `pandas`
- `numpy`
- `matplotlib`
- `openpyxl`
- Jupyter Notebook
- Python `pathlib`

No `requirements.txt` is currently present.

## 5. Execution Instructions

The repository should first be downloaded or cloned.

Raw dataset:

```text
data/raw/GB_GBN SPECIFIC DATASET.xlsx
```

Processed dataset:

```text
data/processed/cleaned_data.csv
```

The repository is not fully reproducible yet because notebook working directories and file paths are inconsistent.

### Working directories

Notebooks that use `../data/` paths, including `01_member6_dataset_schema.ipynb`, `02_member2_exploration.ipynb`, `03_member3_outliers.ipynb` and `03_members1_2_3_5.ipynb`, must be run with `notebooks/` as the kernel working directory.

For example:

```powershell
cd notebooks
jupyter notebook
```

Repository-root execution is a practical option for Jupyter, but it does not resolve the notebooks that use plain filenames or `../data/` paths. The notebooks must be run from a working directory consistent with their paths.

A consistent future approach is to replace working-directory-dependent paths with paths relative to the repository root:

```python
from pathlib import Path

RAW_DATA = Path("data/raw/GB_GBN SPECIFIC DATASET.xlsx")
PROCESSED_DATA = Path("data/processed/cleaned_data.csv")
```

This change has not been applied to the notebooks.

Plain filenames and hard-coded directories still need correction in several notebooks, including:

- `01_member5_dataset_validation.ipynb`
- `02_member4_data_validity.ipynb`
- `02_member5_reusable_functions.ipynb`
- `03_member1_missing_values.ipynb`
- `03_member2_data_types.ipynb`
- `03_member4_questions.ipynb`
- `04_member2_timeseries.ipynb`
- `04_member3_Histogram.ipynb`
- `04_member5_relationship.ipynb`

The notebooks should not be described as fully executable until these path issues are resolved.

## 6. Project Timeline and Weekly Work Division

### Week 1 – Project setup and dataset selection

The original assignment was:

**Grace:** Defining the project and dataset documentation
**Seth:** Creating github repository
**Tiberius:** Creating beginner Python notebook
**TJ:** Loading the dataset
**Collins:** Dataset schema and organization

Available work includes:

- Creating project proposal
- Creating a functional github
- Foundation notebook
- Loading dataset
- Screenshots of output
- Dataset organization

### Week 2 – Data understanding and preparation
The original assignment was:

**Collins:** Dataset loading and initial inspection
**Tiberius:** Data dictionary
**Seth:** Missing values and duplicates
**Grace:** Data validity
**TJ:** Reusable functions and initial observation

Available work includes:

- Dataset loading and initial inspection
- Timestamp and data-type review
- Missing-value counts
- Data-quality checks
- Data-dictionary preparation
- Reusable validation functions
- Dataset screenshots and validation evidence

### Week 3 – Data cleaning and validation

The original assignment was:

- **Grace:** Missing-value analysis and treatment
- **Seth:** Timestamp and data-type validation
- **Collins:** Duplicate records, invalid values and outlier checks
- **TJ:** Analytical questions
- **Tiberius:** Cleaning integration and research questions 4–6

Verified completed work includes:

- Missing values were identified and retained
- No row or column deletion was performed
- No missing-value imputation was performed
- No duplicate rows were found
- No duplicate timestamps were found
- 81 negative electricity prices were flagged
- 233 solar-profile observations above 1 were flagged
- 233 solar-generation observations above solar capacity were found
- 1,804 price observations were outside IQR bounds
- Six validity or outlier flag columns were generated in the combined cleaning notebook

### Week 4 – Exploratory analysis and visualisation

The established original assignment is:

- **Tiberius:** Demand versus renewables
- **TJ:** Monthly time-series visualisation
- **Grace:** Actual-demand histogram
- **Collins:** Wind-versus-solar category shares
- **Seth:** Renewables-versus-demand relationship

Verified completed deliverables include:

- Demand-versus-renewables PNG and related repository work
- Monthly time-series responsibility is supported by a time-series notebook and PNG
- Actual-demand histogram notebook, PNG and interpretation report
- Category-share notebook, PNG and interpretation document
- Renewables-versus-demand relationship notebook and scatter PNG

### Week 5 – Integration and final submission
The original assignment was:

**Tiberius:** Notebook integration and reproducibility
**Grace:** README documentation
**Seth:** Final report- Background and Methodology
**TJ:** Final report- Results and compilation
**Collins:** Presentation and final submission coordination

Week 5 focuses on notebook integration, final project documentation, report preparation, presentation preparation and repository submission. The final report and presentation slides are not included in the current repository structure.

## 7. Team Contributions

| Team Member | Week | Assigned Responsibilities | Verified Deliverables |
|---|---|---|---|
| Grace | 1 | Q1 Parts 1–2; Q2 Part 4; Q3 Part 1; Q4 Part 3; Q5 Part 2 | Project proposal and dataset documentation |
| Grace | 3 | Member 1: missing-value analysis and treatment | Missing-value notebook and Markdown analysis |
| Grace | 4 | Actual-demand histogram | Histogram notebook, PNG and interpretation report |
| Tiberius | 1 | Q1 Part 4; Q2 Part 2; Q3 Part 5; Q4 Part 1; Q5 Part 1 | Proposal-related work |
| Tiberius | 4 | Demand versus renewables | Demand-versus-renewables PNG |
| Seth | 1 | Q1 Part 3; Q2 Part 3; Q3 Part 2; Q4 Part 5; Q5 Part 3 | Week 1 allocation evidence |
| Seth | 4 | Renewables versus demand relationship | Relationship notebook and scatter PNG |
| TJ | 1 | Q1 Part 5; Q2 Part 5; Q3 Part 4; Q4 Part 2; Q5 Part 4 | Week 1 allocation evidence |
| TJ | 4 | Monthly time-series visualisation | Time-series notebook and PNG|
| Collins | 1 | Q1 Part 6; Q2 Part 1; Q3 Part 3; Q4 Part 4; Q5 Part 5 | Proposal, documentation and data-quality evidence |
| Collins | 3 | Duplicate records, invalid values and outlier checks | Outlier notebook and flags exist |
| Collins | 4 | Wind-versus-solar category shares | Category-share notebook, PNG and interpretation document |



## 8. Key Findings

### Overall electricity demand

For 50,394 valid observations across 31 December 2014–30 September 2020:

- Mean: 34,920.874 MW
- Median: 35,306.5 MW
- Minimum: 511 MW
- Maximum: 57,388 MW
- Standard deviation: 7,888.618 MW
- Skewness: -0.061228
- Kurtosis: -0.565837
- IQR: 11,913.75 MW
- Tukey outliers: 30
- Highest histogram frequency: 4,691 observations
- Highest-frequency interval: 36,533.1–38,429.0 MW

The histogram is approximately symmetric and unimodal.

### Annual demand

| Year | Valid observations | Mean demand |
|---|---:|---:|
| 2014 | 0 | Not applicable |
| 2015 | 8,757 | 37,258.115 MW |
| 2016 | 8,784 | 37,157.502 MW |
| 2017 | 8,757 | 34,412.849 MW |
| 2018 | 8,760 | 34,764.909 MW |
| 2019 | 8,760 | 34,018.640 MW |
| 2020 | 6,576 | 30,907.013 MW |

The 2014 year has no valid actual-demand observations. The 2020 period is incomplete because source coverage ends on 30 September. It should not be treated as a complete-calendar-year comparison.

### Wind and solar generation

For the available observations across 31 December 2014–30 September 2020:

- Wind mean: 4,512.825 MW
- Wind median: 4,036 MW
- Wind valid observations: 50,360
- Solar mean: 1,184.874 MW
- Solar median: 74 MW
- Solar valid observations: 50,346
- December monthly-average wind maximum: 5,995.530 MW
- July monthly-average wind minimum: 3,149.746 MW
- May monthly-average solar maximum: 1,971.625 MW
- December monthly-average solar minimum: 286.671 MW

The monthly wind and solar averages were calculated by grouping all available observations by calendar month across the dataset period. The 2020 annual averages are incomplete because 2020 is partial.

### Wind and solar category share

For complete calendar years 2015–2019:

- Wind generation: 188.51 TWh
- Solar generation: 49.46 TWh
- Wind share: 79.2%
- Solar share: 20.8%
- Complete hourly observations: 43,824
- Missing solar observations: 48
- Missing wind observations: 40

The category-share calculation excludes 2014 and 2020. Missing source values were excluded from source totals.

### Renewable generation and electricity demand

Combined wind and solar generation has:

- Pearson correlation with demand: 0.1862
- Spearman correlation with demand: 0.2105
- Valid combined-renewable observations: 50,346
- Valid demand observations: 50,394
- Scatter-plot paired observations: 50,343

This is a weak positive association.

### Renewable generation and day-ahead prices

- Combined renewable versus price Pearson correlation: -0.1035
- Combined renewable versus price Spearman correlation: -0.0627
- Wind versus price Pearson correlation: -0.0861
- Wind versus price Spearman correlation: -0.0700
- Solar versus price Pearson correlation: -0.0490
- Solar versus price Spearman correlation: 0.1071

The correlations are weak and do not establish causation.

### Actual versus forecast demand

For 50,274 paired observations:

- Forecast error formula: forecast minus actual
- Actual mean: 34,926.51 MW
- Actual median: 35,310 MW
- Forecast mean: 33,308.65 MW
- Forecast median: 33,278 MW
- Mean error or bias: -1,617.86 MW
- Median error: -1,867 MW
- MAE: 2,131.27 MW
- RMSE: 2,653.88 MW
- MAPE: 7.23%
- Pearson correlation: 0.9638
- Over-forecast observations: 8,444
- Under-forecast observations: 41,824
- Exact observations: 6

A negative mean error means that forecasts underestimated actual demand on average.

## 9. Project Limitations

- Missing values remain in several variables.
- Capacity and profile variables have approximately 13% missing observations.
- Source coverage ends on 30 September 2020.
- 2014 and 2020 should not be treated as complete annual periods.
- Unusual prices and solar-profile values were flagged but not removed.
- Capacity coverage limits interpretation after 2019.
- Correlations do not establish causation.
- Several notebooks use incompatible working directories or hard-coded file paths.
- The 22-column and 16-column processed CSV variants must be reconciled.
- The category-share chart compares only wind and solar, not all renewable sources.

## 10. Conclusion

The project analysed Great Britain electricity demand and wind and solar generation from December 2014 to September 2020.

The analysis found that:

- Demand had a broad, approximately symmetric distribution.
- Wind supplied most combined wind and solar generation during 2015–2019.
- Wind and solar showed opposite seasonal patterns.
- Renewable generation had weak associations with demand and day-ahead prices.
- Forecast demand was strongly correlated with actual demand but underestimated it on average.

The results should be interpreted as historical descriptive findings rather than causal conclusions.

## 11. References

Open Power System Data. (2020). _Data Package Time series_ (2020-10-06). https://doi.org/10.25832/time_series/2020-10-06

Open Power System Data. https://open-power-system-data.org/

ENTSO-E Transparency Platform. https://transparency.entsoe.eu/

### Licence statement

The repository includes a Creative Commons CC0 1.0 Universal licence file. CC0 applies to project materials owned by the contributors to the extent that they have the rights to release those materials. Third-party datasets, externally sourced materials, and underlying provider data remain subject to their respective licence and attribution terms.
