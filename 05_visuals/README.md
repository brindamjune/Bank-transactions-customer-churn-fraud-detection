# Visual Outputs Gallery
**Source Notebook:** `bank-transactions-customer-churn-fraud-detection.ipynb`  
**Privacy Check:** Aggregated charts only; zero personal identifiers are included.

## 1. Key Drivers of "At Risk" Customer Status (Odds Ratios)
![Key Drivers of 'At Risk' Customer Status](01_at_risk_odds_ratios.png)
* **Business Takeaway:** Displays logistic regression odds ratios (`> 1` increases risk, `< 1` decreases risk) for `account_typeSalary`, `account_typeSavings`, `credit_score`, `account_typeNRI`, and `account_typeFixed Deposit`. Because every confidence interval crosses `1.0` (with `credit_score` tightly centered at `1.0`), none of these standalone fields strongly separates `At Risk` from `Champion` accounts on its own.

## 2. Account Type Distribution by Segment
![Account Type Distribution by Segment](02_account_type_by_segment.png)
* **Business Takeaway:** `At Risk` and `Champion` segments mirror the same product mix—led by `Savings` (~40%), `Current` (~25%), and `Salary` (~20%), with `NRI` (~8%) and `Fixed Deposit` (~7%) trailing—showing that product type alone cannot target retention outreach.

## 3. Predicted Probability of Being "At Risk" (At Risk vs. Champion)
![Probability of Being 'At Risk'](03_at_risk_predicted_probability.png)
* **Business Takeaway:** Predicted probability density clusters between `0.76` and `0.785` with heavy overlap across both segments, supporting rule-based RFM tiering while stronger behavioral features are explored.

## 4. Credit Score Comparison: Champions vs. At Risk
![Credit Score Comparison: Champions vs. At Risk](04_credit_score_by_segment.png)
* **Business Takeaway:** Both `At Risk` and `Champion` segments share virtually identical credit score quartiles (lower quartile ~450, median ~600, upper quartile ~750), confirming that credit score alone does not differentiate retention tiers.


