# As-Is vs. To-Be Process Workflows
**Project:** Bank Transaction Churn Prediction, RFM Segmentation & Fraud Risk Analytics  
**Author:** Brinda Marimuthu  
**Scope:** 550,000 retail banking transactions (2019–2024) | 79,916 unique customer profiles

## 1. As-Is Process (Manual & Reactive Review)
Without customer-level value scoring or class-imbalance handling, high-value attrition goes unnoticed until balances leave, and the **0.89%** fraud class blends into routine transaction volume.

```mermaid
flowchart LR
    A[550,000 Raw Retail Transactions<br/>2019-2024] --> B[Ad-Hoc Spreadsheet Exports<br/>by Branch / Period]
    B --> C{Manual Spot Check<br/>No RFM or SMOTE}
    C -->|Missed 0.89% Skew| D[Fraud Spotted After<br/>Customer Dispute]
    C -->|No Value Tiering| E[Churn Spotted After<br/>Account Becomes Dormant]
```

## 2. To-Be Process (Analytics-Driven Retention & Fraud Triage)
The R pipeline separates **customer value & retention** (branch/relationship teams) from **fraud risk triage** (risk operations) while keeping scaling and `themis::step_smote` strictly inside training splits.

```mermaid
flowchart TD
    A[Ingest & Clean indian_banking_transactions.csv<br/>550,000 rows | tidyverse + lubridate] --> B[Data Quality Gates<br/>Keys, 2019-2024 Dates, Hours 0-23, Factor Levels]

    B --> C[Customer Aggregation<br/>79,916 Unique Client IDs]
    C --> D[15-Point RFM Scoring &<br/>4-Cluster K-Means Segmentation]
    D --> E{Champions / High-Value<br/>Declining Activity?}
    E -->|Yes| F[Branch & Relationship Team<br/>Proactive Retention Outreach]
    E -->|No| G[Standard Account Servicing]

    B --> H[Train / Test Split<br/>tidymodels rsample]
    H --> I[Training Recipe Only:<br/>Scaling + themis::step_smote on 0.89% Fraud]
    I --> J[Compare ranger Random Forest &<br/>glm Binomial Logistic Regression]
    J --> K{Flagged Risk / Significant<br/>Account-Type Driver p < 2e-16?}
    K -->|Yes| L[Fraud & Risk Ops Manual Review Queue]
    K -->|No| M[Log Score & Monitor Next Batch]
```

## 3. Handoff Rules Between Teams
* **Retention Queue (Branch / Relationship Teams):** Receives customers ranked by the **15-point RFM score** and **4 K-Means clusters**, prioritizing top-tier "Champions" showing longer gaps since their last transaction.
* **Fraud Review Queue (Risk Operations):** Receives flagged transactions and account-type driver summaries (`p < 2e-16`) for human verification—no account is blocked automatically by this analytical pipeline.
* **Model Governance (Analytics Lead):** Verifies that `step_smote` never touches the holdout test split so evaluation metrics reflect the true **0.89%** baseline rate.
