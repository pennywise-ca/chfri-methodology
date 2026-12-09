# Chapter 4: Macroeconomic Stress-Testing Framework, Asymmetric Stagflation, and Regional Vulnerability Heterogeneity

**Author:** Jeremy Pillon, CFP®  
**Study:** Canadian Household Financial Resilience Study (CHFRI) | Pennywise 2.0 (`bepennywise.co`)  
**Publication:** *The Resilience Index* (`theresilienceindex.substack.com`)  
**Repository:** `pennywise-ca/chfri-methodology`  
**Version:** `v1.0` (Anchored to Q4 2026 Pre-December Anchor, as of November 30, 2026)  

---

## Abstract

Aggregate debt-service ratios routinely published by central banks and commercial institutions suffer from severe **Dilution Bias**, averaging debt-free homeowners and renters alongside highly leveraged recent mortgagees. This chapter formalizes the CHFRI **Dual DSR Reporting Standard**—contrasting Unconditional Population DSR (**21.51%**) against Conditional Active-Debtor DSR, where the **25–34** age cohort exhibits a right-tail mean of **77.7%** against a median of **9.8%**, while the **35–44** cohort carries the nation's peak aggregate annual debt-service burden (**$67.6B**) and a bifurcated active-debtor DSR of **23.68%** versus **20.89%** unconditional under 7.50% renewal stress. Building on this life-stage segmentation, we specify the multi-factor CHFRI stress-testing matrix across interest rate shocks (`4.40%` FP Canada 2026 PAG, `5.50%` CHFRI contractual renewal benchmark, `7.50%` OSFI qualifying rate, and `+200 bps`), after-tax income contractions (`-10%` to `-25%`), and **Asymmetric Stagflation**, which drives active household cash deficits ($\text{RDS}_i < 0$) to **32.56%** nationally. Finally, we demonstrate how regional Market Basket Measure (MBM) cost rigidity across all **26 Standard Geographical Classification (SGC) strata** bifurcates macro shock transmission between leverage-dominated urban corridors and subsistence-constrained regions.

---

## 4.1 Eliminating Dilution Bias: Unconditional vs. Conditional DSR

In institutional macro-reporting, household debt burdens are typically summarized using a single population-wide average. Because roughly one-third of Canadian households rent and a substantial share of older homeowners hold mortgage-free principal residences, pooling non-debtors with active borrowers mathematically dilutes solvency strain.

To eliminate **Dilution Bias**, every CHFRI empirical release enforces strict **Dual DSR Reporting**:

1. **Unconditional Population DSR ($\text{DSR}_{\text{pop}}$):** Computed across the entire household population ($i \in \Omega$), including households with zero liabilities. Across the baseline panel, this diluted macro average stands at **21.51%** (and **20.89%** within the 35–44 cohort under 7.50% renewal stress).
2. **Conditional Active-Debtor DSR ($\text{DSR}_{\text{active}}$):** Computed strictly across the active borrower subset ($\Omega_D = \{i \in \Omega : M_i + C_i > 0\}$):

$$\text{DSR}_{\text{active}, i} = \frac{M_i \cdot K(r_{\text{quoted}}) + C_i \cdot r_{c, i}}{Y_{\text{net}, i}} \quad \forall \, i \in \Omega_D$$

Life-stage segmentation exposes two distinct structural vulnerabilities hidden by population-wide averages:

* **Extreme Right-Tail Skewness at Ages 25–34:** Within the **25–34** cohort, conditional active-debtor mean after-tax DSR reaches **77.7%** compared to a median of **9.8%**, driven by recently originated high-ratio mortgages in high-cost metropolitan markets.
* **Peak Systemic Carrying Concentration at Ages 35–44:** Under the `7.50%` qualifying shock ($K = 8.7801\%$ under semi-annual compounding per *Interest Act* s. 6), the **35–44** cohort carries the single largest aggregate annual debt-service burden in Canada at **$67.6B** (ahead of **45–54** at **$56.8B** and **25–34** at **$39.0B**), with an active-debtor DSR of **23.68%** versus **20.89%** unconditional.

![Figure 4.1: Eliminating Zero-Debt Dilution Bias & Life-Stage Carrying Concentration](../assets/fig_04_dilution_bias_cohorts.png)

*Figure 4.1: Left panel contrasts Unconditional Population DSR (21.51% national; 20.89% at ages 35–44) against Conditional Active-Debtor DSR (23.68% at ages 35–44) and highlights the 25–34 cohort's right-tail divergence (77.7% mean vs. 9.8% median). Right panel displays aggregate annual debt-carrying volume by age cohort under 7.50% renewal stress ($67.6B peak at ages 35–44).*

---

## 4.2 The Multi-Factor Macroeconomic Stress Matrix

Household insolvency rarely stems from a single isolated macro variable. Rather, recessions and inflation cycles transmit simultaneously through three balance-sheet channels: borrowing costs ($r_{\text{quoted}}$), after-tax labor earnings ($Y_{\text{net}, i}$), and essential cost-of-living inflation ($\text{MBM}_{r, i}$). Crucially, the CHFRI separates **contractual payment shock** (which hits all renewing fixed-rate borrowers regardless of lender switching) from **qualification lock-in** under OSFI Guideline B-20 (which binds refinancing, debt consolidation, amortization extensions, and HELOC restructuring even after OSFI's November 21, 2024 uninsured straight-switch MQR exemption).

For any stress scenario $\mathcal{S} = (\Delta r, \delta_Y, \delta_{\text{MBM}}, \delta_{\text{HPI}})$, stressed Real Discretionary Surplus is defined as:

$$\text{RDS}_i^{(\mathcal{S})} = Y_{\text{net}, i}(1 + \delta_Y) - \left[ M_i \cdot K(r_0 + \Delta r) + C_i \cdot r_{c, i}^{(\mathcal{S})} \right] - \text{MBM}_{r, i}(1 + \delta_{\text{MBM}}) - \text{Carry}_{\text{housing/rental}, i}$$

Simultaneously, collateral shock $\delta_{\text{HPI}} \in [-0.40, 0]$ recalculates enforceable HELOC liquidity $H_{i, \text{new}}^{(\mathcal{S})}$ under OSFI Guideline B-20 (`65%` standalone revolving LTV / `80%` combined CLTV cap).

### Table 4.1: Multi-Factor CHFRI Macroeconomic Stress Matrix (Q4 2026 Pre-December Anchor)

| Stress Regime | Rate Parameter ($\Delta r$ / Rate) | Real Income Shock ($\delta_Y$) | MBM Inflation Shock ($\delta_{\text{MBM}}$) | HPI Shock ($\delta_{\text{HPI}}$) | Verified CHFRI Outcome |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Q4 2026 Macro Baseline** | `2.50%` BoC / `4.70%` Prime | `0%` | `3.1%` Oct 2026 CPI baseline | `0%` | **`15.43%`** Active Cash Deficit ($\text{RDS}_i < 0$) |
| **FP Canada 2026 PAG Benchmark** | `4.40%` long-term borrowing rate | `0%` | `2.10%` CPI / `3.10%` shelter | `0%` | Long-horizon planning sensitivity benchmark |
| **CHFRI Contractual Renewal** | `5.50%` 5-year fixed renewal | `0%` | Baseline | `0%` | Contractual payment-shock baseline |
| **OSFI Statutory Renewal Shock** | `7.50%` Qualifying ($K = 8.7801\%$) | `0%` | Baseline | `0%` | **`23.53%`** Active Cash Deficit ($\text{RDS}_i < 0$) |
| **Severe Interest Rate Shock** | `+200 bps` incremental rate shock | `0%` | Baseline | `0%` | **`25.18%`** Active Cash Deficit ($\text{RDS}_i < 0$) |
| **Severe Collateral Contraction** | Baseline | `0%` | Baseline | `-30%` HPI | **`6.54%`** National HELOC Covenant Freeze Rate |
| **Recessionary Income Shock** | `+100` to `+300 bps` | `-10%` to `-25%` | Baseline | `-15%` to `-30%` | Rapid compression of $\text{MLE}_i$ into Stage 3/4 |
| **Asymmetric Stagflation** | Rate renewal shock | `-10%` Real Income | `+5%` p.a. MBM shock | `-30%` HPI | **`32.56%`** Active Cash Deficit ($\text{RDS}_i < 0$) |

---

## 4.3 Asymmetric Stagflation and the Model-Derived Bridging Horizon

Among all modeled regimes, **Asymmetric Stagflation**—combining a `-10%` real after-tax income shock with elevated renewal rates and `+5%` p.a. MBM living-cost inflation—produces the steepest non-linear deterioration in Canadian household solvency, pushing **32.56%** of households into negative Real Discretionary Surplus ($\text{RDS}_i < 0$).

The transmission is mathematically asymmetric because household obligations are **downwardly rigid**:

* **Nominal Debt Rigidity:** Amortized mortgage payments fixed under semi-annual compounding (*Interest Act* s. 6) do not adjust downward when real wages decline.
* **Subsistence Floor Rigidity:** Regional MBM expenditures (shelter, food, clothing, transportation, communications, and other necessities; `$25,400` single-person / `$50,800` four-person reference family in 2026 baseline CAD) exhibit near-zero short-term price elasticity; families cannot cut essential calories or heating bills proportionally to offset a `150–300 bps` renewal jump.
* **Double-Sided Liquidity Compression:** Rising MBM costs simultaneously widen the monthly cash deficit ($|\text{RDS}_i / 12|$) *and* shorten the **12–24 month model-derived liquidity-bridging horizon** ($\text{MLE}_i$), accelerating transition from Stage 1 cash/TFSA drawdown (`0%` haircut) into Stage 2 revolving credit (`21.99%` APR dynamic compounding, $\text{MLE}_{\text{dynamic}}$) and Stage 3 RRSP/RRIF liquidation (`10%`/`20%`/`30%` withholding outside Quebec under *Income Tax Regulations* s. 103) well before 90-day mortgage arrears register in institutional credit-bureau reporting (consistent with Bank of Canada Staff Analytical Note 2026-3).

---

## 4.4 Regional Vulnerability Heterogeneity Across 26 SGC Strata

National averages conceal sharp structural divergence across Canada's **26 Standard Geographical Classification (SGC) strata** (**20 Census Metropolitan Areas**, **5 regional rural/non-CMA strata**, and national aggregation), calibrated to Statistics Canada's **2023-base Market Basket Measure** (Table `11-10-0066-01`, incorporating the **December 23, 2025** revision to the 2024 Toronto food and total thresholds and the distinct **Nunavut** northern reference-family definition). Regional resilience bifurcates along two distinct vulnerability axes:

1. **Leverage-Dominated Corridors (Greater Toronto Area, Metro Vancouver, Victoria, Hamilton):** High price-to-income multiples drive elevated mortgage principal ($M_i$) relative to net income ($Y_{\text{net}, i}$). Households in these corridors exhibit acute sensitivity to **interest rate shocks** ($\Delta r$) and **collateral contractions** ($\delta_{\text{HPI}}$), concentrating OSFI B-20 HELOC covenant freezes and Stage 2 revolving-credit bridging exposure.
2. **MBM-Constrained Strata (Atlantic, Prairie, and Non-CMA Rural Regions):** Lower nominal real estate valuations moderate pure mortgage-rate sensitivity, but lower median after-tax incomes sit much closer to the regional MBM subsistence floor. Consequently, these strata experience rapid cash-flow insolvency under **essential cost-of-living inflation ($\delta_{\text{MBM}}$)** and **labor-income shocks ($\delta_Y$)** even where housing combined loan-to-value ratios remain below `80%`.

![Figure 4.2: Asymmetric Stagflation Cliff & Regional Shock Transmission Across Canada](../assets/fig_04_stagflation_regional_matrix.png)

*Figure 4.2: Left panel tracks active cash-deficit incidence ($\text{RDS}_i < 0$) across macro stress regimes from the Q4 2026 Pre-December Baseline (15.43%) to Asymmetric Stagflation (32.56%). Right panel maps regional shock sensitivity across representative SGC strata, separating leverage-dominated urban corridors from MBM-constrained regions.*

---

## References

* Bank of Canada. (2026). *Financial Stability Report — Household Indebtedness and Debt-Service Indicators*. Ottawa, ON: Bank of Canada.
* FP Canada & Institute of Financial Planning. (2026). *2026 Projection Assumption Guidelines* (effective April 30, 2026). Toronto, ON / Montréal, QC: FP Canada Standards Council & IFP.
* Office of the Superintendent of Financial Institutions (OSFI). (2024). *Guideline B-20: Residential Mortgage Underwriting Practices and Procedures* (including November 21, 2024 uninsured straight-switch MQR exemption). Ottawa, ON: OSFI.
* Statistics Canada. (2024). *Survey of Financial Security (SFS), 1999–2023 Public-Use Microdata Files* (Catalogue `13M0006X`). Ottawa, ON: Statistics Canada.
* Statistics Canada. (2026). *Market Basket Measure (MBM) Thresholds for the Reference Family by Market Basket Measure Region* (Table `11-10-0066-01`, 2023-base, reflecting December 23, 2025 Toronto threshold revision). Ottawa, ON: Statistics Canada.
* Zhao, Y., Xiao, X., & Witts, J. (2026). *Mortgage Renewals and Household Financial Stress in Canada* (Bank of Canada Staff Analytical Note 2026-3). Ottawa, ON: Bank of Canada.
