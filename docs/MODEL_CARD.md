# Model Card (Mortgage Credit Risk Pipeline)

## Model Overview
- **Purpose:** Estimate mortgage credit risk using PD, LGD, EAD and produce ECL under macro scenarios.
- **Model Types:** WoE scorecard with elastic-net logistic regression (PD), XGBoost regression (LGD), rule-based EAD.

## Training Data
- **Origination:** Local origination CSV with borrower and loan characteristics.
- **Performance:** Local performance CSV with monthly delinquency status and balances.
- **Macro:** Local macroeconomic CSV with state-level indicators (monthly frequency preferred).

## Target Definition
- **Default:** `CURRENT LOAN DELINQUENCY STATUS == "RA"` or delinquency status > 3.

## Performance Metrics
- **PD:** AUC, Brier score, calibration curve.
- **LGD:** MSE and R2 on defaulted loans with non-zero loss.

## Key Assumptions
- PD target is a one-year-ahead proxy derived from delinquency status.
- Macro projections use rolling-average baseline paths unless explicit scenarios are provided.
- Basel LGD floor applied at 10%.

## Intended Use
- Portfolio risk monitoring and provisioning.
- Scenario analysis for expected credit loss.

## Not Intended Use
- Loan-level approvals without additional underwriting data.
- Extrapolation to geographies or vintages outside the training data.

## Monitoring
- Track PSI/CSI monthly or quarterly.
- Recalibrate PD/LGD if drift exceeds policy thresholds.
