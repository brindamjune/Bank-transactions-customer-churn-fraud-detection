# Business Requirements Document (BRD)
**Project:** Bank Transaction Churn Prediction, RFM Segmentation & Fraud Risk Analytics  
**Author:** Brinda Marimuthu  
**Source Notebook:** `bank-transactions-customer-churn-fraud-detection.ipynb`  
**Dataset Scope:** 550,000 retail banking transactions (2019–2024) across 79,916 unique customer profiles (`indian_banking_transactions.csv`)

## 1. Business Problem & Objective
Retail banking teams manage high daily transaction volumes where two costly risks are hard to spot manually:
1. **Customer Attrition:** High-value deposit and product holders quietly reduce activity before closing accounts.
2. **Rare-Event Fraud Skew:** Only **0.89%** of historical transactions are flagged as fraud, causing naive models and manual reviews to miss suspicious cases.

**Objective:** Build a repeatable R analytics pipeline that scores customer value (15-point RFM), groups clients into 4 actionable behavioral clusters, balances the 0.89% fraud skew with SMOTE, and evaluates interpretable risk models so operations and retention teams can prioritize outreach.

## 2. Scope
* **In Scope:** Cleaning 550,000 transaction records (2019–2024); customer-level RFM aggregation (79,916 profiles); 4-cluster K-Means segmentation; regional volume aggregation across Indian states; SMOTE class balancing; Random Forest (`ranger`) and Binomial Logistic Regression (`glm`) evaluation inside `tidymodels`.
* **Out of Scope:** Real-time card authorization blocking, automated customer SMS/email sending, and commercial credit underwriting.

## 3. Stakeholders & End Users
* **Branch & Relationship Teams:** Prioritize retention outreach for top-tier "Champions" showing declining recency or frequency.
* **Fraud & Risk Operations Analysts:** Review model risk drivers and account-type patterns behind the 0.89% flagged fraud population.
* **Analytics / BI Lead:** Maintains R scripts (`tidyverse`, `tidymodels`, `themis`), data validation rules, and model monitoring.

## 4. Business & Functional Requirements
* **BR-01 (Transaction Ingestion & Cleaning):** Load and standardize 550,000 retail transaction records (2019–2024) using `tidyverse`, `readxl`, and `lubridate`, parsing transaction timestamps, hours, credit profiles, loan status flags, account types, and transaction modes.
* **BR-02 (15-Point RFM Value Scoring):** Aggregate transactions by unique client ID across all **79,916** customers to calculate Recency, Frequency, and Monetary scores mapped to a standardized **15-point RFM scale** separating top-tier "Champions" from dormant accounts.
* **BR-03 (Behavioral Segmentation):** Scale customer spending variables and execute **K-Means clustering** to assign every customer into **4 targetable client archetypes**.
* **BR-04 (Regional Spending View):** Aggregate transaction volumes across Indian states to highlight geographic spending concentrations for regional planning.
* **BR-05 (Class Imbalance Handling):** Apply Synthetic Minority Over-sampling (`themis::step_smote`) on training splits only so the **0.89%** fraud class does not bias model predictions or leak into test data.
* **BR-06 (Model Comparison & Risk Drivers):** Train and compare **Random Forest (`ranger`)** and **Binomial Logistic Regression (`glm`)** inside `tidymodels`, reporting odds ratios and statistically significant account-type predictors (`p < 2e-16`).

## 5. Non-Functional Requirements
* **NFR-01 (Data Privacy):** Exclude customer names, phone numbers, and government IDs from repository files and charts.
* **NFR-02 (Reproducibility):** Fix random seeds prior to resampling, K-Means initialization, and SMOTE oversampling so reruns reproduce identical splits and clusters.
* **NFR-03 (Leakage Prevention):** Apply scaling and `step_smote` strictly inside the `tidymodels` recipe fitted on training folds—never on the holdout test set.
