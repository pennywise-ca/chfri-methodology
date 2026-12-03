# MASTER_CANON.md — Canadian Household Financial Resilience Study (CHFRI)

**Canonical Authority:** Whitepaper & Canonical Ledger Owner  
**Lead Investigator:** Jeremy Pillon, CFP® — Financial Data Scientist & Founder, Pennywise 2.0 (`bepennywise.co`)  
**Substack Publication:** *The Resilience Index* (`theresilienceindex.substack.com`)  
**GitHub Repository:** `pennywise-ca/chfri-methodology`  
**Whitepaper Path Convention:** `docs/whitepaper/chapter_01.md` – `chapter_05.md`  
**Visual Asset Path Convention:** `docs/assets/`  
**Macroeconomic Baseline Anchor:** Q4 2026 (Bank of Canada overnight target rate `2.50%` following the Oct. 28, 2026 `+25 bps` hike; Big Six Prime `4.70%`; StatCan Oct. 2026 All-Items CPI `3.1%` YoY; ahead of Dec. 9, 2026 FAD)

---

## 1. Locked Sample Sizes & Stratification Architecture

* **Pooled Empirical SFS Dataset ($N_{\text{SFS}}$):** `72,295` household records across Statistics Canada Survey of Financial Security waves (`1999–2023`).
* **2023 Structural Baseline Wave ($N_{2023}$):** `16,241` household records (`2023` SFS public-use microdata).
* **Production Synthetic Data Vault ($N_{\text{syn}}$):** `500,000` synthetic Canadian household profiles generated via a Survey-Weighted Zero-Inflated Student's $t$-Copula ($\nu = 4$) with Ledoit-Wolf shrinkage regularization and Kullback-Leibler HFIP macro re-weighting (`100,000`-profile stratified benchmark validation batch verified at parity with the `500,000`-profile production vault).
* **Geographic Partitioning:** `26` Standard Geographical Classification (SGC) strata (`20` major Census Metropolitan Areas + `5` provincial/regional rural strata + `1` national aggregation).

---

## 2. Master Symbol Registry

| Symbol | Canonical Definition | Domain / Unit |
| :--- | :--- | :--- |
| $N_{\text{SFS}}$ | Pooled Statistics Canada SFS sample size | `72,295` records |
| $N_{\text{syn}}$ | Production Synthetic Data Vault profile count | `500,000` profiles |
| $T$ | Standard Canadian mortgage amortization horizon | `300` months (`25` years) |
| $r_{\text{quoted}}$ | Nominal annual quoted mortgage interest rate | Decimal / `%` per annum |
| $r_m$ | Effective monthly mortgage compounding rate (*Interest Act*, s. 6) | Decimal / `%` per month |
| $K(r_{\text{quoted}})$ | Statutory annual mortgage cash outflow factor (principal + interest) | `7.3247%` at `5.50%`; `8.7801%` at `7.50%` |
| $Y_{\text{net}, i}$ | Net after-tax economic family income (`PEFATINC`) | CAD / year |
| $M_i$ | Outstanding residential mortgage principal | CAD |
| $C_i$ | Non-mortgage consumer & drawn revolving debt principal | CAD |
| $r_{c, i}$ | Effective interest rate on non-mortgage / drawn revolving debt | Decimal / `%` per annum |
| $\text{DS}_{i, \text{stressed}}$ | Annual stressed debt-service outflow | CAD / year |
| $\text{MBM}_{r, i}$ | Regional Statistics Canada Market Basket Measure threshold | CAD / year (`$25,400` 1-person; `$50,800` 4-person 2026 baseline) |
| $\text{RDS}_i$ | Real Discretionary Surplus | CAD / year (`RDS_i / 12` monthly) |
| $V_i$ | Pre-shock appraised residential property value | CAD |
| $\delta_{\text{HPI}}$ | Exogenous Teranet–National Bank HPI valuation shock | $\delta_{\text{HPI}} \in [-0.40, 0]$ |
| $V_i'$ | Post-shock residential property value: $V_i(1 + \delta_{\text{HPI}})$ | CAD |
| $H_{i, \text{limit}}$ | Total authorized HELOC credit limit | CAD |
| $H_{i, \text{drawn}}$ | Drawn HELOC balance (incurs interest, reduces net equity) | CAD |
| $H_{i, \text{undrawn}}$ | Undrawn HELOC room: $H_{i, \text{limit}} - H_{i, \text{drawn}}$ ($0 interest) | CAD |
| $H_{i, \text{new}}$ | Post-shock enforceable HELOC credit limit under OSFI B-20 | CAD |
| $\tau_{\text{RRSP}}$ | Statutory RRSP/RRIF early-withdrawal tax-friction haircut | `0.30` (`30%`) |
| $\tau_{\text{cap}}$ | Statutory marginal capital-gains tax rate (`50%` inclusion $\rightarrow$ `15%` haircut) | `0.30` (`0.5 * tau_cap = 0.15`) |
| $L_{\text{adj}, i}$ | Unencumbered Tax-Adjusted Liquid Reserves | CAD |
| $\phi$ | Accessible secondary credit mobilization share during bridging | $\phi \in [0, 1]$ |
| $\text{MLE}_i$ | Months to Liquidity Exhaustion (linear upper bound at $\phi \to 0$) | Months |
| $\rho$ | CES substitution parameter ($\sigma = \frac{1}{1 - \rho} = 0.50$) | `-1.0` |

---

## 3. Canonical Statutory & Econometric Equations

1. **Effective Monthly Mortgage Rate (*Interest Act*, R.S.C., 1985, c. I-15, s. 6):**
   $$r_m = \left(1 + \frac{r_{\text{quoted}}}{2}\right)^{\frac{1}{6}} - 1$$

2. **Annual Cash Outflow Factor ($T = 300$ Months):**
   $$K(r_{\text{quoted}}) = 12 \times \left[ \frac{r_m (1 + r_m)^{300}}{(1 + r_m)^{300} - 1} \right]$$

3. **Real Discretionary Surplus ($\text{RDS}_i$):**
   $$\text{RDS}_i = Y_{\text{net}, i} - \text{DS}_{i, \text{stressed}} - \text{MBM}_{r, i} - \text{Carry}_{\text{housing/rental}, i}$$

4. **Conditional Active-Debtor After-Tax DSR ($\Omega_D = \{i \in \Omega : M_i + C_i > 0\}$):**
   $$\text{DSR}_{\text{active}, i} = \frac{\text{DS}_{i, \text{stressed}}}{Y_{\text{net}, i}} \quad \forall \, i \in \Omega_D$$

5. **Tax-Adjusted Liquid Reserves ($L_{\text{adj}, i}$):**
   $$L_{\text{adj}, i} = \text{Cash}_i + \text{TFSA}_i + \left(\text{RRSP}_i + \text{RRIF}_i\right)(1 - \tau_{\text{RRSP}}) + \text{TaxableMF}_i(1 - 0.5 \cdot \tau_{\text{cap}}) + 0.00 \cdot \text{UndrawnCredit}_i$$

6. **Monthly Deficit Buffer Capacity & Months to Liquidity Exhaustion ($\text{MLE}_i$):**
   $$\text{Deficit Buffer Capacity}_i = \frac{L_{\text{adj}, i} + \phi \cdot \text{UndrawnCredit}_i}{\left|\text{RDS}_i / 12\right|} \quad (\text{months})$$
   $$\text{MLE}_i = \lim_{\phi \to 0} \text{Deficit Buffer Capacity}_i = \begin{cases} \dfrac{L_{\text{adj}, i}}{\left|\text{RDS}_i / 12\right|}, & \text{if } \text{RDS}_i < 0 \text{ and } L_{\text{adj}, i} > 0 \\[10pt] 0.0, & \text{if } \text{RDS}_i < 0 \text{ and } L_{\text{adj}, i} \le 0 \\[10pt] \infty, & \text{if } \text{RDS}_i \ge 0 \end{cases}$$

7. **OSFI Guideline B-20 Post-Shock Enforceable HELOC Limit ($\delta_{\text{HPI}} \in [-0.40, 0]$, $V_i' = V_i(1 + \delta_{\text{HPI}})$):**
   $$H_{i, \text{new}} = \max\Big(0, \, \min\big(H_{i, \text{limit}}, \, 0.65 \cdot V_i', \, 0.80 \cdot V_i' - M_i\big)\Big)$$

8. **CES Resilience Aggregation ($\rho = -1.0$, Weights $w_1 = 0.40, w_2 = 0.40, w_3 = 0.20$):**
   $$\text{CHFRI}_i = 100 \times \left( 0.40 \cdot S_{\text{CF}, i}^{-1} + 0.40 \cdot S_{\text{Liq}, i}^{-1} + 0.20 \cdot S_{\text{Lev}, i}^{-1} \right)^{-1}$$

---

## 4. Canonical Scenario & Headline Metric Registry

| Headline Metric | Value | Exact Canonical Definition |
| :--- | :--- | :--- |
| **Nominal 90-Day Mortgage Arrears** | **`< 0.50%`** | Lagging bank delinquency reporting ($\text{MLE}_i = 0$ terminal end-state) |
| **2026 Macro-Adjusted Baseline Cash Deficit** | **`15.43%`** | Share of households with $\text{RDS}_i < 0$ under Q4 2026 live rates (`2.50%` BoC / `4.70%` Prime) and `3.1%` YoY CPI |
| **OSFI 7.50% Statutory Renewal Stress** | **`23.53%`** | Share of households with $\text{RDS}_i < 0$ under full-book immediate repricing to $r_{\text{quoted}} = 7.50\%$ ($K = 8.7801\%$) |
| **Severe Interest Rate Shock (`+200 bps`)** | **`25.18%`** | Share of households with $\text{RDS}_i < 0$ under an incremental `+200 bps` shock above qualifying stress |
| **Asymmetric Stagflation Shock** | **`32.56%`** | Share of households with $\text{RDS}_i < 0$ under rate renewal shock, `-10%` real after-tax income shock, and `+5%` p.a. MBM cost shock |
| **National HELOC Covenant Freeze Rate** | **`6.54%`** | Share of Canadian households experiencing $H_{i, \text{new}} = 0$ at $\delta_{\text{HPI}} = -30\%$ |
| **Median CHFRI (Ages 35–44)** | **`38.9 / 100`** | Mid-career composite resilience trough under OSFI `7.50%` qualifying stress |
| **Sub-3-Month Liquid Reserve Share (Ages 35–44)** | **`61.7%`** | Active debtors aged 35–44 holding fewer than `3.0` months of tax-adjusted liquid reserves ($L_{\text{adj}, i}$) |
| **Active-Debtor After-Tax DSR (Ages 35–44)** | **`20.89%`** | Median conditional active-debtor after-tax DSR at `7.50%` OSFI stress rate |
| **Unconditional vs. Active-Debtor DSR (Ages 25–34)** | **`21.51%` vs. `77.7%` mean (`9.8%` median)** | Dilution bias comparison across full population ($\Omega$) vs. conditional active debtors ($\Omega_D$) |

---

## 5. Locked Household Archetypes & Personas

| Metric | P-01 (Toronto Pro) | P-02 (Vancouver Senior) | P-04 (Montreal Renter) | Archetype A (Vancouver Investor) | Archetype B (Toronto Multi-Gen) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Net Income ($Y_{\text{net}}$)** | `$145,000` | `$42,000` | `$82,000` | `$105,000` | `$110,000` |
| **Property Value ($V_0$)** | `$1,200,000` | `$1,800,000` | `$0` | `$825,000` | `$980,000` |
| **Mortgage ($M$)** | `$720,000` | `$0` | `$0` | `$610,000` | `$580,000` |
| **HELOC Drawn ($H_{\text{drawn}}$)** | `$45,000` | `$80,000` | `$0` | `$0` | `$0` |
| **HELOC Undrawn ($H_{\text{undrawn}}$)** | `$0` | `$0` | `$0` | `$50,000` | `$60,000` |
| **Consumer Debt ($C_{\text{other}}$)** | `$25,000` | `$0` | `$13,000` | `$0` | `$0` |
| **Pre-Shock CLTV** | `63.75%` | `4.44%` | N/A | `80.00%` | `65.31%` |
| **Annual $\text{RDS}$ (Stressed)** | `-$18,000` (`-$1,500/mo`) | `-$7,200` (`-$600/mo`) | `+$36,804` (`+$3,067/mo`) | `-$10,959` (`-$913.25/mo`) | `-$13,925` (`-$1,160.42/mo`) |
| **$\text{MLE}_{\text{Cash+TFSA}}$** | `18.0 mo` | `30.0 mo` | $\infty$ | `19.7 mo` | `18.1 mo` |
| **$\text{MLE}_{\text{Total}}$** | — | — | $\infty$ | `38.1 mo` | `39.2 mo` |
| **B-20 Freeze Threshold** | — | — | N/A | `-7.58%` HPI | `-26.02%` HPI |
