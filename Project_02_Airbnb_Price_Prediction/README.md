# Project 02 — Airbnb Price Prediction

![ML](https://img.shields.io/badge/Type-Supervised%20Regression-blue)
![Python](https://img.shields.io/badge/Python-3.8%2B-yellow)
![Algorithm](https://img.shields.io/badge/Algorithm-XGBoost%20%7C%20Linear%20Regression-orange)
![Domain](https://img.shields.io/badge/Domain-Real%20Estate%20%7C%20Travel-green)

## Business Objective

Airbnb hosts often struggle to price their listings competitively — too high and they lose bookings, too low and they leave money on the table. This project builds a **regression model to predict Airbnb listing prices** based on property features, location, amenities, and host attributes — enabling data-driven pricing decisions.

---

## Dataset Overview

The dataset contains Airbnb listing data with features covering:

| Category | Features |
|----------|---------|
| Property | Room type · Number of bedrooms/bathrooms · Property type |
| Location | Neighbourhood · City · Latitude/Longitude |
| Host | Host response rate · Superhost status · Host listings count |
| Amenities | WiFi · Kitchen · Parking · Air conditioning |
| Booking | Minimum nights · Availability · Number of reviews |
| **Target** | **Price (USD per night)** |

**Target Variable:** Continuous — Listing price in USD (Regression)

---

## Project Workflow

```
Raw Data → EDA → Data Cleaning → Feature Engineering → Model Training → Evaluation → Insights
```

**Step 1 — Exploratory Data Analysis (EDA)**
- Price distribution analysis (log transformation for skewness)
- Price variation by neighbourhood, room type, and property type
- Correlation analysis between features and price
- Outlier detection and treatment

**Step 2 — Data Cleaning & Preprocessing**
- Handled missing values in host response rate, review scores, and price columns
- Removed outliers using IQR method
- Encoded categorical variables (room type, neighbourhood, property type)
- Feature scaling using StandardScaler

**Step 3 — Feature Engineering**
- Created meaningful features from amenities text
- Extracted host tenure (days since host joined)
- Generated booking activity metrics

**Step 4 — Model Building**
- Linear Regression (baseline)
- XGBoost Regressor (best performer)

**Step 5 — Evaluation**
- RMSE (Root Mean Squared Error)
- R² Score (Coefficient of Determination)
- Feature importance analysis

---

## Results

| Model | RMSE | R² Score |
|-------|------|----------|
| Linear Regression | Higher RMSE | Lower R² |
| **XGBoost Regressor** | **Lower RMSE ⭐** | **Higher R² ⭐** |

**Winner: XGBoost** — captures non-linear relationships between features and price far better than linear regression.

---

## Key Business Insights

- **Location is the strongest price driver** — neighbourhood accounts for the largest price variation across listings.
- **Superhosts command a price premium** — verified Superhosts can charge 15–25% more than comparable non-superhost listings.
- **Room type matters significantly** — entire home listings price 2–3x higher than private room listings.
- **Review scores have diminishing returns** — listings above 4.5 stars show similar prices, suggesting quality matters more below that threshold.
- **Amenities like WiFi and Kitchen** are now baseline expectations and do not significantly differentiate pricing; premium amenities (pool, gym access) do.

---

## Tech Stack

| Tool | Purpose |
|------|---------|
| Python | Core programming language |
| Pandas & NumPy | Data manipulation and analysis |
| Scikit-learn | Linear Regression, preprocessing, metrics |
| XGBoost | Gradient boosting regression |
| Matplotlib & Seaborn | EDA and visualization |
| Jupyter Notebook | Development environment |

---

## Files

```
Project_02_Airbnb_Price_Prediction/
├── raw_data/
    ├──airbnb_data.xls
    ├──data_information.docx
├──airbnb_cleaned_data.xls
├──airbnb_model_results.xls
├── airbnb_notebook.ipynb     ← Main notebook (full analysis)
└── README.md                 ← You are here
```

---

## How to Run

```bash
# Clone the portfolio repo
git clone https://github.com/shivee-code/ML-Predictive-Analytics-Portfolio.git

# Navigate to this project
cd ML-Predictive-Analytics-Portfolio/Project_02_Airbnb_Price_Prediction

# Install dependencies
pip install pandas numpy scikit-learn xgboost matplotlib seaborn

# Open notebook
jupyter notebook notebook.ipynb
```

---

[⬅ Back to Portfolio](../README.md)
