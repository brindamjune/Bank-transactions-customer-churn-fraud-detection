# Data Validation Gates & Model Evaluation Protocol
**Project:** Bank Transaction Churn Prediction, RFM Segmentation & Fraud Risk Analytics  
**Author:** Brinda Marimuthu  
**Notebook:** `bank-transactions-customer-churn-fraud-detection.ipynb`  
**Scope:** 550,000 retail banking transactions (2019–2024) | 79,916 unique customer profiles

## 1. Pre-Modeling Validation Controls
Before fitting K-Means clusters or fraud classifiers, each batch must pass five reconciliation checks:

| Check ID | Control Area | Expected Rule | Why It Matters |
| :--- | :--- | :--- | :--- |
| `DQ-01` | Row Volume | `550,000` raw transaction records loaded | Detects truncated CSV extracts |
| `DQ-02` | Customer Grain | `79,916` unique client IDs; zero blank IDs | Prevents orphaned RFM profiles |
| `DQ-03` | Date & Hour Bounds | Parsed dates in `2019-01-01` to `2024-12-31`; hours `0`–`23` | Protects Recency calculations |
| `DQ-04` | Baseline Target Rate | Flagged fraud rate equals `0.89%` pre-split | Confirms target labels did not shift |
| `DQ-05` | Leakage Guardrail | Scaling & `themis::step_smote` fit on training split only | Keeps holdout evaluation realistic |

## 2. Why Accuracy Alone Fails on 0.89% Fraud
At a **0.89%** baseline fraud rate, predicting "Non-Fraud" on every transaction yields **99.11% accuracy** and **0% fraud recall**. Model comparison between **Random Forest (`ranger`)** and **Binomial Logistic Regression (`glm`)** therefore evaluates holdout performance on the untouched test split using imbalance-aware metrics:

* **Recall (Sensitivity):** Share of actual flagged fraud cases caught for Risk Operations review.
* **Precision:** Share of flagged alerts that are true fraud (controls false-alarm workload for analysts).
* **PR-AUC (Precision–Recall Area Under Curve):** Primary ranking metric under severe class imbalance (`0.89%` positive class).
* **ROC-AUC:** Overall discrimination across classification thresholds.
* **Interpretability (Odds Ratios & p-values):** From Binomial Logistic Regression (`glm`), confirming statistically significant risk predictors across product account types (`p < 2e-16`).

## 3. Reusable R Validation Snippet (`tidymodels` + `yardstick`)
Run this template against your fitted workflow test predictions (`test_results`) to log holdout metrics without leaking SMOTE rows into evaluation:

```r
library(dplyr)
library(yardstick)

# 1. Confirm baseline class balance before modeling
raw_txns %>%
  count(fraud_flag) %>%
  mutate(pct = round(100 * n / sum(n), 2))

# 2. Evaluate untouched holdout predictions (columns: truth, .pred_class, .pred_fraud)
risk_metrics <- metric_set(roc_auc, pr_auc, recall, precision, f_meas)
risk_metrics(test_results, truth = fraud_flag, .pred_fraud, estimate = .pred_class)

# 3. Inspect confusion matrix counts for analyst queue sizing
conf_mat(test_results, truth = fraud_flag, estimate = .pred_class)
```

## 4. Operational Acceptance Thresholds Before Handoff
* **Retention Output (Branch / Relationship Teams):** Every one of the **79,916** customers maps cleanly to a **15-point RFM score** and one of **4 K-Means clusters**, with top-tier "Champions" separated from dormant accounts.
* **Fraud Queue (Risk Operations):** Threshold selection balances Recall against daily analyst review capacity; flagged transactions route to human review rather than automatic account blocks.
