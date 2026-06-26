# Model Comparison: Regression Analysis of Monthly Sales

## Overview

This document compares three regression models built to understand what drives monthly sales across retail stores. All models use `monthly_sales` as the dependent variable. The dataset contains 306 clean observations (after removing 14 rows with missing `customer_rating` or `competitor_distance_km` values).

---

## Model Summary Table

| Attribute | Model 1 – Simple (Footfall) | Model 2 – Simple (Marketing Spend) | Model 3 – Multiple Regression |
|---|---|---|---|
| **Model Name** | Simple Regression – Footfall | Simple Regression – Marketing Spend | Multiple Regression – Full Model |
| **Dependent Variable** | monthly_sales | monthly_sales | monthly_sales |
| **Independent Variables** | footfall | marketing_spend | footfall, marketing_spend, inventory_availability_pct, region dummies (North/South/West vs East), store type dummies (High Street/Mall/Residential vs Airport) |
| **R-Squared** | 0.7348 | 0.1574 | 0.8237 |
| **Adjusted R-Squared** | 0.7339 | 0.1547 | 0.8184 |
| **Significant Variables (p < 0.05)** | footfall (p < 0.001) | marketing_spend (p < 0.001) | footfall, marketing_spend, inventory_availability_pct, region_South, region_West, store_Residential, store_High Street |
| **Business Usefulness** | High – footfall alone explains 73% of sales variance | Moderate – marketing explains only 16% of variance | Very High – explains 82% of variance; most comprehensive model |
| **Limitations** | Ignores all other factors | Very weak explanatory power alone | Assumes linearity; no seasonal or unmeasured operational factors |

---

## Detailed Model Analysis

### Model 1 – Simple Regression: Footfall

- **Equation:** `monthly_sales = 447,699.03 + 35.64 × footfall`
- **R-Squared:** 0.7348
- **P-value of footfall:** < 0.0001
- **Interpretation:** For every additional customer who visits, monthly sales increase by ~$35.64. Footfall is the single strongest predictor, explaining 73% of sales variation.
- **Business usefulness:** High — useful for quick estimates and prioritising traffic-driving initiatives.
- **Limitations:** Completely ignores marketing, inventory, region, and store format. High footfall stores may simply be in better locations (confounding).

### Model 2 – Simple Regression: Marketing Spend

- **Equation:** `monthly_sales = 567,463.56 + 2.05 × marketing_spend`
- **R-Squared:** 0.1574
- **P-value of marketing_spend:** < 0.0001
- **Interpretation:** For every additional $1 spent on marketing, monthly sales increase by ~$2.05. However, only 15.7% of variance is explained — very weak standalone model.
- **Business usefulness:** Moderate — confirms marketing matters, but cannot guide decisions alone.
- **Limitations:** Very low R². Marketing ROI likely varies by store type and region, which this model cannot capture.

### Model 3 – Multiple Regression (Final Model)

- **R-Squared:** 0.8237 | **Adj. R-Squared:** 0.8184
- **F-statistic:** 153.7, p < 0.001
- **Significant predictors (p < 0.05):** footfall, marketing_spend, inventory_availability_pct, region_South, region_West, store_High Street, store_Residential
- **Non-significant predictors:** region_North (p = 0.110), store_Mall (p = 0.271)
- **Business usefulness:** Very High — explains 82% of variance with actionable signals across operational and structural dimensions.
- **Limitations:** Possible multicollinearity (condition number: 1.06e+06). Covers only 4 months. Unmeasured factors (competition quality, store age, manager skill) are absent.

---

## R-Squared Comparison

| Model | R-Squared | Lift Over Baseline |
|---|---|---|
| Model 2 – Marketing Spend | 0.1574 | Baseline |
| Model 1 – Footfall | 0.7348 | +57.7 pp |
| Model 3 – Multiple Regression | 0.8237 | +8.9 pp over Model 1 |

---

## Final Model Selected

**Model 3 – Multiple Regression**

Reason: Highest adjusted R² (0.8184), includes both numerical and categorical predictors, statistically robust, and provides the most complete decision-relevant signals for the leadership team.

---

## Limitations Across All Models

- All models assume a linear relationship between predictors and monthly sales
- Data covers only January–April 2025 — seasonal generalisability is limited
- Unmeasured factors (local competition, store age, manager quality) are absent
- A few high marketing spend outliers may distort estimates
- Regression shows association, not causation
