# 🏠Delhi NCR House Price Prediction — ML Regression

> *What actually drives property prices — and by how much?*

![Python](https://img.shields.io/badge/Python-3776AB?style=flat&logo=python&logoColor=white)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?style=flat&logo=scikit-learn&logoColor=white)
![Pandas](https://img.shields.io/badge/Pandas-150458?style=flat&logo=pandas&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat&logo=python&logoColor=white)
![Seaborn](https://img.shields.io/badge/Seaborn-4C72B0?style=flat&logo=python&logoColor=white)

---

## Business Problem

Real estate agencies, investors, and buyers need to know which factors truly determine a property's value — and by how much. Price estimates based on intuition alone lead to overpricing, underpricing, and poor investment decisions.

**This project answers:** *Which property features have the strongest impact on price, and can we predict market value accurately enough to support real business decisions?*

---

## Project Summary

| Metric | Result |
|---|---|
| Algorithm | Random Forest Regressor (tuned) |
| Dataset size | 7,738 property records |
| Features engineered | 14 predictive features |
| R² Score (test) | **0.91** |
| Mean Absolute Error | ₹12.46 Lakhs |
| Train / Test split | 80 / 20 |

---

## Summary Dashboard

![Summary Dashboard](images/09_summary_dashboard.png)

---

## Key Business Findings

### 🏆 Top 5 Features Driving House Price

| Rank | Feature | Business Insight |
|---|---|---|
| 1 | **Property Size (sqft)** | Larger properties consistently command higher market values across Delhi NCR |
| 2 | **Log-Scaled Area** | Property size remains the strongest predictor even after accounting for pricing non-linearity |
| 3 | **Distance to Connaught Place** | Properties closer to Delhi's commercial centre achieve significantly higher valuations |
| 4 | **Location Zone Rank** | Premium zones command substantial pricing premiums over peripheral markets |
| 5 | **Total Rooms** | Additional usable living space contributes positively to overall property value |

### 💡 Additional Insights

- **Property size** remains the dominant driver of residential pricing across the dataset.
- **Location quality and accessibility** together account for a significant share of valuation differences.
- **Properties closer to major commercial hubs** consistently attract premium pricing.
- **Larger homes with more functional living space** generally achieve stronger market valuations.
- **Amenity and furnishing features** influence price, but their impact is secondary compared with size and location.
- **Log-transforming** price before modelling reduced skewness and improved prediction accuracy.

---

## Project Structure

```
house-price-prediction/
│
├── house_price_prediction.ipynb   ← Full analysis notebook (run top to bottom)
├── README.md                      ← This file
├── requirements.txt               ← Python dependencies
└── images/                        ← All exported charts
    ├── 01_price_distribution.png
    ├── 02_price_by_zone.png
    ├── 03_bhk_analysis.png
    ├── 04_property_features.png
    ├── 05_correlation_heatmap.png
    ├── 06_model_comparison.png
    ├── 07_actual_vs_predicted.png
    ├── 08_feature_importance.png
    └── 09_summary_dashboard.png
```

---

## Approach

### 1. Data & EDA
- Analysed 7,738 real-world Delhi NCR property listings with housing, location, and amenity data
- Explored price distribution, zone-based pricing patterns, BHK segmentation, and feature correlations

### 2. Feature Engineering
- Created new features including `log_area`, `total_rooms`, `dist_to_cp_km`, `zone_rank`, `amenity_score`, and `furnished_score`
- Applied log transformation to target variable (price) to reduce right skew
- Engineered location intelligence features to capture accessibility and neighbourhood quality

### 3. Model Comparison
Trained and compared 4 regression algorithms:
- Linear Regression
- Ridge Regression
- **Random Forest ← best performer**
- Gradient Boosting

### 4. Hyperparameter Tuning
- Used `GridSearchCV` with 3-fold cross-validation on Random Forest
- Tuned: `n_estimators`, `max_depth`, `min_samples_split`, `max_features`

### 5. Business Interpretation
- Extracted feature importance scores and translated them into actionable real-estate insights
- Built a summary dashboard with 9 key visualisations for stakeholder reporting

---

## Charts

<table>
  <tr>
    <td><img src="images/01_price_distribution.png" width="380"/></td>
    <td><img src="images/02_price_by_zone.png" width="380"/></td>
  </tr>
  <tr>
    <td align="center"><em>Price Distribution (raw + log)</em></td>
    <td align="center"><em>Price by Zone</em></td>
  </tr>
  <tr>
    <td><img src="images/08_feature_importance.png" width="380"/></td>
    <td><img src="images/07_actual_vs_predicted.png" width="380"/></td>
  </tr>
  <tr>
    <td align="center"><em>Feature Importance — Top 5 Price Drivers</em></td>
    <td align="center"><em>Actual vs Predicted + Residual Plot</em></td>
  </tr>
</table>

---

## How to Run

```bash
# 1. Clone the repository
git clone https://github.com/YOUR-USERNAME/house-price-prediction.git
cd house-price-prediction

# 2. Install dependencies
pip install -r requirements.txt

# 3. Open in VS Code
code .

# 4. Open house_price_prediction.ipynb and run all cells
```

---

## Tech Stack

| Tool | Purpose |
|---|---|
| Python 3.x | Core language |
| Pandas + NumPy | Data manipulation and feature engineering |
| Matplotlib + Seaborn | Data visualisation and business reporting |
| scikit-learn | Machine learning models, preprocessing, and evaluation |
| GridSearchCV | Hyperparameter optimisation and model selection |
| Jupyter Notebook | Interactive analysis and experimentation |

---

## About

Built by **Lakshit Sharma** — BBA in Business Intelligence & Data Analytics, Amity University (2025).  
Fintech internship experience at Zuron Fintech — ML models, KPI dashboards, stakeholder reporting.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-lakshitsharma-0A66C2?style=flat&logo=linkedin)](https://linkedin.com/in/lakshitsharma)
[![Email](https://img.shields.io/badge/Email-lakshit.sharma1703@gmail.com-D14836?style=flat&logo=gmail)](mailto:lakshit.sharma1703@gmail.com)
