# ML Predictive Analytics Portfolio

![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Scikit--learn%20%7C%20XGBoost-blue)
![Python](https://img.shields.io/badge/Python-3.8%2B-yellow)
![Status](https://img.shields.io/badge/Status-Active-green)
![Projects](https://img.shields.io/badge/Projects-6-purple)

A curated collection of **end-to-end Machine Learning projects** covering Supervised and Unsupervised Learning techniques applied to real-world business problems — including Fraud Detection, Customer Churn, Price Prediction, and Customer Segmentation.

---

## About This Portfolio

This portfolio demonstrates practical skills in building, evaluating, and optimizing Machine Learning models using Python. Each project follows a complete data science lifecycle — from exploratory data analysis and data preprocessing to model training, hyperparameter tuning, and business insight extraction.

**Target Roles:** Data Analyst · Data Scientist · Machine Learning Engineer · Business Intelligence Analyst

---

## Projects Overview

| # | Project | Domain | ML Type | Key Algorithms | Best Result |
|---|---------|--------|---------|---------------|-------------|
| 01 | [Credit Card Fraud Detection](#project-01--credit-card-fraud-detection) | FinTech / Banking | Supervised — Classification | LR, KNN, DT, RF, SVM | RF: 79.71% accuracy |
| 02 | [Airbnb Price Prediction](#project-02--airbnb-price-prediction) | Real Estate / Travel | Supervised — Regression | Linear Regression, XGBoost | XGBoost: R² optimized |
| 03 | [Customer Churn Prediction](#project-03--customer-churn-prediction) | Telecom / SaaS | Supervised — Classification | Decision Tree, Random Forest, LR | RF: F1 score optimized |
| 04 | [Housing Price Regression](#project-04--housing-price-regression) | Real Estate | Supervised — Regression | Simple & Multiple Linear Regression | Multiple LR: best R² |
| 05 | [Customer Segmentation — K-Means](#project-05--customer-segmentation--k-means) | Retail / E-commerce | Unsupervised — Clustering | K-Means, Elbow Method | 3 optimal clusters |
| 06 | [Customer Segmentation — Hierarchical](#project-06--hierarchical-clustering-analysis) | Retail / Wholesale | Unsupervised — Clustering | Agglomerative, Dendrogram | 3 customer segments |

---

## Project Details

### Project 01 — Credit Card Fraud Detection

**Business Problem:** Identify fraudulent credit card transactions to minimize financial losses for banks and customers.

**Approach:** Built and compared 5 classification algorithms with hyperparameter tuning using GridSearchCV.

| Algorithm | Baseline Accuracy | Optimized Accuracy |
|-----------|------------------|-------------------|
| Logistic Regression | 75.33% | 73.86% |
| K-Nearest Neighbors | 75.00% | 75.00% |
| Decision Tree | 71.00% | 76.57% |
| Random Forest | — | **79.71%** ⭐ |
| Support Vector Machine | 77.00% | 74.86% |

**Key Skills:** Binary Classification · EDA · Class Imbalance · GridSearchCV · Confusion Matrix · Precision/Recall

📁 [View Project](./Project_01_Credit_Card_Fraud_Detection/)

---

### Project 02 — Airbnb Price Prediction

**Business Problem:** Predict Airbnb listing prices based on property features, location, and host attributes to help hosts set optimal pricing.

**Approach:** End-to-end regression pipeline with feature engineering, data cleaning, and XGBoost modeling.

**Key Skills:** Regression · Feature Engineering · XGBoost · RMSE · R² Evaluation · Data Cleaning

📁 [View Project](./Project_02_Airbnb_Price_Prediction/)

---

### Project 03 — Customer Churn Prediction

**Business Problem:** Predict which customers are likely to discontinue a service so businesses can take proactive retention actions.

**Approach:** Multi-model classification with evaluation using Accuracy, Precision, Recall, and F1 Score.

**Key Skills:** Classification · Feature Engineering · Decision Tree · Random Forest · Logistic Regression · F1 Score

📁 [View Project](./Project_03_Customer_Churn_Prediction/)

---

### Project 04 — Housing Price Regression

**Business Problem:** Predict housing prices using property characteristics to support real estate investment decisions.

**Approach:** Built both Simple Linear Regression (single feature) and Multiple Linear Regression (all features) with full EDA.

**Key Skills:** Linear Regression · EDA · Multicollinearity · R² · RMSE · Residual Analysis

📁 [View Project](./Project_04_Housing_Price_Regression/)

---

### Project 05 — Customer Segmentation (K-Means)

**Business Problem:** Group customers into distinct segments based on purchasing behavior to enable targeted marketing strategies.

**Approach:** Applied K-Means clustering with Elbow Method to determine optimal number of clusters.

**Key Skills:** K-Means Clustering · Elbow Method · Unsupervised Learning · Customer Analytics · Data Visualization

📁 [View Project](./Project_05_Customer_Segmentation_KMeans/)

---

### Project 06 — Hierarchical Clustering Analysis

**Business Problem:** Segment wholesale customers by spending patterns across product categories to support business strategy and inventory planning.

**Approach:** Agglomerative Hierarchical Clustering with Dendrogram visualization to identify 3 distinct customer groups.

**Cluster Insights:**
- **Cluster 0 (High-Value):** High spending on Fresh + Grocery → Loyalty programs & premium offers
- **Cluster 1 (Fresh-Focused):** High Fresh, moderate Grocery → Cross-sell complementary items
- **Cluster 2 (Budget-Conscious):** Lower spending across categories → Value deals & promotions

**Key Skills:** Hierarchical Clustering · Dendrogram · Agglomerative Clustering · Customer Segmentation · Business Insights

📁 [View Project](./Project_06_Hierarchical_Clustering_Analysis/)

---

## Tech Stack

| Category | Tools & Libraries |
|----------|------------------|
| Language | Python 3.8+ |
| Data Manipulation | Pandas · NumPy |
| Machine Learning | Scikit-learn · XGBoost |
| Visualization | Matplotlib · Seaborn |
| Model Optimization | GridSearchCV · Cross-Validation |
| Environment | Jupyter Notebook · Google Colab |
| Version Control | Git · GitHub |

---

## Repository Structure

```
ML-Predictive-Analytics-Portfolio/
│
├── Project_01_Credit_Card_Fraud_Detection/
│   ├── credit_card_fraud_detection_notebook.ipynb
│   └── README.md
│
├── Project_02_Airbnb_Price_Prediction/
│   └── raw_data/
│      └── airbnb_data.xls
│      └── data_information.docx
│   ├── airbnb_cleaned_data.xls
│   ├── airbnb_model_results
│   ├── airbnb_notebook.ipynb
│   └── README.md
│
├── Project_03_Customer_Churn_Prediction/
│   └── raw_data/
│      └── customer_data.xls
│      └── data_information.docx
│   ├── customer-churn-notebook.ipynb
│   └── README.md
│
├── Project_04_Housing_Price_Regression/
│   ├── regression_model_notebook.ipynb
│   └── README.md
│
├── Project_05_Customer_Segmentation_KMeans/
│   ├── clustering_model_notebook.ipynb
│   └── README.md
│
├── Project_06_Hierarchical_Clustering_Analysis/
│   ├── hierarchical_clustering_model_notebook.ipynb
│   └── README.md
│
└── README.md   ← You are here
```

---

## Key Skills Demonstrated

- **Supervised Learning:** Classification (Binary & Multi-class) · Regression (Simple & Multiple)
- **Unsupervised Learning:** K-Means Clustering · Hierarchical Clustering · Customer Segmentation
- **Model Evaluation:** Accuracy · Precision · Recall · F1 Score · RMSE · R² · Confusion Matrix
- **Model Optimization:** GridSearchCV · Hyperparameter Tuning · Cross-Validation
- **EDA & Preprocessing:** Data Cleaning · Feature Engineering · Outlier Detection · Encoding
- **Business Insight:** Translating model results into actionable business recommendations

---

## Connect With Me

**Name:** Shivam Kumar
**LinkedIn:** [linkedin.com/in/shivam-kumar-2a0371246](https://www.linkedin.com/in/shivam-kumar-2a0371246/)
**GitHub:** [github.com/shivee-code](https://github.com/shivee-code)

---

> *"The goal is to turn data into information, and information into insight."* — Carly Fiorina
