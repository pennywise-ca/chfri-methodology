# Chapter 3: Empirical Data Architecture, Student's *t*-Copula Microsimulation, and CES Index Construction

**Author:** Jeremy Pillon, CFP®  
**Study:** Canadian Household Financial Resilience Study (CHFRI) | Pennywise 2.0 (`bepennywise.co`)  
**Publication:** *The Resilience Index* (`theresilienceindex.substack.com`)  
**Repository:** `pennywise-ca/chfri-methodology`  
**Version:** `v1.0` (Anchored to Q4 2026 Pre-December Anchor, as of November 30, 2026)  

---

## Abstract

Evaluating household solvency across heterogeneous metropolitan markets requires microdata that jointly capture income flows, liquid buffers, mortgage leverage, and regional subsistence floors without violating respondent confidentiality. Because public-use household wealth surveys are released as periodic repeated cross-sections rather than continuous household panels, static cross-tabulations cannot track real-time balance-sheet shock transmission across macro cycles. This chapter formalizes the three-tier empirical architecture of the Canadian Household Financial Resilience Index (CHFRI): (1) harmonization of six repeated cross-sectional waves of Statistics Canada's Survey of Financial Security (`13M0006X`, $N_{\text{SFS}} = 72,295$, 1999–2023) deflated to constant 2026 Canadian dollars; (2) generation of a macro-calibrated synthetic population vault ($N_{\text{syn}} = 500,000$ economic families across 26 Standard Geographical Classification strata, validated at parity with a $100,000$-profile benchmark batch) via a multivariate Student's *t*-copula ($\nu = 4$) grounded in Sklar's (1959) theorem; and (3) non-compensatory composite index aggregation via a Constant Elasticity of Substitution (CES) harmonic mean ($\rho = -1.0$) protected by an explicit harmonic floor guard ($\epsilon = 1.0 > 0$).

---

## 3.1 Repeated Cross-Sectional Empirical Foundation (`1999–2023`)

The empirical backbone of the CHFRI comprises **six harmonized repeated cross-sectional waves** of Statistics Canada's Survey of Financial Security (SFS, Catalogue `13M0006X`): **1999, 2005, 2012, 2016, 2019, and 2023**, yielding a pooled sample of $N_{\text{SFS}} = 72,295$ economic family records (with the 2025 SFS wave scheduled for release by February 2027). Because the SFS is a repeated cross-sectional survey rather than a continuous longitudinal panel tracking identical households across decades, all inter-wave comparisons are standardized using survey weights (`PWEIGHT`) and stratified across seven life-stage age cohorts (`Under 25`, `25–34`, `35–44`, `45–54`, `55–64`, `65–74`, and `75+`).

To eliminate nominal price distortion across the 24-year SFS observation window and align historical balance sheets with the **Q4 2026 Pre-December Anchor (as of November 30, 2026)**, all dollar-denominated flow and stock variables are deflated to **constant 2026 Canadian dollars** using Statistics Canada's All-Items Consumer Price Index (Table `18-10-0004-01`, October 2026 YoY inflation anchor `3.1%`):

$$X_{i, 2026} = X_{i, t} \times \frac{\text{CPI}_{2026}}{\text{CPI}_t}$$

Sentinel missing-value codes (`999999996`–`999999999`) are stripped prior to deflation, and gross household asset taxonomy is partitioned strictly into liquid non-registered buffers (cash, demand deposits, GICs, TFSA), market-valued registered retirement assets ($\text{RRSP}_i + \text{RRIF}_i$), employer pension commuted values, and principal-residence/investment real estate.

---

## 3.2 Regional Stratification and Subsistence Floor Calibration (`26 SGC Strata`)

National averages obscure severe cost-of-living divergence across Canadian housing and labor markets. Each synthetic economic family $i$ is assigned to one of **26 Standard Geographical Classification (SGC) strata**, spanning **20 major Census Metropolitan Areas (CMAs)**, **5 regional rural/non-CMA strata** (Atlantic, Quebec, Ontario, Prairies, and British Columbia), and the national benchmark aggregate.

Regional non-discretionary living costs ($\text{MBM}_{r, i}$) are calibrated directly to Statistics Canada's **2023-base Market Basket Measure (MBM)** (Table `11-10-0066-01`), incorporating the **December 23, 2025** Statistics Canada revision to the 2024 Toronto food and total thresholds and preserving the distinct **Nunavut** northern reference-family structure (two adults and three children plus the *Inuusiqattiarniq* cultural component) in northern territorial extensions. Equivalized subsistence thresholds scale by household size $n_i$ via the square-root equivalence rule anchored to `$25,400` for a single-person household and `$50,800` for a four-person reference family in 2026 CAD:

$$\text{MBM}_{r, i} = \text{MBM}_{r, \text{ref}} \times \sqrt{\frac{n_i}{4}}$$

---

## 3.3 Multivariate Student's *t*-Copula Microsimulation ($N_{\text{syn}} = 500,000$)

Standard Gaussian simulation models underestimate systemic household fragility because normal copulas exhibit zero asymptotic tail dependence ($\lambda_L = \lambda_U = 0$), artificially decoupling extreme mortgage leverage from depleted liquid reserves during recessions. Invoking **Sklar's (1959) Theorem** (*Annales de l'ISUP*, VIII(3), 229–231; HAL `hal-04094463`), any $d$-dimensional joint distribution $F(x_1, \dots, x_d)$ with continuous marginals $F_1, \dots, F_d$ admits a unique copula representation:

$$F(x_1, \dots, x_d) = C\big(F_1(x_1), \dots, F_d(x_d)\big)$$

The CHFRI parameterizes $C(\cdot)$ as a **multivariate Student's *t*-copula with $\nu = 4$ degrees of freedom** and Ledoit–Wolf shrinkage correlation matrix $\Sigma$, generating $N_{\text{syn}} = 500,000$ synthetic economic family profiles (validated at statistical parity against a $100,000$-profile benchmark batch). Lower degrees of freedom ($\nu = 4$) capture heavy-tailed co-movement—ensuring that households experiencing high debt-to-income ratios simultaneously exhibit realistic right-skewed probabilities of thin emergency cash buffers and elevated HELOC utilization.

![Figure 3.1: Student's t-Copula (df = 4) Joint Tail Dependence & SFS Marginal Fidelity](../assets/fig_03_copula_tail_dependence.png)

*Figure 3.1: Left panel illustrates joint tail clustering in the high-leverage / low-liquidity distress quadrant captured by the Student's t-copula ($\nu = 4$) relative to a zero-tail-dependence Gaussian copula. Right panel confirms marginal median parity between the pooled StatCan SFS cross-sections ($N_{\text{SFS}} = 72,295$) and the $N_{\text{syn}} = 500,000$ synthetic vault in constant 2026 CAD.*

---

## 3.4 Macro-Anchor Calibration (`Q4 2026 Pre-December Anchor`)

To bridge historical SFS waves to current household balance-sheet conditions without conflating long-term planning guidelines with prevailing contract rates, the synthetic vault is calibrated to the **Q4 2026 Pre-December Anchor (as of November 30, 2026)**:

* **Policy & Prime Rate Anchor:** `2.50%` Bank of Canada overnight target rate and `4.70%` commercial Prime rate (pre-December 9, 2026 policy decision), paired with `3.1%` October 2026 All-Items CPI YoY inflation.
* **National Balance Sheet Accounts (NBSA) Anchor:** Q2 2026 Statistics Canada NBSA benchmarks (`14.52%` aggregate household debt-service ratio and `$19.1T` aggregate household net worth).
* **Contractual Renewal vs. Planning Benchmarks:** Prevailing 5-year fixed renewal stress is anchored at `5.50%` (CHFRI contractual benchmark) and `7.50%` (OSFI Guideline B-20 Minimum Qualifying Rate, $K = 8.7801\%$ under semi-annual compounding per *Interest Act* s. 6), kept cleanly distinct from the joint FP Canada / Institute of Financial Planning **2026 Projection Assumption Guidelines** (`4.40%` long-term borrowing rate, `2.10%` inflation, `3.10%` shelter growth).

---

## 3.5 Non-Compensatory CES Harmonic Aggregation ($\rho = -1.0$, $\epsilon = 1.0$)

Additive composite financial indices allow high illiquid real estate equity to offset near-zero emergency liquidity—reproducing the exact balance-sheet illusion the CHFRI is designed to eliminate. Following composite indicator theory, the CHFRI aggregates normalized pillar scores $s_{i, j} \in [0, 100]$ across Solvency, Cash-Flow Surplus, and Liquidity Runway using a **Constant Elasticity of Substitution (CES) harmonic aggregator** ($\rho = -1.0$) protected by an explicit **harmonic floor guard ($\epsilon = 1.0 > 0$)**:

$$\text{CHFRI}_i = \left( \sum_{j=1}^{M} w_j \, \max(s_{i, j}, \epsilon)^{\rho} \right)^{1/\rho}, \qquad \rho = -1.0, \; \epsilon = 1.0, \; \sum_{j=1}^{M} w_j = 1$$

Setting $\rho = -1.0$ imposes strong diminishing substitutability: a household with high home equity ($s_{\text{solv}} = 90$) but depleted cash reserves ($s_{\text{liq}} = 10$) receives a composite score of **18.0 / 100** rather than a misleading linear average of **50.0 / 100**, while the harmonic floor guard ($\epsilon = 1.0$) prevents degenerate division-by-zero collapse when a single pillar approaches zero.

![Figure 3.2: Non-Compensatory CES Harmonic Aggregation vs. Additive Linear Scoring](../assets/fig_03_ces_aggregation_surface.png)

*Figure 3.2: Left panel contrasts iso-resilience contours for a target score of 35 under additive linear averaging ($\rho = +1.0$) versus the locked CES harmonic aggregator ($\rho = -1.0$), showing how an Asset-Rich / Cash-Poor household $(90, 10)$ drops from 50.0 to 18.0. Right panel maps composite sensitivity across elasticity parameter $\rho \in [-2.5, +1.0]$ under floor guard $\epsilon = 1.0$.*

---

## References

* FP Canada & Institute of Financial Planning. (2026). *2026 Projection Assumption Guidelines* (effective April 30, 2026). Toronto, ON / Montréal, QC: FP Canada Standards Council & IFP.
* Ledoit, O., & Wolf, M. (2004). A well-conditioned estimator for large-dimensional covariance matrices. *Journal of Multivariate Analysis*, 88(2), 365–411.
* Office of the Superintendent of Financial Institutions (OSFI). (2024). *Guideline B-20: Residential Mortgage Underwriting Practices and Procedures* (including November 21, 2024 uninsured straight-switch MQR exemption). Ottawa, ON: OSFI.
* Sklar, M. (1959). Fonctions de répartition à *n* dimensions et leurs marges. *Annales de l'Institut de Statistique de l'Université de Paris*, VIII(3), 229–231. (HAL archive `hal-04094463`; conventionally cited as Sklar, A., *Publications de l'ISUP*).
* Statistics Canada. (2024). *Survey of Financial Security (SFS), 1999–2023 Public-Use Microdata Files* (Catalogue `13M0006X`). Ottawa, ON: Statistics Canada.
* Statistics Canada. (2026). *Market Basket Measure (MBM) Thresholds for the Reference Family by Market Basket Measure Region* (Table `11-10-0066-01`, 2023-base, reflecting December 23, 2025 Toronto threshold revision). Ottawa, ON: Statistics Canada.
