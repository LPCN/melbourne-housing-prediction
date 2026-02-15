# Melbourne Housing Price Prediction

Predictive modeling for Melbourne house prices using Linear Regression with log transformation.

##  Project Overview

This project develops a machine learning model to predict house prices in Melbourne using linear regression with data transformation techniques.

## Dataset

- **Source:** Melbourne Housing Snapshot (Kaggle)
- **Records:** 13,580 properties
- **Features:** 21 variables including location, property type, size, and amenities
- **Target:** House sale price (AUD)

## Methodology

1. **Data Preprocessing**
   - Handle missing values
   - One-hot encoding for categorical features
   - Train-test split (80-20)

2. **Model Development**
   - Baseline: Linear Regression
   - Improved: Log-transformed Linear Regression

3. **Evaluation**
   - R² Score, MAE, RMSE metrics
   - Residual analysis
   - Feature importance

## 📈 Results

| Model | R² Score | MAE | RMSE |
|-------|----------|-----|------|
| Original | 0.6812 | $245,678 | $2,156,843 |
| Log-Transformed | **0.7737** | **$234,846** | **$1,818,772** |

**Key Improvements:**
-  R² improved by 13.6%
-  MAE reduced by 4.4%
-  RMSE reduced by 15.7%

##  Key Findings

1. **Location Dominates:** All top 10 predictors are geographic locations (suburbs)
2. **Log Transformation Effective:** Significant improvement in all performance metrics
3. **Model Interpretability:** Clear coefficients enable stakeholder understanding

##  Author

Chanuka Navod  
Module: 4FTC2113 - Data Science Laboratory 1  

##  Files

- `index.ipynb` - Main analysis notebook
- `README.md` - Project documentation

##  Acknowledgments

- Dataset: Kaggle Melbourne Housing Snapshot
- University of hertfordshire
