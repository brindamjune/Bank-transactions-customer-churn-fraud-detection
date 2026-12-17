# Bank Transaction Churn Prediction & Risk Analytics

End-to-end **Business & Data Analyst** case study analyzing **550,000 retail banking transactions (2019–2024)** across **79,916 unique customer profiles** using R (`tidyverse`, `tidymodels`, `themis`). Combines formal Business Analysis deliverables (BRD, Agile user stories, As-Is/To-Be Mermaid workflows, data dictionary, and validation gates) with RFM value scoring, K-Means clustering, and imbalance-aware risk modeling.

## Repository Map

| Folder / File | Purpose |
| :--- | :--- |
| `01_business_analysis/BRD_churn_and_fraud.md` | Business problem, scope, stakeholders, and functional/non-functional requirements |
| `01_business_analysis/user_stories.md` | Agile user stories and Given/When/Then acceptance criteria |
| `02_process_flows/churn_fraud_workflow.md` | As-Is and To-Be Mermaid workflow diagrams and team handoff rules |
| `03_data/data_dictionary.md` | Source schema, derived RFM/cluster fields, and pre-modeling quality checklist |
| `04_validation/validation_and_model_evaluation.md` | Reconciliation gates (`DQ-01`–`DQ-05`) and `yardstick` evaluation protocol |
| `05_visuals/` | Exported notebook charts and diagnostic takeaways |
| `bank-transactions-customer-churn-fraud-detection.ipynb` | Full R analysis and modeling notebook |

## Key Analytical Highlights
- **Data Volume & Grain:** Cleaned **550,000** transactions (`2019–2024`) and aggregated customer metrics across **79,916** unique profiles.
- **Customer Value & Segmentation:** Built a **15-point RFM score** (`Recency`, `Frequency`, `Monetary`) separating `Champion` clients from `At Risk` and dormant accounts, paired with **4-cluster K-Means** segmentation on scaled spending features.
- **Class Imbalance Handling:** Addressed a **0.89%** baseline fraud rate using `themis::step_smote` inside a `tidymodels` recipe comparing **Random Forest (`ranger`)** and **Binomial Logistic Regression (`glm`)**.
- **Diagnostic Honesty (`05_visuals/`):** Documented that standalone `account_type` odds ratios cross `1.0`, `credit_score` quartiles match across `At Risk` and `Champion` (median ~`600`), and predicted probabilities cluster tightly around `0.76`–`0.785`—motivating rule-based RFM tiering alongside stronger behavioral features.

## How to Run Locally:
1. Clone this repository:
   ```bash
   git clone https://github.com/brindamjune/Bank-transactions-customer-churn-fraud-detection.git
   cd Bank-transactions-customer-churn-fraud-detection
   ```
2. Download `indian_banking_transactions.csv` from Kaggle (`brindamjune/indian-banking-transactions-2019-to-2024`) using Python (`kagglehub`), then place it in your local input folder:
   ```python
   import kagglehub

   path = kagglehub.dataset_download("brindamjune/indian-banking-transactions-2019-to-2024")
   print("Path to dataset files:", path)
   ```
3. Install `tidyverse`, `readxl`, `lubridate`, `tidymodels`, `themis`, `ranger`, and `yardstick` in R, update the CSV path if needed, and run `bank-transactions-customer-churn-fraud-detection.ipynb`.

