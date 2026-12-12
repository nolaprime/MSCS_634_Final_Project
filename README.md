# MSCS 634 – Final Project: Customer Churn and Tenure Analysis

**Author:** Noel Erkie
**Course:** MSCS 634 – Big Data and Data Mining

This repository holds the final project: a full data mining study of the IBM Telco Customer Churn dataset, covering
cleaning, exploratory analysis, feature engineering, regression, classification, clustering, association rule mining,
and an ethics and fairness review.

## Repository Contents

| File / Folder | Description |
| --- | --- |
| `MSCS634_Final_Project.ipynb` | Consolidated notebook: all code from the four deliverables, with comments and visualizations |
| `MSCS634_Final_Project_Report.docx` / `.pdf` | Comprehensive written report (title page, introduction, data preparation, modeling, evaluation, insights, ethics, recommendations, references) |
| `data/Telco-Customer-Churn.csv` | Original IBM dataset |
| `data/telco_churn_cleaned.csv` | Cleaned dataset (created by Part 1 of the notebook) |
| `figures/` | All charts exported by the notebook |

## Dataset

**IBM Telco Customer Churn** ([IBM GitHub](https://github.com/IBM/telco-customer-churn-on-icp4d), also on
[Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)): **7,043 customers** of a fictional
California telecom company, with **21 attributes** covering demographics, account details (tenure, contract, billing,
charges), nine service subscriptions, and **Churn** (26.5% of customers left in the last month).

It was chosen because it mixes numeric and categorical data, contains real data quality problems, supports every
technique in the course, and addresses a high-value business problem.

## Project Steps

1. **Cleaning and EDA (Deliverable 1).** Found 11 hidden missing `TotalCharges` values (blank text, all brand-new
   customers) and imputed 0; converted `TotalCharges` to numeric; standardized inconsistent Yes/No labels; checked
   duplicates and outliers. Explored churn drivers.
2. **Feature engineering and regression (Deliverable 2).** Changed the target from `TotalCharges` (trivially
   R² = 0.999, since it is tenure × monthly charges) to **tenure**. Removed leaking columns. Engineered 9 features and
   compared 5 regression models with 5-fold cross-validation.
3. **Classification, clustering, and association rules (Deliverable 3).** Predicted churn with 4 classifiers and tuned
   a decision tree with GridSearchCV; segmented customers with K-Means; mined rules with FP-Growth.
4. **Ethics and final report (Deliverable 4).** Privacy review, a fairness analysis by gender and senior status, a
   test of "fairness through unawareness," and data bias limitations.

## Major Findings

| Analysis | Result |
| --- | --- |
| **EDA** | Churn: 43% month-to-month vs. 3% two-year; 42% fiber optic; 45% electronic check; 47% in the first year |
| **Regression (tenure)** | Lasso with interactions: CV R² 0.635, RMSE 14.7 months. All 5 models within 0.006 R²; contract length dominates |
| **Classification (churn)** | Tuned decision tree: **ROC-AUC 0.84, F1 0.63, recall 80%**, up from 0.65 / 0.49 for the default tree |
| **Clustering** | 4 segments. **New premium** (new, fiber, month-to-month): **47% churn, 61% of all churners** |
| **Association rules** | Fiber + paperless + first year ⇒ churn (72%, lift 2.7); DSL + tech support + two-year ⇒ stay (98%) |
| **Fairness** | Equal error rates by gender. Seniors over-flagged: false positive rate 0.45 vs. 0.25, unchanged even when age and gender are removed (proxy variables) |

![Customer segments](figures/clusters.png)
![Fairness by group](figures/fairness_by_group.png)

**Key insight:** four independent techniques (EDA, the decision tree, clustering, and association rules) all point to
the same high-risk group: **new, month-to-month, fiber-optic customers**.

## Recommendations

1. Use the tuned decision tree as a monthly churn early-warning system (catches about 80% of churners).
2. Focus retention offers on the New premium segment: contract-upgrade discounts and free tech-support trials.
3. Strengthen onboarding during the first 12 months, especially for fiber customers.
4. Encourage automatic payment, and bundle streaming services.
5. Use churn flags only for beneficial actions, monitor error rates by group, and A/B test offers before rollout.

## How to Run

```bash
pip install pandas numpy matplotlib seaborn scikit-learn mlxtend jupyter
jupyter notebook MSCS634_Final_Project.ipynb
```

Run all cells from top to bottom; the full notebook takes about 2–3 minutes. Tested with pandas 2.2 / scikit-learn 1.5 /
mlxtend 0.23 and pandas 3.0 / scikit-learn 1.9 / mlxtend 0.25.
