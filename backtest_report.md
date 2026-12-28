# Market Tracker Backtest Report

_Generated: 2026-12-28T06:06:15+00:00_

## Data Sources

- Crypto: Kraken -> Coinbase -> CoinGecko OHLC -> CoinPaprika fallback chain.
- Stocks / ETFs / indices: Stooq -> Yahoo Finance fallback chain.
- Data rows are generated from real market APIs. Mock OHLCV rows are not generated.

## Data Freshness

- Rows: **92,864**
- Symbols: **161**
- Date range: **2024-08-05** to **2026-12-28**

## Latest Signals

| symbol     | date                |         close |   composite_score | signal   | data_source   |
|:-----------|:--------------------|--------------:|------------------:|:---------|:--------------|
| AAPL       | 2026-12-24 00:00:00 |   345.67      |         45        | LONG     | Yahoo Finance |
| ALGO-USD   | 2026-12-28 00:00:00 |     0.1034    |         59.25     | LONG     | Kraken API    |
| AVGO       | 2026-12-24 00:00:00 |   398.38      |         58        | LONG     | Yahoo Finance |
| BLK        | 2026-12-24 00:00:00 |  1142.03      |         43        | LONG     | Yahoo Finance |
| CMCSA      | 2026-12-24 00:00:00 |    27.36      |         81.0833   | LONG     | Yahoo Finance |
| CSCO       | 2026-12-24 00:00:00 |   133.23      |         56.8333   | LONG     | Yahoo Finance |
| DIS        | 2026-12-24 00:00:00 |   136.27      |         56.5      | LONG     | Yahoo Finance |
| DXY-INDEX  | 2026-12-28 00:00:00 |   106.343     |         68.2796   | LONG     | Yahoo Finance |
| IBM        | 2026-12-24 00:00:00 |   284.53      |         71.5833   | LONG     | Yahoo Finance |
| LTC-USD    | 2026-12-28 00:00:00 |    41.56      |         32.6667   | LONG     | Kraken API    |
| META       | 2026-12-24 00:00:00 |   736.89      |         73.5      | LONG     | Yahoo Finance |
| MU         | 2026-12-24 00:00:00 |   760.19      |         41.4167   | LONG     | Yahoo Finance |
| NFLX       | 2026-12-24 00:00:00 |    65.59      |         33.5      | LONG     | Yahoo Finance |
| ORCL       | 2026-12-24 00:00:00 |   120.04      |         31.5      | LONG     | Yahoo Finance |
| SPY        | 2026-12-24 00:00:00 |   740.23      |         55.6667   | LONG     | Yahoo Finance |
| VTI        | 2026-12-24 00:00:00 |   364.72      |         55.6667   | LONG     | Yahoo Finance |
| VZ         | 2026-12-24 00:00:00 |    51.29      |         62.5      | LONG     | Yahoo Finance |
| XLC        | 2026-12-24 00:00:00 |   118.03      |         64.25     | LONG     | Yahoo Finance |
| XLY        | 2026-12-24 00:00:00 |   119.01      |         46.6667   | LONG     | Yahoo Finance |
| AAVE-USD   | 2026-12-28 00:00:00 |    93.39      |         24        | NEUTRAL  | Kraken API    |
| ABBV       | 2026-12-24 00:00:00 |   292.62      |         58.0833   | NEUTRAL  | Yahoo Finance |
| ADA-USD    | 2026-12-28 00:00:00 |     0.123665  |         -7.08333  | NEUTRAL  | Kraken API    |
| ADBE       | 2026-12-24 00:00:00 |   209.3       |        -14.5      | NEUTRAL  | Yahoo Finance |
| AGG        | 2026-12-24 00:00:00 |    95.39      |        -61.3333   | NEUTRAL  | Yahoo Finance |
| AMAT       | 2026-12-24 00:00:00 |   297.52      |        -40.9167   | NEUTRAL  | Yahoo Finance |
| AMD        | 2026-12-24 00:00:00 |   481.1       |         32.4167   | NEUTRAL  | Yahoo Finance |
| AMGN       | 2026-12-24 00:00:00 |   476.44      |         29.6667   | NEUTRAL  | Yahoo Finance |
| AMZN       | 2026-12-24 00:00:00 |   274.21      |         48.75     | NEUTRAL  | Yahoo Finance |
| APT-USD    | 2026-12-28 00:00:00 |     0.3308    |         -9.25     | NEUTRAL  | Kraken API    |
| ARB-USD    | 2026-12-28 00:00:00 |     0.0985    |         -9.25     | NEUTRAL  | Kraken API    |
| ARKK       | 2026-12-24 00:00:00 |    77.2       |         16.0833   | NEUTRAL  | Yahoo Finance |
| ATOM-USD   | 2026-12-28 00:00:00 |     0.9115    |        -18.6667   | NEUTRAL  | Kraken API    |
| AVAX-USD   | 2026-12-28 00:00:00 |     5.617     |         -7.25     | NEUTRAL  | Kraken API    |
| BA         | 2026-12-24 00:00:00 |   162.22      |        -27.75     | NEUTRAL  | Yahoo Finance |
| BAC        | 2026-12-24 00:00:00 |    47.45      |         12.1667   | NEUTRAL  | Yahoo Finance |
| BCH-USD    | 2026-12-28 00:00:00 |   182.48      |         -7.25     | NEUTRAL  | Kraken API    |
| BITO       | 2026-12-24 00:00:00 |    13.1       |          6.41667  | NEUTRAL  | Yahoo Finance |
| BND        | 2026-12-24 00:00:00 |    70.76      |        -61.3333   | NEUTRAL  | Yahoo Finance |
| BONK-USD   | 2026-12-28 00:00:00 |     1.87e-06  |         -1.5      | NEUTRAL  | Kraken API    |
| C          | 2026-12-24 00:00:00 |   112.22      |        -21.6667   | NEUTRAL  | Yahoo Finance |
| CAT        | 2026-12-24 00:00:00 |   588.78      |         -8.75     | NEUTRAL  | Yahoo Finance |
| CL         | 2026-12-24 00:00:00 |    96.31      |          5.16667  | NEUTRAL  | Yahoo Finance |
| COMP-USD   | 2026-12-28 00:00:00 |     9.69      |        -20.6667   | NEUTRAL  | Kraken API    |
| COP        | 2026-12-24 00:00:00 |   136.24      |         19.5833   | NEUTRAL  | Yahoo Finance |
| COST       | 2026-12-24 00:00:00 |  1051.81      |          5.16667  | NEUTRAL  | Yahoo Finance |
| CRV-USD    | 2026-12-28 00:00:00 |     0.12963   |        -14.3333   | NEUTRAL  | Kraken API    |
| CVX        | 2026-12-24 00:00:00 |   209.73      |         25.3333   | NEUTRAL  | Yahoo Finance |
| DASH-USD   | 2026-12-28 00:00:00 |    28.853     |        -10.8333   | NEUTRAL  | Kraken API    |
| DBC        | 2026-12-24 00:00:00 |    28.3       |        -53.6667   | NEUTRAL  | Yahoo Finance |
| DE         | 2026-12-24 00:00:00 |   641.24      |         -7.66667  | NEUTRAL  | Yahoo Finance |
| DIA        | 2026-12-24 00:00:00 |   504.53      |        -25.4167   | NEUTRAL  | Yahoo Finance |
| DOGE-USD   | 2026-12-28 00:00:00 |     0.0475322 |         -7        | NEUTRAL  | Kraken API    |
| DOT-USD    | 2026-12-28 00:00:00 |     0.5258    |        -11.6667   | NEUTRAL  | Kraken API    |
| EEM        | 2026-12-24 00:00:00 |    57.11      |        -47.25     | NEUTRAL  | Yahoo Finance |
| EFA        | 2026-12-24 00:00:00 |   100.62      |        -25.4167   | NEUTRAL  | Yahoo Finance |
| EOG        | 2026-12-24 00:00:00 |   147.72      |         25        | NEUTRAL  | Yahoo Finance |
| ETC-USD    | 2026-12-28 00:00:00 |     4.75      |          2.5      | NEUTRAL  | Kraken API    |
| ETH-USD    | 2026-12-28 00:00:00 |  1554         |         -2.66667  | NEUTRAL  | Kraken API    |
| EWJ        | 2026-12-24 00:00:00 |    89.87      |        -32.6667   | NEUTRAL  | Yahoo Finance |
| FCX        | 2026-12-24 00:00:00 |    51.18      |        -47.5833   | NEUTRAL  | Yahoo Finance |
| FET-USD    | 2026-12-28 00:00:00 |     0.075     |        -10.5      | NEUTRAL  | Kraken API    |
| FIL-USD    | 2026-12-28 00:00:00 |     0.4243    |          2.16667  | NEUTRAL  | Kraken API    |
| FXI        | 2026-12-24 00:00:00 |    31.77      |          6.91667  | NEUTRAL  | Yahoo Finance |
| GDX        | 2026-12-24 00:00:00 |    77.72      |        -49.1667   | NEUTRAL  | Yahoo Finance |
| GDXJ       | 2026-12-24 00:00:00 |    94.59      |        -31.1667   | NEUTRAL  | Yahoo Finance |
| GE         | 2026-12-24 00:00:00 |   360.12      |         50.9167   | NEUTRAL  | Yahoo Finance |
| GLD        | 2026-12-24 00:00:00 |   332.44      |        -48.9167   | NEUTRAL  | Yahoo Finance |
| GOOGL      | 2026-12-24 00:00:00 |   292.91      |          0.916667 | NEUTRAL  | Yahoo Finance |
| GRT-USD    | 2026-12-28 00:00:00 |     0.01331   |        -15.4167   | NEUTRAL  | Kraken API    |
| GS         | 2026-12-24 00:00:00 |   819.19      |        -15.25     | NEUTRAL  | Yahoo Finance |
| HBAR-USD   | 2026-12-28 00:00:00 |     0.04558   |        -23.4167   | NEUTRAL  | Kraken API    |
| HON        | 2026-12-24 00:00:00 |   234.48      |         31.0833   | NEUTRAL  | Yahoo Finance |
| HYG        | 2026-12-24 00:00:00 |    76.37      |         -2.58333  | NEUTRAL  | Yahoo Finance |
| IBIT       | 2026-12-24 00:00:00 |    28.1       |          2.91667  | NEUTRAL  | Yahoo Finance |
| IEF        | 2026-12-24 00:00:00 |    90.73      |        -58.5833   | NEUTRAL  | Yahoo Finance |
| IEMG       | 2026-12-24 00:00:00 |    69.53      |        -45.5      | NEUTRAL  | Yahoo Finance |
| INJ-USD    | 2026-12-28 00:00:00 |     4.958     |         -1.83333  | NEUTRAL  | Kraken API    |
| INTC       | 2026-12-24 00:00:00 |    57.07      |        -33.25     | NEUTRAL  | Yahoo Finance |
| INTU       | 2026-12-24 00:00:00 |   284.41      |          2.41667  | NEUTRAL  | Yahoo Finance |
| ITA        | 2026-12-24 00:00:00 |    75.85      |         47.6667   | NEUTRAL  | Yahoo Finance |
| IWM        | 2026-12-24 00:00:00 |   268.07      |        -23        | NEUTRAL  | Yahoo Finance |
| JPM        | 2026-12-24 00:00:00 |   311.5       |        -11        | NEUTRAL  | Yahoo Finance |
| KO         | 2026-12-24 00:00:00 |    94.07      |          8.5      | NEUTRAL  | Yahoo Finance |
| LDO-USD    | 2026-12-28 00:00:00 |     0.2161    |         23.6667   | NEUTRAL  | Kraken API    |
| LIN        | 2026-12-24 00:00:00 |   508.25      |          5.16667  | NEUTRAL  | Yahoo Finance |
| LINK-USD   | 2026-12-28 00:00:00 |     7.60344   |          7.66667  | NEUTRAL  | Kraken API    |
| LLY        | 2026-12-24 00:00:00 |  1349.81      |         -1.83333  | NEUTRAL  | Yahoo Finance |
| LRCX       | 2026-12-24 00:00:00 |   179.05      |        -40.9167   | NEUTRAL  | Yahoo Finance |
| MCD        | 2026-12-24 00:00:00 |   287.03      |         47.25     | NEUTRAL  | Yahoo Finance |
| MPC        | 2026-12-24 00:00:00 |   366.14      |         24.3333   | NEUTRAL  | Yahoo Finance |
| MRK        | 2026-12-24 00:00:00 |   138.86      |        -12.9167   | NEUTRAL  | Yahoo Finance |
| MS         | 2026-12-24 00:00:00 |   168.66      |        -11        | NEUTRAL  | Yahoo Finance |
| MSFT       | 2026-12-24 00:00:00 |   466.63      |         24.9167   | NEUTRAL  | Yahoo Finance |
| NEAR-USD   | 2026-12-28 00:00:00 |     2.1362    |        -21.5      | NEUTRAL  | Kraken API    |
| NEM        | 2026-12-24 00:00:00 |   108.69      |         -7.16667  | NEUTRAL  | Yahoo Finance |
| NOW        | 2026-12-24 00:00:00 |    80.26      |        -16.5      | NEUTRAL  | Yahoo Finance |
| NVDA       | 2026-12-24 00:00:00 |   141.83      |          0.666667 | NEUTRAL  | Yahoo Finance |
| OP-USD     | 2026-12-28 00:00:00 |     0.06036   |          2        | NEUTRAL  | Kraken API    |
| OXY        | 2026-12-24 00:00:00 |    52.54      |        -21.6667   | NEUTRAL  | Yahoo Finance |
| PEP        | 2026-12-24 00:00:00 |   141.93      |         49.3333   | NEUTRAL  | Yahoo Finance |
| PEPE-USD   | 2026-12-28 00:00:00 |     3.76e-06  |          9.16667  | NEUTRAL  | Kraken API    |
| PG         | 2026-12-24 00:00:00 |   176.49      |         38.25     | NEUTRAL  | Yahoo Finance |
| PM         | 2026-12-24 00:00:00 |   184.37      |         -5.66667  | NEUTRAL  | Yahoo Finance |
| POL-USD    | 2026-12-28 00:00:00 |     0.05596   |        -18.6667   | NEUTRAL  | Kraken API    |
| QCOM       | 2026-12-24 00:00:00 |   164.86      |         -8.58333  | NEUTRAL  | Yahoo Finance |
| QQQ        | 2026-12-24 00:00:00 |   680.84      |         46.8333   | NEUTRAL  | Yahoo Finance |
| RENDER-USD | 2026-12-28 00:00:00 |     0.995     |        -25.25     | NEUTRAL  | Kraken API    |
| RTX        | 2026-12-24 00:00:00 |   211.38      |         40.5833   | NEUTRAL  | Yahoo Finance |
| SBUX       | 2026-12-24 00:00:00 |   106.66      |         -4.58333  | NEUTRAL  | Yahoo Finance |
| SCHW       | 2026-12-24 00:00:00 |    95.54      |         25.0833   | NEUTRAL  | Yahoo Finance |
| SHIB-USD   | 2026-12-28 00:00:00 |     3.076e-06 |        -13.9167   | NEUTRAL  | Kraken API    |
| SHY        | 2026-12-24 00:00:00 |    81.13      |        -58.5833   | NEUTRAL  | Yahoo Finance |
| SKY-USD    | 2026-12-28 00:00:00 |     0.0444    |         -8.25     | NEUTRAL  | Kraken API    |
| SLB        | 2026-12-24 00:00:00 |    47.03      |        -21.6667   | NEUTRAL  | Yahoo Finance |
| SLV        | 2026-12-24 00:00:00 |    38.3       |        -50.4167   | NEUTRAL  | Yahoo Finance |
| SMH        | 2026-12-24 00:00:00 |   448.65      |        -10.25     | NEUTRAL  | Yahoo Finance |
| SNX-USD    | 2026-12-28 00:00:00 |     0.1136    |         -3.33333  | NEUTRAL  | Kraken API    |
| SOXX       | 2026-12-24 00:00:00 |   141.76      |         -1.25     | NEUTRAL  | Yahoo Finance |
| SUSHI-USD  | 2026-12-28 00:00:00 |     0.1277    |         -9        | NEUTRAL  | Kraken API    |
| T          | 2026-12-24 00:00:00 |    24.44      |         49.25     | NEUTRAL  | Yahoo Finance |
| TGT        | 2026-12-24 00:00:00 |   157.95      |        -12.0833   | NEUTRAL  | Yahoo Finance |
| TIA-USD    | 2026-12-28 00:00:00 |     0.2334    |         -3.33333  | NEUTRAL  | Kraken API    |
| TLT        | 2026-12-24 00:00:00 |    79.67      |        -66.75     | NEUTRAL  | Yahoo Finance |
| TMO        | 2026-12-24 00:00:00 |   728.27      |         59.9167   | NEUTRAL  | Yahoo Finance |
| TMUS       | 2026-12-24 00:00:00 |   172.89      |         12.8333   | NEUTRAL  | Yahoo Finance |
| TRX-USD    | 2026-12-28 00:00:00 |     0.285156  |          9.5      | NEUTRAL  | Kraken API    |
| TSLA       | 2026-12-24 00:00:00 |   393.52      |         30.9167   | NEUTRAL  | Yahoo Finance |
| TXN        | 2026-12-24 00:00:00 |   293.69      |         43.0833   | NEUTRAL  | Yahoo Finance |
| UNH        | 2026-12-24 00:00:00 |   350.35      |        -45.4167   | NEUTRAL  | Yahoo Finance |
| UNI-USD    | 2026-12-28 00:00:00 |     4.4985    |         20.3333   | NEUTRAL  | Kraken API    |
| UPS        | 2026-12-24 00:00:00 |   115.13      |         40.75     | NEUTRAL  | Yahoo Finance |
| USO        | 2026-12-24 00:00:00 |   136.02      |        -15.9167   | NEUTRAL  | Yahoo Finance |
| VEA        | 2026-12-24 00:00:00 |    66.49      |        -32.5      | NEUTRAL  | Yahoo Finance |
| VIXY       | 2026-12-24 00:00:00 |    17.51      |        -51.0833   | NEUTRAL  | Yahoo Finance |
| VNQ        | 2026-12-24 00:00:00 |    98.04      |         56.5833   | NEUTRAL  | Yahoo Finance |
| VWO        | 2026-12-24 00:00:00 |    52.53      |        -51.6667   | NEUTRAL  | Yahoo Finance |
| WFC        | 2026-12-24 00:00:00 |    79.84      |         -4.75     | NEUTRAL  | Yahoo Finance |
| WIF-USD    | 2026-12-28 00:00:00 |     0.1098    |        -14.5833   | NEUTRAL  | Kraken API    |
| WMT        | 2026-12-24 00:00:00 |   124.71      |         12.0833   | NEUTRAL  | Yahoo Finance |
| XBI        | 2026-12-24 00:00:00 |   157.14      |          5.41667  | NEUTRAL  | Yahoo Finance |
| XLE        | 2026-12-24 00:00:00 |    62.08      |         -0.166667 | NEUTRAL  | Yahoo Finance |
| XLF        | 2026-12-24 00:00:00 |    56.1       |         37.5      | NEUTRAL  | Yahoo Finance |
| XLI        | 2026-12-24 00:00:00 |   169.66      |         30.1667   | NEUTRAL  | Yahoo Finance |
| XLK        | 2026-12-24 00:00:00 |   167.56      |         -4.83333  | NEUTRAL  | Yahoo Finance |
| XLM-USD    | 2026-12-28 00:00:00 |     0.11169   |        -54.9167   | NEUTRAL  | Kraken API    |
| XLP        | 2026-12-24 00:00:00 |    89.01      |        -24.0833   | NEUTRAL  | Yahoo Finance |
| XLU        | 2026-12-24 00:00:00 |    43.69      |         14.5      | NEUTRAL  | Yahoo Finance |
| XLV        | 2026-12-24 00:00:00 |   181.48      |         15.4167   | NEUTRAL  | Yahoo Finance |
| XOM        | 2026-12-24 00:00:00 |   160.16      |          6.83333  | NEUTRAL  | Yahoo Finance |
| XRP-USD    | 2026-12-28 00:00:00 |     0.77876   |         -5.58333  | NEUTRAL  | Kraken API    |
| YFI-USD    | 2026-12-28 00:00:00 |  1422.6       |         -1.58333  | NEUTRAL  | Kraken API    |
| ZEC-USD    | 2026-12-28 00:00:00 |   783.41      |          1.66667  | NEUTRAL  | Kraken API    |
| BTC-USD    | 2026-12-28 00:00:00 | 48342.2       |        -29.0833   | SHORT    | Kraken API    |
| CRM        | 2026-12-24 00:00:00 |   156.67      |        -33.8333   | SHORT    | Yahoo Finance |
| HD         | 2026-12-24 00:00:00 |   332.4       |        -45.3333   | SHORT    | Yahoo Finance |
| ICP-USD    | 2026-12-28 00:00:00 |     1.392     |        -37        | SHORT    | Kraken API    |
| JNJ        | 2026-12-24 00:00:00 |   257.76      |        -30.4167   | SHORT    | Yahoo Finance |
| NKE        | 2026-12-24 00:00:00 |    33.29      |        -38.5      | SHORT    | Yahoo Finance |
| PFE        | 2026-12-24 00:00:00 |    26.71      |        -38.0833   | SHORT    | Yahoo Finance |
| SOL-USD    | 2026-12-28 00:00:00 |    59.08      |        -21.5833   | SHORT    | Kraken API    |
| XLB        | 2026-12-24 00:00:00 |    49.73      |        -55        | SHORT    | Yahoo Finance |

## Edge Summary

- Symbols with trades: **161** of 161
- Beat buy-and-hold: **37.89%** of traded symbols
- Positive return: **31.68%** of traded symbols
- Median strategy return: **-8.80%** (benchmark **19.98%**)
- Median excess vs benchmark: **-26.46%**
- Median Sharpe: **-0.03**
- Median exposure: **44.26%**

> Edge is real only if both _beat buy-and-hold_ and _median excess_ are convincingly positive across many symbols. Treat a single high-return symbol as noise.

## Portfolio Backtest

Actual capital-allocation books (not per-symbol averages). Benchmarks: `equal_weight_buyhold` (whole tracked universe), `spy_buyhold` (100% SPY), and `sixty_forty` (60% SPY / 40% AGG). `high_conf_voltarget` inverse-vol-weights the HIGH-confidence book; `conviction_long_short` is market-neutral. Judge on **Sharpe** and **max_drawdown** out-of-sample, not raw return: a fully-invested long book wins on return in a bull market but carries all the risk.

| strategy              | scope         | ann_return   | ann_vol   |   sharpe | max_drawdown   | total_return   |   avg_gross_exposure |
|:----------------------|:--------------|:-------------|:----------|---------:|:---------------|:---------------|---------------------:|
| equal_weight_buyhold  | full          | -2.89%       | 28.12%    |    -0.1  | -39.53%        | -18.81%        |                 1    |
| equal_weight_buyhold  | out_of_sample | 2.55%        | 26.65%    |     0.1  | -28.56%        | -1.06%         |                 1    |
| all_signals_ew        | full          | -15.72%      | 24.26%    |    -0.65 | -55.31%        | -43.33%        |                 1    |
| all_signals_ew        | out_of_sample | -4.20%       | 23.74%    |    -0.18 | -22.67%        | -7.22%         |                 1    |
| high_conf_ew          | full          | -15.84%      | 29.91%    |    -0.53 | -49.73%        | -46.04%        |                 0.89 |
| high_conf_ew          | out_of_sample | -6.69%       | 26.09%    |    -0.26 | -32.61%        | -10.21%        |                 0.89 |
| high_conf_voltarget   | full          | -16.07%      | 26.50%    |    -0.61 | -47.34%        | -44.82%        |                 0.89 |
| high_conf_voltarget   | out_of_sample | -9.50%       | 20.96%    |    -0.45 | -29.77%        | -11.76%        |                 0.89 |
| conviction_long_short | full          | -23.92%      | 22.10%    |    -1.08 | -55.91%        | -55.20%        |                 0.96 |
| conviction_long_short | out_of_sample | -14.14%      | 18.80%    |    -0.75 | -18.41%        | -15.62%        |                 0.96 |
| spy_buyhold           | full          | 3.11%        | 14.20%    |     0.22 | -19.52%        | 6.61%          |                 0.79 |
| spy_buyhold           | out_of_sample | -1.88%       | 11.67%    |    -0.16 | -19.22%        | -2.69%         |                 0.79 |
| sixty_forty           | full          | 1.02%        | 8.84%     |     0.12 | -13.73%        | 1.93%          |                 0.79 |
| sixty_forty           | out_of_sample | -2.36%       | 7.30%     |    -0.32 | -12.66%        | -2.77%         |                 0.79 |

## Walk-Forward Robustness

Each book measured across contiguous time folds (each a different regime). A book has durable edge only if `mean_sharpe` is positive, `min_sharpe` isn't deeply negative, and `pct_positive_folds` is high — a single great fold doesn't count. `fold_sharpes` lists each fold oldest-to-newest.

| strategy              |   n_folds |   mean_sharpe |   median_sharpe |   min_sharpe | pct_positive_folds   | mean_return   | fold_sharpes                  |
|:----------------------|----------:|--------------:|----------------:|-------------:|:---------------------|:--------------|:------------------------------|
| equal_weight_buyhold  |         5 |          0.14 |           -0.17 |        -0.77 | 40.00%               | -3.40%        | 1.43;-0.42;-0.77;0.62;-0.17   |
| all_signals_ew        |         5 |         -1    |           -1.55 |        -2.53 | 40.00%               | -9.40%        | -1.85;-2.53;0.63;-1.55;0.31   |
| high_conf_ew          |         5 |         -0.61 |           -0.47 |        -2.92 | 40.00%               | -9.49%        | -0.53;-2.92;0.52;0.36;-0.47   |
| high_conf_voltarget   |         5 |         -0.69 |           -0.13 |        -3.31 | 40.00%               | -9.29%        | -0.13;-3.31;0.44;0.59;-1.01   |
| conviction_long_short |         5 |         -1.28 |           -1.62 |        -2.64 | 0.00%                | -14.43%       | -2.64;-1.72;-0.21;-1.62;-0.20 |
| spy_buyhold           |         5 |          0.05 |           -0.35 |        -1.03 | 40.00%               | 1.57%         | 1.14;0.94;-0.43;-0.35;-1.03   |
| sixty_forty           |         5 |         -0.07 |           -0.35 |        -1.23 | 40.00%               | 0.51%         | 0.95;0.97;-0.35;-0.66;-1.23   |

## Strategy Comparison

Each decision rule backtested over the same data. `out_of_sample` is the most recent ~35% of each symbol's history (unseen tail). A rule has real edge only if `median_excess` and `beat_benchmark_pct` stay positive out-of-sample, not just full-sample.

| strategy        | scope         |   symbols | beat_benchmark_pct   | positive_pct   | median_return   | median_benchmark   | median_excess   |   median_sharpe |   total_trades |
|:----------------|:--------------|----------:|:---------------------|:---------------|:----------------|:-------------------|:----------------|----------------:|---------------:|
| trend           | full          |       161 | 37.89%               | 31.68%         | -8.80%          | 19.98%             | -26.46%         |           -0.03 |          11424 |
| trend           | out_of_sample |       161 | 51.55%               | 40.37%         | -2.38%          | -4.69%             | 2.66%           |           -0.05 |           3937 |
| mean_reversion  | full          |       157 | 42.04%               | 50.32%         | 0.07%           | 18.78%             | -18.69%         |            0.02 |           1226 |
| mean_reversion  | out_of_sample |       130 | 60.77%               | 57.69%         | 0.30%           | -4.70%             | 5.82%           |            0.39 |            440 |
| regime_adaptive | full          |       161 | 37.27%               | 34.16%         | -8.80%          | 19.98%             | -27.08%         |           -0.02 |          11678 |
| regime_adaptive | out_of_sample |       161 | 50.93%               | 39.75%         | -2.60%          | -4.69%             | 1.82%           |           -0.08 |           4055 |

## Signal Calibration

Realized forward return in the signal's direction, grouped by confidence. HIGH should outrank LOW for the confidence score to be meaningful.

| confidence_level   |   horizon |     n | mean_return   | median_return   | win_rate   |
|:-------------------|----------:|------:|:--------------|:----------------|:-----------|
| HIGH               |         5 |  7297 | 0.11%         | 0.07%           | 51.19%     |
| MEDIUM             |         5 | 29689 | 0.10%         | 0.08%           | 50.91%     |
| LOW                |         5 |  3673 | -0.10%        | -0.09%          | 48.90%     |
| ALL                |         5 | 40659 | 0.08%         | 0.06%           | 50.78%     |
| HIGH               |        10 |  7283 | 0.51%         | 0.13%           | 51.53%     |
| MEDIUM             |        10 | 29529 | 0.46%         | 0.17%           | 51.52%     |
| LOW                |        10 |  3663 | 0.03%         | -0.05%          | 49.49%     |
| ALL                |        10 | 40475 | 0.43%         | 0.15%           | 51.34%     |
| HIGH               |        20 |  7244 | 1.20%         | 0.23%           | 51.73%     |
| MEDIUM             |        20 | 29110 | 1.48%         | 0.75%           | 54.34%     |
| LOW                |        20 |  3589 | 0.57%         | 0.21%           | 50.96%     |
| ALL                |        20 | 39943 | 1.35%         | 0.61%           | 53.56%     |

## Backtest Summary

### Data Quality / Signal Availability

- **ok**: 161 symbols

| symbol     |   trades | return   | benchmark_return   | mdd     |   sharpe | exposure   | skipped_reason   |
|:-----------|---------:|:---------|:-------------------|:--------|---------:|:-----------|:-----------------|
| AAPL       |       63 | -8.12%   | 65.18%             | -20.65% |    -0.07 | 44.59%     | ok               |
| AAVE-USD   |       77 | -49.58%  | -68.26%            | -67.42% |    -0.42 | 41.38%     | ok               |
| ABBV       |       64 | -16.00%  | 58.72%             | -30.52% |    -0.3  | 47.75%     | ok               |
| ADA-USD    |       74 | -29.50%  | -84.85%            | -52.70% |    -0.17 | 47.51%     | ok               |
| ADBE       |       72 | -0.59%   | -58.91%            | -31.20% |     0.13 | 51.75%     | ok               |
| AGG        |       68 | -8.07%   | -4.85%             | -10.31% |    -1.24 | 35.77%     | ok               |
| ALGO-USD   |       84 | -22.41%  | -61.24%            | -39.38% |    -0.02 | 41.38%     | ok               |
| AMAT       |       71 | -29.83%  | 63.57%             | -51.11% |    -0.16 | 50.08%     | ok               |
| AMD        |       56 | 22.88%   | 256.85%            | -38.64% |     0.42 | 35.11%     | ok               |
| AMGN       |       71 | -15.81%  | 46.50%             | -34.19% |    -0.27 | 50.92%     | ok               |
| AMZN       |       83 | -59.24%  | 70.30%             | -59.00% |    -1.79 | 37.94%     | ok               |
| APT-USD    |       70 | 24.18%   | -93.04%            | -56.14% |     0.47 | 43.49%     | ok               |
| ARB-USD    |       77 | -18.85%  | -77.80%            | -43.39% |     0.09 | 41.57%     | ok               |
| ARKK       |       84 | -30.73%  | 95.00%             | -33.75% |    -0.45 | 43.93%     | ok               |
| ATOM-USD   |       84 | -63.24%  | -80.65%            | -66.56% |    -1.03 | 46.74%     | ok               |
| AVAX-USD   |       68 | -47.30%  | -76.60%            | -51.42% |    -0.57 | 38.89%     | ok               |
| AVGO       |       68 | -13.59%  | 180.39%            | -46.33% |    -0    | 38.44%     | ok               |
| BA         |       57 | 30.96%   | -2.88%             | -24.47% |     0.57 | 53.58%     | ok               |
| BAC        |       82 | 2.02%    | 29.47%             | -18.32% |     0.13 | 50.25%     | ok               |
| BCH-USD    |       84 | -27.70%  | -67.24%            | -54.04% |    -0.13 | 45.59%     | ok               |
| BITO       |       76 | 15.67%   | -62.38%            | -35.57% |     0.35 | 42.93%     | ok               |
| BLK        |       81 | -14.03%  | 37.47%             | -26.90% |    -0.32 | 44.59%     | ok               |
| BND        |       74 | -9.43%   | -4.82%             | -11.60% |    -1.48 | 36.44%     | ok               |
| BONK-USD   |       68 | -10.39%  | -94.71%            | -41.53% |     0.12 | 43.10%     | ok               |
| BTC-USD    |       79 | 4.57%    | -58.90%            | -25.52% |     0.22 | 54.02%     | ok               |
| C          |       79 | -32.65%  | 99.64%             | -35.50% |    -0.69 | 47.42%     | ok               |
| CAT        |       68 | 47.05%   | 85.85%             | -18.46% |     0.72 | 50.58%     | ok               |
| CL         |       58 | 7.60%    | -4.62%             | -14.32% |     0.29 | 39.27%     | ok               |
| CMCSA      |       86 | -39.38%  | -25.49%            | -45.88% |    -0.96 | 46.76%     | ok               |
| COMP-USD   |       99 | -21.88%  | -80.14%            | -52.17% |     0    | 46.93%     | ok               |
| COP        |       68 | -13.67%  | 30.29%             | -37.85% |    -0.15 | 44.09%     | ok               |
| COST       |       57 | 5.42%    | 31.18%             | -31.32% |     0.23 | 42.60%     | ok               |
| CRM        |       65 | -0.37%   | -34.45%            | -34.87% |     0.13 | 49.58%     | ok               |
| CRV-USD    |       66 | 61.16%   | -87.46%            | -39.49% |     0.71 | 36.02%     | ok               |
| CSCO       |       66 | 10.94%   | 197.79%            | -32.54% |     0.3  | 53.24%     | ok               |
| CVX        |       73 | -17.00%  | 44.98%             | -26.59% |    -0.37 | 44.93%     | ok               |
| DASH-USD   |       61 | -15.02%  | 27.02%             | -64.43% |     0.29 | 29.89%     | ok               |
| DBC        |       68 | -8.80%   | 29.46%             | -24.10% |    -0.23 | 36.61%     | ok               |
| DE         |       76 | -11.22%  | 85.95%             | -24.72% |    -0.14 | 43.09%     | ok               |
| DIA        |       74 | -13.94%  | 30.43%             | -18.24% |    -0.76 | 40.60%     | ok               |
| DIS        |       62 | 7.42%    | 55.24%             | -28.37% |     0.25 | 48.75%     | ok               |
| DOGE-USD   |       71 | -40.79%  | -79.92%            | -54.53% |    -0.39 | 45.40%     | ok               |
| DOT-USD    |       82 | -53.62%  | -87.14%            | -62.05% |    -0.53 | 42.15%     | ok               |
| DXY-INDEX  |       40 | 1.99%    | -0.84%             | -5.13%  |     0.33 | 36.15%     | ok               |
| EEM        |       68 | -5.92%   | 41.29%             | -23.19% |    -0.08 | 41.60%     | ok               |
| EFA        |       66 | -12.65%  | 33.59%             | -14.87% |    -0.53 | 38.60%     | ok               |
| EOG        |       74 | -32.70%  | 19.98%             | -46.72% |    -0.73 | 41.10%     | ok               |
| ETC-USD    |       58 | -13.47%  | -79.08%            | -42.13% |    -0.03 | 36.21%     | ok               |
| ETH-USD    |       65 | 53.35%   | -58.29%            | -30.11% |     0.72 | 46.74%     | ok               |
| EWJ        |       68 | -24.68%  | 41.68%             | -25.84% |    -0.84 | 36.94%     | ok               |
| FCX        |       69 | -22.17%  | 25.23%             | -46.57% |    -0.15 | 47.75%     | ok               |
| FET-USD    |       81 | -40.60%  | -89.87%            | -66.52% |    -0.17 | 46.36%     | ok               |
| FIL-USD    |       61 | 10.77%   | -83.97%            | -58.54% |     0.33 | 38.31%     | ok               |
| FXI        |       50 | -2.30%   | 26.93%             | -23.91% |     0.03 | 34.11%     | ok               |
| GDX        |       64 | -0.19%   | 119.92%            | -34.29% |     0.14 | 43.09%     | ok               |
| GDXJ       |       68 | -24.08%  | 124.84%            | -37.37% |    -0.21 | 43.09%     | ok               |
| GE         |       87 | -17.11%  | 127.41%            | -33.43% |    -0.22 | 49.75%     | ok               |
| GLD        |       52 | 9.57%    | 49.42%             | -19.12% |     0.31 | 45.42%     | ok               |
| GOOGL      |       55 | 65.57%   | 83.93%             | -15.14% |     1.03 | 48.59%     | ok               |
| GRT-USD    |       71 | 79.14%   | -87.32%            | -33.66% |     0.83 | 43.87%     | ok               |
| GS         |       68 | 17.55%   | 78.46%             | -13.05% |     0.45 | 47.42%     | ok               |
| HBAR-USD   |       46 | -42.29%  | -55.80%            | -56.47% |    -0.62 | 39.05%     | ok               |
| HD         |       65 | 10.28%   | -5.03%             | -17.15% |     0.32 | 44.26%     | ok               |
| HON        |       84 | -27.69%  | 18.78%             | -33.27% |    -0.71 | 51.25%     | ok               |
| HYG        |       89 | -8.50%   | -1.10%             | -11.58% |    -0.99 | 37.77%     | ok               |
| IBIT       |       46 | 103.88%  | -26.07%            | -18.95% |     1.17 | 38.31%     | ok               |
| IBM        |       75 | -20.78%  | 55.22%             | -51.45% |    -0.19 | 50.08%     | ok               |
| ICP-USD    |       64 | 17.27%   | -75.20%            | -46.03% |     0.41 | 38.89%     | ok               |
| IEF        |       80 | -10.44%  | -7.21%             | -12.23% |    -1.36 | 35.77%     | ok               |
| IEMG       |       65 | -3.86%   | 37.09%             | -24.91% |    -0.03 | 41.93%     | ok               |
| INJ-USD    |       55 | -6.31%   | -64.58%            | -62.99% |     0.19 | 38.31%     | ok               |
| INTC       |       72 | 8.29%    | 183.79%            | -60.60% |     0.32 | 48.92%     | ok               |
| INTU       |       73 | -10.01%  | -52.83%            | -33.55% |    -0.02 | 46.92%     | ok               |
| ITA        |       70 | 3.80%    | 68.49%             | -22.33% |     0.18 | 45.59%     | ok               |
| IWM        |       60 | 14.74%   | 32.58%             | -8.62%  |     0.6  | 33.44%     | ok               |
| JNJ        |       68 | 5.32%    | 59.85%             | -16.28% |     0.25 | 46.26%     | ok               |
| JPM        |       79 | -25.50%  | 59.83%             | -32.10% |    -0.74 | 45.09%     | ok               |
| KO         |       56 | 19.83%   | 38.14%             | -8.64%  |     0.71 | 39.10%     | ok               |
| LDO-USD    |       70 | 87.55%   | -80.26%            | -47.94% |     0.83 | 50.00%     | ok               |
| LIN        |       70 | -4.22%   | 14.60%             | -20.61% |    -0.08 | 40.93%     | ok               |
| LINK-USD   |       76 | -3.89%   | -58.42%            | -35.59% |     0.18 | 42.91%     | ok               |
| LLY        |       82 | -36.52%  | 74.11%             | -53.34% |    -0.59 | 48.25%     | ok               |
| LRCX       |       78 | -8.93%   | 132.41%            | -54.32% |     0.12 | 44.93%     | ok               |
| LTC-USD    |       67 | 9.73%    | -63.46%            | -30.29% |     0.31 | 48.28%     | ok               |
| MCD        |       77 | 5.71%    | 6.92%              | -22.20% |     0.25 | 41.93%     | ok               |
| META       |       74 | -30.94%  | 54.90%             | -44.69% |    -0.45 | 49.25%     | ok               |
| MPC        |       68 | 20.03%   | 125.94%            | -31.13% |     0.43 | 53.08%     | ok               |
| MRK        |       66 | -19.64%  | 23.64%             | -35.95% |    -0.38 | 43.09%     | ok               |
| MS         |       69 | -1.60%   | 83.19%             | -27.79% |     0.05 | 47.09%     | ok               |
| MSFT       |       83 | -28.30%  | 18.09%             | -34.99% |    -0.6  | 50.25%     | ok               |
| MU         |       55 | 68.96%   | 740.73%            | -64.76% |     0.68 | 50.75%     | ok               |
| NEAR-USD   |       71 | 93.43%   | -25.20%            | -46.10% |     0.83 | 42.91%     | ok               |
| NEM        |       78 | -39.87%  | 131.11%            | -41.31% |    -0.54 | 47.09%     | ok               |
| NFLX       |       86 | -3.57%   | 9.58%              | -27.17% |     0.03 | 49.58%     | ok               |
| NKE        |       93 | -52.89%  | -53.39%            | -54.46% |    -1    | 45.42%     | ok               |
| NOW        |       75 | 0.47%    | -48.63%            | -42.66% |     0.21 | 50.75%     | ok               |
| NVDA       |       79 | -18.91%  | 21.22%             | -47.95% |    -0.01 | 55.97%     | ok               |
| OP-USD     |       66 | -1.25%   | -91.59%            | -53.52% |     0.21 | 36.02%     | ok               |
| ORCL       |       62 | 59.33%   | -6.12%             | -34.67% |     0.65 | 49.75%     | ok               |
| OXY        |       69 | 4.63%    | -6.48%             | -28.48% |     0.2  | 46.09%     | ok               |
| PEP        |       77 | -2.28%   | -18.45%            | -21.35% |     0    | 44.26%     | ok               |
| PEPE-USD   |       75 | -48.03%  | -70.05%            | -68.88% |    -0.28 | 46.55%     | ok               |
| PFE        |       85 | -42.11%  | -10.19%            | -48.03% |    -1.38 | 35.94%     | ok               |
| PG         |       58 | -13.37%  | 5.02%              | -24.25% |    -0.42 | 38.94%     | ok               |
| PM         |       79 | -16.31%  | 62.35%             | -38.30% |    -0.31 | 45.26%     | ok               |
| POL-USD    |       83 | 33.92%   | -76.04%            | -45.53% |     0.54 | 50.19%     | ok               |
| QCOM       |       75 | -32.38%  | 4.37%              | -48.87% |    -0.31 | 39.60%     | ok               |
| QQQ        |       72 | -2.92%   | 56.38%             | -15.84% |     0.01 | 42.10%     | ok               |
| RENDER-USD |       92 | -52.30%  | -76.37%            | -57.91% |    -0.45 | 46.17%     | ok               |
| RTX        |       73 | 4.74%    | 83.54%             | -16.99% |     0.2  | 50.58%     | ok               |
| SBUX       |       66 | -2.81%   | 44.41%             | -29.22% |     0.04 | 40.10%     | ok               |
| SCHW       |       82 | -21.28%  | 53.38%             | -31.92% |    -0.49 | 46.26%     | ok               |
| SHIB-USD   |       75 | -27.45%  | -78.15%            | -42.92% |    -0.21 | 50.96%     | ok               |
| SHY        |       54 | -2.88%   | -1.84%             | -3.47%  |    -1.02 | 37.10%     | ok               |
| SKY-USD    |       87 | -46.03%  | -51.78%            | -63.60% |    -0.53 | 45.79%     | ok               |
| SLB        |       73 | -39.09%  | 7.45%              | -53.28% |    -0.72 | 50.08%     | ok               |
| SLV        |       68 | 40.34%   | 54.06%             | -36.45% |     0.59 | 44.76%     | ok               |
| SMH        |       52 | 41.38%   | 110.33%            | -32.64% |     0.63 | 43.09%     | ok               |
| SNX-USD    |       58 | -3.83%   | -82.44%            | -50.74% |     0.16 | 34.29%     | ok               |
| SOL-USD    |       74 | -1.22%   | -68.37%            | -45.52% |     0.22 | 59.39%     | ok               |
| SOXX       |       59 | 37.73%   | 109.33%            | -40.34% |     0.58 | 41.76%     | ok               |
| SPY        |       65 | -4.78%   | 43.07%             | -16.47% |    -0.11 | 45.59%     | ok               |
| SUSHI-USD  |       91 | -65.66%  | -85.75%            | -76.56% |    -0.87 | 45.21%     | ok               |
| T          |       66 | 51.01%   | 29.24%             | -17.01% |     0.93 | 55.07%     | ok               |
| TGT        |       60 | -7.79%   | 17.99%             | -30.20% |    -0.07 | 39.77%     | ok               |
| TIA-USD    |       81 | -48.76%  | -88.04%            | -73.30% |    -0.3  | 42.34%     | ok               |
| TLT        |       76 | -20.69%  | -19.36%            | -24.66% |    -1.35 | 38.27%     | ok               |
| TMO        |       63 | 35.88%   | 21.78%             | -18.85% |     0.71 | 53.24%     | ok               |
| TMUS       |       72 | -5.30%   | -7.48%             | -33.05% |    -0.02 | 45.09%     | ok               |
| TRX-USD    |       58 | 16.42%   | -10.05%            | -21.53% |     0.53 | 50.00%     | ok               |
| TSLA       |       70 | -36.42%  | 97.87%             | -50.63% |    -0.3  | 38.44%     | ok               |
| TXN        |       81 | -23.33%  | 62.09%             | -45.45% |    -0.22 | 47.09%     | ok               |
| UNH        |       72 | 24.26%   | -38.53%            | -25.54% |     0.46 | 46.59%     | ok               |
| UNI-USD    |       84 | -15.41%  | -56.85%            | -60.31% |     0.14 | 50.77%     | ok               |
| UPS        |       72 | -25.47%  | -8.64%             | -35.46% |    -0.45 | 43.76%     | ok               |
| USO        |       66 | -4.28%   | 85.77%             | -38.50% |     0.08 | 32.28%     | ok               |
| VEA        |       64 | -4.15%   | 39.68%             | -16.17% |    -0.13 | 40.60%     | ok               |
| VIXY       |      106 | -90.96%  | -80.22%            | -89.60% |    -1.99 | 31.45%     | ok               |
| VNQ        |       68 | -18.41%  | 10.58%             | -24.66% |    -0.79 | 37.94%     | ok               |
| VTI        |       71 | -16.08%  | 42.93%             | -22.03% |    -0.55 | 45.76%     | ok               |
| VWO        |       78 | -14.87%  | 25.37%             | -25.04% |    -0.46 | 40.43%     | ok               |
| VZ         |       84 | -19.25%  | 28.87%             | -31.67% |    -0.56 | 42.93%     | ok               |
| WFC        |       90 | -24.85%  | 53.18%             | -32.56% |    -0.46 | 48.59%     | ok               |
| WIF-USD    |       66 | -17.20%  | -89.77%            | -46.77% |     0.11 | 44.83%     | ok               |
| WMT        |       67 | 7.73%    | 84.51%             | -25.96% |     0.28 | 47.59%     | ok               |
| XBI        |       58 | -5.47%   | 68.19%             | -17.66% |    -0.07 | 35.27%     | ok               |
| XLB        |       69 | -16.41%  | 12.98%             | -22.10% |    -0.54 | 35.77%     | ok               |
| XLC        |       57 | 2.44%    | 43.40%             | -12.33% |     0.14 | 46.42%     | ok               |
| XLE        |       76 | -5.83%   | 43.62%             | -34.77% |    -0.06 | 48.92%     | ok               |
| XLF        |       80 | -10.14%  | 37.37%             | -23.61% |    -0.3  | 47.75%     | ok               |
| XLI        |       84 | -12.49%  | 40.68%             | -23.06% |    -0.48 | 40.77%     | ok               |
| XLK        |       48 | 27.98%   | 69.34%             | -19.09% |     0.6  | 43.76%     | ok               |
| XLM-USD    |       75 | -35.73%  | -74.11%            | -54.58% |    -0.32 | 49.43%     | ok               |
| XLP        |       61 | 17.31%   | 14.56%             | -8.04%  |     0.82 | 41.26%     | ok               |
| XLU        |       73 | -5.54%   | 20.92%             | -20.40% |    -0.2  | 40.10%     | ok               |
| XLV        |       72 | -20.30%  | 23.60%             | -22.93% |    -0.91 | 36.61%     | ok               |
| XLY        |       86 | -11.04%  | 39.05%             | -23.49% |    -0.28 | 46.26%     | ok               |
| XOM        |       59 | 8.62%    | 39.55%             | -20.29% |     0.29 | 37.44%     | ok               |
| XRP-USD    |       70 | -9.64%   | -75.22%            | -32.02% |     0.05 | 35.44%     | ok               |
| YFI-USD    |       74 | -47.50%  | -74.20%            | -55.52% |    -0.66 | 41.95%     | ok               |
| ZEC-USD    |       54 | 31.90%   | 1821.54%           | -60.82% |     0.52 | 33.72%     | ok               |

## AAPL Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -1.20%   | 65.18%             | -21.71% |     0.08 |       76 | 49.75%     | ok               |
|          15 | -7.96%   | 65.18%             | -23.82% |    -0.05 |       87 | 56.91%     | ok               |
|          30 | -8.12%   | 65.18%             | -20.65% |    -0.07 |       63 | 44.59%     | ok               |
|          35 | -9.43%   | 65.18%             | -22.04% |    -0.11 |       63 | 43.26%     | ok               |
|          25 | -11.02%  | 65.18%             | -22.37% |    -0.13 |       75 | 46.92%     | ok               |

## AAVE-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -15.61%  | -68.26%            | -46.54% |     0.05 |       53 | 34.87%     | ok               |
|          50 | -11.24%  | -68.26%            | -43.20% |     0.04 |       46 | 21.46%     | ok               |
|          15 | -27.52%  | -68.26%            | -55.62% |     0    |       80 | 56.32%     | ok               |
|          35 | -23.59%  | -68.26%            | -51.45% |    -0.04 |       63 | 39.08%     | ok               |
|          45 | -21.82%  | -68.26%            | -47.07% |    -0.07 |       56 | 29.12%     | ok               |

## ABBV Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -6.07%   | 58.72%             | -27.91% |    -0.07 |       52 | 36.11%     | ok               |
|          20 | -12.27%  | 58.72%             | -28.73% |    -0.19 |       58 | 50.92%     | ok               |
|          25 | -12.37%  | 58.72%             | -30.04% |    -0.2  |       61 | 49.42%     | ok               |
|          30 | -16.00%  | 58.72%             | -30.52% |    -0.3  |       64 | 47.75%     | ok               |
|          40 | -15.13%  | 58.72%             | -27.36% |    -0.31 |       66 | 41.10%     | ok               |

## ADA-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -10.99%  | -84.85%            | -46.50% |     0.17 |       66 | 64.18%     | ok               |
|          35 | -12.29%  | -84.85%            | -44.07% |     0.06 |       64 | 41.38%     | ok               |
|          20 | -28.52%  | -84.85%            | -53.45% |    -0.05 |       85 | 57.66%     | ok               |
|          40 | -19.42%  | -84.85%            | -39.52% |    -0.06 |       60 | 35.82%     | ok               |
|          50 | -14.98%  | -84.85%            | -32.15% |    -0.08 |       50 | 21.46%     | ok               |

## ADBE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 10.48%   | -58.91%            | -29.07% |     0.29 |       59 | 56.07%     | ok               |
|          30 | -0.59%   | -58.91%            | -31.20% |     0.13 |       72 | 51.75%     | ok               |
|          20 | -1.56%   | -58.91%            | -31.52% |     0.13 |       65 | 59.73%     | ok               |
|          15 | -4.72%   | -58.91%            | -34.98% |     0.08 |       66 | 62.23%     | ok               |
|          35 | -9.64%   | -58.91%            | -34.68% |    -0.03 |       75 | 44.09%     | ok               |

## AGG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -8.07%   | -4.85%             | -10.31% |    -1.24 |       68 | 35.77%     | ok               |
|          45 | -7.64%   | -4.85%             | -9.25%  |    -1.43 |       60 | 25.62%     | ok               |
|          35 | -9.31%   | -4.85%             | -11.21% |    -1.52 |       66 | 32.78%     | ok               |
|          25 | -10.16%  | -4.85%             | -12.35% |    -1.52 |       78 | 39.10%     | ok               |
|          20 | -10.85%  | -4.85%             | -12.41% |    -1.58 |       78 | 40.93%     | ok               |

## ALGO-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -13.94%  | -61.24%            | -37.46% |     0.1  |       84 | 46.17%     | ok               |
|          30 | -22.41%  | -61.24%            | -39.38% |    -0.02 |       84 | 41.38%     | ok               |
|          20 | -33.63%  | -61.24%            | -42.46% |    -0.14 |       83 | 49.04%     | ok               |
|          15 | -36.62%  | -61.24%            | -48.16% |    -0.17 |       85 | 52.49%     | ok               |
|          35 | -46.80%  | -61.24%            | -57.29% |    -0.47 |       74 | 35.63%     | ok               |

## AMAT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -30.02%  | 63.57%             | -51.90% |    -0.14 |       70 | 58.24%     | ok               |
|          30 | -29.83%  | 63.57%             | -51.11% |    -0.16 |       71 | 50.08%     | ok               |
|          35 | -31.42%  | 63.57%             | -48.31% |    -0.2  |       71 | 47.42%     | ok               |
|          20 | -37.20%  | 63.57%             | -52.97% |    -0.26 |       74 | 54.74%     | ok               |
|          25 | -39.77%  | 63.57%             | -53.97% |    -0.31 |       73 | 52.75%     | ok               |

## AMD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 50.68%   | 256.85%            | -37.12% |     0.64 |       50 | 29.62%     | ok               |
|          40 | 22.88%   | 256.85%            | -38.64% |     0.42 |       56 | 35.11%     | ok               |
|          45 | 18.04%   | 256.85%            | -41.18% |     0.38 |       60 | 32.95%     | ok               |
|          35 | 12.68%   | 256.85%            | -38.64% |     0.33 |       64 | 36.61%     | ok               |
|          30 | -4.27%   | 256.85%            | -45.67% |     0.18 |       67 | 39.27%     | ok               |

## AMGN Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -6.17%   | 46.50%             | -26.89% |    -0.02 |       72 | 56.41%     | ok               |
|          15 | -13.19%  | 46.50%             | -28.21% |    -0.17 |       67 | 61.23%     | ok               |
|          35 | -14.67%  | 46.50%             | -31.29% |    -0.24 |       71 | 47.42%     | ok               |
|          30 | -15.81%  | 46.50%             | -34.19% |    -0.27 |       71 | 50.92%     | ok               |
|          50 | -12.51%  | 46.50%             | -23.30% |    -0.28 |       56 | 30.78%     | ok               |

## AMZN Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -31.56%  | 70.30%             | -31.58% |    -1.02 |       54 | 27.95%     | ok               |
|          50 | -31.57%  | 70.30%             | -33.63% |    -1.16 |       48 | 20.97%     | ok               |
|          45 | -36.72%  | 70.30%             | -38.23% |    -1.32 |       54 | 24.46%     | ok               |
|          35 | -54.17%  | 70.30%             | -53.89% |    -1.66 |       73 | 32.11%     | ok               |
|          15 | -63.40%  | 70.30%             | -63.18% |    -1.79 |       98 | 47.92%     | ok               |

## APT-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 70.25%   | -93.04%            | -21.37% |     0.98 |       44 | 19.54%     | ok               |
|          20 | 36.46%   | -93.04%            | -56.22% |     0.55 |       84 | 56.90%     | ok               |
|          35 | 33.61%   | -93.04%            | -47.74% |     0.54 |       70 | 39.08%     | ok               |
|          45 | 24.36%   | -93.04%            | -46.39% |     0.47 |       62 | 26.44%     | ok               |
|          30 | 24.18%   | -93.04%            | -56.14% |     0.47 |       70 | 43.49%     | ok               |

## ARB-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 57.63%   | -77.80%            | -35.02% |     0.68 |       56 | 25.29%     | ok               |
|          50 | 30.73%   | -77.80%            | -35.02% |     0.49 |       44 | 17.82%     | ok               |
|          40 | 28.91%   | -77.80%            | -38.69% |     0.49 |       55 | 32.18%     | ok               |
|          35 | 14.93%   | -77.80%            | -39.59% |     0.39 |       73 | 36.40%     | ok               |
|          15 | 3.88%    | -77.80%            | -61.26% |     0.33 |       95 | 58.05%     | ok               |

## ARKK Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -18.91%  | 95.00%             | -37.76% |    -0.14 |       89 | 55.24%     | ok               |
|          20 | -24.30%  | 95.00%             | -35.46% |    -0.26 |       84 | 50.25%     | ok               |
|          30 | -30.73%  | 95.00%             | -33.75% |    -0.45 |       84 | 43.93%     | ok               |
|          35 | -35.56%  | 95.00%             | -38.85% |    -0.61 |       92 | 39.93%     | ok               |
|          25 | -38.96%  | 95.00%             | -41.62% |    -0.63 |       92 | 46.42%     | ok               |

## ATOM-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -22.89%  | -80.65%            | -52.10% |    -0.04 |       78 | 68.58%     | ok               |
|          20 | -42.38%  | -80.65%            | -58.44% |    -0.37 |       92 | 59.20%     | ok               |
|          25 | -54.53%  | -80.65%            | -58.12% |    -0.7  |       88 | 53.26%     | ok               |
|          35 | -55.81%  | -80.65%            | -60.58% |    -0.86 |       70 | 41.00%     | ok               |
|          45 | -54.03%  | -80.65%            | -55.41% |    -0.9  |       68 | 30.65%     | ok               |

## AVAX-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 41.09%   | -76.60%            | -22.06% |     0.73 |       32 | 16.09%     | ok               |
|          40 | 2.76%    | -76.60%            | -26.35% |     0.2  |       42 | 26.63%     | ok               |
|          45 | 0.74%    | -76.60%            | -28.62% |     0.16 |       36 | 22.61%     | ok               |
|          15 | -12.38%  | -76.60%            | -43.91% |     0.09 |       75 | 53.26%     | ok               |
|          35 | -12.85%  | -76.60%            | -33.05% |    -0    |       54 | 32.95%     | ok               |

## AVGO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -13.59%  | 180.39%            | -46.33% |    -0    |       68 | 38.44%     | ok               |
|          25 | -14.59%  | 180.39%            | -46.93% |    -0.01 |       72 | 41.26%     | ok               |
|          15 | -17.24%  | 180.39%            | -46.82% |    -0.02 |       79 | 49.08%     | ok               |
|          20 | -17.46%  | 180.39%            | -47.42% |    -0.04 |       77 | 44.76%     | ok               |
|          50 | -19.75%  | 180.39%            | -45.76% |    -0.13 |       58 | 26.62%     | ok               |

## BA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 52.91%   | -2.88%             | -18.09% |     0.86 |       60 | 49.92%     | ok               |
|          25 | 48.56%   | -2.88%             | -26.02% |     0.77 |       59 | 56.74%     | ok               |
|          50 | 32.61%   | -2.88%             | -13.34% |     0.75 |       48 | 35.94%     | ok               |
|          20 | 39.49%   | -2.88%             | -26.02% |     0.66 |       61 | 59.73%     | ok               |
|          40 | 32.70%   | -2.88%             | -23.87% |     0.64 |       50 | 44.93%     | ok               |

## BAC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 9.84%    | 29.47%             | -19.20% |     0.34 |       70 | 45.42%     | ok               |
|          45 | 7.05%    | 29.47%             | -13.44% |     0.28 |       54 | 34.78%     | ok               |
|          20 | 7.87%    | 29.47%             | -16.35% |     0.27 |       88 | 56.41%     | ok               |
|          50 | 4.54%    | 29.47%             | -10.04% |     0.21 |       52 | 31.61%     | ok               |
|          40 | 3.93%    | 29.47%             | -14.80% |     0.19 |       66 | 38.60%     | ok               |

## BCH-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -6.19%   | -67.24%            | -45.51% |     0.17 |       84 | 54.98%     | ok               |
|          20 | -15.36%  | -67.24%            | -45.82% |     0.06 |       78 | 51.34%     | ok               |
|          25 | -23.85%  | -67.24%            | -51.26% |    -0.06 |       80 | 47.51%     | ok               |
|          35 | -23.79%  | -67.24%            | -57.75% |    -0.08 |       74 | 41.57%     | ok               |
|          30 | -27.70%  | -67.24%            | -54.04% |    -0.13 |       84 | 45.59%     | ok               |

## BITO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 16.93%   | -62.38%            | -30.15% |     0.37 |       56 | 29.45%     | ok               |
|          30 | 15.67%   | -62.38%            | -35.57% |     0.35 |       76 | 42.93%     | ok               |
|          35 | 6.74%    | -62.38%            | -38.64% |     0.25 |       70 | 39.10%     | ok               |
|          20 | 5.42%    | -62.38%            | -34.02% |     0.24 |       82 | 47.42%     | ok               |
|          25 | 0.63%    | -62.38%            | -33.74% |     0.18 |       82 | 45.59%     | ok               |

## BLK Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | -6.49%   | 37.47%             | -20.79% |    -0.11 |       88 | 39.77%     | ok               |
|          20 | -11.58%  | 37.47%             | -22.79% |    -0.22 |       84 | 49.92%     | ok               |
|          25 | -11.74%  | 37.47%             | -24.62% |    -0.24 |       77 | 47.25%     | ok               |
|          30 | -14.03%  | 37.47%             | -26.90% |    -0.32 |       81 | 44.59%     | ok               |
|          40 | -14.48%  | 37.47%             | -23.13% |    -0.39 |       82 | 34.94%     | ok               |

## BND Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -9.56%   | -4.82%             | -11.55% |    -1.4  |       74 | 42.43%     | ok               |
|          25 | -9.70%   | -4.82%             | -12.01% |    -1.47 |       78 | 39.77%     | ok               |
|          30 | -9.43%   | -4.82%             | -11.60% |    -1.48 |       74 | 36.44%     | ok               |
|          40 | -8.78%   | -4.82%             | -11.41% |    -1.5  |       66 | 31.28%     | ok               |
|          15 | -10.69%  | -4.82%             | -12.65% |    -1.55 |       76 | 44.59%     | ok               |

## BONK-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 57.23%   | -94.71%            | -25.05% |     0.82 |       38 | 17.24%     | ok               |
|          45 | 4.11%    | -94.71%            | -31.12% |     0.24 |       58 | 23.37%     | ok               |
|          40 | 0.35%    | -94.71%            | -36.27% |     0.21 |       52 | 32.95%     | ok               |
|          15 | -13.42%  | -94.71%            | -53.35% |     0.19 |       66 | 59.77%     | ok               |
|          35 | -4.80%   | -94.71%            | -38.46% |     0.16 |       54 | 38.31%     | ok               |

## BTC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 67.17%   | -58.90%            | -21.12% |     1.05 |       60 | 43.10%     | ok               |
|          40 | 48.97%   | -58.90%            | -17.26% |     0.88 |       52 | 36.21%     | ok               |
|          45 | 26.43%   | -58.90%            | -18.66% |     0.59 |       42 | 30.46%     | ok               |
|          30 | 24.62%   | -58.90%            | -22.34% |     0.51 |       74 | 49.23%     | ok               |
|          15 | 8.30%    | -58.90%            | -29.40% |     0.28 |       88 | 68.01%     | ok               |

## C Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -13.55%  | 99.64%             | -19.01% |    -0.33 |       68 | 30.28%     | ok               |
|          45 | -21.75%  | 99.64%             | -25.93% |    -0.55 |       78 | 35.77%     | ok               |
|          40 | -24.90%  | 99.64%             | -30.05% |    -0.6  |       72 | 38.94%     | ok               |
|          25 | -31.63%  | 99.64%             | -35.36% |    -0.65 |       69 | 50.08%     | ok               |
|          30 | -32.65%  | 99.64%             | -35.50% |    -0.69 |       79 | 47.42%     | ok               |

## CAT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 55.94%   | 85.85%             | -17.59% |     0.8  |       62 | 53.08%     | ok               |
|          15 | 56.49%   | 85.85%             | -17.88% |     0.78 |       64 | 61.06%     | ok               |
|          30 | 47.05%   | 85.85%             | -18.46% |     0.72 |       68 | 50.58%     | ok               |
|          20 | 46.13%   | 85.85%             | -17.74% |     0.7  |       66 | 55.74%     | ok               |
|          35 | 40.02%   | 85.85%             | -19.47% |     0.65 |       64 | 43.93%     | ok               |

## CL Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 13.49%   | -4.62%             | -10.72% |     0.51 |       38 | 24.46%     | ok               |
|          45 | 9.23%    | -4.62%             | -10.96% |     0.36 |       40 | 27.62%     | ok               |
|          30 | 7.60%    | -4.62%             | -14.32% |     0.29 |       58 | 39.27%     | ok               |
|          35 | 3.47%    | -4.62%             | -15.39% |     0.17 |       58 | 35.61%     | ok               |
|          40 | 3.30%    | -4.62%             | -15.09% |     0.17 |       48 | 30.78%     | ok               |

## CMCSA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -39.95%  | -25.49%            | -43.53% |    -0.84 |       92 | 61.90%     | ok               |
|          50 | -25.20%  | -25.49%            | -28.74% |    -0.87 |       54 | 18.14%     | ok               |
|          30 | -39.38%  | -25.49%            | -45.88% |    -0.96 |       86 | 46.76%     | ok               |
|          35 | -37.90%  | -25.49%            | -46.34% |    -0.98 |       97 | 41.26%     | ok               |
|          45 | -30.02%  | -25.49%            | -35.43% |    -0.98 |       68 | 22.80%     | ok               |

## COMP-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -21.88%  | -80.14%            | -52.17% |     0    |       99 | 46.93%     | ok               |
|          50 | -23.75%  | -80.14%            | -44.44% |    -0.19 |       46 | 20.50%     | ok               |
|          20 | -38.95%  | -80.14%            | -62.86% |    -0.2  |      108 | 62.26%     | ok               |
|          25 | -38.50%  | -80.14%            | -62.17% |    -0.21 |      102 | 55.36%     | ok               |
|          15 | -47.50%  | -80.14%            | -69.21% |    -0.3  |      106 | 67.24%     | ok               |

## COP Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -8.75%   | 30.29%             | -33.67% |    -0.09 |       44 | 29.45%     | ok               |
|          30 | -13.67%  | 30.29%             | -37.85% |    -0.15 |       68 | 44.09%     | ok               |
|          35 | -14.31%  | 30.29%             | -40.25% |    -0.17 |       67 | 40.93%     | ok               |
|          45 | -19.24%  | 30.29%             | -41.69% |    -0.32 |       58 | 33.61%     | ok               |
|          25 | -25.88%  | 30.29%             | -43.82% |    -0.4  |       79 | 47.59%     | ok               |

## COST Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 22.16%   | 31.18%             | -24.32% |     0.65 |       57 | 48.42%     | ok               |
|          25 | 16.81%   | 31.18%             | -24.93% |     0.53 |       56 | 45.76%     | ok               |
|          35 | 6.10%    | 31.18%             | -30.16% |     0.26 |       58 | 39.93%     | ok               |
|          30 | 5.42%    | 31.18%             | -31.32% |     0.23 |       57 | 42.60%     | ok               |
|          15 | 5.61%    | 31.18%             | -27.30% |     0.23 |       62 | 52.08%     | ok               |

## CRM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 5.84%    | -34.45%            | -47.54% |     0.23 |       84 | 60.40%     | ok               |
|          25 | 0.78%    | -34.45%            | -38.49% |     0.15 |       64 | 51.58%     | ok               |
|          30 | -0.37%   | -34.45%            | -34.87% |     0.13 |       65 | 49.58%     | ok               |
|          20 | -1.70%   | -34.45%            | -45.74% |     0.13 |       66 | 53.91%     | ok               |
|          35 | -0.80%   | -34.45%            | -25.04% |     0.12 |       66 | 44.09%     | ok               |

## CRV-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 61.16%   | -87.46%            | -39.49% |     0.71 |       66 | 36.02%     | ok               |
|          35 | 48.69%   | -87.46%            | -37.68% |     0.65 |       60 | 30.84%     | ok               |
|          40 | 37.79%   | -87.46%            | -38.45% |     0.57 |       50 | 27.39%     | ok               |
|          25 | 29.34%   | -87.46%            | -50.92% |     0.49 |       69 | 40.80%     | ok               |
|          20 | 19.31%   | -87.46%            | -55.63% |     0.42 |       73 | 44.44%     | ok               |

## CSCO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 30.77%   | 197.79%            | -25.12% |     0.62 |       62 | 41.43%     | ok               |
|          45 | 25.14%   | 197.79%            | -26.10% |     0.52 |       58 | 44.09%     | ok               |
|          20 | 15.03%   | 197.79%            | -32.07% |     0.36 |       73 | 56.57%     | ok               |
|          25 | 13.37%   | 197.79%            | -33.10% |     0.34 |       65 | 54.41%     | ok               |
|          15 | 11.64%   | 197.79%            | -29.20% |     0.31 |       76 | 62.23%     | ok               |

## CVX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -10.45%  | 44.98%             | -29.71% |    -0.26 |       58 | 31.61%     | ok               |
|          45 | -12.01%  | 44.98%             | -27.82% |    -0.26 |       67 | 36.27%     | ok               |
|          40 | -13.15%  | 44.98%             | -25.79% |    -0.29 |       77 | 39.93%     | ok               |
|          35 | -16.15%  | 44.98%             | -27.83% |    -0.36 |       73 | 41.93%     | ok               |
|          30 | -17.00%  | 44.98%             | -26.59% |    -0.37 |       73 | 44.93%     | ok               |

## DASH-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 116.04%  | 27.02%             | -43.46% |     0.88 |       40 | 16.28%     | ok               |
|          40 | 72.80%   | 27.02%             | -42.64% |     0.69 |       52 | 24.90%     | ok               |
|          45 | 51.47%   | 27.02%             | -46.93% |     0.6  |       46 | 19.35%     | ok               |
|          25 | -5.92%   | 27.02%             | -64.14% |     0.36 |       69 | 32.57%     | ok               |
|          30 | -15.02%  | 27.02%             | -64.43% |     0.29 |       61 | 29.89%     | ok               |

## DBC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -1.78%   | 29.46%             | -26.01% |     0.02 |       83 | 44.26%     | ok               |
|          25 | -6.59%   | 29.46%             | -24.84% |    -0.15 |       70 | 38.94%     | ok               |
|          20 | -6.76%   | 29.46%             | -25.69% |    -0.15 |       75 | 41.26%     | ok               |
|          30 | -8.80%   | 29.46%             | -24.10% |    -0.23 |       68 | 36.61%     | ok               |
|          50 | -7.56%   | 29.46%             | -18.84% |    -0.23 |       50 | 25.96%     | ok               |

## DE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -9.02%   | 85.95%             | -24.09% |    -0.09 |       74 | 45.59%     | ok               |
|          45 | -8.82%   | 85.95%             | -20.35% |    -0.13 |       60 | 34.11%     | ok               |
|          20 | -11.59%  | 85.95%             | -27.75% |    -0.14 |       68 | 48.75%     | ok               |
|          30 | -11.22%  | 85.95%             | -24.72% |    -0.14 |       76 | 43.09%     | ok               |
|          50 | -11.44%  | 85.95%             | -20.69% |    -0.22 |       66 | 30.28%     | ok               |

## DIA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -12.48%  | 30.43%             | -15.68% |    -0.66 |       70 | 42.10%     | ok               |
|          35 | -13.39%  | 30.43%             | -19.44% |    -0.75 |       72 | 37.44%     | ok               |
|          30 | -13.94%  | 30.43%             | -18.24% |    -0.76 |       74 | 40.60%     | ok               |
|          20 | -15.83%  | 30.43%             | -18.23% |    -0.83 |       74 | 44.93%     | ok               |
|          15 | -18.92%  | 30.43%             | -20.51% |    -0.95 |       84 | 49.42%     | ok               |

## DIS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 59.93%   | 55.24%             | -10.17% |     1.48 |       50 | 32.45%     | ok               |
|          40 | 32.07%   | 55.24%             | -18.75% |     0.73 |       59 | 39.93%     | ok               |
|          45 | 25.95%   | 55.24%             | -16.54% |     0.65 |       51 | 35.77%     | ok               |
|          35 | 14.48%   | 55.24%             | -25.87% |     0.39 |       71 | 45.76%     | ok               |
|          15 | 10.38%   | 55.24%             | -32.73% |     0.3  |       79 | 58.07%     | ok               |

## DOGE-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -29.21%  | -79.92%            | -52.71% |    -0.09 |       81 | 61.69%     | ok               |
|          50 | -19.27%  | -79.92%            | -43.06% |    -0.14 |       56 | 18.01%     | ok               |
|          20 | -31.17%  | -79.92%            | -52.81% |    -0.15 |       80 | 55.94%     | ok               |
|          25 | -38.29%  | -79.92%            | -50.56% |    -0.31 |       73 | 51.72%     | ok               |
|          40 | -37.11%  | -79.92%            | -55.60% |    -0.39 |       60 | 31.80%     | ok               |

## DOT-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -53.21%  | -87.14%            | -72.45% |    -0.34 |       74 | 57.09%     | ok               |
|          30 | -53.62%  | -87.14%            | -62.05% |    -0.53 |       82 | 42.15%     | ok               |
|          20 | -57.55%  | -87.14%            | -64.73% |    -0.54 |       85 | 52.30%     | ok               |
|          50 | -41.38%  | -87.14%            | -51.97% |    -0.61 |       54 | 19.73%     | ok               |
|          40 | -46.12%  | -87.14%            | -53.38% |    -0.61 |       58 | 29.69%     | ok               |

## DXY-INDEX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 1.99%    | -0.84%             | -5.13%  |     0.33 |       40 | 36.15%     | ok               |
|          40 | 0.39%    | -0.84%             | -6.15%  |     0.07 |       64 | 51.52%     | ok               |
|          45 | -0.42%   | -0.84%             | -6.67%  |    -0.04 |       62 | 42.86%     | ok               |
|          15 | -2.10%   | -0.84%             | -11.87% |    -0.18 |       89 | 75.97%     | ok               |
|          30 | -2.01%   | -0.84%             | -9.65%  |    -0.21 |       76 | 61.90%     | ok               |

## EEM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 1.07%    | 41.29%             | -24.79% |     0.11 |       64 | 44.76%     | ok               |
|          15 | -2.57%   | 41.29%             | -25.62% |     0.02 |       68 | 48.42%     | ok               |
|          25 | -3.87%   | 41.29%             | -24.24% |    -0.02 |       66 | 43.09%     | ok               |
|          30 | -5.92%   | 41.29%             | -23.19% |    -0.08 |       68 | 41.60%     | ok               |
|          35 | -9.18%   | 41.29%             | -23.84% |    -0.19 |       72 | 39.27%     | ok               |

## EFA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -2.75%   | 33.59%             | -10.10% |    -0.05 |       59 | 48.92%     | ok               |
|          20 | -9.56%   | 33.59%             | -13.28% |    -0.35 |       69 | 46.09%     | ok               |
|          25 | -10.66%  | 33.59%             | -12.93% |    -0.42 |       68 | 42.10%     | ok               |
|          30 | -12.65%  | 33.59%             | -14.87% |    -0.53 |       66 | 38.60%     | ok               |
|          40 | -11.84%  | 33.59%             | -14.49% |    -0.54 |       58 | 33.78%     | ok               |

## EOG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | -15.40%  | 19.98%             | -34.41% |    -0.3  |       46 | 28.79%     | ok               |
|          40 | -17.16%  | 19.98%             | -36.18% |    -0.34 |       60 | 32.61%     | ok               |
|          35 | -21.67%  | 19.98%             | -38.79% |    -0.44 |       69 | 36.61%     | ok               |
|          50 | -21.55%  | 19.98%             | -35.63% |    -0.5  |       46 | 26.62%     | ok               |
|          30 | -32.70%  | 19.98%             | -46.72% |    -0.73 |       74 | 41.10%     | ok               |

## ETC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | -8.50%   | -79.08%            | -39.03% |     0.03 |       50 | 32.76%     | ok               |
|          30 | -13.47%  | -79.08%            | -42.13% |    -0.03 |       58 | 36.21%     | ok               |
|          40 | -19.67%  | -79.08%            | -36.75% |    -0.21 |       52 | 26.44%     | ok               |
|          50 | -18.44%  | -79.08%            | -30.03% |    -0.26 |       32 | 17.24%     | ok               |
|          45 | -22.74%  | -79.08%            | -31.39% |    -0.32 |       38 | 20.88%     | ok               |

## ETH-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 53.35%   | -58.29%            | -30.11% |     0.72 |       65 | 46.74%     | ok               |
|          30 | 28.19%   | -58.29%            | -32.89% |     0.49 |       67 | 54.79%     | ok               |
|          40 | 22.69%   | -58.29%            | -33.11% |     0.45 |       64 | 38.51%     | ok               |
|          25 | 11.93%   | -58.29%            | -40.90% |     0.34 |       69 | 59.58%     | ok               |
|          50 | 11.11%   | -58.29%            | -31.38% |     0.32 |       68 | 27.59%     | ok               |

## EWJ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -19.47%  | 41.68%             | -26.32% |    -0.57 |       60 | 40.27%     | ok               |
|          15 | -23.85%  | 41.68%             | -27.64% |    -0.69 |       72 | 43.59%     | ok               |
|          25 | -24.22%  | 41.68%             | -26.17% |    -0.77 |       64 | 38.94%     | ok               |
|          30 | -24.68%  | 41.68%             | -25.84% |    -0.84 |       68 | 36.94%     | ok               |
|          35 | -28.43%  | 41.68%             | -28.76% |    -1.02 |       70 | 34.78%     | ok               |

## FCX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 12.05%   | 25.23%             | -29.52% |     0.31 |       52 | 35.44%     | ok               |
|          50 | 5.62%    | 25.23%             | -26.57% |     0.23 |       58 | 31.95%     | ok               |
|          40 | -3.86%   | 25.23%             | -40.26% |     0.1  |       62 | 39.43%     | ok               |
|          30 | -22.17%  | 25.23%             | -46.57% |    -0.15 |       69 | 47.75%     | ok               |
|          20 | -26.16%  | 25.23%             | -52.91% |    -0.18 |       79 | 55.74%     | ok               |

## FET-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 58.95%   | -89.87%            | -59.58% |     0.66 |       71 | 61.69%     | ok               |
|          20 | -28.54%  | -89.87%            | -66.17% |     0.03 |       88 | 56.70%     | ok               |
|          25 | -27.66%  | -89.87%            | -65.31% |     0.03 |       83 | 51.15%     | ok               |
|          30 | -40.60%  | -89.87%            | -66.52% |    -0.17 |       81 | 46.36%     | ok               |
|          45 | -43.97%  | -89.87%            | -51.74% |    -0.52 |       54 | 22.61%     | ok               |

## FIL-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 10.77%   | -83.97%            | -58.54% |     0.33 |       61 | 38.31%     | ok               |
|          40 | -10.46%  | -83.97%            | -57.60% |     0.08 |       46 | 29.12%     | ok               |
|          25 | -17.51%  | -83.97%            | -70.65% |     0.07 |       76 | 43.10%     | ok               |
|          15 | -24.05%  | -83.97%            | -71.48% |     0.04 |       95 | 54.02%     | ok               |
|          35 | -15.08%  | -83.97%            | -61.90% |     0.03 |       56 | 32.57%     | ok               |

## FXI Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 1.93%    | 26.93%             | -21.68% |     0.14 |       51 | 39.10%     | ok               |
|          25 | -1.13%   | 26.93%             | -22.57% |     0.06 |       52 | 35.61%     | ok               |
|          20 | -1.28%   | 26.93%             | -24.53% |     0.06 |       48 | 37.10%     | ok               |
|          30 | -2.30%   | 26.93%             | -23.91% |     0.03 |       50 | 34.11%     | ok               |
|          35 | -7.93%   | 26.93%             | -27.53% |    -0.12 |       52 | 30.95%     | ok               |

## GDX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -0.19%   | 119.92%            | -34.29% |     0.14 |       64 | 43.09%     | ok               |
|          40 | 0.45%    | 119.92%            | -34.42% |     0.14 |       62 | 37.44%     | ok               |
|          35 | -5.36%   | 119.92%            | -38.67% |     0.05 |       70 | 40.10%     | ok               |
|          20 | -9.04%   | 119.92%            | -37.00% |     0.03 |       86 | 49.75%     | ok               |
|          45 | -12.77%  | 119.92%            | -37.53% |    -0.1  |       58 | 35.27%     | ok               |

## GDXJ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -20.43%  | 124.84%            | -38.72% |    -0.1  |       74 | 50.92%     | ok               |
|          30 | -24.08%  | 124.84%            | -37.37% |    -0.21 |       68 | 43.09%     | ok               |
|          35 | -26.39%  | 124.84%            | -39.40% |    -0.26 |       70 | 40.77%     | ok               |
|          25 | -30.04%  | 124.84%            | -42.08% |    -0.29 |       73 | 46.42%     | ok               |
|          40 | -29.20%  | 124.84%            | -47.30% |    -0.35 |       64 | 38.27%     | ok               |

## GE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 7.10%    | 127.41%            | -21.25% |     0.25 |       60 | 33.78%     | ok               |
|          45 | -6.21%   | 127.41%            | -21.88% |    -0.03 |       74 | 36.94%     | ok               |
|          20 | -15.59%  | 127.41%            | -31.72% |    -0.17 |       78 | 54.24%     | ok               |
|          25 | -16.12%  | 127.41%            | -33.61% |    -0.19 |       81 | 51.75%     | ok               |
|          30 | -17.11%  | 127.41%            | -33.43% |    -0.22 |       87 | 49.75%     | ok               |

## GLD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 12.61%   | 49.42%             | -18.29% |     0.37 |       54 | 47.09%     | ok               |
|          20 | 10.68%   | 49.42%             | -20.12% |     0.33 |       59 | 48.75%     | ok               |
|          30 | 9.57%    | 49.42%             | -19.12% |     0.31 |       52 | 45.42%     | ok               |
|          35 | 6.91%    | 49.42%             | -20.46% |     0.25 |       52 | 42.76%     | ok               |
|          50 | 2.36%    | 49.42%             | -24.42% |     0.14 |       60 | 36.94%     | ok               |

## GOOGL Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 73.13%   | 83.93%             | -14.60% |     1.09 |       57 | 51.08%     | ok               |
|          35 | 68.13%   | 83.93%             | -17.38% |     1.08 |       59 | 44.76%     | ok               |
|          45 | 59.52%   | 83.93%             | -11.66% |     1.06 |       50 | 37.10%     | ok               |
|          30 | 65.57%   | 83.93%             | -15.14% |     1.03 |       55 | 48.59%     | ok               |
|          20 | 67.71%   | 83.93%             | -14.93% |     1.02 |       66 | 53.08%     | ok               |

## GRT-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 96.85%   | -87.32%            | -28.36% |     0.96 |       62 | 38.31%     | ok               |
|          15 | 105.44%  | -87.32%            | -35.73% |     0.92 |       70 | 60.54%     | ok               |
|          30 | 79.14%   | -87.32%            | -33.66% |     0.83 |       71 | 43.87%     | ok               |
|          45 | 68.10%   | -87.32%            | -30.00% |     0.83 |       44 | 25.10%     | ok               |
|          25 | 76.11%   | -87.32%            | -35.82% |     0.79 |       78 | 49.23%     | ok               |

## GS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 31.73%   | 78.46%             | -20.73% |     0.64 |       68 | 55.41%     | ok               |
|          20 | 27.31%   | 78.46%             | -15.52% |     0.6  |       64 | 51.91%     | ok               |
|          25 | 20.80%   | 78.46%             | -15.85% |     0.5  |       68 | 50.08%     | ok               |
|          35 | 19.25%   | 78.46%             | -14.82% |     0.49 |       66 | 44.43%     | ok               |
|          30 | 17.55%   | 78.46%             | -13.05% |     0.45 |       68 | 47.42%     | ok               |

## HBAR-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -30.92%  | -55.80%            | -58.64% |    -0.29 |       62 | 57.10%     | ok               |
|          45 | -26.35%  | -55.80%            | -49.09% |    -0.36 |       30 | 25.44%     | ok               |
|          40 | -27.95%  | -55.80%            | -51.16% |    -0.39 |       34 | 30.47%     | ok               |
|          20 | -37.81%  | -55.80%            | -63.19% |    -0.45 |       65 | 51.78%     | ok               |
|          35 | -31.95%  | -55.80%            | -56.01% |    -0.47 |       32 | 34.91%     | ok               |

## HD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 11.77%   | -5.03%             | -13.34% |     0.41 |       46 | 28.95%     | ok               |
|          40 | 9.98%    | -5.03%             | -14.18% |     0.34 |       72 | 34.44%     | ok               |
|          30 | 10.28%   | -5.03%             | -17.15% |     0.32 |       65 | 44.26%     | ok               |
|          25 | 9.37%    | -5.03%             | -17.56% |     0.3  |       69 | 46.09%     | ok               |
|          35 | 8.27%    | -5.03%             | -17.48% |     0.29 |       70 | 39.77%     | ok               |

## HON Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -10.17%  | 18.78%             | -20.43% |    -0.25 |       62 | 29.45%     | ok               |
|          45 | -13.71%  | 18.78%             | -22.88% |    -0.34 |       62 | 34.61%     | ok               |
|          35 | -26.46%  | 18.78%             | -31.65% |    -0.7  |       84 | 46.42%     | ok               |
|          30 | -27.69%  | 18.78%             | -33.27% |    -0.71 |       84 | 51.25%     | ok               |
|          40 | -27.48%  | 18.78%             | -32.19% |    -0.77 |       74 | 39.10%     | ok               |

## HYG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -5.30%   | -1.10%             | -8.34%  |    -0.62 |       70 | 32.95%     | ok               |
|          45 | -6.71%   | -1.10%             | -9.17%  |    -0.82 |       70 | 29.45%     | ok               |
|          15 | -7.88%   | -1.10%             | -11.31% |    -0.83 |       98 | 48.25%     | ok               |
|          25 | -7.55%   | -1.10%             | -11.92% |    -0.84 |       87 | 41.60%     | ok               |
|          35 | -7.44%   | -1.10%             | -9.81%  |    -0.87 |       83 | 35.27%     | ok               |

## IBIT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 127.45%  | -26.07%            | -19.20% |     1.26 |       48 | 46.04%     | ok               |
|          45 | 96.99%   | -26.07%            | -17.37% |     1.21 |       40 | 27.99%     | ok               |
|          50 | 88.11%   | -26.07%            | -17.37% |     1.19 |       34 | 25.23%     | ok               |
|          30 | 103.88%  | -26.07%            | -18.95% |     1.17 |       46 | 38.31%     | ok               |
|          40 | 89.84%   | -26.07%            | -22.57% |     1.13 |       42 | 31.86%     | ok               |

## IBM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -14.09%  | 55.22%             | -51.25% |    -0.04 |       89 | 62.23%     | ok               |
|          35 | -16.63%  | 55.22%             | -47.14% |    -0.12 |       71 | 46.42%     | ok               |
|          30 | -20.78%  | 55.22%             | -51.45% |    -0.19 |       75 | 50.08%     | ok               |
|          20 | -26.85%  | 55.22%             | -55.94% |    -0.27 |       77 | 55.07%     | ok               |
|          50 | -25.04%  | 55.22%             | -45.97% |    -0.32 |       46 | 33.94%     | ok               |

## ICP-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 17.27%   | -75.20%            | -46.03% |     0.41 |       64 | 38.89%     | ok               |
|          35 | 7.63%    | -75.20%            | -52.30% |     0.3  |       60 | 33.91%     | ok               |
|          40 | 7.64%    | -75.20%            | -46.01% |     0.3  |       56 | 29.89%     | ok               |
|          20 | -29.58%  | -75.20%            | -69.58% |     0.04 |       81 | 47.13%     | ok               |
|          15 | -32.19%  | -75.20%            | -65.95% |     0.03 |       79 | 51.72%     | ok               |

## IEF Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -6.59%   | -7.21%             | -9.87%  |    -0.75 |       78 | 43.43%     | ok               |
|          15 | -8.02%   | -7.21%             | -10.47% |    -0.9  |       76 | 44.93%     | ok               |
|          40 | -8.14%   | -7.21%             | -9.95%  |    -1.15 |       64 | 28.45%     | ok               |
|          45 | -8.08%   | -7.21%             | -9.66%  |    -1.18 |       62 | 25.29%     | ok               |
|          35 | -9.16%   | -7.21%             | -10.67% |    -1.23 |       76 | 32.61%     | ok               |

## IEMG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -0.86%   | 37.09%             | -24.18% |     0.05 |       64 | 44.09%     | ok               |
|          20 | -1.96%   | 37.09%             | -25.09% |     0.02 |       60 | 45.76%     | ok               |
|          30 | -3.86%   | 37.09%             | -24.91% |    -0.03 |       65 | 41.93%     | ok               |
|          35 | -4.47%   | 37.09%             | -22.99% |    -0.06 |       68 | 39.77%     | ok               |
|          15 | -9.40%   | 37.09%             | -27.28% |    -0.17 |       67 | 49.58%     | ok               |

## INJ-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 34.31%   | -64.58%            | -35.85% |     0.53 |       44 | 32.38%     | ok               |
|          35 | 26.43%   | -64.58%            | -46.78% |     0.47 |       54 | 35.44%     | ok               |
|          45 | 19.57%   | -64.58%            | -38.47% |     0.41 |       50 | 27.01%     | ok               |
|          30 | -6.31%   | -64.58%            | -62.99% |     0.19 |       55 | 38.31%     | ok               |
|          25 | -8.24%   | -64.58%            | -58.29% |     0.18 |       59 | 41.57%     | ok               |

## INTC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 46.95%   | 183.79%            | -49.32% |     0.58 |       60 | 35.11%     | ok               |
|          50 | 42.38%   | 183.79%            | -48.35% |     0.56 |       64 | 31.28%     | ok               |
|          20 | 9.15%    | 183.79%            | -52.47% |     0.33 |       82 | 55.74%     | ok               |
|          25 | 9.03%    | 183.79%            | -56.41% |     0.33 |       81 | 51.58%     | ok               |
|          15 | 6.20%    | 183.79%            | -53.65% |     0.32 |       76 | 58.90%     | ok               |

## INTU Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 8.58%    | -52.83%            | -29.51% |     0.27 |       67 | 27.12%     | ok               |
|          45 | 3.73%    | -52.83%            | -31.90% |     0.18 |       63 | 31.28%     | ok               |
|          35 | 3.27%    | -52.83%            | -38.00% |     0.18 |       67 | 40.77%     | ok               |
|          15 | -1.17%   | -52.83%            | -34.74% |     0.13 |       80 | 56.24%     | ok               |
|          25 | -1.71%   | -52.83%            | -30.94% |     0.11 |       68 | 50.08%     | ok               |

## ITA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 3.80%    | 68.49%             | -22.33% |     0.18 |       70 | 45.59%     | ok               |
|          15 | 3.59%    | 68.49%             | -26.15% |     0.17 |       71 | 57.90%     | ok               |
|          50 | 2.72%    | 68.49%             | -20.49% |     0.15 |       66 | 33.28%     | ok               |
|          35 | -1.65%   | 68.49%             | -21.82% |     0.02 |       70 | 41.93%     | ok               |
|          20 | -2.71%   | 68.49%             | -26.56% |     0.01 |       70 | 52.25%     | ok               |

## IWM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd    |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:-------|---------:|---------:|:-----------|:-----------------|
|          25 | 20.71%   | 32.58%             | -8.02% |     0.78 |       58 | 35.61%     | ok               |
|          20 | 17.29%   | 32.58%             | -9.67% |     0.65 |       68 | 37.10%     | ok               |
|          30 | 14.74%   | 32.58%             | -8.62% |     0.6  |       60 | 33.44%     | ok               |
|          15 | 15.79%   | 32.58%             | -7.31% |     0.58 |       86 | 42.93%     | ok               |
|          40 | 11.79%   | 32.58%             | -9.71% |     0.55 |       46 | 27.79%     | ok               |

## JNJ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 14.18%   | 59.85%             | -10.97% |     0.61 |       42 | 32.28%     | ok               |
|          15 | 9.44%    | 59.85%             | -17.81% |     0.36 |       64 | 54.41%     | ok               |
|          30 | 5.32%    | 59.85%             | -16.28% |     0.25 |       68 | 46.26%     | ok               |
|          45 | 4.27%    | 59.85%             | -11.28% |     0.22 |       52 | 35.44%     | ok               |
|          40 | 3.14%    | 59.85%             | -14.27% |     0.17 |       58 | 40.43%     | ok               |

## JPM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -5.13%   | 59.83%             | -18.48% |    -0.14 |       50 | 30.12%     | ok               |
|          45 | -14.32%  | 59.83%             | -23.78% |    -0.44 |       54 | 33.11%     | ok               |
|          20 | -22.96%  | 59.83%             | -35.58% |    -0.52 |       88 | 49.75%     | ok               |
|          40 | -21.83%  | 59.83%             | -28.47% |    -0.67 |       68 | 36.77%     | ok               |
|          35 | -24.02%  | 59.83%             | -30.79% |    -0.72 |       80 | 40.93%     | ok               |

## KO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 19.83%   | 38.14%             | -8.64%  |     0.71 |       56 | 39.10%     | ok               |
|          40 | 16.68%   | 38.14%             | -9.28%  |     0.65 |       58 | 34.44%     | ok               |
|          35 | 15.76%   | 38.14%             | -8.73%  |     0.59 |       60 | 37.60%     | ok               |
|          25 | 14.00%   | 38.14%             | -10.61% |     0.52 |       62 | 41.76%     | ok               |
|          50 | 4.34%    | 38.14%             | -16.13% |     0.23 |       44 | 28.95%     | ok               |

## LDO-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 294.42%  | -80.26%            | -38.70% |     1.38 |       76 | 63.60%     | ok               |
|          20 | 203.60%  | -80.26%            | -41.80% |     1.2  |       75 | 58.62%     | ok               |
|          25 | 145.93%  | -80.26%            | -46.04% |     1.03 |       74 | 55.56%     | ok               |
|          30 | 87.55%   | -80.26%            | -47.94% |     0.83 |       70 | 50.00%     | ok               |
|          50 | 26.68%   | -80.26%            | -39.71% |     0.49 |       56 | 20.50%     | ok               |

## LIN Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -2.12%   | 14.60%             | -23.00% |    -0    |       66 | 47.42%     | ok               |
|          25 | -2.05%   | 14.60%             | -22.01% |    -0    |       73 | 44.43%     | ok               |
|          45 | -2.82%   | 14.60%             | -17.04% |    -0.06 |       44 | 24.29%     | ok               |
|          30 | -4.22%   | 14.60%             | -20.61% |    -0.08 |       70 | 40.93%     | ok               |
|          15 | -6.80%   | 14.60%             | -23.70% |    -0.15 |       73 | 50.42%     | ok               |

## LINK-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 10.64%   | -58.42%            | -35.24% |     0.32 |       54 | 29.89%     | ok               |
|          40 | 9.60%    | -58.42%            | -36.88% |     0.31 |       54 | 32.95%     | ok               |
|          35 | 3.59%    | -58.42%            | -37.64% |     0.25 |       66 | 38.31%     | ok               |
|          50 | 5.58%    | -58.42%            | -31.29% |     0.25 |       50 | 23.95%     | ok               |
|          30 | -3.89%   | -58.42%            | -35.59% |     0.18 |       76 | 42.91%     | ok               |

## LLY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -4.39%   | 74.11%             | -39.36% |     0.03 |       52 | 33.61%     | ok               |
|          15 | -16.37%  | 74.11%             | -48.12% |    -0.12 |       66 | 58.07%     | ok               |
|          45 | -17.96%  | 74.11%             | -44.03% |    -0.24 |       62 | 37.77%     | ok               |
|          20 | -27.00%  | 74.11%             | -51.14% |    -0.35 |       75 | 53.58%     | ok               |
|          40 | -27.42%  | 74.11%             | -46.22% |    -0.42 |       72 | 41.10%     | ok               |

## LRCX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | -2.54%   | 132.41%            | -51.25% |     0.18 |       74 | 44.26%     | ok               |
|          20 | -7.79%   | 132.41%            | -56.46% |     0.15 |       79 | 49.58%     | ok               |
|          30 | -8.93%   | 132.41%            | -54.32% |     0.12 |       78 | 44.93%     | ok               |
|          15 | -15.42%  | 132.41%            | -56.69% |     0.08 |       80 | 52.91%     | ok               |
|          25 | -18.03%  | 132.41%            | -56.42% |     0.04 |       78 | 47.42%     | ok               |

## LTC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 12.12%   | -63.46%            | -33.25% |     0.34 |       64 | 41.95%     | ok               |
|          45 | 11.10%   | -63.46%            | -36.44% |     0.32 |       54 | 31.80%     | ok               |
|          30 | 9.73%    | -63.46%            | -30.29% |     0.31 |       67 | 48.28%     | ok               |
|          25 | 7.52%    | -63.46%            | -33.29% |     0.29 |       65 | 51.53%     | ok               |
|          15 | 3.05%    | -63.46%            | -46.99% |     0.25 |       81 | 62.07%     | ok               |

## MCD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 5.71%    | 6.92%              | -22.20% |     0.25 |       77 | 41.93%     | ok               |
|          50 | 4.68%    | 6.92%              | -10.05% |     0.25 |       52 | 25.79%     | ok               |
|          35 | 4.84%    | 6.92%              | -17.53% |     0.23 |       69 | 38.60%     | ok               |
|          25 | 1.63%    | 6.92%              | -23.93% |     0.12 |       77 | 44.93%     | ok               |
|          20 | -2.11%   | 6.92%              | -25.25% |    -0    |       80 | 48.09%     | ok               |

## META Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -11.85%  | 54.90%             | -38.63% |    -0.12 |       64 | 33.78%     | ok               |
|          45 | -14.09%  | 54.90%             | -37.10% |    -0.15 |       64 | 38.27%     | ok               |
|          40 | -17.40%  | 54.90%             | -40.49% |    -0.2  |       68 | 41.76%     | ok               |
|          35 | -27.27%  | 54.90%             | -40.80% |    -0.4  |       79 | 47.09%     | ok               |
|          30 | -30.94%  | 54.90%             | -44.69% |    -0.45 |       74 | 49.25%     | ok               |

## MPC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 29.40%   | 125.94%            | -17.88% |     0.59 |       50 | 41.10%     | ok               |
|          40 | 27.27%   | 125.94%            | -18.41% |     0.54 |       60 | 47.75%     | ok               |
|          45 | 25.03%   | 125.94%            | -16.49% |     0.52 |       56 | 45.09%     | ok               |
|          35 | 26.37%   | 125.94%            | -28.36% |     0.51 |       66 | 50.42%     | ok               |
|          30 | 20.03%   | 125.94%            | -31.13% |     0.43 |       68 | 53.08%     | ok               |

## MRK Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -4.73%   | 23.64%             | -24.62% |     0.01 |       75 | 50.75%     | ok               |
|          25 | -8.05%   | 23.64%             | -31.07% |    -0.08 |       69 | 44.43%     | ok               |
|          50 | -6.32%   | 23.64%             | -21.97% |    -0.09 |       58 | 29.95%     | ok               |
|          45 | -8.59%   | 23.64%             | -25.38% |    -0.14 |       58 | 32.78%     | ok               |
|          20 | -12.55%  | 23.64%             | -29.34% |    -0.18 |       74 | 47.75%     | ok               |

## MS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 4.43%    | 83.19%             | -21.03% |     0.19 |       60 | 37.94%     | ok               |
|          15 | 3.12%    | 83.19%             | -22.18% |     0.16 |       73 | 56.91%     | ok               |
|          20 | -0.81%   | 83.19%             | -25.84% |     0.08 |       69 | 52.58%     | ok               |
|          30 | -1.60%   | 83.19%             | -27.79% |     0.05 |       69 | 47.09%     | ok               |
|          25 | -4.94%   | 83.19%             | -28.51% |    -0.03 |       67 | 49.92%     | ok               |

## MSFT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | -17.95%  | 18.09%             | -21.16% |    -0.44 |       70 | 35.11%     | ok               |
|          50 | -19.78%  | 18.09%             | -24.51% |    -0.53 |       58 | 29.78%     | ok               |
|          35 | -26.55%  | 18.09%             | -32.31% |    -0.58 |       75 | 45.76%     | ok               |
|          40 | -25.55%  | 18.09%             | -31.69% |    -0.6  |       73 | 39.27%     | ok               |
|          30 | -28.30%  | 18.09%             | -34.99% |    -0.6  |       83 | 50.25%     | ok               |

## MU Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 86.54%   | 740.73%            | -61.12% |     0.77 |       60 | 45.76%     | ok               |
|          45 | 75.56%   | 740.73%            | -62.28% |     0.73 |       62 | 42.93%     | ok               |
|          30 | 68.96%   | 740.73%            | -64.76% |     0.68 |       55 | 50.75%     | ok               |
|          35 | 64.29%   | 740.73%            | -65.13% |     0.66 |       67 | 48.42%     | ok               |
|          25 | 59.52%   | 740.73%            | -63.77% |     0.64 |       57 | 52.25%     | ok               |

## NEAR-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 176.91%  | -25.20%            | -34.04% |     1.24 |       30 | 22.03%     | ok               |
|          40 | 169.21%  | -25.20%            | -45.29% |     1.14 |       46 | 31.61%     | ok               |
|          45 | 133.63%  | -25.20%            | -50.05% |     1.02 |       48 | 27.39%     | ok               |
|          30 | 93.43%   | -25.20%            | -46.10% |     0.83 |       71 | 42.91%     | ok               |
|          35 | 86.27%   | -25.20%            | -51.53% |     0.81 |       66 | 36.21%     | ok               |

## NEM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -21.92%  | 131.11%            | -37.37% |    -0.16 |       77 | 51.91%     | ok               |
|          15 | -24.15%  | 131.11%            | -42.83% |    -0.17 |       72 | 56.57%     | ok               |
|          50 | -24.28%  | 131.11%            | -30.62% |    -0.28 |       48 | 34.44%     | ok               |
|          25 | -34.09%  | 131.11%            | -45.23% |    -0.4  |       74 | 49.42%     | ok               |
|          30 | -39.87%  | 131.11%            | -41.31% |    -0.54 |       78 | 47.09%     | ok               |

## NFLX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 19.48%   | 9.58%              | -20.78% |     0.52 |       52 | 36.27%     | ok               |
|          50 | 17.20%   | 9.58%              | -16.28% |     0.51 |       42 | 27.79%     | ok               |
|          35 | 15.91%   | 9.58%              | -18.30% |     0.42 |       82 | 41.60%     | ok               |
|          15 | 12.18%   | 9.58%              | -26.59% |     0.32 |       82 | 63.39%     | ok               |
|          45 | 6.50%    | 9.58%              | -18.06% |     0.24 |       56 | 31.95%     | ok               |

## NKE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -26.13%  | -53.39%            | -30.65% |    -0.5  |       67 | 30.45%     | ok               |
|          50 | -17.90%  | -53.39%            | -30.78% |    -0.55 |       44 | 16.97%     | ok               |
|          45 | -25.46%  | -53.39%            | -33.69% |    -0.72 |       55 | 23.63%     | ok               |
|          25 | -46.96%  | -53.39%            | -49.86% |    -0.79 |       89 | 50.42%     | ok               |
|          35 | -39.51%  | -53.39%            | -42.13% |    -0.79 |       75 | 37.27%     | ok               |

## NOW Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 5.06%    | -48.63%            | -52.56% |     0.27 |       79 | 61.90%     | ok               |
|          20 | 2.77%    | -48.63%            | -49.77% |     0.24 |       73 | 58.07%     | ok               |
|          30 | 0.47%    | -48.63%            | -42.66% |     0.21 |       75 | 50.75%     | ok               |
|          25 | -10.26%  | -48.63%            | -47.93% |     0.1  |       73 | 54.91%     | ok               |
|          35 | -13.17%  | -48.63%            | -48.24% |     0.04 |       78 | 45.92%     | ok               |

## NVDA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -8.83%   | 21.22%             | -38.53% |     0.12 |       72 | 52.05%     | ok               |
|          15 | -18.91%  | 21.22%             | -47.95% |    -0.01 |       79 | 55.97%     | ok               |
|          25 | -20.76%  | 21.22%             | -44.52% |    -0.05 |       79 | 48.84%     | ok               |
|          30 | -21.30%  | 21.22%             | -43.72% |    -0.06 |       80 | 46.17%     | ok               |
|          35 | -31.89%  | 21.22%             | -51.29% |    -0.24 |       86 | 43.67%     | ok               |

## OP-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 89.98%   | -91.59%            | -28.24% |     1.02 |       38 | 17.24%     | ok               |
|          50 | 57.21%   | -91.59%            | -30.63% |     0.85 |       34 | 12.07%     | ok               |
|          40 | 64.71%   | -91.59%            | -43.68% |     0.79 |       44 | 25.48%     | ok               |
|          35 | 10.64%   | -91.59%            | -56.85% |     0.32 |       54 | 30.46%     | ok               |
|          30 | -1.25%   | -91.59%            | -53.52% |     0.21 |       66 | 36.02%     | ok               |

## ORCL Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 124.12%  | -6.12%             | -41.96% |     0.95 |       69 | 59.73%     | ok               |
|          45 | 77.35%   | -6.12%             | -32.35% |     0.8  |       56 | 37.44%     | ok               |
|          25 | 82.63%   | -6.12%             | -34.67% |     0.78 |       61 | 51.91%     | ok               |
|          20 | 78.75%   | -6.12%             | -36.27% |     0.75 |       70 | 55.07%     | ok               |
|          35 | 68.06%   | -6.12%             | -31.95% |     0.71 |       62 | 46.09%     | ok               |

## OXY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 4.63%    | -6.48%             | -28.48% |     0.2  |       69 | 46.09%     | ok               |
|          35 | 1.21%    | -6.48%             | -26.37% |     0.14 |       72 | 40.93%     | ok               |
|          25 | -9.67%   | -6.48%             | -38.51% |    -0.03 |       77 | 49.75%     | ok               |
|          40 | -10.02%  | -6.48%             | -28.30% |    -0.08 |       58 | 37.10%     | ok               |
|          50 | -11.16%  | -6.48%             | -28.12% |    -0.12 |       48 | 29.45%     | ok               |

## PEP Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 14.51%   | -18.45%            | -11.91% |     0.59 |       48 | 28.29%     | ok               |
|          45 | 2.24%    | -18.45%            | -14.50% |     0.14 |       56 | 31.28%     | ok               |
|          35 | -0.67%   | -18.45%            | -21.42% |     0.04 |       75 | 39.43%     | ok               |
|          30 | -2.28%   | -18.45%            | -21.35% |     0    |       77 | 44.26%     | ok               |
|          40 | -4.26%   | -18.45%            | -18.04% |    -0.1  |       66 | 34.44%     | ok               |

## PEPE-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -48.65%  | -70.05%            | -66.19% |    -0.15 |       81 | 61.11%     | ok               |
|          20 | -47.58%  | -70.05%            | -66.98% |    -0.21 |       87 | 56.70%     | ok               |
|          30 | -48.03%  | -70.05%            | -68.88% |    -0.28 |       75 | 46.55%     | ok               |
|          25 | -57.50%  | -70.05%            | -72.15% |    -0.44 |       87 | 51.34%     | ok               |
|          35 | -54.97%  | -70.05%            | -69.38% |    -0.5  |       68 | 42.53%     | ok               |

## PFE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -14.46%  | -10.19%            | -23.73% |    -0.49 |       38 | 17.47%     | ok               |
|          45 | -19.77%  | -10.19%            | -27.82% |    -0.62 |       50 | 20.97%     | ok               |
|          40 | -26.34%  | -10.19%            | -34.22% |    -0.84 |       80 | 26.79%     | ok               |
|          35 | -36.00%  | -10.19%            | -41.75% |    -1.18 |       94 | 33.78%     | ok               |
|          30 | -42.11%  | -10.19%            | -48.03% |    -1.38 |       85 | 35.94%     | ok               |

## PG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -2.15%   | 5.02%              | -19.77% |    -0.02 |       50 | 32.45%     | ok               |
|          35 | -5.49%   | 5.02%              | -18.66% |    -0.14 |       58 | 35.94%     | ok               |
|          45 | -10.45%  | 5.02%              | -21.69% |    -0.36 |       50 | 30.12%     | ok               |
|          30 | -13.37%  | 5.02%              | -24.25% |    -0.42 |       58 | 38.94%     | ok               |
|          25 | -14.86%  | 5.02%              | -25.55% |    -0.47 |       68 | 40.27%     | ok               |

## PM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | -13.60%  | 62.35%             | -35.28% |    -0.25 |       84 | 41.76%     | ok               |
|          30 | -16.31%  | 62.35%             | -38.30% |    -0.31 |       79 | 45.26%     | ok               |
|          20 | -16.97%  | 62.35%             | -37.08% |    -0.31 |       85 | 50.75%     | ok               |
|          50 | -15.30%  | 62.35%             | -36.94% |    -0.35 |       66 | 32.78%     | ok               |
|          45 | -17.58%  | 62.35%             | -39.97% |    -0.41 |       70 | 35.27%     | ok               |

## POL-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 36.57%   | -76.04%            | -45.53% |     0.55 |       75 | 55.56%     | ok               |
|          30 | 33.92%   | -76.04%            | -45.53% |     0.54 |       83 | 50.19%     | ok               |
|          15 | 23.31%   | -76.04%            | -48.61% |     0.45 |       91 | 65.71%     | ok               |
|          20 | 21.45%   | -76.04%            | -48.58% |     0.43 |       84 | 59.39%     | ok               |
|          40 | 18.73%   | -76.04%            | -35.54% |     0.4  |       60 | 33.33%     | ok               |

## QCOM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -16.39%  | 4.37%              | -46.41% |    -0.04 |       69 | 41.43%     | ok               |
|          20 | -22.53%  | 4.37%              | -46.26% |    -0.12 |       65 | 44.76%     | ok               |
|          35 | -23.45%  | 4.37%              | -41.80% |    -0.17 |       77 | 37.10%     | ok               |
|          15 | -31.89%  | 4.37%              | -50.46% |    -0.26 |       67 | 47.42%     | ok               |
|          30 | -32.38%  | 4.37%              | -48.87% |    -0.31 |       75 | 39.60%     | ok               |

## QQQ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 5.43%    | 56.38%             | -17.16% |     0.21 |       73 | 50.08%     | ok               |
|          20 | 4.33%    | 56.38%             | -14.88% |     0.19 |       75 | 47.25%     | ok               |
|          25 | 1.81%    | 56.38%             | -14.05% |     0.13 |       65 | 44.26%     | ok               |
|          30 | -2.92%   | 56.38%             | -15.84% |     0.01 |       72 | 42.10%     | ok               |
|          35 | -16.36%  | 56.38%             | -18.29% |    -0.38 |       80 | 37.77%     | ok               |

## RENDER-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 40.33%   | -76.37%            | -44.97% |     0.57 |       88 | 63.60%     | ok               |
|          20 | 12.01%   | -76.37%            | -51.80% |     0.38 |       95 | 58.05%     | ok               |
|          25 | -15.97%  | -76.37%            | -51.59% |     0.11 |       89 | 51.72%     | ok               |
|          30 | -52.30%  | -76.37%            | -57.91% |    -0.45 |       92 | 46.17%     | ok               |
|          35 | -57.86%  | -76.37%            | -61.39% |    -0.65 |       86 | 40.42%     | ok               |

## RTX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 11.46%   | 83.54%             | -18.66% |     0.33 |       72 | 56.07%     | ok               |
|          25 | 11.38%   | 83.54%             | -18.59% |     0.33 |       64 | 53.58%     | ok               |
|          15 | 6.25%    | 83.54%             | -19.55% |     0.23 |       65 | 59.07%     | ok               |
|          30 | 4.74%    | 83.54%             | -16.99% |     0.2  |       73 | 50.58%     | ok               |
|          50 | 2.00%    | 83.54%             | -18.42% |     0.13 |       62 | 37.44%     | ok               |

## SBUX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 9.66%    | 44.41%             | -25.43% |     0.31 |       56 | 32.95%     | ok               |
|          25 | 9.41%    | 44.41%             | -23.55% |     0.29 |       61 | 41.93%     | ok               |
|          45 | 8.17%    | 44.41%             | -27.26% |     0.28 |       58 | 28.45%     | ok               |
|          50 | 6.67%    | 44.41%             | -25.13% |     0.25 |       46 | 24.13%     | ok               |
|          20 | 2.45%    | 44.41%             | -30.94% |     0.16 |       58 | 43.59%     | ok               |

## SCHW Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -8.24%   | 53.38%             | -29.24% |    -0.11 |       73 | 50.75%     | ok               |
|          45 | -5.70%   | 53.38%             | -16.53% |    -0.11 |       60 | 31.28%     | ok               |
|          25 | -8.85%   | 53.38%             | -28.76% |    -0.12 |       65 | 49.08%     | ok               |
|          50 | -5.90%   | 53.38%             | -13.28% |    -0.16 |       60 | 28.62%     | ok               |
|          15 | -14.52%  | 53.38%             | -31.37% |    -0.26 |       82 | 54.91%     | ok               |

## SHIB-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -1.85%   | -78.15%            | -38.40% |     0.19 |       78 | 67.82%     | ok               |
|          20 | -10.06%  | -78.15%            | -42.55% |     0.09 |       76 | 61.69%     | ok               |
|          40 | -13.43%  | -78.15%            | -33.09% |    -0.04 |       62 | 35.25%     | ok               |
|          35 | -15.82%  | -78.15%            | -34.45% |    -0.05 |       69 | 43.87%     | ok               |
|          25 | -28.35%  | -78.15%            | -40.42% |    -0.2  |       80 | 56.90%     | ok               |

## SHY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd    |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:-------|---------:|---------:|:-----------|:-----------------|
|          30 | -2.88%   | -1.84%             | -3.47% |    -1.02 |       54 | 37.10%     | ok               |
|          40 | -2.88%   | -1.84%             | -3.52% |    -1.06 |       58 | 33.94%     | ok               |
|          35 | -3.31%   | -1.84%             | -3.68% |    -1.19 |       56 | 35.11%     | ok               |
|          45 | -2.95%   | -1.84%             | -3.37% |    -1.21 |       56 | 27.29%     | ok               |
|          50 | -2.95%   | -1.84%             | -3.34% |    -1.29 |       46 | 23.29%     | ok               |

## SKY-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -44.94%  | -51.78%            | -64.20% |    -0.42 |       83 | 57.09%     | ok               |
|          35 | -42.08%  | -51.78%            | -60.94% |    -0.49 |       78 | 37.74%     | ok               |
|          30 | -46.03%  | -51.78%            | -63.60% |    -0.53 |       87 | 45.79%     | ok               |
|          25 | -50.91%  | -51.78%            | -66.89% |    -0.61 |       78 | 48.66%     | ok               |
|          40 | -47.30%  | -51.78%            | -63.28% |    -0.64 |       66 | 34.29%     | ok               |

## SLB Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -17.99%  | 7.45%              | -30.19% |    -0.27 |       54 | 36.11%     | ok               |
|          45 | -18.15%  | 7.45%              | -28.49% |    -0.29 |       60 | 33.44%     | ok               |
|          50 | -17.59%  | 7.45%              | -27.89% |    -0.34 |       50 | 26.46%     | ok               |
|          35 | -31.94%  | 7.45%              | -45.84% |    -0.57 |       72 | 44.09%     | ok               |
|          25 | -35.86%  | 7.45%              | -51.35% |    -0.61 |       86 | 54.41%     | ok               |

## SLV Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 63.27%   | 54.06%             | -28.72% |     0.81 |       52 | 32.78%     | ok               |
|          45 | 60.36%   | 54.06%             | -31.33% |     0.78 |       61 | 34.61%     | ok               |
|          40 | 54.03%   | 54.06%             | -34.28% |     0.73 |       65 | 36.77%     | ok               |
|          20 | 52.80%   | 54.06%             | -36.45% |     0.69 |       72 | 48.59%     | ok               |
|          15 | 42.80%   | 54.06%             | -47.98% |     0.59 |       69 | 52.41%     | ok               |

## SMH Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 46.07%   | 110.33%            | -31.57% |     0.68 |       46 | 44.59%     | ok               |
|          20 | 43.40%   | 110.33%            | -29.64% |     0.65 |       47 | 45.59%     | ok               |
|          30 | 41.38%   | 110.33%            | -32.64% |     0.63 |       52 | 43.09%     | ok               |
|          45 | 25.39%   | 110.33%            | -32.18% |     0.49 |       52 | 34.11%     | ok               |
|          35 | 25.11%   | 110.33%            | -33.01% |     0.47 |       62 | 40.60%     | ok               |

## SNX-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 21.91%   | -82.44%            | -53.03% |     0.44 |       69 | 43.68%     | ok               |
|          35 | 19.92%   | -82.44%            | -41.29% |     0.42 |       50 | 27.97%     | ok               |
|          40 | 14.25%   | -82.44%            | -25.07% |     0.36 |       46 | 23.37%     | ok               |
|          30 | -3.83%   | -82.44%            | -50.74% |     0.16 |       58 | 34.29%     | ok               |
|          15 | -9.35%   | -82.44%            | -54.74% |     0.14 |       74 | 48.85%     | ok               |

## SOL-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 36.76%   | -68.37%            | -38.67% |     0.58 |       56 | 39.66%     | ok               |
|          35 | 16.42%   | -68.37%            | -44.32% |     0.39 |       70 | 46.17%     | ok               |
|          15 | 6.44%    | -68.37%            | -45.15% |     0.3  |       77 | 64.56%     | ok               |
|          45 | 4.49%    | -68.37%            | -42.66% |     0.24 |       54 | 32.38%     | ok               |
|          20 | -1.22%   | -68.37%            | -45.52% |     0.22 |       74 | 59.39%     | ok               |

## SOXX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 41.67%   | 109.33%            | -39.85% |     0.61 |       57 | 43.93%     | ok               |
|          30 | 37.73%   | 109.33%            | -40.34% |     0.58 |       59 | 41.76%     | ok               |
|          35 | 36.39%   | 109.33%            | -38.63% |     0.57 |       59 | 39.43%     | ok               |
|          20 | 31.40%   | 109.33%            | -38.67% |     0.51 |       63 | 44.59%     | ok               |
|          40 | 21.64%   | 109.33%            | -40.71% |     0.43 |       56 | 36.44%     | ok               |

## SPY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 4.26%    | 43.07%             | -14.25% |     0.2  |       66 | 49.42%     | ok               |
|          25 | 0.11%    | 43.07%             | -15.22% |     0.07 |       62 | 48.09%     | ok               |
|          15 | -1.63%   | 43.07%             | -16.80% |     0.02 |       73 | 52.41%     | ok               |
|          30 | -4.78%   | 43.07%             | -16.47% |    -0.11 |       65 | 45.59%     | ok               |
|          35 | -9.42%   | 43.07%             | -16.53% |    -0.29 |       67 | 42.10%     | ok               |

## SUSHI-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -32.55%  | -85.75%            | -35.73% |    -0.44 |       68 | 16.09%     | ok               |
|          15 | -61.61%  | -85.75%            | -77.80% |    -0.57 |       89 | 57.47%     | ok               |
|          35 | -54.38%  | -85.75%            | -68.51% |    -0.65 |       79 | 38.89%     | ok               |
|          40 | -51.85%  | -85.75%            | -60.00% |    -0.69 |       70 | 32.76%     | ok               |
|          45 | -50.30%  | -85.75%            | -57.29% |    -0.75 |       70 | 23.56%     | ok               |

## T Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 59.40%   | 29.24%             | -15.08% |     0.98 |       74 | 65.06%     | ok               |
|          20 | 56.98%   | 29.24%             | -18.13% |     0.98 |       68 | 60.40%     | ok               |
|          25 | 55.16%   | 29.24%             | -17.66% |     0.97 |       68 | 57.74%     | ok               |
|          30 | 51.01%   | 29.24%             | -17.01% |     0.93 |       66 | 55.07%     | ok               |
|          35 | 33.24%   | 29.24%             | -14.49% |     0.7  |       74 | 49.92%     | ok               |

## TGT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -2.74%   | 17.99%             | -27.74% |     0.07 |       84 | 47.59%     | ok               |
|          45 | -4.58%   | 17.99%             | -22.53% |    -0.02 |       46 | 31.45%     | ok               |
|          15 | -10.24%  | 17.99%             | -27.10% |    -0.07 |       70 | 52.58%     | ok               |
|          30 | -7.79%   | 17.99%             | -30.20% |    -0.07 |       60 | 39.77%     | ok               |
|          25 | -9.62%   | 17.99%             | -31.92% |    -0.1  |       68 | 42.76%     | ok               |

## TIA-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -14.19%  | -88.04%            | -66.82% |     0.2  |       88 | 59.20%     | ok               |
|          35 | -24.38%  | -88.04%            | -66.58% |    -0.04 |       70 | 36.02%     | ok               |
|          20 | -39.30%  | -88.04%            | -68.67% |    -0.09 |       86 | 52.49%     | ok               |
|          25 | -41.17%  | -88.04%            | -69.36% |    -0.14 |       84 | 46.93%     | ok               |
|          45 | -27.17%  | -88.04%            | -60.64% |    -0.18 |       56 | 22.61%     | ok               |

## TLT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -6.04%   | -19.36%            | -11.07% |    -0.6  |       34 | 18.30%     | ok               |
|          45 | -13.69%  | -19.36%            | -14.54% |    -1.26 |       48 | 23.13%     | ok               |
|          30 | -20.69%  | -19.36%            | -24.66% |    -1.35 |       76 | 38.27%     | ok               |
|          15 | -25.12%  | -19.36%            | -29.20% |    -1.52 |       69 | 46.59%     | ok               |
|          40 | -18.10%  | -19.36%            | -18.77% |    -1.53 |       56 | 27.79%     | ok               |

## TMO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 37.79%   | 21.78%             | -8.17%  |     0.87 |       54 | 34.28%     | ok               |
|          45 | 35.25%   | 21.78%             | -9.69%  |     0.8  |       52 | 38.60%     | ok               |
|          35 | 38.78%   | 21.78%             | -13.84% |     0.78 |       63 | 47.25%     | ok               |
|          20 | 38.90%   | 21.78%             | -22.89% |     0.73 |       72 | 59.07%     | ok               |
|          30 | 35.88%   | 21.78%             | -18.85% |     0.71 |       63 | 53.24%     | ok               |

## TMUS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -4.52%   | -7.48%             | -41.04% |     0.02 |       68 | 58.24%     | ok               |
|          30 | -5.30%   | -7.48%             | -33.05% |    -0.02 |       72 | 45.09%     | ok               |
|          20 | -9.15%   | -7.48%             | -39.79% |    -0.08 |       72 | 52.41%     | ok               |
|          25 | -10.77%  | -7.48%             | -39.29% |    -0.13 |       75 | 48.25%     | ok               |
|          50 | -7.10%   | -7.48%             | -32.38% |    -0.13 |       54 | 30.95%     | ok               |

## TRX-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 16.42%   | -10.05%            | -21.53% |     0.53 |       58 | 50.00%     | ok               |
|          35 | 15.97%   | -10.05%            | -20.38% |     0.52 |       58 | 47.13%     | ok               |
|          40 | 15.15%   | -10.05%            | -19.01% |     0.52 |       54 | 39.85%     | ok               |
|          20 | 14.45%   | -10.05%            | -24.64% |     0.45 |       57 | 57.28%     | ok               |
|          25 | 10.97%   | -10.05%            | -25.59% |     0.38 |       62 | 53.83%     | ok               |

## TSLA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 22.40%   | 97.87%             | -25.80% |     0.43 |       62 | 27.62%     | ok               |
|          40 | 5.02%    | 97.87%             | -39.30% |     0.24 |       61 | 32.45%     | ok               |
|          45 | -11.69%  | 97.87%             | -41.62% |     0.03 |       67 | 29.95%     | ok               |
|          35 | -26.91%  | 97.87%             | -47.46% |    -0.16 |       72 | 34.44%     | ok               |
|          30 | -36.42%  | 97.87%             | -50.63% |    -0.3  |       70 | 38.44%     | ok               |

## TXN Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 3.76%    | 62.09%             | -43.40% |     0.19 |       66 | 31.28%     | ok               |
|          35 | -5.70%   | 62.09%             | -40.07% |     0.05 |       80 | 43.93%     | ok               |
|          40 | -11.47%  | 62.09%             | -40.74% |    -0.05 |       74 | 41.43%     | ok               |
|          20 | -16.69%  | 62.09%             | -35.53% |    -0.08 |       75 | 54.24%     | ok               |
|          45 | -16.27%  | 62.09%             | -43.20% |    -0.15 |       80 | 35.61%     | ok               |

## UNH Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 24.26%   | -38.53%            | -25.54% |     0.46 |       72 | 46.59%     | ok               |
|          35 | 23.99%   | -38.53%            | -25.64% |     0.46 |       65 | 41.60%     | ok               |
|          50 | 18.49%   | -38.53%            | -34.19% |     0.4  |       52 | 27.95%     | ok               |
|          40 | 18.84%   | -38.53%            | -32.38% |     0.4  |       61 | 37.60%     | ok               |
|          15 | 18.38%   | -38.53%            | -26.07% |     0.39 |       80 | 61.73%     | ok               |

## UNI-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 95.14%   | -56.85%            | -22.21% |     0.96 |       52 | 25.29%     | ok               |
|          45 | 67.62%   | -56.85%            | -30.17% |     0.76 |       60 | 33.14%     | ok               |
|          40 | 37.76%   | -56.85%            | -43.84% |     0.56 |       68 | 40.04%     | ok               |
|          35 | 29.45%   | -56.85%            | -48.64% |     0.5  |       68 | 45.59%     | ok               |
|          25 | -5.82%   | -56.85%            | -62.04% |     0.24 |       84 | 55.36%     | ok               |

## UPS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -12.51%  | -8.64%             | -27.27% |    -0.13 |       79 | 50.92%     | ok               |
|          15 | -15.39%  | -8.64%             | -29.18% |    -0.18 |       81 | 54.41%     | ok               |
|          50 | -14.70%  | -8.64%             | -24.11% |    -0.26 |       46 | 24.46%     | ok               |
|          25 | -19.12%  | -8.64%             | -29.96% |    -0.29 |       72 | 47.42%     | ok               |
|          40 | -17.62%  | -8.64%             | -25.98% |    -0.29 |       62 | 33.78%     | ok               |

## USO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 9.56%    | 85.77%             | -38.55% |     0.28 |       73 | 37.77%     | ok               |
|          15 | 6.23%    | 85.77%             | -35.08% |     0.24 |       66 | 41.60%     | ok               |
|          45 | 6.71%    | 85.77%             | -32.66% |     0.24 |       46 | 23.79%     | ok               |
|          25 | 3.21%    | 85.77%             | -38.55% |     0.19 |       71 | 35.11%     | ok               |
|          30 | -4.28%   | 85.77%             | -38.50% |     0.08 |       66 | 32.28%     | ok               |

## VEA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 3.17%    | 39.68%             | -14.65% |     0.17 |       58 | 49.42%     | ok               |
|          20 | 0.02%    | 39.68%             | -14.86% |     0.05 |       61 | 46.59%     | ok               |
|          30 | -4.15%   | 39.68%             | -16.17% |    -0.13 |       64 | 40.60%     | ok               |
|          25 | -5.35%   | 39.68%             | -16.33% |    -0.17 |       65 | 44.76%     | ok               |
|          35 | -6.23%   | 39.68%             | -15.42% |    -0.22 |       52 | 38.10%     | ok               |

## VIXY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -70.70%  | -80.22%            | -63.65% |    -1.44 |       40 | 9.15%      | ok               |
|          45 | -75.79%  | -80.22%            | -71.44% |    -1.58 |       60 | 14.31%     | ok               |
|          40 | -80.99%  | -80.22%            | -77.58% |    -1.64 |       74 | 18.30%     | ok               |
|          35 | -85.31%  | -80.22%            | -82.68% |    -1.71 |       98 | 24.63%     | ok               |
|          15 | -95.02%  | -80.22%            | -94.12% |    -1.97 |      108 | 43.93%     | ok               |

## VNQ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -13.80%  | 10.58%             | -22.16% |    -0.55 |       70 | 41.10%     | ok               |
|          20 | -15.53%  | 10.58%             | -23.83% |    -0.61 |       72 | 44.43%     | ok               |
|          15 | -16.43%  | 10.58%             | -24.73% |    -0.64 |       67 | 45.76%     | ok               |
|          50 | -13.08%  | 10.58%             | -19.49% |    -0.66 |       42 | 20.80%     | ok               |
|          45 | -14.19%  | 10.58%             | -21.38% |    -0.7  |       54 | 23.63%     | ok               |

## VTI Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 3.92%    | 42.93%             | -13.96% |     0.19 |       65 | 50.08%     | ok               |
|          25 | -6.62%   | 42.93%             | -16.10% |    -0.16 |       59 | 48.09%     | ok               |
|          15 | -7.30%   | 42.93%             | -15.70% |    -0.17 |       70 | 52.58%     | ok               |
|          30 | -16.08%  | 42.93%             | -22.03% |    -0.55 |       71 | 45.76%     | ok               |
|          35 | -16.67%  | 42.93%             | -21.72% |    -0.62 |       70 | 42.10%     | ok               |

## VWO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -3.69%   | 25.37%             | -23.70% |    -0.05 |       66 | 46.09%     | ok               |
|          20 | -4.81%   | 25.37%             | -25.84% |    -0.08 |       65 | 44.59%     | ok               |
|          45 | -11.46%  | 25.37%             | -22.40% |    -0.36 |       56 | 31.95%     | ok               |
|          40 | -12.43%  | 25.37%             | -22.83% |    -0.4  |       66 | 34.61%     | ok               |
|          30 | -14.87%  | 25.37%             | -25.04% |    -0.46 |       78 | 40.43%     | ok               |

## VZ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 6.04%    | 28.87%             | -12.96% |     0.26 |       56 | 28.45%     | ok               |
|          25 | -9.59%   | 28.87%             | -26.32% |    -0.2  |       81 | 47.42%     | ok               |
|          20 | -13.13%  | 28.87%             | -35.02% |    -0.21 |       78 | 52.41%     | ok               |
|          35 | -11.23%  | 28.87%             | -26.97% |    -0.3  |       64 | 38.94%     | ok               |
|          45 | -10.94%  | 28.87%             | -26.23% |    -0.31 |       72 | 32.78%     | ok               |

## WFC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -11.25%  | 53.18%             | -20.08% |    -0.31 |       56 | 32.28%     | ok               |
|          35 | -16.94%  | 53.18%             | -29.09% |    -0.33 |       79 | 43.93%     | ok               |
|          20 | -22.32%  | 53.18%             | -33.55% |    -0.35 |       80 | 56.41%     | ok               |
|          30 | -24.85%  | 53.18%             | -32.56% |    -0.46 |       90 | 48.59%     | ok               |
|          25 | -26.37%  | 53.18%             | -37.31% |    -0.47 |       76 | 53.24%     | ok               |

## WIF-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 30.39%   | -89.77%            | -36.82% |     0.5  |       73 | 52.30%     | ok               |
|          25 | -0.80%   | -89.77%            | -44.74% |     0.27 |       67 | 47.89%     | ok               |
|          15 | -14.99%  | -89.77%            | -38.06% |     0.17 |       85 | 56.32%     | ok               |
|          30 | -17.20%  | -89.77%            | -46.77% |     0.11 |       66 | 44.83%     | ok               |
|          35 | -17.42%  | -89.77%            | -49.47% |     0.04 |       64 | 38.31%     | ok               |

## WMT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 34.80%   | 84.51%             | -12.87% |     1.03 |       36 | 33.61%     | ok               |
|          45 | 33.80%   | 84.51%             | -14.82% |     0.96 |       42 | 36.11%     | ok               |
|          35 | 31.75%   | 84.51%             | -18.90% |     0.86 |       60 | 43.59%     | ok               |
|          40 | 27.55%   | 84.51%             | -19.17% |     0.8  |       50 | 37.94%     | ok               |
|          15 | 10.71%   | 84.51%             | -26.82% |     0.32 |       80 | 58.24%     | ok               |

## XBI Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 5.37%    | 68.19%             | -16.08% |     0.22 |       50 | 31.28%     | ok               |
|          45 | 4.62%    | 68.19%             | -15.46% |     0.2  |       48 | 29.12%     | ok               |
|          35 | -4.37%   | 68.19%             | -17.66% |    -0.04 |       58 | 33.94%     | ok               |
|          30 | -5.47%   | 68.19%             | -17.66% |    -0.07 |       58 | 35.27%     | ok               |
|          25 | -6.91%   | 68.19%             | -24.31% |    -0.09 |       68 | 37.77%     | ok               |

## XLB Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -8.28%   | 12.98%             | -17.39% |    -0.24 |       56 | 29.95%     | ok               |
|          50 | -10.14%  | 12.98%             | -17.13% |    -0.34 |       46 | 25.12%     | ok               |
|          15 | -12.84%  | 12.98%             | -22.48% |    -0.36 |       67 | 45.09%     | ok               |
|          35 | -11.73%  | 12.98%             | -20.65% |    -0.36 |       58 | 33.11%     | ok               |
|          25 | -13.86%  | 12.98%             | -19.78% |    -0.42 |       63 | 39.93%     | ok               |

## XLC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 2.44%    | 43.40%             | -12.33% |     0.14 |       57 | 46.42%     | ok               |
|          50 | 1.81%    | 43.40%             | -12.48% |     0.13 |       62 | 34.61%     | ok               |
|          25 | 1.86%    | 43.40%             | -15.42% |     0.13 |       60 | 48.25%     | ok               |
|          20 | -0.70%   | 43.40%             | -15.26% |     0.04 |       65 | 50.25%     | ok               |
|          45 | -1.06%   | 43.40%             | -13.21% |     0.01 |       58 | 37.44%     | ok               |

## XLE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -0.76%   | 43.62%             | -25.98% |     0.06 |       58 | 38.60%     | ok               |
|          45 | -3.74%   | 43.62%             | -28.46% |    -0.02 |       62 | 41.26%     | ok               |
|          30 | -5.83%   | 43.62%             | -34.77% |    -0.06 |       76 | 48.92%     | ok               |
|          20 | -12.49%  | 43.62%             | -35.29% |    -0.21 |       84 | 54.41%     | ok               |
|          40 | -11.00%  | 43.62%             | -31.71% |    -0.22 |       64 | 43.59%     | ok               |

## XLF Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 0.07%    | 37.37%             | -19.58% |     0.07 |       76 | 56.91%     | ok               |
|          20 | -1.42%   | 37.37%             | -18.01% |     0.02 |       76 | 53.91%     | ok               |
|          25 | -9.87%   | 37.37%             | -23.22% |    -0.28 |       83 | 50.58%     | ok               |
|          30 | -10.14%  | 37.37%             | -23.61% |    -0.3  |       80 | 47.75%     | ok               |
|          50 | -17.82%  | 37.37%             | -24.49% |    -0.75 |       64 | 33.78%     | ok               |

## XLI Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 0.38%    | 40.68%             | -12.91% |     0.07 |       86 | 50.92%     | ok               |
|          20 | -7.08%   | 40.68%             | -15.82% |    -0.21 |       81 | 44.76%     | ok               |
|          40 | -6.21%   | 40.68%             | -16.04% |    -0.23 |       76 | 33.78%     | ok               |
|          45 | -6.24%   | 40.68%             | -18.10% |    -0.25 |       70 | 30.78%     | ok               |
|          35 | -9.54%   | 40.68%             | -17.92% |    -0.37 |       78 | 37.77%     | ok               |

## XLK Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 40.30%   | 69.34%             | -18.59% |     0.73 |       52 | 50.75%     | ok               |
|          25 | 37.31%   | 69.34%             | -15.09% |     0.73 |       50 | 45.59%     | ok               |
|          20 | 34.46%   | 69.34%             | -19.69% |     0.67 |       54 | 48.25%     | ok               |
|          30 | 27.98%   | 69.34%             | -19.09% |     0.6  |       48 | 43.76%     | ok               |
|          35 | 10.11%   | 69.34%             | -21.79% |     0.3  |       60 | 40.27%     | ok               |

## XLM-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -31.56%  | -74.11%            | -61.51% |    -0.17 |       70 | 61.30%     | ok               |
|          25 | -29.03%  | -74.11%            | -49.14% |    -0.19 |       69 | 52.68%     | ok               |
|          40 | -28.48%  | -74.11%            | -47.99% |    -0.26 |       62 | 34.29%     | ok               |
|          30 | -35.73%  | -74.11%            | -54.58% |    -0.32 |       75 | 49.43%     | ok               |
|          35 | -35.60%  | -74.11%            | -54.63% |    -0.35 |       66 | 43.68%     | ok               |

## XLP Threshold Sweep

|   threshold | return   | benchmark_return   | mdd    |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:-------|---------:|---------:|:-----------|:-----------------|
|          45 | 20.75%   | 14.56%             | -5.66% |     1.04 |       48 | 32.28%     | ok               |
|          40 | 18.87%   | 14.56%             | -7.32% |     0.94 |       64 | 35.44%     | ok               |
|          50 | 17.90%   | 14.56%             | -6.08% |     0.93 |       54 | 30.45%     | ok               |
|          30 | 17.31%   | 14.56%             | -8.04% |     0.82 |       61 | 41.26%     | ok               |
|          35 | 15.63%   | 14.56%             | -9.05% |     0.78 |       64 | 38.44%     | ok               |

## XLU Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 2.48%    | 20.92%             | -13.38% |     0.17 |       54 | 28.45%     | ok               |
|          45 | 1.36%    | 20.92%             | -14.33% |     0.11 |       58 | 29.62%     | ok               |
|          35 | -1.27%   | 20.92%             | -19.71% |    -0.02 |       68 | 36.61%     | ok               |
|          40 | -3.12%   | 20.92%             | -16.41% |    -0.12 |       72 | 32.61%     | ok               |
|          30 | -5.54%   | 20.92%             | -20.40% |    -0.2  |       73 | 40.10%     | ok               |

## XLV Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -20.30%  | 23.60%             | -22.93% |    -0.91 |       72 | 36.61%     | ok               |
|          25 | -21.67%  | 23.60%             | -24.26% |    -0.97 |       74 | 38.77%     | ok               |
|          15 | -23.67%  | 23.60%             | -25.91% |    -1.01 |       83 | 43.09%     | ok               |
|          45 | -20.91%  | 23.60%             | -23.90% |    -1.07 |       60 | 26.29%     | ok               |
|          50 | -20.92%  | 23.60%             | -24.33% |    -1.11 |       56 | 23.63%     | ok               |

## XLY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -8.23%   | 39.05%             | -19.88% |    -0.15 |       81 | 54.08%     | ok               |
|          30 | -11.04%  | 39.05%             | -23.49% |    -0.28 |       86 | 46.26%     | ok               |
|          20 | -12.60%  | 39.05%             | -23.29% |    -0.29 |       81 | 50.75%     | ok               |
|          50 | -8.74%   | 39.05%             | -12.94% |    -0.3  |       62 | 29.62%     | ok               |
|          35 | -13.63%  | 39.05%             | -25.33% |    -0.38 |       88 | 43.43%     | ok               |

## XOM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 9.81%    | 39.55%             | -19.90% |     0.32 |       59 | 38.27%     | ok               |
|          30 | 8.62%    | 39.55%             | -20.29% |     0.29 |       59 | 37.44%     | ok               |
|          50 | 3.48%    | 39.55%             | -21.35% |     0.17 |       40 | 29.28%     | ok               |
|          45 | -0.90%   | 39.55%             | -23.33% |     0.05 |       46 | 30.62%     | ok               |
|          40 | -2.36%   | 39.55%             | -21.45% |     0.01 |       56 | 33.94%     | ok               |

## XRP-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 4.97%    | -75.22%            | -34.08% |     0.25 |       78 | 44.25%     | ok               |
|          20 | -6.87%   | -75.22%            | -37.30% |     0.13 |       76 | 56.90%     | ok               |
|          15 | -11.32%  | -75.22%            | -38.27% |     0.08 |       79 | 61.69%     | ok               |
|          40 | -9.64%   | -75.22%            | -32.02% |     0.05 |       70 | 35.44%     | ok               |
|          30 | -14.35%  | -75.22%            | -34.26% |     0.01 |       71 | 50.00%     | ok               |

## YFI-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -41.64%  | -74.20%            | -60.13% |    -0.45 |       79 | 47.89%     | ok               |
|          15 | -50.26%  | -74.20%            | -65.30% |    -0.56 |       85 | 58.43%     | ok               |
|          20 | -50.28%  | -74.20%            | -67.63% |    -0.61 |       81 | 52.68%     | ok               |
|          40 | -41.00%  | -74.20%            | -44.53% |    -0.63 |       60 | 28.74%     | ok               |
|          30 | -47.50%  | -74.20%            | -55.52% |    -0.66 |       74 | 41.95%     | ok               |

## ZEC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 159.58%  | 1821.54%           | -41.34% |     1    |       38 | 22.99%     | ok               |
|          45 | 157.28%  | 1821.54%           | -39.84% |     0.97 |       42 | 26.44%     | ok               |
|          40 | 92.24%   | 1821.54%           | -54.22% |     0.76 |       48 | 29.31%     | ok               |
|          35 | 44.40%   | 1821.54%           | -58.17% |     0.57 |       52 | 31.03%     | ok               |
|          30 | 31.90%   | 1821.54%           | -60.82% |     0.52 |       54 | 33.72%     | ok               |
