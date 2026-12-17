# Agile User Stories & Acceptance Criteria
**Project:** Bank Transaction Churn Prediction, RFM Segmentation & Fraud Risk Analytics  
**Author:** Brinda Marimuthu  
**Related BRD:** `01_business_analysis/BRD_churn_and_fraud.md`

## US-01: 15-Point RFM Customer Value Scoring
**As a** Branch Relationship Specialist,  
**I want** every active client ID aggregated into Recency, Frequency, and Monetary scores on a 15-point scale,  
**So that** I can prioritize outreach for top-tier `Champion` clients before they become dormant.

**Acceptance Criteria:**
- **Given** the cleaned 2019–2024 transaction table (`550,000` rows), **When** customer aggregation runs, **Then** all `79,916` unique client IDs receive non-null `Recency`, `Frequency`, `Monetary`, and `RFM_Score` values.
- **Given** a client's composite score places them in the `Champion` tier, **When** the retention extract refreshes, **Then** the account is distinguishable from `At Risk` and dormant profiles.
- **Given** a transaction row has a missing client ID or invalid date outside `2019–2024`, **Then** it is logged in pre-modeling data quality checks rather than silently scored.

## US-02: Four-Cluster Behavioral Segmentation
**As a** Banking Operations Analyst,  
**I want** scaled customer spending variables grouped into 4 K-Means clusters,  
**So that** servicing and retention teams can tailor outreach by client archetype.

**Acceptance Criteria:**
- **Given** scaled spending features across `79,916` profiles and a fixed random seed, **When** K-Means runs with `k = 4`, **Then** every customer is assigned to exactly one cluster (`1`–`4`) and reruns produce identical assignments.

## US-03: Leak-Free SMOTE Handling for 0.89% Fraud Skew
**As a** Risk & Fraud Operations Analyst,  
**I want** `themis::step_smote` applied strictly inside the training recipe rather than on the holdout test split,  
**So that** model evaluation reflects the real `0.89%` fraud rate without data leakage.

**Acceptance Criteria:**
- **Given** a train/test split created via `rsample`, **When** the `tidymodels` workflow fits `ranger` (Random Forest) and `glm` (Binomial Logistic Regression), **Then** `step_smote` transforms training folds only and leaves the test set untouched.
- **Given** holdout predictions are generated, **When** evaluation runs, **Then** Recall, Precision, PR-AUC, ROC-AUC, and confusion matrix counts are reported alongside overall accuracy.

## US-04: Honest Diagnostic Reporting for Segment Drivers
**As a** Business Stakeholder,  
**I want** odds ratios, product distributions, predicted probability overlap, and credit score quartiles published in `05_visuals/`,  
**So that** retention teams do not rely on standalone fields that fail to separate `At Risk` from `Champion` accounts.

**Acceptance Criteria:**
- **Given** the logistic regression odds ratio plot and segment charts in `05_visuals/`, **When** a stakeholder reviews `account_type` and `credit_score`, **Then** overlapping distributions and confidence intervals crossing `1.0` are documented clearly without personal identifiers.
