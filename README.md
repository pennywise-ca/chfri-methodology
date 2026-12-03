# Canadian Household Financial Resilience Index (CHFRI)

**Author:** Jeremy Pillon, CFP® — Financial Data Scientist & Founder, [Pennywise 2.0](https://bepennywise.co)  
**Companion Publication:** [*The Resilience Index*](https://theresilienceindex.substack.com) (Substack)  
**Repository:** `pennywise-ca/chfri-methodology`  
**Macroeconomic Anchor:** Q4 2026 (`2.50%` BoC overnight rate; `4.70%` Big Six Prime; `3.1%` YoY CPI)

---

## Overview

Conventional measures of Canadian household financial health rely heavily on gross net worth, aggregate debt-to-income ratios, and lagging 90-day mortgage arrears. While useful for tracking long-term capital accumulation, balance-sheet aggregates systematically obscure acute monthly cash-flow deficits among real-estate-heavy households.

The **Canadian Household Financial Resilience Index (CHFRI)** provides an open-methodology framework for measuring liquidity-adjusted household solvency across Canada. Rather than treating home equity as spendable cash, the framework models Canadian statutory semi-annual mortgage compounding under Section 6 of the federal *Interest Act*, applies tax-friction haircuts to non-cash financial reserves, excludes undrawn credit lines from unencumbered cash buffers, and aggregates solvency pillars through a non-linear Constant Elasticity of Substitution (CES) functional form ($\rho = -1.0$).

---

## Empirical Foundation & Synthetic Vault

* **Historical Microdata:** `72,295` pooled Statistics Canada Survey of Financial Security (SFS) records spanning `1999–2023` (`2023` structural baseline wave: $N_{2023} = 16,241$).
* **Production Synthetic Vault:** `500,000` synthetic Canadian household profiles stratified across `26` Standard Geographical Classification (SGC) strata (`20` major CMAs + `5` provincial/regional rural strata + `1` national aggregation) via a Survey-Weighted Zero-Inflated Student's $t$-Copula ($\nu = 4$) with Kullback-Leibler HFIP macro re-weighting (`100,000`-profile stratified validation batch verified at parity).
* **Mid-Career Liquidity Trough (Chapter 1):** Households aged 35–44 record a median CHFRI of **38.9 / 100**, with **61.7%** holding fewer than three months of tax-adjusted liquid reserves ($L_{\text{adj}, i}$) and a **20.89%** median conditional active-debtor after-tax DSR under the `7.50%` OSFI stress rate.

---

## Canonical Stress Scenarios & Key Findings

Headline Canadian mortgage arrears remain below **0.50%** (90+ days past due), masking a wide structural gap between lagging observed delinquencies and active household cash-flow deficits ($	ext{RDS}_i < 0$). Households bridge these deficits for **12 to 24 months** across four sequential liquidity stages before a missed mortgage payment appears in bank delinquency statistics.

| Scenario / Indicator | Metric | Canonical Definition |
| :--- | :---: | :--- |
| **Nominal 90-Day Mortgage Arrears** | **< 0.50%** | Lagging bank delinquency reporting ($	ext{MLE}_i = 0$ terminal end-state) |
| **2026 Macro-Adjusted Baseline** | **15.43%** | Active cash deficits ($\text{RDS}_i < 0$) under Q4 2026 live rates (`2.50%` BoC / `4.70%` Prime) & `3.1%` YoY CPI |
| **OSFI 7.50% Renewal Stress ($K = 8.7801\%$)** | **23.53%** | Active cash deficits under full-book repricing to $r_{\text{quoted}} = 7.50\%$ ($T = 300$) |
| **+200 bps Interest Rate Shock** | **25.18%** | Active cash deficits under an incremental `+200 bps` shock above qualifying stress |
| **Asymmetric Stagflation Shock** | **32.56%** | Active cash deficits under rate renewal shock, `-10%` real after-tax income, & `+5%` p.a. MBM shock |
| **National HELOC Covenant Freeze (-30% HPI)** | **6.54%** | Share of Canadian households hitting $H_{i, \text{new}} = 0$ at $\delta_{\text{HPI}} = -30\%$ under OSFI B-20 |

### Illustrative Household Archetypes (Chapter 2)

| Profile | Net Income / Property / Mortgage | HELOC Drawn / Undrawn | Stressed RDS | Runway ($	ext{MLE}_{\text{Cash+TFSA}}$ / $\text{MLE}_{\text{Total}}$) | 100% B-20 Freeze |
| :--- | :--- | :---: | :---: | :---: | :---: |
| **Archetype A:** Vancouver Condo Investor (Age 35–44) | `$105,000` / `$825,000` / `$610,000` | `$0` / `$50,000` | `-$10,959/yr` (`-$913.25/mo`) | `19.7 mo` / `38.1 mo` | **`-7.58%` HPI** |
| **Archetype B:** Toronto Multi-Generational (Age 45–54) | `$110,000` / `$980,000` / `$580,000` | `$0` / `$60,000` | `-$13,925/yr` (`-$1,160.42/mo`) | `18.1 mo` / `39.2 mo` | **`-26.02%` HPI** |

---

## Repository Structure

```text
pennywise-ca/chfri-methodology/
├── README.md
└── docs/
    ├── governance/
    │   ├── MASTER_CANON.md          # Locked single source of truth for metrics, symbols & equations
    │   └── GOVERNANCE_CHARTER.md    # 6-Gate Adversarial Audit & Downstream Zero-Drift Charter
    ├── whitepaper/
    │   ├── chapter_01.md            # Chapter 1 (v1.0): The Balance Sheet Illusion
    │   └── chapter_02.md            # Chapter 2 (v1.0): Bridging & HELOC Covenant Freezes
    └── assets/                      # Publication figures and methodology charts
```

---

## Monograph Release Schedule (Version 1.0)

| Release | Chapter | Status |
| :--- | :--- | :--- |
| **Week 1** | **Chapter 1:** The Balance Sheet Illusion — Liquidity-Adjusted Solvency in Canadian Households | Published (`v1.0`) |
| **Week 2** | **Chapter 2:** The Bridging Phenomenon, HELOC Covenant Freezes, and Statutory Cash-Flow Transmission | Published (`v1.0`) |
| **Week 3** | **Chapter 3:** Synthetic Microdata Architecture (Student's *t*-Copula Across 500,000 Profiles) | Scheduled |
| **Week 4** | **Chapter 4:** Stress-Testing, Dilution Bias & The Stagflation Cliff | Scheduled |
| **Week 5** | **Chapter 5:** Macroprudential Governance & Policy Implications | Scheduled |

---

## Governance & Methodological Integrity

All published chapters, public briefings, and research notes are governed by two permanent control ledgers in `docs/governance/`:

1. **`docs/governance/MASTER_CANON.md`** — Locks all sample sizes, variable notation, statutory formulas, scenario percentages, and household archetype balance sheets across channels.
2. **`docs/governance/GOVERNANCE_CHARTER.md`** — Enforces upstream adversarial peer review (6-Gate Audit) and downstream cross-channel reconciliation so public commentary never drifts from the underlying whitepaper.

---

## Follow the Research

* **Substack (Plain-English Briefings):** [*The Resilience Index*](https://theresilienceindex.substack.com)
* **Pennywise 2.0:** [bepennywise.co](https://bepennywise.co)
* **Author:** Jeremy Pillon, CFP®

*Disclaimer: This repository publishes open financial research and macroeconomic methodology for educational and analytical purposes. It does not constitute personalized financial, tax, or investment advice.*
