# Market Tracker Backtest Report

_Generated: 2026-12-24T06:01:43+00:00_

## Data Sources

- Crypto: Kraken -> Coinbase -> CoinGecko OHLC -> CoinPaprika fallback chain.
- Stocks / ETFs / indices: Stooq -> Yahoo Finance fallback chain.
- Data rows are generated from real market APIs. Mock OHLCV rows are not generated.

## Data Freshness

- Rows: **92,852**
- Symbols: **161**
- Date range: **2024-08-02** to **2026-12-24**

## Latest Signals

| symbol     | date                |         close |   composite_score | signal   | data_source   |
|:-----------|:--------------------|--------------:|------------------:|:---------|:--------------|
| ALGO-USD   | 2026-12-24 00:00:00 |     0.1084    |         64.5833   | LONG     | Kraken API    |
| AMD        | 2026-12-23 00:00:00 |   487.62      |         48        | LONG     | Yahoo Finance |
| AMGN       | 2026-12-23 00:00:00 |   473.88      |         32.5833   | LONG     | Yahoo Finance |
| AVGO       | 2026-12-23 00:00:00 |   399.65      |         63.5833   | LONG     | Yahoo Finance |
| BLK        | 2026-12-23 00:00:00 |  1129.72      |         43        | LONG     | Yahoo Finance |
| CSCO       | 2026-12-23 00:00:00 |   131.09      |         58.0833   | LONG     | Yahoo Finance |
| DIS        | 2026-12-23 00:00:00 |   134.94      |         56.25     | LONG     | Yahoo Finance |
| DXY-INDEX  | 2026-12-24 00:00:00 |   106.237     |         65.5914   | LONG     | Yahoo Finance |
| IBM        | 2026-12-23 00:00:00 |   280.08      |         71.9167   | LONG     | Yahoo Finance |
| META       | 2026-12-22 00:00:00 |   732.04      |         74.0833   | LONG     | Yahoo Finance |
| MU         | 2026-12-23 00:00:00 |   771.03      |         45.1667   | LONG     | Yahoo Finance |
| NFLX       | 2026-12-23 00:00:00 |    64.75      |         38.5833   | LONG     | Yahoo Finance |
| ORCL       | 2026-12-23 00:00:00 |   117.82      |         32.3333   | LONG     | Yahoo Finance |
| PEPE-USD   | 2026-12-24 00:00:00 |     3.92e-06  |         70.4167   | LONG     | Kraken API    |
| SPY        | 2026-12-23 00:00:00 |   734.44      |         39.8333   | LONG     | Yahoo Finance |
| VTI        | 2026-12-23 00:00:00 |   362.11      |         39.8333   | LONG     | Yahoo Finance |
| VZ         | 2026-12-23 00:00:00 |    50.86      |         62.25     | LONG     | Yahoo Finance |
| XLY        | 2026-12-23 00:00:00 |   118.39      |         41.75     | LONG     | Yahoo Finance |
| AAPL       | 2026-12-23 00:00:00 |   342.43      |         29.25     | NEUTRAL  | Yahoo Finance |
| AAVE-USD   | 2026-12-24 00:00:00 |    92.17      |         14.75     | NEUTRAL  | Kraken API    |
| ABBV       | 2026-12-22 00:00:00 |   288.17      |         21.1667   | NEUTRAL  | Yahoo Finance |
| ADA-USD    | 2026-12-24 00:00:00 |     0.128338  |          0.5      | NEUTRAL  | Kraken API    |
| ADBE       | 2026-12-23 00:00:00 |   205.06      |        -25.9167   | NEUTRAL  | Yahoo Finance |
| AGG        | 2026-12-23 00:00:00 |    95.38      |        -39.3333   | NEUTRAL  | Yahoo Finance |
| AMAT       | 2026-12-23 00:00:00 |   302.12      |        -42.1667   | NEUTRAL  | Yahoo Finance |
| AMZN       | 2026-12-23 00:00:00 |   273.24      |         53.8333   | NEUTRAL  | Yahoo Finance |
| APT-USD    | 2026-12-24 00:00:00 |     0.344     |         -5.25     | NEUTRAL  | Kraken API    |
| ARB-USD    | 2026-12-24 00:00:00 |     0.1073    |          7.41667  | NEUTRAL  | Kraken API    |
| ARKK       | 2026-12-22 00:00:00 |    75.71      |          7        | NEUTRAL  | Yahoo Finance |
| ATOM-USD   | 2026-12-24 00:00:00 |     0.9459    |        -18.6667   | NEUTRAL  | Kraken API    |
| AVAX-USD   | 2026-12-24 00:00:00 |     5.847     |         10        | NEUTRAL  | Kraken API    |
| BA         | 2026-12-23 00:00:00 |   161.19      |        -27.6667   | NEUTRAL  | Yahoo Finance |
| BAC        | 2026-12-23 00:00:00 |    46.89      |         -2.5      | NEUTRAL  | Yahoo Finance |
| BCH-USD    | 2026-12-24 00:00:00 |   182.95      |         -1.25     | NEUTRAL  | Kraken API    |
| BITO       | 2026-12-22 00:00:00 |    12.45      |        -21.8333   | NEUTRAL  | Yahoo Finance |
| BND        | 2026-12-23 00:00:00 |    70.75      |        -39.3333   | NEUTRAL  | Yahoo Finance |
| BONK-USD   | 2026-12-24 00:00:00 |     1.935e-06 |          0.5      | NEUTRAL  | Kraken API    |
| BTC-USD    | 2026-12-24 00:00:00 | 47509.6       |        -24.5      | NEUTRAL  | Kraken API    |
| CAT        | 2026-12-23 00:00:00 |   586.4       |        -18.1667   | NEUTRAL  | Yahoo Finance |
| CL         | 2026-12-23 00:00:00 |    95.81      |          6.91667  | NEUTRAL  | Yahoo Finance |
| CMCSA      | 2026-12-23 00:00:00 |    27.1       |         66.5833   | NEUTRAL  | Yahoo Finance |
| COMP-USD   | 2026-12-24 00:00:00 |     9.93      |        -19        | NEUTRAL  | Kraken API    |
| COP        | 2026-12-23 00:00:00 |   135.37      |         18.8333   | NEUTRAL  | Yahoo Finance |
| COST       | 2026-12-23 00:00:00 |  1046.57      |          6.41667  | NEUTRAL  | Yahoo Finance |
| CRV-USD    | 2026-12-24 00:00:00 |     0.1322    |        -10.3333   | NEUTRAL  | Kraken API    |
| CVX        | 2026-12-23 00:00:00 |   208.5       |         10.3333   | NEUTRAL  | Yahoo Finance |
| DASH-USD   | 2026-12-24 00:00:00 |    29.18      |        -24.8333   | NEUTRAL  | Kraken API    |
| DBC        | 2026-12-23 00:00:00 |    28.44      |        -49.6667   | NEUTRAL  | Yahoo Finance |
| DE         | 2026-12-23 00:00:00 |   638.08      |        -12.75     | NEUTRAL  | Yahoo Finance |
| DIA        | 2026-12-23 00:00:00 |   500.17      |        -21.25     | NEUTRAL  | Yahoo Finance |
| DOGE-USD   | 2026-12-24 00:00:00 |     0.0501767 |         27.6667   | NEUTRAL  | Kraken API    |
| DOT-USD    | 2026-12-24 00:00:00 |     0.5579    |          0.5      | NEUTRAL  | Kraken API    |
| EEM        | 2026-12-23 00:00:00 |    56.94      |        -48.6667   | NEUTRAL  | Yahoo Finance |
| EFA        | 2026-12-23 00:00:00 |    99.75      |        -32.5      | NEUTRAL  | Yahoo Finance |
| EOG        | 2026-12-23 00:00:00 |   146.37      |         -2.91667  | NEUTRAL  | Yahoo Finance |
| ETC-USD    | 2026-12-24 00:00:00 |     4.957     |         27.6667   | NEUTRAL  | Kraken API    |
| ETH-USD    | 2026-12-24 00:00:00 |  1539.03      |         15.25     | NEUTRAL  | Kraken API    |
| EWJ        | 2026-12-23 00:00:00 |    89.84      |        -30.4167   | NEUTRAL  | Yahoo Finance |
| FCX        | 2026-12-23 00:00:00 |    51.53      |        -42.3333   | NEUTRAL  | Yahoo Finance |
| FET-USD    | 2026-12-24 00:00:00 |     0.0808    |         -8        | NEUTRAL  | Kraken API    |
| FIL-USD    | 2026-12-24 00:00:00 |     0.4437    |          5.66667  | NEUTRAL  | Kraken API    |
| FXI        | 2026-12-23 00:00:00 |    31.52      |         -0.583333 | NEUTRAL  | Yahoo Finance |
| GDX        | 2026-12-23 00:00:00 |    77.18      |        -62        | NEUTRAL  | Yahoo Finance |
| GDXJ       | 2026-12-23 00:00:00 |    94.21      |        -48.6667   | NEUTRAL  | Yahoo Finance |
| GE         | 2026-12-23 00:00:00 |   356.07      |         52.6667   | NEUTRAL  | Yahoo Finance |
| GLD        | 2026-12-23 00:00:00 |   331.31      |        -47.1667   | NEUTRAL  | Yahoo Finance |
| GOOGL      | 2026-12-23 00:00:00 |   289.42      |        -13.6667   | NEUTRAL  | Yahoo Finance |
| GRT-USD    | 2026-12-24 00:00:00 |     0.01443   |          3.83333  | NEUTRAL  | Kraken API    |
| GS         | 2026-12-23 00:00:00 |   815.61      |        -40.6667   | NEUTRAL  | Yahoo Finance |
| HBAR-USD   | 2026-12-24 00:00:00 |     0.04586   |         -7.66667  | NEUTRAL  | Kraken API    |
| HON        | 2026-12-23 00:00:00 |   231.82      |         11.1667   | NEUTRAL  | Yahoo Finance |
| HYG        | 2026-12-23 00:00:00 |    76.2       |        -17.75     | NEUTRAL  | Yahoo Finance |
| IBIT       | 2026-12-22 00:00:00 |    26.59      |        -20.0833   | NEUTRAL  | Yahoo Finance |
| ICP-USD    | 2026-12-24 00:00:00 |     1.438     |        -18.6667   | NEUTRAL  | Kraken API    |
| IEF        | 2026-12-23 00:00:00 |    90.75      |        -41.3333   | NEUTRAL  | Yahoo Finance |
| IEMG       | 2026-12-22 00:00:00 |    69.11      |        -56.1667   | NEUTRAL  | Yahoo Finance |
| INJ-USD    | 2026-12-24 00:00:00 |     5.015     |          0.666667 | NEUTRAL  | Kraken API    |
| INTC       | 2026-12-23 00:00:00 |    58         |        -20.1667   | NEUTRAL  | Yahoo Finance |
| INTU       | 2026-12-23 00:00:00 |   279         |         -6.83333  | NEUTRAL  | Yahoo Finance |
| ITA        | 2026-12-23 00:00:00 |    75.31      |         53.4167   | NEUTRAL  | Yahoo Finance |
| JNJ        | 2026-12-23 00:00:00 |   256.17      |        -24.5      | NEUTRAL  | Yahoo Finance |
| KO         | 2026-12-23 00:00:00 |    93.59      |         -8.25     | NEUTRAL  | Yahoo Finance |
| LDO-USD    | 2026-12-24 00:00:00 |     0.2118    |         25.75     | NEUTRAL  | Kraken API    |
| LIN        | 2026-12-23 00:00:00 |   504.7       |        -29.5833   | NEUTRAL  | Yahoo Finance |
| LINK-USD   | 2026-12-24 00:00:00 |     7.75399   |         29.6667   | NEUTRAL  | Kraken API    |
| LLY        | 2026-12-23 00:00:00 |  1329.23      |        -13.5833   | NEUTRAL  | Yahoo Finance |
| LRCX       | 2026-12-23 00:00:00 |   181.28      |        -42.1667   | NEUTRAL  | Yahoo Finance |
| LTC-USD    | 2026-12-24 00:00:00 |    42.19      |         27.3333   | NEUTRAL  | Kraken API    |
| MCD        | 2026-12-23 00:00:00 |   284.84      |         48.5      | NEUTRAL  | Yahoo Finance |
| MPC        | 2026-12-23 00:00:00 |   364.73      |         24.0833   | NEUTRAL  | Yahoo Finance |
| MRK        | 2026-12-23 00:00:00 |   137.88      |        -22.25     | NEUTRAL  | Yahoo Finance |
| MS         | 2026-12-23 00:00:00 |   167.72      |        -29.4167   | NEUTRAL  | Yahoo Finance |
| MSFT       | 2026-12-23 00:00:00 |   460.21      |         -7.75     | NEUTRAL  | Yahoo Finance |
| NEM        | 2026-12-23 00:00:00 |   107.8       |        -34.1667   | NEUTRAL  | Yahoo Finance |
| NOW        | 2026-12-22 00:00:00 |    78.9       |        -18.9167   | NEUTRAL  | Yahoo Finance |
| NVDA       | 2026-12-23 00:00:00 |   140.81      |        -14.9167   | NEUTRAL  | Yahoo Finance |
| OP-USD     | 2026-12-24 00:00:00 |     0.06417   |          9.66667  | NEUTRAL  | Kraken API    |
| PEP        | 2026-12-23 00:00:00 |   139.7       |          5.91667  | NEUTRAL  | Yahoo Finance |
| PG         | 2026-12-23 00:00:00 |   175.13      |         31.6667   | NEUTRAL  | Yahoo Finance |
| PM         | 2026-12-23 00:00:00 |   183.87      |        -18.4167   | NEUTRAL  | Yahoo Finance |
| POL-USD    | 2026-12-24 00:00:00 |     0.05681   |        -16.6667   | NEUTRAL  | Kraken API    |
| QCOM       | 2026-12-23 00:00:00 |   164.19      |        -23.6667   | NEUTRAL  | Yahoo Finance |
| QQQ        | 2026-12-23 00:00:00 |   677.26      |         40.75     | NEUTRAL  | Yahoo Finance |
| RENDER-USD | 2026-12-24 00:00:00 |     1.038     |        -18.6667   | NEUTRAL  | Kraken API    |
| RTX        | 2026-12-23 00:00:00 |   209.39      |         42.3333   | NEUTRAL  | Yahoo Finance |
| SBUX       | 2026-12-23 00:00:00 |   105.4       |         -8.58333  | NEUTRAL  | Yahoo Finance |
| SCHW       | 2026-12-23 00:00:00 |    95.33      |         27.3333   | NEUTRAL  | Yahoo Finance |
| SHIB-USD   | 2026-12-24 00:00:00 |     3.207e-06 |         -4.16667  | NEUTRAL  | Kraken API    |
| SHY        | 2026-12-23 00:00:00 |    81.08      |        -55.75     | NEUTRAL  | Yahoo Finance |
| SKY-USD    | 2026-12-24 00:00:00 |     0.04411   |        -17.8333   | NEUTRAL  | Kraken API    |
| SLB        | 2026-12-23 00:00:00 |    46.38      |        -23.75     | NEUTRAL  | Yahoo Finance |
| SLV        | 2026-12-23 00:00:00 |    37.86      |        -48.6667   | NEUTRAL  | Yahoo Finance |
| SMH        | 2026-12-23 00:00:00 |   451.68      |        -14.6667   | NEUTRAL  | Yahoo Finance |
| SNX-USD    | 2026-12-24 00:00:00 |     0.1127    |         -9.66667  | NEUTRAL  | Kraken API    |
| SOL-USD    | 2026-12-24 00:00:00 |    59.39      |         -1.58333  | NEUTRAL  | Kraken API    |
| SOXX       | 2026-12-23 00:00:00 |   143.13      |         -9.41667  | NEUTRAL  | Yahoo Finance |
| SUSHI-USD  | 2026-12-24 00:00:00 |     0.1292    |        -10.75     | NEUTRAL  | Kraken API    |
| T          | 2026-12-23 00:00:00 |    24.18      |         54.75     | NEUTRAL  | Yahoo Finance |
| TGT        | 2026-12-23 00:00:00 |   160.39      |         -8.25     | NEUTRAL  | Yahoo Finance |
| TIA-USD    | 2026-12-24 00:00:00 |     0.2377    |        -18.6667   | NEUTRAL  | Kraken API    |
| TLT        | 2026-12-23 00:00:00 |    79.89      |        -49.1667   | NEUTRAL  | Yahoo Finance |
| TMO        | 2026-12-23 00:00:00 |   719.78      |         60.8333   | NEUTRAL  | Yahoo Finance |
| TMUS       | 2026-12-23 00:00:00 |   169.48      |         12.3333   | NEUTRAL  | Yahoo Finance |
| TRX-USD    | 2026-12-24 00:00:00 |     0.285204  |          1.33333  | NEUTRAL  | Kraken API    |
| TSLA       | 2026-12-23 00:00:00 |   394.02      |         31        | NEUTRAL  | Yahoo Finance |
| TXN        | 2026-12-23 00:00:00 |   293.7       |         36.5      | NEUTRAL  | Yahoo Finance |
| UNH        | 2026-12-23 00:00:00 |   346.31      |        -51.1667   | NEUTRAL  | Yahoo Finance |
| UNI-USD    | 2026-12-24 00:00:00 |     4.4145    |         22.3333   | NEUTRAL  | Kraken API    |
| UPS        | 2026-12-23 00:00:00 |   113.98      |         29.1667   | NEUTRAL  | Yahoo Finance |
| USO        | 2026-12-23 00:00:00 |   137.47      |          5.58333  | NEUTRAL  | Yahoo Finance |
| VEA        | 2026-12-23 00:00:00 |    65.97      |        -51.1667   | NEUTRAL  | Yahoo Finance |
| VIXY       | 2026-12-23 00:00:00 |    17.97      |        -59.8333   | NEUTRAL  | Yahoo Finance |
| VNQ        | 2026-12-23 00:00:00 |    96.93      |         47.6667   | NEUTRAL  | Yahoo Finance |
| VWO        | 2026-12-23 00:00:00 |    52.36      |        -51.6667   | NEUTRAL  | Yahoo Finance |
| WFC        | 2026-12-23 00:00:00 |    79.41      |          7.25     | NEUTRAL  | Yahoo Finance |
| WIF-USD    | 2026-12-24 00:00:00 |     0.1131    |         -4.5      | NEUTRAL  | Kraken API    |
| WMT        | 2026-12-23 00:00:00 |   123.35      |         -9.91667  | NEUTRAL  | Yahoo Finance |
| XBI        | 2026-12-23 00:00:00 |   157.14      |         18.4167   | NEUTRAL  | Yahoo Finance |
| XLC        | 2026-12-22 00:00:00 |   116.23      |         52.6667   | NEUTRAL  | Yahoo Finance |
| XLE        | 2026-12-23 00:00:00 |    61.54      |         -0.916667 | NEUTRAL  | Yahoo Finance |
| XLF        | 2026-12-23 00:00:00 |    55.52      |         19.5833   | NEUTRAL  | Yahoo Finance |
| XLI        | 2026-12-23 00:00:00 |   168.57      |         -3.41667  | NEUTRAL  | Yahoo Finance |
| XLK        | 2026-12-23 00:00:00 |   166.81      |        -10.9167   | NEUTRAL  | Yahoo Finance |
| XLM-USD    | 2026-12-24 00:00:00 |     0.115175  |        -27.6667   | NEUTRAL  | Kraken API    |
| XLP        | 2026-12-23 00:00:00 |    88.37      |        -20.8333   | NEUTRAL  | Yahoo Finance |
| XLU        | 2026-12-23 00:00:00 |    43.35      |        -24.0833   | NEUTRAL  | Yahoo Finance |
| XLV        | 2026-12-23 00:00:00 |   179.76      |         -1.5      | NEUTRAL  | Yahoo Finance |
| XOM        | 2026-12-23 00:00:00 |   159.18      |         -0.916667 | NEUTRAL  | Yahoo Finance |
| XRP-USD    | 2026-12-24 00:00:00 |     0.78438   |          2.5      | NEUTRAL  | Kraken API    |
| YFI-USD    | 2026-12-24 00:00:00 |  1423.1       |          2.5      | NEUTRAL  | Kraken API    |
| ZEC-USD    | 2026-12-24 00:00:00 |   723.93      |        -20.8333   | NEUTRAL  | Kraken API    |
| C          | 2026-12-23 00:00:00 |   111.48      |        -40.25     | SHORT    | Yahoo Finance |
| CRM        | 2026-12-23 00:00:00 |   153.8       |        -49.5833   | SHORT    | Yahoo Finance |
| HD         | 2026-12-23 00:00:00 |   331.41      |        -41.9167   | SHORT    | Yahoo Finance |
| IWM        | 2026-12-23 00:00:00 |   266.77      |        -40.4167   | SHORT    | Yahoo Finance |
| JPM        | 2026-12-23 00:00:00 |   308.99      |        -31.75     | SHORT    | Yahoo Finance |
| NEAR-USD   | 2026-12-24 00:00:00 |     2.2123    |        -33        | SHORT    | Kraken API    |
| NKE        | 2026-12-23 00:00:00 |    33.01      |        -40.0833   | SHORT    | Yahoo Finance |
| OXY        | 2026-12-23 00:00:00 |    51.93      |        -39.4167   | SHORT    | Yahoo Finance |
| PFE        | 2026-12-23 00:00:00 |    26.45      |        -40.0833   | SHORT    | Yahoo Finance |
| XLB        | 2026-12-23 00:00:00 |    49.31      |        -53.25     | SHORT    | Yahoo Finance |

## Edge Summary

- Symbols with trades: **161** of 161
- Beat buy-and-hold: **38.51%** of traded symbols
- Positive return: **32.92%** of traded symbols
- Median strategy return: **-10.01%** (benchmark **15.95%**)
- Median excess vs benchmark: **-23.04%**
- Median Sharpe: **-0.07**
- Median exposure: **44.59%**

> Edge is real only if both _beat buy-and-hold_ and _median excess_ are convincingly positive across many symbols. Treat a single high-return symbol as noise.

## Portfolio Backtest

Actual capital-allocation books (not per-symbol averages). Benchmarks: `equal_weight_buyhold` (whole tracked universe), `spy_buyhold` (100% SPY), and `sixty_forty` (60% SPY / 40% AGG). `high_conf_voltarget` inverse-vol-weights the HIGH-confidence book; `conviction_long_short` is market-neutral. Judge on **Sharpe** and **max_drawdown** out-of-sample, not raw return: a fully-invested long book wins on return in a bull market but carries all the risk.

| strategy              | scope         | ann_return   | ann_vol   |   sharpe | max_drawdown   | total_return   |   avg_gross_exposure |
|:----------------------|:--------------|:-------------|:----------|---------:|:---------------|:---------------|---------------------:|
| equal_weight_buyhold  | full          | -3.16%       | 28.17%    |    -0.11 | -39.53%        | -19.43%        |                 1    |
| equal_weight_buyhold  | out_of_sample | 5.97%        | 26.57%    |     0.22 | -26.95%        | 2.63%          |                 1    |
| all_signals_ew        | full          | -15.65%      | 24.13%    |    -0.65 | -56.52%        | -43.04%        |                 1    |
| all_signals_ew        | out_of_sample | -0.16%       | 23.64%    |    -0.01 | -22.67%        | -3.09%         |                 1    |
| high_conf_ew          | full          | -14.49%      | 29.79%    |    -0.49 | -48.89%        | -43.59%        |                 0.89 |
| high_conf_ew          | out_of_sample | -8.10%       | 26.31%    |    -0.31 | -31.91%        | -11.58%        |                 0.89 |
| high_conf_voltarget   | full          | -15.41%      | 26.40%    |    -0.58 | -46.68%        | -43.52%        |                 0.89 |
| high_conf_voltarget   | out_of_sample | -11.35%      | 21.22%    |    -0.53 | -29.43%        | -13.49%        |                 0.89 |
| conviction_long_short | full          | -22.40%      | 22.22%    |    -1.01 | -56.19%        | -52.98%        |                 0.96 |
| conviction_long_short | out_of_sample | -12.98%      | 18.88%    |    -0.69 | -19.00%        | -14.54%        |                 0.96 |
| spy_buyhold           | full          | 1.90%        | 14.32%    |     0.13 | -19.52%        | 2.70%          |                 0.79 |
| spy_buyhold           | out_of_sample | -2.57%       | 11.66%    |    -0.22 | -19.22%        | -3.40%         |                 0.79 |
| sixty_forty           | full          | 0.28%        | 8.91%     |     0.03 | -13.73%        | -0.36%         |                 0.79 |
| sixty_forty           | out_of_sample | -2.71%       | 7.30%     |    -0.37 | -12.66%        | -3.12%         |                 0.79 |

## Walk-Forward Robustness

Each book measured across contiguous time folds (each a different regime). A book has durable edge only if `mean_sharpe` is positive, `min_sharpe` isn't deeply negative, and `pct_positive_folds` is high — a single great fold doesn't count. `fold_sharpes` lists each fold oldest-to-newest.

| strategy              |   n_folds |   mean_sharpe |   median_sharpe |   min_sharpe | pct_positive_folds   | mean_return   | fold_sharpes                 |
|:----------------------|----------:|--------------:|----------------:|-------------:|:---------------------|:--------------|:-----------------------------|
| equal_weight_buyhold  |         5 |          0.06 |           -0.12 |        -0.84 | 40.00%               | -3.58%        | 0.76;-0.28;-0.84;0.77;-0.12  |
| all_signals_ew        |         5 |         -0.9  |           -1.25 |        -2.9  | 40.00%               | -8.83%        | -1.25;-2.90;0.62;-1.59;0.60  |
| high_conf_ew          |         5 |         -0.61 |           -0.47 |        -2.87 | 20.00%               | -8.24%        | -0.31;-2.87;1.05;-0.47;-0.47 |
| high_conf_voltarget   |         5 |         -0.77 |           -0.41 |        -3.25 | 20.00%               | -8.56%        | -0.16;-3.25;0.98;-0.41;-1.02 |
| conviction_long_short |         5 |         -1.23 |           -1.76 |        -2.38 | 40.00%               | -13.24%       | -2.31;-1.76;0.27;-2.38;0.06  |
| spy_buyhold           |         5 |         -0.1  |           -0.15 |        -1.12 | 40.00%               | 0.87%         | 0.46;1.21;-0.90;-0.15;-1.12  |
| sixty_forty           |         5 |         -0.22 |           -0.5  |        -1.31 | 40.00%               | 0.07%         | 0.31;1.25;-0.85;-0.50;-1.31  |

## Strategy Comparison

Each decision rule backtested over the same data. `out_of_sample` is the most recent ~35% of each symbol's history (unseen tail). A rule has real edge only if `median_excess` and `beat_benchmark_pct` stay positive out-of-sample, not just full-sample.

| strategy        | scope         |   symbols | beat_benchmark_pct   | positive_pct   | median_return   | median_benchmark   | median_excess   |   median_sharpe |   total_trades |
|:----------------|:--------------|----------:|:---------------------|:---------------|:----------------|:-------------------|:----------------|----------------:|---------------:|
| trend           | full          |       161 | 38.51%               | 32.92%         | -10.01%         | 15.95%             | -23.04%         |           -0.07 |          11443 |
| trend           | out_of_sample |       161 | 53.42%               | 41.61%         | -2.66%          | -5.04%             | 1.88%           |           -0.08 |           3949 |
| mean_reversion  | full          |       157 | 42.68%               | 50.96%         | 0.09%           | 15.25%             | -15.03%         |            0.04 |           1230 |
| mean_reversion  | out_of_sample |       131 | 58.78%               | 58.02%         | 0.31%           | -5.55%             | 4.89%           |            0.4  |            442 |
| regime_adaptive | full          |       161 | 39.13%               | 32.30%         | -9.40%          | 15.95%             | -24.84%         |           -0.05 |          11697 |
| regime_adaptive | out_of_sample |       161 | 52.17%               | 40.99%         | -2.70%          | -5.04%             | 1.39%           |           -0.06 |           4063 |

## Signal Calibration

Realized forward return in the signal's direction, grouped by confidence. HIGH should outrank LOW for the confidence score to be meaningful.

| confidence_level   |   horizon |     n | mean_return   | median_return   | win_rate   |
|:-------------------|----------:|------:|:--------------|:----------------|:-----------|
| HIGH               |         5 |  7352 | 0.12%         | 0.06%           | 51.09%     |
| MEDIUM             |         5 | 29758 | 0.09%         | 0.07%           | 50.82%     |
| LOW                |         5 |  3702 | -0.16%        | -0.15%          | 48.49%     |
| ALL                |         5 | 40812 | 0.07%         | 0.05%           | 50.65%     |
| HIGH               |        10 |  7335 | 0.50%         | 0.13%           | 51.47%     |
| MEDIUM             |        10 | 29560 | 0.41%         | 0.16%           | 51.39%     |
| LOW                |        10 |  3694 | -0.11%        | -0.09%          | 49.21%     |
| ALL                |        10 | 40589 | 0.38%         | 0.13%           | 51.21%     |
| HIGH               |        20 |  7283 | 1.24%         | 0.26%           | 52.04%     |
| MEDIUM             |        20 | 29106 | 1.48%         | 0.76%           | 54.35%     |
| LOW                |        20 |  3608 | 0.49%         | 0.12%           | 50.44%     |
| ALL                |        20 | 39997 | 1.35%         | 0.62%           | 53.57%     |

## Backtest Summary

### Data Quality / Signal Availability

- **ok**: 161 symbols

| symbol     |   trades | return   | benchmark_return   | mdd     |   sharpe | exposure   | skipped_reason   |
|:-----------|---------:|:---------|:-------------------|:--------|---------:|:-----------|:-----------------|
| AAPL       |       63 | -8.12%   | 55.75%             | -20.65% |    -0.07 | 44.59%     | ok               |
| AAVE-USD   |       75 | -53.60%  | -71.45%            | -67.15% |    -0.5  | 42.72%     | ok               |
| ABBV       |       64 | -18.19%  | 52.24%             | -30.52% |    -0.36 | 48.00%     | ok               |
| ADA-USD    |       74 | -35.34%  | -85.58%            | -52.70% |    -0.25 | 48.28%     | ok               |
| ADBE       |       72 | 2.59%    | -61.03%            | -31.20% |     0.18 | 51.91%     | ok               |
| AGG        |       66 | -8.38%   | -4.93%             | -10.55% |    -1.31 | 35.77%     | ok               |
| ALGO-USD   |       84 | -27.17%  | -63.64%            | -39.38% |    -0.08 | 41.00%     | ok               |
| AMAT       |       71 | -29.86%  | 66.17%             | -51.11% |    -0.16 | 50.25%     | ok               |
| AMD        |       54 | 22.40%   | 268.02%            | -38.64% |     0.42 | 35.11%     | ok               |
| AMGN       |       71 | -18.49%  | 41.88%             | -34.19% |    -0.34 | 50.92%     | ok               |
| AMZN       |       82 | -57.21%  | 62.74%             | -58.88% |    -1.66 | 38.94%     | ok               |
| APT-USD    |       72 | 10.33%   | -93.65%            | -56.73% |     0.36 | 43.87%     | ok               |
| ARB-USD    |       79 | -27.22%  | -77.91%            | -44.95% |     0    | 42.15%     | ok               |
| ARKK       |       84 | -30.64%  | 83.72%             | -36.17% |    -0.44 | 44.17%     | ok               |
| ATOM-USD   |       84 | -65.65%  | -81.77%            | -67.95% |    -1.1  | 47.13%     | ok               |
| AVAX-USD   |       66 | -47.73%  | -77.03%            | -50.49% |    -0.58 | 39.27%     | ok               |
| AVGO       |       68 | -13.31%  | 177.88%            | -46.33% |     0    | 38.27%     | ok               |
| BA         |       57 | 30.96%   | -5.15%             | -24.47% |     0.57 | 53.58%     | ok               |
| BAC        |       80 | 3.31%    | 24.77%             | -17.31% |     0.17 | 50.08%     | ok               |
| BCH-USD    |       84 | -23.02%  | -65.03%            | -54.04% |    -0.06 | 46.36%     | ok               |
| BITO       |       76 | 32.39%   | -69.41%            | -37.32% |     0.51 | 43.17%     | ok               |
| BLK        |       81 | -16.52%  | 33.53%             | -26.90% |    -0.4  | 44.59%     | ok               |
| BND        |       74 | -9.40%   | -4.92%             | -11.48% |    -1.47 | 36.44%     | ok               |
| BONK-USD   |       70 | -30.44%  | -94.41%            | -43.59% |    -0.16 | 42.72%     | ok               |
| BTC-USD    |       79 | 8.66%    | -59.55%            | -25.52% |     0.28 | 54.79%     | ok               |
| C          |       79 | -32.20%  | 89.72%             | -35.50% |    -0.67 | 47.25%     | ok               |
| CAT        |       68 | 41.37%   | 82.75%             | -20.33% |     0.66 | 50.58%     | ok               |
| CL         |       58 | 6.47%    | -6.81%             | -14.32% |     0.26 | 38.94%     | ok               |
| CMCSA      |       86 | -39.38%  | -27.53%            | -45.88% |    -0.96 | 46.76%     | ok               |
| COMP-USD   |       97 | -25.28%  | -81.56%            | -52.17% |    -0.04 | 47.13%     | ok               |
| COP        |       68 | -13.93%  | 27.99%             | -38.04% |    -0.16 | 44.26%     | ok               |
| COST       |       57 | 5.42%    | 27.31%             | -31.32% |     0.23 | 42.60%     | ok               |
| CRM        |       65 | 1.52%    | -36.96%            | -34.87% |     0.16 | 49.42%     | ok               |
| CRV-USD    |       70 | 57.85%   | -86.19%            | -43.70% |     0.69 | 36.97%     | ok               |
| CSCO       |       65 | 11.25%   | 180.95%            | -32.54% |     0.3  | 53.24%     | ok               |
| CVX        |       75 | -17.18%  | 40.36%             | -26.75% |    -0.38 | 44.76%     | ok               |
| DASH-USD   |       63 | -20.95%  | 16.57%             | -64.43% |     0.24 | 30.65%     | ok               |
| DBC        |       68 | -8.63%   | 29.86%             | -24.10% |    -0.22 | 36.77%     | ok               |
| DE         |       76 | -11.26%  | 80.38%             | -24.72% |    -0.14 | 43.59%     | ok               |
| DIA        |       76 | -13.36%  | 25.95%             | -18.21% |    -0.73 | 40.93%     | ok               |
| DIS        |       62 | 10.58%   | 50.65%             | -28.17% |     0.31 | 48.92%     | ok               |
| DOGE-USD   |       68 | -48.90%  | -81.53%            | -59.96% |    -0.56 | 44.64%     | ok               |
| DOT-USD    |       80 | -58.43%  | -87.60%            | -62.87% |    -0.64 | 41.38%     | ok               |
| DXY-INDEX  |       40 | 1.88%    | -0.07%             | -5.13%  |     0.32 | 35.85%     | ok               |
| EEM        |       68 | -5.29%   | 36.88%             | -22.68% |    -0.07 | 41.76%     | ok               |
| EFA        |       66 | -12.62%  | 29.55%             | -14.84% |    -0.53 | 38.60%     | ok               |
| EOG        |       76 | -32.84%  | 19.08%             | -46.75% |    -0.73 | 41.10%     | ok               |
| ETC-USD    |       60 | -20.06%  | -79.36%            | -45.68% |    -0.14 | 37.16%     | ok               |
| ETH-USD    |       65 | 51.77%   | -59.11%            | -30.11% |     0.71 | 47.51%     | ok               |
| EWJ        |       66 | -23.11%  | 38.96%             | -25.69% |    -0.77 | 37.27%     | ok               |
| FCX        |       67 | -19.60%  | 22.78%             | -46.21% |    -0.11 | 47.75%     | ok               |
| FET-USD    |       83 | -51.10%  | -90.41%            | -66.52% |    -0.34 | 46.36%     | ok               |
| FIL-USD    |       63 | 2.03%    | -84.84%            | -58.54% |     0.25 | 39.46%     | ok               |
| FXI        |       50 | -2.30%   | 25.08%             | -23.91% |     0.03 | 34.11%     | ok               |
| GDX        |       64 | -0.19%   | 111.57%            | -34.29% |     0.14 | 43.09%     | ok               |
| GDXJ       |       68 | -24.08%  | 115.58%            | -37.37% |    -0.21 | 43.09%     | ok               |
| GE         |       89 | -18.15%  | 122.15%            | -33.43% |    -0.24 | 49.92%     | ok               |
| GLD        |       52 | 8.18%    | 47.03%             | -19.12% |     0.28 | 45.59%     | ok               |
| GOOGL      |       55 | 66.56%   | 73.66%             | -15.14% |     1.04 | 48.75%     | ok               |
| GRT-USD    |       71 | 64.17%   | -87.40%            | -34.04% |     0.74 | 44.64%     | ok               |
| GS         |       68 | 17.59%   | 73.30%             | -13.05% |     0.45 | 47.42%     | ok               |
| HBAR-USD   |       46 | -42.29%  | -55.53%            | -56.47% |    -0.63 | 39.52%     | ok               |
| HD         |       65 | 11.26%   | -6.76%             | -17.15% |     0.35 | 44.26%     | ok               |
| HON        |       85 | -28.23%  | 15.14%             | -33.51% |    -0.72 | 51.41%     | ok               |
| HYG        |       87 | -7.29%   | -1.93%             | -10.45% |    -0.83 | 38.44%     | ok               |
| IBIT       |       46 | 103.88%  | -30.04%            | -18.95% |     1.17 | 38.45%     | ok               |
| IBM        |       77 | -24.46%  | 48.10%             | -51.45% |    -0.26 | 50.08%     | ok               |
| ICP-USD    |       70 | 4.27%    | -76.61%            | -46.14% |     0.31 | 39.85%     | ok               |
| IEF        |       78 | -10.88%  | -7.09%             | -12.74% |    -1.43 | 35.44%     | ok               |
| IEMG       |       64 | -4.13%   | 32.12%             | -25.12% |    -0.04 | 41.83%     | ok               |
| INJ-USD    |       55 | -13.43%  | -66.89%            | -62.99% |     0.12 | 39.08%     | ok               |
| INTC       |       72 | 15.20%   | 170.02%            | -60.60% |     0.37 | 49.08%     | ok               |
| INTU       |       73 | -10.01%  | -55.28%            | -33.55% |    -0.02 | 46.92%     | ok               |
| ITA        |       72 | 1.24%    | 64.68%             | -23.00% |     0.11 | 45.92%     | ok               |
| IWM        |       58 | 16.88%   | 27.69%             | -8.62%  |     0.67 | 33.44%     | ok               |
| JNJ        |       68 | 1.98%    | 56.07%             | -17.51% |     0.13 | 46.92%     | ok               |
| JPM        |       79 | -24.89%  | 55.16%             | -32.10% |    -0.72 | 44.93%     | ok               |
| KO         |       56 | 17.71%   | 34.99%             | -8.64%  |     0.64 | 39.27%     | ok               |
| LDO-USD    |       72 | 38.39%   | -82.41%            | -51.52% |     0.55 | 49.43%     | ok               |
| LIN        |       72 | -6.84%   | 11.17%             | -20.61% |    -0.17 | 41.43%     | ok               |
| LINK-USD   |       72 | -2.90%   | -60.24%            | -35.01% |     0.18 | 43.10%     | ok               |
| LLY        |       82 | -36.52%  | 65.23%             | -53.34% |    -0.59 | 48.25%     | ok               |
| LRCX       |       79 | -11.75%  | 137.59%            | -55.30% |     0.09 | 45.26%     | ok               |
| LTC-USD    |       65 | 16.80%   | -63.52%            | -31.79% |     0.39 | 49.43%     | ok               |
| MCD        |       75 | 6.29%    | 2.95%              | -21.77% |     0.27 | 42.10%     | ok               |
| META       |       76 | -30.36%  | 49.97%             | -44.69% |    -0.44 | 49.33%     | ok               |
| MPC        |       68 | 20.03%   | 121.53%            | -31.13% |     0.43 | 53.08%     | ok               |
| MRK        |       66 | -17.63%  | 19.69%             | -35.95% |    -0.32 | 43.26%     | ok               |
| MS         |       73 | -3.68%   | 74.98%             | -27.79% |     0    | 47.59%     | ok               |
| MSFT       |       83 | -28.30%  | 12.66%             | -35.55% |    -0.6  | 50.25%     | ok               |
| MU         |       53 | 75.64%   | 731.75%            | -64.76% |     0.72 | 50.75%     | ok               |
| NEAR-USD   |       69 | 85.62%   | -26.82%            | -47.35% |     0.79 | 43.49%     | ok               |
| NEM        |       78 | -41.71%  | 122.22%            | -41.31% |    -0.58 | 47.25%     | ok               |
| NFLX       |       84 | -4.78%   | 5.52%              | -27.17% |     0    | 49.42%     | ok               |
| NKE        |       93 | -52.48%  | -55.40%            | -54.46% |    -0.99 | 45.26%     | ok               |
| NOW        |       75 | 0.47%    | -50.10%            | -42.66% |     0.21 | 50.83%     | ok               |
| NVDA       |       79 | -21.85%  | 15.95%             | -47.95% |    -0.04 | 56.15%     | ok               |
| OP-USD     |       68 | -12.10%  | -92.03%            | -57.31% |     0.1  | 36.78%     | ok               |
| ORCL       |       62 | 53.91%   | -11.60%            | -34.67% |     0.62 | 49.75%     | ok               |
| OXY        |       67 | 5.91%    | -9.95%             | -28.48% |     0.22 | 45.92%     | ok               |
| PEP        |       77 | -3.27%   | -21.53%            | -21.35% |    -0.02 | 44.26%     | ok               |
| PEPE-USD   |       76 | -54.85%  | -72.20%            | -67.56% |    -0.41 | 45.40%     | ok               |
| PFE        |       87 | -42.24%  | -13.08%            | -47.05% |    -1.38 | 36.94%     | ok               |
| PG         |       59 | -12.38%  | 2.97%              | -23.38% |    -0.38 | 38.94%     | ok               |
| PM         |       79 | -19.33%  | 56.06%             | -38.30% |    -0.38 | 45.42%     | ok               |
| POL-USD    |       83 | 10.05%   | -78.04%            | -46.25% |     0.32 | 50.19%     | ok               |
| QCOM       |       75 | -31.81%  | 3.06%              | -48.87% |    -0.3  | 39.77%     | ok               |
| QQQ        |       72 | -3.71%   | 50.92%             | -15.84% |    -0.01 | 42.60%     | ok               |
| RENDER-USD |       92 | -56.09%  | -77.31%            | -59.22% |    -0.52 | 46.93%     | ok               |
| RTX        |       73 | 3.60%    | 79.83%             | -16.99% |     0.17 | 50.75%     | ok               |
| SBUX       |       66 | -2.81%   | 38.90%             | -29.22% |     0.04 | 40.10%     | ok               |
| SCHW       |       82 | -19.92%  | 50.39%             | -31.92% |    -0.45 | 46.42%     | ok               |
| SHIB-USD   |       77 | -39.10%  | -79.26%            | -48.40% |    -0.43 | 50.57%     | ok               |
| SHY        |       54 | -2.91%   | -1.92%             | -3.47%  |    -1.03 | 37.27%     | ok               |
| SKY-USD    |       87 | -43.25%  | -49.63%            | -63.60% |    -0.46 | 46.55%     | ok               |
| SLB        |       74 | -39.59%  | 3.23%              | -53.66% |    -0.73 | 50.25%     | ok               |
| SLV        |       68 | 40.34%   | 45.39%             | -36.45% |     0.59 | 44.76%     | ok               |
| SMH        |       50 | 42.09%   | 106.78%            | -33.64% |     0.64 | 43.26%     | ok               |
| SNX-USD    |       62 | -22.45%  | -85.09%            | -50.74% |    -0.09 | 35.06%     | ok               |
| SOL-USD    |       74 | -10.36%  | -69.67%            | -45.52% |     0.13 | 59.58%     | ok               |
| SOXX       |       60 | 40.63%   | 107.63%            | -40.14% |     0.61 | 41.76%     | ok               |
| SPY        |       63 | -3.15%   | 37.82%             | -15.53% |    -0.05 | 45.59%     | ok               |
| SUSHI-USD  |       89 | -70.30%  | -87.35%            | -78.56% |    -1.01 | 45.59%     | ok               |
| T          |       66 | 51.01%   | 24.83%             | -17.01% |     0.93 | 55.07%     | ok               |
| TGT        |       60 | -7.79%   | 15.25%             | -30.20% |    -0.07 | 39.77%     | ok               |
| TIA-USD    |       83 | -49.67%  | -89.39%            | -73.30% |    -0.31 | 42.53%     | ok               |
| TLT        |       76 | -20.69%  | -18.71%            | -24.66% |    -1.35 | 38.27%     | ok               |
| TMO        |       63 | 31.11%   | 16.91%             | -18.85% |     0.64 | 53.74%     | ok               |
| TMUS       |       72 | -6.25%   | -10.21%            | -33.05% |    -0.04 | 45.26%     | ok               |
| TRX-USD    |       58 | 17.39%   | -9.29%             | -21.53% |     0.55 | 50.77%     | ok               |
| TSLA       |       68 | -34.40%  | 89.73%             | -50.63% |    -0.27 | 38.60%     | ok               |
| TXN        |       81 | -23.33%  | 56.67%             | -45.45% |    -0.22 | 47.09%     | ok               |
| UNH        |       72 | 20.08%   | -41.29%            | -25.54% |     0.41 | 46.76%     | ok               |
| UNI-USD    |       84 | -18.67%  | -59.28%            | -60.31% |     0.11 | 51.53%     | ok               |
| UPS        |       72 | -24.29%  | -10.99%            | -35.46% |    -0.42 | 43.93%     | ok               |
| USO        |       67 | -2.58%   | 87.31%             | -37.54% |     0.11 | 32.28%     | ok               |
| VEA        |       64 | -4.15%   | 35.35%             | -16.17% |    -0.13 | 40.60%     | ok               |
| VIXY       |      106 | -87.07%  | -70.96%            | -91.73% |    -1.35 | 31.61%     | ok               |
| VNQ        |       70 | -20.79%  | 6.20%              | -24.66% |    -0.89 | 38.10%     | ok               |
| VTI        |       69 | -16.65%  | 37.74%             | -22.03% |    -0.58 | 45.59%     | ok               |
| VWO        |       78 | -14.87%  | 21.51%             | -25.04% |    -0.46 | 40.43%     | ok               |
| VZ         |       84 | -19.93%  | 24.14%             | -31.67% |    -0.58 | 42.76%     | ok               |
| WFC        |       88 | -23.72%  | 49.10%             | -32.56% |    -0.43 | 48.75%     | ok               |
| WIF-USD    |       68 | -27.29%  | -90.88%            | -52.76% |     0    | 44.83%     | ok               |
| WMT        |       67 | 7.73%    | 80.18%             | -25.96% |     0.28 | 47.59%     | ok               |
| XBI        |       60 | -6.37%   | 62.89%             | -17.66% |    -0.09 | 35.44%     | ok               |
| XLB        |       69 | -15.69%  | 9.53%              | -22.10% |    -0.51 | 35.61%     | ok               |
| XLC        |       57 | 2.44%    | 37.16%             | -12.33% |     0.14 | 46.50%     | ok               |
| XLE        |       76 | -5.83%   | 39.23%             | -34.77% |    -0.06 | 48.92%     | ok               |
| XLF        |       80 | -9.13%   | 32.00%             | -23.61% |    -0.27 | 48.25%     | ok               |
| XLI        |       86 | -14.01%  | 37.35%             | -23.06% |    -0.54 | 41.43%     | ok               |
| XLK        |       46 | 29.76%   | 62.96%             | -19.09% |     0.63 | 43.93%     | ok               |
| XLM-USD    |       77 | -39.38%  | -75.66%            | -54.58% |    -0.38 | 49.81%     | ok               |
| XLP        |       61 | 15.61%   | 11.49%             | -8.04%  |     0.74 | 41.26%     | ok               |
| XLU        |       73 | -8.03%   | 16.81%             | -20.40% |    -0.31 | 40.27%     | ok               |
| XLV        |       74 | -22.04%  | 19.16%             | -22.50% |    -0.99 | 36.94%     | ok               |
| XLY        |       84 | -8.55%   | 34.41%             | -23.49% |    -0.19 | 46.42%     | ok               |
| XOM        |       59 | 8.62%    | 36.19%             | -20.29% |     0.29 | 37.44%     | ok               |
| XRP-USD    |       70 | -28.15%  | -77.92%            | -36.91% |    -0.25 | 36.78%     | ok               |
| YFI-USD    |       76 | -48.27%  | -76.89%            | -54.71% |    -0.68 | 42.15%     | ok               |
| ZEC-USD    |       56 | 38.59%   | 1517.36%           | -56.50% |     0.55 | 34.10%     | ok               |

## AAPL Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -2.09%   | 55.75%             | -21.71% |     0.07 |       74 | 49.58%     | ok               |
|          15 | -8.79%   | 55.75%             | -23.82% |    -0.06 |       85 | 56.74%     | ok               |
|          30 | -8.12%   | 55.75%             | -20.65% |    -0.07 |       63 | 44.59%     | ok               |
|          35 | -9.43%   | 55.75%             | -22.04% |    -0.11 |       63 | 43.26%     | ok               |
|          25 | -11.83%  | 55.75%             | -22.37% |    -0.15 |       73 | 46.76%     | ok               |

## AAVE-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -26.45%  | -71.45%            | -46.54% |    -0.09 |       57 | 36.02%     | ok               |
|          15 | -36.68%  | -71.45%            | -57.25% |    -0.11 |       80 | 56.70%     | ok               |
|          35 | -29.53%  | -71.45%            | -50.94% |    -0.12 |       63 | 40.23%     | ok               |
|          50 | -22.64%  | -71.45%            | -46.13% |    -0.13 |       50 | 22.61%     | ok               |
|          45 | -31.86%  | -71.45%            | -49.81% |    -0.22 |       60 | 30.27%     | ok               |

## ABBV Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -8.52%   | 52.24%             | -27.91% |    -0.14 |       52 | 36.33%     | ok               |
|          20 | -14.56%  | 52.24%             | -28.73% |    -0.25 |       58 | 51.17%     | ok               |
|          25 | -14.65%  | 52.24%             | -30.04% |    -0.26 |       61 | 49.67%     | ok               |
|          30 | -18.19%  | 52.24%             | -30.52% |    -0.36 |       64 | 48.00%     | ok               |
|          40 | -17.34%  | 52.24%             | -27.36% |    -0.37 |       66 | 41.33%     | ok               |

## ADA-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -12.47%  | -85.58%            | -46.50% |     0.16 |       64 | 64.75%     | ok               |
|          35 | -19.55%  | -85.58%            | -44.07% |    -0.03 |       64 | 42.15%     | ok               |
|          20 | -32.27%  | -85.58%            | -53.45% |    -0.09 |       83 | 58.05%     | ok               |
|          40 | -26.09%  | -85.58%            | -41.68% |    -0.16 |       60 | 36.59%     | ok               |
|          50 | -22.02%  | -85.58%            | -32.89% |    -0.19 |       50 | 22.22%     | ok               |

## ADBE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 16.42%   | -61.03%            | -29.07% |     0.37 |       59 | 56.07%     | ok               |
|          20 | 3.73%    | -61.03%            | -31.52% |     0.2  |       65 | 59.73%     | ok               |
|          30 | 2.59%    | -61.03%            | -31.20% |     0.18 |       72 | 51.91%     | ok               |
|          15 | 0.41%    | -61.03%            | -34.98% |     0.16 |       66 | 62.23%     | ok               |
|          35 | -6.75%   | -61.03%            | -34.68% |     0.02 |       75 | 44.26%     | ok               |

## AGG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -8.38%   | -4.93%             | -10.55% |    -1.31 |       66 | 35.77%     | ok               |
|          45 | -7.72%   | -4.93%             | -9.25%  |    -1.44 |       60 | 25.79%     | ok               |
|          35 | -9.11%   | -4.93%             | -10.95% |    -1.48 |       66 | 33.11%     | ok               |
|          25 | -10.95%  | -4.93%             | -13.04% |    -1.68 |       78 | 38.77%     | ok               |
|          40 | -9.51%   | -4.93%             | -10.81% |    -1.71 |       64 | 29.78%     | ok               |

## ALGO-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -20.30%  | -63.64%            | -39.65% |     0.02 |       86 | 45.98%     | ok               |
|          30 | -27.17%  | -63.64%            | -39.38% |    -0.08 |       84 | 41.00%     | ok               |
|          15 | -41.30%  | -63.64%            | -48.81% |    -0.24 |       85 | 52.68%     | ok               |
|          20 | -40.66%  | -63.64%            | -47.07% |    -0.24 |       85 | 49.04%     | ok               |
|          35 | -50.06%  | -63.64%            | -54.79% |    -0.54 |       74 | 35.25%     | ok               |

## AMAT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -30.05%  | 66.17%             | -51.90% |    -0.14 |       70 | 58.40%     | ok               |
|          30 | -29.86%  | 66.17%             | -51.11% |    -0.16 |       71 | 50.25%     | ok               |
|          35 | -31.45%  | 66.17%             | -48.31% |    -0.2  |       71 | 47.59%     | ok               |
|          20 | -37.23%  | 66.17%             | -52.97% |    -0.26 |       74 | 54.91%     | ok               |
|          25 | -39.80%  | 66.17%             | -53.97% |    -0.31 |       73 | 52.91%     | ok               |

## AMD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 48.04%   | 268.02%            | -37.12% |     0.62 |       50 | 29.78%     | ok               |
|          40 | 22.40%   | 268.02%            | -38.64% |     0.42 |       54 | 35.11%     | ok               |
|          45 | 17.58%   | 268.02%            | -41.18% |     0.37 |       58 | 32.95%     | ok               |
|          35 | 12.24%   | 268.02%            | -38.64% |     0.33 |       62 | 36.61%     | ok               |
|          30 | -4.64%   | 268.02%            | -45.67% |     0.17 |       65 | 39.27%     | ok               |

## AMGN Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -9.10%   | 41.88%             | -26.89% |    -0.08 |       70 | 56.41%     | ok               |
|          15 | -15.90%  | 41.88%             | -28.21% |    -0.23 |       65 | 61.23%     | ok               |
|          35 | -16.96%  | 41.88%             | -31.29% |    -0.3  |       73 | 47.59%     | ok               |
|          30 | -18.49%  | 41.88%             | -34.19% |    -0.34 |       71 | 50.92%     | ok               |
|          50 | -14.86%  | 41.88%             | -23.30% |    -0.35 |       58 | 30.95%     | ok               |

## AMZN Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -28.76%  | 62.74%             | -31.58% |    -0.89 |       54 | 28.12%     | ok               |
|          50 | -31.57%  | 62.74%             | -33.63% |    -1.16 |       48 | 20.97%     | ok               |
|          45 | -36.72%  | 62.74%             | -38.23% |    -1.32 |       54 | 24.46%     | ok               |
|          35 | -51.91%  | 62.74%             | -53.79% |    -1.53 |       75 | 33.11%     | ok               |
|          30 | -57.21%  | 62.74%             | -58.88% |    -1.66 |       82 | 38.94%     | ok               |

## APT-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 42.90%   | -93.65%            | -33.22% |     0.7  |       46 | 19.73%     | ok               |
|          20 | 21.25%   | -93.65%            | -56.22% |     0.46 |       86 | 57.28%     | ok               |
|          35 | 18.72%   | -93.65%            | -49.10% |     0.42 |       72 | 39.46%     | ok               |
|          30 | 10.33%   | -93.65%            | -56.73% |     0.36 |       72 | 43.87%     | ok               |
|          45 | 10.50%   | -93.65%            | -52.90% |     0.32 |       64 | 26.82%     | ok               |

## ARB-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 40.60%   | -77.91%            | -35.02% |     0.56 |       58 | 25.67%     | ok               |
|          50 | 16.61%   | -77.91%            | -35.02% |     0.38 |       46 | 18.20%     | ok               |
|          40 | 14.06%   | -77.91%            | -38.69% |     0.38 |       57 | 32.76%     | ok               |
|          35 | 3.08%    | -77.91%            | -40.64% |     0.29 |       75 | 36.97%     | ok               |
|          15 | -5.13%   | -77.91%            | -61.26% |     0.27 |       95 | 58.81%     | ok               |

## ARKK Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -17.75%  | 83.72%             | -37.76% |    -0.12 |       91 | 55.33%     | ok               |
|          20 | -23.21%  | 83.72%             | -35.46% |    -0.24 |       86 | 50.33%     | ok               |
|          30 | -30.64%  | 83.72%             | -36.17% |    -0.44 |       84 | 44.17%     | ok               |
|          35 | -35.31%  | 83.72%             | -40.94% |    -0.6  |       90 | 40.50%     | ok               |
|          25 | -38.09%  | 83.72%             | -43.03% |    -0.6  |       94 | 46.50%     | ok               |

## ATOM-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -36.31%  | -81.77%            | -55.59% |    -0.23 |       80 | 68.20%     | ok               |
|          20 | -48.77%  | -81.77%            | -60.26% |    -0.49 |       94 | 59.77%     | ok               |
|          25 | -57.51%  | -81.77%            | -58.90% |    -0.77 |       88 | 53.64%     | ok               |
|          50 | -45.22%  | -81.77%            | -46.07% |    -0.91 |       66 | 19.92%     | ok               |
|          45 | -54.40%  | -81.77%            | -55.11% |    -0.91 |       68 | 30.65%     | ok               |

## AVAX-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 32.70%   | -77.03%            | -22.06% |     0.62 |       34 | 16.48%     | ok               |
|          40 | 1.27%    | -77.03%            | -26.35% |     0.18 |       42 | 27.20%     | ok               |
|          45 | -2.15%   | -77.03%            | -28.62% |     0.12 |       38 | 22.99%     | ok               |
|          35 | -14.12%  | -77.03%            | -33.05% |    -0.02 |       54 | 33.52%     | ok               |
|          15 | -24.05%  | -77.03%            | -43.91% |    -0.06 |       75 | 53.64%     | ok               |

## AVGO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -13.31%  | 177.88%            | -46.33% |     0    |       68 | 38.27%     | ok               |
|          15 | -15.97%  | 177.88%            | -46.82% |    -0    |       79 | 49.08%     | ok               |
|          25 | -14.32%  | 177.88%            | -46.93% |    -0.01 |       72 | 41.10%     | ok               |
|          20 | -17.20%  | 177.88%            | -47.42% |    -0.04 |       77 | 44.59%     | ok               |
|          50 | -19.50%  | 177.88%            | -45.76% |    -0.12 |       58 | 26.46%     | ok               |

## BA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 52.91%   | -5.15%             | -18.09% |     0.86 |       60 | 49.92%     | ok               |
|          25 | 48.56%   | -5.15%             | -26.02% |     0.77 |       59 | 56.74%     | ok               |
|          50 | 32.61%   | -5.15%             | -13.34% |     0.75 |       48 | 35.94%     | ok               |
|          20 | 39.49%   | -5.15%             | -26.02% |     0.66 |       61 | 59.73%     | ok               |
|          40 | 32.70%   | -5.15%             | -23.87% |     0.64 |       50 | 44.93%     | ok               |

## BAC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 9.84%    | 24.77%             | -19.20% |     0.34 |       70 | 45.42%     | ok               |
|          20 | 9.18%    | 24.77%             | -16.35% |     0.3  |       88 | 56.24%     | ok               |
|          45 | 7.05%    | 24.77%             | -13.44% |     0.28 |       54 | 34.78%     | ok               |
|          15 | 4.96%    | 24.77%             | -20.55% |     0.2  |       95 | 61.90%     | ok               |
|          40 | 3.93%    | 24.77%             | -14.80% |     0.19 |       66 | 38.60%     | ok               |

## BCH-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 5.70%    | -65.03%            | -45.51% |     0.29 |       84 | 55.94%     | ok               |
|          20 | -4.63%   | -65.03%            | -45.52% |     0.19 |       78 | 52.30%     | ok               |
|          25 | -14.20%  | -65.03%            | -48.42% |     0.07 |       80 | 48.47%     | ok               |
|          35 | -18.86%  | -65.03%            | -57.75% |    -0.01 |       74 | 42.34%     | ok               |
|          30 | -23.02%  | -65.03%            | -54.04% |    -0.06 |       84 | 46.36%     | ok               |

## BITO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 33.83%   | -69.41%            | -32.05% |     0.55 |       56 | 29.67%     | ok               |
|          30 | 32.39%   | -69.41%            | -37.32% |     0.51 |       76 | 43.17%     | ok               |
|          35 | 22.17%   | -69.41%            | -40.31% |     0.41 |       70 | 39.33%     | ok               |
|          20 | 20.70%   | -69.41%            | -35.81% |     0.4  |       82 | 47.50%     | ok               |
|          50 | 16.69%   | -69.41%            | -31.98% |     0.37 |       56 | 25.67%     | ok               |

## BLK Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | -9.19%   | 33.53%             | -20.79% |    -0.19 |       88 | 39.77%     | ok               |
|          20 | -14.14%  | 33.53%             | -22.79% |    -0.29 |       84 | 49.92%     | ok               |
|          25 | -14.29%  | 33.53%             | -24.62% |    -0.31 |       77 | 47.25%     | ok               |
|          30 | -16.52%  | 33.53%             | -26.90% |    -0.4  |       81 | 44.59%     | ok               |
|          40 | -15.25%  | 33.53%             | -22.83% |    -0.42 |       80 | 34.94%     | ok               |

## BND Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -9.96%   | -4.92%             | -11.86% |    -1.47 |       74 | 42.26%     | ok               |
|          30 | -9.40%   | -4.92%             | -11.48% |    -1.47 |       74 | 36.44%     | ok               |
|          40 | -8.87%   | -4.92%             | -11.41% |    -1.51 |       66 | 31.45%     | ok               |
|          25 | -10.10%  | -4.92%             | -12.32% |    -1.55 |       78 | 39.60%     | ok               |
|          35 | -10.03%  | -4.92%             | -12.18% |    -1.62 |       74 | 34.28%     | ok               |

## BONK-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 46.51%   | -94.41%            | -25.05% |     0.72 |       40 | 17.43%     | ok               |
|          15 | -1.93%   | -94.41%            | -48.28% |     0.29 |       65 | 59.77%     | ok               |
|          45 | -2.99%   | -94.41%            | -31.45% |     0.14 |       60 | 23.56%     | ok               |
|          40 | -6.49%   | -94.41%            | -40.62% |     0.13 |       54 | 33.14%     | ok               |
|          35 | -13.85%  | -94.41%            | -44.30% |     0.05 |       54 | 38.12%     | ok               |

## BTC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 67.41%   | -59.55%            | -21.12% |     1.05 |       60 | 43.87%     | ok               |
|          40 | 49.18%   | -59.55%            | -17.26% |     0.88 |       52 | 36.97%     | ok               |
|          45 | 26.61%   | -59.55%            | -18.66% |     0.6  |       42 | 31.23%     | ok               |
|          30 | 29.50%   | -59.55%            | -22.34% |     0.57 |       74 | 50.00%     | ok               |
|          15 | 13.92%   | -59.55%            | -29.40% |     0.35 |       87 | 68.58%     | ok               |

## C Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -13.51%  | 89.72%             | -18.97% |    -0.33 |       68 | 30.45%     | ok               |
|          45 | -22.70%  | 89.72%             | -26.45% |    -0.58 |       78 | 35.94%     | ok               |
|          40 | -25.34%  | 89.72%             | -30.92% |    -0.61 |       72 | 38.94%     | ok               |
|          25 | -31.17%  | 89.72%             | -35.36% |    -0.63 |       69 | 49.92%     | ok               |
|          30 | -32.20%  | 89.72%             | -35.50% |    -0.67 |       79 | 47.25%     | ok               |

## CAT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 49.17%   | 82.75%             | -20.15% |     0.73 |       64 | 52.91%     | ok               |
|          15 | 50.48%   | 82.75%             | -18.13% |     0.73 |       66 | 61.06%     | ok               |
|          45 | 41.11%   | 82.75%             | -18.20% |     0.68 |       48 | 38.94%     | ok               |
|          30 | 41.37%   | 82.75%             | -20.33% |     0.66 |       68 | 50.58%     | ok               |
|          35 | 38.70%   | 82.75%             | -20.23% |     0.64 |       64 | 44.09%     | ok               |

## CL Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 13.49%   | -6.81%             | -10.72% |     0.51 |       38 | 24.46%     | ok               |
|          45 | 9.23%    | -6.81%             | -10.96% |     0.36 |       40 | 27.62%     | ok               |
|          30 | 6.47%    | -6.81%             | -14.32% |     0.26 |       58 | 38.94%     | ok               |
|          40 | 3.30%    | -6.81%             | -15.09% |     0.17 |       46 | 30.62%     | ok               |
|          35 | 2.38%    | -6.81%             | -15.39% |     0.14 |       58 | 35.27%     | ok               |

## CMCSA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -39.95%  | -27.53%            | -43.53% |    -0.84 |       92 | 61.90%     | ok               |
|          50 | -25.20%  | -27.53%            | -28.74% |    -0.87 |       54 | 18.14%     | ok               |
|          30 | -39.38%  | -27.53%            | -45.88% |    -0.96 |       86 | 46.76%     | ok               |
|          35 | -37.90%  | -27.53%            | -46.34% |    -0.98 |       97 | 41.26%     | ok               |
|          45 | -30.02%  | -27.53%            | -35.43% |    -0.98 |       68 | 22.80%     | ok               |

## COMP-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -25.28%  | -81.56%            | -52.17% |    -0.04 |       97 | 47.13%     | ok               |
|          50 | -24.35%  | -81.56%            | -44.44% |    -0.2  |       46 | 20.69%     | ok               |
|          25 | -45.32%  | -81.56%            | -62.17% |    -0.32 |      104 | 55.94%     | ok               |
|          20 | -48.13%  | -81.56%            | -63.38% |    -0.35 |      108 | 62.26%     | ok               |
|          15 | -54.39%  | -81.56%            | -69.21% |    -0.43 |      108 | 67.05%     | ok               |

## COP Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -13.93%  | 27.99%             | -38.04% |    -0.16 |       68 | 44.26%     | ok               |
|          35 | -14.57%  | 27.99%             | -40.43% |    -0.18 |       67 | 41.10%     | ok               |
|          50 | -12.94%  | 27.99%             | -36.71% |    -0.19 |       46 | 29.78%     | ok               |
|          45 | -19.24%  | 27.99%             | -41.69% |    -0.32 |       58 | 33.61%     | ok               |
|          25 | -26.11%  | 27.99%             | -43.99% |    -0.41 |       79 | 47.75%     | ok               |

## COST Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 22.16%   | 27.31%             | -24.32% |     0.65 |       57 | 48.42%     | ok               |
|          25 | 16.81%   | 27.31%             | -24.93% |     0.53 |       56 | 45.76%     | ok               |
|          35 | 6.10%    | 27.31%             | -30.16% |     0.26 |       58 | 39.93%     | ok               |
|          30 | 5.42%    | 27.31%             | -31.32% |     0.23 |       57 | 42.60%     | ok               |
|          15 | 5.61%    | 27.31%             | -27.30% |     0.23 |       62 | 52.08%     | ok               |

## CRM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 7.85%    | -36.96%            | -47.54% |     0.25 |       84 | 60.23%     | ok               |
|          25 | 2.69%    | -36.96%            | -38.49% |     0.18 |       64 | 51.41%     | ok               |
|          30 | 1.52%    | -36.96%            | -34.87% |     0.16 |       65 | 49.42%     | ok               |
|          20 | 0.17%    | -36.96%            | -45.74% |     0.15 |       66 | 53.74%     | ok               |
|          35 | 1.08%    | -36.96%            | -25.04% |     0.15 |       66 | 43.93%     | ok               |

## CRV-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 57.85%   | -86.19%            | -43.70% |     0.69 |       70 | 36.97%     | ok               |
|          35 | 35.97%   | -86.19%            | -42.80% |     0.55 |       64 | 31.80%     | ok               |
|          40 | 32.01%   | -86.19%            | -42.09% |     0.52 |       54 | 28.54%     | ok               |
|          25 | 26.68%   | -86.19%            | -55.46% |     0.47 |       73 | 41.76%     | ok               |
|          20 | 23.16%   | -86.19%            | -57.57% |     0.45 |       73 | 45.02%     | ok               |

## CSCO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 29.79%   | 180.95%            | -25.12% |     0.61 |       62 | 41.26%     | ok               |
|          45 | 24.32%   | 180.95%            | -26.10% |     0.51 |       60 | 43.76%     | ok               |
|          20 | 13.18%   | 180.95%            | -32.07% |     0.33 |       73 | 56.41%     | ok               |
|          40 | 12.21%   | 180.95%            | -31.91% |     0.32 |       63 | 46.92%     | ok               |
|          25 | 11.55%   | 180.95%            | -33.10% |     0.31 |       65 | 54.24%     | ok               |

## CVX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -10.45%  | 40.36%             | -29.71% |    -0.26 |       58 | 31.61%     | ok               |
|          45 | -12.01%  | 40.36%             | -27.82% |    -0.26 |       67 | 36.27%     | ok               |
|          40 | -13.15%  | 40.36%             | -25.79% |    -0.29 |       77 | 39.93%     | ok               |
|          35 | -16.15%  | 40.36%             | -27.83% |    -0.36 |       73 | 41.93%     | ok               |
|          30 | -17.18%  | 40.36%             | -26.75% |    -0.38 |       75 | 44.76%     | ok               |

## DASH-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 100.72%  | 16.57%             | -43.46% |     0.82 |       42 | 16.67%     | ok               |
|          40 | 56.96%   | 16.57%             | -42.64% |     0.62 |       54 | 25.48%     | ok               |
|          45 | 37.58%   | 16.57%             | -46.93% |     0.52 |       48 | 19.92%     | ok               |
|          25 | -13.02%  | 16.57%             | -64.14% |     0.31 |       71 | 33.14%     | ok               |
|          30 | -20.95%  | 16.57%             | -64.43% |     0.24 |       63 | 30.65%     | ok               |

## DBC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -1.60%   | 29.86%             | -26.01% |     0.02 |       83 | 44.43%     | ok               |
|          25 | -6.42%   | 29.86%             | -24.84% |    -0.14 |       70 | 39.10%     | ok               |
|          20 | -6.59%   | 29.86%             | -25.69% |    -0.14 |       75 | 41.43%     | ok               |
|          30 | -8.63%   | 29.86%             | -24.10% |    -0.22 |       68 | 36.77%     | ok               |
|          50 | -7.56%   | 29.86%             | -18.84% |    -0.23 |       50 | 25.96%     | ok               |

## DE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -9.06%   | 80.38%             | -24.09% |    -0.09 |       74 | 46.09%     | ok               |
|          45 | -8.81%   | 80.38%             | -20.35% |    -0.13 |       62 | 33.94%     | ok               |
|          30 | -11.26%  | 80.38%             | -24.72% |    -0.14 |       76 | 43.59%     | ok               |
|          20 | -12.81%  | 80.38%             | -27.73% |    -0.17 |       68 | 48.92%     | ok               |
|          50 | -11.43%  | 80.38%             | -20.69% |    -0.22 |       68 | 30.12%     | ok               |

## DIA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -12.00%  | 25.95%             | -15.65% |    -0.63 |       72 | 42.26%     | ok               |
|          35 | -12.44%  | 25.95%             | -19.42% |    -0.7  |       72 | 37.44%     | ok               |
|          30 | -13.36%  | 25.95%             | -18.21% |    -0.73 |       76 | 40.93%     | ok               |
|          20 | -14.65%  | 25.95%             | -17.51% |    -0.76 |       76 | 44.93%     | ok               |
|          40 | -15.61%  | 25.95%             | -20.85% |    -0.94 |       76 | 34.11%     | ok               |

## DIS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 61.54%   | 50.65%             | -10.17% |     1.5  |       50 | 32.45%     | ok               |
|          40 | 35.95%   | 50.65%             | -18.75% |     0.79 |       59 | 40.10%     | ok               |
|          45 | 27.22%   | 50.65%             | -16.54% |     0.67 |       51 | 35.77%     | ok               |
|          35 | 17.84%   | 50.65%             | -25.70% |     0.45 |       71 | 45.92%     | ok               |
|          15 | 11.49%   | 50.65%             | -32.73% |     0.32 |       79 | 58.07%     | ok               |

## DOGE-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -39.05%  | -81.53%            | -58.68% |    -0.23 |       84 | 60.73%     | ok               |
|          20 | -36.91%  | -81.53%            | -58.39% |    -0.23 |       79 | 54.60%     | ok               |
|          50 | -30.86%  | -81.53%            | -50.49% |    -0.34 |       58 | 18.77%     | ok               |
|          25 | -45.61%  | -81.53%            | -58.93% |    -0.44 |       74 | 50.38%     | ok               |
|          30 | -48.90%  | -81.53%            | -59.96% |    -0.56 |       68 | 44.64%     | ok               |

## DOT-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -62.07%  | -87.60%            | -75.96% |    -0.51 |       78 | 57.47%     | ok               |
|          30 | -58.43%  | -87.60%            | -62.87% |    -0.64 |       80 | 41.38%     | ok               |
|          20 | -62.80%  | -87.60%            | -67.17% |    -0.66 |       91 | 52.49%     | ok               |
|          40 | -49.14%  | -87.60%            | -53.38% |    -0.68 |       60 | 29.69%     | ok               |
|          50 | -43.37%  | -87.60%            | -53.14% |    -0.68 |       54 | 18.20%     | ok               |

## DXY-INDEX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 1.88%    | -0.07%             | -5.13%  |     0.32 |       40 | 35.85%     | ok               |
|          40 | 0.29%    | -0.07%             | -6.15%  |     0.06 |       64 | 51.19%     | ok               |
|          45 | -0.52%   | -0.07%             | -6.67%  |    -0.06 |       62 | 42.55%     | ok               |
|          30 | -2.10%   | -0.07%             | -9.65%  |    -0.23 |       76 | 61.56%     | ok               |
|          15 | -3.05%   | -0.07%             | -11.87% |    -0.27 |       89 | 76.03%     | ok               |

## EEM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 1.99%    | 36.88%             | -24.10% |     0.13 |       64 | 45.09%     | ok               |
|          15 | -2.33%   | 36.88%             | -25.44% |     0.02 |       68 | 48.59%     | ok               |
|          25 | -3.23%   | 36.88%             | -23.73% |    -0.01 |       66 | 43.26%     | ok               |
|          30 | -5.29%   | 36.88%             | -22.68% |    -0.07 |       68 | 41.76%     | ok               |
|          35 | -9.38%   | 36.88%             | -24.01% |    -0.19 |       74 | 39.43%     | ok               |

## EFA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -2.36%   | 29.55%             | -10.10% |    -0.03 |       59 | 49.08%     | ok               |
|          20 | -9.53%   | 29.55%             | -13.26% |    -0.35 |       69 | 46.09%     | ok               |
|          25 | -10.64%  | 29.55%             | -12.91% |    -0.42 |       68 | 42.10%     | ok               |
|          30 | -12.62%  | 29.55%             | -14.84% |    -0.53 |       66 | 38.60%     | ok               |
|          40 | -11.85%  | 29.55%             | -15.52% |    -0.54 |       60 | 33.78%     | ok               |

## EOG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | -14.41%  | 19.08%             | -34.41% |    -0.27 |       46 | 28.95%     | ok               |
|          40 | -17.16%  | 19.08%             | -36.18% |    -0.34 |       60 | 32.61%     | ok               |
|          35 | -21.84%  | 19.08%             | -38.79% |    -0.45 |       71 | 36.77%     | ok               |
|          50 | -20.62%  | 19.08%             | -35.63% |    -0.47 |       46 | 26.79%     | ok               |
|          30 | -32.84%  | 19.08%             | -46.75% |    -0.73 |       76 | 41.10%     | ok               |

## ETC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | -15.46%  | -79.36%            | -42.78% |    -0.08 |       52 | 33.72%     | ok               |
|          30 | -20.06%  | -79.36%            | -45.68% |    -0.14 |       60 | 37.16%     | ok               |
|          40 | -25.79%  | -79.36%            | -40.64% |    -0.33 |       54 | 27.39%     | ok               |
|          50 | -22.87%  | -79.36%            | -30.03% |    -0.35 |       32 | 18.01%     | ok               |
|          45 | -26.93%  | -79.36%            | -34.09% |    -0.4  |       38 | 21.65%     | ok               |

## ETH-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 51.77%   | -59.11%            | -30.11% |     0.71 |       65 | 47.51%     | ok               |
|          30 | 25.12%   | -59.11%            | -32.89% |     0.47 |       67 | 55.36%     | ok               |
|          40 | 21.43%   | -59.11%            | -33.11% |     0.44 |       64 | 39.27%     | ok               |
|          50 | 10.38%   | -59.11%            | -31.12% |     0.31 |       68 | 28.16%     | ok               |
|          25 | 7.40%    | -59.11%            | -40.90% |     0.29 |       67 | 59.96%     | ok               |

## EWJ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -17.95%  | 38.96%             | -26.32% |    -0.51 |       60 | 40.43%     | ok               |
|          15 | -22.41%  | 38.96%             | -27.64% |    -0.64 |       72 | 43.76%     | ok               |
|          25 | -22.79%  | 38.96%             | -26.17% |    -0.71 |       64 | 39.10%     | ok               |
|          30 | -23.11%  | 38.96%             | -25.69% |    -0.77 |       66 | 37.27%     | ok               |
|          35 | -26.98%  | 38.96%             | -28.66% |    -0.95 |       70 | 35.11%     | ok               |

## FCX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 14.99%   | 22.78%             | -29.52% |     0.35 |       52 | 35.61%     | ok               |
|          50 | 5.62%    | 22.78%             | -26.57% |     0.23 |       58 | 31.95%     | ok               |
|          40 | -1.34%   | 22.78%             | -40.26% |     0.14 |       62 | 39.60%     | ok               |
|          30 | -19.60%  | 22.78%             | -46.21% |    -0.11 |       67 | 47.75%     | ok               |
|          35 | -24.23%  | 22.78%             | -49.52% |    -0.2  |       71 | 45.09%     | ok               |

## FET-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 36.33%   | -90.41%            | -59.58% |     0.55 |       73 | 62.26%     | ok               |
|          20 | -36.55%  | -90.41%            | -66.17% |    -0.05 |       90 | 57.09%     | ok               |
|          25 | -38.97%  | -90.41%            | -65.31% |    -0.11 |       85 | 51.34%     | ok               |
|          30 | -51.10%  | -90.41%            | -66.52% |    -0.34 |       83 | 46.36%     | ok               |
|          45 | -50.25%  | -90.41%            | -51.74% |    -0.65 |       56 | 22.99%     | ok               |

## FIL-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 2.03%    | -84.84%            | -58.54% |     0.25 |       63 | 39.46%     | ok               |
|          25 | -22.64%  | -84.84%            | -70.65% |     0.02 |       76 | 44.06%     | ok               |
|          40 | -16.97%  | -84.84%            | -57.60% |    -0    |       50 | 29.89%     | ok               |
|          15 | -31.37%  | -84.84%            | -72.01% |    -0.05 |       91 | 54.41%     | ok               |
|          35 | -21.82%  | -84.84%            | -62.59% |    -0.05 |       62 | 33.52%     | ok               |

## FXI Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 1.96%    | 25.08%             | -21.68% |     0.14 |       51 | 39.10%     | ok               |
|          25 | -1.10%   | 25.08%             | -22.57% |     0.06 |       52 | 35.61%     | ok               |
|          20 | -1.25%   | 25.08%             | -24.53% |     0.06 |       48 | 37.10%     | ok               |
|          30 | -2.30%   | 25.08%             | -23.91% |     0.03 |       50 | 34.11%     | ok               |
|          35 | -7.93%   | 25.08%             | -27.53% |    -0.12 |       52 | 30.95%     | ok               |

## GDX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -0.19%   | 111.57%            | -34.29% |     0.14 |       64 | 43.09%     | ok               |
|          40 | 0.45%    | 111.57%            | -34.42% |     0.14 |       62 | 37.44%     | ok               |
|          35 | -5.36%   | 111.57%            | -38.67% |     0.05 |       70 | 40.10%     | ok               |
|          20 | -9.04%   | 111.57%            | -37.00% |     0.03 |       86 | 49.75%     | ok               |
|          45 | -12.77%  | 111.57%            | -37.53% |    -0.1  |       58 | 35.27%     | ok               |

## GDXJ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -20.43%  | 115.58%            | -38.72% |    -0.1  |       74 | 50.92%     | ok               |
|          30 | -24.08%  | 115.58%            | -37.37% |    -0.21 |       68 | 43.09%     | ok               |
|          35 | -26.39%  | 115.58%            | -39.40% |    -0.26 |       70 | 40.77%     | ok               |
|          25 | -30.04%  | 115.58%            | -42.08% |    -0.29 |       73 | 46.42%     | ok               |
|          40 | -29.20%  | 115.58%            | -47.30% |    -0.35 |       64 | 38.27%     | ok               |

## GE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 7.10%    | 122.15%            | -21.25% |     0.25 |       60 | 33.78%     | ok               |
|          45 | -6.21%   | 122.15%            | -21.88% |    -0.03 |       74 | 36.94%     | ok               |
|          20 | -16.66%  | 122.15%            | -31.72% |    -0.2  |       80 | 54.41%     | ok               |
|          25 | -17.18%  | 122.15%            | -33.61% |    -0.22 |       83 | 51.91%     | ok               |
|          30 | -18.15%  | 122.15%            | -33.43% |    -0.24 |       89 | 49.92%     | ok               |

## GLD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 11.18%   | 47.03%             | -18.29% |     0.34 |       54 | 47.25%     | ok               |
|          20 | 9.27%    | 47.03%             | -20.12% |     0.3  |       59 | 48.92%     | ok               |
|          30 | 8.18%    | 47.03%             | -19.12% |     0.28 |       52 | 45.59%     | ok               |
|          35 | 5.55%    | 47.03%             | -20.46% |     0.22 |       52 | 42.93%     | ok               |
|          50 | 1.00%    | 47.03%             | -24.42% |     0.11 |       62 | 37.10%     | ok               |

## GOOGL Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 74.17%   | 73.66%             | -14.60% |     1.1  |       57 | 51.25%     | ok               |
|          35 | 69.15%   | 73.66%             | -17.38% |     1.09 |       59 | 44.93%     | ok               |
|          45 | 60.48%   | 73.66%             | -11.66% |     1.07 |       50 | 37.27%     | ok               |
|          30 | 66.56%   | 73.66%             | -15.14% |     1.04 |       55 | 48.75%     | ok               |
|          20 | 68.72%   | 73.66%             | -14.90% |     1.03 |       66 | 53.24%     | ok               |

## GRT-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 88.27%   | -87.40%            | -35.73% |     0.84 |       70 | 61.30%     | ok               |
|          35 | 75.56%   | -87.40%            | -28.36% |     0.83 |       62 | 38.89%     | ok               |
|          30 | 64.17%   | -87.40%            | -34.04% |     0.74 |       71 | 44.64%     | ok               |
|          25 | 61.39%   | -87.40%            | -35.82% |     0.7  |       78 | 50.00%     | ok               |
|          45 | 52.18%   | -87.40%            | -35.10% |     0.7  |       48 | 25.48%     | ok               |

## GS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 34.51%   | 73.30%             | -19.08% |     0.68 |       68 | 55.41%     | ok               |
|          20 | 29.91%   | 73.30%             | -13.82% |     0.65 |       66 | 51.91%     | ok               |
|          35 | 19.25%   | 73.30%             | -14.82% |     0.49 |       66 | 44.43%     | ok               |
|          25 | 20.21%   | 73.30%             | -15.85% |     0.49 |       66 | 49.92%     | ok               |
|          30 | 17.59%   | 73.30%             | -13.05% |     0.45 |       68 | 47.42%     | ok               |

## HBAR-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -30.09%  | -55.53%            | -58.64% |    -0.27 |       60 | 57.49%     | ok               |
|          45 | -26.35%  | -55.53%            | -49.09% |    -0.36 |       30 | 25.75%     | ok               |
|          40 | -27.95%  | -55.53%            | -51.16% |    -0.39 |       34 | 30.84%     | ok               |
|          20 | -37.81%  | -55.53%            | -63.19% |    -0.45 |       65 | 52.40%     | ok               |
|          35 | -31.95%  | -55.53%            | -56.01% |    -0.47 |       32 | 35.33%     | ok               |

## HD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 10.34%   | -6.76%             | -13.34% |     0.37 |       46 | 29.12%     | ok               |
|          40 | 10.31%   | -6.76%             | -14.18% |     0.35 |       72 | 34.28%     | ok               |
|          30 | 11.26%   | -6.76%             | -17.15% |     0.35 |       65 | 44.26%     | ok               |
|          25 | 10.34%   | -6.76%             | -17.56% |     0.32 |       69 | 46.09%     | ok               |
|          35 | 8.59%    | -6.76%             | -17.48% |     0.3  |       70 | 39.60%     | ok               |

## HON Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -9.72%   | 15.14%             | -20.43% |    -0.24 |       60 | 29.28%     | ok               |
|          45 | -13.71%  | 15.14%             | -22.88% |    -0.34 |       62 | 34.61%     | ok               |
|          35 | -26.63%  | 15.14%             | -31.30% |    -0.71 |       85 | 46.42%     | ok               |
|          30 | -28.23%  | 15.14%             | -33.51% |    -0.72 |       85 | 51.41%     | ok               |
|          40 | -26.42%  | 15.14%             | -31.84% |    -0.73 |       72 | 38.94%     | ok               |

## HYG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -5.30%   | -1.93%             | -8.34%  |    -0.62 |       70 | 32.95%     | ok               |
|          25 | -6.28%   | -1.93%             | -10.71% |    -0.68 |       85 | 41.93%     | ok               |
|          20 | -7.04%   | -1.93%             | -11.24% |    -0.76 |       90 | 44.26%     | ok               |
|          45 | -6.71%   | -1.93%             | -9.17%  |    -0.82 |       70 | 29.45%     | ok               |
|          30 | -7.29%   | -1.93%             | -10.45% |    -0.83 |       87 | 38.44%     | ok               |

## IBIT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 141.06%  | -30.04%            | -19.20% |     1.34 |       48 | 45.84%     | ok               |
|          45 | 96.99%   | -30.04%            | -17.37% |     1.22 |       40 | 28.10%     | ok               |
|          50 | 88.11%   | -30.04%            | -17.37% |     1.19 |       34 | 25.32%     | ok               |
|          30 | 103.88%  | -30.04%            | -18.95% |     1.17 |       46 | 38.45%     | ok               |
|          40 | 89.84%   | -30.04%            | -22.57% |     1.13 |       42 | 31.98%     | ok               |

## IBM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -18.08%  | 48.10%             | -51.25% |    -0.1  |       91 | 62.23%     | ok               |
|          35 | -20.50%  | 48.10%             | -47.14% |    -0.19 |       73 | 46.42%     | ok               |
|          30 | -24.46%  | 48.10%             | -51.45% |    -0.26 |       77 | 50.08%     | ok               |
|          20 | -30.25%  | 48.10%             | -55.94% |    -0.34 |       79 | 55.07%     | ok               |
|          50 | -28.52%  | 48.10%             | -45.97% |    -0.39 |       48 | 33.94%     | ok               |

## ICP-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 4.27%    | -76.61%            | -46.14% |     0.31 |       70 | 39.85%     | ok               |
|          35 | -7.34%   | -76.61%            | -53.90% |     0.15 |       62 | 34.67%     | ok               |
|          40 | -13.11%  | -76.61%            | -51.09% |     0.07 |       58 | 31.03%     | ok               |
|          20 | -35.05%  | -76.61%            | -69.26% |    -0.02 |       83 | 48.47%     | ok               |
|          15 | -39.32%  | -76.61%            | -65.60% |    -0.05 |       81 | 52.30%     | ok               |

## IEF Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -7.05%   | -7.09%             | -9.87%  |    -0.81 |       76 | 43.09%     | ok               |
|          15 | -8.27%   | -7.09%             | -10.47% |    -0.94 |       76 | 44.93%     | ok               |
|          40 | -8.43%   | -7.09%             | -10.33% |    -1.19 |       64 | 28.45%     | ok               |
|          45 | -8.37%   | -7.09%             | -10.04% |    -1.23 |       62 | 25.29%     | ok               |
|          35 | -9.65%   | -7.09%             | -11.24% |    -1.31 |       74 | 32.28%     | ok               |

## IEMG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -1.14%   | 32.12%             | -24.39% |     0.05 |       63 | 44.00%     | ok               |
|          20 | -2.24%   | 32.12%             | -25.30% |     0.02 |       59 | 45.67%     | ok               |
|          30 | -4.13%   | 32.12%             | -25.12% |    -0.04 |       64 | 41.83%     | ok               |
|          35 | -5.19%   | 32.12%             | -23.57% |    -0.08 |       69 | 40.00%     | ok               |
|          15 | -9.44%   | 32.12%             | -27.31% |    -0.17 |       66 | 49.33%     | ok               |

## INJ-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 24.10%   | -66.89%            | -35.85% |     0.45 |       44 | 33.14%     | ok               |
|          35 | 16.82%   | -66.89%            | -46.78% |     0.39 |       54 | 36.21%     | ok               |
|          45 | 6.87%    | -66.89%            | -39.60% |     0.29 |       52 | 27.59%     | ok               |
|          30 | -13.43%  | -66.89%            | -62.99% |     0.12 |       55 | 39.08%     | ok               |
|          25 | -19.73%  | -66.89%            | -60.51% |     0.06 |       61 | 42.53%     | ok               |

## INTC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 56.32%   | 170.02%            | -49.32% |     0.64 |       60 | 35.27%     | ok               |
|          50 | 51.46%   | 170.02%            | -48.35% |     0.62 |       64 | 31.45%     | ok               |
|          20 | 16.11%   | 170.02%            | -52.47% |     0.38 |       82 | 55.91%     | ok               |
|          25 | 15.98%   | 170.02%            | -56.41% |     0.38 |       81 | 51.75%     | ok               |
|          30 | 15.20%   | 170.02%            | -60.60% |     0.37 |       72 | 49.08%     | ok               |

## INTU Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 8.58%    | -55.28%            | -29.51% |     0.27 |       67 | 27.12%     | ok               |
|          45 | 3.73%    | -55.28%            | -31.90% |     0.18 |       63 | 31.28%     | ok               |
|          35 | 3.27%    | -55.28%            | -38.00% |     0.18 |       67 | 40.77%     | ok               |
|          15 | -1.54%   | -55.28%            | -34.99% |     0.12 |       81 | 56.41%     | ok               |
|          25 | -2.08%   | -55.28%            | -31.20% |     0.11 |       69 | 50.25%     | ok               |

## ITA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 1.91%    | 64.68%             | -26.15% |     0.13 |       73 | 58.07%     | ok               |
|          50 | 1.47%    | 64.68%             | -20.49% |     0.11 |       68 | 33.61%     | ok               |
|          30 | 1.24%    | 64.68%             | -23.00% |     0.11 |       72 | 45.92%     | ok               |
|          20 | -4.29%   | 64.68%             | -26.56% |    -0.04 |       72 | 52.41%     | ok               |
|          40 | -3.37%   | 64.68%             | -19.91% |    -0.04 |       70 | 38.60%     | ok               |

## IWM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd    |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:-------|---------:|---------:|:-----------|:-----------------|
|          25 | 22.96%   | 27.69%             | -8.02% |     0.85 |       56 | 35.61%     | ok               |
|          20 | 17.86%   | 27.69%             | -9.67% |     0.67 |       68 | 36.94%     | ok               |
|          30 | 16.88%   | 27.69%             | -8.62% |     0.67 |       58 | 33.44%     | ok               |
|          35 | 14.39%   | 27.69%             | -8.62% |     0.6  |       52 | 30.78%     | ok               |
|          15 | 16.35%   | 27.69%             | -7.31% |     0.6  |       86 | 42.76%     | ok               |

## JNJ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 10.81%   | 56.07%             | -10.97% |     0.47 |       38 | 33.78%     | ok               |
|          15 | 7.90%    | 56.07%             | -18.02% |     0.32 |       64 | 54.24%     | ok               |
|          30 | 1.98%    | 56.07%             | -17.51% |     0.13 |       68 | 46.92%     | ok               |
|          40 | 1.73%    | 56.07%             | -14.77% |     0.12 |       56 | 41.60%     | ok               |
|          20 | 1.41%    | 56.07%             | -17.61% |     0.11 |       70 | 50.58%     | ok               |

## JPM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -5.13%   | 55.16%             | -18.48% |    -0.14 |       50 | 30.12%     | ok               |
|          45 | -14.32%  | 55.16%             | -23.78% |    -0.44 |       54 | 33.11%     | ok               |
|          20 | -22.33%  | 55.16%             | -35.58% |    -0.5  |       88 | 49.58%     | ok               |
|          40 | -21.83%  | 55.16%             | -28.47% |    -0.67 |       68 | 36.77%     | ok               |
|          30 | -24.89%  | 55.16%             | -32.10% |    -0.72 |       79 | 44.93%     | ok               |

## KO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 17.71%   | 34.99%             | -8.64%  |     0.64 |       56 | 39.27%     | ok               |
|          40 | 14.61%   | 34.99%             | -9.28%  |     0.57 |       58 | 34.61%     | ok               |
|          35 | 13.71%   | 34.99%             | -8.73%  |     0.52 |       60 | 37.77%     | ok               |
|          25 | 11.98%   | 34.99%             | -10.61% |     0.46 |       62 | 41.93%     | ok               |
|          50 | 2.48%    | 34.99%             | -16.13% |     0.15 |       44 | 29.12%     | ok               |

## LDO-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 173.15%  | -82.41%            | -43.72% |     1.09 |       78 | 63.22%     | ok               |
|          20 | 103.92%  | -82.41%            | -45.80% |     0.87 |       77 | 57.85%     | ok               |
|          25 | 83.30%   | -82.41%            | -49.75% |     0.79 |       78 | 54.79%     | ok               |
|          30 | 38.39%   | -82.41%            | -51.52% |     0.55 |       72 | 49.43%     | ok               |
|          50 | 22.78%   | -82.41%            | -39.71% |     0.45 |       54 | 19.73%     | ok               |

## LIN Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -4.53%   | 11.17%             | -23.00% |    -0.08 |       66 | 47.59%     | ok               |
|          25 | -4.46%   | 11.17%             | -22.01% |    -0.09 |       73 | 44.59%     | ok               |
|          45 | -5.29%   | 11.17%             | -17.04% |    -0.16 |       48 | 24.63%     | ok               |
|          30 | -6.84%   | 11.17%             | -20.61% |    -0.17 |       72 | 41.43%     | ok               |
|          15 | -9.07%   | 11.17%             | -23.68% |    -0.23 |       74 | 50.75%     | ok               |

## LINK-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 2.82%    | -60.24%            | -37.64% |     0.24 |       64 | 38.70%     | ok               |
|          45 | 3.74%    | -60.24%            | -35.24% |     0.24 |       54 | 30.65%     | ok               |
|          40 | 2.76%    | -60.24%            | -36.88% |     0.23 |       54 | 33.72%     | ok               |
|          30 | -2.90%   | -60.24%            | -35.01% |     0.18 |       72 | 43.10%     | ok               |
|          50 | -1.01%   | -60.24%            | -31.29% |     0.17 |       50 | 24.71%     | ok               |

## LLY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -4.39%   | 65.23%             | -39.36% |     0.03 |       52 | 33.61%     | ok               |
|          15 | -13.34%  | 65.23%             | -48.12% |    -0.07 |       66 | 58.24%     | ok               |
|          45 | -17.96%  | 65.23%             | -44.03% |    -0.24 |       62 | 37.77%     | ok               |
|          20 | -27.00%  | 65.23%             | -51.14% |    -0.35 |       75 | 53.58%     | ok               |
|          40 | -27.42%  | 65.23%             | -46.22% |    -0.42 |       72 | 41.10%     | ok               |

## LRCX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | -5.56%   | 137.59%            | -52.30% |     0.15 |       76 | 44.59%     | ok               |
|          20 | -8.68%   | 137.59%            | -56.46% |     0.14 |       79 | 49.75%     | ok               |
|          30 | -11.75%  | 137.59%            | -55.30% |     0.09 |       79 | 45.26%     | ok               |
|          15 | -16.23%  | 137.59%            | -56.69% |     0.07 |       80 | 53.08%     | ok               |
|          25 | -20.56%  | 137.59%            | -57.36% |     0.01 |       79 | 47.75%     | ok               |

## LTC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 16.80%   | -63.52%            | -31.79% |     0.39 |       65 | 49.43%     | ok               |
|          25 | 15.24%   | -63.52%            | -34.74% |     0.37 |       65 | 52.11%     | ok               |
|          45 | 8.52%    | -63.52%            | -36.44% |     0.29 |       54 | 32.76%     | ok               |
|          35 | 7.15%    | -63.52%            | -36.79% |     0.28 |       64 | 43.30%     | ok               |
|          15 | 3.05%    | -63.52%            | -46.92% |     0.25 |       79 | 62.26%     | ok               |

## MCD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 6.29%    | 2.95%              | -21.77% |     0.27 |       75 | 42.10%     | ok               |
|          50 | 4.68%    | 2.95%              | -10.05% |     0.25 |       52 | 25.79%     | ok               |
|          35 | 4.84%    | 2.95%              | -17.53% |     0.23 |       69 | 38.60%     | ok               |
|          25 | 2.19%    | 2.95%              | -23.51% |     0.13 |       75 | 45.09%     | ok               |
|          20 | -1.19%   | 2.95%              | -24.55% |     0.03 |       78 | 48.42%     | ok               |

## META Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -12.43%  | 49.97%             | -38.63% |    -0.13 |       64 | 33.50%     | ok               |
|          45 | -14.65%  | 49.97%             | -37.10% |    -0.17 |       64 | 38.00%     | ok               |
|          40 | -17.94%  | 49.97%             | -40.49% |    -0.22 |       68 | 41.50%     | ok               |
|          35 | -26.65%  | 49.97%             | -40.80% |    -0.38 |       81 | 47.17%     | ok               |
|          30 | -30.36%  | 49.97%             | -44.69% |    -0.44 |       76 | 49.33%     | ok               |

## MPC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 28.16%   | 121.53%            | -17.88% |     0.57 |       52 | 41.26%     | ok               |
|          40 | 26.04%   | 121.53%            | -18.41% |     0.52 |       62 | 47.92%     | ok               |
|          45 | 23.83%   | 121.53%            | -16.49% |     0.5  |       58 | 45.26%     | ok               |
|          35 | 25.16%   | 121.53%            | -28.36% |     0.5  |       68 | 50.58%     | ok               |
|          30 | 20.03%   | 121.53%            | -31.13% |     0.43 |       68 | 53.08%     | ok               |

## MRK Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -2.34%   | 19.69%             | -24.62% |     0.06 |       75 | 50.92%     | ok               |
|          25 | -5.74%   | 19.69%             | -31.07% |    -0.03 |       69 | 44.59%     | ok               |
|          50 | -6.85%   | 19.69%             | -21.97% |    -0.11 |       56 | 29.45%     | ok               |
|          20 | -10.36%  | 19.69%             | -29.34% |    -0.13 |       74 | 47.92%     | ok               |
|          45 | -9.10%   | 19.69%             | -25.38% |    -0.15 |       56 | 32.28%     | ok               |

## MS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 7.35%    | 74.98%             | -22.02% |     0.25 |       72 | 56.57%     | ok               |
|          40 | 3.37%    | 74.98%             | -21.03% |     0.17 |       62 | 38.60%     | ok               |
|          20 | -1.13%   | 74.98%             | -25.68% |     0.07 |       71 | 52.58%     | ok               |
|          30 | -3.68%   | 74.98%             | -27.79% |     0    |       73 | 47.59%     | ok               |
|          25 | -5.24%   | 74.98%             | -28.36% |    -0.03 |       69 | 49.92%     | ok               |

## MSFT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | -18.94%  | 12.66%             | -22.53% |    -0.47 |       72 | 35.27%     | ok               |
|          50 | -20.74%  | 12.66%             | -25.42% |    -0.56 |       60 | 29.95%     | ok               |
|          30 | -28.30%  | 12.66%             | -35.55% |    -0.6  |       83 | 50.25%     | ok               |
|          35 | -27.44%  | 12.66%             | -33.71% |    -0.61 |       77 | 45.92%     | ok               |
|          40 | -26.44%  | 12.66%             | -33.10% |    -0.62 |       75 | 39.43%     | ok               |

## MU Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 93.92%   | 731.75%            | -61.12% |     0.8  |       58 | 45.76%     | ok               |
|          45 | 82.50%   | 731.75%            | -62.28% |     0.76 |       60 | 42.93%     | ok               |
|          30 | 75.64%   | 731.75%            | -64.76% |     0.72 |       53 | 50.75%     | ok               |
|          35 | 70.78%   | 731.75%            | -65.13% |     0.69 |       65 | 48.42%     | ok               |
|          25 | 65.82%   | 731.75%            | -63.77% |     0.67 |       55 | 52.25%     | ok               |

## NEAR-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 147.90%  | -26.82%            | -37.88% |     1.13 |       32 | 22.41%     | ok               |
|          40 | 154.34%  | -26.82%            | -45.29% |     1.09 |       46 | 32.38%     | ok               |
|          45 | 120.72%  | -26.82%            | -50.05% |     0.97 |       48 | 28.16%     | ok               |
|          30 | 85.62%   | -26.82%            | -47.35% |     0.79 |       69 | 43.49%     | ok               |
|          35 | 78.75%   | -26.82%            | -52.65% |     0.77 |       64 | 36.78%     | ok               |

## NEM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -24.56%  | 122.22%            | -42.83% |    -0.18 |       73 | 56.57%     | ok               |
|          20 | -24.30%  | 122.22%            | -37.37% |    -0.2  |       77 | 52.08%     | ok               |
|          50 | -26.63%  | 122.22%            | -30.62% |    -0.33 |       50 | 34.61%     | ok               |
|          25 | -36.11%  | 122.22%            | -45.23% |    -0.44 |       74 | 49.58%     | ok               |
|          30 | -41.71%  | 122.22%            | -41.31% |    -0.58 |       78 | 47.25%     | ok               |

## NFLX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 19.48%   | 5.52%              | -20.78% |     0.52 |       52 | 36.27%     | ok               |
|          50 | 17.20%   | 5.52%              | -16.28% |     0.51 |       42 | 27.79%     | ok               |
|          35 | 14.46%   | 5.52%              | -18.30% |     0.4  |       80 | 41.43%     | ok               |
|          15 | 10.75%   | 5.52%              | -26.59% |     0.3  |       82 | 63.23%     | ok               |
|          45 | 6.50%    | 5.52%              | -18.06% |     0.24 |       56 | 31.95%     | ok               |

## NKE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -25.49%  | -55.40%            | -30.65% |    -0.48 |       67 | 30.28%     | ok               |
|          50 | -17.90%  | -55.40%            | -30.78% |    -0.55 |       44 | 16.97%     | ok               |
|          45 | -25.46%  | -55.40%            | -33.69% |    -0.72 |       55 | 23.63%     | ok               |
|          35 | -38.99%  | -55.40%            | -42.13% |    -0.78 |       75 | 37.10%     | ok               |
|          25 | -46.50%  | -55.40%            | -49.86% |    -0.78 |       89 | 50.25%     | ok               |

## NOW Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 6.97%    | -50.10%            | -52.56% |     0.29 |       79 | 61.67%     | ok               |
|          20 | 2.80%    | -50.10%            | -49.77% |     0.24 |       73 | 58.17%     | ok               |
|          30 | 0.47%    | -50.10%            | -42.66% |     0.21 |       75 | 50.83%     | ok               |
|          25 | -10.23%  | -50.10%            | -47.93% |     0.1  |       73 | 55.00%     | ok               |
|          35 | -13.17%  | -50.10%            | -48.24% |     0.04 |       78 | 46.00%     | ok               |

## NVDA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -12.14%  | 15.95%             | -38.53% |     0.08 |       72 | 52.23%     | ok               |
|          15 | -21.85%  | 15.95%             | -47.95% |    -0.04 |       79 | 56.15%     | ok               |
|          25 | -23.63%  | 15.95%             | -44.52% |    -0.09 |       79 | 49.02%     | ok               |
|          30 | -24.16%  | 15.95%             | -43.72% |    -0.1  |       80 | 46.35%     | ok               |
|          35 | -34.36%  | 15.95%             | -51.29% |    -0.28 |       86 | 43.85%     | ok               |

## OP-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 57.21%   | -92.03%            | -30.63% |     0.85 |       34 | 12.07%     | ok               |
|          45 | 62.62%   | -92.03%            | -28.24% |     0.8  |       40 | 17.62%     | ok               |
|          40 | 40.99%   | -92.03%            | -43.68% |     0.6  |       46 | 25.86%     | ok               |
|          35 | -1.52%   | -92.03%            | -56.85% |     0.2  |       56 | 31.23%     | ok               |
|          30 | -12.10%  | -92.03%            | -57.31% |     0.1  |       68 | 36.78%     | ok               |

## ORCL Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 116.43%  | -11.60%            | -41.96% |     0.92 |       71 | 59.73%     | ok               |
|          45 | 77.35%   | -11.60%            | -32.35% |     0.8  |       56 | 37.44%     | ok               |
|          25 | 76.41%   | -11.60%            | -34.67% |     0.74 |       61 | 51.91%     | ok               |
|          20 | 72.62%   | -11.60%            | -36.27% |     0.72 |       72 | 55.07%     | ok               |
|          35 | 68.06%   | -11.60%            | -31.95% |     0.71 |       62 | 46.09%     | ok               |

## OXY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 5.91%    | -9.95%             | -28.48% |     0.22 |       67 | 45.92%     | ok               |
|          35 | 2.44%    | -9.95%             | -26.37% |     0.16 |       70 | 40.77%     | ok               |
|          25 | -8.57%   | -9.95%             | -38.51% |    -0.01 |       75 | 49.58%     | ok               |
|          50 | -8.97%   | -9.95%             | -26.34% |    -0.07 |       50 | 29.62%     | ok               |
|          40 | -10.02%  | -9.95%             | -28.30% |    -0.08 |       58 | 37.10%     | ok               |

## PEP Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 11.94%   | -21.53%            | -11.91% |     0.49 |       48 | 28.45%     | ok               |
|          45 | 1.20%    | -21.53%            | -14.50% |     0.1  |       56 | 31.28%     | ok               |
|          35 | -1.68%   | -21.53%            | -21.42% |     0.01 |       75 | 39.43%     | ok               |
|          30 | -3.27%   | -21.53%            | -21.35% |    -0.02 |       77 | 44.26%     | ok               |
|          40 | -5.23%   | -21.53%            | -18.04% |    -0.14 |       66 | 34.44%     | ok               |

## PEPE-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -53.13%  | -72.20%            | -65.53% |    -0.22 |       79 | 60.54%     | ok               |
|          20 | -55.64%  | -72.20%            | -65.60% |    -0.34 |       87 | 55.75%     | ok               |
|          30 | -54.85%  | -72.20%            | -67.56% |    -0.41 |       76 | 45.40%     | ok               |
|          25 | -63.08%  | -72.20%            | -70.97% |    -0.56 |       88 | 50.19%     | ok               |
|          35 | -58.93%  | -72.20%            | -68.08% |    -0.59 |       68 | 41.57%     | ok               |

## PFE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -18.57%  | -13.08%            | -25.70% |    -0.65 |       42 | 18.30%     | ok               |
|          45 | -23.63%  | -13.08%            | -29.65% |    -0.77 |       54 | 21.80%     | ok               |
|          40 | -29.08%  | -13.08%            | -35.80% |    -0.95 |       82 | 27.62%     | ok               |
|          35 | -35.91%  | -13.08%            | -40.90% |    -1.17 |       92 | 34.11%     | ok               |
|          30 | -42.24%  | -13.08%            | -47.05% |    -1.38 |       87 | 36.94%     | ok               |

## PG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -2.15%   | 2.97%              | -19.77% |    -0.02 |       50 | 32.45%     | ok               |
|          35 | -5.49%   | 2.97%              | -18.66% |    -0.14 |       58 | 35.94%     | ok               |
|          45 | -10.45%  | 2.97%              | -21.69% |    -0.36 |       50 | 30.12%     | ok               |
|          30 | -12.38%  | 2.97%              | -23.38% |    -0.38 |       59 | 38.94%     | ok               |
|          25 | -13.88%  | 2.97%              | -24.70% |    -0.44 |       69 | 40.27%     | ok               |

## PM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | -16.72%  | 56.06%             | -35.28% |    -0.33 |       84 | 41.93%     | ok               |
|          20 | -19.97%  | 56.06%             | -37.08% |    -0.38 |       85 | 50.92%     | ok               |
|          30 | -19.33%  | 56.06%             | -38.30% |    -0.38 |       79 | 45.42%     | ok               |
|          50 | -18.36%  | 56.06%             | -36.94% |    -0.44 |       66 | 32.95%     | ok               |
|          45 | -20.56%  | 56.06%             | -39.97% |    -0.5  |       70 | 35.44%     | ok               |

## POL-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 15.78%   | -78.04%            | -48.58% |     0.38 |       83 | 59.77%     | ok               |
|          25 | 15.86%   | -78.04%            | -46.25% |     0.38 |       75 | 55.75%     | ok               |
|          15 | 14.95%   | -78.04%            | -48.61% |     0.38 |       90 | 65.71%     | ok               |
|          30 | 10.05%   | -78.04%            | -46.25% |     0.32 |       83 | 50.19%     | ok               |
|          40 | -3.46%   | -78.04%            | -36.40% |     0.14 |       62 | 33.52%     | ok               |

## QCOM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -15.67%  | 3.06%              | -46.41% |    -0.03 |       69 | 41.60%     | ok               |
|          20 | -21.87%  | 3.06%              | -46.26% |    -0.11 |       65 | 44.93%     | ok               |
|          35 | -22.79%  | 3.06%              | -41.80% |    -0.16 |       77 | 37.27%     | ok               |
|          15 | -31.31%  | 3.06%              | -50.46% |    -0.25 |       67 | 47.59%     | ok               |
|          30 | -31.81%  | 3.06%              | -48.87% |    -0.3  |       75 | 39.77%     | ok               |

## QQQ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 9.13%    | 50.92%             | -17.16% |     0.29 |       71 | 50.42%     | ok               |
|          20 | 4.86%    | 50.92%             | -14.88% |     0.2  |       73 | 47.42%     | ok               |
|          25 | 1.81%    | 50.92%             | -14.05% |     0.13 |       65 | 44.59%     | ok               |
|          30 | -3.71%   | 50.92%             | -15.84% |    -0.01 |       72 | 42.60%     | ok               |
|          35 | -17.05%  | 50.92%             | -18.29% |    -0.4  |       80 | 38.27%     | ok               |

## RENDER-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 24.49%   | -77.31%            | -44.97% |     0.47 |       86 | 63.79%     | ok               |
|          20 | 2.45%    | -77.31%            | -51.80% |     0.3  |       93 | 58.62%     | ok               |
|          25 | -22.65%  | -77.31%            | -51.59% |     0.05 |       89 | 52.49%     | ok               |
|          30 | -56.09%  | -77.31%            | -59.22% |    -0.52 |       92 | 46.93%     | ok               |
|          40 | -58.11%  | -77.31%            | -61.36% |    -0.71 |       84 | 33.91%     | ok               |

## RTX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 10.24%   | 79.83%             | -18.66% |     0.31 |       72 | 56.24%     | ok               |
|          25 | 10.16%   | 79.83%             | -18.59% |     0.31 |       64 | 53.74%     | ok               |
|          15 | 5.09%    | 79.83%             | -19.55% |     0.2  |       65 | 59.23%     | ok               |
|          30 | 3.60%    | 79.83%             | -16.99% |     0.17 |       73 | 50.75%     | ok               |
|          50 | 0.89%    | 79.83%             | -18.42% |     0.09 |       62 | 37.60%     | ok               |

## SBUX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 9.66%    | 38.90%             | -25.43% |     0.31 |       56 | 32.95%     | ok               |
|          25 | 9.41%    | 38.90%             | -23.55% |     0.29 |       61 | 41.93%     | ok               |
|          45 | 8.17%    | 38.90%             | -27.26% |     0.28 |       58 | 28.45%     | ok               |
|          50 | 6.67%    | 38.90%             | -25.13% |     0.25 |       46 | 24.13%     | ok               |
|          20 | 2.45%    | 38.90%             | -30.94% |     0.16 |       58 | 43.59%     | ok               |

## SCHW Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | -3.29%   | 50.39%             | -16.53% |    -0.04 |       60 | 30.95%     | ok               |
|          20 | -6.64%   | 50.39%             | -29.24% |    -0.07 |       73 | 50.92%     | ok               |
|          25 | -7.27%   | 50.39%             | -28.76% |    -0.08 |       65 | 49.25%     | ok               |
|          50 | -5.08%   | 50.39%             | -13.28% |    -0.13 |       58 | 28.12%     | ok               |
|          15 | -13.04%  | 50.39%             | -31.37% |    -0.22 |       82 | 55.07%     | ok               |

## SHIB-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -12.10%  | -79.26%            | -41.93% |     0.08 |       82 | 67.82%     | ok               |
|          20 | -20.60%  | -79.26%            | -46.81% |    -0.05 |       78 | 61.49%     | ok               |
|          35 | -28.53%  | -79.26%            | -41.68% |    -0.25 |       73 | 44.25%     | ok               |
|          40 | -29.07%  | -79.26%            | -40.72% |    -0.3  |       62 | 35.44%     | ok               |
|          25 | -36.70%  | -79.26%            | -45.87% |    -0.35 |       80 | 56.70%     | ok               |

## SHY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd    |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:-------|---------:|---------:|:-----------|:-----------------|
|          30 | -2.91%   | -1.92%             | -3.47% |    -1.03 |       54 | 37.27%     | ok               |
|          40 | -2.90%   | -1.92%             | -3.52% |    -1.07 |       58 | 34.11%     | ok               |
|          35 | -3.33%   | -1.92%             | -3.68% |    -1.2  |       56 | 35.27%     | ok               |
|          45 | -2.97%   | -1.92%             | -3.37% |    -1.22 |       56 | 27.45%     | ok               |
|          50 | -2.97%   | -1.92%             | -3.34% |    -1.3  |       46 | 23.46%     | ok               |

## SKY-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -44.43%  | -49.63%            | -65.72% |    -0.41 |       81 | 57.09%     | ok               |
|          35 | -39.10%  | -49.63%            | -60.94% |    -0.42 |       78 | 38.51%     | ok               |
|          30 | -43.25%  | -49.63%            | -63.60% |    -0.46 |       87 | 46.55%     | ok               |
|          25 | -48.38%  | -49.63%            | -66.89% |    -0.55 |       78 | 49.43%     | ok               |
|          40 | -44.59%  | -49.63%            | -63.28% |    -0.57 |       66 | 35.06%     | ok               |

## SLB Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | -9.50%   | 3.23%              | -25.01% |    -0.1  |       58 | 33.28%     | ok               |
|          40 | -10.43%  | 3.23%              | -26.80% |    -0.11 |       52 | 36.11%     | ok               |
|          50 | -14.17%  | 3.23%              | -27.89% |    -0.25 |       48 | 26.29%     | ok               |
|          35 | -26.23%  | 3.23%              | -41.30% |    -0.44 |       72 | 43.93%     | ok               |
|          25 | -35.47%  | 3.23%              | -52.28% |    -0.6  |       85 | 54.58%     | ok               |

## SLV Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 63.27%   | 45.39%             | -28.72% |     0.81 |       52 | 32.78%     | ok               |
|          45 | 60.36%   | 45.39%             | -31.33% |     0.78 |       61 | 34.61%     | ok               |
|          40 | 54.03%   | 45.39%             | -34.28% |     0.73 |       65 | 36.77%     | ok               |
|          20 | 52.80%   | 45.39%             | -36.45% |     0.69 |       72 | 48.59%     | ok               |
|          15 | 49.28%   | 45.39%             | -47.98% |     0.64 |       69 | 52.58%     | ok               |

## SMH Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 46.77%   | 106.78%            | -31.01% |     0.68 |       47 | 45.76%     | ok               |
|          25 | 46.07%   | 106.78%            | -32.92% |     0.68 |       46 | 44.59%     | ok               |
|          30 | 42.09%   | 106.78%            | -33.64% |     0.64 |       50 | 43.26%     | ok               |
|          35 | 25.73%   | 106.78%            | -34.01% |     0.48 |       60 | 40.77%     | ok               |
|          45 | 24.27%   | 106.78%            | -32.82% |     0.47 |       52 | 34.44%     | ok               |

## SNX-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 2.03%    | -85.09%            | -42.92% |     0.22 |       52 | 28.54%     | ok               |
|          20 | -5.41%   | -85.09%            | -53.03% |     0.18 |       73 | 44.64%     | ok               |
|          40 | -2.79%   | -85.09%            | -27.28% |     0.12 |       48 | 23.95%     | ok               |
|          15 | -21.51%  | -85.09%            | -54.74% |    -0    |       76 | 49.62%     | ok               |
|          30 | -22.45%  | -85.09%            | -50.74% |    -0.09 |       62 | 35.06%     | ok               |

## SOL-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 30.45%   | -69.67%            | -40.41% |     0.52 |       56 | 40.42%     | ok               |
|          35 | 7.28%    | -69.67%            | -44.32% |     0.3  |       70 | 46.55%     | ok               |
|          15 | -1.48%   | -69.67%            | -46.84% |     0.23 |       77 | 64.94%     | ok               |
|          45 | -0.33%   | -69.67%            | -47.42% |     0.18 |       54 | 33.14%     | ok               |
|          20 | -10.36%  | -69.67%            | -45.52% |     0.13 |       74 | 59.58%     | ok               |

## SOXX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 44.64%   | 107.63%            | -39.65% |     0.64 |       58 | 43.93%     | ok               |
|          30 | 40.63%   | 107.63%            | -40.14% |     0.61 |       60 | 41.76%     | ok               |
|          35 | 39.25%   | 107.63%            | -38.43% |     0.6  |       60 | 39.43%     | ok               |
|          20 | 33.72%   | 107.63%            | -38.67% |     0.54 |       63 | 44.76%     | ok               |
|          40 | 23.79%   | 107.63%            | -40.71% |     0.45 |       56 | 36.61%     | ok               |

## SPY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 4.50%    | 37.82%             | -14.25% |     0.21 |       64 | 49.58%     | ok               |
|          15 | 1.96%    | 37.82%             | -16.80% |     0.13 |       70 | 52.58%     | ok               |
|          25 | 1.82%    | 37.82%             | -14.25% |     0.12 |       60 | 48.09%     | ok               |
|          30 | -3.15%   | 37.82%             | -15.53% |    -0.05 |       63 | 45.59%     | ok               |
|          35 | -7.87%   | 37.82%             | -15.58% |    -0.23 |       65 | 42.10%     | ok               |

## SUSHI-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -66.80%  | -87.35%            | -79.69% |    -0.69 |       87 | 57.85%     | ok               |
|          35 | -58.68%  | -87.35%            | -69.84% |    -0.74 |       77 | 39.46%     | ok               |
|          40 | -56.39%  | -87.35%            | -61.69% |    -0.79 |       68 | 33.33%     | ok               |
|          50 | -51.42%  | -87.35%            | -51.05% |    -0.96 |       66 | 15.71%     | ok               |
|          20 | -71.76%  | -87.35%            | -79.10% |    -0.96 |       88 | 53.07%     | ok               |

## T Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 59.40%   | 24.83%             | -15.08% |     0.98 |       74 | 65.06%     | ok               |
|          20 | 56.98%   | 24.83%             | -18.13% |     0.98 |       68 | 60.40%     | ok               |
|          25 | 55.16%   | 24.83%             | -17.66% |     0.97 |       68 | 57.74%     | ok               |
|          30 | 51.01%   | 24.83%             | -17.01% |     0.93 |       66 | 55.07%     | ok               |
|          35 | 33.24%   | 24.83%             | -14.49% |     0.7  |       74 | 49.92%     | ok               |

## TGT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | -6.07%   | 15.25%             | -22.53% |    -0.06 |       46 | 31.28%     | ok               |
|          30 | -7.79%   | 15.25%             | -30.20% |    -0.07 |       60 | 39.77%     | ok               |
|          25 | -9.62%   | 15.25%             | -31.92% |    -0.1  |       68 | 42.76%     | ok               |
|          20 | -11.91%  | 15.25%             | -33.45% |    -0.13 |       86 | 47.42%     | ok               |
|          40 | -11.70%  | 15.25%             | -26.91% |    -0.19 |       48 | 33.61%     | ok               |

## TIA-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -29.39%  | -89.39%            | -66.82% |     0.07 |       92 | 59.77%     | ok               |
|          35 | -28.77%  | -89.39%            | -66.58% |    -0.1  |       70 | 35.82%     | ok               |
|          25 | -42.22%  | -89.39%            | -69.36% |    -0.16 |       86 | 47.13%     | ok               |
|          20 | -51.37%  | -89.39%            | -68.67% |    -0.25 |       90 | 53.07%     | ok               |
|          30 | -49.67%  | -89.39%            | -73.30% |    -0.31 |       83 | 42.53%     | ok               |

## TLT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -6.04%   | -18.71%            | -11.07% |    -0.6  |       34 | 18.30%     | ok               |
|          45 | -13.69%  | -18.71%            | -14.54% |    -1.26 |       48 | 23.13%     | ok               |
|          30 | -20.69%  | -18.71%            | -24.66% |    -1.35 |       76 | 38.27%     | ok               |
|          15 | -25.12%  | -18.71%            | -29.20% |    -1.52 |       69 | 46.59%     | ok               |
|          40 | -18.10%  | -18.71%            | -18.77% |    -1.53 |       56 | 27.79%     | ok               |

## TMO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 33.20%   | 16.91%             | -8.17%  |     0.78 |       54 | 34.28%     | ok               |
|          45 | 29.74%   | 16.91%             | -9.69%  |     0.7  |       54 | 38.77%     | ok               |
|          35 | 32.96%   | 16.91%             | -13.84% |     0.69 |       63 | 47.92%     | ok               |
|          20 | 35.42%   | 16.91%             | -22.89% |     0.68 |       72 | 59.40%     | ok               |
|          15 | 33.92%   | 16.91%             | -28.16% |     0.65 |       70 | 62.73%     | ok               |

## TMUS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -5.48%   | -10.21%            | -41.04% |     0    |       68 | 58.40%     | ok               |
|          30 | -6.25%   | -10.21%            | -33.05% |    -0.04 |       72 | 45.26%     | ok               |
|          20 | -10.06%  | -10.21%            | -39.79% |    -0.1  |       72 | 52.58%     | ok               |
|          25 | -11.66%  | -10.21%            | -39.29% |    -0.15 |       75 | 48.42%     | ok               |
|          50 | -8.03%   | -10.21%            | -32.38% |    -0.16 |       54 | 31.11%     | ok               |

## TRX-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 16.98%   | -9.29%             | -19.01% |     0.56 |       54 | 40.80%     | ok               |
|          30 | 17.39%   | -9.29%             | -21.53% |     0.55 |       58 | 50.77%     | ok               |
|          35 | 16.93%   | -9.29%             | -20.38% |     0.54 |       58 | 47.89%     | ok               |
|          20 | 15.69%   | -9.29%             | -24.45% |     0.48 |       56 | 57.85%     | ok               |
|          25 | 12.06%   | -9.29%             | -25.48% |     0.41 |       60 | 54.41%     | ok               |

## TSLA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 25.52%   | 89.73%             | -25.80% |     0.46 |       60 | 27.45%     | ok               |
|          40 | 7.69%    | 89.73%             | -39.30% |     0.27 |       59 | 32.28%     | ok               |
|          45 | -9.44%   | 89.73%             | -41.62% |     0.06 |       65 | 29.78%     | ok               |
|          35 | -22.68%  | 89.73%             | -46.29% |    -0.1  |       68 | 34.44%     | ok               |
|          25 | -33.98%  | 89.73%             | -50.12% |    -0.25 |       64 | 41.43%     | ok               |

## TXN Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 3.76%    | 56.67%             | -43.40% |     0.19 |       66 | 31.28%     | ok               |
|          35 | -5.70%   | 56.67%             | -40.07% |     0.05 |       80 | 43.93%     | ok               |
|          40 | -11.47%  | 56.67%             | -40.74% |    -0.05 |       74 | 41.43%     | ok               |
|          20 | -16.69%  | 56.67%             | -35.53% |    -0.08 |       75 | 54.24%     | ok               |
|          15 | -20.59%  | 56.67%             | -37.95% |    -0.13 |       82 | 58.40%     | ok               |

## UNH Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 20.08%   | -41.29%            | -25.54% |     0.41 |       72 | 46.76%     | ok               |
|          35 | 19.81%   | -41.29%            | -25.64% |     0.41 |       65 | 41.76%     | ok               |
|          40 | 14.83%   | -41.29%            | -32.38% |     0.35 |       61 | 37.77%     | ok               |
|          50 | 14.50%   | -41.29%            | -34.19% |     0.35 |       52 | 28.12%     | ok               |
|          15 | 14.39%   | -41.29%            | -26.07% |     0.34 |       80 | 61.90%     | ok               |

## UNI-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 106.85%  | -59.28%            | -22.21% |     1.02 |       54 | 26.05%     | ok               |
|          45 | 77.78%   | -59.28%            | -31.03% |     0.82 |       60 | 33.91%     | ok               |
|          40 | 46.36%   | -59.28%            | -44.12% |     0.61 |       68 | 41.38%     | ok               |
|          35 | 30.43%   | -59.28%            | -48.64% |     0.5  |       66 | 46.55%     | ok               |
|          25 | -8.45%   | -59.28%            | -62.04% |     0.22 |       82 | 55.94%     | ok               |

## UPS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -11.11%  | -10.99%            | -27.27% |    -0.1  |       79 | 51.08%     | ok               |
|          15 | -14.04%  | -10.99%            | -29.18% |    -0.16 |       81 | 54.58%     | ok               |
|          50 | -13.35%  | -10.99%            | -24.11% |    -0.22 |       46 | 24.63%     | ok               |
|          25 | -17.83%  | -10.99%            | -29.96% |    -0.25 |       72 | 47.59%     | ok               |
|          40 | -16.31%  | -10.99%            | -25.98% |    -0.26 |       62 | 33.94%     | ok               |

## USO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 13.69%   | 87.31%             | -36.38% |     0.33 |       70 | 37.60%     | ok               |
|          15 | 10.24%   | 87.31%             | -32.79% |     0.29 |       63 | 41.43%     | ok               |
|          45 | 6.71%    | 87.31%             | -32.66% |     0.24 |       46 | 23.79%     | ok               |
|          25 | 5.17%    | 87.31%             | -37.53% |     0.22 |       68 | 35.11%     | ok               |
|          30 | -2.58%   | 87.31%             | -37.54% |     0.11 |       67 | 32.28%     | ok               |

## VEA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 6.05%    | 35.35%             | -14.09% |     0.27 |       54 | 49.58%     | ok               |
|          20 | 2.42%    | 35.35%             | -14.29% |     0.15 |       57 | 46.59%     | ok               |
|          25 | -3.08%   | 35.35%             | -15.77% |    -0.07 |       61 | 44.76%     | ok               |
|          30 | -4.15%   | 35.35%             | -16.17% |    -0.13 |       64 | 40.60%     | ok               |
|          35 | -5.08%   | 35.35%             | -15.42% |    -0.17 |       52 | 38.27%     | ok               |

## VIXY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -58.08%  | -70.96%            | -71.11% |    -0.66 |       40 | 9.32%      | ok               |
|          45 | -65.36%  | -70.96%            | -77.30% |    -0.8  |       60 | 14.48%     | ok               |
|          40 | -72.80%  | -70.96%            | -82.18% |    -0.93 |       74 | 18.47%     | ok               |
|          35 | -78.99%  | -70.96%            | -86.23% |    -1.06 |       98 | 24.79%     | ok               |
|          30 | -87.07%  | -70.96%            | -91.73% |    -1.35 |      106 | 31.61%     | ok               |

## VNQ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -16.32%  | 6.20%              | -22.16% |    -0.65 |       72 | 41.26%     | ok               |
|          20 | -17.94%  | 6.20%              | -23.83% |    -0.71 |       72 | 44.59%     | ok               |
|          50 | -14.61%  | 6.20%              | -18.53% |    -0.73 |       42 | 21.30%     | ok               |
|          15 | -18.82%  | 6.20%              | -24.73% |    -0.74 |       67 | 45.92%     | ok               |
|          45 | -15.70%  | 6.20%              | -20.44% |    -0.76 |       54 | 24.13%     | ok               |

## VTI Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 3.20%    | 37.74%             | -13.96% |     0.17 |       63 | 49.92%     | ok               |
|          15 | -5.23%   | 37.74%             | -15.70% |    -0.1  |       68 | 52.58%     | ok               |
|          25 | -7.26%   | 37.74%             | -16.10% |    -0.19 |       57 | 47.92%     | ok               |
|          30 | -16.65%  | 37.74%             | -22.03% |    -0.58 |       69 | 45.59%     | ok               |
|          40 | -16.37%  | 37.74%             | -21.14% |    -0.64 |       72 | 37.27%     | ok               |

## VWO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -3.69%   | 21.51%             | -23.70% |    -0.05 |       66 | 46.09%     | ok               |
|          20 | -4.81%   | 21.51%             | -25.84% |    -0.08 |       65 | 44.59%     | ok               |
|          45 | -12.37%  | 21.51%             | -23.20% |    -0.4  |       56 | 31.61%     | ok               |
|          40 | -13.19%  | 21.51%             | -23.50% |    -0.43 |       66 | 34.44%     | ok               |
|          30 | -14.87%  | 21.51%             | -25.04% |    -0.46 |       78 | 40.43%     | ok               |

## VZ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 5.15%    | 24.14%             | -12.96% |     0.23 |       56 | 28.29%     | ok               |
|          25 | -10.35%  | 24.14%             | -26.32% |    -0.22 |       81 | 47.25%     | ok               |
|          20 | -13.86%  | 24.14%             | -35.02% |    -0.22 |       78 | 52.25%     | ok               |
|          35 | -11.97%  | 24.14%             | -26.97% |    -0.33 |       64 | 38.77%     | ok               |
|          45 | -11.69%  | 24.14%             | -26.23% |    -0.34 |       72 | 32.61%     | ok               |

## WFC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | -15.70%  | 49.10%             | -29.09% |    -0.29 |       77 | 44.09%     | ok               |
|          50 | -11.25%  | 49.10%             | -20.08% |    -0.31 |       56 | 32.28%     | ok               |
|          20 | -22.32%  | 49.10%             | -33.55% |    -0.35 |       80 | 56.41%     | ok               |
|          30 | -23.72%  | 49.10%             | -32.56% |    -0.43 |       88 | 48.75%     | ok               |
|          25 | -26.37%  | 49.10%             | -37.31% |    -0.47 |       76 | 53.24%     | ok               |

## WIF-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 19.50%   | -90.88%            | -40.86% |     0.43 |       75 | 51.92%     | ok               |
|          25 | -12.18%  | -90.88%            | -44.74% |     0.18 |       71 | 47.89%     | ok               |
|          15 | -21.85%  | -90.88%            | -46.38% |     0.1  |       87 | 56.13%     | ok               |
|          30 | -27.29%  | -90.88%            | -52.76% |     0    |       68 | 44.83%     | ok               |
|          35 | -27.27%  | -90.88%            | -56.62% |    -0.09 |       66 | 38.51%     | ok               |

## WMT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 34.80%   | 80.18%             | -12.87% |     1.03 |       36 | 33.61%     | ok               |
|          45 | 33.80%   | 80.18%             | -14.82% |     0.96 |       42 | 36.11%     | ok               |
|          35 | 31.75%   | 80.18%             | -18.90% |     0.86 |       60 | 43.59%     | ok               |
|          40 | 27.55%   | 80.18%             | -19.17% |     0.8  |       50 | 37.94%     | ok               |
|          15 | 10.71%   | 80.18%             | -26.82% |     0.32 |       80 | 58.24%     | ok               |

## XBI Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 5.37%    | 62.89%             | -16.08% |     0.22 |       50 | 31.28%     | ok               |
|          45 | 4.62%    | 62.89%             | -15.46% |     0.2  |       48 | 29.12%     | ok               |
|          35 | -4.37%   | 62.89%             | -17.66% |    -0.04 |       58 | 33.94%     | ok               |
|          30 | -6.37%   | 62.89%             | -17.66% |    -0.09 |       60 | 35.44%     | ok               |
|          25 | -7.79%   | 62.89%             | -24.31% |    -0.11 |       70 | 37.94%     | ok               |

## XLB Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -7.50%   | 9.53%              | -17.39% |    -0.21 |       56 | 29.78%     | ok               |
|          50 | -8.06%   | 9.53%              | -15.93% |    -0.26 |       44 | 24.79%     | ok               |
|          15 | -12.09%  | 9.53%              | -22.48% |    -0.33 |       67 | 44.93%     | ok               |
|          35 | -10.97%  | 9.53%              | -20.65% |    -0.34 |       58 | 32.95%     | ok               |
|          25 | -13.12%  | 9.53%              | -19.78% |    -0.39 |       63 | 39.77%     | ok               |

## XLC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 3.42%    | 37.16%             | -12.48% |     0.2  |       62 | 35.67%     | ok               |
|          30 | 2.44%    | 37.16%             | -12.33% |     0.14 |       57 | 46.50%     | ok               |
|          25 | 1.86%    | 37.16%             | -15.42% |     0.13 |       60 | 48.33%     | ok               |
|          45 | 0.51%    | 37.16%             | -13.21% |     0.07 |       58 | 38.50%     | ok               |
|          20 | -0.70%   | 37.16%             | -15.26% |     0.04 |       65 | 50.33%     | ok               |

## XLE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -0.76%   | 39.23%             | -25.98% |     0.06 |       58 | 38.60%     | ok               |
|          45 | -3.74%   | 39.23%             | -28.46% |    -0.02 |       62 | 41.26%     | ok               |
|          30 | -5.83%   | 39.23%             | -34.77% |    -0.06 |       76 | 48.92%     | ok               |
|          20 | -11.35%  | 39.23%             | -34.45% |    -0.18 |       85 | 54.58%     | ok               |
|          40 | -11.00%  | 39.23%             | -31.71% |    -0.22 |       64 | 43.59%     | ok               |

## XLF Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -0.41%   | 32.00%             | -20.19% |     0.05 |       74 | 56.91%     | ok               |
|          20 | -1.89%   | 32.00%             | -18.63% |     0    |       74 | 53.91%     | ok               |
|          30 | -9.13%   | 32.00%             | -23.61% |    -0.27 |       80 | 48.25%     | ok               |
|          25 | -9.87%   | 32.00%             | -23.22% |    -0.28 |       83 | 50.58%     | ok               |
|          35 | -17.82%  | 32.00%             | -24.48% |    -0.66 |       72 | 44.43%     | ok               |

## XLI Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 1.73%    | 37.35%             | -12.91% |     0.12 |       86 | 50.25%     | ok               |
|          20 | -6.08%   | 37.35%             | -15.82% |    -0.17 |       81 | 45.42%     | ok               |
|          45 | -7.46%   | 37.35%             | -18.10% |    -0.31 |       70 | 31.78%     | ok               |
|          40 | -8.64%   | 37.35%             | -16.04% |    -0.35 |       78 | 34.28%     | ok               |
|          50 | -9.41%   | 37.35%             | -16.82% |    -0.44 |       64 | 28.79%     | ok               |

## XLK Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 44.97%   | 62.96%             | -18.59% |     0.79 |       52 | 50.92%     | ok               |
|          25 | 39.22%   | 62.96%             | -15.09% |     0.75 |       48 | 45.76%     | ok               |
|          20 | 36.33%   | 62.96%             | -19.69% |     0.7  |       52 | 48.42%     | ok               |
|          30 | 29.76%   | 62.96%             | -19.09% |     0.63 |       46 | 43.93%     | ok               |
|          35 | 10.11%   | 62.96%             | -21.79% |     0.3  |       60 | 40.27%     | ok               |

## XLM-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -35.45%  | -75.66%            | -61.51% |    -0.23 |       72 | 61.69%     | ok               |
|          25 | -33.06%  | -75.66%            | -49.14% |    -0.25 |       71 | 53.07%     | ok               |
|          30 | -39.38%  | -75.66%            | -54.58% |    -0.38 |       77 | 49.81%     | ok               |
|          40 | -36.16%  | -75.66%            | -49.26% |    -0.39 |       64 | 34.48%     | ok               |
|          35 | -41.78%  | -75.66%            | -54.63% |    -0.46 |       68 | 44.06%     | ok               |

## XLP Threshold Sweep

|   threshold | return   | benchmark_return   | mdd    |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:-------|---------:|---------:|:-----------|:-----------------|
|          45 | 18.84%   | 11.49%             | -5.66% |     0.94 |       52 | 32.28%     | ok               |
|          40 | 17.07%   | 11.49%             | -7.32% |     0.85 |       66 | 35.44%     | ok               |
|          50 | 15.42%   | 11.49%             | -5.81% |     0.8  |       58 | 30.62%     | ok               |
|          30 | 15.61%   | 11.49%             | -8.04% |     0.74 |       61 | 41.26%     | ok               |
|          35 | 13.95%   | 11.49%             | -8.57% |     0.7  |       64 | 38.44%     | ok               |

## XLU Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -0.23%   | 16.81%             | -13.38% |     0.03 |       54 | 28.62%     | ok               |
|          45 | -1.32%   | 16.81%             | -14.33% |    -0.03 |       58 | 29.78%     | ok               |
|          35 | -3.87%   | 16.81%             | -19.71% |    -0.14 |       68 | 36.77%     | ok               |
|          40 | -5.68%   | 16.81%             | -16.41% |    -0.25 |       72 | 32.78%     | ok               |
|          30 | -8.03%   | 16.81%             | -20.40% |    -0.31 |       73 | 40.27%     | ok               |

## XLV Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -22.04%  | 19.16%             | -22.50% |    -0.99 |       74 | 36.94%     | ok               |
|          25 | -22.89%  | 19.16%             | -23.34% |    -1.02 |       76 | 39.10%     | ok               |
|          15 | -25.27%  | 19.16%             | -25.42% |    -1.08 |       85 | 43.26%     | ok               |
|          20 | -26.86%  | 19.16%             | -26.50% |    -1.21 |       79 | 40.77%     | ok               |
|          45 | -24.06%  | 19.16%             | -24.88% |    -1.24 |       64 | 26.62%     | ok               |

## XLY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -6.13%   | 34.41%             | -19.88% |    -0.09 |       81 | 54.08%     | ok               |
|          50 | -4.57%   | 34.41%             | -12.94% |    -0.13 |       62 | 29.45%     | ok               |
|          30 | -8.55%   | 34.41%             | -23.49% |    -0.19 |       84 | 46.42%     | ok               |
|          20 | -10.15%  | 34.41%             | -23.29% |    -0.21 |       79 | 50.92%     | ok               |
|          35 | -11.21%  | 34.41%             | -25.33% |    -0.29 |       86 | 43.59%     | ok               |

## XOM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 9.81%    | 36.19%             | -19.90% |     0.32 |       59 | 38.27%     | ok               |
|          30 | 8.62%    | 36.19%             | -20.29% |     0.29 |       59 | 37.44%     | ok               |
|          50 | 3.48%    | 36.19%             | -21.35% |     0.17 |       40 | 29.28%     | ok               |
|          45 | -0.90%   | 36.19%             | -23.33% |     0.05 |       46 | 30.62%     | ok               |
|          40 | -2.36%   | 36.19%             | -21.45% |     0.01 |       56 | 33.94%     | ok               |

## XRP-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -15.32%  | -77.92%            | -37.30% |     0.03 |       74 | 57.09%     | ok               |
|          15 | -19.36%  | -77.92%            | -38.27% |    -0.02 |       77 | 61.88%     | ok               |
|          35 | -21.47%  | -77.92%            | -36.96% |    -0.1  |       76 | 45.02%     | ok               |
|          45 | -25.46%  | -77.92%            | -32.85% |    -0.21 |       60 | 30.46%     | ok               |
|          30 | -30.49%  | -77.92%            | -39.25% |    -0.23 |       71 | 50.57%     | ok               |

## YFI-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -41.70%  | -76.89%            | -57.34% |    -0.45 |       80 | 48.08%     | ok               |
|          15 | -51.66%  | -76.89%            | -65.20% |    -0.59 |       86 | 58.62%     | ok               |
|          20 | -51.68%  | -76.89%            | -67.53% |    -0.64 |       82 | 52.87%     | ok               |
|          30 | -48.27%  | -76.89%            | -54.71% |    -0.68 |       76 | 42.15%     | ok               |
|          35 | -50.88%  | -76.89%            | -51.88% |    -0.82 |       68 | 36.97%     | ok               |

## ZEC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 170.32%  | 1517.36%           | -31.64% |     1.01 |       44 | 26.82%     | ok               |
|          50 | 145.10%  | 1517.36%           | -41.34% |     0.95 |       38 | 23.18%     | ok               |
|          40 | 101.98%  | 1517.36%           | -54.22% |     0.79 |       50 | 29.69%     | ok               |
|          35 | 51.72%   | 1517.36%           | -52.46% |     0.6  |       54 | 31.42%     | ok               |
|          30 | 38.59%   | 1517.36%           | -56.50% |     0.55 |       56 | 34.10%     | ok               |
