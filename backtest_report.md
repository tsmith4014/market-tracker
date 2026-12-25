# Market Tracker Backtest Report

_Generated: 2026-12-25T05:53:59+00:00_

## Data Sources

- Crypto: Kraken -> Coinbase -> CoinGecko OHLC -> CoinPaprika fallback chain.
- Stocks / ETFs / indices: Stooq -> Yahoo Finance fallback chain.
- Data rows are generated from real market APIs. Mock OHLCV rows are not generated.

## Data Freshness

- Rows: **92,861**
- Symbols: **161**
- Date range: **2024-08-05** to **2026-12-25**

## Latest Signals

| symbol     | date                |         close |   composite_score | signal   | data_source   |
|:-----------|:--------------------|--------------:|------------------:|:---------|:--------------|
| AAPL       | 2026-12-24 00:00:00 |   345.67      |         45        | LONG     | Yahoo Finance |
| ALGO-USD   | 2026-12-25 00:00:00 |     0.11146   |         64.75     | LONG     | Kraken API    |
| AVGO       | 2026-12-24 00:00:00 |   398.38      |         58        | LONG     | Yahoo Finance |
| BLK        | 2026-12-24 00:00:00 |  1142.03      |         43        | LONG     | Yahoo Finance |
| CMCSA      | 2026-12-24 00:00:00 |    27.36      |         81.0833   | LONG     | Yahoo Finance |
| CSCO       | 2026-12-24 00:00:00 |   133.23      |         56.8333   | LONG     | Yahoo Finance |
| DIS        | 2026-12-24 00:00:00 |   136.27      |         56.5      | LONG     | Yahoo Finance |
| DXY-INDEX  | 2026-12-24 00:00:00 |   106.06      |         59.4086   | LONG     | Yahoo Finance |
| IBM        | 2026-12-24 00:00:00 |   284.53      |         71.5833   | LONG     | Yahoo Finance |
| LTC-USD    | 2026-12-25 00:00:00 |    42.51      |         32.6667   | LONG     | Kraken API    |
| META       | 2026-12-24 00:00:00 |   736.89      |         73.5      | LONG     | Yahoo Finance |
| MU         | 2026-12-24 00:00:00 |   760.19      |         41.4167   | LONG     | Yahoo Finance |
| NFLX       | 2026-12-24 00:00:00 |    65.59      |         33.5      | LONG     | Yahoo Finance |
| ORCL       | 2026-12-24 00:00:00 |   120.04      |         31.5      | LONG     | Yahoo Finance |
| PEPE-USD   | 2026-12-25 00:00:00 |     3.915e-06 |         76.9167   | LONG     | Kraken API    |
| SPY        | 2026-12-24 00:00:00 |   740.23      |         55.6667   | LONG     | Yahoo Finance |
| VTI        | 2026-12-24 00:00:00 |   364.72      |         55.6667   | LONG     | Yahoo Finance |
| VZ         | 2026-12-24 00:00:00 |    51.29      |         62.5      | LONG     | Yahoo Finance |
| XLC        | 2026-12-24 00:00:00 |   118.03      |         64.25     | LONG     | Yahoo Finance |
| XLY        | 2026-12-24 00:00:00 |   119.01      |         46.6667   | LONG     | Yahoo Finance |
| AAVE-USD   | 2026-12-25 00:00:00 |    95.01      |         14.75     | NEUTRAL  | Kraken API    |
| ABBV       | 2026-12-24 00:00:00 |   292.62      |         58.0833   | NEUTRAL  | Yahoo Finance |
| ADA-USD    | 2026-12-25 00:00:00 |     0.13233   |         27.6667   | NEUTRAL  | Kraken API    |
| ADBE       | 2026-12-24 00:00:00 |   209.3       |        -14.5      | NEUTRAL  | Yahoo Finance |
| AGG        | 2026-12-24 00:00:00 |    95.39      |        -61.3333   | NEUTRAL  | Yahoo Finance |
| AMAT       | 2026-12-24 00:00:00 |   297.52      |        -40.9167   | NEUTRAL  | Yahoo Finance |
| AMD        | 2026-12-24 00:00:00 |   481.1       |         32.4167   | NEUTRAL  | Yahoo Finance |
| AMGN       | 2026-12-24 00:00:00 |   476.44      |         29.6667   | NEUTRAL  | Yahoo Finance |
| AMZN       | 2026-12-24 00:00:00 |   274.21      |         48.75     | NEUTRAL  | Yahoo Finance |
| APT-USD    | 2026-12-25 00:00:00 |     0.3572    |         16.4167   | NEUTRAL  | Kraken API    |
| ARB-USD    | 2026-12-25 00:00:00 |     0.1086    |         14.4167   | NEUTRAL  | Kraken API    |
| ARKK       | 2026-12-24 00:00:00 |    77.2       |         16.0833   | NEUTRAL  | Yahoo Finance |
| ATOM-USD   | 2026-12-25 00:00:00 |     0.9677    |        -16.6667   | NEUTRAL  | Kraken API    |
| AVAX-USD   | 2026-12-25 00:00:00 |     5.982     |         28        | NEUTRAL  | Kraken API    |
| BA         | 2026-12-24 00:00:00 |   162.22      |        -27.75     | NEUTRAL  | Yahoo Finance |
| BAC        | 2026-12-24 00:00:00 |    47.45      |         12.1667   | NEUTRAL  | Yahoo Finance |
| BCH-USD    | 2026-12-25 00:00:00 |   185.94      |          2.58333  | NEUTRAL  | Kraken API    |
| BITO       | 2026-12-24 00:00:00 |    13.1       |          6.41667  | NEUTRAL  | Yahoo Finance |
| BND        | 2026-12-24 00:00:00 |    70.76      |        -61.3333   | NEUTRAL  | Yahoo Finance |
| BONK-USD   | 2026-12-25 00:00:00 |     1.985e-06 |         22        | NEUTRAL  | Kraken API    |
| BTC-USD    | 2026-12-25 00:00:00 | 49647.6       |          2.66667  | NEUTRAL  | Kraken API    |
| C          | 2026-12-24 00:00:00 |   112.22      |        -21.6667   | NEUTRAL  | Yahoo Finance |
| CAT        | 2026-12-24 00:00:00 |   588.78      |         -8.75     | NEUTRAL  | Yahoo Finance |
| CL         | 2026-12-24 00:00:00 |    96.31      |          5.16667  | NEUTRAL  | Yahoo Finance |
| COMP-USD   | 2026-12-25 00:00:00 |    10.18      |        -22        | NEUTRAL  | Kraken API    |
| COP        | 2026-12-24 00:00:00 |   136.24      |         19.5833   | NEUTRAL  | Yahoo Finance |
| COST       | 2026-12-24 00:00:00 |  1051.81      |          5.16667  | NEUTRAL  | Yahoo Finance |
| CRV-USD    | 2026-12-25 00:00:00 |     0.13565   |         -8.33333  | NEUTRAL  | Kraken API    |
| CVX        | 2026-12-24 00:00:00 |   209.73      |         25.3333   | NEUTRAL  | Yahoo Finance |
| DASH-USD   | 2026-12-25 00:00:00 |    30.452     |          9.66667  | NEUTRAL  | Kraken API    |
| DBC        | 2026-12-24 00:00:00 |    28.3       |        -53.6667   | NEUTRAL  | Yahoo Finance |
| DE         | 2026-12-24 00:00:00 |   641.24      |         -7.66667  | NEUTRAL  | Yahoo Finance |
| DIA        | 2026-12-24 00:00:00 |   504.53      |        -25.4167   | NEUTRAL  | Yahoo Finance |
| DOGE-USD   | 2026-12-25 00:00:00 |     0.0503975 |         27.6667   | NEUTRAL  | Kraken API    |
| DOT-USD    | 2026-12-25 00:00:00 |     0.5641    |          8        | NEUTRAL  | Kraken API    |
| EEM        | 2026-12-24 00:00:00 |    57.11      |        -47.25     | NEUTRAL  | Yahoo Finance |
| EFA        | 2026-12-24 00:00:00 |   100.62      |        -25.4167   | NEUTRAL  | Yahoo Finance |
| EOG        | 2026-12-24 00:00:00 |   147.72      |         25        | NEUTRAL  | Yahoo Finance |
| ETC-USD    | 2026-12-25 00:00:00 |     5.018     |         27.6667   | NEUTRAL  | Kraken API    |
| ETH-USD    | 2026-12-25 00:00:00 |  1572.08      |         15.25     | NEUTRAL  | Kraken API    |
| EWJ        | 2026-12-24 00:00:00 |    89.87      |        -32.6667   | NEUTRAL  | Yahoo Finance |
| FCX        | 2026-12-24 00:00:00 |    51.18      |        -47.5833   | NEUTRAL  | Yahoo Finance |
| FET-USD    | 2026-12-25 00:00:00 |     0.082     |         -8        | NEUTRAL  | Kraken API    |
| FIL-USD    | 2026-12-25 00:00:00 |     0.4464    |         25.6667   | NEUTRAL  | Kraken API    |
| FXI        | 2026-12-24 00:00:00 |    31.77      |          6.91667  | NEUTRAL  | Yahoo Finance |
| GDX        | 2026-12-24 00:00:00 |    77.72      |        -49.1667   | NEUTRAL  | Yahoo Finance |
| GDXJ       | 2026-12-24 00:00:00 |    94.59      |        -31.1667   | NEUTRAL  | Yahoo Finance |
| GE         | 2026-12-24 00:00:00 |   360.12      |         50.9167   | NEUTRAL  | Yahoo Finance |
| GLD        | 2026-12-24 00:00:00 |   332.44      |        -48.9167   | NEUTRAL  | Yahoo Finance |
| GOOGL      | 2026-12-24 00:00:00 |   292.91      |          0.916667 | NEUTRAL  | Yahoo Finance |
| GRT-USD    | 2026-12-25 00:00:00 |     0.01416   |        -13.4167   | NEUTRAL  | Kraken API    |
| GS         | 2026-12-24 00:00:00 |   819.19      |        -15.25     | NEUTRAL  | Yahoo Finance |
| HBAR-USD   | 2026-12-25 00:00:00 |     0.0482    |         20.1667   | NEUTRAL  | Kraken API    |
| HON        | 2026-12-24 00:00:00 |   234.48      |         31.0833   | NEUTRAL  | Yahoo Finance |
| HYG        | 2026-12-24 00:00:00 |    76.37      |         -2.58333  | NEUTRAL  | Yahoo Finance |
| IBIT       | 2026-12-24 00:00:00 |    28.1       |          2.91667  | NEUTRAL  | Yahoo Finance |
| ICP-USD    | 2026-12-25 00:00:00 |     1.469     |        -17        | NEUTRAL  | Kraken API    |
| IEF        | 2026-12-24 00:00:00 |    90.73      |        -58.5833   | NEUTRAL  | Yahoo Finance |
| IEMG       | 2026-12-24 00:00:00 |    69.53      |        -45.5      | NEUTRAL  | Yahoo Finance |
| INJ-USD    | 2026-12-25 00:00:00 |     5.16      |         16.6667   | NEUTRAL  | Kraken API    |
| INTC       | 2026-12-24 00:00:00 |    57.07      |        -33.25     | NEUTRAL  | Yahoo Finance |
| INTU       | 2026-12-24 00:00:00 |   284.41      |          2.41667  | NEUTRAL  | Yahoo Finance |
| ITA        | 2026-12-24 00:00:00 |    75.85      |         47.6667   | NEUTRAL  | Yahoo Finance |
| IWM        | 2026-12-24 00:00:00 |   268.07      |        -23        | NEUTRAL  | Yahoo Finance |
| JPM        | 2026-12-24 00:00:00 |   311.5       |        -11        | NEUTRAL  | Yahoo Finance |
| KO         | 2026-12-24 00:00:00 |    94.07      |          8.5      | NEUTRAL  | Yahoo Finance |
| LDO-USD    | 2026-12-25 00:00:00 |     0.2197    |         27.4167   | NEUTRAL  | Kraken API    |
| LIN        | 2026-12-24 00:00:00 |   508.25      |          5.16667  | NEUTRAL  | Yahoo Finance |
| LINK-USD   | 2026-12-25 00:00:00 |     7.95172   |         29.6667   | NEUTRAL  | Kraken API    |
| LLY        | 2026-12-24 00:00:00 |  1349.81      |         -1.83333  | NEUTRAL  | Yahoo Finance |
| LRCX       | 2026-12-24 00:00:00 |   179.05      |        -40.9167   | NEUTRAL  | Yahoo Finance |
| MCD        | 2026-12-24 00:00:00 |   287.03      |         47.25     | NEUTRAL  | Yahoo Finance |
| MPC        | 2026-12-24 00:00:00 |   366.14      |         24.3333   | NEUTRAL  | Yahoo Finance |
| MRK        | 2026-12-24 00:00:00 |   138.86      |        -12.9167   | NEUTRAL  | Yahoo Finance |
| MS         | 2026-12-24 00:00:00 |   168.66      |        -11        | NEUTRAL  | Yahoo Finance |
| MSFT       | 2026-12-24 00:00:00 |   466.63      |         24.9167   | NEUTRAL  | Yahoo Finance |
| NEAR-USD   | 2026-12-25 00:00:00 |     2.275     |        -22.3333   | NEUTRAL  | Kraken API    |
| NEM        | 2026-12-24 00:00:00 |   108.69      |         -7.16667  | NEUTRAL  | Yahoo Finance |
| NOW        | 2026-12-24 00:00:00 |    80.26      |        -16.5      | NEUTRAL  | Yahoo Finance |
| NVDA       | 2026-12-24 00:00:00 |   141.83      |          0.666667 | NEUTRAL  | Yahoo Finance |
| OP-USD     | 2026-12-25 00:00:00 |     0.06588   |         27.6667   | NEUTRAL  | Kraken API    |
| OXY        | 2026-12-24 00:00:00 |    52.54      |        -21.6667   | NEUTRAL  | Yahoo Finance |
| PEP        | 2026-12-24 00:00:00 |   141.93      |         49.3333   | NEUTRAL  | Yahoo Finance |
| PG         | 2026-12-24 00:00:00 |   176.49      |         38.25     | NEUTRAL  | Yahoo Finance |
| PM         | 2026-12-24 00:00:00 |   184.37      |         -5.66667  | NEUTRAL  | Yahoo Finance |
| POL-USD    | 2026-12-25 00:00:00 |     0.05739   |        -16.6667   | NEUTRAL  | Kraken API    |
| QCOM       | 2026-12-24 00:00:00 |   164.86      |         -8.58333  | NEUTRAL  | Yahoo Finance |
| QQQ        | 2026-12-24 00:00:00 |   680.84      |         46.8333   | NEUTRAL  | Yahoo Finance |
| RENDER-USD | 2026-12-25 00:00:00 |     1.055     |        -15.1667   | NEUTRAL  | Kraken API    |
| RTX        | 2026-12-24 00:00:00 |   211.38      |         40.5833   | NEUTRAL  | Yahoo Finance |
| SBUX       | 2026-12-24 00:00:00 |   106.66      |         -4.58333  | NEUTRAL  | Yahoo Finance |
| SCHW       | 2026-12-24 00:00:00 |    95.54      |         25.0833   | NEUTRAL  | Yahoo Finance |
| SHIB-USD   | 2026-12-25 00:00:00 |     3.25e-06  |         -1.25     | NEUTRAL  | Kraken API    |
| SHY        | 2026-12-24 00:00:00 |    81.13      |        -58.5833   | NEUTRAL  | Yahoo Finance |
| SKY-USD    | 2026-12-25 00:00:00 |     0.04386   |        -17.8333   | NEUTRAL  | Kraken API    |
| SLB        | 2026-12-24 00:00:00 |    47.03      |        -21.6667   | NEUTRAL  | Yahoo Finance |
| SLV        | 2026-12-24 00:00:00 |    38.3       |        -50.4167   | NEUTRAL  | Yahoo Finance |
| SMH        | 2026-12-24 00:00:00 |   448.65      |        -10.25     | NEUTRAL  | Yahoo Finance |
| SNX-USD    | 2026-12-25 00:00:00 |     0.1179    |         -4.16667  | NEUTRAL  | Kraken API    |
| SOL-USD    | 2026-12-25 00:00:00 |    61.6       |         29.6667   | NEUTRAL  | Kraken API    |
| SOXX       | 2026-12-24 00:00:00 |   141.76      |         -1.25     | NEUTRAL  | Yahoo Finance |
| SUSHI-USD  | 2026-12-25 00:00:00 |     0.1334    |         18.4167   | NEUTRAL  | Kraken API    |
| T          | 2026-12-24 00:00:00 |    24.44      |         49.25     | NEUTRAL  | Yahoo Finance |
| TGT        | 2026-12-24 00:00:00 |   157.95      |        -12.0833   | NEUTRAL  | Yahoo Finance |
| TIA-USD    | 2026-12-25 00:00:00 |     0.2442    |         -8.5      | NEUTRAL  | Kraken API    |
| TLT        | 2026-12-24 00:00:00 |    79.67      |        -66.75     | NEUTRAL  | Yahoo Finance |
| TMO        | 2026-12-24 00:00:00 |   728.27      |         59.9167   | NEUTRAL  | Yahoo Finance |
| TMUS       | 2026-12-24 00:00:00 |   172.89      |         12.8333   | NEUTRAL  | Yahoo Finance |
| TRX-USD    | 2026-12-25 00:00:00 |     0.285762  |         -0.666667 | NEUTRAL  | Kraken API    |
| TSLA       | 2026-12-24 00:00:00 |   393.52      |         30.9167   | NEUTRAL  | Yahoo Finance |
| TXN        | 2026-12-24 00:00:00 |   293.69      |         43.0833   | NEUTRAL  | Yahoo Finance |
| UNH        | 2026-12-24 00:00:00 |   350.35      |        -45.4167   | NEUTRAL  | Yahoo Finance |
| UNI-USD    | 2026-12-25 00:00:00 |     4.5214    |         22.3333   | NEUTRAL  | Kraken API    |
| UPS        | 2026-12-24 00:00:00 |   115.13      |         40.75     | NEUTRAL  | Yahoo Finance |
| USO        | 2026-12-24 00:00:00 |   136.02      |        -15.9167   | NEUTRAL  | Yahoo Finance |
| VEA        | 2026-12-24 00:00:00 |    66.49      |        -32.5      | NEUTRAL  | Yahoo Finance |
| VIXY       | 2026-12-24 00:00:00 |    17.51      |        -51.0833   | NEUTRAL  | Yahoo Finance |
| VNQ        | 2026-12-24 00:00:00 |    98.04      |         56.5833   | NEUTRAL  | Yahoo Finance |
| VWO        | 2026-12-24 00:00:00 |    52.53      |        -51.6667   | NEUTRAL  | Yahoo Finance |
| WFC        | 2026-12-24 00:00:00 |    79.84      |         -4.75     | NEUTRAL  | Yahoo Finance |
| WIF-USD    | 2026-12-25 00:00:00 |     0.1163    |         20.1667   | NEUTRAL  | Kraken API    |
| WMT        | 2026-12-24 00:00:00 |   124.71      |         12.0833   | NEUTRAL  | Yahoo Finance |
| XBI        | 2026-12-24 00:00:00 |   157.14      |          5.41667  | NEUTRAL  | Yahoo Finance |
| XLE        | 2026-12-24 00:00:00 |    62.08      |         -0.166667 | NEUTRAL  | Yahoo Finance |
| XLF        | 2026-12-24 00:00:00 |    56.1       |         37.5      | NEUTRAL  | Yahoo Finance |
| XLI        | 2026-12-24 00:00:00 |   169.66      |         30.1667   | NEUTRAL  | Yahoo Finance |
| XLK        | 2026-12-24 00:00:00 |   167.56      |         -4.83333  | NEUTRAL  | Yahoo Finance |
| XLM-USD    | 2026-12-25 00:00:00 |     0.1202    |        -18.75     | NEUTRAL  | Kraken API    |
| XLP        | 2026-12-24 00:00:00 |    89.01      |        -24.0833   | NEUTRAL  | Yahoo Finance |
| XLU        | 2026-12-24 00:00:00 |    43.69      |         14.5      | NEUTRAL  | Yahoo Finance |
| XLV        | 2026-12-24 00:00:00 |   181.48      |         15.4167   | NEUTRAL  | Yahoo Finance |
| XOM        | 2026-12-24 00:00:00 |   160.16      |          6.83333  | NEUTRAL  | Yahoo Finance |
| XRP-USD    | 2026-12-25 00:00:00 |     0.81582   |         29.6667   | NEUTRAL  | Kraken API    |
| YFI-USD    | 2026-12-25 00:00:00 |  1452.7       |         28        | NEUTRAL  | Kraken API    |
| ZEC-USD    | 2026-12-25 00:00:00 |   811.73      |          3.66667  | NEUTRAL  | Kraken API    |
| CRM        | 2026-12-24 00:00:00 |   156.67      |        -33.8333   | SHORT    | Yahoo Finance |
| HD         | 2026-12-24 00:00:00 |   332.4       |        -45.3333   | SHORT    | Yahoo Finance |
| JNJ        | 2026-12-24 00:00:00 |   257.76      |        -30.4167   | SHORT    | Yahoo Finance |
| NKE        | 2026-12-24 00:00:00 |    33.29      |        -38.5      | SHORT    | Yahoo Finance |
| PFE        | 2026-12-24 00:00:00 |    26.71      |        -38.0833   | SHORT    | Yahoo Finance |
| XLB        | 2026-12-24 00:00:00 |    49.73      |        -55        | SHORT    | Yahoo Finance |

## Edge Summary

- Symbols with trades: **161** of 161
- Beat buy-and-hold: **37.89%** of traded symbols
- Positive return: **31.68%** of traded symbols
- Median strategy return: **-10.14%** (benchmark **19.73%**)
- Median excess vs benchmark: **-26.46%**
- Median Sharpe: **-0.07**
- Median exposure: **44.44%**

> Edge is real only if both _beat buy-and-hold_ and _median excess_ are convincingly positive across many symbols. Treat a single high-return symbol as noise.

## Portfolio Backtest

Actual capital-allocation books (not per-symbol averages). Benchmarks: `equal_weight_buyhold` (whole tracked universe), `spy_buyhold` (100% SPY), and `sixty_forty` (60% SPY / 40% AGG). `high_conf_voltarget` inverse-vol-weights the HIGH-confidence book; `conviction_long_short` is market-neutral. Judge on **Sharpe** and **max_drawdown** out-of-sample, not raw return: a fully-invested long book wins on return in a bull market but carries all the risk.

| strategy              | scope         | ann_return   | ann_vol   |   sharpe | max_drawdown   | total_return   |   avg_gross_exposure |
|:----------------------|:--------------|:-------------|:----------|---------:|:---------------|:---------------|---------------------:|
| equal_weight_buyhold  | full          | -2.09%       | 28.15%    |    -0.07 | -39.53%        | -16.78%        |                 1    |
| equal_weight_buyhold  | out_of_sample | 7.73%        | 26.58%    |     0.29 | -26.95%        | 4.57%          |                 1    |
| all_signals_ew        | full          | -16.42%      | 24.15%    |    -0.68 | -56.87%        | -44.36%        |                 1    |
| all_signals_ew        | out_of_sample | -1.43%       | 23.64%    |    -0.06 | -22.67%        | -4.39%         |                 1    |
| high_conf_ew          | full          | -14.66%      | 29.80%    |    -0.49 | -48.67%        | -43.88%        |                 0.89 |
| high_conf_ew          | out_of_sample | -8.75%       | 26.31%    |    -0.33 | -31.91%        | -12.19%        |                 0.89 |
| high_conf_voltarget   | full          | -15.11%      | 26.43%    |    -0.57 | -46.51%        | -43.02%        |                 0.89 |
| high_conf_voltarget   | out_of_sample | -11.80%      | 21.22%    |    -0.56 | -29.43%        | -13.91%        |                 0.89 |
| conviction_long_short | full          | -23.55%      | 22.15%    |    -1.06 | -56.27%        | -54.56%        |                 0.96 |
| conviction_long_short | out_of_sample | -14.28%      | 18.89%    |    -0.76 | -19.00%        | -15.72%        |                 0.96 |
| spy_buyhold           | full          | 3.12%        | 14.23%    |     0.22 | -19.52%        | 6.61%          |                 0.79 |
| spy_buyhold           | out_of_sample | -1.91%       | 11.69%    |    -0.16 | -19.22%        | -2.72%         |                 0.79 |
| sixty_forty           | full          | 1.02%        | 8.86%     |     0.12 | -13.73%        | 1.93%          |                 0.79 |
| sixty_forty           | out_of_sample | -2.40%       | 7.31%     |    -0.33 | -12.66%        | -2.80%         |                 0.79 |

## Walk-Forward Robustness

Each book measured across contiguous time folds (each a different regime). A book has durable edge only if `mean_sharpe` is positive, `min_sharpe` isn't deeply negative, and `pct_positive_folds` is high — a single great fold doesn't count. `fold_sharpes` lists each fold oldest-to-newest.

| strategy              |   n_folds |   mean_sharpe |   median_sharpe |   min_sharpe | pct_positive_folds   | mean_return   | fold_sharpes                  |
|:----------------------|----------:|--------------:|----------------:|-------------:|:---------------------|:--------------|:------------------------------|
| equal_weight_buyhold  |         5 |          0.18 |           -0.19 |        -1.01 | 40.00%               | -2.48%        | 1.30;-0.37;-1.01;1.19;-0.19   |
| all_signals_ew        |         5 |         -1.03 |           -1.76 |        -2.84 | 40.00%               | -9.14%        | -1.76;-2.84;0.78;-1.89;0.57   |
| high_conf_ew          |         5 |         -0.55 |           -0.5  |        -2.77 | 40.00%               | -8.96%        | -0.53;-2.77;0.49;0.53;-0.50   |
| high_conf_voltarget   |         5 |         -0.62 |           -0.13 |        -3.2  | 40.00%               | -8.79%        | -0.13;-3.20;0.41;0.85;-1.05   |
| conviction_long_short |         5 |         -1.28 |           -1.74 |        -2.64 | 0.00%                | -14.03%       | -2.64;-1.74;-0.00;-2.01;-0.03 |
| spy_buyhold           |         5 |          0.02 |           -0.15 |        -1.01 | 40.00%               | 1.59%         | 1.05;1.04;-0.84;-0.15;-1.01   |
| sixty_forty           |         5 |         -0.11 |           -0.51 |        -1.19 | 40.00%               | 0.51%         | 0.86;1.08;-0.77;-0.51;-1.19   |

## Strategy Comparison

Each decision rule backtested over the same data. `out_of_sample` is the most recent ~35% of each symbol's history (unseen tail). A rule has real edge only if `median_excess` and `beat_benchmark_pct` stay positive out-of-sample, not just full-sample.

| strategy        | scope         |   symbols | beat_benchmark_pct   | positive_pct   | median_return   | median_benchmark   | median_excess   |   median_sharpe |   total_trades |
|:----------------|:--------------|----------:|:---------------------|:---------------|:----------------|:-------------------|:----------------|----------------:|---------------:|
| trend           | full          |       161 | 37.89%               | 31.68%         | -10.14%         | 19.73%             | -26.46%         |           -0.07 |          11454 |
| trend           | out_of_sample |       161 | 50.93%               | 40.99%         | -2.32%          | -4.69%             | 1.69%           |           -0.09 |           3947 |
| mean_reversion  | full          |       157 | 42.04%               | 50.96%         | 0.09%           | 18.78%             | -18.69%         |            0.04 |           1228 |
| mean_reversion  | out_of_sample |       131 | 61.07%               | 58.02%         | 0.31%           | -4.69%             | 4.79%           |            0.4  |            442 |
| regime_adaptive | full          |       161 | 37.27%               | 32.92%         | -9.62%          | 19.73%             | -27.08%         |           -0.05 |          11708 |
| regime_adaptive | out_of_sample |       161 | 50.31%               | 40.99%         | -2.60%          | -4.69%             | 1.41%           |           -0.08 |           4063 |

## Signal Calibration

Realized forward return in the signal's direction, grouped by confidence. HIGH should outrank LOW for the confidence score to be meaningful.

| confidence_level   |   horizon |     n | mean_return   | median_return   | win_rate   |
|:-------------------|----------:|------:|:--------------|:----------------|:-----------|
| HIGH               |         5 |  7283 | 0.13%         | 0.08%           | 51.30%     |
| MEDIUM             |         5 | 29737 | 0.09%         | 0.07%           | 50.79%     |
| LOW                |         5 |  3694 | -0.13%        | -0.14%          | 48.65%     |
| ALL                |         5 | 40714 | 0.07%         | 0.05%           | 50.69%     |
| HIGH               |        10 |  7270 | 0.52%         | 0.14%           | 51.60%     |
| MEDIUM             |        10 | 29557 | 0.42%         | 0.15%           | 51.36%     |
| LOW                |        10 |  3684 | -0.07%        | -0.09%          | 49.21%     |
| ALL                |        10 | 40511 | 0.39%         | 0.13%           | 51.21%     |
| HIGH               |        20 |  7226 | 1.24%         | 0.23%           | 51.83%     |
| MEDIUM             |        20 | 29111 | 1.47%         | 0.75%           | 54.33%     |
| LOW                |        20 |  3609 | 0.55%         | 0.20%           | 50.90%     |
| ALL                |        20 | 39946 | 1.35%         | 0.62%           | 53.57%     |

## Backtest Summary

### Data Quality / Signal Availability

- **ok**: 161 symbols

| symbol     |   trades | return   | benchmark_return   | mdd     |   sharpe | exposure   | skipped_reason   |
|:-----------|---------:|:---------|:-------------------|:--------|---------:|:-----------|:-----------------|
| AAPL       |       63 | -8.12%   | 65.18%             | -20.65% |    -0.07 | 44.59%     | ok               |
| AAVE-USD   |       75 | -51.80%  | -69.43%            | -67.15% |    -0.46 | 42.53%     | ok               |
| ABBV       |       64 | -16.00%  | 58.72%             | -30.52% |    -0.3  | 47.75%     | ok               |
| ADA-USD    |       74 | -36.34%  | -85.36%            | -52.70% |    -0.27 | 48.08%     | ok               |
| ADBE       |       72 | -0.59%   | -58.91%            | -31.20% |     0.13 | 51.75%     | ok               |
| AGG        |       68 | -8.07%   | -4.85%             | -10.31% |    -1.24 | 35.77%     | ok               |
| ALGO-USD   |       86 | -22.14%  | -62.43%            | -39.38% |    -0.01 | 41.19%     | ok               |
| AMAT       |       71 | -29.83%  | 63.57%             | -51.11% |    -0.16 | 50.08%     | ok               |
| AMD        |       56 | 22.88%   | 256.85%            | -38.64% |     0.42 | 35.11%     | ok               |
| AMGN       |       71 | -15.81%  | 46.50%             | -34.19% |    -0.27 | 50.92%     | ok               |
| AMZN       |       83 | -59.24%  | 70.30%             | -59.00% |    -1.79 | 37.94%     | ok               |
| APT-USD    |       72 | 9.06%    | -93.48%            | -56.14% |     0.35 | 43.68%     | ok               |
| ARB-USD    |       75 | -21.82%  | -77.49%            | -43.39% |     0.06 | 41.38%     | ok               |
| ARKK       |       84 | -30.73%  | 95.00%             | -33.75% |    -0.45 | 43.93%     | ok               |
| ATOM-USD   |       84 | -65.15%  | -81.08%            | -65.24% |    -1.09 | 46.93%     | ok               |
| AVAX-USD   |       68 | -48.54%  | -76.90%            | -50.49% |    -0.6  | 39.27%     | ok               |
| AVGO       |       68 | -13.59%  | 180.39%            | -46.33% |    -0    | 38.44%     | ok               |
| BA         |       57 | 30.96%   | -2.88%             | -24.47% |     0.57 | 53.58%     | ok               |
| BAC        |       82 | 2.02%    | 29.47%             | -18.32% |     0.13 | 50.25%     | ok               |
| BCH-USD    |       84 | -23.51%  | -64.69%            | -54.04% |    -0.07 | 46.17%     | ok               |
| BITO       |       76 | 15.67%   | -62.38%            | -35.57% |     0.35 | 42.93%     | ok               |
| BLK        |       81 | -14.03%  | 37.47%             | -26.90% |    -0.32 | 44.59%     | ok               |
| BND        |       74 | -9.43%   | -4.82%             | -11.60% |    -1.48 | 36.44%     | ok               |
| BONK-USD   |       70 | -30.44%  | -94.64%            | -41.53% |    -0.16 | 42.72%     | ok               |
| BTC-USD    |       79 | 2.52%    | -58.62%            | -25.52% |     0.19 | 54.60%     | ok               |
| C          |       79 | -32.65%  | 99.64%             | -35.50% |    -0.69 | 47.42%     | ok               |
| CAT        |       68 | 47.05%   | 85.85%             | -18.46% |     0.72 | 50.58%     | ok               |
| CL         |       58 | 7.60%    | -4.62%             | -14.32% |     0.29 | 39.27%     | ok               |
| CMCSA      |       86 | -39.38%  | -25.49%            | -45.88% |    -0.96 | 46.76%     | ok               |
| COMP-USD   |       97 | -23.89%  | -80.75%            | -52.17% |    -0.02 | 46.93%     | ok               |
| COP        |       68 | -13.67%  | 30.29%             | -37.85% |    -0.15 | 44.09%     | ok               |
| COST       |       57 | 5.42%    | 31.18%             | -31.32% |     0.23 | 42.60%     | ok               |
| CRM        |       65 | -0.37%   | -34.45%            | -34.87% |     0.13 | 49.58%     | ok               |
| CRV-USD    |       66 | 70.52%   | -86.37%            | -39.04% |     0.77 | 36.78%     | ok               |
| CSCO       |       66 | 10.94%   | 197.79%            | -32.54% |     0.3  | 53.24%     | ok               |
| CVX        |       73 | -17.00%  | 44.98%             | -26.59% |    -0.37 | 44.93%     | ok               |
| DASH-USD   |       63 | -24.16%  | 19.73%             | -64.43% |     0.22 | 30.46%     | ok               |
| DBC        |       68 | -8.80%   | 29.46%             | -24.10% |    -0.23 | 36.61%     | ok               |
| DE         |       76 | -11.22%  | 85.95%             | -24.72% |    -0.14 | 43.09%     | ok               |
| DIA        |       74 | -13.94%  | 30.43%             | -18.24% |    -0.76 | 40.60%     | ok               |
| DIS        |       62 | 7.42%    | 55.24%             | -28.37% |     0.25 | 48.75%     | ok               |
| DOGE-USD   |       72 | -50.05%  | -81.40%            | -56.23% |    -0.58 | 44.83%     | ok               |
| DOT-USD    |       82 | -62.71%  | -87.60%            | -64.62% |    -0.74 | 41.57%     | ok               |
| DXY-INDEX  |       40 | 1.71%    | -0.34%             | -5.13%  |     0.29 | 35.93%     | ok               |
| EEM        |       68 | -5.92%   | 41.29%             | -23.19% |    -0.08 | 41.60%     | ok               |
| EFA        |       66 | -12.65%  | 33.59%             | -14.87% |    -0.53 | 38.60%     | ok               |
| EOG        |       74 | -32.70%  | 19.98%             | -46.72% |    -0.73 | 41.10%     | ok               |
| ETC-USD    |       60 | -20.92%  | -79.33%            | -43.46% |    -0.16 | 36.97%     | ok               |
| ETH-USD    |       65 | 52.38%   | -58.07%            | -30.11% |     0.71 | 47.32%     | ok               |
| EWJ        |       68 | -24.68%  | 41.68%             | -25.84% |    -0.84 | 36.94%     | ok               |
| FCX        |       69 | -22.17%  | 25.23%             | -46.57% |    -0.15 | 47.75%     | ok               |
| FET-USD    |       83 | -50.04%  | -90.06%            | -66.52% |    -0.32 | 46.17%     | ok               |
| FIL-USD    |       63 | 1.82%    | -84.78%            | -58.54% |     0.25 | 39.27%     | ok               |
| FXI        |       50 | -2.30%   | 26.93%             | -23.91% |     0.03 | 34.11%     | ok               |
| GDX        |       64 | -0.19%   | 119.92%            | -34.29% |     0.14 | 43.09%     | ok               |
| GDXJ       |       68 | -24.08%  | 124.84%            | -37.37% |    -0.21 | 43.09%     | ok               |
| GE         |       87 | -17.11%  | 127.41%            | -33.43% |    -0.22 | 49.75%     | ok               |
| GLD        |       52 | 9.57%    | 49.42%             | -19.12% |     0.31 | 45.42%     | ok               |
| GOOGL      |       55 | 65.57%   | 83.93%             | -15.14% |     1.03 | 48.59%     | ok               |
| GRT-USD    |       71 | 66.14%   | -87.48%            | -33.66% |     0.75 | 44.44%     | ok               |
| GS         |       68 | 17.55%   | 78.46%             | -13.05% |     0.45 | 47.42%     | ok               |
| HBAR-USD   |       46 | -42.29%  | -53.26%            | -56.47% |    -0.63 | 39.40%     | ok               |
| HD         |       65 | 10.28%   | -5.03%             | -17.15% |     0.32 | 44.26%     | ok               |
| HON        |       84 | -27.69%  | 18.78%             | -33.27% |    -0.71 | 51.25%     | ok               |
| HYG        |       89 | -8.50%   | -1.10%             | -11.58% |    -0.99 | 37.77%     | ok               |
| IBIT       |       46 | 103.88%  | -26.07%            | -18.95% |     1.17 | 38.31%     | ok               |
| IBM        |       75 | -20.78%  | 55.22%             | -51.45% |    -0.19 | 50.08%     | ok               |
| ICP-USD    |       70 | 4.61%    | -76.02%            | -46.14% |     0.31 | 39.66%     | ok               |
| IEF        |       80 | -10.44%  | -7.21%             | -12.23% |    -1.36 | 35.77%     | ok               |
| IEMG       |       65 | -3.86%   | 37.09%             | -24.91% |    -0.03 | 41.93%     | ok               |
| INJ-USD    |       55 | -13.93%  | -66.13%            | -62.99% |     0.11 | 38.89%     | ok               |
| INTC       |       72 | 8.29%    | 183.79%            | -60.60% |     0.32 | 48.92%     | ok               |
| INTU       |       73 | -10.01%  | -52.83%            | -33.55% |    -0.02 | 46.92%     | ok               |
| ITA        |       70 | 3.80%    | 68.49%             | -22.33% |     0.18 | 45.59%     | ok               |
| IWM        |       60 | 14.74%   | 32.58%             | -8.62%  |     0.6  | 33.44%     | ok               |
| JNJ        |       68 | 5.32%    | 59.85%             | -16.28% |     0.25 | 46.26%     | ok               |
| JPM        |       79 | -25.50%  | 59.83%             | -32.10% |    -0.74 | 45.09%     | ok               |
| KO         |       56 | 19.83%   | 38.14%             | -8.64%  |     0.71 | 39.10%     | ok               |
| LDO-USD    |       72 | 38.68%   | -81.98%            | -51.13% |     0.56 | 49.62%     | ok               |
| LIN        |       70 | -4.22%   | 14.60%             | -20.61% |    -0.08 | 40.93%     | ok               |
| LINK-USD   |       72 | -3.70%   | -59.57%            | -35.01% |     0.17 | 42.91%     | ok               |
| LLY        |       82 | -36.52%  | 74.11%             | -53.34% |    -0.59 | 48.25%     | ok               |
| LRCX       |       78 | -8.93%   | 132.41%            | -54.32% |     0.12 | 44.93%     | ok               |
| LTC-USD    |       65 | 2.80%    | -64.50%            | -31.79% |     0.23 | 49.04%     | ok               |
| MCD        |       77 | 5.71%    | 6.92%              | -22.20% |     0.25 | 41.93%     | ok               |
| META       |       74 | -30.94%  | 54.90%             | -44.69% |    -0.45 | 49.25%     | ok               |
| MPC        |       68 | 20.03%   | 125.94%            | -31.13% |     0.43 | 53.08%     | ok               |
| MRK        |       66 | -19.64%  | 23.64%             | -35.95% |    -0.38 | 43.09%     | ok               |
| MS         |       69 | -1.60%   | 83.19%             | -27.79% |     0.05 | 47.09%     | ok               |
| MSFT       |       83 | -28.30%  | 18.09%             | -34.99% |    -0.6  | 50.25%     | ok               |
| MU         |       55 | 68.96%   | 740.73%            | -64.76% |     0.68 | 50.75%     | ok               |
| NEAR-USD   |       69 | 82.00%   | -24.99%            | -46.14% |     0.78 | 43.30%     | ok               |
| NEM        |       78 | -39.87%  | 131.11%            | -41.31% |    -0.54 | 47.09%     | ok               |
| NFLX       |       86 | -3.57%   | 9.58%              | -27.17% |     0.03 | 49.58%     | ok               |
| NKE        |       93 | -52.89%  | -53.39%            | -54.46% |    -1    | 45.42%     | ok               |
| NOW        |       75 | 0.47%    | -48.63%            | -42.66% |     0.21 | 50.75%     | ok               |
| NVDA       |       79 | -18.91%  | 21.22%             | -47.95% |    -0.01 | 55.97%     | ok               |
| OP-USD     |       68 | -11.80%  | -91.78%            | -53.52% |     0.11 | 36.40%     | ok               |
| ORCL       |       62 | 59.33%   | -6.12%             | -34.67% |     0.65 | 49.75%     | ok               |
| OXY        |       69 | 4.63%    | -6.48%             | -28.48% |     0.2  | 46.09%     | ok               |
| PEP        |       77 | -2.28%   | -18.45%            | -21.35% |     0    | 44.26%     | ok               |
| PEPE-USD   |       78 | -58.20%  | -72.37%            | -67.56% |    -0.47 | 45.59%     | ok               |
| PFE        |       85 | -42.11%  | -10.19%            | -48.03% |    -1.38 | 35.94%     | ok               |
| PG         |       58 | -13.37%  | 5.02%              | -24.25% |    -0.42 | 38.94%     | ok               |
| PM         |       79 | -16.31%  | 62.35%             | -38.30% |    -0.31 | 45.26%     | ok               |
| POL-USD    |       83 | 11.68%   | -77.49%            | -46.25% |     0.34 | 50.00%     | ok               |
| QCOM       |       75 | -32.38%  | 4.37%              | -48.87% |    -0.31 | 39.60%     | ok               |
| QQQ        |       72 | -2.92%   | 56.38%             | -15.84% |     0.01 | 42.10%     | ok               |
| RENDER-USD |       92 | -56.29%  | -77.04%            | -57.91% |    -0.53 | 46.74%     | ok               |
| RTX        |       73 | 4.74%    | 83.54%             | -16.99% |     0.2  | 50.58%     | ok               |
| SBUX       |       66 | -2.81%   | 44.41%             | -29.22% |     0.04 | 40.10%     | ok               |
| SCHW       |       82 | -21.28%  | 53.38%             | -31.92% |    -0.49 | 46.26%     | ok               |
| SHIB-USD   |       79 | -41.22%  | -78.98%            | -47.39% |    -0.47 | 50.96%     | ok               |
| SHY        |       54 | -2.88%   | -1.84%             | -3.47%  |    -1.02 | 37.10%     | ok               |
| SKY-USD    |       87 | -42.83%  | -49.54%            | -63.60% |    -0.45 | 46.36%     | ok               |
| SLB        |       73 | -39.09%  | 7.45%              | -53.28% |    -0.72 | 50.08%     | ok               |
| SLV        |       68 | 40.34%   | 54.06%             | -36.45% |     0.59 | 44.76%     | ok               |
| SMH        |       52 | 41.38%   | 110.33%            | -32.64% |     0.63 | 43.09%     | ok               |
| SNX-USD    |       62 | -20.57%  | -84.02%            | -50.74% |    -0.06 | 34.87%     | ok               |
| SOL-USD    |       74 | -14.70%  | -70.07%            | -45.52% |     0.07 | 59.39%     | ok               |
| SOXX       |       59 | 37.73%   | 109.33%            | -40.34% |     0.58 | 41.76%     | ok               |
| SPY        |       65 | -4.78%   | 43.07%             | -16.47% |    -0.11 | 45.59%     | ok               |
| SUSHI-USD  |       89 | -69.72%  | -86.69%            | -76.89% |    -0.99 | 45.40%     | ok               |
| T          |       66 | 51.01%   | 29.24%             | -17.01% |     0.93 | 55.07%     | ok               |
| TGT        |       60 | -7.79%   | 17.99%             | -30.20% |    -0.07 | 39.77%     | ok               |
| TIA-USD    |       83 | -50.77%  | -88.91%            | -73.30% |    -0.33 | 42.15%     | ok               |
| TLT        |       76 | -20.69%  | -19.36%            | -24.66% |    -1.35 | 38.27%     | ok               |
| TMO        |       63 | 35.88%   | 21.78%             | -18.85% |     0.71 | 53.24%     | ok               |
| TMUS       |       72 | -5.30%   | -7.48%             | -33.05% |    -0.02 | 45.09%     | ok               |
| TRX-USD    |       58 | 16.78%   | -9.58%             | -21.53% |     0.54 | 50.57%     | ok               |
| TSLA       |       70 | -36.42%  | 97.87%             | -50.63% |    -0.3  | 38.44%     | ok               |
| TXN        |       81 | -23.33%  | 62.09%             | -45.45% |    -0.22 | 47.09%     | ok               |
| UNH        |       72 | 24.26%   | -38.53%            | -25.54% |     0.46 | 46.59%     | ok               |
| UNI-USD    |       84 | -18.21%  | -58.07%            | -60.31% |     0.11 | 51.34%     | ok               |
| UPS        |       72 | -25.47%  | -8.64%             | -35.46% |    -0.45 | 43.76%     | ok               |
| USO        |       66 | -4.28%   | 85.77%             | -38.50% |     0.08 | 32.28%     | ok               |
| VEA        |       64 | -4.15%   | 39.68%             | -16.17% |    -0.13 | 40.60%     | ok               |
| VIXY       |      106 | -90.96%  | -80.22%            | -89.60% |    -1.99 | 31.45%     | ok               |
| VNQ        |       68 | -18.41%  | 10.58%             | -24.66% |    -0.79 | 37.94%     | ok               |
| VTI        |       71 | -16.08%  | 42.93%             | -22.03% |    -0.55 | 45.76%     | ok               |
| VWO        |       78 | -14.87%  | 25.37%             | -25.04% |    -0.46 | 40.43%     | ok               |
| VZ         |       84 | -19.25%  | 28.87%             | -31.67% |    -0.56 | 42.93%     | ok               |
| WFC        |       90 | -24.85%  | 53.18%             | -32.56% |    -0.46 | 48.59%     | ok               |
| WIF-USD    |       68 | -29.14%  | -90.86%            | -48.36% |    -0.02 | 44.64%     | ok               |
| WMT        |       67 | 7.73%    | 84.51%             | -25.96% |     0.28 | 47.59%     | ok               |
| XBI        |       58 | -5.47%   | 68.19%             | -17.66% |    -0.07 | 35.27%     | ok               |
| XLB        |       69 | -16.41%  | 12.98%             | -22.10% |    -0.54 | 35.77%     | ok               |
| XLC        |       57 | 2.44%    | 43.40%             | -12.33% |     0.14 | 46.42%     | ok               |
| XLE        |       76 | -5.83%   | 43.62%             | -34.77% |    -0.06 | 48.92%     | ok               |
| XLF        |       80 | -10.14%  | 37.37%             | -23.61% |    -0.3  | 47.75%     | ok               |
| XLI        |       84 | -12.49%  | 40.68%             | -23.06% |    -0.48 | 40.77%     | ok               |
| XLK        |       48 | 27.98%   | 69.34%             | -19.09% |     0.6  | 43.76%     | ok               |
| XLM-USD    |       77 | -41.83%  | -74.56%            | -54.58% |    -0.43 | 49.62%     | ok               |
| XLP        |       61 | 17.31%   | 14.56%             | -8.04%  |     0.82 | 41.26%     | ok               |
| XLU        |       73 | -5.54%   | 20.92%             | -20.40% |    -0.2  | 40.10%     | ok               |
| XLV        |       72 | -20.30%  | 23.60%             | -22.93% |    -0.91 | 36.61%     | ok               |
| XLY        |       86 | -11.04%  | 39.05%             | -23.49% |    -0.28 | 46.26%     | ok               |
| XOM        |       59 | 8.62%    | 39.55%             | -20.29% |     0.29 | 37.44%     | ok               |
| XRP-USD    |       70 | -28.15%  | -77.03%            | -32.02% |    -0.25 | 36.59%     | ok               |
| YFI-USD    |       76 | -48.18%  | -76.38%            | -52.03% |    -0.67 | 41.95%     | ok               |
| ZEC-USD    |       56 | 23.56%   | 1737.32%           | -60.82% |     0.47 | 33.91%     | ok               |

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
|          40 | -23.60%  | -69.43%            | -46.54% |    -0.05 |       57 | 35.82%     | ok               |
|          15 | -34.23%  | -69.43%            | -56.67% |    -0.08 |       80 | 56.51%     | ok               |
|          50 | -19.64%  | -69.43%            | -44.79% |    -0.08 |       50 | 22.41%     | ok               |
|          35 | -26.80%  | -69.43%            | -50.94% |    -0.08 |       63 | 40.04%     | ok               |
|          45 | -29.22%  | -69.43%            | -48.56% |    -0.17 |       60 | 30.08%     | ok               |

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
|          15 | -13.00%  | -85.36%            | -46.50% |     0.16 |       66 | 64.75%     | ok               |
|          35 | -20.80%  | -85.36%            | -44.07% |    -0.04 |       64 | 41.95%     | ok               |
|          20 | -32.68%  | -85.36%            | -53.45% |    -0.1  |       85 | 58.05%     | ok               |
|          40 | -27.24%  | -85.36%            | -39.52% |    -0.18 |       60 | 36.40%     | ok               |
|          50 | -23.23%  | -85.36%            | -32.15% |    -0.21 |       50 | 22.03%     | ok               |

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
|          25 | -14.74%  | -62.43%            | -37.46% |     0.09 |       86 | 46.17%     | ok               |
|          30 | -22.14%  | -62.43%            | -39.38% |    -0.01 |       86 | 41.19%     | ok               |
|          20 | -36.49%  | -62.43%            | -43.18% |    -0.18 |       83 | 49.23%     | ok               |
|          15 | -39.35%  | -62.43%            | -48.81% |    -0.21 |       85 | 52.68%     | ok               |
|          35 | -46.61%  | -62.43%            | -54.61% |    -0.46 |       76 | 35.44%     | ok               |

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
|          50 | 53.60%   | -93.48%            | -21.37% |     0.81 |       46 | 19.16%     | ok               |
|          20 | 19.86%   | -93.48%            | -56.22% |     0.45 |       86 | 57.09%     | ok               |
|          35 | 17.35%   | -93.48%            | -47.74% |     0.41 |       72 | 39.27%     | ok               |
|          30 | 9.06%    | -93.48%            | -56.14% |     0.35 |       72 | 43.68%     | ok               |
|          45 | 9.22%    | -93.48%            | -46.40% |     0.31 |       64 | 26.63%     | ok               |

## ARB-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 35.60%   | -77.49%            | -35.02% |     0.53 |       58 | 25.48%     | ok               |
|          50 | 15.43%   | -77.49%            | -35.02% |     0.37 |       48 | 18.20%     | ok               |
|          40 | 10.01%   | -77.49%            | -38.69% |     0.34 |       57 | 32.57%     | ok               |
|          35 | 8.96%    | -77.49%            | -37.63% |     0.34 |       71 | 36.40%     | ok               |
|          15 | -13.11%  | -77.49%            | -61.26% |     0.2  |       97 | 58.24%     | ok               |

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
|          15 | -34.43%  | -81.08%            | -52.10% |    -0.2  |       80 | 68.39%     | ok               |
|          20 | -48.02%  | -81.08%            | -58.44% |    -0.47 |       94 | 59.58%     | ok               |
|          25 | -56.89%  | -81.08%            | -58.12% |    -0.76 |       88 | 53.45%     | ok               |
|          50 | -44.43%  | -81.08%            | -41.37% |    -0.88 |       66 | 19.73%     | ok               |
|          45 | -53.74%  | -81.08%            | -51.84% |    -0.89 |       68 | 30.46%     | ok               |

## AVAX-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 30.39%   | -76.90%            | -22.06% |     0.59 |       34 | 16.28%     | ok               |
|          40 | -0.49%   | -76.90%            | -26.35% |     0.16 |       42 | 27.01%     | ok               |
|          45 | -3.85%   | -76.90%            | -28.62% |     0.09 |       38 | 22.80%     | ok               |
|          35 | -15.61%  | -76.90%            | -33.05% |    -0.04 |       54 | 33.33%     | ok               |
|          15 | -24.73%  | -76.90%            | -43.91% |    -0.07 |       75 | 53.45%     | ok               |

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
|          15 | 5.03%    | -64.69%            | -45.51% |     0.29 |       84 | 55.75%     | ok               |
|          20 | -5.24%   | -64.69%            | -45.52% |     0.18 |       78 | 52.11%     | ok               |
|          25 | -14.75%  | -64.69%            | -48.42% |     0.06 |       80 | 48.28%     | ok               |
|          35 | -19.38%  | -64.69%            | -57.75% |    -0.02 |       74 | 42.15%     | ok               |
|          30 | -23.51%  | -64.69%            | -54.04% |    -0.07 |       84 | 46.17%     | ok               |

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
|          50 | 46.51%   | -94.64%            | -25.05% |     0.72 |       40 | 17.43%     | ok               |
|          15 | -1.81%   | -94.64%            | -44.52% |     0.29 |       67 | 59.96%     | ok               |
|          45 | -2.99%   | -94.64%            | -31.12% |     0.14 |       60 | 23.56%     | ok               |
|          40 | -6.49%   | -94.64%            | -36.29% |     0.13 |       54 | 33.14%     | ok               |
|          35 | -13.85%  | -94.64%            | -40.25% |     0.05 |       54 | 38.12%     | ok               |

## BTC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 63.90%   | -58.62%            | -21.12% |     1.01 |       60 | 43.68%     | ok               |
|          40 | 46.05%   | -58.62%            | -17.26% |     0.84 |       52 | 36.78%     | ok               |
|          45 | 23.96%   | -58.62%            | -18.66% |     0.55 |       42 | 31.03%     | ok               |
|          30 | 22.18%   | -58.62%            | -22.34% |     0.48 |       74 | 49.81%     | ok               |
|          15 | 7.48%    | -58.62%            | -29.40% |     0.27 |       87 | 68.39%     | ok               |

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
|          30 | -23.89%  | -80.75%            | -52.17% |    -0.02 |       97 | 46.93%     | ok               |
|          50 | -22.95%  | -80.75%            | -44.44% |    -0.18 |       46 | 20.50%     | ok               |
|          25 | -44.31%  | -80.75%            | -62.17% |    -0.31 |      104 | 55.75%     | ok               |
|          20 | -47.17%  | -80.75%            | -62.86% |    -0.34 |      108 | 62.07%     | ok               |
|          15 | -54.72%  | -80.75%            | -69.21% |    -0.43 |      108 | 67.05%     | ok               |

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
|          30 | 70.52%   | -86.37%            | -39.04% |     0.77 |       66 | 36.78%     | ok               |
|          35 | 46.80%   | -86.37%            | -38.75% |     0.64 |       62 | 31.61%     | ok               |
|          40 | 42.52%   | -86.37%            | -38.68% |     0.61 |       52 | 28.35%     | ok               |
|          25 | 36.85%   | -86.37%            | -49.99% |     0.55 |       69 | 41.57%     | ok               |
|          20 | 22.56%   | -86.37%            | -56.11% |     0.44 |       71 | 44.64%     | ok               |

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
|          50 | 97.54%   | 19.73%             | -43.46% |     0.81 |       42 | 16.48%     | ok               |
|          40 | 54.47%   | 19.73%             | -42.64% |     0.61 |       54 | 25.29%     | ok               |
|          45 | 35.40%   | 19.73%             | -46.93% |     0.51 |       48 | 19.73%     | ok               |
|          25 | -16.55%  | 19.73%             | -64.14% |     0.28 |       71 | 32.95%     | ok               |
|          30 | -24.16%  | 19.73%             | -64.43% |     0.22 |       63 | 30.46%     | ok               |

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
|          15 | -44.27%  | -81.40%            | -54.83% |    -0.31 |       86 | 60.54%     | ok               |
|          20 | -42.31%  | -81.40%            | -54.51% |    -0.33 |       81 | 54.41%     | ok               |
|          50 | -30.71%  | -81.40%            | -44.28% |    -0.34 |       58 | 18.58%     | ok               |
|          25 | -50.27%  | -81.40%            | -55.10% |    -0.54 |       76 | 50.19%     | ok               |
|          30 | -50.05%  | -81.40%            | -56.23% |    -0.58 |       72 | 44.83%     | ok               |

## DOT-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -62.51%  | -87.60%            | -75.42% |    -0.52 |       78 | 57.28%     | ok               |
|          40 | -49.73%  | -87.60%            | -53.38% |    -0.69 |       60 | 29.50%     | ok               |
|          50 | -44.03%  | -87.60%            | -53.14% |    -0.7  |       54 | 18.01%     | ok               |
|          20 | -65.98%  | -87.60%            | -68.53% |    -0.74 |       89 | 52.49%     | ok               |
|          30 | -62.71%  | -87.60%            | -64.62% |    -0.74 |       82 | 41.57%     | ok               |

## DXY-INDEX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 1.71%    | -0.34%             | -5.13%  |     0.29 |       40 | 35.93%     | ok               |
|          40 | 0.12%    | -0.34%             | -6.15%  |     0.04 |       64 | 51.30%     | ok               |
|          45 | -0.69%   | -0.34%             | -6.67%  |    -0.08 |       62 | 42.64%     | ok               |
|          30 | -2.27%   | -0.34%             | -9.65%  |    -0.25 |       76 | 61.69%     | ok               |
|          15 | -3.11%   | -0.34%             | -11.87% |    -0.28 |       89 | 75.97%     | ok               |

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
|          35 | -16.37%  | -79.33%            | -40.44% |    -0.09 |       52 | 33.52%     | ok               |
|          30 | -20.92%  | -79.33%            | -43.46% |    -0.16 |       60 | 36.97%     | ok               |
|          40 | -26.58%  | -79.33%            | -38.21% |    -0.35 |       54 | 27.20%     | ok               |
|          50 | -23.69%  | -79.33%            | -30.03% |    -0.37 |       32 | 17.82%     | ok               |
|          45 | -27.71%  | -79.33%            | -31.39% |    -0.42 |       38 | 21.46%     | ok               |

## ETH-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 52.38%   | -58.07%            | -30.11% |     0.71 |       65 | 47.32%     | ok               |
|          30 | 25.63%   | -58.07%            | -32.89% |     0.47 |       67 | 55.17%     | ok               |
|          40 | 21.92%   | -58.07%            | -33.11% |     0.44 |       64 | 39.08%     | ok               |
|          25 | 8.64%    | -58.07%            | -40.90% |     0.31 |       69 | 59.96%     | ok               |
|          15 | 5.50%    | -58.07%            | -42.74% |     0.29 |       83 | 72.99%     | ok               |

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
|          15 | 39.59%   | -90.06%            | -59.58% |     0.56 |       73 | 62.07%     | ok               |
|          20 | -35.17%  | -90.06%            | -66.17% |    -0.04 |       90 | 56.90%     | ok               |
|          25 | -37.64%  | -90.06%            | -65.31% |    -0.09 |       85 | 51.15%     | ok               |
|          30 | -50.04%  | -90.06%            | -66.52% |    -0.32 |       83 | 46.17%     | ok               |
|          45 | -49.17%  | -90.06%            | -51.74% |    -0.62 |       56 | 22.80%     | ok               |

## FIL-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 1.82%    | -84.78%            | -58.54% |     0.25 |       63 | 39.27%     | ok               |
|          25 | -22.80%  | -84.78%            | -70.65% |     0.02 |       76 | 43.87%     | ok               |
|          40 | -17.14%  | -84.78%            | -57.60% |    -0    |       50 | 29.69%     | ok               |
|          15 | -31.52%  | -84.78%            | -72.01% |    -0.05 |       91 | 54.21%     | ok               |
|          35 | -21.98%  | -84.78%            | -61.90% |    -0.06 |       62 | 33.33%     | ok               |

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
|          15 | 90.53%   | -87.48%            | -35.73% |     0.85 |       70 | 61.11%     | ok               |
|          35 | 77.67%   | -87.48%            | -28.36% |     0.84 |       62 | 38.70%     | ok               |
|          30 | 66.14%   | -87.48%            | -33.66% |     0.75 |       71 | 44.44%     | ok               |
|          25 | 63.32%   | -87.48%            | -35.82% |     0.72 |       78 | 49.81%     | ok               |
|          45 | 54.01%   | -87.48%            | -30.03% |     0.72 |       48 | 25.29%     | ok               |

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
|          15 | -29.69%  | -53.26%            | -58.64% |    -0.26 |       62 | 57.61%     | ok               |
|          45 | -26.35%  | -53.26%            | -49.09% |    -0.36 |       30 | 25.67%     | ok               |
|          40 | -27.95%  | -53.26%            | -51.16% |    -0.39 |       34 | 30.75%     | ok               |
|          20 | -37.81%  | -53.26%            | -63.19% |    -0.45 |       65 | 52.24%     | ok               |
|          35 | -31.95%  | -53.26%            | -56.01% |    -0.47 |       32 | 35.22%     | ok               |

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
|          30 | 4.61%    | -76.02%            | -46.14% |     0.31 |       70 | 39.66%     | ok               |
|          35 | -7.04%   | -76.02%            | -53.90% |     0.15 |       62 | 34.48%     | ok               |
|          40 | -11.49%  | -76.02%            | -50.34% |     0.09 |       60 | 30.65%     | ok               |
|          20 | -34.84%  | -76.02%            | -69.26% |    -0.02 |       83 | 48.28%     | ok               |
|          15 | -40.44%  | -76.02%            | -65.60% |    -0.07 |       81 | 52.30%     | ok               |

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
|          40 | 23.39%   | -66.13%            | -35.85% |     0.45 |       44 | 32.95%     | ok               |
|          35 | 16.15%   | -66.13%            | -46.78% |     0.39 |       54 | 36.02%     | ok               |
|          45 | 6.26%    | -66.13%            | -38.47% |     0.28 |       52 | 27.39%     | ok               |
|          30 | -13.93%  | -66.13%            | -62.99% |     0.11 |       55 | 38.89%     | ok               |
|          25 | -15.70%  | -66.13%            | -58.29% |     0.11 |       59 | 42.15%     | ok               |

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
|          15 | 181.91%  | -81.98%            | -43.31% |     1.12 |       78 | 63.03%     | ok               |
|          20 | 110.46%  | -81.98%            | -45.41% |     0.9  |       77 | 57.66%     | ok               |
|          25 | 89.17%   | -81.98%            | -49.38% |     0.81 |       78 | 54.60%     | ok               |
|          30 | 38.68%   | -81.98%            | -51.13% |     0.56 |       72 | 49.62%     | ok               |
|          50 | 21.26%   | -81.98%            | -39.71% |     0.44 |       54 | 19.54%     | ok               |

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
|          35 | 1.97%    | -59.57%            | -37.64% |     0.23 |       64 | 38.51%     | ok               |
|          45 | 2.87%    | -59.57%            | -35.24% |     0.23 |       54 | 30.46%     | ok               |
|          40 | 1.90%    | -59.57%            | -36.88% |     0.22 |       54 | 33.52%     | ok               |
|          30 | -3.70%   | -59.57%            | -35.01% |     0.17 |       72 | 42.91%     | ok               |
|          50 | -1.83%   | -59.57%            | -31.29% |     0.16 |       50 | 24.52%     | ok               |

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
|          45 | 4.79%    | -64.50%            | -36.44% |     0.24 |       54 | 32.57%     | ok               |
|          30 | 2.80%    | -64.50%            | -31.79% |     0.23 |       65 | 49.04%     | ok               |
|          35 | 3.46%    | -64.50%            | -34.70% |     0.23 |       64 | 43.10%     | ok               |
|          25 | 2.19%    | -64.50%            | -34.74% |     0.23 |       65 | 51.92%     | ok               |
|          15 | 0.25%    | -64.50%            | -46.92% |     0.22 |       79 | 62.26%     | ok               |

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
|          50 | 147.90%  | -24.99%            | -34.04% |     1.13 |       32 | 22.41%     | ok               |
|          40 | 153.49%  | -24.99%            | -45.29% |     1.08 |       46 | 32.18%     | ok               |
|          45 | 119.98%  | -24.99%            | -50.05% |     0.97 |       48 | 27.97%     | ok               |
|          30 | 82.00%   | -24.99%            | -46.14% |     0.78 |       69 | 43.30%     | ok               |
|          35 | 75.26%   | -24.99%            | -51.57% |     0.76 |       64 | 36.59%     | ok               |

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
|          50 | 57.21%   | -91.78%            | -30.63% |     0.85 |       34 | 12.07%     | ok               |
|          45 | 63.48%   | -91.78%            | -28.24% |     0.81 |       40 | 17.43%     | ok               |
|          40 | 41.49%   | -91.78%            | -43.68% |     0.6  |       46 | 25.48%     | ok               |
|          35 | -1.17%   | -91.78%            | -56.85% |     0.2  |       56 | 30.84%     | ok               |
|          30 | -11.80%  | -91.78%            | -53.52% |     0.11 |       68 | 36.40%     | ok               |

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
|          15 | -53.35%  | -72.37%            | -65.53% |    -0.22 |       81 | 60.54%     | ok               |
|          20 | -55.84%  | -72.37%            | -65.60% |    -0.35 |       89 | 55.75%     | ok               |
|          30 | -58.20%  | -72.37%            | -67.56% |    -0.47 |       78 | 45.59%     | ok               |
|          25 | -65.82%  | -72.37%            | -70.97% |    -0.62 |       90 | 50.38%     | ok               |
|          50 | -52.24%  | -72.37%            | -53.48% |    -0.64 |       68 | 25.29%     | ok               |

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
|          20 | 17.49%   | -77.49%            | -48.58% |     0.4  |       83 | 59.58%     | ok               |
|          25 | 17.57%   | -77.49%            | -46.25% |     0.4  |       75 | 55.56%     | ok               |
|          15 | 15.91%   | -77.49%            | -48.61% |     0.39 |       88 | 65.33%     | ok               |
|          30 | 11.68%   | -77.49%            | -46.25% |     0.34 |       83 | 50.00%     | ok               |
|          40 | -2.04%   | -77.49%            | -36.40% |     0.16 |       62 | 33.33%     | ok               |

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
|          15 | 21.72%   | -77.04%            | -44.97% |     0.46 |       86 | 63.60%     | ok               |
|          20 | 2.00%    | -77.04%            | -51.80% |     0.3  |       93 | 58.43%     | ok               |
|          25 | -22.99%  | -77.04%            | -51.59% |     0.04 |       89 | 52.30%     | ok               |
|          30 | -56.29%  | -77.04%            | -57.91% |    -0.53 |       92 | 46.74%     | ok               |
|          40 | -58.30%  | -77.04%            | -59.04% |    -0.72 |       84 | 33.72%     | ok               |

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
|          15 | -16.31%  | -78.98%            | -42.11% |     0.02 |       80 | 68.01%     | ok               |
|          20 | -23.32%  | -78.98%            | -46.22% |    -0.08 |       78 | 61.88%     | ok               |
|          35 | -28.53%  | -78.98%            | -36.29% |    -0.25 |       73 | 44.06%     | ok               |
|          40 | -29.08%  | -78.98%            | -33.94% |    -0.3  |       62 | 35.25%     | ok               |
|          25 | -38.90%  | -78.98%            | -44.22% |    -0.38 |       82 | 57.09%     | ok               |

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
|          15 | -43.98%  | -49.54%            | -65.72% |    -0.4  |       83 | 57.09%     | ok               |
|          35 | -38.65%  | -49.54%            | -60.94% |    -0.41 |       78 | 38.31%     | ok               |
|          30 | -42.83%  | -49.54%            | -63.60% |    -0.45 |       87 | 46.36%     | ok               |
|          25 | -48.00%  | -49.54%            | -66.89% |    -0.54 |       78 | 49.23%     | ok               |
|          40 | -44.17%  | -49.54%            | -63.28% |    -0.56 |       66 | 34.87%     | ok               |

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
|          35 | 4.52%    | -84.02%            | -42.92% |     0.25 |       52 | 28.35%     | ok               |
|          20 | -3.11%   | -84.02%            | -53.03% |     0.2  |       73 | 44.44%     | ok               |
|          40 | -0.42%   | -84.02%            | -27.16% |     0.15 |       48 | 23.75%     | ok               |
|          15 | -19.60%  | -84.02%            | -54.74% |     0.02 |       76 | 49.43%     | ok               |
|          30 | -20.57%  | -84.02%            | -50.74% |    -0.06 |       62 | 34.87%     | ok               |

## SOL-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 24.13%   | -70.07%            | -38.67% |     0.46 |       56 | 40.23%     | ok               |
|          35 | 2.08%    | -70.07%            | -44.32% |     0.24 |       70 | 46.36%     | ok               |
|          15 | -6.26%   | -70.07%            | -45.15% |     0.18 |       77 | 64.75%     | ok               |
|          45 | -5.17%   | -70.07%            | -42.89% |     0.11 |       54 | 32.95%     | ok               |
|          20 | -14.70%  | -70.07%            | -45.52% |     0.07 |       74 | 59.39%     | ok               |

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
|          15 | -66.15%  | -86.69%            | -78.12% |    -0.67 |       87 | 57.66%     | ok               |
|          35 | -58.94%  | -86.69%            | -67.75% |    -0.75 |       79 | 39.08%     | ok               |
|          40 | -58.64%  | -86.69%            | -60.91% |    -0.86 |       72 | 32.76%     | ok               |
|          20 | -71.21%  | -86.69%            | -77.48% |    -0.94 |       88 | 52.87%     | ok               |
|          50 | -51.32%  | -86.69%            | -47.23% |    -0.97 |       66 | 14.56%     | ok               |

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
|          15 | -30.06%  | -88.91%            | -66.82% |     0.06 |       92 | 59.58%     | ok               |
|          35 | -31.52%  | -88.91%            | -66.58% |    -0.14 |       70 | 35.63%     | ok               |
|          25 | -41.17%  | -88.91%            | -69.36% |    -0.14 |       84 | 46.93%     | ok               |
|          20 | -50.52%  | -88.91%            | -68.67% |    -0.24 |       90 | 52.87%     | ok               |
|          30 | -50.77%  | -88.91%            | -73.30% |    -0.33 |       83 | 42.15%     | ok               |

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
|          40 | 16.38%   | -9.58%             | -19.01% |     0.55 |       54 | 40.61%     | ok               |
|          30 | 16.78%   | -9.58%             | -21.53% |     0.54 |       58 | 50.57%     | ok               |
|          35 | 16.33%   | -9.58%             | -20.38% |     0.53 |       58 | 47.70%     | ok               |
|          20 | 15.09%   | -9.58%             | -24.45% |     0.46 |       56 | 57.66%     | ok               |
|          25 | 11.48%   | -9.58%             | -25.48% |     0.39 |       60 | 54.21%     | ok               |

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
|          50 | 105.78%  | -58.07%            | -22.21% |     1.01 |       54 | 26.05%     | ok               |
|          45 | 76.86%   | -58.07%            | -31.03% |     0.81 |       60 | 33.91%     | ok               |
|          40 | 47.17%   | -58.07%            | -44.12% |     0.62 |       68 | 41.19%     | ok               |
|          35 | 31.15%   | -58.07%            | -48.64% |     0.51 |       66 | 46.36%     | ok               |
|          25 | -6.90%   | -58.07%            | -61.61% |     0.23 |       82 | 55.56%     | ok               |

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
|          20 | 16.40%   | -90.86%            | -36.82% |     0.41 |       75 | 51.72%     | ok               |
|          25 | -14.14%  | -90.86%            | -44.74% |     0.16 |       69 | 47.51%     | ok               |
|          15 | -23.88%  | -90.86%            | -41.20% |     0.08 |       87 | 55.94%     | ok               |
|          30 | -29.14%  | -90.86%            | -48.36% |    -0.02 |       68 | 44.64%     | ok               |
|          35 | -29.12%  | -90.86%            | -52.57% |    -0.11 |       66 | 38.31%     | ok               |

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
|          15 | -38.05%  | -74.56%            | -61.51% |    -0.27 |       72 | 61.49%     | ok               |
|          25 | -35.76%  | -74.56%            | -49.14% |    -0.3  |       71 | 52.87%     | ok               |
|          40 | -36.07%  | -74.56%            | -48.64% |    -0.39 |       64 | 34.29%     | ok               |
|          30 | -41.83%  | -74.56%            | -54.58% |    -0.43 |       77 | 49.62%     | ok               |
|          35 | -41.70%  | -74.56%            | -54.63% |    -0.46 |       68 | 43.87%     | ok               |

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
|          20 | -14.78%  | -77.03%            | -37.30% |     0.03 |       76 | 57.09%     | ok               |
|          15 | -18.85%  | -77.03%            | -38.27% |    -0.01 |       79 | 61.88%     | ok               |
|          35 | -18.67%  | -77.03%            | -34.08% |    -0.06 |       78 | 45.21%     | ok               |
|          30 | -28.01%  | -77.03%            | -34.26% |    -0.19 |       73 | 50.77%     | ok               |
|          45 | -25.46%  | -77.03%            | -32.85% |    -0.21 |       60 | 30.27%     | ok               |

## YFI-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -41.61%  | -76.38%            | -57.00% |    -0.45 |       80 | 47.89%     | ok               |
|          15 | -51.75%  | -76.38%            | -62.57% |    -0.6  |       88 | 58.62%     | ok               |
|          20 | -51.77%  | -76.38%            | -65.08% |    -0.64 |       84 | 52.87%     | ok               |
|          30 | -48.18%  | -76.38%            | -52.03% |    -0.67 |       76 | 41.95%     | ok               |
|          35 | -50.80%  | -76.38%            | -50.69% |    -0.82 |       68 | 36.78%     | ok               |

## ZEC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 148.31%  | 1737.32%           | -41.34% |     0.96 |       38 | 22.99%     | ok               |
|          45 | 141.00%  | 1737.32%           | -39.84% |     0.92 |       44 | 26.63%     | ok               |
|          40 | 80.07%   | 1737.32%           | -54.22% |     0.71 |       50 | 29.50%     | ok               |
|          35 | 35.26%   | 1737.32%           | -58.17% |     0.53 |       54 | 31.23%     | ok               |
|          30 | 23.56%   | 1737.32%           | -60.82% |     0.47 |       56 | 33.91%     | ok               |
