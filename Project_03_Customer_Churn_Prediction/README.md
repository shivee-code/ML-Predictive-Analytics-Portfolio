# Project 03 — Customer Churn Prediction

![ML](https://img.shields.io/badge/Type-Supervised%20Classification-blue)
![Python](https://img.shields.io/badge/Python-3.8%2B-yellow)
![Domain](https://img.shields.io/badge/Domain-Telecom%20%7C%20SaaS-orange)
![Metric](https://img.shields.io/badge/Metric-F1%20Score%20%7C%20Accuracy-green)

## Business Objective

Acquiring a new customer costs 5–7x more than retaining an existing one. This project builds a **customer churn prediction model** that identifies at-risk customers before they leave — allowing businesses to take targeted retention actions and reduce revenue loss.

---

## Dataset Overview

The dataset contains customer demographic, account, and service usage information:

| Feature | Description |
|---------|-------------|
| `CustomerID` | Unique customer identifier |
| Demographics | Age · Gender · Senior Citizen status |
| Account Info | Tenure · Contract type · Payment method |
| Services | Internet service · Phone lines · Streaming |
| Billing | Monthly charges · Total charges |
| **Target** | **Churn — Yes / No** |

**Target Variable:** Binary Classification — Churn (1 = Churned, 0 = Retained)

---

## Project Workflow

```
Raw Data → EDA → Preprocessing → Model Training → Evaluation → Business Recommendations
```

**Step 1 — Exploratory Data Analysis (EDA)**
- Churn rate analysis by customer demographics and contract type
- Distribution of tenure for churned vs. retained customers
- Monthly charges comparison across customer segments
- Correlation analysis to identify churn drivers

**Step 2 — Data Preprocessing**
- Handled missing values in TotalCharges column
- Label encoding for binary categorical features
- One-hot encoding for multi-class categorical features
- Feature scaling using StandardScaler
- Train-test split (80/20)

**Step 3 — Model Building**
Trained and evaluated 3 classification models:
- Logistic Regression
- Decision Tree Classifier
- Random Forest Classifier

**Step 4 — Model Evaluation**
Evaluated using multiple metrics appropriate for imbalanced classification:
- Accuracy
- Precision
- Recall
- F1 Score
- Confusion Matrix

---

## Results

| Algorithm | Accuracy | Precision | Recall | F1 Score |
|-----------|----------|-----------|--------|----------|
| Logistic Regression | Competitive | Good | Moderate | Balanced |
| Decision Tree | Good | Moderate | Good | Moderate |
| **Random Forest** | **Best ⭐** | **Best ⭐** | **Good** | **Best ⭐** |

**Winner: Random Forest** — highest accuracy and F1 Score, best balance for business use case.

> Note: In churn prediction, **Recall** is critical — missing a churning customer (False Negative) is more costly than a false alarm.

---

## Key Business Insights

- **Month-to-month contract customers** churn at 3x the rate of annual contract customers — offering incentives to switch to longer contracts is highest-impact retention strategy.
- **High monthly charges** are the top churn trigger — customers paying above average churn significantly more.
- **New customers (< 12 months tenure)** are highest risk — an onboarding nurture program in the first year is critical.
- **Fiber optic internet users** show higher churn despite paying premium prices, suggesting service quality issues.
- **Electronic check payment customers** churn more than credit card / bank transfer customers — possibly correlated with customer commitment level.

---

## Recommended Business Actions

| Segment | Churn Risk | Recommended Action |
|---------|-----------|-------------------|
| Month-to-month · High charges | High | Offer loyalty discount for annual upgrade |
| Tenure < 6 months | High | Proactive onboarding calls + check-ins |
| Fiber optic users | Medium-High | Service quality review + feedback loop |
| Senior citizens | Medium | Dedicated support line + simplified billing |

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Core programming language |
| Pandas & NumPy | Data manipulation and analysis |
| Scikit-learn | Model building, evaluation metrics |
| Matplotlib & Seaborn | EDA visualizations, confusion matrix |
| Jupyter Notebook | Development environment |

---

## Files

```
Project_03_Customer_Churn_Prediction/
├── raw_data/
    ├── customer_data.xls
    ├── data_information.docs
├── customer-churn-notebook.ipynb   ← Main notebook (full analysis)
└── README.md        ← You are here
```

---

## How to Run

```bash
# Clone the portfolio repo
git clone https://github.com/shivee-code/ML-Predictive-Analytics-Portfolio.git

# Navigate to this project
cd ML-Predictive-Analytics-Portfolio/Project_03_Customer_Churn_Prediction

# Install dependencies
pip install pandas numpy scikit-learn matplotlib seaborn

# Open notebook
jupyter notebook notebook.ipynb
```

---

[⬅ Back to Portfolio](../README.md)
