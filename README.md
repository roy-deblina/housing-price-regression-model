# Ames Housing Price Prediction: Advanced Regression Techniques

## Project Overview
This project focuses on building a mathematical model to accurately predict residential home prices in Ames, Iowa, based on 79 explanatory variables describing (almost) every aspect of residential homes.

The analysis employs **Advanced Regression Techniques** (Linear and Ridge Regression) within a Cross-Validation framework to isolate key value drivers and provide actionable insights for investors, appraisers, and urban developers.

**Management Question:** *"How can we build a mathematical model that accurately predicts a home's value based on its physical and location-based characteristics?"*

---

## Methodology & Approach

### 1. Exploratory Data Analysis (EDA)
* **Target Analysis:** Analyzed `SalePrice` distribution; identified right-skewness and applied a `np.log()` transformation to normalize the target for linear modeling.
* **Correlation Analysis:** Generated heatmaps to identify strong predictors like `OverallQual` and `GrLivArea`.
* **Linearity Checks:** Used scatter plots to assess linear relationships and identify outliers (e.g., large properties with abnormally low prices).

### 2. Feature Engineering
To capture non-linear relationships and luxury factors, specific feature types were engineered:
* **Dichotomous/Indicator Variable:** Created `HasPool` (1=Yes, 0=No) to capture luxury status without the noise of specific pool area dimensions.
* **Piecewise Feature:** Created `IsRecentBuilt` (Split at Year 1980). This captures the distinct price premium associated with modern building codes and layouts compared to historic stock.

### 3. Modeling Strategy
Two separate regression models were built and evaluated using **5-Fold Cross-Validation**:
1.  **Model 1 (Linear Regression):** A baseline model using key features (`OverallQual`, `GrLivArea`, `GarageCars`, etc.) plus engineered features.
2.  **Model 2 (Polynomial Ridge Regression):** A more complex model introducing polynomial interaction terms (degree=2) and Ridge regularization to handle multicollinearity and capture curvature in the data.

---

## Key Findings & Insights

Based on the model analysis, the following factors drive house prices in Ames:

1.  **Size & Quality are King:** Living area (`GrLivArea`) and Overall Material Quality (`OverallQual`) are the single strongest predictors of value.
2.  **The "Modern" Premium:** The piecewise analysis confirmed that homes built after 1980 behave differently in the market, commanding a distinct price premium.
3.  **Amenities Matter:** Features like full baths, large garages, and pools act as predictable value multipliers.
4.  **Model Reliability:** The final model explains approximately **80% of the variance** ($R^2 \approx 0.80$) in home prices, making it a reliable tool for automated valuation.

---

## Model Performance

### Validation Metrics
The models were evaluated on the training set using cross-validation and a hold-out validation set. Assumptions of **Homoscedasticity** and **Normality of Residuals** were verified via residual plots.

* **Validation $R^2$:** ~0.7946
* **Validation RMSE (Log Scale):** ~0.1861

### Kaggle Submission
Predictions were generated for the unseen test set and submitted to the public Kaggle leaderboard.

* **Final Kaggle Score (RMSE):** 0.18748

---

## This project fulfills:

- [x] **Cross-Validation:** Implemented 5-fold CV on both models.
- [x] **EDA & Visualizations:** Included Histograms, Heatmaps, and Scatter plots.
- [x] **Two Regression Models:** Built Linear and Polynomial Ridge models.
- [x] **Complex Model Components:** Evaluated Polynomial, Indicator (`HasPool`), and Piecewise (`IsRecentBuilt`) components.
- [x] **Feature Creation:** Created `HasPool` and `IsRecentBuilt`.
- [x] **Assumption Evaluation:** Checked residuals for normality and constant variance.
- [x] **Kaggle Submission:** Evidence of submission and score provided.
- [x] **Layman's Discussion:** Included management conclusion on price drivers.

---

## Dependencies
* Python 3.x
* Pandas
* NumPy
* Seaborn / Matplotlib
* Scikit-Learn (LinearRegression, Ridge, PolynomialFeatures, model_selection, metrics)
* SciPy (Stats)

---

## 👤 Author
**Deblina Roy**
