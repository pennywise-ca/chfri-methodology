# Canadian Household Financial Resilience Study (CHFRI) — Monograph v1.0

**Author:** Jeremy Pillon, CFP®  
**Repository:** `pennywise-ca/chfri-methodology` (Public Methodology & Whitepaper Documentation)  

---

## Monograph Table of Contents

- **[Chapter 1: Institutional Motivation, Literature Foundations, and the Net-Worth Illusion](chapter_01.md)**  
  Why aggregate household net worth masks cash-flow and liquidity fragility across Canadian lifecycle cohorts.
- **[Chapter 2: Data Architecture, Six-Wave SFS Harmonization, and Student's $t_4$-Copula Synthesis](chapter_02.md)**  
  Harmonization of Statistics Canada's Survey of Financial Security (`13M0006X`, 1999–2023; six repeated cross-sectional waves; $N = 72,295$) and generation of the 500,000-profile Student's $t_4$-copula synthetic vault across 26 SGC regions (with 100,000-profile parity validation; Sklar, 1959).
- **[Chapter 3: Mathematical Specification of the CHFRI Engine and Statutory Canadian Frictions](chapter_03.md)**  
  Residual Disposable Surplus ($RDS$), dynamic revolving credit exhaustion ($MLE_{\text{dynamic}}$), Constant Elasticity of Substitution (CES) non-compensatory pillar aggregation ($\rho = -1.0$, $\epsilon = 1.0 > 0$), *Interest Act* s. 6 semi-annual mortgage compounding, OSFI Guideline B-20 MQR and `65%` HELOC LTV caps, *Income Tax Regulations* s. 103 withholding schedules, and *Income Tax Act* ss. 227(4)–(4.2) and 224.1 Crown trusts.
- **[Chapter 4: National & Regional Stress Simulation Results (H1–H8)](chapter_04.md)**  
  Empirical distribution of CHFRI scores across age cohorts, SGC regions, rate shocks (`4.40%` PAG, `4.95%` Prime, `5.50%` Renewal, `7.50%` MQR), `-30%` HPI HELOC freeze cliffs (`6.54%`), and stagflation scenarios (`32.56%` deficit incidence).
- **[Chapter 5: Synthesis, Out-of-Sample Q4 2026 Validation, Policy Implications, and the Phase II Research Roadmap](chapter_05.md)**  
  Empirical synthesis (`H1–H8`), Deaton (1997) Age–Period–Cohort results, dynamic revolving compounding corroboration (Bank of Canada SAN `2026-3`), December 9–11, 2026 out-of-sample macro validation box, practitioner/regulatory implications, and Phase II modules (`H11–H14`).
- **[Appendix A: Canonical 20-Persona Household Stress Matrix (`P-01`–`P-20`)](appendix_a_20_personas.md)**  
  Reconciled empirical medoid balance sheets, multi-tier *Interest Act* s. 6 cash-flow outcomes, and stagflation dynamic revolving runways across 20 representative Canadian household archetypes.

---

## Reproducibility & Dual-Anchor Governance

- **Frozen Monograph v1.0 Baseline (November 30, 2026):** Chapters 1 through 4 are anchored to a `2.50%` Bank of Canada overnight rate, `4.70%` Prime rate, `3.1%` October 2026 CPI, and pre-revision Q2 2026 National Balance Sheet Accounts (`14.52%` household debt service ratio; `$19.1 trillion` household net worth).
- **Out-of-Sample Q4 2026 Catalysts (Chapter 5, Section 5.2):** Segregates post-freeze macro releases—specifically the December 9, 2026 Bank of Canada `+25 bps` hike to `2.75%` (`~4.95%` implied Prime) and the December 11, 2026 Statistics Canada Q3 2026 NBSA release (`$19.5 trillion` net worth, `14.45%` DSR, `177.2%` credit market debt-to-disposable income, `3.0%` saving rate)—to evaluate model predictions strictly out of sample.
- **Privacy & Synthetic Data Guarantee:** No personally identifiable records or proprietary source code are distributed in this public documentation repository. All synthetic profiles are statistically calibrated micro-simulations derived from public-use Statistics Canada aggregates.
