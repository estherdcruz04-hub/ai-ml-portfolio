# 🤖 AI & ML Project Portfolio

A collection of end-to-end Machine Learning, Deep Learning, and Data Science projects covering healthcare, finance, computer vision, NLP, and more — built using Python, scikit-learn, TensorFlow/Keras, and OpenCV.

> **Author:** Esther  
> **Certification:** Intellipaat AI & ML  
> **Tech Stack:** Python · scikit-learn · TensorFlow · Keras · Pandas · NumPy · Matplotlib · Seaborn · OpenCV · BeautifulSoup

---

## 📁 Repository Structure

```
ai-ml-portfolio/
│
├── 🏥 healthcare/
│   ├── heart_disease.ipynb            # Logistic Regression, Decision Tree, Random Forest
│   └── diabetes_prediction.ipynb      # Random Forest Classifier
│
├── 💳 finance/
│   ├── credit_card_fraud.ipynb        # Fraud detection with Decision Tree & Random Forest
│   └── revenue_prediction.ipynb       # Linear Regression on restaurant data
│
├── 👁️ computer_vision/
│   ├── image_classification.ipynb     # Cats vs Dogs – sklearn classifiers + GridSearchCV
│   ├── transfer_learning_vgg16.ipynb  # VGG16 fine-tuning (TensorFlow/Keras)
│   └── face_recognition.ipynb         # Haar Cascade face detection (OpenCV)
│
├── 🎬 nlp_and_recommendations/
│   └── movie_recommendation.ipynb     # Collaborative filtering with Pearson correlation
│
├── 📊 data_analysis/
│   ├── flight_booking.ipynb           # EDA, Label Encoding, VIF analysis
│   ├── census_income.ipynb            # Income classification – UCI Adult dataset
│   ├── customer_churn.ipynb           # Telecom churn EDA & data manipulation
│   ├── baby_name_trends.ipynb         # US baby name trend analysis from ZIP
│   └── house_pricing.ipynb            # House price analysis
│
├── 🧠 deep_learning/
│   └── fashion_mnist_ann.ipynb        # ANN on Fashion MNIST + TensorBoard
│
├── 🌐 web_scraping/
│   └── web_scraping.ipynb             # Wikipedia table scraping with BeautifulSoup
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## 🗂️ Projects Overview

### 🏥 Healthcare

| Project | Algorithm | Accuracy |
|---------|-----------|----------|
| [Heart Disease Classification](./healthcare/heart_disease.ipynb) | Logistic Regression, Decision Tree, Random Forest | — |
| [Diabetes Prediction](./healthcare/diabetes_prediction.ipynb) | Random Forest | 75% |

### 💳 Finance

| Project | Algorithm | Key Metric |
|---------|-----------|------------|
| [Credit Card Fraud Detection](./finance/credit_card_fraud.ipynb) | Decision Tree, Random Forest | Precision/Recall on imbalanced data |
| [Restaurant Revenue Prediction](./finance/revenue_prediction.ipynb) | Linear Regression | RMSE, R² Score |

### 👁️ Computer Vision

| Project | Algorithm | Notes |
|---------|-----------|-------|
| [Image Classification – Cats vs Dogs](./computer_vision/image_classification.ipynb) | LR, DT, RF + GridSearchCV | Pixel-level features, 15×15 resize |
| [Transfer Learning – VGG16](./computer_vision/transfer_learning_vgg16.ipynb) | VGG16 (frozen) + custom FC head | TensorFlow/Keras |
| [Face Recognition](./computer_vision/face_recognition.ipynb) | Haar Cascade | OpenCV, real-time bounding boxes |

### 🎬 Recommendations

| Project | Method | Dataset |
|---------|--------|---------|
| [Movie Recommendation System](./nlp_and_recommendations/movie_recommendation.ipynb) | Pearson Correlation (Collaborative Filtering) | MovieLens |

### 📊 Data Analysis

| Project | Focus | Dataset |
|---------|-------|---------|
| [Flight Price Prediction](./data_analysis/flight_booking.ipynb) | EDA, VIF, Label Encoding | Kaggle Flight Booking |
| [Census Income Classification](./data_analysis/census_income.ipynb) | LR, DT, RF | UCI Adult Census |
| [Customer Churn Analysis](./data_analysis/customer_churn.ipynb) | Pandas filtering & segmentation | Telecom Churn |
| [Baby Name Trend Analysis](./data_analysis/baby_name_trends.ipynb) | ZIP parsing, bar charts | US SSA Baby Names |
| [House Pricing](./data_analysis/house_pricing.ipynb) | EDA | — |

### 🧠 Deep Learning

| Project | Architecture | Framework |
|---------|-------------|-----------|
| [Fashion MNIST – ANN](./deep_learning/fashion_mnist_ann.ipynb) | Dense (256→128→64→10) + TensorBoard | TensorFlow / Keras |

### 🌐 Web Scraping

| Project | Libraries | Source |
|---------|-----------|--------|
| [Asian Countries by Area](./web_scraping/web_scraping.ipynb) | BeautifulSoup, Requests, lxml | Wikipedia |

---

## 🛠️ Tech Stack

```
Language        Python 3.12
ML              scikit-learn (LogisticRegression, DecisionTree, RandomForest, GridSearchCV)
Deep Learning   TensorFlow, Keras (Sequential, VGG16 Transfer Learning)
Computer Vision OpenCV, scikit-image
Data            Pandas, NumPy
Visualization   Matplotlib, Seaborn
Scraping        BeautifulSoup4, Requests, lxml
Stats           statsmodels (VIF)
```

---

## 🚀 Getting Started

```bash
# 1. Clone the repo
git clone https://github.com/YOUR_USERNAME/ai-ml-portfolio.git
cd ai-ml-portfolio

# 2. Install dependencies
pip install -r requirements.txt

# 3. Launch Jupyter
jupyter notebook
```

> ⚠️ **Datasets:** Projects that use local CSV files require you to download the dataset separately and update the file path in the notebook. Links are in the table below.

---

## 📦 Datasets

| Dataset | Download |
|---------|----------|
| Pima Indians Diabetes | [Kaggle](https://www.kaggle.com/datasets/uciml/pima-indians-diabetes-database) |
| Credit Card Fraud | [Kaggle](https://www.kaggle.com/datasets/mlg-ulb/creditcardfraud) |
| UCI Heart Disease | [UCI ML Repo](https://archive.ics.uci.edu/ml/datasets/heart+disease) |
| UCI Adult Census | [UCI ML Repo](https://archive.ics.uci.edu/ml/datasets/adult) |
| MovieLens (movies + ratings) | [GroupLens](https://grouplens.org/datasets/movielens/) |
| Flight Booking | [Kaggle](https://www.kaggle.com/datasets/shubhambathwal/flight-price-prediction) |
| Fashion MNIST | Built-in via `tf.keras.datasets.fashion_mnist` |
| Cats vs Dogs | [Kaggle](https://www.kaggle.com/c/dogs-vs-cats) |
| US Baby Names | [Kaggle](https://www.kaggle.com/datasets/kaggle/us-baby-names) |
| Restaurant Revenue | Local CSV (`restaurant_data.csv`) |
| Telecom Customer Churn | [Kaggle](https://www.kaggle.com/datasets/blastchar/telco-customer-churn) |

---

## 📄 License

This repository is for educational and portfolio purposes only.
