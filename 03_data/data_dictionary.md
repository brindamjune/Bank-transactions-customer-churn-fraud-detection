# Data Dictionary & Data Quality Rules
**Source Dataset:** `indian_banking_transactions.csv` (Kaggle Dataset Hub)  
**Coverage:** 550,000 retail banking transactions (2019–2024) | 79,916 unique customer profiles  
**Primary Notebook:** `bank-transactions-customer-churn-fraud-detection.ipynb`

## 1. Source Transaction Fields (`indian_banking_transactions.csv`)

| Field Concept | R Type | Grain | Business Definition & Validation Rule |
| :--- | :--- | :--- | :--- |
| Client / Customer ID | `character` | Transaction | Unique customer identifier grouping into 79,916 distinct profiles; non-null |
| Transaction Timestamp / Date | `POSIXct` / `Date` | Transaction | Parsed with `lubridate`; valid range `2019-01-01` to `2024-12-31` |
| Transaction Hour | `integer` | Transaction | Hour of day (`0`–`23`) extracted to inspect off-hours activity |
| Transaction Amount | `numeric` | Transaction | Transaction monetary value; must be numeric and `> 0` for standard debits/credits |
| Transaction Mode | `factor` | Transaction | Payment/channel mode; standardized casing with no trailing spaces |
| Account Type | `factor` | Account / Txn | Retail product account category; key risk predictor (`p < 2e-16` in logistic regression) |
| Credit Profile / Score | `numeric` | Customer | Customer credit indicator; checked for out-of-range values and missingness |
| Loan Status Flag | `factor` / `integer` | Customer | Indicates active/historical loan status; standardized binary or factor levels |
| State | `factor` | Customer / Txn | Indian state used to aggregate regional transaction volume concentrations |
| Fraud Flag (Target) | `factor` | Transaction | Binary outcome; baseline positive rate is **0.89%** flagged as fraud |

## 2. Engineered Customer & Modeling Features

| Derived Field | R Type | Grain | Calculation & Business Rule |
| :--- | :--- | :--- | :--- |
| `Recency` | `numeric` | Customer (79,916) | Days elapsed between snapshot reference date and customer's latest transaction |
| `Frequency` | `integer` | Customer (79,916) | Total count of valid transactions per unique client ID across 2019–2024 |
| `Monetary` | `numeric` | Customer (79,916) | Cumulative transaction value per unique client ID |
| `RFM_Score` | `integer` | Customer (79,916) | Standardized **15-point** composite score (1–5 scale per R, F, M summed) separating "Champions" from dormant clients |
| `KMeans_Cluster` | `factor` | Customer (79,916) | Assigned segment (`1`–`4`) from K-Means run on scaled spending behavior variables |

## 3. Pre-Modeling Data Quality Checklist
- [ ] **Row & Entity Reconciliation:** Confirm 550,000 transaction rows aggregate cleanly into 79,916 unique client IDs with no blank keys.
- [ ] **Date & Hour Bounds:** Verify `lubridate` parsing yields zero unexpected `NA` timestamps and all dates fall within `2019–2024` (`hour` in `0..23`).
- [ ] **Category Hygiene:** Confirm account types, transaction modes, loan status flags, and Indian state labels have consistent spelling and factor levels.
- [ ] **Target Skew Check:** Verify baseline fraud rate matches **0.89%** prior to splitting.
- [ ] **Leakage Guardrail:** Fit numeric scaling and `themis::step_smote` strictly inside the `tidymodels` recipe on training folds only—never on the holdout test split.
