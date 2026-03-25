# Mortgage Credit Risk Modeling Pipeline

A recruiter-ready, end-to-end mortgage credit risk pipeline built from a single source notebook. The repo runs fully local on Linux and produces a complete risk stack: **data → PD scorecard → macro PIT/TTC PD projection → LGD → EAD → ECL simulation → governance pack**.

**90-second overview**
- Load local origination and performance CSVs from `Data/`
- Clean, define default, and create train/test/OOT splits
- Engineer features and build a WoE scorecard with elastic-net logistic regression
- Project PD across macroeconomic scenarios and calibrate long-term PIT PD
- Train LGD model with XGBoost + SHAP
- Estimate EAD and simulate ECL via Monte Carlo
- Summarize results with a governance pack and monitoring guidance

## Notebook Map
Run notebooks in order:
1. `notebooks/00_data_sampling_and_splits.ipynb`
2. `notebooks/01_feature_engineering_and_rationale.ipynb`
3. `notebooks/02_pd_scorecard_woe_logit.ipynb`
4. `notebooks/03_pd_macro_pit_ttc_projection.ipynb`
5. `notebooks/04_lgd_xgboost_shap.ipynb`
6. `notebooks/05_ead_assumptions_and_ccf.ipynb`
7. `notebooks/06_ecl_engine_scenarios_montecarlo.ipynb`
8. `notebooks/07_results_and_model_governance_pack.ipynb`
9. `notebooks/08_executive_summary.ipynb` (optional presentation summary)

## How To Run (Linux)
```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# Open notebooks
jupyter lab
```

## Data Instructions
See `Data/README.md` for expected files and schema. Raw data is **not** committed.

## Key Results Snapshot
A few outputs saved to `figures/` during the pipeline:

![PD ROC](figures/pd_roc.png)
![LGD SHAP Summary](figures/lgd_shap_summary.png)
![ECL Monte Carlo](figures/ecl_mc_distribution.png)

## Artifacts
Intermediate artifacts are saved under `artifacts/`:
- `base_clean.parquet`
- `feature_table.parquet`
- `pd_scores.parquet`
- `macro_paths.parquet`
- `pd_pit_longterm.parquet`
- `lgd_preds.parquet`
- `ead_estimates.parquet`
- `ecl_results.parquet`
