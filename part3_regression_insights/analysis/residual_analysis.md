# Residual Analysis: Multiple Regression Model

## Overview

Residuals represent the difference between what the model predicted and the actual monthly sales recorded. A residual of **+$50,000** means the store performed $50,000 *better* than the model expected. A residual of **-$50,000** means it performed $50,000 *worse* than expected. This analysis uses the final multiple regression model (Model 3).

**Model used:** Multiple Regression (footfall + marketing_spend + inventory_availability_pct + region dummies + store type dummies)  
**R-Squared:** 0.8237  
**Observations:** 306 clean records

---

## Residual Calculation Method

For each observation:

```
Residual = Actual monthly_sales − Predicted monthly_sales
```

The model's prediction is based on the regression equation:

```
monthly_sales = 163,537.38
              + 33.87 × footfall
              + 1.19 × marketing_spend
              + 2,690.93 × inventory_availability_pct
              + 11,715.02 × region_North
              + 23,062.76 × region_South
              + 21,752.27 × region_West
              − 22,380.34 × store_High Street
              − 10,778.59 × store_Mall
              − 36,787.13 × store_Residential
```

---

## Top 5 Records with Largest Positive Residuals

These stores performed significantly **better** than the model predicted.

| Store ID | Actual Sales | Predicted Sales | Residual |
|---|---|---|---|
| STR-1073 | $813,316.71 | $699,497.21 | +$113,819.50 |
| STR-1028 | $713,611.16 | $600,136.21 | +$113,474.95 |
| STR-1026 | $625,514.04 | $520,889.96 | +$104,624.08 |
| STR-1019 | $788,087.68 | $691,558.06 | +$96,529.62 |
| STR-1050 | $735,786.64 | $642,786.58 | +$93,000.06 |

### Business Interpretation – Positive Residuals

Stores with large positive residuals are **outperforming expectations** given their footfall, marketing spend, inventory levels, region, and store type. Possible business explanations include:

- **Exceptional local management** — well-trained staff, strong customer engagement, or superior upselling
- **Loyal repeat customer base** — not captured by raw footfall counts
- **Micro-location advantages** — proximity to a busy junction, anchor tenant, or commuter route that isn't reflected in the dummy variables
- **Promotional or product mix success** — these stores may have run more effective in-store campaigns or carry a more profitable product range
- **Holiday timing** — the `holiday_flag` variable captures whether the month had a holiday, but not the *quality* of the event for that specific location

These stores are candidates for **best-practice analysis** — leadership should investigate what they are doing differently and whether those practices can be scaled.

---

## Top 5 Records with Largest Negative Residuals

These stores performed significantly **worse** than the model predicted.

| Store ID | Actual Sales | Predicted Sales | Residual |
|---|---|---|---|
| STR-1017 | $685,379.08 | $850,154.16 | -$164,775.08 |
| STR-1023 | $627,171.90 | $761,885.33 | -$134,713.43 |
| STR-1012 | $595,467.60 | $725,952.55 | -$130,484.95 |
| STR-1007 | $800,451.94 | $914,748.61 | -$114,296.67 |
| STR-1009 | $641,865.03 | $747,159.996 | -$105,294.97 |

### Business Interpretation – Negative Residuals

Stores with large negative residuals are **underperforming relative to their apparent potential** — they have the footfall, marketing spend, and inventory levels to sell more, but aren't converting. Possible business explanations include:

- **Conversion issues** — high footfall but low purchase rate; staff or store layout may be failing to convert browsers into buyers
- **Inventory misalignment** — while inventory *availability* may be high in percentage terms, the wrong products may be stocked (not captured in this model)
- **High discounting eroding revenue** — `avg_discount_pct` was not a significant predictor in simple regression, but heavy discounting by specific stores could suppress total sales value
- **Competitive pressure** — a nearby competitor (captured partly by `competitor_distance_km`) may be drawing away potential customers after initial entry
- **Operational issues** — queue times, checkout friction, or service quality problems not measured in this dataset
- **One-time anomalies** — a store renovation, temporary staff shortage, or local disruption during the recorded months

These stores are candidates for **operational investigation** — leadership should conduct store-level reviews to identify and address the gaps between potential and actual performance.

---

## Under-prediction vs Over-prediction by Store Type

| Store Type | Avg Residual | Interpretation |
|---|---|---|
| Airport | Slightly positive | Model tends to slightly under-predict Airport stores |
| Mall | Near zero | Model is well-calibrated for Mall stores |
| High Street | Mixed | Some stores outperform, some underperform — high variation |
| Residential | Slightly negative | Model may slightly over-predict Residential store performance |

Airport stores tend to benefit from captive customers (travellers) who may spend more per visit than models built on general footfall would predict. Residential stores' performance is more sensitive to local demographics and community engagement factors not in this dataset.

---

## Residual Distribution Summary

- **Mean Residual:** ~0 (as expected in OLS regression)
- **Standard Deviation of Residuals:** ~$44,000
- **Largest Positive Residual:** +$113,820 (STR-1073)
- **Largest Negative Residual:** -$164,775 (STR-1017)

A mean residual near zero confirms the model is unbiased on average. The standard deviation of ~$44K means predictions are typically within ±$44K of actual sales, which is reasonable for a retail forecasting model covering stores of very different sizes.

---

## Conclusion

The residual analysis reveals that while Model 3 explains 82% of sales variance, there remain meaningful unexplained differences at the individual store level. Stores with persistently large residuals — positive or negative — are the most valuable focus areas for leadership. They represent either unreplicable success or untapped potential that structured interventions could address.
