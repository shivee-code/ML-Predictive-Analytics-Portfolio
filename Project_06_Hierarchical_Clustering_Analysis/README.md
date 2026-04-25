# Project 06 — Hierarchical Clustering Analysis

![ML](https://img.shields.io/badge/Type-Unsupervised%20Clustering-purple)
![Python](https://img.shields.io/badge/Python-3.8%2B-yellow)
![Algorithm](https://img.shields.io/badge/Algorithm-Agglomerative%20Hierarchical-orange)
![Domain](https://img.shields.io/badge/Domain-Wholesale%20%7C%20Retail-green)

## Business Objective

A wholesale distributor wants to understand distinct customer types to tailor their sales approach, optimize inventory stocking, and launch segment-specific promotions. This project applies **Agglomerative Hierarchical Clustering** to segment wholesale customers based on annual spending across product categories — producing **3 actionable customer segments** with clear business strategies for each.

---

## Dataset Overview

The dataset contains annual spending (in monetary units) of wholesale distributor customers across different product categories:

| Feature | Description |
|---------|-------------|
| `Fresh` | Annual spend on fresh products |
| `Milk` | Annual spend on milk products |
| `Grocery` | Annual spend on grocery products |
| `Frozen` | Annual spend on frozen products |
| `Detergents_Paper` | Annual spend on detergents and paper products |
| `Delicassen` | Annual spend on delicatessen products |
| `Channel` | Customer channel (Hotel/Restaurant/Cafe or Retail) |
| `Region` | Customer region (Lisbon, Oporto, or Other) |

**Primary Clustering Features:** Fresh spending · Grocery spending
**Task Type:** Unsupervised Learning — Customer segmentation without predefined labels

---

## Project Workflow

```
Raw Data → EDA → Preprocessing → Dendrogram → Optimal Clusters → Agglomerative Clustering → Segment Profiling → Business Actions
```

**Step 1 — Exploratory Data Analysis (EDA)**
- Distribution analysis of spending across all product categories
- Scatter plots of Fresh vs. Grocery spending (primary segmentation dimensions)
- Correlation heatmap to understand feature relationships
- Outlier detection using IQR method

**Step 2 — Data Preprocessing**
- Feature scaling using StandardScaler (critical for distance-based clustering)
- Selected most discriminative features for 2D cluster visualization
- Handled outliers to prevent distortion of cluster boundaries

**Step 3 — Dendrogram Analysis**
- Generated dendrogram using Ward's linkage method
- Identified optimal cut point suggesting **3 natural clusters**
- Ward's linkage minimizes total within-cluster variance

**Step 4 — Agglomerative Hierarchical Clustering**
- Applied AgglomerativeClustering with n_clusters=3
- Used Ward linkage for cluster formation
- Assigned cluster labels to all customers

**Step 5 — Cluster Visualization & Profiling**
- 2D scatter plot (Fresh vs. Grocery) with colour-coded clusters
- Statistical summary of each cluster's spending patterns
- Business interpretation of each segment

---

## Results — Customer Segments

| Cluster | Colour | Spending Profile | Customer Type |
|---------|--------|-----------------|--------------|
| **Cluster 0** | Dark Purple | High Fresh + High Grocery | **High-Value Customers** |
| **Cluster 1** | Teal | High Fresh, Low-Moderate Grocery | **Fresh-Focused Customers** |
| **Cluster 2** | Yellow | Low-Moderate Fresh + Low Grocery | **Budget-Conscious Customers** |

---

## Cluster Analysis & Business Actions

### Cluster 0 — High-Value Customers (Dark Purple)
**Profile:** Highest spending across both Fresh and Grocery categories. These are the distributor's most valuable accounts.

**Business Actions:**
- Enrol in a dedicated account management / VIP program
- Offer volume-based loyalty discounts to increase share of wallet
- Premium product recommendations — new product lines, specialty items
- Proactive relationship management with monthly check-ins

---

### Cluster 1 — Fresh-Focused Customers (Teal)
**Profile:** High spend on Fresh products but moderate-to-low Grocery spend. Likely restaurants, cafes, or hotels with high fresh produce turnover.

**Business Actions:**
- Emphasize Fresh product deals and guaranteed freshness programs
- Cross-sell complementary Grocery items (sauces, condiments, dry goods)
- Provide recipe content and menu inspiration to drive complementary category adoption
- Offer bundled fresh + grocery packages at promotional rates

---

### Cluster 2 — Budget-Conscious Customers (Yellow)
**Profile:** Lower-to-moderate spending across both categories. Price-sensitive buyers prioritizing value.

**Business Actions:**
- Offer value packs, bulk deals, and seasonal promotions
- Promote staple item bundles at competitive pricing
- Highlight cost-saving opportunities vs. retail alternatives
- Use this segment for new product trials at introductory pricing

---

## Key Business Insights

- **3 distinct customer types** emerged naturally from the data — confirming that a one-size-fits-all sales approach is suboptimal.
- The **Fresh vs. Grocery dimension** is the primary discriminator between segments — a simple but powerful segmentation axis.
- **High-Value customers (Cluster 0)** likely represent 20-30% of customers but contribute disproportionate revenue — protecting and growing this segment is highest priority.
- **Hierarchical clustering** provided a transparent, interpretable segmentation vs. black-box methods — the dendrogram makes the segmentation logic auditable for business stakeholders.

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Core programming language |
| Pandas & NumPy | Data manipulation and analysis |
| Scikit-learn | AgglomerativeClustering, StandardScaler |
| SciPy | Dendrogram generation (linkage, dendrogram) |
| Matplotlib & Seaborn | Cluster visualization, dendrogram plot |
| Jupyter Notebook | Development environment |

---

## Files

```
Project_06_Hierarchical_Clustering_Analysis/
├── hierarchical_clustering_model_notebook.ipynb   ← Main notebook (full analysis)
└── README.md                             ← You are here
```

---

## How to Run

```bash
# Clone the portfolio repo
git clone https://github.com/shivee-code/ML-Predictive-Analytics-Portfolio.git

# Navigate to this project
cd ML-Predictive-Analytics-Portfolio/Project_06_Hierarchical_Clustering_Analysis

# Install dependencies
pip install pandas numpy scikit-learn scipy matplotlib seaborn

# Open notebook
jupyter notebook hierarchical-clustering-model.ipynb
```

---

[⬅ Back to Portfolio](../README.md)
