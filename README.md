# Capital Controls and the Elasticity of Stablecoin Dependence

Replication data for the paper **"Capital Controls and the Elasticity of Stablecoin Dependence: Evidence from Stablecoin Trust Shocks."**

This repository contains the data used in the empirical analysis: monthly country-level stablecoin flows, the Chinn-Ito capital-account openness (KAOPEN) index, control variables, and the merged analysis panel.

## Data files

### Main data

| File | Description |
|---|---|
| `data/stablecoin_holdings_release.csv` | Country–month panel of stablecoin flows: 188 economies, 2018-01 to 2025-12. Columns: `year_month`, `country` (ISO-3), `country_name`, `weo_group`, `inflow`, `outflow`, `net`, `holdings`. |
| `data/stablecoin_flows_release.csv` | Bilateral stablecoin flows (`country_from` → `country_to`), the raw source underlying the holdings panel. |
| `data/kaopen_2023.dta` | Chinn-Ito KAOPEN index of de jure capital-account openness (2023 update). Columns: `cn`, `ccode` (ISO-3), `country_name`, `year`, `kaopen`, `ka_open`. |
| `data/panel.dta` | Merged analysis panel used in the regressions (stablecoin flows + KAOPEN + controls). |

### Control variables (`data/controls/`)

| File | Description |
|---|---|
| `gdp.csv` | GDP (current US$), World Bank WDI (NY.GDP.MKTP.CD). |
| `pop.csv` | Population, total, World Bank WDI (SP.POP.TOTL). |
| `trade.csv` | Trade openness (% of GDP), World Bank WDI (NE.TRD.GNFS.ZS). |
| `wgi_2026.dta` | Worldwide Governance Indicators (WGI), World Bank. Variables include `econ_code` (ISO-3), `wgi_year`, `dimension` (va/rl/cc/…), `estimate`. |

### Event-study coefficients

| File | Description |
|---|---|
| `data/eventstudy_coefs.csv` / `.dta` | Estimated event-study coefficients for the Terra/UST and USDC shocks (relative month, coefficient, standard error, 95% CI). |

## Variable definitions

- `inflow` / `outflow` / `net` / `holdings`: stablecoin inflows, outflows, net flows (inflow − outflow), and holdings, in US dollars.
- `kaopen` / `ka_open`: Chinn-Ito index of capital-account openness (higher = more open = looser controls). `CapitalControl = −kaopen` is used as the treatment intensity (higher = stricter controls).
- `weo_group`: IMF economy group (`AE` = advanced economies, `EMDE` = emerging market and developing economies).

## Data sources

- Stablecoin flows: Reuter, M. (2026). *International Stablecoin Flows, Capital Controls and Currency Crises*. IMF Working Paper No. WP/26/211.
- Capital controls: Chinn, M. D., & Ito, H. (2006). What matters for financial development? *Journal of Development Economics*, 81(1), 163–192 (KAOPEN index, 2023 update).
- Controls: World Bank *World Development Indicators* (WDI) and *Worldwide Governance Indicators* (WGI).

## Reproducing the analysis

1. Merge `stablecoin_holdings_release.csv` with `kaopen_2023.dta` and the control variables (key: ISO-3 `country`/`ccode`/`econ_code`).
2. Construct the treatment and shock variables as described in the paper: `CapitalControl = −kaopen` (pre-shock 2021 value), and `Post_t` dummies for the Terra/UST collapse (May 2022) and the USDC depegging (March 2023).
3. Estimate the difference-in-differences regression
   `Y_it = β·(CapitalControl_i × Post_t) + γ′X_it + μ_i + λ_t + ε_it`
   with country and month fixed effects and country-clustered standard errors, where `Y_it` is the asinh-transformed net stablecoin inflow.

The Stata code (`did_analysis.do`) and the full manuscript are available from the corresponding author.

## Citation

Please cite the paper and the underlying data sources (in particular Reuter, 2026) if you use these data.

## Contact

Jianwei Wei, City University of Macau. E-mail: F26092100235@cityu.edu.mo
