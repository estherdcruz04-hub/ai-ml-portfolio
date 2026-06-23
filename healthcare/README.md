# 🏥 Healthcare Projects

## 1. Heart Disease Classification
**File:** `heart_disease.ipynb`

Predicts presence of heart disease using the UCI Cleveland dataset.

- **Data Source:** [UCI ML Repository](https://archive.ics.uci.edu/ml/datasets/heart+disease) (loaded directly via URL)
- **Preprocessing:** Replaced `?` with NaN, dropped nulls, binarized target (0 = no disease, 1 = disease)
- **EDA:** Correlation heatmap, class distribution, age vs disease boxplot
- **Models:** Logistic Regression · Decision Tree · Random Forest
- **Evaluation:** Confusion matrix, accuracy score, classification report

---

## 2. Diabetes Prediction
**File:** `diabetes_prediction.ipynb`

Classifies diabetic vs non-diabetic patients using the Pima Indians Diabetes dataset.

- **Dataset:** `diabetes.csv` → [Download from Kaggle](https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database)
- **Model:** Random Forest Classifier
- **Result:** **75% accuracy** on 30% test split
- **Evaluation:** Confusion matrix, accuracy score
