# 📊 Data Analysis Projects

## 1. Flight Price Prediction
**File:** `flight_booking.ipynb`

Analyzes flight pricing trends and builds features for a price prediction model.

- **Dataset:** `Flight_Booking.csv` → [Kaggle](https://www.kaggle.com/datasets/shubhambathwal/flight-price-prediction)
- **EDA:** Line plots (airline vs price, days-left vs price), bar plots (class vs price), count plots per feature
- **Preprocessing:** Label encoding for all categorical columns
- **Feature Engineering:** Correlation heatmap, VIF (Variance Inflation Factor) for multicollinearity detection

---

## 2. Census Income Classification
**File:** `census_income.ipynb`

Classifies whether a person earns >50K/year using the UCI Adult Census dataset.

- **Data Source:** [UCI ML Repository](https://archive.ics.uci.edu/ml/datasets/adult) (loaded via URL)
- **Preprocessing:** Dropped nulls, Label encoding for all categoricals, StandardScaler
- **EDA:** Income distribution, age vs income boxplot, correlation heatmap
- **Models:** Logistic Regression · Decision Tree · Random Forest
- **Evaluation:** Accuracy, Classification Report, Confusion Matrix (heatmap)

---

## 3. Customer Churn Analysis
**File:** `customer_churn.ipynb`

Explores telecom customer churn data through targeted filtering and segmentation.

- **Dataset:** `customer_churn.csv` → [Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn)
- **Key Analyses:**
  - Senior male customers paying via electronic check
  - High-tenure or high-charge customers
  - 2-year contract + mailed check + churned customers
  - Random 333-record sample
  - Overall churn count distribution

---

## 4. Baby Name Trend Analysis
**File:** `baby_name_trends.ipynb`

Reads US SSA baby name data directly from a ZIP archive and visualizes naming trends.

- **Dataset:** US Baby Names ZIP → [Kaggle](https://www.kaggle.com/datasets/kaggle/us-baby-names)
- **Analysis:** Gender distribution bar chart, top 10 popular names for a given year
- **Skills:** `zipfile`, `BytesIO`, pandas groupby, matplotlib

---

## 5. House Pricing
**File:** `house_pricing.ipynb`

House price analysis notebook (EDA and modelling).
