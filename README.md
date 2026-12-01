# Telecom Customer Churn Prediction

Predicts which telecom customers are likely to leave, to support retention work.

## Data
`Churn.xls` (read as CSV): 7,043 customers, 21 columns. Rows with a missing `TotalCharges` are removed.

## Steps
1. Data cleaning and type conversion.
2. Exploratory analysis: contract type, tenure, charges and services against churn.
3. Dummy encoding and min-max scaling.
4. Stratified 70/30 train/test split.
5. Logistic regression (class weight 3 for churners) and a decision tree (depth 3).

## Test results (2,110 customers)
| Model | Accuracy | Recall (churn) | Precision (churn) |
|---|---|---|---|
| Logistic regression | 0.73 | 0.80 | 0.49 |
| Decision tree | 0.76 | 0.61 | 0.53 |

Logistic regression finds more of the customers who churn, at the cost of more false alarms.

## Findings
Month-to-month contracts and no online security or tech support go with more churn. Longer tenure and two-year contracts go with less.

## Known limitation
The scaler is fitted before the train/test split. It should be fitted on the training data only.

## Run
Open `Churn_Prediction.ipynb` in Google Colab and upload `Churn.xls`.
