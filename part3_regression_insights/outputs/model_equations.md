# Model Equations and Coefficient Explanations

## Simple Regression Equations

### Model 1 – Footfall

```
monthly_sales = 447,699.03 + 35.6415 × footfall
```

**Intercept (447,699.03):**  
This is the estimated baseline monthly sales when footfall equals zero. It is not practically meaningful (no store operates with zero visitors), but it anchors the regression line mathematically.

**Coefficient for footfall (35.6415):**  
For every additional customer visit (one unit increase in footfall), monthly sales are expected to increase by approximately $35.64. If a store increases its monthly footfall from 5,000 to 6,000 visitors, the model predicts an additional ~$35,641 in monthly sales.

**R-Squared: 0.7348**  
Footfall alone explains 73.5% of the variation in monthly sales. This is a strong relationship.

**P-value: < 0.001**  
The footfall coefficient is highly statistically significant — there is essentially no chance this relationship occurred by random chance.

---

### Model 2 – Marketing Spend

```
monthly_sales = 567,463.56 + 2.0519 × marketing_spend
```

**Intercept (567,463.56):**  
Estimated monthly sales when marketing spend is zero. Not practically interpreted in isolation.

**Coefficient for marketing_spend (2.0519):**  
For every additional $1 spent on marketing, monthly sales are expected to increase by approximately $2.05. A $10,000 increase in marketing budget would correspond to ~$20,500 in additional monthly sales on average.

**R-Squared: 0.1574**  
Marketing spend alone explains only 15.7% of variance in monthly sales. This confirms marketing is a contributing factor but not the primary driver.

**P-value: < 0.001**  
Statistically significant, but the low R-squared means statistical significance does not imply practical dominance.

---

## Multiple Regression Equation (Final Model – Model 3)

```
monthly_sales = 163,537.38
              + 33.8657 × footfall
              + 1.1946 × marketing_spend
              + 2,690.93 × inventory_availability_pct
              + 11,715.02 × region_North
              + 23,062.76 × region_South
              + 21,752.27 × region_West
              − 22,380.34 × store_High Street
              − 10,778.59 × store_Mall
              − 36,787.13 × store_Residential
```

---

## Explanation of Each Coefficient

| Variable | Coefficient | Business Meaning |
|---|---|---|
| **Intercept** | 163,537.38 | Baseline monthly sales for an Airport store in the East region, when footfall, marketing spend, and inventory are all zero. Not directly actionable — mathematical anchor only. |
| **footfall** | +33.87 | Each additional customer visit adds ~$33.87 to monthly sales. The single largest driver. |
| **marketing_spend** | +1.19 | Each additional $1 of marketing budget adds ~$1.19 in monthly sales. ROI is positive but modest at the margin. |
| **inventory_availability_pct** | +2,690.93 | Each 1-percentage-point increase in inventory availability adds ~$2,691 to monthly sales. Keeping shelves stocked has a significant positive effect. |
| **region_North** | +11,715.02 | North region stores tend to sell ~$11,715 more per month than East region stores, all else equal. However, this is **not statistically significant** (p = 0.110) — the difference may be due to chance. |
| **region_South** | +23,062.76 | South region stores sell ~$23,063 more per month than East region stores on average. This is **statistically significant** (p = 0.002). |
| **region_West** | +21,752.27 | West region stores sell ~$21,752 more per month than East region stores on average. This is **statistically significant** (p = 0.001). |
| **store_High Street** | −22,380.34 | High Street format stores sell ~$22,380 less per month than Airport stores, all else equal. Significant (p = 0.019). |
| **store_Mall** | −10,778.59 | Mall stores sell ~$10,779 less per month than Airport stores on average. This is **not statistically significant** (p = 0.271) — Mall and Airport stores perform similarly once other factors are controlled. |
| **store_Residential** | −36,787.13 | Residential format stores sell ~$36,787 less per month than Airport stores on average. This is the **largest structural disadvantage**, and is highly significant (p < 0.001). |

---

## Dummy Variable Explanation

### What are dummy variables?

Categorical variables like `region` and `store_type` cannot be entered directly into a regression equation as text. Instead, they are converted into binary (0 or 1) indicator variables. For example, `region_South = 1` means the store is in the South; `region_South = 0` means it is not.

### Reference Categories

To avoid multicollinearity (the "dummy variable trap"), one category from each group must be **omitted** and treated as the baseline for comparison.

**Region — Reference Category: East**  
The East region is used as the reference. Coefficients for North, South, and West show how those regions compare to East, holding all other variables constant.

**Store Type — Reference Category: Airport**  
Airport stores are used as the reference. Coefficients for High Street, Mall, and Residential show how those formats compare to Airport stores.

### Why Airport as reference?

Airport stores represent a distinct, high-footfall, captive-audience format. Using them as the reference allows leadership to see how other store types perform relative to this benchmark. The choice of reference category does not affect model fit — only interpretation of individual coefficients.

### Which category was omitted?

- **Region:** `region_East` omitted (4 categories → 3 dummies created: North, South, West)
- **Store type:** `store_Airport` omitted (4 categories → 3 dummies created: High Street, Mall, Residential)

---

## Final Model Selected

**Model 3 – Multiple Regression** is the final model.

**Reason for selection:**
- Highest R-Squared (0.8237) and Adjusted R-Squared (0.8184) — explaining 82% of variance in monthly sales
- All core predictors (footfall, marketing_spend, inventory_availability_pct) are statistically significant
- Includes structural context (region and store type) through dummy variables
- Provides the most comprehensive and actionable foundation for business decisions

**Business language summary:**  
The best explanation of what drives monthly sales in this retail chain comes down to three operational factors — how many people visit the store, how much is invested in marketing, and how well-stocked the shelves are — plus two structural factors: which region the store is in (South and West outperform East), and what format the store takes (Airport stores lead, Residential stores lag significantly).
