# Market Tracker Backtest Report

_Generated: 2026-12-16T11:49:53+00:00_

## Data Sources

- Crypto: Kraken -> Coinbase -> CoinGecko OHLC -> CoinPaprika fallback chain.
- Stocks / ETFs / indices: Stooq -> Yahoo Finance fallback chain.
- Data rows are generated from real market APIs. Mock OHLCV rows are not generated.

## Data Freshness

- Rows: **92,728**
- Symbols: **161**
- Date range: **2024-07-25** to **2026-12-16**

## Latest Signals

| symbol     | date                |         close |   composite_score | signal   | data_source   |
|:-----------|:--------------------|--------------:|------------------:|:---------|:--------------|
| AMGN       | 2026-12-14 00:00:00 |   474.83      |         63.5833   | LONG     | Yahoo Finance |
| CMCSA      | 2026-12-14 00:00:00 |    26.11      |         70.8333   | LONG     | Yahoo Finance |
| CSCO       | 2026-12-14 00:00:00 |   119.01      |         59.75     | LONG     | Yahoo Finance |
| DIS        | 2026-12-14 00:00:00 |   132.21      |         61.9167   | LONG     | Yahoo Finance |
| DXY-INDEX  | 2026-12-16 00:00:00 |   106.334     |         83.0645   | LONG     | Yahoo Finance |
| IBM        | 2026-12-14 00:00:00 |   270.75      |         72.8333   | LONG     | Yahoo Finance |
| AAPL       | 2026-12-14 00:00:00 |   332.67      |        -17.75     | NEUTRAL  | Yahoo Finance |
| AAVE-USD   | 2026-12-16 00:00:00 |    86.46      |        -33.9167   | NEUTRAL  | Kraken API    |
| ABBV       | 2026-12-14 00:00:00 |   286.58      |          4.83333  | NEUTRAL  | Yahoo Finance |
| AGG        | 2026-12-14 00:00:00 |    96.42      |         30.0833   | NEUTRAL  | Yahoo Finance |
| ALGO-USD   | 2026-12-16 00:00:00 |     0.09393   |        -20.8333   | NEUTRAL  | Kraken API    |
| AMAT       | 2026-12-14 00:00:00 |   297.27      |        -53.6667   | NEUTRAL  | Yahoo Finance |
| AMD        | 2026-12-14 00:00:00 |   408.5       |        -63.0833   | NEUTRAL  | Yahoo Finance |
| AMZN       | 2026-12-14 00:00:00 |   253.28      |        -30.0833   | NEUTRAL  | Yahoo Finance |
| APT-USD    | 2026-12-16 00:00:00 |     0.3168    |        -28.3333   | NEUTRAL  | Kraken API    |
| ARB-USD    | 2026-12-16 00:00:00 |     0.0987    |        -37.5      | NEUTRAL  | Kraken API    |
| AVAX-USD   | 2026-12-16 00:00:00 |     5.634     |        -18.5      | NEUTRAL  | Kraken API    |
| AVGO       | 2026-12-14 00:00:00 |   348.12      |         24.8333   | NEUTRAL  | Yahoo Finance |
| BA         | 2026-12-14 00:00:00 |   151.17      |        -54.4167   | NEUTRAL  | Yahoo Finance |
| BND        | 2026-12-14 00:00:00 |    71.51      |         33.4167   | NEUTRAL  | Yahoo Finance |
| BONK-USD   | 2026-12-16 00:00:00 |     1.809e-06 |        -24        | NEUTRAL  | Kraken API    |
| CAT        | 2026-12-14 00:00:00 |   532.2       |        -44.1667   | NEUTRAL  | Yahoo Finance |
| CL         | 2026-12-14 00:00:00 |    95.89      |        -10.8333   | NEUTRAL  | Yahoo Finance |
| COMP-USD   | 2026-12-16 00:00:00 |    10.6       |        -57.3333   | NEUTRAL  | Kraken API    |
| COP        | 2026-12-14 00:00:00 |   125.27      |        -62.4167   | NEUTRAL  | Yahoo Finance |
| COST       | 2026-12-14 00:00:00 |  1036.56      |        -14.6667   | NEUTRAL  | Yahoo Finance |
| CVX        | 2026-12-14 00:00:00 |   196.88      |        -57.9167   | NEUTRAL  | Yahoo Finance |
| DE         | 2026-12-14 00:00:00 |   626.12      |        -17.5      | NEUTRAL  | Yahoo Finance |
| EEM        | 2026-12-14 00:00:00 |    56.46      |        -60        | NEUTRAL  | Yahoo Finance |
| EOG        | 2026-12-14 00:00:00 |   138.49      |        -69.5      | NEUTRAL  | Yahoo Finance |
| ETC-USD    | 2026-12-16 00:00:00 |     4.524     |        -50.25     | NEUTRAL  | Kraken API    |
| ETH-USD    | 2026-12-16 00:00:00 |  1375.17      |        -28.5      | NEUTRAL  | Kraken API    |
| EWJ        | 2026-12-14 00:00:00 |    86.36      |        -58        | NEUTRAL  | Yahoo Finance |
| GDX        | 2026-12-14 00:00:00 |    75.91      |        -21.25     | NEUTRAL  | Yahoo Finance |
| GDXJ       | 2026-12-14 00:00:00 |    91.45      |        -21.25     | NEUTRAL  | Yahoo Finance |
| GE         | 2026-12-14 00:00:00 |   338.4       |         53.4167   | NEUTRAL  | Yahoo Finance |
| GLD        | 2026-12-14 00:00:00 |   335.36      |        -28.75     | NEUTRAL  | Yahoo Finance |
| GOOGL      | 2026-12-14 00:00:00 |   266.59      |        -64.5      | NEUTRAL  | Yahoo Finance |
| GRT-USD    | 2026-12-16 00:00:00 |     0.01367   |        -24        | NEUTRAL  | Kraken API    |
| HBAR-USD   | 2026-12-16 00:00:00 |     0.04519   |        -15.6667   | NEUTRAL  | Kraken API    |
| HD         | 2026-12-14 00:00:00 |   339.63      |          4.66667  | NEUTRAL  | Yahoo Finance |
| HON        | 2026-12-14 00:00:00 |   224.17      |         18.5833   | NEUTRAL  | Yahoo Finance |
| IEF        | 2026-12-14 00:00:00 |    92.03      |         30.0833   | NEUTRAL  | Yahoo Finance |
| IEMG       | 2026-12-14 00:00:00 |    69.02      |        -46.6667   | NEUTRAL  | Yahoo Finance |
| INTC       | 2026-12-14 00:00:00 |    51.86      |        -53.6667   | NEUTRAL  | Yahoo Finance |
| INTU       | 2026-12-14 00:00:00 |   276.06      |         -3.08333  | NEUTRAL  | Yahoo Finance |
| ITA        | 2026-12-14 00:00:00 |    72.75      |         25.1667   | NEUTRAL  | Yahoo Finance |
| JNJ        | 2026-12-14 00:00:00 |   259.54      |        -18.8333   | NEUTRAL  | Yahoo Finance |
| KO         | 2026-12-14 00:00:00 |    93.43      |        -27        | NEUTRAL  | Yahoo Finance |
| LIN        | 2026-12-14 00:00:00 |   500.69      |        -41.25     | NEUTRAL  | Yahoo Finance |
| LLY        | 2026-12-14 00:00:00 |  1363.35      |         17.6667   | NEUTRAL  | Yahoo Finance |
| LRCX       | 2026-12-14 00:00:00 |   174.49      |        -53.6667   | NEUTRAL  | Yahoo Finance |
| LTC-USD    | 2026-12-16 00:00:00 |    41.31      |          4.25     | NEUTRAL  | Kraken API    |
| MCD        | 2026-12-14 00:00:00 |   287.52      |         34        | NEUTRAL  | Yahoo Finance |
| META       | 2026-12-14 00:00:00 |   659.14      |         62.4167   | NEUTRAL  | Yahoo Finance |
| MPC        | 2026-12-14 00:00:00 |   344.2       |        -10.75     | NEUTRAL  | Yahoo Finance |
| MRK        | 2026-12-14 00:00:00 |   138.99      |         -0.333333 | NEUTRAL  | Yahoo Finance |
| MU         | 2026-12-14 00:00:00 |   739.65      |        -14.75     | NEUTRAL  | Yahoo Finance |
| NEAR-USD   | 2026-12-16 00:00:00 |     2.229     |        -69.0833   | NEUTRAL  | Kraken API    |
| NEM        | 2026-12-14 00:00:00 |   103.45      |        -21.25     | NEUTRAL  | Yahoo Finance |
| NFLX       | 2026-12-14 00:00:00 |    59.41      |        -21.25     | NEUTRAL  | Yahoo Finance |
| NKE        | 2026-12-14 00:00:00 |    34.52      |        -23.6667   | NEUTRAL  | Yahoo Finance |
| NOW        | 2026-12-14 00:00:00 |    77.99      |        -23.5833   | NEUTRAL  | Yahoo Finance |
| OP-USD     | 2026-12-16 00:00:00 |     0.06176   |        -28        | NEUTRAL  | Kraken API    |
| PEP        | 2026-12-14 00:00:00 |   138.81      |        -20.3333   | NEUTRAL  | Yahoo Finance |
| PEPE-USD   | 2026-12-16 00:00:00 |     3.559e-06 |         -6.08333  | NEUTRAL  | Kraken API    |
| PFE        | 2026-12-14 00:00:00 |    27.96      |          7.08333  | NEUTRAL  | Yahoo Finance |
| PG         | 2026-12-14 00:00:00 |   172.72      |         39.3333   | NEUTRAL  | Yahoo Finance |
| PM         | 2026-12-14 00:00:00 |   181.98      |        -22.8333   | NEUTRAL  | Yahoo Finance |
| QCOM       | 2026-12-14 00:00:00 |   148.35      |        -71.5      | NEUTRAL  | Yahoo Finance |
| QQQ        | 2026-12-14 00:00:00 |   631.8       |        -46.6667   | NEUTRAL  | Yahoo Finance |
| RTX        | 2026-12-14 00:00:00 |   205.13      |         52.5833   | NEUTRAL  | Yahoo Finance |
| SBUX       | 2026-12-14 00:00:00 |   104.43      |        -28.8333   | NEUTRAL  | Yahoo Finance |
| SCHW       | 2026-12-14 00:00:00 |    91.04      |        -60.8333   | NEUTRAL  | Yahoo Finance |
| SHIB-USD   | 2026-12-16 00:00:00 |     3.118e-06 |        -26        | NEUTRAL  | Kraken API    |
| SHY        | 2026-12-14 00:00:00 |    81.45      |         -1.75     | NEUTRAL  | Yahoo Finance |
| SKY-USD    | 2026-12-16 00:00:00 |     0.04225   |        -49.9167   | NEUTRAL  | Kraken API    |
| SMH        | 2026-12-14 00:00:00 |   414.88      |        -53.6667   | NEUTRAL  | Yahoo Finance |
| SOXX       | 2026-12-14 00:00:00 |   129.36      |        -50.3333   | NEUTRAL  | Yahoo Finance |
| SUSHI-USD  | 2026-12-16 00:00:00 |     0.1246    |        -28        | NEUTRAL  | Kraken API    |
| T          | 2026-12-14 00:00:00 |    22.55      |        -51.1667   | NEUTRAL  | Yahoo Finance |
| TGT        | 2026-12-14 00:00:00 |   162.87      |         -1.58333  | NEUTRAL  | Yahoo Finance |
| TIA-USD    | 2026-12-16 00:00:00 |     0.2313    |        -40.3333   | NEUTRAL  | Kraken API    |
| TLT        | 2026-12-14 00:00:00 |    82.34      |         30.0833   | NEUTRAL  | Yahoo Finance |
| TMO        | 2026-12-14 00:00:00 |   672.39      |        -17.8333   | NEUTRAL  | Yahoo Finance |
| TMUS       | 2026-12-14 00:00:00 |   157.69      |        -64.5      | NEUTRAL  | Yahoo Finance |
| TRX-USD    | 2026-12-16 00:00:00 |     0.28107   |        -11        | NEUTRAL  | Kraken API    |
| TSLA       | 2026-12-14 00:00:00 |   362.57      |        -66.75     | NEUTRAL  | Yahoo Finance |
| UNH        | 2026-12-14 00:00:00 |   339.82      |        -12.3333   | NEUTRAL  | Yahoo Finance |
| UPS        | 2026-12-14 00:00:00 |   108.59      |         10.0833   | NEUTRAL  | Yahoo Finance |
| VIXY       | 2026-12-14 00:00:00 |    21.83      |         13.1667   | NEUTRAL  | Yahoo Finance |
| VNQ        | 2026-12-14 00:00:00 |    94.82      |         24.75     | NEUTRAL  | Yahoo Finance |
| VWO        | 2026-12-14 00:00:00 |    52.43      |        -61.3333   | NEUTRAL  | Yahoo Finance |
| VZ         | 2026-12-14 00:00:00 |    48.54      |         52.6667   | NEUTRAL  | Yahoo Finance |
| WMT        | 2026-12-14 00:00:00 |   122.6       |        -34.6667   | NEUTRAL  | Yahoo Finance |
| XBI        | 2026-12-14 00:00:00 |   155.89      |         18.8333   | NEUTRAL  | Yahoo Finance |
| XLB        | 2026-12-14 00:00:00 |    49.1       |        -60        | NEUTRAL  | Yahoo Finance |
| XLC        | 2026-12-14 00:00:00 |   108.85      |         26.4167   | NEUTRAL  | Yahoo Finance |
| XLE        | 2026-12-14 00:00:00 |    58.28      |        -60        | NEUTRAL  | Yahoo Finance |
| XLI        | 2026-12-14 00:00:00 |   162.15      |        -49        | NEUTRAL  | Yahoo Finance |
| XLK        | 2026-12-14 00:00:00 |   153.19      |        -48.3333   | NEUTRAL  | Yahoo Finance |
| XLM-USD    | 2026-12-16 00:00:00 |     0.115396  |        -28        | NEUTRAL  | Kraken API    |
| XLP        | 2026-12-14 00:00:00 |    89.05      |         -8.83333  | NEUTRAL  | Yahoo Finance |
| XLU        | 2026-12-14 00:00:00 |    42.15      |        -62.5      | NEUTRAL  | Yahoo Finance |
| XLV        | 2026-12-14 00:00:00 |   178.4       |        -14.5      | NEUTRAL  | Yahoo Finance |
| XLY        | 2026-12-14 00:00:00 |   115.43      |        -29.5      | NEUTRAL  | Yahoo Finance |
| XOM        | 2026-12-14 00:00:00 |   151.23      |        -60        | NEUTRAL  | Yahoo Finance |
| XRP-USD    | 2026-12-16 00:00:00 |     0.73707   |        -38.3333   | NEUTRAL  | Kraken API    |
| YFI-USD    | 2026-12-16 00:00:00 |  1313         |        -20.6667   | NEUTRAL  | Kraken API    |
| ZEC-USD    | 2026-12-16 00:00:00 |   616.32      |        -65.25     | NEUTRAL  | Kraken API    |
| ADA-USD    | 2026-12-16 00:00:00 |     0.120363  |        -36.3333   | SHORT    | Kraken API    |
| ADBE       | 2026-12-14 00:00:00 |   204.93      |        -39.25     | SHORT    | Yahoo Finance |
| ARKK       | 2026-12-14 00:00:00 |    69.12      |        -34.6667   | SHORT    | Yahoo Finance |
| ATOM-USD   | 2026-12-16 00:00:00 |     0.9103    |        -53.8333   | SHORT    | Kraken API    |
| BAC        | 2026-12-14 00:00:00 |    44.26      |        -57.0833   | SHORT    | Yahoo Finance |
| BCH-USD    | 2026-12-16 00:00:00 |   179.49      |        -39        | SHORT    | Kraken API    |
| BITO       | 2026-12-14 00:00:00 |    12.3       |        -49.6667   | SHORT    | Yahoo Finance |
| BLK        | 2026-12-14 00:00:00 |  1072.26      |        -44.3333   | SHORT    | Yahoo Finance |
| BTC-USD    | 2026-12-16 00:00:00 | 43965.6       |        -42.3333   | SHORT    | Kraken API    |
| C          | 2026-12-14 00:00:00 |   106.32      |        -61.5833   | SHORT    | Yahoo Finance |
| CRM        | 2026-12-14 00:00:00 |   164.5       |        -34.25     | SHORT    | Yahoo Finance |
| CRV-USD    | 2026-12-16 00:00:00 |     0.1217    |        -31.3333   | SHORT    | Kraken API    |
| DASH-USD   | 2026-12-16 00:00:00 |    26.575     |        -44        | SHORT    | Kraken API    |
| DBC        | 2026-12-14 00:00:00 |    28.5       |        -35.1667   | SHORT    | Yahoo Finance |
| DIA        | 2026-12-14 00:00:00 |   485.31      |        -50.0833   | SHORT    | Yahoo Finance |
| DOGE-USD   | 2026-12-16 00:00:00 |     0.0437374 |        -57.3333   | SHORT    | Kraken API    |
| DOT-USD    | 2026-12-16 00:00:00 |     0.5428    |        -31.5833   | SHORT    | Kraken API    |
| EFA        | 2026-12-14 00:00:00 |    97.53      |        -46.75     | SHORT    | Yahoo Finance |
| FCX        | 2026-12-14 00:00:00 |    48.78      |        -35.4167   | SHORT    | Yahoo Finance |
| FET-USD    | 2026-12-16 00:00:00 |     0.0812    |        -57.3333   | SHORT    | Kraken API    |
| FIL-USD    | 2026-12-16 00:00:00 |     0.3847    |        -31.3333   | SHORT    | Kraken API    |
| FXI        | 2026-12-14 00:00:00 |    31.06      |        -33.4167   | SHORT    | Yahoo Finance |
| GS         | 2026-12-14 00:00:00 |   778.32      |        -52.0833   | SHORT    | Yahoo Finance |
| HYG        | 2026-12-14 00:00:00 |    76.1       |        -38.5833   | SHORT    | Yahoo Finance |
| IBIT       | 2026-12-14 00:00:00 |    26.3       |        -44.5833   | SHORT    | Yahoo Finance |
| ICP-USD    | 2026-12-16 00:00:00 |     1.382     |        -57.3333   | SHORT    | Kraken API    |
| INJ-USD    | 2026-12-16 00:00:00 |     4.794     |        -47        | SHORT    | Kraken API    |
| IWM        | 2026-12-14 00:00:00 |   260.92      |        -37.75     | SHORT    | Yahoo Finance |
| JPM        | 2026-12-14 00:00:00 |   294.09      |        -49.8333   | SHORT    | Yahoo Finance |
| LDO-USD    | 2026-12-16 00:00:00 |     0.1846    |        -31.3333   | SHORT    | Kraken API    |
| LINK-USD   | 2026-12-16 00:00:00 |     6.96826   |        -55.3333   | SHORT    | Kraken API    |
| MS         | 2026-12-14 00:00:00 |   160.43      |        -61.5833   | SHORT    | Yahoo Finance |
| MSFT       | 2026-12-14 00:00:00 |   428.19      |        -46.4167   | SHORT    | Yahoo Finance |
| NVDA       | 2026-12-14 00:00:00 |   123.62      |        -61.0833   | SHORT    | Yahoo Finance |
| ORCL       | 2026-12-14 00:00:00 |    98.6       |        -57        | SHORT    | Yahoo Finance |
| OXY        | 2026-12-14 00:00:00 |    49.13      |        -50.4167   | SHORT    | Yahoo Finance |
| POL-USD    | 2026-12-16 00:00:00 |     0.05785   |        -48        | SHORT    | Kraken API    |
| RENDER-USD | 2026-12-16 00:00:00 |     0.969     |        -57.3333   | SHORT    | Kraken API    |
| SLB        | 2026-12-14 00:00:00 |    42.68      |        -53.25     | SHORT    | Yahoo Finance |
| SLV        | 2026-12-14 00:00:00 |    37.75      |        -35.4167   | SHORT    | Yahoo Finance |
| SNX-USD    | 2026-12-16 00:00:00 |     0.1086    |        -40.25     | SHORT    | Kraken API    |
| SOL-USD    | 2026-12-16 00:00:00 |    55.5       |        -40.3333   | SHORT    | Kraken API    |
| SPY        | 2026-12-14 00:00:00 |   697.43      |        -48        | SHORT    | Yahoo Finance |
| TXN        | 2026-12-14 00:00:00 |   261.85      |        -54.8333   | SHORT    | Yahoo Finance |
| UNI-USD    | 2026-12-16 00:00:00 |     3.8194    |        -33.3333   | SHORT    | Kraken API    |
| USO        | 2026-12-14 00:00:00 |   129.57      |        -42.5      | SHORT    | Yahoo Finance |
| VEA        | 2026-12-14 00:00:00 |    65.19      |        -46.75     | SHORT    | Yahoo Finance |
| VTI        | 2026-12-14 00:00:00 |   344.55      |        -48        | SHORT    | Yahoo Finance |
| WFC        | 2026-12-14 00:00:00 |    73.94      |        -49.8333   | SHORT    | Yahoo Finance |
| WIF-USD    | 2026-12-16 00:00:00 |     0.1034    |        -44.5833   | SHORT    | Kraken API    |
| XLF        | 2026-12-14 00:00:00 |    53.66      |        -30        | SHORT    | Yahoo Finance |

## Edge Summary

- Symbols with trades: **161** of 161
- Beat buy-and-hold: **38.51%** of traded symbols
- Positive return: **36.65%** of traded symbols
- Median strategy return: **-5.95%** (benchmark **11.33%**)
- Median excess vs benchmark: **-16.70%**
- Median Sharpe: **-0.00**
- Median exposure: **44.83%**

> Edge is real only if both _beat buy-and-hold_ and _median excess_ are convincingly positive across many symbols. Treat a single high-return symbol as noise.

## Portfolio Backtest

Actual capital-allocation books (not per-symbol averages). Benchmarks: `equal_weight_buyhold` (whole tracked universe), `spy_buyhold` (100% SPY), and `sixty_forty` (60% SPY / 40% AGG). `high_conf_voltarget` inverse-vol-weights the HIGH-confidence book; `conviction_long_short` is market-neutral. Judge on **Sharpe** and **max_drawdown** out-of-sample, not raw return: a fully-invested long book wins on return in a bull market but carries all the risk.

| strategy              | scope         | ann_return   | ann_vol   |   sharpe | max_drawdown   | total_return   |   avg_gross_exposure |
|:----------------------|:--------------|:-------------|:----------|---------:|:---------------|:---------------|---------------------:|
| equal_weight_buyhold  | full          | -0.71%       | 28.07%    |    -0.03 | -39.53%        | -13.16%        |                 1    |
| equal_weight_buyhold  | out_of_sample | 6.86%        | 26.20%    |     0.26 | -25.61%        | 3.72%          |                 1    |
| all_signals_ew        | full          | -11.16%      | 24.24%    |    -0.46 | -51.88%        | -34.82%        |                 1    |
| all_signals_ew        | out_of_sample | -1.61%       | 23.04%    |    -0.07 | -22.67%        | -4.43%         |                 1    |
| high_conf_ew          | full          | -8.15%       | 30.02%    |    -0.27 | -44.08%        | -31.82%        |                 0.9  |
| high_conf_ew          | out_of_sample | -5.78%       | 26.60%    |    -0.22 | -29.31%        | -9.44%         |                 0.9  |
| high_conf_voltarget   | full          | -10.72%      | 26.55%    |    -0.4  | -39.33%        | -35.02%        |                 0.9  |
| high_conf_voltarget   | out_of_sample | -10.86%      | 21.54%    |    -0.5  | -27.64%        | -13.11%        |                 0.9  |
| conviction_long_short | full          | -17.64%      | 22.29%    |    -0.79 | -52.64%        | -45.75%        |                 0.96 |
| conviction_long_short | out_of_sample | -10.44%      | 18.72%    |    -0.56 | -21.06%        | -12.17%        |                 0.96 |
| spy_buyhold           | full          | -0.12%       | 14.24%    |    -0.01 | -19.00%        | -3.36%         |                 0.79 |
| spy_buyhold           | out_of_sample | -6.29%       | 11.63%    |    -0.54 | -18.34%        | -7.15%         |                 0.79 |
| sixty_forty           | full          | -0.55%       | 8.87%     |    -0.06 | -13.20%        | -2.81%         |                 0.79 |
| sixty_forty           | out_of_sample | -4.72%       | 7.39%     |    -0.64 | -12.12%        | -5.17%         |                 0.79 |

## Walk-Forward Robustness

Each book measured across contiguous time folds (each a different regime). A book has durable edge only if `mean_sharpe` is positive, `min_sharpe` isn't deeply negative, and `pct_positive_folds` is high — a single great fold doesn't count. `fold_sharpes` lists each fold oldest-to-newest.

| strategy              |   n_folds |   mean_sharpe |   median_sharpe |   min_sharpe | pct_positive_folds   | mean_return   | fold_sharpes                 |
|:----------------------|----------:|--------------:|----------------:|-------------:|:---------------------|:--------------|:-----------------------------|
| equal_weight_buyhold  |         5 |          0.17 |            0.22 |        -0.94 | 60.00%               | -2.05%        | 1.06;0.55;-0.94;0.22;-0.03   |
| all_signals_ew        |         5 |         -0.68 |           -0.75 |        -1.62 | 20.00%               | -7.60%        | -1.59;-1.62;-0.05;-0.75;0.64 |
| high_conf_ew          |         5 |         -0.34 |           -0.29 |        -1.81 | 40.00%               | -6.27%        | 0.15;-1.81;0.70;-0.46;-0.29  |
| high_conf_voltarget   |         5 |         -0.52 |           -0.57 |        -2.23 | 40.00%               | -7.21%        | 0.36;-2.23;0.67;-0.57;-0.84  |
| conviction_long_short |         5 |         -0.95 |           -1.08 |        -2.23 | 40.00%               | -10.77%       | -2.23;-1.08;0.10;-2.10;0.58  |
| spy_buyhold           |         5 |         -0.25 |            0.05 |        -1.93 | 60.00%               | -0.32%        | 1.00;0.75;-1.12;0.05;-1.93   |
| sixty_forty           |         5 |         -0.33 |           -0.29 |        -2.07 | 40.00%               | -0.41%        | 0.99;0.79;-1.09;-0.29;-2.07  |

## Strategy Comparison

Each decision rule backtested over the same data. `out_of_sample` is the most recent ~35% of each symbol's history (unseen tail). A rule has real edge only if `median_excess` and `beat_benchmark_pct` stay positive out-of-sample, not just full-sample.

| strategy        | scope         |   symbols | beat_benchmark_pct   | positive_pct   | median_return   | median_benchmark   | median_excess   |   median_sharpe |   total_trades |
|:----------------|:--------------|----------:|:---------------------|:---------------|:----------------|:-------------------|:----------------|----------------:|---------------:|
| trend           | full          |       161 | 38.51%               | 36.65%         | -5.95%          | 11.33%             | -16.70%         |           -0    |          11452 |
| trend           | out_of_sample |       161 | 60.25%               | 42.86%         | -1.75%          | -7.62%             | 3.85%           |            0.01 |           3953 |
| mean_reversion  | full          |       158 | 44.94%               | 51.90%         | 0.22%           | 10.89%             | -10.32%         |            0.06 |           1248 |
| mean_reversion  | out_of_sample |       129 | 67.44%               | 58.14%         | 0.34%           | -7.98%             | 8.65%           |            0.54 |            436 |
| regime_adaptive | full          |       161 | 39.13%               | 37.27%         | -6.04%          | 11.33%             | -15.98%         |            0    |          11707 |
| regime_adaptive | out_of_sample |       161 | 59.63%               | 42.24%         | -1.51%          | -7.62%             | 3.85%           |           -0    |           4062 |

## Signal Calibration

Realized forward return in the signal's direction, grouped by confidence. HIGH should outrank LOW for the confidence score to be meaningful.

| confidence_level   |   horizon |     n | mean_return   | median_return   | win_rate   |
|:-------------------|----------:|------:|:--------------|:----------------|:-----------|
| HIGH               |         5 |  7478 | 0.15%         | 0.06%           | 51.08%     |
| MEDIUM             |         5 | 29873 | 0.15%         | 0.09%           | 51.09%     |
| LOW                |         5 |  3748 | -0.10%        | -0.15%          | 48.69%     |
| ALL                |         5 | 41099 | 0.13%         | 0.07%           | 50.87%     |
| HIGH               |        10 |  7457 | 0.53%         | 0.13%           | 51.56%     |
| MEDIUM             |        10 | 29672 | 0.43%         | 0.17%           | 51.43%     |
| LOW                |        10 |  3703 | -0.17%        | -0.13%          | 48.80%     |
| ALL                |        10 | 40832 | 0.40%         | 0.13%           | 51.22%     |
| HIGH               |        20 |  7376 | 1.26%         | 0.30%           | 52.39%     |
| MEDIUM             |        20 | 29155 | 1.48%         | 0.77%           | 54.39%     |
| LOW                |        20 |  3628 | 0.30%         | -0.14%          | 49.20%     |
| ALL                |        20 | 40159 | 1.34%         | 0.62%           | 53.55%     |

## Backtest Summary

### Data Quality / Signal Availability

- **ok**: 161 symbols

| symbol     |   trades | return   | benchmark_return   | mdd     |   sharpe | exposure   | skipped_reason   |
|:-----------|---------:|:---------|:-------------------|:--------|---------:|:-----------|:-----------------|
| AAPL       |       65 | -9.71%   | 52.96%             | -20.65% |    -0.11 | 44.83%     | ok               |
| AAVE-USD   |       75 | -50.45%  | -71.75%            | -68.39% |    -0.43 | 43.87%     | ok               |
| ABBV       |       64 | -14.99%  | 57.31%             | -30.52% |    -0.27 | 49.00%     | ok               |
| ADA-USD    |       76 | -16.56%  | -83.67%            | -52.70% |     0.03 | 49.23%     | ok               |
| ADBE       |       72 | 5.39%    | -61.49%            | -31.20% |     0.22 | 53.17%     | ok               |
| AGG        |       63 | -6.99%   | -1.58%             | -10.20% |    -1.06 | 35.00%     | ok               |
| ALGO-USD   |       78 | -16.97%  | -64.44%            | -42.57% |     0.06 | 41.95%     | ok               |
| AMAT       |       71 | -29.86%  | 46.93%             | -51.11% |    -0.16 | 50.33%     | ok               |
| AMD        |       52 | 35.11%   | 195.33%            | -38.64% |     0.52 | 35.67%     | ok               |
| AMGN       |       69 | -15.71%  | 42.04%             | -34.19% |    -0.27 | 51.50%     | ok               |
| AMZN       |       83 | -56.93%  | 40.83%             | -58.61% |    -1.66 | 38.33%     | ok               |
| APT-USD    |       72 | 12.32%   | -93.59%            | -56.73% |     0.37 | 44.06%     | ok               |
| ARB-USD    |       79 | -7.31%   | -75.96%            | -47.90% |     0.22 | 44.64%     | ok               |
| ARKK       |       84 | -28.02%  | 52.95%             | -36.17% |    -0.38 | 44.33%     | ok               |
| ATOM-USD   |       86 | -61.77%  | -80.57%            | -69.94% |    -0.96 | 48.08%     | ok               |
| AVAX-USD   |       66 | -40.24%  | -73.44%            | -51.10% |    -0.4  | 40.80%     | ok               |
| AVGO       |       66 | -13.26%  | 133.23%            | -44.82% |     0    | 38.00%     | ok               |
| BA         |       57 | 30.96%   | -18.00%            | -24.47% |     0.57 | 53.67%     | ok               |
| BAC        |       84 | 5.95%    | 6.19%              | -18.52% |     0.23 | 49.50%     | ok               |
| BCH-USD    |       84 | -20.98%  | -64.68%            | -54.04% |    -0.03 | 47.51%     | ok               |
| BITO       |       78 | 27.96%   | -72.75%            | -37.35% |     0.47 | 42.50%     | ok               |
| BLK        |       81 | -12.80%  | 28.18%             | -26.90% |    -0.28 | 45.00%     | ok               |
| BND        |       72 | -8.14%   | -1.57%             | -11.27% |    -1.23 | 35.67%     | ok               |
| BONK-USD   |       72 | 2.97%    | -93.13%            | -45.22% |     0.28 | 44.25%     | ok               |
| BTC-USD    |       77 | 10.43%   | -63.09%            | -25.52% |     0.31 | 55.94%     | ok               |
| C          |       81 | -29.80%  | 65.17%             | -36.41% |    -0.61 | 46.33%     | ok               |
| CAT        |       72 | 37.87%   | 54.57%             | -19.26% |     0.62 | 51.67%     | ok               |
| CL         |       58 | 7.22%    | -0.62%             | -14.32% |     0.28 | 39.17%     | ok               |
| CMCSA      |       86 | -38.13%  | -27.15%            | -45.88% |    -0.91 | 46.50%     | ok               |
| COMP-USD   |       93 | -19.16%  | -77.27%            | -52.17% |     0.04 | 48.08%     | ok               |
| COP        |       68 | -12.79%  | 12.83%             | -37.53% |    -0.13 | 44.50%     | ok               |
| COST       |       58 | 2.67%    | 27.04%             | -31.32% |     0.15 | 42.83%     | ok               |
| CRM        |       67 | -6.46%   | -35.87%            | -34.87% |     0.04 | 48.50%     | ok               |
| CRV-USD    |       66 | 174.69%  | -81.41%            | -39.04% |     1.2  | 38.31%     | ok               |
| CSCO       |       65 | 1.00%    | 151.93%            | -32.54% |     0.14 | 52.17%     | ok               |
| CVX        |       73 | -15.48%  | 24.97%             | -26.75% |    -0.33 | 44.67%     | ok               |
| DASH-USD   |       59 | -3.00%   | 19.01%             | -64.43% |     0.37 | 31.42%     | ok               |
| DBC        |       68 | -5.97%   | 26.84%             | -24.10% |    -0.13 | 37.50%     | ok               |
| DE         |       76 | -11.97%  | 64.04%             | -23.32% |    -0.16 | 43.17%     | ok               |
| DIA        |       76 | -11.77%  | 21.48%             | -16.67% |    -0.64 | 40.50%     | ok               |
| DIS        |       60 | 8.09%    | 48.20%             | -28.37% |     0.27 | 49.00%     | ok               |
| DOGE-USD   |       71 | -25.82%  | -77.97%            | -61.98% |    -0.1  | 47.51%     | ok               |
| DOT-USD    |       84 | -53.89%  | -86.37%            | -63.18% |    -0.52 | 44.06%     | ok               |
| DXY-INDEX  |       40 | 1.98%    | -0.67%             | -5.13%  |     0.34 | 34.49%     | ok               |
| EEM        |       68 | -5.92%   | 34.65%             | -23.19% |    -0.08 | 41.67%     | ok               |
| EFA        |       66 | -10.56%  | 24.38%             | -13.66% |    -0.44 | 37.50%     | ok               |
| EOG        |       74 | -30.49%  | 9.01%              | -44.65% |    -0.65 | 42.50%     | ok               |
| ETC-USD    |       56 | 8.93%    | -75.51%            | -45.54% |     0.29 | 37.93%     | ok               |
| ETH-USD    |       65 | 92.15%   | -53.75%            | -30.11% |     0.99 | 49.04%     | ok               |
| EWJ        |       68 | -26.86%  | 27.41%             | -27.65% |    -0.9  | 37.50%     | ok               |
| FCX        |       69 | -21.06%  | 9.54%              | -46.21% |    -0.13 | 48.33%     | ok               |
| FET-USD    |       83 | -31.68%  | -88.93%            | -66.52% |    -0.05 | 47.70%     | ok               |
| FIL-USD    |       65 | 2.95%    | -84.97%            | -59.76% |     0.26 | 40.23%     | ok               |
| FXI        |       48 | -1.71%   | 22.33%             | -23.91% |     0.04 | 33.17%     | ok               |
| GDX        |       66 | -1.75%   | 109.75%            | -34.29% |     0.11 | 43.83%     | ok               |
| GDXJ       |       70 | -26.20%  | 108.31%            | -37.37% |    -0.25 | 43.33%     | ok               |
| GE         |       89 | -22.74%  | 105.50%            | -33.43% |    -0.34 | 50.83%     | ok               |
| GLD        |       52 | 9.55%    | 53.60%             | -19.12% |     0.31 | 46.17%     | ok               |
| GOOGL      |       55 | 66.56%   | 59.37%             | -15.14% |     1.04 | 48.83%     | ok               |
| GRT-USD    |       73 | 91.62%   | -86.26%            | -34.68% |     0.89 | 45.98%     | ok               |
| GS         |       68 | 18.55%   | 58.29%             | -13.34% |     0.47 | 47.83%     | ok               |
| HBAR-USD   |       46 | -42.29%  | -56.18%            | -56.47% |    -0.63 | 40.49%     | ok               |
| HD         |       65 | 12.23%   | -3.87%             | -17.15% |     0.37 | 45.17%     | ok               |
| HON        |       85 | -28.23%  | 12.02%             | -33.51% |    -0.72 | 51.50%     | ok               |
| HYG        |       89 | -7.10%   | -2.49%             | -10.45% |    -0.8  | 39.50%     | ok               |
| IBIT       |       46 | 101.15%  | -30.81%            | -18.95% |     1.17 | 38.13%     | ok               |
| IBM        |       77 | -28.07%  | 41.03%             | -51.45% |    -0.33 | 50.00%     | ok               |
| ICP-USD    |       68 | 16.08%   | -74.69%            | -46.03% |     0.4  | 39.66%     | ok               |
| IEF        |       78 | -10.67%  | -2.68%             | -12.54% |    -1.4  | 35.67%     | ok               |
| IEMG       |       66 | -4.54%   | 30.99%             | -25.45% |    -0.05 | 42.00%     | ok               |
| INJ-USD    |       56 | -4.77%   | -61.38%            | -64.25% |     0.21 | 40.04%     | ok               |
| INTC       |       72 | 54.79%   | 66.75%             | -60.60% |     0.61 | 50.17%     | ok               |
| INTU       |       73 | -10.01%  | -55.92%            | -33.55% |    -0.02 | 47.00%     | ok               |
| ITA        |       72 | 0.42%    | 56.43%             | -22.33% |     0.09 | 46.83%     | ok               |
| IWM        |       58 | 13.28%   | 18.29%             | -8.62%  |     0.53 | 33.33%     | ok               |
| JNJ        |       62 | 5.64%    | 62.58%             | -17.51% |     0.25 | 47.33%     | ok               |
| JPM        |       81 | -24.64%  | 40.94%             | -32.85% |    -0.69 | 44.83%     | ok               |
| KO         |       54 | 22.63%   | 41.41%             | -8.64%  |     0.78 | 40.33%     | ok               |
| LDO-USD    |       70 | 145.16%  | -78.02%            | -47.94% |     1.06 | 50.96%     | ok               |
| LIN        |       72 | -5.95%   | 13.01%             | -20.61% |    -0.14 | 42.00%     | ok               |
| LINK-USD   |       74 | 14.95%   | -55.47%            | -35.01% |     0.37 | 44.64%     | ok               |
| LLY        |       80 | -35.35%  | 66.02%             | -52.47% |    -0.56 | 48.17%     | ok               |
| LRCX       |       82 | -11.25%  | 97.36%             | -54.32% |     0.1  | 45.67%     | ok               |
| LTC-USD    |       65 | 33.82%   | -56.37%            | -30.78% |     0.56 | 50.19%     | ok               |
| MCD        |       75 | 6.29%    | 14.34%             | -21.77% |     0.27 | 42.17%     | ok               |
| META       |       74 | -36.98%  | 45.37%             | -44.69% |    -0.6  | 48.83%     | ok               |
| MPC        |       70 | 11.57%   | 100.70%            | -33.74% |     0.31 | 53.50%     | ok               |
| MRK        |       67 | -25.76%  | 10.44%             | -35.95% |    -0.51 | 44.00%     | ok               |
| MS         |       73 | -0.94%   | 54.92%             | -27.79% |     0.07 | 47.50%     | ok               |
| MSFT       |       83 | -24.06%  | 2.34%              | -35.55% |    -0.49 | 49.67%     | ok               |
| MU         |       55 | 77.26%   | 588.37%            | -64.76% |     0.72 | 51.17%     | ok               |
| NEAR-USD   |       69 | 118.61%  | -11.93%            | -46.60% |     0.93 | 44.25%     | ok               |
| NEM        |       78 | -39.12%  | 126.37%            | -43.83% |    -0.52 | 47.83%     | ok               |
| NFLX       |       86 | -5.09%   | -6.31%             | -27.17% |    -0    | 49.67%     | ok               |
| NKE        |       93 | -53.01%  | -51.66%            | -54.46% |    -1.01 | 45.33%     | ok               |
| NOW        |       75 | 0.47%    | -52.95%            | -42.66% |     0.21 | 50.83%     | ok               |
| NVDA       |       77 | -4.92%   | 6.57%              | -47.95% |     0.16 | 56.25%     | ok               |
| OP-USD     |       68 | -0.57%   | -90.57%            | -59.17% |     0.23 | 37.36%     | ok               |
| ORCL       |       62 | 70.79%   | -28.46%            | -33.21% |     0.72 | 49.67%     | ok               |
| OXY        |       67 | 13.21%   | -18.83%            | -28.48% |     0.33 | 45.00%     | ok               |
| PEP        |       77 | -0.31%   | -18.83%            | -21.35% |     0.06 | 45.17%     | ok               |
| PEPE-USD   |       77 | -48.15%  | -71.08%            | -69.21% |    -0.27 | 48.66%     | ok               |
| PFE        |       83 | -40.60%  | -7.36%             | -46.97% |    -1.28 | 37.67%     | ok               |
| PG         |       57 | -12.30%  | 3.49%              | -23.32% |    -0.38 | 39.17%     | ok               |
| PM         |       79 | -16.04%  | 60.76%             | -38.30% |    -0.29 | 46.50%     | ok               |
| POL-USD    |       83 | 39.04%   | -75.16%            | -45.53% |     0.57 | 52.11%     | ok               |
| QCOM       |       77 | -35.78%  | -15.42%            | -50.90% |    -0.37 | 40.17%     | ok               |
| QQQ        |       74 | -3.35%   | 37.87%             | -15.84% |     0    | 42.50%     | ok               |
| RENDER-USD |       94 | -33.52%  | -74.26%            | -56.14% |    -0.12 | 48.28%     | ok               |
| RTX        |       73 | 9.00%    | 80.78%             | -16.99% |     0.29 | 52.00%     | ok               |
| SBUX       |       66 | -5.07%   | 42.43%             | -29.22% |    -0.01 | 40.00%     | ok               |
| SCHW       |       82 | -16.40%  | 37.44%             | -31.92% |    -0.34 | 47.50%     | ok               |
| SHIB-USD   |       77 | -25.86%  | -76.56%            | -46.16% |    -0.17 | 53.07%     | ok               |
| SHY        |       54 | -1.84%   | -0.69%             | -3.18%  |    -0.61 | 38.83%     | ok               |
| SKY-USD    |       87 | -40.88%  | -46.00%            | -63.60% |    -0.41 | 47.13%     | ok               |
| SLB        |       74 | -35.71%  | -11.51%            | -55.82% |    -0.63 | 49.50%     | ok               |
| SLV        |       64 | 47.81%   | 48.56%             | -36.45% |     0.66 | 44.50%     | ok               |
| SMH        |       52 | 41.38%   | 75.38%             | -33.97% |     0.63 | 43.17%     | ok               |
| SNX-USD    |       60 | 3.66%    | -83.32%            | -50.74% |     0.25 | 35.82%     | ok               |
| SOL-USD    |       72 | 16.90%   | -65.57%            | -44.99% |     0.4  | 61.30%     | ok               |
| SOXX       |       60 | 40.63%   | 72.83%             | -40.14% |     0.61 | 41.83%     | ok               |
| SPY        |       65 | -3.84%   | 29.54%             | -16.47% |    -0.07 | 45.17%     | ok               |
| SUSHI-USD  |       91 | -59.36%  | -82.55%            | -78.98% |    -0.63 | 47.51%     | ok               |
| T          |       68 | 53.12%   | 17.51%             | -17.01% |     0.96 | 56.00%     | ok               |
| TGT        |       58 | -3.31%   | 11.33%             | -30.20% |     0.03 | 39.67%     | ok               |
| TIA-USD    |       85 | -44.16%  | -87.80%            | -73.30% |    -0.22 | 43.10%     | ok               |
| TLT        |       78 | -22.68%  | -10.76%            | -24.66% |    -1.59 | 37.50%     | ok               |
| TMO        |       63 | 35.78%   | 13.10%             | -18.85% |     0.71 | 54.83%     | ok               |
| TMUS       |       72 | -2.92%   | -9.96%             | -33.05% |     0.04 | 45.67%     | ok               |
| TRX-USD    |       58 | 21.82%   | -7.23%             | -21.53% |     0.64 | 52.30%     | ok               |
| TSLA       |       72 | -41.28%  | 64.62%             | -50.63% |    -0.38 | 39.00%     | ok               |
| TXN        |       81 | -28.87%  | 32.82%             | -46.56% |    -0.33 | 47.67%     | ok               |
| UNH        |       70 | 27.04%   | -39.28%            | -25.54% |     0.49 | 47.67%     | ok               |
| UNI-USD    |       84 | 4.24%    | -55.18%            | -60.31% |     0.32 | 53.07%     | ok               |
| UPS        |       72 | -24.92%  | -14.55%            | -35.46% |    -0.43 | 45.00%     | ok               |
| USO        |       69 | -8.15%   | 67.27%             | -40.02% |     0.02 | 32.83%     | ok               |
| VEA        |       64 | -5.63%   | 31.40%             | -16.39% |    -0.19 | 40.33%     | ok               |
| VIXY       |      104 | -84.77%  | -55.63%            | -91.74% |    -1.14 | 32.50%     | ok               |
| VNQ        |       70 | -17.87%  | 7.71%              | -24.66% |    -0.74 | 39.17%     | ok               |
| VTI        |       71 | -15.46%  | 29.29%             | -20.67% |    -0.54 | 45.33%     | ok               |
| VWO        |       78 | -14.87%  | 21.25%             | -25.04% |    -0.46 | 40.50%     | ok               |
| VZ         |       82 | -20.61%  | 21.50%             | -31.67% |    -0.61 | 42.67%     | ok               |
| WFC        |       90 | -20.92%  | 23.85%             | -32.74% |    -0.37 | 47.67%     | ok               |
| WIF-USD    |       68 | -5.15%   | -89.61%            | -55.25% |     0.24 | 46.36%     | ok               |
| WMT        |       69 | 7.50%    | 75.09%             | -25.96% |     0.27 | 47.67%     | ok               |
| XBI        |       64 | -10.60%  | 54.38%             | -21.53% |    -0.21 | 36.67%     | ok               |
| XLB        |       67 | -14.19%  | 9.28%              | -22.10% |    -0.45 | 35.00%     | ok               |
| XLC        |       59 | 0.72%    | 32.49%             | -12.33% |     0.09 | 46.67%     | ok               |
| XLE        |       75 | 2.84%    | 26.83%             | -28.77% |     0.16 | 49.17%     | ok               |
| XLF        |       80 | -9.37%   | 25.55%             | -23.61% |    -0.27 | 48.00%     | ok               |
| XLI        |       88 | -14.95%  | 30.58%             | -23.06% |    -0.57 | 42.00%     | ok               |
| XLK        |       48 | 27.98%   | 43.46%             | -19.09% |     0.61 | 43.83%     | ok               |
| XLM-USD    |       71 | -37.97%  | -75.51%            | -54.58% |    -0.34 | 50.57%     | ok               |
| XLP        |       61 | 18.71%   | 14.61%             | -8.04%  |     0.87 | 42.17%     | ok               |
| XLU        |       75 | -3.73%   | 19.61%             | -20.87% |    -0.11 | 41.17%     | ok               |
| XLV        |       74 | -21.57%  | 19.64%             | -22.93% |    -0.96 | 37.83%     | ok               |
| XLY        |       82 | -7.80%   | 27.84%             | -22.28% |    -0.17 | 46.00%     | ok               |
| XOM        |       59 | 8.65%    | 28.78%             | -20.29% |     0.3  | 37.50%     | ok               |
| XRP-USD    |       72 | -1.68%   | -74.02%            | -33.93% |     0.17 | 38.12%     | ok               |
| YFI-USD    |       76 | -46.60%  | -76.67%            | -55.00% |    -0.63 | 43.10%     | ok               |
| ZEC-USD    |       52 | 99.54%   | 1352.90%           | -56.50% |     0.78 | 34.67%     | ok               |

## AAPL Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -4.06%   | 52.96%             | -21.71% |     0.03 |       74 | 49.67%     | ok               |
|          15 | -6.32%   | 52.96%             | -23.82% |    -0.01 |       87 | 57.17%     | ok               |
|          30 | -9.71%   | 52.96%             | -20.65% |    -0.11 |       65 | 44.83%     | ok               |
|          35 | -11.00%  | 52.96%             | -22.04% |    -0.14 |       65 | 43.50%     | ok               |
|          25 | -13.36%  | 52.96%             | -22.37% |    -0.19 |       75 | 47.00%     | ok               |

## AAVE-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -17.76%  | -71.75%            | -48.55% |     0.03 |       55 | 36.97%     | ok               |
|          50 | -13.49%  | -71.75%            | -48.22% |     0.01 |       48 | 23.56%     | ok               |
|          35 | -24.75%  | -71.75%            | -52.78% |    -0.05 |       63 | 41.38%     | ok               |
|          15 | -33.22%  | -71.75%            | -59.41% |    -0.06 |       80 | 58.24%     | ok               |
|          45 | -23.80%  | -71.75%            | -51.75% |    -0.09 |       58 | 31.23%     | ok               |

## ABBV Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -4.94%   | 57.31%             | -27.91% |    -0.04 |       52 | 37.33%     | ok               |
|          20 | -11.22%  | 57.31%             | -28.73% |    -0.16 |       58 | 52.17%     | ok               |
|          25 | -11.32%  | 57.31%             | -30.04% |    -0.17 |       61 | 50.67%     | ok               |
|          30 | -14.99%  | 57.31%             | -30.52% |    -0.27 |       64 | 49.00%     | ok               |
|          40 | -14.10%  | 57.31%             | -27.36% |    -0.27 |       66 | 42.33%     | ok               |

## ADA-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 21.55%   | -83.67%            | -47.27% |     0.45 |       65 | 64.75%     | ok               |
|          35 | 1.99%    | -83.67%            | -44.07% |     0.24 |       66 | 43.30%     | ok               |
|          50 | 2.88%    | -83.67%            | -32.15% |     0.21 |       50 | 23.95%     | ok               |
|          20 | -12.41%  | -83.67%            | -53.45% |     0.14 |       83 | 58.62%     | ok               |
|          40 | -6.48%   | -83.67%            | -40.39% |     0.13 |       64 | 37.74%     | ok               |

## ADBE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 24.26%   | -61.49%            | -29.07% |     0.46 |       57 | 57.33%     | ok               |
|          20 | 7.98%    | -61.49%            | -31.52% |     0.26 |       63 | 60.33%     | ok               |
|          30 | 5.39%    | -61.49%            | -31.20% |     0.22 |       72 | 53.17%     | ok               |
|          15 | -0.62%   | -61.49%            | -34.98% |     0.14 |       65 | 62.50%     | ok               |
|          35 | -3.54%   | -61.49%            | -34.68% |     0.07 |       73 | 45.50%     | ok               |

## AGG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -6.99%   | -1.58%             | -10.20% |    -1.06 |       63 | 35.00%     | ok               |
|          45 | -6.99%   | -1.58%             | -9.40%  |    -1.25 |       60 | 25.33%     | ok               |
|          35 | -8.34%   | -1.58%             | -11.19% |    -1.31 |       64 | 32.50%     | ok               |
|          50 | -6.46%   | -1.58%             | -8.52%  |    -1.44 |       64 | 18.50%     | ok               |
|          25 | -9.90%   | -1.58%             | -13.00% |    -1.48 |       75 | 37.83%     | ok               |

## ALGO-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -7.97%   | -64.44%            | -43.72% |     0.17 |       80 | 46.74%     | ok               |
|          30 | -16.97%  | -64.44%            | -42.57% |     0.06 |       78 | 41.95%     | ok               |
|          15 | -28.47%  | -64.44%            | -50.46% |    -0.05 |       80 | 53.07%     | ok               |
|          20 | -29.03%  | -64.44%            | -50.52% |    -0.07 |       79 | 49.62%     | ok               |
|          35 | -39.98%  | -64.44%            | -52.80% |    -0.32 |       68 | 36.59%     | ok               |

## AMAT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -29.38%  | 46.93%             | -51.90% |    -0.12 |       74 | 59.17%     | ok               |
|          30 | -29.86%  | 46.93%             | -51.11% |    -0.16 |       71 | 50.33%     | ok               |
|          35 | -31.45%  | 46.93%             | -48.31% |    -0.2  |       71 | 47.67%     | ok               |
|          20 | -39.24%  | 46.93%             | -52.97% |    -0.28 |       78 | 55.50%     | ok               |
|          25 | -39.80%  | 46.93%             | -53.97% |    -0.31 |       73 | 53.00%     | ok               |

## AMD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 53.16%   | 195.33%            | -37.12% |     0.65 |       50 | 30.83%     | ok               |
|          40 | 35.11%   | 195.33%            | -38.64% |     0.52 |       52 | 35.67%     | ok               |
|          35 | 23.90%   | 195.33%            | -38.64% |     0.43 |       60 | 37.17%     | ok               |
|          45 | 22.26%   | 195.33%            | -41.18% |     0.41 |       56 | 33.67%     | ok               |
|          30 | 5.26%    | 195.33%            | -45.67% |     0.27 |       63 | 39.83%     | ok               |

## AMGN Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -5.95%   | 42.04%             | -26.89% |    -0.02 |       66 | 57.00%     | ok               |
|          15 | -14.53%  | 42.04%             | -28.21% |    -0.2  |       65 | 61.33%     | ok               |
|          35 | -14.13%  | 42.04%             | -31.29% |    -0.23 |       71 | 48.00%     | ok               |
|          30 | -15.71%  | 42.04%             | -34.19% |    -0.27 |       69 | 51.50%     | ok               |
|          50 | -12.33%  | 42.04%             | -23.60% |    -0.27 |       56 | 32.00%     | ok               |

## AMZN Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -28.76%  | 40.83%             | -31.58% |    -0.89 |       54 | 28.17%     | ok               |
|          50 | -31.57%  | 40.83%             | -33.63% |    -1.16 |       48 | 21.00%     | ok               |
|          45 | -36.72%  | 40.83%             | -38.23% |    -1.32 |       54 | 24.50%     | ok               |
|          35 | -51.56%  | 40.83%             | -53.45% |    -1.52 |       73 | 32.50%     | ok               |
|          30 | -56.93%  | 40.83%             | -58.61% |    -1.66 |       83 | 38.33%     | ok               |

## APT-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 69.49%   | -93.59%            | -30.13% |     0.94 |       44 | 20.31%     | ok               |
|          20 | 47.42%   | -93.59%            | -56.22% |     0.62 |       84 | 56.90%     | ok               |
|          35 | 19.70%   | -93.59%            | -49.14% |     0.43 |       74 | 39.27%     | ok               |
|          30 | 12.32%   | -93.59%            | -56.73% |     0.37 |       72 | 44.06%     | ok               |
|          45 | 14.73%   | -93.59%            | -52.51% |     0.37 |       62 | 26.63%     | ok               |

## ARB-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 54.77%   | -75.96%            | -35.02% |     0.66 |       58 | 27.01%     | ok               |
|          50 | 44.14%   | -75.96%            | -35.02% |     0.59 |       46 | 19.92%     | ok               |
|          40 | 34.11%   | -75.96%            | -39.80% |     0.52 |       59 | 34.67%     | ok               |
|          35 | 23.48%   | -75.96%            | -45.41% |     0.45 |       73 | 39.08%     | ok               |
|          15 | 12.23%   | -75.96%            | -61.26% |     0.4  |       95 | 60.34%     | ok               |

## ARKK Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -12.62%  | 52.95%             | -37.76% |    -0.04 |       91 | 55.33%     | ok               |
|          20 | -18.43%  | 52.95%             | -35.46% |    -0.15 |       86 | 50.33%     | ok               |
|          30 | -28.02%  | 52.95%             | -36.17% |    -0.38 |       84 | 44.33%     | ok               |
|          25 | -35.75%  | 52.95%             | -43.03% |    -0.54 |       94 | 46.67%     | ok               |
|          35 | -33.22%  | 52.95%             | -40.94% |    -0.54 |       92 | 40.83%     | ok               |

## ATOM-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -20.37%  | -80.57%            | -54.86% |    -0    |       76 | 68.77%     | ok               |
|          20 | -37.89%  | -80.57%            | -60.83% |    -0.29 |       92 | 60.15%     | ok               |
|          25 | -50.99%  | -80.57%            | -61.46% |    -0.61 |       88 | 54.21%     | ok               |
|          35 | -55.41%  | -80.57%            | -64.94% |    -0.83 |       72 | 42.53%     | ok               |
|          45 | -55.44%  | -80.57%            | -60.33% |    -0.92 |       70 | 31.99%     | ok               |

## AVAX-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 44.94%   | -73.44%            | -22.06% |     0.76 |       34 | 17.62%     | ok               |
|          15 | 1.15%    | -73.44%            | -43.91% |     0.25 |       71 | 54.60%     | ok               |
|          40 | 3.06%    | -73.44%            | -26.35% |     0.21 |       42 | 28.16%     | ok               |
|          35 | -2.55%   | -73.44%            | -33.05% |     0.15 |       56 | 34.87%     | ok               |
|          45 | -0.41%   | -73.44%            | -28.62% |     0.15 |       38 | 23.95%     | ok               |

## AVGO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -13.26%  | 133.23%            | -44.82% |     0    |       66 | 38.00%     | ok               |
|          25 | -14.26%  | 133.23%            | -45.43% |    -0.01 |       70 | 40.83%     | ok               |
|          20 | -20.90%  | 133.23%            | -45.94% |    -0.08 |       79 | 44.67%     | ok               |
|          50 | -19.45%  | 133.23%            | -44.23% |    -0.12 |       56 | 26.17%     | ok               |
|          35 | -21.65%  | 133.23%            | -48.57% |    -0.13 |       76 | 35.17%     | ok               |

## BA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 52.91%   | -18.00%            | -18.09% |     0.86 |       60 | 50.00%     | ok               |
|          25 | 48.60%   | -18.00%            | -26.02% |     0.77 |       59 | 56.83%     | ok               |
|          50 | 32.61%   | -18.00%            | -13.34% |     0.75 |       48 | 36.00%     | ok               |
|          20 | 42.22%   | -18.00%            | -26.02% |     0.69 |       63 | 60.33%     | ok               |
|          15 | 38.55%   | -18.00%            | -26.02% |     0.64 |       60 | 64.00%     | ok               |

## BAC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 14.72%   | 6.19%              | -19.20% |     0.46 |       74 | 44.67%     | ok               |
|          20 | 14.12%   | 6.19%              | -16.35% |     0.41 |       88 | 56.00%     | ok               |
|          45 | 11.15%   | 6.19%              | -13.44% |     0.4  |       54 | 34.00%     | ok               |
|          50 | 10.13%   | 6.19%              | -10.04% |     0.39 |       52 | 31.00%     | ok               |
|          40 | 7.91%    | 6.19%              | -14.80% |     0.3  |       66 | 37.83%     | ok               |

## BCH-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 7.43%    | -64.68%            | -45.51% |     0.31 |       82 | 56.70%     | ok               |
|          20 | -3.07%   | -64.68%            | -45.82% |     0.2  |       76 | 53.07%     | ok               |
|          25 | -16.78%  | -64.68%            | -51.26% |     0.04 |       80 | 49.43%     | ok               |
|          35 | -16.24%  | -64.68%            | -57.75% |     0.03 |       74 | 43.68%     | ok               |
|          30 | -20.98%  | -64.68%            | -54.04% |    -0.03 |       84 | 47.51%     | ok               |

## BITO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 33.49%   | -72.75%            | -32.05% |     0.55 |       56 | 29.17%     | ok               |
|          30 | 27.96%   | -72.75%            | -37.35% |     0.47 |       78 | 42.50%     | ok               |
|          35 | 19.81%   | -72.75%            | -40.78% |     0.39 |       70 | 38.50%     | ok               |
|          20 | 19.40%   | -72.75%            | -36.32% |     0.38 |       84 | 46.83%     | ok               |
|          50 | 16.69%   | -72.75%            | -31.98% |     0.37 |       56 | 25.67%     | ok               |

## BLK Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | -5.12%   | 28.18%             | -20.79% |    -0.07 |       86 | 40.17%     | ok               |
|          20 | -10.31%  | 28.18%             | -21.59% |    -0.18 |       84 | 50.33%     | ok               |
|          25 | -10.47%  | 28.18%             | -24.62% |    -0.2  |       77 | 47.67%     | ok               |
|          30 | -12.80%  | 28.18%             | -26.90% |    -0.28 |       81 | 45.00%     | ok               |
|          40 | -12.25%  | 28.18%             | -22.83% |    -0.31 |       76 | 35.50%     | ok               |

## BND Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -8.14%   | -1.57%             | -11.27% |    -1.23 |       72 | 35.67%     | ok               |
|          20 | -8.99%   | -1.57%             | -11.91% |    -1.29 |       72 | 41.33%     | ok               |
|          40 | -8.13%   | -1.57%             | -11.70% |    -1.34 |       66 | 30.83%     | ok               |
|          25 | -9.12%   | -1.57%             | -12.37% |    -1.36 |       76 | 38.67%     | ok               |
|          35 | -9.05%   | -1.57%             | -12.23% |    -1.41 |       72 | 33.67%     | ok               |

## BONK-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 80.69%   | -93.13%            | -35.57% |     0.89 |       42 | 18.39%     | ok               |
|          45 | 19.64%   | -93.13%            | -42.36% |     0.41 |       62 | 24.52%     | ok               |
|          40 | 15.32%   | -93.13%            | -50.07% |     0.38 |       56 | 34.10%     | ok               |
|          15 | 7.59%    | -93.13%            | -63.45% |     0.37 |       65 | 60.15%     | ok               |
|          35 | 9.40%    | -93.13%            | -51.78% |     0.33 |       58 | 39.46%     | ok               |

## BTC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 67.24%   | -63.09%            | -21.12% |     1.05 |       62 | 45.40%     | ok               |
|          40 | 49.03%   | -63.09%            | -17.26% |     0.88 |       54 | 38.51%     | ok               |
|          30 | 30.89%   | -63.09%            | -22.34% |     0.59 |       72 | 51.34%     | ok               |
|          45 | 24.12%   | -63.09%            | -18.66% |     0.55 |       44 | 32.95%     | ok               |
|          15 | 25.11%   | -63.09%            | -29.40% |     0.48 |       84 | 69.54%     | ok               |

## C Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -9.86%   | 65.17%             | -19.01% |    -0.22 |       68 | 29.50%     | ok               |
|          45 | -18.73%  | 65.17%             | -26.40% |    -0.46 |       78 | 35.00%     | ok               |
|          40 | -21.71%  | 65.17%             | -31.04% |    -0.51 |       74 | 37.83%     | ok               |
|          25 | -27.83%  | 65.17%             | -36.25% |    -0.54 |       71 | 49.17%     | ok               |
|          20 | -30.09%  | 65.17%             | -38.26% |    -0.59 |       75 | 52.00%     | ok               |

## CAT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 46.20%   | 54.57%             | -18.67% |     0.7  |       66 | 54.17%     | ok               |
|          15 | 45.78%   | 54.57%             | -20.25% |     0.68 |       66 | 62.33%     | ok               |
|          30 | 37.87%   | 54.57%             | -19.26% |     0.62 |       72 | 51.67%     | ok               |
|          35 | 34.74%   | 54.57%             | -22.33% |     0.59 |       66 | 44.83%     | ok               |
|          45 | 31.41%   | 54.57%             | -21.19% |     0.57 |       54 | 39.83%     | ok               |

## CL Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 10.16%   | -0.62%             | -12.82% |     0.4  |       40 | 25.17%     | ok               |
|          30 | 7.22%    | -0.62%             | -14.32% |     0.28 |       58 | 39.17%     | ok               |
|          45 | 6.02%    | -0.62%             | -12.44% |     0.26 |       42 | 28.33%     | ok               |
|          35 | 2.38%    | -0.62%             | -15.39% |     0.14 |       58 | 35.33%     | ok               |
|          40 | 0.86%    | -0.62%             | -15.09% |     0.09 |       48 | 30.83%     | ok               |

## CMCSA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -23.66%  | -27.15%            | -28.74% |    -0.81 |       54 | 17.83%     | ok               |
|          15 | -38.71%  | -27.15%            | -43.53% |    -0.81 |       92 | 61.67%     | ok               |
|          30 | -38.13%  | -27.15%            | -45.88% |    -0.91 |       86 | 46.50%     | ok               |
|          45 | -28.58%  | -27.15%            | -35.43% |    -0.93 |       68 | 22.50%     | ok               |
|          35 | -36.62%  | -27.15%            | -46.34% |    -0.93 |       97 | 41.00%     | ok               |

## COMP-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -19.16%  | -77.27%            | -52.17% |     0.04 |       93 | 48.08%     | ok               |
|          50 | -23.79%  | -77.27%            | -42.85% |    -0.19 |       44 | 20.31%     | ok               |
|          25 | -41.87%  | -77.27%            | -62.74% |    -0.26 |      102 | 56.51%     | ok               |
|          20 | -43.39%  | -77.27%            | -64.04% |    -0.27 |      106 | 62.64%     | ok               |
|          15 | -50.19%  | -77.27%            | -69.49% |    -0.35 |      106 | 67.24%     | ok               |

## COP Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -12.79%  | 12.83%             | -37.53% |    -0.13 |       68 | 44.50%     | ok               |
|          50 | -10.79%  | 12.83%             | -35.15% |    -0.14 |       48 | 31.00%     | ok               |
|          35 | -13.44%  | 12.83%             | -39.93% |    -0.15 |       67 | 41.33%     | ok               |
|          45 | -17.25%  | 12.83%             | -40.25% |    -0.27 |       60 | 34.83%     | ok               |
|          40 | -22.47%  | 12.83%             | -46.32% |    -0.39 |       66 | 38.00%     | ok               |

## COST Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 17.15%   | 27.04%             | -24.32% |     0.53 |       60 | 48.83%     | ok               |
|          25 | 13.77%   | 27.04%             | -24.93% |     0.45 |       57 | 46.00%     | ok               |
|          35 | 6.10%    | 27.04%             | -30.16% |     0.26 |       58 | 40.00%     | ok               |
|          30 | 2.67%    | 27.04%             | -31.32% |     0.15 |       58 | 42.83%     | ok               |
|          15 | 1.27%    | 27.04%             | -27.30% |     0.11 |       65 | 52.50%     | ok               |

## CRM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -0.63%   | -35.87%            | -47.54% |     0.15 |       86 | 59.33%     | ok               |
|          25 | -5.38%   | -35.87%            | -38.49% |     0.06 |       66 | 50.50%     | ok               |
|          35 | -4.91%   | -35.87%            | -25.04% |     0.05 |       66 | 43.17%     | ok               |
|          30 | -6.46%   | -35.87%            | -34.87% |     0.04 |       67 | 48.50%     | ok               |
|          20 | -7.71%   | -35.87%            | -45.74% |     0.04 |       68 | 52.83%     | ok               |

## CRV-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 174.69%  | -81.41%            | -39.04% |     1.2  |       66 | 38.31%     | ok               |
|          35 | 132.19%  | -81.41%            | -38.04% |     1.09 |       62 | 33.33%     | ok               |
|          25 | 135.65%  | -81.41%            | -47.00% |     1.04 |       69 | 42.91%     | ok               |
|          20 | 135.16%  | -81.41%            | -51.59% |     1.03 |       71 | 45.98%     | ok               |
|          40 | 115.16%  | -81.41%            | -39.12% |     1.02 |       52 | 29.89%     | ok               |

## CSCO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 16.81%   | 151.93%            | -25.12% |     0.41 |       62 | 40.17%     | ok               |
|          45 | 11.78%   | 151.93%            | -26.10% |     0.32 |       58 | 42.83%     | ok               |
|          20 | 2.75%    | 151.93%            | -32.07% |     0.17 |       73 | 55.33%     | ok               |
|          25 | 1.27%    | 151.93%            | -33.10% |     0.15 |       65 | 53.17%     | ok               |
|          30 | 1.00%    | 151.93%            | -32.54% |     0.14 |       65 | 52.17%     | ok               |

## CVX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -8.62%   | 24.97%             | -29.71% |    -0.2  |       56 | 31.50%     | ok               |
|          45 | -10.21%  | 24.97%             | -27.82% |    -0.21 |       65 | 36.17%     | ok               |
|          40 | -11.37%  | 24.97%             | -25.79% |    -0.24 |       75 | 39.83%     | ok               |
|          25 | -14.49%  | 24.97%             | -23.25% |    -0.29 |       77 | 47.83%     | ok               |
|          35 | -14.43%  | 24.97%             | -27.83% |    -0.31 |       71 | 41.83%     | ok               |

## DASH-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 125.27%  | 19.01%             | -43.46% |     0.91 |       42 | 17.82%     | ok               |
|          40 | 91.29%   | 19.01%             | -42.64% |     0.77 |       52 | 26.05%     | ok               |
|          45 | 54.41%   | 19.01%             | -46.93% |     0.61 |       48 | 21.07%     | ok               |
|          25 | 10.59%   | 19.01%             | -64.14% |     0.46 |       67 | 33.91%     | ok               |
|          30 | -3.00%   | 19.01%             | -64.43% |     0.37 |       59 | 31.42%     | ok               |

## DBC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 1.22%    | 26.84%             | -26.05% |     0.11 |       83 | 45.00%     | ok               |
|          25 | -3.69%   | 26.84%             | -24.84% |    -0.05 |       70 | 39.83%     | ok               |
|          20 | -3.87%   | 26.84%             | -25.69% |    -0.05 |       75 | 42.17%     | ok               |
|          30 | -5.97%   | 26.84%             | -24.10% |    -0.13 |       68 | 37.50%     | ok               |
|          50 | -8.13%   | 26.84%             | -19.34% |    -0.25 |       52 | 26.17%     | ok               |

## DE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -9.16%   | 64.04%             | -22.14% |    -0.09 |       74 | 45.50%     | ok               |
|          20 | -10.16%  | 64.04%             | -24.57% |    -0.11 |       68 | 48.33%     | ok               |
|          45 | -9.53%   | 64.04%             | -18.87% |    -0.15 |       60 | 33.83%     | ok               |
|          30 | -11.97%  | 64.04%             | -23.32% |    -0.16 |       76 | 43.17%     | ok               |
|          50 | -12.37%  | 64.04%             | -19.43% |    -0.25 |       66 | 30.33%     | ok               |

## DIA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -10.27%  | 21.48%             | -14.06% |    -0.53 |       72 | 42.00%     | ok               |
|          35 | -11.18%  | 21.48%             | -16.94% |    -0.62 |       72 | 37.33%     | ok               |
|          30 | -11.77%  | 21.48%             | -16.67% |    -0.64 |       76 | 40.50%     | ok               |
|          20 | -13.92%  | 21.48%             | -16.83% |    -0.73 |       78 | 44.83%     | ok               |
|          40 | -14.39%  | 21.48%             | -18.41% |    -0.87 |       76 | 34.00%     | ok               |

## DIS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 58.42%   | 48.20%             | -10.17% |     1.46 |       48 | 32.17%     | ok               |
|          40 | 28.62%   | 48.20%             | -18.75% |     0.67 |       57 | 40.00%     | ok               |
|          45 | 22.66%   | 48.20%             | -16.54% |     0.59 |       49 | 35.83%     | ok               |
|          35 | 14.35%   | 48.20%             | -25.87% |     0.39 |       71 | 45.83%     | ok               |
|          15 | 8.53%    | 48.20%             | -32.73% |     0.27 |       79 | 58.00%     | ok               |

## DOGE-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 11.53%   | -77.97%            | -60.27% |     0.36 |       74 | 63.22%     | ok               |
|          20 | -2.09%   | -77.97%            | -60.35% |     0.23 |       78 | 58.05%     | ok               |
|          50 | -13.81%  | -77.97%            | -49.12% |    -0.02 |       56 | 18.58%     | ok               |
|          25 | -23.05%  | -77.97%            | -58.46% |    -0.03 |       73 | 53.83%     | ok               |
|          30 | -25.82%  | -77.97%            | -61.98% |    -0.1  |       71 | 47.51%     | ok               |

## DOT-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -49.23%  | -86.37%            | -73.05% |    -0.26 |       72 | 58.81%     | ok               |
|          20 | -54.05%  | -86.37%            | -65.96% |    -0.45 |       85 | 54.41%     | ok               |
|          30 | -53.89%  | -86.37%            | -63.18% |    -0.52 |       84 | 44.06%     | ok               |
|          25 | -61.84%  | -86.37%            | -71.03% |    -0.66 |       76 | 48.85%     | ok               |
|          35 | -60.15%  | -86.37%            | -63.90% |    -0.7  |       80 | 38.12%     | ok               |

## DXY-INDEX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 1.98%    | -0.67%             | -5.13%  |     0.34 |       40 | 34.49%     | ok               |
|          40 | 0.38%    | -0.67%             | -6.15%  |     0.07 |       64 | 49.89%     | ok               |
|          45 | -0.43%   | -0.67%             | -6.67%  |    -0.04 |       62 | 41.21%     | ok               |
|          30 | -2.01%   | -0.67%             | -9.65%  |    -0.22 |       76 | 60.30%     | ok               |
|          15 | -2.87%   | -0.67%             | -11.87% |    -0.26 |       91 | 75.27%     | ok               |

## EEM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -0.57%   | 34.65%             | -24.64% |     0.07 |       68 | 45.17%     | ok               |
|          25 | -3.87%   | 34.65%             | -24.24% |    -0.03 |       66 | 43.17%     | ok               |
|          15 | -5.58%   | 34.65%             | -25.44% |    -0.06 |       74 | 49.50%     | ok               |
|          30 | -5.92%   | 34.65%             | -23.19% |    -0.08 |       68 | 41.67%     | ok               |
|          35 | -9.18%   | 34.65%             | -23.84% |    -0.19 |       72 | 39.33%     | ok               |

## EFA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -2.61%   | 24.38%             | -10.10% |    -0.04 |       64 | 48.50%     | ok               |
|          20 | -9.91%   | 24.38%             | -12.23% |    -0.37 |       71 | 45.17%     | ok               |
|          40 | -9.21%   | 24.38%             | -13.79% |    -0.41 |       56 | 33.00%     | ok               |
|          30 | -10.56%  | 24.38%             | -13.66% |    -0.44 |       66 | 37.50%     | ok               |
|          25 | -11.01%  | 24.38%             | -12.69% |    -0.44 |       70 | 41.17%     | ok               |

## EOG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | -15.59%  | 9.01%              | -35.29% |    -0.3  |       52 | 29.83%     | ok               |
|          40 | -18.75%  | 9.01%              | -37.34% |    -0.38 |       64 | 33.33%     | ok               |
|          50 | -21.37%  | 9.01%              | -35.58% |    -0.5  |       52 | 27.33%     | ok               |
|          35 | -24.57%  | 9.01%              | -39.96% |    -0.52 |       75 | 37.67%     | ok               |
|          30 | -30.49%  | 9.01%              | -44.65% |    -0.65 |       74 | 42.50%     | ok               |

## ETC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 15.19%   | -75.51%            | -42.62% |     0.37 |       48 | 34.48%     | ok               |
|          30 | 8.93%    | -75.51%            | -45.54% |     0.29 |       56 | 37.93%     | ok               |
|          40 | -8.18%   | -75.51%            | -40.48% |     0.03 |       52 | 28.16%     | ok               |
|          50 | -6.77%   | -75.51%            | -30.03% |     0.02 |       32 | 18.97%     | ok               |
|          20 | -17.15%  | -75.51%            | -59.91% |    -0.02 |       68 | 46.36%     | ok               |

## ETH-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 92.15%   | -53.75%            | -30.11% |     0.99 |       65 | 49.04%     | ok               |
|          30 | 60.62%   | -53.75%            | -32.89% |     0.75 |       67 | 57.09%     | ok               |
|          40 | 53.73%   | -53.75%            | -33.11% |     0.75 |       64 | 40.80%     | ok               |
|          50 | 39.22%   | -53.75%            | -31.38% |     0.65 |       68 | 29.89%     | ok               |
|          25 | 44.44%   | -53.75%            | -40.90% |     0.62 |       67 | 61.49%     | ok               |

## EWJ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -21.95%  | 27.41%             | -28.27% |    -0.64 |       62 | 40.67%     | ok               |
|          15 | -26.20%  | 27.41%             | -29.55% |    -0.76 |       74 | 44.00%     | ok               |
|          25 | -26.55%  | 27.41%             | -28.12% |    -0.83 |       66 | 39.33%     | ok               |
|          30 | -26.86%  | 27.41%             | -27.65% |    -0.9  |       68 | 37.50%     | ok               |
|          35 | -30.55%  | 27.41%             | -30.55% |    -1.08 |       72 | 35.33%     | ok               |

## FCX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 13.71%   | 9.54%              | -29.52% |     0.33 |       54 | 35.83%     | ok               |
|          50 | 5.62%    | 9.54%              | -26.57% |     0.23 |       58 | 32.00%     | ok               |
|          40 | -1.22%   | 9.54%              | -40.26% |     0.14 |       66 | 40.33%     | ok               |
|          30 | -21.06%  | 9.54%              | -46.21% |    -0.13 |       69 | 48.33%     | ok               |
|          35 | -25.60%  | 9.54%              | -49.52% |    -0.22 |       73 | 45.67%     | ok               |

## FET-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 60.06%   | -88.93%            | -59.58% |     0.67 |       73 | 62.26%     | ok               |
|          25 | -14.82%  | -88.93%            | -65.31% |     0.16 |       83 | 52.11%     | ok               |
|          20 | -17.46%  | -88.93%            | -66.17% |     0.15 |       88 | 57.47%     | ok               |
|          30 | -31.68%  | -88.93%            | -66.52% |    -0.05 |       83 | 47.70%     | ok               |
|          45 | -36.69%  | -88.93%            | -51.19% |    -0.36 |       56 | 24.33%     | ok               |

## FIL-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 2.95%    | -84.97%            | -59.76% |     0.26 |       65 | 40.23%     | ok               |
|          15 | -9.46%   | -84.97%            | -72.54% |     0.19 |       91 | 54.60%     | ok               |
|          25 | -13.60%  | -84.97%            | -72.98% |     0.12 |       76 | 44.64%     | ok               |
|          40 | -10.46%  | -84.97%            | -57.60% |     0.08 |       46 | 29.12%     | ok               |
|          35 | -19.12%  | -84.97%            | -63.12% |    -0.02 |       60 | 33.33%     | ok               |

## FXI Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 3.58%    | 22.33%             | -21.68% |     0.17 |       51 | 38.00%     | ok               |
|          25 | 0.50%    | 22.33%             | -22.57% |     0.1  |       50 | 34.50%     | ok               |
|          20 | 0.31%    | 22.33%             | -24.53% |     0.09 |       48 | 36.00%     | ok               |
|          30 | -1.71%   | 22.33%             | -23.91% |     0.04 |       48 | 33.17%     | ok               |
|          35 | -5.94%   | 22.33%             | -27.53% |    -0.07 |       50 | 30.33%     | ok               |

## GDX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -0.26%   | 109.75%            | -34.42% |     0.13 |       64 | 37.67%     | ok               |
|          30 | -1.75%   | 109.75%            | -34.29% |     0.11 |       66 | 43.83%     | ok               |
|          35 | -6.03%   | 109.75%            | -38.67% |     0.04 |       72 | 40.33%     | ok               |
|          20 | -9.01%   | 109.75%            | -36.49% |     0.03 |       86 | 50.50%     | ok               |
|          50 | -14.66%  | 109.75%            | -37.99% |    -0.15 |       50 | 33.33%     | ok               |

## GDXJ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -21.82%  | 108.31%            | -38.06% |    -0.13 |       74 | 51.00%     | ok               |
|          30 | -26.20%  | 108.31%            | -37.37% |    -0.25 |       70 | 43.33%     | ok               |
|          35 | -26.39%  | 108.31%            | -39.40% |    -0.26 |       70 | 40.83%     | ok               |
|          25 | -31.99%  | 108.31%            | -42.08% |    -0.33 |       75 | 46.67%     | ok               |
|          40 | -29.20%  | 108.31%            | -47.30% |    -0.35 |       64 | 38.33%     | ok               |

## GE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 1.03%    | 105.50%            | -21.25% |     0.12 |       62 | 34.67%     | ok               |
|          45 | -11.53%  | 105.50%            | -21.88% |    -0.15 |       76 | 37.83%     | ok               |
|          20 | -21.33%  | 105.50%            | -31.72% |    -0.29 |       80 | 55.33%     | ok               |
|          25 | -21.83%  | 105.50%            | -33.61% |    -0.31 |       83 | 52.83%     | ok               |
|          30 | -22.74%  | 105.50%            | -33.43% |    -0.34 |       89 | 50.83%     | ok               |

## GLD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 14.92%   | 53.60%             | -17.31% |     0.42 |       52 | 48.00%     | ok               |
|          20 | 13.29%   | 53.60%             | -19.16% |     0.38 |       55 | 49.67%     | ok               |
|          30 | 9.55%    | 53.60%             | -19.12% |     0.31 |       52 | 46.17%     | ok               |
|          35 | 6.89%    | 53.60%             | -20.46% |     0.25 |       52 | 43.50%     | ok               |
|          15 | 5.46%    | 53.60%             | -22.83% |     0.21 |       59 | 53.33%     | ok               |

## GOOGL Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 74.17%   | 59.37%             | -14.60% |     1.1  |       57 | 51.33%     | ok               |
|          35 | 69.15%   | 59.37%             | -17.38% |     1.09 |       59 | 45.00%     | ok               |
|          45 | 60.48%   | 59.37%             | -11.66% |     1.07 |       50 | 37.33%     | ok               |
|          30 | 66.56%   | 59.37%             | -15.14% |     1.04 |       55 | 48.83%     | ok               |
|          20 | 68.72%   | 59.37%             | -14.90% |     1.04 |       66 | 53.33%     | ok               |

## GRT-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 149.96%  | -86.26%            | -35.73% |     1.09 |       66 | 62.84%     | ok               |
|          25 | 103.51%  | -86.26%            | -35.82% |     0.92 |       76 | 52.11%     | ok               |
|          20 | 103.95%  | -86.26%            | -37.63% |     0.92 |       78 | 56.13%     | ok               |
|          30 | 91.62%   | -86.26%            | -34.68% |     0.89 |       73 | 45.98%     | ok               |
|          35 | 77.39%   | -86.26%            | -29.96% |     0.84 |       66 | 39.85%     | ok               |

## GS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 35.61%   | 58.29%             | -19.08% |     0.69 |       68 | 55.83%     | ok               |
|          20 | 30.97%   | 58.29%             | -13.82% |     0.66 |       66 | 52.33%     | ok               |
|          25 | 21.19%   | 58.29%             | -15.85% |     0.5  |       66 | 50.33%     | ok               |
|          35 | 19.58%   | 58.29%             | -14.82% |     0.49 |       68 | 45.00%     | ok               |
|          30 | 18.55%   | 58.29%             | -13.34% |     0.47 |       68 | 47.83%     | ok               |

## HBAR-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -24.58%  | -56.18%            | -58.64% |    -0.16 |       58 | 58.28%     | ok               |
|          45 | -26.35%  | -56.18%            | -49.09% |    -0.37 |       30 | 26.38%     | ok               |
|          40 | -27.95%  | -56.18%            | -51.16% |    -0.39 |       34 | 31.60%     | ok               |
|          20 | -34.99%  | -56.18%            | -63.19% |    -0.39 |       65 | 53.37%     | ok               |
|          35 | -31.95%  | -56.18%            | -56.01% |    -0.47 |       32 | 36.20%     | ok               |

## HD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 12.23%   | -3.87%             | -17.15% |     0.37 |       65 | 45.17%     | ok               |
|          45 | 9.99%    | -3.87%             | -13.34% |     0.36 |       48 | 29.83%     | ok               |
|          40 | 10.32%   | -3.87%             | -14.18% |     0.35 |       72 | 34.83%     | ok               |
|          25 | 11.30%   | -3.87%             | -17.56% |     0.34 |       69 | 47.00%     | ok               |
|          35 | 7.64%    | -3.87%             | -17.48% |     0.27 |       70 | 40.33%     | ok               |

## HON Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -9.72%   | 12.02%             | -20.43% |    -0.24 |       60 | 29.33%     | ok               |
|          45 | -13.71%  | 12.02%             | -22.88% |    -0.35 |       62 | 34.67%     | ok               |
|          35 | -26.63%  | 12.02%             | -31.30% |    -0.71 |       85 | 46.50%     | ok               |
|          30 | -28.23%  | 12.02%             | -33.51% |    -0.72 |       85 | 51.50%     | ok               |
|          40 | -26.42%  | 12.02%             | -31.84% |    -0.73 |       72 | 39.00%     | ok               |

## HYG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -5.22%   | -2.49%             | -8.28%  |    -0.6  |       72 | 34.17%     | ok               |
|          25 | -6.59%   | -2.49%             | -10.87% |    -0.71 |       89 | 42.67%     | ok               |
|          20 | -7.14%   | -2.49%             | -11.39% |    -0.77 |       92 | 44.83%     | ok               |
|          30 | -7.10%   | -2.49%             | -10.45% |    -0.8  |       89 | 39.50%     | ok               |
|          45 | -6.82%   | -2.49%             | -9.42%  |    -0.83 |       72 | 30.33%     | ok               |

## IBIT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 145.63%  | -30.81%            | -19.20% |     1.39 |       48 | 45.23%     | ok               |
|          45 | 100.88%  | -30.81%            | -17.37% |     1.26 |       38 | 28.04%     | ok               |
|          50 | 88.11%   | -30.81%            | -17.37% |     1.2  |       34 | 25.61%     | ok               |
|          30 | 101.15%  | -30.81%            | -18.95% |     1.17 |       46 | 38.13%     | ok               |
|          40 | 87.30%   | -30.81%            | -22.57% |     1.12 |       42 | 31.59%     | ok               |

## IBM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -21.99%  | 41.03%             | -51.25% |    -0.17 |       91 | 62.17%     | ok               |
|          35 | -24.29%  | 41.03%             | -47.14% |    -0.27 |       73 | 46.33%     | ok               |
|          30 | -28.07%  | 41.03%             | -51.45% |    -0.33 |       77 | 50.00%     | ok               |
|          20 | -33.58%  | 41.03%             | -55.94% |    -0.41 |       79 | 55.00%     | ok               |
|          50 | -31.48%  | 41.03%             | -45.97% |    -0.46 |       48 | 34.00%     | ok               |

## ICP-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 16.08%   | -74.69%            | -46.03% |     0.4  |       68 | 39.66%     | ok               |
|          35 | 2.29%    | -74.69%            | -51.96% |     0.25 |       66 | 34.48%     | ok               |
|          40 | 1.19%    | -74.69%            | -46.01% |     0.23 |       60 | 30.46%     | ok               |
|          20 | -27.11%  | -74.69%            | -69.58% |     0.06 |       79 | 47.89%     | ok               |
|          15 | -29.69%  | -74.69%            | -65.95% |     0.05 |       77 | 51.15%     | ok               |

## IEF Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -6.64%   | -2.68%             | -9.87%  |    -0.76 |       74 | 43.67%     | ok               |
|          15 | -7.92%   | -2.68%             | -10.72% |    -0.89 |       74 | 45.50%     | ok               |
|          40 | -8.92%   | -2.68%             | -10.81% |    -1.28 |       66 | 27.83%     | ok               |
|          25 | -10.84%  | -2.68%             | -12.13% |    -1.35 |       78 | 40.50%     | ok               |
|          45 | -9.34%   | -2.68%             | -10.99% |    -1.39 |       66 | 25.00%     | ok               |

## IEMG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -1.57%   | 30.99%             | -24.72% |     0.03 |       65 | 44.17%     | ok               |
|          20 | -4.27%   | 30.99%             | -25.62% |    -0.04 |       63 | 46.00%     | ok               |
|          30 | -4.54%   | 30.99%             | -25.45% |    -0.05 |       66 | 42.00%     | ok               |
|          35 | -5.19%   | 30.99%             | -23.57% |    -0.08 |       69 | 40.00%     | ok               |
|          40 | -9.94%   | 30.99%             | -20.21% |    -0.24 |       68 | 37.50%     | ok               |

## INJ-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 45.82%   | -61.38%            | -33.82% |     0.62 |       44 | 33.91%     | ok               |
|          35 | 28.51%   | -61.38%            | -48.59% |     0.49 |       56 | 37.16%     | ok               |
|          45 | 25.97%   | -61.38%            | -36.52% |     0.47 |       50 | 28.74%     | ok               |
|          30 | -4.77%   | -61.38%            | -64.25% |     0.21 |       56 | 40.04%     | ok               |
|          25 | -6.44%   | -61.38%            | -61.86% |     0.2  |       62 | 43.30%     | ok               |

## INTC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 108.30%  | 66.75%             | -49.32% |     0.88 |       60 | 36.00%     | ok               |
|          50 | 101.83%  | 66.75%             | -48.35% |     0.86 |       64 | 32.17%     | ok               |
|          40 | 55.89%   | 66.75%             | -55.86% |     0.62 |       72 | 40.50%     | ok               |
|          25 | 55.85%   | 66.75%             | -56.41% |     0.61 |       81 | 52.83%     | ok               |
|          20 | 56.03%   | 66.75%             | -52.47% |     0.61 |       82 | 57.00%     | ok               |

## INTU Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 8.58%    | -55.92%            | -29.51% |     0.27 |       67 | 27.17%     | ok               |
|          45 | 3.73%    | -55.92%            | -31.90% |     0.18 |       63 | 31.33%     | ok               |
|          35 | 3.27%    | -55.92%            | -38.00% |     0.18 |       67 | 40.83%     | ok               |
|          15 | -0.67%   | -55.92%            | -35.01% |     0.13 |       81 | 56.33%     | ok               |
|          25 | -2.08%   | -55.92%            | -31.20% |     0.11 |       69 | 50.33%     | ok               |

## ITA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 0.21%    | 56.43%             | -26.15% |     0.09 |       73 | 59.17%     | ok               |
|          30 | 0.42%    | 56.43%             | -22.33% |     0.09 |       72 | 46.83%     | ok               |
|          50 | -0.63%   | 56.43%             | -21.48% |     0.05 |       68 | 34.50%     | ok               |
|          35 | -4.86%   | 56.43%             | -22.44% |    -0.07 |       72 | 43.17%     | ok               |
|          20 | -5.89%   | 56.43%             | -26.56% |    -0.08 |       72 | 53.50%     | ok               |

## IWM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd    |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:-------|---------:|---------:|:-----------|:-----------------|
|          25 | 19.13%   | 18.29%             | -8.02% |     0.71 |       58 | 35.50%     | ok               |
|          20 | 14.20%   | 18.29%             | -9.67% |     0.54 |       70 | 36.83%     | ok               |
|          30 | 13.28%   | 18.29%             | -8.62% |     0.53 |       58 | 33.33%     | ok               |
|          40 | 11.21%   | 18.29%             | -8.58% |     0.51 |       44 | 28.00%     | ok               |
|          15 | 12.73%   | 18.29%             | -8.96% |     0.48 |       88 | 42.67%     | ok               |

## JNJ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 15.46%   | 62.58%             | -10.97% |     0.62 |       42 | 36.00%     | ok               |
|          15 | 9.58%    | 62.58%             | -18.02% |     0.36 |       62 | 54.17%     | ok               |
|          45 | 5.58%    | 62.58%             | -13.35% |     0.26 |       48 | 39.67%     | ok               |
|          40 | 5.51%    | 62.58%             | -14.77% |     0.25 |       54 | 44.00%     | ok               |
|          30 | 5.64%    | 62.58%             | -17.51% |     0.25 |       62 | 47.33%     | ok               |

## JPM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -0.33%   | 40.94%             | -15.90% |     0.05 |       50 | 30.33%     | ok               |
|          45 | -10.60%  | 40.94%             | -21.91% |    -0.3  |       54 | 33.00%     | ok               |
|          20 | -20.58%  | 40.94%             | -35.58% |    -0.44 |       88 | 49.33%     | ok               |
|          40 | -18.44%  | 40.94%             | -28.47% |    -0.54 |       68 | 36.67%     | ok               |
|          35 | -20.37%  | 40.94%             | -30.79% |    -0.59 |       82 | 40.67%     | ok               |

## KO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 22.01%   | 41.41%             | -9.09%  |     0.8  |       56 | 36.00%     | ok               |
|          30 | 22.63%   | 41.41%             | -8.64%  |     0.78 |       54 | 40.33%     | ok               |
|          35 | 20.49%   | 41.41%             | -8.73%  |     0.72 |       58 | 39.00%     | ok               |
|          25 | 16.66%   | 41.41%             | -10.61% |     0.6  |       60 | 43.00%     | ok               |
|          50 | 8.05%    | 41.41%             | -16.13% |     0.36 |       44 | 30.33%     | ok               |

## LDO-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 415.52%  | -78.02%            | -38.70% |     1.59 |       72 | 63.79%     | ok               |
|          20 | 298.80%  | -78.02%            | -41.80% |     1.41 |       73 | 59.20%     | ok               |
|          25 | 221.22%  | -78.02%            | -46.04% |     1.25 |       72 | 56.32%     | ok               |
|          30 | 145.16%  | -78.02%            | -47.94% |     1.06 |       70 | 50.96%     | ok               |
|          35 | 39.90%   | -78.02%            | -58.88% |     0.57 |       82 | 42.72%     | ok               |

## LIN Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -2.31%   | 13.01%             | -23.00% |    -0.01 |       64 | 48.00%     | ok               |
|          25 | -2.23%   | 13.01%             | -22.01% |    -0.01 |       71 | 45.00%     | ok               |
|          45 | -4.57%   | 13.01%             | -17.04% |    -0.13 |       46 | 25.33%     | ok               |
|          30 | -5.95%   | 13.01%             | -20.61% |    -0.14 |       72 | 42.00%     | ok               |
|          15 | -6.95%   | 13.01%             | -23.68% |    -0.16 |       72 | 51.17%     | ok               |

## LINK-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 34.89%   | -55.47%            | -34.16% |     0.56 |       54 | 31.61%     | ok               |
|          40 | 33.62%   | -55.47%            | -36.88% |     0.54 |       54 | 34.67%     | ok               |
|          50 | 28.72%   | -55.47%            | -28.65% |     0.51 |       50 | 25.67%     | ok               |
|          35 | 21.72%   | -55.47%            | -35.69% |     0.43 |       66 | 40.23%     | ok               |
|          30 | 14.95%   | -55.47%            | -35.01% |     0.37 |       74 | 44.64%     | ok               |

## LLY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -1.09%   | 66.02%             | -38.23% |     0.09 |       50 | 33.67%     | ok               |
|          15 | -8.70%   | 66.02%             | -48.12% |     0.01 |       68 | 59.17%     | ok               |
|          45 | -16.44%  | 66.02%             | -42.99% |    -0.2  |       60 | 37.67%     | ok               |
|          20 | -24.59%  | 66.02%             | -51.14% |    -0.3  |       77 | 53.83%     | ok               |
|          40 | -26.08%  | 66.02%             | -45.23% |    -0.39 |       70 | 41.00%     | ok               |

## LRCX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -5.27%   | 97.36%             | -56.69% |     0.19 |       80 | 54.17%     | ok               |
|          35 | -5.02%   | 97.36%             | -51.25% |     0.16 |       78 | 45.00%     | ok               |
|          20 | -10.13%  | 97.36%             | -56.46% |     0.13 |       83 | 50.33%     | ok               |
|          30 | -11.25%  | 97.36%             | -54.32% |     0.1  |       82 | 45.67%     | ok               |
|          25 | -20.11%  | 97.36%             | -56.42% |     0.02 |       82 | 48.17%     | ok               |

## LTC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 33.46%   | -56.37%            | -36.44% |     0.58 |       54 | 34.10%     | ok               |
|          35 | 34.69%   | -56.37%            | -34.94% |     0.57 |       64 | 44.25%     | ok               |
|          30 | 33.82%   | -56.37%            | -30.78% |     0.56 |       65 | 50.19%     | ok               |
|          25 | 31.40%   | -56.37%            | -34.22% |     0.53 |       63 | 52.87%     | ok               |
|          15 | 24.40%   | -56.37%            | -46.99% |     0.46 |       79 | 62.45%     | ok               |

## MCD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 6.29%    | 14.34%             | -21.77% |     0.27 |       75 | 42.17%     | ok               |
|          50 | 4.68%    | 14.34%             | -10.05% |     0.25 |       52 | 25.83%     | ok               |
|          35 | 4.84%    | 14.34%             | -17.53% |     0.23 |       69 | 38.67%     | ok               |
|          25 | 2.19%    | 14.34%             | -23.51% |     0.13 |       75 | 45.17%     | ok               |
|          20 | -1.19%   | 14.34%             | -24.55% |     0.03 |       78 | 48.50%     | ok               |

## META Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -15.79%  | 45.37%             | -38.63% |    -0.2  |       62 | 33.00%     | ok               |
|          45 | -17.92%  | 45.37%             | -37.10% |    -0.24 |       62 | 37.50%     | ok               |
|          40 | -21.08%  | 45.37%             | -40.49% |    -0.28 |       66 | 41.00%     | ok               |
|          35 | -32.32%  | 45.37%             | -40.80% |    -0.52 |       79 | 46.50%     | ok               |
|          30 | -36.98%  | 45.37%             | -44.69% |    -0.6  |       74 | 48.83%     | ok               |

## MPC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 19.12%   | 100.70%            | -19.02% |     0.43 |       54 | 41.67%     | ok               |
|          40 | 17.16%   | 100.70%            | -20.88% |     0.39 |       64 | 48.33%     | ok               |
|          35 | 16.33%   | 100.70%            | -31.08% |     0.38 |       70 | 51.00%     | ok               |
|          45 | 15.10%   | 100.70%            | -20.23% |     0.37 |       60 | 45.67%     | ok               |
|          30 | 11.57%   | 100.70%            | -33.74% |     0.31 |       70 | 53.50%     | ok               |

## MRK Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -11.98%  | 10.44%             | -25.63% |    -0.14 |       76 | 51.67%     | ok               |
|          25 | -15.04%  | 10.44%             | -31.07% |    -0.22 |       70 | 45.33%     | ok               |
|          20 | -19.21%  | 10.44%             | -29.34% |    -0.32 |       75 | 48.67%     | ok               |
|          50 | -16.04%  | 10.44%             | -23.01% |    -0.34 |       58 | 29.67%     | ok               |
|          45 | -18.12%  | 10.44%             | -25.38% |    -0.37 |       59 | 33.00%     | ok               |

## MS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 8.22%    | 54.92%             | -21.03% |     0.28 |       64 | 38.67%     | ok               |
|          15 | 4.05%    | 54.92%             | -22.02% |     0.18 |       74 | 56.50%     | ok               |
|          20 | 1.73%    | 54.92%             | -25.68% |     0.13 |       73 | 52.33%     | ok               |
|          30 | -0.94%   | 54.92%             | -27.79% |     0.07 |       73 | 47.50%     | ok               |
|          35 | -2.12%   | 54.92%             | -29.07% |     0.03 |       72 | 44.00%     | ok               |

## MSFT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | -15.64%  | 2.34%              | -21.59% |    -0.37 |       68 | 34.67%     | ok               |
|          35 | -22.21%  | 2.34%              | -32.90% |    -0.47 |       75 | 45.17%     | ok               |
|          30 | -24.06%  | 2.34%              | -35.55% |    -0.49 |       83 | 49.67%     | ok               |
|          50 | -19.78%  | 2.34%              | -24.51% |    -0.53 |       58 | 29.83%     | ok               |
|          40 | -23.45%  | 2.34%              | -32.29% |    -0.54 |       71 | 38.83%     | ok               |

## MU Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 95.71%   | 588.37%            | -61.12% |     0.81 |       60 | 46.17%     | ok               |
|          45 | 84.18%   | 588.37%            | -62.28% |     0.77 |       62 | 43.33%     | ok               |
|          30 | 77.26%   | 588.37%            | -64.76% |     0.72 |       55 | 51.17%     | ok               |
|          35 | 72.36%   | 588.37%            | -65.13% |     0.7  |       67 | 48.83%     | ok               |
|          15 | 76.27%   | 588.37%            | -61.96% |     0.7  |       60 | 58.83%     | ok               |

## NEAR-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 146.51%  | -11.93%            | -37.85% |     1.12 |       28 | 21.84%     | ok               |
|          40 | 141.09%  | -11.93%            | -43.54% |     1.04 |       44 | 31.42%     | ok               |
|          30 | 118.61%  | -11.93%            | -46.60% |     0.93 |       69 | 44.25%     | ok               |
|          45 | 109.22%  | -11.93%            | -48.45% |     0.92 |       46 | 27.20%     | ok               |
|          35 | 88.89%   | -11.93%            | -52.37% |     0.82 |       66 | 36.59%     | ok               |

## NEM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -21.05%  | 126.37%            | -42.08% |    -0.12 |       70 | 57.50%     | ok               |
|          20 | -21.24%  | 126.37%            | -36.55% |    -0.14 |       77 | 52.50%     | ok               |
|          50 | -26.20%  | 126.37%            | -35.31% |    -0.31 |       50 | 35.83%     | ok               |
|          25 | -33.27%  | 126.37%            | -44.29% |    -0.38 |       74 | 50.17%     | ok               |
|          30 | -39.12%  | 126.37%            | -43.83% |    -0.52 |       78 | 47.83%     | ok               |

## NFLX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 19.48%   | -6.31%             | -20.78% |     0.52 |       52 | 36.33%     | ok               |
|          50 | 16.32%   | -6.31%             | -16.28% |     0.48 |       40 | 28.33%     | ok               |
|          35 | 14.09%   | -6.31%             | -18.30% |     0.39 |       82 | 41.67%     | ok               |
|          15 | 10.23%   | -6.31%             | -26.59% |     0.29 |       76 | 63.00%     | ok               |
|          45 | 7.18%    | -6.31%             | -18.06% |     0.26 |       54 | 32.17%     | ok               |

## NKE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -26.28%  | -51.66%            | -32.70% |    -0.5  |       67 | 30.17%     | ok               |
|          35 | -38.83%  | -51.66%            | -42.13% |    -0.77 |       75 | 37.00%     | ok               |
|          25 | -47.09%  | -51.66%            | -50.18% |    -0.8  |       89 | 50.33%     | ok               |
|          20 | -48.31%  | -51.66%            | -48.28% |    -0.81 |       90 | 53.17%     | ok               |
|          50 | -25.77%  | -51.66%            | -36.26% |    -0.82 |       48 | 17.33%     | ok               |

## NOW Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 8.47%    | -52.95%            | -52.56% |     0.3  |       79 | 60.67%     | ok               |
|          20 | 4.25%    | -52.95%            | -49.77% |     0.26 |       73 | 57.17%     | ok               |
|          30 | 0.47%    | -52.95%            | -42.66% |     0.21 |       75 | 50.83%     | ok               |
|          25 | -7.38%   | -52.95%            | -47.93% |     0.13 |       69 | 54.50%     | ok               |
|          35 | -13.17%  | -52.95%            | -48.24% |     0.04 |       78 | 46.00%     | ok               |

## NVDA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 6.89%    | 6.57%              | -38.53% |     0.29 |       70 | 52.32%     | ok               |
|          25 | -2.81%   | 6.57%              | -44.52% |     0.18 |       77 | 49.29%     | ok               |
|          30 | -3.48%   | 6.57%              | -43.72% |     0.17 |       78 | 46.61%     | ok               |
|          15 | -4.92%   | 6.57%              | -47.95% |     0.16 |       77 | 56.25%     | ok               |
|          35 | -16.66%  | 6.57%              | -51.29% |    -0.01 |       84 | 43.93%     | ok               |

## OP-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 89.98%   | -90.57%            | -28.24% |     1.02 |       38 | 17.24%     | ok               |
|          50 | 57.21%   | -90.57%            | -30.63% |     0.85 |       34 | 12.07%     | ok               |
|          40 | 64.71%   | -90.57%            | -43.68% |     0.79 |       44 | 25.48%     | ok               |
|          35 | 10.64%   | -90.57%            | -56.85% |     0.32 |       54 | 30.46%     | ok               |
|          30 | -0.57%   | -90.57%            | -59.17% |     0.23 |       68 | 37.36%     | ok               |

## ORCL Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 144.71%  | -28.46%            | -39.54% |     1.04 |       69 | 59.00%     | ok               |
|          45 | 96.80%   | -28.46%            | -32.35% |     0.92 |       56 | 37.33%     | ok               |
|          25 | 95.76%   | -28.46%            | -33.21% |     0.85 |       61 | 51.83%     | ok               |
|          20 | 92.00%   | -28.46%            | -34.70% |     0.82 |       70 | 54.83%     | ok               |
|          35 | 86.50%   | -28.46%            | -31.95% |     0.82 |       62 | 46.00%     | ok               |

## OXY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 13.21%   | -18.83%            | -28.48% |     0.33 |       67 | 45.00%     | ok               |
|          35 | 9.50%    | -18.83%            | -26.37% |     0.28 |       70 | 39.83%     | ok               |
|          25 | -2.27%   | -18.83%            | -38.51% |     0.09 |       75 | 48.67%     | ok               |
|          40 | -3.82%   | -18.83%            | -28.30% |     0.04 |       58 | 36.17%     | ok               |
|          50 | -4.69%   | -18.83%            | -26.34% |     0.01 |       48 | 29.17%     | ok               |

## PEP Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 15.36%   | -18.83%            | -11.91% |     0.61 |       48 | 29.33%     | ok               |
|          45 | 4.30%    | -18.83%            | -14.50% |     0.21 |       56 | 32.17%     | ok               |
|          35 | 1.33%    | -18.83%            | -21.42% |     0.11 |       75 | 40.33%     | ok               |
|          30 | -0.31%   | -18.83%            | -21.35% |     0.06 |       77 | 45.17%     | ok               |
|          40 | -2.33%   | -18.83%            | -18.04% |    -0.03 |       66 | 35.33%     | ok               |

## PEPE-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -49.96%  | -71.08%            | -67.67% |    -0.16 |       77 | 63.41%     | ok               |
|          20 | -47.58%  | -71.08%            | -67.73% |    -0.2  |       83 | 59.20%     | ok               |
|          30 | -48.15%  | -71.08%            | -69.21% |    -0.27 |       77 | 48.66%     | ok               |
|          25 | -58.16%  | -71.08%            | -72.80% |    -0.43 |       89 | 53.64%     | ok               |
|          35 | -55.18%  | -71.08%            | -69.70% |    -0.49 |       70 | 44.25%     | ok               |

## PFE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -17.90%  | -7.36%             | -29.60% |    -0.61 |       42 | 19.33%     | ok               |
|          45 | -23.00%  | -7.36%             | -30.53% |    -0.73 |       54 | 22.83%     | ok               |
|          40 | -26.74%  | -7.36%             | -35.09% |    -0.84 |       78 | 28.17%     | ok               |
|          35 | -33.79%  | -7.36%             | -40.92% |    -1.06 |       88 | 34.67%     | ok               |
|          30 | -40.60%  | -7.36%             | -46.97% |    -1.28 |       83 | 37.67%     | ok               |

## PG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -2.15%   | 3.49%              | -19.77% |    -0.02 |       50 | 32.50%     | ok               |
|          35 | -5.49%   | 3.49%              | -18.66% |    -0.14 |       58 | 36.00%     | ok               |
|          45 | -10.45%  | 3.49%              | -21.69% |    -0.36 |       50 | 30.17%     | ok               |
|          30 | -12.30%  | 3.49%              | -23.32% |    -0.38 |       57 | 39.17%     | ok               |
|          25 | -13.81%  | 3.49%              | -24.63% |    -0.43 |       67 | 40.50%     | ok               |

## PM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | -13.32%  | 60.76%             | -35.28% |    -0.24 |       84 | 43.00%     | ok               |
|          30 | -16.04%  | 60.76%             | -38.30% |    -0.29 |       79 | 46.50%     | ok               |
|          20 | -17.35%  | 60.76%             | -37.08% |    -0.31 |       85 | 51.83%     | ok               |
|          50 | -15.03%  | 60.76%             | -36.94% |    -0.34 |       66 | 34.00%     | ok               |
|          45 | -17.32%  | 60.76%             | -39.97% |    -0.39 |       70 | 36.50%     | ok               |

## POL-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 43.31%   | -75.16%            | -45.53% |     0.6  |       75 | 57.28%     | ok               |
|          30 | 39.04%   | -75.16%            | -45.53% |     0.57 |       83 | 52.11%     | ok               |
|          20 | 27.45%   | -75.16%            | -48.58% |     0.48 |       84 | 61.11%     | ok               |
|          15 | 23.84%   | -75.16%            | -48.61% |     0.45 |       87 | 66.09%     | ok               |
|          40 | 18.12%   | -75.16%            | -35.54% |     0.4  |       62 | 34.29%     | ok               |

## QCOM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -20.59%  | -15.42%            | -48.54% |    -0.09 |       71 | 42.00%     | ok               |
|          20 | -26.43%  | -15.42%            | -48.40% |    -0.18 |       67 | 45.33%     | ok               |
|          35 | -27.29%  | -15.42%            | -44.11% |    -0.23 |       79 | 37.67%     | ok               |
|          15 | -35.32%  | -15.42%            | -52.43% |    -0.32 |       69 | 48.00%     | ok               |
|          30 | -35.78%  | -15.42%            | -50.90% |    -0.37 |       77 | 40.17%     | ok               |

## QQQ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 8.49%    | 37.87%             | -17.16% |     0.28 |       73 | 51.33%     | ok               |
|          25 | 1.81%    | 37.87%             | -14.05% |     0.13 |       65 | 44.67%     | ok               |
|          20 | 0.59%    | 37.87%             | -14.88% |     0.11 |       77 | 47.83%     | ok               |
|          30 | -3.35%   | 37.87%             | -15.84% |     0    |       74 | 42.50%     | ok               |
|          35 | -16.74%  | 37.87%             | -18.29% |    -0.39 |       82 | 38.17%     | ok               |

## RENDER-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 63.02%   | -74.26%            | -44.97% |     0.7  |       84 | 63.98%     | ok               |
|          20 | 45.90%   | -74.26%            | -51.80% |     0.61 |       91 | 59.77%     | ok               |
|          25 | 12.36%   | -74.26%            | -51.59% |     0.38 |       89 | 54.02%     | ok               |
|          30 | -33.52%  | -74.26%            | -56.14% |    -0.12 |       94 | 48.28%     | ok               |
|          40 | -41.02%  | -74.26%            | -56.79% |    -0.34 |       84 | 34.67%     | ok               |

## RTX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 15.91%   | 80.78%             | -18.59% |     0.42 |       64 | 55.00%     | ok               |
|          20 | 15.99%   | 80.78%             | -18.66% |     0.42 |       72 | 57.50%     | ok               |
|          15 | 10.58%   | 80.78%             | -19.55% |     0.31 |       65 | 60.50%     | ok               |
|          30 | 9.00%    | 80.78%             | -16.99% |     0.29 |       73 | 52.00%     | ok               |
|          50 | 3.53%    | 80.78%             | -18.42% |     0.18 |       62 | 38.67%     | ok               |

## SBUX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 7.11%    | 42.43%             | -25.43% |     0.25 |       56 | 32.83%     | ok               |
|          50 | 6.67%    | 42.43%             | -25.13% |     0.25 |       46 | 24.17%     | ok               |
|          25 | 6.87%    | 42.43%             | -23.55% |     0.24 |       61 | 41.83%     | ok               |
|          45 | 5.65%    | 42.43%             | -27.26% |     0.22 |       58 | 28.33%     | ok               |
|          35 | -0.72%   | 42.43%             | -26.54% |     0.08 |       66 | 36.67%     | ok               |

## SCHW Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -2.55%   | 37.44%             | -29.24% |     0.03 |       73 | 52.00%     | ok               |
|          25 | -3.19%   | 37.44%             | -28.76% |     0.02 |       65 | 50.33%     | ok               |
|          45 | -3.59%   | 37.44%             | -16.53% |    -0.04 |       60 | 31.67%     | ok               |
|          15 | -9.22%   | 37.44%             | -31.37% |    -0.12 |       82 | 56.17%     | ok               |
|          50 | -5.90%   | 37.44%             | -13.28% |    -0.16 |       60 | 28.67%     | ok               |

## SHIB-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 12.11%   | -76.56%            | -41.39% |     0.34 |       76 | 69.54%     | ok               |
|          20 | -2.64%   | -76.56%            | -45.34% |     0.19 |       76 | 63.79%     | ok               |
|          35 | -17.91%  | -76.56%            | -40.22% |    -0.07 |       73 | 45.79%     | ok               |
|          25 | -24.14%  | -76.56%            | -44.41% |    -0.12 |       80 | 59.20%     | ok               |
|          30 | -25.86%  | -76.56%            | -46.16% |    -0.17 |       77 | 53.07%     | ok               |

## SHY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd    |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:-------|---------:|---------:|:-----------|:-----------------|
|          30 | -1.84%   | -0.69%             | -3.18% |    -0.61 |       54 | 38.83%     | ok               |
|          40 | -2.19%   | -0.69%             | -3.58% |    -0.76 |       58 | 35.00%     | ok               |
|          35 | -2.37%   | -0.69%             | -3.49% |    -0.8  |       56 | 36.67%     | ok               |
|          45 | -2.23%   | -0.69%             | -3.43% |    -0.84 |       56 | 28.50%     | ok               |
|          50 | -2.23%   | -0.69%             | -3.40% |    -0.89 |       46 | 24.50%     | ok               |

## SKY-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -41.53%  | -46.00%            | -65.72% |    -0.35 |       81 | 57.66%     | ok               |
|          35 | -36.56%  | -46.00%            | -60.94% |    -0.36 |       78 | 39.08%     | ok               |
|          30 | -40.88%  | -46.00%            | -63.60% |    -0.41 |       87 | 47.13%     | ok               |
|          40 | -42.27%  | -46.00%            | -63.28% |    -0.51 |       66 | 35.63%     | ok               |
|          25 | -47.03%  | -46.00%            | -66.89% |    -0.51 |       80 | 50.19%     | ok               |

## SLB Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 1.33%    | -11.51%            | -25.36% |     0.13 |       62 | 32.33%     | ok               |
|          40 | -4.66%   | -11.51%            | -28.43% |     0.01 |       54 | 35.17%     | ok               |
|          50 | -9.48%   | -11.51%            | -27.36% |    -0.14 |       52 | 26.50%     | ok               |
|          35 | -22.13%  | -11.51%            | -44.49% |    -0.34 |       74 | 42.83%     | ok               |
|          25 | -32.40%  | -11.51%            | -52.42% |    -0.53 |       87 | 54.00%     | ok               |

## SLV Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 63.27%   | 48.56%             | -28.72% |     0.81 |       52 | 32.83%     | ok               |
|          45 | 60.36%   | 48.56%             | -31.33% |     0.78 |       61 | 34.67%     | ok               |
|          40 | 58.56%   | 48.56%             | -34.28% |     0.76 |       63 | 36.67%     | ok               |
|          20 | 56.87%   | 48.56%             | -38.05% |     0.72 |       68 | 48.17%     | ok               |
|          35 | 46.58%   | 48.56%             | -37.86% |     0.66 |       74 | 40.00%     | ok               |

## SMH Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 60.59%   | 75.38%             | -31.01% |     0.79 |       49 | 46.17%     | ok               |
|          25 | 46.07%   | 75.38%             | -32.92% |     0.68 |       46 | 44.67%     | ok               |
|          30 | 41.38%   | 75.38%             | -33.97% |     0.63 |       52 | 43.17%     | ok               |
|          35 | 25.11%   | 75.38%             | -34.34% |     0.47 |       62 | 40.67%     | ok               |
|          45 | 23.65%   | 75.38%             | -33.16% |     0.47 |       54 | 34.33%     | ok               |

## SNX-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 29.26%   | -83.32%            | -41.29% |     0.52 |       52 | 29.50%     | ok               |
|          20 | 26.44%   | -83.32%            | -53.03% |     0.48 |       71 | 45.40%     | ok               |
|          40 | 18.87%   | -83.32%            | -29.01% |     0.42 |       48 | 24.71%     | ok               |
|          15 | 6.33%    | -83.32%            | -54.74% |     0.3  |       74 | 50.19%     | ok               |
|          30 | 3.66%    | -83.32%            | -50.74% |     0.25 |       60 | 35.82%     | ok               |

## SOL-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 61.42%   | -65.57%            | -39.74% |     0.77 |       56 | 41.57%     | ok               |
|          35 | 33.35%   | -65.57%            | -43.70% |     0.54 |       70 | 48.28%     | ok               |
|          15 | 25.45%   | -65.57%            | -46.84% |     0.47 |       75 | 66.28%     | ok               |
|          45 | 21.11%   | -65.57%            | -46.83% |     0.43 |       56 | 34.29%     | ok               |
|          20 | 16.90%   | -65.57%            | -44.99% |     0.4  |       72 | 61.30%     | ok               |

## SOXX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 44.64%   | 72.83%             | -39.65% |     0.64 |       58 | 44.00%     | ok               |
|          30 | 40.63%   | 72.83%             | -40.14% |     0.61 |       60 | 41.83%     | ok               |
|          35 | 39.25%   | 72.83%             | -38.43% |     0.6  |       60 | 39.50%     | ok               |
|          20 | 33.72%   | 72.83%             | -38.67% |     0.54 |       63 | 44.83%     | ok               |
|          40 | 23.79%   | 72.83%             | -40.71% |     0.45 |       56 | 36.67%     | ok               |

## SPY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 6.99%    | 29.54%             | -14.25% |     0.29 |       64 | 48.67%     | ok               |
|          15 | 4.39%    | 29.54%             | -16.80% |     0.2  |       70 | 51.67%     | ok               |
|          25 | 1.10%    | 29.54%             | -15.22% |     0.1  |       62 | 47.67%     | ok               |
|          30 | -3.84%   | 29.54%             | -16.47% |    -0.07 |       65 | 45.17%     | ok               |
|          35 | -7.12%   | 29.54%             | -16.53% |    -0.21 |       63 | 41.50%     | ok               |

## SUSHI-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -29.21%  | -82.55%            | -40.29% |    -0.33 |       68 | 18.20%     | ok               |
|          15 | -52.69%  | -82.55%            | -79.47% |    -0.35 |       89 | 59.20%     | ok               |
|          20 | -59.76%  | -82.55%            | -78.87% |    -0.57 |       90 | 54.41%     | ok               |
|          25 | -58.71%  | -82.55%            | -78.49% |    -0.59 |       84 | 51.15%     | ok               |
|          30 | -59.36%  | -82.55%            | -78.98% |    -0.63 |       91 | 47.51%     | ok               |

## T Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 61.63%   | 17.51%             | -15.08% |     1.01 |       76 | 66.00%     | ok               |
|          20 | 59.18%   | 17.51%             | -18.13% |     1.01 |       70 | 61.33%     | ok               |
|          25 | 57.33%   | 17.51%             | -17.66% |     0.99 |       70 | 58.67%     | ok               |
|          30 | 53.12%   | 17.51%             | -17.01% |     0.96 |       68 | 56.00%     | ok               |
|          35 | 35.10%   | 17.51%             | -14.49% |     0.73 |       76 | 50.83%     | ok               |

## TGT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 1.99%    | 11.33%             | -27.74% |     0.15 |       82 | 47.50%     | ok               |
|          30 | -3.31%   | 11.33%             | -30.20% |     0.03 |       58 | 39.67%     | ok               |
|          15 | -5.84%   | 11.33%             | -27.10% |     0.01 |       68 | 52.50%     | ok               |
|          25 | -5.22%   | 11.33%             | -31.92% |    -0.01 |       66 | 42.67%     | ok               |
|          45 | -4.58%   | 11.33%             | -22.53% |    -0.02 |       46 | 31.50%     | ok               |

## TIA-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -21.21%  | -87.80%            | -66.82% |     0.15 |       90 | 60.15%     | ok               |
|          25 | -33.69%  | -87.80%            | -69.36% |    -0.04 |       86 | 48.28%     | ok               |
|          35 | -26.28%  | -87.80%            | -66.58% |    -0.06 |       72 | 36.21%     | ok               |
|          20 | -41.92%  | -87.80%            | -68.67% |    -0.11 |       88 | 54.02%     | ok               |
|          45 | -27.26%  | -87.80%            | -60.64% |    -0.18 |       56 | 22.41%     | ok               |

## TLT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -7.14%   | -10.76%            | -11.47% |    -0.74 |       34 | 18.00%     | ok               |
|          45 | -13.63%  | -10.76%            | -14.92% |    -1.34 |       46 | 22.00%     | ok               |
|          40 | -16.46%  | -10.76%            | -18.39% |    -1.4  |       52 | 27.17%     | ok               |
|          35 | -18.72%  | -10.76%            | -21.31% |    -1.49 |       66 | 31.33%     | ok               |
|          30 | -22.68%  | -10.76%            | -24.66% |    -1.59 |       78 | 37.50%     | ok               |

## TMO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 41.04%   | 13.10%             | -8.17%  |     0.92 |       50 | 35.00%     | ok               |
|          45 | 35.80%   | 13.10%             | -9.69%  |     0.8  |       52 | 39.67%     | ok               |
|          35 | 37.70%   | 13.10%             | -13.84% |     0.76 |       63 | 49.00%     | ok               |
|          20 | 40.24%   | 13.10%             | -22.89% |     0.74 |       72 | 60.50%     | ok               |
|          15 | 38.70%   | 13.10%             | -28.16% |     0.71 |       70 | 63.83%     | ok               |

## TMUS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -2.11%   | -9.96%             | -41.04% |     0.07 |       68 | 58.83%     | ok               |
|          30 | -2.92%   | -9.96%             | -33.05% |     0.04 |       72 | 45.67%     | ok               |
|          20 | -6.86%   | -9.96%             | -39.79% |    -0.03 |       72 | 53.00%     | ok               |
|          25 | -8.52%   | -9.96%             | -39.29% |    -0.07 |       75 | 48.83%     | ok               |
|          50 | -7.20%   | -9.96%             | -32.38% |    -0.13 |       54 | 31.33%     | ok               |

## TRX-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 21.82%   | -7.23%             | -21.53% |     0.64 |       58 | 52.30%     | ok               |
|          35 | 21.34%   | -7.23%             | -20.38% |     0.64 |       58 | 49.43%     | ok               |
|          40 | 20.49%   | -7.23%             | -19.01% |     0.64 |       54 | 42.15%     | ok               |
|          20 | 19.65%   | -7.23%             | -24.64% |     0.56 |       57 | 59.20%     | ok               |
|          25 | 16.02%   | -7.23%             | -25.59% |     0.5  |       62 | 55.75%     | ok               |

## TSLA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 25.52%   | 64.62%             | -25.80% |     0.46 |       60 | 27.50%     | ok               |
|          40 | 7.69%    | 64.62%             | -39.30% |     0.27 |       59 | 32.33%     | ok               |
|          45 | -9.44%   | 64.62%             | -41.62% |     0.06 |       65 | 29.83%     | ok               |
|          35 | -27.79%  | 64.62%             | -49.84% |    -0.17 |       70 | 34.67%     | ok               |
|          25 | -40.90%  | 64.62%             | -50.12% |    -0.36 |       68 | 41.83%     | ok               |

## TXN Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 3.45%    | 32.82%             | -43.40% |     0.18 |       64 | 31.00%     | ok               |
|          35 | -14.15%  | 32.82%             | -41.54% |    -0.09 |       84 | 44.17%     | ok               |
|          20 | -22.46%  | 32.82%             | -36.63% |    -0.17 |       74 | 54.50%     | ok               |
|          40 | -19.40%  | 32.82%             | -42.19% |    -0.19 |       78 | 41.67%     | ok               |
|          15 | -24.23%  | 32.82%             | -37.48% |    -0.19 |       79 | 58.83%     | ok               |

## UNH Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 27.04%   | -39.28%            | -25.54% |     0.49 |       70 | 47.67%     | ok               |
|          35 | 26.26%   | -39.28%            | -25.77% |     0.49 |       65 | 42.83%     | ok               |
|          15 | 24.81%   | -39.28%            | -26.07% |     0.46 |       78 | 62.67%     | ok               |
|          20 | 22.54%   | -39.28%            | -26.96% |     0.43 |       73 | 56.33%     | ok               |
|          50 | 20.67%   | -39.28%            | -35.79% |     0.43 |       52 | 29.17%     | ok               |

## UNI-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 138.73%  | -55.18%            | -22.21% |     1.16 |       52 | 27.59%     | ok               |
|          45 | 105.05%  | -55.18%            | -30.17% |     0.95 |       60 | 35.44%     | ok               |
|          40 | 68.52%   | -55.18%            | -43.84% |     0.75 |       68 | 42.34%     | ok               |
|          35 | 58.36%   | -55.18%            | -48.64% |     0.68 |       68 | 47.89%     | ok               |
|          25 | 21.43%   | -55.18%            | -62.04% |     0.46 |       82 | 57.28%     | ok               |

## UPS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -11.86%  | -14.55%            | -27.27% |    -0.11 |       79 | 52.17%     | ok               |
|          15 | -14.76%  | -14.55%            | -29.18% |    -0.17 |       81 | 55.67%     | ok               |
|          50 | -14.07%  | -14.55%            | -24.11% |    -0.24 |       46 | 25.67%     | ok               |
|          25 | -18.52%  | -14.55%            | -29.96% |    -0.27 |       72 | 48.67%     | ok               |
|          40 | -17.01%  | -14.55%            | -25.98% |    -0.27 |       62 | 35.00%     | ok               |

## USO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 7.40%    | 67.27%             | -38.14% |     0.25 |       74 | 37.83%     | ok               |
|          45 | 6.69%    | 67.27%             | -32.70% |     0.24 |       48 | 24.50%     | ok               |
|          15 | 4.14%    | 67.27%             | -34.65% |     0.21 |       67 | 41.67%     | ok               |
|          25 | -0.50%   | 67.27%             | -39.17% |     0.14 |       68 | 35.17%     | ok               |
|          50 | -4.92%   | 67.27%             | -30.14% |     0.05 |       52 | 23.00%     | ok               |

## VEA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 3.90%    | 31.40%             | -14.38% |     0.2  |       58 | 49.50%     | ok               |
|          20 | 0.38%    | 31.40%             | -14.91% |     0.07 |       59 | 46.50%     | ok               |
|          25 | -4.57%   | 31.40%             | -16.00% |    -0.14 |       61 | 44.50%     | ok               |
|          30 | -5.63%   | 31.40%             | -16.39% |    -0.19 |       64 | 40.33%     | ok               |
|          35 | -7.68%   | 31.40%             | -16.67% |    -0.29 |       52 | 37.83%     | ok               |

## VIXY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -58.68%  | -55.63%            | -71.11% |    -0.67 |       38 | 9.17%      | ok               |
|          45 | -67.54%  | -55.63%            | -77.30% |    -0.87 |       58 | 14.17%     | ok               |
|          40 | -74.52%  | -55.63%            | -82.18% |    -1    |       72 | 18.17%     | ok               |
|          30 | -84.77%  | -55.63%            | -91.74% |    -1.14 |      104 | 32.50%     | ok               |
|          35 | -81.46%  | -55.63%            | -86.25% |    -1.16 |       98 | 24.83%     | ok               |

## VNQ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -13.24%  | 7.71%              | -22.16% |    -0.51 |       72 | 42.33%     | ok               |
|          20 | -14.92%  | 7.71%              | -23.83% |    -0.56 |       72 | 45.67%     | ok               |
|          15 | -15.83%  | 7.71%              | -24.73% |    -0.59 |       67 | 47.00%     | ok               |
|          50 | -12.39%  | 7.71%              | -19.38% |    -0.6  |       44 | 22.17%     | ok               |
|          45 | -13.51%  | 7.71%              | -21.27% |    -0.63 |       56 | 25.00%     | ok               |

## VTI Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 6.21%    | 29.29%             | -13.96% |     0.26 |       65 | 49.50%     | ok               |
|          15 | -1.65%   | 29.29%             | -15.70% |     0.01 |       68 | 52.00%     | ok               |
|          25 | -5.93%   | 29.29%             | -16.10% |    -0.14 |       59 | 47.67%     | ok               |
|          30 | -15.46%  | 29.29%             | -20.67% |    -0.54 |       71 | 45.33%     | ok               |
|          35 | -14.64%  | 29.29%             | -20.89% |    -0.55 |       66 | 41.50%     | ok               |

## VWO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -6.44%   | 21.25%             | -25.84% |    -0.14 |       67 | 44.83%     | ok               |
|          15 | -7.12%   | 21.25%             | -23.70% |    -0.15 |       72 | 47.00%     | ok               |
|          45 | -12.37%  | 21.25%             | -23.20% |    -0.4  |       56 | 31.67%     | ok               |
|          40 | -13.19%  | 21.25%             | -23.50% |    -0.43 |       66 | 34.50%     | ok               |
|          30 | -14.87%  | 21.25%             | -25.04% |    -0.46 |       78 | 40.50%     | ok               |

## VZ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 4.25%    | 21.50%             | -12.96% |     0.21 |       54 | 28.17%     | ok               |
|          25 | -11.11%  | 21.50%             | -26.32% |    -0.24 |       79 | 47.17%     | ok               |
|          20 | -14.60%  | 21.50%             | -35.02% |    -0.24 |       76 | 52.17%     | ok               |
|          35 | -12.73%  | 21.50%             | -26.97% |    -0.36 |       62 | 38.67%     | ok               |
|          45 | -12.44%  | 21.50%             | -26.23% |    -0.36 |       70 | 32.50%     | ok               |

## WFC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | -10.82%  | 23.85%             | -27.31% |    -0.17 |       75 | 42.67%     | ok               |
|          50 | -8.60%   | 23.85%             | -20.08% |    -0.22 |       54 | 32.17%     | ok               |
|          20 | -17.04%  | 23.85%             | -33.14% |    -0.23 |       80 | 55.50%     | ok               |
|          45 | -13.87%  | 23.85%             | -25.74% |    -0.36 |       56 | 35.67%     | ok               |
|          30 | -20.92%  | 23.85%             | -32.74% |    -0.37 |       90 | 47.67%     | ok               |

## WIF-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 45.76%   | -89.61%            | -44.43% |     0.59 |       71 | 53.26%     | ok               |
|          25 | 13.64%   | -89.61%            | -46.93% |     0.39 |       69 | 49.43%     | ok               |
|          15 | 4.53%    | -89.61%            | -49.77% |     0.34 |       83 | 56.70%     | ok               |
|          30 | -5.15%   | -89.61%            | -55.25% |     0.24 |       68 | 46.36%     | ok               |
|          35 | -5.41%   | -89.61%            | -59.03% |     0.19 |       66 | 39.85%     | ok               |

## WMT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 33.80%   | 75.09%             | -14.82% |     0.97 |       42 | 36.17%     | ok               |
|          50 | 31.69%   | 75.09%             | -12.87% |     0.96 |       34 | 33.50%     | ok               |
|          35 | 28.30%   | 75.09%             | -18.90% |     0.79 |       62 | 44.00%     | ok               |
|          40 | 25.04%   | 75.09%             | -19.17% |     0.74 |       52 | 38.17%     | ok               |
|          15 | 9.80%    | 75.09%             | -26.82% |     0.3  |       82 | 58.50%     | ok               |

## XBI Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 0.60%    | 54.38%             | -16.08% |     0.09 |       54 | 32.50%     | ok               |
|          45 | -0.11%   | 54.38%             | -17.35% |     0.07 |       50 | 30.17%     | ok               |
|          35 | -8.70%   | 54.38%             | -20.38% |    -0.16 |       62 | 35.17%     | ok               |
|          50 | -8.60%   | 54.38%             | -18.20% |    -0.18 |       48 | 27.17%     | ok               |
|          30 | -10.60%  | 54.38%             | -21.53% |    -0.21 |       64 | 36.67%     | ok               |

## XLB Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -5.85%   | 9.28%              | -17.39% |    -0.15 |       54 | 29.17%     | ok               |
|          50 | -7.75%   | 9.28%              | -17.13% |    -0.24 |       44 | 24.33%     | ok               |
|          15 | -10.50%  | 9.28%              | -22.48% |    -0.28 |       65 | 44.33%     | ok               |
|          35 | -9.39%   | 9.28%              | -20.65% |    -0.28 |       56 | 32.33%     | ok               |
|          25 | -11.58%  | 9.28%              | -19.78% |    -0.34 |       61 | 39.17%     | ok               |

## XLC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 1.81%    | 32.49%             | -12.48% |     0.13 |       62 | 34.67%     | ok               |
|          30 | 0.72%    | 32.49%             | -12.33% |     0.09 |       59 | 46.67%     | ok               |
|          25 | 0.56%    | 32.49%             | -15.42% |     0.08 |       62 | 48.67%     | ok               |
|          45 | -1.06%   | 32.49%             | -13.21% |     0.01 |       58 | 37.50%     | ok               |
|          20 | -3.87%   | 32.49%             | -15.26% |    -0.06 |       69 | 50.83%     | ok               |

## XLE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 2.84%    | 26.83%             | -28.77% |     0.16 |       75 | 49.17%     | ok               |
|          50 | -0.76%   | 26.83%             | -25.98% |     0.06 |       58 | 38.67%     | ok               |
|          35 | -4.07%   | 26.83%             | -26.44% |    -0.01 |       73 | 45.83%     | ok               |
|          45 | -3.45%   | 26.83%             | -28.46% |    -0.01 |       62 | 41.17%     | ok               |
|          25 | -5.94%   | 26.83%             | -31.76% |    -0.05 |       83 | 52.83%     | ok               |

## XLF Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 0.90%    | 25.55%             | -19.58% |     0.1  |       78 | 57.17%     | ok               |
|          20 | -0.60%   | 25.55%             | -18.01% |     0.05 |       78 | 54.17%     | ok               |
|          25 | -9.09%   | 25.55%             | -23.22% |    -0.25 |       83 | 50.83%     | ok               |
|          30 | -9.37%   | 25.55%             | -23.61% |    -0.27 |       80 | 48.00%     | ok               |
|          35 | -17.83%  | 25.55%             | -25.07% |    -0.66 |       72 | 43.83%     | ok               |

## XLI Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 0.57%    | 30.58%             | -12.91% |     0.08 |       88 | 51.67%     | ok               |
|          20 | -7.11%   | 30.58%             | -15.82% |    -0.21 |       83 | 46.00%     | ok               |
|          45 | -7.77%   | 30.58%             | -18.10% |    -0.31 |       74 | 32.17%     | ok               |
|          40 | -8.87%   | 30.58%             | -16.04% |    -0.34 |       80 | 35.00%     | ok               |
|          50 | -8.61%   | 30.58%             | -16.82% |    -0.38 |       68 | 29.00%     | ok               |

## XLK Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 46.88%   | 43.46%             | -18.59% |     0.81 |       54 | 51.67%     | ok               |
|          25 | 37.31%   | 43.46%             | -15.09% |     0.73 |       50 | 45.67%     | ok               |
|          20 | 37.76%   | 43.46%             | -19.69% |     0.72 |       56 | 48.50%     | ok               |
|          30 | 27.98%   | 43.46%             | -19.09% |     0.61 |       48 | 43.83%     | ok               |
|          35 | 10.11%   | 43.46%             | -21.79% |     0.3  |       60 | 40.33%     | ok               |

## XLM-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -28.36%  | -75.51%            | -49.86% |    -0.17 |       67 | 53.45%     | ok               |
|          15 | -33.33%  | -75.51%            | -61.51% |    -0.18 |       70 | 62.26%     | ok               |
|          40 | -29.97%  | -75.51%            | -47.83% |    -0.26 |       58 | 36.40%     | ok               |
|          50 | -28.19%  | -75.51%            | -46.76% |    -0.32 |       46 | 23.18%     | ok               |
|          30 | -37.97%  | -75.51%            | -54.58% |    -0.34 |       71 | 50.57%     | ok               |

## XLP Threshold Sweep

|   threshold | return   | benchmark_return   | mdd    |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:-------|---------:|---------:|:-----------|:-----------------|
|          45 | 22.10%   | 14.61%             | -5.66% |     1.08 |       50 | 33.17%     | ok               |
|          40 | 20.29%   | 14.61%             | -7.32% |     0.98 |       64 | 36.33%     | ok               |
|          50 | 18.59%   | 14.61%             | -5.81% |     0.94 |       56 | 31.50%     | ok               |
|          30 | 18.71%   | 14.61%             | -8.04% |     0.87 |       61 | 42.17%     | ok               |
|          35 | 17.09%   | 14.61%             | -7.91% |     0.83 |       62 | 39.33%     | ok               |

## XLU Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 5.07%    | 19.61%             | -13.38% |     0.29 |       54 | 29.67%     | ok               |
|          45 | 3.92%    | 19.61%             | -14.33% |     0.23 |       58 | 30.83%     | ok               |
|          35 | 0.63%    | 19.61%             | -20.19% |     0.07 |       70 | 37.67%     | ok               |
|          40 | -0.67%   | 19.61%             | -16.41% |     0.01 |       72 | 33.83%     | ok               |
|          30 | -3.73%   | 19.61%             | -20.87% |    -0.11 |       75 | 41.17%     | ok               |

## XLV Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -21.57%  | 19.64%             | -22.93% |    -0.96 |       74 | 37.83%     | ok               |
|          25 | -22.42%  | 19.64%             | -23.76% |    -0.99 |       76 | 40.00%     | ok               |
|          15 | -24.40%  | 19.64%             | -25.92% |    -1.03 |       85 | 44.33%     | ok               |
|          45 | -22.17%  | 19.64%             | -23.90% |    -1.12 |       62 | 27.50%     | ok               |
|          50 | -22.18%  | 19.64%             | -24.33% |    -1.16 |       58 | 24.83%     | ok               |

## XLY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -6.22%   | 27.84%             | -18.98% |    -0.09 |       82 | 53.50%     | ok               |
|          30 | -7.80%   | 27.84%             | -22.28% |    -0.17 |       82 | 46.00%     | ok               |
|          20 | -11.08%  | 27.84%             | -22.50% |    -0.24 |       78 | 50.00%     | ok               |
|          50 | -7.68%   | 27.84%             | -12.94% |    -0.25 |       64 | 29.50%     | ok               |
|          35 | -10.22%  | 27.84%             | -23.94% |    -0.26 |       84 | 43.33%     | ok               |

## XOM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 9.84%    | 28.78%             | -19.90% |     0.32 |       59 | 38.33%     | ok               |
|          30 | 8.65%    | 28.78%             | -20.29% |     0.3  |       59 | 37.50%     | ok               |
|          50 | 3.48%    | 28.78%             | -21.35% |     0.17 |       40 | 29.33%     | ok               |
|          45 | -0.87%   | 28.78%             | -23.33% |     0.05 |       46 | 30.67%     | ok               |
|          40 | -2.33%   | 28.78%             | -21.45% |     0.01 |       56 | 34.00%     | ok               |

## XRP-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 17.18%   | -74.02%            | -34.08% |     0.39 |       76 | 46.55%     | ok               |
|          20 | 9.36%    | -74.02%            | -40.08% |     0.32 |       74 | 58.62%     | ok               |
|          15 | 7.78%    | -74.02%            | -41.67% |     0.31 |       75 | 63.22%     | ok               |
|          30 | -2.74%   | -74.02%            | -37.25% |     0.18 |       67 | 51.92%     | ok               |
|          40 | -1.68%   | -74.02%            | -33.93% |     0.17 |       72 | 38.12%     | ok               |

## YFI-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -39.83%  | -76.67%            | -57.62% |    -0.41 |       79 | 48.85%     | ok               |
|          15 | -43.92%  | -76.67%            | -65.43% |    -0.43 |       81 | 58.62%     | ok               |
|          20 | -50.21%  | -76.67%            | -67.75% |    -0.6  |       81 | 53.64%     | ok               |
|          30 | -46.60%  | -76.67%            | -55.00% |    -0.63 |       76 | 43.10%     | ok               |
|          35 | -49.30%  | -76.67%            | -52.19% |    -0.77 |       68 | 37.93%     | ok               |

## ZEC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 201.47%  | 1352.90%           | -30.64% |     1.08 |       42 | 27.20%     | ok               |
|          50 | 156.05%  | 1352.90%           | -41.34% |     0.99 |       38 | 22.99%     | ok               |
|          35 | 118.44%  | 1352.90%           | -50.84% |     0.85 |       50 | 31.99%     | ok               |
|          40 | 108.40%  | 1352.90%           | -54.22% |     0.81 |       48 | 30.46%     | ok               |
|          30 | 99.54%   | 1352.90%           | -56.50% |     0.78 |       52 | 34.67%     | ok               |
