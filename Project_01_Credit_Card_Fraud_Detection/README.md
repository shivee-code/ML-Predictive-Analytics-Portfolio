# Project 01 — Credit Card Fraud Detection

![ML](https://img.shields.io/badge/Type-Supervised%20Classification-blue)
![Python](https://img.shields.io/badge/Python-3.8%2B-yellow)
![Algorithms](https://img.shields.io/badge/Algorithms-5-orange)
![Best Accuracy](https://img.shields.io/badge/Best%20Accuracy-79.71%25-green)

## Business Objective

Financial institutions lose billions annually to fraudulent transactions. The goal of this project is to build a **binary classification model** that accurately identifies whether a credit card transaction is **fraudulent (1) or legitimate (0)** — enabling real-time fraud prevention and reducing financial risk.

---

## Dataset Overview

| Feature | Description |
|---------|-------------|
| `TransactionID` | Unique identifier for each transaction |
| `TransactionAmount` | Transaction value in USD |
| `TransactionTime` | Hours since the first transaction |
| `MerchantCategory` | Retail · Online · Restaurant · Travel |
| `CustomerAge` | Age of customer (18–80) |
| `CustomerGender` | Male / Female |
| `CustomerIncome` | Annual income in USD (20,000–200,000) |
| `TransactionLocation` | Urban · Suburban · Rural |
| `PreviousFraudCount` | Fraud transactions in past 6 months (0–5) |
| `Fraud` | **Target Variable** — 1 = Fraud · 0 = Legitimate |

**Target Variable:** Binary Classification (0 / 1)

---

## Project Workflow

```
Raw Data → EDA → Data Preprocessing → Model Training → Evaluation → Hyperparameter Tuning → Best Model
```

**Step 1 — Exploratory Data Analysis (EDA)**
- Distribution analysis of transaction amounts and customer demographics
- Fraud rate analysis by merchant category, location, and income group
- Correlation heatmap to identify feature relationships

**Step 2 — Data Preprocessing**
- Label encoding for categorical features (MerchantCategory, Gender, Location)
- Feature scaling using StandardScaler
- Train-test split (80/20)

**Step 3 — Model Building**
Built and evaluated 5 classification algorithms:
- Logistic Regression
- K-Nearest Neighbors (KNN)
- Decision Tree
- Random Forest
- Support Vector Machine (SVM)

**Step 4 — Hyperparameter Tuning**
Applied GridSearchCV with cross-validation to optimize each model.

---

## Results

### Baseline Model Comparison

| Algorithm | Accuracy |
|-----------|----------|
| Logistic Regression | 75.33% |
| K-Nearest Neighbors | 75.00% |
| Decision Tree | 71.00% |
| Support Vector Machine | 77.00% |

### After Hyperparameter Optimization

| Algorithm | Best Parameters | Optimized Accuracy |
|-----------|----------------|-------------------|
| Logistic Regression | C=0.1, solver=lbfgs | 73.86% |
| K-Nearest Neighbors | n_neighbors=10, weights=distance | 75.00% |
| Decision Tree | max_depth=5, criterion=gini | 76.57% |
| **Random Forest** | **n_estimators=200, min_samples_leaf=2** | **79.71% ⭐** |
| Support Vector Machine | C=1, kernel=rbf, gamma=scale | 74.86% |

**Winner: Random Forest** with 79.71% optimized accuracy — best balance of precision and recall for fraud detection.

---

## Key Business Insights

- **Random Forest** outperformed all other algorithms after optimization — its ensemble nature handles class imbalance better.
- **Previous Fraud Count** is the strongest predictor of future fraudulent behavior.
- Transactions from **Online merchant category** showed higher fraud rates compared to physical stores.
- **SVM** performed well on baseline but did not improve significantly with tuning, suggesting the dataset boundary is not easily separable.

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Core programming language |
| Pandas & NumPy | Data manipulation and analysis |
| Scikit-learn | Model building, GridSearchCV, metrics |
| Matplotlib & Seaborn | EDA visualizations, confusion matrix |
| Jupyter Notebook | Development environment |

---

## Files

```
Project_01_Credit_Card_Fraud_Detection/
├── credit_card_fraud_detection_notebook.ipynb   ← Main notebook (full analysis)
└── README.md                              ← You are here
```

---

## How to Run

```bash
# Clone the portfolio repo
git clone https://github.com/shivee-code/ML-Predictive-Analytics-Portfolio.git

# Navigate to this project
cd ML-Predictive-Analytics-Portfolio/Project_01_Credit_Card_Fraud_Detection

# Install dependencies
pip install pandas numpy scikit-learn matplotlib seaborn

# Open notebook
jupyter notebook credit-card-fraud-detection-ML.ipynb
```

---

[⬅ Back to Portfolio](../README.md)
