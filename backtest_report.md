# Market Tracker Backtest Report

_Generated: 2026-12-14T13:57:07+00:00_

## Data Sources

- Crypto: Kraken -> Coinbase -> CoinGecko OHLC -> CoinPaprika fallback chain.
- Stocks / ETFs / indices: Stooq -> Yahoo Finance fallback chain.
- Data rows are generated from real market APIs. Mock OHLCV rows are not generated.

## Data Freshness

- Rows: **92,841**
- Symbols: **161**
- Date range: **2024-07-23** to **2026-12-14**

## Latest Signals

| symbol     | date                |         close |   composite_score | signal   | data_source   |
|:-----------|:--------------------|--------------:|------------------:|:---------|:--------------|
| AMGN       | 2026-12-11 00:00:00 |   472.32      |         63.25     | LONG     | Yahoo Finance |
| CMCSA      | 2026-12-11 00:00:00 |    26.38      |         70.8333   | LONG     | Yahoo Finance |
| CSCO       | 2026-12-11 00:00:00 |   117.58      |         57.75     | LONG     | Yahoo Finance |
| DIS        | 2026-12-11 00:00:00 |   131.7       |         74.75     | LONG     | Yahoo Finance |
| DXY-INDEX  | 2026-12-14 00:00:00 |   105.818     |         75.5376   | LONG     | Yahoo Finance |
| IBM        | 2026-12-11 00:00:00 |   275.3       |         75        | LONG     | Yahoo Finance |
| AAPL       | 2026-12-11 00:00:00 |   338.65      |        -15.5833   | NEUTRAL  | Yahoo Finance |
| AAVE-USD   | 2026-12-14 00:00:00 |    89.99      |        -32.75     | NEUTRAL  | Kraken API    |
| ABBV       | 2026-12-11 00:00:00 |   290.78      |         36.8333   | NEUTRAL  | Yahoo Finance |
| AGG        | 2026-12-11 00:00:00 |    96.19      |         31.4167   | NEUTRAL  | Yahoo Finance |
| ALGO-USD   | 2026-12-14 00:00:00 |     0.09392   |         -9.83333  | NEUTRAL  | Kraken API    |
| AMAT       | 2026-12-11 00:00:00 |   309.87      |        -37.8333   | NEUTRAL  | Yahoo Finance |
| AMD        | 2026-12-11 00:00:00 |   420.28      |        -64.5833   | NEUTRAL  | Yahoo Finance |
| AMZN       | 2026-12-11 00:00:00 |   252.39      |        -11.4167   | NEUTRAL  | Yahoo Finance |
| APT-USD    | 2026-12-14 00:00:00 |     0.335     |        -26.6667   | NEUTRAL  | Kraken API    |
| ARB-USD    | 2026-12-14 00:00:00 |     0.102     |        -35.4167   | NEUTRAL  | Kraken API    |
| ARKK       | 2026-12-11 00:00:00 |    69.29      |         -8.58333  | NEUTRAL  | Yahoo Finance |
| AVAX-USD   | 2026-12-14 00:00:00 |     5.717     |        -26        | NEUTRAL  | Kraken API    |
| AVGO       | 2026-12-11 00:00:00 |   350.8       |         22.1667   | NEUTRAL  | Yahoo Finance |
| BA         | 2026-12-11 00:00:00 |   159.87      |        -28.9167   | NEUTRAL  | Yahoo Finance |
| BCH-USD    | 2026-12-14 00:00:00 |   185.74      |        -46.25     | NEUTRAL  | Kraken API    |
| BND        | 2026-12-11 00:00:00 |    71.34      |         31.4167   | NEUTRAL  | Yahoo Finance |
| BONK-USD   | 2026-12-14 00:00:00 |     1.873e-06 |        -38.9167   | NEUTRAL  | Kraken API    |
| CAT        | 2026-12-11 00:00:00 |   530         |        -37.8333   | NEUTRAL  | Yahoo Finance |
| CL         | 2026-12-11 00:00:00 |    96.65      |          6.66667  | NEUTRAL  | Yahoo Finance |
| COP        | 2026-12-11 00:00:00 |   128.37      |        -41.6667   | NEUTRAL  | Yahoo Finance |
| COST       | 2026-12-11 00:00:00 |  1048.88      |          3.33333  | NEUTRAL  | Yahoo Finance |
| CVX        | 2026-12-11 00:00:00 |   198.47      |        -30.9167   | NEUTRAL  | Yahoo Finance |
| DE         | 2026-12-11 00:00:00 |   629.22      |         -9.16667  | NEUTRAL  | Yahoo Finance |
| DOGE-USD   | 2026-12-14 00:00:00 |     0.0476279 |        -51.25     | NEUTRAL  | Kraken API    |
| DOT-USD    | 2026-12-14 00:00:00 |     0.5618    |        -24        | NEUTRAL  | Kraken API    |
| EEM        | 2026-12-11 00:00:00 |    57.3       |        -30.3333   | NEUTRAL  | Yahoo Finance |
| EOG        | 2026-12-11 00:00:00 |   140         |        -69.5      | NEUTRAL  | Yahoo Finance |
| ETC-USD    | 2026-12-14 00:00:00 |     4.81      |        -50.25     | NEUTRAL  | Kraken API    |
| ETH-USD    | 2026-12-14 00:00:00 |  1451.49      |        -19.75     | NEUTRAL  | Kraken API    |
| EWJ        | 2026-12-11 00:00:00 |    87.23      |        -28.3333   | NEUTRAL  | Yahoo Finance |
| FCX        | 2026-12-11 00:00:00 |    51.04      |        -19.0833   | NEUTRAL  | Yahoo Finance |
| FXI        | 2026-12-11 00:00:00 |    31.46      |        -22.0833   | NEUTRAL  | Yahoo Finance |
| GDX        | 2026-12-11 00:00:00 |    78.86      |        -15.5833   | NEUTRAL  | Yahoo Finance |
| GDXJ       | 2026-12-11 00:00:00 |    95.1       |        -15.5833   | NEUTRAL  | Yahoo Finance |
| GE         | 2026-12-11 00:00:00 |   346.19      |         51        | NEUTRAL  | Yahoo Finance |
| GLD        | 2026-12-11 00:00:00 |   340.79      |        -15.5833   | NEUTRAL  | Yahoo Finance |
| GOOGL      | 2026-12-11 00:00:00 |   268.85      |        -39.5      | NEUTRAL  | Yahoo Finance |
| HBAR-USD   | 2026-12-14 00:00:00 |     0.04762   |        -22.6667   | NEUTRAL  | Kraken API    |
| HD         | 2026-12-11 00:00:00 |   346.02      |         18.8333   | NEUTRAL  | Yahoo Finance |
| HON        | 2026-12-11 00:00:00 |   227.76      |         24.25     | NEUTRAL  | Yahoo Finance |
| IEF        | 2026-12-11 00:00:00 |    91.73      |         29.5833   | NEUTRAL  | Yahoo Finance |
| IEMG       | 2026-12-11 00:00:00 |    70.04      |        -30.3333   | NEUTRAL  | Yahoo Finance |
| INTC       | 2026-12-11 00:00:00 |    54.65      |        -37.8333   | NEUTRAL  | Yahoo Finance |
| INTU       | 2026-12-11 00:00:00 |   277.49      |         -3.08333  | NEUTRAL  | Yahoo Finance |
| ITA        | 2026-12-11 00:00:00 |    73.34      |         54.75     | NEUTRAL  | Yahoo Finance |
| IWM        | 2026-12-11 00:00:00 |   263.25      |        -28.9167   | NEUTRAL  | Yahoo Finance |
| JNJ        | 2026-12-11 00:00:00 |   258.48      |        -32.0833   | NEUTRAL  | Yahoo Finance |
| KO         | 2026-12-11 00:00:00 |    94.18      |          7.16667  | NEUTRAL  | Yahoo Finance |
| LDO-USD    | 2026-12-14 00:00:00 |     0.189     |        -29        | NEUTRAL  | Kraken API    |
| LIN        | 2026-12-11 00:00:00 |   504.56      |        -17.1667   | NEUTRAL  | Yahoo Finance |
| LLY        | 2026-12-11 00:00:00 |  1374.86      |         26        | NEUTRAL  | Yahoo Finance |
| LRCX       | 2026-12-11 00:00:00 |   182.15      |        -52.5      | NEUTRAL  | Yahoo Finance |
| LTC-USD    | 2026-12-14 00:00:00 |    39.69      |         -4.5      | NEUTRAL  | Kraken API    |
| MCD        | 2026-12-11 00:00:00 |   283.78      |         33.5      | NEUTRAL  | Yahoo Finance |
| META       | 2026-12-11 00:00:00 |   687.34      |         60        | NEUTRAL  | Yahoo Finance |
| MPC        | 2026-12-11 00:00:00 |   347.71      |          0.333333 | NEUTRAL  | Yahoo Finance |
| MRK        | 2026-12-11 00:00:00 |   139.17      |         14.6667   | NEUTRAL  | Yahoo Finance |
| MU         | 2026-12-11 00:00:00 |   756.75      |        -10.5833   | NEUTRAL  | Yahoo Finance |
| NEAR-USD   | 2026-12-14 00:00:00 |     2.497     |        -65.25     | NEUTRAL  | Kraken API    |
| NEM        | 2026-12-11 00:00:00 |   108.16      |        -11.8333   | NEUTRAL  | Yahoo Finance |
| NFLX       | 2026-12-11 00:00:00 |    61.89      |          5.08333  | NEUTRAL  | Yahoo Finance |
| NKE        | 2026-12-11 00:00:00 |    34.16      |        -16.6667   | NEUTRAL  | Yahoo Finance |
| NOW        | 2026-12-11 00:00:00 |    75.55      |        -26.5      | NEUTRAL  | Yahoo Finance |
| OP-USD     | 2026-12-14 00:00:00 |     0.06313   |        -24.1667   | NEUTRAL  | Kraken API    |
| PEP        | 2026-12-11 00:00:00 |   133.97      |        -65.8333   | NEUTRAL  | Yahoo Finance |
| PEPE-USD   | 2026-12-14 00:00:00 |     3.582e-06 |        -16.4167   | NEUTRAL  | Kraken API    |
| PFE        | 2026-12-11 00:00:00 |    27.82      |          5.08333  | NEUTRAL  | Yahoo Finance |
| PG         | 2026-12-11 00:00:00 |   173.06      |         47.8333   | NEUTRAL  | Yahoo Finance |
| PM         | 2026-12-11 00:00:00 |   179.46      |        -25.3333   | NEUTRAL  | Yahoo Finance |
| QCOM       | 2026-12-11 00:00:00 |   155.65      |        -57.3333   | NEUTRAL  | Yahoo Finance |
| QQQ        | 2026-12-11 00:00:00 |   640.57      |        -32.0833   | NEUTRAL  | Yahoo Finance |
| RTX        | 2026-12-11 00:00:00 |   206.04      |         52.5      | NEUTRAL  | Yahoo Finance |
| SBUX       | 2026-12-11 00:00:00 |   102.76      |        -26.3333   | NEUTRAL  | Yahoo Finance |
| SCHW       | 2026-12-11 00:00:00 |    90.36      |        -56.6667   | NEUTRAL  | Yahoo Finance |
| SHIB-USD   | 2026-12-14 00:00:00 |     3.256e-06 |        -24        | NEUTRAL  | Kraken API    |
| SHY        | 2026-12-11 00:00:00 |    81.43      |        -16.25     | NEUTRAL  | Yahoo Finance |
| SKY-USD    | 2026-12-14 00:00:00 |     0.04307   |        -48.25     | NEUTRAL  | Kraken API    |
| SLV        | 2026-12-11 00:00:00 |    39.32      |        -19.0833   | NEUTRAL  | Yahoo Finance |
| SMH        | 2026-12-11 00:00:00 |   427.03      |        -37.8333   | NEUTRAL  | Yahoo Finance |
| SOXX       | 2026-12-11 00:00:00 |   133.75      |        -37.8333   | NEUTRAL  | Yahoo Finance |
| T          | 2026-12-11 00:00:00 |    22.53      |        -49.1667   | NEUTRAL  | Yahoo Finance |
| TGT        | 2026-12-11 00:00:00 |   164.3       |         16.4167   | NEUTRAL  | Yahoo Finance |
| TIA-USD    | 2026-12-14 00:00:00 |     0.2417    |        -39.75     | NEUTRAL  | Kraken API    |
| TLT        | 2026-12-11 00:00:00 |    81.78      |         32.9167   | NEUTRAL  | Yahoo Finance |
| TMO        | 2026-12-11 00:00:00 |   671.34      |         -1.16667  | NEUTRAL  | Yahoo Finance |
| TMUS       | 2026-12-11 00:00:00 |   158.27      |        -66.75     | NEUTRAL  | Yahoo Finance |
| TSLA       | 2026-12-11 00:00:00 |   349.17      |        -57.5833   | NEUTRAL  | Yahoo Finance |
| TXN        | 2026-12-11 00:00:00 |   275.85      |        -29.4167   | NEUTRAL  | Yahoo Finance |
| UNH        | 2026-12-11 00:00:00 |   341.69      |         -6.5      | NEUTRAL  | Yahoo Finance |
| UNI-USD    | 2026-12-14 00:00:00 |     4.0242    |        -28        | NEUTRAL  | Kraken API    |
| UPS        | 2026-12-11 00:00:00 |   109.63      |         28.0833   | NEUTRAL  | Yahoo Finance |
| VEA        | 2026-12-11 00:00:00 |    65.89      |        -17.0833   | NEUTRAL  | Yahoo Finance |
| VIXY       | 2026-12-11 00:00:00 |    21.33      |         -5.33333  | NEUTRAL  | Yahoo Finance |
| VNQ        | 2026-12-11 00:00:00 |    94.86      |         24.75     | NEUTRAL  | Yahoo Finance |
| VWO        | 2026-12-11 00:00:00 |    53.07      |        -28.3333   | NEUTRAL  | Yahoo Finance |
| VZ         | 2026-12-11 00:00:00 |    47.93      |         46.8333   | NEUTRAL  | Yahoo Finance |
| WMT        | 2026-12-11 00:00:00 |   124.17      |        -12.8333   | NEUTRAL  | Yahoo Finance |
| XBI        | 2026-12-11 00:00:00 |   156.33      |         17.1667   | NEUTRAL  | Yahoo Finance |
| XLB        | 2026-12-11 00:00:00 |    49.86      |        -23.4167   | NEUTRAL  | Yahoo Finance |
| XLC        | 2026-12-11 00:00:00 |   110.98      |         57.75     | NEUTRAL  | Yahoo Finance |
| XLE        | 2026-12-11 00:00:00 |    58.82      |        -61.75     | NEUTRAL  | Yahoo Finance |
| XLF        | 2026-12-11 00:00:00 |    54.31      |        -22.8333   | NEUTRAL  | Yahoo Finance |
| XLK        | 2026-12-11 00:00:00 |   156.07      |        -34.0833   | NEUTRAL  | Yahoo Finance |
| XLP        | 2026-12-11 00:00:00 |    89.28      |         -9.33333  | NEUTRAL  | Yahoo Finance |
| XLU        | 2026-12-11 00:00:00 |    41.81      |        -53        | NEUTRAL  | Yahoo Finance |
| XLV        | 2026-12-11 00:00:00 |   179.46      |          1        | NEUTRAL  | Yahoo Finance |
| XLY        | 2026-12-11 00:00:00 |   115.27      |        -16.1667   | NEUTRAL  | Yahoo Finance |
| XRP-USD    | 2026-12-14 00:00:00 |     0.77669   |        -38.3333   | NEUTRAL  | Kraken API    |
| YFI-USD    | 2026-12-14 00:00:00 |  1370.8       |        -26.5      | NEUTRAL  | Kraken API    |
| ZEC-USD    | 2026-12-14 00:00:00 |   706.85      |        -43.4167   | NEUTRAL  | Kraken API    |
| ADA-USD    | 2026-12-14 00:00:00 |     0.124033  |        -40        | SHORT    | Kraken API    |
| ADBE       | 2026-12-11 00:00:00 |   207.89      |        -37.3333   | SHORT    | Yahoo Finance |
| ATOM-USD   | 2026-12-14 00:00:00 |     0.9902    |        -36.3333   | SHORT    | Kraken API    |
| BAC        | 2026-12-11 00:00:00 |    45.33      |        -51.5833   | SHORT    | Yahoo Finance |
| BITO       | 2026-12-11 00:00:00 |    12.31      |        -45.4167   | SHORT    | Yahoo Finance |
| BLK        | 2026-12-11 00:00:00 |  1087.12      |        -33.8333   | SHORT    | Yahoo Finance |
| BTC-USD    | 2026-12-14 00:00:00 | 46896.6       |        -42.8333   | SHORT    | Kraken API    |
| C          | 2026-12-11 00:00:00 |   107.68      |        -51.0833   | SHORT    | Yahoo Finance |
| COMP-USD   | 2026-12-14 00:00:00 |    11.12      |        -57.8333   | SHORT    | Kraken API    |
| CRM        | 2026-12-11 00:00:00 |   164.55      |        -33.0833   | SHORT    | Yahoo Finance |
| CRV-USD    | 2026-12-14 00:00:00 |     0.12515   |        -35        | SHORT    | Kraken API    |
| DASH-USD   | 2026-12-14 00:00:00 |    28.508     |        -40        | SHORT    | Kraken API    |
| DBC        | 2026-12-11 00:00:00 |    28.73      |        -33.4167   | SHORT    | Yahoo Finance |
| DIA        | 2026-12-11 00:00:00 |   490.21      |        -34.1667   | SHORT    | Yahoo Finance |
| EFA        | 2026-12-11 00:00:00 |    98.44      |        -37.9167   | SHORT    | Yahoo Finance |
| FET-USD    | 2026-12-14 00:00:00 |     0.0876    |        -54.8333   | SHORT    | Kraken API    |
| FIL-USD    | 2026-12-14 00:00:00 |     0.4047    |        -31.3333   | SHORT    | Kraken API    |
| GRT-USD    | 2026-12-14 00:00:00 |     0.01416   |        -36.6667   | SHORT    | Kraken API    |
| GS         | 2026-12-11 00:00:00 |   792.53      |        -39.9167   | SHORT    | Yahoo Finance |
| HYG        | 2026-12-11 00:00:00 |    76.12      |        -31.5833   | SHORT    | Yahoo Finance |
| IBIT       | 2026-12-11 00:00:00 |    26.28      |        -45.4167   | SHORT    | Yahoo Finance |
| ICP-USD    | 2026-12-14 00:00:00 |     1.466     |        -56.0833   | SHORT    | Kraken API    |
| INJ-USD    | 2026-12-14 00:00:00 |     4.839     |        -54        | SHORT    | Kraken API    |
| JPM        | 2026-12-11 00:00:00 |   302.9       |        -37.5833   | SHORT    | Yahoo Finance |
| LINK-USD   | 2026-12-14 00:00:00 |     7.21622   |        -51.3333   | SHORT    | Kraken API    |
| MS         | 2026-12-11 00:00:00 |   162.16      |        -46.5833   | SHORT    | Yahoo Finance |
| MSFT       | 2026-12-11 00:00:00 |   439.91      |        -38.8333   | SHORT    | Yahoo Finance |
| NVDA       | 2026-12-11 00:00:00 |   127.53      |        -47.9167   | SHORT    | Yahoo Finance |
| ORCL       | 2026-12-11 00:00:00 |    97.18      |        -55.0833   | SHORT    | Yahoo Finance |
| OXY        | 2026-12-11 00:00:00 |    50.11      |        -48.75     | SHORT    | Yahoo Finance |
| POL-USD    | 2026-12-14 00:00:00 |     0.06157   |        -36.6667   | SHORT    | Kraken API    |
| RENDER-USD | 2026-12-14 00:00:00 |     1.059     |        -40.5833   | SHORT    | Kraken API    |
| SLB        | 2026-12-11 00:00:00 |    44.11      |        -48.75     | SHORT    | Yahoo Finance |
| SNX-USD    | 2026-12-14 00:00:00 |     0.1136    |        -40        | SHORT    | Kraken API    |
| SOL-USD    | 2026-12-14 00:00:00 |    57.53      |        -44        | SHORT    | Kraken API    |
| SPY        | 2026-12-11 00:00:00 |   705.29      |        -34.1667   | SHORT    | Yahoo Finance |
| SUSHI-USD  | 2026-12-14 00:00:00 |     0.1293    |        -39        | SHORT    | Kraken API    |
| TRX-USD    | 2026-12-14 00:00:00 |     0.278033  |        -33.5      | SHORT    | Kraken API    |
| USO        | 2026-12-11 00:00:00 |   128.87      |        -50.5      | SHORT    | Yahoo Finance |
| VTI        | 2026-12-11 00:00:00 |   348.38      |        -34.1667   | SHORT    | Yahoo Finance |
| WFC        | 2026-12-11 00:00:00 |    75.61      |        -39.25     | SHORT    | Yahoo Finance |
| WIF-USD    | 2026-12-14 00:00:00 |     0.1136    |        -46.3333   | SHORT    | Kraken API    |
| XLI        | 2026-12-11 00:00:00 |   163.53      |        -30.9167   | SHORT    | Yahoo Finance |
| XLM-USD    | 2026-12-14 00:00:00 |     0.121713  |        -33.5      | SHORT    | Kraken API    |
| XOM        | 2026-12-11 00:00:00 |   152.54      |        -48.75     | SHORT    | Yahoo Finance |

## Edge Summary

- Symbols with trades: **161** of 161
- Beat buy-and-hold: **38.51%** of traded symbols
- Positive return: **35.40%** of traded symbols
- Median strategy return: **-6.99%** (benchmark **12.09%**)
- Median excess vs benchmark: **-16.28%**
- Median Sharpe: **-0.03**
- Median exposure: **44.93%**

> Edge is real only if both _beat buy-and-hold_ and _median excess_ are convincingly positive across many symbols. Treat a single high-return symbol as noise.

## Portfolio Backtest

Actual capital-allocation books (not per-symbol averages). Benchmarks: `equal_weight_buyhold` (whole tracked universe), `spy_buyhold` (100% SPY), and `sixty_forty` (60% SPY / 40% AGG). `high_conf_voltarget` inverse-vol-weights the HIGH-confidence book; `conviction_long_short` is market-neutral. Judge on **Sharpe** and **max_drawdown** out-of-sample, not raw return: a fully-invested long book wins on return in a bull market but carries all the risk.

| strategy              | scope         | ann_return   | ann_vol   |   sharpe | max_drawdown   | total_return   |   avg_gross_exposure |
|:----------------------|:--------------|:-------------|:----------|---------:|:---------------|:---------------|---------------------:|
| equal_weight_buyhold  | full          | 1.22%        | 27.99%    |     0.04 | -39.53%        | -7.87%         |                 1    |
| equal_weight_buyhold  | out_of_sample | 15.38%       | 26.20%    |     0.59 | -24.61%        | 13.56%         |                 1    |
| all_signals_ew        | full          | -12.41%      | 24.04%    |    -0.52 | -51.04%        | -37.19%        |                 1    |
| all_signals_ew        | out_of_sample | -7.18%       | 22.80%    |    -0.31 | -22.67%        | -9.88%         |                 1    |
| high_conf_ew          | full          | -9.40%       | 29.99%    |    -0.31 | -43.06%        | -34.37%        |                 0.89 |
| high_conf_ew          | out_of_sample | -4.00%       | 26.70%    |    -0.15 | -29.08%        | -7.74%         |                 0.89 |
| high_conf_voltarget   | full          | -11.62%      | 26.61%    |    -0.44 | -40.21%        | -36.83%        |                 0.89 |
| high_conf_voltarget   | out_of_sample | -8.41%       | 21.64%    |    -0.39 | -27.09%        | -10.83%        |                 0.89 |
| conviction_long_short | full          | -18.40%      | 22.23%    |    -0.83 | -52.65%        | -47.00%        |                 0.96 |
| conviction_long_short | out_of_sample | -10.39%      | 18.79%    |    -0.55 | -21.38%        | -12.14%        |                 0.96 |
| spy_buyhold           | full          | -1.02%       | 14.29%    |    -0.07 | -19.00%        | -5.99%         |                 0.79 |
| spy_buyhold           | out_of_sample | -6.58%       | 11.64%    |    -0.57 | -18.34%        | -7.43%         |                 0.79 |
| sixty_forty           | full          | -1.08%       | 8.91%     |    -0.12 | -13.20%        | -4.39%         |                 0.79 |
| sixty_forty           | out_of_sample | -4.98%       | 7.40%     |    -0.67 | -12.12%        | -5.44%         |                 0.79 |

## Walk-Forward Robustness

Each book measured across contiguous time folds (each a different regime). A book has durable edge only if `mean_sharpe` is positive, `min_sharpe` isn't deeply negative, and `pct_positive_folds` is high — a single great fold doesn't count. `fold_sharpes` lists each fold oldest-to-newest.

| strategy              |   n_folds |   mean_sharpe |   median_sharpe |   min_sharpe | pct_positive_folds   | mean_return   | fold_sharpes                 |
|:----------------------|----------:|--------------:|----------------:|-------------:|:---------------------|:--------------|:-----------------------------|
| equal_weight_buyhold  |         5 |          0.23 |            0.53 |        -1.23 | 80.00%               | -0.33%        | 0.73;0.98;-1.23;0.53;0.15    |
| all_signals_ew        |         5 |         -0.74 |           -1.05 |        -1.68 | 20.00%               | -8.54%        | -1.68;-1.27;-0.09;-1.05;0.37 |
| high_conf_ew          |         5 |         -0.34 |           -0.28 |        -1.58 | 40.00%               | -7.38%        | 0.23;-1.58;0.39;-0.28;-0.46  |
| high_conf_voltarget   |         5 |         -0.5  |           -0.35 |        -1.82 | 40.00%               | -8.19%        | 0.29;-1.82;0.31;-0.35;-0.94  |
| conviction_long_short |         5 |         -0.99 |           -0.95 |        -2.38 | 40.00%               | -11.12%       | -2.19;-0.95;0.23;-2.38;0.35  |
| spy_buyhold           |         5 |         -0.32 |            0.3  |        -2.12 | 60.00%               | -0.85%        | 0.53;0.83;-1.14;0.30;-2.12   |
| sixty_forty           |         5 |         -0.41 |           -0.06 |        -2.25 | 40.00%               | -0.74%        | 0.57;0.86;-1.16;-0.06;-2.25  |

## Strategy Comparison

Each decision rule backtested over the same data. `out_of_sample` is the most recent ~35% of each symbol's history (unseen tail). A rule has real edge only if `median_excess` and `beat_benchmark_pct` stay positive out-of-sample, not just full-sample.

| strategy        | scope         |   symbols | beat_benchmark_pct   | positive_pct   | median_return   | median_benchmark   | median_excess   |   median_sharpe |   total_trades |
|:----------------|:--------------|----------:|:---------------------|:---------------|:----------------|:-------------------|:----------------|----------------:|---------------:|
| trend           | full          |       161 | 38.51%               | 35.40%         | -6.99%          | 12.09%             | -16.28%         |           -0.03 |          11471 |
| trend           | out_of_sample |       161 | 57.76%               | 42.24%         | -2.24%          | -5.64%             | 2.63%           |           -0.07 |           3963 |
| mean_reversion  | full          |       159 | 44.65%               | 51.57%         | 0.19%           | 12.09%             | -11.92%         |            0.05 |           1282 |
| mean_reversion  | out_of_sample |       130 | 63.85%               | 57.69%         | 0.38%           | -6.38%             | 7.92%           |            0.47 |            438 |
| regime_adaptive | full          |       161 | 38.51%               | 34.78%         | -7.74%          | 12.09%             | -17.14%         |           -0.01 |          11735 |
| regime_adaptive | out_of_sample |       161 | 57.76%               | 42.86%         | -2.20%          | -5.64%             | 2.39%           |           -0.07 |           4070 |

## Signal Calibration

Realized forward return in the signal's direction, grouped by confidence. HIGH should outrank LOW for the confidence score to be meaningful.

| confidence_level   |   horizon |     n | mean_return   | median_return   | win_rate   |
|:-------------------|----------:|------:|:--------------|:----------------|:-----------|
| HIGH               |         5 |  7430 | 0.18%         | 0.08%           | 51.29%     |
| MEDIUM             |         5 | 29917 | 0.15%         | 0.09%           | 51.00%     |
| LOW                |         5 |  3744 | -0.12%        | -0.15%          | 48.56%     |
| ALL                |         5 | 41091 | 0.13%         | 0.07%           | 50.83%     |
| HIGH               |        10 |  7403 | 0.54%         | 0.13%           | 51.60%     |
| MEDIUM             |        10 | 29691 | 0.43%         | 0.15%           | 51.30%     |
| LOW                |        10 |  3703 | -0.14%        | -0.10%          | 49.01%     |
| ALL                |        10 | 40797 | 0.40%         | 0.13%           | 51.14%     |
| HIGH               |        20 |  7314 | 1.29%         | 0.31%           | 52.43%     |
| MEDIUM             |        20 | 29179 | 1.43%         | 0.75%           | 54.32%     |
| LOW                |        20 |  3621 | 0.33%         | -0.06%          | 49.49%     |
| ALL                |        20 | 40114 | 1.31%         | 0.61%           | 53.54%     |

## Backtest Summary

### Data Quality / Signal Availability

- **ok**: 161 symbols

| symbol     |   trades | return   | benchmark_return   | mdd     |   sharpe | exposure   | skipped_reason   |
|:-----------|---------:|:---------|:-------------------|:--------|---------:|:-----------|:-----------------|
| AAPL       |       67 | -12.36%  | 50.50%             | -20.65% |    -0.17 | 44.93%     | ok               |
| AAVE-USD   |       75 | -54.44%  | -69.75%            | -71.32% |    -0.51 | 44.64%     | ok               |
| ABBV       |       64 | -14.99%  | 67.94%             | -30.52% |    -0.27 | 48.92%     | ok               |
| ADA-USD    |       76 | -20.85%  | -82.52%            | -52.70% |    -0.03 | 49.04%     | ok               |
| ADBE       |       72 | -0.02%   | -61.93%            | -31.20% |     0.14 | 53.08%     | ok               |
| AGG        |       66 | -6.98%   | -1.85%             | -10.18% |    -1.05 | 35.11%     | ok               |
| ALGO-USD   |       80 | -13.17%  | -57.00%            | -39.94% |     0.1  | 42.15%     | ok               |
| AMAT       |       71 | -29.86%  | 41.07%             | -51.11% |    -0.16 | 50.25%     | ok               |
| AMD        |       52 | 41.00%   | 172.91%            | -38.64% |     0.56 | 35.77%     | ok               |
| AMGN       |       67 | -15.27%  | 41.74%             | -34.19% |    -0.25 | 51.75%     | ok               |
| AMZN       |       84 | -57.48%  | 35.40%             | -59.14% |    -1.68 | 37.77%     | ok               |
| APT-USD    |       72 | 12.32%   | -93.14%            | -56.73% |     0.37 | 44.06%     | ok               |
| ARB-USD    |       79 | -11.26%  | -74.84%            | -44.34% |     0.18 | 44.25%     | ok               |
| ARKK       |       85 | -32.52%  | 45.08%             | -36.17% |    -0.47 | 44.43%     | ok               |
| ATOM-USD   |       84 | -63.00%  | -78.69%            | -68.41% |    -1.01 | 47.51%     | ok               |
| AVAX-USD   |       66 | -40.24%  | -72.37%            | -51.10% |    -0.4  | 40.80%     | ok               |
| AVGO       |       66 | -13.26%  | 114.20%            | -44.82% |     0    | 37.94%     | ok               |
| BA         |       59 | 27.81%   | -14.27%            | -24.47% |     0.53 | 53.74%     | ok               |
| BAC        |       84 | 1.73%    | 6.89%              | -19.53% |     0.12 | 49.58%     | ok               |
| BCH-USD    |       82 | -24.16%  | -65.08%            | -54.04% |    -0.07 | 47.70%     | ok               |
| BITO       |       78 | 27.85%   | -73.15%            | -37.35% |     0.47 | 42.26%     | ok               |
| BLK        |       81 | -14.81%  | 28.70%             | -26.90% |    -0.34 | 45.09%     | ok               |
| BND        |       74 | -8.09%   | -1.87%             | -11.22% |    -1.22 | 35.94%     | ok               |
| BONK-USD   |       70 | 3.69%    | -91.66%            | -50.68% |     0.29 | 44.06%     | ok               |
| BTC-USD    |       77 | 5.16%    | -60.10%            | -25.52% |     0.23 | 55.94%     | ok               |
| C          |       83 | -31.79%  | 66.53%             | -36.43% |    -0.67 | 46.26%     | ok               |
| CAT        |       70 | 41.56%   | 53.99%             | -18.46% |     0.66 | 51.75%     | ok               |
| CL         |       58 | 7.22%    | 0.10%              | -14.32% |     0.28 | 39.10%     | ok               |
| CMCSA      |       86 | -39.10%  | -26.91%            | -47.27% |    -0.94 | 46.42%     | ok               |
| COMP-USD   |       93 | -21.51%  | -76.19%            | -52.17% |     0.01 | 48.47%     | ok               |
| COP        |       68 | -16.35%  | 15.83%             | -39.33% |    -0.21 | 44.26%     | ok               |
| COST       |       57 | 5.42%    | 23.09%             | -31.32% |     0.23 | 42.60%     | ok               |
| CRM        |       68 | -6.87%   | -35.74%            | -34.87% |     0.04 | 48.59%     | ok               |
| CRV-USD    |       66 | 166.95%  | -80.15%            | -39.04% |     1.18 | 38.31%     | ok               |
| CSCO       |       66 | -2.09%   | 153.62%            | -32.54% |     0.09 | 51.75%     | ok               |
| CVX        |       73 | -17.89%  | 28.80%             | -26.75% |    -0.4  | 44.43%     | ok               |
| DASH-USD   |       59 | -9.21%   | 30.63%             | -64.43% |     0.33 | 31.03%     | ok               |
| DBC        |       66 | -6.99%   | 28.09%             | -24.16% |    -0.16 | 37.60%     | ok               |
| DE         |       76 | -12.72%  | 69.36%             | -23.32% |    -0.18 | 43.09%     | ok               |
| DIA        |       76 | -13.51%  | 21.49%             | -16.67% |    -0.74 | 40.60%     | ok               |
| DIS        |       60 | 10.08%   | 44.82%             | -27.81% |     0.3  | 49.08%     | ok               |
| DOGE-USD   |       67 | -22.68%  | -76.33%            | -60.02% |    -0.06 | 46.74%     | ok               |
| DOT-USD    |       82 | -53.50%  | -85.63%            | -63.53% |    -0.51 | 43.49%     | ok               |
| DXY-INDEX  |       40 | 1.48%    | -1.39%             | -5.13%  |     0.26 | 34.20%     | ok               |
| EEM        |       68 | -5.92%   | 34.13%             | -23.19% |    -0.08 | 41.60%     | ok               |
| EFA        |       68 | -12.55%  | 23.17%             | -13.66% |    -0.53 | 37.44%     | ok               |
| EOG        |       73 | -29.52%  | 12.09%             | -43.87% |    -0.63 | 42.10%     | ok               |
| ETC-USD    |       56 | 8.93%    | -73.67%            | -45.54% |     0.29 | 37.93%     | ok               |
| ETH-USD    |       65 | 93.14%   | -50.93%            | -30.11% |     0.99 | 49.43%     | ok               |
| EWJ        |       70 | -28.34%  | 24.19%             | -27.67% |    -0.96 | 37.60%     | ok               |
| FCX        |       71 | -22.20%  | 12.75%             | -46.57% |    -0.15 | 48.59%     | ok               |
| FET-USD    |       83 | -36.49%  | -87.78%            | -66.52% |    -0.11 | 47.32%     | ok               |
| FIL-USD    |       63 | 6.16%    | -84.21%            | -58.54% |     0.29 | 39.46%     | ok               |
| FXI        |       48 | -1.68%   | 21.05%             | -23.91% |     0.04 | 33.11%     | ok               |
| GDX        |       68 | -5.52%   | 110.57%            | -34.29% |     0.06 | 43.93%     | ok               |
| GDXJ       |       72 | -29.47%  | 107.14%            | -37.37% |    -0.31 | 43.59%     | ok               |
| GE         |       89 | -22.74%  | 101.27%            | -33.43% |    -0.34 | 50.75%     | ok               |
| GLD        |       54 | 7.40%    | 53.11%             | -19.12% |     0.26 | 46.42%     | ok               |
| GOOGL      |       57 | 66.99%   | 47.89%             | -15.14% |     1.04 | 48.25%     | ok               |
| GRT-USD    |       71 | 74.74%   | -85.29%            | -35.55% |     0.8  | 45.21%     | ok               |
| GS         |       68 | 16.35%   | 61.03%             | -13.34% |     0.43 | 47.92%     | ok               |
| HBAR-USD   |       46 | -42.29%  | -53.83%            | -56.47% |    -0.64 | 40.74%     | ok               |
| HD         |       65 | 9.61%    | -3.78%             | -17.15% |     0.31 | 45.26%     | ok               |
| HON        |       86 | -28.50%  | 6.00%              | -34.46% |    -0.73 | 51.41%     | ok               |
| HYG        |       89 | -7.74%   | -2.76%             | -10.45% |    -0.87 | 39.10%     | ok               |
| IBIT       |       46 | 101.30%  | -30.86%            | -18.95% |     1.17 | 38.01%     | ok               |
| IBM        |       77 | -23.73%  | 49.54%             | -51.45% |    -0.24 | 50.08%     | ok               |
| ICP-USD    |       70 | 13.32%   | -72.60%            | -46.15% |     0.38 | 39.85%     | ok               |
| IEF        |       78 | -10.88%  | -2.99%             | -12.74% |    -1.43 | 35.44%     | ok               |
| IEMG       |       65 | -3.86%   | 30.89%             | -24.91% |    -0.03 | 41.93%     | ok               |
| INJ-USD    |       55 | -2.01%   | -60.86%            | -62.99% |     0.23 | 39.27%     | ok               |
| INTC       |       72 | 54.79%   | 65.86%             | -60.60% |     0.6  | 50.08%     | ok               |
| INTU       |       75 | -11.26%  | -56.44%            | -34.49% |    -0.04 | 46.76%     | ok               |
| ITA        |       74 | -2.59%   | 57.86%             | -23.63% |     0.01 | 46.26%     | ok               |
| IWM        |       60 | 10.75%   | 18.25%             | -8.62%  |     0.44 | 33.44%     | ok               |
| JNJ        |       64 | 10.21%   | 69.66%             | -17.51% |     0.4  | 47.42%     | ok               |
| JPM        |       83 | -27.64%  | 44.01%             | -33.12% |    -0.81 | 45.09%     | ok               |
| KO         |       52 | 22.90%   | 44.98%             | -8.64%  |     0.78 | 40.10%     | ok               |
| LDO-USD    |       72 | 92.94%   | -77.37%            | -51.52% |     0.85 | 49.43%     | ok               |
| LIN        |       72 | -5.95%   | 12.77%             | -20.61% |    -0.14 | 41.93%     | ok               |
| LINK-USD   |       74 | 26.98%   | -52.83%            | -35.01% |     0.48 | 44.44%     | ok               |
| LLY        |       80 | -36.90%  | 56.54%             | -53.61% |    -0.6  | 47.92%     | ok               |
| LRCX       |       82 | -11.25%  | 89.80%             | -54.32% |     0.1  | 45.59%     | ok               |
| LTC-USD    |       65 | 33.66%   | -57.90%            | -32.28% |     0.55 | 50.77%     | ok               |
| MCD        |       75 | 6.29%    | 11.70%             | -21.77% |     0.27 | 42.10%     | ok               |
| META       |       72 | -37.85%  | 40.65%             | -44.69% |    -0.62 | 48.42%     | ok               |
| MPC        |       71 | 4.58%    | 112.06%            | -37.39% |     0.2  | 53.41%     | ok               |
| MRK        |       67 | -25.76%  | 11.89%             | -35.95% |    -0.51 | 43.93%     | ok               |
| MS         |       71 | 0.89%    | 56.68%             | -27.79% |     0.11 | 47.42%     | ok               |
| MSFT       |       83 | -27.34%  | -1.11%             | -36.69% |    -0.59 | 49.58%     | ok               |
| MU         |       55 | 77.26%   | 562.36%            | -64.76% |     0.72 | 51.08%     | ok               |
| NEAR-USD   |       67 | 110.11%  | -0.44%             | -47.35% |     0.9  | 43.87%     | ok               |
| NEM        |       78 | -40.89%  | 129.79%            | -43.83% |    -0.56 | 48.09%     | ok               |
| NFLX       |       84 | -4.78%   | -3.71%             | -27.17% |     0    | 49.42%     | ok               |
| NKE        |       93 | -51.75%  | -53.46%            | -55.35% |    -0.96 | 45.59%     | ok               |
| NOW        |       75 | 0.47%    | -50.65%            | -42.66% |     0.21 | 50.75%     | ok               |
| NVDA       |       77 | -9.21%   | 12.49%             | -47.95% |     0.11 | 56.15%     | ok               |
| OP-USD     |       66 | 7.85%    | -90.43%            | -57.54% |     0.31 | 37.36%     | ok               |
| ORCL       |       60 | 76.16%   | -32.09%            | -33.21% |     0.75 | 49.25%     | ok               |
| OXY        |       65 | 11.16%   | -17.05%            | -28.48% |     0.3  | 45.09%     | ok               |
| PEP        |       77 | -0.31%   | -19.43%            | -21.35% |     0.06 | 45.09%     | ok               |
| PEPE-USD   |       75 | -46.82%  | -71.02%            | -67.56% |    -0.25 | 48.28%     | ok               |
| PFE        |       83 | -39.23%  | -5.69%             | -46.97% |    -1.22 | 37.94%     | ok               |
| PG         |       57 | -12.30%  | 3.87%              | -23.32% |    -0.38 | 39.10%     | ok               |
| PM         |       79 | -13.25%  | 63.80%             | -38.30% |    -0.22 | 46.76%     | ok               |
| POL-USD    |       83 | 20.08%   | -73.14%            | -46.25% |     0.42 | 51.53%     | ok               |
| QCOM       |       77 | -35.78%  | -19.50%            | -50.90% |    -0.37 | 40.10%     | ok               |
| QQQ        |       70 | -1.92%   | 33.28%             | -15.84% |     0.04 | 41.93%     | ok               |
| RENDER-USD |       92 | -46.38%  | -70.98%            | -59.22% |    -0.33 | 47.51%     | ok               |
| RTX        |       73 | 17.83%   | 96.28%             | -16.99% |     0.46 | 52.25%     | ok               |
| SBUX       |       66 | -5.07%   | 34.75%             | -29.22% |    -0.01 | 39.93%     | ok               |
| SCHW       |       80 | -13.62%  | 38.72%             | -28.37% |    -0.27 | 47.59%     | ok               |
| SHIB-USD   |       79 | -28.40%  | -75.54%            | -48.01% |    -0.21 | 52.87%     | ok               |
| SHY        |       54 | -1.90%   | -0.66%             | -3.30%  |    -0.63 | 38.94%     | ok               |
| SKY-USD    |       87 | -40.88%  | -45.54%            | -63.60% |    -0.41 | 47.13%     | ok               |
| SLB        |       78 | -36.20%  | -10.07%            | -54.03% |    -0.65 | 49.42%     | ok               |
| SLV        |       64 | 46.55%   | 47.38%             | -37.00% |     0.65 | 44.26%     | ok               |
| SMH        |       52 | 41.42%   | 67.55%             | -33.97% |     0.63 | 43.09%     | ok               |
| SNX-USD    |       62 | -8.51%   | -82.63%            | -50.74% |     0.11 | 35.82%     | ok               |
| SOL-USD    |       72 | 12.20%   | -64.70%            | -44.99% |     0.35 | 60.73%     | ok               |
| SOXX       |       59 | 40.16%   | 65.42%             | -40.34% |     0.6  | 41.93%     | ok               |
| SPY        |       67 | -7.11%   | 27.36%             | -16.47% |    -0.19 | 45.09%     | ok               |
| SUSHI-USD  |       91 | -60.47%  | -81.85%            | -78.67% |    -0.66 | 46.93%     | ok               |
| T          |       68 | 53.36%   | 23.72%             | -17.01% |     0.96 | 56.07%     | ok               |
| TGT        |       60 | -5.82%   | 9.34%              | -30.22% |    -0.03 | 39.77%     | ok               |
| TIA-USD    |       85 | -44.16%  | -87.51%            | -73.30% |    -0.22 | 43.10%     | ok               |
| TLT        |       78 | -21.97%  | -11.61%            | -24.66% |    -1.46 | 37.94%     | ok               |
| TMO        |       63 | 46.18%   | 21.57%             | -18.85% |     0.84 | 55.07%     | ok               |
| TMUS       |       72 | -2.92%   | -10.36%            | -33.05% |     0.04 | 45.59%     | ok               |
| TRX-USD    |       58 | 22.94%   | -7.67%             | -21.53% |     0.67 | 52.49%     | ok               |
| TSLA       |       74 | -48.55%  | 41.72%             | -50.63% |    -0.5  | 39.10%     | ok               |
| TXN        |       83 | -29.18%  | 39.11%             | -46.79% |    -0.33 | 47.42%     | ok               |
| UNH        |       72 | 28.62%   | -38.40%            | -25.54% |     0.51 | 47.75%     | ok               |
| UNI-USD    |       82 | 5.00%    | -53.74%            | -60.31% |     0.33 | 52.68%     | ok               |
| UPS        |       72 | -24.58%  | -14.14%            | -35.46% |    -0.42 | 45.26%     | ok               |
| USO        |       65 | -4.22%   | 68.19%             | -37.81% |     0.08 | 32.45%     | ok               |
| VEA        |       66 | -6.86%   | 30.35%             | -16.42% |    -0.25 | 40.43%     | ok               |
| VIXY       |      104 | -84.63%  | -50.21%            | -91.73% |    -1.13 | 32.45%     | ok               |
| VNQ        |       70 | -19.35%  | 5.82%              | -24.66% |    -0.81 | 39.43%     | ok               |
| VTI        |       77 | -19.23%  | 27.29%             | -20.96% |    -0.69 | 44.93%     | ok               |
| VWO        |       78 | -14.87%  | 21.14%             | -25.04% |    -0.46 | 40.43%     | ok               |
| VZ         |       82 | -20.61%  | 23.25%             | -31.67% |    -0.61 | 42.60%     | ok               |
| WFC        |       90 | -22.63%  | 26.71%             | -32.74% |    -0.41 | 47.42%     | ok               |
| WIF-USD    |       67 | -10.36%  | -88.17%            | -57.19% |     0.19 | 45.79%     | ok               |
| WMT        |       69 | 6.55%    | 75.75%             | -25.96% |     0.25 | 47.92%     | ok               |
| XBI        |       62 | -6.60%   | 56.71%             | -19.01% |    -0.09 | 37.10%     | ok               |
| XLB        |       69 | -15.31%  | 9.86%              | -22.10% |    -0.49 | 35.11%     | ok               |
| XLC        |       59 | 0.72%    | 30.03%             | -12.33% |     0.09 | 46.59%     | ok               |
| XLE        |       81 | -2.05%   | 30.23%             | -32.15% |     0.04 | 49.25%     | ok               |
| XLF        |       80 | -15.41%  | 25.80%             | -23.61% |    -0.54 | 48.09%     | ok               |
| XLI        |       84 | -15.41%  | 29.89%             | -23.06% |    -0.59 | 41.93%     | ok               |
| XLK        |       48 | 27.98%   | 38.61%             | -19.09% |     0.6  | 43.76%     | ok               |
| XLM-USD    |       71 | -23.87%  | -66.17%            | -54.74% |    -0.08 | 50.77%     | ok               |
| XLP        |       61 | 18.57%   | 14.67%             | -8.04%  |     0.86 | 42.26%     | ok               |
| XLU        |       75 | -3.45%   | 18.98%             | -20.87% |    -0.1  | 41.43%     | ok               |
| XLV        |       76 | -22.15%  | 20.74%             | -23.11% |    -0.99 | 38.44%     | ok               |
| XLY        |       84 | -11.62%  | 21.96%             | -22.28% |    -0.29 | 46.09%     | ok               |
| XOM        |       57 | 7.76%    | 34.50%             | -20.29% |     0.27 | 37.27%     | ok               |
| XRP-USD    |       72 | 0.32%    | -71.59%            | -36.18% |     0.2  | 38.51%     | ok               |
| YFI-USD    |       78 | -44.24%  | -75.51%            | -53.02% |    -0.58 | 42.53%     | ok               |
| ZEC-USD    |       52 | 99.54%   | 1582.58%           | -56.50% |     0.78 | 34.67%     | ok               |

## AAPL Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -6.88%   | 50.50%             | -21.71% |    -0.03 |       76 | 49.75%     | ok               |
|          15 | -10.99%  | 50.50%             | -23.82% |    -0.11 |       85 | 57.24%     | ok               |
|          30 | -12.36%  | 50.50%             | -20.65% |    -0.17 |       67 | 44.93%     | ok               |
|          35 | -13.62%  | 50.50%             | -22.04% |    -0.2  |       67 | 43.59%     | ok               |
|          25 | -15.90%  | 50.50%             | -22.37% |    -0.24 |       77 | 47.09%     | ok               |

## AAVE-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -32.32%  | -69.75%            | -59.41% |    -0.05 |       80 | 58.43%     | ok               |
|          50 | -18.03%  | -69.75%            | -48.86% |    -0.05 |       50 | 24.52%     | ok               |
|          40 | -28.41%  | -69.75%            | -53.33% |    -0.11 |       57 | 38.12%     | ok               |
|          35 | -30.82%  | -69.75%            | -57.17% |    -0.13 |       63 | 42.15%     | ok               |
|          45 | -27.80%  | -69.75%            | -52.35% |    -0.15 |       60 | 32.18%     | ok               |

## ABBV Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -5.62%   | 67.94%             | -28.42% |    -0.06 |       52 | 37.44%     | ok               |
|          20 | -11.22%  | 67.94%             | -28.73% |    -0.16 |       58 | 52.08%     | ok               |
|          25 | -11.32%  | 67.94%             | -30.04% |    -0.17 |       61 | 50.58%     | ok               |
|          30 | -14.99%  | 67.94%             | -30.52% |    -0.27 |       64 | 48.92%     | ok               |
|          40 | -14.10%  | 67.94%             | -27.36% |    -0.27 |       66 | 42.26%     | ok               |

## ADA-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 15.67%   | -82.52%            | -47.98% |     0.41 |       65 | 64.94%     | ok               |
|          20 | -12.14%  | -82.52%            | -53.45% |     0.15 |       85 | 58.62%     | ok               |
|          35 | -6.73%   | -82.52%            | -44.47% |     0.14 |       66 | 43.10%     | ok               |
|          50 | -5.43%   | -82.52%            | -32.89% |     0.09 |       48 | 24.14%     | ok               |
|          40 | -12.05%  | -82.52%            | -42.52% |     0.05 |       62 | 37.93%     | ok               |

## ADBE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 23.37%   | -61.93%            | -29.07% |     0.45 |       54 | 56.74%     | ok               |
|          20 | 7.20%    | -61.93%            | -31.52% |     0.25 |       60 | 59.73%     | ok               |
|          15 | 2.49%    | -61.93%            | -34.98% |     0.18 |       67 | 61.73%     | ok               |
|          30 | -0.02%   | -61.93%            | -31.20% |     0.14 |       72 | 53.08%     | ok               |
|          35 | -7.54%   | -61.93%            | -34.68% |     0    |       74 | 45.09%     | ok               |

## AGG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -6.98%   | -1.85%             | -10.18% |    -1.05 |       66 | 35.11%     | ok               |
|          45 | -6.68%   | -1.85%             | -9.25%  |    -1.19 |       60 | 25.96%     | ok               |
|          35 | -8.10%   | -1.85%             | -10.95% |    -1.26 |       64 | 33.11%     | ok               |
|          50 | -6.15%   | -1.85%             | -8.22%  |    -1.36 |       64 | 19.13%     | ok               |
|          25 | -9.58%   | -1.85%             | -12.68% |    -1.42 |       78 | 38.10%     | ok               |

## ALGO-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -4.91%   | -57.00%            | -43.72% |     0.2  |       80 | 47.13%     | ok               |
|          30 | -13.17%  | -57.00%            | -39.94% |     0.1  |       80 | 42.15%     | ok               |
|          20 | -26.67%  | -57.00%            | -48.87% |    -0.04 |       79 | 50.00%     | ok               |
|          15 | -29.97%  | -57.00%            | -51.17% |    -0.07 |       81 | 53.45%     | ok               |
|          35 | -40.46%  | -57.00%            | -52.80% |    -0.33 |       70 | 36.40%     | ok               |

## AMAT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -23.81%  | 41.07%             | -52.01% |    -0.05 |       74 | 59.57%     | ok               |
|          30 | -29.86%  | 41.07%             | -51.11% |    -0.16 |       71 | 50.25%     | ok               |
|          35 | -31.45%  | 41.07%             | -48.31% |    -0.2  |       71 | 47.59%     | ok               |
|          20 | -39.38%  | 41.07%             | -53.80% |    -0.29 |       78 | 55.57%     | ok               |
|          25 | -39.94%  | 41.07%             | -54.08% |    -0.31 |       73 | 53.08%     | ok               |

## AMD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 59.85%   | 172.91%            | -37.12% |     0.7  |       50 | 30.95%     | ok               |
|          40 | 41.00%   | 172.91%            | -38.64% |     0.56 |       52 | 35.77%     | ok               |
|          35 | 29.30%   | 172.91%            | -38.64% |     0.47 |       60 | 37.27%     | ok               |
|          45 | 27.59%   | 172.91%            | -41.18% |     0.46 |       56 | 33.78%     | ok               |
|          30 | 9.85%    | 172.91%            | -45.67% |     0.31 |       63 | 39.93%     | ok               |

## AMGN Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -6.15%   | 41.74%             | -26.89% |    -0.02 |       66 | 57.07%     | ok               |
|          15 | -14.71%  | 41.74%             | -28.21% |    -0.2  |       65 | 61.40%     | ok               |
|          35 | -13.13%  | 41.74%             | -31.29% |    -0.2  |       69 | 48.42%     | ok               |
|          30 | -15.27%  | 41.74%             | -34.19% |    -0.25 |       67 | 51.75%     | ok               |
|          50 | -11.96%  | 41.74%             | -23.13% |    -0.26 |       56 | 32.28%     | ok               |

## AMZN Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -28.76%  | 35.40%             | -31.58% |    -0.89 |       54 | 28.12%     | ok               |
|          50 | -31.57%  | 35.40%             | -33.63% |    -1.16 |       48 | 20.97%     | ok               |
|          45 | -36.72%  | 35.40%             | -38.23% |    -1.32 |       54 | 24.46%     | ok               |
|          35 | -52.29%  | 35.40%             | -54.15% |    -1.55 |       73 | 32.28%     | ok               |
|          30 | -57.48%  | 35.40%             | -59.14% |    -1.68 |       84 | 37.77%     | ok               |

## APT-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 45.47%   | -93.14%            | -33.22% |     0.72 |       46 | 19.92%     | ok               |
|          20 | 39.74%   | -93.14%            | -56.22% |     0.57 |       84 | 56.51%     | ok               |
|          35 | 20.85%   | -93.14%            | -49.10% |     0.44 |       72 | 39.66%     | ok               |
|          30 | 12.32%   | -93.14%            | -56.73% |     0.37 |       72 | 44.06%     | ok               |
|          45 | 12.48%   | -93.14%            | -52.90% |     0.35 |       64 | 27.01%     | ok               |

## ARB-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 70.77%   | -74.84%            | -35.02% |     0.75 |       58 | 27.39%     | ok               |
|          50 | 40.24%   | -74.84%            | -35.02% |     0.56 |       48 | 19.73%     | ok               |
|          40 | 36.65%   | -74.84%            | -38.69% |     0.54 |       57 | 34.67%     | ok               |
|          35 | 25.68%   | -74.84%            | -39.59% |     0.47 |       75 | 39.08%     | ok               |
|          15 | 13.67%   | -74.84%            | -61.26% |     0.41 |       95 | 60.73%     | ok               |

## ARKK Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -19.16%  | 45.08%             | -37.76% |    -0.14 |       94 | 55.57%     | ok               |
|          20 | -23.54%  | 45.08%             | -35.46% |    -0.24 |       87 | 50.42%     | ok               |
|          30 | -32.52%  | 45.08%             | -36.17% |    -0.47 |       85 | 44.43%     | ok               |
|          35 | -36.39%  | 45.08%             | -40.67% |    -0.61 |       92 | 40.77%     | ok               |
|          25 | -39.77%  | 45.08%             | -43.03% |    -0.63 |       95 | 46.76%     | ok               |

## ATOM-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -26.68%  | -78.69%            | -54.86% |    -0.09 |       76 | 68.39%     | ok               |
|          20 | -42.81%  | -78.69%            | -60.83% |    -0.38 |       92 | 59.77%     | ok               |
|          25 | -52.57%  | -78.69%            | -59.49% |    -0.66 |       86 | 53.64%     | ok               |
|          45 | -48.83%  | -78.69%            | -55.44% |    -0.75 |       66 | 31.61%     | ok               |
|          40 | -54.62%  | -78.69%            | -60.90% |    -0.87 |       66 | 36.40%     | ok               |

## AVAX-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 58.55%   | -72.37%            | -22.06% |     0.9  |       34 | 17.82%     | ok               |
|          40 | 15.79%   | -72.37%            | -26.35% |     0.38 |       42 | 28.74%     | ok               |
|          45 | 11.88%   | -72.37%            | -28.62% |     0.33 |       38 | 24.52%     | ok               |
|          15 | -1.99%   | -72.37%            | -43.91% |     0.21 |       73 | 54.02%     | ok               |
|          35 | -1.80%   | -72.37%            | -33.05% |     0.16 |       54 | 35.06%     | ok               |

## AVGO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -13.26%  | 114.20%            | -44.82% |     0    |       66 | 37.94%     | ok               |
|          25 | -14.26%  | 114.20%            | -45.43% |    -0.01 |       70 | 40.77%     | ok               |
|          20 | -20.90%  | 114.20%            | -45.94% |    -0.08 |       79 | 44.59%     | ok               |
|          50 | -19.45%  | 114.20%            | -44.23% |    -0.12 |       56 | 26.12%     | ok               |
|          35 | -21.65%  | 114.20%            | -48.57% |    -0.13 |       76 | 35.11%     | ok               |

## BA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 49.23%   | -14.27%            | -18.09% |     0.81 |       62 | 50.08%     | ok               |
|          50 | 32.61%   | -14.27%            | -13.34% |     0.75 |       48 | 35.94%     | ok               |
|          25 | 37.50%   | -14.27%            | -26.02% |     0.65 |       61 | 56.74%     | ok               |
|          40 | 32.70%   | -14.27%            | -23.87% |     0.64 |       50 | 44.93%     | ok               |
|          20 | 31.59%   | -14.27%            | -26.02% |     0.57 |       65 | 60.23%     | ok               |

## BAC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 10.15%   | 6.89%              | -19.27% |     0.35 |       74 | 44.76%     | ok               |
|          20 | 9.57%    | 6.89%              | -16.35% |     0.31 |       88 | 56.07%     | ok               |
|          45 | 6.66%    | 6.89%              | -13.44% |     0.27 |       56 | 34.11%     | ok               |
|          50 | 5.67%    | 6.89%              | -10.04% |     0.25 |       54 | 31.11%     | ok               |
|          40 | 3.55%    | 6.89%              | -14.80% |     0.18 |       68 | 37.94%     | ok               |

## BCH-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 9.12%    | -65.08%            | -45.51% |     0.32 |       80 | 57.09%     | ok               |
|          20 | -1.54%   | -65.08%            | -45.52% |     0.22 |       74 | 53.45%     | ok               |
|          25 | -15.46%  | -65.08%            | -48.42% |     0.06 |       78 | 49.81%     | ok               |
|          35 | -19.60%  | -65.08%            | -57.75% |    -0.02 |       72 | 43.87%     | ok               |
|          30 | -24.16%  | -65.08%            | -54.04% |    -0.07 |       82 | 47.70%     | ok               |

## BITO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 33.39%   | -73.15%            | -32.05% |     0.55 |       56 | 28.95%     | ok               |
|          30 | 27.85%   | -73.15%            | -37.35% |     0.47 |       78 | 42.26%     | ok               |
|          35 | 19.71%   | -73.15%            | -40.78% |     0.39 |       70 | 38.27%     | ok               |
|          20 | 19.31%   | -73.15%            | -36.32% |     0.38 |       84 | 46.59%     | ok               |
|          50 | 16.69%   | -73.15%            | -31.98% |     0.37 |       56 | 25.62%     | ok               |

## BLK Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | -6.03%   | 28.70%             | -20.79% |    -0.1  |       86 | 40.43%     | ok               |
|          20 | -12.37%  | 28.70%             | -21.59% |    -0.24 |       84 | 50.42%     | ok               |
|          25 | -12.53%  | 28.70%             | -24.62% |    -0.26 |       77 | 47.75%     | ok               |
|          40 | -13.10%  | 28.70%             | -22.83% |    -0.34 |       76 | 35.77%     | ok               |
|          30 | -14.81%  | 28.70%             | -26.90% |    -0.34 |       81 | 45.09%     | ok               |

## BND Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -8.09%   | -1.87%             | -11.22% |    -1.22 |       74 | 35.94%     | ok               |
|          20 | -8.66%   | -1.87%             | -11.59% |    -1.23 |       74 | 41.76%     | ok               |
|          40 | -7.84%   | -1.87%             | -11.42% |    -1.29 |       66 | 31.28%     | ok               |
|          25 | -8.80%   | -1.87%             | -12.06% |    -1.3  |       78 | 39.10%     | ok               |
|          35 | -8.99%   | -1.87%             | -12.18% |    -1.4  |       72 | 33.94%     | ok               |

## BONK-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 112.02%  | -91.66%            | -35.57% |     1.07 |       42 | 18.77%     | ok               |
|          45 | 40.39%   | -91.66%            | -42.36% |     0.58 |       62 | 24.90%     | ok               |
|          15 | 38.15%   | -91.66%            | -60.36% |     0.56 |       64 | 59.96%     | ok               |
|          40 | 35.31%   | -91.66%            | -50.07% |     0.54 |       56 | 34.48%     | ok               |
|          35 | 29.63%   | -91.66%            | -51.30% |     0.49 |       56 | 39.66%     | ok               |

## BTC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 60.22%   | -60.10%            | -21.12% |     0.98 |       60 | 45.21%     | ok               |
|          40 | 42.78%   | -60.10%            | -17.26% |     0.8  |       52 | 38.31%     | ok               |
|          45 | 26.53%   | -60.10%            | -18.66% |     0.59 |       42 | 33.14%     | ok               |
|          30 | 25.32%   | -60.10%            | -22.34% |     0.52 |       72 | 51.15%     | ok               |
|          15 | 20.60%   | -60.10%            | -29.40% |     0.43 |       83 | 69.35%     | ok               |

## C Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -10.98%  | 66.53%             | -19.01% |    -0.26 |       68 | 29.28%     | ok               |
|          45 | -19.75%  | 66.53%             | -26.40% |    -0.5  |       78 | 34.78%     | ok               |
|          40 | -22.69%  | 66.53%             | -31.04% |    -0.54 |       74 | 37.60%     | ok               |
|          25 | -29.88%  | 66.53%             | -36.25% |    -0.6  |       73 | 49.08%     | ok               |
|          30 | -31.79%  | 66.53%             | -36.43% |    -0.67 |       83 | 46.26%     | ok               |

## CAT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 50.11%   | 53.99%             | -17.59% |     0.74 |       64 | 54.24%     | ok               |
|          15 | 50.64%   | 53.99%             | -17.88% |     0.73 |       66 | 62.23%     | ok               |
|          30 | 41.56%   | 53.99%             | -18.46% |     0.66 |       70 | 51.75%     | ok               |
|          20 | 40.67%   | 53.99%             | -17.74% |     0.64 |       68 | 56.91%     | ok               |
|          35 | 34.79%   | 53.99%             | -22.33% |     0.59 |       66 | 45.09%     | ok               |

## CL Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 10.16%   | 0.10%              | -12.82% |     0.4  |       40 | 25.12%     | ok               |
|          30 | 7.22%    | 0.10%              | -14.32% |     0.28 |       58 | 39.10%     | ok               |
|          45 | 6.02%    | 0.10%              | -12.44% |     0.26 |       42 | 28.29%     | ok               |
|          35 | 2.38%    | 0.10%              | -15.39% |     0.14 |       58 | 35.27%     | ok               |
|          40 | 0.86%    | 0.10%              | -15.09% |     0.09 |       48 | 30.78%     | ok               |

## CMCSA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -36.75%  | -26.91%            | -42.32% |    -0.75 |       92 | 61.23%     | ok               |
|          50 | -24.00%  | -26.91%            | -29.48% |    -0.82 |       54 | 17.30%     | ok               |
|          30 | -39.10%  | -26.91%            | -47.27% |    -0.94 |       86 | 46.42%     | ok               |
|          45 | -28.90%  | -26.91%            | -36.38% |    -0.94 |       68 | 21.96%     | ok               |
|          35 | -37.61%  | -26.91%            | -47.72% |    -0.97 |       98 | 40.77%     | ok               |

## COMP-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -21.51%  | -76.19%            | -52.17% |     0.01 |       93 | 48.47%     | ok               |
|          50 | -24.39%  | -76.19%            | -44.44% |    -0.21 |       44 | 20.31%     | ok               |
|          25 | -43.55%  | -76.19%            | -62.74% |    -0.29 |      102 | 56.90%     | ok               |
|          20 | -45.03%  | -76.19%            | -64.04% |    -0.3  |      106 | 63.03%     | ok               |
|          15 | -51.63%  | -76.19%            | -69.49% |    -0.38 |      106 | 67.62%     | ok               |

## COP Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -7.15%   | 15.83%             | -34.21% |    -0.05 |       44 | 30.45%     | ok               |
|          35 | -13.47%  | 15.83%             | -39.25% |    -0.15 |       67 | 41.60%     | ok               |
|          30 | -16.35%  | 15.83%             | -39.33% |    -0.21 |       68 | 44.26%     | ok               |
|          45 | -15.05%  | 15.83%             | -39.38% |    -0.22 |       58 | 34.44%     | ok               |
|          40 | -20.42%  | 15.83%             | -45.99% |    -0.34 |       64 | 37.60%     | ok               |

## COST Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 20.29%   | 23.09%             | -24.32% |     0.61 |       59 | 48.59%     | ok               |
|          25 | 16.81%   | 23.09%             | -24.93% |     0.53 |       56 | 45.76%     | ok               |
|          35 | 6.10%    | 23.09%             | -30.16% |     0.26 |       58 | 39.93%     | ok               |
|          30 | 5.42%    | 23.09%             | -31.32% |     0.23 |       57 | 42.60%     | ok               |
|          15 | 3.98%    | 23.09%             | -27.30% |     0.18 |       64 | 52.25%     | ok               |

## CRM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -1.06%   | -35.74%            | -47.54% |     0.14 |       87 | 59.40%     | ok               |
|          35 | -2.62%   | -35.74%            | -25.04% |     0.09 |       66 | 43.26%     | ok               |
|          25 | -5.80%   | -35.74%            | -38.49% |     0.06 |       67 | 50.58%     | ok               |
|          20 | -8.11%   | -35.74%            | -45.74% |     0.04 |       69 | 52.91%     | ok               |
|          30 | -6.87%   | -35.74%            | -34.87% |     0.04 |       68 | 48.59%     | ok               |

## CRV-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 166.95%  | -80.15%            | -39.04% |     1.18 |       66 | 38.31%     | ok               |
|          35 | 130.16%  | -80.15%            | -39.18% |     1.08 |       62 | 33.52%     | ok               |
|          25 | 128.83%  | -80.15%            | -49.41% |     1.01 |       69 | 42.72%     | ok               |
|          40 | 109.95%  | -80.15%            | -39.12% |     0.99 |       54 | 30.08%     | ok               |
|          20 | 119.32%  | -80.15%            | -55.62% |     0.97 |       71 | 45.59%     | ok               |

## CSCO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 12.94%   | 153.62%            | -25.12% |     0.35 |       60 | 39.77%     | ok               |
|          45 | 8.05%    | 153.62%            | -26.10% |     0.26 |       58 | 42.43%     | ok               |
|          20 | 2.18%    | 153.62%            | -32.07% |     0.16 |       73 | 55.24%     | ok               |
|          25 | 0.06%    | 153.62%            | -33.10% |     0.13 |       65 | 52.91%     | ok               |
|          15 | -0.83%   | 153.62%            | -29.20% |     0.12 |       76 | 60.90%     | ok               |

## CVX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -14.49%  | 28.80%             | -23.25% |    -0.29 |       77 | 47.75%     | ok               |
|          45 | -13.36%  | 28.80%             | -28.32% |    -0.31 |       67 | 35.77%     | ok               |
|          50 | -11.84%  | 28.80%             | -30.19% |    -0.32 |       58 | 31.11%     | ok               |
|          40 | -14.49%  | 28.80%             | -26.30% |    -0.33 |       77 | 39.43%     | ok               |
|          20 | -17.86%  | 28.80%             | -23.74% |    -0.38 |       79 | 49.08%     | ok               |

## DASH-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 125.01%  | 30.63%             | -43.46% |     0.91 |       42 | 18.20%     | ok               |
|          40 | 78.83%   | 30.63%             | -42.64% |     0.72 |       52 | 26.05%     | ok               |
|          45 | 54.23%   | 30.63%             | -46.93% |     0.61 |       48 | 21.46%     | ok               |
|          25 | 2.87%    | 30.63%             | -64.14% |     0.41 |       67 | 33.33%     | ok               |
|          30 | -9.21%   | 30.63%             | -64.43% |     0.33 |       59 | 31.03%     | ok               |

## DBC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 0.56%    | 28.09%             | -25.78% |     0.09 |       83 | 44.76%     | ok               |
|          25 | -4.32%   | 28.09%             | -24.57% |    -0.07 |       70 | 39.77%     | ok               |
|          20 | -4.50%   | 28.09%             | -25.42% |    -0.07 |       75 | 41.93%     | ok               |
|          30 | -6.99%   | 28.09%             | -24.16% |    -0.16 |       66 | 37.60%     | ok               |
|          50 | -9.23%   | 28.09%             | -20.31% |    -0.29 |       50 | 27.12%     | ok               |

## DE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | -8.26%   | 69.36%             | -18.87% |    -0.11 |       60 | 33.94%     | ok               |
|          25 | -10.07%  | 69.36%             | -22.14% |    -0.11 |       74 | 45.76%     | ok               |
|          20 | -11.89%  | 69.36%             | -24.57% |    -0.15 |       70 | 48.42%     | ok               |
|          30 | -12.72%  | 69.36%             | -23.32% |    -0.18 |       76 | 43.09%     | ok               |
|          50 | -11.08%  | 69.36%             | -19.43% |    -0.21 |       64 | 30.45%     | ok               |

## DIA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | -11.50%  | 21.49%             | -16.94% |    -0.64 |       72 | 37.77%     | ok               |
|          25 | -12.04%  | 21.49%             | -14.06% |    -0.64 |       72 | 42.10%     | ok               |
|          30 | -13.51%  | 21.49%             | -16.67% |    -0.74 |       76 | 40.60%     | ok               |
|          40 | -14.70%  | 21.49%             | -18.41% |    -0.88 |       76 | 34.44%     | ok               |
|          20 | -16.93%  | 21.49%             | -18.13% |    -0.9  |       78 | 45.42%     | ok               |

## DIS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 55.68%   | 44.82%             | -10.17% |     1.4  |       52 | 32.45%     | ok               |
|          40 | 26.31%   | 44.82%             | -18.75% |     0.62 |       63 | 40.27%     | ok               |
|          45 | 20.53%   | 44.82%             | -16.54% |     0.54 |       53 | 36.11%     | ok               |
|          35 | 16.45%   | 44.82%             | -25.30% |     0.43 |       71 | 45.92%     | ok               |
|          30 | 10.08%   | 44.82%             | -27.81% |     0.3  |       60 | 49.08%     | ok               |

## DOGE-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 11.07%   | -76.33%            | -58.43% |     0.36 |       74 | 63.03%     | ok               |
|          20 | -2.72%   | -76.33%            | -58.51% |     0.22 |       76 | 57.66%     | ok               |
|          25 | -17.19%  | -76.33%            | -56.53% |     0.04 |       69 | 53.26%     | ok               |
|          50 | -13.23%  | -76.33%            | -49.94% |    -0.01 |       54 | 19.16%     | ok               |
|          30 | -22.68%  | -76.33%            | -60.02% |    -0.06 |       67 | 46.74%     | ok               |

## DOT-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -52.49%  | -85.63%            | -74.41% |    -0.32 |       74 | 58.81%     | ok               |
|          50 | -35.54%  | -85.63%            | -53.14% |    -0.48 |       54 | 19.54%     | ok               |
|          40 | -41.21%  | -85.63%            | -53.38% |    -0.48 |       60 | 31.42%     | ok               |
|          30 | -53.50%  | -85.63%            | -63.53% |    -0.51 |       82 | 43.49%     | ok               |
|          20 | -57.00%  | -85.63%            | -67.69% |    -0.52 |       87 | 54.41%     | ok               |

## DXY-INDEX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 1.48%    | -1.39%             | -5.13%  |     0.26 |       40 | 34.20%     | ok               |
|          40 | -0.11%   | -1.39%             | -6.15%  |     0.01 |       64 | 49.57%     | ok               |
|          45 | -0.91%   | -1.39%             | -6.67%  |    -0.12 |       62 | 40.91%     | ok               |
|          15 | -1.77%   | -1.39%             | -10.64% |    -0.14 |       93 | 75.97%     | ok               |
|          30 | -1.41%   | -1.39%             | -8.65%  |    -0.15 |       74 | 59.74%     | ok               |

## EEM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -0.76%   | 34.13%             | -24.79% |     0.06 |       66 | 44.93%     | ok               |
|          25 | -3.87%   | 34.13%             | -24.24% |    -0.02 |       66 | 43.09%     | ok               |
|          15 | -5.82%   | 34.13%             | -25.62% |    -0.07 |       74 | 49.25%     | ok               |
|          30 | -5.92%   | 34.13%             | -23.19% |    -0.08 |       68 | 41.60%     | ok               |
|          35 | -9.18%   | 34.13%             | -23.84% |    -0.19 |       72 | 39.27%     | ok               |

## EFA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -5.13%   | 23.17%             | -10.10% |    -0.14 |       66 | 48.25%     | ok               |
|          20 | -11.91%  | 23.17%             | -12.23% |    -0.46 |       73 | 45.09%     | ok               |
|          40 | -11.49%  | 23.17%             | -13.79% |    -0.53 |       58 | 32.95%     | ok               |
|          25 | -12.99%  | 23.17%             | -12.71% |    -0.53 |       72 | 41.10%     | ok               |
|          30 | -12.55%  | 23.17%             | -13.66% |    -0.53 |       68 | 37.44%     | ok               |

## EOG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -23.94%  | 12.09%             | -40.83% |    -0.53 |       60 | 32.95%     | ok               |
|          45 | -25.54%  | 12.09%             | -38.89% |    -0.61 |       50 | 29.28%     | ok               |
|          30 | -29.52%  | 12.09%             | -43.87% |    -0.63 |       73 | 42.10%     | ok               |
|          35 | -29.13%  | 12.09%             | -41.75% |    -0.66 |       71 | 37.44%     | ok               |
|          50 | -28.99%  | 12.09%             | -37.65% |    -0.75 |       50 | 26.79%     | ok               |

## ETC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 15.19%   | -73.67%            | -42.62% |     0.37 |       48 | 34.48%     | ok               |
|          30 | 8.93%    | -73.67%            | -45.54% |     0.29 |       56 | 37.93%     | ok               |
|          50 | -2.65%   | -73.67%            | -30.03% |     0.09 |       32 | 19.16%     | ok               |
|          40 | -4.12%   | -73.67%            | -40.48% |     0.09 |       52 | 28.35%     | ok               |
|          45 | -7.78%   | -73.67%            | -35.44% |     0.02 |       38 | 22.80%     | ok               |

## ETH-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 93.14%   | -50.93%            | -30.11% |     0.99 |       65 | 49.43%     | ok               |
|          30 | 61.45%   | -50.93%            | -32.89% |     0.75 |       67 | 57.47%     | ok               |
|          40 | 54.52%   | -50.93%            | -33.11% |     0.75 |       64 | 41.19%     | ok               |
|          50 | 40.46%   | -50.93%            | -31.12% |     0.66 |       68 | 30.08%     | ok               |
|          25 | 44.36%   | -50.93%            | -40.90% |     0.62 |       65 | 61.49%     | ok               |

## EWJ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -23.51%  | 24.19%             | -28.29% |    -0.7  |       64 | 40.77%     | ok               |
|          15 | -27.67%  | 24.19%             | -29.57% |    -0.81 |       76 | 44.09%     | ok               |
|          25 | -28.02%  | 24.19%             | -28.14% |    -0.89 |       68 | 39.43%     | ok               |
|          30 | -28.34%  | 24.19%             | -27.67% |    -0.96 |       70 | 37.60%     | ok               |
|          35 | -31.95%  | 24.19%             | -30.57% |    -1.14 |       74 | 35.44%     | ok               |

## FCX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 12.80%   | 12.75%             | -29.52% |     0.32 |       54 | 35.94%     | ok               |
|          50 | 5.62%    | 12.75%             | -26.57% |     0.23 |       58 | 31.95%     | ok               |
|          40 | -2.01%   | 12.75%             | -40.26% |     0.13 |       66 | 40.43%     | ok               |
|          30 | -22.20%  | 12.75%             | -46.57% |    -0.15 |       71 | 48.59%     | ok               |
|          20 | -26.16%  | 12.75%             | -52.91% |    -0.18 |       81 | 56.57%     | ok               |

## FET-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 48.78%   | -87.78%            | -59.58% |     0.61 |       73 | 61.88%     | ok               |
|          25 | -20.82%  | -87.78%            | -65.31% |     0.1  |       83 | 51.72%     | ok               |
|          20 | -23.27%  | -87.78%            | -66.17% |     0.09 |       88 | 57.09%     | ok               |
|          30 | -36.49%  | -87.78%            | -66.52% |    -0.11 |       83 | 47.32%     | ok               |
|          45 | -41.15%  | -87.78%            | -51.19% |    -0.45 |       56 | 23.95%     | ok               |

## FIL-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 6.16%    | -84.21%            | -58.54% |     0.29 |       63 | 39.46%     | ok               |
|          25 | -8.85%   | -84.21%            | -70.65% |     0.17 |       74 | 43.68%     | ok               |
|          15 | -11.86%  | -84.21%            | -72.01% |     0.16 |       87 | 54.02%     | ok               |
|          20 | -25.41%  | -84.21%            | -74.98% |     0    |       92 | 49.81%     | ok               |
|          40 | -17.72%  | -84.21%            | -57.60% |    -0.01 |       48 | 30.08%     | ok               |

## FXI Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 2.28%    | 21.05%             | -21.68% |     0.14 |       51 | 37.77%     | ok               |
|          25 | 0.53%    | 21.05%             | -22.57% |     0.1  |       50 | 34.44%     | ok               |
|          20 | -0.95%   | 21.05%             | -24.53% |     0.06 |       48 | 35.77%     | ok               |
|          30 | -1.68%   | 21.05%             | -23.91% |     0.04 |       48 | 33.11%     | ok               |
|          35 | -5.91%   | 21.05%             | -27.53% |    -0.07 |       50 | 30.28%     | ok               |

## GDX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -3.67%   | 110.57%            | -34.42% |     0.07 |       66 | 37.94%     | ok               |
|          30 | -5.52%   | 110.57%            | -34.29% |     0.06 |       68 | 43.93%     | ok               |
|          35 | -9.24%   | 110.57%            | -38.67% |    -0.01 |       74 | 40.60%     | ok               |
|          20 | -12.07%  | 110.57%            | -36.49% |    -0.02 |       86 | 50.75%     | ok               |
|          50 | -17.58%  | 110.57%            | -37.99% |    -0.2  |       52 | 33.61%     | ok               |

## GDXJ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -25.28%  | 107.14%            | -38.06% |    -0.18 |       76 | 51.25%     | ok               |
|          35 | -28.43%  | 107.14%            | -39.40% |    -0.3  |       74 | 40.77%     | ok               |
|          30 | -29.47%  | 107.14%            | -37.37% |    -0.31 |       72 | 43.59%     | ok               |
|          25 | -35.01%  | 107.14%            | -42.08% |    -0.38 |       77 | 46.92%     | ok               |
|          40 | -31.16%  | 107.14%            | -47.30% |    -0.39 |       68 | 38.27%     | ok               |

## GE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 1.03%    | 101.27%            | -21.25% |     0.12 |       62 | 34.61%     | ok               |
|          45 | -11.53%  | 101.27%            | -21.88% |    -0.15 |       76 | 37.77%     | ok               |
|          20 | -21.33%  | 101.27%            | -31.72% |    -0.29 |       80 | 55.24%     | ok               |
|          25 | -21.83%  | 101.27%            | -33.61% |    -0.31 |       83 | 52.75%     | ok               |
|          30 | -22.74%  | 101.27%            | -33.43% |    -0.34 |       89 | 50.75%     | ok               |

## GLD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 12.69%   | 53.11%             | -17.29% |     0.37 |       54 | 48.25%     | ok               |
|          20 | 11.16%   | 53.11%             | -19.14% |     0.34 |       55 | 49.92%     | ok               |
|          30 | 7.40%    | 53.11%             | -19.12% |     0.26 |       54 | 46.42%     | ok               |
|          35 | 4.79%    | 53.11%             | -20.46% |     0.2  |       54 | 43.76%     | ok               |
|          15 | 1.82%    | 53.11%             | -22.83% |     0.14 |       59 | 53.41%     | ok               |

## GOOGL Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 75.15%   | 47.89%             | -14.60% |     1.12 |       59 | 50.92%     | ok               |
|          35 | 69.68%   | 47.89%             | -17.38% |     1.09 |       59 | 44.43%     | ok               |
|          20 | 71.56%   | 47.89%             | -14.60% |     1.06 |       65 | 53.08%     | ok               |
|          45 | 59.52%   | 47.89%             | -11.66% |     1.06 |       50 | 37.10%     | ok               |
|          15 | 73.69%   | 47.89%             | -15.62% |     1.05 |       66 | 57.74%     | ok               |

## GRT-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 115.92%  | -85.29%            | -35.73% |     0.96 |       68 | 61.30%     | ok               |
|          35 | 84.08%   | -85.29%            | -28.74% |     0.88 |       62 | 39.66%     | ok               |
|          45 | 67.84%   | -85.29%            | -36.59% |     0.82 |       48 | 26.44%     | ok               |
|          25 | 78.76%   | -85.29%            | -35.82% |     0.8  |       76 | 50.38%     | ok               |
|          30 | 74.74%   | -85.29%            | -35.55% |     0.8  |       71 | 45.21%     | ok               |

## GS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 33.10%   | 61.03%             | -19.08% |     0.65 |       68 | 55.91%     | ok               |
|          20 | 28.55%   | 61.03%             | -13.82% |     0.62 |       66 | 52.41%     | ok               |
|          25 | 18.95%   | 61.03%             | -15.85% |     0.46 |       66 | 50.42%     | ok               |
|          35 | 17.36%   | 61.03%             | -14.82% |     0.45 |       68 | 45.09%     | ok               |
|          30 | 16.35%   | 61.03%             | -13.34% |     0.43 |       68 | 47.92%     | ok               |

## HBAR-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -28.34%  | -53.83%            | -58.64% |    -0.24 |       58 | 58.02%     | ok               |
|          45 | -26.35%  | -53.83%            | -49.09% |    -0.37 |       30 | 26.54%     | ok               |
|          40 | -27.95%  | -53.83%            | -51.16% |    -0.39 |       34 | 31.79%     | ok               |
|          20 | -38.23%  | -53.83%            | -63.19% |    -0.47 |       65 | 53.09%     | ok               |
|          35 | -31.95%  | -53.83%            | -56.01% |    -0.48 |       32 | 36.42%     | ok               |

## HD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 9.61%    | -3.78%             | -17.15% |     0.31 |       65 | 45.26%     | ok               |
|          40 | 8.31%    | -3.78%             | -14.18% |     0.3  |       74 | 35.11%     | ok               |
|          25 | 8.70%    | -3.78%             | -17.56% |     0.29 |       69 | 47.09%     | ok               |
|          45 | 7.08%    | -3.78%             | -13.34% |     0.27 |       50 | 29.95%     | ok               |
|          35 | 5.68%    | -3.78%             | -17.48% |     0.22 |       72 | 40.60%     | ok               |

## HON Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -12.75%  | 6.00%              | -22.34% |    -0.34 |       62 | 29.78%     | ok               |
|          45 | -17.21%  | 6.00%              | -25.07% |    -0.47 |       62 | 34.11%     | ok               |
|          30 | -28.50%  | 6.00%              | -34.46% |    -0.73 |       86 | 51.41%     | ok               |
|          35 | -27.44%  | 6.00%              | -32.56% |    -0.74 |       84 | 46.59%     | ok               |
|          40 | -31.16%  | 6.00%              | -35.04% |    -0.91 |       76 | 38.77%     | ok               |

## HYG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -5.75%   | -2.76%             | -8.51%  |    -0.66 |       72 | 34.11%     | ok               |
|          25 | -6.74%   | -2.76%             | -10.71% |    -0.72 |       87 | 42.60%     | ok               |
|          20 | -7.29%   | -2.76%             | -11.24% |    -0.78 |       90 | 44.76%     | ok               |
|          45 | -7.15%   | -2.76%             | -9.47%  |    -0.87 |       72 | 30.62%     | ok               |
|          30 | -7.74%   | -2.76%             | -10.45% |    -0.87 |       89 | 39.10%     | ok               |

## IBIT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 145.82%  | -30.86%            | -19.20% |     1.39 |       48 | 45.13%     | ok               |
|          45 | 101.03%  | -30.86%            | -17.37% |     1.27 |       38 | 27.90%     | ok               |
|          50 | 88.11%   | -30.86%            | -17.37% |     1.2  |       34 | 25.66%     | ok               |
|          30 | 101.30%  | -30.86%            | -18.95% |     1.17 |       46 | 38.01%     | ok               |
|          40 | 87.44%   | -30.86%            | -22.57% |     1.13 |       42 | 31.46%     | ok               |

## IBM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -17.29%  | 49.54%             | -51.25% |    -0.09 |       91 | 62.23%     | ok               |
|          35 | -19.73%  | 49.54%             | -47.14% |    -0.18 |       73 | 46.42%     | ok               |
|          30 | -23.73%  | 49.54%             | -51.45% |    -0.24 |       77 | 50.08%     | ok               |
|          20 | -29.57%  | 49.54%             | -55.94% |    -0.33 |       79 | 55.07%     | ok               |
|          50 | -27.35%  | 49.54%             | -45.97% |    -0.37 |       48 | 34.11%     | ok               |

## ICP-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 13.32%   | -72.60%            | -46.15% |     0.38 |       70 | 39.85%     | ok               |
|          35 | 4.06%    | -72.60%            | -52.30% |     0.27 |       62 | 34.48%     | ok               |
|          40 | 1.19%    | -72.60%            | -46.01% |     0.23 |       58 | 30.65%     | ok               |
|          20 | -31.00%  | -72.60%            | -69.64% |     0.02 |       83 | 47.89%     | ok               |
|          15 | -33.44%  | -72.60%            | -66.03% |     0.01 |       81 | 51.15%     | ok               |

## IEF Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -7.05%   | -2.99%             | -9.87%  |    -0.81 |       76 | 43.09%     | ok               |
|          15 | -8.27%   | -2.99%             | -10.47% |    -0.94 |       76 | 44.93%     | ok               |
|          40 | -8.49%   | -2.99%             | -10.39% |    -1.21 |       64 | 28.12%     | ok               |
|          45 | -8.44%   | -2.99%             | -10.11% |    -1.26 |       62 | 24.96%     | ok               |
|          35 | -10.10%  | -2.99%             | -11.68% |    -1.38 |       76 | 32.11%     | ok               |

## IEMG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -0.86%   | 30.89%             | -24.18% |     0.05 |       64 | 44.09%     | ok               |
|          20 | -3.58%   | 30.89%             | -25.09% |    -0.02 |       62 | 45.92%     | ok               |
|          30 | -3.86%   | 30.89%             | -24.91% |    -0.03 |       65 | 41.93%     | ok               |
|          35 | -4.47%   | 30.89%             | -22.99% |    -0.06 |       68 | 39.77%     | ok               |
|          40 | -9.26%   | 30.89%             | -19.61% |    -0.22 |       66 | 37.27%     | ok               |

## INJ-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 40.48%   | -60.86%            | -35.85% |     0.58 |       44 | 33.33%     | ok               |
|          35 | 32.24%   | -60.86%            | -46.78% |     0.51 |       54 | 36.40%     | ok               |
|          45 | 17.40%   | -60.86%            | -39.60% |     0.39 |       52 | 27.97%     | ok               |
|          30 | -2.01%   | -60.86%            | -62.99% |     0.23 |       55 | 39.27%     | ok               |
|          25 | -3.73%   | -60.86%            | -60.51% |     0.23 |       61 | 42.53%     | ok               |

## INTC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 108.30%  | 65.86%             | -49.32% |     0.88 |       60 | 35.94%     | ok               |
|          50 | 101.83%  | 65.86%             | -48.35% |     0.86 |       64 | 32.11%     | ok               |
|          20 | 58.98%   | 65.86%             | -52.47% |     0.62 |       82 | 57.07%     | ok               |
|          40 | 55.89%   | 65.86%             | -55.86% |     0.62 |       72 | 40.43%     | ok               |
|          25 | 55.85%   | 65.86%             | -56.41% |     0.61 |       81 | 52.75%     | ok               |

## INTU Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 8.58%    | -56.44%            | -29.51% |     0.27 |       67 | 27.12%     | ok               |
|          45 | 3.73%    | -56.44%            | -31.90% |     0.18 |       63 | 31.28%     | ok               |
|          35 | 1.80%    | -56.44%            | -38.88% |     0.16 |       69 | 40.60%     | ok               |
|          25 | -3.07%   | -56.44%            | -31.92% |     0.09 |       70 | 49.92%     | ok               |
|          15 | -4.19%   | -56.44%            | -37.05% |     0.08 |       82 | 56.07%     | ok               |

## ITA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 2.97%    | 57.86%             | -22.29% |     0.16 |       62 | 33.28%     | ok               |
|          30 | -2.59%   | 57.86%             | -23.63% |     0.01 |       74 | 46.26%     | ok               |
|          15 | -4.30%   | 57.86%             | -29.55% |    -0.01 |       78 | 59.07%     | ok               |
|          40 | -3.81%   | 57.86%             | -22.84% |    -0.05 |       70 | 38.10%     | ok               |
|          35 | -6.56%   | 57.86%             | -23.90% |    -0.12 |       70 | 42.26%     | ok               |

## IWM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd    |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:-------|---------:|---------:|:-----------|:-----------------|
|          25 | 15.42%   | 18.25%             | -9.18% |     0.59 |       60 | 35.44%     | ok               |
|          20 | 12.15%   | 18.25%             | -9.67% |     0.47 |       70 | 36.94%     | ok               |
|          40 | 9.67%    | 18.25%             | -9.00% |     0.44 |       46 | 27.95%     | ok               |
|          30 | 10.75%   | 18.25%             | -8.62% |     0.44 |       60 | 33.44%     | ok               |
|          15 | 10.71%   | 18.25%             | -8.96% |     0.41 |       88 | 42.76%     | ok               |

## JNJ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 16.38%   | 69.66%             | -10.97% |     0.65 |       38 | 34.94%     | ok               |
|          15 | 14.82%   | 69.66%             | -18.02% |     0.51 |       62 | 54.41%     | ok               |
|          30 | 10.21%   | 69.66%             | -17.51% |     0.4  |       64 | 47.42%     | ok               |
|          20 | 9.52%    | 69.66%             | -17.61% |     0.37 |       68 | 50.92%     | ok               |
|          40 | 6.85%    | 69.66%             | -14.77% |     0.3  |       56 | 42.76%     | ok               |

## JPM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -1.21%   | 44.01%             | -15.90% |     0.01 |       52 | 30.45%     | ok               |
|          45 | -11.40%  | 44.01%             | -21.91% |    -0.33 |       56 | 33.11%     | ok               |
|          20 | -21.39%  | 44.01%             | -33.59% |    -0.46 |       90 | 49.75%     | ok               |
|          40 | -19.14%  | 44.01%             | -28.47% |    -0.57 |       70 | 36.77%     | ok               |
|          35 | -23.23%  | 44.01%             | -30.79% |    -0.7  |       82 | 40.77%     | ok               |

## KO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 22.28%   | 44.98%             | -9.09%  |     0.81 |       54 | 35.77%     | ok               |
|          30 | 22.90%   | 44.98%             | -8.64%  |     0.78 |       52 | 40.10%     | ok               |
|          35 | 20.75%   | 44.98%             | -8.73%  |     0.73 |       56 | 38.77%     | ok               |
|          25 | 16.91%   | 44.98%             | -10.61% |     0.6  |       58 | 42.76%     | ok               |
|          50 | 8.05%    | 44.98%             | -16.13% |     0.36 |       44 | 30.28%     | ok               |

## LDO-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 304.13%  | -77.37%            | -43.72% |     1.4  |       76 | 62.84%     | ok               |
|          20 | 203.22%  | -77.37%            | -45.80% |     1.19 |       77 | 57.85%     | ok               |
|          25 | 159.10%  | -77.37%            | -49.75% |     1.07 |       78 | 54.60%     | ok               |
|          30 | 92.94%   | -77.37%            | -51.52% |     0.85 |       72 | 49.43%     | ok               |
|          50 | 32.94%   | -77.37%            | -39.71% |     0.56 |       54 | 20.11%     | ok               |

## LIN Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -2.31%   | 12.77%             | -23.00% |    -0.01 |       64 | 47.92%     | ok               |
|          25 | -2.23%   | 12.77%             | -22.01% |    -0.01 |       71 | 44.93%     | ok               |
|          45 | -4.57%   | 12.77%             | -17.04% |    -0.13 |       46 | 25.29%     | ok               |
|          30 | -5.95%   | 12.77%             | -20.61% |    -0.14 |       72 | 41.93%     | ok               |
|          15 | -6.98%   | 12.77%             | -23.70% |    -0.16 |       71 | 50.92%     | ok               |

## LINK-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 39.29%   | -52.83%            | -34.16% |     0.6  |       54 | 31.80%     | ok               |
|          40 | 37.98%   | -52.83%            | -36.88% |     0.58 |       54 | 34.87%     | ok               |
|          35 | 38.07%   | -52.83%            | -35.24% |     0.58 |       64 | 39.85%     | ok               |
|          50 | 32.92%   | -52.83%            | -28.65% |     0.55 |       50 | 25.86%     | ok               |
|          30 | 26.98%   | -52.83%            | -35.01% |     0.48 |       74 | 44.44%     | ok               |

## LLY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -1.09%   | 56.54%             | -38.23% |     0.09 |       50 | 33.61%     | ok               |
|          15 | -8.70%   | 56.54%             | -48.12% |     0.01 |       68 | 59.07%     | ok               |
|          45 | -16.44%  | 56.54%             | -42.99% |    -0.2  |       60 | 37.60%     | ok               |
|          20 | -26.40%  | 56.54%             | -52.31% |    -0.33 |       77 | 53.58%     | ok               |
|          40 | -27.85%  | 56.54%             | -46.54% |    -0.43 |       70 | 40.77%     | ok               |

## LRCX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -2.59%   | 89.80%             | -56.69% |     0.21 |       80 | 54.24%     | ok               |
|          35 | -5.02%   | 89.80%             | -51.25% |     0.16 |       78 | 44.93%     | ok               |
|          20 | -10.13%  | 89.80%             | -56.46% |     0.13 |       83 | 50.25%     | ok               |
|          30 | -11.25%  | 89.80%             | -54.32% |     0.1  |       82 | 45.59%     | ok               |
|          25 | -20.11%  | 89.80%             | -56.42% |     0.02 |       82 | 48.09%     | ok               |

## LTC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 34.53%   | -57.90%            | -36.35% |     0.57 |       64 | 44.83%     | ok               |
|          45 | 32.17%   | -57.90%            | -36.44% |     0.56 |       54 | 33.91%     | ok               |
|          30 | 33.66%   | -57.90%            | -32.28% |     0.55 |       65 | 50.77%     | ok               |
|          25 | 31.25%   | -57.90%            | -35.65% |     0.53 |       63 | 53.45%     | ok               |
|          15 | 27.17%   | -57.90%            | -46.92% |     0.48 |       77 | 62.84%     | ok               |

## MCD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 6.29%    | 11.70%             | -21.77% |     0.27 |       75 | 42.10%     | ok               |
|          50 | 4.68%    | 11.70%             | -10.05% |     0.25 |       52 | 25.79%     | ok               |
|          35 | 4.84%    | 11.70%             | -17.53% |     0.23 |       69 | 38.60%     | ok               |
|          25 | 2.19%    | 11.70%             | -23.51% |     0.13 |       75 | 45.09%     | ok               |
|          20 | -1.19%   | 11.70%             | -24.55% |     0.03 |       78 | 48.42%     | ok               |

## META Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | -15.30%  | 40.65%             | -37.10% |    -0.18 |       62 | 37.10%     | ok               |
|          50 | -15.18%  | 40.65%             | -38.90% |    -0.19 |       62 | 32.95%     | ok               |
|          40 | -19.69%  | 40.65%             | -40.49% |    -0.25 |       64 | 40.27%     | ok               |
|          35 | -31.12%  | 40.65%             | -40.80% |    -0.49 |       77 | 45.76%     | ok               |
|          30 | -37.85%  | 40.65%             | -44.69% |    -0.62 |       72 | 48.42%     | ok               |

## MPC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 21.01%   | 112.06%            | -18.24% |     0.46 |       52 | 41.60%     | ok               |
|          40 | 19.02%   | 112.06%            | -20.11% |     0.42 |       62 | 48.25%     | ok               |
|          45 | 16.93%   | 112.06%            | -19.46% |     0.4  |       58 | 45.59%     | ok               |
|          35 | 16.33%   | 112.06%            | -31.08% |     0.38 |       70 | 50.92%     | ok               |
|          30 | 4.58%    | 112.06%            | -37.39% |     0.2  |       71 | 53.41%     | ok               |

## MRK Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -13.12%  | 11.89%             | -25.65% |    -0.16 |       78 | 51.75%     | ok               |
|          25 | -15.04%  | 11.89%             | -31.07% |    -0.22 |       70 | 45.26%     | ok               |
|          20 | -19.21%  | 11.89%             | -29.34% |    -0.32 |       75 | 48.59%     | ok               |
|          50 | -16.35%  | 11.89%             | -23.30% |    -0.35 |       60 | 29.78%     | ok               |
|          45 | -18.43%  | 11.89%             | -25.38% |    -0.38 |       61 | 33.11%     | ok               |

## MS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 8.46%    | 56.68%             | -21.03% |     0.29 |       64 | 38.44%     | ok               |
|          20 | 3.61%    | 56.68%             | -25.68% |     0.17 |       71 | 52.25%     | ok               |
|          15 | 3.01%    | 56.68%             | -22.02% |     0.16 |       74 | 56.57%     | ok               |
|          30 | 0.89%    | 56.68%             | -27.79% |     0.11 |       71 | 47.42%     | ok               |
|          25 | -0.70%   | 56.68%             | -28.36% |     0.07 |       69 | 49.58%     | ok               |

## MSFT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | -16.15%  | -1.11%             | -22.24% |    -0.39 |       68 | 34.61%     | ok               |
|          35 | -24.09%  | -1.11%             | -32.77% |    -0.52 |       75 | 44.76%     | ok               |
|          40 | -23.25%  | -1.11%             | -32.13% |    -0.53 |       71 | 38.60%     | ok               |
|          50 | -21.16%  | -1.11%             | -24.65% |    -0.57 |       60 | 29.95%     | ok               |
|          30 | -27.34%  | -1.11%             | -36.69% |    -0.59 |       83 | 49.58%     | ok               |

## MU Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 95.71%   | 562.36%            | -61.12% |     0.81 |       60 | 46.09%     | ok               |
|          45 | 84.18%   | 562.36%            | -62.28% |     0.77 |       62 | 43.26%     | ok               |
|          15 | 87.08%   | 562.36%            | -61.96% |     0.74 |       60 | 59.07%     | ok               |
|          30 | 77.26%   | 562.36%            | -64.76% |     0.72 |       55 | 51.08%     | ok               |
|          35 | 72.36%   | 562.36%            | -65.13% |     0.7  |       67 | 48.75%     | ok               |

## NEAR-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 162.61%  | -0.44%             | -37.89% |     1.18 |       30 | 22.22%     | ok               |
|          40 | 166.67%  | -0.44%             | -43.54% |     1.13 |       44 | 32.38%     | ok               |
|          45 | 131.42%  | -0.44%             | -48.45% |     1.01 |       46 | 28.16%     | ok               |
|          30 | 110.11%  | -0.44%             | -47.35% |     0.9  |       67 | 43.87%     | ok               |
|          35 | 102.33%  | -0.44%             | -52.65% |     0.88 |       62 | 37.16%     | ok               |

## NEM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -25.89%  | 129.79%            | -42.08% |    -0.2  |       71 | 57.57%     | ok               |
|          20 | -26.06%  | 129.79%            | -36.55% |    -0.23 |       77 | 52.58%     | ok               |
|          50 | -28.39%  | 129.79%            | -35.31% |    -0.36 |       52 | 36.11%     | ok               |
|          25 | -37.35%  | 129.79%            | -44.29% |    -0.46 |       74 | 50.25%     | ok               |
|          30 | -40.89%  | 129.79%            | -43.83% |    -0.56 |       78 | 48.09%     | ok               |

## NFLX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 18.75%   | -3.71%             | -16.28% |     0.54 |       40 | 27.95%     | ok               |
|          40 | 19.48%   | -3.71%             | -20.78% |     0.52 |       52 | 36.27%     | ok               |
|          35 | 14.46%   | -3.71%             | -18.30% |     0.4  |       80 | 41.43%     | ok               |
|          15 | 8.59%    | -3.71%             | -26.59% |     0.27 |       78 | 62.73%     | ok               |
|          45 | 6.50%    | -3.71%             | -18.06% |     0.24 |       56 | 31.95%     | ok               |

## NKE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -26.28%  | -53.46%            | -32.70% |    -0.5  |       67 | 30.12%     | ok               |
|          35 | -37.19%  | -53.46%            | -42.13% |    -0.72 |       75 | 37.27%     | ok               |
|          25 | -45.67%  | -53.46%            | -51.20% |    -0.75 |       89 | 50.58%     | ok               |
|          20 | -47.30%  | -53.46%            | -49.69% |    -0.78 |       92 | 53.58%     | ok               |
|          50 | -25.77%  | -53.46%            | -36.26% |    -0.82 |       48 | 17.30%     | ok               |

## NOW Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 6.95%    | -50.65%            | -52.56% |     0.28 |       81 | 60.57%     | ok               |
|          20 | 2.82%    | -50.65%            | -49.77% |     0.24 |       73 | 57.07%     | ok               |
|          30 | 0.47%    | -50.65%            | -42.66% |     0.21 |       75 | 50.75%     | ok               |
|          25 | -4.26%   | -50.65%            | -47.93% |     0.17 |       67 | 54.24%     | ok               |
|          35 | -13.17%  | -50.65%            | -48.24% |     0.04 |       78 | 45.92%     | ok               |

## NVDA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 2.07%    | 12.49%             | -38.53% |     0.24 |       70 | 52.23%     | ok               |
|          25 | -7.20%   | 12.49%             | -44.52% |     0.12 |       77 | 49.20%     | ok               |
|          30 | -7.84%   | 12.49%             | -43.72% |     0.11 |       78 | 46.52%     | ok               |
|          15 | -9.21%   | 12.49%             | -47.95% |     0.11 |       77 | 56.15%     | ok               |
|          35 | -20.47%  | 12.49%             | -51.29% |    -0.07 |       86 | 43.85%     | ok               |

## OP-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 61.07%   | -90.43%            | -30.63% |     0.89 |       36 | 12.26%     | ok               |
|          45 | 66.72%   | -90.43%            | -28.24% |     0.83 |       40 | 17.82%     | ok               |
|          40 | 44.55%   | -90.43%            | -43.68% |     0.63 |       46 | 26.05%     | ok               |
|          30 | 7.85%    | -90.43%            | -57.54% |     0.31 |       66 | 37.36%     | ok               |
|          35 | 0.96%    | -90.43%            | -56.85% |     0.23 |       56 | 31.42%     | ok               |

## ORCL Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 152.41%  | -32.09%            | -39.54% |     1.07 |       67 | 58.57%     | ok               |
|          45 | 99.72%   | -32.09%            | -32.35% |     0.93 |       56 | 37.10%     | ok               |
|          25 | 101.92%  | -32.09%            | -33.21% |     0.87 |       59 | 51.41%     | ok               |
|          20 | 98.04%   | -32.09%            | -34.70% |     0.85 |       68 | 54.41%     | ok               |
|          35 | 89.26%   | -32.09%            | -31.95% |     0.83 |       62 | 45.76%     | ok               |

## OXY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 11.16%   | -17.05%            | -28.48% |     0.3  |       65 | 45.09%     | ok               |
|          35 | 7.52%    | -17.05%            | -26.37% |     0.25 |       68 | 39.93%     | ok               |
|          25 | -2.04%   | -17.05%            | -38.51% |     0.1  |       73 | 48.59%     | ok               |
|          50 | -4.67%   | -17.05%            | -26.37% |     0.01 |       50 | 29.12%     | ok               |
|          40 | -7.55%   | -17.05%            | -28.30% |    -0.03 |       56 | 36.11%     | ok               |

## PEP Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 15.36%   | -19.43%            | -11.91% |     0.61 |       48 | 29.28%     | ok               |
|          45 | 4.30%    | -19.43%            | -14.50% |     0.21 |       56 | 32.11%     | ok               |
|          35 | 1.33%    | -19.43%            | -21.42% |     0.11 |       75 | 40.27%     | ok               |
|          30 | -0.31%   | -19.43%            | -21.35% |     0.06 |       77 | 45.09%     | ok               |
|          40 | -2.33%   | -19.43%            | -18.04% |    -0.03 |       66 | 35.27%     | ok               |

## PEPE-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -44.00%  | -71.02%            | -65.61% |    -0.08 |       80 | 62.84%     | ok               |
|          20 | -42.83%  | -71.02%            | -65.67% |    -0.13 |       86 | 58.43%     | ok               |
|          30 | -46.82%  | -71.02%            | -67.56% |    -0.25 |       75 | 48.28%     | ok               |
|          25 | -56.52%  | -71.02%            | -70.97% |    -0.4  |       87 | 53.07%     | ok               |
|          35 | -53.92%  | -71.02%            | -68.08% |    -0.46 |       68 | 44.25%     | ok               |

## PFE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -16.01%  | -5.69%             | -29.60% |    -0.53 |       42 | 19.63%     | ok               |
|          45 | -21.23%  | -5.69%             | -30.53% |    -0.66 |       54 | 23.13%     | ok               |
|          40 | -25.05%  | -5.69%             | -35.09% |    -0.77 |       78 | 28.45%     | ok               |
|          35 | -32.27%  | -5.69%             | -40.92% |    -1    |       88 | 34.94%     | ok               |
|          30 | -39.23%  | -5.69%             | -46.97% |    -1.22 |       83 | 37.94%     | ok               |

## PG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -2.15%   | 3.87%              | -19.77% |    -0.02 |       50 | 32.45%     | ok               |
|          35 | -5.49%   | 3.87%              | -18.66% |    -0.14 |       58 | 35.94%     | ok               |
|          45 | -10.45%  | 3.87%              | -21.69% |    -0.36 |       50 | 30.12%     | ok               |
|          30 | -12.30%  | 3.87%              | -23.32% |    -0.38 |       57 | 39.10%     | ok               |
|          25 | -13.81%  | 3.87%              | -24.63% |    -0.43 |       67 | 40.43%     | ok               |

## PM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | -10.44%  | 63.80%             | -35.28% |    -0.16 |       84 | 43.26%     | ok               |
|          20 | -13.36%  | 63.80%             | -36.74% |    -0.21 |       83 | 51.91%     | ok               |
|          30 | -13.25%  | 63.80%             | -38.30% |    -0.22 |       79 | 46.76%     | ok               |
|          50 | -12.21%  | 63.80%             | -36.94% |    -0.25 |       66 | 34.28%     | ok               |
|          45 | -14.57%  | 63.80%             | -39.97% |    -0.31 |       70 | 36.77%     | ok               |

## POL-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 27.78%   | -73.14%            | -46.25% |     0.48 |       75 | 56.90%     | ok               |
|          20 | 27.69%   | -73.14%            | -48.58% |     0.48 |       83 | 60.92%     | ok               |
|          15 | 24.47%   | -73.14%            | -48.61% |     0.46 |       86 | 65.71%     | ok               |
|          30 | 20.08%   | -73.14%            | -46.25% |     0.42 |       83 | 51.53%     | ok               |
|          40 | 11.43%   | -73.14%            | -36.40% |     0.32 |       60 | 34.87%     | ok               |

## QCOM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -21.17%  | -19.50%            | -48.91% |    -0.1  |       73 | 41.76%     | ok               |
|          35 | -21.87%  | -19.50%            | -39.94% |    -0.14 |       77 | 37.44%     | ok               |
|          20 | -26.96%  | -19.50%            | -48.77% |    -0.18 |       69 | 45.09%     | ok               |
|          15 | -35.79%  | -19.50%            | -52.77% |    -0.32 |       71 | 47.75%     | ok               |
|          30 | -35.78%  | -19.50%            | -50.90% |    -0.37 |       77 | 40.10%     | ok               |

## QQQ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -0.17%   | 33.28%             | -17.16% |     0.09 |       77 | 51.41%     | ok               |
|          25 | -0.37%   | 33.28%             | -14.05% |     0.08 |       65 | 44.43%     | ok               |
|          30 | -1.92%   | 33.28%             | -15.84% |     0.04 |       70 | 41.93%     | ok               |
|          20 | -2.96%   | 33.28%             | -14.88% |     0.02 |       77 | 47.59%     | ok               |
|          35 | -15.50%  | 33.28%             | -18.29% |    -0.35 |       78 | 37.60%     | ok               |

## RENDER-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 49.86%   | -70.98%            | -44.97% |     0.63 |       84 | 63.60%     | ok               |
|          20 | 22.64%   | -70.98%            | -51.80% |     0.46 |       91 | 58.81%     | ok               |
|          25 | -5.55%   | -70.98%            | -51.59% |     0.22 |       89 | 53.07%     | ok               |
|          30 | -46.38%  | -70.98%            | -59.22% |    -0.33 |       92 | 47.51%     | ok               |
|          35 | -50.71%  | -70.98%            | -61.80% |    -0.47 |       84 | 41.95%     | ok               |

## RTX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 25.64%   | 96.28%             | -18.59% |     0.59 |       64 | 55.57%     | ok               |
|          20 | 25.73%   | 96.28%             | -18.66% |     0.58 |       72 | 58.07%     | ok               |
|          30 | 17.83%   | 96.28%             | -16.99% |     0.46 |       73 | 52.25%     | ok               |
|          15 | 18.10%   | 96.28%             | -19.55% |     0.45 |       65 | 61.23%     | ok               |
|          50 | 11.91%   | 96.28%             | -18.42% |     0.4  |       62 | 38.94%     | ok               |

## SBUX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 7.11%    | 34.75%             | -25.43% |     0.25 |       56 | 32.78%     | ok               |
|          50 | 6.67%    | 34.75%             | -25.13% |     0.25 |       46 | 24.13%     | ok               |
|          25 | 6.87%    | 34.75%             | -23.55% |     0.24 |       61 | 41.76%     | ok               |
|          45 | 5.65%    | 34.75%             | -27.26% |     0.22 |       58 | 28.29%     | ok               |
|          35 | -0.72%   | 34.75%             | -26.54% |     0.08 |       66 | 36.61%     | ok               |

## SCHW Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 0.69%    | 38.72%             | -25.55% |     0.11 |       71 | 52.08%     | ok               |
|          25 | 0.02%    | 38.72%             | -25.04% |     0.09 |       63 | 50.42%     | ok               |
|          15 | -6.21%   | 38.72%             | -27.79% |    -0.05 |       80 | 56.24%     | ok               |
|          50 | -4.27%   | 38.72%             | -13.28% |    -0.1  |       60 | 28.79%     | ok               |
|          45 | -6.89%   | 38.72%             | -16.53% |    -0.15 |       62 | 31.78%     | ok               |

## SHIB-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 7.51%    | -75.54%            | -41.39% |     0.3  |       76 | 69.16%     | ok               |
|          20 | -6.63%   | -75.54%            | -45.34% |     0.14 |       76 | 63.41%     | ok               |
|          35 | -16.92%  | -75.54%            | -41.90% |    -0.05 |       73 | 45.79%     | ok               |
|          40 | -17.55%  | -75.54%            | -40.95% |    -0.09 |       62 | 36.97%     | ok               |
|          25 | -24.96%  | -75.54%            | -44.41% |    -0.13 |       78 | 59.00%     | ok               |

## SHY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd    |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:-------|---------:|---------:|:-----------|:-----------------|
|          30 | -1.90%   | -0.66%             | -3.30% |    -0.63 |       54 | 38.94%     | ok               |
|          40 | -2.13%   | -0.66%             | -3.58% |    -0.73 |       58 | 35.27%     | ok               |
|          35 | -2.43%   | -0.66%             | -3.61% |    -0.82 |       56 | 36.77%     | ok               |
|          45 | -2.20%   | -0.66%             | -3.43% |    -0.83 |       56 | 28.62%     | ok               |
|          50 | -2.20%   | -0.66%             | -3.40% |    -0.88 |       46 | 24.63%     | ok               |

## SKY-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -42.15%  | -45.54%            | -65.72% |    -0.36 |       83 | 57.85%     | ok               |
|          35 | -36.56%  | -45.54%            | -60.94% |    -0.36 |       78 | 39.08%     | ok               |
|          30 | -40.88%  | -45.54%            | -63.60% |    -0.41 |       87 | 47.13%     | ok               |
|          40 | -42.27%  | -45.54%            | -63.28% |    -0.51 |       66 | 35.63%     | ok               |
|          25 | -47.60%  | -45.54%            | -66.89% |    -0.53 |       82 | 50.38%     | ok               |

## SLB Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 2.58%    | -10.07%            | -21.53% |     0.16 |       56 | 33.44%     | ok               |
|          40 | -2.90%   | -10.07%            | -24.10% |     0.05 |       52 | 36.44%     | ok               |
|          50 | -8.76%   | -10.07%            | -27.48% |    -0.11 |       56 | 28.45%     | ok               |
|          35 | -20.92%  | -10.07%            | -41.80% |    -0.32 |       74 | 43.09%     | ok               |
|          30 | -36.20%  | -10.07%            | -54.03% |    -0.65 |       78 | 49.42%     | ok               |

## SLV Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 63.27%   | 47.38%             | -28.72% |     0.81 |       52 | 32.78%     | ok               |
|          45 | 60.36%   | 47.38%             | -31.33% |     0.78 |       61 | 34.61%     | ok               |
|          40 | 57.17%   | 47.38%             | -34.28% |     0.75 |       63 | 36.44%     | ok               |
|          20 | 56.92%   | 47.38%             | -38.05% |     0.72 |       68 | 48.09%     | ok               |
|          15 | 50.23%   | 47.38%             | -47.98% |     0.65 |       71 | 52.75%     | ok               |

## SMH Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 60.64%   | 67.55%             | -31.01% |     0.79 |       49 | 46.09%     | ok               |
|          25 | 46.11%   | 67.55%             | -32.92% |     0.68 |       46 | 44.59%     | ok               |
|          30 | 41.42%   | 67.55%             | -33.97% |     0.63 |       52 | 43.09%     | ok               |
|          45 | 25.39%   | 67.55%             | -32.22% |     0.49 |       52 | 34.11%     | ok               |
|          35 | 25.14%   | 67.55%             | -34.34% |     0.47 |       62 | 40.60%     | ok               |

## SNX-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 20.10%   | -82.63%            | -29.01% |     0.43 |       46 | 24.71%     | ok               |
|          35 | 20.38%   | -82.63%            | -42.92% |     0.43 |       52 | 29.31%     | ok               |
|          20 | 11.60%   | -82.63%            | -53.03% |     0.35 |       73 | 45.40%     | ok               |
|          15 | -6.15%   | -82.63%            | -54.74% |     0.18 |       76 | 50.19%     | ok               |
|          45 | -0.87%   | -82.63%            | -34.25% |     0.13 |       46 | 19.73%     | ok               |

## SOL-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 55.27%   | -64.70%            | -39.83% |     0.72 |       56 | 41.00%     | ok               |
|          35 | 28.19%   | -64.70%            | -43.79% |     0.49 |       72 | 47.70%     | ok               |
|          45 | 21.45%   | -64.70%            | -46.91% |     0.44 |       54 | 34.29%     | ok               |
|          15 | 21.18%   | -64.70%            | -46.84% |     0.43 |       75 | 65.90%     | ok               |
|          20 | 12.20%   | -64.70%            | -44.99% |     0.35 |       72 | 60.73%     | ok               |

## SOXX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 44.17%   | 65.42%             | -39.85% |     0.64 |       57 | 44.09%     | ok               |
|          30 | 40.16%   | 65.42%             | -40.34% |     0.6  |       59 | 41.93%     | ok               |
|          35 | 38.80%   | 65.42%             | -38.63% |     0.59 |       59 | 39.60%     | ok               |
|          20 | 33.72%   | 65.42%             | -38.67% |     0.54 |       63 | 44.76%     | ok               |
|          40 | 23.79%   | 65.42%             | -40.71% |     0.45 |       56 | 36.61%     | ok               |

## SPY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 3.35%    | 27.36%             | -14.25% |     0.17 |       66 | 48.59%     | ok               |
|          15 | 0.35%    | 27.36%             | -16.80% |     0.08 |       73 | 51.75%     | ok               |
|          25 | -2.34%   | 27.36%             | -15.22% |    -0.02 |       64 | 47.59%     | ok               |
|          30 | -7.11%   | 27.36%             | -16.47% |    -0.19 |       67 | 45.09%     | ok               |
|          35 | -9.25%   | 27.36%             | -16.53% |    -0.29 |       65 | 41.60%     | ok               |

## SUSHI-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -55.07%  | -81.85%            | -79.80% |    -0.39 |       89 | 58.62%     | ok               |
|          40 | -42.15%  | -81.85%            | -63.59% |    -0.4  |       70 | 34.67%     | ok               |
|          35 | -47.48%  | -81.85%            | -71.33% |    -0.43 |       79 | 40.61%     | ok               |
|          45 | -46.28%  | -81.85%            | -65.01% |    -0.57 |       68 | 24.90%     | ok               |
|          50 | -39.44%  | -81.85%            | -47.36% |    -0.58 |       68 | 17.05%     | ok               |

## T Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 61.88%   | 23.72%             | -15.08% |     1.01 |       76 | 66.06%     | ok               |
|          20 | 59.43%   | 23.72%             | -18.13% |     1.01 |       70 | 61.40%     | ok               |
|          25 | 57.57%   | 23.72%             | -17.66% |     0.99 |       70 | 58.74%     | ok               |
|          30 | 53.36%   | 23.72%             | -17.01% |     0.96 |       68 | 56.07%     | ok               |
|          35 | 35.31%   | 23.72%             | -14.49% |     0.73 |       76 | 50.92%     | ok               |

## TGT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -0.63%   | 9.34%              | -27.74% |     0.1  |       84 | 47.59%     | ok               |
|          15 | -7.49%   | 9.34%              | -27.10% |    -0.02 |       70 | 52.41%     | ok               |
|          30 | -5.82%   | 9.34%              | -30.22% |    -0.03 |       60 | 39.77%     | ok               |
|          25 | -7.69%   | 9.34%              | -31.94% |    -0.06 |       68 | 42.76%     | ok               |
|          45 | -7.06%   | 9.34%              | -22.55% |    -0.08 |       48 | 31.61%     | ok               |

## TIA-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -21.21%  | -87.51%            | -66.82% |     0.15 |       90 | 60.15%     | ok               |
|          25 | -33.69%  | -87.51%            | -69.36% |    -0.04 |       86 | 48.28%     | ok               |
|          35 | -26.28%  | -87.51%            | -66.58% |    -0.06 |       72 | 36.21%     | ok               |
|          20 | -41.92%  | -87.51%            | -68.67% |    -0.11 |       88 | 54.02%     | ok               |
|          30 | -44.16%  | -87.51%            | -73.30% |    -0.22 |       85 | 43.10%     | ok               |

## TLT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -6.57%   | -11.61%            | -11.57% |    -0.65 |       36 | 18.47%     | ok               |
|          45 | -14.50%  | -11.61%            | -15.20% |    -1.35 |       50 | 22.63%     | ok               |
|          30 | -21.97%  | -11.61%            | -24.66% |    -1.46 |       78 | 37.94%     | ok               |
|          40 | -18.28%  | -11.61%            | -18.95% |    -1.55 |       56 | 26.96%     | ok               |
|          15 | -26.45%  | -11.61%            | -29.20% |    -1.63 |       71 | 46.42%     | ok               |

## TMO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 45.90%   | 21.57%             | -8.17%  |     0.99 |       50 | 35.11%     | ok               |
|          45 | 46.19%   | 21.57%             | -9.69%  |     0.95 |       52 | 39.93%     | ok               |
|          35 | 48.23%   | 21.57%             | -13.84% |     0.9  |       63 | 49.25%     | ok               |
|          20 | 50.98%   | 21.57%             | -22.89% |     0.87 |       72 | 60.73%     | ok               |
|          30 | 46.18%   | 21.57%             | -18.85% |     0.84 |       63 | 55.07%     | ok               |

## TMUS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -2.96%   | -10.36%            | -41.04% |     0.05 |       70 | 59.07%     | ok               |
|          30 | -2.92%   | -10.36%            | -33.05% |     0.04 |       72 | 45.59%     | ok               |
|          20 | -7.66%   | -10.36%            | -39.79% |    -0.05 |       74 | 53.24%     | ok               |
|          25 | -8.52%   | -10.36%            | -39.29% |    -0.07 |       75 | 48.75%     | ok               |
|          50 | -7.20%   | -10.36%            | -32.38% |    -0.13 |       54 | 31.28%     | ok               |

## TRX-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 22.94%   | -7.67%             | -21.53% |     0.67 |       58 | 52.49%     | ok               |
|          40 | 21.36%   | -7.67%             | -19.01% |     0.66 |       54 | 42.53%     | ok               |
|          35 | 22.22%   | -7.67%             | -20.38% |     0.66 |       58 | 49.81%     | ok               |
|          20 | 21.71%   | -7.67%             | -24.64% |     0.6  |       57 | 59.20%     | ok               |
|          25 | 18.02%   | -7.67%             | -25.59% |     0.54 |       62 | 55.75%     | ok               |

## TSLA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 25.52%   | 41.72%             | -25.80% |     0.46 |       60 | 27.45%     | ok               |
|          40 | -5.65%   | 41.72%             | -39.30% |     0.12 |       61 | 32.45%     | ok               |
|          45 | -20.67%  | 41.72%             | -41.62% |    -0.09 |       67 | 29.95%     | ok               |
|          35 | -36.74%  | 41.72%             | -49.86% |    -0.3  |       72 | 34.78%     | ok               |
|          25 | -48.22%  | 41.72%             | -50.12% |    -0.48 |       70 | 41.93%     | ok               |

## TXN Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 3.45%    | 39.11%             | -43.40% |     0.18 |       64 | 30.95%     | ok               |
|          35 | -14.15%  | 39.11%             | -41.54% |    -0.09 |       84 | 44.09%     | ok               |
|          20 | -23.52%  | 39.11%             | -37.12% |    -0.19 |       80 | 54.74%     | ok               |
|          40 | -19.40%  | 39.11%             | -42.19% |    -0.19 |       78 | 41.60%     | ok               |
|          15 | -25.27%  | 39.11%             | -37.96% |    -0.21 |       85 | 59.07%     | ok               |

## UNH Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 28.62%   | -38.40%            | -25.54% |     0.51 |       72 | 47.75%     | ok               |
|          35 | 27.83%   | -38.40%            | -25.64% |     0.5  |       67 | 42.93%     | ok               |
|          15 | 25.93%   | -38.40%            | -26.07% |     0.47 |       78 | 62.90%     | ok               |
|          20 | 23.64%   | -38.40%            | -26.96% |     0.45 |       73 | 56.57%     | ok               |
|          40 | 22.52%   | -38.40%            | -32.38% |     0.45 |       63 | 38.94%     | ok               |

## UNI-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 140.39%  | -53.74%            | -22.21% |     1.16 |       54 | 27.59%     | ok               |
|          45 | 106.61%  | -53.74%            | -30.16% |     0.96 |       60 | 35.44%     | ok               |
|          40 | 67.88%   | -53.74%            | -44.12% |     0.74 |       70 | 42.53%     | ok               |
|          35 | 65.94%   | -53.74%            | -48.64% |     0.72 |       66 | 48.08%     | ok               |
|          25 | 15.43%   | -53.74%            | -62.04% |     0.41 |       82 | 56.90%     | ok               |

## UPS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -11.45%  | -14.14%            | -27.27% |    -0.11 |       79 | 52.41%     | ok               |
|          15 | -14.37%  | -14.14%            | -29.18% |    -0.16 |       81 | 55.91%     | ok               |
|          50 | -14.07%  | -14.14%            | -24.11% |    -0.24 |       46 | 25.62%     | ok               |
|          40 | -16.07%  | -14.14%            | -25.98% |    -0.25 |       62 | 35.11%     | ok               |
|          25 | -18.15%  | -14.14%            | -29.96% |    -0.26 |       72 | 48.92%     | ok               |

## USO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 9.94%    | 68.19%             | -31.04% |     0.28 |       44 | 24.63%     | ok               |
|          20 | 8.05%    | 68.19%             | -38.12% |     0.26 |       73 | 37.77%     | ok               |
|          15 | 2.54%    | 68.19%             | -36.02% |     0.19 |       66 | 41.60%     | ok               |
|          25 | -0.38%   | 68.19%             | -39.45% |     0.14 |       67 | 34.78%     | ok               |
|          30 | -4.22%   | 68.19%             | -37.81% |     0.08 |       65 | 32.45%     | ok               |

## VEA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -1.29%   | 30.35%             | -16.73% |     0.01 |       64 | 49.25%     | ok               |
|          20 | -3.22%   | 30.35%             | -16.93% |    -0.07 |       65 | 46.59%     | ok               |
|          30 | -6.86%   | 30.35%             | -16.42% |    -0.25 |       66 | 40.43%     | ok               |
|          25 | -8.00%   | 30.35%             | -17.99% |    -0.28 |       67 | 44.59%     | ok               |
|          35 | -8.88%   | 30.35%             | -16.69% |    -0.34 |       54 | 37.94%     | ok               |

## VIXY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -58.68%  | -50.21%            | -71.11% |    -0.67 |       38 | 9.15%      | ok               |
|          45 | -67.54%  | -50.21%            | -77.30% |    -0.87 |       58 | 14.14%     | ok               |
|          40 | -74.52%  | -50.21%            | -82.18% |    -0.99 |       72 | 18.14%     | ok               |
|          30 | -84.63%  | -50.21%            | -91.73% |    -1.13 |      104 | 32.45%     | ok               |
|          35 | -81.29%  | -50.21%            | -86.23% |    -1.16 |       98 | 24.79%     | ok               |

## VNQ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -14.80%  | 5.82%              | -22.16% |    -0.57 |       72 | 42.60%     | ok               |
|          20 | -16.45%  | 5.82%              | -23.83% |    -0.63 |       72 | 45.92%     | ok               |
|          50 | -13.51%  | 5.82%              | -18.95% |    -0.65 |       44 | 22.13%     | ok               |
|          15 | -17.34%  | 5.82%              | -24.73% |    -0.66 |       67 | 47.25%     | ok               |
|          45 | -14.61%  | 5.82%              | -20.85% |    -0.69 |       56 | 24.96%     | ok               |

## VTI Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 2.63%    | 27.29%             | -13.96% |     0.15 |       67 | 49.42%     | ok               |
|          15 | -5.34%   | 27.29%             | -15.70% |    -0.1  |       70 | 52.08%     | ok               |
|          25 | -9.10%   | 27.29%             | -16.10% |    -0.26 |       61 | 47.59%     | ok               |
|          35 | -17.64%  | 27.29%             | -21.19% |    -0.67 |       70 | 41.10%     | ok               |
|          30 | -19.23%  | 27.29%             | -20.96% |    -0.69 |       77 | 44.93%     | ok               |

## VWO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -6.41%   | 21.14%             | -25.84% |    -0.14 |       67 | 44.76%     | ok               |
|          15 | -7.09%   | 21.14%             | -23.70% |    -0.15 |       72 | 46.92%     | ok               |
|          45 | -12.23%  | 21.14%             | -23.08% |    -0.4  |       56 | 31.78%     | ok               |
|          40 | -13.19%  | 21.14%             | -23.50% |    -0.43 |       66 | 34.44%     | ok               |
|          30 | -14.87%  | 21.14%             | -25.04% |    -0.46 |       78 | 40.43%     | ok               |

## VZ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 4.25%    | 23.25%             | -12.96% |     0.21 |       54 | 28.12%     | ok               |
|          25 | -11.11%  | 23.25%             | -26.32% |    -0.24 |       79 | 47.09%     | ok               |
|          20 | -16.36%  | 23.25%             | -35.02% |    -0.29 |       78 | 52.25%     | ok               |
|          35 | -12.73%  | 23.25%             | -26.97% |    -0.35 |       62 | 38.60%     | ok               |
|          45 | -12.44%  | 23.25%             | -26.23% |    -0.36 |       70 | 32.45%     | ok               |

## WFC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -8.53%   | 26.71%             | -20.02% |    -0.22 |       54 | 31.95%     | ok               |
|          35 | -12.72%  | 26.71%             | -27.31% |    -0.22 |       73 | 42.43%     | ok               |
|          20 | -17.83%  | 26.71%             | -33.14% |    -0.25 |       80 | 55.07%     | ok               |
|          45 | -13.80%  | 26.71%             | -25.69% |    -0.35 |       56 | 35.44%     | ok               |
|          40 | -14.64%  | 26.71%             | -24.56% |    -0.37 |       64 | 38.60%     | ok               |

## WIF-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 38.97%   | -88.17%            | -46.37% |     0.56 |       70 | 52.68%     | ok               |
|          25 | 8.34%    | -88.17%            | -48.78% |     0.35 |       68 | 48.85%     | ok               |
|          15 | -0.34%   | -88.17%            | -51.53% |     0.3  |       82 | 56.13%     | ok               |
|          30 | -10.36%  | -88.17%            | -57.19% |     0.19 |       67 | 45.79%     | ok               |
|          35 | -10.60%  | -88.17%            | -60.80% |     0.13 |       65 | 39.27%     | ok               |

## WMT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 32.52%   | 75.75%             | -14.82% |     0.93 |       44 | 36.44%     | ok               |
|          50 | 30.44%   | 75.75%             | -12.87% |     0.93 |       36 | 33.78%     | ok               |
|          35 | 27.16%   | 75.75%             | -18.90% |     0.76 |       62 | 44.26%     | ok               |
|          40 | 23.85%   | 75.75%             | -19.17% |     0.71 |       54 | 38.44%     | ok               |
|          15 | 8.82%    | 75.75%             | -26.82% |     0.28 |       82 | 58.74%     | ok               |

## XBI Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 5.10%    | 56.71%             | -16.08% |     0.21 |       52 | 32.95%     | ok               |
|          45 | 1.11%    | 56.71%             | -17.35% |     0.11 |       50 | 30.45%     | ok               |
|          35 | -4.61%   | 56.71%             | -17.82% |    -0.04 |       60 | 35.61%     | ok               |
|          30 | -6.60%   | 56.71%             | -19.01% |    -0.09 |       62 | 37.10%     | ok               |
|          25 | -8.02%   | 56.71%             | -24.31% |    -0.12 |       72 | 39.60%     | ok               |

## XLB Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -7.11%   | 9.86%              | -17.39% |    -0.2  |       56 | 29.28%     | ok               |
|          50 | -8.98%   | 9.86%              | -17.13% |    -0.29 |       46 | 24.46%     | ok               |
|          35 | -10.60%  | 9.86%              | -20.65% |    -0.32 |       58 | 32.45%     | ok               |
|          15 | -13.02%  | 9.86%              | -22.48% |    -0.36 |       67 | 44.26%     | ok               |
|          25 | -12.73%  | 9.86%              | -19.78% |    -0.38 |       63 | 39.27%     | ok               |

## XLC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 1.81%    | 30.03%             | -12.48% |     0.13 |       62 | 34.61%     | ok               |
|          30 | 0.72%    | 30.03%             | -12.33% |     0.09 |       59 | 46.59%     | ok               |
|          45 | -1.06%   | 30.03%             | -13.21% |     0.01 |       58 | 37.44%     | ok               |
|          25 | -2.13%   | 30.03%             | -15.42% |    -0.01 |       64 | 48.75%     | ok               |
|          20 | -3.14%   | 30.03%             | -15.26% |    -0.03 |       69 | 51.08%     | ok               |

## XLE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -0.76%   | 30.23%             | -25.98% |     0.06 |       58 | 38.60%     | ok               |
|          30 | -2.05%   | 30.23%             | -32.15% |     0.04 |       81 | 49.25%     | ok               |
|          45 | -5.10%   | 30.23%             | -29.68% |    -0.06 |       64 | 40.93%     | ok               |
|          25 | -7.13%   | 30.23%             | -32.62% |    -0.07 |       89 | 52.75%     | ok               |
|          35 | -6.68%   | 30.23%             | -28.44% |    -0.08 |       77 | 45.76%     | ok               |

## XLF Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -6.16%   | 25.80%             | -19.58% |    -0.14 |       76 | 56.91%     | ok               |
|          20 | -7.56%   | 25.80%             | -18.01% |    -0.2  |       76 | 53.91%     | ok               |
|          25 | -14.42%  | 25.80%             | -23.22% |    -0.48 |       81 | 50.75%     | ok               |
|          30 | -15.41%  | 25.80%             | -23.61% |    -0.54 |       80 | 48.09%     | ok               |
|          35 | -18.65%  | 25.80%             | -25.07% |    -0.7  |       72 | 44.09%     | ok               |

## XLI Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -2.70%   | 29.89%             | -12.91% |    -0.03 |       89 | 52.75%     | ok               |
|          20 | -10.30%  | 29.89%             | -15.82% |    -0.33 |       83 | 46.42%     | ok               |
|          40 | -11.05%  | 29.89%             | -16.04% |    -0.45 |       80 | 34.61%     | ok               |
|          45 | -11.09%  | 29.89%             | -18.10% |    -0.47 |       74 | 31.61%     | ok               |
|          35 | -13.18%  | 29.89%             | -17.92% |    -0.52 |       82 | 38.77%     | ok               |

## XLK Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 46.88%   | 38.61%             | -18.59% |     0.81 |       54 | 51.58%     | ok               |
|          25 | 37.31%   | 38.61%             | -15.09% |     0.73 |       50 | 45.59%     | ok               |
|          20 | 37.76%   | 38.61%             | -19.69% |     0.72 |       56 | 48.42%     | ok               |
|          30 | 27.98%   | 38.61%             | -19.09% |     0.6  |       48 | 43.76%     | ok               |
|          35 | 10.11%   | 38.61%             | -21.79% |     0.3  |       60 | 40.27%     | ok               |

## XLM-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -14.01%  | -66.17%            | -51.61% |     0.06 |       69 | 53.64%     | ok               |
|          15 | -17.08%  | -66.17%            | -61.51% |     0.06 |       70 | 62.26%     | ok               |
|          40 | -14.96%  | -66.17%            | -51.22% |     0.01 |       64 | 36.59%     | ok               |
|          30 | -23.87%  | -66.17%            | -54.74% |    -0.08 |       71 | 50.77%     | ok               |
|          35 | -25.41%  | -66.17%            | -55.91% |    -0.11 |       66 | 45.79%     | ok               |

## XLP Threshold Sweep

|   threshold | return   | benchmark_return   | mdd    |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:-------|---------:|---------:|:-----------|:-----------------|
|          45 | 21.96%   | 14.67%             | -5.66% |     1.07 |       50 | 33.28%     | ok               |
|          40 | 20.15%   | 14.67%             | -7.32% |     0.98 |       64 | 36.44%     | ok               |
|          50 | 18.46%   | 14.67%             | -5.81% |     0.94 |       56 | 31.61%     | ok               |
|          30 | 18.57%   | 14.67%             | -8.04% |     0.86 |       61 | 42.26%     | ok               |
|          35 | 16.95%   | 14.67%             | -7.91% |     0.82 |       62 | 39.43%     | ok               |

## XLU Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 2.77%    | 18.98%             | -14.36% |     0.18 |       54 | 29.78%     | ok               |
|          45 | 1.65%    | 18.98%             | -15.30% |     0.12 |       58 | 30.95%     | ok               |
|          35 | 0.91%    | 18.98%             | -20.19% |     0.09 |       70 | 37.94%     | ok               |
|          40 | -2.84%   | 18.98%             | -18.38% |    -0.1  |       72 | 33.94%     | ok               |
|          30 | -3.45%   | 18.98%             | -20.87% |    -0.1  |       75 | 41.43%     | ok               |

## XLV Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -22.15%  | 20.74%             | -23.11% |    -0.99 |       76 | 38.44%     | ok               |
|          25 | -23.45%  | 20.74%             | -24.40% |    -1.04 |       76 | 40.60%     | ok               |
|          15 | -25.63%  | 20.74%             | -26.76% |    -1.09 |       83 | 44.59%     | ok               |
|          45 | -21.94%  | 20.74%             | -23.51% |    -1.11 |       60 | 27.45%     | ok               |
|          50 | -21.95%  | 20.74%             | -23.94% |    -1.15 |       56 | 24.79%     | ok               |

## XLY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -9.98%   | 21.96%             | -18.98% |    -0.19 |       84 | 53.41%     | ok               |
|          30 | -11.62%  | 21.96%             | -22.28% |    -0.29 |       84 | 46.09%     | ok               |
|          50 | -10.28%  | 21.96%             | -12.94% |    -0.35 |       64 | 29.45%     | ok               |
|          20 | -14.75%  | 21.96%             | -22.50% |    -0.35 |       80 | 50.08%     | ok               |
|          35 | -13.94%  | 21.96%             | -23.94% |    -0.38 |       86 | 43.43%     | ok               |

## XOM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 8.94%    | 34.50%             | -19.90% |     0.3  |       57 | 38.10%     | ok               |
|          30 | 7.76%    | 34.50%             | -20.29% |     0.27 |       57 | 37.27%     | ok               |
|          50 | 2.17%    | 34.50%             | -21.35% |     0.14 |       38 | 29.12%     | ok               |
|          45 | -1.68%   | 34.50%             | -23.33% |     0.03 |       44 | 30.45%     | ok               |
|          40 | -3.14%   | 34.50%             | -21.45% |    -0.01 |       54 | 33.78%     | ok               |

## XRP-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 13.69%   | -71.59%            | -34.74% |     0.35 |       78 | 46.55%     | ok               |
|          20 | 9.61%    | -71.59%            | -37.30% |     0.32 |       74 | 58.24%     | ok               |
|          15 | 8.02%    | -71.59%            | -38.27% |     0.31 |       75 | 62.84%     | ok               |
|          40 | 0.32%    | -71.59%            | -36.18% |     0.2  |       72 | 38.51%     | ok               |
|          45 | -2.53%   | -71.59%            | -32.85% |     0.15 |       60 | 31.80%     | ok               |

## YFI-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -37.74%  | -75.51%            | -55.74% |    -0.37 |       81 | 48.28%     | ok               |
|          15 | -46.12%  | -75.51%            | -65.43% |    -0.48 |       82 | 58.43%     | ok               |
|          30 | -44.24%  | -75.51%            | -53.02% |    -0.58 |       78 | 42.53%     | ok               |
|          20 | -52.17%  | -75.51%            | -67.74% |    -0.66 |       82 | 53.45%     | ok               |
|          35 | -47.06%  | -75.51%            | -50.08% |    -0.72 |       70 | 37.36%     | ok               |

## ZEC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 201.47%  | 1582.58%           | -30.64% |     1.08 |       42 | 27.20%     | ok               |
|          50 | 156.05%  | 1582.58%           | -41.34% |     0.99 |       38 | 22.99%     | ok               |
|          35 | 118.44%  | 1582.58%           | -50.84% |     0.85 |       50 | 31.99%     | ok               |
|          40 | 108.40%  | 1582.58%           | -54.22% |     0.81 |       48 | 30.46%     | ok               |
|          30 | 99.54%   | 1582.58%           | -56.50% |     0.78 |       52 | 34.67%     | ok               |
