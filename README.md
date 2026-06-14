# Customer Churn Prediction

## Project Overview

This project predicts customer churn for a telecom company using machine learning.

Customer churn means a customer stops using a company's service. Predicting churn is useful because companies can identify customers who are likely to leave and take action to retain them.

The goal of this project is to understand customer churn patterns through exploratory data analysis and build machine learning models to predict whether a customer will churn.

## Dataset

The dataset used is the Telco Customer Churn dataset.

Each row represents one customer. The dataset contains customer information such as:

- Demographic details
- Contract type
- Tenure
- Internet service type
- Payment method
- Monthly charges
- Total charges
- Churn status

The target variable is:

- `Churn`
  - `Yes`: customer churned
  - `No`: customer did not churn

## Project Steps

The project follows these steps:

1. Data loading
2. Basic data understanding
3. Data cleaning
4. Exploratory data analysis
5. Data preprocessing
6. Train-test split
7. Baseline model
8. Logistic Regression
9. Decision Tree
10. Tuned Decision Tree
11. Random Forest
12. Model comparison
13. Feature importance analysis
14. ROC-AUC evaluation
15. Threshold tuning
16. Final business recommendations

## Data Cleaning

The `TotalCharges` column was originally stored as text. It was converted into a numerical column.

During conversion, 11 missing values appeared. These rows had `tenure = 0`, meaning the customers were new. Therefore, the missing `TotalCharges` values were filled with 0.

## Exploratory Data Analysis Insights

The EDA showed the following patterns:

- Customers with month-to-month contracts have a higher churn rate.
- Customers with lower tenure are more likely to churn.
- Customers using electronic check have the highest churn rate among payment methods.
- Fiber optic internet customers show higher churn compared to other internet service groups.
- Customers without online security, tech support, online backup, or device protection have higher churn rates.
- Senior citizens have a higher churn rate compared to non-senior citizens.
- Customers without partners or dependents are more likely to churn.
- Monthly charges are associated with churn, but the relationship is not perfectly linear.

## Models Trained

The following models were trained and compared:

| Model | Accuracy | Churn Precision | Churn Recall | Churn F1-score |
|---|---:|---:|---:|---:|
| Dummy Classifier | 0.7346 | 0.00 | 0.00 | 0.00 |
| Logistic Regression | 0.8070 | 0.66 | 0.57 | 0.61 |
| Default Decision Tree | 0.7260 | 0.48 | 0.48 | 0.48 |
| Tuned Decision Tree | 0.7956 | 0.63 | 0.55 | 0.59 |
| Random Forest | 0.8055 | 0.68 | 0.51 | 0.58 |

## Best Model

Logistic Regression performed the best overall.

It achieved:

- Accuracy: 80.7%
- Churn precision: 0.66
- Churn recall: 0.57
- Churn F1-score: 0.61
- ROC-AUC: 0.84

The Dummy Classifier showed why accuracy alone can be misleading. It achieved 73.46% accuracy but failed to identify any churn customers.

## Threshold Tuning

The default Logistic Regression threshold is 0.50.

Different thresholds were tested:

| Threshold | Accuracy | Churn Precision | Churn Recall | Churn F1-score |
|---|---:|---:|---:|---:|
| 0.50 | 0.81 | 0.66 | 0.57 | 0.61 |
| 0.40 | 0.78 | 0.57 | 0.67 | 0.61 |
| 0.30 | 0.75 | 0.52 | 0.75 | 0.62 |

Lowering the threshold improved churn recall. At threshold 0.30, the model identified around 75% of actual churn customers.

This may be useful if the business wants to prioritize identifying more at-risk customers, even if it leads to more false positives.

## Feature Importance

The Logistic Regression model showed that important features include:

- Tenure
- Monthly charges
- Fiber optic internet service
- Contract type
- Total charges
- Payment method
- Online security
- Tech support
- Dependents

Longer tenure and longer contracts were associated with lower churn. Fiber optic service, electronic check payment, and some service-related features were associated with higher churn.

## Business Recommendations

Based on the analysis, the company can:

1. Target month-to-month customers with loyalty offers.
2. Focus on new customers with low tenure.
3. Encourage customers to move to longer-term contracts.
4. Investigate why fiber optic customers have higher churn.
5. Provide better support or offers to customers without online security or tech support.
6. Monitor customers using electronic check payment.
7. Use the model to assign churn-risk scores and prioritize retention campaigns.

## Limitations

- The model identifies patterns but does not prove causation.
- Some features are correlated, such as tenure, MonthlyCharges, and TotalCharges.
- The dataset is imbalanced, so accuracy alone is not enough for evaluation.
- The model should be tested on newer real-world data before production use.

## Future Work

Possible improvements include:

- Trying Gradient Boosting or XGBoost.
- Performing hyperparameter tuning.
- Handling class imbalance using class weights or resampling.
- Building a dashboard for churn-risk monitoring.
- Deploying the model as a simple web application.