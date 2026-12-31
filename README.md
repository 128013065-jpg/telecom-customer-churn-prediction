# Telecom Customer Churn Prediction

## Problem
Predict which telecom customers are likely to leave, and find the main factors.

## Dataset
UCI Iranian Churn: https://archive.ics.uci.edu/dataset/563/iranian+churn+dataset
File used: `Customer Churn.csv` (3,150 records).

## How to run
Open `Telecom_Churn_Final.ipynb` in Google Colab, choose Runtime > Run all, and upload the CSV when asked.
Section 15 shows how to predict for a new customer.

## Preprocessing
- No missing values. Duplicates kept (no customer ID); identical records stay on the same side of the split
- `Age_Group` dropped (repeats `Age`); `Status` dropped (possible leakage); outliers kept
- Added average call length and call failure rate
- Stratified, group-aware train-test split

## Models
Logistic Regression, KNN, Decision Tree, Random Forest and Gradient Boosting, compared with 5-fold cross-validation. Gradient Boosting was selected by F1; the cut-off was chosen on training data.

## Test results
| Precision | Recall | F1 | ROC-AUC | PR-AUC |
|---|---|---|---|---|
| 0.87 | 0.92 | 0.89 | 0.98 | 0.94 |

## Conclusions
Frequency of use, seconds of use and subscription length were the most important features. Churners use the service less and complain more. Suggested actions: resolve complaints quickly and contact low-usage customers.

## Limitations
One company's data; timing of `Customer_Value` is not fully clear; drift is simulated.
