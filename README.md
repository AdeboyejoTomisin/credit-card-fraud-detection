# credit-card-fraud-detection

## Problem
Identifying fraud from 284,807 transactions where only 0.17% are fraudulent.

## Approach
- Explored class imbalance and its effect on evaluation
- Compared Logistic Regression, Random Forest, XGBoost
- Applied SMOTE to improve fraud recall
- Evaluated using ROC-AUC, Precision, Recall, F1

## Results
| Model               | ROC-AUC | Recall (Fraud) |
|---------------------|---------|----------------|
| Logistic Regression | 0.972   | 0.92           |
| Random Forest       | 0.958   | 0.76           |
| XGBoost             | 0.965   | 0.85           |
| XGBoost + SMOTE     | 0.979   | 0.89           |

## Key Finding
The results suggest that XGBoost + SMOTE is the strongest overall model, as it achieves the highest ROC-AUC (0.979) while maintaining a high fraud recall (0.89). However, Logistic Regression achieves the highest fraud recall (0.92), which may be particularly important in fraud detection because missing a fraudulent transaction can be costly.
Therefore, the choice between the two models depends on the main objective: XGBoost + SMOTE is preferable for overall classification performance, while Logistic Regression is preferable if maximising fraud detection (recall) is the priority.

## Stack
Python · Pandas · Scikit-learn · XGBoost · imbalanced-learn

## Dataset
Download creditcard.csv from Kaggle and place it in the root of this folder before running the notebook.
https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud
