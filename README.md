# superstore-pricing-margin-turnaround
# Commercial Pricing Strategy, Promotional ROI & Margin Turnaround (US Superstore)

An end-to-end commercial analytics and financial modeling project diagnosing promotional profit leakage across **9,994 retail order lines ($2.30M revenue)**, proving discount inelasticity via Log-Log OLS econometrics, segmenting **793 customer accounts**, and modeling a margin turnaround in a dynamic **3-Scenario Excel P&L Simulator**.

---

## Executive Summary

While US Superstore generated **$2.30M in net sales**, overall operating profitability sat at just **12.5% ($286.4K EBIT)**. Through SQL P&L diagnostics, Python econometrics, and Excel scenario modeling, this project demonstrates that:

1. **Deep discounting (>20%) is the primary profit leak:** 1,393 deeply discounted order lines generated **-$135.4K in net losses (-37.3% margin)**, eroding profitability compared to controlled/non-discounted orders (**+21.8% combined margin**).
2. **Discounts do not drive statistically significant volume lift:** Log-Log OLS regression across all 17 sub-categories proved that price and discount explain **<2.5% of order quantity variance ($R^2 \le 0.024$)**, with **16 of 17 sub-categories** showing $p > 0.05$ for discount elasticity.
3. **19.5% of customer accounts are unprofitable:** Account-level segmentation identified **8.6% Margin Dilutive** high-revenue accounts and **11.0% Bleeders** requiring immediate pricing guardrails.
4. **Capping discounts at 20% unlocks +683 bps margin expansion:** Under the Base Case scenario (20% max discount cap, 3.6% modeled volume churn), net EBIT increases by **+$177.1K** (from **$286.4K to $463.5K**) while retaining **96.4% of baseline unit volume**.

---

## Project Architecture & Methodology

### 1. Commercial P&L Diagnostic (SQL / SQLite)
Bucketed all 9,994 transactions into discount tiers to isolate margin erosion and rank sub-category leakage:

| Discount Band | Order Lines | Net Sales | Net Profit (EBIT) | Net Margin % |
| :--- | :---: | :---: | :---: | :---: |
| **0% (No Discount)** | 4,798 | $1,087,908 | +$320,988 | +29.5% |
| **1% – 20% (Controlled)** | 3,803 | $846,522 | +$100,785 | +11.9% |
| **>20% (Deep Discount)** | 1,393 | $362,770 | **-$135,376** | **-37.3%** |
| **Total** | **9,994** | **$2,297,201** | **$286,397** | **12.5%** |

* **Top Profit Leakage Drivers (>20% discount):** Binders (-$38.5K), Tables (-$30.7K), Machines (-$29.6K), and Bookcases (-$11.1K).

### 2. Log-Log Price & Discount Elasticity Modeling (Python `statsmodels`)
Estimated constant-elasticity demand models for each of the 17 sub-categories using Ordinary Least Squares (OLS) with **HC3 heteroscedasticity-robust standard errors**:

$$\ln(\text{Quantity}_i) = \beta_0 + \beta_1 \ln(\text{Net Unit Price}_i) + \beta_2 \cdot \text{Discount}_i + \epsilon_i$$

* **Finding:** Demand is price-inelastic across the catalog. Zero sub-categories showed a statistically significant positive volume lift from discounting ($p > 0.05$ across all positive discount coefficients; the lone $p < 0.05$ category, Storage, had a negative discount beta of `-0.427`).

### 3. 2x2 Strategic Value Matrix (793 Customer Accounts)
Rolled up transaction lines to the unique customer level and segmented accounts across Median Revenue and Break-Even EBIT (`$0`):

| Segment | Share of Accounts | Profile | Commercial Action |
| :--- | :---: | :--- | :--- |
| **Core Champions** | 41.5% | High Revenue, Positive EBIT | Protect with loyalty/service perks; avoid unnecessary discounting |
| **Growth Potential** | 39.0% | Low Revenue, Positive EBIT | Expand wallet share via cross-selling and bundles |
| **Margin Dilutive** | 8.6% | High Revenue, Negative EBIT | Enforce 20% discount cap and renegotiate pricing terms |
| **Bleeders** | 11.0% | Low Revenue, Negative EBIT | Remove deep discounts, set minimum order values, or let churn |

### 4. Dynamic 3-Scenario P&L Simulator (MS Excel)
Built a 3-tab executive financial model (`Baseline_Data`, `Assumptions_control`, `PnL_Simulator`) using a live `CHOOSE` scenario toggle (`1 = Conservative`, `2 = Base Case`, `3 = Aggressive`):

| P&L Metric | Baseline | Base Case Simulated (20% Cap) | Variance / Impact |
| :--- | :---: | :---: | :---: |
| **Total Units** | 37,873 | 36,510 | **96.4% Retained** |
| **Gross Revenue** | $2,863,935 | $2,760,833 | -$103,102 |
| **Total Discounts** | $566,734 | $358,908 | -$207,826 |
| **Net Sales** | $2,297,201 | $2,401,925 | +$104,724 |
| **COGS** | $2,010,804 | $1,938,415 | -$72,389 |
| **Net EBIT (Profit)** | **$286,397** | **$463,510** | **+$177,113** |
| **EBIT Margin (%)** | **12.5%** | **19.3%** | **+683 bps** |

---

## Repository Structure

```text
├── project1.ipynb                 # Full SQL diagnostic, Log-Log OLS elasticity & 2x2 segmentation notebook
├── Superstore_PnL_Simulator.xlsx  # Interactive 3-Scenario Excel P&L Simulator
└── README.md                      # Project overview & executive findings
