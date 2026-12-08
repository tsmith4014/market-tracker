# Market Tracker Backtest Report

_Generated: 2026-12-08T10:56:16+00:00_

## Data Sources

- Crypto: Kraken -> Coinbase -> CoinGecko OHLC -> CoinPaprika fallback chain.
- Stocks / ETFs / indices: Stooq -> Yahoo Finance fallback chain.
- Data rows are generated from real market APIs. Mock OHLCV rows are not generated.

## Data Freshness

- Rows: **92,831**
- Symbols: **161**
- Date range: **2024-07-17** to **2026-12-08**

## Latest Signals

| symbol     | date                |         close |   composite_score | signal   | data_source   |
|:-----------|:--------------------|--------------:|------------------:|:---------|:--------------|
| COST       | 2026-12-07 00:00:00 |  1096.73      |         41.4167   | LONG     | Yahoo Finance |
| DE         | 2026-12-07 00:00:00 |   661.22      |         33.75     | LONG     | Yahoo Finance |
| DIS        | 2026-12-07 00:00:00 |   132.94      |         75.75     | LONG     | Yahoo Finance |
| DXY-INDEX  | 2026-12-08 00:00:00 |   104.805     |         82.2581   | LONG     | Yahoo Finance |
| IBM        | 2026-12-07 00:00:00 |   268.08      |         80.3333   | LONG     | Yahoo Finance |
| NEM        | 2026-12-07 00:00:00 |   112.52      |         41.6667   | LONG     | Yahoo Finance |
| T          | 2026-12-07 00:00:00 |    22.98      |         33.1667   | LONG     | Yahoo Finance |
| TGT        | 2026-12-07 00:00:00 |   178.7       |         75.25     | LONG     | Yahoo Finance |
| XBI        | 2026-12-07 00:00:00 |   161.6       |         59.25     | LONG     | Yahoo Finance |
| XLB        | 2026-12-07 00:00:00 |    51.72      |         58.8333   | LONG     | Yahoo Finance |
| AAPL       | 2026-12-07 00:00:00 |   349.46      |          1.83333  | NEUTRAL  | Yahoo Finance |
| AAVE-USD   | 2026-12-08 00:00:00 |    90.21      |        -22.5      | NEUTRAL  | Kraken API    |
| ABBV       | 2026-12-07 00:00:00 |   289.37      |         17.8333   | NEUTRAL  | Yahoo Finance |
| ADA-USD    | 2026-12-08 00:00:00 |     0.129256  |        -22.6667   | NEUTRAL  | Kraken API    |
| AGG        | 2026-12-07 00:00:00 |    95.62      |        -37.6667   | NEUTRAL  | Yahoo Finance |
| ALGO-USD   | 2026-12-08 00:00:00 |     0.10859   |         70.6667   | NEUTRAL  | Kraken API    |
| AMAT       | 2026-12-07 00:00:00 |   312.06      |        -59.1667   | NEUTRAL  | Yahoo Finance |
| AMD        | 2026-12-07 00:00:00 |   428.69      |        -46.9167   | NEUTRAL  | Yahoo Finance |
| AMGN       | 2026-12-07 00:00:00 |   481.26      |         61.5      | NEUTRAL  | Yahoo Finance |
| AMZN       | 2026-12-07 00:00:00 |   255.26      |        -17.8333   | NEUTRAL  | Yahoo Finance |
| APT-USD    | 2026-12-08 00:00:00 |     0.3628    |        -21        | NEUTRAL  | Kraken API    |
| ARB-USD    | 2026-12-08 00:00:00 |     0.1061    |        -23        | NEUTRAL  | Kraken API    |
| ARKK       | 2026-12-07 00:00:00 |    70.2       |        -15.75     | NEUTRAL  | Yahoo Finance |
| AVGO       | 2026-12-07 00:00:00 |   310.22      |        -58.1667   | NEUTRAL  | Yahoo Finance |
| BA         | 2026-12-07 00:00:00 |   164.99      |        -24.75     | NEUTRAL  | Yahoo Finance |
| BCH-USD    | 2026-12-08 00:00:00 |   189.84      |        -49.25     | NEUTRAL  | Kraken API    |
| BLK        | 2026-12-07 00:00:00 |  1134.03      |         -8.75     | NEUTRAL  | Yahoo Finance |
| BND        | 2026-12-07 00:00:00 |    70.93      |        -37.6667   | NEUTRAL  | Yahoo Finance |
| BONK-USD   | 2026-12-08 00:00:00 |     1.939e-06 |        -25        | NEUTRAL  | Kraken API    |
| CL         | 2026-12-07 00:00:00 |    98.69      |         28.6667   | NEUTRAL  | Yahoo Finance |
| CMCSA      | 2026-12-07 00:00:00 |    25.16      |          9.66667  | NEUTRAL  | Yahoo Finance |
| COP        | 2026-12-07 00:00:00 |   136.01      |        -12.1667   | NEUTRAL  | Yahoo Finance |
| CRV-USD    | 2026-12-08 00:00:00 |     0.13324   |        -50.3333   | NEUTRAL  | Kraken API    |
| CSCO       | 2026-12-07 00:00:00 |   110.64      |         42        | NEUTRAL  | Yahoo Finance |
| CVX        | 2026-12-07 00:00:00 |   212.02      |         -7.91667  | NEUTRAL  | Yahoo Finance |
| DBC        | 2026-12-07 00:00:00 |    29.43      |        -24.5      | NEUTRAL  | Yahoo Finance |
| DOGE-USD   | 2026-12-08 00:00:00 |     0.0486793 |        -51.25     | NEUTRAL  | Kraken API    |
| EFA        | 2026-12-07 00:00:00 |   101.52      |        -18.3333   | NEUTRAL  | Yahoo Finance |
| EOG        | 2026-12-07 00:00:00 |   149.61      |        -41.0833   | NEUTRAL  | Yahoo Finance |
| ETC-USD    | 2026-12-08 00:00:00 |     4.924     |        -56        | NEUTRAL  | Kraken API    |
| EWJ        | 2026-12-07 00:00:00 |    89.51      |        -26.5      | NEUTRAL  | Yahoo Finance |
| FET-USD    | 2026-12-08 00:00:00 |     0.0897    |        -49.5      | NEUTRAL  | Kraken API    |
| GDX        | 2026-12-07 00:00:00 |    82.2       |         -7.08333  | NEUTRAL  | Yahoo Finance |
| GDXJ       | 2026-12-07 00:00:00 |    99.32      |         -5.08333  | NEUTRAL  | Yahoo Finance |
| GE         | 2026-12-07 00:00:00 |   332.61      |         33.5833   | NEUTRAL  | Yahoo Finance |
| GLD        | 2026-12-07 00:00:00 |   346.38      |         -9.75     | NEUTRAL  | Yahoo Finance |
| GOOGL      | 2026-12-07 00:00:00 |   287.75      |        -24.8333   | NEUTRAL  | Yahoo Finance |
| GRT-USD    | 2026-12-08 00:00:00 |     0.015     |        -29.9167   | NEUTRAL  | Kraken API    |
| HBAR-USD   | 2026-12-08 00:00:00 |     0.04941   |        -23        | NEUTRAL  | Kraken API    |
| HD         | 2026-12-07 00:00:00 |   352.2       |         34.5      | NEUTRAL  | Yahoo Finance |
| HON        | 2026-12-07 00:00:00 |   230.25      |         55.0833   | NEUTRAL  | Yahoo Finance |
| IEF        | 2026-12-07 00:00:00 |    90.97      |        -28.6667   | NEUTRAL  | Yahoo Finance |
| INJ-USD    | 2026-12-08 00:00:00 |     5.049     |        -51.75     | NEUTRAL  | Kraken API    |
| INTC       | 2026-12-07 00:00:00 |    55.64      |        -44.3333   | NEUTRAL  | Yahoo Finance |
| ITA        | 2026-12-07 00:00:00 |    71.94      |         16.8333   | NEUTRAL  | Yahoo Finance |
| IWM        | 2026-12-07 00:00:00 |   271.44      |        -21        | NEUTRAL  | Yahoo Finance |
| JNJ        | 2026-12-07 00:00:00 |   267.91      |        -37.5      | NEUTRAL  | Yahoo Finance |
| KO         | 2026-12-07 00:00:00 |    96.34      |         27.6667   | NEUTRAL  | Yahoo Finance |
| LDO-USD    | 2026-12-08 00:00:00 |     0.1971    |        -25        | NEUTRAL  | Kraken API    |
| LIN        | 2026-12-07 00:00:00 |   522.16      |         11.8333   | NEUTRAL  | Yahoo Finance |
| LINK-USD   | 2026-12-08 00:00:00 |     7.46598   |        -65.25     | NEUTRAL  | Kraken API    |
| LLY        | 2026-12-07 00:00:00 |  1428.54      |         30.3333   | NEUTRAL  | Yahoo Finance |
| LTC-USD    | 2026-12-08 00:00:00 |    35.93      |        -44.75     | NEUTRAL  | Kraken API    |
| MCD        | 2026-12-07 00:00:00 |   284.07      |         24.5      | NEUTRAL  | Yahoo Finance |
| META       | 2026-12-07 00:00:00 |   650.6       |         52.9167   | NEUTRAL  | Yahoo Finance |
| MPC        | 2026-12-07 00:00:00 |   370.3       |         10        | NEUTRAL  | Yahoo Finance |
| MRK        | 2026-12-07 00:00:00 |   143.05      |         34.5      | NEUTRAL  | Yahoo Finance |
| NEAR-USD   | 2026-12-08 00:00:00 |     2.9639    |        -19.75     | NEUTRAL  | Kraken API    |
| NKE        | 2026-12-07 00:00:00 |    34.19      |        -47.3333   | NEUTRAL  | Yahoo Finance |
| NOW        | 2026-12-07 00:00:00 |    83.49      |        -24.25     | NEUTRAL  | Yahoo Finance |
| OP-USD     | 2026-12-08 00:00:00 |     0.06592   |        -20.5      | NEUTRAL  | Kraken API    |
| OXY        | 2026-12-07 00:00:00 |    54.56      |        -29.1667   | NEUTRAL  | Yahoo Finance |
| PEP        | 2026-12-07 00:00:00 |   137.65      |        -57.4167   | NEUTRAL  | Yahoo Finance |
| PEPE-USD   | 2026-12-08 00:00:00 |     3.671e-06 |          3.41667  | NEUTRAL  | Kraken API    |
| PFE        | 2026-12-07 00:00:00 |    28.92      |         48.6667   | NEUTRAL  | Yahoo Finance |
| PG         | 2026-12-07 00:00:00 |   176.77      |         58.1667   | NEUTRAL  | Yahoo Finance |
| PM         | 2026-12-07 00:00:00 |   188.94      |         15.6667   | NEUTRAL  | Yahoo Finance |
| QCOM       | 2026-12-07 00:00:00 |   155.93      |        -53        | NEUTRAL  | Yahoo Finance |
| RTX        | 2026-12-07 00:00:00 |   203.16      |         55.0833   | NEUTRAL  | Yahoo Finance |
| SBUX       | 2026-12-07 00:00:00 |   109.24      |         24.5      | NEUTRAL  | Yahoo Finance |
| SCHW       | 2026-12-07 00:00:00 |    91.2       |        -60.3333   | NEUTRAL  | Yahoo Finance |
| SHIB-USD   | 2026-12-08 00:00:00 |     3.318e-06 |        -19        | NEUTRAL  | Kraken API    |
| SHY        | 2026-12-07 00:00:00 |    81.25      |        -37.0833   | NEUTRAL  | Yahoo Finance |
| SKY-USD    | 2026-12-08 00:00:00 |     0.04506   |        -22.0833   | NEUTRAL  | Kraken API    |
| SLB        | 2026-12-07 00:00:00 |    47.35      |        -26.4167   | NEUTRAL  | Yahoo Finance |
| SNX-USD    | 2026-12-08 00:00:00 |     0.1211    |        -61.0833   | NEUTRAL  | Kraken API    |
| TIA-USD    | 2026-12-08 00:00:00 |     0.2516    |        -49        | NEUTRAL  | Kraken API    |
| TLT        | 2026-12-07 00:00:00 |    80.63      |        -28.6667   | NEUTRAL  | Yahoo Finance |
| TMO        | 2026-12-07 00:00:00 |   709.34      |         46.3333   | NEUTRAL  | Yahoo Finance |
| TMUS       | 2026-12-07 00:00:00 |   168.87      |        -10.8333   | NEUTRAL  | Yahoo Finance |
| TSLA       | 2026-12-07 00:00:00 |   368.12      |        -25.75     | NEUTRAL  | Yahoo Finance |
| TXN        | 2026-12-07 00:00:00 |   274.31      |        -29        | NEUTRAL  | Yahoo Finance |
| UNH        | 2026-12-07 00:00:00 |   358.6       |        -28        | NEUTRAL  | Yahoo Finance |
| UPS        | 2026-12-07 00:00:00 |   116.07      |         59.8333   | NEUTRAL  | Yahoo Finance |
| USO        | 2026-12-07 00:00:00 |   135.47      |         -4.66667  | NEUTRAL  | Yahoo Finance |
| VEA        | 2026-12-07 00:00:00 |    67.79      |         -6        | NEUTRAL  | Yahoo Finance |
| VIXY       | 2026-12-07 00:00:00 |    20.64      |          1.83333  | NEUTRAL  | Yahoo Finance |
| VNQ        | 2026-12-07 00:00:00 |    96.25      |         31.8333   | NEUTRAL  | Yahoo Finance |
| VZ         | 2026-12-07 00:00:00 |    48.72      |         48.8333   | NEUTRAL  | Yahoo Finance |
| WIF-USD    | 2026-12-08 00:00:00 |     0.1249    |        -29.5833   | NEUTRAL  | Kraken API    |
| WMT        | 2026-12-07 00:00:00 |   125.72      |        -13.3333   | NEUTRAL  | Yahoo Finance |
| XLC        | 2026-12-07 00:00:00 |   109.91      |         18.5833   | NEUTRAL  | Yahoo Finance |
| XLE        | 2026-12-07 00:00:00 |    62.49      |         -0.666667 | NEUTRAL  | Yahoo Finance |
| XLF        | 2026-12-07 00:00:00 |    56.25      |         -6.25     | NEUTRAL  | Yahoo Finance |
| XLI        | 2026-12-07 00:00:00 |   166.91      |         -7.91667  | NEUTRAL  | Yahoo Finance |
| XLP        | 2026-12-07 00:00:00 |    92.45      |         38.1667   | NEUTRAL  | Yahoo Finance |
| XLU        | 2026-12-07 00:00:00 |    44.16      |         37.5833   | NEUTRAL  | Yahoo Finance |
| XLV        | 2026-12-07 00:00:00 |   185.34      |         32.3333   | NEUTRAL  | Yahoo Finance |
| XLY        | 2026-12-07 00:00:00 |   117.33      |          6.33333  | NEUTRAL  | Yahoo Finance |
| XOM        | 2026-12-07 00:00:00 |   162.15      |         -2.16667  | NEUTRAL  | Yahoo Finance |
| ZEC-USD    | 2026-12-08 00:00:00 |   756.32      |        -23.75     | NEUTRAL  | Kraken API    |
| ADBE       | 2026-12-07 00:00:00 |   214.91      |        -46.4167   | SHORT    | Yahoo Finance |
| ATOM-USD   | 2026-12-08 00:00:00 |     1.0394    |        -51.6667   | SHORT    | Kraken API    |
| AVAX-USD   | 2026-12-08 00:00:00 |     5.78      |        -31.8333   | SHORT    | Kraken API    |
| BAC        | 2026-12-07 00:00:00 |    46.54      |        -56.5833   | SHORT    | Yahoo Finance |
| BITO       | 2026-12-07 00:00:00 |    12.64      |        -49.9167   | SHORT    | Yahoo Finance |
| BTC-USD    | 2026-12-08 00:00:00 | 47368.1       |        -50.3333   | SHORT    | Kraken API    |
| C          | 2026-12-07 00:00:00 |   115.24      |        -43.25     | SHORT    | Yahoo Finance |
| CAT        | 2026-12-07 00:00:00 |   563.69      |        -33.75     | SHORT    | Yahoo Finance |
| COMP-USD   | 2026-12-08 00:00:00 |    11.28      |        -57.3333   | SHORT    | Kraken API    |
| CRM        | 2026-12-07 00:00:00 |   180.21      |        -37.5833   | SHORT    | Yahoo Finance |
| DASH-USD   | 2026-12-08 00:00:00 |    29.837     |        -38        | SHORT    | Kraken API    |
| DIA        | 2026-12-07 00:00:00 |   504.42      |        -33        | SHORT    | Yahoo Finance |
| DOT-USD    | 2026-12-08 00:00:00 |     0.5394    |        -37.5      | SHORT    | Kraken API    |
| EEM        | 2026-12-07 00:00:00 |    58.03      |        -33.75     | SHORT    | Yahoo Finance |
| ETH-USD    | 2026-12-08 00:00:00 |  1441.58      |        -39.1667   | SHORT    | Kraken API    |
| FCX        | 2026-12-07 00:00:00 |    52.54      |        -37.75     | SHORT    | Yahoo Finance |
| FIL-USD    | 2026-12-08 00:00:00 |     0.4052    |        -43.3333   | SHORT    | Kraken API    |
| FXI        | 2026-12-07 00:00:00 |    31.32      |        -54.9167   | SHORT    | Yahoo Finance |
| GS         | 2026-12-07 00:00:00 |   801.5       |        -53.75     | SHORT    | Yahoo Finance |
| HYG        | 2026-12-07 00:00:00 |    76.16      |        -48.0833   | SHORT    | Yahoo Finance |
| IBIT       | 2026-12-07 00:00:00 |    26.96      |        -51.6667   | SHORT    | Yahoo Finance |
| ICP-USD    | 2026-12-08 00:00:00 |     1.62      |        -53.9167   | SHORT    | Kraken API    |
| IEMG       | 2026-12-07 00:00:00 |    70.84      |        -33.75     | SHORT    | Yahoo Finance |
| INTU       | 2026-12-07 00:00:00 |   273.77      |        -51.5833   | SHORT    | Yahoo Finance |
| JPM        | 2026-12-07 00:00:00 |   314.78      |        -44.3333   | SHORT    | Yahoo Finance |
| LRCX       | 2026-12-07 00:00:00 |   190.42      |        -43.4167   | SHORT    | Yahoo Finance |
| MS         | 2026-12-07 00:00:00 |   167.29      |        -53.75     | SHORT    | Yahoo Finance |
| MSFT       | 2026-12-07 00:00:00 |   458.57      |        -39.6667   | SHORT    | Yahoo Finance |
| MU         | 2026-12-07 00:00:00 |   678.12      |        -38        | SHORT    | Yahoo Finance |
| NFLX       | 2026-12-07 00:00:00 |    58.98      |        -34.5833   | SHORT    | Yahoo Finance |
| NVDA       | 2026-12-07 00:00:00 |   130.87      |        -41.75     | SHORT    | Yahoo Finance |
| ORCL       | 2026-12-07 00:00:00 |    94.8       |        -62.25     | SHORT    | Yahoo Finance |
| POL-USD    | 2026-12-08 00:00:00 |     0.06072   |        -53.3333   | SHORT    | Kraken API    |
| QQQ        | 2026-12-07 00:00:00 |   644.16      |        -30        | SHORT    | Yahoo Finance |
| RENDER-USD | 2026-12-08 00:00:00 |     1.11      |        -46.5      | SHORT    | Kraken API    |
| SLV        | 2026-12-07 00:00:00 |    40.89      |        -32.25     | SHORT    | Yahoo Finance |
| SMH        | 2026-12-07 00:00:00 |   423.32      |        -37.4167   | SHORT    | Yahoo Finance |
| SOL-USD    | 2026-12-08 00:00:00 |    59.7       |        -51.25     | SHORT    | Kraken API    |
| SOXX       | 2026-12-07 00:00:00 |   131.86      |        -37.4167   | SHORT    | Yahoo Finance |
| SPY        | 2026-12-07 00:00:00 |   721.14      |        -31.6667   | SHORT    | Yahoo Finance |
| SUSHI-USD  | 2026-12-08 00:00:00 |     0.1261    |        -47        | SHORT    | Kraken API    |
| TRX-USD    | 2026-12-08 00:00:00 |     0.268109  |        -58.6667   | SHORT    | Kraken API    |
| UNI-USD    | 2026-12-08 00:00:00 |     3.9571    |        -40        | SHORT    | Kraken API    |
| VTI        | 2026-12-07 00:00:00 |   356.1       |        -31.6667   | SHORT    | Yahoo Finance |
| VWO        | 2026-12-07 00:00:00 |    53.48      |        -33.75     | SHORT    | Yahoo Finance |
| WFC        | 2026-12-07 00:00:00 |    79.85      |        -33.5833   | SHORT    | Yahoo Finance |
| XLK        | 2026-12-07 00:00:00 |   157.23      |        -30        | SHORT    | Yahoo Finance |
| XLM-USD    | 2026-12-08 00:00:00 |     0.123249  |        -31.5      | SHORT    | Kraken API    |
| XRP-USD    | 2026-12-08 00:00:00 |     0.79156   |        -49.6667   | SHORT    | Kraken API    |
| YFI-USD    | 2026-12-08 00:00:00 |  1442.7       |        -34        | SHORT    | Kraken API    |

## Edge Summary

- Symbols with trades: **161** of 161
- Beat buy-and-hold: **37.89%** of traded symbols
- Positive return: **36.02%** of traded symbols
- Median strategy return: **-7.90%** (benchmark **13.63%**)
- Median excess vs benchmark: **-18.54%**
- Median Sharpe: **-0.05**
- Median exposure: **45.09%**

> Edge is real only if both _beat buy-and-hold_ and _median excess_ are convincingly positive across many symbols. Treat a single high-return symbol as noise.

## Portfolio Backtest

Actual capital-allocation books (not per-symbol averages). Benchmarks: `equal_weight_buyhold` (whole tracked universe), `spy_buyhold` (100% SPY), and `sixty_forty` (60% SPY / 40% AGG). `high_conf_voltarget` inverse-vol-weights the HIGH-confidence book; `conviction_long_short` is market-neutral. Judge on **Sharpe** and **max_drawdown** out-of-sample, not raw return: a fully-invested long book wins on return in a bull market but carries all the risk.

| strategy              | scope         | ann_return   | ann_vol   |   sharpe | max_drawdown   | total_return   |   avg_gross_exposure |
|:----------------------|:--------------|:-------------|:----------|---------:|:---------------|:---------------|---------------------:|
| equal_weight_buyhold  | full          | 3.20%        | 28.03%    |     0.11 | -39.53%        | -2.20%         |                 1    |
| equal_weight_buyhold  | out_of_sample | 10.25%       | 26.26%    |     0.39 | -24.61%        | 7.52%          |                 1    |
| all_signals_ew        | full          | -11.53%      | 24.15%    |    -0.48 | -50.85%        | -35.54%        |                 1    |
| all_signals_ew        | out_of_sample | -7.06%       | 22.73%    |    -0.31 | -22.67%        | -9.74%         |                 1    |
| high_conf_ew          | full          | -2.96%       | 31.32%    |    -0.09 | -33.91%        | -21.09%        |                 0.89 |
| high_conf_ew          | out_of_sample | 4.67%        | 26.61%    |     0.18 | -27.61%        | 1.21%          |                 0.89 |
| high_conf_voltarget   | full          | -5.19%       | 28.11%    |    -0.18 | -29.61%        | -24.07%        |                 0.89 |
| high_conf_voltarget   | out_of_sample | -1.64%       | 21.63%    |    -0.08 | -26.59%        | -4.17%         |                 0.89 |
| conviction_long_short | full          | -18.08%      | 22.32%    |    -0.81 | -52.15%        | -46.53%        |                 0.96 |
| conviction_long_short | out_of_sample | -8.98%       | 18.77%    |    -0.48 | -21.36%        | -10.81%        |                 0.96 |
| spy_buyhold           | full          | -0.26%       | 14.21%    |    -0.02 | -19.00%        | -3.76%         |                 0.79 |
| spy_buyhold           | out_of_sample | -7.49%       | 11.48%    |    -0.65 | -16.32%        | -8.30%         |                 0.79 |
| sixty_forty           | full          | -0.74%       | 8.87%     |    -0.08 | -12.11%        | -3.36%         |                 0.79 |
| sixty_forty           | out_of_sample | -6.13%       | 7.39%     |    -0.83 | -11.02%        | -6.58%         |                 0.79 |

## Walk-Forward Robustness

Each book measured across contiguous time folds (each a different regime). A book has durable edge only if `mean_sharpe` is positive, `min_sharpe` isn't deeply negative, and `pct_positive_folds` is high — a single great fold doesn't count. `fold_sharpes` lists each fold oldest-to-newest.

| strategy              |   n_folds |   mean_sharpe |   median_sharpe |   min_sharpe | pct_positive_folds   | mean_return   | fold_sharpes                 |
|:----------------------|----------:|--------------:|----------------:|-------------:|:---------------------|:--------------|:-----------------------------|
| equal_weight_buyhold  |         5 |          0.28 |            0.33 |        -0.76 | 80.00%               | 0.20%         | 0.86;0.76;-0.76;0.33;0.21    |
| all_signals_ew        |         5 |         -0.74 |           -0.74 |        -2.1  | 20.00%               | -8.19%        | -2.10;-0.93;-0.29;-0.74;0.37 |
| high_conf_ew          |         5 |         -0.08 |           -0.06 |        -0.91 | 40.00%               | -4.17%        | 0.30;-0.91;0.41;-0.13;-0.06  |
| high_conf_voltarget   |         5 |         -0.2  |           -0.17 |        -0.81 | 40.00%               | -5.03%        | 0.24;-0.81;0.39;-0.17;-0.65  |
| conviction_long_short |         5 |         -0.93 |           -0.82 |        -2.26 | 20.00%               | -11.10%       | -2.26;-0.82;-0.01;-2.00;0.44 |
| spy_buyhold           |         5 |         -0.2  |           -0.16 |        -1.74 | 40.00%               | -0.53%        | 0.84;0.56;-0.52;-0.16;-1.74  |
| sixty_forty           |         5 |         -0.3  |           -0.45 |        -1.9  | 40.00%               | -0.57%        | 0.83;0.60;-0.59;-0.45;-1.90  |

## Strategy Comparison

Each decision rule backtested over the same data. `out_of_sample` is the most recent ~35% of each symbol's history (unseen tail). A rule has real edge only if `median_excess` and `beat_benchmark_pct` stay positive out-of-sample, not just full-sample.

| strategy        | scope         |   symbols | beat_benchmark_pct   | positive_pct   | median_return   | median_benchmark   | median_excess   |   median_sharpe |   total_trades |
|:----------------|:--------------|----------:|:---------------------|:---------------|:----------------|:-------------------|:----------------|----------------:|---------------:|
| trend           | full          |       161 | 37.89%               | 36.02%         | -7.90%          | 13.63%             | -18.54%         |           -0.05 |          11449 |
| trend           | out_of_sample |       161 | 49.07%               | 44.72%         | -0.88%          | -4.68%             | -0.53%          |            0.02 |           3970 |
| mean_reversion  | full          |       159 | 42.14%               | 50.31%         | 0.07%           | 13.63%             | -11.56%         |            0.04 |           1292 |
| mean_reversion  | out_of_sample |       131 | 59.54%               | 58.02%         | 0.41%           | -5.05%             | 4.61%           |            0.54 |            444 |
| regime_adaptive | full          |       161 | 37.89%               | 34.78%         | -7.90%          | 13.63%             | -19.83%         |           -0.04 |          11715 |
| regime_adaptive | out_of_sample |       161 | 48.45%               | 45.34%         | -0.65%          | -4.68%             | -1.18%          |            0.04 |           4075 |

## Signal Calibration

Realized forward return in the signal's direction, grouped by confidence. HIGH should outrank LOW for the confidence score to be meaningful.

| confidence_level   |   horizon |     n | mean_return   | median_return   | win_rate   |
|:-------------------|----------:|------:|:--------------|:----------------|:-----------|
| HIGH               |         5 |  7537 | 0.16%         | 0.06%           | 50.99%     |
| MEDIUM             |         5 | 29791 | 0.15%         | 0.09%           | 50.99%     |
| LOW                |         5 |  3731 | -0.14%        | -0.19%          | 48.24%     |
| ALL                |         5 | 41059 | 0.13%         | 0.06%           | 50.74%     |
| HIGH               |        10 |  7512 | 0.52%         | 0.11%           | 51.24%     |
| MEDIUM             |        10 | 29570 | 0.44%         | 0.15%           | 51.31%     |
| LOW                |        10 |  3696 | -0.19%        | -0.13%          | 48.86%     |
| ALL                |        10 | 40778 | 0.40%         | 0.12%           | 51.07%     |
| HIGH               |        20 |  7378 | 1.26%         | 0.30%           | 52.48%     |
| MEDIUM             |        20 | 28913 | 1.35%         | 0.69%           | 54.00%     |
| LOW                |        20 |  3603 | 0.18%         | -0.27%          | 48.85%     |
| ALL                |        20 | 39894 | 1.23%         | 0.55%           | 53.25%     |

## Backtest Summary

### Data Quality / Signal Availability

- **ok**: 161 symbols

| symbol     |   trades | return   | benchmark_return   | mdd     |   sharpe | exposure   | skipped_reason   |
|:-----------|---------:|:---------|:-------------------|:--------|---------:|:-----------|:-----------------|
| AAPL       |       67 | -13.84%  | 52.68%             | -20.65% |    -0.2  | 45.59%     | ok               |
| AAVE-USD   |       75 | -49.78%  | -67.05%            | -68.39% |    -0.42 | 44.06%     | ok               |
| ABBV       |       64 | -14.99%  | 65.10%             | -30.52% |    -0.27 | 48.92%     | ok               |
| ADA-USD    |       74 | -21.94%  | -77.54%            | -52.70% |    -0.05 | 48.28%     | ok               |
| ADBE       |       72 | -4.95%   | -61.83%            | -31.20% |     0.06 | 52.75%     | ok               |
| AGG        |       63 | -6.99%   | -2.94%             | -10.20% |    -1.06 | 34.94%     | ok               |
| ALGO-USD   |       80 | -3.14%   | -37.81%            | -39.94% |     0.2  | 42.15%     | ok               |
| AMAT       |       71 | -29.86%  | 41.80%             | -51.11% |    -0.16 | 50.25%     | ok               |
| AMD        |       52 | 41.00%   | 168.89%            | -38.64% |     0.56 | 35.77%     | ok               |
| AMGN       |       65 | -15.97%  | 43.37%             | -34.19% |    -0.27 | 52.25%     | ok               |
| AMZN       |       82 | -57.42%  | 35.83%             | -59.09% |    -1.68 | 37.94%     | ok               |
| APT-USD    |       74 | 3.12%    | -91.79%            | -56.73% |     0.29 | 43.68%     | ok               |
| ARB-USD    |       77 | -1.61%   | -67.61%            | -45.88% |     0.27 | 44.25%     | ok               |
| ARKK       |       87 | -34.34%  | 44.95%             | -36.50% |    -0.51 | 45.26%     | ok               |
| ATOM-USD   |       84 | -64.45%  | -74.09%            | -68.20% |    -1.07 | 46.17%     | ok               |
| AVAX-USD   |       66 | -37.58%  | -67.76%            | -50.52% |    -0.35 | 40.42%     | ok               |
| AVGO       |       66 | -13.26%  | 98.88%             | -44.82% |     0    | 37.94%     | ok               |
| BA         |       61 | 20.63%   | -10.74%            | -24.47% |     0.44 | 53.91%     | ok               |
| BAC        |       82 | -2.94%   | 5.82%              | -21.06% |     0    | 49.75%     | ok               |
| BCH-USD    |       82 | -17.52%  | -61.18%            | -54.04% |     0.02 | 48.85%     | ok               |
| BITO       |       81 | 14.67%   | -72.06%            | -37.35% |     0.34 | 42.10%     | ok               |
| BLK        |       79 | -14.72%  | 34.83%             | -26.90% |    -0.34 | 45.59%     | ok               |
| BND        |       74 | -8.37%   | -2.97%             | -11.49% |    -1.27 | 35.77%     | ok               |
| BONK-USD   |       70 | 43.07%   | -89.77%            | -45.22% |     0.58 | 45.40%     | ok               |
| BTC-USD    |       79 | 6.93%    | -56.24%            | -25.52% |     0.26 | 55.17%     | ok               |
| C          |       83 | -38.95%  | 70.45%             | -37.87% |    -0.89 | 46.26%     | ok               |
| CAT        |       70 | 30.88%   | 57.54%             | -20.87% |     0.54 | 52.25%     | ok               |
| CL         |       58 | 6.47%    | -0.70%             | -14.32% |     0.26 | 38.94%     | ok               |
| CMCSA      |       84 | -35.27%  | -33.86%            | -45.88% |    -0.82 | 45.76%     | ok               |
| COMP-USD   |       95 | -32.91%  | -72.55%            | -52.17% |    -0.15 | 48.28%     | ok               |
| COP        |       70 | -16.85%  | 17.17%             | -39.95% |    -0.22 | 44.43%     | ok               |
| COST       |       58 | 3.73%    | 29.59%             | -31.32% |     0.18 | 42.60%     | ok               |
| CRM        |       68 | -13.02%  | -28.27%            | -35.25% |    -0.06 | 48.42%     | ok               |
| CRV-USD    |       64 | 187.92%  | -73.25%            | -39.04% |     1.25 | 37.93%     | ok               |
| CSCO       |       66 | -0.63%   | 128.03%            | -29.91% |     0.11 | 51.58%     | ok               |
| CVX        |       73 | -15.48%  | 31.50%             | -26.75% |    -0.33 | 44.59%     | ok               |
| DASH-USD   |       59 | -12.96%  | 50.42%             | -64.43% |     0.3  | 29.89%     | ok               |
| DBC        |       66 | -8.70%   | 27.62%             | -24.10% |    -0.22 | 37.27%     | ok               |
| DE         |       76 | -10.43%  | 71.69%             | -18.62% |    -0.13 | 43.09%     | ok               |
| DIA        |       72 | -14.92%  | 22.45%             | -16.20% |    -0.82 | 40.93%     | ok               |
| DIS        |       60 | 18.08%   | 36.61%             | -27.81% |     0.45 | 48.92%     | ok               |
| DOGE-USD   |       67 | -23.28%  | -70.35%            | -60.33% |    -0.07 | 46.55%     | ok               |
| DOT-USD    |       80 | -55.15%  | -83.93%            | -65.73% |    -0.55 | 42.91%     | ok               |
| DXY-INDEX  |       40 | 0.51%    | -2.99%             | -5.13%  |     0.1  | 33.33%     | ok               |
| EEM        |       70 | -6.49%   | 33.19%             | -22.68% |    -0.1  | 41.93%     | ok               |
| EFA        |       66 | -13.55%  | 25.61%             | -13.66% |    -0.58 | 37.94%     | ok               |
| EOG        |       76 | -34.46%  | 13.02%             | -47.70% |    -0.77 | 43.09%     | ok               |
| ETC-USD    |       58 | 6.42%    | -69.90%            | -46.79% |     0.26 | 38.12%     | ok               |
| ETH-USD    |       65 | 129.03%  | -42.73%            | -30.11% |     1.19 | 50.00%     | ok               |
| EWJ        |       70 | -29.58%  | 25.22%             | -29.26% |    -1.01 | 38.27%     | ok               |
| FCX        |       69 | -19.61%  | 8.33%              | -46.21% |    -0.11 | 48.09%     | ok               |
| FET-USD    |       81 | -34.58%  | -86.45%            | -66.52% |    -0.09 | 46.93%     | ok               |
| FIL-USD    |       65 | 6.35%    | -82.00%            | -58.54% |     0.29 | 39.27%     | ok               |
| FXI        |       48 | -1.19%   | 19.31%             | -23.91% |     0.06 | 32.45%     | ok               |
| GDX        |       68 | -7.96%   | 113.84%            | -34.29% |     0.02 | 44.59%     | ok               |
| GDXJ       |       72 | -31.92%  | 108.83%            | -37.37% |    -0.35 | 44.26%     | ok               |
| GE         |       87 | -20.19%  | 112.31%            | -33.43% |    -0.28 | 50.58%     | ok               |
| GLD        |       54 | 5.20%    | 52.44%             | -19.12% |     0.21 | 47.09%     | ok               |
| GOOGL      |       57 | 65.58%   | 58.96%             | -15.14% |     1.03 | 47.92%     | ok               |
| GRT-USD    |       69 | 74.68%   | -81.81%            | -35.55% |     0.8  | 44.83%     | ok               |
| GS         |       70 | 0.54%    | 59.60%             | -21.94% |     0.11 | 48.25%     | ok               |
| HBAR-USD   |       46 | -42.29%  | -52.09%            | -56.47% |    -0.64 | 41.51%     | ok               |
| HD         |       63 | 11.55%   | -5.29%             | -17.15% |     0.35 | 45.76%     | ok               |
| HON        |       84 | -27.32%  | 5.78%              | -33.27% |    -0.69 | 51.41%     | ok               |
| HYG        |       89 | -6.50%   | -2.61%             | -10.11% |    -0.72 | 39.60%     | ok               |
| IBIT       |       46 | 97.56%   | -29.07%            | -18.95% |     1.16 | 37.55%     | ok               |
| IBM        |       77 | -27.06%  | 43.01%             | -51.45% |    -0.32 | 50.08%     | ok               |
| ICP-USD    |       72 | -6.15%   | -66.06%            | -46.03% |     0.21 | 39.08%     | ok               |
| IEF        |       78 | -10.41%  | -4.39%             | -12.29% |    -1.37 | 35.44%     | ok               |
| IEMG       |       66 | -5.33%   | 29.51%             | -25.12% |    -0.08 | 41.93%     | ok               |
| INJ-USD    |       53 | -4.23%   | -52.35%            | -62.99% |     0.21 | 38.70%     | ok               |
| INTC       |       76 | 46.15%   | 61.46%             | -60.60% |     0.56 | 50.58%     | ok               |
| INTU       |       75 | -11.17%  | -58.45%            | -34.43% |    -0.04 | 46.26%     | ok               |
| ITA        |       70 | 0.35%    | 59.11%             | -22.46% |     0.09 | 46.59%     | ok               |
| IWM        |       56 | 12.11%   | 22.13%             | -8.62%  |     0.48 | 34.11%     | ok               |
| JNJ        |       64 | 8.54%    | 71.10%             | -17.51% |     0.34 | 47.75%     | ok               |
| JPM        |       81 | -32.12%  | 45.15%             | -32.85% |    -0.98 | 44.93%     | ok               |
| KO         |       54 | 24.52%   | 47.74%             | -8.64%  |     0.83 | 40.27%     | ok               |
| LDO-USD    |       74 | 94.85%   | -72.78%            | -47.22% |     0.86 | 49.62%     | ok               |
| LIN        |       72 | -5.95%   | 16.22%             | -20.61% |    -0.14 | 41.93%     | ok               |
| LINK-USD   |       72 | 26.86%   | -43.57%            | -35.01% |     0.48 | 43.87%     | ok               |
| LLY        |       80 | -36.64%  | 57.75%             | -53.42% |    -0.59 | 47.75%     | ok               |
| LRCX       |       82 | -11.89%  | 96.78%             | -54.32% |     0.09 | 45.42%     | ok               |
| LTC-USD    |       65 | 33.66%   | -58.99%            | -32.28% |     0.55 | 50.77%     | ok               |
| MCD        |       77 | 5.71%    | 8.84%              | -22.20% |     0.25 | 41.93%     | ok               |
| META       |       74 | -38.28%  | 40.83%             | -45.07% |    -0.63 | 48.59%     | ok               |
| MPC        |       70 | 11.57%   | 123.67%            | -33.74% |     0.31 | 53.41%     | ok               |
| MRK        |       67 | -25.76%  | 13.63%             | -35.95% |    -0.51 | 43.93%     | ok               |
| MS         |       73 | -7.89%   | 56.40%             | -27.79% |    -0.1  | 47.59%     | ok               |
| MSFT       |       81 | -27.15%  | 3.39%              | -36.69% |    -0.59 | 49.08%     | ok               |
| MU         |       55 | 73.99%   | 467.46%            | -64.76% |     0.71 | 50.92%     | ok               |
| NEAR-USD   |       67 | 110.11%  | 37.86%             | -47.35% |     0.9  | 43.87%     | ok               |
| NEM        |       76 | -37.88%  | 133.11%            | -41.53% |    -0.5  | 48.42%     | ok               |
| NFLX       |       84 | -3.19%   | -8.91%             | -27.17% |     0.04 | 49.08%     | ok               |
| NKE        |       91 | -50.75%  | -53.21%            | -55.35% |    -0.93 | 46.09%     | ok               |
| NOW        |       75 | 0.47%    | -43.29%            | -42.66% |     0.21 | 50.75%     | ok               |
| NVDA       |       79 | -13.89%  | 9.85%              | -47.95% |     0.05 | 55.97%     | ok               |
| OP-USD     |       66 | 7.66%    | -87.61%            | -57.54% |     0.31 | 37.16%     | ok               |
| ORCL       |       60 | 80.92%   | -31.93%            | -33.21% |     0.78 | 48.59%     | ok               |
| OXY        |       65 | 7.05%    | -13.60%            | -28.48% |     0.24 | 44.59%     | ok               |
| PEP        |       74 | 0.59%    | -18.98%            | -21.35% |     0.09 | 46.26%     | ok               |
| PEPE-USD   |       76 | -43.34%  | -62.14%            | -67.56% |    -0.19 | 48.47%     | ok               |
| PFE        |       83 | -39.43%  | -3.70%             | -46.97% |    -1.23 | 38.10%     | ok               |
| PG         |       57 | -12.30%  | 4.33%              | -23.32% |    -0.38 | 39.10%     | ok               |
| PM         |       79 | -12.25%  | 74.44%             | -38.30% |    -0.19 | 47.42%     | ok               |
| POL-USD    |       83 | 23.58%   | -66.76%            | -46.25% |     0.45 | 50.19%     | ok               |
| QCOM       |       77 | -35.78%  | -18.62%            | -50.90% |    -0.37 | 40.10%     | ok               |
| QQQ        |       72 | -1.56%   | 33.71%             | -15.84% |     0.05 | 41.93%     | ok               |
| RENDER-USD |       92 | -48.63%  | -64.97%            | -59.22% |    -0.38 | 46.36%     | ok               |
| RTX        |       73 | 17.80%   | 93.50%             | -16.99% |     0.46 | 52.91%     | ok               |
| SBUX       |       68 | -10.17%  | 45.46%             | -29.22% |    -0.12 | 40.10%     | ok               |
| SCHW       |       84 | -20.31%  | 42.95%             | -31.92% |    -0.44 | 48.25%     | ok               |
| SHIB-USD   |       79 | -28.99%  | -71.07%            | -48.01% |    -0.23 | 52.87%     | ok               |
| SHY        |       54 | -1.90%   | -0.91%             | -3.30%  |    -0.63 | 38.94%     | ok               |
| SKY-USD    |       87 | -43.50%  | -41.53%            | -62.85% |    -0.46 | 47.51%     | ok               |
| SLB        |       72 | -40.85%  | -3.17%             | -55.82% |    -0.79 | 49.08%     | ok               |
| SLV        |       66 | 44.50%   | 47.78%             | -36.45% |     0.63 | 44.43%     | ok               |
| SMH        |       52 | 43.32%   | 66.52%             | -33.97% |     0.65 | 42.43%     | ok               |
| SNX-USD    |       60 | -11.49%  | -78.41%            | -50.74% |     0.07 | 34.87%     | ok               |
| SOL-USD    |       72 | 18.95%   | -59.55%            | -45.52% |     0.41 | 59.96%     | ok               |
| SOXX       |       59 | 39.24%   | 62.68%             | -40.34% |     0.59 | 41.76%     | ok               |
| SPY        |       67 | -9.59%   | 29.48%             | -16.47% |    -0.29 | 45.09%     | ok               |
| SUSHI-USD  |       91 | -61.15%  | -78.84%            | -79.62% |    -0.69 | 45.59%     | ok               |
| T          |       70 | 49.01%   | 19.94%             | -17.01% |     0.9  | 56.41%     | ok               |
| TGT        |       60 | 0.81%    | 14.60%             | -32.83% |     0.12 | 39.77%     | ok               |
| TIA-USD    |       85 | -47.22%  | -83.12%            | -73.30% |    -0.27 | 42.72%     | ok               |
| TLT        |       74 | -22.42%  | -14.40%            | -24.39% |    -1.65 | 36.11%     | ok               |
| TMO        |       65 | 42.29%   | 27.80%             | -18.85% |     0.79 | 55.24%     | ok               |
| TMUS       |       74 | -5.56%   | -8.00%             | -33.05% |    -0.02 | 45.92%     | ok               |
| TRX-USD    |       58 | 34.04%   | -5.34%             | -21.53% |     0.92 | 52.11%     | ok               |
| TSLA       |       76 | -50.56%  | 48.14%             | -57.75% |    -0.54 | 39.60%     | ok               |
| TXN        |       83 | -30.99%  | 34.29%             | -46.56% |    -0.36 | 48.25%     | ok               |
| UNH        |       72 | 23.16%   | -37.45%            | -26.31% |     0.45 | 48.25%     | ok               |
| UNI-USD    |       80 | 10.10%   | -46.01%            | -60.31% |     0.37 | 52.11%     | ok               |
| UPS        |       73 | -33.71%  | -21.24%            | -41.37% |    -0.61 | 45.42%     | ok               |
| USO        |       71 | -14.17%  | 68.04%             | -43.75% |    -0.07 | 32.61%     | ok               |
| VEA        |       66 | -7.90%   | 32.61%             | -17.88% |    -0.29 | 41.10%     | ok               |
| VIXY       |      102 | -85.02%  | -51.46%            | -91.74% |    -1.15 | 32.45%     | ok               |
| VNQ        |       70 | -19.44%  | 7.25%              | -24.66% |    -0.81 | 40.10%     | ok               |
| VTI        |       73 | -18.41%  | 29.42%             | -20.96% |    -0.65 | 45.42%     | ok               |
| VWO        |       82 | -16.78%  | 19.51%             | -25.04% |    -0.53 | 40.77%     | ok               |
| VZ         |       84 | -26.21%  | 15.92%             | -31.67% |    -0.79 | 43.09%     | ok               |
| WFC        |       86 | -24.20%  | 31.10%             | -32.74% |    -0.45 | 46.92%     | ok               |
| WIF-USD    |       66 | -1.08%   | -85.23%            | -52.76% |     0.27 | 45.40%     | ok               |
| WMT        |       69 | 5.98%    | 77.00%             | -25.96% |     0.23 | 48.59%     | ok               |
| XBI        |       60 | -3.53%   | 61.92%             | -19.01% |    -0.01 | 37.27%     | ok               |
| XLB        |       66 | -11.57%  | 12.64%             | -22.10% |    -0.36 | 35.27%     | ok               |
| XLC        |       61 | 0.51%    | 28.49%             | -12.33% |     0.08 | 46.76%     | ok               |
| XLE        |       74 | -4.20%   | 34.07%             | -34.77% |    -0.02 | 48.75%     | ok               |
| XLF        |       80 | -11.60%  | 28.37%             | -23.61% |    -0.35 | 48.92%     | ok               |
| XLI        |       82 | -12.31%  | 31.89%             | -20.09% |    -0.47 | 41.93%     | ok               |
| XLK        |       48 | 29.94%   | 40.16%             | -19.09% |     0.64 | 43.59%     | ok               |
| XLM-USD    |       69 | 3.16%    | -48.28%            | -54.74% |     0.26 | 50.38%     | ok               |
| XLP        |       61 | 17.17%   | 17.41%             | -8.04%  |     0.8  | 42.60%     | ok               |
| XLU        |       73 | -2.67%   | 25.97%             | -20.40% |    -0.07 | 41.93%     | ok               |
| XLV        |       76 | -22.15%  | 23.12%             | -23.11% |    -0.99 | 38.44%     | ok               |
| XLY        |       84 | -12.74%  | 22.57%             | -22.28% |    -0.32 | 46.76%     | ok               |
| XOM        |       59 | 4.26%    | 37.84%             | -20.29% |     0.19 | 37.44%     | ok               |
| XRP-USD    |       72 | 0.24%    | -64.31%            | -35.52% |     0.19 | 37.93%     | ok               |
| YFI-USD    |       78 | -44.46%  | -71.33%            | -52.48% |    -0.58 | 42.53%     | ok               |
| ZEC-USD    |       54 | 89.56%   | 1829.39%           | -56.50% |     0.75 | 34.87%     | ok               |

## AAPL Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -8.45%   | 52.68%             | -21.71% |    -0.06 |       76 | 50.42%     | ok               |
|          15 | -12.50%  | 52.68%             | -23.82% |    -0.14 |       85 | 57.90%     | ok               |
|          30 | -13.84%  | 52.68%             | -20.65% |    -0.2  |       67 | 45.59%     | ok               |
|          35 | -15.08%  | 52.68%             | -22.04% |    -0.24 |       67 | 44.26%     | ok               |
|          25 | -17.33%  | 52.68%             | -22.37% |    -0.28 |       77 | 47.75%     | ok               |

## AAVE-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -16.65%  | -67.05%            | -48.55% |     0.04 |       55 | 37.16%     | ok               |
|          50 | -12.33%  | -67.05%            | -48.22% |     0.03 |       48 | 23.75%     | ok               |
|          15 | -30.35%  | -67.05%            | -59.41% |    -0.03 |       78 | 57.66%     | ok               |
|          35 | -23.73%  | -67.05%            | -52.78% |    -0.04 |       63 | 41.57%     | ok               |
|          45 | -22.78%  | -67.05%            | -51.75% |    -0.08 |       58 | 31.42%     | ok               |

## ABBV Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -4.94%   | 65.10%             | -27.91% |    -0.04 |       52 | 37.27%     | ok               |
|          20 | -11.22%  | 65.10%             | -28.73% |    -0.16 |       58 | 52.08%     | ok               |
|          25 | -11.32%  | 65.10%             | -30.04% |    -0.17 |       61 | 50.58%     | ok               |
|          30 | -14.99%  | 65.10%             | -30.52% |    -0.27 |       64 | 48.92%     | ok               |
|          40 | -14.10%  | 65.10%             | -27.36% |    -0.27 |       66 | 42.26%     | ok               |

## ADA-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 14.01%   | -77.54%            | -47.98% |     0.39 |       67 | 64.56%     | ok               |
|          35 | -7.50%   | -77.54%            | -44.47% |     0.13 |       64 | 42.53%     | ok               |
|          20 | -14.09%  | -77.54%            | -53.45% |     0.13 |       87 | 58.05%     | ok               |
|          50 | -3.58%   | -77.54%            | -32.89% |     0.12 |       50 | 23.95%     | ok               |
|          40 | -11.79%  | -77.54%            | -42.52% |     0.06 |       60 | 37.74%     | ok               |

## ADBE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 16.23%   | -61.83%            | -29.07% |     0.37 |       54 | 56.91%     | ok               |
|          20 | 1.00%    | -61.83%            | -31.52% |     0.16 |       60 | 59.90%     | ok               |
|          15 | -5.32%   | -61.83%            | -34.98% |     0.07 |       67 | 61.73%     | ok               |
|          30 | -4.95%   | -61.83%            | -31.20% |     0.06 |       72 | 52.75%     | ok               |
|          35 | -11.12%  | -61.83%            | -32.89% |    -0.06 |       74 | 44.59%     | ok               |

## AGG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -6.99%   | -2.94%             | -10.20% |    -1.06 |       63 | 34.94%     | ok               |
|          45 | -6.27%   | -2.94%             | -8.91%  |    -1.13 |       60 | 24.96%     | ok               |
|          35 | -7.98%   | -2.94%             | -10.84% |    -1.26 |       64 | 32.28%     | ok               |
|          50 | -5.68%   | -2.94%             | -7.82%  |    -1.28 |       62 | 18.14%     | ok               |
|          40 | -8.44%   | -2.94%             | -10.75% |    -1.46 |       64 | 29.12%     | ok               |

## ALGO-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 7.42%    | -37.81%            | -43.72% |     0.31 |       80 | 46.93%     | ok               |
|          30 | -3.14%   | -37.81%            | -39.94% |     0.2  |       80 | 42.15%     | ok               |
|          20 | -17.16%  | -37.81%            | -48.22% |     0.07 |       79 | 49.81%     | ok               |
|          15 | -20.89%  | -37.81%            | -50.55% |     0.04 |       81 | 53.26%     | ok               |
|          35 | -33.05%  | -37.81%            | -52.80% |    -0.22 |       68 | 36.59%     | ok               |

## AMAT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -23.81%  | 41.80%             | -52.01% |    -0.05 |       74 | 59.57%     | ok               |
|          30 | -29.86%  | 41.80%             | -51.11% |    -0.16 |       71 | 50.25%     | ok               |
|          35 | -32.22%  | 41.80%             | -48.89% |    -0.21 |       73 | 47.75%     | ok               |
|          20 | -39.38%  | 41.80%             | -53.80% |    -0.29 |       78 | 55.57%     | ok               |
|          25 | -39.94%  | 41.80%             | -54.08% |    -0.31 |       73 | 53.08%     | ok               |

## AMD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 59.85%   | 168.89%            | -37.12% |     0.7  |       50 | 30.95%     | ok               |
|          40 | 41.00%   | 168.89%            | -38.64% |     0.56 |       52 | 35.77%     | ok               |
|          35 | 29.30%   | 168.89%            | -38.64% |     0.47 |       60 | 37.27%     | ok               |
|          45 | 27.59%   | 168.89%            | -41.18% |     0.46 |       56 | 33.78%     | ok               |
|          30 | 9.85%    | 168.89%            | -45.67% |     0.31 |       63 | 39.93%     | ok               |

## AMGN Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -6.93%   | 43.37%             | -26.89% |    -0.04 |       64 | 57.57%     | ok               |
|          15 | -15.42%  | 43.37%             | -28.21% |    -0.22 |       63 | 61.90%     | ok               |
|          35 | -14.45%  | 43.37%             | -31.29% |    -0.24 |       69 | 48.75%     | ok               |
|          30 | -15.97%  | 43.37%             | -34.19% |    -0.27 |       65 | 52.25%     | ok               |
|          50 | -13.24%  | 43.37%             | -23.70% |    -0.3  |       54 | 32.61%     | ok               |

## AMZN Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -28.76%  | 35.83%             | -31.58% |    -0.89 |       54 | 28.12%     | ok               |
|          50 | -31.57%  | 35.83%             | -33.63% |    -1.16 |       48 | 20.97%     | ok               |
|          45 | -36.72%  | 35.83%             | -38.23% |    -1.32 |       54 | 24.46%     | ok               |
|          35 | -52.29%  | 35.83%             | -54.15% |    -1.55 |       73 | 32.28%     | ok               |
|          30 | -57.42%  | 35.83%             | -59.09% |    -1.68 |       82 | 37.94%     | ok               |

## APT-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 50.75%   | -91.79%            | -27.79% |     0.8  |       46 | 18.77%     | ok               |
|          20 | 34.15%   | -91.79%            | -56.22% |     0.54 |       86 | 55.17%     | ok               |
|          45 | 17.67%   | -91.79%            | -52.49% |     0.4  |       66 | 26.44%     | ok               |
|          35 | 10.96%   | -91.79%            | -49.10% |     0.35 |       74 | 39.27%     | ok               |
|          15 | 2.60%    | -91.79%            | -58.22% |     0.33 |       79 | 61.69%     | ok               |

## ARB-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 91.70%   | -67.61%            | -35.02% |     0.85 |       60 | 27.59%     | ok               |
|          40 | 55.80%   | -67.61%            | -38.69% |     0.65 |       57 | 35.06%     | ok               |
|          50 | 40.24%   | -67.61%            | -35.02% |     0.56 |       48 | 19.73%     | ok               |
|          35 | 39.34%   | -67.61%            | -41.25% |     0.55 |       73 | 39.08%     | ok               |
|          15 | 30.42%   | -67.61%            | -61.26% |     0.51 |       97 | 61.30%     | ok               |

## ARKK Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -18.76%  | 44.95%             | -37.76% |    -0.13 |       90 | 55.91%     | ok               |
|          20 | -25.59%  | 44.95%             | -35.46% |    -0.27 |       89 | 51.25%     | ok               |
|          30 | -34.34%  | 44.95%             | -36.50% |    -0.51 |       87 | 45.26%     | ok               |
|          35 | -38.38%  | 44.95%             | -40.94% |    -0.66 |       94 | 41.60%     | ok               |
|          25 | -41.39%  | 44.95%             | -43.32% |    -0.66 |       97 | 47.59%     | ok               |

## ATOM-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -32.13%  | -74.09%            | -56.23% |    -0.17 |       78 | 67.05%     | ok               |
|          20 | -45.05%  | -74.09%            | -60.58% |    -0.42 |       92 | 58.43%     | ok               |
|          25 | -54.42%  | -74.09%            | -59.23% |    -0.71 |       86 | 52.30%     | ok               |
|          50 | -41.21%  | -74.09%            | -47.08% |    -0.78 |       64 | 19.92%     | ok               |
|          45 | -51.06%  | -74.09%            | -55.95% |    -0.81 |       66 | 30.65%     | ok               |

## AVAX-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 58.55%   | -67.76%            | -22.06% |     0.9  |       34 | 17.82%     | ok               |
|          40 | 21.00%   | -67.76%            | -26.35% |     0.44 |       42 | 28.54%     | ok               |
|          45 | 16.92%   | -67.76%            | -28.62% |     0.4  |       38 | 24.33%     | ok               |
|          15 | -1.49%   | -67.76%            | -43.91% |     0.21 |       73 | 52.68%     | ok               |
|          35 | 0.69%    | -67.76%            | -33.05% |     0.19 |       54 | 34.87%     | ok               |

## AVGO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -13.26%  | 98.88%             | -44.82% |     0    |       66 | 37.94%     | ok               |
|          25 | -14.26%  | 98.88%             | -45.43% |    -0.01 |       70 | 40.77%     | ok               |
|          20 | -20.90%  | 98.88%             | -45.94% |    -0.08 |       79 | 44.59%     | ok               |
|          50 | -19.45%  | 98.88%             | -44.23% |    -0.12 |       56 | 26.12%     | ok               |
|          35 | -21.65%  | 98.88%             | -48.57% |    -0.13 |       76 | 35.11%     | ok               |

## BA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 40.85%   | -10.74%            | -18.09% |     0.71 |       64 | 50.25%     | ok               |
|          50 | 24.33%   | -10.74%            | -13.34% |     0.6  |       50 | 35.94%     | ok               |
|          25 | 30.74%   | -10.74%            | -26.02% |     0.56 |       62 | 57.24%     | ok               |
|          40 | 24.42%   | -10.74%            | -23.87% |     0.52 |       52 | 44.93%     | ok               |
|          20 | 21.10%   | -10.74%            | -26.02% |     0.44 |       66 | 60.40%     | ok               |

## BAC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 5.09%    | 5.82%              | -20.81% |     0.21 |       72 | 44.93%     | ok               |
|          20 | 2.63%    | 5.82%              | -17.38% |     0.15 |       88 | 55.91%     | ok               |
|          45 | 1.70%    | 5.82%              | -13.44% |     0.12 |       56 | 34.28%     | ok               |
|          50 | -0.69%   | 5.82%              | -10.04% |     0.04 |       54 | 31.11%     | ok               |
|          40 | -1.27%   | 5.82%              | -15.90% |     0.03 |       68 | 38.10%     | ok               |

## BCH-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 18.67%   | -61.18%            | -45.51% |     0.41 |       80 | 58.24%     | ok               |
|          20 | 7.08%    | -61.18%            | -45.52% |     0.3  |       74 | 54.60%     | ok               |
|          25 | -8.07%   | -61.18%            | -48.42% |     0.14 |       78 | 50.96%     | ok               |
|          35 | -12.57%  | -61.18%            | -57.75% |     0.07 |       72 | 45.02%     | ok               |
|          30 | -17.52%  | -61.18%            | -54.04% |     0.02 |       82 | 48.85%     | ok               |

## BITO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 30.54%   | -72.06%            | -32.05% |     0.52 |       54 | 28.62%     | ok               |
|          50 | 16.72%   | -72.06%            | -31.98% |     0.37 |       56 | 25.62%     | ok               |
|          30 | 14.67%   | -72.06%            | -37.35% |     0.34 |       81 | 42.10%     | ok               |
|          40 | 12.96%   | -72.06%            | -40.13% |     0.32 |       66 | 33.11%     | ok               |
|          35 | 12.60%   | -72.06%            | -40.78% |     0.31 |       72 | 37.77%     | ok               |

## BLK Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | -5.63%   | 34.83%             | -20.79% |    -0.08 |       86 | 41.10%     | ok               |
|          20 | -12.29%  | 34.83%             | -21.59% |    -0.24 |       82 | 50.92%     | ok               |
|          25 | -12.45%  | 34.83%             | -24.62% |    -0.25 |       75 | 48.25%     | ok               |
|          40 | -12.73%  | 34.83%             | -22.83% |    -0.32 |       76 | 36.44%     | ok               |
|          30 | -14.72%  | 34.83%             | -26.90% |    -0.34 |       79 | 45.59%     | ok               |

## BND Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -8.37%   | -2.97%             | -11.49% |    -1.27 |       74 | 35.77%     | ok               |
|          40 | -7.92%   | -2.97%             | -11.50% |    -1.31 |       66 | 30.45%     | ok               |
|          20 | -9.16%   | -2.97%             | -12.08% |    -1.31 |       71 | 41.43%     | ok               |
|          25 | -9.52%   | -2.97%             | -12.75% |    -1.42 |       78 | 38.94%     | ok               |
|          35 | -9.07%   | -2.97%             | -12.25% |    -1.42 |       74 | 33.44%     | ok               |

## BONK-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 151.08%  | -89.77%            | -35.57% |     1.21 |       42 | 19.92%     | ok               |
|          45 | 66.25%   | -89.77%            | -42.36% |     0.75 |       62 | 26.05%     | ok               |
|          40 | 60.25%   | -89.77%            | -50.07% |     0.7  |       56 | 35.63%     | ok               |
|          35 | 53.52%   | -89.77%            | -51.30% |     0.65 |       56 | 40.80%     | ok               |
|          15 | 48.33%   | -89.77%            | -63.45% |     0.61 |       63 | 61.11%     | ok               |

## BTC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 62.33%   | -56.24%            | -21.12% |     1.02 |       60 | 44.25%     | ok               |
|          40 | 55.16%   | -56.24%            | -17.26% |     0.97 |       48 | 37.74%     | ok               |
|          45 | 39.42%   | -56.24%            | -12.58% |     0.8  |       40 | 32.76%     | ok               |
|          30 | 27.43%   | -56.24%            | -22.06% |     0.56 |       74 | 50.38%     | ok               |
|          15 | 22.63%   | -56.24%            | -29.40% |     0.46 |       85 | 68.58%     | ok               |

## C Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -17.10%  | 70.45%             | -18.26% |    -0.46 |       66 | 29.28%     | ok               |
|          45 | -27.21%  | 70.45%             | -27.15% |    -0.75 |       78 | 34.78%     | ok               |
|          40 | -31.02%  | 70.45%             | -31.73% |    -0.81 |       76 | 37.44%     | ok               |
|          25 | -37.24%  | 70.45%             | -36.95% |    -0.82 |       73 | 49.08%     | ok               |
|          20 | -39.21%  | 70.45%             | -38.94% |    -0.86 |       77 | 51.91%     | ok               |

## CAT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 38.10%   | 57.54%             | -20.79% |     0.62 |       66 | 54.58%     | ok               |
|          15 | 39.32%   | 57.54%             | -22.01% |     0.61 |       68 | 62.73%     | ok               |
|          30 | 30.88%   | 57.54%             | -20.87% |     0.54 |       70 | 52.25%     | ok               |
|          35 | 28.43%   | 57.54%             | -24.26% |     0.52 |       66 | 45.92%     | ok               |
|          45 | 25.73%   | 57.54%             | -22.86% |     0.49 |       54 | 40.43%     | ok               |

## CL Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 12.70%   | -0.70%             | -10.72% |     0.48 |       38 | 24.63%     | ok               |
|          45 | 8.47%    | -0.70%             | -10.96% |     0.34 |       40 | 27.79%     | ok               |
|          30 | 6.47%    | -0.70%             | -14.32% |     0.26 |       58 | 38.94%     | ok               |
|          40 | 3.30%    | -0.70%             | -15.09% |     0.17 |       46 | 30.62%     | ok               |
|          35 | 2.38%    | -0.70%             | -15.39% |     0.14 |       58 | 35.27%     | ok               |

## CMCSA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -20.12%  | -33.86%            | -28.74% |    -0.67 |       52 | 17.14%     | ok               |
|          15 | -35.86%  | -33.86%            | -43.53% |    -0.73 |       90 | 60.90%     | ok               |
|          45 | -25.27%  | -33.86%            | -35.43% |    -0.8  |       66 | 21.80%     | ok               |
|          30 | -35.27%  | -33.86%            | -45.88% |    -0.82 |       84 | 45.76%     | ok               |
|          35 | -33.69%  | -33.86%            | -46.34% |    -0.84 |       95 | 40.27%     | ok               |

## COMP-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -32.91%  | -72.55%            | -52.17% |    -0.15 |       95 | 48.28%     | ok               |
|          50 | -24.79%  | -72.55%            | -41.68% |    -0.24 |       46 | 19.35%     | ok               |
|          25 | -51.75%  | -72.55%            | -63.74% |    -0.44 |      104 | 56.70%     | ok               |
|          20 | -53.01%  | -72.55%            | -65.00% |    -0.45 |      108 | 62.84%     | ok               |
|          15 | -56.75%  | -72.55%            | -69.49% |    -0.48 |      107 | 67.62%     | ok               |

## COP Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -9.15%   | 17.17%             | -34.61% |    -0.1  |       48 | 30.45%     | ok               |
|          35 | -14.78%  | 17.17%             | -40.42% |    -0.18 |       69 | 41.60%     | ok               |
|          30 | -16.85%  | 17.17%             | -39.95% |    -0.22 |       70 | 44.43%     | ok               |
|          45 | -15.73%  | 17.17%             | -39.75% |    -0.24 |       60 | 34.28%     | ok               |
|          40 | -21.05%  | 17.17%             | -46.32% |    -0.36 |       66 | 37.44%     | ok               |

## COST Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 18.36%   | 29.59%             | -24.32% |     0.56 |       60 | 48.59%     | ok               |
|          25 | 14.94%   | 29.59%             | -24.93% |     0.48 |       57 | 45.76%     | ok               |
|          35 | 7.19%    | 29.59%             | -30.16% |     0.29 |       58 | 39.77%     | ok               |
|          30 | 3.73%    | 29.59%             | -31.32% |     0.18 |       58 | 42.60%     | ok               |
|          15 | 2.32%    | 29.59%             | -27.30% |     0.14 |       65 | 52.25%     | ok               |

## CRM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | -3.49%   | -28.27%            | -25.04% |     0.08 |       68 | 43.26%     | ok               |
|          15 | -11.79%  | -28.27%            | -47.54% |    -0.01 |       89 | 59.07%     | ok               |
|          30 | -13.02%  | -28.27%            | -35.25% |    -0.06 |       68 | 48.42%     | ok               |
|          40 | -12.15%  | -28.27%            | -29.75% |    -0.08 |       70 | 38.27%     | ok               |
|          25 | -16.01%  | -28.27%            | -39.15% |    -0.11 |       69 | 50.25%     | ok               |

## CRV-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 187.92%  | -73.25%            | -39.04% |     1.25 |       64 | 37.93%     | ok               |
|          35 | 152.92%  | -73.25%            | -38.04% |     1.17 |       60 | 33.72%     | ok               |
|          20 | 153.42%  | -73.25%            | -51.59% |     1.09 |       71 | 45.59%     | ok               |
|          25 | 137.08%  | -73.25%            | -47.00% |     1.04 |       67 | 42.15%     | ok               |
|          40 | 109.95%  | -73.25%            | -39.12% |     0.99 |       54 | 30.08%     | ok               |

## CSCO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 19.98%   | 128.03%            | -22.18% |     0.46 |       58 | 39.77%     | ok               |
|          45 | 13.28%   | 128.03%            | -23.22% |     0.35 |       56 | 42.26%     | ok               |
|          20 | 1.49%    | 128.03%            | -29.42% |     0.15 |       73 | 55.07%     | ok               |
|          25 | 1.56%    | 128.03%            | -30.49% |     0.15 |       65 | 52.75%     | ok               |
|          40 | 0.05%    | 128.03%            | -29.25% |     0.12 |       60 | 45.42%     | ok               |

## CVX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -8.62%   | 31.50%             | -29.71% |    -0.2  |       56 | 31.45%     | ok               |
|          45 | -10.21%  | 31.50%             | -27.82% |    -0.21 |       65 | 36.11%     | ok               |
|          40 | -11.37%  | 31.50%             | -25.79% |    -0.24 |       75 | 39.77%     | ok               |
|          25 | -14.49%  | 31.50%             | -23.25% |    -0.29 |       77 | 47.75%     | ok               |
|          35 | -14.43%  | 31.50%             | -27.83% |    -0.31 |       71 | 41.76%     | ok               |

## DASH-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 110.31%  | 50.42%             | -43.46% |     0.85 |       40 | 16.86%     | ok               |
|          40 | 67.63%   | 50.42%             | -42.64% |     0.67 |       50 | 23.95%     | ok               |
|          45 | 44.15%   | 50.42%             | -46.93% |     0.56 |       46 | 20.11%     | ok               |
|          25 | -0.78%   | 50.42%             | -64.14% |     0.39 |       67 | 32.38%     | ok               |
|          30 | -12.96%  | 50.42%             | -64.43% |     0.3  |       59 | 29.89%     | ok               |

## DBC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 0.88%    | 27.62%             | -26.01% |     0.1  |       79 | 44.43%     | ok               |
|          20 | -5.65%   | 27.62%             | -25.69% |    -0.11 |       71 | 41.60%     | ok               |
|          25 | -5.83%   | 27.62%             | -24.84% |    -0.12 |       66 | 39.43%     | ok               |
|          30 | -8.70%   | 27.62%             | -24.10% |    -0.22 |       66 | 37.27%     | ok               |
|          50 | -7.56%   | 27.62%             | -18.84% |    -0.23 |       50 | 25.96%     | ok               |

## DE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | -5.13%   | 71.69%             | -17.81% |    -0.04 |       60 | 33.94%     | ok               |
|          25 | -7.42%   | 71.69%             | -17.37% |    -0.06 |       74 | 45.92%     | ok               |
|          20 | -9.03%   | 71.69%             | -19.98% |    -0.09 |       68 | 48.92%     | ok               |
|          30 | -10.43%  | 71.69%             | -18.62% |    -0.13 |       76 | 43.09%     | ok               |
|          40 | -12.10%  | 71.69%             | -23.26% |    -0.19 |       72 | 37.44%     | ok               |

## DIA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -13.48%  | 22.45%             | -13.58% |    -0.72 |       68 | 42.43%     | ok               |
|          35 | -13.86%  | 22.45%             | -16.94% |    -0.78 |       72 | 38.27%     | ok               |
|          30 | -14.92%  | 22.45%             | -16.20% |    -0.82 |       72 | 40.93%     | ok               |
|          20 | -16.70%  | 22.45%             | -16.07% |    -0.88 |       74 | 45.42%     | ok               |
|          40 | -16.98%  | 22.45%             | -18.41% |    -1.03 |       76 | 34.94%     | ok               |

## DIS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 66.27%   | 36.61%             | -10.17% |     1.59 |       50 | 31.78%     | ok               |
|          40 | 34.90%   | 36.61%             | -18.75% |     0.77 |       61 | 39.60%     | ok               |
|          45 | 28.73%   | 36.61%             | -16.54% |     0.7  |       51 | 35.44%     | ok               |
|          35 | 24.91%   | 36.61%             | -25.30% |     0.58 |       71 | 45.76%     | ok               |
|          30 | 18.08%   | 36.61%             | -27.81% |     0.45 |       60 | 48.92%     | ok               |

## DOGE-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 9.99%    | -70.35%            | -58.43% |     0.35 |       78 | 63.41%     | ok               |
|          20 | 2.27%    | -70.35%            | -58.51% |     0.27 |       76 | 57.47%     | ok               |
|          25 | -8.30%   | -70.35%            | -56.53% |     0.15 |       69 | 53.26%     | ok               |
|          50 | -15.90%  | -70.35%            | -49.94% |    -0.05 |       54 | 19.16%     | ok               |
|          30 | -23.28%  | -70.35%            | -60.33% |    -0.07 |       67 | 46.55%     | ok               |

## DOT-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -54.43%  | -83.93%            | -75.99% |    -0.36 |       78 | 58.24%     | ok               |
|          50 | -35.54%  | -83.93%            | -53.14% |    -0.48 |       54 | 19.54%     | ok               |
|          40 | -42.00%  | -83.93%            | -53.38% |    -0.5  |       58 | 31.42%     | ok               |
|          30 | -55.15%  | -83.93%            | -65.73% |    -0.55 |       80 | 42.91%     | ok               |
|          20 | -59.10%  | -83.93%            | -69.67% |    -0.57 |       93 | 53.64%     | ok               |

## DXY-INDEX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 0.51%    | -2.99%             | -5.13%  |     0.1  |       40 | 33.33%     | ok               |
|          40 | -1.45%   | -2.99%             | -6.15%  |    -0.18 |       66 | 48.92%     | ok               |
|          15 | -2.37%   | -2.99%             | -10.46% |    -0.21 |       95 | 74.89%     | ok               |
|          45 | -1.86%   | -2.99%             | -6.67%  |    -0.26 |       62 | 40.04%     | ok               |
|          30 | -2.74%   | -2.99%             | -8.65%  |    -0.32 |       76 | 59.09%     | ok               |

## EEM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -4.31%   | 33.19%             | -24.10% |    -0.04 |       70 | 45.26%     | ok               |
|          25 | -5.36%   | 33.19%             | -23.73% |    -0.07 |       70 | 43.59%     | ok               |
|          30 | -6.49%   | 33.19%             | -22.68% |    -0.1  |       70 | 41.93%     | ok               |
|          15 | -9.79%   | 33.19%             | -26.26% |    -0.18 |       78 | 49.42%     | ok               |
|          35 | -10.07%  | 33.19%             | -23.84% |    -0.21 |       74 | 39.43%     | ok               |

## EFA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -5.82%   | 25.61%             | -10.10% |    -0.16 |       64 | 48.75%     | ok               |
|          20 | -12.89%  | 25.61%             | -12.59% |    -0.5  |       71 | 45.59%     | ok               |
|          25 | -13.99%  | 25.61%             | -14.30% |    -0.58 |       70 | 41.60%     | ok               |
|          30 | -13.55%  | 25.61%             | -13.66% |    -0.58 |       66 | 37.94%     | ok               |
|          40 | -13.45%  | 25.61%             | -14.83% |    -0.63 |       62 | 33.44%     | ok               |

## EOG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | -24.84%  | 13.02%             | -38.89% |    -0.57 |       54 | 30.45%     | ok               |
|          40 | -27.66%  | 13.02%             | -40.83% |    -0.64 |       66 | 33.94%     | ok               |
|          50 | -28.24%  | 13.02%             | -37.65% |    -0.7  |       54 | 28.12%     | ok               |
|          30 | -34.46%  | 13.02%             | -47.70% |    -0.77 |       76 | 43.09%     | ok               |
|          35 | -32.84%  | 13.02%             | -43.86% |    -0.77 |       77 | 38.27%     | ok               |

## ETC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 12.53%   | -69.90%            | -43.95% |     0.34 |       50 | 34.67%     | ok               |
|          30 | 6.42%    | -69.90%            | -46.79% |     0.26 |       58 | 38.12%     | ok               |
|          50 | -2.65%   | -69.90%            | -30.03% |     0.09 |       32 | 19.16%     | ok               |
|          40 | -6.33%   | -69.90%            | -41.85% |     0.06 |       54 | 28.54%     | ok               |
|          45 | -7.78%   | -69.90%            | -35.44% |     0.02 |       38 | 22.80%     | ok               |

## ETH-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 129.03%  | -42.73%            | -30.11% |     1.19 |       65 | 50.00%     | ok               |
|          30 | 92.51%   | -42.73%            | -32.89% |     0.95 |       67 | 58.05%     | ok               |
|          40 | 72.62%   | -42.73%            | -33.11% |     0.89 |       66 | 41.95%     | ok               |
|          50 | 56.91%   | -42.73%            | -31.12% |     0.82 |       70 | 30.84%     | ok               |
|          25 | 72.13%   | -42.73%            | -40.90% |     0.82 |       65 | 62.07%     | ok               |

## EWJ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -24.54%  | 25.22%             | -29.86% |    -0.73 |       60 | 41.10%     | ok               |
|          15 | -28.27%  | 25.22%             | -31.11% |    -0.83 |       72 | 44.26%     | ok               |
|          25 | -29.00%  | 25.22%             | -29.71% |    -0.92 |       64 | 39.77%     | ok               |
|          30 | -29.58%  | 25.22%             | -29.26% |    -1.01 |       70 | 38.27%     | ok               |
|          35 | -33.13%  | 25.22%             | -32.09% |    -1.19 |       74 | 36.11%     | ok               |

## FCX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 12.80%   | 8.33%              | -29.52% |     0.32 |       54 | 35.94%     | ok               |
|          50 | 5.62%    | 8.33%              | -26.57% |     0.23 |       58 | 31.95%     | ok               |
|          40 | -2.01%   | 8.33%              | -40.26% |     0.13 |       66 | 40.43%     | ok               |
|          30 | -19.61%  | 8.33%              | -46.21% |    -0.11 |       69 | 48.09%     | ok               |
|          35 | -25.77%  | 8.33%              | -49.52% |    -0.22 |       71 | 45.59%     | ok               |

## FET-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 53.27%   | -86.45%            | -59.58% |     0.63 |       71 | 61.49%     | ok               |
|          25 | -18.44%  | -86.45%            | -65.31% |     0.13 |       81 | 51.34%     | ok               |
|          20 | -20.96%  | -86.45%            | -66.17% |     0.11 |       86 | 56.70%     | ok               |
|          30 | -34.58%  | -86.45%            | -66.52% |    -0.09 |       81 | 46.93%     | ok               |
|          45 | -39.38%  | -86.45%            | -51.19% |    -0.41 |       54 | 23.56%     | ok               |

## FIL-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 6.35%    | -82.00%            | -58.54% |     0.29 |       65 | 39.27%     | ok               |
|          15 | -12.76%  | -82.00%            | -72.01% |     0.15 |       89 | 53.26%     | ok               |
|          25 | -10.89%  | -82.00%            | -70.65% |     0.14 |       78 | 42.91%     | ok               |
|          40 | -13.40%  | -82.00%            | -57.60% |     0.05 |       48 | 30.46%     | ok               |
|          35 | -16.23%  | -82.00%            | -64.45% |     0.02 |       58 | 33.91%     | ok               |

## FXI Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 2.79%    | 19.31%             | -21.68% |     0.15 |       51 | 37.10%     | ok               |
|          25 | 1.03%    | 19.31%             | -22.57% |     0.11 |       50 | 33.78%     | ok               |
|          20 | -0.46%   | 19.31%             | -24.53% |     0.08 |       48 | 35.11%     | ok               |
|          30 | -1.19%   | 19.31%             | -23.91% |     0.06 |       48 | 32.45%     | ok               |
|          35 | -5.44%   | 19.31%             | -27.53% |    -0.06 |       50 | 29.62%     | ok               |

## GDX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -7.97%   | 113.84%            | -31.77% |     0.04 |       84 | 51.25%     | ok               |
|          40 | -6.15%   | 113.84%            | -34.42% |     0.03 |       66 | 38.60%     | ok               |
|          30 | -7.96%   | 113.84%            | -34.29% |     0.02 |       68 | 44.59%     | ok               |
|          35 | -11.58%  | 113.84%            | -38.67% |    -0.05 |       74 | 41.26%     | ok               |
|          25 | -18.25%  | 113.84%            | -43.53% |    -0.15 |       74 | 46.59%     | ok               |

## GDXJ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -22.03%  | 108.83%            | -33.04% |    -0.13 |       74 | 51.75%     | ok               |
|          35 | -29.98%  | 108.83%            | -39.40% |    -0.33 |       72 | 41.60%     | ok               |
|          30 | -31.92%  | 108.83%            | -37.37% |    -0.35 |       72 | 44.26%     | ok               |
|          40 | -32.65%  | 108.83%            | -47.30% |    -0.42 |       66 | 39.10%     | ok               |
|          25 | -37.26%  | 108.83%            | -42.08% |    -0.43 |       77 | 47.59%     | ok               |

## GE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 1.03%    | 112.31%            | -21.25% |     0.12 |       62 | 34.61%     | ok               |
|          45 | -11.53%  | 112.31%            | -21.88% |    -0.15 |       76 | 37.77%     | ok               |
|          20 | -18.78%  | 112.31%            | -31.72% |    -0.24 |       80 | 55.07%     | ok               |
|          25 | -19.24%  | 112.31%            | -33.61% |    -0.26 |       81 | 52.58%     | ok               |
|          30 | -20.19%  | 112.31%            | -33.43% |    -0.28 |       87 | 50.58%     | ok               |

## GLD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 14.04%   | 52.44%             | -14.55% |     0.4  |       50 | 48.59%     | ok               |
|          20 | 12.49%   | 52.44%             | -16.46% |     0.36 |       51 | 50.25%     | ok               |
|          30 | 5.20%    | 52.44%             | -19.12% |     0.21 |       54 | 47.09%     | ok               |
|          15 | 3.07%    | 52.44%             | -20.37% |     0.16 |       55 | 53.74%     | ok               |
|          35 | 2.64%    | 52.44%             | -20.46% |     0.15 |       54 | 44.43%     | ok               |

## GOOGL Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 73.67%   | 58.96%             | -14.60% |     1.1  |       59 | 50.58%     | ok               |
|          35 | 69.68%   | 58.96%             | -17.38% |     1.09 |       59 | 44.43%     | ok               |
|          45 | 59.52%   | 58.96%             | -11.66% |     1.06 |       50 | 37.10%     | ok               |
|          15 | 73.69%   | 58.96%             | -15.62% |     1.05 |       66 | 57.74%     | ok               |
|          20 | 70.01%   | 58.96%             | -14.60% |     1.05 |       67 | 52.75%     | ok               |

## GRT-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 115.84%  | -81.81%            | -35.73% |     0.96 |       66 | 60.92%     | ok               |
|          35 | 84.02%   | -81.81%            | -28.74% |     0.88 |       60 | 39.27%     | ok               |
|          45 | 67.84%   | -81.81%            | -36.59% |     0.82 |       48 | 26.44%     | ok               |
|          25 | 78.69%   | -81.81%            | -35.82% |     0.8  |       74 | 50.00%     | ok               |
|          30 | 74.68%   | -81.81%            | -35.55% |     0.8  |       69 | 44.83%     | ok               |

## GS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 26.76%   | 59.60%             | -20.56% |     0.56 |       68 | 56.07%     | ok               |
|          20 | 11.15%   | 59.60%             | -23.19% |     0.31 |       66 | 52.75%     | ok               |
|          40 | 7.91%    | 59.60%             | -16.16% |     0.26 |       68 | 41.60%     | ok               |
|          25 | 2.79%    | 59.60%             | -23.32% |     0.16 |       68 | 50.75%     | ok               |
|          35 | 1.42%    | 59.60%             | -19.95% |     0.13 |       70 | 45.42%     | ok               |

## HBAR-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -27.54%  | -52.09%            | -58.64% |    -0.23 |       56 | 57.86%     | ok               |
|          45 | -26.35%  | -52.09%            | -49.09% |    -0.37 |       30 | 27.04%     | ok               |
|          40 | -27.95%  | -52.09%            | -51.16% |    -0.4  |       34 | 32.39%     | ok               |
|          20 | -37.54%  | -52.09%            | -63.19% |    -0.46 |       63 | 52.83%     | ok               |
|          35 | -31.95%  | -52.09%            | -56.01% |    -0.48 |       32 | 37.11%     | ok               |

## HD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 12.02%   | -5.29%             | -16.67% |     0.36 |       65 | 47.75%     | ok               |
|          30 | 11.55%   | -5.29%             | -17.15% |     0.35 |       63 | 45.76%     | ok               |
|          40 | 9.59%    | -5.29%             | -14.18% |     0.33 |       72 | 35.44%     | ok               |
|          35 | 6.93%    | -5.29%             | -15.91% |     0.25 |       70 | 40.93%     | ok               |
|          45 | 5.19%    | -5.29%             | -13.34% |     0.22 |       50 | 30.45%     | ok               |

## HON Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -9.72%   | 5.78%              | -20.43% |    -0.24 |       60 | 29.28%     | ok               |
|          45 | -13.71%  | 5.78%              | -22.88% |    -0.34 |       62 | 34.61%     | ok               |
|          35 | -26.09%  | 5.78%              | -31.65% |    -0.69 |       84 | 46.59%     | ok               |
|          30 | -27.32%  | 5.78%              | -33.27% |    -0.69 |       84 | 51.41%     | ok               |
|          40 | -27.11%  | 5.78%              | -32.19% |    -0.75 |       74 | 39.27%     | ok               |

## HYG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -4.60%   | -2.61%             | -7.93%  |    -0.52 |       72 | 34.44%     | ok               |
|          25 | -6.57%   | -2.61%             | -10.77% |    -0.71 |       89 | 42.60%     | ok               |
|          30 | -6.50%   | -2.61%             | -10.11% |    -0.72 |       89 | 39.60%     | ok               |
|          35 | -6.45%   | -2.61%             | -9.34%  |    -0.74 |       81 | 36.27%     | ok               |
|          20 | -6.93%   | -2.61%             | -11.12% |    -0.74 |       92 | 44.76%     | ok               |

## IBIT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 141.25%  | -29.07%            | -19.20% |     1.38 |       48 | 44.72%     | ok               |
|          45 | 96.84%   | -29.07%            | -17.37% |     1.24 |       36 | 27.74%     | ok               |
|          50 | 87.40%   | -29.07%            | -17.37% |     1.2  |       34 | 25.66%     | ok               |
|          30 | 97.56%   | -29.07%            | -18.95% |     1.16 |       46 | 37.55%     | ok               |
|          40 | 83.96%   | -29.07%            | -22.57% |     1.11 |       42 | 30.94%     | ok               |

## IBM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -20.90%  | 43.01%             | -51.25% |    -0.16 |       91 | 62.23%     | ok               |
|          35 | -23.23%  | 43.01%             | -47.14% |    -0.25 |       73 | 46.42%     | ok               |
|          30 | -27.06%  | 43.01%             | -51.45% |    -0.32 |       77 | 50.08%     | ok               |
|          20 | -32.64%  | 43.01%             | -55.94% |    -0.4  |       79 | 55.07%     | ok               |
|          50 | -30.97%  | 43.01%             | -45.97% |    -0.46 |       48 | 33.94%     | ok               |

## ICP-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -6.15%   | -66.06%            | -46.03% |     0.21 |       72 | 39.08%     | ok               |
|          35 | -8.06%   | -66.06%            | -52.30% |     0.14 |       66 | 33.72%     | ok               |
|          40 | -8.12%   | -66.06%            | -46.01% |     0.12 |       58 | 29.50%     | ok               |
|          20 | -39.91%  | -66.06%            | -69.58% |    -0.08 |       82 | 47.70%     | ok               |
|          15 | -42.04%  | -66.06%            | -65.95% |    -0.09 |       80 | 50.96%     | ok               |

## IEF Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -6.64%   | -4.39%             | -9.87%  |    -0.76 |       74 | 43.59%     | ok               |
|          15 | -7.92%   | -4.39%             | -10.72% |    -0.89 |       74 | 45.42%     | ok               |
|          40 | -8.12%   | -4.39%             | -10.02% |    -1.17 |       66 | 27.45%     | ok               |
|          45 | -8.44%   | -4.39%             | -10.11% |    -1.26 |       64 | 24.96%     | ok               |
|          25 | -10.84%  | -4.39%             | -12.13% |    -1.34 |       78 | 40.43%     | ok               |

## IEMG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -2.38%   | 29.51%             | -24.39% |     0.01 |       65 | 44.09%     | ok               |
|          20 | -4.03%   | 29.51%             | -25.30% |    -0.03 |       63 | 45.76%     | ok               |
|          30 | -5.33%   | 29.51%             | -25.12% |    -0.08 |       66 | 41.93%     | ok               |
|          35 | -7.04%   | 29.51%             | -23.57% |    -0.13 |       71 | 40.27%     | ok               |
|          40 | -10.83%  | 29.51%             | -20.21% |    -0.27 |       70 | 37.60%     | ok               |

## INJ-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 32.37%   | -52.35%            | -35.85% |     0.52 |       42 | 32.57%     | ok               |
|          35 | 29.24%   | -52.35%            | -46.78% |     0.49 |       52 | 35.82%     | ok               |
|          45 | 10.62%   | -52.35%            | -39.60% |     0.32 |       50 | 27.20%     | ok               |
|          25 | -0.61%   | -52.35%            | -58.29% |     0.26 |       57 | 41.76%     | ok               |
|          15 | -5.32%   | -52.35%            | -66.08% |     0.23 |       65 | 46.36%     | ok               |

## INTC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 108.30%  | 61.46%             | -49.32% |     0.88 |       60 | 35.94%     | ok               |
|          50 | 101.83%  | 61.46%             | -48.35% |     0.86 |       64 | 32.11%     | ok               |
|          40 | 55.89%   | 61.46%             | -55.86% |     0.62 |       72 | 40.43%     | ok               |
|          20 | 50.10%   | 61.46%             | -52.47% |     0.58 |       86 | 57.57%     | ok               |
|          25 | 47.14%   | 61.46%             | -56.41% |     0.57 |       85 | 53.24%     | ok               |

## INTU Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 12.44%   | -58.45%            | -29.51% |     0.33 |       65 | 26.96%     | ok               |
|          45 | 3.82%    | -58.45%            | -31.93% |     0.18 |       65 | 31.28%     | ok               |
|          35 | 2.54%    | -58.45%            | -38.82% |     0.17 |       71 | 40.27%     | ok               |
|          40 | -2.31%   | -58.45%            | -35.71% |     0.08 |       73 | 35.77%     | ok               |
|          25 | -4.75%   | -58.45%            | -31.86% |     0.07 |       72 | 49.25%     | ok               |

## ITA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 2.39%    | 59.11%             | -22.27% |     0.14 |       64 | 34.11%     | ok               |
|          30 | 0.35%    | 59.11%             | -22.46% |     0.09 |       70 | 46.59%     | ok               |
|          15 | -2.92%   | 59.11%             | -28.53% |     0.02 |       78 | 58.90%     | ok               |
|          40 | -3.09%   | 59.11%             | -21.81% |    -0.03 |       66 | 38.77%     | ok               |
|          35 | -5.88%   | 59.11%             | -23.35% |    -0.1  |       68 | 42.43%     | ok               |

## IWM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd    |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:-------|---------:|---------:|:-----------|:-----------------|
|          25 | 16.84%   | 22.13%             | -8.02% |     0.63 |       56 | 36.11%     | ok               |
|          30 | 12.11%   | 22.13%             | -8.62% |     0.48 |       56 | 34.11%     | ok               |
|          40 | 10.37%   | 22.13%             | -8.58% |     0.46 |       44 | 28.95%     | ok               |
|          20 | 11.68%   | 22.13%             | -9.67% |     0.45 |       66 | 37.27%     | ok               |
|          35 | 10.02%   | 22.13%             | -8.62% |     0.42 |       52 | 31.61%     | ok               |

## JNJ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 14.56%   | 71.10%             | -10.97% |     0.59 |       40 | 35.27%     | ok               |
|          15 | 13.08%   | 71.10%             | -18.02% |     0.46 |       62 | 54.74%     | ok               |
|          30 | 8.54%    | 71.10%             | -17.51% |     0.34 |       64 | 47.75%     | ok               |
|          20 | 7.86%    | 71.10%             | -17.61% |     0.32 |       68 | 51.25%     | ok               |
|          40 | 5.17%    | 71.10%             | -14.77% |     0.24 |       58 | 43.09%     | ok               |

## JPM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -4.19%   | 45.15%             | -15.90% |    -0.1  |       52 | 31.11%     | ok               |
|          45 | -14.07%  | 45.15%             | -21.91% |    -0.42 |       56 | 33.78%     | ok               |
|          20 | -28.47%  | 45.15%             | -35.58% |    -0.68 |       88 | 49.42%     | ok               |
|          40 | -24.46%  | 45.15%             | -28.47% |    -0.77 |       70 | 36.77%     | ok               |
|          35 | -28.28%  | 45.15%             | -30.79% |    -0.9  |       82 | 40.77%     | ok               |

## KO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 24.52%   | 47.74%             | -8.64%  |     0.83 |       54 | 40.27%     | ok               |
|          40 | 19.78%   | 47.74%             | -9.28%  |     0.73 |       58 | 35.77%     | ok               |
|          35 | 20.29%   | 47.74%             | -8.73%  |     0.72 |       58 | 38.77%     | ok               |
|          25 | 18.45%   | 47.74%             | -10.61% |     0.65 |       60 | 42.93%     | ok               |
|          50 | 7.54%    | 47.74%             | -16.13% |     0.34 |       44 | 30.12%     | ok               |

## LDO-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 335.10%  | -72.78%            | -38.70% |     1.45 |       74 | 63.03%     | ok               |
|          20 | 219.10%  | -72.78%            | -41.00% |     1.23 |       79 | 57.66%     | ok               |
|          25 | 149.98%  | -72.78%            | -45.30% |     1.04 |       78 | 54.79%     | ok               |
|          30 | 94.85%   | -72.78%            | -47.22% |     0.86 |       74 | 49.62%     | ok               |
|          50 | 27.85%   | -72.78%            | -39.71% |     0.5  |       58 | 20.69%     | ok               |

## LIN Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -2.31%   | 16.22%             | -23.00% |    -0.01 |       64 | 47.92%     | ok               |
|          25 | -2.23%   | 16.22%             | -22.01% |    -0.01 |       71 | 44.93%     | ok               |
|          45 | -4.57%   | 16.22%             | -17.04% |    -0.13 |       46 | 25.29%     | ok               |
|          30 | -5.95%   | 16.22%             | -20.61% |    -0.14 |       72 | 41.93%     | ok               |
|          15 | -6.95%   | 16.22%             | -23.68% |    -0.16 |       72 | 51.08%     | ok               |

## LINK-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 34.26%   | -43.57%            | -34.16% |     0.55 |       52 | 31.03%     | ok               |
|          40 | 32.99%   | -43.57%            | -36.88% |     0.54 |       52 | 34.10%     | ok               |
|          35 | 33.08%   | -43.57%            | -35.24% |     0.53 |       62 | 39.08%     | ok               |
|          50 | 28.12%   | -43.57%            | -28.65% |     0.5  |       48 | 25.10%     | ok               |
|          30 | 26.86%   | -43.57%            | -35.01% |     0.48 |       72 | 43.87%     | ok               |

## LLY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -1.09%   | 57.75%             | -38.23% |     0.09 |       50 | 33.61%     | ok               |
|          15 | -14.47%  | 57.75%             | -48.12% |    -0.08 |       70 | 59.23%     | ok               |
|          45 | -16.09%  | 57.75%             | -42.75% |    -0.2  |       60 | 37.44%     | ok               |
|          40 | -27.55%  | 57.75%             | -46.32% |    -0.42 |       70 | 40.60%     | ok               |
|          20 | -31.05%  | 57.75%             | -52.31% |    -0.43 |       79 | 53.74%     | ok               |

## LRCX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -3.30%   | 96.78%             | -56.69% |     0.21 |       80 | 54.08%     | ok               |
|          35 | -5.71%   | 96.78%             | -51.25% |     0.15 |       78 | 44.76%     | ok               |
|          20 | -10.79%  | 96.78%             | -56.46% |     0.12 |       83 | 50.08%     | ok               |
|          30 | -11.89%  | 96.78%             | -54.32% |     0.09 |       82 | 45.42%     | ok               |
|          25 | -20.69%  | 96.78%             | -56.42% |     0.01 |       82 | 47.92%     | ok               |

## LTC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 34.53%   | -58.99%            | -36.35% |     0.57 |       64 | 44.83%     | ok               |
|          45 | 32.17%   | -58.99%            | -36.44% |     0.56 |       54 | 33.91%     | ok               |
|          30 | 33.66%   | -58.99%            | -32.28% |     0.55 |       65 | 50.77%     | ok               |
|          25 | 31.25%   | -58.99%            | -35.65% |     0.53 |       63 | 53.45%     | ok               |
|          15 | 27.17%   | -58.99%            | -46.92% |     0.48 |       77 | 62.84%     | ok               |

## MCD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 5.71%    | 8.84%              | -22.20% |     0.25 |       77 | 41.93%     | ok               |
|          50 | 4.68%    | 8.84%              | -10.05% |     0.25 |       52 | 25.79%     | ok               |
|          35 | 4.84%    | 8.84%              | -17.53% |     0.23 |       69 | 38.60%     | ok               |
|          25 | 1.63%    | 8.84%              | -23.93% |     0.12 |       77 | 44.93%     | ok               |
|          20 | -4.78%   | 8.84%              | -27.29% |    -0.09 |       81 | 48.25%     | ok               |

## META Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | -16.60%  | 40.83%             | -37.54% |    -0.21 |       64 | 37.10%     | ok               |
|          50 | -16.47%  | 40.83%             | -39.33% |    -0.22 |       64 | 32.95%     | ok               |
|          40 | -20.91%  | 40.83%             | -40.90% |    -0.28 |       66 | 40.27%     | ok               |
|          35 | -32.18%  | 40.83%             | -41.21% |    -0.52 |       79 | 45.76%     | ok               |
|          30 | -38.28%  | 40.83%             | -45.07% |    -0.63 |       74 | 48.59%     | ok               |

## MPC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 19.12%   | 123.67%            | -19.02% |     0.43 |       54 | 41.60%     | ok               |
|          40 | 17.16%   | 123.67%            | -20.88% |     0.39 |       64 | 48.25%     | ok               |
|          35 | 16.33%   | 123.67%            | -31.08% |     0.38 |       70 | 50.92%     | ok               |
|          45 | 15.10%   | 123.67%            | -20.23% |     0.37 |       60 | 45.59%     | ok               |
|          30 | 11.57%   | 123.67%            | -33.74% |     0.31 |       70 | 53.41%     | ok               |

## MRK Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -12.21%  | 13.63%             | -26.76% |    -0.14 |       80 | 52.25%     | ok               |
|          25 | -15.04%  | 13.63%             | -31.07% |    -0.22 |       70 | 45.26%     | ok               |
|          20 | -19.21%  | 13.63%             | -29.34% |    -0.32 |       75 | 48.59%     | ok               |
|          50 | -16.35%  | 13.63%             | -23.30% |    -0.35 |       60 | 29.78%     | ok               |
|          45 | -18.43%  | 13.63%             | -25.38% |    -0.38 |       61 | 33.11%     | ok               |

## MS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -0.97%   | 56.40%             | -21.03% |     0.06 |       66 | 38.60%     | ok               |
|          15 | -3.25%   | 56.40%             | -22.02% |     0.03 |       74 | 56.57%     | ok               |
|          20 | -5.40%   | 56.40%             | -25.68% |    -0.03 |       73 | 52.41%     | ok               |
|          30 | -7.89%   | 56.40%             | -27.79% |    -0.1  |       73 | 47.59%     | ok               |
|          25 | -9.34%   | 56.40%             | -28.36% |    -0.14 |       71 | 49.75%     | ok               |

## MSFT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | -15.85%  | 3.39%              | -21.96% |    -0.38 |       66 | 34.78%     | ok               |
|          35 | -23.89%  | 3.39%              | -32.77% |    -0.53 |       73 | 44.26%     | ok               |
|          40 | -23.50%  | 3.39%              | -32.13% |    -0.54 |       69 | 38.44%     | ok               |
|          50 | -20.93%  | 3.39%              | -24.63% |    -0.56 |       60 | 30.12%     | ok               |
|          30 | -27.15%  | 3.39%              | -36.69% |    -0.59 |       81 | 49.08%     | ok               |

## MU Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 94.11%   | 467.46%            | -61.44% |     0.8  |       60 | 46.26%     | ok               |
|          45 | 82.67%   | 467.46%            | -62.59% |     0.76 |       62 | 43.43%     | ok               |
|          15 | 83.63%   | 467.46%            | -61.96% |     0.73 |       60 | 58.90%     | ok               |
|          30 | 73.99%   | 467.46%            | -64.76% |     0.71 |       55 | 50.92%     | ok               |
|          35 | 67.79%   | 467.46%            | -65.41% |     0.68 |       67 | 48.75%     | ok               |

## NEAR-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 178.08%  | 37.86%             | -37.89% |     1.24 |       30 | 22.61%     | ok               |
|          40 | 182.38%  | 37.86%             | -43.54% |     1.18 |       44 | 32.76%     | ok               |
|          45 | 145.05%  | 37.86%             | -48.45% |     1.06 |       46 | 28.54%     | ok               |
|          30 | 110.11%  | 37.86%             | -47.35% |     0.9  |       67 | 43.87%     | ok               |
|          35 | 102.33%  | 37.86%             | -52.65% |     0.88 |       62 | 37.16%     | ok               |

## NEM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -24.35%  | 133.11%            | -39.37% |    -0.17 |       71 | 57.74%     | ok               |
|          20 | -24.53%  | 133.11%            | -34.96% |    -0.2  |       77 | 52.75%     | ok               |
|          50 | -25.55%  | 133.11%            | -35.31% |    -0.3  |       50 | 36.61%     | ok               |
|          25 | -36.06%  | 133.11%            | -41.69% |    -0.44 |       74 | 50.42%     | ok               |
|          30 | -37.88%  | 133.11%            | -41.53% |    -0.5  |       76 | 48.42%     | ok               |

## NFLX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 18.75%   | -8.91%             | -16.28% |     0.54 |       40 | 27.95%     | ok               |
|          40 | 19.48%   | -8.91%             | -20.78% |     0.52 |       52 | 36.27%     | ok               |
|          35 | 14.49%   | -8.91%             | -18.30% |     0.4  |       80 | 41.43%     | ok               |
|          15 | 10.50%   | -8.91%             | -26.59% |     0.3  |       78 | 62.23%     | ok               |
|          45 | 6.50%    | -8.91%             | -18.06% |     0.24 |       56 | 31.95%     | ok               |

## NKE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -28.16%  | -53.21%            | -32.78% |    -0.55 |       69 | 30.62%     | ok               |
|          25 | -44.56%  | -53.21%            | -51.20% |    -0.72 |       87 | 51.08%     | ok               |
|          35 | -37.56%  | -53.21%            | -42.13% |    -0.73 |       75 | 37.94%     | ok               |
|          20 | -46.21%  | -53.21%            | -49.69% |    -0.75 |       90 | 54.08%     | ok               |
|          15 | -50.86%  | -53.21%            | -56.07% |    -0.86 |       91 | 57.90%     | ok               |

## NOW Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 5.81%    | -43.29%            | -49.77% |     0.27 |       75 | 57.07%     | ok               |
|          30 | 0.47%    | -43.29%            | -42.66% |     0.21 |       75 | 50.75%     | ok               |
|          15 | -0.94%   | -43.29%            | -52.56% |     0.21 |       81 | 60.57%     | ok               |
|          25 | -4.26%   | -43.29%            | -47.93% |     0.17 |       67 | 54.24%     | ok               |
|          35 | -13.17%  | -43.29%            | -48.24% |     0.04 |       78 | 45.92%     | ok               |

## NVDA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -3.19%   | 9.85%              | -38.53% |     0.18 |       72 | 52.05%     | ok               |
|          25 | -11.95%  | 9.85%              | -44.52% |     0.06 |       79 | 48.84%     | ok               |
|          30 | -11.66%  | 9.85%              | -43.72% |     0.06 |       80 | 45.99%     | ok               |
|          15 | -13.89%  | 9.85%              | -47.95% |     0.05 |       79 | 55.97%     | ok               |
|          35 | -23.76%  | 9.85%              | -51.29% |    -0.12 |       88 | 43.32%     | ok               |

## OP-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 73.84%   | -87.61%            | -30.63% |     1    |       38 | 12.84%     | ok               |
|          45 | 85.35%   | -87.61%            | -28.24% |     0.97 |       40 | 18.58%     | ok               |
|          40 | 60.41%   | -87.61%            | -43.68% |     0.75 |       46 | 26.63%     | ok               |
|          35 | 12.04%   | -87.61%            | -56.85% |     0.34 |       56 | 31.99%     | ok               |
|          30 | 7.66%    | -87.61%            | -57.54% |     0.31 |       66 | 37.16%     | ok               |

## ORCL Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 157.76%  | -31.93%            | -39.54% |     1.09 |       69 | 58.24%     | ok               |
|          45 | 105.11%  | -31.93%            | -32.35% |     0.97 |       56 | 36.44%     | ok               |
|          25 | 107.37%  | -31.93%            | -33.21% |     0.9  |       59 | 50.75%     | ok               |
|          20 | 101.47%  | -31.93%            | -34.70% |     0.87 |       70 | 53.91%     | ok               |
|          35 | 94.37%   | -31.93%            | -31.95% |     0.86 |       62 | 45.09%     | ok               |

## OXY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 7.05%    | -13.60%            | -28.48% |     0.24 |       65 | 44.59%     | ok               |
|          35 | 3.49%    | -13.60%            | -26.37% |     0.18 |       70 | 39.60%     | ok               |
|          50 | -3.76%   | -13.60%            | -26.34% |     0.03 |       50 | 29.12%     | ok               |
|          40 | -4.82%   | -13.60%            | -28.30% |     0.02 |       58 | 36.11%     | ok               |
|          25 | -7.87%   | -13.60%            | -38.51% |    -0    |       75 | 48.09%     | ok               |

## PEP Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 19.69%   | -18.98%            | -11.91% |     0.75 |       42 | 28.79%     | ok               |
|          45 | 8.02%    | -18.98%            | -14.50% |     0.34 |       50 | 32.11%     | ok               |
|          30 | 0.59%    | -18.98%            | -21.35% |     0.09 |       74 | 46.26%     | ok               |
|          35 | -0.67%   | -18.98%            | -21.42% |     0.05 |       73 | 40.60%     | ok               |
|          40 | -1.62%   | -18.98%            | -18.04% |    -0    |       66 | 36.11%     | ok               |

## PEPE-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -35.31%  | -62.14%            | -65.61% |     0.03 |       81 | 63.22%     | ok               |
|          20 | -33.97%  | -62.14%            | -65.67% |    -0.01 |       87 | 58.81%     | ok               |
|          30 | -43.34%  | -62.14%            | -67.56% |    -0.19 |       76 | 48.47%     | ok               |
|          25 | -53.67%  | -62.14%            | -70.97% |    -0.34 |       88 | 53.26%     | ok               |
|          35 | -48.47%  | -62.14%            | -68.08% |    -0.35 |       68 | 44.64%     | ok               |

## PFE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -16.29%  | -3.70%             | -29.60% |    -0.54 |       42 | 19.80%     | ok               |
|          45 | -21.49%  | -3.70%             | -30.53% |    -0.67 |       54 | 23.29%     | ok               |
|          40 | -25.30%  | -3.70%             | -35.09% |    -0.78 |       78 | 28.62%     | ok               |
|          35 | -32.50%  | -3.70%             | -40.92% |    -1.01 |       88 | 35.11%     | ok               |
|          30 | -39.43%  | -3.70%             | -46.97% |    -1.23 |       83 | 38.10%     | ok               |

## PG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -2.15%   | 4.33%              | -19.77% |    -0.02 |       50 | 32.45%     | ok               |
|          35 | -5.49%   | 4.33%              | -18.66% |    -0.14 |       58 | 35.94%     | ok               |
|          45 | -10.45%  | 4.33%              | -21.69% |    -0.36 |       50 | 30.12%     | ok               |
|          30 | -12.30%  | 4.33%              | -23.32% |    -0.38 |       57 | 39.10%     | ok               |
|          25 | -13.81%  | 4.33%              | -24.63% |    -0.43 |       67 | 40.43%     | ok               |

## PM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | -9.41%   | 74.44%             | -35.28% |    -0.13 |       84 | 43.93%     | ok               |
|          20 | -12.34%  | 74.44%             | -36.74% |    -0.18 |       83 | 52.58%     | ok               |
|          30 | -12.25%  | 74.44%             | -38.30% |    -0.19 |       79 | 47.42%     | ok               |
|          50 | -11.19%  | 74.44%             | -36.94% |    -0.22 |       66 | 34.94%     | ok               |
|          45 | -13.59%  | 74.44%             | -39.97% |    -0.28 |       70 | 37.44%     | ok               |

## POL-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 29.82%   | -66.76%            | -46.25% |     0.5  |       75 | 55.75%     | ok               |
|          20 | 29.73%   | -66.76%            | -48.58% |     0.5  |       83 | 59.77%     | ok               |
|          15 | 24.35%   | -66.76%            | -48.61% |     0.46 |       90 | 65.13%     | ok               |
|          30 | 23.58%   | -66.76%            | -46.25% |     0.45 |       83 | 50.19%     | ok               |
|          40 | 10.83%   | -66.76%            | -36.40% |     0.32 |       60 | 33.52%     | ok               |

## QCOM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -20.59%  | -18.62%            | -48.54% |    -0.09 |       71 | 41.93%     | ok               |
|          20 | -26.43%  | -18.62%            | -48.40% |    -0.18 |       67 | 45.26%     | ok               |
|          35 | -27.29%  | -18.62%            | -44.11% |    -0.23 |       79 | 37.60%     | ok               |
|          15 | -35.32%  | -18.62%            | -52.43% |    -0.31 |       69 | 47.92%     | ok               |
|          30 | -35.78%  | -18.62%            | -50.90% |    -0.37 |       77 | 40.10%     | ok               |

## QQQ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 0.49%    | 33.71%             | -17.16% |     0.11 |       77 | 51.91%     | ok               |
|          25 | -0.42%   | 33.71%             | -14.05% |     0.08 |       69 | 44.59%     | ok               |
|          30 | -1.56%   | 33.71%             | -15.84% |     0.05 |       72 | 41.93%     | ok               |
|          20 | -3.00%   | 33.71%             | -14.88% |     0.02 |       81 | 47.75%     | ok               |
|          35 | -15.50%  | 33.71%             | -18.29% |    -0.35 |       78 | 37.60%     | ok               |

## RENDER-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 43.91%   | -64.97%            | -44.97% |     0.59 |       86 | 62.84%     | ok               |
|          20 | 17.50%   | -64.97%            | -51.80% |     0.42 |       91 | 57.66%     | ok               |
|          25 | -9.51%   | -64.97%            | -51.59% |     0.18 |       89 | 51.92%     | ok               |
|          30 | -48.63%  | -64.97%            | -59.22% |    -0.38 |       92 | 46.36%     | ok               |
|          35 | -51.38%  | -64.97%            | -60.00% |    -0.49 |       86 | 40.61%     | ok               |

## RTX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 26.00%   | 93.50%             | -18.59% |     0.59 |       64 | 56.07%     | ok               |
|          20 | 26.09%   | 93.50%             | -18.66% |     0.59 |       72 | 58.57%     | ok               |
|          15 | 20.20%   | 93.50%             | -19.55% |     0.48 |       65 | 61.56%     | ok               |
|          30 | 17.80%   | 93.50%             | -16.99% |     0.46 |       73 | 52.91%     | ok               |
|          50 | 11.89%   | 93.50%             | -18.42% |     0.4  |       62 | 39.60%     | ok               |

## SBUX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 1.13%    | 45.46%             | -23.55% |     0.13 |       63 | 41.93%     | ok               |
|          40 | 1.42%    | 45.46%             | -25.43% |     0.12 |       56 | 32.95%     | ok               |
|          45 | -0.45%   | 45.46%             | -27.26% |     0.07 |       60 | 28.62%     | ok               |
|          50 | -0.70%   | 45.46%             | -25.13% |     0.06 |       48 | 24.29%     | ok               |
|          20 | -7.41%   | 45.46%             | -30.94% |    -0.03 |       64 | 44.43%     | ok               |

## SCHW Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | -3.65%   | 42.95%             | -16.53% |    -0.04 |       64 | 31.61%     | ok               |
|          50 | -2.97%   | 42.95%             | -13.28% |    -0.05 |       56 | 28.29%     | ok               |
|          20 | -6.50%   | 42.95%             | -29.24% |    -0.06 |       73 | 52.91%     | ok               |
|          25 | -7.72%   | 42.95%             | -28.76% |    -0.09 |       67 | 51.08%     | ok               |
|          15 | -12.90%  | 42.95%             | -31.37% |    -0.21 |       82 | 57.07%     | ok               |

## SHIB-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 2.21%    | -71.07%            | -41.39% |     0.24 |       78 | 68.20%     | ok               |
|          20 | -9.53%   | -71.07%            | -45.34% |     0.1  |       76 | 62.84%     | ok               |
|          35 | -16.92%  | -71.07%            | -41.90% |    -0.05 |       73 | 45.79%     | ok               |
|          40 | -17.55%  | -71.07%            | -40.95% |    -0.09 |       62 | 36.97%     | ok               |
|          25 | -24.52%  | -71.07%            | -44.41% |    -0.13 |       76 | 58.81%     | ok               |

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
|          15 | -44.68%  | -41.53%            | -65.02% |    -0.4  |       81 | 58.24%     | ok               |
|          35 | -39.37%  | -41.53%            | -60.14% |    -0.41 |       78 | 39.46%     | ok               |
|          30 | -43.50%  | -41.53%            | -62.85% |    -0.46 |       87 | 47.51%     | ok               |
|          25 | -49.89%  | -41.53%            | -66.21% |    -0.57 |       80 | 50.77%     | ok               |
|          40 | -45.95%  | -41.53%            | -63.28% |    -0.59 |       68 | 35.82%     | ok               |

## SLB Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | -1.82%   | -3.17%             | -25.36% |     0.07 |       60 | 32.11%     | ok               |
|          40 | -7.62%   | -3.17%             | -28.43% |    -0.05 |       52 | 34.94%     | ok               |
|          50 | -9.48%   | -3.17%             | -27.36% |    -0.14 |       52 | 26.46%     | ok               |
|          35 | -28.36%  | -3.17%             | -44.49% |    -0.51 |       72 | 42.43%     | ok               |
|          25 | -36.75%  | -3.17%             | -52.42% |    -0.65 |       85 | 53.41%     | ok               |

## SLV Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 60.40%   | 47.78%             | -28.72% |     0.79 |       54 | 32.95%     | ok               |
|          45 | 57.54%   | 47.78%             | -31.33% |     0.76 |       63 | 34.78%     | ok               |
|          40 | 51.32%   | 47.78%             | -34.28% |     0.7  |       67 | 36.94%     | ok               |
|          20 | 53.36%   | 47.78%             | -38.05% |     0.69 |       70 | 48.09%     | ok               |
|          15 | 50.79%   | 47.78%             | -47.98% |     0.65 |       71 | 52.75%     | ok               |

## SMH Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 62.79%   | 66.52%             | -31.01% |     0.82 |       49 | 45.42%     | ok               |
|          25 | 48.07%   | 66.52%             | -32.92% |     0.7  |       46 | 43.93%     | ok               |
|          30 | 43.32%   | 66.52%             | -33.97% |     0.65 |       52 | 42.43%     | ok               |
|          35 | 29.33%   | 66.52%             | -34.34% |     0.52 |       60 | 40.27%     | ok               |
|          45 | 25.39%   | 66.52%             | -32.22% |     0.49 |       52 | 34.11%     | ok               |

## SNX-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 16.52%   | -78.41%            | -29.01% |     0.39 |       44 | 24.14%     | ok               |
|          35 | 16.45%   | -78.41%            | -42.92% |     0.39 |       50 | 28.35%     | ok               |
|          20 | 10.96%   | -78.41%            | -53.03% |     0.34 |       73 | 44.64%     | ok               |
|          15 | -6.69%   | -78.41%            | -54.74% |     0.17 |       76 | 49.43%     | ok               |
|          45 | -3.83%   | -78.41%            | -34.25% |     0.07 |       44 | 19.16%     | ok               |

## SOL-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 60.55%   | -59.55%            | -40.41% |     0.76 |       54 | 40.42%     | ok               |
|          35 | 38.15%   | -59.55%            | -44.32% |     0.57 |       68 | 47.13%     | ok               |
|          45 | 25.39%   | -59.55%            | -47.42% |     0.48 |       52 | 33.91%     | ok               |
|          15 | 25.86%   | -59.55%            | -46.84% |     0.47 |       75 | 65.13%     | ok               |
|          20 | 18.95%   | -59.55%            | -45.52% |     0.41 |       72 | 59.96%     | ok               |

## SOXX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 43.22%   | 62.68%             | -39.85% |     0.63 |       57 | 43.93%     | ok               |
|          30 | 39.24%   | 62.68%             | -40.34% |     0.59 |       59 | 41.76%     | ok               |
|          35 | 37.89%   | 62.68%             | -38.63% |     0.59 |       59 | 39.43%     | ok               |
|          20 | 32.84%   | 62.68%             | -38.67% |     0.53 |       63 | 44.59%     | ok               |
|          40 | 23.79%   | 62.68%             | -40.71% |     0.45 |       56 | 36.61%     | ok               |

## SPY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 0.59%    | 29.48%             | -14.25% |     0.08 |       66 | 48.59%     | ok               |
|          15 | -2.32%   | 29.48%             | -16.80% |    -0.01 |       73 | 51.75%     | ok               |
|          25 | -4.94%   | 29.48%             | -15.22% |    -0.11 |       64 | 47.59%     | ok               |
|          30 | -9.59%   | 29.48%             | -16.47% |    -0.29 |       67 | 45.09%     | ok               |
|          35 | -10.46%  | 29.48%             | -16.53% |    -0.34 |       65 | 41.93%     | ok               |

## SUSHI-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -41.66%  | -78.84%            | -63.59% |    -0.39 |       70 | 34.10%     | ok               |
|          35 | -45.23%  | -78.84%            | -71.33% |    -0.39 |       77 | 39.66%     | ok               |
|          15 | -55.85%  | -78.84%            | -80.70% |    -0.41 |       89 | 57.28%     | ok               |
|          50 | -36.31%  | -78.84%            | -47.36% |    -0.51 |       64 | 16.67%     | ok               |
|          45 | -45.82%  | -78.84%            | -65.01% |    -0.56 |       68 | 24.33%     | ok               |

## T Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 58.80%   | 19.94%             | -18.13% |     1    |       72 | 61.56%     | ok               |
|          25 | 56.95%   | 19.94%             | -17.66% |     0.99 |       72 | 58.90%     | ok               |
|          15 | 59.38%   | 19.94%             | -15.08% |     0.98 |       77 | 66.22%     | ok               |
|          30 | 49.01%   | 19.94%             | -17.01% |     0.9  |       70 | 56.41%     | ok               |
|          35 | 30.93%   | 19.94%             | -14.49% |     0.66 |       78 | 51.41%     | ok               |

## TGT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 6.78%    | 14.60%             | -29.29% |     0.23 |       84 | 47.42%     | ok               |
|          30 | 0.81%    | 14.60%             | -32.83% |     0.12 |       60 | 39.77%     | ok               |
|          15 | -0.58%   | 14.60%             | -28.67% |     0.11 |       70 | 52.25%     | ok               |
|          25 | -1.18%   | 14.60%             | -34.49% |     0.08 |       68 | 42.76%     | ok               |
|          45 | -1.42%   | 14.60%             | -26.12% |     0.06 |       50 | 31.45%     | ok               |

## TIA-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -22.03%  | -83.12%            | -66.82% |     0.14 |       89 | 60.15%     | ok               |
|          25 | -34.81%  | -83.12%            | -69.36% |    -0.06 |       86 | 48.08%     | ok               |
|          20 | -42.53%  | -83.12%            | -68.67% |    -0.12 |       87 | 54.02%     | ok               |
|          35 | -34.32%  | -83.12%            | -66.58% |    -0.18 |       70 | 35.63%     | ok               |
|          30 | -47.22%  | -83.12%            | -73.30% |    -0.27 |       85 | 42.72%     | ok               |

## TLT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -6.65%   | -14.40%            | -11.85% |    -0.7  |       32 | 17.64%     | ok               |
|          40 | -15.23%  | -14.40%            | -18.39% |    -1.3  |       50 | 26.79%     | ok               |
|          45 | -13.18%  | -14.40%            | -15.29% |    -1.31 |       44 | 21.63%     | ok               |
|          35 | -18.53%  | -14.40%            | -21.31% |    -1.47 |       64 | 31.11%     | ok               |
|          30 | -22.42%  | -14.40%            | -24.39% |    -1.65 |       74 | 36.11%     | ok               |

## TMO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 45.90%   | 27.80%             | -8.17%  |     0.99 |       50 | 35.11%     | ok               |
|          45 | 46.19%   | 27.80%             | -9.69%  |     0.95 |       52 | 39.93%     | ok               |
|          35 | 44.29%   | 27.80%             | -13.84% |     0.85 |       65 | 49.42%     | ok               |
|          40 | 39.90%   | 27.80%             | -11.54% |     0.84 |       57 | 44.43%     | ok               |
|          20 | 46.96%   | 27.80%             | -22.89% |     0.82 |       74 | 60.90%     | ok               |

## TMUS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -6.01%   | -8.00%             | -41.04% |    -0.01 |       70 | 59.57%     | ok               |
|          30 | -5.56%   | -8.00%             | -33.05% |    -0.02 |       74 | 45.92%     | ok               |
|          20 | -10.57%  | -8.00%             | -39.79% |    -0.11 |       74 | 53.74%     | ok               |
|          25 | -11.45%  | -8.00%             | -39.29% |    -0.14 |       77 | 49.25%     | ok               |
|          50 | -9.72%   | -8.00%             | -32.38% |    -0.2  |       56 | 31.61%     | ok               |

## TRX-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 32.32%   | -5.34%             | -19.01% |     0.92 |       54 | 42.15%     | ok               |
|          30 | 34.04%   | -5.34%             | -21.53% |     0.92 |       58 | 52.11%     | ok               |
|          35 | 33.26%   | -5.34%             | -20.38% |     0.91 |       58 | 49.43%     | ok               |
|          20 | 32.71%   | -5.34%             | -24.64% |     0.83 |       57 | 58.81%     | ok               |
|          25 | 28.67%   | -5.34%             | -25.59% |     0.78 |       62 | 55.36%     | ok               |

## TSLA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 24.37%   | 48.14%             | -27.33% |     0.45 |       62 | 28.12%     | ok               |
|          40 | -6.45%   | 48.14%             | -47.77% |     0.11 |       61 | 33.11%     | ok               |
|          45 | -21.34%  | 48.14%             | -49.77% |    -0.09 |       67 | 30.62%     | ok               |
|          35 | -39.20%  | 48.14%             | -58.26% |    -0.34 |       74 | 35.27%     | ok               |
|          25 | -50.24%  | 48.14%             | -54.96% |    -0.52 |       72 | 42.43%     | ok               |

## TXN Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -5.34%   | 34.29%             | -43.75% |     0.04 |       70 | 31.45%     | ok               |
|          35 | -18.63%  | 34.29%             | -41.87% |    -0.17 |       84 | 44.93%     | ok               |
|          20 | -24.42%  | 34.29%             | -36.96% |    -0.21 |       74 | 54.74%     | ok               |
|          15 | -26.15%  | 34.29%             | -37.80% |    -0.23 |       79 | 59.07%     | ok               |
|          40 | -23.61%  | 34.29%             | -44.32% |    -0.27 |       78 | 42.43%     | ok               |

## UNH Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 23.16%   | -37.45%            | -26.31% |     0.45 |       72 | 48.25%     | ok               |
|          15 | 22.27%   | -37.45%            | -26.07% |     0.43 |       78 | 63.23%     | ok               |
|          35 | 20.88%   | -37.45%            | -27.21% |     0.42 |       69 | 43.09%     | ok               |
|          20 | 20.04%   | -37.45%            | -26.96% |     0.41 |       73 | 56.91%     | ok               |
|          50 | 16.82%   | -37.45%            | -36.32% |     0.38 |       52 | 29.78%     | ok               |

## UNI-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 140.39%  | -46.01%            | -22.21% |     1.16 |       54 | 27.59%     | ok               |
|          45 | 106.61%  | -46.01%            | -30.16% |     0.96 |       60 | 35.44%     | ok               |
|          40 | 75.30%   | -46.01%            | -44.12% |     0.78 |       68 | 42.15%     | ok               |
|          35 | 74.00%   | -46.01%            | -48.64% |     0.77 |       64 | 47.51%     | ok               |
|          25 | 24.43%   | -46.01%            | -62.04% |     0.47 |       80 | 55.94%     | ok               |

## UPS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -14.07%  | -21.24%            | -24.11% |    -0.24 |       46 | 25.62%     | ok               |
|          40 | -16.07%  | -21.24%            | -25.98% |    -0.25 |       62 | 35.11%     | ok               |
|          20 | -22.18%  | -21.24%            | -33.47% |    -0.31 |       80 | 52.58%     | ok               |
|          15 | -24.74%  | -21.24%            | -35.66% |    -0.36 |       82 | 56.07%     | ok               |
|          25 | -28.06%  | -21.24%            | -36.37% |    -0.46 |       73 | 49.08%     | ok               |

## USO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 4.25%    | 68.04%             | -32.37% |     0.2  |       46 | 24.13%     | ok               |
|          20 | -1.71%   | 68.04%             | -43.18% |     0.13 |       76 | 38.10%     | ok               |
|          15 | -2.20%   | 68.04%             | -38.41% |     0.13 |       68 | 42.26%     | ok               |
|          50 | -2.94%   | 68.04%             | -28.41% |     0.08 |       48 | 22.30%     | ok               |
|          25 | -7.40%   | 68.04%             | -43.19% |     0.04 |       74 | 35.44%     | ok               |

## VEA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 0.41%    | 32.61%             | -15.91% |     0.07 |       58 | 49.92%     | ok               |
|          20 | -1.93%   | 32.61%             | -16.43% |    -0.02 |       59 | 47.09%     | ok               |
|          25 | -6.77%   | 32.61%             | -17.49% |    -0.23 |       61 | 45.09%     | ok               |
|          30 | -7.90%   | 32.61%             | -17.88% |    -0.29 |       66 | 41.10%     | ok               |
|          35 | -8.80%   | 32.61%             | -17.15% |    -0.34 |       54 | 38.77%     | ok               |

## VIXY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -58.68%  | -51.46%            | -71.11% |    -0.67 |       38 | 9.15%      | ok               |
|          45 | -67.54%  | -51.46%            | -77.30% |    -0.87 |       58 | 14.14%     | ok               |
|          40 | -74.52%  | -51.46%            | -82.18% |    -0.99 |       72 | 18.14%     | ok               |
|          30 | -85.02%  | -51.46%            | -91.74% |    -1.15 |      102 | 32.45%     | ok               |
|          35 | -81.31%  | -51.46%            | -86.25% |    -1.16 |       98 | 24.96%     | ok               |

## VNQ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -14.89%  | 7.25%              | -22.16% |    -0.58 |       72 | 43.26%     | ok               |
|          50 | -13.15%  | 7.25%              | -18.53% |    -0.63 |       42 | 23.29%     | ok               |
|          20 | -16.54%  | 7.25%              | -23.83% |    -0.63 |       72 | 46.59%     | ok               |
|          15 | -17.44%  | 7.25%              | -24.73% |    -0.66 |       67 | 47.92%     | ok               |
|          45 | -14.26%  | 7.25%              | -20.44% |    -0.66 |       54 | 26.12%     | ok               |

## VTI Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -0.05%   | 29.42%             | -13.96% |     0.06 |       67 | 49.42%     | ok               |
|          15 | -7.80%   | 29.42%             | -15.70% |    -0.19 |       70 | 52.08%     | ok               |
|          25 | -11.47%  | 29.42%             | -16.10% |    -0.35 |       61 | 47.59%     | ok               |
|          35 | -17.08%  | 29.42%             | -21.19% |    -0.65 |       68 | 41.93%     | ok               |
|          30 | -18.41%  | 29.42%             | -20.96% |    -0.65 |       73 | 45.42%     | ok               |

## VWO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -9.81%   | 19.51%             | -25.84% |    -0.25 |       71 | 44.59%     | ok               |
|          15 | -10.46%  | 19.51%             | -23.70% |    -0.27 |       76 | 46.76%     | ok               |
|          45 | -13.19%  | 19.51%             | -23.20% |    -0.43 |       58 | 31.78%     | ok               |
|          40 | -14.00%  | 19.51%             | -23.50% |    -0.46 |       68 | 34.61%     | ok               |
|          30 | -16.78%  | 19.51%             | -25.04% |    -0.53 |       82 | 40.77%     | ok               |

## VZ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -3.10%   | 15.92%             | -12.96% |    -0.04 |       56 | 28.62%     | ok               |
|          25 | -17.38%  | 15.92%             | -26.32% |    -0.42 |       81 | 47.59%     | ok               |
|          20 | -22.26%  | 15.92%             | -35.02% |    -0.43 |       80 | 52.75%     | ok               |
|          35 | -18.88%  | 15.92%             | -26.97% |    -0.55 |       64 | 39.10%     | ok               |
|          45 | -18.61%  | 15.92%             | -26.23% |    -0.57 |       72 | 32.95%     | ok               |

## WFC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | -14.18%  | 31.10%             | -27.31% |    -0.26 |       77 | 42.76%     | ok               |
|          50 | -11.25%  | 31.10%             | -20.08% |    -0.31 |       56 | 32.28%     | ok               |
|          20 | -23.04%  | 31.10%             | -33.14% |    -0.37 |       80 | 54.58%     | ok               |
|          45 | -15.31%  | 31.10%             | -25.74% |    -0.4  |       60 | 35.94%     | ok               |
|          40 | -16.13%  | 31.10%             | -24.62% |    -0.41 |       68 | 39.10%     | ok               |

## WIF-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 53.75%   | -85.23%            | -40.67% |     0.64 |       69 | 52.11%     | ok               |
|          25 | 19.87%   | -85.23%            | -44.74% |     0.43 |       67 | 48.28%     | ok               |
|          15 | 10.59%   | -85.23%            | -46.21% |     0.38 |       81 | 55.75%     | ok               |
|          30 | -1.08%   | -85.23%            | -52.76% |     0.27 |       66 | 45.40%     | ok               |
|          35 | -1.05%   | -85.23%            | -56.62% |     0.23 |       64 | 39.08%     | ok               |

## WMT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 32.80%   | 77.00%             | -12.87% |     0.98 |       38 | 34.61%     | ok               |
|          45 | 31.81%   | 77.00%             | -14.82% |     0.92 |       44 | 37.10%     | ok               |
|          35 | 26.48%   | 77.00%             | -18.90% |     0.74 |       62 | 44.93%     | ok               |
|          40 | 23.19%   | 77.00%             | -19.17% |     0.69 |       54 | 39.10%     | ok               |
|          15 | 8.24%    | 77.00%             | -26.82% |     0.27 |       82 | 59.40%     | ok               |

## XBI Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 8.56%    | 61.92%             | -16.08% |     0.3  |       50 | 33.11%     | ok               |
|          45 | 4.44%    | 61.92%             | -17.35% |     0.19 |       48 | 30.62%     | ok               |
|          35 | -1.47%   | 61.92%             | -17.82% |     0.04 |       58 | 35.77%     | ok               |
|          30 | -3.53%   | 61.92%             | -19.01% |    -0.01 |       60 | 37.27%     | ok               |
|          25 | -5.00%   | 61.92%             | -24.31% |    -0.04 |       70 | 39.77%     | ok               |

## XLB Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -3.24%   | 12.64%             | -17.39% |    -0.06 |       54 | 29.62%     | ok               |
|          50 | -5.20%   | 12.64%             | -17.13% |    -0.15 |       44 | 24.79%     | ok               |
|          35 | -6.88%   | 12.64%             | -20.65% |    -0.19 |       56 | 32.78%     | ok               |
|          25 | -8.87%   | 12.64%             | -19.78% |    -0.25 |       60 | 39.43%     | ok               |
|          15 | -10.37%  | 12.64%             | -22.48% |    -0.28 |       66 | 44.26%     | ok               |

## XLC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 1.81%    | 28.49%             | -12.48% |     0.13 |       62 | 34.61%     | ok               |
|          30 | 0.51%    | 28.49%             | -12.33% |     0.08 |       61 | 46.76%     | ok               |
|          45 | -1.06%   | 28.49%             | -13.21% |     0.01 |       58 | 37.44%     | ok               |
|          25 | -2.82%   | 28.49%             | -15.42% |    -0.03 |       66 | 49.25%     | ok               |
|          20 | -3.36%   | 28.49%             | -15.26% |    -0.04 |       69 | 51.75%     | ok               |

## XLE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -0.76%   | 34.07%             | -25.98% |     0.06 |       58 | 38.60%     | ok               |
|          45 | -3.74%   | 34.07%             | -28.46% |    -0.02 |       62 | 41.26%     | ok               |
|          30 | -4.20%   | 34.07%             | -34.77% |    -0.02 |       74 | 48.75%     | ok               |
|          20 | -9.81%   | 34.07%             | -34.45% |    -0.14 |       83 | 54.41%     | ok               |
|          15 | -12.22%  | 34.07%             | -36.62% |    -0.19 |       99 | 58.90%     | ok               |

## XLF Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -3.36%   | 28.37%             | -19.58% |    -0.04 |       76 | 57.74%     | ok               |
|          20 | -4.79%   | 28.37%             | -18.01% |    -0.09 |       76 | 54.74%     | ok               |
|          25 | -11.86%  | 28.37%             | -23.22% |    -0.35 |       81 | 51.58%     | ok               |
|          30 | -11.60%  | 28.37%             | -23.61% |    -0.35 |       80 | 48.92%     | ok               |
|          35 | -19.86%  | 28.37%             | -25.07% |    -0.75 |       72 | 44.76%     | ok               |

## XLI Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 2.98%    | 31.89%             | -9.01%  |     0.16 |       85 | 51.91%     | ok               |
|          20 | -5.79%   | 31.89%             | -12.74% |    -0.16 |       79 | 46.09%     | ok               |
|          40 | -9.55%   | 31.89%             | -16.01% |    -0.37 |       80 | 35.11%     | ok               |
|          45 | -9.59%   | 31.89%             | -18.07% |    -0.4  |       74 | 32.11%     | ok               |
|          30 | -12.31%  | 31.89%             | -20.09% |    -0.47 |       82 | 41.93%     | ok               |

## XLK Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 44.38%   | 40.16%             | -18.51% |     0.78 |       54 | 51.08%     | ok               |
|          25 | 34.98%   | 40.16%             | -15.06% |     0.7  |       50 | 45.09%     | ok               |
|          20 | 35.42%   | 40.16%             | -19.61% |     0.69 |       56 | 47.92%     | ok               |
|          30 | 29.94%   | 40.16%             | -19.09% |     0.64 |       48 | 43.59%     | ok               |
|          35 | 10.11%   | 40.16%             | -21.79% |     0.3  |       60 | 40.27%     | ok               |

## XLM-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 12.30%   | -48.28%            | -51.61% |     0.35 |       71 | 53.26%     | ok               |
|          15 | 8.29%    | -48.28%            | -61.51% |     0.33 |       72 | 61.88%     | ok               |
|          30 | 3.16%    | -48.28%            | -54.74% |     0.26 |       69 | 50.38%     | ok               |
|          40 | 0.97%    | -48.28%            | -51.22% |     0.22 |       64 | 36.78%     | ok               |
|          35 | -6.39%   | -48.28%            | -55.91% |     0.15 |       64 | 45.79%     | ok               |

## XLP Threshold Sweep

|   threshold | return   | benchmark_return   | mdd    |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:-------|---------:|---------:|:-----------|:-----------------|
|          45 | 20.54%   | 17.41%             | -5.66% |     1.01 |       50 | 33.61%     | ok               |
|          40 | 18.66%   | 17.41%             | -7.32% |     0.91 |       66 | 36.77%     | ok               |
|          50 | 17.69%   | 17.41%             | -6.08% |     0.9  |       56 | 31.78%     | ok               |
|          30 | 17.17%   | 17.41%             | -8.04% |     0.8  |       61 | 42.60%     | ok               |
|          35 | 15.50%   | 17.41%             | -9.05% |     0.76 |       64 | 39.77%     | ok               |

## XLU Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 5.59%    | 25.97%             | -13.38% |     0.32 |       54 | 30.28%     | ok               |
|          45 | 4.44%    | 25.97%             | -14.33% |     0.26 |       58 | 31.45%     | ok               |
|          35 | 1.73%    | 25.97%             | -19.71% |     0.12 |       68 | 38.44%     | ok               |
|          40 | -0.17%   | 25.97%             | -16.41% |     0.03 |       72 | 34.44%     | ok               |
|          30 | -2.67%   | 25.97%             | -20.40% |    -0.07 |       73 | 41.93%     | ok               |

## XLV Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -22.15%  | 23.12%             | -23.11% |    -0.99 |       76 | 38.44%     | ok               |
|          25 | -23.45%  | 23.12%             | -24.40% |    -1.04 |       76 | 40.60%     | ok               |
|          15 | -25.63%  | 23.12%             | -26.76% |    -1.09 |       83 | 44.59%     | ok               |
|          45 | -22.56%  | 23.12%             | -23.90% |    -1.14 |       62 | 27.62%     | ok               |
|          50 | -22.57%  | 23.12%             | -24.33% |    -1.18 |       58 | 24.96%     | ok               |

## XLY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -10.38%  | 22.57%             | -18.98% |    -0.2  |       82 | 53.91%     | ok               |
|          30 | -12.74%  | 22.57%             | -22.28% |    -0.32 |       84 | 46.76%     | ok               |
|          20 | -15.12%  | 22.57%             | -22.50% |    -0.36 |       78 | 50.58%     | ok               |
|          35 | -15.03%  | 22.57%             | -23.94% |    -0.42 |       86 | 44.09%     | ok               |
|          50 | -12.62%  | 22.57%             | -12.94% |    -0.45 |       66 | 30.28%     | ok               |

## XOM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 5.40%    | 37.84%             | -19.90% |     0.22 |       59 | 38.27%     | ok               |
|          30 | 4.26%    | 37.84%             | -20.29% |     0.19 |       59 | 37.44%     | ok               |
|          50 | 3.94%    | 37.84%             | -21.35% |     0.18 |       40 | 29.12%     | ok               |
|          45 | -1.68%   | 37.84%             | -23.33% |     0.03 |       44 | 30.45%     | ok               |
|          40 | -3.14%   | 37.84%             | -21.45% |    -0.01 |       54 | 33.78%     | ok               |

## XRP-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 13.08%   | -64.31%            | -34.06% |     0.35 |       78 | 45.21%     | ok               |
|          20 | 7.90%    | -64.31%            | -37.30% |     0.3  |       74 | 57.09%     | ok               |
|          15 | 6.34%    | -64.31%            | -38.27% |     0.29 |       75 | 61.69%     | ok               |
|          40 | 0.24%    | -64.31%            | -35.52% |     0.19 |       72 | 37.93%     | ok               |
|          45 | 0.52%    | -64.31%            | -32.85% |     0.19 |       60 | 31.61%     | ok               |

## YFI-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -36.66%  | -71.33%            | -55.24% |    -0.35 |       79 | 48.08%     | ok               |
|          15 | -48.75%  | -71.33%            | -65.43% |    -0.54 |       82 | 57.28%     | ok               |
|          30 | -44.46%  | -71.33%            | -52.48% |    -0.58 |       78 | 42.53%     | ok               |
|          20 | -54.50%  | -71.33%            | -67.74% |    -0.72 |       82 | 52.30%     | ok               |
|          35 | -47.15%  | -71.33%            | -49.51% |    -0.72 |       70 | 37.55%     | ok               |

## ZEC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 164.97%  | 1829.39%           | -30.64% |     0.99 |       44 | 27.78%     | ok               |
|          50 | 131.21%  | 1829.39%           | -41.34% |     0.91 |       42 | 24.52%     | ok               |
|          35 | 107.52%  | 1829.39%           | -50.84% |     0.81 |       52 | 32.18%     | ok               |
|          40 | 97.98%   | 1829.39%           | -54.22% |     0.78 |       50 | 30.65%     | ok               |
|          30 | 89.56%   | 1829.39%           | -56.50% |     0.75 |       54 | 34.87%     | ok               |
