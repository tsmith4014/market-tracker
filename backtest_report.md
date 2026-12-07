# Market Tracker Backtest Report

_Generated: 2026-12-07T07:53:32+00:00_

## Data Sources

- Crypto: Kraken -> Coinbase -> CoinGecko OHLC -> CoinPaprika fallback chain.
- Stocks / ETFs / indices: Stooq -> Yahoo Finance fallback chain.
- Data rows are generated from real market APIs. Mock OHLCV rows are not generated.

## Data Freshness

- Rows: **92,829**
- Symbols: **161**
- Date range: **2024-07-16** to **2026-12-07**

## Latest Signals

| symbol     | date                |         close |   composite_score | signal   | data_source   |
|:-----------|:--------------------|--------------:|------------------:|:---------|:--------------|
| ALGO-USD   | 2026-12-07 00:00:00 |     0.12201   |         63.5833   | LONG     | Kraken API    |
| COST       | 2026-12-04 00:00:00 |  1105.04      |         49.4167   | LONG     | Yahoo Finance |
| DIS        | 2026-12-04 00:00:00 |   130.03      |         68.25     | LONG     | Yahoo Finance |
| DXY-INDEX  | 2026-12-07 00:00:00 |   104.928     |         77.6882   | LONG     | Yahoo Finance |
| IBM        | 2026-12-04 00:00:00 |   270.61      |         83.8333   | LONG     | Yahoo Finance |
| NEM        | 2026-12-04 00:00:00 |   114.43      |         31.8333   | LONG     | Yahoo Finance |
| T          | 2026-12-04 00:00:00 |    22.9       |         33.1667   | LONG     | Yahoo Finance |
| TGT        | 2026-12-04 00:00:00 |   176.84      |         75.25     | LONG     | Yahoo Finance |
| XLB        | 2026-12-04 00:00:00 |    52.59      |         56.75     | LONG     | Yahoo Finance |
| XLI        | 2026-12-04 00:00:00 |   170.65      |         55.5      | LONG     | Yahoo Finance |
| AAPL       | 2026-12-04 00:00:00 |   345.87      |         -3.83333  | NEUTRAL  | Yahoo Finance |
| AAVE-USD   | 2026-12-07 00:00:00 |    85.3       |        -23        | NEUTRAL  | Kraken API    |
| ABBV       | 2026-12-04 00:00:00 |   289.55      |         18.3333   | NEUTRAL  | Yahoo Finance |
| ADBE       | 2026-12-04 00:00:00 |   218.6       |        -51.8333   | NEUTRAL  | Yahoo Finance |
| AGG        | 2026-12-04 00:00:00 |    95.58      |        -37.1667   | NEUTRAL  | Yahoo Finance |
| AMAT       | 2026-12-04 00:00:00 |   321.6       |        -54        | NEUTRAL  | Yahoo Finance |
| AMD        | 2026-12-04 00:00:00 |   451.14      |        -19.9167   | NEUTRAL  | Yahoo Finance |
| AMGN       | 2026-12-04 00:00:00 |   485.35      |         64.5      | NEUTRAL  | Yahoo Finance |
| AMZN       | 2026-12-04 00:00:00 |   254.52      |        -13.3333   | NEUTRAL  | Yahoo Finance |
| APT-USD    | 2026-12-07 00:00:00 |     0.3642    |        -23        | NEUTRAL  | Kraken API    |
| ARB-USD    | 2026-12-07 00:00:00 |     0.1082    |        -23        | NEUTRAL  | Kraken API    |
| ARKK       | 2026-12-04 00:00:00 |    71.99      |        -12.25     | NEUTRAL  | Yahoo Finance |
| AVGO       | 2026-12-04 00:00:00 |   317.18      |        -53.6667   | NEUTRAL  | Yahoo Finance |
| BA         | 2026-12-04 00:00:00 |   169.49      |        -21.25     | NEUTRAL  | Yahoo Finance |
| BCH-USD    | 2026-12-07 00:00:00 |   185.27      |        -49.25     | NEUTRAL  | Kraken API    |
| BLK        | 2026-12-04 00:00:00 |  1144.7       |         -2.08333  | NEUTRAL  | Yahoo Finance |
| BND        | 2026-12-04 00:00:00 |    70.91      |        -37.1667   | NEUTRAL  | Yahoo Finance |
| BONK-USD   | 2026-12-07 00:00:00 |     1.96e-06  |        -22.5      | NEUTRAL  | Kraken API    |
| CL         | 2026-12-04 00:00:00 |    99.08      |         31.1667   | NEUTRAL  | Yahoo Finance |
| CMCSA      | 2026-12-04 00:00:00 |    24.45      |        -21.5833   | NEUTRAL  | Yahoo Finance |
| COP        | 2026-12-04 00:00:00 |   137.33      |          2.33333  | NEUTRAL  | Yahoo Finance |
| CRV-USD    | 2026-12-07 00:00:00 |     0.12744   |        -56.25     | NEUTRAL  | Kraken API    |
| CSCO       | 2026-12-04 00:00:00 |   109.46      |         48.5833   | NEUTRAL  | Yahoo Finance |
| CVX        | 2026-12-04 00:00:00 |   212.31      |         -4.41667  | NEUTRAL  | Yahoo Finance |
| DBC        | 2026-12-04 00:00:00 |    29.76      |         -1        | NEUTRAL  | Yahoo Finance |
| DE         | 2026-12-04 00:00:00 |   670.16      |         21.25     | NEUTRAL  | Yahoo Finance |
| DIA        | 2026-12-04 00:00:00 |   507.56      |         -2.5      | NEUTRAL  | Yahoo Finance |
| DOGE-USD   | 2026-12-07 00:00:00 |     0.0500593 |        -49.25     | NEUTRAL  | Kraken API    |
| EFA        | 2026-12-04 00:00:00 |   101.56      |        -20.5      | NEUTRAL  | Yahoo Finance |
| EOG        | 2026-12-04 00:00:00 |   149.91      |        -20.4167   | NEUTRAL  | Yahoo Finance |
| ETC-USD    | 2026-12-07 00:00:00 |     4.746     |        -66.5833   | NEUTRAL  | Kraken API    |
| ETH-USD    | 2026-12-07 00:00:00 |  1483.82      |        -32.5      | NEUTRAL  | Kraken API    |
| EWJ        | 2026-12-04 00:00:00 |    90.76      |        -10.1667   | NEUTRAL  | Yahoo Finance |
| FET-USD    | 2026-12-07 00:00:00 |     0.0941    |        -51.25     | NEUTRAL  | Kraken API    |
| GDX        | 2026-12-04 00:00:00 |    82.86      |          4.41667  | NEUTRAL  | Yahoo Finance |
| GDXJ       | 2026-12-04 00:00:00 |    99.52      |         -4.58333  | NEUTRAL  | Yahoo Finance |
| GE         | 2026-12-04 00:00:00 |   336.82      |         34.0833   | NEUTRAL  | Yahoo Finance |
| GLD        | 2026-12-04 00:00:00 |   346.91      |        -18.25     | NEUTRAL  | Yahoo Finance |
| GOOGL      | 2026-12-04 00:00:00 |   285.39      |        -46.6667   | NEUTRAL  | Yahoo Finance |
| GRT-USD    | 2026-12-07 00:00:00 |     0.01505   |        -29.9167   | NEUTRAL  | Kraken API    |
| HBAR-USD   | 2026-12-07 00:00:00 |     0.05037   |        -21.1667   | NEUTRAL  | Kraken API    |
| HD         | 2026-12-04 00:00:00 |   356.79      |         45        | NEUTRAL  | Yahoo Finance |
| HON        | 2026-12-04 00:00:00 |   232.74      |         51.3333   | NEUTRAL  | Yahoo Finance |
| IEF        | 2026-12-04 00:00:00 |    90.88      |        -37.1667   | NEUTRAL  | Yahoo Finance |
| INJ-USD    | 2026-12-07 00:00:00 |     5.305     |        -49.25     | NEUTRAL  | Kraken API    |
| ITA        | 2026-12-04 00:00:00 |    73.17      |         41        | NEUTRAL  | Yahoo Finance |
| IWM        | 2026-12-04 00:00:00 |   275.8       |         -0.333333 | NEUTRAL  | Yahoo Finance |
| JNJ        | 2026-12-04 00:00:00 |   268.29      |        -35        | NEUTRAL  | Yahoo Finance |
| KO         | 2026-12-04 00:00:00 |    95.72      |          9.66667  | NEUTRAL  | Yahoo Finance |
| LIN        | 2026-12-04 00:00:00 |   528.92      |         34.3333   | NEUTRAL  | Yahoo Finance |
| LINK-USD   | 2026-12-07 00:00:00 |     7.61977   |        -50.9167   | NEUTRAL  | Kraken API    |
| LLY        | 2026-12-04 00:00:00 |  1424.07      |         38.3333   | NEUTRAL  | Yahoo Finance |
| LTC-USD    | 2026-12-07 00:00:00 |    35.11      |        -43.5      | NEUTRAL  | Kraken API    |
| MCD        | 2026-12-04 00:00:00 |   284.64      |         27        | NEUTRAL  | Yahoo Finance |
| META       | 2026-12-04 00:00:00 |   625.7       |        -24.25     | NEUTRAL  | Yahoo Finance |
| MPC        | 2026-12-04 00:00:00 |   376.21      |         10.5      | NEUTRAL  | Yahoo Finance |
| MRK        | 2026-12-04 00:00:00 |   144.56      |         36        | NEUTRAL  | Yahoo Finance |
| NEAR-USD   | 2026-12-07 00:00:00 |     2.8629    |        -35.9167   | NEUTRAL  | Kraken API    |
| NKE        | 2026-12-04 00:00:00 |    34.74      |        -47.3333   | NEUTRAL  | Yahoo Finance |
| NOW        | 2026-12-04 00:00:00 |    84.46      |        -22.75     | NEUTRAL  | Yahoo Finance |
| OP-USD     | 2026-12-07 00:00:00 |     0.06611   |        -21        | NEUTRAL  | Kraken API    |
| PEP        | 2026-12-04 00:00:00 |   138.17      |        -54.5833   | NEUTRAL  | Yahoo Finance |
| PEPE-USD   | 2026-12-07 00:00:00 |     3.704e-06 |          1.41667  | NEUTRAL  | Kraken API    |
| PFE        | 2026-12-04 00:00:00 |    28.86      |         50        | NEUTRAL  | Yahoo Finance |
| PG         | 2026-12-04 00:00:00 |   175.88      |         46.5      | NEUTRAL  | Yahoo Finance |
| PM         | 2026-12-04 00:00:00 |   190.62      |         23.4167   | NEUTRAL  | Yahoo Finance |
| QCOM       | 2026-12-04 00:00:00 |   161.97      |        -34        | NEUTRAL  | Yahoo Finance |
| RTX        | 2026-12-04 00:00:00 |   206.26      |         53.8333   | NEUTRAL  | Yahoo Finance |
| SBUX       | 2026-12-04 00:00:00 |   109.37      |         26.1667   | NEUTRAL  | Yahoo Finance |
| SCHW       | 2026-12-04 00:00:00 |    89.89      |        -64.5      | NEUTRAL  | Yahoo Finance |
| SHY        | 2026-12-04 00:00:00 |    81.24      |        -34.9167   | NEUTRAL  | Yahoo Finance |
| SKY-USD    | 2026-12-07 00:00:00 |     0.04608   |         -4.83333  | NEUTRAL  | Kraken API    |
| SLB        | 2026-12-04 00:00:00 |    48.43      |        -29.75     | NEUTRAL  | Yahoo Finance |
| SNX-USD    | 2026-12-07 00:00:00 |     0.1159    |        -66.5833   | NEUTRAL  | Kraken API    |
| TIA-USD    | 2026-12-07 00:00:00 |     0.2592    |        -41.3333   | NEUTRAL  | Kraken API    |
| TLT        | 2026-12-04 00:00:00 |    80.51      |        -37.1667   | NEUTRAL  | Yahoo Finance |
| TMO        | 2026-12-04 00:00:00 |   705.92      |         43.5      | NEUTRAL  | Yahoo Finance |
| TMUS       | 2026-12-04 00:00:00 |   168.17      |          2.5      | NEUTRAL  | Yahoo Finance |
| TSLA       | 2026-12-04 00:00:00 |   410.65      |         42.1667   | NEUTRAL  | Yahoo Finance |
| TXN        | 2026-12-04 00:00:00 |   282.19      |        -47.3333   | NEUTRAL  | Yahoo Finance |
| UNH        | 2026-12-04 00:00:00 |   362.16      |        -24        | NEUTRAL  | Yahoo Finance |
| UPS        | 2026-12-04 00:00:00 |   119.1       |         64        | NEUTRAL  | Yahoo Finance |
| USO        | 2026-12-04 00:00:00 |   138.58      |         -4.66667  | NEUTRAL  | Yahoo Finance |
| VEA        | 2026-12-04 00:00:00 |    67.93      |         -9.83333  | NEUTRAL  | Yahoo Finance |
| VIXY       | 2026-12-04 00:00:00 |    19.6       |        -16.5833   | NEUTRAL  | Yahoo Finance |
| VNQ        | 2026-12-04 00:00:00 |    96.64      |         34.8333   | NEUTRAL  | Yahoo Finance |
| VZ         | 2026-12-04 00:00:00 |    48.45      |         49.3333   | NEUTRAL  | Yahoo Finance |
| WFC        | 2026-12-04 00:00:00 |    80.59      |        -29.5      | NEUTRAL  | Yahoo Finance |
| WIF-USD    | 2026-12-07 00:00:00 |     0.1253    |        -29.5833   | NEUTRAL  | Kraken API    |
| WMT        | 2026-12-04 00:00:00 |   126.76      |        -10.8333   | NEUTRAL  | Yahoo Finance |
| XBI        | 2026-12-04 00:00:00 |   164.49      |         53.8333   | NEUTRAL  | Yahoo Finance |
| XLC        | 2026-12-04 00:00:00 |   108.03      |         -1.75     | NEUTRAL  | Yahoo Finance |
| XLE        | 2026-12-04 00:00:00 |    62.91      |         17.3333   | NEUTRAL  | Yahoo Finance |
| XLF        | 2026-12-04 00:00:00 |    56.45      |          2.41667  | NEUTRAL  | Yahoo Finance |
| XLP        | 2026-12-04 00:00:00 |    92.62      |         47.3333   | NEUTRAL  | Yahoo Finance |
| XLU        | 2026-12-04 00:00:00 |    44.41      |         41.8333   | NEUTRAL  | Yahoo Finance |
| XLV        | 2026-12-04 00:00:00 |   185.38      |         32.8333   | NEUTRAL  | Yahoo Finance |
| XLY        | 2026-12-04 00:00:00 |   119.95      |         41.6667   | NEUTRAL  | Yahoo Finance |
| XOM        | 2026-12-04 00:00:00 |   162.3       |         -2.16667  | NEUTRAL  | Yahoo Finance |
| ZEC-USD    | 2026-12-07 00:00:00 |   795.58      |        -12.5      | NEUTRAL  | Kraken API    |
| ADA-USD    | 2026-12-07 00:00:00 |     0.12968   |        -34        | SHORT    | Kraken API    |
| ATOM-USD   | 2026-12-07 00:00:00 |     1.0838    |        -45.8333   | SHORT    | Kraken API    |
| AVAX-USD   | 2026-12-07 00:00:00 |     5.76      |        -37.3333   | SHORT    | Kraken API    |
| BAC        | 2026-12-04 00:00:00 |    46.8       |        -57.0833   | SHORT    | Yahoo Finance |
| BITO       | 2026-12-04 00:00:00 |    12.92      |        -50.4167   | SHORT    | Yahoo Finance |
| BTC-USD    | 2026-12-07 00:00:00 | 47728.9       |        -50.3333   | SHORT    | Kraken API    |
| C          | 2026-12-04 00:00:00 |   116.59      |        -42.75     | SHORT    | Yahoo Finance |
| CAT        | 2026-12-04 00:00:00 |   586.44      |        -30.25     | SHORT    | Yahoo Finance |
| COMP-USD   | 2026-12-07 00:00:00 |    11.58      |        -55.3333   | SHORT    | Kraken API    |
| CRM        | 2026-12-04 00:00:00 |   180.23      |        -35.5833   | SHORT    | Yahoo Finance |
| DASH-USD   | 2026-12-07 00:00:00 |    30.12      |        -38        | SHORT    | Kraken API    |
| DOT-USD    | 2026-12-07 00:00:00 |     0.5196    |        -43.3333   | SHORT    | Kraken API    |
| EEM        | 2026-12-04 00:00:00 |    59.13      |        -35.25     | SHORT    | Yahoo Finance |
| FCX        | 2026-12-04 00:00:00 |    54.06      |        -31.75     | SHORT    | Yahoo Finance |
| FIL-USD    | 2026-12-07 00:00:00 |     0.419     |        -41.3333   | SHORT    | Kraken API    |
| FXI        | 2026-12-04 00:00:00 |    31.06      |        -57.9167   | SHORT    | Yahoo Finance |
| GS         | 2026-12-04 00:00:00 |   819.5       |        -40.4167   | SHORT    | Yahoo Finance |
| HYG        | 2026-12-04 00:00:00 |    76.35      |        -45.5833   | SHORT    | Yahoo Finance |
| IBIT       | 2026-12-04 00:00:00 |    27.55      |        -52.1667   | SHORT    | Yahoo Finance |
| ICP-USD    | 2026-12-07 00:00:00 |     1.641     |        -55.3333   | SHORT    | Kraken API    |
| IEMG       | 2026-12-04 00:00:00 |    72         |        -35.25     | SHORT    | Yahoo Finance |
| INTC       | 2026-12-04 00:00:00 |    58.51      |        -32.25     | SHORT    | Yahoo Finance |
| INTU       | 2026-12-04 00:00:00 |   276.65      |        -49.0833   | SHORT    | Yahoo Finance |
| JPM        | 2026-12-04 00:00:00 |   317.85      |        -44.3333   | SHORT    | Yahoo Finance |
| LDO-USD    | 2026-12-07 00:00:00 |     0.2036    |        -36.3333   | SHORT    | Kraken API    |
| LRCX       | 2026-12-04 00:00:00 |   196.5       |        -46.75     | SHORT    | Yahoo Finance |
| MS         | 2026-12-04 00:00:00 |   169.9       |        -57.0833   | SHORT    | Yahoo Finance |
| MSFT       | 2026-12-04 00:00:00 |   450         |        -44.3333   | SHORT    | Yahoo Finance |
| MU         | 2026-12-04 00:00:00 |   727.08      |        -36.1667   | SHORT    | Yahoo Finance |
| NFLX       | 2026-12-04 00:00:00 |    57.98      |        -38.75     | SHORT    | Yahoo Finance |
| NVDA       | 2026-12-04 00:00:00 |   138.81      |        -41.75     | SHORT    | Yahoo Finance |
| ORCL       | 2026-12-04 00:00:00 |    97.52      |        -67.3333   | SHORT    | Yahoo Finance |
| OXY        | 2026-12-04 00:00:00 |    54.56      |        -31.6667   | SHORT    | Yahoo Finance |
| POL-USD    | 2026-12-07 00:00:00 |     0.06214   |        -51.3333   | SHORT    | Kraken API    |
| QQQ        | 2026-12-04 00:00:00 |   654.41      |        -31.6667   | SHORT    | Yahoo Finance |
| RENDER-USD | 2026-12-07 00:00:00 |     1.088     |        -50.3333   | SHORT    | Kraken API    |
| SHIB-USD   | 2026-12-07 00:00:00 |     3.305e-06 |        -32.3333   | SHORT    | Kraken API    |
| SLV        | 2026-12-04 00:00:00 |    41.72      |        -31.75     | SHORT    | Yahoo Finance |
| SMH        | 2026-12-04 00:00:00 |   440.79      |        -37.4167   | SHORT    | Yahoo Finance |
| SOL-USD    | 2026-12-07 00:00:00 |    61.61      |        -47.5      | SHORT    | Kraken API    |
| SOXX       | 2026-12-04 00:00:00 |   137.6       |        -37.4167   | SHORT    | Yahoo Finance |
| SPY        | 2026-12-04 00:00:00 |   728.08      |        -38.75     | SHORT    | Yahoo Finance |
| SUSHI-USD  | 2026-12-07 00:00:00 |     0.1243    |        -50.3333   | SHORT    | Kraken API    |
| TRX-USD    | 2026-12-07 00:00:00 |     0.265054  |        -57.4167   | SHORT    | Kraken API    |
| UNI-USD    | 2026-12-07 00:00:00 |     4.0431    |        -38        | SHORT    | Kraken API    |
| VTI        | 2026-12-04 00:00:00 |   359.9       |        -35.25     | SHORT    | Yahoo Finance |
| VWO        | 2026-12-04 00:00:00 |    54.24      |        -38.75     | SHORT    | Yahoo Finance |
| XLK        | 2026-12-04 00:00:00 |   160.81      |        -31.6667   | SHORT    | Yahoo Finance |
| XLM-USD    | 2026-12-07 00:00:00 |     0.11935   |        -35        | SHORT    | Kraken API    |
| XRP-USD    | 2026-12-07 00:00:00 |     0.78926   |        -49.6667   | SHORT    | Kraken API    |
| YFI-USD    | 2026-12-07 00:00:00 |  1430.7       |        -43        | SHORT    | Kraken API    |

## Edge Summary

- Symbols with trades: **161** of 161
- Beat buy-and-hold: **37.89%** of traded symbols
- Positive return: **35.40%** of traded symbols
- Median strategy return: **-8.70%** (benchmark **15.24%**)
- Median excess vs benchmark: **-17.70%**
- Median Sharpe: **-0.04**
- Median exposure: **45.02%**

> Edge is real only if both _beat buy-and-hold_ and _median excess_ are convincingly positive across many symbols. Treat a single high-return symbol as noise.

## Portfolio Backtest

Actual capital-allocation books (not per-symbol averages). Benchmarks: `equal_weight_buyhold` (whole tracked universe), `spy_buyhold` (100% SPY), and `sixty_forty` (60% SPY / 40% AGG). `high_conf_voltarget` inverse-vol-weights the HIGH-confidence book; `conviction_long_short` is market-neutral. Judge on **Sharpe** and **max_drawdown** out-of-sample, not raw return: a fully-invested long book wins on return in a bull market but carries all the risk.

| strategy              | scope         | ann_return   | ann_vol   |   sharpe | max_drawdown   | total_return   |   avg_gross_exposure |
|:----------------------|:--------------|:-------------|:----------|---------:|:---------------|:---------------|---------------------:|
| equal_weight_buyhold  | full          | 3.60%        | 28.02%    |     0.13 | -39.53%        | -1.01%         |                 1    |
| equal_weight_buyhold  | out_of_sample | 20.05%       | 27.07%    |     0.74 | -24.61%        | 19.13%         |                 1    |
| all_signals_ew        | full          | -12.03%      | 23.97%    |    -0.5  | -50.47%        | -36.47%        |                 1    |
| all_signals_ew        | out_of_sample | -10.53%      | 22.84%    |    -0.46 | -22.67%        | -13.08%        |                 1    |
| high_conf_ew          | full          | -8.82%       | 29.79%    |    -0.3  | -42.45%        | -33.11%        |                 0.89 |
| high_conf_ew          | out_of_sample | 0.57%        | 26.39%    |     0.02 | -27.89%        | -3.06%         |                 0.89 |
| high_conf_voltarget   | full          | -11.76%      | 26.40%    |    -0.45 | -39.43%        | -37.03%        |                 0.89 |
| high_conf_voltarget   | out_of_sample | -5.97%       | 21.39%    |    -0.28 | -27.21%        | -8.47%         |                 0.89 |
| conviction_long_short | full          | -15.15%      | 22.04%    |    -0.69 | -49.73%        | -41.48%        |                 0.96 |
| conviction_long_short | out_of_sample | -10.02%      | 18.56%    |    -0.54 | -21.47%        | -11.78%        |                 0.96 |
| spy_buyhold           | full          | -0.70%       | 14.22%    |    -0.05 | -19.00%        | -5.05%         |                 0.79 |
| spy_buyhold           | out_of_sample | -7.43%       | 11.45%    |    -0.65 | -16.27%        | -8.27%         |                 0.79 |
| sixty_forty           | full          | -0.98%       | 8.87%     |    -0.11 | -12.06%        | -4.09%         |                 0.79 |
| sixty_forty           | out_of_sample | -6.08%       | 7.38%     |    -0.82 | -10.97%        | -6.55%         |                 0.79 |

## Walk-Forward Robustness

Each book measured across contiguous time folds (each a different regime). A book has durable edge only if `mean_sharpe` is positive, `min_sharpe` isn't deeply negative, and `pct_positive_folds` is high — a single great fold doesn't count. `fold_sharpes` lists each fold oldest-to-newest.

| strategy              |   n_folds |   mean_sharpe |   median_sharpe |   min_sharpe | pct_positive_folds   | mean_return   | fold_sharpes                 |
|:----------------------|----------:|--------------:|----------------:|-------------:|:---------------------|:--------------|:-----------------------------|
| equal_weight_buyhold  |         5 |          0.27 |            0.3  |        -0.76 | 80.00%               | 0.40%         | 0.76;0.76;-0.76;0.29;0.30    |
| all_signals_ew        |         5 |         -0.73 |           -0.58 |        -2.11 | 20.00%               | -8.52%        | -2.11;-0.72;-0.58;-0.50;0.25 |
| high_conf_ew          |         5 |         -0.3  |            0.14 |        -2.15 | 60.00%               | -6.50%        | 0.50;-2.15;0.44;0.14;-0.42   |
| high_conf_voltarget   |         5 |         -0.53 |            0.09 |        -2.44 | 60.00%               | -7.81%        | 0.43;-2.44;0.39;0.09;-1.10   |
| conviction_long_short |         5 |         -0.73 |           -0.42 |        -2.22 | 20.00%               | -9.45%        | -2.22;-0.42;-0.11;-1.61;0.71 |
| spy_buyhold           |         5 |         -0.26 |           -0.13 |        -1.64 | 40.00%               | -0.82%        | 0.66;0.58;-0.77;-0.13;-1.64  |
| sixty_forty           |         5 |         -0.35 |           -0.37 |        -1.79 | 40.00%               | -0.74%        | 0.65;0.61;-0.83;-0.37;-1.79  |

## Strategy Comparison

Each decision rule backtested over the same data. `out_of_sample` is the most recent ~35% of each symbol's history (unseen tail). A rule has real edge only if `median_excess` and `beat_benchmark_pct` stay positive out-of-sample, not just full-sample.

| strategy        | scope         |   symbols | beat_benchmark_pct   | positive_pct   | median_return   | median_benchmark   | median_excess   |   median_sharpe |   total_trades |
|:----------------|:--------------|----------:|:---------------------|:---------------|:----------------|:-------------------|:----------------|----------------:|---------------:|
| trend           | full          |       161 | 37.89%               | 35.40%         | -8.70%          | 15.24%             | -17.70%         |           -0.04 |          11424 |
| trend           | out_of_sample |       161 | 45.34%               | 42.86%         | -1.06%          | -2.18%             | -2.97%          |           -0.02 |           3952 |
| mean_reversion  | full          |       159 | 42.77%               | 48.43%         | -0.08%          | 15.24%             | -14.17%         |           -0.01 |           1302 |
| mean_reversion  | out_of_sample |       132 | 55.30%               | 58.33%         | 0.42%           | -3.08%             | 2.41%           |            0.54 |            448 |
| regime_adaptive | full          |       161 | 37.89%               | 34.78%         | -8.77%          | 15.24%             | -20.52%         |           -0.02 |          11693 |
| regime_adaptive | out_of_sample |       161 | 45.96%               | 43.48%         | -0.82%          | -2.18%             | -2.21%          |            0.01 |           4061 |

## Signal Calibration

Realized forward return in the signal's direction, grouped by confidence. HIGH should outrank LOW for the confidence score to be meaningful.

| confidence_level   |   horizon |     n | mean_return   | median_return   | win_rate   |
|:-------------------|----------:|------:|:--------------|:----------------|:-----------|
| HIGH               |         5 |  7541 | 0.16%         | 0.06%           | 50.96%     |
| MEDIUM             |         5 | 29773 | 0.14%         | 0.08%           | 50.89%     |
| LOW                |         5 |  3717 | -0.15%        | -0.21%          | 48.02%     |
| ALL                |         5 | 41031 | 0.12%         | 0.05%           | 50.64%     |
| HIGH               |        10 |  7499 | 0.56%         | 0.11%           | 51.35%     |
| MEDIUM             |        10 | 29557 | 0.43%         | 0.15%           | 51.25%     |
| LOW                |        10 |  3683 | -0.20%        | -0.14%          | 48.76%     |
| ALL                |        10 | 40739 | 0.40%         | 0.12%           | 51.04%     |
| HIGH               |        20 |  7374 | 1.27%         | 0.30%           | 52.48%     |
| MEDIUM             |        20 | 28856 | 1.29%         | 0.67%           | 53.81%     |
| LOW                |        20 |  3589 | 0.19%         | -0.26%          | 48.84%     |
| ALL                |        20 | 39819 | 1.19%         | 0.53%           | 53.12%     |

## Backtest Summary

### Data Quality / Signal Availability

- **ok**: 161 symbols

| symbol     |   trades | return   | benchmark_return   | mdd     |   sharpe | exposure   | skipped_reason   |
|:-----------|---------:|:---------|:-------------------|:--------|---------:|:-----------|:-----------------|
| AAPL       |       67 | -16.02%  | 47.29%             | -20.65% |    -0.25 | 45.76%     | ok               |
| AAVE-USD   |       75 | -50.58%  | -67.93%            | -68.78% |    -0.43 | 44.44%     | ok               |
| ABBV       |       64 | -14.99%  | 71.13%             | -30.52% |    -0.27 | 48.92%     | ok               |
| ADA-USD    |       74 | -21.52%  | -77.35%            | -52.70% |    -0.04 | 48.47%     | ok               |
| ADBE       |       72 | -5.53%   | -61.41%            | -31.20% |     0.05 | 52.91%     | ok               |
| AGG        |       63 | -6.99%   | -2.92%             | -10.20% |    -1.06 | 34.94%     | ok               |
| ALGO-USD   |       80 | 8.83%    | -29.69%            | -39.94% |     0.32 | 41.95%     | ok               |
| AMAT       |       73 | -37.25%  | 30.82%             | -51.11% |    -0.27 | 50.42%     | ok               |
| AMD        |       54 | 26.53%   | 154.09%            | -38.64% |     0.45 | 35.94%     | ok               |
| AMGN       |       67 | -15.95%  | 45.69%             | -34.19% |    -0.27 | 52.25%     | ok               |
| AMZN       |       86 | -58.63%  | 31.86%             | -59.14% |    -1.74 | 37.94%     | ok               |
| APT-USD    |       76 | -10.20%  | -91.72%            | -56.73% |     0.16 | 42.53%     | ok               |
| ARB-USD    |       75 | 6.09%    | -66.62%            | -43.39% |     0.33 | 43.87%     | ok               |
| ARKK       |       87 | -35.63%  | 45.73%             | -37.38% |    -0.54 | 45.42%     | ok               |
| ATOM-USD   |       82 | -65.40%  | -72.91%            | -68.86% |    -1.1  | 45.02%     | ok               |
| AVAX-USD   |       66 | -37.27%  | -67.62%            | -50.27% |    -0.35 | 40.23%     | ok               |
| AVGO       |       66 | -13.26%  | 87.26%             | -44.82% |     0    | 37.94%     | ok               |
| BA         |       61 | 19.85%   | -8.90%             | -24.47% |     0.43 | 54.08%     | ok               |
| BAC        |       82 | -3.48%   | 6.05%              | -22.83% |    -0.01 | 49.58%     | ok               |
| BCH-USD    |       82 | -16.42%  | -61.73%            | -54.04% |     0.03 | 49.04%     | ok               |
| BITO       |       81 | 12.24%   | -71.73%            | -37.35% |     0.31 | 41.93%     | ok               |
| BLK        |       79 | -15.01%  | 35.64%             | -26.90% |    -0.35 | 45.76%     | ok               |
| BND        |       74 | -8.37%   | -2.90%             | -11.49% |    -1.27 | 35.77%     | ok               |
| BONK-USD   |       70 | 25.27%   | -88.82%            | -52.57% |     0.47 | 45.21%     | ok               |
| BTC-USD    |       79 | 6.18%    | -55.81%            | -25.52% |     0.24 | 54.98%     | ok               |
| C          |       83 | -39.35%  | 73.32%             | -40.14% |    -0.9  | 46.26%     | ok               |
| CAT        |       68 | 25.05%   | 62.64%             | -21.27% |     0.47 | 52.25%     | ok               |
| CL         |       58 | 6.47%    | 1.72%              | -14.32% |     0.26 | 38.94%     | ok               |
| CMCSA      |       86 | -35.92%  | -34.14%            | -45.88% |    -0.85 | 45.59%     | ok               |
| COMP-USD   |       95 | -23.25%  | -71.84%            | -52.17% |    -0.02 | 48.28%     | ok               |
| COP        |       70 | -15.26%  | 19.22%             | -38.80% |    -0.18 | 44.59%     | ok               |
| COST       |       57 | 7.31%    | 29.89%             | -31.32% |     0.29 | 42.26%     | ok               |
| CRM        |       68 | -13.03%  | -29.61%            | -35.25% |    -0.06 | 48.25%     | ok               |
| CRV-USD    |       68 | 141.95%  | -74.80%            | -43.70% |     1.08 | 38.12%     | ok               |
| CSCO       |       65 | 1.28%    | 130.83%            | -29.91% |     0.15 | 51.75%     | ok               |
| CVX        |       70 | -14.39%  | 34.57%             | -25.80% |    -0.3  | 44.93%     | ok               |
| DASH-USD   |       59 | -13.84%  | 52.37%             | -64.43% |     0.29 | 29.69%     | ok               |
| DBC        |       66 | -8.70%   | 29.05%             | -24.10% |    -0.22 | 37.27%     | ok               |
| DE         |       74 | -9.41%   | 77.52%             | -18.63% |    -0.1  | 43.76%     | ok               |
| DIA        |       72 | -14.45%  | 23.90%             | -16.20% |    -0.79 | 41.10%     | ok               |
| DIS        |       62 | 15.27%   | 32.05%             | -28.33% |     0.4  | 49.08%     | ok               |
| DOGE-USD   |       68 | -19.47%  | -69.25%            | -60.39% |    -0.01 | 46.55%     | ok               |
| DOT-USD    |       76 | -54.98%  | -84.53%            | -67.54% |    -0.56 | 41.19%     | ok               |
| DXY-INDEX  |       40 | 0.63%    | -2.56%             | -5.13%  |     0.12 | 33.12%     | ok               |
| EEM        |       68 | -9.67%   | 33.51%             | -22.68% |    -0.19 | 41.93%     | ok               |
| EFA        |       66 | -14.01%  | 25.00%             | -13.66% |    -0.6  | 38.10%     | ok               |
| EOG        |       76 | -34.03%  | 13.98%             | -47.76% |    -0.76 | 43.26%     | ok               |
| ETC-USD    |       58 | 6.42%    | -70.90%            | -46.79% |     0.26 | 38.12%     | ok               |
| ETH-USD    |       61 | 125.39%  | -40.84%            | -30.11% |     1.17 | 49.62%     | ok               |
| EWJ        |       70 | -29.99%  | 26.23%             | -30.33% |    -1.03 | 38.44%     | ok               |
| FCX        |       69 | -21.81%  | 7.97%              | -46.21% |    -0.14 | 47.92%     | ok               |
| FET-USD    |       81 | -38.39%  | -86.06%            | -66.52% |    -0.14 | 46.36%     | ok               |
| FIL-USD    |       61 | 10.37%   | -81.48%            | -58.54% |     0.33 | 39.27%     | ok               |
| FXI        |       48 | -0.35%   | 16.72%             | -23.91% |     0.08 | 32.28%     | ok               |
| GDX        |       68 | -9.93%   | 110.95%            | -34.29% |    -0.01 | 44.76%     | ok               |
| GDXJ       |       72 | -34.04%  | 102.73%            | -37.37% |    -0.39 | 44.43%     | ok               |
| GE         |       87 | -20.17%  | 106.83%            | -33.43% |    -0.28 | 50.58%     | ok               |
| GLD        |       54 | 5.23%    | 51.96%             | -19.10% |     0.21 | 47.09%     | ok               |
| GOOGL      |       57 | 65.58%   | 55.17%             | -15.14% |     1.03 | 47.92%     | ok               |
| GRT-USD    |       69 | 74.68%   | -81.76%            | -35.55% |     0.8  | 44.83%     | ok               |
| GS         |       70 | -1.62%   | 62.92%             | -21.94% |     0.07 | 48.09%     | ok               |
| HBAR-USD   |       46 | -42.29%  | -51.16%            | -56.47% |    -0.64 | 41.64%     | ok               |
| HD         |       63 | 11.55%   | -3.34%             | -17.15% |     0.35 | 45.76%     | ok               |
| HON        |       85 | -28.22%  | 7.77%              | -33.50% |    -0.72 | 51.25%     | ok               |
| HYG        |       89 | -6.73%   | -2.48%             | -10.11% |    -0.75 | 39.43%     | ok               |
| IBIT       |       46 | 93.42%   | -27.52%            | -18.95% |     1.13 | 37.43%     | ok               |
| IBM        |       77 | -25.72%  | 45.64%             | -51.45% |    -0.29 | 50.08%     | ok               |
| ICP-USD    |       74 | 4.20%    | -65.68%            | -46.43% |     0.3  | 39.46%     | ok               |
| IEF        |       78 | -10.41%  | -4.41%             | -12.29% |    -1.37 | 35.44%     | ok               |
| IEMG       |       64 | -8.28%   | 29.54%             | -25.12% |    -0.16 | 41.93%     | ok               |
| INJ-USD    |       51 | 0.64%    | -50.77%            | -61.10% |     0.26 | 38.51%     | ok               |
| INTC       |       74 | 39.84%   | 70.38%             | -60.60% |     0.53 | 50.58%     | ok               |
| INTU       |       75 | -13.04%  | -58.47%            | -36.56% |    -0.08 | 46.26%     | ok               |
| ITA        |       70 | 0.35%    | 59.83%             | -22.46% |     0.09 | 46.59%     | ok               |
| IWM        |       56 | 10.94%   | 22.80%             | -8.62%  |     0.44 | 34.28%     | ok               |
| JNJ        |       64 | 8.54%    | 77.66%             | -17.51% |     0.34 | 47.75%     | ok               |
| JPM        |       81 | -31.75%  | 48.79%             | -33.37% |    -0.97 | 44.93%     | ok               |
| KO         |       54 | 24.52%   | 48.93%             | -8.64%  |     0.83 | 40.27%     | ok               |
| LDO-USD    |       70 | 81.96%   | -71.84%            | -51.13% |     0.79 | 49.23%     | ok               |
| LIN        |       72 | -5.95%   | 18.66%             | -20.61% |    -0.14 | 41.93%     | ok               |
| LINK-USD   |       72 | 26.86%   | -42.11%            | -35.01% |     0.48 | 43.87%     | ok               |
| LLY        |       82 | -39.35%  | 51.24%             | -53.61% |    -0.66 | 48.09%     | ok               |
| LRCX       |       84 | -23.19%  | 82.62%             | -54.32% |    -0.04 | 45.42%     | ok               |
| LTC-USD    |       65 | 50.28%   | -59.56%            | -29.62% |     0.69 | 51.34%     | ok               |
| MCD        |       77 | 5.71%    | 10.64%             | -22.20% |     0.25 | 41.93%     | ok               |
| META       |       72 | -37.85%  | 27.75%             | -44.69% |    -0.62 | 48.42%     | ok               |
| MPC        |       70 | 11.57%   | 124.38%            | -33.74% |     0.31 | 53.41%     | ok               |
| MRK        |       67 | -25.76%  | 15.24%             | -35.95% |    -0.51 | 43.93%     | ok               |
| MS         |       73 | -8.65%   | 59.95%             | -27.79% |    -0.12 | 47.59%     | ok               |
| MSFT       |       81 | -24.13%  | 0.11%              | -35.32% |    -0.51 | 48.75%     | ok               |
| MU         |       53 | 63.06%   | 470.30%            | -64.76% |     0.65 | 50.75%     | ok               |
| NEAR-USD   |       69 | 115.16%  | 34.16%             | -46.60% |     0.91 | 44.44%     | ok               |
| NEM        |       74 | -36.87%  | 136.82%            | -41.53% |    -0.47 | 48.42%     | ok               |
| NFLX       |       84 | -1.49%   | -11.66%            | -27.17% |     0.07 | 48.92%     | ok               |
| NKE        |       87 | -48.74%  | -52.29%            | -53.36% |    -0.87 | 45.26%     | ok               |
| NOW        |       77 | -2.86%   | -44.49%            | -42.66% |     0.18 | 50.92%     | ok               |
| NVDA       |       79 | -17.00%  | 18.73%             | -47.95% |     0.01 | 55.97%     | ok               |
| OP-USD     |       68 | 9.81%    | -87.54%            | -56.46% |     0.33 | 37.16%     | ok               |
| ORCL       |       62 | 71.77%   | -31.62%            | -33.21% |     0.73 | 48.59%     | ok               |
| OXY        |       65 | 7.05%    | -12.17%            | -28.48% |     0.24 | 44.43%     | ok               |
| PEP        |       74 | 0.59%    | -16.14%            | -21.35% |     0.09 | 46.26%     | ok               |
| PEPE-USD   |       76 | -41.20%  | -61.55%            | -67.56% |    -0.17 | 47.51%     | ok               |
| PFE        |       85 | -39.82%  | -2.17%             | -47.31% |    -1.24 | 38.10%     | ok               |
| PG         |       59 | -12.35%  | 5.35%              | -23.38% |    -0.38 | 38.94%     | ok               |
| PM         |       79 | -10.42%  | 79.66%             | -38.30% |    -0.15 | 47.59%     | ok               |
| POL-USD    |       85 | 16.09%   | -65.42%            | -46.25% |     0.38 | 50.00%     | ok               |
| QCOM       |       77 | -35.78%  | -22.74%            | -50.90% |    -0.37 | 40.10%     | ok               |
| QQQ        |       70 | -5.90%   | 31.85%             | -15.84% |    -0.06 | 41.93%     | ok               |
| RENDER-USD |       88 | -45.02%  | -65.46%            | -57.91% |    -0.31 | 45.98%     | ok               |
| RTX        |       73 | 19.29%   | 98.94%             | -16.99% |     0.48 | 53.08%     | ok               |
| SBUX       |       68 | -9.68%   | 44.84%             | -29.22% |    -0.11 | 40.27%     | ok               |
| SCHW       |       82 | -19.79%  | 33.31%             | -31.92% |    -0.43 | 48.42%     | ok               |
| SHIB-USD   |       79 | -35.23%  | -71.11%            | -52.76% |    -0.34 | 51.72%     | ok               |
| SHY        |       54 | -1.90%   | -0.91%             | -3.30%  |    -0.63 | 38.94%     | ok               |
| SKY-USD    |       89 | -44.47%  | -40.72%            | -63.49% |    -0.48 | 47.32%     | ok               |
| SLB        |       73 | -41.12%  | -0.60%             | -53.65% |    -0.8  | 48.92%     | ok               |
| SLV        |       66 | 41.68%   | 45.82%             | -37.05% |     0.61 | 44.26%     | ok               |
| SMH        |       50 | 37.90%   | 61.04%             | -33.97% |     0.6  | 42.26%     | ok               |
| SNX-USD    |       60 | -11.49%  | -79.23%            | -50.74% |     0.07 | 34.87%     | ok               |
| SOL-USD    |       71 | 19.11%   | -58.30%            | -42.33% |     0.41 | 59.96%     | ok               |
| SOXX       |       57 | 33.71%   | 57.68%             | -40.34% |     0.54 | 41.60%     | ok               |
| SPY        |       65 | -11.67%  | 28.90%             | -16.47% |    -0.37 | 45.09%     | ok               |
| SUSHI-USD  |       89 | -59.31%  | -78.87%            | -78.97% |    -0.64 | 45.21%     | ok               |
| T          |       70 | 50.94%   | 21.49%             | -17.01% |     0.92 | 56.41%     | ok               |
| TGT        |       60 | -0.24%   | 14.08%             | -32.83% |     0.09 | 39.60%     | ok               |
| TIA-USD    |       83 | -52.55%  | -82.82%            | -75.44% |    -0.35 | 43.30%     | ok               |
| TLT        |       74 | -22.42%  | -14.51%            | -24.39% |    -1.65 | 36.11%     | ok               |
| TMO        |       65 | 42.20%   | 27.10%             | -18.85% |     0.79 | 55.41%     | ok               |
| TMUS       |       74 | -5.56%   | -8.09%             | -33.05% |    -0.02 | 45.92%     | ok               |
| TRX-USD    |       56 | 34.95%   | -6.18%             | -21.91% |     0.94 | 51.72%     | ok               |
| TSLA       |       76 | -52.11%  | 60.06%             | -57.75% |    -0.57 | 39.77%     | ok               |
| TXN        |       83 | -31.78%  | 36.57%             | -46.56% |    -0.38 | 48.42%     | ok               |
| UNH        |       72 | 30.03%   | -34.02%            | -25.54% |     0.52 | 48.59%     | ok               |
| UNI-USD    |       80 | 8.92%    | -41.66%            | -59.92% |     0.36 | 51.53%     | ok               |
| UPS        |       73 | -33.71%  | -19.16%            | -41.37% |    -0.61 | 45.42%     | ok               |
| USO        |       73 | -14.29%  | 75.28%             | -44.35% |    -0.08 | 32.78%     | ok               |
| VEA        |       66 | -8.42%   | 32.13%             | -18.38% |    -0.31 | 41.26%     | ok               |
| VIXY       |      102 | -85.02%  | -52.33%            | -91.74% |    -1.15 | 32.45%     | ok               |
| VNQ        |       70 | -18.89%  | 8.43%              | -24.66% |    -0.78 | 40.27%     | ok               |
| VTI        |       69 | -20.08%  | 28.95%             | -20.67% |    -0.73 | 45.59%     | ok               |
| VWO        |       80 | -19.10%  | 19.45%             | -25.04% |    -0.62 | 40.77%     | ok               |
| VZ         |       86 | -27.73%  | 16.89%             | -31.67% |    -0.84 | 43.26%     | ok               |
| WFC        |       86 | -24.18%  | 33.78%             | -32.74% |    -0.45 | 46.92%     | ok               |
| WIF-USD    |       66 | -1.08%   | -85.18%            | -52.76% |     0.27 | 45.40%     | ok               |
| WMT        |       69 | 7.55%    | 81.11%             | -25.96% |     0.27 | 48.75%     | ok               |
| XBI        |       60 | -3.53%   | 61.50%             | -19.01% |    -0.01 | 37.27%     | ok               |
| XLB        |       66 | -10.26%  | 14.30%             | -22.52% |    -0.31 | 35.27%     | ok               |
| XLC        |       63 | -1.06%   | 24.39%             | -12.33% |     0.03 | 46.92%     | ok               |
| XLE        |       74 | -4.20%   | 36.32%             | -34.77% |    -0.02 | 48.75%     | ok               |
| XLF        |       80 | -9.93%   | 29.80%             | -23.61% |    -0.29 | 49.58%     | ok               |
| XLI        |       80 | -10.32%  | 33.12%             | -18.27% |    -0.38 | 41.76%     | ok               |
| XLK        |       46 | 27.14%   | 37.77%             | -19.09% |     0.59 | 43.43%     | ok               |
| XLM-USD    |       71 | 6.44%    | -49.79%            | -54.74% |     0.29 | 50.57%     | ok               |
| XLP        |       63 | 16.82%   | 19.14%             | -8.04%  |     0.79 | 42.43%     | ok               |
| XLU        |       73 | -2.67%   | 26.76%             | -20.40% |    -0.07 | 41.93%     | ok               |
| XLV        |       74 | -21.96%  | 23.70%             | -22.93% |    -0.98 | 37.94%     | ok               |
| XLY        |       84 | -14.17%  | 23.22%             | -22.28% |    -0.37 | 46.92%     | ok               |
| XOM        |       59 | 4.26%    | 39.87%             | -20.29% |     0.19 | 37.44%     | ok               |
| XRP-USD    |       70 | -7.72%   | -64.46%            | -36.92% |     0.09 | 37.93%     | ok               |
| YFI-USD    |       80 | -46.38%  | -71.68%            | -54.50% |    -0.63 | 41.76%     | ok               |
| ZEC-USD    |       54 | 89.56%   | 1882.51%           | -56.50% |     0.75 | 34.87%     | ok               |

## AAPL Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -10.77%  | 47.29%             | -21.71% |    -0.11 |       76 | 50.58%     | ok               |
|          15 | -14.71%  | 47.29%             | -23.82% |    -0.19 |       85 | 58.07%     | ok               |
|          30 | -16.02%  | 47.29%             | -20.65% |    -0.25 |       67 | 45.76%     | ok               |
|          35 | -17.22%  | 47.29%             | -22.04% |    -0.29 |       67 | 44.43%     | ok               |
|          25 | -19.42%  | 47.29%             | -22.37% |    -0.33 |       77 | 47.92%     | ok               |

## AAVE-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -26.06%  | -67.93%            | -59.41% |     0.02 |       78 | 57.47%     | ok               |
|          40 | -21.39%  | -67.93%            | -49.19% |    -0.02 |       57 | 37.74%     | ok               |
|          50 | -17.32%  | -67.93%            | -48.86% |    -0.04 |       50 | 24.33%     | ok               |
|          35 | -24.68%  | -67.93%            | -53.37% |    -0.05 |       63 | 41.95%     | ok               |
|          20 | -35.02%  | -67.93%            | -68.09% |    -0.12 |       77 | 51.92%     | ok               |

## ABBV Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 2.91%    | 71.13%             | -21.96% |     0.16 |       50 | 36.61%     | ok               |
|          20 | -11.22%  | 71.13%             | -28.73% |    -0.16 |       58 | 52.08%     | ok               |
|          25 | -11.32%  | 71.13%             | -30.04% |    -0.17 |       61 | 50.58%     | ok               |
|          40 | -12.08%  | 71.13%             | -25.65% |    -0.22 |       66 | 42.10%     | ok               |
|          30 | -14.99%  | 71.13%             | -30.52% |    -0.27 |       64 | 48.92%     | ok               |

## ADA-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 14.69%   | -77.35%            | -47.22% |     0.4  |       65 | 64.75%     | ok               |
|          20 | -13.58%  | -77.35%            | -53.45% |     0.13 |       85 | 58.24%     | ok               |
|          35 | -8.24%   | -77.35%            | -44.07% |     0.12 |       64 | 42.53%     | ok               |
|          50 | -7.08%   | -77.35%            | -32.89% |     0.07 |       50 | 23.37%     | ok               |
|          40 | -11.67%  | -77.35%            | -41.68% |     0.06 |       58 | 37.55%     | ok               |

## ADBE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 10.46%   | -61.41%            | -29.07% |     0.29 |       54 | 57.07%     | ok               |
|          20 | -4.01%   | -61.41%            | -31.52% |     0.09 |       60 | 60.07%     | ok               |
|          30 | -5.53%   | -61.41%            | -31.20% |     0.05 |       72 | 52.91%     | ok               |
|          15 | -10.01%  | -61.41%            | -34.98% |    -0    |       67 | 61.90%     | ok               |
|          35 | -11.12%  | -61.41%            | -32.89% |    -0.06 |       74 | 44.59%     | ok               |

## AGG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -6.99%   | -2.92%             | -10.20% |    -1.06 |       63 | 34.94%     | ok               |
|          45 | -6.27%   | -2.92%             | -8.91%  |    -1.13 |       60 | 24.96%     | ok               |
|          35 | -7.98%   | -2.92%             | -10.84% |    -1.26 |       64 | 32.28%     | ok               |
|          50 | -5.68%   | -2.92%             | -7.82%  |    -1.28 |       62 | 18.14%     | ok               |
|          40 | -8.44%   | -2.92%             | -10.75% |    -1.46 |       64 | 29.12%     | ok               |

## ALGO-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 19.17%   | -29.69%            | -43.72% |     0.41 |       80 | 46.93%     | ok               |
|          30 | 8.83%    | -29.69%            | -39.94% |     0.32 |       80 | 41.95%     | ok               |
|          20 | -8.10%   | -29.69%            | -48.87% |     0.17 |       79 | 49.81%     | ok               |
|          15 | -12.24%  | -29.69%            | -51.17% |     0.13 |       81 | 53.26%     | ok               |
|          35 | -25.38%  | -29.69%            | -52.80% |    -0.11 |       70 | 36.21%     | ok               |

## AMAT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -31.84%  | 30.82%             | -52.01% |    -0.15 |       76 | 59.73%     | ok               |
|          30 | -37.25%  | 30.82%             | -51.11% |    -0.27 |       73 | 50.42%     | ok               |
|          35 | -39.36%  | 30.82%             | -48.89% |    -0.32 |       75 | 47.92%     | ok               |
|          20 | -45.77%  | 30.82%             | -53.81% |    -0.39 |       80 | 55.74%     | ok               |
|          25 | -46.27%  | 30.82%             | -54.08% |    -0.41 |       75 | 53.24%     | ok               |

## AMD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 43.44%   | 154.09%            | -37.12% |     0.58 |       52 | 31.11%     | ok               |
|          40 | 26.53%   | 154.09%            | -38.64% |     0.45 |       54 | 35.94%     | ok               |
|          35 | 16.03%   | 154.09%            | -38.64% |     0.36 |       62 | 37.44%     | ok               |
|          45 | 14.50%   | 154.09%            | -41.18% |     0.35 |       58 | 33.94%     | ok               |
|          30 | -1.42%   | 154.09%            | -45.67% |     0.21 |       65 | 40.10%     | ok               |

## AMGN Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -6.22%   | 45.69%             | -26.89% |    -0.02 |       64 | 57.74%     | ok               |
|          15 | -14.78%  | 45.69%             | -28.21% |    -0.2  |       63 | 62.06%     | ok               |
|          35 | -14.38%  | 45.69%             | -31.29% |    -0.23 |       69 | 48.75%     | ok               |
|          30 | -15.95%  | 45.69%             | -34.19% |    -0.27 |       67 | 52.25%     | ok               |
|          50 | -12.58%  | 45.69%             | -23.70% |    -0.28 |       54 | 32.78%     | ok               |

## AMZN Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -28.76%  | 31.86%             | -31.58% |    -0.89 |       54 | 28.12%     | ok               |
|          50 | -31.57%  | 31.86%             | -33.63% |    -1.16 |       48 | 20.97%     | ok               |
|          45 | -36.72%  | 31.86%             | -38.23% |    -1.32 |       54 | 24.46%     | ok               |
|          35 | -53.58%  | 31.86%             | -54.15% |    -1.61 |       75 | 32.45%     | ok               |
|          30 | -58.63%  | 31.86%             | -59.14% |    -1.74 |       86 | 37.94%     | ok               |

## APT-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 67.32%   | -91.72%            | -25.96% |     0.98 |       44 | 18.39%     | ok               |
|          20 | 27.71%   | -91.72%            | -56.22% |     0.5  |       88 | 54.79%     | ok               |
|          45 | 25.07%   | -91.72%            | -52.49% |     0.48 |       64 | 25.86%     | ok               |
|          15 | 2.35%    | -91.72%            | -58.22% |     0.33 |       79 | 61.49%     | ok               |
|          35 | 4.59%    | -91.72%            | -49.10% |     0.29 |       74 | 37.93%     | ok               |

## ARB-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 83.67%   | -66.62%            | -35.02% |     0.81 |       60 | 27.59%     | ok               |
|          40 | 49.27%   | -66.62%            | -38.69% |     0.61 |       57 | 35.06%     | ok               |
|          35 | 47.85%   | -66.62%            | -37.63% |     0.61 |       71 | 38.89%     | ok               |
|          50 | 37.85%   | -66.62%            | -35.02% |     0.55 |       52 | 19.73%     | ok               |
|          15 | 24.86%   | -66.62%            | -61.26% |     0.48 |       99 | 60.34%     | ok               |

## ARKK Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -20.36%  | 45.73%             | -37.76% |    -0.16 |       90 | 56.07%     | ok               |
|          20 | -27.05%  | 45.73%             | -35.46% |    -0.3  |       89 | 51.41%     | ok               |
|          30 | -35.63%  | 45.73%             | -37.38% |    -0.54 |       87 | 45.42%     | ok               |
|          35 | -39.51%  | 45.73%             | -41.30% |    -0.68 |       94 | 41.60%     | ok               |
|          25 | -42.54%  | 45.73%             | -44.10% |    -0.69 |       97 | 47.75%     | ok               |

## ATOM-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -34.99%  | -72.91%            | -56.23% |    -0.21 |       78 | 66.86%     | ok               |
|          20 | -46.26%  | -72.91%            | -59.75% |    -0.45 |       92 | 57.85%     | ok               |
|          25 | -55.64%  | -72.91%            | -60.07% |    -0.74 |       84 | 51.15%     | ok               |
|          45 | -50.84%  | -72.91%            | -55.75% |    -0.8  |       64 | 30.46%     | ok               |
|          50 | -42.78%  | -72.91%            | -46.84% |    -0.83 |       64 | 19.54%     | ok               |

## AVAX-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 48.55%   | -67.62%            | -22.06% |     0.8  |       36 | 17.43%     | ok               |
|          40 | 21.00%   | -67.62%            | -26.35% |     0.44 |       42 | 28.54%     | ok               |
|          45 | 16.92%   | -67.62%            | -28.62% |     0.4  |       38 | 24.33%     | ok               |
|          15 | -0.34%   | -67.62%            | -43.91% |     0.23 |       71 | 52.30%     | ok               |
|          35 | 1.21%    | -67.62%            | -33.05% |     0.2  |       54 | 34.67%     | ok               |

## AVGO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -13.26%  | 87.26%             | -44.82% |     0    |       66 | 37.94%     | ok               |
|          25 | -14.26%  | 87.26%             | -45.43% |    -0.01 |       70 | 40.77%     | ok               |
|          20 | -20.90%  | 87.26%             | -45.94% |    -0.08 |       79 | 44.59%     | ok               |
|          50 | -19.45%  | 87.26%             | -44.23% |    -0.12 |       56 | 26.12%     | ok               |
|          35 | -21.65%  | 87.26%             | -48.57% |    -0.13 |       76 | 35.11%     | ok               |

## BA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 39.93%   | -8.90%             | -18.09% |     0.7  |       64 | 50.42%     | ok               |
|          50 | 24.33%   | -8.90%             | -13.34% |     0.6  |       50 | 35.94%     | ok               |
|          25 | 29.89%   | -8.90%             | -26.02% |     0.55 |       62 | 57.40%     | ok               |
|          40 | 24.42%   | -8.90%             | -23.87% |     0.52 |       52 | 44.93%     | ok               |
|          30 | 19.85%   | -8.90%             | -24.47% |     0.43 |       61 | 54.08%     | ok               |

## BAC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 4.51%    | 6.05%              | -22.58% |     0.2  |       72 | 44.76%     | ok               |
|          20 | 2.06%    | 6.05%              | -19.22% |     0.14 |       88 | 55.74%     | ok               |
|          45 | 1.17%    | 6.05%              | -13.90% |     0.1  |       54 | 34.11%     | ok               |
|          50 | -1.21%   | 6.05%              | -11.92% |     0.02 |       52 | 30.95%     | ok               |
|          40 | -1.81%   | 6.05%              | -17.78% |     0.01 |       68 | 37.94%     | ok               |

## BCH-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 8.32%    | -61.73%            | -45.64% |     0.32 |       79 | 58.62%     | ok               |
|          20 | 8.51%    | -61.73%            | -45.52% |     0.32 |       74 | 54.79%     | ok               |
|          25 | -6.84%   | -61.73%            | -48.42% |     0.16 |       78 | 51.15%     | ok               |
|          35 | -11.40%  | -61.73%            | -57.75% |     0.09 |       72 | 45.21%     | ok               |
|          30 | -16.42%  | -61.73%            | -54.04% |     0.03 |       82 | 49.04%     | ok               |

## BITO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 27.77%   | -71.73%            | -32.05% |     0.49 |       54 | 28.45%     | ok               |
|          50 | 14.25%   | -71.73%            | -31.98% |     0.33 |       56 | 25.46%     | ok               |
|          30 | 12.24%   | -71.73%            | -37.35% |     0.31 |       81 | 41.93%     | ok               |
|          40 | 10.57%   | -71.73%            | -40.13% |     0.29 |       66 | 32.95%     | ok               |
|          35 | 10.21%   | -71.73%            | -40.78% |     0.29 |       72 | 37.60%     | ok               |

## BLK Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | -5.95%   | 35.64%             | -20.79% |    -0.09 |       86 | 41.26%     | ok               |
|          20 | -12.59%  | 35.64%             | -21.59% |    -0.24 |       82 | 51.08%     | ok               |
|          25 | -12.74%  | 35.64%             | -24.62% |    -0.26 |       75 | 48.42%     | ok               |
|          40 | -13.02%  | 35.64%             | -22.83% |    -0.33 |       76 | 36.61%     | ok               |
|          30 | -15.01%  | 35.64%             | -26.90% |    -0.35 |       79 | 45.76%     | ok               |

## BND Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -8.37%   | -2.90%             | -11.49% |    -1.27 |       74 | 35.77%     | ok               |
|          40 | -7.92%   | -2.90%             | -11.50% |    -1.31 |       66 | 30.45%     | ok               |
|          20 | -9.16%   | -2.90%             | -12.08% |    -1.31 |       71 | 41.43%     | ok               |
|          25 | -9.52%   | -2.90%             | -12.75% |    -1.42 |       78 | 38.94%     | ok               |
|          35 | -9.07%   | -2.90%             | -12.25% |    -1.42 |       74 | 33.44%     | ok               |

## BONK-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 115.96%  | -88.82%            | -35.57% |     1.07 |       42 | 19.73%     | ok               |
|          15 | 88.41%   | -88.82%            | -56.51% |     0.78 |       62 | 61.30%     | ok               |
|          40 | 73.17%   | -88.82%            | -50.07% |     0.77 |       56 | 35.82%     | ok               |
|          45 | 66.25%   | -88.82%            | -42.36% |     0.75 |       62 | 26.05%     | ok               |
|          35 | 59.55%   | -88.82%            | -53.17% |     0.68 |       56 | 40.80%     | ok               |

## BTC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 61.04%   | -55.81%            | -21.12% |     1.01 |       60 | 44.06%     | ok               |
|          40 | 53.93%   | -55.81%            | -17.26% |     0.96 |       48 | 37.55%     | ok               |
|          45 | 38.31%   | -55.81%            | -12.58% |     0.78 |       40 | 32.57%     | ok               |
|          30 | 25.96%   | -55.81%            | -22.34% |     0.54 |       72 | 50.00%     | ok               |
|          15 | 21.85%   | -55.81%            | -29.40% |     0.45 |       83 | 68.39%     | ok               |

## C Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -18.23%  | 73.32%             | -22.72% |    -0.5  |       68 | 29.78%     | ok               |
|          45 | -27.76%  | 73.32%             | -30.69% |    -0.77 |       78 | 35.11%     | ok               |
|          25 | -37.65%  | 73.32%             | -39.25% |    -0.83 |       73 | 49.08%     | ok               |
|          40 | -32.30%  | 73.32%             | -35.05% |    -0.86 |       74 | 37.60%     | ok               |
|          20 | -39.60%  | 73.32%             | -41.17% |    -0.87 |       77 | 51.91%     | ok               |

## CAT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 35.04%   | 62.64%             | -21.28% |     0.57 |       66 | 62.56%     | ok               |
|          25 | 31.96%   | 62.64%             | -21.18% |     0.55 |       64 | 54.58%     | ok               |
|          35 | 27.44%   | 62.64%             | -24.63% |     0.51 |       66 | 46.09%     | ok               |
|          45 | 24.76%   | 62.64%             | -23.25% |     0.48 |       54 | 40.60%     | ok               |
|          30 | 25.05%   | 62.64%             | -21.27% |     0.47 |       68 | 52.25%     | ok               |

## CL Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 12.70%   | 1.72%              | -10.72% |     0.48 |       38 | 24.63%     | ok               |
|          45 | 8.47%    | 1.72%              | -10.96% |     0.34 |       40 | 27.79%     | ok               |
|          30 | 6.47%    | 1.72%              | -14.32% |     0.26 |       58 | 38.94%     | ok               |
|          40 | 3.30%    | 1.72%              | -15.09% |     0.17 |       46 | 30.62%     | ok               |
|          35 | 2.38%    | 1.72%              | -15.39% |     0.14 |       58 | 35.27%     | ok               |

## CMCSA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -20.12%  | -34.14%            | -28.74% |    -0.67 |       52 | 17.14%     | ok               |
|          15 | -34.59%  | -34.14%            | -43.53% |    -0.69 |       90 | 60.57%     | ok               |
|          45 | -25.27%  | -34.14%            | -35.43% |    -0.8  |       66 | 21.80%     | ok               |
|          35 | -33.69%  | -34.14%            | -46.34% |    -0.84 |       95 | 40.27%     | ok               |
|          30 | -35.92%  | -34.14%            | -45.88% |    -0.85 |       86 | 45.59%     | ok               |

## COMP-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -23.25%  | -71.84%            | -52.17% |    -0.02 |       95 | 48.28%     | ok               |
|          50 | -25.97%  | -71.84%            | -41.68% |    -0.26 |       44 | 18.39%     | ok               |
|          25 | -44.77%  | -71.84%            | -62.17% |    -0.32 |      102 | 56.70%     | ok               |
|          20 | -49.72%  | -71.84%            | -62.86% |    -0.37 |      105 | 63.41%     | ok               |
|          15 | -53.72%  | -71.84%            | -69.15% |    -0.4  |      104 | 68.20%     | ok               |

## COP Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -12.17%  | 19.22%             | -35.99% |    -0.17 |       50 | 31.28%     | ok               |
|          30 | -15.26%  | 19.22%             | -38.80% |    -0.18 |       70 | 44.59%     | ok               |
|          35 | -15.90%  | 19.22%             | -41.20% |    -0.21 |       69 | 41.43%     | ok               |
|          45 | -18.53%  | 19.22%             | -41.02% |    -0.3  |       62 | 35.11%     | ok               |
|          25 | -27.25%  | 19.22%             | -44.40% |    -0.44 |       81 | 48.09%     | ok               |

## COST Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 22.45%   | 29.89%             | -24.32% |     0.66 |       59 | 48.25%     | ok               |
|          25 | 18.91%   | 29.89%             | -24.93% |     0.59 |       56 | 45.42%     | ok               |
|          35 | 8.01%    | 29.89%             | -30.16% |     0.31 |       58 | 39.60%     | ok               |
|          30 | 7.31%    | 29.89%             | -31.32% |     0.29 |       57 | 42.26%     | ok               |
|          15 | 5.85%    | 29.89%             | -27.30% |     0.23 |       64 | 51.91%     | ok               |

## CRM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | -3.50%   | -29.61%            | -25.04% |     0.08 |       68 | 43.09%     | ok               |
|          15 | -13.51%  | -29.61%            | -47.54% |    -0.04 |       91 | 59.07%     | ok               |
|          30 | -13.03%  | -29.61%            | -35.25% |    -0.06 |       68 | 48.25%     | ok               |
|          40 | -12.15%  | -29.61%            | -29.75% |    -0.08 |       70 | 38.27%     | ok               |
|          25 | -16.02%  | -29.61%            | -39.15% |    -0.11 |       69 | 50.08%     | ok               |

## CRV-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 141.95%  | -74.80%            | -43.70% |     1.08 |       68 | 38.12%     | ok               |
|          35 | 116.60%  | -74.80%            | -42.80% |     1.02 |       62 | 33.72%     | ok               |
|          20 | 125.52%  | -74.80%            | -57.57% |     0.99 |       71 | 45.79%     | ok               |
|          25 | 102.14%  | -74.80%            | -55.46% |     0.9  |       73 | 42.53%     | ok               |
|          40 | 88.36%   | -74.80%            | -42.09% |     0.88 |       56 | 30.27%     | ok               |

## CSCO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 19.98%   | 130.83%            | -22.18% |     0.46 |       58 | 39.77%     | ok               |
|          45 | 13.28%   | 130.83%            | -23.22% |     0.35 |       56 | 42.26%     | ok               |
|          20 | 3.85%    | 130.83%            | -29.42% |     0.19 |       73 | 55.24%     | ok               |
|          25 | 3.91%    | 130.83%            | -30.49% |     0.19 |       65 | 52.91%     | ok               |
|          40 | 1.97%    | 130.83%            | -29.25% |     0.15 |       59 | 45.59%     | ok               |

## CVX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -8.62%   | 34.57%             | -29.71% |    -0.2  |       56 | 31.45%     | ok               |
|          40 | -10.42%  | 34.57%             | -24.99% |    -0.21 |       74 | 39.93%     | ok               |
|          45 | -10.21%  | 34.57%             | -27.82% |    -0.21 |       65 | 36.11%     | ok               |
|          35 | -13.52%  | 34.57%             | -27.05% |    -0.28 |       70 | 41.93%     | ok               |
|          25 | -14.31%  | 34.57%             | -23.09% |    -0.28 |       75 | 47.92%     | ok               |

## DASH-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 122.18%  | 52.37%             | -43.46% |     0.9  |       40 | 17.82%     | ok               |
|          40 | 74.57%   | 52.37%             | -42.64% |     0.7  |       50 | 24.90%     | ok               |
|          45 | 52.29%   | 52.37%             | -46.93% |     0.6  |       46 | 21.07%     | ok               |
|          25 | -2.38%   | 52.37%             | -64.14% |     0.38 |       67 | 31.99%     | ok               |
|          30 | -13.84%  | 52.37%             | -64.43% |     0.29 |       59 | 29.69%     | ok               |

## DBC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 0.88%    | 29.05%             | -26.01% |     0.1  |       79 | 44.43%     | ok               |
|          20 | -5.65%   | 29.05%             | -25.69% |    -0.11 |       71 | 41.60%     | ok               |
|          25 | -5.83%   | 29.05%             | -24.84% |    -0.12 |       66 | 39.43%     | ok               |
|          30 | -8.70%   | 29.05%             | -24.10% |    -0.22 |       66 | 37.27%     | ok               |
|          50 | -7.56%   | 29.05%             | -18.84% |    -0.23 |       50 | 25.96%     | ok               |

## DE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -6.32%   | 77.52%             | -19.38% |    -0.03 |       68 | 48.75%     | ok               |
|          25 | -6.52%   | 77.52%             | -18.68% |    -0.04 |       72 | 46.09%     | ok               |
|          30 | -9.41%   | 77.52%             | -18.63% |    -0.1  |       74 | 43.76%     | ok               |
|          45 | -8.12%   | 77.52%             | -18.41% |    -0.11 |       62 | 34.11%     | ok               |
|          40 | -13.52%  | 77.52%             | -22.57% |    -0.22 |       74 | 37.77%     | ok               |

## DIA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -13.00%  | 23.90%             | -13.58% |    -0.69 |       68 | 42.60%     | ok               |
|          35 | -13.39%  | 23.90%             | -16.94% |    -0.75 |       72 | 38.44%     | ok               |
|          30 | -14.45%  | 23.90%             | -16.20% |    -0.79 |       72 | 41.10%     | ok               |
|          20 | -16.53%  | 23.90%             | -17.06% |    -0.87 |       74 | 45.42%     | ok               |
|          40 | -16.52%  | 23.90%             | -18.41% |    -0.99 |       76 | 35.11%     | ok               |

## DIS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 58.91%   | 32.05%             | -10.17% |     1.45 |       52 | 31.78%     | ok               |
|          40 | 28.94%   | 32.05%             | -18.75% |     0.67 |       63 | 39.60%     | ok               |
|          45 | 23.04%   | 32.05%             | -16.54% |     0.59 |       53 | 35.44%     | ok               |
|          35 | 22.83%   | 32.05%             | -25.30% |     0.54 |       71 | 45.76%     | ok               |
|          15 | 16.75%   | 32.05%             | -33.21% |     0.41 |       80 | 58.24%     | ok               |

## DOGE-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 12.24%   | -69.25%            | -59.12% |     0.37 |       81 | 62.26%     | ok               |
|          20 | 4.66%    | -69.25%            | -58.83% |     0.29 |       79 | 56.51%     | ok               |
|          50 | -3.94%   | -69.25%            | -51.01% |     0.13 |       58 | 19.73%     | ok               |
|          25 | -12.51%  | -69.25%            | -59.36% |     0.09 |       72 | 51.92%     | ok               |
|          30 | -19.47%  | -69.25%            | -60.39% |    -0.01 |       68 | 46.55%     | ok               |

## DOT-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -49.71%  | -84.53%            | -76.85% |    -0.27 |       79 | 57.66%     | ok               |
|          20 | -53.37%  | -84.53%            | -70.04% |    -0.45 |       92 | 52.30%     | ok               |
|          50 | -35.54%  | -84.53%            | -53.14% |    -0.48 |       54 | 19.54%     | ok               |
|          40 | -43.04%  | -84.53%            | -54.44% |    -0.53 |       58 | 31.42%     | ok               |
|          30 | -54.98%  | -84.53%            | -67.54% |    -0.56 |       76 | 41.19%     | ok               |

## DXY-INDEX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 0.63%    | -2.56%             | -5.13%  |     0.12 |       40 | 33.12%     | ok               |
|          40 | -1.34%   | -2.56%             | -6.15%  |    -0.17 |       66 | 48.70%     | ok               |
|          45 | -1.75%   | -2.56%             | -6.67%  |    -0.24 |       62 | 39.83%     | ok               |
|          30 | -2.62%   | -2.56%             | -8.65%  |    -0.3  |       76 | 58.87%     | ok               |
|          15 | -3.65%   | -2.56%             | -11.26% |    -0.34 |       95 | 74.46%     | ok               |

## EEM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -7.56%   | 33.51%             | -24.10% |    -0.13 |       68 | 45.26%     | ok               |
|          25 | -8.57%   | 33.51%             | -23.73% |    -0.16 |       68 | 43.59%     | ok               |
|          30 | -9.67%   | 33.51%             | -22.68% |    -0.19 |       68 | 41.93%     | ok               |
|          15 | -12.85%  | 33.51%             | -26.95% |    -0.26 |       76 | 49.42%     | ok               |
|          35 | -13.12%  | 33.51%             | -23.84% |    -0.31 |       72 | 39.43%     | ok               |

## EFA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -6.35%   | 25.00%             | -10.10% |    -0.18 |       64 | 48.75%     | ok               |
|          20 | -13.36%  | 25.00%             | -13.07% |    -0.52 |       69 | 45.59%     | ok               |
|          25 | -14.44%  | 25.00%             | -14.78% |    -0.6  |       70 | 41.76%     | ok               |
|          30 | -14.01%  | 25.00%             | -13.66% |    -0.6  |       66 | 38.10%     | ok               |
|          50 | -12.73%  | 25.00%             | -17.60% |    -0.63 |       56 | 29.95%     | ok               |

## EOG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | -18.55%  | 13.98%             | -35.34% |    -0.38 |       50 | 30.62%     | ok               |
|          40 | -21.60%  | 13.98%             | -37.39% |    -0.46 |       62 | 34.11%     | ok               |
|          50 | -24.13%  | 13.98%             | -35.63% |    -0.57 |       50 | 28.12%     | ok               |
|          35 | -27.15%  | 13.98%             | -39.96% |    -0.59 |       75 | 38.60%     | ok               |
|          30 | -34.03%  | 13.98%             | -47.76% |    -0.76 |       76 | 43.26%     | ok               |

## ETC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 12.53%   | -70.90%            | -43.95% |     0.34 |       50 | 34.67%     | ok               |
|          30 | 6.42%    | -70.90%            | -46.79% |     0.26 |       58 | 38.12%     | ok               |
|          50 | -2.65%   | -70.90%            | -30.03% |     0.09 |       32 | 19.16%     | ok               |
|          40 | -6.33%   | -70.90%            | -41.85% |     0.06 |       54 | 28.54%     | ok               |
|          45 | -7.78%   | -70.90%            | -35.44% |     0.02 |       38 | 22.80%     | ok               |

## ETH-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 125.39%  | -40.84%            | -30.11% |     1.17 |       61 | 49.62%     | ok               |
|          40 | 76.80%   | -40.84%            | -33.11% |     0.92 |       62 | 41.57%     | ok               |
|          30 | 86.91%   | -40.84%            | -32.89% |     0.92 |       67 | 57.66%     | ok               |
|          50 | 55.94%   | -40.84%            | -33.16% |     0.81 |       66 | 30.27%     | ok               |
|          25 | 67.12%   | -40.84%            | -40.90% |     0.78 |       65 | 61.69%     | ok               |

## EWJ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -24.96%  | 26.23%             | -30.92% |    -0.75 |       60 | 41.26%     | ok               |
|          15 | -28.61%  | 26.23%             | -32.09% |    -0.84 |       73 | 44.59%     | ok               |
|          25 | -29.39%  | 26.23%             | -30.77% |    -0.94 |       64 | 39.93%     | ok               |
|          30 | -29.99%  | 26.23%             | -30.33% |    -1.03 |       70 | 38.44%     | ok               |
|          45 | -30.49%  | 26.23%             | -30.33% |    -1.2  |       66 | 29.12%     | ok               |

## FCX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 12.80%   | 7.97%              | -29.52% |     0.32 |       54 | 35.94%     | ok               |
|          50 | 5.62%    | 7.97%              | -26.57% |     0.23 |       58 | 31.95%     | ok               |
|          40 | -2.01%   | 7.97%              | -40.26% |     0.13 |       66 | 40.43%     | ok               |
|          30 | -21.81%  | 7.97%              | -46.21% |    -0.14 |       69 | 47.92%     | ok               |
|          35 | -25.75%  | 7.97%              | -49.52% |    -0.22 |       71 | 45.59%     | ok               |

## FET-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 53.27%   | -86.06%            | -59.58% |     0.63 |       71 | 61.49%     | ok               |
|          20 | -20.96%  | -86.06%            | -66.17% |     0.11 |       86 | 56.70%     | ok               |
|          25 | -21.32%  | -86.06%            | -65.31% |     0.1  |       83 | 50.96%     | ok               |
|          30 | -38.39%  | -86.06%            | -66.52% |    -0.14 |       81 | 46.36%     | ok               |
|          45 | -39.38%  | -86.06%            | -51.19% |    -0.41 |       54 | 23.56%     | ok               |

## FIL-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 10.37%   | -81.48%            | -58.54% |     0.33 |       61 | 39.27%     | ok               |
|          25 | -10.25%  | -81.48%            | -70.65% |     0.15 |       74 | 43.49%     | ok               |
|          15 | -16.97%  | -81.48%            | -72.83% |     0.11 |       87 | 53.26%     | ok               |
|          40 | -12.80%  | -81.48%            | -57.60% |     0.06 |       48 | 31.03%     | ok               |
|          35 | -18.83%  | -81.48%            | -64.40% |    -0.01 |       60 | 34.48%     | ok               |

## FXI Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 3.65%    | 16.72%             | -21.68% |     0.17 |       51 | 36.94%     | ok               |
|          25 | 1.88%    | 16.72%             | -22.57% |     0.13 |       50 | 33.61%     | ok               |
|          20 | 0.39%    | 16.72%             | -24.53% |     0.1  |       48 | 34.94%     | ok               |
|          30 | -0.35%   | 16.72%             | -23.91% |     0.08 |       48 | 32.28%     | ok               |
|          35 | -4.65%   | 16.72%             | -27.53% |    -0.04 |       50 | 29.45%     | ok               |

## GDX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -9.91%   | 110.95%            | -31.75% |     0.01 |       84 | 51.41%     | ok               |
|          40 | -8.16%   | 110.95%            | -34.42% |    -0.01 |       66 | 38.77%     | ok               |
|          30 | -9.93%   | 110.95%            | -34.29% |    -0.01 |       68 | 44.76%     | ok               |
|          35 | -13.47%  | 110.95%            | -38.67% |    -0.09 |       74 | 41.43%     | ok               |
|          25 | -20.00%  | 110.95%            | -43.53% |    -0.18 |       74 | 46.76%     | ok               |

## GDXJ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -24.44%  | 102.73%            | -33.02% |    -0.17 |       74 | 51.91%     | ok               |
|          35 | -32.16%  | 102.73%            | -39.40% |    -0.37 |       72 | 41.76%     | ok               |
|          30 | -34.04%  | 102.73%            | -37.37% |    -0.39 |       72 | 44.43%     | ok               |
|          40 | -34.75%  | 102.73%            | -47.30% |    -0.46 |       66 | 39.27%     | ok               |
|          25 | -39.22%  | 102.73%            | -42.08% |    -0.47 |       77 | 47.75%     | ok               |

## GE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 1.03%    | 106.83%            | -21.25% |     0.12 |       62 | 34.61%     | ok               |
|          45 | -11.50%  | 106.83%            | -21.88% |    -0.14 |       76 | 37.77%     | ok               |
|          20 | -18.76%  | 106.83%            | -31.72% |    -0.24 |       80 | 55.07%     | ok               |
|          25 | -19.22%  | 106.83%            | -33.61% |    -0.25 |       81 | 52.58%     | ok               |
|          30 | -20.17%  | 106.83%            | -33.43% |    -0.28 |       87 | 50.58%     | ok               |

## GLD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 14.07%   | 51.96%             | -14.52% |     0.4  |       50 | 48.59%     | ok               |
|          20 | 12.52%   | 51.96%             | -16.43% |     0.37 |       51 | 50.25%     | ok               |
|          30 | 5.23%    | 51.96%             | -19.10% |     0.21 |       54 | 47.09%     | ok               |
|          15 | 2.91%    | 51.96%             | -20.37% |     0.16 |       55 | 53.58%     | ok               |
|          35 | 2.67%    | 51.96%             | -20.44% |     0.15 |       54 | 44.43%     | ok               |

## GOOGL Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 69.68%   | 55.17%             | -17.38% |     1.09 |       59 | 44.43%     | ok               |
|          25 | 70.83%   | 55.17%             | -14.60% |     1.07 |       61 | 50.75%     | ok               |
|          45 | 59.52%   | 55.17%             | -11.66% |     1.06 |       50 | 37.10%     | ok               |
|          30 | 65.58%   | 55.17%             | -15.14% |     1.03 |       57 | 47.92%     | ok               |
|          15 | 70.85%   | 55.17%             | -15.62% |     1.02 |       68 | 57.90%     | ok               |

## GRT-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 115.84%  | -81.76%            | -35.73% |     0.96 |       66 | 60.92%     | ok               |
|          35 | 77.71%   | -81.76%            | -28.74% |     0.84 |       62 | 39.08%     | ok               |
|          25 | 78.69%   | -81.76%            | -35.82% |     0.8  |       74 | 50.00%     | ok               |
|          30 | 74.68%   | -81.76%            | -35.55% |     0.8  |       69 | 44.83%     | ok               |
|          45 | 63.85%   | -81.76%            | -36.59% |     0.79 |       50 | 26.05%     | ok               |

## GS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 24.04%   | 62.92%             | -20.56% |     0.52 |       68 | 55.91%     | ok               |
|          20 | 8.76%    | 62.92%             | -23.19% |     0.27 |       66 | 52.58%     | ok               |
|          40 | 5.62%    | 62.92%             | -16.16% |     0.22 |       66 | 41.43%     | ok               |
|          25 | 0.58%    | 62.92%             | -23.32% |     0.12 |       68 | 50.58%     | ok               |
|          35 | -0.76%   | 62.92%             | -19.95% |     0.08 |       70 | 45.26%     | ok               |

## HBAR-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -28.89%  | -51.16%            | -58.64% |    -0.26 |       56 | 57.73%     | ok               |
|          45 | -26.35%  | -51.16%            | -49.09% |    -0.37 |       30 | 27.13%     | ok               |
|          40 | -27.95%  | -51.16%            | -51.16% |    -0.4  |       34 | 32.49%     | ok               |
|          35 | -31.95%  | -51.16%            | -56.01% |    -0.48 |       32 | 37.22%     | ok               |
|          20 | -38.70%  | -51.16%            | -63.19% |    -0.49 |       63 | 52.68%     | ok               |

## HD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 12.95%   | -3.34%             | -16.67% |     0.38 |       63 | 47.59%     | ok               |
|          30 | 11.55%   | -3.34%             | -17.15% |     0.35 |       63 | 45.76%     | ok               |
|          40 | 9.59%    | -3.34%             | -14.18% |     0.33 |       72 | 35.44%     | ok               |
|          35 | 6.93%    | -3.34%             | -15.91% |     0.25 |       70 | 40.93%     | ok               |
|          15 | 6.14%    | -3.34%             | -20.40% |     0.23 |      100 | 57.07%     | ok               |

## HON Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -9.72%   | 7.77%              | -20.43% |    -0.24 |       60 | 29.28%     | ok               |
|          45 | -13.71%  | 7.77%              | -22.88% |    -0.34 |       62 | 34.61%     | ok               |
|          35 | -26.61%  | 7.77%              | -31.30% |    -0.71 |       85 | 46.26%     | ok               |
|          30 | -28.22%  | 7.77%              | -33.50% |    -0.72 |       85 | 51.25%     | ok               |
|          40 | -26.42%  | 7.77%              | -31.84% |    -0.73 |       72 | 38.94%     | ok               |

## HYG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -4.84%   | -2.48%             | -7.93%  |    -0.55 |       72 | 34.28%     | ok               |
|          30 | -6.73%   | -2.48%             | -10.11% |    -0.75 |       89 | 39.43%     | ok               |
|          25 | -7.11%   | -2.48%             | -10.77% |    -0.77 |       89 | 42.60%     | ok               |
|          35 | -6.69%   | -2.48%             | -9.34%  |    -0.77 |       81 | 36.11%     | ok               |
|          45 | -6.60%   | -2.48%             | -9.07%  |    -0.8  |       72 | 30.62%     | ok               |

## IBIT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 136.19%  | -27.52%            | -19.20% |     1.36 |       48 | 44.61%     | ok               |
|          45 | 92.71%   | -27.52%            | -17.37% |     1.21 |       36 | 27.60%     | ok               |
|          50 | 83.47%   | -27.52%            | -17.37% |     1.16 |       34 | 25.52%     | ok               |
|          30 | 93.42%   | -27.52%            | -18.95% |     1.13 |       46 | 37.43%     | ok               |
|          40 | 80.10%   | -27.52%            | -22.57% |     1.08 |       42 | 30.81%     | ok               |

## IBM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -19.44%  | 45.64%             | -51.25% |    -0.13 |       91 | 62.23%     | ok               |
|          35 | -21.82%  | 45.64%             | -47.14% |    -0.22 |       73 | 46.42%     | ok               |
|          30 | -25.72%  | 45.64%             | -51.45% |    -0.29 |       77 | 50.08%     | ok               |
|          20 | -31.41%  | 45.64%             | -55.94% |    -0.37 |       79 | 55.07%     | ok               |
|          50 | -29.24%  | 45.64%             | -45.97% |    -0.42 |       48 | 34.11%     | ok               |

## ICP-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 4.20%    | -65.68%            | -46.43% |     0.3  |       74 | 39.46%     | ok               |
|          35 | -4.18%   | -65.68%            | -52.30% |     0.18 |       66 | 34.10%     | ok               |
|          40 | -5.54%   | -65.68%            | -46.01% |     0.16 |       62 | 30.08%     | ok               |
|          20 | -35.77%  | -65.68%            | -69.43% |    -0.04 |       85 | 47.70%     | ok               |
|          15 | -38.84%  | -65.68%            | -65.79% |    -0.05 |       85 | 51.15%     | ok               |

## IEF Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -6.64%   | -4.41%             | -9.87%  |    -0.76 |       74 | 43.59%     | ok               |
|          15 | -7.92%   | -4.41%             | -10.72% |    -0.89 |       74 | 45.42%     | ok               |
|          40 | -8.12%   | -4.41%             | -10.02% |    -1.17 |       66 | 27.45%     | ok               |
|          45 | -8.44%   | -4.41%             | -10.11% |    -1.26 |       64 | 24.96%     | ok               |
|          25 | -10.84%  | -4.41%             | -12.13% |    -1.34 |       78 | 40.43%     | ok               |

## IEMG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -5.42%   | 29.54%             | -24.39% |    -0.07 |       63 | 44.09%     | ok               |
|          20 | -7.02%   | 29.54%             | -25.30% |    -0.12 |       61 | 45.76%     | ok               |
|          30 | -8.28%   | 29.54%             | -25.12% |    -0.16 |       64 | 41.93%     | ok               |
|          35 | -9.93%   | 29.54%             | -23.57% |    -0.22 |       69 | 40.27%     | ok               |
|          40 | -12.25%  | 29.54%             | -20.21% |    -0.32 |       70 | 37.77%     | ok               |

## INJ-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 35.82%   | -50.77%            | -44.07% |     0.54 |       50 | 35.63%     | ok               |
|          40 | 32.37%   | -50.77%            | -35.85% |     0.52 |       42 | 32.57%     | ok               |
|          45 | 13.00%   | -50.77%            | -38.36% |     0.35 |       50 | 26.82%     | ok               |
|          25 | 4.45%    | -50.77%            | -56.17% |     0.3  |       55 | 41.57%     | ok               |
|          15 | -0.50%   | -50.77%            | -64.35% |     0.27 |       64 | 46.17%     | ok               |

## INTC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 108.30%  | 70.38%             | -49.32% |     0.88 |       60 | 35.94%     | ok               |
|          50 | 101.83%  | 70.38%             | -48.35% |     0.86 |       64 | 32.11%     | ok               |
|          40 | 55.89%   | 70.38%             | -55.86% |     0.62 |       72 | 40.43%     | ok               |
|          20 | 43.62%   | 70.38%             | -52.47% |     0.55 |       84 | 57.57%     | ok               |
|          25 | 40.79%   | 70.38%             | -56.41% |     0.53 |       83 | 53.24%     | ok               |

## INTU Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 7.57%    | -58.47%            | -31.83% |     0.25 |       67 | 27.29%     | ok               |
|          45 | 1.64%    | -58.47%            | -34.14% |     0.15 |       65 | 31.28%     | ok               |
|          35 | 0.38%    | -58.47%            | -40.81% |     0.13 |       71 | 40.27%     | ok               |
|          40 | -4.37%   | -58.47%            | -37.81% |     0.04 |       73 | 35.77%     | ok               |
|          25 | -6.76%   | -58.47%            | -34.08% |     0.04 |       72 | 49.25%     | ok               |

## ITA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 3.43%    | 59.83%             | -21.48% |     0.18 |       62 | 33.94%     | ok               |
|          30 | 0.35%    | 59.83%             | -22.46% |     0.09 |       70 | 46.59%     | ok               |
|          15 | -2.92%   | 59.83%             | -28.53% |     0.02 |       78 | 58.90%     | ok               |
|          40 | -3.09%   | 59.83%             | -21.81% |    -0.03 |       66 | 38.77%     | ok               |
|          35 | -5.88%   | 59.83%             | -23.35% |    -0.1  |       68 | 42.43%     | ok               |

## IWM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd    |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:-------|---------:|---------:|:-----------|:-----------------|
|          25 | 15.65%   | 22.80%             | -8.02% |     0.59 |       56 | 36.27%     | ok               |
|          30 | 10.94%   | 22.80%             | -8.62% |     0.44 |       56 | 34.28%     | ok               |
|          40 | 9.21%    | 22.80%             | -8.58% |     0.42 |       44 | 29.12%     | ok               |
|          20 | 10.54%   | 22.80%             | -9.67% |     0.42 |       66 | 37.44%     | ok               |
|          35 | 8.87%    | 22.80%             | -8.62% |     0.38 |       52 | 31.78%     | ok               |

## JNJ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 14.56%   | 77.66%             | -10.97% |     0.59 |       40 | 35.27%     | ok               |
|          15 | 13.08%   | 77.66%             | -18.02% |     0.46 |       62 | 54.74%     | ok               |
|          30 | 8.54%    | 77.66%             | -17.51% |     0.34 |       64 | 47.75%     | ok               |
|          20 | 7.86%    | 77.66%             | -17.61% |     0.32 |       68 | 51.25%     | ok               |
|          40 | 5.17%    | 77.66%             | -14.77% |     0.24 |       58 | 43.09%     | ok               |

## JPM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -2.73%   | 48.79%             | -15.90% |    -0.04 |       52 | 31.28%     | ok               |
|          45 | -12.76%  | 48.79%             | -21.91% |    -0.37 |       56 | 33.94%     | ok               |
|          20 | -29.42%  | 48.79%             | -35.58% |    -0.71 |       90 | 49.58%     | ok               |
|          40 | -24.04%  | 48.79%             | -28.47% |    -0.75 |       70 | 36.77%     | ok               |
|          35 | -27.88%  | 48.79%             | -30.79% |    -0.88 |       82 | 40.77%     | ok               |

## KO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 24.52%   | 48.93%             | -8.64%  |     0.83 |       54 | 40.27%     | ok               |
|          40 | 19.78%   | 48.93%             | -9.28%  |     0.73 |       58 | 35.77%     | ok               |
|          35 | 20.29%   | 48.93%             | -8.73%  |     0.72 |       58 | 38.77%     | ok               |
|          25 | 18.45%   | 48.93%             | -10.61% |     0.65 |       60 | 42.93%     | ok               |
|          50 | 7.54%    | 48.93%             | -16.13% |     0.34 |       44 | 30.12%     | ok               |

## LDO-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 229.02%  | -71.84%            | -43.31% |     1.23 |       76 | 62.45%     | ok               |
|          20 | 141.45%  | -71.84%            | -45.41% |     1    |       79 | 57.09%     | ok               |
|          25 | 122.17%  | -71.84%            | -49.38% |     0.94 |       78 | 54.21%     | ok               |
|          30 | 81.96%   | -71.84%            | -51.13% |     0.79 |       70 | 49.23%     | ok               |
|          50 | 32.94%   | -71.84%            | -39.71% |     0.56 |       54 | 20.11%     | ok               |

## LIN Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -2.31%   | 18.66%             | -23.00% |    -0.01 |       64 | 47.92%     | ok               |
|          25 | -2.23%   | 18.66%             | -22.01% |    -0.01 |       71 | 44.93%     | ok               |
|          45 | -4.57%   | 18.66%             | -17.04% |    -0.13 |       46 | 25.29%     | ok               |
|          30 | -5.95%   | 18.66%             | -20.61% |    -0.14 |       72 | 41.93%     | ok               |
|          15 | -6.95%   | 18.66%             | -23.68% |    -0.16 |       72 | 51.08%     | ok               |

## LINK-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 39.16%   | -42.11%            | -34.16% |     0.6  |       52 | 31.23%     | ok               |
|          40 | 37.85%   | -42.11%            | -36.88% |     0.58 |       52 | 34.29%     | ok               |
|          35 | 37.94%   | -42.11%            | -35.24% |     0.58 |       62 | 39.27%     | ok               |
|          50 | 32.80%   | -42.11%            | -28.65% |     0.55 |       48 | 25.29%     | ok               |
|          30 | 26.86%   | -42.11%            | -35.01% |     0.48 |       72 | 43.87%     | ok               |

## LLY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -4.93%   | 51.24%             | -38.23% |     0.02 |       52 | 33.78%     | ok               |
|          15 | -17.74%  | 51.24%             | -48.12% |    -0.14 |       70 | 59.40%     | ok               |
|          45 | -19.68%  | 51.24%             | -42.99% |    -0.27 |       62 | 37.77%     | ok               |
|          20 | -33.69%  | 51.24%             | -52.31% |    -0.48 |       79 | 53.91%     | ok               |
|          40 | -30.65%  | 51.24%             | -46.54% |    -0.49 |       72 | 40.93%     | ok               |

## LRCX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -15.70%  | 82.62%             | -56.69% |     0.09 |       82 | 54.08%     | ok               |
|          35 | -17.80%  | 82.62%             | -51.25% |     0.02 |       80 | 44.76%     | ok               |
|          20 | -22.22%  | 82.62%             | -56.46% |     0    |       85 | 50.08%     | ok               |
|          30 | -23.19%  | 82.62%             | -54.32% |    -0.04 |       84 | 45.42%     | ok               |
|          25 | -30.86%  | 82.62%             | -56.42% |    -0.11 |       84 | 47.92%     | ok               |

## LTC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 50.28%   | -59.56%            | -29.62% |     0.69 |       65 | 51.34%     | ok               |
|          25 | 48.60%   | -59.56%            | -32.65% |     0.67 |       63 | 53.83%     | ok               |
|          35 | 38.64%   | -59.56%            | -33.55% |     0.61 |       64 | 45.21%     | ok               |
|          15 | 27.32%   | -59.56%            | -46.92% |     0.49 |       77 | 63.22%     | ok               |
|          20 | 21.82%   | -59.56%            | -45.05% |     0.44 |       62 | 57.28%     | ok               |

## MCD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 5.71%    | 10.64%             | -22.20% |     0.25 |       77 | 41.93%     | ok               |
|          50 | 4.68%    | 10.64%             | -10.05% |     0.25 |       52 | 25.79%     | ok               |
|          35 | 4.84%    | 10.64%             | -17.53% |     0.23 |       69 | 38.60%     | ok               |
|          25 | 1.63%    | 10.64%             | -23.93% |     0.12 |       77 | 44.93%     | ok               |
|          20 | -2.51%   | 10.64%             | -25.56% |    -0.02 |       79 | 48.09%     | ok               |

## META Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | -15.30%  | 27.75%             | -37.10% |    -0.18 |       62 | 37.10%     | ok               |
|          50 | -15.18%  | 27.75%             | -38.90% |    -0.19 |       62 | 32.95%     | ok               |
|          40 | -19.69%  | 27.75%             | -40.49% |    -0.25 |       64 | 40.27%     | ok               |
|          35 | -31.12%  | 27.75%             | -40.80% |    -0.49 |       77 | 45.76%     | ok               |
|          30 | -37.85%  | 27.75%             | -44.69% |    -0.62 |       72 | 48.42%     | ok               |

## MPC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 20.28%   | 124.38%            | -18.24% |     0.45 |       52 | 41.43%     | ok               |
|          40 | 18.30%   | 124.38%            | -20.11% |     0.41 |       62 | 48.09%     | ok               |
|          35 | 17.46%   | 124.38%            | -30.41% |     0.39 |       68 | 50.75%     | ok               |
|          45 | 16.22%   | 124.38%            | -19.46% |     0.38 |       58 | 45.42%     | ok               |
|          30 | 11.57%   | 124.38%            | -33.74% |     0.31 |       70 | 53.41%     | ok               |

## MRK Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -12.52%  | 15.24%             | -26.76% |    -0.15 |       80 | 52.41%     | ok               |
|          25 | -15.04%  | 15.24%             | -31.07% |    -0.22 |       70 | 45.26%     | ok               |
|          20 | -19.21%  | 15.24%             | -29.34% |    -0.32 |       75 | 48.59%     | ok               |
|          50 | -16.04%  | 15.24%             | -23.01% |    -0.34 |       58 | 29.62%     | ok               |
|          45 | -18.12%  | 15.24%             | -25.38% |    -0.37 |       59 | 32.95%     | ok               |

## MS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -1.79%   | 59.95%             | -21.03% |     0.04 |       66 | 38.60%     | ok               |
|          15 | -4.05%   | 59.95%             | -22.02% |     0.01 |       74 | 56.57%     | ok               |
|          20 | -6.19%   | 59.95%             | -25.68% |    -0.05 |       73 | 52.41%     | ok               |
|          30 | -8.65%   | 59.95%             | -27.79% |    -0.12 |       73 | 47.59%     | ok               |
|          25 | -10.09%  | 59.95%             | -28.36% |    -0.16 |       71 | 49.75%     | ok               |

## MSFT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | -15.85%  | 0.11%              | -21.96% |    -0.38 |       66 | 34.78%     | ok               |
|          35 | -20.73%  | 0.11%              | -31.31% |    -0.44 |       73 | 43.93%     | ok               |
|          40 | -22.01%  | 0.11%              | -32.13% |    -0.5  |       69 | 38.27%     | ok               |
|          30 | -24.13%  | 0.11%              | -35.32% |    -0.51 |       81 | 48.75%     | ok               |
|          50 | -20.93%  | 0.11%              | -24.63% |    -0.56 |       60 | 30.12%     | ok               |

## MU Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 93.89%   | 470.30%            | -61.48% |     0.8  |       60 | 46.42%     | ok               |
|          45 | 82.47%   | 470.30%            | -62.63% |     0.76 |       62 | 43.59%     | ok               |
|          15 | 72.09%   | 470.30%            | -61.96% |     0.68 |       58 | 58.74%     | ok               |
|          50 | 61.93%   | 470.30%            | -58.36% |     0.66 |       70 | 39.77%     | ok               |
|          30 | 63.06%   | 470.30%            | -64.76% |     0.65 |       53 | 50.75%     | ok               |

## NEAR-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 173.65%  | 34.16%             | -40.07% |     1.22 |       32 | 22.61%     | ok               |
|          40 | 187.95%  | 34.16%             | -43.54% |     1.2  |       44 | 32.95%     | ok               |
|          45 | 149.89%  | 34.16%             | -48.45% |     1.08 |       46 | 28.74%     | ok               |
|          30 | 115.16%  | 34.16%             | -46.60% |     0.91 |       69 | 44.44%     | ok               |
|          35 | 104.49%  | 34.16%             | -52.15% |     0.89 |       64 | 37.36%     | ok               |

## NEM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -23.13%  | 136.82%            | -38.32% |    -0.16 |       69 | 57.74%     | ok               |
|          20 | -23.31%  | 136.82%            | -34.96% |    -0.18 |       75 | 52.75%     | ok               |
|          50 | -25.62%  | 136.82%            | -35.31% |    -0.31 |       50 | 36.77%     | ok               |
|          25 | -35.02%  | 136.82%            | -40.68% |    -0.42 |       72 | 50.42%     | ok               |
|          30 | -36.87%  | 136.82%            | -41.53% |    -0.47 |       74 | 48.42%     | ok               |

## NFLX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 18.75%   | -11.66%            | -16.28% |     0.54 |       40 | 27.95%     | ok               |
|          40 | 19.48%   | -11.66%            | -20.78% |     0.52 |       52 | 36.27%     | ok               |
|          35 | 16.50%   | -11.66%            | -18.30% |     0.44 |       80 | 41.26%     | ok               |
|          15 | 10.86%   | -11.66%            | -26.59% |     0.3  |       80 | 62.23%     | ok               |
|          45 | 6.50%    | -11.66%            | -18.06% |     0.24 |       56 | 31.95%     | ok               |

## NKE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -27.22%  | -52.29%            | -31.66% |    -0.53 |       65 | 30.45%     | ok               |
|          35 | -35.35%  | -52.29%            | -42.08% |    -0.67 |       71 | 37.10%     | ok               |
|          25 | -45.09%  | -52.29%            | -51.50% |    -0.74 |       85 | 50.92%     | ok               |
|          20 | -47.97%  | -52.29%            | -51.16% |    -0.8  |       92 | 54.08%     | ok               |
|          30 | -48.74%  | -52.29%            | -53.36% |    -0.87 |       87 | 45.26%     | ok               |

## NOW Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 1.14%    | -44.49%            | -49.77% |     0.23 |       76 | 57.07%     | ok               |
|          30 | -2.86%   | -44.49%            | -42.66% |     0.18 |       77 | 50.92%     | ok               |
|          15 | -5.30%   | -44.49%            | -52.56% |     0.16 |       82 | 60.57%     | ok               |
|          25 | -7.43%   | -44.49%            | -47.93% |     0.13 |       69 | 54.41%     | ok               |
|          35 | -13.17%  | -44.49%            | -48.24% |     0.04 |       78 | 45.92%     | ok               |

## NVDA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -8.43%   | 18.73%             | -38.53% |     0.11 |       72 | 51.87%     | ok               |
|          15 | -17.00%  | 18.73%             | -47.95% |     0.01 |       79 | 55.97%     | ok               |
|          25 | -16.71%  | 18.73%             | -44.52% |    -0    |       79 | 48.66%     | ok               |
|          30 | -16.44%  | 18.73%             | -43.72% |    -0.01 |       80 | 45.81%     | ok               |
|          35 | -27.89%  | 18.73%             | -51.29% |    -0.19 |       88 | 43.14%     | ok               |

## OP-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 66.48%   | -87.54%            | -30.63% |     0.93 |       40 | 13.22%     | ok               |
|          45 | 77.50%   | -87.54%            | -28.24% |     0.91 |       42 | 18.97%     | ok               |
|          40 | 52.88%   | -87.54%            | -43.68% |     0.69 |       46 | 26.82%     | ok               |
|          35 | 11.91%   | -87.54%            | -56.85% |     0.34 |       56 | 31.99%     | ok               |
|          30 | 9.81%    | -87.54%            | -56.46% |     0.33 |       68 | 37.16%     | ok               |

## ORCL Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 144.88%  | -31.62%            | -39.54% |     1.04 |       69 | 58.24%     | ok               |
|          45 | 94.80%   | -31.62%            | -32.35% |     0.91 |       56 | 36.44%     | ok               |
|          25 | 96.88%   | -31.62%            | -33.21% |     0.85 |       61 | 50.75%     | ok               |
|          20 | 91.39%   | -31.62%            | -34.70% |     0.82 |       70 | 53.91%     | ok               |
|          35 | 84.54%   | -31.62%            | -31.95% |     0.81 |       64 | 45.09%     | ok               |

## OXY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 7.05%    | -12.17%            | -28.48% |     0.24 |       65 | 44.43%     | ok               |
|          35 | 3.49%    | -12.17%            | -26.37% |     0.18 |       70 | 39.60%     | ok               |
|          50 | -1.83%   | -12.17%            | -26.34% |     0.07 |       50 | 28.79%     | ok               |
|          40 | -4.82%   | -12.17%            | -28.30% |     0.02 |       58 | 36.11%     | ok               |
|          25 | -7.87%   | -12.17%            | -38.51% |    -0    |       75 | 47.92%     | ok               |

## PEP Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 19.69%   | -16.14%            | -11.91% |     0.75 |       42 | 28.79%     | ok               |
|          45 | 8.02%    | -16.14%            | -14.50% |     0.34 |       50 | 32.11%     | ok               |
|          30 | 0.59%    | -16.14%            | -21.35% |     0.09 |       74 | 46.26%     | ok               |
|          35 | -0.67%   | -16.14%            | -21.42% |     0.05 |       73 | 40.60%     | ok               |
|          40 | -1.62%   | -16.14%            | -18.04% |    -0    |       66 | 36.11%     | ok               |

## PEPE-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -35.17%  | -61.55%            | -65.53% |     0.03 |       79 | 63.03%     | ok               |
|          20 | -37.40%  | -61.55%            | -65.60% |    -0.05 |       89 | 58.05%     | ok               |
|          30 | -41.20%  | -61.55%            | -67.56% |    -0.17 |       76 | 47.51%     | ok               |
|          25 | -51.92%  | -61.55%            | -70.97% |    -0.32 |       88 | 52.30%     | ok               |
|          35 | -46.52%  | -61.55%            | -68.08% |    -0.32 |       68 | 43.68%     | ok               |

## PFE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -14.86%  | -2.17%             | -28.40% |    -0.48 |       42 | 19.30%     | ok               |
|          45 | -20.15%  | -2.17%             | -29.35% |    -0.62 |       54 | 22.80%     | ok               |
|          40 | -24.86%  | -2.17%             | -34.70% |    -0.76 |       80 | 28.29%     | ok               |
|          35 | -33.23%  | -2.17%             | -41.56% |    -1.03 |       90 | 35.27%     | ok               |
|          30 | -39.82%  | -2.17%             | -47.31% |    -1.24 |       85 | 38.10%     | ok               |

## PG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -2.12%   | 5.35%              | -19.77% |    -0.02 |       50 | 32.45%     | ok               |
|          35 | -5.46%   | 5.35%              | -18.66% |    -0.14 |       58 | 35.94%     | ok               |
|          45 | -10.42%  | 5.35%              | -21.69% |    -0.36 |       50 | 30.12%     | ok               |
|          30 | -12.35%  | 5.35%              | -23.38% |    -0.38 |       59 | 38.94%     | ok               |
|          25 | -13.85%  | 5.35%              | -24.70% |    -0.43 |       69 | 40.27%     | ok               |

## PM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | -7.52%   | 79.66%             | -35.28% |    -0.09 |       84 | 44.09%     | ok               |
|          20 | -9.69%   | 79.66%             | -36.74% |    -0.12 |       81 | 52.58%     | ok               |
|          30 | -10.42%  | 79.66%             | -38.30% |    -0.15 |       79 | 47.59%     | ok               |
|          50 | -9.34%   | 79.66%             | -36.94% |    -0.17 |       66 | 35.11%     | ok               |
|          45 | -11.79%  | 79.66%             | -39.97% |    -0.23 |       70 | 37.60%     | ok               |

## POL-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 36.90%   | -65.42%            | -48.58% |     0.55 |       85 | 59.77%     | ok               |
|          25 | 33.31%   | -65.42%            | -46.25% |     0.53 |       79 | 55.56%     | ok               |
|          15 | 31.13%   | -65.42%            | -48.61% |     0.51 |       90 | 64.75%     | ok               |
|          30 | 16.09%   | -65.42%            | -46.25% |     0.38 |       85 | 50.00%     | ok               |
|          40 | 11.63%   | -65.42%            | -36.40% |     0.33 |       60 | 33.52%     | ok               |

## QCOM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -20.59%  | -22.74%            | -48.54% |    -0.09 |       71 | 41.93%     | ok               |
|          20 | -26.43%  | -22.74%            | -48.40% |    -0.18 |       67 | 45.26%     | ok               |
|          35 | -27.29%  | -22.74%            | -44.11% |    -0.23 |       79 | 37.60%     | ok               |
|          15 | -35.32%  | -22.74%            | -52.43% |    -0.31 |       69 | 47.92%     | ok               |
|          30 | -35.78%  | -22.74%            | -50.90% |    -0.37 |       77 | 40.10%     | ok               |

## QQQ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -3.94%   | 31.85%             | -17.16% |     0.01 |       75 | 51.91%     | ok               |
|          25 | -4.80%   | 31.85%             | -14.05% |    -0.03 |       67 | 44.59%     | ok               |
|          30 | -5.90%   | 31.85%             | -15.84% |    -0.06 |       70 | 41.93%     | ok               |
|          20 | -7.28%   | 31.85%             | -14.88% |    -0.08 |       79 | 47.75%     | ok               |
|          35 | -18.03%  | 31.85%             | -18.29% |    -0.43 |       80 | 37.77%     | ok               |

## RENDER-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 35.25%   | -65.46%            | -44.97% |     0.54 |       86 | 62.64%     | ok               |
|          20 | 25.77%   | -65.46%            | -51.80% |     0.48 |       87 | 57.28%     | ok               |
|          25 | -3.14%   | -65.46%            | -51.59% |     0.24 |       85 | 51.53%     | ok               |
|          30 | -45.02%  | -65.46%            | -57.91% |    -0.31 |       88 | 45.98%     | ok               |
|          50 | -26.48%  | -65.46%            | -44.00% |    -0.33 |       56 | 16.67%     | ok               |

## RTX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 27.59%   | 98.94%             | -18.59% |     0.62 |       64 | 56.24%     | ok               |
|          20 | 27.69%   | 98.94%             | -18.66% |     0.62 |       72 | 58.74%     | ok               |
|          15 | 21.72%   | 98.94%             | -19.55% |     0.51 |       65 | 61.73%     | ok               |
|          30 | 19.29%   | 98.94%             | -16.99% |     0.48 |       73 | 53.08%     | ok               |
|          50 | 13.31%   | 98.94%             | -18.42% |     0.43 |       62 | 39.77%     | ok               |

## SBUX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 1.68%    | 44.84%             | -23.55% |     0.14 |       63 | 42.10%     | ok               |
|          40 | 1.97%    | 44.84%             | -25.43% |     0.14 |       56 | 33.11%     | ok               |
|          45 | -0.45%   | 44.84%             | -27.26% |     0.07 |       60 | 28.62%     | ok               |
|          50 | -0.70%   | 44.84%             | -25.13% |     0.06 |       48 | 24.29%     | ok               |
|          20 | -6.91%   | 44.84%             | -30.94% |    -0.02 |       64 | 44.59%     | ok               |

## SCHW Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | -3.65%   | 33.31%             | -16.53% |    -0.04 |       64 | 31.61%     | ok               |
|          50 | -2.97%   | 33.31%             | -13.28% |    -0.05 |       56 | 28.29%     | ok               |
|          20 | -6.50%   | 33.31%             | -29.24% |    -0.06 |       73 | 52.91%     | ok               |
|          25 | -7.12%   | 33.31%             | -28.76% |    -0.07 |       65 | 51.25%     | ok               |
|          15 | -12.90%  | 33.31%             | -31.37% |    -0.21 |       82 | 57.07%     | ok               |

## SHIB-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -2.23%   | -71.11%            | -44.71% |     0.19 |       81 | 66.48%     | ok               |
|          20 | -15.60%  | -71.11%            | -49.90% |     0.02 |       80 | 61.30%     | ok               |
|          35 | -19.88%  | -71.11%            | -43.57% |    -0.1  |       75 | 45.40%     | ok               |
|          40 | -19.97%  | -71.11%            | -41.81% |    -0.13 |       62 | 36.59%     | ok               |
|          50 | -15.56%  | -71.11%            | -32.18% |    -0.14 |       52 | 20.11%     | ok               |

## SHY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd    |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:-------|---------:|---------:|:-----------|:-----------------|
|          30 | -1.90%   | -0.91%             | -3.30% |    -0.63 |       54 | 38.94%     | ok               |
|          40 | -2.13%   | -0.91%             | -3.58% |    -0.73 |       58 | 35.27%     | ok               |
|          35 | -2.43%   | -0.91%             | -3.61% |    -0.82 |       56 | 36.77%     | ok               |
|          45 | -2.20%   | -0.91%             | -3.43% |    -0.83 |       56 | 28.62%     | ok               |
|          50 | -2.20%   | -0.91%             | -3.40% |    -0.88 |       46 | 24.63%     | ok               |

## SKY-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -42.30%  | -40.72%            | -63.51% |    -0.36 |       81 | 58.05%     | ok               |
|          35 | -40.41%  | -40.72%            | -60.82% |    -0.44 |       80 | 39.27%     | ok               |
|          30 | -44.47%  | -40.72%            | -63.49% |    -0.48 |       89 | 47.32%     | ok               |
|          25 | -50.75%  | -40.72%            | -66.79% |    -0.59 |       82 | 50.57%     | ok               |
|          40 | -46.87%  | -40.72%            | -63.91% |    -0.61 |       70 | 35.63%     | ok               |

## SLB Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -10.30%  | -0.60%             | -27.89% |    -0.16 |       48 | 25.46%     | ok               |
|          40 | -16.52%  | -0.60%             | -30.85% |    -0.24 |       54 | 35.11%     | ok               |
|          45 | -16.68%  | -0.60%             | -29.16% |    -0.26 |       60 | 32.45%     | ok               |
|          35 | -34.20%  | -0.60%             | -46.62% |    -0.66 |       72 | 42.93%     | ok               |
|          25 | -36.74%  | -0.60%             | -51.35% |    -0.66 |       86 | 53.08%     | ok               |

## SLV Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 60.40%   | 45.82%             | -28.72% |     0.79 |       54 | 32.95%     | ok               |
|          45 | 57.54%   | 45.82%             | -31.33% |     0.76 |       63 | 34.78%     | ok               |
|          40 | 51.32%   | 45.82%             | -34.28% |     0.7  |       67 | 36.94%     | ok               |
|          20 | 54.25%   | 45.82%             | -37.05% |     0.7  |       70 | 48.09%     | ok               |
|          15 | 51.67%   | 45.82%             | -47.98% |     0.66 |       71 | 52.75%     | ok               |

## SMH Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 56.63%   | 61.04%             | -31.01% |     0.77 |       47 | 45.26%     | ok               |
|          25 | 42.47%   | 61.04%             | -32.92% |     0.65 |       44 | 43.76%     | ok               |
|          30 | 37.90%   | 61.04%             | -33.97% |     0.6  |       50 | 42.26%     | ok               |
|          45 | 25.39%   | 61.04%             | -32.22% |     0.49 |       52 | 34.11%     | ok               |
|          35 | 24.44%   | 61.04%             | -34.34% |     0.46 |       58 | 40.10%     | ok               |

## SNX-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 14.09%   | -79.23%            | -44.08% |     0.36 |       48 | 28.54%     | ok               |
|          40 | 14.08%   | -79.23%            | -29.01% |     0.36 |       44 | 24.33%     | ok               |
|          20 | -0.18%   | -79.23%            | -53.03% |     0.24 |       73 | 44.64%     | ok               |
|          30 | -11.49%  | -79.23%            | -50.74% |     0.07 |       60 | 34.87%     | ok               |
|          15 | -16.06%  | -79.23%            | -54.74% |     0.07 |       76 | 49.43%     | ok               |

## SOL-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 57.44%   | -58.30%            | -40.41% |     0.74 |       54 | 40.42%     | ok               |
|          35 | 29.47%   | -58.30%            | -44.32% |     0.5  |       68 | 46.55%     | ok               |
|          15 | 27.80%   | -58.30%            | -43.72% |     0.49 |       72 | 65.13%     | ok               |
|          45 | 22.97%   | -58.30%            | -47.42% |     0.45 |       52 | 33.91%     | ok               |
|          20 | 19.11%   | -58.30%            | -42.33% |     0.41 |       71 | 59.96%     | ok               |

## SOXX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 37.53%   | 57.68%             | -39.85% |     0.58 |       55 | 43.76%     | ok               |
|          30 | 33.71%   | 57.68%             | -40.34% |     0.54 |       57 | 41.60%     | ok               |
|          35 | 32.40%   | 57.68%             | -38.63% |     0.53 |       57 | 39.27%     | ok               |
|          20 | 27.56%   | 57.68%             | -38.67% |     0.48 |       61 | 44.43%     | ok               |
|          40 | 23.79%   | 57.68%             | -40.71% |     0.45 |       56 | 36.61%     | ok               |

## SPY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -1.73%   | 28.90%             | -14.25% |     0.01 |       64 | 48.59%     | ok               |
|          15 | -4.57%   | 28.90%             | -16.80% |    -0.08 |       71 | 51.75%     | ok               |
|          25 | -7.13%   | 28.90%             | -15.22% |    -0.19 |       62 | 47.59%     | ok               |
|          30 | -11.67%  | 28.90%             | -16.47% |    -0.37 |       65 | 45.09%     | ok               |
|          40 | -11.20%  | 28.90%             | -16.48% |    -0.4  |       70 | 36.27%     | ok               |

## SUSHI-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -53.76%  | -78.87%            | -80.08% |    -0.37 |       87 | 56.90%     | ok               |
|          35 | -44.08%  | -78.87%            | -71.16% |    -0.37 |       77 | 39.08%     | ok               |
|          40 | -43.16%  | -78.87%            | -65.04% |    -0.43 |       72 | 33.33%     | ok               |
|          20 | -60.67%  | -78.87%            | -79.50% |    -0.6  |       88 | 52.11%     | ok               |
|          25 | -59.64%  | -78.87%            | -79.14% |    -0.62 |       82 | 48.85%     | ok               |

## T Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 60.85%   | 21.49%             | -18.13% |     1.02 |       72 | 61.56%     | ok               |
|          25 | 58.98%   | 21.49%             | -17.66% |     1.01 |       72 | 58.90%     | ok               |
|          15 | 61.44%   | 21.49%             | -15.08% |     1    |       77 | 66.22%     | ok               |
|          30 | 50.94%   | 21.49%             | -17.01% |     0.92 |       70 | 56.41%     | ok               |
|          35 | 33.08%   | 21.49%             | -14.49% |     0.69 |       78 | 51.58%     | ok               |

## TGT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 5.67%    | 14.08%             | -29.29% |     0.21 |       84 | 47.25%     | ok               |
|          30 | -0.24%   | 14.08%             | -32.83% |     0.09 |       60 | 39.60%     | ok               |
|          15 | -1.62%   | 14.08%             | -28.67% |     0.09 |       70 | 52.08%     | ok               |
|          25 | -2.21%   | 14.08%             | -34.49% |     0.06 |       68 | 42.60%     | ok               |
|          45 | -2.45%   | 14.08%             | -26.12% |     0.03 |       50 | 31.28%     | ok               |

## TIA-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -21.77%  | -82.82%            | -66.82% |     0.14 |       89 | 60.34%     | ok               |
|          20 | -42.34%  | -82.82%            | -68.67% |    -0.12 |       87 | 54.21%     | ok               |
|          25 | -43.58%  | -82.82%            | -69.36% |    -0.16 |       88 | 48.47%     | ok               |
|          35 | -34.90%  | -82.82%            | -66.58% |    -0.17 |       70 | 36.78%     | ok               |
|          30 | -52.55%  | -82.82%            | -75.44% |    -0.35 |       83 | 43.30%     | ok               |

## TLT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -6.65%   | -14.51%            | -11.85% |    -0.7  |       32 | 17.64%     | ok               |
|          40 | -15.23%  | -14.51%            | -18.39% |    -1.3  |       50 | 26.79%     | ok               |
|          45 | -13.18%  | -14.51%            | -15.29% |    -1.31 |       44 | 21.63%     | ok               |
|          35 | -18.53%  | -14.51%            | -21.31% |    -1.47 |       64 | 31.11%     | ok               |
|          30 | -22.42%  | -14.51%            | -24.39% |    -1.65 |       74 | 36.11%     | ok               |

## TMO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 45.90%   | 27.10%             | -8.17%  |     0.99 |       50 | 35.11%     | ok               |
|          45 | 46.19%   | 27.10%             | -9.69%  |     0.95 |       52 | 39.93%     | ok               |
|          35 | 44.20%   | 27.10%             | -13.84% |     0.84 |       65 | 49.58%     | ok               |
|          40 | 39.90%   | 27.10%             | -11.54% |     0.84 |       57 | 44.43%     | ok               |
|          20 | 46.87%   | 27.10%             | -22.89% |     0.82 |       74 | 61.06%     | ok               |

## TMUS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -6.01%   | -8.09%             | -41.04% |    -0.01 |       70 | 59.57%     | ok               |
|          30 | -5.56%   | -8.09%             | -33.05% |    -0.02 |       74 | 45.92%     | ok               |
|          20 | -10.57%  | -8.09%             | -39.79% |    -0.11 |       74 | 53.74%     | ok               |
|          25 | -11.45%  | -8.09%             | -39.29% |    -0.14 |       77 | 49.25%     | ok               |
|          50 | -9.72%   | -8.09%             | -32.38% |    -0.2  |       56 | 31.61%     | ok               |

## TRX-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 34.87%   | -6.18%             | -19.01% |     0.98 |       54 | 42.15%     | ok               |
|          35 | 34.81%   | -6.18%             | -20.38% |     0.94 |       58 | 49.23%     | ok               |
|          30 | 34.95%   | -6.18%             | -21.91% |     0.94 |       56 | 51.72%     | ok               |
|          20 | 33.86%   | -6.18%             | -24.86% |     0.85 |       56 | 58.24%     | ok               |
|          25 | 29.74%   | -6.18%             | -25.84% |     0.81 |       58 | 54.79%     | ok               |

## TSLA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 14.50%   | 60.06%             | -30.30% |     0.33 |       64 | 28.12%     | ok               |
|          40 | -13.88%  | 60.06%             | -49.91% |     0.02 |       63 | 33.11%     | ok               |
|          45 | -27.58%  | 60.06%             | -51.82% |    -0.19 |       69 | 30.62%     | ok               |
|          35 | -41.11%  | 60.06%             | -58.26% |    -0.38 |       74 | 35.44%     | ok               |
|          30 | -52.11%  | 60.06%             | -57.75% |    -0.57 |       76 | 39.77%     | ok               |

## TXN Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -6.42%   | 36.57%             | -43.75% |     0.02 |       70 | 31.61%     | ok               |
|          35 | -19.56%  | 36.57%             | -41.87% |    -0.18 |       84 | 45.09%     | ok               |
|          20 | -25.29%  | 36.57%             | -36.96% |    -0.22 |       74 | 54.91%     | ok               |
|          15 | -26.99%  | 36.57%             | -37.80% |    -0.24 |       79 | 59.23%     | ok               |
|          40 | -24.48%  | 36.57%             | -44.32% |    -0.28 |       78 | 42.60%     | ok               |

## UNH Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 30.03%   | -34.02%            | -25.54% |     0.52 |       72 | 48.59%     | ok               |
|          35 | 29.15%   | -34.02%            | -25.64% |     0.52 |       67 | 43.59%     | ok               |
|          40 | 25.45%   | -34.02%            | -32.38% |     0.48 |       63 | 39.43%     | ok               |
|          15 | 26.46%   | -34.02%            | -26.07% |     0.47 |       78 | 63.23%     | ok               |
|          50 | 23.95%   | -34.02%            | -35.31% |     0.47 |       52 | 30.12%     | ok               |

## UNI-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 159.04%  | -41.66%            | -22.21% |     1.24 |       54 | 27.59%     | ok               |
|          45 | 123.77%  | -41.66%            | -31.03% |     1.03 |       60 | 35.63%     | ok               |
|          40 | 97.08%   | -41.66%            | -44.12% |     0.89 |       64 | 42.34%     | ok               |
|          35 | 69.49%   | -41.66%            | -48.64% |     0.74 |       62 | 47.13%     | ok               |
|          25 | 24.49%   | -41.66%            | -61.23% |     0.48 |       80 | 55.17%     | ok               |

## UPS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -14.07%  | -19.16%            | -24.11% |    -0.24 |       46 | 25.62%     | ok               |
|          40 | -16.07%  | -19.16%            | -25.98% |    -0.25 |       62 | 35.11%     | ok               |
|          20 | -22.18%  | -19.16%            | -33.47% |    -0.31 |       80 | 52.58%     | ok               |
|          15 | -24.74%  | -19.16%            | -35.66% |    -0.36 |       82 | 56.07%     | ok               |
|          25 | -28.06%  | -19.16%            | -36.37% |    -0.46 |       73 | 49.08%     | ok               |

## USO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 4.10%    | 75.28%             | -32.47% |     0.2  |       48 | 24.29%     | ok               |
|          20 | 2.37%    | 75.28%             | -42.49% |     0.19 |       74 | 38.10%     | ok               |
|          15 | 1.80%    | 75.28%             | -37.69% |     0.18 |       69 | 42.26%     | ok               |
|          50 | -2.94%   | 75.28%             | -28.41% |     0.08 |       48 | 22.30%     | ok               |
|          25 | -7.40%   | 75.28%             | -43.71% |     0.04 |       74 | 35.44%     | ok               |

## VEA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -0.15%   | 32.13%             | -16.42% |     0.05 |       58 | 50.08%     | ok               |
|          20 | -2.49%   | 32.13%             | -16.94% |    -0.04 |       59 | 47.25%     | ok               |
|          25 | -7.30%   | 32.13%             | -17.99% |    -0.25 |       61 | 45.26%     | ok               |
|          30 | -8.42%   | 32.13%             | -18.38% |    -0.31 |       66 | 41.26%     | ok               |
|          35 | -9.06%   | 32.13%             | -17.42% |    -0.35 |       52 | 38.77%     | ok               |

## VIXY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -58.68%  | -52.33%            | -71.11% |    -0.67 |       38 | 9.15%      | ok               |
|          45 | -67.54%  | -52.33%            | -77.30% |    -0.87 |       58 | 14.14%     | ok               |
|          40 | -74.52%  | -52.33%            | -82.18% |    -0.99 |       72 | 18.14%     | ok               |
|          30 | -85.02%  | -52.33%            | -91.74% |    -1.15 |      102 | 32.45%     | ok               |
|          35 | -81.31%  | -52.33%            | -86.25% |    -1.16 |       98 | 24.96%     | ok               |

## VNQ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -14.28%  | 8.43%              | -22.16% |    -0.55 |       72 | 43.43%     | ok               |
|          50 | -12.56%  | 8.43%              | -18.53% |    -0.6  |       42 | 23.46%     | ok               |
|          20 | -15.95%  | 8.43%              | -23.83% |    -0.6  |       72 | 46.76%     | ok               |
|          45 | -13.68%  | 8.43%              | -20.44% |    -0.63 |       54 | 26.29%     | ok               |
|          15 | -16.85%  | 8.43%              | -24.73% |    -0.63 |       67 | 48.09%     | ok               |

## VTI Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -2.46%   | 28.95%             | -13.96% |    -0.02 |       65 | 49.42%     | ok               |
|          15 | -10.03%  | 28.95%             | -15.70% |    -0.27 |       68 | 52.08%     | ok               |
|          25 | -13.60%  | 28.95%             | -16.10% |    -0.43 |       59 | 47.59%     | ok               |
|          40 | -17.85%  | 28.95%             | -20.44% |    -0.71 |       72 | 37.44%     | ok               |
|          35 | -18.78%  | 28.95%             | -20.89% |    -0.72 |       64 | 42.10%     | ok               |

## VWO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -12.32%  | 19.45%             | -25.84% |    -0.34 |       69 | 44.59%     | ok               |
|          15 | -12.96%  | 19.45%             | -23.70% |    -0.35 |       74 | 46.76%     | ok               |
|          45 | -14.45%  | 19.45%             | -23.20% |    -0.48 |       58 | 31.95%     | ok               |
|          40 | -15.25%  | 19.45%             | -23.50% |    -0.51 |       68 | 34.78%     | ok               |
|          30 | -19.10%  | 19.45%             | -25.04% |    -0.62 |       80 | 40.77%     | ok               |

## VZ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -3.10%   | 16.89%             | -12.96% |    -0.04 |       56 | 28.62%     | ok               |
|          20 | -22.26%  | 16.89%             | -35.02% |    -0.43 |       80 | 52.75%     | ok               |
|          25 | -19.09%  | 16.89%             | -26.32% |    -0.47 |       83 | 47.75%     | ok               |
|          35 | -20.56%  | 16.89%             | -26.97% |    -0.61 |       66 | 39.27%     | ok               |
|          45 | -20.30%  | 16.89%             | -26.23% |    -0.63 |       74 | 33.11%     | ok               |

## WFC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | -14.18%  | 33.78%             | -27.31% |    -0.26 |       77 | 42.76%     | ok               |
|          50 | -11.25%  | 33.78%             | -20.08% |    -0.31 |       56 | 32.28%     | ok               |
|          20 | -23.74%  | 33.78%             | -33.14% |    -0.39 |       80 | 54.41%     | ok               |
|          45 | -15.31%  | 33.78%             | -25.74% |    -0.4  |       60 | 35.94%     | ok               |
|          40 | -16.13%  | 33.78%             | -24.62% |    -0.41 |       68 | 39.10%     | ok               |

## WIF-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 53.75%   | -85.18%            | -40.67% |     0.64 |       69 | 52.11%     | ok               |
|          25 | 19.87%   | -85.18%            | -44.74% |     0.43 |       67 | 48.28%     | ok               |
|          15 | 10.59%   | -85.18%            | -46.21% |     0.38 |       81 | 55.75%     | ok               |
|          30 | -1.08%   | -85.18%            | -52.76% |     0.27 |       66 | 45.40%     | ok               |
|          35 | -1.05%   | -85.18%            | -56.62% |     0.23 |       64 | 39.08%     | ok               |

## WMT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 34.78%   | 81.11%             | -12.87% |     1.03 |       38 | 34.78%     | ok               |
|          45 | 33.77%   | 81.11%             | -14.82% |     0.96 |       44 | 37.27%     | ok               |
|          35 | 28.36%   | 81.11%             | -18.90% |     0.78 |       62 | 45.09%     | ok               |
|          40 | 25.02%   | 81.11%             | -19.17% |     0.73 |       54 | 39.27%     | ok               |
|          15 | 9.85%    | 81.11%             | -26.82% |     0.3  |       82 | 59.57%     | ok               |

## XBI Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 8.56%    | 61.50%             | -16.08% |     0.3  |       50 | 33.11%     | ok               |
|          45 | 4.44%    | 61.50%             | -17.35% |     0.19 |       48 | 30.62%     | ok               |
|          35 | -1.47%   | 61.50%             | -17.82% |     0.04 |       58 | 35.77%     | ok               |
|          30 | -3.53%   | 61.50%             | -19.01% |    -0.01 |       60 | 37.27%     | ok               |
|          25 | -5.00%   | 61.50%             | -24.31% |    -0.04 |       70 | 39.77%     | ok               |

## XLB Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -1.82%   | 14.30%             | -17.43% |    -0.01 |       54 | 29.62%     | ok               |
|          50 | -3.77%   | 14.30%             | -17.39% |    -0.09 |       42 | 24.79%     | ok               |
|          35 | -5.51%   | 14.30%             | -20.70% |    -0.14 |       56 | 32.78%     | ok               |
|          25 | -7.53%   | 14.30%             | -20.28% |    -0.2  |       60 | 39.43%     | ok               |
|          15 | -9.05%   | 14.30%             | -23.08% |    -0.23 |       66 | 44.26%     | ok               |

## XLC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 0.21%    | 24.39%             | -12.48% |     0.05 |       64 | 34.78%     | ok               |
|          30 | -1.06%   | 24.39%             | -12.33% |     0.03 |       63 | 46.92%     | ok               |
|          45 | -2.61%   | 24.39%             | -13.21% |    -0.05 |       60 | 37.60%     | ok               |
|          25 | -4.28%   | 24.39%             | -15.42% |    -0.08 |       66 | 49.42%     | ok               |
|          20 | -4.81%   | 24.39%             | -15.26% |    -0.09 |       69 | 51.91%     | ok               |

## XLE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -0.76%   | 36.32%             | -25.98% |     0.06 |       58 | 38.60%     | ok               |
|          45 | -3.74%   | 36.32%             | -28.46% |    -0.02 |       62 | 41.26%     | ok               |
|          30 | -4.20%   | 36.32%             | -34.77% |    -0.02 |       74 | 48.75%     | ok               |
|          20 | -10.97%  | 36.32%             | -35.29% |    -0.17 |       82 | 54.24%     | ok               |
|          15 | -12.77%  | 36.32%             | -37.43% |    -0.2  |       98 | 58.57%     | ok               |

## XLF Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -2.31%   | 29.80%             | -19.58% |    -0.01 |       74 | 58.07%     | ok               |
|          20 | -3.79%   | 29.80%             | -18.01% |    -0.06 |       74 | 55.07%     | ok               |
|          30 | -9.93%   | 29.80%             | -23.61% |    -0.29 |       80 | 49.58%     | ok               |
|          25 | -11.19%  | 29.80%             | -23.22% |    -0.33 |       81 | 51.75%     | ok               |
|          35 | -18.39%  | 29.80%             | -24.48% |    -0.68 |       74 | 45.42%     | ok               |

## XLI Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 5.38%    | 33.12%             | -8.95%  |     0.24 |       83 | 51.58%     | ok               |
|          20 | -3.65%   | 33.12%             | -12.74% |    -0.08 |       77 | 45.92%     | ok               |
|          40 | -7.49%   | 33.12%             | -14.16% |    -0.28 |       78 | 34.94%     | ok               |
|          45 | -7.53%   | 33.12%             | -16.29% |    -0.3  |       72 | 31.95%     | ok               |
|          30 | -10.32%  | 33.12%             | -18.27% |    -0.38 |       80 | 41.76%     | ok               |

## XLK Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 41.28%   | 37.77%             | -18.51% |     0.74 |       52 | 50.92%     | ok               |
|          25 | 32.08%   | 37.77%             | -15.06% |     0.66 |       48 | 44.93%     | ok               |
|          20 | 32.51%   | 37.77%             | -19.61% |     0.65 |       54 | 47.75%     | ok               |
|          30 | 27.14%   | 37.77%             | -19.09% |     0.59 |       46 | 43.43%     | ok               |
|          35 | 10.11%   | 37.77%             | -21.79% |     0.3  |       60 | 40.27%     | ok               |

## XLM-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 15.79%   | -49.79%            | -51.61% |     0.38 |       71 | 53.26%     | ok               |
|          15 | 11.66%   | -49.79%            | -61.51% |     0.36 |       72 | 61.88%     | ok               |
|          30 | 6.44%    | -49.79%            | -54.74% |     0.29 |       71 | 50.57%     | ok               |
|          40 | 0.97%    | -49.79%            | -51.22% |     0.22 |       64 | 36.78%     | ok               |
|          35 | -3.40%   | -49.79%            | -55.91% |     0.18 |       66 | 45.98%     | ok               |

## XLP Threshold Sweep

|   threshold | return   | benchmark_return   | mdd    |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:-------|---------:|---------:|:-----------|:-----------------|
|          45 | 20.54%   | 19.14%             | -5.66% |     1.01 |       50 | 33.61%     | ok               |
|          40 | 18.66%   | 19.14%             | -7.32% |     0.91 |       66 | 36.77%     | ok               |
|          50 | 17.69%   | 19.14%             | -6.08% |     0.9  |       56 | 31.78%     | ok               |
|          30 | 16.82%   | 19.14%             | -8.04% |     0.79 |       63 | 42.43%     | ok               |
|          35 | 15.50%   | 19.14%             | -9.05% |     0.76 |       64 | 39.77%     | ok               |

## XLU Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 5.59%    | 26.76%             | -13.38% |     0.32 |       54 | 30.28%     | ok               |
|          45 | 4.44%    | 26.76%             | -14.33% |     0.26 |       58 | 31.45%     | ok               |
|          35 | 1.73%    | 26.76%             | -19.71% |     0.12 |       68 | 38.44%     | ok               |
|          40 | -0.17%   | 26.76%             | -16.41% |     0.03 |       72 | 34.44%     | ok               |
|          30 | -2.67%   | 26.76%             | -20.40% |    -0.07 |       73 | 41.93%     | ok               |

## XLV Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -21.96%  | 23.70%             | -22.93% |    -0.98 |       74 | 37.94%     | ok               |
|          25 | -23.31%  | 23.70%             | -24.26% |    -1.04 |       76 | 40.10%     | ok               |
|          15 | -25.27%  | 23.70%             | -26.40% |    -1.07 |       85 | 44.43%     | ok               |
|          45 | -22.56%  | 23.70%             | -23.90% |    -1.14 |       62 | 27.62%     | ok               |
|          50 | -22.57%  | 23.70%             | -24.33% |    -1.18 |       58 | 24.96%     | ok               |

## XLY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -11.85%  | 23.22%             | -18.98% |    -0.24 |       82 | 54.08%     | ok               |
|          30 | -14.17%  | 23.22%             | -22.28% |    -0.37 |       84 | 46.92%     | ok               |
|          20 | -16.51%  | 23.22%             | -22.50% |    -0.41 |       78 | 50.75%     | ok               |
|          35 | -16.42%  | 23.22%             | -23.94% |    -0.46 |       86 | 44.26%     | ok               |
|          50 | -13.29%  | 23.22%             | -12.94% |    -0.47 |       66 | 30.45%     | ok               |

## XOM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 5.40%    | 39.87%             | -19.90% |     0.22 |       59 | 38.27%     | ok               |
|          30 | 4.26%    | 39.87%             | -20.29% |     0.19 |       59 | 37.44%     | ok               |
|          50 | 2.68%    | 39.87%             | -21.48% |     0.15 |       38 | 29.12%     | ok               |
|          45 | -2.77%   | 39.87%             | -23.33% |    -0    |       46 | 30.28%     | ok               |
|          40 | -3.14%   | 39.87%             | -21.45% |    -0.01 |       54 | 33.78%     | ok               |

## XRP-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 8.20%    | -64.46%            | -37.30% |     0.3  |       74 | 56.90%     | ok               |
|          15 | 6.64%    | -64.46%            | -38.27% |     0.29 |       75 | 61.49%     | ok               |
|          35 | -0.81%   | -64.46%            | -36.96% |     0.19 |       76 | 45.02%     | ok               |
|          45 | -0.15%   | -64.46%            | -32.85% |     0.19 |       60 | 31.80%     | ok               |
|          40 | -7.72%   | -64.46%            | -36.92% |     0.09 |       70 | 37.93%     | ok               |

## YFI-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -38.84%  | -71.68%            | -57.14% |    -0.4  |       81 | 47.32%     | ok               |
|          15 | -48.32%  | -71.68%            | -65.43% |    -0.53 |       82 | 57.09%     | ok               |
|          30 | -46.38%  | -71.68%            | -54.50% |    -0.63 |       80 | 41.76%     | ok               |
|          35 | -47.04%  | -71.68%            | -49.83% |    -0.72 |       72 | 36.21%     | ok               |
|          20 | -55.60%  | -71.68%            | -68.78% |    -0.75 |       86 | 51.72%     | ok               |

## ZEC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 164.97%  | 1882.51%           | -30.64% |     0.99 |       44 | 27.78%     | ok               |
|          50 | 136.12%  | 1882.51%           | -41.34% |     0.92 |       40 | 24.33%     | ok               |
|          35 | 107.52%  | 1882.51%           | -50.84% |     0.81 |       52 | 32.18%     | ok               |
|          40 | 97.98%   | 1882.51%           | -54.22% |     0.78 |       50 | 30.65%     | ok               |
|          30 | 89.56%   | 1882.51%           | -56.50% |     0.75 |       54 | 34.87%     | ok               |
