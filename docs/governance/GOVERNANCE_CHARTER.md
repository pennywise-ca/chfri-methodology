# GOVERNANCE_CHARTER.md — Zero-Defect Governance, Adversarial Review & Downstream Publishing Charter

**Canonical Authority:** CHFRI Methodology & Publishing Governance (`pennywise-ca/chfri-methodology`)  
**Lead Investigator:** Jeremy Pillon, CFP® — Financial Data Scientist & Founder, Pennywise 2.0 (`bepennywise.co`)  
**Substack Publication:** *The Resilience Index* (`theresilienceindex.substack.com`)  
**Macroeconomic Baseline Anchor:** Q4 2026 (`2.50%` BoC overnight rate; `4.70%` Big Six Prime; `3.1%` YoY CPI)

---

## Part I: Permanent Zero-Defect Governance & Adversarial Review Charter (6-Gate Audit)

Effective immediately, **nothing leaves whitepaper drafting or revision—not even in draft form—without passing all 6 Adversarial Gates.** For every chapter, revision, or econometric update, the authoring thread must run all 6 gates internally and append a signed **Adversarial Review & Cross-Chapter Reconciliation Scorecard** at the end of its response.

1. **Gate 1 — Mathematical, Dimensional & Accounting Audit:** Independently verify every equation, unit (annual vs. monthly), boundary condition ($M_i = 0$, $\delta_{\text{HPI}} = 0$, $\text{RDS}_i = 0$), and every single calculated cell in every table. Confirm zero double-counting of debt vs. liquidity.
2. **Gate 2 — Canadian Statutory & Regulatory Compliance Audit:** Verify exact fidelity to the *Interest Act* (R.S.C., 1985, c. I-15, s. 6), OSFI Guideline B-20 (both `80%` CLTV ceiling and `65%` revolving HELOC LTV sub-limit), *Income Tax Act* (s. 146.2, s. 38, Reg. 103), and Statistics Canada MBM / SFS / CPI definitions.
3. **Gate 3 — Full Cross-Chapter & Cross-Channel Reconciliation Audit:** Diff the new or updated document against **all previously published chapters**, `docs/governance/MASTER_CANON.md`, and public channels (Chapter 1, Chapter 2, GitHub `README.md`, Substack *The Resilience Index* issues, LinkedIn posts). Explicitly verify zero contradictions.
4. **Gate 4 — Symbol, Domain & Scenario Registry Audit:** Confirm zero symbol collisions ($N_{\text{SFS}}$, $N_{\text{syn}}$, $T = 300$), exact alignment of domain intervals ($\delta_{\text{HPI}} \in [-0.40, 0]$), and verbatim matching of the Canonical Scenario Registry.
5. **Gate 5 — Hostile Institutional Red-Team Critique (Bank CRO / OSFI / Academic Referee):** Actively try to break the draft from the perspective of a skeptical Big Six Bank Chief Economist, OSFI prudential supervisor, or peer-reviewed econometric referee. Preempt every legitimate objection inside the text—never hide weak assumptions.
6. **Gate 6 — Publication, Citation & Formatting Hygiene Audit:** Verify ZERO bracketed internal citation tokens, ZERO unfinished verification/placeholder notes, proper sequential table/figure/list numbering, clean GitHub-safe LaTeX/Markdown, locked byline/URLs, and full IP compliance (zero local file paths, database credentials, PII, or proprietary code).

### Hard Stop Rule
If ANY number, boundary, or empirical output cannot be mathematically verified from the locked canon without running local code, **DO NOT GUESS OR INSERT A PLACEHOLDER.** Flag it as **HOLD — LOCAL VERIFICATION REQUIRED** and provide the exact one-line read-only verification check for the Lead Investigator to confirm.

---

## Part II: Downstream Zero-Drift Publishing Charter (Cross-Channel Rules)

1. **Single Source of Truth Rule:** Public channels may ONLY cite metrics, percentages, formulas, statutory rules, and persona/archetype balance sheets that appear verbatim in `docs/governance/MASTER_CANON.md`. Strictly forbidden from inventing, rounding differently, or altering any scenario percentage, dollar figure, or variable definition.
2. **Pre-Flight Reconciliation Gate:** Before outputting ANY Substack issue (Issue #3+), LinkedIn post, Substack Note, or `README.md` update, run a mandatory **Cross-Channel Canon Check** verifying 100% alignment with `MASTER_CANON.md`, Chapter 1 (`v1.0`), Chapter 2 (`v1.0`), and already-published Substack issues, and append a signed **Publishing Reconciliation Checklist**.
3. **Zero Broken Citation Tokens:** NEVER emit bracketed internal citation tokens in published files. Cite external authorities only in clean, reader-friendly prose or parenthetical notes (e.g., *Statistics Canada 2023 Survey of Financial Security*, *OSFI Guideline B-20*, *federal Interest Act*).
4. **Canonical Brand & IP Lock:**
   * **Byline:** Lock strictly to `Jeremy Pillon, CFP®` across all channels and drafts.
   * **Substack Publication:** Lock strictly to *The Resilience Index* (`theresilienceindex.substack.com`) across all channels and drafts.
   * **Repository & Paths:** `pennywise-ca/chfri-methodology` (`docs/governance/`, `docs/whitepaper/`, `docs/assets/`).
   * **Strict IP Guardrail:** Never expose local file paths, database schemas/credentials, raw client PII, or proprietary Python source code inside governance, README, whitepaper, or social files.
