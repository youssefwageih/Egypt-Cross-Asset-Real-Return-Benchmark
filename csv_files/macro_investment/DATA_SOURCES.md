# Data Sources & Dictionary

Every CSV in this folder is the direct source data used to build the 5 editorial charts in [`assets/`](../../assets/) and all tables in [`README.md`](../../README.md).

| File | Source | Range | Used In | Description |
| :--- | :--- | :--- | :--- | :--- |
| [`gold_silver_2010_2026_usd.csv`](gold_silver_2010_2026_usd.csv) | Yahoo Finance (`GLD`, `SLV`) | Monthly, Jan 2010–Dec 2026 | `fig1_gold_silver_2010_2026.png` | Gold & silver 2010–2026 USD history & drawdowns |
| [`gold_silver_usd_egp_monthly.csv`](gold_silver_usd_egp_monthly.csv) | Yahoo Finance (`GC=F`, `GLD`, `SI=F`, `SLV`, `EGP=X`) | Monthly, Jan 2017–Dec 2026 | README tables | Gold & silver prices in USD/oz and EGP/gram |
| [`egypt_macro_worldbank.csv`](egypt_macro_worldbank.csv) | World Bank API v2 (`EGY`) | Annual, 1986–2025 | `fig2_banks_inflation_fx.png` | CPI inflation, deposit/lending rates, real rate, official FX, GDP/cap |
| [`usd_egp_exchange_rate_monthly.csv`](usd_egp_exchange_rate_monthly.csv) | Yahoo Finance (`EGP=X`) | Monthly, Jan 2017–Dec 2026 | `fig2_banks_inflation_fx.png` | Monthly USD/EGP exchange rate & cumulative depreciation |
| [`egx_indices_2024_2026.csv`](egx_indices_2024_2026.csv) | EGX, Trading Economics, Mubasher | 2024–Dec 2026 | `fig3_egx_shocks_and_alternatives.png` | **EGX 30**, **EGX 50 EWI** (discontinued Aug 2023), **EGX 100 EWI**, **EGX 70 EWI** |
| [`egypt_stocks_egx_bluechips_monthly.csv`](egypt_stocks_egx_bluechips_monthly.csv) | Yahoo Finance (`COMI.CA`, `TMGH.CA`, `SWDY.CA`, `HRHO.CA`, `ETEL.CA`, `ABUK.CA`) | Monthly, Jan 2017–Nov 2026 | `fig3_egx_shocks_and_alternatives.png` | Clean monthly USD & EGP series for 6 major EGX stocks |
| [`global_benchmark_spy_monthly.csv`](global_benchmark_spy_monthly.csv) | Yahoo Finance (`SPY`) | Monthly, Jan 2017–Dec 2026 | `fig3_egx_shocks_and_alternatives.png` | S&P 500 global equity benchmark |
| [`egypt_hpi_quarterly_2020_2026.csv`](egypt_hpi_quarterly_2020_2026.csv) | Global Property Guide / Aqarmap (`Egypt House Price Index.pdf`) | 24 quarters, 2020 Q3–2026 Q2 | `fig4_real_estate_nominal_vs_real.png` | Nominal & real QoQ/YoY % and index levels |
| [`egypt_real_estate_macro_gpg.csv`](egypt_real_estate_macro_gpg.csv) | All 22 PDFs in [`source_reports/`](../../source_reports/) | H1 2024–H2 2026 | `fig4` & `fig5` + README | Multi-horizon returns, city/bed prices & rents, yields, taxes, costs, MENA peers |
| [`asset_comparison_summary.csv`](asset_comparison_summary.csv) | Derived from monthly series | Jan 2017–Nov/Dec 2026 | README summary | Total return %, CAGR %, and max drawdown % (USD & EGP) |
| [`asset_comparison_2025_2026.csv`](asset_comparison_2025_2026.csv) | Derived from monthly series | Jan 2025–Nov/Dec 2026 | README summary | 2025–2026 recent total return %, CAGR %, and max drawdown % |
