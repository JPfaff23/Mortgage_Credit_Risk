# Data Folder

Place raw CSVs here. Do not commit data to the repo.

## Required Files
1. **Origination (application) CSV**
   - Expected to include `LOAN SEQUENCE NUMBER` and underwriting fields (credit score, LTV, DTI, etc.)
   - Example filename: `coursework2_application_sampled.csv`

2. **Performance CSV**
   - Expected to include `LOAN SEQUENCE NUMBER`, `MONTHLY REPORTING PERIOD`, delinquency status, UPB, and loan performance fields
   - Example filename: `coursework2_performance_data_sampled.csv`

The loader uses robust globbing and will pick the first files that match:
- `*application*csv` or `*origination*csv`
- `*performance*csv` or `*perf*csv`

## Macro Data (Required for Notebook 03)
Provide a local macro dataset with a `date` column (monthly frequency preferred) and the macro series used in the original modeling. Recommended columns follow the pattern:

- `CA_Median_Household_Income`, `FL_Median_Household_Income`, `TX_Median_Household_Income`, `IL_Median_Household_Income`
- `CA_Minimum_Wage`, `FL_Minimum_Wage`, `TX_Minimum_Wage`, `IL_Minimum_Wage`
- `CA_Building_Permits`, `FL_Building_Permits`, `TX_Building_Permits`, `IL_Building_Permits`
- `CA_House_Price_Index`, `FL_House_Price_Index`, `TX_House_Price_Index`, `IL_House_Price_Index`
- `CA_PCE`, `FL_PCE`, `TX_PCE`, `IL_PCE`
- `CA_Employment`, `FL_Employment`, `TX_Employment`, `IL_Employment`
- `CA_Unemployment_Rate`, `FL_Unemployment_Rate`, `TX_Unemployment_Rate`, `IL_Unemployment_Rate`
- `CA_GDP`, `FL_GDP`, `TX_GDP`, `IL_GDP`
- `CA_Population`, `FL_Population`, `TX_Population`, `IL_Population`
- `CA_Rental_Vacancy_Rate`, `FL_Rental_Vacancy_Rate`, `TX_Rental_Vacancy_Rate`, `IL_Rental_Vacancy_Rate`
- `CA_Homeownership_Rate`, `FL_Homeownership_Rate`, `TX_Homeownership_Rate`, `IL_Homeownership_Rate`

Name the macro file with a pattern like `macro_factors.csv` or `econ_factors.csv` so it is auto-detected.

If you do not have macro data yet, set `USE_SYNTHETIC = True` in `notebooks/03_pd_macro_pit_ttc_projection.ipynb` for a demo run.
