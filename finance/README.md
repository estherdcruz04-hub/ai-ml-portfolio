# 💳 Finance Projects

## 1. Credit Card Fraud Detection
**File:** `credit_card_fraud.ipynb`

Detects fraudulent transactions from a highly imbalanced dataset (~0.17% fraud).

- **Dataset:** `creditcard.csv` → [Download from Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud)
- **Preprocessing:** Normalized `Amount` with StandardScaler, dropped `Time`
- **Models:** Decision Tree · Random Forest
- **Evaluation:** Accuracy, Classification Report (precision/recall focus on fraud class)
- **Visualization:** Bar chart of genuine vs fraudulent transaction counts

---

## 2. Restaurant Revenue Prediction
**File:** `revenue_prediction.ipynb`

Predicts restaurant revenue using linear regression with categorical encoding.

- **Dataset:** `restaurant_data.csv` (local)
- **Preprocessing:** Label encoding (`Franchise`), one-hot encoding (`Category`), StandardScaler
- **Model:** Linear Regression
- **Metrics:** RMSE, R² Score
- **Visualization:** Actual vs Predicted Revenue scatter plot
