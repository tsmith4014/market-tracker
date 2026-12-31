# Market Tracker Backtest Report

_Generated: 2026-12-31T06:19:34+00:00_

## Data Sources

- Crypto: Kraken -> Coinbase -> CoinGecko OHLC -> CoinPaprika fallback chain.
- Stocks / ETFs / indices: Stooq -> Yahoo Finance fallback chain.
- Data rows are generated from real market APIs. Mock OHLCV rows are not generated.

## Data Freshness

- Rows: **92,870**
- Symbols: **161**
- Date range: **2024-08-08** to **2026-12-31**

## Latest Signals

| symbol     | date                |         close |   composite_score | signal   | data_source   |
|:-----------|:--------------------|--------------:|------------------:|:---------|:--------------|
| AAVE-USD   | 2026-12-31 00:00:00 |    98.16      |         34.4167   | LONG     | Kraken API    |
| ALGO-USD   | 2026-12-31 00:00:00 |     0.11957   |         68.8333   | LONG     | Kraken API    |
| AMD        | 2026-12-30 00:00:00 |   473.05      |         42.6667   | LONG     | Yahoo Finance |
| AVGO       | 2026-12-30 00:00:00 |   393.69      |         57.25     | LONG     | Yahoo Finance |
| COST       | 2026-12-30 00:00:00 |  1053.83      |         37.4167   | LONG     | Yahoo Finance |
| CSCO       | 2026-12-30 00:00:00 |   137.38      |         55.25     | LONG     | Yahoo Finance |
| DIS        | 2026-12-30 00:00:00 |   134.86      |         53.5833   | LONG     | Yahoo Finance |
| DXY-INDEX  | 2026-12-31 00:00:00 |   107.006     |         74.1935   | LONG     | Yahoo Finance |
| IBM        | 2026-12-30 00:00:00 |   285.59      |         69.4167   | LONG     | Yahoo Finance |
| LDO-USD    | 2026-12-31 00:00:00 |     0.2304    |         31.1667   | LONG     | Kraken API    |
| META       | 2026-12-30 00:00:00 |   705.19      |         72.75     | LONG     | Yahoo Finance |
| PEPE-USD   | 2026-12-31 00:00:00 |     3.97e-06  |         69.9167   | LONG     | Kraken API    |
| T          | 2026-12-30 00:00:00 |    24.21      |         65        | LONG     | Yahoo Finance |
| UNI-USD    | 2026-12-31 00:00:00 |     4.9848    |         47        | LONG     | Kraken API    |
| VZ         | 2026-12-30 00:00:00 |    51.23      |         61.75     | LONG     | Yahoo Finance |
| XLC        | 2026-12-30 00:00:00 |   114.5       |         57.9167   | LONG     | Yahoo Finance |
| XLV        | 2026-12-30 00:00:00 |   180.7       |         38.75     | LONG     | Yahoo Finance |
| XLY        | 2026-12-30 00:00:00 |   117.68      |         73.5833   | LONG     | Yahoo Finance |
| ZEC-USD    | 2026-12-31 00:00:00 |  1043         |         56.25     | LONG     | Kraken API    |
| AAPL       | 2026-12-30 00:00:00 |   339.98      |         11.75     | NEUTRAL  | Yahoo Finance |
| ABBV       | 2026-12-30 00:00:00 |   291.99      |         55.5833   | NEUTRAL  | Yahoo Finance |
| ADA-USD    | 2026-12-31 00:00:00 |     0.129026  |         11.5      | NEUTRAL  | Kraken API    |
| ADBE       | 2026-12-30 00:00:00 |   201.79      |        -15.75     | NEUTRAL  | Yahoo Finance |
| AGG        | 2026-12-30 00:00:00 |    95.21      |        -65        | NEUTRAL  | Yahoo Finance |
| AMAT       | 2026-12-30 00:00:00 |   291.13      |        -44.6667   | NEUTRAL  | Yahoo Finance |
| AMGN       | 2026-12-30 00:00:00 |   472.89      |         17.6667   | NEUTRAL  | Yahoo Finance |
| AMZN       | 2026-12-30 00:00:00 |   271.84      |         51.3333   | NEUTRAL  | Yahoo Finance |
| APT-USD    | 2026-12-31 00:00:00 |     0.335     |        -22.5833   | NEUTRAL  | Kraken API    |
| ARB-USD    | 2026-12-31 00:00:00 |     0.101     |        -22.0833   | NEUTRAL  | Kraken API    |
| ARKK       | 2026-12-30 00:00:00 |    74.67      |          4.66667  | NEUTRAL  | Yahoo Finance |
| ATOM-USD   | 2026-12-31 00:00:00 |     0.9613    |         18.9167   | NEUTRAL  | Kraken API    |
| AVAX-USD   | 2026-12-31 00:00:00 |     5.751     |        -18.3333   | NEUTRAL  | Kraken API    |
| BA         | 2026-12-30 00:00:00 |   160.59      |        -37        | NEUTRAL  | Yahoo Finance |
| BAC        | 2026-12-30 00:00:00 |    46.7       |         -6.83333  | NEUTRAL  | Yahoo Finance |
| BCH-USD    | 2026-12-31 00:00:00 |   191.21      |         17.25     | NEUTRAL  | Kraken API    |
| BITO       | 2026-12-30 00:00:00 |    12.73      |        -13.4167   | NEUTRAL  | Yahoo Finance |
| BLK        | 2026-12-30 00:00:00 |  1121.94      |         17.0833   | NEUTRAL  | Yahoo Finance |
| BND        | 2026-12-30 00:00:00 |    70.65      |        -65        | NEUTRAL  | Yahoo Finance |
| BONK-USD   | 2026-12-31 00:00:00 |     2e-06     |         24.25     | NEUTRAL  | Kraken API    |
| BTC-USD    | 2026-12-31 00:00:00 | 51384.9       |         -0.666667 | NEUTRAL  | Kraken API    |
| CAT        | 2026-12-30 00:00:00 |   574.12      |        -12        | NEUTRAL  | Yahoo Finance |
| CL         | 2026-12-30 00:00:00 |    94.2       |        -19.0833   | NEUTRAL  | Yahoo Finance |
| CMCSA      | 2026-12-30 00:00:00 |    27.37      |         64.0833   | NEUTRAL  | Yahoo Finance |
| COMP-USD   | 2026-12-31 00:00:00 |    10.39      |        -11.5      | NEUTRAL  | Kraken API    |
| COP        | 2026-12-30 00:00:00 |   138.39      |         39        | NEUTRAL  | Yahoo Finance |
| CRM        | 2026-12-30 00:00:00 |   152.95      |        -26.0833   | NEUTRAL  | Yahoo Finance |
| CRV-USD    | 2026-12-31 00:00:00 |     0.137     |         -3.25     | NEUTRAL  | Kraken API    |
| CVX        | 2026-12-30 00:00:00 |   213.12      |         32.6667   | NEUTRAL  | Yahoo Finance |
| DASH-USD   | 2026-12-31 00:00:00 |    36.419     |         20        | NEUTRAL  | Kraken API    |
| DE         | 2026-12-30 00:00:00 |   627.68      |        -29.9167   | NEUTRAL  | Yahoo Finance |
| DIA        | 2026-12-30 00:00:00 |   498.8       |        -44.5      | NEUTRAL  | Yahoo Finance |
| DOGE-USD   | 2026-12-31 00:00:00 |     0.0482126 |         -8.5      | NEUTRAL  | Kraken API    |
| DOT-USD    | 2026-12-31 00:00:00 |     0.5485    |        -17.3333   | NEUTRAL  | Kraken API    |
| EEM        | 2026-12-30 00:00:00 |    56.37      |        -49.6667   | NEUTRAL  | Yahoo Finance |
| EFA        | 2026-12-30 00:00:00 |    99.51      |        -44.5      | NEUTRAL  | Yahoo Finance |
| EOG        | 2026-12-30 00:00:00 |   149.46      |         29.9167   | NEUTRAL  | Yahoo Finance |
| ETC-USD    | 2026-12-31 00:00:00 |     4.834     |          7        | NEUTRAL  | Kraken API    |
| ETH-USD    | 2026-12-31 00:00:00 |  1651.79      |          9.25     | NEUTRAL  | Kraken API    |
| EWJ        | 2026-12-30 00:00:00 |    89.78      |        -11.25     | NEUTRAL  | Yahoo Finance |
| FCX        | 2026-12-30 00:00:00 |    50.03      |        -51.6667   | NEUTRAL  | Yahoo Finance |
| FET-USD    | 2026-12-31 00:00:00 |     0.0745    |        -25.9167   | NEUTRAL  | Kraken API    |
| FIL-USD    | 2026-12-31 00:00:00 |     0.4596    |         25.75     | NEUTRAL  | Kraken API    |
| FXI        | 2026-12-30 00:00:00 |    31.45      |          5.25     | NEUTRAL  | Yahoo Finance |
| GDXJ       | 2026-12-30 00:00:00 |    88.91      |        -68.3333   | NEUTRAL  | Yahoo Finance |
| GE         | 2026-12-30 00:00:00 |   351.43      |         44.6667   | NEUTRAL  | Yahoo Finance |
| GLD        | 2026-12-30 00:00:00 |   322.23      |        -70.8333   | NEUTRAL  | Yahoo Finance |
| GOOGL      | 2026-12-30 00:00:00 |   282.05      |        -30        | NEUTRAL  | Yahoo Finance |
| GRT-USD    | 2026-12-31 00:00:00 |     0.01366   |        -20.4167   | NEUTRAL  | Kraken API    |
| GS         | 2026-12-30 00:00:00 |   803.22      |        -46.6667   | NEUTRAL  | Yahoo Finance |
| HBAR-USD   | 2026-12-31 00:00:00 |     0.04592   |        -16.6667   | NEUTRAL  | Kraken API    |
| HON        | 2026-12-30 00:00:00 |   233.21      |         23.1667   | NEUTRAL  | Yahoo Finance |
| HYG        | 2026-12-30 00:00:00 |    76.08      |        -33.6667   | NEUTRAL  | Yahoo Finance |
| IBIT       | 2026-12-30 00:00:00 |    27.3       |        -16.9167   | NEUTRAL  | Yahoo Finance |
| ICP-USD    | 2026-12-31 00:00:00 |     1.459     |        -29.75     | NEUTRAL  | Kraken API    |
| IEF        | 2026-12-30 00:00:00 |    90.54      |        -63        | NEUTRAL  | Yahoo Finance |
| IEMG       | 2026-12-30 00:00:00 |    68.64      |        -49.6667   | NEUTRAL  | Yahoo Finance |
| INJ-USD    | 2026-12-31 00:00:00 |     5.259     |         19.1667   | NEUTRAL  | Kraken API    |
| INTC       | 2026-12-30 00:00:00 |    56.57      |        -35.5      | NEUTRAL  | Yahoo Finance |
| INTU       | 2026-12-30 00:00:00 |   275.7       |        -28.1667   | NEUTRAL  | Yahoo Finance |
| ITA        | 2026-12-30 00:00:00 |    74.83      |         41.9167   | NEUTRAL  | Yahoo Finance |
| IWM        | 2026-12-30 00:00:00 |   262.45      |        -54.1667   | NEUTRAL  | Yahoo Finance |
| JNJ        | 2026-12-30 00:00:00 |   257.93      |         -6        | NEUTRAL  | Yahoo Finance |
| JPM        | 2026-12-30 00:00:00 |   308.22      |        -28.25     | NEUTRAL  | Yahoo Finance |
| KO         | 2026-12-30 00:00:00 |    94.11      |         26.25     | NEUTRAL  | Yahoo Finance |
| LIN        | 2026-12-30 00:00:00 |   506.27      |        -15.25     | NEUTRAL  | Yahoo Finance |
| LINK-USD   | 2026-12-31 00:00:00 |     7.82068   |         -0.75     | NEUTRAL  | Kraken API    |
| LLY        | 2026-12-30 00:00:00 |  1339.25      |        -19.0833   | NEUTRAL  | Yahoo Finance |
| LRCX       | 2026-12-30 00:00:00 |   175.84      |        -43        | NEUTRAL  | Yahoo Finance |
| LTC-USD    | 2026-12-31 00:00:00 |    41.44      |          2.91667  | NEUTRAL  | Kraken API    |
| MCD        | 2026-12-30 00:00:00 |   288.72      |         63.0833   | NEUTRAL  | Yahoo Finance |
| MPC        | 2026-12-30 00:00:00 |   376.13      |         40.1667   | NEUTRAL  | Yahoo Finance |
| MRK        | 2026-12-30 00:00:00 |   137.2       |        -11.6667   | NEUTRAL  | Yahoo Finance |
| MS         | 2026-12-30 00:00:00 |   164.37      |        -46.6667   | NEUTRAL  | Yahoo Finance |
| MSFT       | 2026-12-30 00:00:00 |   462.17      |         26.1667   | NEUTRAL  | Yahoo Finance |
| NEAR-USD   | 2026-12-31 00:00:00 |     2.62      |         27.6667   | NEUTRAL  | Kraken API    |
| NEM        | 2026-12-30 00:00:00 |   104.77      |        -59.5      | NEUTRAL  | Yahoo Finance |
| NFLX       | 2026-12-30 00:00:00 |    62.28      |         15.9167   | NEUTRAL  | Yahoo Finance |
| NKE        | 2026-12-30 00:00:00 |    32.47      |        -20.75     | NEUTRAL  | Yahoo Finance |
| NOW        | 2026-12-30 00:00:00 |    81.02      |         -9.25     | NEUTRAL  | Yahoo Finance |
| OP-USD     | 2026-12-31 00:00:00 |     0.06593   |         16.5      | NEUTRAL  | Kraken API    |
| ORCL       | 2026-12-30 00:00:00 |   113.42      |         11.9167   | NEUTRAL  | Yahoo Finance |
| OXY        | 2026-12-30 00:00:00 |    52.84      |        -15.5833   | NEUTRAL  | Yahoo Finance |
| PEP        | 2026-12-30 00:00:00 |   138.78      |          3.08333  | NEUTRAL  | Yahoo Finance |
| PFE        | 2026-12-30 00:00:00 |    26.55      |        -29.75     | NEUTRAL  | Yahoo Finance |
| PG         | 2026-12-30 00:00:00 |   173.85      |         25.1667   | NEUTRAL  | Yahoo Finance |
| PM         | 2026-12-30 00:00:00 |   184.48      |          6.08333  | NEUTRAL  | Yahoo Finance |
| POL-USD    | 2026-12-31 00:00:00 |     0.05728   |        -16.6667   | NEUTRAL  | Kraken API    |
| QCOM       | 2026-12-30 00:00:00 |   160.38      |        -42.5      | NEUTRAL  | Yahoo Finance |
| QQQ        | 2026-12-30 00:00:00 |   669.63      |          4.66667  | NEUTRAL  | Yahoo Finance |
| RENDER-USD | 2026-12-31 00:00:00 |     1.024     |        -16.9167   | NEUTRAL  | Kraken API    |
| RTX        | 2026-12-30 00:00:00 |   209.3       |         41.8333   | NEUTRAL  | Yahoo Finance |
| SBUX       | 2026-12-30 00:00:00 |   107.37      |         26.6667   | NEUTRAL  | Yahoo Finance |
| SCHW       | 2026-12-30 00:00:00 |    93.47      |          1.58333  | NEUTRAL  | Yahoo Finance |
| SHIB-USD   | 2026-12-31 00:00:00 |     3.085e-06 |        -18.8333   | NEUTRAL  | Kraken API    |
| SHY        | 2026-12-30 00:00:00 |    81.15      |        -58.5833   | NEUTRAL  | Yahoo Finance |
| SKY-USD    | 2026-12-31 00:00:00 |     0.04458   |         -3.66667  | NEUTRAL  | Kraken API    |
| SLB        | 2026-12-30 00:00:00 |    47.07      |        -17.25     | NEUTRAL  | Yahoo Finance |
| SLV        | 2026-12-30 00:00:00 |    36.42      |        -55        | NEUTRAL  | Yahoo Finance |
| SMH        | 2026-12-30 00:00:00 |   437.14      |        -23.5      | NEUTRAL  | Yahoo Finance |
| SNX-USD    | 2026-12-31 00:00:00 |     0.117     |          9.25     | NEUTRAL  | Kraken API    |
| SOL-USD    | 2026-12-31 00:00:00 |    61.24      |          0.416667 | NEUTRAL  | Kraken API    |
| SOXX       | 2026-12-30 00:00:00 |   137.82      |        -23.5      | NEUTRAL  | Yahoo Finance |
| SPY        | 2026-12-30 00:00:00 |   729.61      |          1.41667  | NEUTRAL  | Yahoo Finance |
| SUSHI-USD  | 2026-12-31 00:00:00 |     0.1334    |         20.1667   | NEUTRAL  | Kraken API    |
| TGT        | 2026-12-30 00:00:00 |   158.41      |        -16.0833   | NEUTRAL  | Yahoo Finance |
| TIA-USD    | 2026-12-31 00:00:00 |     0.2529    |         19        | NEUTRAL  | Kraken API    |
| TLT        | 2026-12-30 00:00:00 |    79.17      |        -68.8333   | NEUTRAL  | Yahoo Finance |
| TMO        | 2026-12-30 00:00:00 |   724.79      |         60.3333   | NEUTRAL  | Yahoo Finance |
| TMUS       | 2026-12-30 00:00:00 |   168.08      |         28.0833   | NEUTRAL  | Yahoo Finance |
| TRX-USD    | 2026-12-31 00:00:00 |     0.285927  |         15        | NEUTRAL  | Kraken API    |
| TSLA       | 2026-12-30 00:00:00 |   387.54      |         59.5      | NEUTRAL  | Yahoo Finance |
| TXN        | 2026-12-30 00:00:00 |   287.08      |         26.4167   | NEUTRAL  | Yahoo Finance |
| UNH        | 2026-12-30 00:00:00 |   349.5       |        -50        | NEUTRAL  | Yahoo Finance |
| UPS        | 2026-12-30 00:00:00 |   114.45      |         48.3333   | NEUTRAL  | Yahoo Finance |
| USO        | 2026-12-30 00:00:00 |   130.31      |        -19.25     | NEUTRAL  | Yahoo Finance |
| VEA        | 2026-12-30 00:00:00 |    65.62      |        -54.1667   | NEUTRAL  | Yahoo Finance |
| VIXY       | 2026-12-30 00:00:00 |    17.51      |        -55.3333   | NEUTRAL  | Yahoo Finance |
| VNQ        | 2026-12-30 00:00:00 |    96.1       |         29.4167   | NEUTRAL  | Yahoo Finance |
| VTI        | 2026-12-30 00:00:00 |   359.52      |          1.41667  | NEUTRAL  | Yahoo Finance |
| VWO        | 2026-12-30 00:00:00 |    51.96      |        -54.1667   | NEUTRAL  | Yahoo Finance |
| WFC        | 2026-12-30 00:00:00 |    78.48      |        -21.5      | NEUTRAL  | Yahoo Finance |
| WIF-USD    | 2026-12-31 00:00:00 |     0.1198    |         14.75     | NEUTRAL  | Kraken API    |
| WMT        | 2026-12-30 00:00:00 |   123.3       |          9.91667  | NEUTRAL  | Yahoo Finance |
| XBI        | 2026-12-30 00:00:00 |   152.63      |        -34.25     | NEUTRAL  | Yahoo Finance |
| XLE        | 2026-12-30 00:00:00 |    62.67      |         29.75     | NEUTRAL  | Yahoo Finance |
| XLF        | 2026-12-30 00:00:00 |    55.43      |          5.91667  | NEUTRAL  | Yahoo Finance |
| XLI        | 2026-12-30 00:00:00 |   167.89      |          7.16667  | NEUTRAL  | Yahoo Finance |
| XLK        | 2026-12-30 00:00:00 |   165.25      |          4.66667  | NEUTRAL  | Yahoo Finance |
| XLM-USD    | 2026-12-31 00:00:00 |     0.110049  |        -62.5      | NEUTRAL  | Kraken API    |
| XLP        | 2026-12-30 00:00:00 |    88.1       |        -10.3333   | NEUTRAL  | Yahoo Finance |
| XLU        | 2026-12-30 00:00:00 |    43         |        -42.0833   | NEUTRAL  | Yahoo Finance |
| XOM        | 2026-12-30 00:00:00 |   161.81      |         22.25     | NEUTRAL  | Yahoo Finance |
| XRP-USD    | 2026-12-31 00:00:00 |     0.76728   |         -4.25     | NEUTRAL  | Kraken API    |
| YFI-USD    | 2026-12-31 00:00:00 |  1481.8       |         16.75     | NEUTRAL  | Kraken API    |
| C          | 2026-12-30 00:00:00 |   110.65      |        -31.75     | SHORT    | Yahoo Finance |
| DBC        | 2026-12-30 00:00:00 |    27.51      |        -59.5833   | SHORT    | Yahoo Finance |
| GDX        | 2026-12-30 00:00:00 |    74.08      |        -57.0833   | SHORT    | Yahoo Finance |
| HD         | 2026-12-30 00:00:00 |   324.49      |        -42.3333   | SHORT    | Yahoo Finance |
| MU         | 2026-12-30 00:00:00 |   698.22      |        -48.25     | SHORT    | Yahoo Finance |
| NVDA       | 2026-12-30 00:00:00 |   136.67      |        -18.0833   | SHORT    | Yahoo Finance |
| XLB        | 2026-12-30 00:00:00 |    49.13      |        -42.9167   | SHORT    | Yahoo Finance |

## Edge Summary

- Symbols with trades: **161** of 161
- Beat buy-and-hold: **37.89%** of traded symbols
- Positive return: **34.16%** of traded symbols
- Median strategy return: **-8.50%** (benchmark **17.88%**)
- Median excess vs benchmark: **-23.91%**
- Median Sharpe: **-0.04**
- Median exposure: **44.43%**

> Edge is real only if both _beat buy-and-hold_ and _median excess_ are convincingly positive across many symbols. Treat a single high-return symbol as noise.

## Portfolio Backtest

Actual capital-allocation books (not per-symbol averages). Benchmarks: `equal_weight_buyhold` (whole tracked universe), `spy_buyhold` (100% SPY), and `sixty_forty` (60% SPY / 40% AGG). `high_conf_voltarget` inverse-vol-weights the HIGH-confidence book; `conviction_long_short` is market-neutral. Judge on **Sharpe** and **max_drawdown** out-of-sample, not raw return: a fully-invested long book wins on return in a bull market but carries all the risk.

| strategy              | scope         | ann_return   | ann_vol   |   sharpe | max_drawdown   | total_return   |   avg_gross_exposure |
|:----------------------|:--------------|:-------------|:----------|---------:|:---------------|:---------------|---------------------:|
| equal_weight_buyhold  | full          | -2.54%       | 27.93%    |    -0.09 | -39.53%        | -17.76%        |                 1    |
| equal_weight_buyhold  | out_of_sample | 1.75%        | 26.63%    |     0.07 | -28.57%        | -1.89%         |                 1    |
| all_signals_ew        | full          | -13.80%      | 24.10%    |    -0.57 | -53.36%        | -39.76%        |                 1    |
| all_signals_ew        | out_of_sample | -3.50%       | 23.76%    |    -0.15 | -22.67%        | -6.50%         |                 1    |
| high_conf_ew          | full          | -15.90%      | 29.91%    |    -0.53 | -50.43%        | -46.05%        |                 0.89 |
| high_conf_ew          | out_of_sample | -7.43%       | 26.10%    |    -0.28 | -32.72%        | -10.89%        |                 0.89 |
| high_conf_voltarget   | full          | -16.64%      | 26.50%    |    -0.63 | -48.74%        | -45.68%        |                 0.89 |
| high_conf_voltarget   | out_of_sample | -12.14%      | 20.88%    |    -0.58 | -30.37%        | -14.15%        |                 0.89 |
| conviction_long_short | full          | -23.34%      | 22.11%    |    -1.06 | -55.80%        | -54.30%        |                 0.96 |
| conviction_long_short | out_of_sample | -12.55%      | 18.79%    |    -0.67 | -18.44%        | -14.13%        |                 0.96 |
| spy_buyhold           | full          | 1.86%        | 14.15%    |     0.13 | -19.52%        | 2.66%          |                 0.79 |
| spy_buyhold           | out_of_sample | -5.49%       | 11.46%    |    -0.48 | -19.22%        | -6.33%         |                 0.79 |
| sixty_forty           | full          | 0.37%        | 8.82%     |     0.04 | -13.73%        | -0.05%         |                 0.79 |
| sixty_forty           | out_of_sample | -4.74%       | 7.16%     |    -0.66 | -12.66%        | -5.18%         |                 0.79 |

## Walk-Forward Robustness

Each book measured across contiguous time folds (each a different regime). A book has durable edge only if `mean_sharpe` is positive, `min_sharpe` isn't deeply negative, and `pct_positive_folds` is high — a single great fold doesn't count. `fold_sharpes` lists each fold oldest-to-newest.

| strategy              |   n_folds |   mean_sharpe |   median_sharpe |   min_sharpe | pct_positive_folds   | mean_return   | fold_sharpes                  |
|:----------------------|----------:|--------------:|----------------:|-------------:|:---------------------|:--------------|:------------------------------|
| equal_weight_buyhold  |         5 |          0.16 |           -0.07 |        -1.12 | 40.00%               | -2.81%        | 1.21;-0.07;-1.12;0.85;-0.09   |
| all_signals_ew        |         5 |         -0.94 |           -1.6  |        -2.51 | 40.00%               | -8.15%        | -1.60;-2.51;0.84;-1.74;0.32   |
| high_conf_ew          |         5 |         -0.55 |           -0.42 |        -1.96 | 40.00%               | -10.66%       | -0.69;-1.96;0.07;0.24;-0.42   |
| high_conf_voltarget   |         5 |         -0.58 |           -0.25 |        -1.91 | 20.00%               | -10.69%       | -0.25;-1.91;-0.16;0.44;-1.01  |
| conviction_long_short |         5 |         -1.22 |           -1.33 |        -2.62 | 0.00%                | -14.15%       | -2.62;-1.33;-0.37;-1.64;-0.15 |
| spy_buyhold           |         5 |         -0.06 |           -0.06 |        -1.35 | 40.00%               | 0.83%         | 0.86;0.99;-0.75;-0.06;-1.35   |
| sixty_forty           |         5 |         -0.17 |           -0.47 |        -1.53 | 40.00%               | 0.12%         | 0.78;1.00;-0.63;-0.47;-1.53   |

## Strategy Comparison

Each decision rule backtested over the same data. `out_of_sample` is the most recent ~35% of each symbol's history (unseen tail). A rule has real edge only if `median_excess` and `beat_benchmark_pct` stay positive out-of-sample, not just full-sample.

| strategy        | scope         |   symbols | beat_benchmark_pct   | positive_pct   | median_return   | median_benchmark   | median_excess   |   median_sharpe |   total_trades |
|:----------------|:--------------|----------:|:---------------------|:---------------|:----------------|:-------------------|:----------------|----------------:|---------------:|
| trend           | full          |       161 | 37.89%               | 34.16%         | -8.50%          | 17.88%             | -23.91%         |           -0.04 |          11408 |
| trend           | out_of_sample |       161 | 53.42%               | 40.37%         | -1.83%          | -2.93%             | 3.75%           |           -0.04 |           3910 |
| mean_reversion  | full          |       157 | 42.68%               | 49.04%         | -0.16%          | 17.23%             | -15.41%         |           -0.01 |           1198 |
| mean_reversion  | out_of_sample |       131 | 59.54%               | 57.25%         | 0.31%           | -3.60%             | 4.93%           |            0.39 |            446 |
| regime_adaptive | full          |       161 | 37.89%               | 35.40%         | -8.50%          | 17.88%             | -22.98%         |           -0.02 |          11660 |
| regime_adaptive | out_of_sample |       161 | 51.55%               | 40.99%         | -2.12%          | -2.93%             | 1.24%           |           -0.06 |           4032 |

## Signal Calibration

Realized forward return in the signal's direction, grouped by confidence. HIGH should outrank LOW for the confidence score to be meaningful.

| confidence_level   |   horizon |     n | mean_return   | median_return   | win_rate   |
|:-------------------|----------:|------:|:--------------|:----------------|:-----------|
| HIGH               |         5 |  7217 | 0.12%         | 0.07%           | 51.27%     |
| MEDIUM             |         5 | 29621 | 0.13%         | 0.09%           | 51.07%     |
| LOW                |         5 |  3656 | -0.09%        | -0.09%          | 49.02%     |
| ALL                |         5 | 40494 | 0.11%         | 0.07%           | 50.92%     |
| HIGH               |        10 |  7203 | 0.52%         | 0.14%           | 51.60%     |
| MEDIUM             |        10 | 29499 | 0.50%         | 0.19%           | 51.62%     |
| LOW                |        10 |  3638 | 0.08%         | -0.02%          | 49.75%     |
| ALL                |        10 | 40340 | 0.47%         | 0.16%           | 51.45%     |
| HIGH               |        20 |  7164 | 1.22%         | 0.21%           | 51.62%     |
| MEDIUM             |        20 | 29123 | 1.50%         | 0.78%           | 54.48%     |
| LOW                |        20 |  3579 | 0.60%         | 0.17%           | 50.74%     |
| ALL                |        20 | 39866 | 1.37%         | 0.63%           | 53.63%     |

## Backtest Summary

### Data Quality / Signal Availability

- **ok**: 161 symbols

| symbol     |   trades | return   | benchmark_return   | mdd     |   sharpe | exposure   | skipped_reason   |
|:-----------|---------:|:---------|:-------------------|:--------|---------:|:-----------|:-----------------|
| AAPL       |       65 | -9.66%   | 59.38%             | -20.65% |    -0.11 | 45.09%     | ok               |
| AAVE-USD   |       73 | -46.09%  | -66.00%            | -66.32% |    -0.36 | 40.61%     | ok               |
| ABBV       |       64 | -18.66%  | 53.36%             | -30.52% |    -0.37 | 47.25%     | ok               |
| ADA-USD    |       76 | -28.48%  | -83.73%            | -52.70% |    -0.15 | 46.74%     | ok               |
| ADBE       |       70 | 6.04%    | -61.94%            | -31.20% |     0.23 | 52.58%     | ok               |
| AGG        |       66 | -7.61%   | -4.02%             | -10.82% |    -1.2  | 34.94%     | ok               |
| ALGO-USD   |       84 | -9.62%   | -54.85%            | -39.38% |     0.13 | 41.38%     | ok               |
| AMAT       |       71 | -26.10%  | 52.78%             | -47.40% |    -0.11 | 49.58%     | ok               |
| AMD        |       58 | 21.92%   | 247.01%            | -38.64% |     0.41 | 34.94%     | ok               |
| AMGN       |       73 | -15.06%  | 45.64%             | -34.19% |    -0.25 | 51.41%     | ok               |
| AMZN       |       84 | -57.92%  | 63.96%             | -57.66% |    -1.73 | 37.10%     | ok               |
| APT-USD    |       70 | 24.18%   | -92.79%            | -56.14% |     0.47 | 43.49%     | ok               |
| ARB-USD    |       77 | -12.19%  | -76.71%            | -47.90% |     0.16 | 41.76%     | ok               |
| ARKK       |       84 | -28.94%  | 80.84%             | -33.18% |    -0.41 | 43.43%     | ok               |
| ATOM-USD   |       80 | -61.77%  | -79.29%            | -65.24% |    -0.99 | 46.36%     | ok               |
| AVAX-USD   |       70 | -53.23%  | -77.14%            | -54.23% |    -0.72 | 38.51%     | ok               |
| AVGO       |       68 | -14.61%  | 170.13%            | -46.33% |    -0.02 | 38.94%     | ok               |
| BA         |       57 | 30.96%   | -4.90%             | -24.47% |     0.57 | 53.58%     | ok               |
| BAC        |       84 | 0.49%    | 22.22%             | -18.32% |     0.09 | 50.08%     | ok               |
| BCH-USD    |       84 | -29.58%  | -66.56%            | -54.03% |    -0.16 | 45.02%     | ok               |
| BITO       |       74 | 35.17%   | -67.19%            | -31.98% |     0.54 | 42.60%     | ok               |
| BLK        |       81 | -15.54%  | 31.25%             | -26.90% |    -0.37 | 45.09%     | ok               |
| BND        |       74 | -8.39%   | -4.00%             | -11.48% |    -1.32 | 35.77%     | ok               |
| BONK-USD   |       70 | -22.89%  | -93.79%            | -41.53% |    -0.03 | 43.49%     | ok               |
| BTC-USD    |       77 | 6.97%    | -56.45%            | -23.58% |     0.26 | 53.26%     | ok               |
| C          |       77 | -28.79%  | 90.78%             | -32.53% |    -0.58 | 47.25%     | ok               |
| CAT        |       66 | 51.76%   | 70.79%             | -18.46% |     0.76 | 50.42%     | ok               |
| CL         |       58 | 6.47%    | -8.29%             | -14.32% |     0.26 | 38.94%     | ok               |
| CMCSA      |       88 | -40.94%  | -25.78%            | -47.27% |    -1.01 | 47.42%     | ok               |
| COMP-USD   |       95 | -15.94%  | -78.53%            | -52.17% |     0.08 | 46.55%     | ok               |
| COP        |       68 | -12.79%  | 27.82%             | -37.53% |    -0.13 | 44.43%     | ok               |
| COST       |       58 | 1.63%    | 25.54%             | -31.32% |     0.12 | 42.60%     | ok               |
| CRM        |       65 | 2.00%    | -38.60%            | -34.87% |     0.17 | 50.08%     | ok               |
| CRV-USD    |       66 | 63.81%   | -86.44%            | -39.04% |     0.73 | 35.63%     | ok               |
| CSCO       |       65 | 16.59%   | 199.76%            | -32.54% |     0.38 | 53.91%     | ok               |
| CVX        |       77 | -20.23%  | 47.50%             | -29.13% |    -0.48 | 44.43%     | ok               |
| DASH-USD   |       61 | -15.02%  | 67.44%             | -64.43% |     0.29 | 29.89%     | ok               |
| DBC        |       68 | -7.86%   | 24.59%             | -23.76% |    -0.2  | 36.11%     | ok               |
| DE         |       76 | -10.73%  | 79.78%             | -24.72% |    -0.13 | 42.43%     | ok               |
| DIA        |       72 | -12.33%  | 26.43%             | -16.71% |    -0.66 | 40.77%     | ok               |
| DIS        |       62 | 4.70%    | 56.89%             | -27.81% |     0.2  | 48.75%     | ok               |
| DOGE-USD   |       71 | -37.95%  | -78.66%            | -53.42% |    -0.34 | 44.83%     | ok               |
| DOT-USD    |       82 | -53.62%  | -86.14%            | -62.05% |    -0.53 | 42.15%     | ok               |
| DXY-INDEX  |       40 | 2.66%    | 1.20%              | -5.09%  |     0.44 | 36.58%     | ok               |
| EEM        |       68 | -2.87%   | 34.76%             | -23.46% |     0    | 41.43%     | ok               |
| EFA        |       64 | -10.52%  | 29.10%             | -14.87% |    -0.43 | 38.10%     | ok               |
| EOG        |       71 | -26.88%  | 17.88%             | -42.81% |    -0.55 | 40.60%     | ok               |
| ETC-USD    |       58 | -10.01%  | -77.86%            | -40.14% |     0.02 | 35.63%     | ok               |
| ETH-USD    |       65 | 50.46%   | -56.50%            | -30.11% |     0.7  | 46.17%     | ok               |
| EWJ        |       68 | -20.93%  | 37.01%             | -22.49% |    -0.69 | 36.27%     | ok               |
| FCX        |       72 | -25.84%  | 21.91%             | -47.41% |    -0.21 | 47.42%     | ok               |
| FET-USD    |       81 | -40.60%  | -89.61%            | -66.52% |    -0.17 | 46.36%     | ok               |
| FIL-USD    |       59 | 7.14%    | -82.35%            | -58.54% |     0.3  | 38.12%     | ok               |
| FXI        |       50 | -2.30%   | 23.38%             | -23.91% |     0.03 | 34.11%     | ok               |
| GDX        |       64 | -0.19%   | 108.38%            | -34.29% |     0.14 | 43.09%     | ok               |
| GDXJ       |       68 | -24.08%  | 110.59%            | -37.37% |    -0.21 | 43.09%     | ok               |
| GE         |       87 | -20.43%  | 112.20%            | -33.43% |    -0.29 | 49.58%     | ok               |
| GLD        |       50 | 10.52%   | 43.85%             | -19.12% |     0.33 | 45.26%     | ok               |
| GOOGL      |       53 | 69.65%   | 74.07%             | -15.14% |     1.07 | 48.25%     | ok               |
| GRT-USD    |       73 | 90.01%   | -86.73%            | -31.63% |     0.89 | 44.06%     | ok               |
| GS         |       68 | 17.55%   | 65.35%             | -13.05% |     0.45 | 47.42%     | ok               |
| HBAR-USD   |       46 | -42.29%  | -55.47%            | -56.47% |    -0.62 | 38.71%     | ok               |
| HD         |       65 | 12.93%   | -6.85%             | -17.15% |     0.38 | 44.76%     | ok               |
| HON        |       86 | -28.46%  | 18.07%             | -34.46% |    -0.73 | 50.92%     | ok               |
| HYG        |       89 | -8.50%   | -2.44%             | -11.58% |    -0.99 | 37.77%     | ok               |
| IBIT       |       46 | 103.88%  | -28.18%            | -18.95% |     1.17 | 38.10%     | ok               |
| IBM        |       75 | -22.89%  | 48.27%             | -51.45% |    -0.23 | 50.42%     | ok               |
| ICP-USD    |       64 | 17.27%   | -73.65%            | -46.03% |     0.41 | 38.89%     | ok               |
| IEF        |       78 | -9.57%   | -5.95%             | -12.74% |    -1.27 | 34.78%     | ok               |
| IEMG       |       63 | -0.42%   | 30.82%             | -24.91% |     0.06 | 41.43%     | ok               |
| INJ-USD    |       55 | -7.11%   | -63.89%            | -58.11% |     0.18 | 37.93%     | ok               |
| INTC       |       72 | 11.25%   | 176.09%            | -59.51% |     0.34 | 48.42%     | ok               |
| INTU       |       73 | -11.06%  | -55.97%            | -34.32% |    -0.04 | 46.42%     | ok               |
| ITA        |       70 | 0.49%    | 60.89%             | -22.75% |     0.09 | 45.09%     | ok               |
| IWM        |       58 | 14.43%   | 26.85%             | -8.62%  |     0.59 | 32.95%     | ok               |
| JNJ        |       72 | 4.38%    | 60.98%             | -17.07% |     0.21 | 45.59%     | ok               |
| JPM        |       81 | -25.82%  | 51.04%             | -32.10% |    -0.75 | 45.26%     | ok               |
| KO         |       58 | 17.76%   | 36.93%             | -8.64%  |     0.65 | 38.94%     | ok               |
| LDO-USD    |       70 | 69.73%   | -78.53%            | -45.55% |     0.74 | 50.19%     | ok               |
| LIN        |       70 | -4.22%   | 13.12%             | -20.61% |    -0.08 | 40.93%     | ok               |
| LINK-USD   |       76 | -1.74%   | -56.79%            | -35.59% |     0.2  | 42.72%     | ok               |
| LLY        |       80 | -35.35%  | 58.43%             | -52.47% |    -0.56 | 48.09%     | ok               |
| LRCX       |       76 | -8.85%   | 120.04%            | -52.43% |     0.12 | 44.76%     | ok               |
| LTC-USD    |       67 | 9.65%    | -61.99%            | -30.29% |     0.31 | 47.70%     | ok               |
| MCD        |       75 | 6.29%    | 6.46%              | -21.77% |     0.27 | 42.10%     | ok               |
| META       |       74 | -35.93%  | 38.37%             | -44.69% |    -0.58 | 49.42%     | ok               |
| MPC        |       66 | 21.20%   | 115.98%            | -31.13% |     0.44 | 52.91%     | ok               |
| MRK        |       66 | -18.46%  | 20.44%             | -35.95% |    -0.35 | 42.60%     | ok               |
| MS         |       71 | -2.36%   | 73.70%             | -27.79% |     0.03 | 46.92%     | ok               |
| MSFT       |       83 | -26.77%  | 14.77%             | -33.61% |    -0.56 | 49.58%     | ok               |
| MU         |       55 | 69.61%   | 658.36%            | -62.06% |     0.69 | 50.42%     | ok               |
| NEAR-USD   |       71 | 114.79%  | -4.66%             | -45.20% |     0.92 | 42.72%     | ok               |
| NEM        |       78 | -42.49%  | 119.60%            | -43.22% |    -0.61 | 46.76%     | ok               |
| NFLX       |       88 | -5.56%   | -1.20%             | -27.17% |    -0.01 | 50.42%     | ok               |
| NKE        |       93 | -53.47%  | -56.23%            | -54.46% |    -1.02 | 45.59%     | ok               |
| NOW        |       75 | 0.47%    | -49.12%            | -42.66% |     0.21 | 50.75%     | ok               |
| NVDA       |       81 | -22.20%  | 9.41%              | -47.95% |    -0.05 | 55.61%     | ok               |
| OP-USD     |       66 | -1.25%   | -91.31%            | -53.52% |     0.21 | 36.02%     | ok               |
| ORCL       |       62 | 58.12%   | -12.05%            | -34.77% |     0.65 | 50.25%     | ok               |
| OXY        |       69 | 4.60%    | -9.72%             | -28.48% |     0.2  | 46.09%     | ok               |
| PEP        |       77 | -0.09%   | -19.49%            | -21.35% |     0.07 | 43.59%     | ok               |
| PEPE-USD   |       75 | -46.31%  | -66.65%            | -70.54% |    -0.26 | 46.93%     | ok               |
| PFE        |       81 | -42.93%  | -7.68%             | -48.86% |    -1.41 | 35.77%     | ok               |
| PG         |       59 | -13.00%  | 1.74%              | -23.92% |    -0.41 | 38.77%     | ok               |
| PM         |       79 | -18.27%  | 58.64%             | -38.30% |    -0.36 | 44.76%     | ok               |
| POL-USD    |       81 | 37.70%   | -74.70%            | -45.53% |     0.57 | 50.19%     | ok               |
| QCOM       |       75 | -29.14%  | -2.77%             | -46.47% |    -0.26 | 39.10%     | ok               |
| QQQ        |       70 | -0.13%   | 49.45%             | -15.84% |     0.08 | 41.93%     | ok               |
| RENDER-USD |       92 | -40.91%  | -74.80%            | -56.14% |    -0.24 | 45.79%     | ok               |
| RTX        |       73 | 7.46%    | 81.84%             | -16.99% |     0.26 | 50.25%     | ok               |
| SBUX       |       66 | -2.81%   | 41.74%             | -29.22% |     0.04 | 40.10%     | ok               |
| SCHW       |       80 | -16.51%  | 48.89%             | -28.37% |    -0.36 | 45.59%     | ok               |
| SHIB-USD   |       73 | -26.89%  | -76.89%            | -42.92% |    -0.2  | 50.77%     | ok               |
| SHY        |       54 | -2.48%   | -1.59%             | -3.30%  |    -0.87 | 36.94%     | ok               |
| SKY-USD    |       87 | -45.06%  | -50.42%            | -60.97% |    -0.52 | 45.40%     | ok               |
| SLB        |       74 | -42.30%  | 7.74%              | -55.69% |    -0.81 | 49.58%     | ok               |
| SLV        |       66 | 44.47%   | 45.62%             | -36.45% |     0.63 | 44.59%     | ok               |
| SMH        |       48 | 54.16%   | 94.36%             | -32.27% |     0.76 | 42.76%     | ok               |
| SNX-USD    |       58 | -3.83%   | -81.49%            | -50.74% |     0.16 | 34.29%     | ok               |
| SOL-USD    |       70 | 1.34%    | -66.56%            | -44.99% |     0.25 | 58.62%     | ok               |
| SOXX       |       61 | 47.00%   | 94.08%             | -35.73% |     0.67 | 40.60%     | ok               |
| SPY        |       65 | -5.32%   | 37.49%             | -16.47% |    -0.12 | 45.92%     | ok               |
| SUSHI-USD  |       89 | -64.48%  | -84.38%            | -74.98% |    -0.85 | 45.02%     | ok               |
| T          |       66 | 51.01%   | 24.79%             | -17.01% |     0.93 | 55.07%     | ok               |
| TGT        |       60 | -7.45%   | 18.24%             | -29.36% |    -0.06 | 39.60%     | ok               |
| TIA-USD    |       81 | -48.76%  | -86.67%            | -73.30% |    -0.3  | 42.34%     | ok               |
| TLT        |       78 | -21.39%  | -16.94%            | -25.32% |    -1.4  | 38.10%     | ok               |
| TMO        |       65 | 33.02%   | 20.79%             | -18.85% |     0.67 | 52.41%     | ok               |
| TMUS       |       70 | -6.74%   | -13.19%            | -33.05% |    -0.05 | 44.93%     | ok               |
| TRX-USD    |       60 | 12.26%   | -11.23%            | -23.13% |     0.42 | 49.62%     | ok               |
| TSLA       |       71 | -20.97%  | 94.90%             | -49.86% |    -0.11 | 37.27%     | ok               |
| TXN        |       81 | -23.33%  | 48.52%             | -45.45% |    -0.22 | 47.09%     | ok               |
| UNH        |       72 | 25.08%   | -38.28%            | -25.54% |     0.47 | 46.09%     | ok               |
| UNI-USD    |       86 | -14.43%  | -52.33%            | -57.60% |     0.15 | 50.38%     | ok               |
| UPS        |       72 | -25.30%  | -9.32%             | -34.61% |    -0.44 | 43.26%     | ok               |
| USO        |       65 | 1.26%    | 72.92%             | -34.17% |     0.16 | 31.78%     | ok               |
| VEA        |       62 | -1.79%   | 34.66%             | -16.17% |    -0.03 | 40.10%     | ok               |
| VIXY       |      104 | -87.24%  | -72.10%            | -88.65% |    -1.79 | 30.95%     | ok               |
| VNQ        |       70 | -18.83%  | 5.99%              | -24.84% |    -0.81 | 37.27%     | ok               |
| VTI        |       73 | -18.12%  | 37.33%             | -22.32% |    -0.64 | 45.59%     | ok               |
| VWO        |       76 | -14.23%  | 19.61%             | -25.04% |    -0.44 | 40.27%     | ok               |
| VZ         |       84 | -19.34%  | 26.43%             | -31.67% |    -0.56 | 43.43%     | ok               |
| WFC        |       90 | -25.44%  | 48.75%             | -33.61% |    -0.48 | 48.42%     | ok               |
| WIF-USD    |       66 | -12.48%  | -88.35%            | -46.77% |     0.16 | 44.83%     | ok               |
| WMT        |       69 | 6.56%    | 82.23%             | -25.96% |     0.25 | 47.75%     | ok               |
| XBI        |       58 | -7.63%   | 60.66%             | -18.56% |    -0.12 | 35.44%     | ok               |
| XLB        |       67 | -16.72%  | 10.87%             | -22.10% |    -0.55 | 35.77%     | ok               |
| XLC        |       59 | -0.65%   | 35.52%             | -14.76% |     0.04 | 46.92%     | ok               |
| XLE        |       75 | 2.84%    | 40.50%             | -28.77% |     0.16 | 49.08%     | ok               |
| XLF        |       80 | -15.29%  | 31.29%             | -23.61% |    -0.54 | 47.59%     | ok               |
| XLI        |       88 | -11.28%  | 35.11%             | -23.06% |    -0.43 | 40.77%     | ok               |
| XLK        |       46 | 32.71%   | 61.45%             | -19.09% |     0.68 | 43.26%     | ok               |
| XLM-USD    |       75 | -33.78%  | -73.71%            | -54.58% |    -0.29 | 48.85%     | ok               |
| XLP        |       61 | 16.71%   | 11.48%             | -8.04%  |     0.8  | 40.43%     | ok               |
| XLU        |       75 | -7.51%   | 17.23%             | -20.87% |    -0.3  | 39.43%     | ok               |
| XLV        |       76 | -22.03%  | 21.08%             | -24.60% |    -1.01 | 37.27%     | ok               |
| XLY        |       84 | -11.16%  | 35.45%             | -23.77% |    -0.29 | 45.76%     | ok               |
| XOM        |       59 | 8.62%    | 37.26%             | -20.29% |     0.29 | 37.44%     | ok               |
| XRP-USD    |       70 | -15.54%  | -75.43%            | -32.02% |    -0.04 | 35.63%     | ok               |
| YFI-USD    |       74 | -47.50%  | -72.82%            | -55.52% |    -0.66 | 41.95%     | ok               |
| ZEC-USD    |       56 | 58.62%   | 2467.07%           | -60.82% |     0.64 | 33.52%     | ok               |

## AAPL Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -2.82%   | 59.38%             | -21.71% |     0.05 |       76 | 50.25%     | ok               |
|          15 | -7.88%   | 59.38%             | -23.82% |    -0.04 |       85 | 57.24%     | ok               |
|          30 | -9.66%   | 59.38%             | -20.65% |    -0.11 |       65 | 45.09%     | ok               |
|          35 | -10.95%  | 59.38%             | -22.04% |    -0.14 |       65 | 43.76%     | ok               |
|          25 | -12.49%  | 59.38%             | -22.37% |    -0.17 |       75 | 47.42%     | ok               |

## AAVE-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -7.95%   | -66.00%            | -43.61% |     0.14 |       49 | 34.29%     | ok               |
|          50 | -8.21%   | -66.00%            | -42.98% |     0.08 |       44 | 21.26%     | ok               |
|          15 | -24.10%  | -66.00%            | -55.30% |     0.04 |       78 | 56.13%     | ok               |
|          35 | -18.30%  | -66.00%            | -48.79% |     0.02 |       59 | 38.31%     | ok               |
|          45 | -19.15%  | -66.00%            | -46.87% |    -0.03 |       54 | 28.93%     | ok               |

## ABBV Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -9.80%   | 53.36%             | -28.51% |    -0.18 |       50 | 35.94%     | ok               |
|          20 | -15.05%  | 53.36%             | -28.73% |    -0.27 |       58 | 50.42%     | ok               |
|          25 | -15.15%  | 53.36%             | -30.04% |    -0.27 |       61 | 48.92%     | ok               |
|          30 | -18.66%  | 53.36%             | -30.52% |    -0.37 |       64 | 47.25%     | ok               |
|          40 | -17.82%  | 53.36%             | -27.36% |    -0.39 |       66 | 40.60%     | ok               |

## ADA-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -4.10%   | -83.73%            | -47.27% |     0.24 |       67 | 63.60%     | ok               |
|          35 | -11.01%  | -83.73%            | -44.07% |     0.08 |       66 | 40.61%     | ok               |
|          50 | -12.09%  | -83.73%            | -32.15% |    -0.03 |       48 | 21.26%     | ok               |
|          20 | -27.47%  | -83.73%            | -53.45% |    -0.04 |       87 | 56.90%     | ok               |
|          40 | -18.25%  | -83.73%            | -40.39% |    -0.05 |       62 | 35.06%     | ok               |

## ADBE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 23.53%   | -61.94%            | -29.07% |     0.45 |       55 | 57.07%     | ok               |
|          20 | 9.21%    | -61.94%            | -31.52% |     0.27 |       63 | 60.40%     | ok               |
|          15 | 6.38%    | -61.94%            | -34.98% |     0.24 |       64 | 62.90%     | ok               |
|          30 | 6.04%    | -61.94%            | -31.20% |     0.23 |       70 | 52.58%     | ok               |
|          35 | -2.94%   | -61.94%            | -34.68% |     0.08 |       71 | 44.93%     | ok               |

## AGG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -7.61%   | -4.02%             | -10.82% |    -1.2  |       66 | 34.94%     | ok               |
|          45 | -6.67%   | -4.02%             | -9.25%  |    -1.26 |       60 | 25.12%     | ok               |
|          35 | -8.35%   | -4.02%             | -11.21% |    -1.37 |       66 | 32.28%     | ok               |
|          50 | -6.14%   | -4.02%             | -8.22%  |    -1.5  |       64 | 18.30%     | ok               |
|          40 | -8.48%   | -4.02%             | -10.81% |    -1.54 |       64 | 29.12%     | ok               |

## ALGO-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 0.24%    | -54.85%            | -37.23% |     0.25 |       84 | 46.17%     | ok               |
|          30 | -9.62%   | -54.85%            | -39.38% |     0.13 |       84 | 41.38%     | ok               |
|          20 | -22.70%  | -54.85%            | -41.04% |     0    |       83 | 49.04%     | ok               |
|          15 | -26.18%  | -54.85%            | -48.16% |    -0.03 |       85 | 52.49%     | ok               |
|          35 | -37.99%  | -54.85%            | -57.29% |    -0.31 |       72 | 35.63%     | ok               |

## AMAT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -27.55%  | 52.78%             | -49.13% |    -0.11 |       70 | 58.07%     | ok               |
|          30 | -26.10%  | 52.78%             | -47.40% |    -0.11 |       71 | 49.58%     | ok               |
|          35 | -28.58%  | 52.78%             | -45.02% |    -0.16 |       73 | 47.09%     | ok               |
|          20 | -34.99%  | 52.78%             | -50.27% |    -0.23 |       74 | 54.58%     | ok               |
|          25 | -37.65%  | 52.78%             | -51.32% |    -0.28 |       73 | 52.58%     | ok               |

## AMD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 50.74%   | 247.01%            | -37.12% |     0.64 |       52 | 29.28%     | ok               |
|          40 | 21.92%   | 247.01%            | -38.64% |     0.41 |       58 | 34.94%     | ok               |
|          45 | 18.05%   | 247.01%            | -38.94% |     0.38 |       62 | 32.61%     | ok               |
|          35 | 11.80%   | 247.01%            | -38.64% |     0.32 |       66 | 36.44%     | ok               |
|          30 | -7.05%   | 247.01%            | -44.69% |     0.15 |       69 | 39.43%     | ok               |

## AMGN Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -1.64%   | 45.64%             | -26.89% |     0.07 |       68 | 56.74%     | ok               |
|          15 | -9.60%   | 45.64%             | -28.21% |    -0.09 |       65 | 61.23%     | ok               |
|          25 | -11.97%  | 45.64%             | -33.47% |    -0.17 |       63 | 53.74%     | ok               |
|          35 | -14.67%  | 45.64%             | -31.29% |    -0.24 |       71 | 47.42%     | ok               |
|          30 | -15.06%  | 45.64%             | -34.19% |    -0.25 |       73 | 51.41%     | ok               |

## AMZN Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -29.46%  | 63.96%             | -31.58% |    -0.94 |       52 | 27.45%     | ok               |
|          50 | -31.57%  | 63.96%             | -33.63% |    -1.16 |       48 | 20.97%     | ok               |
|          45 | -36.32%  | 63.96%             | -38.23% |    -1.3  |       52 | 24.29%     | ok               |
|          35 | -52.76%  | 63.96%             | -52.76% |    -1.6  |       71 | 31.61%     | ok               |
|          30 | -57.92%  | 63.96%             | -57.66% |    -1.73 |       84 | 37.10%     | ok               |

## APT-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 93.43%   | -92.79%            | -21.17% |     1.17 |       42 | 19.92%     | ok               |
|          35 | 33.96%   | -92.79%            | -47.74% |     0.54 |       70 | 38.89%     | ok               |
|          20 | 33.76%   | -92.79%            | -56.22% |     0.54 |       84 | 56.32%     | ok               |
|          45 | 30.62%   | -92.79%            | -45.93% |     0.53 |       60 | 26.44%     | ok               |
|          30 | 24.18%   | -92.79%            | -56.14% |     0.47 |       70 | 43.49%     | ok               |

## ARB-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 59.70%   | -76.71%            | -35.02% |     0.69 |       54 | 24.90%     | ok               |
|          50 | 43.79%   | -76.71%            | -35.02% |     0.59 |       42 | 18.20%     | ok               |
|          40 | 39.50%   | -76.71%            | -39.80% |     0.56 |       55 | 32.38%     | ok               |
|          35 | 24.44%   | -76.71%            | -45.41% |     0.46 |       71 | 36.59%     | ok               |
|          15 | 6.31%    | -76.71%            | -61.26% |     0.35 |       93 | 57.47%     | ok               |

## ARKK Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -15.20%  | 80.84%             | -37.76% |    -0.08 |       89 | 54.74%     | ok               |
|          20 | -20.83%  | 80.84%             | -35.46% |    -0.2  |       84 | 49.75%     | ok               |
|          30 | -28.94%  | 80.84%             | -33.18% |    -0.41 |       84 | 43.43%     | ok               |
|          25 | -36.57%  | 80.84%             | -39.72% |    -0.57 |       94 | 45.76%     | ok               |
|          35 | -33.92%  | 80.84%             | -37.69% |    -0.58 |       94 | 39.43%     | ok               |

## ATOM-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -20.93%  | -79.29%            | -52.10% |    -0.01 |       76 | 68.20%     | ok               |
|          20 | -41.47%  | -79.29%            | -58.44% |    -0.36 |       90 | 58.62%     | ok               |
|          25 | -52.71%  | -79.29%            | -58.12% |    -0.66 |       84 | 52.87%     | ok               |
|          35 | -53.55%  | -79.29%            | -59.03% |    -0.8  |       68 | 40.80%     | ok               |
|          45 | -51.69%  | -79.29%            | -54.63% |    -0.84 |       66 | 30.46%     | ok               |

## AVAX-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 39.85%   | -77.14%            | -22.06% |     0.72 |       32 | 15.71%     | ok               |
|          40 | -1.98%   | -77.14%            | -26.35% |     0.13 |       42 | 26.05%     | ok               |
|          45 | -3.91%   | -77.14%            | -28.62% |     0.09 |       36 | 22.03%     | ok               |
|          15 | -23.41%  | -77.14%            | -43.91% |    -0.05 |       75 | 52.87%     | ok               |
|          35 | -16.87%  | -77.14%            | -33.05% |    -0.07 |       54 | 32.38%     | ok               |

## AVGO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -10.84%  | 170.13%            | -46.82% |     0.06 |       75 | 49.25%     | ok               |
|          30 | -14.61%  | 170.13%            | -46.33% |    -0.02 |       68 | 38.94%     | ok               |
|          25 | -15.59%  | 170.13%            | -46.93% |    -0.03 |       72 | 41.76%     | ok               |
|          20 | -18.43%  | 170.13%            | -47.42% |    -0.05 |       77 | 45.26%     | ok               |
|          50 | -20.70%  | 170.13%            | -45.76% |    -0.14 |       58 | 27.12%     | ok               |

## BA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 52.91%   | -4.90%             | -18.09% |     0.86 |       60 | 49.92%     | ok               |
|          25 | 48.56%   | -4.90%             | -26.02% |     0.77 |       59 | 56.74%     | ok               |
|          50 | 32.61%   | -4.90%             | -13.34% |     0.75 |       48 | 35.94%     | ok               |
|          20 | 39.49%   | -4.90%             | -26.02% |     0.66 |       61 | 59.73%     | ok               |
|          40 | 32.70%   | -4.90%             | -23.87% |     0.64 |       50 | 44.93%     | ok               |

## BAC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 8.23%    | 22.22%             | -16.35% |     0.28 |       88 | 56.57%     | ok               |
|          35 | 6.05%    | 22.22%             | -20.80% |     0.24 |       74 | 45.09%     | ok               |
|          45 | 3.48%    | 22.22%             | -14.12% |     0.17 |       54 | 34.44%     | ok               |
|          25 | 2.29%    | 22.22%             | -21.11% |     0.14 |       88 | 53.91%     | ok               |
|          15 | 1.00%    | 22.22%             | -20.55% |     0.11 |       93 | 61.56%     | ok               |

## BCH-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -8.63%   | -66.56%            | -45.51% |     0.14 |       84 | 54.41%     | ok               |
|          20 | -17.56%  | -66.56%            | -45.81% |     0.03 |       78 | 50.77%     | ok               |
|          25 | -25.83%  | -66.56%            | -51.26% |    -0.09 |       80 | 46.93%     | ok               |
|          35 | -25.77%  | -66.56%            | -57.74% |    -0.12 |       74 | 41.00%     | ok               |
|          30 | -29.58%  | -66.56%            | -54.03% |    -0.16 |       84 | 45.02%     | ok               |

## BITO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 32.07%   | -67.19%            | -26.27% |     0.56 |       56 | 28.95%     | ok               |
|          30 | 35.17%   | -67.19%            | -31.98% |     0.54 |       74 | 42.60%     | ok               |
|          35 | 24.73%   | -67.19%            | -32.97% |     0.45 |       68 | 38.77%     | ok               |
|          20 | 23.20%   | -67.19%            | -30.72% |     0.42 |       80 | 47.09%     | ok               |
|          25 | 17.59%   | -67.19%            | -29.62% |     0.37 |       80 | 45.26%     | ok               |

## BLK Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | -8.13%   | 31.25%             | -20.79% |    -0.16 |       88 | 40.27%     | ok               |
|          25 | -13.29%  | 31.25%             | -24.62% |    -0.28 |       77 | 47.75%     | ok               |
|          20 | -14.54%  | 31.25%             | -23.34% |    -0.31 |       84 | 50.08%     | ok               |
|          30 | -15.54%  | 31.25%             | -26.90% |    -0.37 |       81 | 45.09%     | ok               |
|          40 | -15.99%  | 31.25%             | -23.13% |    -0.44 |       82 | 35.44%     | ok               |

## BND Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -8.39%   | -4.00%             | -11.48% |    -1.32 |       74 | 35.77%     | ok               |
|          20 | -8.96%   | -4.00%             | -11.86% |    -1.33 |       74 | 41.60%     | ok               |
|          40 | -7.85%   | -4.00%             | -11.41% |    -1.35 |       66 | 30.78%     | ok               |
|          25 | -9.10%   | -4.00%             | -12.32% |    -1.4  |       78 | 38.94%     | ok               |
|          35 | -9.02%   | -4.00%             | -12.18% |    -1.47 |       74 | 33.61%     | ok               |

## BONK-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 53.05%   | -93.79%            | -27.05% |     0.78 |       40 | 17.43%     | ok               |
|          15 | -8.63%   | -93.79%            | -52.11% |     0.23 |       68 | 59.77%     | ok               |
|          40 | -6.24%   | -93.79%            | -40.46% |     0.13 |       54 | 32.95%     | ok               |
|          45 | -5.24%   | -93.79%            | -37.31% |     0.11 |       60 | 23.56%     | ok               |
|          35 | -16.81%  | -93.79%            | -46.22% |     0.02 |       58 | 38.51%     | ok               |

## BTC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 69.99%   | -56.45%            | -21.12% |     1.08 |       60 | 42.53%     | ok               |
|          40 | 47.73%   | -56.45%            | -17.26% |     0.87 |       52 | 35.82%     | ok               |
|          45 | 25.38%   | -56.45%            | -18.66% |     0.58 |       42 | 30.08%     | ok               |
|          30 | 26.80%   | -56.45%            | -22.34% |     0.54 |       72 | 48.66%     | ok               |
|          15 | 7.98%    | -56.45%            | -29.40% |     0.28 |       88 | 67.43%     | ok               |

## C Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -13.55%  | 90.78%             | -19.01% |    -0.33 |       68 | 30.28%     | ok               |
|          25 | -26.82%  | 90.78%             | -33.88% |    -0.52 |       69 | 49.75%     | ok               |
|          40 | -22.26%  | 90.78%             | -27.73% |    -0.52 |       70 | 38.77%     | ok               |
|          45 | -21.75%  | 90.78%             | -25.93% |    -0.55 |       78 | 35.77%     | ok               |
|          30 | -28.79%  | 90.78%             | -32.53% |    -0.58 |       77 | 47.25%     | ok               |

## CAT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 60.93%   | 70.79%             | -17.59% |     0.85 |       60 | 52.91%     | ok               |
|          15 | 61.50%   | 70.79%             | -17.88% |     0.83 |       62 | 60.90%     | ok               |
|          30 | 51.76%   | 70.79%             | -18.46% |     0.76 |       66 | 50.42%     | ok               |
|          20 | 50.81%   | 70.79%             | -17.74% |     0.75 |       64 | 55.57%     | ok               |
|          35 | 48.01%   | 70.79%             | -19.47% |     0.74 |       60 | 43.93%     | ok               |

## CL Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 12.70%   | -8.29%             | -10.72% |     0.48 |       38 | 24.63%     | ok               |
|          45 | 8.47%    | -8.29%             | -10.96% |     0.34 |       40 | 27.79%     | ok               |
|          30 | 6.47%    | -8.29%             | -14.32% |     0.26 |       58 | 38.94%     | ok               |
|          40 | 3.30%    | -8.29%             | -15.09% |     0.17 |       46 | 30.62%     | ok               |
|          35 | 2.38%    | -8.29%             | -15.39% |     0.14 |       58 | 35.27%     | ok               |

## CMCSA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -38.66%  | -25.78%            | -42.32% |    -0.81 |       94 | 62.23%     | ok               |
|          50 | -26.47%  | -25.78%            | -29.65% |    -0.93 |       56 | 18.14%     | ok               |
|          30 | -40.94%  | -25.78%            | -47.27% |    -1.01 |       88 | 47.42%     | ok               |
|          35 | -39.50%  | -25.78%            | -47.72% |    -1.03 |      100 | 41.76%     | ok               |
|          45 | -31.21%  | -25.78%            | -36.53% |    -1.04 |       70 | 22.80%     | ok               |

## COMP-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -15.94%  | -78.53%            | -52.17% |     0.08 |       95 | 46.55%     | ok               |
|          50 | -19.07%  | -78.53%            | -44.44% |    -0.11 |       44 | 20.31%     | ok               |
|          25 | -34.72%  | -78.53%            | -62.17% |    -0.16 |      100 | 55.17%     | ok               |
|          20 | -39.05%  | -78.53%            | -62.86% |    -0.21 |      106 | 62.07%     | ok               |
|          15 | -49.77%  | -78.53%            | -69.21% |    -0.35 |      105 | 67.24%     | ok               |

## COP Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -12.79%  | 27.82%             | -37.53% |    -0.13 |       68 | 44.43%     | ok               |
|          50 | -10.79%  | 27.82%             | -35.15% |    -0.14 |       48 | 30.95%     | ok               |
|          35 | -13.44%  | 27.82%             | -39.93% |    -0.15 |       67 | 41.26%     | ok               |
|          45 | -17.25%  | 27.82%             | -40.25% |    -0.27 |       60 | 34.78%     | ok               |
|          40 | -22.47%  | 27.82%             | -46.32% |    -0.39 |       66 | 37.94%     | ok               |

## COST Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 19.51%   | 25.54%             | -24.32% |     0.59 |       60 | 49.08%     | ok               |
|          25 | 13.41%   | 25.54%             | -24.93% |     0.44 |       59 | 46.09%     | ok               |
|          15 | 9.35%    | 25.54%             | -27.30% |     0.32 |       62 | 52.41%     | ok               |
|          35 | 5.03%    | 25.54%             | -30.16% |     0.22 |       58 | 39.77%     | ok               |
|          30 | 1.63%    | 25.54%             | -31.32% |     0.12 |       58 | 42.60%     | ok               |

## CRM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 8.36%    | -38.60%            | -47.54% |     0.26 |       84 | 60.90%     | ok               |
|          25 | 3.18%    | -38.60%            | -38.49% |     0.19 |       64 | 52.08%     | ok               |
|          30 | 2.00%    | -38.60%            | -34.87% |     0.17 |       65 | 50.08%     | ok               |
|          20 | 0.65%    | -38.60%            | -45.74% |     0.16 |       66 | 54.41%     | ok               |
|          35 | -0.83%   | -38.60%            | -25.04% |     0.12 |       66 | 44.09%     | ok               |

## CRV-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 63.81%   | -86.44%            | -39.04% |     0.73 |       66 | 35.63%     | ok               |
|          35 | 51.14%   | -86.44%            | -37.68% |     0.67 |       60 | 30.46%     | ok               |
|          40 | 40.06%   | -86.44%            | -33.08% |     0.59 |       50 | 27.01%     | ok               |
|          25 | 31.46%   | -86.44%            | -45.87% |     0.51 |       69 | 40.42%     | ok               |
|          20 | 27.72%   | -86.44%            | -48.46% |     0.48 |       73 | 44.25%     | ok               |

## CSCO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 34.66%   | 199.76%            | -25.12% |     0.68 |       62 | 41.60%     | ok               |
|          45 | 28.86%   | 199.76%            | -26.10% |     0.58 |       57 | 44.26%     | ok               |
|          20 | 19.61%   | 199.76%            | -32.07% |     0.42 |       73 | 57.40%     | ok               |
|          25 | 16.91%   | 199.76%            | -33.10% |     0.39 |       65 | 54.91%     | ok               |
|          30 | 16.59%   | 199.76%            | -32.54% |     0.38 |       65 | 53.91%     | ok               |

## CVX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -15.40%  | 47.50%             | -27.34% |    -0.36 |       81 | 39.77%     | ok               |
|          25 | -18.16%  | 47.50%             | -24.59% |    -0.39 |       79 | 48.09%     | ok               |
|          45 | -16.52%  | 47.50%             | -28.83% |    -0.41 |       73 | 36.27%     | ok               |
|          35 | -17.71%  | 47.50%             | -28.85% |    -0.41 |       75 | 41.76%     | ok               |
|          50 | -15.05%  | 47.50%             | -30.69% |    -0.43 |       64 | 31.61%     | ok               |

## DASH-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 116.04%  | 67.44%             | -43.46% |     0.88 |       40 | 16.28%     | ok               |
|          40 | 72.80%   | 67.44%             | -42.64% |     0.69 |       52 | 24.90%     | ok               |
|          45 | 51.47%   | 67.44%             | -46.93% |     0.6  |       46 | 19.35%     | ok               |
|          25 | -5.92%   | 67.44%             | -64.14% |     0.36 |       69 | 32.57%     | ok               |
|          30 | -15.02%  | 67.44%             | -64.43% |     0.29 |       61 | 29.89%     | ok               |

## DBC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -0.77%   | 24.59%             | -24.42% |     0.05 |       83 | 43.76%     | ok               |
|          25 | -5.63%   | 24.59%             | -23.98% |    -0.11 |       70 | 38.44%     | ok               |
|          20 | -5.80%   | 24.59%             | -24.08% |    -0.12 |       75 | 40.77%     | ok               |
|          30 | -7.86%   | 24.59%             | -23.76% |    -0.2  |       68 | 36.11%     | ok               |
|          50 | -7.56%   | 24.59%             | -18.84% |    -0.23 |       50 | 25.96%     | ok               |

## DE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -8.66%   | 79.78%             | -24.09% |    -0.08 |       74 | 45.26%     | ok               |
|          45 | -7.89%   | 79.78%             | -20.35% |    -0.1  |       60 | 33.78%     | ok               |
|          30 | -10.73%  | 79.78%             | -24.72% |    -0.13 |       76 | 42.43%     | ok               |
|          20 | -12.52%  | 79.78%             | -27.75% |    -0.16 |       70 | 48.59%     | ok               |
|          50 | -10.48%  | 79.78%             | -20.69% |    -0.19 |       64 | 29.95%     | ok               |

## DIA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -10.84%  | 26.43%             | -14.10% |    -0.56 |       68 | 42.26%     | ok               |
|          35 | -11.21%  | 26.43%             | -17.94% |    -0.61 |       70 | 37.77%     | ok               |
|          30 | -12.33%  | 26.43%             | -16.71% |    -0.66 |       72 | 40.77%     | ok               |
|          20 | -15.05%  | 26.43%             | -16.73% |    -0.77 |       74 | 45.59%     | ok               |
|          40 | -14.42%  | 26.43%             | -19.39% |    -0.85 |       74 | 34.44%     | ok               |

## DIS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 53.93%   | 56.89%             | -10.17% |     1.4  |       52 | 32.45%     | ok               |
|          40 | 27.03%   | 56.89%             | -18.75% |     0.64 |       63 | 39.93%     | ok               |
|          45 | 21.22%   | 56.89%             | -16.54% |     0.56 |       53 | 35.77%     | ok               |
|          35 | 11.58%   | 56.89%             | -25.30% |     0.34 |       71 | 45.76%     | ok               |
|          15 | 7.26%    | 56.89%             | -32.73% |     0.24 |       79 | 58.07%     | ok               |

## DOGE-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -19.80%  | -78.66%            | -50.64% |     0.03 |       79 | 61.69%     | ok               |
|          20 | -24.15%  | -78.66%            | -50.74% |    -0.05 |       80 | 55.75%     | ok               |
|          50 | -19.17%  | -78.66%            | -40.42% |    -0.14 |       54 | 17.24%     | ok               |
|          25 | -35.43%  | -78.66%            | -48.39% |    -0.26 |       73 | 51.34%     | ok               |
|          30 | -37.95%  | -78.66%            | -53.42% |    -0.34 |       71 | 44.83%     | ok               |

## DOT-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -50.41%  | -86.14%            | -71.73% |    -0.29 |       73 | 56.70%     | ok               |
|          20 | -56.14%  | -86.14%            | -64.73% |    -0.51 |       83 | 51.72%     | ok               |
|          30 | -53.62%  | -86.14%            | -62.05% |    -0.53 |       82 | 42.15%     | ok               |
|          50 | -41.38%  | -86.14%            | -51.97% |    -0.61 |       54 | 19.73%     | ok               |
|          40 | -46.12%  | -86.14%            | -53.38% |    -0.61 |       58 | 29.69%     | ok               |

## DXY-INDEX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 2.66%    | 1.20%              | -5.09%  |     0.44 |       40 | 36.58%     | ok               |
|          40 | 0.58%    | 1.20%              | -6.56%  |     0.1  |       66 | 52.38%     | ok               |
|          45 | 0.18%    | 1.20%              | -6.69%  |     0.04 |       64 | 43.29%     | ok               |
|          15 | -0.98%   | 1.20%              | -11.14% |    -0.07 |       84 | 76.19%     | ok               |
|          30 | -1.72%   | 1.20%              | -9.30%  |    -0.19 |       74 | 62.55%     | ok               |

## EEM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 3.93%    | 34.76%             | -25.36% |     0.18 |       64 | 44.76%     | ok               |
|          15 | 0.19%    | 34.76%             | -26.18% |     0.09 |       68 | 48.42%     | ok               |
|          25 | -1.15%   | 34.76%             | -24.81% |     0.05 |       66 | 43.09%     | ok               |
|          30 | -2.87%   | 34.76%             | -23.46% |     0    |       68 | 41.43%     | ok               |
|          35 | -8.04%   | 34.76%             | -23.84% |    -0.15 |       70 | 38.94%     | ok               |

## EFA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -2.45%   | 29.10%             | -10.10% |    -0.03 |       59 | 48.92%     | ok               |
|          20 | -9.28%   | 29.10%             | -13.28% |    -0.34 |       69 | 46.09%     | ok               |
|          25 | -10.39%  | 29.10%             | -12.93% |    -0.41 |       68 | 42.10%     | ok               |
|          30 | -10.52%  | 29.10%             | -14.87% |    -0.43 |       64 | 38.10%     | ok               |
|          40 | -11.21%  | 29.10%             | -14.49% |    -0.5  |       56 | 33.44%     | ok               |

## EOG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | -12.23%  | 17.88%             | -34.41% |    -0.21 |       44 | 29.45%     | ok               |
|          40 | -16.35%  | 17.88%             | -36.18% |    -0.31 |       58 | 32.78%     | ok               |
|          35 | -20.89%  | 17.88%             | -38.79% |    -0.42 |       67 | 36.77%     | ok               |
|          50 | -19.41%  | 17.88%             | -35.63% |    -0.43 |       46 | 27.12%     | ok               |
|          30 | -26.88%  | 17.88%             | -42.81% |    -0.55 |       71 | 40.60%     | ok               |

## ETC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | -4.83%   | -77.86%            | -38.54% |     0.09 |       50 | 32.18%     | ok               |
|          30 | -10.01%  | -77.86%            | -40.14% |     0.02 |       58 | 35.63%     | ok               |
|          40 | -16.45%  | -77.86%            | -32.84% |    -0.16 |       52 | 25.86%     | ok               |
|          50 | -15.12%  | -77.86%            | -30.03% |    -0.19 |       30 | 16.67%     | ok               |
|          45 | -19.59%  | -77.86%            | -28.67% |    -0.25 |       36 | 20.31%     | ok               |

## ETH-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 50.46%   | -56.50%            | -30.11% |     0.7  |       65 | 46.17%     | ok               |
|          30 | 25.04%   | -56.50%            | -32.89% |     0.47 |       67 | 54.41%     | ok               |
|          40 | 20.38%   | -56.50%            | -33.11% |     0.43 |       64 | 37.93%     | ok               |
|          25 | 9.25%    | -56.50%            | -40.90% |     0.31 |       67 | 59.20%     | ok               |
|          50 | 9.10%    | -56.50%            | -31.32% |     0.29 |       66 | 27.20%     | ok               |

## EWJ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -16.74%  | 37.01%             | -24.16% |    -0.48 |       60 | 39.77%     | ok               |
|          15 | -21.27%  | 37.01%             | -25.52% |    -0.6  |       72 | 43.09%     | ok               |
|          25 | -20.45%  | 37.01%             | -22.84% |    -0.63 |       64 | 38.27%     | ok               |
|          30 | -20.93%  | 37.01%             | -22.49% |    -0.69 |       68 | 36.27%     | ok               |
|          35 | -24.87%  | 37.01%             | -25.03% |    -0.87 |       70 | 34.11%     | ok               |

## FCX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 13.07%   | 21.91%             | -29.27% |     0.32 |       50 | 34.61%     | ok               |
|          50 | 4.85%    | 21.91%             | -26.57% |     0.22 |       54 | 31.45%     | ok               |
|          40 | -3.05%   | 21.91%             | -38.61% |     0.11 |       62 | 38.60%     | ok               |
|          30 | -25.84%  | 21.91%             | -47.41% |    -0.21 |       72 | 47.42%     | ok               |
|          35 | -24.70%  | 21.91%             | -47.29% |    -0.21 |       73 | 44.26%     | ok               |

## FET-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 62.51%   | -89.61%            | -59.58% |     0.68 |       70 | 61.30%     | ok               |
|          20 | -24.53%  | -89.61%            | -66.17% |     0.08 |       86 | 56.51%     | ok               |
|          25 | -27.66%  | -89.61%            | -65.31% |     0.03 |       83 | 51.15%     | ok               |
|          30 | -40.60%  | -89.61%            | -66.52% |    -0.17 |       81 | 46.36%     | ok               |
|          45 | -43.97%  | -89.61%            | -51.74% |    -0.52 |       54 | 22.61%     | ok               |

## FIL-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 7.14%    | -82.35%            | -58.54% |     0.3  |       59 | 38.12%     | ok               |
|          25 | -14.57%  | -82.35%            | -70.65% |     0.11 |       76 | 42.72%     | ok               |
|          40 | -10.46%  | -82.35%            | -57.60% |     0.08 |       46 | 29.12%     | ok               |
|          15 | -21.33%  | -82.35%            | -71.48% |     0.06 |       95 | 53.64%     | ok               |
|          35 | -15.08%  | -82.35%            | -61.90% |     0.03 |       56 | 32.57%     | ok               |

## FXI Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 1.12%    | 23.38%             | -21.68% |     0.12 |       53 | 39.27%     | ok               |
|          25 | -1.92%   | 23.38%             | -22.57% |     0.04 |       54 | 35.77%     | ok               |
|          20 | -2.07%   | 23.38%             | -24.53% |     0.04 |       50 | 37.27%     | ok               |
|          30 | -2.30%   | 23.38%             | -23.91% |     0.03 |       50 | 34.11%     | ok               |
|          35 | -7.93%   | 23.38%             | -27.53% |    -0.12 |       52 | 30.95%     | ok               |

## GDX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -0.19%   | 108.38%            | -34.29% |     0.14 |       64 | 43.09%     | ok               |
|          40 | 0.45%    | 108.38%            | -34.42% |     0.14 |       62 | 37.44%     | ok               |
|          35 | -5.36%   | 108.38%            | -38.67% |     0.05 |       70 | 40.10%     | ok               |
|          20 | -9.04%   | 108.38%            | -37.00% |     0.03 |       86 | 49.75%     | ok               |
|          45 | -12.77%  | 108.38%            | -37.53% |    -0.1  |       58 | 35.27%     | ok               |

## GDXJ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -20.43%  | 110.59%            | -38.72% |    -0.1  |       74 | 50.92%     | ok               |
|          30 | -24.08%  | 110.59%            | -37.37% |    -0.21 |       68 | 43.09%     | ok               |
|          35 | -26.39%  | 110.59%            | -39.40% |    -0.26 |       70 | 40.77%     | ok               |
|          25 | -30.04%  | 110.59%            | -42.08% |    -0.29 |       73 | 46.42%     | ok               |
|          40 | -29.20%  | 110.59%            | -47.30% |    -0.35 |       64 | 38.27%     | ok               |

## GE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 7.10%    | 112.20%            | -21.25% |     0.25 |       60 | 33.78%     | ok               |
|          45 | -6.21%   | 112.20%            | -21.88% |    -0.03 |       74 | 36.94%     | ok               |
|          20 | -17.30%  | 112.20%            | -31.72% |    -0.21 |       78 | 53.91%     | ok               |
|          25 | -19.49%  | 112.20%            | -33.61% |    -0.27 |       81 | 51.58%     | ok               |
|          40 | -17.27%  | 112.20%            | -27.75% |    -0.27 |       78 | 39.10%     | ok               |

## GLD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 13.59%   | 43.85%             | -18.29% |     0.39 |       52 | 46.92%     | ok               |
|          20 | 11.64%   | 43.85%             | -20.12% |     0.35 |       57 | 48.59%     | ok               |
|          30 | 10.52%   | 43.85%             | -19.12% |     0.33 |       50 | 45.26%     | ok               |
|          35 | 7.84%    | 43.85%             | -20.46% |     0.27 |       50 | 42.60%     | ok               |
|          15 | 2.62%    | 43.85%             | -23.50% |     0.15 |       61 | 52.41%     | ok               |

## GOOGL Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 77.94%   | 74.07%             | -14.60% |     1.14 |       55 | 50.92%     | ok               |
|          35 | 72.28%   | 74.07%             | -17.38% |     1.12 |       57 | 44.43%     | ok               |
|          20 | 72.37%   | 74.07%             | -14.60% |     1.07 |       63 | 52.91%     | ok               |
|          30 | 69.65%   | 74.07%             | -15.14% |     1.07 |       53 | 48.25%     | ok               |
|          45 | 60.27%   | 74.07%             | -11.66% |     1.07 |       48 | 36.94%     | ok               |

## GRT-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 155.86%  | -86.73%            | -35.73% |     1.12 |       68 | 61.49%     | ok               |
|          25 | 115.83%  | -86.73%            | -35.82% |     0.99 |       76 | 50.38%     | ok               |
|          20 | 109.79%  | -86.73%            | -37.63% |     0.95 |       78 | 54.60%     | ok               |
|          30 | 90.01%   | -86.73%            | -31.63% |     0.89 |       73 | 44.06%     | ok               |
|          35 | 80.86%   | -86.73%            | -28.36% |     0.86 |       62 | 38.51%     | ok               |

## GS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 28.27%   | 65.35%             | -20.73% |     0.59 |       68 | 55.24%     | ok               |
|          20 | 23.96%   | 65.35%             | -15.52% |     0.55 |       64 | 51.75%     | ok               |
|          25 | 20.80%   | 65.35%             | -15.85% |     0.5  |       68 | 50.08%     | ok               |
|          35 | 19.25%   | 65.35%             | -14.82% |     0.49 |       66 | 44.43%     | ok               |
|          30 | 17.55%   | 65.35%             | -13.05% |     0.45 |       68 | 47.42%     | ok               |

## HBAR-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -30.92%  | -55.47%            | -58.64% |    -0.28 |       62 | 56.60%     | ok               |
|          45 | -26.35%  | -55.47%            | -49.09% |    -0.36 |       30 | 25.22%     | ok               |
|          40 | -27.95%  | -55.47%            | -51.16% |    -0.38 |       34 | 30.21%     | ok               |
|          20 | -37.81%  | -55.47%            | -63.19% |    -0.44 |       65 | 51.32%     | ok               |
|          35 | -31.95%  | -55.47%            | -56.01% |    -0.46 |       32 | 34.60%     | ok               |

## HD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 11.99%   | -6.85%             | -13.34% |     0.41 |       48 | 29.12%     | ok               |
|          40 | 12.62%   | -6.85%             | -14.18% |     0.41 |       72 | 34.94%     | ok               |
|          30 | 12.93%   | -6.85%             | -17.15% |     0.38 |       65 | 44.76%     | ok               |
|          25 | 11.99%   | -6.85%             | -17.56% |     0.36 |       69 | 46.59%     | ok               |
|          35 | 10.87%   | -6.85%             | -17.48% |     0.35 |       70 | 40.27%     | ok               |

## HON Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -11.90%  | 18.07%             | -22.34% |    -0.32 |       62 | 29.62%     | ok               |
|          45 | -17.16%  | 18.07%             | -25.07% |    -0.47 |       62 | 33.61%     | ok               |
|          30 | -28.46%  | 18.07%             | -34.46% |    -0.73 |       86 | 50.92%     | ok               |
|          35 | -27.39%  | 18.07%             | -32.56% |    -0.74 |       84 | 46.09%     | ok               |
|          40 | -31.12%  | 18.07%             | -35.04% |    -0.91 |       76 | 38.27%     | ok               |

## HYG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -5.30%   | -2.44%             | -8.34%  |    -0.62 |       70 | 32.95%     | ok               |
|          45 | -6.71%   | -2.44%             | -9.17%  |    -0.82 |       70 | 29.45%     | ok               |
|          25 | -7.70%   | -2.44%             | -12.06% |    -0.85 |       89 | 41.43%     | ok               |
|          15 | -8.14%   | -2.44%             | -11.92% |    -0.86 |       98 | 48.09%     | ok               |
|          35 | -7.44%   | -2.44%             | -9.81%  |    -0.87 |       83 | 35.27%     | ok               |

## IBIT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 127.38%  | -28.18%            | -19.20% |     1.25 |       48 | 45.79%     | ok               |
|          45 | 96.99%   | -28.18%            | -17.37% |     1.21 |       40 | 27.84%     | ok               |
|          50 | 88.11%   | -28.18%            | -17.37% |     1.18 |       34 | 25.09%     | ok               |
|          30 | 103.88%  | -28.18%            | -18.95% |     1.17 |       46 | 38.10%     | ok               |
|          40 | 89.84%   | -28.18%            | -22.57% |     1.12 |       42 | 31.68%     | ok               |

## IBM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -16.37%  | 48.27%             | -51.25% |    -0.08 |       89 | 62.40%     | ok               |
|          35 | -16.32%  | 48.27%             | -47.14% |    -0.12 |       71 | 46.92%     | ok               |
|          30 | -22.89%  | 48.27%             | -51.45% |    -0.23 |       75 | 50.42%     | ok               |
|          50 | -24.76%  | 48.27%             | -45.97% |    -0.31 |       46 | 34.44%     | ok               |
|          20 | -28.79%  | 48.27%             | -55.94% |    -0.31 |       77 | 55.24%     | ok               |

## ICP-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 17.27%   | -73.65%            | -46.03% |     0.41 |       64 | 38.89%     | ok               |
|          35 | 8.39%    | -73.65%            | -51.96% |     0.31 |       62 | 34.10%     | ok               |
|          40 | 8.41%    | -73.65%            | -46.01% |     0.31 |       58 | 30.08%     | ok               |
|          20 | -29.83%  | -73.65%            | -69.58% |     0.03 |       81 | 46.93%     | ok               |
|          15 | -33.17%  | -73.65%            | -65.95% |     0.01 |       77 | 51.53%     | ok               |

## IEF Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -5.69%   | -5.95%             | -9.87%  |    -0.66 |       76 | 42.43%     | ok               |
|          15 | -6.93%   | -5.95%             | -10.47% |    -0.79 |       76 | 44.26%     | ok               |
|          40 | -7.09%   | -5.95%             | -10.33% |    -1.02 |       64 | 27.79%     | ok               |
|          45 | -7.03%   | -5.95%             | -10.04% |    -1.05 |       62 | 24.63%     | ok               |
|          35 | -8.33%   | -5.95%             | -11.24% |    -1.14 |       74 | 31.61%     | ok               |

## IEMG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 2.91%    | 30.82%             | -24.01% |     0.16 |       62 | 43.93%     | ok               |
|          20 | 1.65%    | 30.82%             | -25.01% |     0.12 |       58 | 45.76%     | ok               |
|          30 | -0.42%   | 30.82%             | -24.91% |     0.06 |       63 | 41.43%     | ok               |
|          35 | -3.24%   | 30.82%             | -22.99% |    -0.02 |       66 | 39.43%     | ok               |
|          15 | -6.06%   | 30.82%             | -27.20% |    -0.08 |       65 | 49.58%     | ok               |

## INJ-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 33.17%   | -63.89%            | -27.40% |     0.53 |       44 | 31.99%     | ok               |
|          35 | 25.36%   | -63.89%            | -39.77% |     0.46 |       54 | 35.06%     | ok               |
|          45 | 18.55%   | -63.89%            | -32.33% |     0.4  |       50 | 26.63%     | ok               |
|          30 | -7.11%   | -63.89%            | -58.11% |     0.18 |       55 | 37.93%     | ok               |
|          25 | -13.86%  | -63.89%            | -55.46% |     0.12 |       61 | 41.38%     | ok               |

## INTC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 50.96%   | 176.09%            | -47.91% |     0.61 |       60 | 34.61%     | ok               |
|          50 | 46.27%   | 176.09%            | -46.91% |     0.58 |       64 | 30.78%     | ok               |
|          20 | 12.13%   | 176.09%            | -51.27% |     0.35 |       82 | 55.24%     | ok               |
|          25 | 12.01%   | 176.09%            | -55.20% |     0.35 |       81 | 51.08%     | ok               |
|          15 | 9.10%    | 176.09%            | -52.37% |     0.34 |       76 | 58.40%     | ok               |

## INTU Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 8.73%    | -55.97%            | -29.42% |     0.27 |       65 | 26.96%     | ok               |
|          45 | 3.87%    | -55.97%            | -31.81% |     0.18 |       61 | 31.11%     | ok               |
|          35 | 2.07%    | -55.97%            | -38.72% |     0.16 |       67 | 40.27%     | ok               |
|          15 | -2.45%   | -55.97%            | -35.59% |     0.11 |       82 | 55.91%     | ok               |
|          25 | -2.99%   | -55.97%            | -31.84% |     0.09 |       70 | 49.75%     | ok               |

## ITA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 6.81%    | 60.89%             | -20.49% |     0.28 |       64 | 33.11%     | ok               |
|          15 | 0.83%    | 60.89%             | -26.15% |     0.11 |       71 | 57.57%     | ok               |
|          40 | 0.70%    | 60.89%             | -20.35% |     0.09 |       64 | 37.77%     | ok               |
|          30 | 0.49%    | 60.89%             | -22.75% |     0.09 |       70 | 45.09%     | ok               |
|          45 | -1.58%   | 60.89%             | -21.07% |     0.01 |       66 | 35.44%     | ok               |

## IWM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd    |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:-------|---------:|---------:|:-----------|:-----------------|
|          25 | 18.90%   | 26.85%             | -8.02% |     0.72 |       58 | 35.27%     | ok               |
|          40 | 12.85%   | 26.85%             | -9.74% |     0.6  |       46 | 27.45%     | ok               |
|          30 | 14.43%   | 26.85%             | -8.62% |     0.59 |       58 | 32.95%     | ok               |
|          35 | 13.66%   | 26.85%             | -8.62% |     0.58 |       52 | 30.62%     | ok               |
|          50 | 9.52%    | 26.85%             | -8.54% |     0.49 |       40 | 22.96%     | ok               |

## JNJ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 17.16%   | 60.98%             | -10.97% |     0.72 |       36 | 31.45%     | ok               |
|          15 | 8.50%    | 60.98%             | -17.81% |     0.34 |       64 | 53.91%     | ok               |
|          45 | 6.07%    | 60.98%             | -11.92% |     0.29 |       46 | 34.44%     | ok               |
|          30 | 4.38%    | 60.98%             | -17.07% |     0.21 |       72 | 45.59%     | ok               |
|          40 | 3.90%    | 60.98%             | -15.00% |     0.2  |       58 | 39.10%     | ok               |

## JPM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -5.13%   | 51.04%             | -18.48% |    -0.14 |       50 | 30.12%     | ok               |
|          20 | -18.89%  | 51.04%             | -33.59% |    -0.39 |       88 | 49.75%     | ok               |
|          45 | -14.32%  | 51.04%             | -23.78% |    -0.44 |       54 | 33.11%     | ok               |
|          40 | -21.83%  | 51.04%             | -28.47% |    -0.67 |       68 | 36.77%     | ok               |
|          15 | -30.13%  | 51.04%             | -37.86% |    -0.68 |      105 | 57.40%     | ok               |

## KO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 17.76%   | 36.93%             | -8.64%  |     0.65 |       58 | 38.94%     | ok               |
|          40 | 14.85%   | 36.93%             | -9.28%  |     0.59 |       60 | 34.11%     | ok               |
|          35 | 13.95%   | 36.93%             | -8.73%  |     0.53 |       62 | 37.27%     | ok               |
|          25 | 12.03%   | 36.93%             | -10.61% |     0.46 |       64 | 41.60%     | ok               |
|          50 | 3.38%    | 36.93%             | -16.13% |     0.19 |       44 | 28.45%     | ok               |

## LDO-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 276.79%  | -78.53%            | -36.52% |     1.34 |       75 | 64.18%     | ok               |
|          20 | 210.10%  | -78.53%            | -40.22% |     1.21 |       74 | 59.58%     | ok               |
|          25 | 129.85%  | -78.53%            | -43.70% |     0.97 |       76 | 56.13%     | ok               |
|          30 | 69.73%   | -78.53%            | -45.55% |     0.74 |       70 | 50.19%     | ok               |
|          35 | 27.18%   | -78.53%            | -58.88% |     0.48 |       78 | 41.19%     | ok               |

## LIN Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -2.25%   | 13.12%             | -22.01% |    -0.01 |       70 | 44.09%     | ok               |
|          20 | -3.12%   | 13.12%             | -23.00% |    -0.04 |       65 | 47.42%     | ok               |
|          45 | -2.82%   | 13.12%             | -17.04% |    -0.06 |       44 | 24.29%     | ok               |
|          30 | -4.22%   | 13.12%             | -20.61% |    -0.08 |       70 | 40.93%     | ok               |
|          35 | -6.05%   | 13.12%             | -19.70% |    -0.17 |       68 | 34.11%     | ok               |

## LINK-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 8.08%    | -56.79%            | -35.24% |     0.29 |       54 | 28.93%     | ok               |
|          40 | 7.24%    | -56.79%            | -36.88% |     0.28 |       56 | 32.18%     | ok               |
|          35 | 5.91%    | -56.79%            | -37.64% |     0.28 |       66 | 38.12%     | ok               |
|          50 | 3.20%    | -56.79%            | -34.55% |     0.22 |       48 | 22.99%     | ok               |
|          30 | -1.74%   | -56.79%            | -35.59% |     0.2  |       76 | 42.72%     | ok               |

## LLY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -1.09%   | 58.43%             | -38.23% |     0.09 |       50 | 33.61%     | ok               |
|          15 | -14.34%  | 58.43%             | -48.12% |    -0.09 |       64 | 57.90%     | ok               |
|          45 | -16.44%  | 58.43%             | -42.99% |    -0.2  |       60 | 37.60%     | ok               |
|          20 | -27.00%  | 58.43%             | -51.14% |    -0.35 |       75 | 53.58%     | ok               |
|          40 | -26.08%  | 58.43%             | -45.23% |    -0.38 |       70 | 40.93%     | ok               |

## LRCX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | -1.98%   | 120.04%            | -48.99% |     0.19 |       74 | 43.93%     | ok               |
|          20 | -7.38%   | 120.04%            | -54.50% |     0.15 |       77 | 49.25%     | ok               |
|          30 | -8.85%   | 120.04%            | -52.43% |     0.12 |       76 | 44.76%     | ok               |
|          15 | -11.78%  | 120.04%            | -53.00% |     0.11 |       80 | 52.41%     | ok               |
|          40 | -11.52%  | 120.04%            | -43.06% |     0.08 |       68 | 41.43%     | ok               |

## LTC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 16.97%   | -61.99%            | -33.25% |     0.39 |       64 | 41.38%     | ok               |
|          45 | 15.90%   | -61.99%            | -36.44% |     0.38 |       54 | 31.23%     | ok               |
|          30 | 9.65%    | -61.99%            | -30.29% |     0.31 |       67 | 47.70%     | ok               |
|          25 | 3.98%    | -61.99%            | -33.29% |     0.25 |       67 | 51.15%     | ok               |
|          50 | 4.35%    | -61.99%            | -33.81% |     0.22 |       50 | 22.80%     | ok               |

## MCD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 6.29%    | 6.46%              | -21.77% |     0.27 |       75 | 42.10%     | ok               |
|          50 | 4.68%    | 6.46%              | -10.05% |     0.25 |       52 | 25.79%     | ok               |
|          35 | 4.84%    | 6.46%              | -17.53% |     0.23 |       69 | 38.60%     | ok               |
|          25 | 2.19%    | 6.46%              | -23.51% |     0.13 |       75 | 45.09%     | ok               |
|          20 | -1.57%   | 6.46%              | -24.84% |     0.01 |       78 | 48.25%     | ok               |

## META Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | -18.70%  | 38.37%             | -37.10% |    -0.26 |       64 | 38.27%     | ok               |
|          50 | -18.22%  | 38.37%             | -38.63% |    -0.26 |       64 | 33.94%     | ok               |
|          40 | -21.83%  | 38.37%             | -40.49% |    -0.3  |       68 | 41.76%     | ok               |
|          35 | -31.17%  | 38.37%             | -40.80% |    -0.5  |       79 | 47.09%     | ok               |
|          30 | -35.93%  | 38.37%             | -44.69% |    -0.58 |       74 | 49.42%     | ok               |

## MPC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 29.40%   | 115.98%            | -17.88% |     0.59 |       50 | 41.10%     | ok               |
|          40 | 27.27%   | 115.98%            | -18.41% |     0.54 |       60 | 47.75%     | ok               |
|          45 | 25.03%   | 115.98%            | -16.49% |     0.52 |       56 | 45.09%     | ok               |
|          35 | 26.37%   | 115.98%            | -28.36% |     0.51 |       66 | 50.42%     | ok               |
|          30 | 21.20%   | 115.98%            | -31.13% |     0.44 |       66 | 52.91%     | ok               |

## MRK Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -3.32%   | 20.44%             | -24.62% |     0.03 |       75 | 50.25%     | ok               |
|          25 | -6.69%   | 20.44%             | -31.07% |    -0.05 |       69 | 43.93%     | ok               |
|          50 | -7.20%   | 20.44%             | -21.97% |    -0.12 |       58 | 29.62%     | ok               |
|          20 | -11.26%  | 20.44%             | -29.34% |    -0.15 |       74 | 47.25%     | ok               |
|          45 | -9.22%   | 20.44%             | -25.38% |    -0.16 |       56 | 32.11%     | ok               |

## MS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 7.13%    | 73.70%             | -22.18% |     0.24 |       71 | 57.40%     | ok               |
|          40 | 5.11%    | 73.70%             | -21.03% |     0.21 |       58 | 37.77%     | ok               |
|          20 | -0.23%   | 73.70%             | -25.84% |     0.09 |       71 | 52.91%     | ok               |
|          30 | -2.36%   | 73.70%             | -27.79% |     0.03 |       71 | 46.92%     | ok               |
|          25 | -4.39%   | 73.70%             | -28.51% |    -0.01 |       69 | 50.25%     | ok               |

## MSFT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | -16.02%  | 14.77%             | -21.16% |    -0.38 |       66 | 34.78%     | ok               |
|          50 | -19.78%  | 14.77%             | -24.51% |    -0.53 |       58 | 29.78%     | ok               |
|          35 | -24.99%  | 14.77%             | -30.88% |    -0.54 |       75 | 45.09%     | ok               |
|          40 | -24.11%  | 14.77%             | -31.59% |    -0.55 |       73 | 38.77%     | ok               |
|          30 | -26.77%  | 14.77%             | -33.61% |    -0.56 |       83 | 49.58%     | ok               |

## MU Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 85.52%   | 658.36%            | -58.54% |     0.77 |       60 | 45.76%     | ok               |
|          45 | 77.85%   | 658.36%            | -59.77% |     0.74 |       62 | 42.76%     | ok               |
|          30 | 69.61%   | 658.36%            | -62.06% |     0.69 |       55 | 50.42%     | ok               |
|          50 | 64.33%   | 658.36%            | -55.63% |     0.68 |       64 | 38.94%     | ok               |
|          35 | 63.57%   | 658.36%            | -62.77% |     0.66 |       67 | 48.25%     | ok               |

## NEAR-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 198.96%  | -4.66%             | -34.04% |     1.32 |       28 | 21.84%     | ok               |
|          40 | 179.96%  | -4.66%             | -45.29% |     1.18 |       44 | 31.03%     | ok               |
|          45 | 142.95%  | -4.66%             | -50.05% |     1.06 |       46 | 26.82%     | ok               |
|          30 | 114.79%  | -4.66%             | -45.20% |     0.92 |       71 | 42.72%     | ok               |
|          35 | 94.03%   | -4.66%             | -47.42% |     0.85 |       64 | 35.63%     | ok               |

## NEM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -25.14%  | 119.60%            | -42.83% |    -0.19 |       70 | 56.57%     | ok               |
|          20 | -25.32%  | 119.60%            | -37.37% |    -0.22 |       77 | 51.58%     | ok               |
|          50 | -24.04%  | 119.60%            | -30.62% |    -0.28 |       48 | 34.61%     | ok               |
|          25 | -36.97%  | 119.60%            | -45.23% |    -0.46 |       74 | 49.08%     | ok               |
|          30 | -42.49%  | 119.60%            | -43.22% |    -0.61 |       78 | 46.76%     | ok               |

## NFLX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 22.98%   | -1.20%             | -20.78% |     0.59 |       52 | 36.77%     | ok               |
|          35 | 19.81%   | -1.20%             | -18.30% |     0.5  |       84 | 42.43%     | ok               |
|          50 | 15.83%   | -1.20%             | -16.28% |     0.47 |       42 | 28.62%     | ok               |
|          45 | 8.23%    | -1.20%             | -18.06% |     0.28 |       56 | 32.78%     | ok               |
|          15 | 9.46%    | -1.20%             | -26.59% |     0.28 |       78 | 64.23%     | ok               |

## NKE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -26.15%  | -56.23%            | -30.65% |    -0.5  |       67 | 30.45%     | ok               |
|          50 | -17.90%  | -56.23%            | -30.78% |    -0.55 |       44 | 16.97%     | ok               |
|          45 | -25.46%  | -56.23%            | -33.69% |    -0.72 |       55 | 23.63%     | ok               |
|          20 | -46.08%  | -56.23%            | -49.20% |    -0.75 |       88 | 53.58%     | ok               |
|          25 | -46.77%  | -56.23%            | -49.86% |    -0.79 |       87 | 50.42%     | ok               |

## NOW Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 5.03%    | -49.12%            | -52.56% |     0.27 |       79 | 62.23%     | ok               |
|          20 | 2.77%    | -49.12%            | -49.77% |     0.24 |       73 | 58.07%     | ok               |
|          30 | 0.47%    | -49.12%            | -42.66% |     0.21 |       75 | 50.75%     | ok               |
|          25 | -10.26%  | -49.12%            | -47.93% |     0.1  |       73 | 54.91%     | ok               |
|          35 | -13.17%  | -49.12%            | -48.24% |     0.04 |       78 | 45.92%     | ok               |

## NVDA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -14.61%  | 9.41%              | -38.53% |     0.04 |       72 | 51.52%     | ok               |
|          15 | -22.20%  | 9.41%              | -47.95% |    -0.05 |       81 | 55.61%     | ok               |
|          25 | -25.78%  | 9.41%              | -44.52% |    -0.12 |       79 | 48.31%     | ok               |
|          30 | -26.29%  | 9.41%              | -43.72% |    -0.14 |       80 | 45.63%     | ok               |
|          35 | -36.21%  | 9.41%              | -51.29% |    -0.31 |       86 | 43.14%     | ok               |

## OP-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 89.98%   | -91.31%            | -28.24% |     1.02 |       38 | 17.24%     | ok               |
|          50 | 57.21%   | -91.31%            | -30.63% |     0.85 |       34 | 12.07%     | ok               |
|          40 | 64.71%   | -91.31%            | -43.68% |     0.79 |       44 | 25.48%     | ok               |
|          35 | 10.64%   | -91.31%            | -56.85% |     0.32 |       54 | 30.46%     | ok               |
|          30 | -1.25%   | -91.31%            | -53.52% |     0.21 |       66 | 36.02%     | ok               |

## ORCL Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 109.90%  | -12.05%            | -43.23% |     0.89 |       67 | 60.07%     | ok               |
|          45 | 84.63%   | -12.05%            | -32.35% |     0.84 |       56 | 37.60%     | ok               |
|          35 | 70.13%   | -12.05%            | -29.15% |     0.72 |       62 | 46.42%     | ok               |
|          25 | 70.47%   | -12.05%            | -36.13% |     0.71 |       61 | 52.41%     | ok               |
|          20 | 66.85%   | -12.05%            | -37.68% |     0.69 |       70 | 55.57%     | ok               |

## OXY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 4.60%    | -9.72%             | -28.48% |     0.2  |       69 | 46.09%     | ok               |
|          35 | 1.18%    | -9.72%             | -26.37% |     0.14 |       72 | 40.93%     | ok               |
|          25 | -9.70%   | -9.72%             | -38.51% |    -0.03 |       77 | 49.75%     | ok               |
|          40 | -10.02%  | -9.72%             | -28.30% |    -0.08 |       58 | 37.10%     | ok               |
|          50 | -12.12%  | -9.72%             | -27.38% |    -0.14 |       50 | 29.95%     | ok               |

## PEP Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 15.62%   | -19.49%            | -11.91% |     0.63 |       48 | 27.79%     | ok               |
|          45 | 4.53%    | -19.49%            | -14.50% |     0.22 |       56 | 30.62%     | ok               |
|          35 | 1.55%    | -19.49%            | -21.42% |     0.11 |       75 | 38.77%     | ok               |
|          30 | -0.09%   | -19.49%            | -21.35% |     0.07 |       77 | 43.59%     | ok               |
|          40 | -2.11%   | -19.49%            | -18.04% |    -0.02 |       66 | 33.78%     | ok               |

## PEPE-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -50.51%  | -66.65%            | -68.38% |    -0.18 |       81 | 61.30%     | ok               |
|          20 | -48.15%  | -66.65%            | -69.12% |    -0.22 |       87 | 57.09%     | ok               |
|          30 | -46.31%  | -66.65%            | -70.54% |    -0.26 |       75 | 46.93%     | ok               |
|          25 | -56.67%  | -66.65%            | -73.97% |    -0.42 |       87 | 51.92%     | ok               |
|          35 | -53.59%  | -66.65%            | -71.00% |    -0.48 |       68 | 42.53%     | ok               |

## PFE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -14.46%  | -7.68%             | -23.73% |    -0.49 |       38 | 17.47%     | ok               |
|          45 | -19.77%  | -7.68%             | -27.82% |    -0.62 |       50 | 20.97%     | ok               |
|          40 | -26.31%  | -7.68%             | -34.26% |    -0.84 |       80 | 26.79%     | ok               |
|          35 | -34.56%  | -7.68%             | -41.39% |    -1.12 |       90 | 33.61%     | ok               |
|          30 | -42.93%  | -7.68%             | -48.86% |    -1.41 |       81 | 35.77%     | ok               |

## PG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -2.15%   | 1.74%              | -19.77% |    -0.02 |       50 | 32.45%     | ok               |
|          35 | -5.49%   | 1.74%              | -18.66% |    -0.14 |       58 | 35.94%     | ok               |
|          45 | -10.45%  | 1.74%              | -21.69% |    -0.36 |       50 | 30.12%     | ok               |
|          30 | -13.00%  | 1.74%              | -23.92% |    -0.41 |       59 | 38.77%     | ok               |
|          25 | -14.49%  | 1.74%              | -25.23% |    -0.46 |       69 | 40.10%     | ok               |

## PM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | -15.62%  | 58.64%             | -35.28% |    -0.3  |       84 | 41.26%     | ok               |
|          20 | -18.92%  | 58.64%             | -37.08% |    -0.36 |       85 | 50.25%     | ok               |
|          30 | -18.27%  | 58.64%             | -38.30% |    -0.36 |       79 | 44.76%     | ok               |
|          50 | -17.29%  | 58.64%             | -36.94% |    -0.41 |       66 | 32.28%     | ok               |
|          45 | -19.52%  | 58.64%             | -39.97% |    -0.47 |       70 | 34.78%     | ok               |

## POL-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 40.42%   | -74.70%            | -45.53% |     0.58 |       73 | 55.56%     | ok               |
|          30 | 37.70%   | -74.70%            | -45.53% |     0.57 |       81 | 50.19%     | ok               |
|          20 | 29.89%   | -74.70%            | -48.58% |     0.5  |       82 | 59.00%     | ok               |
|          15 | 23.41%   | -74.70%            | -48.61% |     0.45 |       89 | 65.52%     | ok               |
|          40 | 18.73%   | -74.70%            | -35.54% |     0.4  |       60 | 33.33%     | ok               |

## QCOM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -13.01%  | -2.77%             | -44.31% |     0.01 |       71 | 40.77%     | ok               |
|          35 | -13.79%  | -2.77%             | -34.53% |    -0.03 |       75 | 36.44%     | ok               |
|          20 | -19.41%  | -2.77%             | -44.15% |    -0.08 |       67 | 44.09%     | ok               |
|          15 | -29.14%  | -2.77%             | -48.52% |    -0.22 |       69 | 46.76%     | ok               |
|          30 | -29.14%  | -2.77%             | -46.47% |    -0.26 |       75 | 39.10%     | ok               |

## QQQ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 6.96%    | 49.45%             | -17.16% |     0.25 |       69 | 50.25%     | ok               |
|          20 | 5.84%    | 49.45%             | -14.88% |     0.22 |       71 | 47.42%     | ok               |
|          25 | 4.24%    | 49.45%             | -14.05% |     0.19 |       63 | 44.59%     | ok               |
|          30 | -0.13%   | 49.45%             | -15.84% |     0.08 |       70 | 41.93%     | ok               |
|          35 | -12.79%  | 49.45%             | -18.29% |    -0.27 |       76 | 37.44%     | ok               |

## RENDER-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 45.18%   | -74.80%            | -44.97% |     0.6  |       88 | 63.03%     | ok               |
|          20 | 33.05%   | -74.80%            | -51.80% |     0.53 |       95 | 57.85%     | ok               |
|          25 | -0.12%   | -74.80%            | -51.59% |     0.27 |       87 | 51.53%     | ok               |
|          30 | -40.91%  | -74.80%            | -56.14% |    -0.24 |       92 | 45.79%     | ok               |
|          40 | -47.25%  | -74.80%            | -51.49% |    -0.48 |       80 | 32.38%     | ok               |

## RTX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 14.35%   | 81.84%             | -18.66% |     0.39 |       72 | 55.74%     | ok               |
|          25 | 14.26%   | 81.84%             | -18.59% |     0.39 |       64 | 53.24%     | ok               |
|          15 | 9.01%    | 81.84%             | -19.55% |     0.28 |       65 | 58.74%     | ok               |
|          30 | 7.46%    | 81.84%             | -16.99% |     0.26 |       73 | 50.25%     | ok               |
|          50 | 2.06%    | 81.84%             | -18.42% |     0.13 |       62 | 36.94%     | ok               |

## SBUX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 9.66%    | 41.74%             | -25.43% |     0.31 |       56 | 32.95%     | ok               |
|          25 | 9.41%    | 41.74%             | -23.55% |     0.29 |       61 | 41.93%     | ok               |
|          45 | 8.17%    | 41.74%             | -27.26% |     0.28 |       58 | 28.45%     | ok               |
|          50 | 6.67%    | 41.74%             | -25.13% |     0.25 |       46 | 24.13%     | ok               |
|          20 | 2.45%    | 41.74%             | -30.94% |     0.16 |       58 | 43.59%     | ok               |

## SCHW Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -2.67%   | 48.89%             | -25.55% |     0.03 |       71 | 50.08%     | ok               |
|          25 | -3.32%   | 48.89%             | -25.04% |     0.01 |       63 | 48.42%     | ok               |
|          15 | -9.34%   | 48.89%             | -27.79% |    -0.13 |       80 | 54.24%     | ok               |
|          50 | -5.16%   | 48.89%             | -13.28% |    -0.14 |       60 | 27.79%     | ok               |
|          45 | -7.26%   | 48.89%             | -18.61% |    -0.17 |       60 | 30.62%     | ok               |

## SHIB-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 3.58%    | -76.89%            | -38.40% |     0.25 |       76 | 67.24%     | ok               |
|          20 | -5.09%   | -76.89%            | -42.55% |     0.15 |       74 | 61.11%     | ok               |
|          35 | -15.16%  | -76.89%            | -34.45% |    -0.04 |       67 | 43.68%     | ok               |
|          40 | -16.36%  | -76.89%            | -33.09% |    -0.08 |       62 | 35.44%     | ok               |
|          25 | -24.38%  | -76.89%            | -40.42% |    -0.14 |       78 | 56.32%     | ok               |

## SHY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd    |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:-------|---------:|---------:|:-----------|:-----------------|
|          30 | -2.48%   | -1.59%             | -3.30% |    -0.87 |       54 | 36.94%     | ok               |
|          40 | -2.71%   | -1.59%             | -3.58% |    -1    |       58 | 33.28%     | ok               |
|          35 | -3.01%   | -1.59%             | -3.61% |    -1.09 |       56 | 34.78%     | ok               |
|          45 | -2.78%   | -1.59%             | -3.43% |    -1.14 |       56 | 26.62%     | ok               |
|          50 | -2.78%   | -1.59%             | -3.40% |    -1.22 |       46 | 22.63%     | ok               |

## SKY-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -45.37%  | -50.42%            | -59.68% |    -0.43 |       85 | 56.70%     | ok               |
|          35 | -41.04%  | -50.42%            | -57.39% |    -0.47 |       78 | 37.36%     | ok               |
|          30 | -45.06%  | -50.42%            | -60.97% |    -0.52 |       87 | 45.40%     | ok               |
|          25 | -49.73%  | -50.42%            | -63.74% |    -0.6  |       78 | 48.08%     | ok               |
|          40 | -46.35%  | -50.42%            | -59.94% |    -0.63 |       66 | 33.91%     | ok               |

## SLB Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | -9.92%   | 7.74%              | -25.36% |    -0.1  |       60 | 32.95%     | ok               |
|          40 | -15.25%  | 7.74%              | -28.43% |    -0.21 |       52 | 35.77%     | ok               |
|          50 | -17.04%  | 7.74%              | -27.36% |    -0.33 |       52 | 26.96%     | ok               |
|          35 | -30.33%  | 7.74%              | -43.86% |    -0.54 |       74 | 43.09%     | ok               |
|          25 | -37.17%  | 7.74%              | -52.28% |    -0.65 |       85 | 53.91%     | ok               |

## SLV Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 63.27%   | 45.62%             | -28.72% |     0.81 |       52 | 32.78%     | ok               |
|          45 | 60.36%   | 45.62%             | -31.33% |     0.78 |       61 | 34.61%     | ok               |
|          40 | 58.56%   | 45.62%             | -34.28% |     0.76 |       63 | 36.61%     | ok               |
|          20 | 57.29%   | 45.62%             | -36.45% |     0.72 |       70 | 48.42%     | ok               |
|          30 | 44.47%   | 45.62%             | -36.45% |     0.63 |       66 | 44.59%     | ok               |

## SMH Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 59.27%   | 94.36%             | -31.19% |     0.8  |       42 | 44.26%     | ok               |
|          20 | 56.37%   | 94.36%             | -29.31% |     0.77 |       43 | 45.26%     | ok               |
|          30 | 54.16%   | 94.36%             | -32.27% |     0.76 |       48 | 42.76%     | ok               |
|          35 | 36.42%   | 94.36%             | -32.64% |     0.59 |       58 | 40.27%     | ok               |
|          45 | 27.95%   | 94.36%             | -32.18% |     0.52 |       50 | 33.94%     | ok               |

## SNX-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 30.68%   | -81.49%            | -53.03% |     0.52 |       68 | 43.49%     | ok               |
|          35 | 19.92%   | -81.49%            | -41.29% |     0.42 |       50 | 27.97%     | ok               |
|          40 | 14.25%   | -81.49%            | -25.07% |     0.36 |       46 | 23.37%     | ok               |
|          15 | 2.13%    | -81.49%            | -54.74% |     0.26 |       72 | 48.47%     | ok               |
|          30 | -3.83%   | -81.49%            | -50.74% |     0.16 |       58 | 34.29%     | ok               |

## SOL-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 44.18%   | -66.56%            | -37.98% |     0.64 |       54 | 38.70%     | ok               |
|          35 | 19.11%   | -66.56%            | -43.70% |     0.41 |       68 | 45.40%     | ok               |
|          15 | 9.85%    | -66.56%            | -45.15% |     0.33 |       79 | 64.18%     | ok               |
|          45 | 7.29%    | -66.56%            | -40.08% |     0.27 |       56 | 31.61%     | ok               |
|          20 | 1.34%    | -66.56%            | -44.99% |     0.25 |       70 | 58.62%     | ok               |

## SOXX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 51.20%   | 94.08%             | -35.20% |     0.7  |       59 | 42.76%     | ok               |
|          35 | 48.99%   | 94.08%             | -32.32% |     0.69 |       57 | 38.44%     | ok               |
|          30 | 47.00%   | 94.08%             | -35.73% |     0.67 |       61 | 40.60%     | ok               |
|          20 | 40.24%   | 94.08%             | -33.94% |     0.6  |       65 | 43.43%     | ok               |
|          40 | 32.88%   | 94.08%             | -34.61% |     0.55 |       54 | 35.44%     | ok               |

## SPY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 3.67%    | 37.49%             | -14.25% |     0.18 |       66 | 49.75%     | ok               |
|          25 | -0.46%   | 37.49%             | -15.22% |     0.05 |       62 | 48.42%     | ok               |
|          15 | -1.87%   | 37.49%             | -16.80% |     0.01 |       71 | 52.41%     | ok               |
|          30 | -5.32%   | 37.49%             | -16.47% |    -0.12 |       65 | 45.92%     | ok               |
|          35 | -9.93%   | 37.49%             | -16.53% |    -0.31 |       67 | 42.43%     | ok               |

## SUSHI-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -24.66%  | -84.38%            | -28.57% |    -0.28 |       66 | 16.28%     | ok               |
|          15 | -59.05%  | -84.38%            | -75.87% |    -0.52 |       87 | 57.09%     | ok               |
|          45 | -44.49%  | -84.38%            | -50.52% |    -0.61 |       68 | 23.75%     | ok               |
|          35 | -52.83%  | -84.38%            | -66.23% |    -0.62 |       79 | 38.70%     | ok               |
|          40 | -50.98%  | -84.38%            | -57.77% |    -0.67 |       68 | 32.38%     | ok               |

## T Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 59.40%   | 24.79%             | -15.08% |     0.98 |       74 | 65.06%     | ok               |
|          20 | 56.98%   | 24.79%             | -18.13% |     0.98 |       68 | 60.40%     | ok               |
|          25 | 55.16%   | 24.79%             | -17.66% |     0.97 |       68 | 57.74%     | ok               |
|          30 | 51.01%   | 24.79%             | -17.01% |     0.93 |       66 | 55.07%     | ok               |
|          35 | 33.24%   | 24.79%             | -14.49% |     0.7  |       74 | 49.92%     | ok               |

## TGT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -2.37%   | 18.24%             | -27.74% |     0.07 |       84 | 47.42%     | ok               |
|          45 | -4.22%   | 18.24%             | -21.59% |    -0.01 |       46 | 31.28%     | ok               |
|          15 | -9.90%   | 18.24%             | -27.10% |    -0.06 |       70 | 52.41%     | ok               |
|          30 | -7.45%   | 18.24%             | -29.36% |    -0.06 |       60 | 39.60%     | ok               |
|          25 | -9.28%   | 18.24%             | -31.10% |    -0.09 |       68 | 42.60%     | ok               |

## TIA-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -7.32%   | -86.67%            | -66.82% |     0.26 |       86 | 59.00%     | ok               |
|          20 | -34.44%  | -86.67%            | -68.67% |    -0.03 |       84 | 52.30%     | ok               |
|          35 | -24.38%  | -86.67%            | -66.58% |    -0.04 |       70 | 36.02%     | ok               |
|          25 | -41.17%  | -86.67%            | -69.36% |    -0.14 |       84 | 46.93%     | ok               |
|          45 | -27.17%  | -86.67%            | -60.64% |    -0.18 |       56 | 22.61%     | ok               |

## TLT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -6.04%   | -16.94%            | -11.07% |    -0.6  |       34 | 18.30%     | ok               |
|          45 | -13.69%  | -16.94%            | -14.54% |    -1.26 |       48 | 23.13%     | ok               |
|          30 | -21.39%  | -16.94%            | -25.32% |    -1.4  |       78 | 38.10%     | ok               |
|          15 | -25.12%  | -16.94%            | -29.20% |    -1.52 |       69 | 46.59%     | ok               |
|          40 | -18.10%  | -16.94%            | -18.77% |    -1.53 |       56 | 27.79%     | ok               |

## TMO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 37.33%   | 20.79%             | -8.17%  |     0.87 |       54 | 33.78%     | ok               |
|          45 | 34.80%   | 20.79%             | -9.69%  |     0.79 |       52 | 38.10%     | ok               |
|          35 | 35.94%   | 20.79%             | -13.84% |     0.74 |       63 | 46.42%     | ok               |
|          20 | 38.43%   | 20.79%             | -22.89% |     0.72 |       72 | 58.57%     | ok               |
|          15 | 37.42%   | 20.79%             | -28.16% |     0.7  |       70 | 62.06%     | ok               |

## TMUS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -5.97%   | -13.19%            | -41.04% |    -0.01 |       66 | 58.07%     | ok               |
|          30 | -6.74%   | -13.19%            | -33.05% |    -0.05 |       70 | 44.93%     | ok               |
|          20 | -10.53%  | -13.19%            | -39.79% |    -0.11 |       70 | 52.25%     | ok               |
|          25 | -12.12%  | -13.19%            | -39.29% |    -0.16 |       73 | 48.09%     | ok               |
|          50 | -8.51%   | -13.19%            | -32.38% |    -0.17 |       52 | 30.78%     | ok               |

## TRX-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 13.34%   | -11.23%            | -19.01% |     0.47 |       54 | 39.27%     | ok               |
|          30 | 12.26%   | -11.23%            | -23.13% |     0.42 |       60 | 49.62%     | ok               |
|          35 | 11.82%   | -11.23%            | -22.00% |     0.41 |       60 | 46.74%     | ok               |
|          20 | 10.24%   | -11.23%            | -26.09% |     0.35 |       57 | 57.09%     | ok               |
|          25 | 7.07%    | -11.23%            | -27.06% |     0.28 |       62 | 53.45%     | ok               |

## TSLA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 16.21%   | 94.90%             | -31.41% |     0.35 |       62 | 32.45%     | ok               |
|          50 | 11.52%   | 94.90%             | -29.66% |     0.3  |       60 | 27.95%     | ok               |
|          45 | 3.63%    | 94.90%             | -34.99% |     0.21 |       66 | 29.78%     | ok               |
|          35 | -5.52%   | 94.90%             | -38.41% |     0.1  |       67 | 33.61%     | ok               |
|          30 | -20.97%  | 94.90%             | -49.86% |    -0.11 |       71 | 37.27%     | ok               |

## TXN Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 0.38%    | 48.52%             | -43.40% |     0.13 |       66 | 31.61%     | ok               |
|          35 | -5.70%   | 48.52%             | -40.07% |     0.05 |       80 | 43.93%     | ok               |
|          40 | -11.47%  | 48.52%             | -40.74% |    -0.05 |       74 | 41.43%     | ok               |
|          20 | -16.83%  | 48.52%             | -35.64% |    -0.08 |       76 | 54.08%     | ok               |
|          15 | -20.72%  | 48.52%             | -38.05% |    -0.14 |       81 | 57.90%     | ok               |

## UNH Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 25.08%   | -38.28%            | -25.54% |     0.47 |       72 | 46.09%     | ok               |
|          35 | 24.80%   | -38.28%            | -25.64% |     0.47 |       65 | 41.10%     | ok               |
|          40 | 19.62%   | -38.28%            | -32.38% |     0.41 |       61 | 37.10%     | ok               |
|          50 | 18.12%   | -38.28%            | -34.61% |     0.4  |       52 | 27.79%     | ok               |
|          15 | 19.16%   | -38.28%            | -26.07% |     0.39 |       80 | 61.23%     | ok               |

## UNI-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 92.68%   | -52.33%            | -23.67% |     0.95 |       56 | 25.10%     | ok               |
|          45 | 65.60%   | -52.33%            | -29.30% |     0.75 |       62 | 32.95%     | ok               |
|          40 | 36.11%   | -52.33%            | -40.01% |     0.54 |       70 | 39.85%     | ok               |
|          35 | 30.95%   | -52.33%            | -45.13% |     0.51 |       70 | 45.21%     | ok               |
|          25 | 6.77%    | -52.33%            | -59.45% |     0.35 |       86 | 55.17%     | ok               |

## UPS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -10.69%  | -9.32%             | -27.27% |    -0.09 |       75 | 49.75%     | ok               |
|          15 | -17.02%  | -9.32%             | -29.80% |    -0.22 |       81 | 54.08%     | ok               |
|          25 | -18.94%  | -9.32%             | -29.04% |    -0.28 |       72 | 46.92%     | ok               |
|          35 | -18.47%  | -9.32%             | -24.38% |    -0.3  |       70 | 37.10%     | ok               |
|          40 | -18.28%  | -9.32%             | -25.78% |    -0.31 |       62 | 33.28%     | ok               |

## USO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 16.88%   | 72.92%             | -32.99% |     0.37 |       70 | 36.94%     | ok               |
|          15 | 13.33%   | 72.92%             | -29.21% |     0.32 |       63 | 40.77%     | ok               |
|          25 | 8.11%    | 72.92%             | -34.21% |     0.26 |       68 | 34.44%     | ok               |
|          45 | 6.71%    | 72.92%             | -32.66% |     0.24 |       46 | 23.79%     | ok               |
|          30 | 1.26%    | 72.92%             | -34.17% |     0.16 |       65 | 31.78%     | ok               |

## VEA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 6.34%    | 34.66%             | -13.82% |     0.28 |       58 | 48.92%     | ok               |
|          20 | 3.34%    | 34.66%             | -13.82% |     0.18 |       60 | 46.26%     | ok               |
|          30 | -1.79%   | 34.66%             | -16.17% |    -0.03 |       62 | 40.10%     | ok               |
|          25 | -2.21%   | 34.66%             | -15.31% |    -0.04 |       64 | 44.43%     | ok               |
|          35 | -3.91%   | 34.66%             | -15.42% |    -0.12 |       50 | 37.60%     | ok               |

## VIXY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -58.64%  | -72.10%            | -59.24% |    -1.15 |       38 | 8.65%      | ok               |
|          45 | -65.82%  | -72.10%            | -68.68% |    -1.31 |       58 | 13.81%     | ok               |
|          40 | -73.17%  | -72.10%            | -75.41% |    -1.39 |       72 | 17.80%     | ok               |
|          35 | -79.27%  | -72.10%            | -81.09% |    -1.48 |       96 | 24.13%     | ok               |
|          15 | -92.97%  | -72.10%            | -93.58% |    -1.79 |      106 | 43.43%     | ok               |

## VNQ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -13.95%  | 5.99%              | -22.16% |    -0.56 |       72 | 40.27%     | ok               |
|          50 | -11.27%  | 5.99%              | -17.81% |    -0.56 |       42 | 20.47%     | ok               |
|          45 | -11.78%  | 5.99%              | -19.62% |    -0.57 |       52 | 23.13%     | ok               |
|          20 | -17.35%  | 5.99%              | -23.83% |    -0.7  |       76 | 43.43%     | ok               |
|          15 | -18.73%  | 5.99%              | -25.14% |    -0.75 |       71 | 44.93%     | ok               |

## VTI Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 0.22%    | 37.33%             | -13.96% |     0.07 |       65 | 50.42%     | ok               |
|          15 | -7.51%   | 37.33%             | -15.77% |    -0.18 |       69 | 52.58%     | ok               |
|          25 | -8.95%   | 37.33%             | -16.10% |    -0.25 |       61 | 48.42%     | ok               |
|          30 | -18.12%  | 37.33%             | -22.32% |    -0.64 |       73 | 45.59%     | ok               |
|          35 | -18.19%  | 37.33%             | -22.01% |    -0.69 |       72 | 41.93%     | ok               |

## VWO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -2.71%   | 19.61%             | -23.50% |    -0.02 |       62 | 46.42%     | ok               |
|          20 | -3.85%   | 19.61%             | -25.65% |    -0.05 |       61 | 44.93%     | ok               |
|          45 | -11.46%  | 19.61%             | -22.40% |    -0.36 |       56 | 31.95%     | ok               |
|          40 | -11.76%  | 19.61%             | -22.83% |    -0.37 |       64 | 34.44%     | ok               |
|          30 | -14.23%  | 19.61%             | -25.04% |    -0.44 |       76 | 40.27%     | ok               |

## VZ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 5.91%    | 26.43%             | -12.96% |     0.26 |       56 | 28.95%     | ok               |
|          25 | -9.69%   | 26.43%             | -26.32% |    -0.2  |       81 | 47.92%     | ok               |
|          20 | -13.23%  | 26.43%             | -35.02% |    -0.21 |       78 | 52.91%     | ok               |
|          35 | -11.33%  | 26.43%             | -26.97% |    -0.3  |       64 | 39.43%     | ok               |
|          45 | -11.04%  | 26.43%             | -26.23% |    -0.31 |       72 | 33.28%     | ok               |

## WFC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -8.53%   | 48.75%             | -20.02% |    -0.22 |       54 | 31.95%     | ok               |
|          35 | -16.09%  | 48.75%             | -30.11% |    -0.31 |       75 | 43.26%     | ok               |
|          20 | -20.87%  | 48.75%             | -33.14% |    -0.31 |       80 | 56.24%     | ok               |
|          45 | -17.35%  | 48.75%             | -28.75% |    -0.46 |       58 | 35.94%     | ok               |
|          30 | -25.44%  | 48.75%             | -33.61% |    -0.48 |       90 | 48.42%     | ok               |

## WIF-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 57.27%   | -88.35%            | -36.82% |     0.65 |       72 | 52.68%     | ok               |
|          15 | 7.16%    | -88.35%            | -36.67% |     0.35 |       82 | 56.51%     | ok               |
|          25 | 2.88%    | -88.35%            | -44.74% |     0.3  |       70 | 48.08%     | ok               |
|          30 | -12.48%  | -88.35%            | -46.77% |     0.16 |       66 | 44.83%     | ok               |
|          35 | -8.77%   | -88.35%            | -43.37% |     0.14 |       62 | 38.12%     | ok               |

## WMT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 34.80%   | 82.23%             | -12.87% |     1.03 |       36 | 33.61%     | ok               |
|          45 | 33.80%   | 82.23%             | -14.82% |     0.96 |       42 | 36.11%     | ok               |
|          35 | 31.75%   | 82.23%             | -18.90% |     0.86 |       60 | 43.59%     | ok               |
|          40 | 27.55%   | 82.23%             | -19.17% |     0.8  |       50 | 37.94%     | ok               |
|          15 | 10.82%   | 82.23%             | -26.82% |     0.32 |       80 | 58.24%     | ok               |

## XBI Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 2.96%    | 60.66%             | -16.08% |     0.16 |       50 | 31.45%     | ok               |
|          45 | 2.24%    | 60.66%             | -15.46% |     0.14 |       48 | 29.28%     | ok               |
|          25 | -6.91%   | 60.66%             | -24.31% |    -0.09 |       68 | 37.77%     | ok               |
|          35 | -6.56%   | 60.66%             | -18.14% |    -0.1  |       58 | 34.11%     | ok               |
|          30 | -7.63%   | 60.66%             | -18.56% |    -0.12 |       58 | 35.44%     | ok               |

## XLB Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -8.57%   | 10.87%             | -17.39% |    -0.25 |       56 | 30.12%     | ok               |
|          50 | -10.42%  | 10.87%             | -17.13% |    -0.35 |       46 | 25.29%     | ok               |
|          35 | -12.06%  | 10.87%             | -20.65% |    -0.38 |       56 | 33.11%     | ok               |
|          15 | -13.67%  | 10.87%             | -23.20% |    -0.38 |       68 | 46.42%     | ok               |
|          25 | -12.89%  | 10.87%             | -19.78% |    -0.38 |       61 | 40.27%     | ok               |

## XLC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -0.22%   | 35.52%             | -14.27% |     0.06 |       65 | 55.91%     | ok               |
|          20 | -0.31%   | 35.52%             | -17.82% |     0.06 |       65 | 50.92%     | ok               |
|          30 | -0.65%   | 35.52%             | -14.76% |     0.04 |       59 | 46.92%     | ok               |
|          25 | -1.21%   | 35.52%             | -17.98% |     0.02 |       62 | 48.75%     | ok               |
|          50 | -1.27%   | 35.52%             | -15.01% |    -0.02 |       64 | 35.11%     | ok               |

## XLE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 2.84%    | 40.50%             | -28.77% |     0.16 |       75 | 49.08%     | ok               |
|          50 | -0.76%   | 40.50%             | -25.98% |     0.06 |       58 | 38.60%     | ok               |
|          35 | -4.07%   | 40.50%             | -26.44% |    -0.01 |       73 | 45.76%     | ok               |
|          45 | -3.45%   | 40.50%             | -28.46% |    -0.01 |       62 | 41.10%     | ok               |
|          25 | -5.94%   | 40.50%             | -31.76% |    -0.05 |       83 | 52.75%     | ok               |

## XLF Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -4.88%   | 31.29%             | -19.58% |    -0.1  |       74 | 56.57%     | ok               |
|          20 | -6.29%   | 31.29%             | -18.01% |    -0.16 |       74 | 53.58%     | ok               |
|          25 | -14.32%  | 31.29%             | -23.22% |    -0.48 |       81 | 50.25%     | ok               |
|          30 | -15.29%  | 31.29%             | -23.61% |    -0.54 |       80 | 47.59%     | ok               |
|          45 | -17.78%  | 31.29%             | -25.44% |    -0.72 |       66 | 36.11%     | ok               |

## XLI Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -0.77%   | 35.11%             | -12.91% |     0.03 |       89 | 51.91%     | ok               |
|          35 | -7.30%   | 35.11%             | -17.92% |    -0.27 |       76 | 36.94%     | ok               |
|          20 | -8.55%   | 35.11%             | -15.82% |    -0.27 |       85 | 45.59%     | ok               |
|          40 | -7.06%   | 35.11%             | -16.04% |    -0.28 |       72 | 32.95%     | ok               |
|          45 | -7.38%   | 35.11%             | -18.10% |    -0.31 |       68 | 30.12%     | ok               |

## XLK Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 42.39%   | 61.45%             | -15.09% |     0.8  |       48 | 45.09%     | ok               |
|          15 | 45.48%   | 61.45%             | -18.59% |     0.8  |       50 | 50.25%     | ok               |
|          20 | 39.43%   | 61.45%             | -19.69% |     0.74 |       52 | 47.75%     | ok               |
|          30 | 32.71%   | 61.45%             | -19.09% |     0.68 |       46 | 43.26%     | ok               |
|          35 | 14.18%   | 61.45%             | -21.79% |     0.38 |       58 | 39.77%     | ok               |

## XLM-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -29.48%  | -73.71%            | -61.51% |    -0.14 |       70 | 60.73%     | ok               |
|          25 | -26.87%  | -73.71%            | -49.14% |    -0.16 |       69 | 52.11%     | ok               |
|          30 | -33.78%  | -73.71%            | -54.58% |    -0.29 |       75 | 48.85%     | ok               |
|          40 | -30.54%  | -73.71%            | -47.99% |    -0.3  |       60 | 33.91%     | ok               |
|          35 | -33.60%  | -73.71%            | -54.63% |    -0.31 |       64 | 43.10%     | ok               |

## XLP Threshold Sweep

|   threshold | return   | benchmark_return   | mdd    |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:-------|---------:|---------:|:-----------|:-----------------|
|          45 | 22.12%   | 11.48%             | -5.66% |     1.1  |       46 | 31.78%     | ok               |
|          50 | 18.62%   | 11.48%             | -5.81% |     0.96 |       52 | 30.12%     | ok               |
|          40 | 19.16%   | 11.48%             | -7.32% |     0.96 |       62 | 34.78%     | ok               |
|          30 | 16.71%   | 11.48%             | -8.04% |     0.8  |       61 | 40.43%     | ok               |
|          35 | 15.11%   | 11.48%             | -7.91% |     0.76 |       62 | 37.60%     | ok               |

## XLU Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 0.95%    | 17.23%             | -13.38% |     0.09 |       54 | 27.95%     | ok               |
|          45 | -0.16%   | 17.23%             | -14.33% |     0.03 |       58 | 29.12%     | ok               |
|          35 | -3.32%   | 17.23%             | -20.19% |    -0.11 |       70 | 35.94%     | ok               |
|          40 | -4.57%   | 17.23%             | -16.41% |    -0.2  |       72 | 32.11%     | ok               |
|          30 | -7.51%   | 17.23%             | -20.87% |    -0.3  |       75 | 39.43%     | ok               |

## XLV Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -22.03%  | 21.08%             | -24.60% |    -1.01 |       76 | 37.27%     | ok               |
|          45 | -20.28%  | 21.08%             | -23.51% |    -1.04 |       58 | 26.12%     | ok               |
|          25 | -23.33%  | 21.08%             | -25.86% |    -1.06 |       76 | 39.43%     | ok               |
|          15 | -24.74%  | 21.08%             | -27.45% |    -1.07 |       83 | 43.26%     | ok               |
|          50 | -20.29%  | 21.08%             | -23.94% |    -1.07 |       54 | 23.46%     | ok               |

## XLY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -7.81%   | 35.45%             | -19.88% |    -0.14 |       81 | 54.08%     | ok               |
|          50 | -7.39%   | 35.45%             | -13.38% |    -0.24 |       64 | 29.78%     | ok               |
|          20 | -12.19%  | 35.45%             | -23.29% |    -0.28 |       81 | 50.75%     | ok               |
|          30 | -11.16%  | 35.45%             | -23.77% |    -0.29 |       84 | 45.76%     | ok               |
|          35 | -13.74%  | 35.45%             | -25.61% |    -0.39 |       86 | 42.93%     | ok               |

## XOM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 9.81%    | 37.26%             | -19.90% |     0.32 |       59 | 38.27%     | ok               |
|          30 | 8.62%    | 37.26%             | -20.29% |     0.29 |       59 | 37.44%     | ok               |
|          50 | 3.48%    | 37.26%             | -21.35% |     0.17 |       40 | 29.28%     | ok               |
|          45 | -0.90%   | 37.26%             | -23.33% |     0.05 |       46 | 30.62%     | ok               |
|          40 | -2.36%   | 37.26%             | -21.45% |     0.01 |       56 | 33.94%     | ok               |

## XRP-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | -4.12%   | -75.43%            | -34.08% |     0.14 |       78 | 44.25%     | ok               |
|          20 | -6.30%   | -75.43%            | -37.30% |     0.14 |       76 | 56.32%     | ok               |
|          15 | -10.77%  | -75.43%            | -38.27% |     0.09 |       79 | 61.11%     | ok               |
|          30 | -16.58%  | -75.43%            | -34.26% |    -0.02 |       71 | 50.00%     | ok               |
|          40 | -15.54%  | -75.43%            | -32.02% |    -0.04 |       70 | 35.63%     | ok               |

## YFI-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -41.64%  | -72.82%            | -60.13% |    -0.45 |       79 | 47.89%     | ok               |
|          15 | -47.88%  | -72.82%            | -65.30% |    -0.51 |       84 | 58.24%     | ok               |
|          20 | -47.89%  | -72.82%            | -67.63% |    -0.56 |       80 | 52.49%     | ok               |
|          40 | -41.00%  | -72.82%            | -44.53% |    -0.63 |       60 | 28.74%     | ok               |
|          30 | -47.50%  | -72.82%            | -55.52% |    -0.66 |       74 | 41.95%     | ok               |

## ZEC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 214.22%  | 2467.07%           | -41.34% |     1.14 |       40 | 23.56%     | ok               |
|          45 | 211.43%  | 2467.07%           | -39.84% |     1.1  |       44 | 27.01%     | ok               |
|          40 | 136.10%  | 2467.07%           | -54.22% |     0.9  |       48 | 29.69%     | ok               |
|          35 | 76.58%   | 2467.07%           | -58.17% |     0.71 |       52 | 31.23%     | ok               |
|          30 | 58.62%   | 2467.07%           | -60.82% |     0.64 |       56 | 33.52%     | ok               |
