# Final Business Recommendation: Monthly Sales Driver Analysis

## Executive Summary

Based on regression analysis of 320 store-month observations across 50 retail locations and 4 months (January–April 2025), the leadership team now has a statistically validated picture of what is driving monthly sales. The final multiple regression model explains **82% of the variation in monthly sales**, giving us strong — though not infallible — evidence for targeted business action.

---

## 1. Which Factors Appear Most Strongly Associated with Monthly Sales?

The three strongest and most consistently significant drivers are:

### A. Footfall (Customer Visits) — Strongest Driver
- **Coefficient:** +$33.87 per additional visitor
- **Simple R-Squared (alone):** 0.7348 — footfall alone explains 73% of sales variance
- **P-value:** < 0.001 (extremely significant)
- **Business implication:** Stores with more visitors generate significantly more sales. A store going from 5,000 to 8,000 monthly visitors could see ~$101,000 more in monthly sales, all else equal.

### B. Inventory Availability — Underappreciated Driver
- **Coefficient:** +$2,691 per 1-percentage-point increase in availability
- **P-value:** < 0.001
- **Business implication:** A store improving its inventory availability from 80% to 90% could see approximately $26,910 more in monthly sales. Empty shelves directly translate to lost revenue.

### C. Marketing Spend — Positive but Modest ROI
- **Coefficient:** +$1.19 per $1 of marketing spend
- **P-value:** < 0.001
- **Business implication:** Marketing is a confirmed positive lever, but with a modest direct return. At face value, each $1 spent generates $1.19 in additional sales — a 19% gross margin on marketing investment before costs. The relationship is real but not dramatic.

### D. Region — South and West Outperform East
- **South vs East:** +$23,063/month (p = 0.002)
- **West vs East:** +$21,752/month (p = 0.001)
- **Business implication:** After controlling for footfall, marketing, and inventory, South and West region stores still generate significantly more sales than East region stores. This points to structural advantages — possibly higher local purchasing power, different demographics, or stronger brand presence in those regions.

### E. Store Type — Airport Stores Lead, Residential Stores Lag
- **Residential vs Airport:** -$36,787/month (p < 0.001) — the largest gap
- **High Street vs Airport:** -$22,380/month (p = 0.019)
- **Mall vs Airport:** -$10,779/month (p = 0.271 — not significant)
- **Business implication:** Airport stores outperform other formats significantly, likely due to captive audiences and higher average transaction values. Residential stores are the weakest format and this disadvantage cannot be explained away by footfall or marketing alone.

---

## 2. Which Variables Should Leadership Focus On?

### High Priority — Act Now
| Variable | Action |
|---|---|
| **Footfall** | Invest in footfall-generating tactics: local events, partnerships, loyalty programmes, improved signage, digital-to-physical marketing. Even small footfall increases have large sales impacts. |
| **Inventory Availability** | Audit stores with below-85% availability. Improve replenishment cycles, demand forecasting, and supplier reliability. This is a controllable lever with a clear financial return. |
| **Marketing Spend** | Maintain consistent investment. The return is positive. Consider redistribution to higher-footfall or higher-potential stores rather than uniform allocation. |

### Medium Priority — Monitor and Investigate
| Variable | Action |
|---|---|
| **Region (South/West vs East)** | Investigate why East region stores underperform structurally. Is it demographic, competitive, or operational? Consider whether East stores need a different strategy or additional investment. |
| **Store Type (Residential)** | Review whether Residential stores are appropriately resourced. Consider enhanced community marketing, local partnerships, or format adjustments for the lowest-performing Residential stores. |

---

## 3. Which Variables Should NOT Be Over-Interpreted?

| Variable | Reason for Caution |
|---|---|
| **avg_discount_pct** | Not statistically significant in simple regression (p = 0.186). Discounting does not appear to reliably drive total sales — increasing discounts may reduce revenue per unit without meaningfully growing volume. Do not use discounting as a primary growth lever. |
| **customer_rating** | Not statistically significant (p = 0.647). While customer satisfaction matters for long-term loyalty, it does not appear to be a reliable short-term sales driver in this dataset. Could reflect rating measurement issues or delayed effects. |
| **holiday_flag** | Not included in the multiple regression as a significant enough standalone lever. Holidays affect footfall, which is already captured. |
| **competitor_distance_km** | Not included in the final model. Competitor proximity may matter, but the effect is not cleanly separable in this dataset. |
| **region_North** | The coefficient is positive (~$11,715 vs East) but not statistically significant (p = 0.110). Do not make major investment decisions based on a North region advantage — the data does not strongly support this. |
| **store_Mall** | Similar to Airport stores after controlling for other factors (p = 0.271). Mall stores should not be evaluated negatively based on format alone. |

---

## 4. What Business Action Would We Recommend?

### Immediate Actions (Next Quarter)

1. **Footfall Acceleration Programme:** Launch a targeted footfall-growth initiative across the bottom 20% of stores ranked by monthly footfall. Focus on East region stores, which already underperform structurally. Budget for local marketing, events, and digital campaigns tied to in-store traffic.

2. **Inventory Availability Audit:** Set a minimum inventory availability target of 90% for all stores. Identify stores below this threshold and prioritise them for supply chain intervention. Every percentage point gained is worth ~$2,700 in monthly sales.

3. **Marketing Spend Review:** Reallocate marketing budget toward stores with high footfall potential but low current spend (or high-negative residual stores that should be selling more given their profile). Uniform spend across all stores is likely suboptimal.

4. **Best-Practice Deep Dive on Positive Outliers:** Investigate stores STR-1073, STR-1028, and STR-1026 — which are outperforming their predicted sales by over $100,000 — to understand what operational or managerial practices are driving this and whether they can be codified and scaled.

5. **Performance Review on Negative Outliers:** Conduct store-level operational reviews for STR-1017, STR-1023, and STR-1012 — which are underperforming predictions by over $100,000. Identify whether the gap is due to conversion issues, product mix, local competition, or service quality.

### Strategic Actions (Next 6–12 Months)

6. **Regional Strategy Review:** Commission a study of why East region stores structurally underperform South and West. Consider whether East stores need format changes, different product ranges, or increased local marketing investment.

7. **Residential Store Strategy:** Given the ~$36,787/month gap between Residential and Airport stores, develop a targeted Residential store playbook. Not all Residential locations are alike — focus resources on those with high footfall potential that are currently underperforming.

---

## 5. Risks and Limitations Leadership Should Keep in Mind

| Risk | Explanation |
|---|---|
| **Temporal limitation** | The dataset covers only January–April 2025. Holiday seasons, back-to-school periods, and weather effects are not represented. Findings should be validated against full-year data before making large capital commitments. |
| **Omitted variable bias** | Key factors not in the dataset — local competition quality, store age, manager tenure, and customer demographics — may explain residual variance. A store that looks underperforming may face structural barriers not visible in this data. |
| **Multicollinearity** | Footfall, marketing spend, and store type are likely correlated with each other. High condition numbers (1.06e+06) in the multiple regression suggest some coefficient estimates may be less stable than they appear. |
| **Outlier influence** | A few stores with unusually high marketing spend (e.g., >$150,000/month) may distort the marketing coefficient. The marketing ROI finding should be interpreted carefully. |
| **Sample size per store type** | There are only 4 months of data per store. Store-level averages based on 4 observations are not reliable for individual store decisions — use the model for directional guidance, not as a precise individual store forecast. |

---

## 6. Why Regression Shows Association, Not Causation

The regression model shows that footfall, marketing spend, and inventory availability are **statistically associated** with higher monthly sales. It does not prove that increasing any of these will *cause* sales to rise.

**Why this matters:**

- **Reverse causation:** High-performing stores may attract more marketing investment precisely *because* they are already doing well — not the other way around.
- **Confounding variables:** A store in a premium shopping district will naturally have high footfall *and* high sales. The model may be capturing location quality through footfall rather than proving that engineering footfall lifts sales.
- **Selection effects:** Airport stores are inherently different environments (captive audiences, higher spending power) from Residential stores. Dummy variables capture the *outcome* of this difference, not the mechanism.

**Practical implication:** Treat regression findings as a starting point for hypothesis-generation and targeted pilot programmes, not as a guarantee of returns. Before reallocating significant budget, run controlled pilots in comparable stores — test whether increasing footfall in East Residential stores through specific campaigns actually delivers the $33.87/visit return the model suggests.

---

## Summary

| Priority | Factor | Recommended Action |
|---|---|---|
| 🔴 High | Footfall | Drive foot traffic, especially in East and Residential stores |
| 🔴 High | Inventory Availability | Target 90%+ availability across all stores |
| 🟡 Medium | Marketing Spend | Optimise allocation; maintain investment |
| 🟡 Medium | Regional Performance | Investigate East underperformance structurally |
| 🟢 Monitor | Store Type | Review Residential strategy; Airport stores as benchmark |
| ⚪ Avoid over-indexing | Discounting, Customer Rating | Not statistically significant short-term sales drivers |

The data is clear: the stores that attract the most visitors, keep their shelves stocked, and invest in marketing — while benefiting from the right region and format — generate substantially more monthly sales. These are the levers leadership can act on.
