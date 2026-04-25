# Project 05 — Customer Segmentation using K-Means Clustering

![ML](https://img.shields.io/badge/Type-Unsupervised%20Clustering-purple)
![Python](https://img.shields.io/badge/Python-3.8%2B-yellow)
![Algorithm](https://img.shields.io/badge/Algorithm-K--Means-orange)
![Domain](https://img.shields.io/badge/Domain-Retail%20%7C%20E--commerce-green)

## Business Objective

Not all customers are the same — they have different needs, behaviors, and value to the business. This project applies **K-Means Clustering** to segment customers into distinct groups based on their purchasing behavior, enabling businesses to deliver **targeted marketing, personalized experiences, and optimized retention strategies**.

---

## Dataset Overview

The dataset contains customer transaction and behavioral data:

| Feature | Description |
|---------|-------------|
| `CustomerID` | Unique customer identifier |
| `Age` | Customer age |
| `Annual Income` | Annual income in USD (k$) |
| `Spending Score` | Score assigned by the mall (1–100) |
| Purchase History | Frequency · Recency · Monetary value |

**Task Type:** Unsupervised Learning — No predefined labels

---

## Project Workflow

```
Raw Data → EDA → Feature Selection → Scaling → Elbow Method → K-Means → Cluster Analysis → Insights
```

**Step 1 — Exploratory Data Analysis (EDA)**
- Distribution of income, age, and spending scores
- Bivariate analysis to spot natural groupings
- Pairplot to identify cluster-ready feature pairs

**Step 2 — Data Preprocessing**
- Feature selection (Income + Spending Score as primary clustering features)
- Feature scaling using StandardScaler (essential for distance-based algorithms)
- Removed irrelevant identifiers

**Step 3 — Determining Optimal K (Elbow Method)**
- Ran K-Means for K = 1 to 10
- Plotted WCSS (Within-Cluster Sum of Squares) vs. K
- Identified the "elbow" point where WCSS reduction flattens
- **Optimal K = 5 clusters** identified

**Step 4 — K-Means Model**
- Fitted K-Means with K=5
- Assigned cluster labels to each customer
- Visualized clusters with centroid markers

**Step 5 — Cluster Profiling & Business Insights**
- Analysed each cluster's characteristics
- Developed actionable marketing recommendations per segment

---

## Results — Customer Segments

| Cluster | Profile | Income | Spending Score | Strategy |
|---------|---------|--------|---------------|----------|
| 0 | **Careful Spenders** | High | Low | Targeted offers, loyalty incentives |
| 1 | **Standard Customers** | Average | Average | General marketing, cross-sell |
| 2 | **Target Customers** | High | High | VIP programs, premium products |
| 3 | **Budget Spenders** | Low | High | Value deals, BOGO offers |
| 4 | **Sensible Savers** | Low | Low | Budget-friendly options, awareness |

**Most Valuable Segment: Cluster 2 (High Income + High Spending)** — VIP treatment drives highest ROI.

---

## Key Business Insights

- **High-income but low-spending customers (Cluster 0)** represent untapped revenue potential — they have the means but lack the motivation. Personalized outreach and exclusive offers can unlock this segment.
- **High-spending but low-income customers (Cluster 3)** are price-sensitive yet loyal — value promotions and BOGO deals retain them without margin sacrifice.
- **The target segment (Cluster 2)** makes up ~20% of customers but drives disproportionate revenue — protecting this group with premium loyalty programs is the highest-priority business action.
- **K=5 clusters** revealed meaningful natural groupings not visible in simple aggregate analysis.

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Core programming language |
| Pandas & NumPy | Data manipulation and analysis |
| Scikit-learn | K-Means Clustering, StandardScaler |
| Matplotlib & Seaborn | Cluster visualization, Elbow plot |
| Jupyter Notebook | Development environment |

---

## Files

```
Project_05_Customer_Segmentation_KMeans/
├── clustering_model_notebook.ipynb   ← Main notebook (full analysis + visualizations)
└── README.md        ← You are here
```

---

## How to Run

```bash
# Clone the portfolio repo
git clone https://github.com/shivee-code/ML-Predictive-Analytics-Portfolio.git

# Navigate to this project
cd ML-Predictive-Analytics-Portfolio/Project_05_Customer_Segmentation_KMeans

# Install dependencies
pip install pandas numpy scikit-learn matplotlib seaborn

# Open notebook
jupyter notebook notebook.ipynb
```

---

[⬅ Back to Portfolio](../README.md)
