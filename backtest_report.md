# Market Tracker Backtest Report

_Generated: 2026-12-04T01:13:23+00:00_

## Data Sources

- Crypto: Kraken -> Coinbase -> CoinGecko OHLC -> CoinPaprika fallback chain.
- Stocks / ETFs / indices: Stooq -> Yahoo Finance fallback chain.
- Data rows are generated from real market APIs. Mock OHLCV rows are not generated.

## Data Freshness

- Rows: **92,729**
- Symbols: **161**
- Date range: **2024-07-15** to **2026-12-04**

## Latest Signals

| symbol     | date                |         close |   composite_score | signal   | data_source   |
|:-----------|:--------------------|--------------:|------------------:|:---------|:--------------|
| ALGO-USD   | 2026-12-04 00:00:00 |     0.09616   |         31.3333   | LONG     | Kraken API    |
| BLK        | 2026-12-02 00:00:00 |  1167.61      |         34.4167   | LONG     | Yahoo Finance |
| COP        | 2026-12-02 00:00:00 |   140.68      |         49.4167   | LONG     | Yahoo Finance |
| COST       | 2026-12-02 00:00:00 |  1090.29      |         38.5833   | LONG     | Yahoo Finance |
| CVX        | 2026-12-02 00:00:00 |   215.67      |         49.4167   | LONG     | Yahoo Finance |
| DIS        | 2026-12-02 00:00:00 |   131.35      |         73.5833   | LONG     | Yahoo Finance |
| DXY-INDEX  | 2026-12-03 00:00:00 |   105.143     |         81.7204   | LONG     | Yahoo Finance |
| GE         | 2026-12-02 00:00:00 |   338.16      |         39        | LONG     | Yahoo Finance |
| IBM        | 2026-12-03 00:00:00 |   274.67      |         86.3333   | LONG     | Yahoo Finance |
| MCD        | 2026-12-02 00:00:00 |   278.6       |         34.5      | LONG     | Yahoo Finance |
| NEAR-USD   | 2026-12-04 00:00:00 |     3.481     |         46.0833   | LONG     | Kraken API    |
| PG         | 2026-12-02 00:00:00 |   174.32      |         61.5833   | LONG     | Yahoo Finance |
| T          | 2026-12-02 00:00:00 |    23.05      |         38.5      | LONG     | Yahoo Finance |
| TGT        | 2026-12-02 00:00:00 |   176.26      |         79.0833   | LONG     | Yahoo Finance |
| UPS        | 2026-12-02 00:00:00 |   117.76      |         51.5833   | LONG     | Yahoo Finance |
| XLB        | 2026-12-02 00:00:00 |    51.56      |         32        | LONG     | Yahoo Finance |
| XLE        | 2026-12-02 00:00:00 |    63.64      |         49.4167   | LONG     | Yahoo Finance |
| XLF        | 2026-12-02 00:00:00 |    57.21      |         44.0833   | LONG     | Yahoo Finance |
| XLY        | 2026-12-02 00:00:00 |   121.36      |         59.8333   | LONG     | Yahoo Finance |
| ZEC-USD    | 2026-12-04 00:00:00 |   947.14      |         43.4167   | LONG     | Kraken API    |
| AAPL       | 2026-12-03 00:00:00 |   346.85      |         -4.33333  | NEUTRAL  | Yahoo Finance |
| AAVE-USD   | 2026-12-04 00:00:00 |    93.09      |        -19        | NEUTRAL  | Kraken API    |
| ABBV       | 2026-12-02 00:00:00 |   286.2       |          3.66667  | NEUTRAL  | Yahoo Finance |
| ADA-USD    | 2026-12-04 00:00:00 |     0.141518  |        -17        | NEUTRAL  | Kraken API    |
| ADBE       | 2026-12-03 00:00:00 |   217.81      |        -51        | NEUTRAL  | Yahoo Finance |
| AGG        | 2026-12-02 00:00:00 |    95.21      |        -52.1667   | NEUTRAL  | Yahoo Finance |
| AMAT       | 2026-12-02 00:00:00 |   331.23      |        -55.6667   | NEUTRAL  | Yahoo Finance |
| AMD        | 2026-12-03 00:00:00 |   490.43      |          0.833333 | NEUTRAL  | Yahoo Finance |
| AMGN       | 2026-12-02 00:00:00 |   482.4       |         58.3333   | NEUTRAL  | Yahoo Finance |
| AMZN       | 2026-12-03 00:00:00 |   258.78      |         36        | NEUTRAL  | Yahoo Finance |
| APT-USD    | 2026-12-04 00:00:00 |     0.3813    |        -12.3333   | NEUTRAL  | Kraken API    |
| ARB-USD    | 2026-12-04 00:00:00 |     0.121     |         -1.33333  | NEUTRAL  | Kraken API    |
| ARKK       | 2026-12-02 00:00:00 |    74.79      |          3.16667  | NEUTRAL  | Yahoo Finance |
| ATOM-USD   | 2026-12-04 00:00:00 |     1.1164    |        -18.6667   | NEUTRAL  | Kraken API    |
| AVAX-USD   | 2026-12-04 00:00:00 |     6.27      |        -17        | NEUTRAL  | Kraken API    |
| AVGO       | 2026-12-03 00:00:00 |   344.08      |         -6.41667  | NEUTRAL  | Yahoo Finance |
| BA         | 2026-12-02 00:00:00 |   172.9       |         -9.75     | NEUTRAL  | Yahoo Finance |
| BCH-USD    | 2026-12-04 00:00:00 |   207.64      |          0.666667 | NEUTRAL  | Kraken API    |
| BND        | 2026-12-02 00:00:00 |    70.64      |        -58.8333   | NEUTRAL  | Yahoo Finance |
| BONK-USD   | 2026-12-04 00:00:00 |     2.071e-06 |        -17        | NEUTRAL  | Kraken API    |
| C          | 2026-12-02 00:00:00 |   119.17      |        -25.75     | NEUTRAL  | Yahoo Finance |
| CAT        | 2026-12-02 00:00:00 |   586.16      |        -13.4167   | NEUTRAL  | Yahoo Finance |
| CL         | 2026-12-02 00:00:00 |    98.58      |         41.1667   | NEUTRAL  | Yahoo Finance |
| CMCSA      | 2026-12-02 00:00:00 |    25.29      |         10.8333   | NEUTRAL  | Yahoo Finance |
| COMP-USD   | 2026-12-04 00:00:00 |    17.77      |          2.66667  | NEUTRAL  | Kraken API    |
| CRV-USD    | 2026-12-04 00:00:00 |     0.16229   |        -28.75     | NEUTRAL  | Kraken API    |
| CSCO       | 2026-12-03 00:00:00 |   109.06      |         42.4167   | NEUTRAL  | Yahoo Finance |
| DASH-USD   | 2026-12-04 00:00:00 |    32.192     |        -19        | NEUTRAL  | Kraken API    |
| DBC        | 2026-12-02 00:00:00 |    30.2       |          2        | NEUTRAL  | Yahoo Finance |
| DE         | 2026-12-02 00:00:00 |   645.51      |        -20.75     | NEUTRAL  | Yahoo Finance |
| DIA        | 2026-12-02 00:00:00 |   512.61      |          4        | NEUTRAL  | Yahoo Finance |
| DOGE-USD   | 2026-12-04 00:00:00 |     0.0569321 |         -2.83333  | NEUTRAL  | Kraken API    |
| DOT-USD    | 2026-12-04 00:00:00 |     0.6397    |        -17        | NEUTRAL  | Kraken API    |
| EEM        | 2026-12-02 00:00:00 |    59.96      |        -17.25     | NEUTRAL  | Yahoo Finance |
| EFA        | 2026-12-02 00:00:00 |   101.86      |        -17.5      | NEUTRAL  | Yahoo Finance |
| EOG        | 2026-12-02 00:00:00 |   153.42      |         27.8333   | NEUTRAL  | Yahoo Finance |
| ETC-USD    | 2026-12-04 00:00:00 |     5.351     |         -9.5      | NEUTRAL  | Kraken API    |
| ETH-USD    | 2026-12-04 00:00:00 |  1611.94      |        -14        | NEUTRAL  | Kraken API    |
| EWJ        | 2026-12-02 00:00:00 |    91.22      |         21        | NEUTRAL  | Yahoo Finance |
| FET-USD    | 2026-12-04 00:00:00 |     0.1194    |         -4.83333  | NEUTRAL  | Kraken API    |
| FIL-USD    | 2026-12-04 00:00:00 |     0.5016    |        -19        | NEUTRAL  | Kraken API    |
| GDX        | 2026-12-02 00:00:00 |    79.58      |        -25.25     | NEUTRAL  | Yahoo Finance |
| GDXJ       | 2026-12-02 00:00:00 |    95.81      |        -28.75     | NEUTRAL  | Yahoo Finance |
| GOOGL      | 2026-12-03 00:00:00 |   291.71      |        -17.1667   | NEUTRAL  | Yahoo Finance |
| GRT-USD    | 2026-12-04 00:00:00 |     0.01549   |        -28.25     | NEUTRAL  | Kraken API    |
| HBAR-USD   | 2026-12-04 00:00:00 |     0.05059   |        -17        | NEUTRAL  | Kraken API    |
| HD         | 2026-12-02 00:00:00 |   356.33      |         37        | NEUTRAL  | Yahoo Finance |
| HON        | 2026-12-02 00:00:00 |   236.28      |         50.5      | NEUTRAL  | Yahoo Finance |
| ICP-USD    | 2026-12-04 00:00:00 |     1.871     |        -30.25     | NEUTRAL  | Kraken API    |
| IEF        | 2026-12-02 00:00:00 |    90.41      |        -52.1667   | NEUTRAL  | Yahoo Finance |
| IEMG       | 2026-12-02 00:00:00 |    73.07      |        -17.25     | NEUTRAL  | Yahoo Finance |
| INJ-USD    | 2026-12-04 00:00:00 |     6.258     |        -26.5      | NEUTRAL  | Kraken API    |
| INTC       | 2026-12-03 00:00:00 |    63.06      |         -4.58333  | NEUTRAL  | Yahoo Finance |
| ITA        | 2026-12-02 00:00:00 |    72.71      |          8.16667  | NEUTRAL  | Yahoo Finance |
| IWM        | 2026-12-02 00:00:00 |   276.97      |         16        | NEUTRAL  | Yahoo Finance |
| JNJ        | 2026-12-02 00:00:00 |   267.53      |        -30.8333   | NEUTRAL  | Yahoo Finance |
| JPM        | 2026-12-02 00:00:00 |   325.1       |        -27.8333   | NEUTRAL  | Yahoo Finance |
| KO         | 2026-12-02 00:00:00 |    94.58      |          9.16667  | NEUTRAL  | Yahoo Finance |
| LDO-USD    | 2026-12-04 00:00:00 |     0.2258    |        -19        | NEUTRAL  | Kraken API    |
| LIN        | 2026-12-02 00:00:00 |   523.16      |         12.3333   | NEUTRAL  | Yahoo Finance |
| LINK-USD   | 2026-12-04 00:00:00 |     8.66254   |         -2.83333  | NEUTRAL  | Kraken API    |
| LLY        | 2026-12-02 00:00:00 |  1410.55      |         36.6667   | NEUTRAL  | Yahoo Finance |
| LTC-USD    | 2026-12-04 00:00:00 |    40.17      |         -9.5      | NEUTRAL  | Kraken API    |
| META       | 2026-12-03 00:00:00 |   627.51      |          3.25     | NEUTRAL  | Yahoo Finance |
| MPC        | 2026-12-02 00:00:00 |   378.74      |         13.8333   | NEUTRAL  | Yahoo Finance |
| MRK        | 2026-12-02 00:00:00 |   142.72      |         10        | NEUTRAL  | Yahoo Finance |
| NEM        | 2026-12-02 00:00:00 |   108.26      |        -25        | NEUTRAL  | Yahoo Finance |
| NKE        | 2026-12-02 00:00:00 |    35.46      |        -44.8333   | NEUTRAL  | Yahoo Finance |
| NOW        | 2026-12-03 00:00:00 |    87.75      |        -24.5      | NEUTRAL  | Yahoo Finance |
| OP-USD     | 2026-12-04 00:00:00 |     0.07344   |         -6.83333  | NEUTRAL  | Kraken API    |
| OXY        | 2026-12-02 00:00:00 |    56.08      |          1        | NEUTRAL  | Yahoo Finance |
| PEP        | 2026-12-02 00:00:00 |   141.37      |        -16.0833   | NEUTRAL  | Yahoo Finance |
| PEPE-USD   | 2026-12-04 00:00:00 |     3.33e-06  |        -13.5      | NEUTRAL  | Kraken API    |
| PFE        | 2026-12-02 00:00:00 |    28.61      |        -15.6667   | NEUTRAL  | Yahoo Finance |
| PM         | 2026-12-02 00:00:00 |   185.55      |         -9.33333  | NEUTRAL  | Yahoo Finance |
| QCOM       | 2026-12-03 00:00:00 |   169.03      |        -10        | NEUTRAL  | Yahoo Finance |
| QQQ        | 2026-12-02 00:00:00 |   666.26      |        -13        | NEUTRAL  | Yahoo Finance |
| RENDER-USD | 2026-12-04 00:00:00 |     1.231     |        -28.25     | NEUTRAL  | Kraken API    |
| RTX        | 2026-12-02 00:00:00 |   203.76      |         53.0833   | NEUTRAL  | Yahoo Finance |
| SBUX       | 2026-12-02 00:00:00 |   110.01      |         27        | NEUTRAL  | Yahoo Finance |
| SCHW       | 2026-12-02 00:00:00 |    92.36      |        -40.6667   | NEUTRAL  | Yahoo Finance |
| SHIB-USD   | 2026-12-04 00:00:00 |     3.515e-06 |        -17        | NEUTRAL  | Kraken API    |
| SHY        | 2026-12-02 00:00:00 |    81.11      |        -53.25     | NEUTRAL  | Yahoo Finance |
| SKY-USD    | 2026-12-04 00:00:00 |     0.04813   |         -7.33333  | NEUTRAL  | Kraken API    |
| SLB        | 2026-12-02 00:00:00 |    49.91      |         22.9167   | NEUTRAL  | Yahoo Finance |
| SNX-USD    | 2026-12-04 00:00:00 |     0.1359    |        -29.9167   | NEUTRAL  | Kraken API    |
| SOL-USD    | 2026-12-04 00:00:00 |    69.31      |        -10.3333   | NEUTRAL  | Kraken API    |
| SPY        | 2026-12-02 00:00:00 |   738.86      |         12.25     | NEUTRAL  | Yahoo Finance |
| SUSHI-USD  | 2026-12-04 00:00:00 |     0.1504    |          0.666667 | NEUTRAL  | Kraken API    |
| TIA-USD    | 2026-12-04 00:00:00 |     0.3053    |        -21        | NEUTRAL  | Kraken API    |
| TLT        | 2026-12-02 00:00:00 |    79.8       |        -48.8333   | NEUTRAL  | Yahoo Finance |
| TMO        | 2026-12-02 00:00:00 |   702.5       |         21.8333   | NEUTRAL  | Yahoo Finance |
| TMUS       | 2026-12-02 00:00:00 |   173.62      |         26.6667   | NEUTRAL  | Yahoo Finance |
| TSLA       | 2026-12-03 00:00:00 |   424.76      |         53.8333   | NEUTRAL  | Yahoo Finance |
| TXN        | 2026-12-03 00:00:00 |   294.63      |          8.5      | NEUTRAL  | Yahoo Finance |
| UNI-USD    | 2026-12-04 00:00:00 |     4.5511    |        -10.3333   | NEUTRAL  | Kraken API    |
| USO        | 2026-12-02 00:00:00 |   145.46      |         24.4167   | NEUTRAL  | Yahoo Finance |
| VEA        | 2026-12-02 00:00:00 |    68.19      |        -17.5      | NEUTRAL  | Yahoo Finance |
| VIXY       | 2026-12-02 00:00:00 |    18.24      |        -37.6667   | NEUTRAL  | Yahoo Finance |
| VNQ        | 2026-12-02 00:00:00 |    95.42      |         25.8333   | NEUTRAL  | Yahoo Finance |
| VTI        | 2026-12-02 00:00:00 |   364.51      |         12.25     | NEUTRAL  | Yahoo Finance |
| VWO        | 2026-12-02 00:00:00 |    55.04      |        -13.5      | NEUTRAL  | Yahoo Finance |
| VZ         | 2026-12-02 00:00:00 |    47.82      |         43.6667   | NEUTRAL  | Yahoo Finance |
| WFC        | 2026-12-02 00:00:00 |    81.86      |        -29.8333   | NEUTRAL  | Yahoo Finance |
| WIF-USD    | 2026-12-04 00:00:00 |     0.1363    |          0.666667 | NEUTRAL  | Kraken API    |
| WMT        | 2026-12-02 00:00:00 |   126.64      |         -6.16667  | NEUTRAL  | Yahoo Finance |
| XBI        | 2026-12-02 00:00:00 |   164.29      |         54.3333   | NEUTRAL  | Yahoo Finance |
| XLC        | 2026-12-02 00:00:00 |   110.57      |         39.4167   | NEUTRAL  | Yahoo Finance |
| XLI        | 2026-12-02 00:00:00 |   170.88      |         31.75     | NEUTRAL  | Yahoo Finance |
| XLP        | 2026-12-02 00:00:00 |    91.67      |         47.3333   | NEUTRAL  | Yahoo Finance |
| XLU        | 2026-12-02 00:00:00 |    44.5       |         44.3333   | NEUTRAL  | Yahoo Finance |
| XLV        | 2026-12-02 00:00:00 |   183.84      |         27.6667   | NEUTRAL  | Yahoo Finance |
| XOM        | 2026-12-02 00:00:00 |   163.06      |         -2.5      | NEUTRAL  | Yahoo Finance |
| XRP-USD    | 2026-12-04 00:00:00 |     0.8624    |        -20.6667   | NEUTRAL  | Kraken API    |
| YFI-USD    | 2026-12-04 00:00:00 |  1534.5       |        -16.6667   | NEUTRAL  | Kraken API    |
| BAC        | 2026-12-02 00:00:00 |    48.5       |        -39.9167   | SHORT    | Yahoo Finance |
| BITO       | 2026-12-02 00:00:00 |    15.77      |        -52.1667   | SHORT    | Yahoo Finance |
| BTC-USD    | 2026-12-04 00:00:00 | 52937.5       |        -37.3333   | SHORT    | Kraken API    |
| CRM        | 2026-12-03 00:00:00 |   182.88      |        -39.8333   | SHORT    | Yahoo Finance |
| FCX        | 2026-12-02 00:00:00 |    53.09      |        -44.75     | SHORT    | Yahoo Finance |
| FXI        | 2026-12-02 00:00:00 |    31.76      |        -59.1667   | SHORT    | Yahoo Finance |
| GLD        | 2026-12-02 00:00:00 |   335.41      |        -53.5833   | SHORT    | Yahoo Finance |
| GS         | 2026-12-02 00:00:00 |   846.95      |        -51.25     | SHORT    | Yahoo Finance |
| HYG        | 2026-12-02 00:00:00 |    76.33      |        -50.0833   | SHORT    | Yahoo Finance |
| IBIT       | 2026-12-02 00:00:00 |    33.72      |        -52.1667   | SHORT    | Yahoo Finance |
| INTU       | 2026-12-03 00:00:00 |   272.51      |        -51.5833   | SHORT    | Yahoo Finance |
| LRCX       | 2026-12-02 00:00:00 |   199.11      |        -48.4167   | SHORT    | Yahoo Finance |
| MS         | 2026-12-02 00:00:00 |   174.79      |        -53.25     | SHORT    | Yahoo Finance |
| MSFT       | 2026-12-03 00:00:00 |   467.11      |        -44.3333   | SHORT    | Yahoo Finance |
| MU         | 2026-12-02 00:00:00 |   719.51      |        -37        | SHORT    | Yahoo Finance |
| NFLX       | 2026-12-03 00:00:00 |    59.78      |        -38.25     | SHORT    | Yahoo Finance |
| NVDA       | 2026-12-03 00:00:00 |   150.57      |        -41.25     | SHORT    | Yahoo Finance |
| ORCL       | 2026-12-03 00:00:00 |   107.69      |        -41.9167   | SHORT    | Yahoo Finance |
| POL-USD    | 2026-12-04 00:00:00 |     0.06862   |        -35.3333   | SHORT    | Kraken API    |
| SLV        | 2026-12-02 00:00:00 |    40.25      |        -42.25     | SHORT    | Yahoo Finance |
| SMH        | 2026-12-02 00:00:00 |   455.42      |        -40.75     | SHORT    | Yahoo Finance |
| SOXX       | 2026-12-02 00:00:00 |   141.16      |        -36.75     | SHORT    | Yahoo Finance |
| TRX-USD    | 2026-12-04 00:00:00 |     0.282425  |        -57.8333   | SHORT    | Kraken API    |
| UNH        | 2026-12-02 00:00:00 |   359.25      |        -38.3333   | SHORT    | Yahoo Finance |
| XLK        | 2026-12-02 00:00:00 |   164.07      |        -31        | SHORT    | Yahoo Finance |
| XLM-USD    | 2026-12-04 00:00:00 |     0.11741   |        -36.6667   | SHORT    | Kraken API    |

## Edge Summary

- Symbols with trades: **161** of 161
- Beat buy-and-hold: **37.89%** of traded symbols
- Positive return: **33.54%** of traded symbols
- Median strategy return: **-8.70%** (benchmark **16.50%**)
- Median excess vs benchmark: **-22.58%**
- Median Sharpe: **-0.06**
- Median exposure: **45.00%**

> Edge is real only if both _beat buy-and-hold_ and _median excess_ are convincingly positive across many symbols. Treat a single high-return symbol as noise.

## Portfolio Backtest

Actual capital-allocation books (not per-symbol averages). Benchmarks: `equal_weight_buyhold` (whole tracked universe), `spy_buyhold` (100% SPY), and `sixty_forty` (60% SPY / 40% AGG). `high_conf_voltarget` inverse-vol-weights the HIGH-confidence book; `conviction_long_short` is market-neutral. Judge on **Sharpe** and **max_drawdown** out-of-sample, not raw return: a fully-invested long book wins on return in a bull market but carries all the risk.

| strategy              | scope         | ann_return   | ann_vol   |   sharpe | max_drawdown   | total_return   |   avg_gross_exposure |
|:----------------------|:--------------|:-------------|:----------|---------:|:---------------|:---------------|---------------------:|
| equal_weight_buyhold  | full          | 3.64%        | 27.77%    |     0.13 | -39.53%        | -0.67%         |                 1    |
| equal_weight_buyhold  | out_of_sample | 18.35%       | 26.13%    |     0.7  | -24.61%        | 17.23%         |                 1    |
| all_signals_ew        | full          | -9.98%       | 23.69%    |    -0.42 | -50.59%        | -32.16%        |                 1    |
| all_signals_ew        | out_of_sample | -5.30%       | 21.71%    |    -0.24 | -22.66%        | -7.81%         |                 1    |
| high_conf_ew          | full          | -6.15%       | 29.65%    |    -0.21 | -45.11%        | -27.31%        |                 0.89 |
| high_conf_ew          | out_of_sample | 10.43%       | 25.35%    |     0.41 | -27.61%        | 7.98%          |                 0.89 |
| high_conf_voltarget   | full          | -8.59%       | 26.33%    |    -0.33 | -39.74%        | -30.55%        |                 0.89 |
| high_conf_voltarget   | out_of_sample | 3.70%        | 20.15%    |     0.18 | -23.45%        | 1.78%          |                 0.89 |
| conviction_long_short | full          | -14.48%      | 21.72%    |    -0.67 | -50.84%        | -40.05%        |                 0.96 |
| conviction_long_short | out_of_sample | -4.90%       | 17.17%    |    -0.29 | -21.94%        | -6.55%         |                 0.96 |
| spy_buyhold           | full          | -0.03%       | 14.22%    |    -0    | -19.00%        | -3.07%         |                 0.79 |
| spy_buyhold           | out_of_sample | -6.62%       | 11.40%    |    -0.58 | -15.66%        | -7.44%         |                 0.79 |
| sixty_forty           | full          | -0.58%       | 8.88%     |    -0.06 | -11.86%        | -2.89%         |                 0.79 |
| sixty_forty           | out_of_sample | -5.77%       | 7.36%     |    -0.78 | -10.34%        | -6.22%         |                 0.79 |

## Walk-Forward Robustness

Each book measured across contiguous time folds (each a different regime). A book has durable edge only if `mean_sharpe` is positive, `min_sharpe` isn't deeply negative, and `pct_positive_folds` is high — a single great fold doesn't count. `fold_sharpes` lists each fold oldest-to-newest.

| strategy              |   n_folds |   mean_sharpe |   median_sharpe |   min_sharpe | pct_positive_folds   | mean_return   | fold_sharpes                 |
|:----------------------|----------:|--------------:|----------------:|-------------:|:---------------------|:--------------|:-----------------------------|
| equal_weight_buyhold  |         5 |          0.3  |            0.25 |        -0.72 | 80.00%               | 0.46%         | 1.02;0.78;-0.72;0.25;0.17    |
| all_signals_ew        |         5 |         -0.61 |           -0.7  |        -1.96 | 20.00%               | -7.17%        | -1.96;-0.70;-0.72;-0.16;0.50 |
| high_conf_ew          |         5 |         -0.15 |            0.14 |        -2.16 | 80.00%               | -4.92%        | 0.88;-2.16;0.11;0.31;0.14    |
| high_conf_voltarget   |         5 |         -0.32 |            0.11 |        -2.45 | 60.00%               | -6.07%        | 1.03;-2.45;0.11;0.23;-0.51   |
| conviction_long_short |         5 |         -0.66 |           -0.68 |        -2.34 | 20.00%               | -8.97%        | -2.34;-0.68;-0.23;-1.24;1.19 |
| spy_buyhold           |         5 |         -0.14 |           -0.17 |        -1.53 | 40.00%               | -0.45%        | 0.84;0.42;-0.17;-0.26;-1.53  |
| sixty_forty           |         5 |         -0.22 |           -0.13 |        -1.75 | 40.00%               | -0.50%        | 0.80;0.45;-0.13;-0.45;-1.75  |

## Strategy Comparison

Each decision rule backtested over the same data. `out_of_sample` is the most recent ~35% of each symbol's history (unseen tail). A rule has real edge only if `median_excess` and `beat_benchmark_pct` stay positive out-of-sample, not just full-sample.

| strategy        | scope         |   symbols | beat_benchmark_pct   | positive_pct   | median_return   | median_benchmark   | median_excess   |   median_sharpe |   total_trades |
|:----------------|:--------------|----------:|:---------------------|:---------------|:----------------|:-------------------|:----------------|----------------:|---------------:|
| trend           | full          |       161 | 37.89%               | 33.54%         | -8.70%          | 16.50%             | -22.58%         |           -0.06 |          11354 |
| trend           | out_of_sample |       161 | 42.24%               | 45.34%         | -1.01%          | 0.40%              | -2.75%          |            0.04 |           3916 |
| mean_reversion  | full          |       159 | 42.14%               | 48.43%         | -0.13%          | 16.50%             | -15.01%         |           -0.02 |           1312 |
| mean_reversion  | out_of_sample |       133 | 51.88%               | 57.89%         | 0.41%           | -0.11%             | 1.13%           |            0.54 |            450 |
| regime_adaptive | full          |       161 | 36.65%               | 33.54%         | -8.70%          | 16.50%             | -21.99%         |           -0.04 |          11623 |
| regime_adaptive | out_of_sample |       161 | 41.61%               | 47.83%         | -0.37%          | 0.40%              | -2.76%          |            0.05 |           4025 |

## Signal Calibration

Realized forward return in the signal's direction, grouped by confidence. HIGH should outrank LOW for the confidence score to be meaningful.

| confidence_level   |   horizon |     n | mean_return   | median_return   | win_rate   |
|:-------------------|----------:|------:|:--------------|:----------------|:-----------|
| HIGH               |         5 |  7514 | 0.18%         | 0.06%           | 51.00%     |
| MEDIUM             |         5 | 29771 | 0.14%         | 0.07%           | 50.85%     |
| LOW                |         5 |  3707 | -0.17%        | -0.22%          | 47.88%     |
| ALL                |         5 | 40992 | 0.11%         | 0.05%           | 50.61%     |
| HIGH               |        10 |  7472 | 0.54%         | 0.11%           | 51.34%     |
| MEDIUM             |        10 | 29508 | 0.38%         | 0.13%           | 51.09%     |
| LOW                |        10 |  3658 | -0.29%        | -0.13%          | 48.80%     |
| ALL                |        10 | 40638 | 0.35%         | 0.11%           | 50.93%     |
| HIGH               |        20 |  7300 | 1.23%         | 0.30%           | 52.48%     |
| MEDIUM             |        20 | 28782 | 1.20%         | 0.64%           | 53.61%     |
| LOW                |        20 |  3579 | 0.09%         | -0.27%          | 48.78%     |
| ALL                |        20 | 39661 | 1.11%         | 0.51%           | 52.97%     |

## Backtest Summary

### Data Quality / Signal Availability

- **ok**: 161 symbols

| symbol     |   trades | return   | benchmark_return   | mdd     |   sharpe | exposure   | skipped_reason   |
|:-----------|---------:|:---------|:-------------------|:--------|---------:|:-----------|:-----------------|
| AAPL       |       67 | -15.87%  | 47.97%             | -20.65% |    -0.25 | 45.92%     | ok               |
| AAVE-USD   |       73 | -44.55%  | -64.21%            | -68.78% |    -0.33 | 43.87%     | ok               |
| ABBV       |       64 | -14.99%  | 70.33%             | -30.52% |    -0.27 | 49.00%     | ok               |
| ADA-USD    |       74 | -22.82%  | -73.90%            | -52.70% |    -0.06 | 48.28%     | ok               |
| ADBE       |       72 | -5.39%   | -61.50%            | -31.20% |     0.05 | 53.08%     | ok               |
| AGG        |       63 | -6.99%   | -2.90%             | -10.20% |    -1.06 | 35.00%     | ok               |
| ALGO-USD   |       82 | -11.20%  | -43.84%            | -39.38% |     0.08 | 41.19%     | ok               |
| AMAT       |       73 | -37.18%  | 34.89%             | -55.49% |    -0.27 | 50.67%     | ok               |
| AMD        |       56 | 21.32%   | 172.72%            | -38.64% |     0.41 | 36.27%     | ok               |
| AMGN       |       65 | -14.57%  | 46.12%             | -34.19% |    -0.24 | 52.67%     | ok               |
| AMZN       |       86 | -58.56%  | 34.28%             | -59.14% |    -1.73 | 38.10%     | ok               |
| APT-USD    |       76 | -14.88%  | -91.51%            | -57.67% |     0.11 | 42.34%     | ok               |
| ARB-USD    |       75 | 4.93%    | -63.05%            | -43.39% |     0.32 | 44.06%     | ok               |
| ARKK       |       87 | -33.33%  | 56.79%             | -38.61% |    -0.48 | 45.67%     | ok               |
| ATOM-USD   |       78 | -62.03%  | -71.60%            | -65.82% |    -1.01 | 44.06%     | ok               |
| AVAX-USD   |       64 | -33.20%  | -63.35%            | -48.46% |    -0.28 | 39.66%     | ok               |
| AVGO       |       66 | -13.26%  | 100.72%            | -44.82% |     0    | 37.94%     | ok               |
| BA         |       61 | 19.85%   | -3.47%             | -24.47% |     0.43 | 54.17%     | ok               |
| BAC        |       82 | -6.80%   | 15.78%             | -22.83% |    -0.11 | 49.33%     | ok               |
| BCH-USD    |       80 | -2.91%   | -58.51%            | -54.04% |     0.18 | 49.23%     | ok               |
| BITO       |       81 | -6.27%   | -64.50%            | -37.35% |     0.09 | 41.67%     | ok               |
| BLK        |       79 | -12.12%  | 41.88%             | -26.90% |    -0.26 | 45.83%     | ok               |
| BND        |       72 | -8.14%   | -2.90%             | -11.27% |    -1.23 | 35.67%     | ok               |
| BONK-USD   |       68 | 62.72%   | -84.85%            | -52.57% |     0.7  | 45.02%     | ok               |
| BTC-USD    |       77 | 12.57%   | -49.92%            | -25.52% |     0.34 | 54.41%     | ok               |
| C          |       81 | -37.89%  | 82.94%             | -40.14% |    -0.85 | 46.33%     | ok               |
| CAT        |       68 | 30.41%   | 69.52%             | -21.87% |     0.53 | 52.50%     | ok               |
| CL         |       60 | 6.57%    | 1.37%              | -14.32% |     0.26 | 39.17%     | ok               |
| CMCSA      |       86 | -35.90%  | -30.70%            | -45.88% |    -0.85 | 45.67%     | ok               |
| COMP-USD   |       91 | -40.86%  | -57.14%            | -52.17% |    -0.31 | 48.66%     | ok               |
| COP        |       70 | -13.29%  | 22.79%             | -38.80% |    -0.14 | 44.50%     | ok               |
| COST       |       58 | 3.12%    | 28.46%             | -31.32% |     0.16 | 42.17%     | ok               |
| CRM        |       68 | -14.27%  | -27.68%            | -35.25% |    -0.09 | 48.09%     | ok               |
| CRV-USD    |       70 | 79.92%   | -67.59%            | -46.60% |     0.82 | 38.31%     | ok               |
| CSCO       |       68 | -0.64%   | 130.08%            | -29.91% |     0.11 | 51.75%     | ok               |
| CVX        |       70 | -13.02%  | 36.47%             | -25.80% |    -0.26 | 44.83%     | ok               |
| DASH-USD   |       57 | -6.86%   | 67.19%             | -64.43% |     0.34 | 29.12%     | ok               |
| DBC        |       66 | -8.70%   | 30.62%             | -24.10% |    -0.22 | 37.33%     | ok               |
| DE         |       74 | -9.41%   | 73.68%             | -18.63% |    -0.1  | 43.83%     | ok               |
| DIA        |       72 | -12.90%  | 27.40%             | -16.20% |    -0.69 | 41.33%     | ok               |
| DIS        |       62 | 15.87%   | 35.59%             | -28.33% |     0.41 | 49.17%     | ok               |
| DOGE-USD   |       66 | -14.06%  | -63.91%            | -60.39% |     0.05 | 46.17%     | ok               |
| DOT-USD    |       74 | -53.86%  | -80.52%            | -67.54% |    -0.54 | 40.61%     | ok               |
| DXY-INDEX  |       40 | 0.83%    | -2.61%             | -5.13%  |     0.16 | 32.68%     | ok               |
| EEM        |       68 | -9.76%   | 36.15%             | -23.19% |    -0.2  | 42.00%     | ok               |
| EFA        |       66 | -13.57%  | 25.97%             | -13.96% |    -0.58 | 38.33%     | ok               |
| EOG        |       76 | -34.59%  | 15.66%             | -47.76% |    -0.77 | 43.50%     | ok               |
| ETC-USD    |       56 | 4.84%    | -66.37%            | -46.06% |     0.24 | 38.12%     | ok               |
| ETH-USD    |       59 | 153.77%  | -33.00%            | -30.11% |     1.32 | 49.23%     | ok               |
| EWJ        |       70 | -29.17%  | 28.37%             | -30.73% |    -0.99 | 38.67%     | ok               |
| FCX        |       69 | -20.36%  | 5.30%              | -46.21% |    -0.12 | 47.67%     | ok               |
| FET-USD    |       79 | -44.39%  | -82.10%            | -66.52% |    -0.23 | 45.79%     | ok               |
| FIL-USD    |       59 | 11.76%   | -77.19%            | -58.54% |     0.34 | 39.08%     | ok               |
| FXI        |       48 | -2.52%   | 19.35%             | -23.91% |     0.02 | 32.00%     | ok               |
| GDX        |       68 | -6.77%   | 109.70%            | -34.29% |     0.04 | 45.00%     | ok               |
| GDXJ       |       72 | -31.56%  | 102.43%            | -37.35% |    -0.34 | 44.67%     | ok               |
| GE         |       87 | -19.85%  | 111.93%            | -33.43% |    -0.27 | 50.33%     | ok               |
| GLD        |       54 | 8.91%    | 49.85%             | -16.27% |     0.29 | 46.83%     | ok               |
| GOOGL      |       59 | 63.16%   | 56.39%             | -15.14% |     1    | 48.09%     | ok               |
| GRT-USD    |       69 | 74.68%   | -80.59%            | -35.55% |     0.8  | 44.83%     | ok               |
| GS         |       70 | -4.73%   | 72.06%             | -21.94% |    -0    | 47.83%     | ok               |
| HBAR-USD   |       44 | -26.98%  | -50.95%            | -56.47% |    -0.33 | 41.72%     | ok               |
| HD         |       63 | 11.55%   | -0.59%             | -17.15% |     0.35 | 45.83%     | ok               |
| HON        |       85 | -28.02%  | 10.81%             | -33.32% |    -0.72 | 51.17%     | ok               |
| HYG        |       87 | -6.68%   | -2.13%             | -10.11% |    -0.75 | 39.17%     | ok               |
| IBIT       |       46 | 61.16%   | -11.29%            | -18.95% |     0.89 | 37.19%     | ok               |
| IBM        |       77 | -23.39%  | 50.19%             | -51.45% |    -0.24 | 50.08%     | ok               |
| ICP-USD    |       68 | 1.66%    | -60.12%            | -42.89% |     0.28 | 40.04%     | ok               |
| IEF        |       78 | -10.41%  | -4.48%             | -12.29% |    -1.37 | 35.50%     | ok               |
| IEMG       |       64 | -7.75%   | 32.23%             | -25.12% |    -0.15 | 42.17%     | ok               |
| INJ-USD    |       53 | -11.00%  | -38.37%            | -61.10% |     0.15 | 38.70%     | ok               |
| INTC       |       74 | 39.40%   | 82.99%             | -60.60% |     0.52 | 50.75%     | ok               |
| INTU       |       75 | -10.63%  | -58.60%            | -37.25% |    -0.03 | 46.26%     | ok               |
| ITA        |       70 | 0.41%    | 62.93%             | -22.43% |     0.09 | 46.83%     | ok               |
| IWM        |       56 | 10.94%   | 27.52%             | -8.62%  |     0.44 | 34.33%     | ok               |
| JNJ        |       64 | 8.54%    | 79.26%             | -17.51% |     0.34 | 47.83%     | ok               |
| JPM        |       79 | -31.22%  | 54.77%             | -33.37% |    -0.95 | 45.00%     | ok               |
| KO         |       54 | 24.52%   | 49.16%             | -8.64%  |     0.83 | 40.33%     | ok               |
| LDO-USD    |       70 | 77.62%   | -67.56%            | -52.89% |     0.77 | 49.43%     | ok               |
| LIN        |       72 | -5.95%   | 19.39%             | -20.61% |    -0.14 | 42.00%     | ok               |
| LINK-USD   |       70 | 25.67%   | -32.84%            | -35.01% |     0.47 | 43.49%     | ok               |
| LLY        |       82 | -39.91%  | 48.41%             | -53.61% |    -0.68 | 48.33%     | ok               |
| LRCX       |       82 | -21.35%  | 86.24%             | -57.90% |    -0.02 | 45.17%     | ok               |
| LTC-USD    |       65 | 43.73%   | -51.74%            | -31.79% |     0.64 | 50.96%     | ok               |
| MCD        |       77 | 2.41%    | 10.76%             | -22.20% |     0.14 | 42.00%     | ok               |
| META       |       74 | -38.28%  | 26.47%             | -45.07% |    -0.63 | 48.59%     | ok               |
| MPC        |       70 | 11.57%   | 127.18%            | -33.74% |     0.31 | 53.50%     | ok               |
| MRK        |       67 | -25.76%  | 11.40%             | -35.95% |    -0.51 | 44.00%     | ok               |
| MS         |       73 | -10.35%  | 66.06%             | -27.79% |    -0.17 | 47.50%     | ok               |
| MSFT       |       79 | -26.58%  | 2.90%              | -34.48% |    -0.59 | 48.59%     | ok               |
| MU         |       51 | 73.17%   | 449.79%            | -64.76% |     0.7  | 50.67%     | ok               |
| NEAR-USD   |       69 | 154.35%  | 70.55%             | -46.60% |     1.06 | 44.44%     | ok               |
| NEM        |       74 | -35.56%  | 128.64%            | -41.53% |    -0.45 | 48.67%     | ok               |
| NFLX       |       82 | -4.34%   | -8.93%             | -27.17% |     0.01 | 48.75%     | ok               |
| NKE        |       87 | -49.82%  | -50.27%            | -53.36% |    -0.91 | 45.50%     | ok               |
| NOW        |       77 | -3.75%   | -42.86%            | -42.66% |     0.17 | 51.08%     | ok               |
| NVDA       |       80 | -29.33%  | 39.29%             | -47.95% |    -0.17 | 55.97%     | ok               |
| OP-USD     |       68 | 10.21%   | -86.08%            | -56.46% |     0.33 | 36.97%     | ok               |
| ORCL       |       62 | 56.44%   | -24.73%            | -33.21% |     0.64 | 48.59%     | ok               |
| OXY        |       63 | 6.23%    | -9.55%             | -28.48% |     0.23 | 44.33%     | ok               |
| PEP        |       74 | 0.59%    | -13.73%            | -21.35% |     0.09 | 46.33%     | ok               |
| PEPE-USD   |       74 | -23.20%  | -64.02%            | -60.19% |     0.05 | 46.93%     | ok               |
| PFE        |       85 | -39.82%  | -1.68%             | -47.31% |    -1.24 | 38.17%     | ok               |
| PG         |       59 | -13.74%  | 5.92%              | -23.92% |    -0.44 | 38.50%     | ok               |
| PM         |       79 | -9.52%   | 76.60%             | -38.30% |    -0.13 | 47.83%     | ok               |
| POL-USD    |       85 | 5.98%    | -61.25%            | -46.25% |     0.28 | 49.04%     | ok               |
| QCOM       |       77 | -35.78%  | -18.81%            | -50.90% |    -0.37 | 40.10%     | ok               |
| QQQ        |       72 | -7.13%   | 34.29%             | -15.84% |    -0.09 | 42.33%     | ok               |
| RENDER-USD |       86 | -45.93%  | -59.99%            | -57.91% |    -0.33 | 45.79%     | ok               |
| RTX        |       73 | 19.29%   | 100.51%            | -16.99% |     0.48 | 53.17%     | ok               |
| SBUX       |       68 | -13.11%  | 51.22%             | -29.22% |    -0.18 | 40.50%     | ok               |
| SCHW       |       82 | -19.79%  | 23.03%             | -31.92% |    -0.43 | 48.50%     | ok               |
| SHIB-USD   |       77 | -30.11%  | -68.62%            | -54.82% |    -0.26 | 50.96%     | ok               |
| SHY        |       54 | -1.90%   | -1.04%             | -3.30%  |    -0.63 | 39.00%     | ok               |
| SKY-USD    |       87 | -45.15%  | -37.03%            | -63.94% |    -0.5  | 46.74%     | ok               |
| SLB        |       73 | -41.12%  | 4.07%              | -53.65% |    -0.8  | 49.00%     | ok               |
| SLV        |       66 | 47.00%   | 43.60%             | -37.05% |     0.65 | 44.00%     | ok               |
| SMH        |       50 | 42.23%   | 66.31%             | -33.97% |     0.65 | 42.17%     | ok               |
| SNX-USD    |       60 | -11.49%  | -75.42%            | -50.74% |     0.07 | 34.87%     | ok               |
| SOL-USD    |       72 | 3.41%    | -52.82%            | -45.52% |     0.27 | 59.20%     | ok               |
| SOXX       |       55 | 39.87%   | 62.76%             | -40.34% |     0.6  | 41.50%     | ok               |
| SPY        |       65 | -11.14%  | 31.58%             | -16.47% |    -0.35 | 45.33%     | ok               |
| SUSHI-USD  |       87 | -59.50%  | -73.64%            | -79.26% |    -0.66 | 44.25%     | ok               |
| T          |       68 | 54.18%   | 24.06%             | -17.01% |     0.96 | 56.33%     | ok               |
| TGT        |       60 | -0.57%   | 16.50%             | -32.83% |     0.09 | 39.33%     | ok               |
| TIA-USD    |       81 | -49.11%  | -77.31%            | -75.44% |    -0.28 | 43.68%     | ok               |
| TLT        |       72 | -22.07%  | -14.06%            | -24.39% |    -1.62 | 36.33%     | ok               |
| TMO        |       65 | 42.20%   | 28.97%             | -18.85% |     0.79 | 55.50%     | ok               |
| TMUS       |       74 | -5.56%   | -4.47%             | -33.05% |    -0.02 | 46.00%     | ok               |
| TRX-USD    |       58 | 26.13%   | 1.28%              | -21.91% |     0.78 | 51.53%     | ok               |
| TSLA       |       76 | -51.37%  | 68.13%             | -58.58% |    -0.56 | 39.93%     | ok               |
| TXN        |       83 | -30.14%  | 46.03%             | -46.56% |    -0.35 | 48.59%     | ok               |
| UNH        |       72 | 38.17%   | -30.29%            | -26.31% |     0.61 | 48.33%     | ok               |
| UNI-USD    |       76 | 18.92%   | -31.15%            | -59.65% |     0.43 | 50.96%     | ok               |
| UPS        |       73 | -34.45%  | -18.31%            | -41.37% |    -0.63 | 45.33%     | ok               |
| USO        |       71 | -11.87%  | 81.55%             | -41.99% |    -0.04 | 33.17%     | ok               |
| VEA        |       66 | -7.88%   | 33.42%             | -18.84% |    -0.29 | 41.50%     | ok               |
| VIXY       |      102 | -85.01%  | -55.47%            | -91.73% |    -1.15 | 32.33%     | ok               |
| VNQ        |       70 | -18.89%  | 8.37%              | -24.66% |    -0.78 | 40.33%     | ok               |
| VTI        |       71 | -19.72%  | 31.68%             | -20.96% |    -0.71 | 45.67%     | ok               |
| VWO        |       80 | -18.58%  | 21.99%             | -25.04% |    -0.6  | 41.00%     | ok               |
| VZ         |       84 | -26.21%  | 17.23%             | -31.67% |    -0.79 | 43.17%     | ok               |
| WFC        |       84 | -24.60%  | 41.80%             | -32.74% |    -0.47 | 46.83%     | ok               |
| WIF-USD    |       66 | -1.08%   | -82.59%            | -52.76% |     0.27 | 45.40%     | ok               |
| WMT        |       69 | 8.14%    | 81.93%             | -25.96% |     0.29 | 49.00%     | ok               |
| XBI        |       60 | -3.53%   | 64.45%             | -19.01% |    -0.01 | 37.33%     | ok               |
| XLB        |       64 | -11.99%  | 14.24%             | -22.70% |    -0.38 | 35.00%     | ok               |
| XLC        |       63 | -0.80%   | 27.65%             | -12.33% |     0.04 | 47.17%     | ok               |
| XLE        |       74 | -2.94%   | 38.51%             | -34.77% |     0.01 | 48.67%     | ok               |
| XLF        |       80 | -9.35%   | 33.05%             | -23.61% |    -0.27 | 49.33%     | ok               |
| XLI        |       80 | -10.32%  | 36.63%             | -18.27% |    -0.38 | 41.83%     | ok               |
| XLK        |       44 | 29.61%   | 40.10%             | -19.09% |     0.63 | 43.33%     | ok               |
| XLM-USD    |       71 | 5.53%    | -47.96%            | -54.74% |     0.28 | 50.57%     | ok               |
| XLP        |       61 | 17.17%   | 19.05%             | -8.04%  |     0.8  | 42.67%     | ok               |
| XLU        |       73 | -2.67%   | 28.00%             | -20.40% |    -0.07 | 42.00%     | ok               |
| XLV        |       76 | -22.09%  | 24.43%             | -23.05% |    -0.99 | 38.33%     | ok               |
| XLY        |       86 | -12.04%  | 26.90%             | -22.28% |    -0.3  | 46.67%     | ok               |
| XOM        |       59 | 4.26%    | 41.53%             | -20.29% |     0.19 | 37.50%     | ok               |
| XRP-USD    |       68 | 3.07%    | -60.30%            | -36.92% |     0.23 | 37.74%     | ok               |
| YFI-USD    |       76 | -40.62%  | -68.73%            | -55.32% |    -0.51 | 40.80%     | ok               |
| ZEC-USD    |       56 | 105.35%  | 2468.17%           | -56.50% |     0.8  | 34.87%     | ok               |

## AAPL Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -10.61%  | 47.97%             | -21.71% |    -0.11 |       76 | 50.75%     | ok               |
|          15 | -14.56%  | 47.97%             | -23.86% |    -0.19 |       85 | 58.24%     | ok               |
|          30 | -15.87%  | 47.97%             | -20.65% |    -0.25 |       67 | 45.92%     | ok               |
|          35 | -17.08%  | 47.97%             | -22.04% |    -0.29 |       67 | 44.59%     | ok               |
|          25 | -19.27%  | 47.97%             | -22.37% |    -0.32 |       77 | 48.09%     | ok               |

## AAVE-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -10.81%  | -64.21%            | -49.19% |     0.1  |       55 | 37.55%     | ok               |
|          35 | -15.41%  | -64.21%            | -53.37% |     0.06 |       61 | 41.57%     | ok               |
|          45 | -17.37%  | -64.21%            | -52.35% |    -0.01 |       58 | 31.80%     | ok               |
|          15 | -29.27%  | -64.21%            | -59.41% |    -0.04 |       78 | 56.90%     | ok               |
|          50 | -17.32%  | -64.21%            | -48.86% |    -0.04 |       50 | 24.33%     | ok               |

## ABBV Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 2.91%    | 70.33%             | -21.96% |     0.16 |       50 | 36.67%     | ok               |
|          20 | -10.91%  | 70.33%             | -28.48% |    -0.15 |       57 | 52.67%     | ok               |
|          25 | -11.32%  | 70.33%             | -30.04% |    -0.17 |       61 | 50.67%     | ok               |
|          30 | -14.99%  | 70.33%             | -30.52% |    -0.27 |       64 | 49.00%     | ok               |
|          40 | -14.70%  | 70.33%             | -27.87% |    -0.29 |       68 | 42.50%     | ok               |

## ADA-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 0.19%    | -73.90%            | -46.50% |     0.28 |       67 | 64.75%     | ok               |
|          35 | -9.76%   | -73.90%            | -44.07% |     0.11 |       64 | 42.34%     | ok               |
|          50 | -7.08%   | -73.90%            | -32.89% |     0.07 |       50 | 23.37%     | ok               |
|          40 | -13.64%  | -73.90%            | -41.68% |     0.03 |       58 | 37.55%     | ok               |
|          20 | -27.26%  | -73.90%            | -53.45% |    -0.03 |       87 | 58.05%     | ok               |

## ADBE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 10.63%   | -61.50%            | -29.07% |     0.29 |       54 | 57.24%     | ok               |
|          20 | -3.87%   | -61.50%            | -31.52% |     0.09 |       60 | 60.23%     | ok               |
|          30 | -5.39%   | -61.50%            | -31.20% |     0.05 |       72 | 53.08%     | ok               |
|          15 | -9.88%   | -61.50%            | -34.98% |    -0    |       67 | 62.06%     | ok               |
|          35 | -11.04%  | -61.50%            | -32.89% |    -0.06 |       76 | 44.76%     | ok               |

## AGG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -6.99%   | -2.90%             | -10.20% |    -1.06 |       63 | 35.00%     | ok               |
|          45 | -6.64%   | -2.90%             | -9.06%  |    -1.19 |       60 | 25.17%     | ok               |
|          35 | -8.34%   | -2.90%             | -11.19% |    -1.31 |       64 | 32.50%     | ok               |
|          50 | -6.05%   | -2.90%             | -8.12%  |    -1.36 |       62 | 18.33%     | ok               |
|          25 | -10.06%  | -2.90%             | -13.15% |    -1.5  |       75 | 38.00%     | ok               |

## ALGO-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -8.56%   | -43.84%            | -43.72% |     0.13 |       84 | 46.36%     | ok               |
|          30 | -11.20%  | -43.84%            | -39.38% |     0.08 |       82 | 41.19%     | ok               |
|          20 | -31.89%  | -43.84%            | -48.87% |    -0.16 |       81 | 49.43%     | ok               |
|          15 | -34.96%  | -43.84%            | -51.17% |    -0.2  |       83 | 52.87%     | ok               |
|          35 | -39.12%  | -43.84%            | -52.80% |    -0.41 |       72 | 35.44%     | ok               |

## AMAT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -32.76%  | 34.89%             | -53.00% |    -0.16 |       76 | 60.17%     | ok               |
|          30 | -37.18%  | 34.89%             | -55.49% |    -0.27 |       73 | 50.67%     | ok               |
|          35 | -39.29%  | 34.89%             | -53.47% |    -0.31 |       75 | 48.17%     | ok               |
|          20 | -46.50%  | 34.89%             | -59.26% |    -0.4  |       80 | 56.17%     | ok               |
|          25 | -46.99%  | 34.89%             | -58.81% |    -0.43 |       75 | 53.67%     | ok               |

## AMD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 41.63%   | 172.72%            | -37.12% |     0.57 |       52 | 31.28%     | ok               |
|          40 | 21.32%   | 172.72%            | -38.64% |     0.41 |       56 | 36.27%     | ok               |
|          45 | 13.05%   | 172.72%            | -41.41% |     0.33 |       58 | 34.11%     | ok               |
|          35 | 11.26%   | 172.72%            | -40.49% |     0.32 |       64 | 37.77%     | ok               |
|          30 | -8.14%   | 172.72%            | -48.92% |     0.14 |       69 | 40.60%     | ok               |

## AMGN Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -5.37%   | 46.12%             | -26.89% |    -0    |       64 | 58.00%     | ok               |
|          15 | -14.01%  | 46.12%             | -28.21% |    -0.18 |       63 | 62.33%     | ok               |
|          35 | -13.02%  | 46.12%             | -31.29% |    -0.2  |       69 | 49.17%     | ok               |
|          30 | -14.57%  | 46.12%             | -34.19% |    -0.24 |       65 | 52.67%     | ok               |
|          50 | -11.79%  | 46.12%             | -23.70% |    -0.25 |       54 | 33.00%     | ok               |

## AMZN Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -28.76%  | 34.28%             | -31.58% |    -0.89 |       54 | 28.12%     | ok               |
|          50 | -31.57%  | 34.28%             | -33.63% |    -1.16 |       48 | 20.97%     | ok               |
|          45 | -36.72%  | 34.28%             | -38.23% |    -1.32 |       54 | 24.46%     | ok               |
|          35 | -53.50%  | 34.28%             | -54.15% |    -1.6  |       75 | 32.61%     | ok               |
|          30 | -58.56%  | 34.28%             | -59.14% |    -1.73 |       86 | 38.10%     | ok               |

## APT-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 67.32%   | -91.51%            | -25.96% |     0.98 |       44 | 18.39%     | ok               |
|          20 | 27.53%   | -91.51%            | -56.22% |     0.5  |       88 | 54.21%     | ok               |
|          45 | 24.48%   | -91.51%            | -52.49% |     0.47 |       64 | 25.67%     | ok               |
|          15 | 2.21%    | -91.51%            | -58.22% |     0.32 |       79 | 60.92%     | ok               |
|          35 | -1.32%   | -91.51%            | -49.10% |     0.23 |       74 | 37.55%     | ok               |

## ARB-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 95.22%   | -63.05%            | -35.02% |     0.87 |       58 | 27.39%     | ok               |
|          40 | 58.66%   | -63.05%            | -38.69% |     0.67 |       55 | 34.87%     | ok               |
|          35 | 46.23%   | -63.05%            | -37.63% |     0.6  |       71 | 39.08%     | ok               |
|          50 | 37.85%   | -63.05%            | -35.02% |     0.55 |       52 | 19.73%     | ok               |
|          15 | 18.88%   | -63.05%            | -58.50% |     0.44 |       99 | 59.96%     | ok               |

## ARKK Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -17.52%  | 56.79%             | -37.76% |    -0.11 |       90 | 56.33%     | ok               |
|          20 | -24.45%  | 56.79%             | -35.46% |    -0.25 |       89 | 51.67%     | ok               |
|          30 | -33.33%  | 56.79%             | -38.61% |    -0.48 |       87 | 45.67%     | ok               |
|          35 | -37.16%  | 56.79%             | -42.28% |    -0.62 |       94 | 42.00%     | ok               |
|          25 | -40.49%  | 56.79%             | -45.20% |    -0.64 |       97 | 48.00%     | ok               |

## ATOM-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -34.89%  | -71.60%            | -56.23% |    -0.24 |       78 | 66.28%     | ok               |
|          20 | -46.18%  | -71.60%            | -59.75% |    -0.48 |       92 | 57.28%     | ok               |
|          25 | -51.35%  | -71.60%            | -56.50% |    -0.65 |       82 | 50.19%     | ok               |
|          45 | -45.20%  | -71.60%            | -53.91% |    -0.66 |       62 | 30.08%     | ok               |
|          50 | -39.61%  | -71.60%            | -43.94% |    -0.74 |       62 | 19.35%     | ok               |

## AVAX-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 50.95%   | -63.35%            | -22.06% |     0.83 |       36 | 17.05%     | ok               |
|          40 | 27.04%   | -63.35%            | -26.27% |     0.51 |       40 | 28.16%     | ok               |
|          45 | 22.76%   | -63.35%            | -26.90% |     0.47 |       36 | 23.95%     | ok               |
|          35 | 7.76%    | -63.35%            | -33.05% |     0.28 |       52 | 34.10%     | ok               |
|          15 | -14.22%  | -63.35%            | -43.91% |     0.06 |       74 | 52.11%     | ok               |

## AVGO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -13.26%  | 100.72%            | -44.82% |     0    |       66 | 37.94%     | ok               |
|          25 | -14.26%  | 100.72%            | -45.43% |    -0.01 |       70 | 40.77%     | ok               |
|          20 | -22.43%  | 100.72%            | -46.55% |    -0.11 |       79 | 44.43%     | ok               |
|          50 | -19.45%  | 100.72%            | -44.23% |    -0.12 |       56 | 26.12%     | ok               |
|          35 | -21.65%  | 100.72%            | -48.57% |    -0.13 |       76 | 35.11%     | ok               |

## BA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 39.93%   | -3.47%             | -18.09% |     0.7  |       64 | 50.50%     | ok               |
|          50 | 24.33%   | -3.47%             | -13.34% |     0.6  |       50 | 36.00%     | ok               |
|          25 | 29.89%   | -3.47%             | -26.02% |     0.55 |       62 | 57.50%     | ok               |
|          40 | 24.42%   | -3.47%             | -23.87% |     0.52 |       52 | 45.00%     | ok               |
|          30 | 19.85%   | -3.47%             | -24.47% |     0.43 |       61 | 54.17%     | ok               |

## BAC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 1.17%    | 15.78%             | -13.90% |     0.1  |       54 | 34.17%     | ok               |
|          35 | 0.91%    | 15.78%             | -22.58% |     0.1  |       72 | 44.50%     | ok               |
|          20 | -1.12%   | 15.78%             | -18.95% |     0.06 |       88 | 55.67%     | ok               |
|          50 | -1.21%   | 15.78%             | -11.92% |     0.02 |       52 | 31.00%     | ok               |
|          40 | -3.19%   | 15.78%             | -17.78% |    -0.03 |       66 | 37.83%     | ok               |

## BCH-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 15.99%   | -58.51%            | -45.64% |     0.38 |       77 | 58.62%     | ok               |
|          20 | 16.20%   | -58.51%            | -45.52% |     0.38 |       72 | 54.79%     | ok               |
|          35 | 2.92%    | -58.51%            | -57.75% |     0.24 |       70 | 45.40%     | ok               |
|          25 | -0.23%   | -58.51%            | -48.42% |     0.22 |       76 | 51.15%     | ok               |
|          30 | -2.91%   | -58.51%            | -54.04% |     0.18 |       80 | 49.23%     | ok               |

## BITO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 6.70%    | -64.50%            | -32.05% |     0.24 |       54 | 28.17%     | ok               |
|          30 | -6.27%   | -64.50%            | -37.35% |     0.09 |       81 | 41.67%     | ok               |
|          50 | -4.57%   | -64.50%            | -31.98% |     0.07 |       54 | 25.17%     | ok               |
|          35 | -7.97%   | -64.50%            | -40.78% |     0.05 |       72 | 37.33%     | ok               |
|          40 | -7.67%   | -64.50%            | -40.13% |     0.04 |       66 | 32.67%     | ok               |

## BLK Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | -3.55%   | 41.88%             | -20.79% |    -0.02 |       86 | 41.50%     | ok               |
|          20 | -9.61%   | 41.88%             | -21.48% |    -0.16 |       82 | 51.17%     | ok               |
|          25 | -9.78%   | 41.88%             | -24.62% |    -0.18 |       75 | 48.50%     | ok               |
|          40 | -10.80%  | 41.88%             | -22.83% |    -0.26 |       76 | 36.83%     | ok               |
|          30 | -12.12%  | 41.88%             | -26.90% |    -0.26 |       79 | 45.83%     | ok               |

## BND Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -8.14%   | -2.90%             | -11.27% |    -1.23 |       72 | 35.67%     | ok               |
|          40 | -7.77%   | -2.90%             | -11.36% |    -1.29 |       66 | 30.67%     | ok               |
|          20 | -8.99%   | -2.90%             | -11.91% |    -1.29 |       72 | 41.33%     | ok               |
|          35 | -8.69%   | -2.90%             | -11.88% |    -1.36 |       72 | 33.50%     | ok               |
|          25 | -9.12%   | -2.90%             | -12.37% |    -1.36 |       76 | 38.67%     | ok               |

## BONK-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 115.96%  | -84.85%            | -35.57% |     1.07 |       42 | 19.73%     | ok               |
|          35 | 97.80%   | -84.85%            | -53.17% |     0.88 |       54 | 40.80%     | ok               |
|          40 | 93.15%   | -84.85%            | -50.07% |     0.87 |       56 | 36.21%     | ok               |
|          45 | 75.99%   | -84.85%            | -42.36% |     0.81 |       64 | 26.25%     | ok               |
|          15 | 75.57%   | -84.85%            | -56.51% |     0.73 |       63 | 61.30%     | ok               |

## BTC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 70.89%   | -49.92%            | -21.12% |     1.15 |       58 | 43.49%     | ok               |
|          40 | 63.35%   | -49.92%            | -17.26% |     1.11 |       46 | 36.97%     | ok               |
|          45 | 54.55%   | -49.92%            | -12.58% |     1.04 |       38 | 32.18%     | ok               |
|          30 | 34.15%   | -49.92%            | -22.06% |     0.65 |       72 | 49.62%     | ok               |
|          50 | 19.58%   | -49.92%            | -20.16% |     0.52 |       36 | 25.29%     | ok               |

## C Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -15.60%  | 82.94%             | -22.75% |    -0.4  |       68 | 29.83%     | ok               |
|          45 | -24.45%  | 82.94%             | -29.81% |    -0.64 |       78 | 35.17%     | ok               |
|          40 | -29.21%  | 82.94%             | -34.23% |    -0.74 |       74 | 37.67%     | ok               |
|          25 | -36.97%  | 82.94%             | -39.25% |    -0.81 |       71 | 49.00%     | ok               |
|          30 | -37.89%  | 82.94%             | -40.14% |    -0.85 |       81 | 46.33%     | ok               |

## CAT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 37.61%   | 69.52%             | -21.79% |     0.61 |       64 | 54.83%     | ok               |
|          15 | 38.82%   | 69.52%             | -23.00% |     0.61 |       66 | 63.00%     | ok               |
|          35 | 32.90%   | 69.52%             | -25.22% |     0.57 |       66 | 46.33%     | ok               |
|          45 | 30.11%   | 69.52%             | -23.84% |     0.55 |       54 | 40.83%     | ok               |
|          30 | 30.41%   | 69.52%             | -21.87% |     0.53 |       68 | 52.50%     | ok               |

## CL Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 12.36%   | 1.37%              | -10.72% |     0.47 |       38 | 24.83%     | ok               |
|          45 | 8.14%    | 1.37%              | -10.96% |     0.33 |       40 | 28.00%     | ok               |
|          30 | 6.57%    | 1.37%              | -14.32% |     0.26 |       60 | 39.17%     | ok               |
|          40 | 3.30%    | 1.37%              | -15.09% |     0.17 |       46 | 30.67%     | ok               |
|          35 | 2.38%    | 1.37%              | -15.39% |     0.14 |       58 | 35.33%     | ok               |

## CMCSA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -20.12%  | -30.70%            | -28.74% |    -0.67 |       52 | 17.17%     | ok               |
|          15 | -34.57%  | -30.70%            | -43.53% |    -0.69 |       90 | 60.67%     | ok               |
|          45 | -25.27%  | -30.70%            | -35.43% |    -0.8  |       66 | 21.83%     | ok               |
|          35 | -33.67%  | -30.70%            | -46.34% |    -0.84 |       95 | 40.33%     | ok               |
|          30 | -35.90%  | -30.70%            | -45.88% |    -0.85 |       86 | 45.67%     | ok               |

## COMP-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -25.98%  | -57.14%            | -41.50% |    -0.26 |       44 | 18.20%     | ok               |
|          30 | -40.86%  | -57.14%            | -52.17% |    -0.31 |       91 | 48.66%     | ok               |
|          45 | -46.80%  | -57.14%            | -47.35% |    -0.6  |       66 | 28.16%     | ok               |
|          25 | -57.20%  | -57.14%            | -62.17% |    -0.62 |      100 | 56.90%     | ok               |
|          35 | -55.46%  | -57.14%            | -58.38% |    -0.66 |       85 | 41.76%     | ok               |

## COP Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -13.29%  | 22.79%             | -38.80% |    -0.14 |       70 | 44.50%     | ok               |
|          35 | -13.93%  | 22.79%             | -41.20% |    -0.17 |       69 | 41.33%     | ok               |
|          50 | -12.51%  | 22.79%             | -36.24% |    -0.18 |       50 | 31.17%     | ok               |
|          45 | -16.95%  | 22.79%             | -41.25% |    -0.27 |       62 | 34.83%     | ok               |
|          25 | -25.55%  | 22.79%             | -44.40% |    -0.4  |       81 | 48.00%     | ok               |

## COST Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 17.66%   | 28.46%             | -24.32% |     0.54 |       60 | 48.17%     | ok               |
|          25 | 14.27%   | 28.46%             | -24.93% |     0.47 |       57 | 45.33%     | ok               |
|          35 | 6.60%    | 28.46%             | -30.16% |     0.27 |       56 | 39.33%     | ok               |
|          30 | 3.12%    | 28.46%             | -31.32% |     0.16 |       58 | 42.17%     | ok               |
|          15 | 1.72%    | 28.46%             | -27.30% |     0.12 |       65 | 51.83%     | ok               |

## CRM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | -4.85%   | -27.68%            | -25.04% |     0.06 |       66 | 42.93%     | ok               |
|          15 | -13.68%  | -27.68%            | -47.54% |    -0.04 |       91 | 59.07%     | ok               |
|          40 | -12.15%  | -27.68%            | -29.75% |    -0.08 |       70 | 38.27%     | ok               |
|          30 | -14.27%  | -27.68%            | -35.25% |    -0.09 |       68 | 48.09%     | ok               |
|          25 | -17.22%  | -27.68%            | -39.15% |    -0.13 |       69 | 49.92%     | ok               |

## CRV-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 94.32%   | -67.59%            | -45.75% |     0.9  |       64 | 33.91%     | ok               |
|          20 | 84.07%   | -67.59%            | -57.57% |     0.82 |       71 | 46.36%     | ok               |
|          30 | 79.92%   | -67.59%            | -46.60% |     0.82 |       70 | 38.31%     | ok               |
|          45 | 67.71%   | -67.59%            | -42.88% |     0.79 |       56 | 23.37%     | ok               |
|          40 | 68.99%   | -67.59%            | -45.07% |     0.77 |       58 | 30.46%     | ok               |

## CSCO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 17.38%   | 130.08%            | -22.18% |     0.42 |       58 | 39.60%     | ok               |
|          45 | 10.83%   | 130.08%            | -23.22% |     0.31 |       56 | 42.10%     | ok               |
|          20 | 4.57%    | 130.08%            | -29.42% |     0.2  |       73 | 55.57%     | ok               |
|          25 | 3.96%    | 130.08%            | -30.49% |     0.19 |       65 | 53.08%     | ok               |
|          15 | 0.42%    | 130.08%            | -26.44% |     0.14 |       76 | 61.40%     | ok               |

## CVX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -8.95%   | 36.47%             | -24.99% |    -0.17 |       72 | 39.83%     | ok               |
|          45 | -8.74%   | 36.47%             | -27.82% |    -0.17 |       63 | 36.00%     | ok               |
|          50 | -8.62%   | 36.47%             | -29.71% |    -0.2  |       56 | 31.50%     | ok               |
|          35 | -12.13%  | 36.47%             | -27.05% |    -0.24 |       70 | 41.83%     | ok               |
|          25 | -12.94%  | 36.47%             | -23.09% |    -0.25 |       75 | 47.83%     | ok               |

## DASH-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 122.18%  | 67.19%             | -43.46% |     0.9  |       40 | 17.82%     | ok               |
|          40 | 88.71%   | 67.19%             | -42.64% |     0.76 |       48 | 24.33%     | ok               |
|          45 | 62.77%   | 67.19%             | -46.93% |     0.65 |       44 | 20.88%     | ok               |
|          25 | -6.66%   | 67.19%             | -64.14% |     0.35 |       67 | 31.42%     | ok               |
|          30 | -6.86%   | 67.19%             | -64.43% |     0.34 |       57 | 29.12%     | ok               |

## DBC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 0.88%    | 30.62%             | -26.01% |     0.1  |       79 | 44.50%     | ok               |
|          20 | -5.65%   | 30.62%             | -25.69% |    -0.11 |       71 | 41.67%     | ok               |
|          25 | -5.83%   | 30.62%             | -24.84% |    -0.12 |       66 | 39.50%     | ok               |
|          30 | -8.70%   | 30.62%             | -24.10% |    -0.22 |       66 | 37.33%     | ok               |
|          50 | -7.56%   | 30.62%             | -18.84% |    -0.23 |       50 | 26.00%     | ok               |

## DE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -3.83%   | 73.68%             | -17.36% |     0.02 |       65 | 48.50%     | ok               |
|          25 | -6.52%   | 73.68%             | -18.68% |    -0.04 |       72 | 46.17%     | ok               |
|          45 | -6.21%   | 73.68%             | -17.08% |    -0.06 |       62 | 34.00%     | ok               |
|          30 | -9.41%   | 73.68%             | -18.63% |    -0.1  |       74 | 43.83%     | ok               |
|          40 | -11.72%  | 73.68%             | -22.57% |    -0.18 |       74 | 37.67%     | ok               |

## DIA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -11.42%  | 27.40%             | -13.58% |    -0.59 |       68 | 42.83%     | ok               |
|          35 | -11.81%  | 27.40%             | -16.94% |    -0.64 |       72 | 38.67%     | ok               |
|          30 | -12.90%  | 27.40%             | -16.20% |    -0.69 |       72 | 41.33%     | ok               |
|          20 | -15.02%  | 27.40%             | -17.06% |    -0.77 |       74 | 45.67%     | ok               |
|          40 | -15.00%  | 27.40%             | -18.41% |    -0.88 |       76 | 35.33%     | ok               |

## DIS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 60.52%   | 35.59%             | -10.17% |     1.48 |       52 | 31.50%     | ok               |
|          40 | 28.02%   | 35.59%             | -18.75% |     0.65 |       65 | 39.50%     | ok               |
|          45 | 24.29%   | 35.59%             | -16.54% |     0.62 |       53 | 35.17%     | ok               |
|          35 | 21.95%   | 35.59%             | -25.30% |     0.53 |       73 | 45.67%     | ok               |
|          30 | 15.87%   | 35.59%             | -28.33% |     0.41 |       62 | 49.17%     | ok               |

## DOGE-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -8.64%   | -63.91%            | -59.12% |     0.16 |       81 | 61.69%     | ok               |
|          50 | -3.94%   | -63.91%            | -51.01% |     0.13 |       58 | 19.73%     | ok               |
|          40 | -9.29%   | -63.91%            | -62.89% |     0.09 |       58 | 34.10%     | ok               |
|          20 | -14.81%  | -63.91%            | -58.83% |     0.07 |       79 | 55.94%     | ok               |
|          30 | -14.06%  | -63.91%            | -60.39% |     0.05 |       66 | 46.17%     | ok               |

## DOT-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -35.66%  | -80.52%            | -53.14% |    -0.48 |       54 | 19.35%     | ok               |
|          40 | -41.60%  | -80.52%            | -54.52% |    -0.49 |       56 | 31.03%     | ok               |
|          20 | -56.01%  | -80.52%            | -70.04% |    -0.5  |       92 | 51.92%     | ok               |
|          15 | -60.72%  | -80.52%            | -76.85% |    -0.51 |       81 | 57.28%     | ok               |
|          30 | -53.86%  | -80.52%            | -67.54% |    -0.54 |       74 | 40.61%     | ok               |

## DXY-INDEX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 0.83%    | -2.61%             | -5.13%  |     0.16 |       40 | 32.68%     | ok               |
|          40 | -1.13%   | -2.61%             | -6.15%  |    -0.14 |       66 | 48.27%     | ok               |
|          45 | -1.54%   | -2.61%             | -6.67%  |    -0.21 |       62 | 39.39%     | ok               |
|          15 | -2.82%   | -2.61%             | -10.68% |    -0.25 |       95 | 74.46%     | ok               |
|          30 | -2.42%   | -2.61%             | -8.65%  |    -0.28 |       76 | 58.44%     | ok               |

## EEM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -7.70%   | 36.15%             | -25.64% |    -0.13 |       70 | 45.33%     | ok               |
|          25 | -8.66%   | 36.15%             | -24.24% |    -0.16 |       68 | 43.67%     | ok               |
|          30 | -9.76%   | 36.15%             | -23.19% |    -0.2  |       68 | 42.00%     | ok               |
|          15 | -11.43%  | 36.15%             | -28.14% |    -0.22 |       74 | 49.50%     | ok               |
|          35 | -12.62%  | 36.15%             | -23.84% |    -0.29 |       72 | 39.67%     | ok               |

## EFA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -6.17%   | 25.97%             | -10.10% |    -0.17 |       64 | 48.67%     | ok               |
|          20 | -12.92%  | 25.97%             | -13.53% |    -0.5  |       69 | 45.83%     | ok               |
|          40 | -12.40%  | 25.97%             | -13.79% |    -0.57 |       60 | 34.00%     | ok               |
|          25 | -14.00%  | 25.97%             | -15.23% |    -0.58 |       70 | 42.00%     | ok               |
|          30 | -13.57%  | 25.97%             | -13.96% |    -0.58 |       66 | 38.33%     | ok               |

## EOG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | -19.24%  | 15.66%             | -35.34% |    -0.4  |       50 | 30.83%     | ok               |
|          40 | -22.27%  | 15.66%             | -37.39% |    -0.48 |       62 | 34.33%     | ok               |
|          50 | -24.78%  | 15.66%             | -35.63% |    -0.59 |       50 | 28.33%     | ok               |
|          35 | -27.77%  | 15.66%             | -39.96% |    -0.61 |       75 | 38.83%     | ok               |
|          30 | -34.59%  | 15.66%             | -47.76% |    -0.77 |       76 | 43.50%     | ok               |

## ETC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 9.35%    | -66.37%            | -43.95% |     0.3  |       48 | 34.48%     | ok               |
|          30 | 4.84%    | -66.37%            | -46.06% |     0.24 |       56 | 38.12%     | ok               |
|          50 | 1.50%    | -66.37%            | -30.03% |     0.16 |       32 | 18.97%     | ok               |
|          45 | -3.85%   | -66.37%            | -32.69% |     0.08 |       38 | 22.61%     | ok               |
|          40 | -5.10%   | -66.37%            | -39.38% |     0.08 |       52 | 28.16%     | ok               |

## ETH-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 153.77%  | -33.00%            | -30.11% |     1.32 |       59 | 49.23%     | ok               |
|          30 | 110.45%  | -33.00%            | -32.89% |     1.06 |       65 | 57.28%     | ok               |
|          40 | 91.73%   | -33.00%            | -33.11% |     1.04 |       60 | 41.38%     | ok               |
|          25 | 88.17%   | -33.00%            | -40.90% |     0.92 |       63 | 61.30%     | ok               |
|          45 | 66.76%   | -33.00%            | -33.73% |     0.87 |       64 | 37.74%     | ok               |

## EWJ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -23.67%  | 28.37%             | -31.32% |    -0.7  |       58 | 41.17%     | ok               |
|          15 | -27.38%  | 28.37%             | -32.49% |    -0.8  |       71 | 44.50%     | ok               |
|          25 | -27.66%  | 28.37%             | -31.18% |    -0.87 |       62 | 40.00%     | ok               |
|          30 | -29.17%  | 28.37%             | -30.73% |    -0.99 |       70 | 38.67%     | ok               |
|          45 | -29.67%  | 28.37%             | -30.73% |    -1.16 |       66 | 29.33%     | ok               |

## FCX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 12.80%   | 5.30%              | -29.52% |     0.32 |       54 | 36.00%     | ok               |
|          50 | 5.62%    | 5.30%              | -26.57% |     0.23 |       58 | 32.00%     | ok               |
|          40 | -0.61%   | 5.30%              | -40.26% |     0.15 |       66 | 40.33%     | ok               |
|          30 | -20.36%  | 5.30%              | -46.21% |    -0.12 |       69 | 47.67%     | ok               |
|          35 | -24.37%  | 5.30%              | -49.52% |    -0.2  |       71 | 45.33%     | ok               |

## FET-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 25.02%   | -82.10%            | -59.58% |     0.48 |       71 | 61.11%     | ok               |
|          20 | -23.31%  | -82.10%            | -66.17% |     0.09 |       84 | 56.32%     | ok               |
|          25 | -30.55%  | -82.10%            | -65.31% |    -0.01 |       81 | 50.19%     | ok               |
|          30 | -44.39%  | -82.10%            | -66.52% |    -0.23 |       79 | 45.79%     | ok               |
|          45 | -39.38%  | -82.10%            | -51.19% |    -0.41 |       54 | 23.56%     | ok               |

## FIL-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 11.76%   | -77.19%            | -58.54% |     0.34 |       59 | 39.08%     | ok               |
|          40 | -12.80%  | -77.19%            | -57.60% |     0.06 |       48 | 31.03%     | ok               |
|          35 | -17.81%  | -77.19%            | -64.40% |     0    |       58 | 34.29%     | ok               |
|          25 | -24.45%  | -77.19%            | -70.65% |    -0.03 |       72 | 43.49%     | ok               |
|          15 | -35.70%  | -77.19%            | -72.67% |    -0.13 |       87 | 53.45%     | ok               |

## FXI Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 1.40%    | 19.35%             | -21.68% |     0.12 |       51 | 36.67%     | ok               |
|          25 | -0.34%   | 19.35%             | -22.57% |     0.08 |       50 | 33.33%     | ok               |
|          20 | -1.80%   | 19.35%             | -24.53% |     0.04 |       48 | 34.67%     | ok               |
|          30 | -2.52%   | 19.35%             | -23.91% |     0.02 |       48 | 32.00%     | ok               |
|          35 | -6.72%   | 19.35%             | -27.53% |    -0.09 |       50 | 29.17%     | ok               |

## GDX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -2.80%   | 109.70%            | -31.05% |     0.12 |       82 | 51.33%     | ok               |
|          40 | -4.94%   | 109.70%            | -34.42% |     0.05 |       66 | 39.00%     | ok               |
|          30 | -6.77%   | 109.70%            | -34.29% |     0.04 |       68 | 45.00%     | ok               |
|          35 | -10.44%  | 109.70%            | -38.67% |    -0.03 |       74 | 41.67%     | ok               |
|          25 | -15.56%  | 109.70%            | -42.42% |    -0.1  |       72 | 46.83%     | ok               |

## GDXJ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -18.53%  | 102.43%            | -34.84% |    -0.08 |       74 | 51.83%     | ok               |
|          35 | -29.62%  | 102.43%            | -39.38% |    -0.32 |       72 | 42.00%     | ok               |
|          30 | -31.56%  | 102.43%            | -37.35% |    -0.34 |       72 | 44.67%     | ok               |
|          25 | -35.72%  | 102.43%            | -40.94% |    -0.39 |       77 | 47.83%     | ok               |
|          40 | -32.30%  | 102.43%            | -47.29% |    -0.41 |       66 | 39.50%     | ok               |

## GE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 1.03%    | 111.93%            | -21.25% |     0.12 |       62 | 34.67%     | ok               |
|          45 | -10.76%  | 111.93%            | -21.88% |    -0.13 |       74 | 37.67%     | ok               |
|          20 | -18.44%  | 111.93%            | -31.72% |    -0.23 |       80 | 54.83%     | ok               |
|          25 | -18.90%  | 111.93%            | -33.61% |    -0.25 |       81 | 52.33%     | ok               |
|          30 | -19.85%  | 111.93%            | -33.43% |    -0.27 |       87 | 50.33%     | ok               |

## GLD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 18.06%   | 49.85%             | -13.87% |     0.48 |       50 | 48.33%     | ok               |
|          20 | 16.45%   | 49.85%             | -13.87% |     0.45 |       51 | 50.00%     | ok               |
|          30 | 8.91%    | 49.85%             | -16.27% |     0.29 |       54 | 46.83%     | ok               |
|          15 | 6.51%    | 49.85%             | -18.05% |     0.24 |       55 | 53.33%     | ok               |
|          35 | 6.26%    | 49.85%             | -17.66% |     0.24 |       54 | 44.17%     | ok               |

## GOOGL Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 67.20%   | 56.39%             | -17.38% |     1.07 |       61 | 44.59%     | ok               |
|          25 | 68.44%   | 56.39%             | -14.60% |     1.04 |       61 | 50.92%     | ok               |
|          45 | 57.19%   | 56.39%             | -11.66% |     1.03 |       52 | 37.27%     | ok               |
|          30 | 63.16%   | 56.39%             | -15.14% |     1    |       59 | 48.09%     | ok               |
|          15 | 68.46%   | 56.39%             | -15.62% |     1    |       68 | 58.07%     | ok               |

## GRT-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 96.79%   | -80.59%            | -35.73% |     0.88 |       68 | 61.11%     | ok               |
|          35 | 77.71%   | -80.59%            | -28.74% |     0.84 |       62 | 39.08%     | ok               |
|          25 | 78.69%   | -80.59%            | -35.82% |     0.8  |       74 | 50.00%     | ok               |
|          30 | 74.68%   | -80.59%            | -35.55% |     0.8  |       69 | 44.83%     | ok               |
|          20 | 76.11%   | -80.59%            | -37.63% |     0.78 |       78 | 54.21%     | ok               |

## GS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 20.11%   | 72.06%             | -20.56% |     0.46 |       68 | 55.67%     | ok               |
|          20 | 5.32%    | 72.06%             | -23.19% |     0.21 |       66 | 52.33%     | ok               |
|          40 | 5.11%    | 72.06%             | -16.16% |     0.2  |       66 | 41.33%     | ok               |
|          25 | -2.61%   | 72.06%             | -23.32% |     0.05 |       68 | 50.33%     | ok               |
|          35 | -3.90%   | 72.06%             | -19.95% |     0.01 |       70 | 45.00%     | ok               |

## HBAR-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -19.94%  | -50.95%            | -58.64% |    -0.14 |       54 | 57.64%     | ok               |
|          30 | -26.98%  | -50.95%            | -56.47% |    -0.33 |       44 | 41.72%     | ok               |
|          45 | -26.35%  | -50.95%            | -49.09% |    -0.37 |       30 | 27.39%     | ok               |
|          20 | -31.00%  | -50.95%            | -63.19% |    -0.4  |       61 | 52.55%     | ok               |
|          40 | -27.95%  | -50.95%            | -51.16% |    -0.4  |       34 | 32.80%     | ok               |

## HD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 12.02%   | -0.59%             | -16.67% |     0.36 |       65 | 47.83%     | ok               |
|          30 | 11.55%   | -0.59%             | -17.15% |     0.35 |       63 | 45.83%     | ok               |
|          40 | 9.59%    | -0.59%             | -14.18% |     0.33 |       72 | 35.50%     | ok               |
|          35 | 6.93%    | -0.59%             | -15.91% |     0.25 |       70 | 41.00%     | ok               |
|          45 | 5.19%    | -0.59%             | -13.34% |     0.22 |       50 | 30.50%     | ok               |

## HON Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -10.05%  | 10.81%             | -20.43% |    -0.25 |       60 | 29.50%     | ok               |
|          45 | -13.71%  | 10.81%             | -22.88% |    -0.35 |       62 | 34.67%     | ok               |
|          35 | -26.41%  | 10.81%             | -31.30% |    -0.7  |       85 | 46.17%     | ok               |
|          30 | -28.02%  | 10.81%             | -33.32% |    -0.72 |       85 | 51.17%     | ok               |
|          40 | -26.18%  | 10.81%             | -31.84% |    -0.72 |       70 | 38.83%     | ok               |

## HYG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -4.79%   | -2.13%             | -7.93%  |    -0.55 |       70 | 34.00%     | ok               |
|          25 | -6.75%   | -2.13%             | -10.77% |    -0.73 |       87 | 42.17%     | ok               |
|          30 | -6.68%   | -2.13%             | -10.11% |    -0.75 |       87 | 39.17%     | ok               |
|          35 | -6.63%   | -2.13%             | -9.34%  |    -0.76 |       79 | 35.83%     | ok               |
|          20 | -7.13%   | -2.13%             | -11.14% |    -0.77 |       90 | 44.17%     | ok               |

## IBIT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 96.80%   | -11.29%            | -19.20% |     1.14 |       48 | 44.40%     | ok               |
|          45 | 60.62%   | -11.29%            | -17.37% |     0.95 |       34 | 27.32%     | ok               |
|          50 | 52.92%   | -11.29%            | -17.37% |     0.89 |       32 | 25.24%     | ok               |
|          30 | 61.16%   | -11.29%            | -18.95% |     0.89 |       46 | 37.19%     | ok               |
|          40 | 50.07%   | -11.29%            | -22.57% |     0.82 |       42 | 30.55%     | ok               |

## IBM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -16.92%  | 50.19%             | -51.25% |    -0.09 |       91 | 62.23%     | ok               |
|          35 | -19.38%  | 50.19%             | -47.14% |    -0.18 |       73 | 46.42%     | ok               |
|          30 | -23.39%  | 50.19%             | -51.45% |    -0.24 |       77 | 50.08%     | ok               |
|          20 | -29.26%  | 50.19%             | -55.94% |    -0.33 |       79 | 55.07%     | ok               |
|          50 | -26.67%  | 50.19%             | -45.97% |    -0.36 |       48 | 34.28%     | ok               |

## ICP-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 1.66%    | -60.12%            | -42.89% |     0.28 |       68 | 40.04%     | ok               |
|          20 | -30.95%  | -60.12%            | -65.12% |     0.02 |       81 | 47.70%     | ok               |
|          35 | -20.77%  | -60.12%            | -56.53% |    -0.01 |       66 | 34.87%     | ok               |
|          25 | -32.45%  | -60.12%            | -59.13% |    -0.02 |       70 | 43.68%     | ok               |
|          15 | -39.69%  | -60.12%            | -65.32% |    -0.06 |       85 | 50.96%     | ok               |

## IEF Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -6.64%   | -4.48%             | -9.87%  |    -0.76 |       74 | 43.67%     | ok               |
|          15 | -7.92%   | -4.48%             | -10.72% |    -0.89 |       74 | 45.50%     | ok               |
|          40 | -8.66%   | -4.48%             | -10.55% |    -1.24 |       66 | 27.67%     | ok               |
|          45 | -8.98%   | -4.48%             | -10.63% |    -1.34 |       66 | 25.00%     | ok               |
|          25 | -10.84%  | -4.48%             | -12.13% |    -1.35 |       78 | 40.50%     | ok               |

## IEMG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -4.87%   | 32.23%             | -24.39% |    -0.06 |       63 | 44.33%     | ok               |
|          20 | -6.48%   | 32.23%             | -25.63% |    -0.1  |       61 | 46.00%     | ok               |
|          30 | -7.75%   | 32.23%             | -25.12% |    -0.15 |       64 | 42.17%     | ok               |
|          35 | -9.41%   | 32.23%             | -23.57% |    -0.21 |       69 | 40.50%     | ok               |
|          40 | -11.74%  | 32.23%             | -20.21% |    -0.3  |       70 | 38.00%     | ok               |

## INJ-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 35.82%   | -38.37%            | -44.07% |     0.54 |       50 | 35.63%     | ok               |
|          40 | 32.37%   | -38.37%            | -35.85% |     0.52 |       42 | 32.57%     | ok               |
|          45 | 5.50%    | -38.37%            | -42.40% |     0.27 |       50 | 26.63%     | ok               |
|          25 | -7.63%   | -38.37%            | -56.17% |     0.19 |       57 | 41.76%     | ok               |
|          15 | -12.01%  | -38.37%            | -64.35% |     0.17 |       66 | 46.36%     | ok               |

## INTC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 108.30%  | 82.99%             | -49.32% |     0.88 |       60 | 35.94%     | ok               |
|          50 | 101.83%  | 82.99%             | -48.35% |     0.86 |       64 | 32.11%     | ok               |
|          40 | 55.89%   | 82.99%             | -55.86% |     0.62 |       72 | 40.43%     | ok               |
|          20 | 43.17%   | 82.99%             | -52.47% |     0.54 |       84 | 57.74%     | ok               |
|          25 | 40.35%   | 82.99%             | -56.41% |     0.53 |       83 | 53.41%     | ok               |

## INTU Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 12.93%   | -58.60%            | -30.32% |     0.34 |       65 | 26.96%     | ok               |
|          35 | 3.16%    | -58.60%            | -41.46% |     0.18 |       71 | 40.27%     | ok               |
|          45 | 3.23%    | -58.60%            | -34.88% |     0.17 |       63 | 31.11%     | ok               |
|          25 | -4.17%   | -58.60%            | -34.79% |     0.08 |       72 | 49.25%     | ok               |
|          40 | -2.87%   | -58.60%            | -38.50% |     0.07 |       71 | 35.61%     | ok               |

## ITA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 2.39%    | 62.93%             | -22.27% |     0.14 |       64 | 34.17%     | ok               |
|          30 | 0.41%    | 62.93%             | -22.43% |     0.09 |       70 | 46.83%     | ok               |
|          15 | -2.35%   | 62.93%             | -28.11% |     0.03 |       77 | 59.00%     | ok               |
|          40 | -3.09%   | 62.93%             | -21.81% |    -0.03 |       68 | 39.00%     | ok               |
|          35 | -5.88%   | 62.93%             | -23.35% |    -0.1  |       70 | 42.67%     | ok               |

## IWM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd    |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:-------|---------:|---------:|:-----------|:-----------------|
|          25 | 16.07%   | 27.52%             | -8.13% |     0.6  |       54 | 36.17%     | ok               |
|          30 | 10.94%   | 27.52%             | -8.62% |     0.44 |       56 | 34.33%     | ok               |
|          20 | 10.94%   | 27.52%             | -9.67% |     0.43 |       64 | 37.33%     | ok               |
|          40 | 9.21%    | 27.52%             | -8.76% |     0.42 |       44 | 29.17%     | ok               |
|          35 | 8.87%    | 27.52%             | -8.80% |     0.38 |       52 | 31.83%     | ok               |

## JNJ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 14.56%   | 79.26%             | -10.97% |     0.59 |       40 | 35.33%     | ok               |
|          15 | 13.08%   | 79.26%             | -18.02% |     0.46 |       62 | 54.83%     | ok               |
|          30 | 8.54%    | 79.26%             | -17.51% |     0.34 |       64 | 47.83%     | ok               |
|          20 | 7.86%    | 79.26%             | -17.61% |     0.32 |       68 | 51.33%     | ok               |
|          40 | 5.17%    | 79.26%             | -14.77% |     0.24 |       58 | 43.17%     | ok               |

## JPM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -1.08%   | 54.77%             | -15.90% |     0.02 |       52 | 31.50%     | ok               |
|          45 | -11.28%  | 54.77%             | -21.91% |    -0.31 |       56 | 34.17%     | ok               |
|          20 | -29.81%  | 54.77%             | -35.58% |    -0.73 |       90 | 49.50%     | ok               |
|          40 | -23.46%  | 54.77%             | -28.47% |    -0.73 |       68 | 36.83%     | ok               |
|          35 | -27.33%  | 54.77%             | -30.79% |    -0.86 |       80 | 40.83%     | ok               |

## KO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 24.52%   | 49.16%             | -8.64%  |     0.83 |       54 | 40.33%     | ok               |
|          40 | 19.78%   | 49.16%             | -9.28%  |     0.73 |       58 | 35.83%     | ok               |
|          35 | 20.29%   | 49.16%             | -8.73%  |     0.72 |       58 | 38.83%     | ok               |
|          25 | 18.45%   | 49.16%             | -10.61% |     0.65 |       60 | 43.00%     | ok               |
|          50 | 7.54%    | 49.16%             | -16.13% |     0.34 |       44 | 30.17%     | ok               |

## LDO-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 229.23%  | -67.56%            | -47.13% |     1.23 |       76 | 62.26%     | ok               |
|          20 | 119.38%  | -67.56%            | -50.92% |     0.93 |       83 | 56.90%     | ok               |
|          30 | 77.62%   | -67.56%            | -52.89% |     0.77 |       70 | 49.43%     | ok               |
|          25 | 65.43%   | -67.56%            | -54.50% |     0.7  |       80 | 54.02%     | ok               |
|          50 | 24.12%   | -67.56%            | -39.71% |     0.47 |       54 | 19.92%     | ok               |

## LIN Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -2.31%   | 19.39%             | -23.00% |    -0.01 |       64 | 48.00%     | ok               |
|          25 | -2.23%   | 19.39%             | -22.01% |    -0.01 |       71 | 45.00%     | ok               |
|          45 | -4.57%   | 19.39%             | -17.04% |    -0.13 |       46 | 25.33%     | ok               |
|          30 | -5.95%   | 19.39%             | -20.61% |    -0.14 |       72 | 42.00%     | ok               |
|          15 | -6.95%   | 19.39%             | -23.68% |    -0.16 |       72 | 51.17%     | ok               |

## LINK-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 43.56%   | -32.84%            | -34.21% |     0.62 |       60 | 39.08%     | ok               |
|          45 | 39.16%   | -32.84%            | -34.16% |     0.6  |       52 | 31.23%     | ok               |
|          40 | 37.85%   | -32.84%            | -36.88% |     0.58 |       52 | 34.29%     | ok               |
|          50 | 32.80%   | -32.84%            | -28.65% |     0.55 |       48 | 25.29%     | ok               |
|          30 | 25.67%   | -32.84%            | -35.01% |     0.47 |       70 | 43.49%     | ok               |

## LLY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -5.82%   | 48.41%             | -38.23% |     0    |       52 | 34.00%     | ok               |
|          15 | -18.51%  | 48.41%             | -48.12% |    -0.15 |       70 | 59.67%     | ok               |
|          45 | -20.43%  | 48.41%             | -42.99% |    -0.29 |       62 | 38.00%     | ok               |
|          20 | -34.31%  | 48.41%             | -52.31% |    -0.5  |       79 | 54.17%     | ok               |
|          40 | -31.30%  | 48.41%             | -46.54% |    -0.51 |       72 | 41.17%     | ok               |

## LRCX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -15.57%  | 86.24%             | -56.69% |     0.08 |       82 | 54.00%     | ok               |
|          35 | -15.83%  | 86.24%             | -55.07% |     0.04 |       78 | 44.50%     | ok               |
|          20 | -20.36%  | 86.24%             | -59.88% |     0.02 |       83 | 49.83%     | ok               |
|          30 | -21.35%  | 86.24%             | -57.90% |    -0.02 |       82 | 45.17%     | ok               |
|          40 | -24.28%  | 86.24%             | -52.74% |    -0.07 |       72 | 42.17%     | ok               |

## LTC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 43.73%   | -51.74%            | -31.79% |     0.64 |       65 | 50.96%     | ok               |
|          35 | 41.33%   | -51.74%            | -35.61% |     0.64 |       60 | 44.83%     | ok               |
|          25 | 38.51%   | -51.74%            | -34.74% |     0.59 |       65 | 53.64%     | ok               |
|          45 | 27.33%   | -51.74%            | -37.32% |     0.51 |       54 | 34.29%     | ok               |
|          50 | 17.01%   | -51.74%            | -35.49% |     0.4  |       50 | 25.67%     | ok               |

## MCD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 4.68%    | 10.76%             | -10.05% |     0.25 |       52 | 25.83%     | ok               |
|          35 | 2.38%    | 10.76%             | -17.53% |     0.14 |       71 | 38.83%     | ok               |
|          30 | 2.41%    | 10.76%             | -22.20% |     0.14 |       77 | 42.00%     | ok               |
|          25 | -1.51%   | 10.76%             | -23.93% |     0.01 |       78 | 45.00%     | ok               |
|          45 | -4.15%   | 10.76%             | -17.13% |    -0.13 |       58 | 30.00%     | ok               |

## META Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | -16.60%  | 26.47%             | -37.54% |    -0.21 |       64 | 37.10%     | ok               |
|          50 | -16.47%  | 26.47%             | -39.33% |    -0.22 |       64 | 32.95%     | ok               |
|          40 | -20.91%  | 26.47%             | -40.90% |    -0.28 |       66 | 40.27%     | ok               |
|          35 | -32.18%  | 26.47%             | -41.21% |    -0.52 |       79 | 45.76%     | ok               |
|          30 | -38.28%  | 26.47%             | -45.07% |    -0.63 |       74 | 48.59%     | ok               |

## MPC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 20.28%   | 127.18%            | -18.24% |     0.45 |       52 | 41.50%     | ok               |
|          40 | 18.30%   | 127.18%            | -20.11% |     0.41 |       62 | 48.17%     | ok               |
|          35 | 17.46%   | 127.18%            | -30.41% |     0.39 |       68 | 50.83%     | ok               |
|          45 | 16.22%   | 127.18%            | -19.46% |     0.38 |       58 | 45.50%     | ok               |
|          30 | 11.57%   | 127.18%            | -33.74% |     0.31 |       70 | 53.50%     | ok               |

## MRK Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -12.52%  | 11.40%             | -26.76% |    -0.15 |       80 | 52.50%     | ok               |
|          25 | -15.04%  | 11.40%             | -31.07% |    -0.22 |       70 | 45.33%     | ok               |
|          20 | -19.21%  | 11.40%             | -29.34% |    -0.32 |       75 | 48.67%     | ok               |
|          50 | -16.35%  | 11.40%             | -23.30% |    -0.35 |       60 | 29.83%     | ok               |
|          45 | -18.43%  | 11.40%             | -25.38% |    -0.38 |       61 | 33.17%     | ok               |

## MS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -3.62%   | 66.06%             | -21.03% |    -0.01 |       66 | 38.50%     | ok               |
|          15 | -5.83%   | 66.06%             | -22.02% |    -0.03 |       74 | 56.50%     | ok               |
|          20 | -7.93%   | 66.06%             | -25.68% |    -0.09 |       73 | 52.33%     | ok               |
|          30 | -10.35%  | 66.06%             | -27.79% |    -0.17 |       73 | 47.50%     | ok               |
|          25 | -11.76%  | 66.06%             | -28.36% |    -0.2  |       71 | 49.67%     | ok               |

## MSFT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | -15.61%  | 2.90%              | -20.94% |    -0.37 |       66 | 34.78%     | ok               |
|          35 | -23.29%  | 2.90%              | -30.42% |    -0.52 |       71 | 43.76%     | ok               |
|          50 | -20.77%  | 2.90%              | -24.28% |    -0.56 |       58 | 30.12%     | ok               |
|          40 | -24.53%  | 2.90%              | -31.24% |    -0.58 |       67 | 38.10%     | ok               |
|          30 | -26.58%  | 2.90%              | -34.48% |    -0.59 |       79 | 48.59%     | ok               |

## MU Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 94.11%   | 449.79%            | -61.44% |     0.8  |       60 | 46.33%     | ok               |
|          45 | 82.67%   | 449.79%            | -62.59% |     0.76 |       62 | 43.50%     | ok               |
|          15 | 82.76%   | 449.79%            | -61.96% |     0.73 |       56 | 58.67%     | ok               |
|          30 | 73.17%   | 449.79%            | -64.76% |     0.7  |       51 | 50.67%     | ok               |
|          35 | 67.00%   | 449.79%            | -65.41% |     0.68 |       63 | 48.50%     | ok               |

## NEAR-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 223.50%  | 70.55%             | -40.07% |     1.41 |       32 | 22.61%     | ok               |
|          40 | 246.93%  | 70.55%             | -41.76% |     1.38 |       46 | 33.14%     | ok               |
|          45 | 201.07%  | 70.55%             | -39.06% |     1.26 |       48 | 28.93%     | ok               |
|          35 | 146.52%  | 70.55%             | -51.21% |     1.06 |       64 | 37.55%     | ok               |
|          30 | 154.35%  | 70.55%             | -46.60% |     1.06 |       69 | 44.44%     | ok               |

## NEM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -16.86%  | 128.64%            | -36.80% |    -0.06 |       68 | 58.00%     | ok               |
|          20 | -17.06%  | 128.64%            | -32.74% |    -0.08 |       75 | 53.00%     | ok               |
|          50 | -24.08%  | 128.64%            | -35.31% |    -0.27 |       50 | 37.00%     | ok               |
|          25 | -29.72%  | 128.64%            | -39.51% |    -0.31 |       72 | 50.67%     | ok               |
|          30 | -35.56%  | 128.64%            | -41.53% |    -0.45 |       74 | 48.67%     | ok               |

## NFLX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 18.75%   | -8.93%             | -16.28% |     0.54 |       40 | 27.95%     | ok               |
|          40 | 19.48%   | -8.93%             | -20.78% |     0.52 |       52 | 36.27%     | ok               |
|          35 | 13.13%   | -8.93%             | -18.30% |     0.37 |       78 | 41.10%     | ok               |
|          15 | 7.63%    | -8.93%             | -26.59% |     0.25 |       78 | 62.23%     | ok               |
|          45 | 6.50%    | -8.93%             | -18.06% |     0.24 |       56 | 31.95%     | ok               |

## NKE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -28.11%  | -50.27%            | -31.05% |    -0.56 |       63 | 30.83%     | ok               |
|          35 | -36.71%  | -50.27%            | -42.08% |    -0.71 |       71 | 37.33%     | ok               |
|          25 | -46.25%  | -50.27%            | -51.50% |    -0.77 |       85 | 51.17%     | ok               |
|          20 | -49.06%  | -50.27%            | -51.16% |    -0.83 |       92 | 54.33%     | ok               |
|          30 | -49.82%  | -50.27%            | -53.36% |    -0.91 |       87 | 45.50%     | ok               |

## NOW Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -3.41%   | -42.86%            | -49.77% |     0.18 |       76 | 57.07%     | ok               |
|          30 | -3.75%   | -42.86%            | -42.66% |     0.17 |       77 | 51.08%     | ok               |
|          25 | -8.28%   | -42.86%            | -47.93% |     0.12 |       69 | 54.58%     | ok               |
|          15 | -9.56%   | -42.86%            | -52.56% |     0.12 |       82 | 60.57%     | ok               |
|          35 | -14.02%  | -42.86%            | -48.24% |     0.03 |       80 | 46.09%     | ok               |

## NVDA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -15.06%  | 39.29%             | -38.53% |     0.02 |       72 | 51.69%     | ok               |
|          25 | -22.75%  | 39.29%             | -44.52% |    -0.1  |       79 | 48.48%     | ok               |
|          30 | -22.49%  | 39.29%             | -43.72% |    -0.1  |       80 | 45.63%     | ok               |
|          15 | -29.33%  | 39.29%             | -47.95% |    -0.17 |       80 | 55.97%     | ok               |
|          35 | -33.11%  | 39.29%             | -51.29% |    -0.29 |       88 | 42.96%     | ok               |

## OP-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 60.58%   | -86.08%            | -33.09% |     0.88 |       42 | 13.03%     | ok               |
|          45 | 71.21%   | -86.08%            | -30.78% |     0.86 |       44 | 18.77%     | ok               |
|          40 | 52.88%   | -86.08%            | -43.68% |     0.69 |       46 | 26.82%     | ok               |
|          35 | 12.32%   | -86.08%            | -56.85% |     0.34 |       56 | 31.80%     | ok               |
|          30 | 10.21%   | -86.08%            | -56.46% |     0.33 |       68 | 36.97%     | ok               |

## ORCL Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 123.03%  | -24.73%            | -39.54% |     0.96 |       69 | 58.24%     | ok               |
|          45 | 94.23%   | -24.73%            | -32.35% |     0.91 |       56 | 36.61%     | ok               |
|          25 | 79.32%   | -24.73%            | -33.21% |     0.77 |       61 | 50.75%     | ok               |
|          20 | 74.32%   | -24.73%            | -34.70% |     0.74 |       70 | 53.91%     | ok               |
|          35 | 68.08%   | -24.73%            | -31.95% |     0.72 |       64 | 45.09%     | ok               |

## OXY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 6.23%    | -9.55%             | -28.48% |     0.23 |       63 | 44.33%     | ok               |
|          35 | 3.49%    | -9.55%             | -26.37% |     0.18 |       70 | 39.67%     | ok               |
|          50 | -3.31%   | -9.55%             | -26.34% |     0.04 |       50 | 29.00%     | ok               |
|          40 | -4.82%   | -9.55%             | -28.30% |     0.02 |       58 | 36.17%     | ok               |
|          25 | -8.58%   | -9.55%             | -38.51% |    -0.02 |       73 | 47.83%     | ok               |

## PEP Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 20.78%   | -13.73%            | -11.91% |     0.79 |       42 | 28.67%     | ok               |
|          45 | 8.94%    | -13.73%            | -14.50% |     0.38 |       52 | 32.00%     | ok               |
|          30 | 0.59%    | -13.73%            | -21.35% |     0.09 |       74 | 46.33%     | ok               |
|          35 | -0.67%   | -13.73%            | -21.42% |     0.05 |       73 | 40.67%     | ok               |
|          40 | -1.62%   | -13.73%            | -18.04% |    -0    |       66 | 36.17%     | ok               |

## PEPE-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -23.20%  | -64.02%            | -60.19% |     0.05 |       74 | 46.93%     | ok               |
|          15 | -36.33%  | -64.02%            | -66.83% |    -0    |       83 | 63.03%     | ok               |
|          20 | -38.38%  | -64.02%            | -64.85% |    -0.09 |       93 | 57.85%     | ok               |
|          35 | -30.15%  | -64.02%            | -60.83% |    -0.09 |       66 | 43.10%     | ok               |
|          25 | -44.87%  | -64.02%            | -65.71% |    -0.22 |       90 | 52.11%     | ok               |

## PFE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -14.86%  | -1.68%             | -28.40% |    -0.49 |       42 | 19.33%     | ok               |
|          45 | -20.15%  | -1.68%             | -29.35% |    -0.62 |       54 | 22.83%     | ok               |
|          40 | -24.86%  | -1.68%             | -34.70% |    -0.76 |       80 | 28.33%     | ok               |
|          35 | -33.23%  | -1.68%             | -41.56% |    -1.04 |       90 | 35.33%     | ok               |
|          30 | -39.82%  | -1.68%             | -47.31% |    -1.24 |       85 | 38.17%     | ok               |

## PG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -2.99%   | 5.92%              | -19.77% |    -0.05 |       50 | 32.17%     | ok               |
|          35 | -6.30%   | 5.92%              | -18.66% |    -0.17 |       58 | 35.67%     | ok               |
|          45 | -11.21%  | 5.92%              | -21.69% |    -0.39 |       50 | 29.83%     | ok               |
|          30 | -13.74%  | 5.92%              | -23.92% |    -0.44 |       59 | 38.50%     | ok               |
|          25 | -15.22%  | 5.92%              | -25.23% |    -0.49 |       69 | 39.83%     | ok               |

## PM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | -6.59%   | 76.60%             | -35.28% |    -0.06 |       84 | 44.33%     | ok               |
|          20 | -8.77%   | 76.60%             | -36.74% |    -0.1  |       81 | 52.83%     | ok               |
|          30 | -9.52%   | 76.60%             | -38.30% |    -0.13 |       79 | 47.83%     | ok               |
|          50 | -8.46%   | 76.60%             | -36.94% |    -0.14 |       66 | 35.33%     | ok               |
|          45 | -10.92%  | 76.60%             | -39.97% |    -0.2  |       70 | 37.83%     | ok               |

## POL-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 21.71%   | -61.25%            | -46.25% |     0.43 |       79 | 54.60%     | ok               |
|          20 | 16.97%   | -61.25%            | -48.58% |     0.39 |       89 | 59.00%     | ok               |
|          15 | 12.91%   | -61.25%            | -48.61% |     0.36 |       92 | 64.37%     | ok               |
|          50 | 10.68%   | -61.25%            | -30.34% |     0.31 |       50 | 19.73%     | ok               |
|          30 | 5.98%    | -61.25%            | -46.25% |     0.28 |       85 | 49.04%     | ok               |

## QCOM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -21.17%  | -18.81%            | -48.91% |    -0.1  |       73 | 41.76%     | ok               |
|          35 | -21.87%  | -18.81%            | -39.94% |    -0.14 |       77 | 37.44%     | ok               |
|          20 | -26.96%  | -18.81%            | -48.77% |    -0.18 |       69 | 45.09%     | ok               |
|          15 | -35.79%  | -18.81%            | -52.77% |    -0.32 |       71 | 47.75%     | ok               |
|          30 | -35.78%  | -18.81%            | -50.90% |    -0.37 |       77 | 40.10%     | ok               |

## QQQ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -5.14%   | 34.29%             | -17.16% |    -0.02 |       75 | 52.33%     | ok               |
|          25 | -5.99%   | 34.29%             | -14.05% |    -0.06 |       67 | 45.00%     | ok               |
|          30 | -7.13%   | 34.29%             | -15.84% |    -0.09 |       72 | 42.33%     | ok               |
|          20 | -8.43%   | 34.29%             | -15.89% |    -0.11 |       79 | 48.17%     | ok               |
|          35 | -18.00%  | 34.29%             | -18.29% |    -0.43 |       80 | 38.00%     | ok               |

## RENDER-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 7.47%    | -59.99%            | -44.97% |     0.35 |       88 | 62.64%     | ok               |
|          20 | -0.07%   | -59.99%            | -51.80% |     0.28 |       89 | 57.28%     | ok               |
|          25 | -4.75%   | -59.99%            | -51.59% |     0.23 |       83 | 51.34%     | ok               |
|          30 | -45.93%  | -59.99%            | -57.91% |    -0.33 |       86 | 45.79%     | ok               |
|          50 | -29.16%  | -59.99%            | -46.04% |    -0.4  |       58 | 16.67%     | ok               |

## RTX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 29.52%   | 100.51%            | -18.66% |     0.65 |       72 | 58.83%     | ok               |
|          25 | 26.85%   | 100.51%            | -18.59% |     0.61 |       64 | 56.17%     | ok               |
|          15 | 23.47%   | 100.51%            | -19.55% |     0.54 |       65 | 61.83%     | ok               |
|          30 | 19.29%   | 100.51%            | -16.99% |     0.48 |       73 | 53.17%     | ok               |
|          50 | 13.31%   | 100.51%            | -18.42% |     0.43 |       62 | 39.83%     | ok               |

## SBUX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -2.18%   | 51.22%             | -23.55% |     0.06 |       63 | 42.33%     | ok               |
|          40 | -1.90%   | 51.22%             | -25.43% |     0.05 |       56 | 33.33%     | ok               |
|          45 | -4.28%   | 51.22%             | -27.26% |    -0.02 |       62 | 28.83%     | ok               |
|          50 | -4.53%   | 51.22%             | -25.13% |    -0.03 |       50 | 24.50%     | ok               |
|          20 | -10.44%  | 51.22%             | -30.94% |    -0.09 |       64 | 44.83%     | ok               |

## SCHW Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | -3.65%   | 23.03%             | -16.53% |    -0.04 |       64 | 31.67%     | ok               |
|          20 | -6.50%   | 23.03%             | -29.24% |    -0.06 |       73 | 53.00%     | ok               |
|          25 | -7.12%   | 23.03%             | -28.76% |    -0.07 |       65 | 51.33%     | ok               |
|          50 | -5.08%   | 23.03%             | -13.28% |    -0.13 |       58 | 28.17%     | ok               |
|          15 | -12.90%  | 23.03%             | -31.37% |    -0.21 |       82 | 57.17%     | ok               |

## SHIB-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -10.24%  | -68.62%            | -44.71% |     0.09 |       83 | 66.09%     | ok               |
|          20 | -18.08%  | -68.62%            | -49.90% |    -0.03 |       80 | 60.73%     | ok               |
|          35 | -20.58%  | -68.62%            | -48.01% |    -0.12 |       73 | 44.64%     | ok               |
|          25 | -23.96%  | -68.62%            | -50.56% |    -0.13 |       76 | 57.09%     | ok               |
|          50 | -20.64%  | -68.62%            | -36.26% |    -0.24 |       52 | 19.92%     | ok               |

## SHY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd    |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:-------|---------:|---------:|:-----------|:-----------------|
|          30 | -1.90%   | -1.04%             | -3.30% |    -0.63 |       54 | 39.00%     | ok               |
|          40 | -2.07%   | -1.04%             | -3.52% |    -0.71 |       58 | 35.50%     | ok               |
|          45 | -2.14%   | -1.04%             | -3.37% |    -0.81 |       56 | 28.83%     | ok               |
|          35 | -2.43%   | -1.04%             | -3.61% |    -0.82 |       56 | 36.83%     | ok               |
|          50 | -2.14%   | -1.04%             | -3.34% |    -0.86 |       46 | 24.83%     | ok               |

## SKY-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -41.82%  | -37.03%            | -63.21% |    -0.35 |       79 | 57.66%     | ok               |
|          30 | -45.15%  | -37.03%            | -63.94% |    -0.5  |       87 | 46.74%     | ok               |
|          35 | -44.98%  | -37.03%            | -63.82% |    -0.54 |       80 | 38.70%     | ok               |
|          25 | -51.35%  | -37.03%            | -67.20% |    -0.61 |       80 | 50.00%     | ok               |
|          20 | -56.61%  | -37.03%            | -70.74% |    -0.69 |       81 | 53.45%     | ok               |

## SLB Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -10.30%  | 4.07%              | -27.89% |    -0.16 |       48 | 25.50%     | ok               |
|          40 | -16.52%  | 4.07%              | -30.85% |    -0.24 |       54 | 35.17%     | ok               |
|          45 | -16.68%  | 4.07%              | -29.16% |    -0.26 |       60 | 32.50%     | ok               |
|          35 | -34.20%  | 4.07%              | -46.62% |    -0.66 |       72 | 43.00%     | ok               |
|          25 | -37.63%  | 4.07%              | -51.35% |    -0.68 |       84 | 53.00%     | ok               |

## SLV Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 60.44%   | 43.60%             | -28.72% |     0.79 |       54 | 33.00%     | ok               |
|          45 | 57.59%   | 43.60%             | -31.33% |     0.76 |       63 | 34.83%     | ok               |
|          20 | 60.05%   | 43.60%             | -37.05% |     0.75 |       70 | 47.83%     | ok               |
|          40 | 56.34%   | 43.60%             | -34.28% |     0.75 |       67 | 36.83%     | ok               |
|          15 | 57.37%   | 43.60%             | -47.98% |     0.7  |       71 | 52.50%     | ok               |

## SMH Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 61.56%   | 66.31%             | -31.01% |     0.81 |       47 | 45.17%     | ok               |
|          25 | 46.95%   | 66.31%             | -32.92% |     0.69 |       44 | 43.67%     | ok               |
|          30 | 42.23%   | 66.31%             | -33.97% |     0.65 |       50 | 42.17%     | ok               |
|          35 | 28.39%   | 66.31%             | -34.34% |     0.51 |       56 | 40.00%     | ok               |
|          45 | 25.39%   | 66.31%             | -32.22% |     0.49 |       52 | 34.17%     | ok               |

## SNX-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 14.09%   | -75.42%            | -44.08% |     0.36 |       48 | 28.54%     | ok               |
|          40 | 14.08%   | -75.42%            | -29.01% |     0.36 |       44 | 24.33%     | ok               |
|          20 | -0.18%   | -75.42%            | -53.03% |     0.24 |       73 | 44.64%     | ok               |
|          30 | -11.49%  | -75.42%            | -50.74% |     0.07 |       60 | 34.87%     | ok               |
|          15 | -16.06%  | -75.42%            | -54.74% |     0.07 |       76 | 49.43%     | ok               |

## SOL-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 72.70%   | -52.82%            | -40.41% |     0.85 |       52 | 40.04%     | ok               |
|          35 | 42.02%   | -52.82%            | -44.32% |     0.61 |       66 | 46.17%     | ok               |
|          45 | 34.88%   | -52.82%            | -47.42% |     0.58 |       50 | 33.52%     | ok               |
|          25 | 17.90%   | -52.82%            | -42.01% |     0.4  |       66 | 56.70%     | ok               |
|          15 | 10.95%   | -52.82%            | -46.84% |     0.34 |       73 | 64.37%     | ok               |

## SOXX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 43.87%   | 62.76%             | -39.85% |     0.64 |       53 | 43.67%     | ok               |
|          30 | 39.87%   | 62.76%             | -40.34% |     0.6  |       55 | 41.50%     | ok               |
|          35 | 38.51%   | 62.76%             | -38.63% |     0.59 |       55 | 39.17%     | ok               |
|          20 | 33.44%   | 62.76%             | -38.67% |     0.54 |       59 | 44.33%     | ok               |
|          40 | 23.79%   | 62.76%             | -40.71% |     0.45 |       56 | 36.67%     | ok               |

## SPY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -1.14%   | 31.58%             | -14.25% |     0.03 |       64 | 48.83%     | ok               |
|          15 | -4.01%   | 31.58%             | -16.80% |    -0.06 |       71 | 52.00%     | ok               |
|          25 | -6.58%   | 31.58%             | -15.22% |    -0.17 |       62 | 47.83%     | ok               |
|          30 | -11.14%  | 31.58%             | -16.47% |    -0.35 |       65 | 45.33%     | ok               |
|          40 | -10.67%  | 31.58%             | -16.48% |    -0.38 |       70 | 36.50%     | ok               |

## SUSHI-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -41.08%  | -73.64%            | -64.61% |    -0.4  |       70 | 32.57%     | ok               |
|          35 | -44.78%  | -73.64%            | -72.19% |    -0.4  |       75 | 38.12%     | ok               |
|          15 | -60.28%  | -73.64%            | -80.08% |    -0.53 |       87 | 56.32%     | ok               |
|          25 | -57.83%  | -73.64%            | -78.40% |    -0.59 |       80 | 48.08%     | ok               |
|          50 | -37.21%  | -73.64%            | -48.10% |    -0.59 |       60 | 14.18%     | ok               |

## T Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 64.30%   | 24.06%             | -18.13% |     1.07 |       70 | 61.50%     | ok               |
|          25 | 62.39%   | 24.06%             | -17.66% |     1.05 |       70 | 58.83%     | ok               |
|          15 | 64.91%   | 24.06%             | -15.08% |     1.04 |       75 | 66.17%     | ok               |
|          30 | 54.18%   | 24.06%             | -17.01% |     0.96 |       68 | 56.33%     | ok               |
|          35 | 36.04%   | 24.06%             | -14.49% |     0.74 |       76 | 51.67%     | ok               |

## TGT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 5.32%    | 16.50%             | -29.29% |     0.21 |       84 | 47.00%     | ok               |
|          30 | -0.57%   | 16.50%             | -32.83% |     0.09 |       60 | 39.33%     | ok               |
|          15 | -1.94%   | 16.50%             | -28.67% |     0.08 |       70 | 51.83%     | ok               |
|          25 | -2.53%   | 16.50%             | -34.49% |     0.05 |       68 | 42.33%     | ok               |
|          45 | -2.77%   | 16.50%             | -26.12% |     0.02 |       50 | 31.00%     | ok               |

## TIA-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -29.50%  | -77.31%            | -66.82% |     0.08 |       89 | 60.92%     | ok               |
|          20 | -38.67%  | -77.31%            | -68.67% |    -0.07 |       85 | 54.41%     | ok               |
|          25 | -39.99%  | -77.31%            | -69.36% |    -0.11 |       86 | 48.66%     | ok               |
|          35 | -35.56%  | -77.31%            | -66.58% |    -0.18 |       72 | 37.16%     | ok               |
|          30 | -49.11%  | -77.31%            | -75.44% |    -0.28 |       81 | 43.68%     | ok               |

## TLT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -6.24%   | -14.06%            | -11.47% |    -0.66 |       32 | 17.50%     | ok               |
|          45 | -12.80%  | -14.06%            | -14.92% |    -1.27 |       44 | 21.50%     | ok               |
|          40 | -15.23%  | -14.06%            | -18.39% |    -1.3  |       50 | 26.83%     | ok               |
|          35 | -18.53%  | -14.06%            | -21.31% |    -1.47 |       64 | 31.17%     | ok               |
|          30 | -22.07%  | -14.06%            | -24.39% |    -1.62 |       72 | 36.33%     | ok               |

## TMO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 45.90%   | 28.97%             | -8.17%  |     1    |       50 | 35.17%     | ok               |
|          45 | 46.19%   | 28.97%             | -9.69%  |     0.96 |       52 | 40.00%     | ok               |
|          35 | 44.20%   | 28.97%             | -13.84% |     0.85 |       65 | 49.67%     | ok               |
|          40 | 39.90%   | 28.97%             | -11.54% |     0.84 |       57 | 44.50%     | ok               |
|          30 | 42.20%   | 28.97%             | -18.85% |     0.79 |       65 | 55.50%     | ok               |

## TMUS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -3.25%   | -4.47%             | -41.04% |     0.05 |       70 | 59.50%     | ok               |
|          30 | -5.56%   | -4.47%             | -33.05% |    -0.02 |       74 | 46.00%     | ok               |
|          20 | -7.94%   | -4.47%             | -39.79% |    -0.06 |       74 | 53.67%     | ok               |
|          25 | -8.82%   | -4.47%             | -39.29% |    -0.08 |       75 | 49.17%     | ok               |
|          50 | -9.72%   | -4.47%             | -32.38% |    -0.2  |       56 | 31.67%     | ok               |

## TRX-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 25.63%   | 1.28%              | -19.01% |     0.81 |       54 | 41.76%     | ok               |
|          35 | 26.00%   | 1.28%              | -20.38% |     0.78 |       60 | 49.04%     | ok               |
|          30 | 26.13%   | 1.28%              | -21.91% |     0.78 |       58 | 51.53%     | ok               |
|          20 | 25.11%   | 1.28%              | -24.86% |     0.7  |       58 | 58.05%     | ok               |
|          25 | 21.26%   | 1.28%              | -25.84% |     0.64 |       60 | 54.60%     | ok               |

## TSLA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 15.82%   | 68.13%             | -30.84% |     0.35 |       64 | 28.29%     | ok               |
|          40 | -14.71%  | 68.13%             | -51.34% |     0.01 |       65 | 33.44%     | ok               |
|          45 | -26.79%  | 68.13%             | -52.23% |    -0.18 |       71 | 30.78%     | ok               |
|          35 | -41.68%  | 68.13%             | -59.08% |    -0.39 |       76 | 35.77%     | ok               |
|          30 | -51.37%  | 68.13%             | -58.58% |    -0.56 |       76 | 39.93%     | ok               |

## TXN Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -4.17%   | 46.03%             | -43.95% |     0.06 |       70 | 31.78%     | ok               |
|          35 | -17.62%  | 46.03%             | -42.08% |    -0.15 |       84 | 45.26%     | ok               |
|          20 | -23.49%  | 46.03%             | -37.19% |    -0.19 |       74 | 55.07%     | ok               |
|          15 | -25.23%  | 46.03%             | -38.02% |    -0.21 |       79 | 59.40%     | ok               |
|          40 | -22.66%  | 46.03%             | -44.52% |    -0.25 |       78 | 42.76%     | ok               |

## UNH Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 38.17%   | -30.29%            | -26.31% |     0.61 |       72 | 48.33%     | ok               |
|          35 | 35.92%   | -30.29%            | -27.21% |     0.59 |       69 | 43.33%     | ok               |
|          15 | 35.79%   | -30.29%            | -26.07% |     0.56 |       78 | 63.17%     | ok               |
|          20 | 33.32%   | -30.29%            | -26.96% |     0.55 |       73 | 56.83%     | ok               |
|          50 | 29.95%   | -30.29%            | -36.32% |     0.54 |       52 | 30.17%     | ok               |

## UNI-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 141.94%  | -31.15%            | -25.19% |     1.17 |       54 | 27.39%     | ok               |
|          45 | 140.93%  | -31.15%            | -31.03% |     1.11 |       58 | 35.44%     | ok               |
|          40 | 112.19%  | -31.15%            | -44.12% |     0.97 |       62 | 42.15%     | ok               |
|          35 | 83.84%   | -31.15%            | -48.64% |     0.82 |       60 | 46.74%     | ok               |
|          30 | 18.92%   | -31.15%            | -59.65% |     0.43 |       76 | 50.96%     | ok               |

## UPS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -15.03%  | -18.31%            | -24.11% |    -0.26 |       46 | 25.50%     | ok               |
|          40 | -18.16%  | -18.31%            | -27.01% |    -0.3  |       62 | 35.17%     | ok               |
|          20 | -22.20%  | -18.31%            | -32.74% |    -0.31 |       78 | 52.33%     | ok               |
|          15 | -25.74%  | -18.31%            | -35.80% |    -0.38 |       80 | 56.33%     | ok               |
|          25 | -28.87%  | -18.31%            | -36.37% |    -0.48 |       73 | 49.00%     | ok               |

## USO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 4.34%    | 81.55%             | -42.77% |     0.21 |       74 | 37.83%     | ok               |
|          15 | 3.52%    | 81.55%             | -38.14% |     0.2  |       68 | 41.67%     | ok               |
|          45 | 1.06%    | 81.55%             | -33.52% |     0.15 |       48 | 24.67%     | ok               |
|          25 | -5.93%   | 81.55%             | -42.05% |     0.06 |       74 | 35.50%     | ok               |
|          30 | -11.87%  | 81.55%             | -41.99% |    -0.04 |       71 | 33.17%     | ok               |

## VEA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 0.85%    | 33.42%             | -16.89% |     0.09 |       58 | 50.17%     | ok               |
|          20 | -1.91%   | 33.42%             | -17.40% |    -0.02 |       59 | 47.50%     | ok               |
|          25 | -6.75%   | 33.42%             | -18.46% |    -0.23 |       61 | 45.50%     | ok               |
|          30 | -7.88%   | 33.42%             | -18.84% |    -0.29 |       66 | 41.50%     | ok               |
|          35 | -8.78%   | 33.42%             | -18.12% |    -0.34 |       54 | 39.17%     | ok               |

## VIXY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -58.68%  | -55.47%            | -71.11% |    -0.67 |       38 | 9.17%      | ok               |
|          45 | -67.54%  | -55.47%            | -77.30% |    -0.87 |       58 | 14.17%     | ok               |
|          40 | -74.52%  | -55.47%            | -82.18% |    -1    |       72 | 18.17%     | ok               |
|          30 | -85.01%  | -55.47%            | -91.73% |    -1.15 |      102 | 32.33%     | ok               |
|          35 | -81.29%  | -55.47%            | -86.23% |    -1.16 |       98 | 24.83%     | ok               |

## VNQ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -12.56%  | 8.37%              | -18.53% |    -0.6  |       42 | 23.50%     | ok               |
|          25 | -15.34%  | 8.37%              | -22.16% |    -0.6  |       70 | 43.17%     | ok               |
|          45 | -13.68%  | 8.37%              | -20.44% |    -0.63 |       54 | 26.33%     | ok               |
|          20 | -17.01%  | 8.37%              | -23.83% |    -0.65 |       72 | 46.50%     | ok               |
|          15 | -17.90%  | 8.37%              | -24.73% |    -0.68 |       67 | 47.83%     | ok               |

## VTI Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -1.65%   | 31.68%             | -13.96% |     0.01 |       65 | 49.67%     | ok               |
|          15 | -9.28%   | 31.68%             | -15.70% |    -0.24 |       68 | 52.33%     | ok               |
|          25 | -12.89%  | 31.68%             | -16.10% |    -0.41 |       59 | 47.83%     | ok               |
|          40 | -17.48%  | 31.68%             | -20.73% |    -0.69 |       74 | 37.50%     | ok               |
|          35 | -18.42%  | 31.68%             | -21.19% |    -0.71 |       66 | 42.17%     | ok               |

## VWO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -11.76%  | 21.99%             | -25.84% |    -0.32 |       69 | 44.83%     | ok               |
|          15 | -12.40%  | 21.99%             | -23.70% |    -0.33 |       74 | 47.00%     | ok               |
|          45 | -13.90%  | 21.99%             | -23.20% |    -0.46 |       58 | 32.17%     | ok               |
|          40 | -14.70%  | 21.99%             | -23.50% |    -0.48 |       68 | 35.00%     | ok               |
|          30 | -18.58%  | 21.99%             | -25.04% |    -0.6  |       80 | 41.00%     | ok               |

## VZ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -3.10%   | 17.23%             | -12.96% |    -0.04 |       56 | 28.67%     | ok               |
|          25 | -17.38%  | 17.23%             | -26.32% |    -0.42 |       81 | 47.67%     | ok               |
|          20 | -22.26%  | 17.23%             | -35.02% |    -0.43 |       80 | 52.83%     | ok               |
|          35 | -18.88%  | 17.23%             | -26.97% |    -0.55 |       64 | 39.17%     | ok               |
|          45 | -18.61%  | 17.23%             | -26.23% |    -0.57 |       72 | 33.00%     | ok               |

## WFC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | -14.18%  | 41.80%             | -27.31% |    -0.26 |       77 | 42.83%     | ok               |
|          50 | -11.25%  | 41.80%             | -20.08% |    -0.31 |       56 | 32.33%     | ok               |
|          45 | -15.31%  | 41.80%             | -25.74% |    -0.4  |       60 | 36.00%     | ok               |
|          40 | -16.13%  | 41.80%             | -24.62% |    -0.41 |       68 | 39.17%     | ok               |
|          20 | -24.92%  | 41.80%             | -33.14% |    -0.42 |       80 | 54.17%     | ok               |

## WIF-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 61.24%   | -82.59%            | -40.67% |     0.67 |       67 | 51.92%     | ok               |
|          25 | 25.71%   | -82.59%            | -44.74% |     0.47 |       65 | 48.08%     | ok               |
|          15 | 22.79%   | -82.59%            | -46.21% |     0.46 |       79 | 55.36%     | ok               |
|          30 | -1.08%   | -82.59%            | -52.76% |     0.27 |       66 | 45.40%     | ok               |
|          35 | -1.05%   | -82.59%            | -56.62% |     0.23 |       64 | 39.08%     | ok               |

## WMT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 35.51%   | 81.93%             | -12.87% |     1.04 |       38 | 35.00%     | ok               |
|          45 | 34.50%   | 81.93%             | -14.82% |     0.98 |       44 | 37.50%     | ok               |
|          35 | 29.06%   | 81.93%             | -18.90% |     0.8  |       62 | 45.33%     | ok               |
|          40 | 25.70%   | 81.93%             | -19.17% |     0.75 |       54 | 39.50%     | ok               |
|          15 | 10.45%   | 81.93%             | -26.82% |     0.31 |       82 | 59.83%     | ok               |

## XBI Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 8.56%    | 64.45%             | -16.08% |     0.3  |       50 | 33.17%     | ok               |
|          45 | 4.44%    | 64.45%             | -17.35% |     0.19 |       48 | 30.67%     | ok               |
|          35 | -1.47%   | 64.45%             | -17.82% |     0.04 |       58 | 35.83%     | ok               |
|          30 | -3.53%   | 64.45%             | -19.01% |    -0.01 |       60 | 37.33%     | ok               |
|          25 | -5.00%   | 64.45%             | -24.31% |    -0.04 |       70 | 39.83%     | ok               |

## XLB Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -2.52%   | 14.24%             | -17.62% |    -0.03 |       52 | 29.50%     | ok               |
|          50 | -3.77%   | 14.24%             | -17.58% |    -0.09 |       42 | 24.83%     | ok               |
|          35 | -6.18%   | 14.24%             | -20.89% |    -0.16 |       54 | 32.67%     | ok               |
|          25 | -9.34%   | 14.24%             | -20.46% |    -0.27 |       60 | 39.17%     | ok               |
|          45 | -8.69%   | 14.24%             | -18.91% |    -0.28 |       42 | 26.67%     | ok               |

## XLC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -0.80%   | 27.65%             | -12.33% |     0.04 |       63 | 47.17%     | ok               |
|          50 | -0.93%   | 27.65%             | -12.48% |    -0    |       66 | 34.83%     | ok               |
|          25 | -4.03%   | 27.65%             | -15.42% |    -0.07 |       66 | 49.67%     | ok               |
|          20 | -4.56%   | 27.65%             | -15.26% |    -0.08 |       69 | 52.17%     | ok               |
|          45 | -3.71%   | 27.65%             | -13.21% |    -0.09 |       62 | 37.67%     | ok               |

## XLE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -0.76%   | 38.51%             | -25.98% |     0.06 |       58 | 38.67%     | ok               |
|          45 | -2.44%   | 38.51%             | -28.46% |     0.01 |       60 | 41.17%     | ok               |
|          30 | -2.94%   | 38.51%             | -34.77% |     0.01 |       74 | 48.67%     | ok               |
|          20 | -9.80%   | 38.51%             | -35.29% |    -0.14 |       82 | 54.17%     | ok               |
|          15 | -11.76%  | 38.51%             | -37.43% |    -0.18 |       98 | 58.33%     | ok               |

## XLF Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -0.16%   | 33.05%             | -19.58% |     0.06 |       76 | 57.83%     | ok               |
|          20 | -1.90%   | 33.05%             | -18.01% |     0.01 |       76 | 55.00%     | ok               |
|          25 | -9.18%   | 33.05%             | -23.22% |    -0.25 |       81 | 51.83%     | ok               |
|          30 | -9.35%   | 33.05%             | -23.61% |    -0.27 |       80 | 49.33%     | ok               |
|          35 | -17.81%  | 33.05%             | -25.43% |    -0.65 |       72 | 45.17%     | ok               |

## XLI Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 5.32%    | 36.63%             | -9.01%  |     0.24 |       83 | 51.83%     | ok               |
|          20 | -3.65%   | 36.63%             | -12.74% |    -0.08 |       77 | 46.00%     | ok               |
|          40 | -7.49%   | 36.63%             | -14.16% |    -0.28 |       78 | 35.00%     | ok               |
|          45 | -7.53%   | 36.63%             | -16.29% |    -0.3  |       72 | 32.00%     | ok               |
|          30 | -10.32%  | 36.63%             | -18.27% |    -0.38 |       80 | 41.83%     | ok               |

## XLK Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 43.97%   | 40.10%             | -18.51% |     0.78 |       52 | 50.83%     | ok               |
|          25 | 34.63%   | 40.10%             | -15.06% |     0.7  |       46 | 44.83%     | ok               |
|          20 | 35.03%   | 40.10%             | -19.61% |     0.68 |       54 | 47.67%     | ok               |
|          30 | 29.61%   | 40.10%             | -19.09% |     0.63 |       44 | 43.33%     | ok               |
|          35 | 10.11%   | 40.10%             | -21.79% |     0.3  |       60 | 40.33%     | ok               |

## XLM-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 14.79%   | -47.96%            | -51.61% |     0.37 |       71 | 53.26%     | ok               |
|          15 | 10.70%   | -47.96%            | -61.51% |     0.34 |       72 | 61.88%     | ok               |
|          30 | 5.53%    | -47.96%            | -54.74% |     0.28 |       71 | 50.57%     | ok               |
|          40 | 0.30%    | -47.96%            | -51.22% |     0.21 |       66 | 36.59%     | ok               |
|          50 | 0.09%    | -47.96%            | -46.88% |     0.19 |       46 | 23.18%     | ok               |

## XLP Threshold Sweep

|   threshold | return   | benchmark_return   | mdd    |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:-------|---------:|---------:|:-----------|:-----------------|
|          45 | 20.54%   | 19.05%             | -5.66% |     1.01 |       50 | 33.67%     | ok               |
|          40 | 18.66%   | 19.05%             | -7.32% |     0.91 |       66 | 36.83%     | ok               |
|          50 | 17.69%   | 19.05%             | -6.08% |     0.9  |       56 | 31.83%     | ok               |
|          30 | 17.17%   | 19.05%             | -8.04% |     0.8  |       61 | 42.67%     | ok               |
|          35 | 15.50%   | 19.05%             | -9.05% |     0.76 |       64 | 39.83%     | ok               |

## XLU Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 5.59%    | 28.00%             | -13.38% |     0.32 |       54 | 30.33%     | ok               |
|          45 | 4.44%    | 28.00%             | -14.33% |     0.26 |       58 | 31.50%     | ok               |
|          35 | 1.73%    | 28.00%             | -19.71% |     0.12 |       68 | 38.50%     | ok               |
|          40 | -0.17%   | 28.00%             | -16.41% |     0.03 |       72 | 34.50%     | ok               |
|          30 | -2.67%   | 28.00%             | -20.40% |    -0.07 |       73 | 42.00%     | ok               |

## XLV Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -22.09%  | 24.43%             | -23.05% |    -0.99 |       76 | 38.33%     | ok               |
|          25 | -23.39%  | 24.43%             | -24.34% |    -1.04 |       76 | 40.50%     | ok               |
|          15 | -25.63%  | 24.43%             | -26.76% |    -1.09 |       83 | 44.67%     | ok               |
|          45 | -22.56%  | 24.43%             | -23.90% |    -1.14 |       62 | 27.67%     | ok               |
|          50 | -22.57%  | 24.43%             | -24.33% |    -1.18 |       58 | 25.00%     | ok               |

## XLY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -9.21%   | 26.90%             | -18.98% |    -0.17 |       82 | 54.00%     | ok               |
|          30 | -12.04%  | 26.90%             | -22.28% |    -0.3  |       86 | 46.67%     | ok               |
|          20 | -14.44%  | 26.90%             | -22.50% |    -0.34 |       80 | 50.50%     | ok               |
|          50 | -10.56%  | 26.90%             | -13.35% |    -0.36 |       64 | 30.33%     | ok               |
|          35 | -14.35%  | 26.90%             | -23.94% |    -0.39 |       88 | 44.00%     | ok               |

## XOM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 5.40%    | 41.53%             | -19.90% |     0.22 |       59 | 38.33%     | ok               |
|          30 | 4.26%    | 41.53%             | -20.29% |     0.19 |       59 | 37.50%     | ok               |
|          50 | 2.08%    | 41.53%             | -21.48% |     0.13 |       38 | 29.00%     | ok               |
|          40 | -3.14%   | 41.53%             | -21.45% |    -0.01 |       54 | 33.83%     | ok               |
|          45 | -3.34%   | 41.53%             | -23.33% |    -0.02 |       46 | 30.17%     | ok               |

## XRP-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 13.62%   | -60.30%            | -36.96% |     0.35 |       74 | 44.83%     | ok               |
|          45 | 6.70%    | -60.30%            | -33.38% |     0.27 |       60 | 31.42%     | ok               |
|          40 | 3.07%    | -60.30%            | -36.92% |     0.23 |       68 | 37.74%     | ok               |
|          20 | 1.09%    | -60.30%            | -37.30% |     0.23 |       74 | 56.32%     | ok               |
|          15 | -0.37%   | -60.30%            | -38.27% |     0.22 |       75 | 60.92%     | ok               |

## YFI-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -40.62%  | -68.73%            | -55.32% |    -0.51 |       76 | 40.80%     | ok               |
|          25 | -42.55%  | -68.73%            | -58.33% |    -0.52 |       79 | 46.55%     | ok               |
|          35 | -41.36%  | -68.73%            | -50.73% |    -0.59 |       68 | 35.25%     | ok               |
|          15 | -50.08%  | -68.73%            | -65.43% |    -0.62 |       82 | 56.51%     | ok               |
|          40 | -40.17%  | -68.73%            | -47.07% |    -0.62 |       64 | 27.39%     | ok               |

## ZEC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 203.68%  | 2468.17%           | -30.64% |     1.09 |       44 | 27.59%     | ok               |
|          50 | 136.12%  | 2468.17%           | -41.34% |     0.92 |       40 | 24.33%     | ok               |
|          35 | 137.84%  | 2468.17%           | -50.84% |     0.91 |       52 | 31.99%     | ok               |
|          40 | 126.91%  | 2468.17%           | -54.22% |     0.87 |       50 | 30.46%     | ok               |
|          30 | 105.35%  | 2468.17%           | -56.50% |     0.8  |       56 | 34.87%     | ok               |
