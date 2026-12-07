# Data Source and Data Dictionary

## Dataset provenance
- **Files:** `pakistan_cpi_wpi.csv`, public debt dataset, and merged analytical dataset (`final_data.csv` / cleaned dataset)
- **Creators:** Pakistan Bureau of Statistics (PBS) for price/inflation series and State Bank of Pakistan (SBP) for public debt series; compiled and cleaned by the project group for coursework analysis
- **Collection date:** Extracted for historical analysis covering 2016–2026 (fiscal year coverage varies by series/completeness)
- **Source URL:** Official publications and statistical releases of the Pakistan Bureau of Statistics (PBS) and State Bank of Pakistan (SBP)
- **Important:** Official aggregate macroeconomic series reflect macro-level fiscal, debt, and price dynamics; circular debt, tax burden, and household disposable income mechanisms are contextualized around the available series rather than directly measured from every single sub-indicator in the raw tables.

## Group research question context
This dataset supports our group's core question:**How do the government's consistent federal budget deficit and circular debt push cost-push inflation in Pakistan every year, alongside rising taxes and reducing disposable income?**



## 1. Price Dataset (`pakistan_cpi_wpi.csv`)
* **Source:** Pakistan monthly price indices and year-over-year (YoY) inflation series (new base series).
* **Raw Shape:** `109` rows × `12` columns, `0` missing values.
* **Kept:**
  * Monthly observations only (`Month != 'Annual'`), then averaged by fiscal year for a consistent annual price series.
  * Standardized fiscal year labels (→ `FY18` through  → `FY26`) to match the debt dataset.
  * Core index and inflation columns: `Index_National_CPI_NewBase`, `Index_WPI_NewBase`, `YoY_Inflation_National_CPI_NewBase`, and `YoY_Inflation_WPI_NewBase`.
* **Dropped / Excluded:**
  * Sub-indices (`UCPI`, `RPI`) and helper date columns (`Year`, `Month`, `Month_Name`) after grouping by `Fiscal_Year`.


## 2. Debt Dataset (`pakistan_debt_data_FY12_FY26.csv`)
* **Source:** Pakistan public debt and liabilities series (`FY12` to `FY26`, as of June each fiscal year).
* **Raw Shape:** `15` rows × `8` columns, `0` missing values.
* **Kept:**
  * Fiscal years `FY16`–`FY26` (`11` fiscal years) to match the post-2016 analysis window.
  * Renamed columns for clarity: `Public_Debt`, `Domestic_Debt`, `External_Debt`, `IMF_Debt`, and `Total_Debt_Liab` (in PKR Billion), plus `Total_External_Debt_and_Liabilities_USD_Billion`.
* **Dropped / Excluded:**
  * Pre-`FY16` rows (`FY12`–`FY15`).


## Data Handling & Limitations
* **Privacy & Ethics:** Contains zero personal, household, or identifiable individual records; all observations represent national-level macroeconomic aggregates.
* **Sample Size Constraints:** Left-merging debt (`FY16`–`FY26`) with monthly price series starting in `FY18`, followed by first-differencing (`pct_change()`), yields `8` complete annual observations (`FY19`–`FY26`) in `df_clean`.
