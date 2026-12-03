# Canadian Household Financial Resilience Study (CHFRI)

> **Empirical Research, Statutory Open Methodologies, and Synthetic Microdata Architecture for Next-Generation Financial Planning.**

Developed by **Pennywise 2.0** | Led by **Jeremy Pillon, CFP®** — 25+ Year Wealth Advisory Veteran, Systems Architect & Financial Data Scientist

---

## Executive Overview

Standard Canadian mortgage underwriting relies on pre-tax Gross Debt Service (GDS) and Total Debt Service (TDS) ratios. However, personal income tax represents a mandatory statutory lien collected at source under the *Income Tax Act*. Evaluating real operational solvency requires decoupling gross borrowing capacity from net discretionary cash flow.

The **Canadian Household Financial Resilience Study (CHFRI)** provides an unassailable empirical baseline analyzing how monetary policy shifts, housing inflation, and statutory compounding mechanics impact Canadian households. By evaluating **72,295 empirical microdata records** from Statistics Canada's Survey of Financial Security (SFS 1999–2023; 2023 baseline wave $N = 16,241$) across a **500,000-profile synthetic Canadian household vault** stratified across **26 SGC strata** (`100,000`-profile validation batch verified at parity), this study bridges macro financial stability metrics with individual cash-flow survival horizons—powering the commercial **Pennywise 2.0** planning engine to help everyday Canadians build toward, achieve, maintain, and strengthen real financial resilience.

---

## A Living Empirical Baseline

CHFRI is an active, continuously evolving data science initiative. We regularly expand our copula models, macroeconomic baselines, and cohort mappings to capture the shifting reality of Canadian household balance sheets:

- **Pre-Tax vs. After-Tax Longitudinal Tracking:** Quantifying the divergence between pre-tax and after-tax debt-service ratios across all age cohorts (1999–2023) to measure the real impact of tax bracket drag on discretionary cash flow, while separating active debtors from zero-debt cohort dilution.
- **High-Frequency Macro Injections:** Integrating Bank of Canada indicators, monthly CPI releases (Table 18-10-0004-01), and Teranet–National Bank HPI data via Kullback-Leibler entropy balancing to bridge the multi-year lag between Statistics Canada microdata waves.

---

## Core Empirical Findings

- **Active-Debtor Debt Service Peak:** Under the 7.50% OSFI qualifying stress rate ($K = 8.7801\%$), active debtors aged 35–44 record a **20.89%** median conditional after-tax DSR.
- **The Structural Liquidity Squeeze:** **61.7%** of active mortgagees and debtors aged 35–44 hold under 3 months of unencumbered tax-adjusted liquid reserves ($L_{\text{adj},i}$) relative to their stressed monthly debt obligations.
- **Lifecycle Resilience Trough:** Using a non-linear Constant Elasticity of Substitution (CES) harmonic index ($\rho = -1.0$, $\sigma = 0.50$, weights $0.40/0.40/0.20$), the Composite Financial Resilience Index (CHFRI) identifies a lifecycle resilience trough score of **38.9 out of 100** for the 35–44 prime family-formation cohort—demonstrating that illiquid real estate equity fails to buffer acute cash-flow shocks.

---

## Statutory Methodology & Mathematical Framework

### 1. Statutory Canadian Mortgage Compounding
In accordance with the Canadian *Interest Act* (R.S.C., 1985, c. I-15, s. 6), real estate liabilities enforce statutory semi-annual compounding over a $T = 300$-month (25-year) amortization rather than standard simple monthly rates:

> **Monthly Effective Rate ($r_m$):** `r_m = (1 + r_quoted / 2)^(1/6) - 1`
>
> **Annual Cash Outflow Factor ($K$):** `K = 12 × [ r_m × (1 + r_m)^300 / ((1 + r_m)^300 - 1) ]`

| Interest Rate Benchmark | Annual Outflow Factor ($K$) | Reference Role |
| :--- | :---: | :--- |
| **5.50% Benchmark** | **7.3247%** | Standard rate benchmark |
| **7.50% OSFI Stress Rate** | **8.7801%** | OSFI Guideline B-20 qualifying stress benchmark |

### 2. Tax-Friction Liquidity Classification
To reflect statutory liquidity realities ($\tau_{\text{RRSP}} = 0.30$, $\tau_{\text{cap}} = 0.30$ with 50% inclusion = 15% haircut), assets are categorized by tax haircut friction:
- **Cash, Deposits & TFSAs:** 100% retention (0% tax friction; immediate settlement liquidity). TFSA withdrawals incur zero withholding tax and generate zero clawbacks on income-tested benefits.
- **Taxable Equities / Mutual Funds:** 85% retention (15% effective capital-gains friction haircut).
- **RRSP / RRIF Balances:** 70% retention (30% statutory withholding tax haircut and permanent contribution room loss upon liquidation).
- **Home Equity & Undrawn HELOCs:** 0% liquid reserve weight (illiquid property and revocable revolving credit lines).

### 3. Real Discretionary Surplus (RDS) Engine
Evaluating dynamic household survival requires subtracting regional essential living costs defined by Statistics Canada's Market Basket Measure (MBM) and housing/rental carry:

> **Real Discretionary Surplus:** `RDS_i = Y_net,i - DS_i,stressed - MBM_r,i - Carry_housing/rental,i`

### 4. Non-Linear Composite Index (CHFRI)
To prevent high illiquid housing equity from artificially inflating household resilience scores, the composite index uses a 40/40/20 weighted Constant Elasticity of Substitution (CES) formulation with $\rho = -1.0$ ($\sigma = 0.50$):

> **Composite Resilience Score:** `CHFRI_i = 100 × ( 0.40 · S_CF,i^(-1) + 0.40 · S_Liq,i^(-1) + 0.20 · S_Lev,i^(-1) )^(-1)`

---

## Synthetic Microdata Engine & Data Vault Architecture

To transition empirical microdata into production-ready planning engines without compromising privacy, CHFRI scales across a **500,000-profile synthetic Canadian household vault** stratified across **26 SGC strata**:

> **Pipeline Flow:**
> `StatCan SFS Microdata (1999–2023)` -> `Zero-Inflated Student's t-Copula (ν = 4) + HFIP Re-Weighting` -> `500,000-Profile Synthetic Vault (26 Strata)` -> `Stress & Red-Team Validation` -> `Pennywise 2.0 Planning Engine`

- **Sampling & Stratification:** Survey-weighted Student's *t*-copula ($\nu = 4$) with Ledoit-Wolf shrinkage and Kullback-Leibler HFIP calibration preserve StatCan weights across 26 SGC strata (`100,000`-profile validation batch verified at parity).
- **Asset Realism:** Real estate asset fields are deflated using the Teranet–National Bank House Price Index (HPI) to eliminate general CPI inflation artifacts.
- **Stress Validation:** Automated audits evaluate baseline cash deficits, OSFI 7.50% renewal stress, +200 bps shocks, asymmetric stagflation, and OSFI B-20 HELOC covenant freezes.

---

## Privacy, Open Science & IP Guardrails

- **Zero Client PII:** This public repository utilizes exclusively anonymized microdata from Statistics Canada and synthetic data distributions. No local paths, internal database names/credentials, proprietary source code, or client PII are contained within this repository.
- **Commercial Application:** The statutory methodologies and resilience engines validated here directly power **[Pennywise (bepennywise.co)](https://bepennywise.co)**—bringing institutional-grade cash-flow intelligence to Canadian households and planners.

---

## Connect & Follow the Research

- **Substack:** [*The Resilience Index*](https://theresilienceindex.substack.com)
- **Platform & Prototype:** [bepennywise.co](https://bepennywise.co)
- **GitHub Organization:** [github.com/pennywise-ca](https://github.com/pennywise-ca)
- **Author:** [Jeremy Pillon, CFP® on LinkedIn](https://linkedin.com/in/jeremypillon)