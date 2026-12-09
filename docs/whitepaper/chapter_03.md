# Chapter 3: Synthetic Microdata Architecture — Survey-Weighted Zero-Inflated Student's *t*-Copula Across 500,000 Canadian Household Profiles

**Author:** Jeremy Pillon, CFP®  
**Study:** Canadian Household Financial Resilience Index (CHFRI) | Pennywise 2.0 (bepennywise.co)  
**Repository:** `pennywise-ca/chfri-methodology`  
**Macro Baseline Anchor:** Q4 2026 Pre-December Anchor (as of November 30, 2026: 2.50% Bank of Canada overnight rate, 4.70% Prime, 3.1% October 2026 CPI YoY, Q2 2026 NBSA 14.52% aggregate DSR and $19.1T household net worth)  
**Edition:** Version 1.0 (Publication Release)

---

## Abstract

Public-use microdata surveys exhibit three structural constraints when deployed for granular macroprudential stress testing: sample sparsity across sub-provincial geographies, disclosure-control censoring in upper asset and liability tails, and multi-year publication lags. This chapter specifies the econometric architecture used to transform **$N_{\text{SFS}} = 72,295$** harmonized records across **six repeated cross-sectional waves** of the Statistics Canada Survey of Financial Security (SFS, Catalogue `13M0006X`: 1999, 2005, 2012, 2016, 2019, and 2023; 2023 wave $N_{2023} = 16,241$; next 2025 SFS scheduled for release by February 2027) into a **$N_{\text{syn}} = 500,000$-profile synthetic Canadian household vault** spanning **26 Standard Geographical Classification (SGC) strata** (20 major Census Metropolitan Areas, 5 rural regional strata, and national aggregation), with a **100,000-profile stratified validation batch verified at distributional parity**. We formalize a **Two-Stage Survey-Weighted Zero-Inflated Student's *t*-Copula ($\nu = 4$)** with Ledoit–Wolf covariance regularization, dual-deflator decoupling between consumer and housing price indices, maximum-entropy macro re-weighting (HFIP calibration) anchored to the Q4 2026 Pre-December Baseline, and the explicit CES harmonic floor guard ($\epsilon > 0$) governing composite index boundary behavior.

---

## 3.1 Microdata Normalization and Repeated Cross-Sectional Governance

The Statistics Canada Survey of Financial Security (`13M0006X`) consists of **six repeated cross-sectional waves** (1999, 2005, 2012, 2016, 2019, and 2023) rather than a continuous longitudinal household panel. Harmonizing these waves for synthetic cohort analysis requires strict structural controls prior to copula estimation across all $N_{\text{SFS}} = 72,295$ pooled observations:

1. **Unit-Scale Harmonization:** Balance-sheet fields reported in thousands of dollars within specific SFS releases (including mortgage balances, residential real estate valuations, and registered/non-registered financial assets) are explicitly scaled to constant single-dollar CAD units prior to price-level deflation to prevent order-of-magnitude truncation.
2. **Chronological Age-Cohort Partitioning:** Household major-income-earner age brackets are standardized into seven strictly ordered demographic strata—Under 25, 25–34, 35–44, 45–54, 55–64, 65–74, and 75+—preventing lexicographical sorting errors across cross-wave age-cohort comparisons.
3. **Survey-Weight Preservation:** Statistics Canada household sampling weights ($w_i^{\text{SFS}}$) are preserved throughout marginal empirical cumulative distribution function (ECDF) estimation and hurdle probability estimation so synthetic draws preserve exact national and regional population weights rather than unweighted sample counts.
4. **Standardized Balance-Sheet Taxonomy:** Every household record is mapped to a uniform statutory asset-and-liability vector:
   $$\mathbf{X}_i = \left(Y_{\text{net}, i},\; M_i,\; C_i,\; V_i,\; \text{Cash/TFSA}_i,\; \text{TaxableMF}_i,\; \text{RRSP}_i + \text{RRIF}_i,\; \text{UndrawnCredit}_i\right)$$
   ensuring exact one-to-one alignment with the statutory tax-friction haircuts ($\tau_{\text{RRSP}} = 0.30$ lump-sum withholding proxy separated from final assessed marginal tax under *ITR* s. 103; $\tau_{\text{cap}} = 0.30$ with 50% inclusion, yielding an effective $15\%$ taxable mutual-fund haircut) and OSFI Guideline B-20 collateral constraints formalized in Chapters 1 and 2.

---

## 3.2 Dual-Deflator Decoupling: CPI, Housing HPI, and Regional MBM Provenance

Applying a single consumer price deflator across both household labour income and residential real estate severely distorts multi-decade wealth comparisons. Between 1999 and 2023, Canadian urban housing prices diverged substantially from All-Items consumer inflation; deflating residential property by All-Items CPI conflates real purchasing-power growth with leveraged balance-sheet asset inflation.

The CHFRI enforces **Dual-Deflator Decoupling** across all six harmonized SFS cross-sections:

* **After-Tax Labour Income and Consumer Liabilities:** Adjusted to constant reference dollars using Statistics Canada **All-Items CPI (Table `18-10-0004-01`)**. For forward multi-decade planning projections, long-term inflation and baseline borrowing references align with the joint FP Canada / Institut de planification financière **2026 Projection Assumption Guidelines (PAG)** (effective April 30, 2026: **2.10%** inflation, **4.40%** long-term borrowing rate, **3.10%** shelter inflation)—cleanly distinguished from CHFRI's **5.50%** prevailing 5-year contractual mortgage renewal stress benchmark and **7.50%** OSFI qualifying stress benchmark.
* **Residential Real Estate Assets:** Adjusted independently using the **Teranet–National Bank House Price Index (HPI)** alongside Statistics Canada New Housing Price Index (NHPI) benchmarks to isolate real estate equity appreciation from general consumer inflation.
* **Regional Essential Subsistence Floor (MBM):** Mapped directly to regional **Statistics Canada Market Basket Measure (MBM) schedules (Table `11-10-0066-01`, 2023-base)** rather than national CPI averages, capturing geographic dispersion in shelter, food, clothing, and transportation costs. Two official provenance notes are logged in the CHFRI pipeline:
  1. Statistics Canada's **December 23, 2025 correction** to the 2024 Toronto 2023-base food and total MBM thresholds is enforced to prevent unrevised threshold drift.
  2. Nunavut MBM thresholds follow Statistics Canada's distinct northern reference-family specification (two adults and three children, incorporating the *Inuusiqattiarniq* component) and are never silently equated to the standard four-person southern reference family.

For household $i$ observed in SFS cross-section $t_0$ and projected to evaluation anchor $t_1$:

$$Y_{\text{net}, i}^{(t_1)} = Y_{\text{net}, i}^{(t_0)} \cdot \frac{\text{CPI}_{t_1}}{\text{CPI}_{t_0}}, \qquad V_i^{(t_1)} = V_i^{(t_0)} \cdot \frac{\text{HPI}_{r, t_1}}{\text{HPI}_{r, t_0}}$$

---

## 3.3 Two-Stage Survey-Weighted Zero-Inflated Student's *t*-Copula ($\nu = 4$)

By **Sklar's Theorem** (Sklar, 1959), any $d$-dimensional joint cumulative distribution function $H(x_1, \dots, x_d)$ with continuous marginal distributions $F_1, \dots, F_d$ can be uniquely decomposed into its marginal distributions and a copula function $C$ capturing the complete dependence structure:

$$H(x_1, \dots, x_d) = C\big(F_1(x_1), \dots, F_d(x_d)\big)$$

Standard synthetic data generators built on Gaussian copulas exhibit **asymptotic tail independence** ($\lambda_U = \lambda_L = 0$ for all correlation parameters $|\rho_{jk}| < 1$). In macroprudential household modeling, Gaussian copulas systematically understate joint crisis clustering—treating extreme mortgage leverage and depleted liquid reserves as independent in the tails. To preserve simultaneous balance-sheet vulnerability across 26 SGC strata, CHFRI implements a **Two-Stage Zero-Inflated Student's *t*-Copula ($\nu = 4$)**.

### Stage 1: Hurdle Modeling for Structural Zeros

Household balance sheets contain substantial point masses at zero (e.g., renters with $M_i = 0$ and $V_i = 0$, households without non-registered holdings $\text{TaxableMF}_i = 0$, or homeowners without a readvanceable HELOC facility $\text{UndrawnCredit}_i = 0$). For each balance-sheet dimension $j \in \{1, \dots, d\}$, a survey-weighted binary hurdle indicator $Z_{i, j} = \mathbb{I}(X_{i, j} > 0)$ models ownership incidence conditional on age cohort and SGC geographic stratum, preserving empirical participation rates before continuous sampling occurs.

### Stage 2: Continuous Tail Dependence with Ledoit–Wolf Regularization

Conditional on positive realizations ($Z_{i, j} = 1$), each marginal variable is transformed to uniform pseudo-observations $u_{i, j} = \hat{F}_j^{\text{SFS}}(x_{i, j})$ via survey-weighted ECDFs and mapped into latent space through the univariate Student's *t* quantile function $t_\nu^{-1}(u_{i, j})$ with **$\nu = 4$ degrees of freedom**. The joint copula density is:

$$c_{\nu, \mathbf{\Sigma}}(\mathbf{u}) = \frac{f_{\nu, \mathbf{\Sigma}}\left(t_\nu^{-1}(u_1), \dots, t_\nu^{-1}(u_d)\right)}{\prod_{j=1}^d f_\nu\left(t_\nu^{-1}(u_j)\right)}$$

Because sample covariance matrices estimated across granular CMA and rural partitions can suffer from finite-sample ill-conditioning, the latent dispersion matrix $\hat{\mathbf{\Sigma}}$ is stabilized using **Ledoit–Wolf linear shrinkage regularization** (Ledoit & Wolf, 2004):

$$\hat{\mathbf{\Sigma}}_{\text{LW}} = (1 - \alpha)\mathbf{S} + \alpha \mathbf{F}_{\text{target}}$$

where $\mathbf{S}$ is the survey-weighted sample covariance matrix, $\mathbf{F}_{\text{target}}$ is the structured shrinkage target, and $\alpha \in [0, 1]$ is the analytically optimal shrinkage intensity minimizing expected quadratic loss under the Frobenius norm.

Setting $\nu = 4$ preserves finite variance and skewness stability while enforcing strictly positive symmetric upper and lower tail dependence ($\lambda_U = \lambda_L > 0$):

$$\lambda = 2 \cdot t_{\nu+1}\left(-\sqrt{\frac{(\nu + 1)(1 - \rho_{jk})}{1 + \rho_{jk}}}\right) > 0$$

### Scale Reconciliation: 500,000-Profile Production Vault vs. 100,000-Profile Validation Parity

The production Synthetic Data Vault generates **$N_{\text{syn}} = 500,000$** synthetic profiles across all **26 SGC strata** (20 major CMAs, 5 rural strata, and national aggregation) to eliminate Monte Carlo sampling noise inside sub-regional age-by-tenure cells. Distributional fidelity is verified against an independent **$100,000$-profile stratified benchmark batch** confirming parity across marginal quantiles, conditional active-debtor DSR tails, and regional deficit shares.

---

## 3.4 Maximum-Entropy Macro Re-Weighting (HFIP Calibration)

To bridge the 2023 SFS cross-section to late-2026 macroeconomic conditions without altering internal household accounting identities ($V_i - M_i$, $\text{RDS}_i$, and statutory tax-adjusted liquid reserves), synthetic profile weights $p_i$ are recalibrated via **Kullback–Leibler Minimum Cross-Entropy / High-Frequency Iterative Proportional Fitting (HFIP)**.

Given prior survey-consistent weights $q_i$ across all $N_{\text{syn}} = 500,000$ synthetic profiles, calibrated posterior weights $p_i$ solve:

$$\min_{\mathbf{p}} \sum_{i=1}^{N_{\text{syn}}} p_i \ln\left(\frac{p_i}{q_i}\right)$$

subject to exact normalization and macro moment-matching constraints against the locked **Q4 2026 Pre-December Anchor (as of November 30, 2026)** vector $\bar{\mathbf{m}}_{\text{2026Q4}}$ (2.50% Bank of Canada overnight target prior to the December 9, 2026 policy decision, 4.70% Prime, 3.1% October 2026 CPI YoY, Q2 2026 National Balance Sheet Accounts 14.52% aggregate DSR and $19.1T household net worth, plus regional HPI levels):

$$\sum_{i=1}^{N_{\text{syn}}} p_i = 1, \qquad \sum_{i=1}^{N_{\text{syn}}} p_i \cdot \mathbf{g}(\mathbf{X}_i) = \bar{\mathbf{m}}_{\text{2026Q4}}, \qquad p_i > 0$$

Because calibration operates strictly in weight space via the dual Lagrangian, every synthetic household retains internally consistent micro-accounting identities while macro aggregates track live Canadian economic data. Freezing Version 1.0 at the November 30, 2026 Pre-December Anchor allows subsequent Bank of Canada decisions and National Balance Sheet releases to function cleanly as out-of-sample validation benchmarks rather than silently drifting baseline tables.

---

## 3.5 Composite Aggregation Governance and CES Harmonic Floor Guard

Once synthetic households are scored across Liquidity Buffer ($S_{\text{Buffer}, i}$), Debt-Service Capacity ($S_{\text{DSR}, i}$), and Structural Solvency ($S_{\text{Solvency}, i}$), the CHFRI aggregates all three pillars via a **Constant Elasticity of Substitution (CES)** index with $\rho = -1.0$ (weighted harmonic mean; weights $w_1 = 0.40$, $w_2 = 0.40$, $w_3 = 0.20$):

$$\text{CHFRI}_i = \left(w_1 \cdot \tilde{S}_{\text{Buffer}, i}^{\rho} + w_2 \cdot \tilde{S}_{\text{DSR}, i}^{\rho} + w_3 \cdot \tilde{S}_{\text{Solvency}, i}^{\rho}\right)^{\frac{1}{\rho}}$$

Econometrically, a finite-parameter CES function at $\rho = -1.0$ imposes **strong diminishing substitutability**—heavily penalizing a depleted liquidity buffer—but is strictly non-compensatory only in the Leontief limit ($\rho \to -\infty$) or when paired with explicit zero-handling boundary gates. To prevent division-by-zero singularities while preserving severe tail penalties for zero-cash households, CHFRI enforces an explicit **harmonic floor guard ($\epsilon = 1.0 > 0$ on the $[0, 100]$ sub-score scale)**:

$$\tilde{S}_{k, i} = \max\big(\epsilon,\; \min(100,\; S_{k, i})\big), \qquad \epsilon = 1.0$$

Under this guard, a household with $\$2.0\text{M}$ in illiquid home equity ($S_{\text{Solvency}, i} = 100$) and $\$0$ liquid cash ($\tilde{S}_{\text{Buffer}, i} = 1.0$) cannot exceed $\text{CHFRI}_i \approx 2.46 / 100$ regardless of balance-sheet equity—guaranteeing mathematical stability while preventing home equity from masking acute cash-flow insolvency.

---

## References

* **FP Canada Standards Council & Institut de planification financière (IPF).** (2026). *2026 Projection Assumption Guidelines* (effective April 30, 2026: 2.10% inflation, 4.40% borrowing rate, 3.10% shelter inflation).
* **Ledoit, O., & Wolf, M.** (2004). A well-conditioned estimator for large-dimensional covariance matrices. *Journal of Multivariate Analysis*, 88(2), 365–411.
* **Office of the Superintendent of Financial Institutions (OSFI).** (2024). *Guideline B-20: Residential Mortgage Underwriting Practices and Procedures* (including November 21, 2024 uninsured straight-switch MQR carve-out).
* **Sklar, M.** (1959). Fonctions de répartition à *n* dimensions et leurs marges. *Annales de l'ISUP*, VIII(3), 229–231. Institutional archive: HAL `hal-04094463`. *(Provenance note: The archival HAL record lists author "M. Sklar" and journal title "Annales de l'ISUP"; subsequent econometric literature conventionally cites "Sklar, A." and "Publications de l'Institut de Statistique de l'Université de Paris". Both forms are preserved here for bibliographic traceability.)*
* **Statistics Canada.** (2024). *Survey of Financial Security (SFS), Public Use Microdata File (PUMF)*, Catalogue no. `13M0006X` (six repeated cross-sectional waves: 1999, 2005, 2012, 2016, 2019, 2023; 2025 SFS scheduled by February 2027).
* **Statistics Canada.** (2026). *Consumer Price Index, monthly, not seasonally adjusted*, Table `18-10-0004-01`.
* **Statistics Canada.** (2026). *Market Basket Measure (MBM) thresholds for the reference family by Market Basket Measure region, component and base year*, Table `11-10-0066-01` (incorporating the December 23, 2025 correction to the 2024 Toronto 2023-base food and total thresholds and the distinct Nunavut reference-family specification).
* **Statistics Canada.** (2026). *National Balance Sheet Accounts (Q2 2026)*, Tables `36-10-0580-01`, `38-10-0235-01`, and `11-10-0065-01`.
* **Teranet–National Bank.** (2026). *Teranet–National Bank House Price Index (HPI)*, regional composite series.