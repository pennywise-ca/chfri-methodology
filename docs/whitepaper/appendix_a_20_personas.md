# Appendix A: Canonical 20-Persona Household Stress Matrix (`P-01`–`P-20`)

**Author:** Jeremy Pillon, CFP®  
**Study:** Canadian Household Financial Resilience Study (CHFRI) — Monograph v1.0  

---

## A.1 Methodology & Rate-Tier Parameterization

To translate population-level copula distributions into concrete household balance sheets, Appendix A maps 20 representative Canadian household archetypes (`P-01` through `P-20`) directly to unique empirical medoid records drawn from the 500,000-profile Student's $t_4$-copula synthetic vault (`26` SGC strata), anchored to Statistics Canada's 2023 Survey of Financial Security (`13M0006X`) lifecycle income and net-worth benchmarks. Every profile satisfies the exact balance-sheet accounting identity ($\text{Total Assets} - \text{Total Debt} = \text{Net Worth}$) and separates mortgage principal from consumer debt.

Monthly mortgage principal-and-interest payments are evaluated across four canonical interest-rate tiers using a 25-year amortization and statutory semi-annual compounding (*Interest Act*, R.S.C., 1985, c. I-15, s. 6), alongside a combined **Stagflation Shock** (`-15%` after-tax income and `+10%` essential non-debt living expenses evaluated at `7.50%` OSFI MQR):

| Rate Tier | Nominal Annual Rate | Effective Monthly Rate ($i_m$) | Annual Mortgage Constant ($K$, 25-Yr Amort.) | Monthly Payment per `$100,000` Mortgage |
| :--- | ---: | ---: | ---: | ---: |
| **Tier 1: FP Canada PAG Benchmark** | `4.40%` | `0.3634%` | `6.5751%` | `$547.92` |
| **Tier 2: Dec 9, 2026 Implied Prime** | `4.95%` | `0.4083%` | `6.9451%` | `$578.76` |
| **Tier 3: CHFRI Renewal Stress** | `5.50%` | `0.4532%` | `7.3247%` | `$610.39` |
| **Tier 4: OSFI Guideline B-20 MQR** | `7.50%` | `0.6155%` | `8.7787%` | `$731.56` |

Monthly Residual Disposable Surplus ($RDS$) equals monthly after-tax income minus SFS-calibrated essential non-debt living expenses (`50.0%` baseline ratio), monthly mortgage debt service at the specified rate tier, and monthly consumer-debt service (`2.50%` monthly blended revolving/installment factor). Where stagflation pushes $RDS < 0$, dynamic survival runway ($MLE_{\text{dynamic}}$) is computed at `20.99%` revolving APR ($r_{cc} = 1.7492\%$/month).

---

## A.2 Reconciled 20-Persona Balance Sheet & Multi-Tier Cash-Flow Matrix

| ID | Household Archetype | Tenure & Region | After-Tax Income | Mortgage Debt | Consumer Debt | Liquid Reserves | Net Worth | RDS @ `4.40%` | RDS @ `4.95%` | RDS @ `5.50%` | RDS @ `7.50%` | Stagflation RDS (`Dyn Runway`) |
| :--- | :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **P-01** | Toronto Mortgaged Millennial Family (`35–44`) | Mortgaged (National 26-SGC) | `$134,457` | `$430,000` | `$22,000` | `$14,500` | `$438,193` | `+$2,696` | `+$2,564` | `+$2,428` | `+$1,907` | `-$334` (`32.6m`) |
| **P-02** | Vancouver High-Leverage Owner (`35–44`) | Mortgaged (National 26-SGC) | `$143,911` | `$626,243` | `$35,000` | `$20,000` | `$621,207` | `+$1,690` | `+$1,497` | `+$1,299` | `+$540` | `-$1,859` (`9.9m`) |
| **P-03** | GTA Young Starter Renter (`25–34`) | Renter (National 26-SGC) | `$55,658` | `$0` | `$10,500` | `$6,250` | `$139,500` | `+$2,057` | `+$2,057` | `+$2,057` | `+$2,057` | `+$1,129` (`Solvent`) |
| **P-04** | Calgary Dual-Income Renewal Household (`35–44`) | Mortgaged (National 26-SGC) | `$133,877` | `$73,732` | `$34,258` | `$15,452` | `$800,685` | `+$4,318` | `+$4,295` | `+$4,272` | `+$4,182` | `+$1,951` (`Solvent`) |
| **P-05** | Montreal Mid-Career Mortgaged Family (`35–44`) | Mortgaged (National 26-SGC) | `$126,483` | `$95,000` | `$14,000` | `$9,963` | `$605,709` | `+$4,400` | `+$4,370` | `+$4,340` | `+$4,225` | `+$2,117` (`Solvent`) |
| **P-06** | Entry-Level Gen-Z Urban Renter (`18–24`) | Renter (National 26-SGC) | `$42,297` | `$0` | `$5,750` | `$1,900` | `$24,535` | `+$1,619` | `+$1,619` | `+$1,619` | `+$1,619` | `+$914` (`Solvent`) |
| **P-07** | Ottawa Public-Sector Mortgaged Couple (`35–44`) | Mortgaged (National 26-SGC) | `$118,575` | `$390,000` | `$11,000` | `$30,000` | `$620,989` | `+$2,529` | `+$2,408` | `+$2,285` | `+$1,813` | `-$164` (`82.8m`) |
| **P-08** | Edmonton Skilled-Trades Homeowner (`25–34`) | Mortgaged (National 26-SGC) | `$103,731` | `$179,533` | `$34,974` | `$15,129` | `$379,639` | `+$2,464` | `+$2,409` | `+$2,352` | `+$2,134` | `+$406` (`Solvent`) |
| **P-09** | Halifax Newly-Mortgaged Atlantic Family (`25–34`) | Mortgaged (Atlantic) | `$98,823` | `$85,000` | `$23,980` | `$9,500` | `$1,240,174` | `+$3,052` | `+$3,026` | `+$2,999` | `+$2,896` | `+$1,249` (`Solvent`) |
| **P-10** | Winnipeg Moderate-Debt Homeowner (`45–54`) | Mortgaged (National 26-SGC) | `$131,097` | `$94,270` | `$22,959` | `$33,999` | `$963,826` | `+$4,372` | `+$4,343` | `+$4,313` | `+$4,199` | `+$2,014` (`Solvent`) |
| **P-11** | Ontario CCPC / Self-Employed Owner (`45–54`) | Mortgaged (Ontario) | `$227,713` | `$270,000` | `$52,500` | `$72,500` | `$3,125,214` | `+$6,696` | `+$6,613` | `+$6,528` | `+$6,200` | `+$2,405` (`Solvent`) |
| **P-12** | Mid-Career Single-Parent Urban Renter (`35–44`) | Renter (Ontario) | `$30,000` | `$0` | `$15,500` | `$1,000` | `$114,490` | `+$863` | `+$863` | `+$863` | `+$863` | `+$363` (`Solvent`) |
| **P-13** | BC HELOC-Exposed Mid-Life Owner (`45–54`) | Mortgaged (National 26-SGC) | `$161,664` | `$360,000` | `$70,645` | `$13,000` | `$1,283,249` | `+$2,997` | `+$2,886` | `+$2,772` | `+$2,336` | `-$358` (`28.4m`) |
| **P-14** | SW Ontario / Regional Manufacturing Owner (`45–54`) | Mortgaged (Ontario) | `$121,805` | `$190,000` | `$15,000` | `$13,000` | `$1,736,503` | `+$3,659` | `+$3,601` | `+$3,540` | `+$3,310` | `+$1,280` (`Solvent`) |
| **P-15** | Pre-Retirement High-Equity Owner (`55–64`) | Mortgaged (National 26-SGC) | `$117,480` | `$250,000` | `$10,000` | `$35,879` | `$1,954,807` | `+$3,275` | `+$3,198` | `+$3,119` | `+$2,816` | `+$858` (`Solvent`) |
| **P-16** | Pre-Retirement Vulnerable Renter (`55–64`) | Renter (National 26-SGC) | `$66,661` | `$0` | `$14,728` | `$4,000` | `$116,474` | `+$2,409` | `+$2,409` | `+$2,409` | `+$2,409` | `+$1,298` (`Solvent`) |
| **P-17** | Mortgage-Free Affluent Early Retiree (`65–74`) | Mortgage-Free Owner (National 26-SGC) | `$97,925` | `$0` | `$5,250` | `$67,000` | `$2,145,408` | `+$3,949` | `+$3,949` | `+$3,949` | `+$3,949` | `+$2,317` (`Solvent`) |
| **P-18** | Mortgaged Senior Carrying Debt Past 65 (`65–74`) | Mortgaged (National 26-SGC) | `$70,400` | `$150,000` | `$17,500` | `$6,000` | `$1,075,567` | `+$1,674` | `+$1,628` | `+$1,580` | `+$1,399` | `+$225` (`Solvent`) |
| **P-19** | Fixed-Income Senior Renter (`75–85+`) | Renter (National 26-SGC) | `$41,314` | `$0` | `$1,050` | `$5,250` | `$150,811` | `+$1,695` | `+$1,695` | `+$1,695` | `+$1,695` | `+$1,007` (`Solvent`) |
| **P-20** | House-Rich Cash-Constrained Senior Owner (`75–85+`) | Mortgage-Free Owner (National 26-SGC) | `$41,675` | `$0` | `$4,210` | `$3,900` | `$1,198,792` | `+$1,631` | `+$1,631` | `+$1,631` | `+$1,631` | `+$937` (`Solvent`) |

---

## A.3 Key Diagnostic Takeaways from the Reconciled Matrix

1. **Rate-Only Solvency vs. CES Liquid-Buffer Fragility:** Because `76.47%` of Canadian households remain cash-flow positive (`RDS > 0`) at `7.50%` OSFI MQR (`23.53%` in deficit), all 20 empirical medoid profiles remain solvent under rate-only stress. However, **15 of the 20 medoid personas hold liquid reserves below three months of after-tax income**, triggering the non-compensatory CES floor ($\rho = -1.0$) well before monthly cash flow turns negative.
2. **Stagflation Deficit Tipping & Dynamic Runway Compression:** Under a combined stagflation shock (`-15%` after-tax income and `+10%` essential living expenses at `7.50%` MQR—where national deficit incidence reaches `32.56%`), four high-leverage medoids (`P-01`, `P-02`, `P-07`, `P-13`) tip directly into monthly deficits (`-$164/mo` to `-$1,859/mo`), and `P-02` hits a **`9.9`-month dynamic revolving credit cliff** (`10.8` linear months compressed by `20.99%` APR compounding).
3. **Statutory & Collateral Asymmetries:** Self-employed owners (`P-11`) require strict ring-fencing of *ITA* ss. 227(4)–(4.2) and 224.1 Crown trusts, HELOC-exposed owners (`P-13`) face a `-30%` HPI freeze cliff under OSFI B-20's `65%` LTV cap, and house-rich retirees (`P-20`) face *ITR* s. 103 withholding haircuts (`10%–30%` non-QC; `5%–15%` federal in QC) if forced to tap registered savings.
