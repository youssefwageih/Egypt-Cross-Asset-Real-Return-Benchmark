# 📊 Investment Options in Egypt: A Data-Backed Comparison

![World Bank](https://img.shields.io/badge/Data-World_Bank_API-009FDA?style=flat)
![Yahoo Finance](https://img.shields.io/badge/Market_Data-Yahoo_Finance-6001D2?style=flat)
![Global Property Guide](https://img.shields.io/badge/Real_Estate-Global_Property_Guide_%26_IMF-D97706?style=flat)
![Microsoft Excel](https://img.shields.io/badge/Microsoft_Excel-Data_Analysis-217346?style=flat&logo=microsoft-excel&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-blue.svg?style=flat)

---

# Introduction

## The Problem: Where to Allocate Capital During Egypt's Economic Crisis?

Since 2016 — and accelerating sharply between 2022 and 2026 — Egypt's economy has experienced recurring macroeconomic pressures that fundamentally challenge traditional wealth-preservation strategies:

- **Currency Depreciation:** The Egyptian Pound lost over **85% of its value against the US Dollar** between 2015 (`7.69 EGP/USD`) and late 2026 (`53.83 EGP/USD`), turning nominal local-currency gains into real losses when measured in hard currency.
- **Persistent Inflation Spikes:** Annual CPI inflation surged to **`29.5%` (2017)**, **`33.9%` (2023)**, and **`28.3%` (2024)** before moderating toward **`~14.1%–14.3%`** in 2025–2026 — eroding purchasing power across cash, fixed income, and even real estate sticker prices.
- **Elevated Interest Rates & Liquidity Shifts:** Monetary tightening pushed policy rates to a record **`27.25%`** overnight deposit rate in 2024 (`20.00%` in late 2026), creating a difficult trade-off between high nominal bank yields and real return erosion during devaluation shocks.
- **No Obvious "Risk-Free" Alternative:** Every mainstream asset class carries a major flaw under crisis conditions:
  - **Bank Deposits** look attractive at ~20% nominal returns, yet turn sharply negative in real terms whenever inflation or FX spikes.
  - **Gold & Silver** are widely assumed to be lossless stores of value, yet Gold spent **8.9 years underwater in USD (2011–2020)** and Silver dropped **`-72.2%` (2011–2020)** and **`-39.0%` USD in 2026**.
  - **USD Cash** hedges devaluation (`+600%` vs. EGP since 2015) but generates zero yield and loses purchasing power to US inflation.
  - **Egyptian Equities (EGX)** deliver strong nominal EGP rallies (`EGX 30 +40.7%`, `EGX 100 +55.3%` in 2025) but absorb severe USD drawdowns during FX, rate, outflow, and geopolitical shocks.
  - **Real Estate** is commonly treated as an "always-up" inflation shield — yet inflation-adjusted data reveals steep **real price declines (`-55.9%` over 10 years)**, leaving **rental yield** as the primary real-return driver.

> **Data-Quality Note:** `2025` World Bank deposit/lending/real-rate fields are `NaN` upstream (not yet published by World Bank), and Yahoo Finance monthly ETF series reflect **Feb 2026** peaks of **`$483.75` (`GLD`)** and **`$84.99` (`SLV`)** prior to the late-2026 pullback — these are genuine upstream values, not ETL errors.

## Objective

Evaluating investment options in Egypt requires separating **headline nominal numbers** from **inflation-adjusted, currency-adjusted reality**. This repository tests the true risk-return profile of each major asset class — **Gold & Silver**, **Bank Deposits / Fixed Income**, **USD Cash**, **Egyptian Equities (`EGX 30`, `EGX 50 EWI`, `EGX 100 EWI` & `EGX 70 EWI`)**, and **Real Estate** — using **verifiable public datasets** bundled directly inside [`csv_files/macro_investment/`](csv_files/macro_investment/) and all **22 Global Property Guide & IMF reports** inside [`source_reports/`](source_reports/).

---

# 1. Gold & Silver: Fact-Checking *"Gold Is a Store of Value, So It Never Loses"*

![Gold and Silver Reality Check 2010-2026](assets/fig1_gold_silver_2010_2026.png)
*Figure 1: Monthly USD prices for Gold (`GLD`) and Silver (`SLV`), Jan 2010 – Dec 2026. Data: [`gold_silver_2010_2026_usd.csv`](csv_files/macro_investment/gold_silver_2010_2026_usd.csv) (Source: Yahoo Finance).*

| Fact-Check Claim | Verdict | Data Evidence |
| :--- | :--- | :--- |
| **"Gold is a store of value, so it never loses."** | **False** *(over short-to-medium horizons)* | `GLD` peaked in **Aug 2011 (`$177.72`)**, fell **`-42.91%`** to **Dec 2015 (`$101.46`)**, and took **`8.9 years`** (`Jul 2020`, `$185.43`) to reclaim its 2011 USD peak. From `Dec 2025 → Dec 2026`, Gold spot also fell **`-16.0%` in USD (`-5.2%` in EGP)**. |
| **"Silver behaves like a low-risk store of value."** | **False** | `SLV` peaked in **Apr 2011 (`$46.88`)**, crashed **`-72.16%`** to **Mar 2020 (`$13.05`)**, and took **`14.6 years`** (`Nov 2025`, `$51.21`) to recover its 2011 USD peak. From `Dec 2025 → Dec 2026`, Silver spot fell **`-39.0%` in USD (`-31.2%` in EGP)**. |

---

# 2. Bank Deposits vs. Inflation & FX Depreciation

![Bank Deposits vs Inflation and USD/EGP](assets/fig2_banks_inflation_fx.png)
*Figure 2: Egypt deposit interest rate vs. CPI inflation and USD/EGP exchange rate, 2015–2026. Data: [`egypt_macro_worldbank.csv`](csv_files/macro_investment/egypt_macro_worldbank.csv) & [`usd_egp_exchange_rate_monthly.csv`](csv_files/macro_investment/usd_egp_exchange_rate_monthly.csv).*

| Year | CPI Inflation (%) | Bank Deposit Rate (%) | Real Spread (Deposit − CPI) | USD/EGP Rate |
| :--- | ---: | ---: | ---: | ---: |
| **2015** | 10.37% | 6.91% | -3.46 pp | 7.69 |
| **2017** | **29.51%** | 12.09% | **-17.41 pp** | 17.78 |
| **2022** | 13.90% | 8.43% | -5.47 pp | 19.16 |
| **2023** | **33.88%** | 12.65% | **-21.23 pp** | 30.63 |
| **2024** | **28.27%** | 19.16% | **-9.11 pp** | 45.30 |
| **2025** | 14.07% | — *(WB pending)* | — | 49.23 |
| **2026\*** | **14.3%** *(Nov '26)* | **20.00%** *(CBE overnight)* | **+5.7 pp** *(before tax)* | **53.83** *(Dec '26)* |

- **Key Finding:** High nominal interest rates (~20%) yield a modest positive spread during stable inflation periods, but turn **deeply negative (`-9` to `-21 pp`)** during devaluation shocks, while **USD/EGP rose `+600%` (`7.69` → `53.83`)** from 2015 to Dec 2026.

---

# 3. Egyptian Equities: Monthly Price Trends & EGX Indices (`30`, `50 EWI`, `100 EWI`, `70 EWI`)

![Egyptian Equities Monthly USD Trends and EGX Indices](assets/fig3_egx_shocks_and_alternatives.png)
*Figure 3: Clean monthly USD price paths (`Jan 2017 = 100`) for 6 EGX blue chips vs. S&P 500 (`SPY`), alongside EGX index nominal EGP returns. Data: [`egypt_stocks_egx_bluechips_monthly.csv`](csv_files/macro_investment/egypt_stocks_egx_bluechips_monthly.csv), [`egx_indices_2024_2026.csv`](csv_files/macro_investment/egx_indices_2024_2026.csv), & [`global_benchmark_spy_monthly.csv`](csv_files/macro_investment/global_benchmark_spy_monthly.csv).*

### EGX Index Performance (2024–2026, Nominal EGP)

| Index | Status | 2024 Close / Return | 2025 Close / Return | Late Dec 2026 Level / YTD |
| :--- | :--- | :--- | :--- | :--- |
| **EGX 30** *(Market-Cap Weighted)* | Active | `29,740 pts` (**+19.47%**) | `41,828.97 pts` (**+40.65%**) | `50,761 pts` (**+21.35% YTD**) |
| **EGX 50 EWI** *(Equal Weighted)* | **Discontinued** | — | — | **Suspended by EGX on Aug 1, 2023** *(no 2024–2026 data)* |
| **EGX 100 EWI** *(Broad Market)* | Active | `11,217.62 pts` | `~17,425 pts` (**+55.34%**) | `~22,149 pts` (**+27.11% YTD**) |
| **EGX 70 EWI** *(Mid/Small Cap)* | Active | — | (**+61.19%**) | `~16,555 pts` *(active EWI benchmark)* |

### Primary Drivers of Egyptian Equity Shocks
1. **Currency Devaluations & FX Scarcity** (Nov 2016; Mar 2022–Mar 2024) — compress USD valuations and raise import costs.
2. **Interest Rate Hikes & High Inflation** (`27.25%` CBE peak in 2024) — lift borrowing costs and pull liquidity toward T-bills/CDs.
3. **Foreign Portfolio ("Hot Money") Outflows** — global risk-off waves trigger sudden emerging-market exits.
4. **Macro Risk Sentiment & Geopolitical Shocks** — regional conflicts raise country risk premiums across equity multiples.

---

# 4. Egyptian Real Estate: Full Findings From All 22 Reports

All figures below come directly from the **22 Global Property Guide & IMF PDF reports** in [`source_reports/`](source_reports/), saved in [`egypt_hpi_quarterly_2020_2026.csv`](csv_files/macro_investment/egypt_hpi_quarterly_2020_2026.csv) and [`egypt_real_estate_macro_gpg.csv`](csv_files/macro_investment/egypt_real_estate_macro_gpg.csv).

## 4A. Past vs. Current House Prices: Nominal vs. Inflation-Adjusted (Real)

![Egypt House Price Index 24 Quarters](assets/fig4_real_estate_nominal_vs_real.png)
*Figure 4: 24-quarter Egypt House Price Index (`2020 Q3 – 2026 Q2`) YoY % nominal vs. real, and cumulative return by horizon (`1Y` to `13.8Y`). Data: [`egypt_hpi_quarterly_2020_2026.csv`](csv_files/macro_investment/egypt_hpi_quarterly_2020_2026.csv).*

| Horizon / Period | Nominal Change | Real (Inflation-Adjusted) | Key Context |
| :--- | ---: | ---: | :--- |
| **Latest Quarter (`2026 Q2`)** | `+15.13%` QoQ | `+13.89%` QoQ | Index level **`6,003.00`** (rebound after Q1 drop) |
| **Prior Quarter (`2026 Q1`)** | **`-16.99%` QoQ** | **`-22.63%` QoQ** | Sharpest single-quarter real drop (`-20.30%` real YoY) |
| **Year-on-Year (`2026 Q2` HPI)** | `-2.18%` YoY | **`-13.37%` YoY** | Real home values fell over the latest 12 months |
| **1-Year** *(comparison report)* | **`-12.52%`** | — | Softest 1-year nominal print among MENA peers |
| **3-Year** *(comparison report)* | `+43.88%` | **`-16.16%`** | Nominal gains fully erased by inflation |
| **5-Year** *(comparison report)* | — | **`-24.12%`** | Worst 5-year real return in MENA |
| **10-Year** *(comparison report)* | **`+145.68%`** | **`-55.89%`** | #1 nominal in MENA, worst real in MENA |
| **10-Year** *(HPI page tracker)* | **`+174.99%`** | **`-59.94%`** | Same conclusion across index trackers |
| **13.8 Years (`2012 Q3 → 2026 Q2`)** | **`+222.74%`** (`+8.89%/yr`) | **`-51.86%`** (`-5.18%/yr`) | Over 55 quarters, real prices were cut **in half** |

## 4B. City-by-Bedroom Asking Prices, Rents, Rental Yields & 1-Bed Trend (H2 2026, USD)

![Egypt Property Cities Yields and 1-Bed Trend](assets/fig5_egypt_property_cities_yields_costs.png)
*Figure 5: H2 2026 city asking prices (`1–3 Bed`, USD) with all-bed rental yields, plus H1 2024 – H2 2026 1-bed USD price shifts.*

| City | 1-Bed Price / Rent | 2-Bed Price / Rent | 3-Bed Price / Rent | All-Bed Gross Yield | 1-Bed Gross Yield |
| :--- | :--- | :--- | :--- | ---: | ---: |
| **Cairo (All)** | `$73,000` / `$770` | `$116,000` / `$990` | `$136,000` / `$990` | **10.86%** | **12.66%** |
| **Cairo (New Cairo)** | `$100,000` / `$780` | `$156,000` / `$1,130` | `$157,000` / `$1,140` | **9.38%** | **9.36%** |
| **Cairo (6th of October)** | `$220,000` / `$770` | `$196,000` / `$960` | `$208,000` / `$1,240` | 5.49% | 4.20% |
| **Alexandria** | — / — | `$86,000` / `$400` | `$138,000` / `$480` | 4.49% | — |

- **1-Bed USD Price Divergence (`H1 2024 → H2 2026`):** **6th of October** rose **`+35.8%`** (`$162K → $220K`), while **New Cairo** dropped **`-29.6%`** (`$142K → $100K`) and **Cairo (All)** fell **`-32.4%`** (`$108K H1 '25 → $73K H2 '26`).

## 4C. Return From Price Changes vs. Rental Income + Taxes & Roundtrip Costs

- **Price Appreciation vs. Rental Yield:** Over 10 years, price changes alone delivered **`-55.89%` real** (`-5.18%/yr` over 13.8 yrs on the HPI tracker), whereas **gross rental yields average `7.68%` nationally** (up to `10.86%` all-bed / `12.66%` 1-bed in Cairo). **Total real estate return in Egypt is driven heavily by rental income, not real capital appreciation.**
- **Effective Rental Income Tax** *(50% deemed expense deduction, `Guide to Property Taxes in Egypt.pdf`)*:
  - **`9.50%`** effective rate at `$1,500/mo` rental income
  - **`11.20%`** at `$6,000/mo`
  - **`12.50%`** at `$12,000/mo` *(vs. `27.5%` headline top personal rate)*
- **Capital Gains / Disposal Tax:** **`2.50%` on gross disposal value** (NOT net profit), paid by the seller.
- **Transaction Roundtrip Costs:** **`6.0%–8.0%`** total (**Buyer pays `4.0%–5.0%`** [Notary `0.5%`, Legal `1.0–2.0%`]; **Seller pays `2.0%–3.0%` agent fee** + `2.5%` transfer/disposal tax).
- **Annual Holding Tax:** **`10%`** of net assessed annual rental value after a `30%` residential maintenance deduction (`7%` of assessed annual rental value).

## 4D. MENA Regional Benchmarks (Yields, Price-to-Rent, Real Price Change & GDP)

| Country | Gross Yield (All / 1-Bed) | Price-to-Rent Ratio | 10Y Real Price Change | 5Y Rent Change (Nom.) | GDP/Capita (USD) | 5Y Real GDP/Cap Growth |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: |
| **Turkey** | **7.86%** / `10.68%` (Ist.) | **14 yrs** | — *(+100.0% since 2010)* | — | `$18,230` | **+71.32%** |
| **Egypt** | **7.68%** / **`12.66%`** (Cairo) | **15 yrs** *(buy-favorable)* | **`-55.89%`** | — | `$3,580` | `+10.19%` |
| **Saudi Arabia** | 7.45% / `3.00%` (Riyadh) | 17 yrs | — *(+15.4% since 2010)* | `+43.13%` | `$35,840` | `+17.88%` |
| **Morocco** | 7.36% / `7.93%` (Casa.) | 15 yrs | — *(-22.2% since 2010)* | `+5.27%` | `$5,150` | `+16.03%` |
| **Tunisia** | 5.35% / `8.17%` (Tunis) | 20 yrs | `+6.83%` | `+28.55%` | `$4,830` | `+19.98%` |
| **UAE** | 5.21% / `5.33%` (Dubai) | 21 yrs | **`+31.83%`** | **`+84.30%`** | `$53,840` | `+12.66%` |
| **Qatar** | 4.99% / `4.90%` (Doha) | 20 yrs | `-6.84%` | `+6.14%` | **`$76,530`** | `+13.59%` |

*(Price-to-Rent guide from GPG: `< 16` = generally cheaper to buy than rent; `17–20` = comparable; `> 21` = generally cheaper to rent.)*

---

# Cross-Asset Comparison Summary

| Asset Class | Primary Strength | Primary Risk / Limitation |
| :--- | :--- | :--- |
| **Gold** | Long-term macro & FX hedge | **Can lose value for years** (`-42.9%`, **8.9 yrs** underwater 2011–2020; `-16.0%` in 2026 USD) |
| **Silver** | Strong cyclical commodity upside | Extreme volatility (`-72.2%`, **14.6 yrs** underwater; `-39.0%` in 2026 USD) |
| **Bank Deposits (~20%)** | Nominal principal stability & liquidity | Negative real returns during devaluation/inflation spikes (`-9` to `-21 pp`) |
| **Egyptian Equities (EGX)** | Strong 2025–2026 nominal rallies (`EGX 30 +40.7%`, `EGX 100 +55.3%` in 2025) | Heavy USD drawdowns during FX, rate, outflow & geopolitical shocks |
| **USD Cash** | Low-volatility FX hedge (`+600%` vs. EGP since 2015) | Earns zero yield; loses purchasing power to US inflation |
| **Real Estate** | Tangible asset + **`7.68%`–`12.66%` rental yields** | **`-55.9%` 10Y real price drop**, `6–8%` roundtrip costs, `2.5%` gross disposal tax & low liquidity |



---

## 📁 Repository Contents

```text
.
├── assets/
│   ├── fig1_gold_silver_2010_2026.png                # Gold & Silver 2010–2026 USD cycle
│   ├── fig2_banks_inflation_fx.png                   # Deposit rates vs. CPI inflation vs. USD/EGP
│   ├── fig3_egx_shocks_and_alternatives.png          # Clean stock line graphs + EGX 30/100/70
│   ├── fig4_real_estate_nominal_vs_real.png          # 24-quarter HPI YoY + multi-horizon returns
│   └── fig5_egypt_property_cities_yields_costs.png   # City/bed prices, yields & 1-bed USD trend
├── csv_files/
│   └── macro_investment/                             # All exact datasets used in charts + tables
│       ├── asset_comparison_2025_2026.csv
│       ├── asset_comparison_summary.csv
│       ├── egx_indices_2024_2026.csv
│       ├── egypt_hpi_quarterly_2020_2026.csv
│       ├── egypt_macro_worldbank.csv
│       ├── egypt_real_estate_macro_gpg.csv
│       ├── egypt_stocks_egx_bluechips_monthly.csv
│       ├── global_benchmark_spy_monthly.csv
│       ├── gold_silver_2010_2026_usd.csv
│       ├── gold_silver_usd_egp_monthly.csv
│       ├── usd_egp_exchange_rate_monthly.csv
│       └── DATA_SOURCES.md
├── source_reports/                                   #Global Property Guide & IMF PDF reports
└── README.md
```
