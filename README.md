# Project 2 - Group 59: Liquidity Stress Prediction

## Objective
Predict whether a customer will experience liquidity stress in the next 30 days (`liquidity_stress_next_30d`).

## Files
- `project-2.ipynb` - Full analysis, EDA, modelling and evaluation
- `submission.csv` - Final Kaggle submission (30,000 predictions)
- `cleaned_finance_train.csv` - Cleaned training data
- `cleaned_finance_test.csv` - Cleaned test data

## Data
- Train: 15% stressed (1), 85% not stressed (0)
- Target is imbalanced, so ROC AUC was used as the main metric.

## Models Tested
| Model | ROC AUC | F1 Score |
| --- | --- | --- |
| Logistic Regression | 0.7532 | 0.40 |
| Random Forest | **0.7855** | 0.20 |

## Final Model
**Random Forest** was chosen because it had the highest ROC AUC (0.7855).

Problem found: At the default 0.5 threshold, Random Forest predicted only 1.5% stressed, vs 15% in train.

Fix: Probability threshold was lowered to **0.20**, giving 18.9% stressed in the final submission, close to the 15% train rate.

## How to Run
1. Open `project-2.ipynb`
2. Run all cells in order
3. `submission.csv` will be generated in the same folder

## Group 59
Project 2 - Liquidity Stress Prediction
