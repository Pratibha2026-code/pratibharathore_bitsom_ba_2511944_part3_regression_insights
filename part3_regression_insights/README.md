# Part 3: Regression-Based Business Insights & Model Interpretation

## Business Problem Summary

The leadership team of a retail chain wants to understand what factors drive monthly sales performance across stores. They are considering actions such as adjusting marketing spend, improving inventory availability, changing discounting strategy, reallocating staff, and prioritising certain store types or regions. This repository uses regression analysis to identify the key drivers and provide evidence-based recommendations.

---

## Dataset Description

**File:** `data/business_regression_data.xlsx`  
**Records:** 320 store-month observations (80 stores × 4 months: January–April 2025)  
**Clean records used for analysis:** 306 (after removing 14 rows with missing values in `customer_rating` or `competitor_distance_km`)

### Columns

| Column | Type | Description |
|---|---|---|
| store_id | Categorical | Unique store identifier |
| month | Date | Month of observation |
| region | Categorical | Store region: East, North, South, West |
| store_type | Categorical | Store format: Airport, High Street, Mall, Residential |
| marketing_spend | Numerical | Monthly marketing expenditure ($) |
| footfall | Numerical | Monthly customer visits (count) |
| avg_discount_pct | Numerical | Average discount applied as a proportion (0–1) |
| staff_count | Numerical | Number of staff in the store |
| inventory_availability_pct | Numerical | % of SKUs in stock |
| competitor_distance_km | Numerical | Distance to nearest competitor (km) — 6 missing values |
| holiday_flag | Binary | 1 if the month contained a public holiday, 0 otherwise |
| customer_rating | Numerical | Average customer satisfaction score — 8 missing values |
| monthly_sales | Numerical | **Dependent variable** — total monthly sales revenue ($) |
| monthly_profit | Numerical | Monthly profit ($) — not used as a predictor |

---

## Dependent and Independent Variables

**Dependent Variable:** `monthly_sales`

**Independent Variables used in regression:**
- Numerical: `footfall`, `marketing_spend`, `inventory_availability_pct`
- Categorical (converted to dummies): `region`, `store_type`

**Variables excluded from final model:**
- `avg_discount_pct` — not statistically significant (p = 0.186 in simple regression)
- `customer_rating` — not statistically significant (p = 0.647)
- `staff_count` — correlated with footfall; omitted to avoid redundancy
- `competitor_distance_km` — weak predictive signal; 6 missing values
- `holiday_flag` — effect captured indirectly through footfall
- `monthly_profit` — outcome variable, not a predictor
- `store_id`, `month` — identifiers, not analytical variables

---

## Regression Approach

Three models were built:

| Model | Type | R-Squared |
|---|---|---|
| Model 1 | Simple Regression — footfall | 0.7348 |
| Model 2 | Simple Regression — marketing_spend | 0.1574 |
| Model 3 | Multiple Regression — footfall + marketing + inventory + dummies | 0.8237 |

All regression was performed using OLS (Ordinary Least Squares). Model coefficients, p-values, R-squared, and residuals are documented in the analysis and outputs folders.

---

## Dummy Variable Approach

Two categorical variables were converted to dummy variables:

### Region (4 categories → 3 dummies)
- `region_North`, `region_South`, `region_West`
- **Reference category: East** (omitted to avoid multicollinearity)
- Interpretation: coefficients show performance relative to East region stores

### Store Type (4 categories → 3 dummies)
- `store_High Street`, `store_Mall`, `store_Residential`
- **Reference category: Airport** (omitted)
- Interpretation: coefficients show performance relative to Airport stores

Full explanation in `outputs/model_equations.md`.

---

## Model Comparison Summary

| Model | R-Squared | Adj. R-Squared | Key Significant Variables |
|---|---|---|---|
| Simple – Footfall | 0.7348 | 0.7339 | footfall |
| Simple – Marketing Spend | 0.1574 | 0.1547 | marketing_spend |
| Multiple Regression | 0.8237 | 0.8184 | footfall, marketing_spend, inventory_availability_pct, region_South, region_West, store_Residential, store_High Street |

Full comparison in `analysis/model_comparison.md`.

---

## Final Model Selected

**Model 3 – Multiple Regression**

Selected because it has the highest adjusted R-squared (0.8184), includes both numerical and categorical predictors, all core variables are statistically significant (p < 0.05), and it provides the most actionable foundation for business decisions.

---

## Business Recommendation

The three most actionable levers for increasing monthly sales are:

1. **Footfall** — the single strongest driver (+$33.87 per visitor). Drive customer traffic, especially in East region and Residential stores.
2. **Inventory Availability** — each 1% increase in availability is worth ~$2,691 in additional monthly sales. Target 90%+ across all stores.
3. **Marketing Spend** — positive ROI confirmed (+$1.19 per $1 spent), but should be optimised and redistributed toward higher-potential stores.

Structurally, South and West region stores outperform East stores (~$21–23K/month), and Airport stores significantly outperform Residential stores (~$36,787/month gap). Leadership should investigate the East region underperformance and develop a specific Residential store playbook.

Full recommendation with risks in `outputs/final_recommendation.md`.

---

## Assumptions and Limitations

- Linear relationship assumed between all predictors and monthly_sales
- Dataset covers only January–April 2025 — seasonal effects not fully captured
- 14 rows removed due to missing data (4.4% of dataset)
- Unmeasured factors (local competition quality, store age, manager effectiveness) not included
- Multicollinearity flagged by high condition number (1.06e+06) in multiple regression
- Regression findings show association, not causation — pilot programmes recommended before major budget reallocation

---

## Screenshots Included

| File | Contents |
|---|---|
| `screenshots/simple_regression_output.png` | Simple regression output — footfall model (Model 1) |
| `screenshots/multiple_regression_output.png` | Multiple regression output — Model 3 with all coefficients |
| `screenshots/residuals_preview.png` | Predicted values and residuals for all 306 observations |
| `screenshots/model_comparison_preview.png` | Side-by-side comparison table of all three models |

---

## Repository Structure

```
part3_regression_insights/
├── data/
│   └── business_regression_data.xlsx
├── analysis/
│   ├── regression_workbook.xlsx
│   ├── model_comparison.md
│   └── residual_analysis.md
├── outputs/
│   ├── regression_summary.xlsx
│   ├── final_recommendation.md
│   └── model_equations.md
├── screenshots/
│   ├── simple_regression_output.png
│   ├── multiple_regression_output.png
│   ├── residuals_preview.png
│   └── model_comparison_preview.png
└── README.md
```
