# Project 04 — Housing Price Regression

![ML](https://img.shields.io/badge/Type-Supervised%20Regression-blue)
![Python](https://img.shields.io/badge/Python-3.8%2B-yellow)
![Algorithm](https://img.shields.io/badge/Algorithm-Linear%20Regression-orange)
![Domain](https://img.shields.io/badge/Domain-Real%20Estate-green)

## Business Objective

Real estate pricing is complex and often opaque. This project builds both **Simple and Multiple Linear Regression models** to predict housing prices based on property characteristics — providing a transparent, data-driven foundation for property valuation, investment decisions, and market analysis.

---

## Dataset Overview

The dataset contains housing property data with the following features:

| Feature | Description |
|---------|-------------|
| Size/Area | Square footage of the property |
| Bedrooms | Number of bedrooms |
| Bathrooms | Number of bathrooms |
| Location | Neighbourhood / Area code |
| Age | Year built / Property age |
| Condition | Property condition rating |
| Amenities | Garage · Basement · Garden |
| **Target** | **Sale Price (USD)** |

**Target Variable:** Continuous — Property sale price in USD (Regression)

---

## Project Workflow

```
Raw Data → EDA → Preprocessing → Simple LR → Multiple LR → Evaluation → Comparison
```

**Step 1 — Exploratory Data Analysis (EDA)**
- Distribution analysis of sale prices (checking for skewness)
- Scatter plots of price vs. key features (size, bedrooms, location)
- Correlation heatmap to identify multicollinearity between features
- Outlier identification and treatment

**Step 2 — Data Preprocessing**
- Handled missing values using median/mode imputation
- Encoded categorical variables (neighbourhood, condition)
- Log transformation applied to price (target) for normality
- Feature scaling using StandardScaler
- Train-test split (80/20)

**Step 3 — Simple Linear Regression**
- Built model using single most-correlated feature (square footage)
- Plotted regression line with actual vs. predicted values
- Baseline model to understand single-feature predictive power

**Step 4 — Multiple Linear Regression**
- Built model incorporating all relevant features
- Checked assumptions: linearity, homoscedasticity, normality of residuals
- Residual analysis to validate model fit

**Step 5 — Model Evaluation & Comparison**
- RMSE (Root Mean Squared Error)
- R² Score (variance explained by model)
- Residual plots for model diagnostics

---

## Results

| Model | R² Score | RMSE | Notes |
|-------|----------|------|-------|
| Simple Linear Regression | Lower R² | Higher RMSE | Baseline — single feature |
| **Multiple Linear Regression** | **Higher R² ⭐** | **Lower RMSE ⭐** | All features — best model |

**Winner: Multiple Linear Regression** — incorporating all property features significantly improves predictive accuracy over single-feature baseline.

---

## Key Business Insights

- **Square footage is the strongest single predictor** of housing price — the simple regression confirms this with a clear positive linear relationship.
- **Multiple regression reveals interaction effects** — a 3-bedroom property in a premium neighbourhood commands a disproportionately higher price than either factor alone suggests.
- **Property age has a non-linear effect** — newer properties and very old (heritage) properties are both priced higher than mid-age properties.
- **Location multiplier effect** — the same property specifications can vary 40–60% in price based on neighbourhood alone.
- **Residual analysis** shows the model performs best in the mid-price range and has higher error on luxury properties, suggesting non-linear pricing in premium segments.

---

## Model Assumptions Verified

- ✅ Linearity — confirmed via scatter plots
- ✅ Independence — observations are independent transactions
- ✅ Homoscedasticity — residual variance checked via residual plots
- ✅ Normality of residuals — confirmed via Q-Q plot

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Core programming language |
| Pandas & NumPy | Data manipulation and analysis |
| Scikit-learn | Linear Regression models, metrics |
| Matplotlib & Seaborn | EDA, regression plots, residual analysis |
| Jupyter Notebook | Development environment |

---

## Files

```
Project_04_Housing_Price_Regression/
├── regression_model_notebook.ipynb    ← Main notebook (full analysis)
└── README.md                 ← You are here
```

---

## How to Run

```bash
# Clone the portfolio repo
git clone https://github.com/shivee-code/ML-Predictive-Analytics-Portfolio.git

# Navigate to this project
cd ML-Predictive-Analytics-Portfolio/Project_04_Housing_Price_Regression

# Install dependencies
pip install pandas numpy scikit-learn matplotlib seaborn

# Open notebook
jupyter notebook Regression-model.ipynb
```

---

[⬅ Back to Portfolio](../README.md)
