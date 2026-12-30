# Market Tracker Backtest Report

_Generated: 2026-12-30T06:17:35+00:00_

## Data Sources

- Crypto: Kraken -> Coinbase -> CoinGecko OHLC -> CoinPaprika fallback chain.
- Stocks / ETFs / indices: Stooq -> Yahoo Finance fallback chain.
- Data rows are generated from real market APIs. Mock OHLCV rows are not generated.

## Data Freshness

- Rows: **92,868**
- Symbols: **161**
- Date range: **2024-08-07** to **2026-12-30**

## Latest Signals

| symbol     | date                |         close |   composite_score | signal   | data_source   |
|:-----------|:--------------------|--------------:|------------------:|:---------|:--------------|
| AAPL       | 2026-12-29 00:00:00 |   343.4       |         48.25     | LONG     | Yahoo Finance |
| ALGO-USD   | 2026-12-30 00:00:00 |     0.11526   |         70.5833   | LONG     | Kraken API    |
| AMD        | 2026-12-29 00:00:00 |   476.95      |         43.0833   | LONG     | Yahoo Finance |
| AVGO       | 2026-12-29 00:00:00 |   397.98      |         56        | LONG     | Yahoo Finance |
| BLK        | 2026-12-29 00:00:00 |  1138.94      |         67.4167   | LONG     | Yahoo Finance |
| CMCSA      | 2026-12-29 00:00:00 |    27.51      |         75.3333   | LONG     | Yahoo Finance |
| CSCO       | 2026-12-29 00:00:00 |   134.95      |         58.5833   | LONG     | Yahoo Finance |
| CVX        | 2026-12-29 00:00:00 |   215.13      |         50.25     | LONG     | Yahoo Finance |
| DIS        | 2026-12-29 00:00:00 |   135.5       |         69.3333   | LONG     | Yahoo Finance |
| DXY-INDEX  | 2026-12-30 00:00:00 |   106.769     |         64.7849   | LONG     | Yahoo Finance |
| IBM        | 2026-12-29 00:00:00 |   284.51      |         63.25     | LONG     | Yahoo Finance |
| KO         | 2026-12-29 00:00:00 |    94.7       |         48.25     | LONG     | Yahoo Finance |
| META       | 2026-12-29 00:00:00 |   722.07      |         74.4167   | LONG     | Yahoo Finance |
| UNI-USD    | 2026-12-30 00:00:00 |     4.6332    |         30.75     | LONG     | Kraken API    |
| VZ         | 2026-12-29 00:00:00 |    51.45      |         62.0833   | LONG     | Yahoo Finance |
| WMT        | 2026-12-29 00:00:00 |   124.61      |         31.9167   | LONG     | Yahoo Finance |
| XLC        | 2026-12-29 00:00:00 |   116.02      |         57.9167   | LONG     | Yahoo Finance |
| XLV        | 2026-12-29 00:00:00 |   181.71      |         41.25     | LONG     | Yahoo Finance |
| XLY        | 2026-12-29 00:00:00 |   118.42      |         67.0833   | LONG     | Yahoo Finance |
| ZEC-USD    | 2026-12-30 00:00:00 |   936.33      |         58        | LONG     | Kraken API    |
| AAVE-USD   | 2026-12-30 00:00:00 |    91.59      |          6        | NEUTRAL  | Kraken API    |
| ABBV       | 2026-12-29 00:00:00 |   295.04      |         63.5833   | NEUTRAL  | Yahoo Finance |
| ADA-USD    | 2026-12-30 00:00:00 |     0.124358  |         -6.75     | NEUTRAL  | Kraken API    |
| ADBE       | 2026-12-29 00:00:00 |   205.01      |        -20.75     | NEUTRAL  | Yahoo Finance |
| AGG        | 2026-12-29 00:00:00 |    95.24      |        -65.5      | NEUTRAL  | Yahoo Finance |
| AMAT       | 2026-12-29 00:00:00 |   298.04      |        -39.1667   | NEUTRAL  | Yahoo Finance |
| AMGN       | 2026-12-29 00:00:00 |   476.59      |         25.3333   | NEUTRAL  | Yahoo Finance |
| AMZN       | 2026-12-29 00:00:00 |   273.99      |         52.0833   | NEUTRAL  | Yahoo Finance |
| APT-USD    | 2026-12-30 00:00:00 |     0.3307    |         -6.75     | NEUTRAL  | Kraken API    |
| ARB-USD    | 2026-12-30 00:00:00 |     0.0958    |        -28.75     | NEUTRAL  | Kraken API    |
| ARKK       | 2026-12-29 00:00:00 |    75.56      |          6.83333  | NEUTRAL  | Yahoo Finance |
| ATOM-USD   | 2026-12-30 00:00:00 |     0.9108    |        -17.25     | NEUTRAL  | Kraken API    |
| AVAX-USD   | 2026-12-30 00:00:00 |     5.571     |        -20.5833   | NEUTRAL  | Kraken API    |
| BA         | 2026-12-29 00:00:00 |   160.87      |        -46        | NEUTRAL  | Yahoo Finance |
| BAC        | 2026-12-29 00:00:00 |    47.19      |         11.6667   | NEUTRAL  | Yahoo Finance |
| BCH-USD    | 2026-12-30 00:00:00 |   181.56      |         -4.75     | NEUTRAL  | Kraken API    |
| BITO       | 2026-12-29 00:00:00 |    12.65      |         -3.58333  | NEUTRAL  | Yahoo Finance |
| BND        | 2026-12-29 00:00:00 |    70.66      |        -63.3333   | NEUTRAL  | Yahoo Finance |
| BONK-USD   | 2026-12-30 00:00:00 |     1.947e-06 |         23        | NEUTRAL  | Kraken API    |
| BTC-USD    | 2026-12-30 00:00:00 | 48607.1       |        -17.5833   | NEUTRAL  | Kraken API    |
| CAT        | 2026-12-29 00:00:00 |   584         |         -1.58333  | NEUTRAL  | Yahoo Finance |
| CL         | 2026-12-29 00:00:00 |    95.8       |          4.41667  | NEUTRAL  | Yahoo Finance |
| COMP-USD   | 2026-12-30 00:00:00 |    10.06      |        -16.5      | NEUTRAL  | Kraken API    |
| COP        | 2026-12-29 00:00:00 |   139.56      |         38.6667   | NEUTRAL  | Yahoo Finance |
| COST       | 2026-12-29 00:00:00 |  1056.83      |         26.0833   | NEUTRAL  | Yahoo Finance |
| CRV-USD    | 2026-12-30 00:00:00 |     0.13175   |        -19.5833   | NEUTRAL  | Kraken API    |
| DASH-USD   | 2026-12-30 00:00:00 |    30.628     |          0.666667 | NEUTRAL  | Kraken API    |
| DBC        | 2026-12-29 00:00:00 |    27.8       |        -70.8333   | NEUTRAL  | Yahoo Finance |
| DE         | 2026-12-29 00:00:00 |   636.11      |        -27.75     | NEUTRAL  | Yahoo Finance |
| DIA        | 2026-12-29 00:00:00 |   503.8       |        -24        | NEUTRAL  | Yahoo Finance |
| DOGE-USD   | 2026-12-30 00:00:00 |     0.0467304 |         -6.75     | NEUTRAL  | Kraken API    |
| DOT-USD    | 2026-12-30 00:00:00 |     0.5291    |        -20.4167   | NEUTRAL  | Kraken API    |
| EEM        | 2026-12-29 00:00:00 |    56.73      |        -45.5      | NEUTRAL  | Yahoo Finance |
| EFA        | 2026-12-29 00:00:00 |    99.9       |        -35        | NEUTRAL  | Yahoo Finance |
| EOG        | 2026-12-29 00:00:00 |   150.44      |         38.6667   | NEUTRAL  | Yahoo Finance |
| ETC-USD    | 2026-12-30 00:00:00 |     4.669     |          4.5      | NEUTRAL  | Kraken API    |
| ETH-USD    | 2026-12-30 00:00:00 |  1573.71      |         -1.83333  | NEUTRAL  | Kraken API    |
| EWJ        | 2026-12-29 00:00:00 |    89.66      |         -4.58333  | NEUTRAL  | Yahoo Finance |
| FCX        | 2026-12-29 00:00:00 |    50.77      |        -51.1667   | NEUTRAL  | Yahoo Finance |
| FET-USD    | 2026-12-30 00:00:00 |     0.074     |        -19.25     | NEUTRAL  | Kraken API    |
| FIL-USD    | 2026-12-30 00:00:00 |     0.4406    |         25.6667   | NEUTRAL  | Kraken API    |
| FXI        | 2026-12-29 00:00:00 |    31.21      |        -29.9167   | NEUTRAL  | Yahoo Finance |
| GDX        | 2026-12-29 00:00:00 |    75.25      |        -65        | NEUTRAL  | Yahoo Finance |
| GDXJ       | 2026-12-29 00:00:00 |    90.72      |        -51.6667   | NEUTRAL  | Yahoo Finance |
| GE         | 2026-12-29 00:00:00 |   354.47      |         49.6667   | NEUTRAL  | Yahoo Finance |
| GLD        | 2026-12-29 00:00:00 |   324.24      |        -67.5      | NEUTRAL  | Yahoo Finance |
| GOOGL      | 2026-12-29 00:00:00 |   285.55      |         -5.33333  | NEUTRAL  | Yahoo Finance |
| GRT-USD    | 2026-12-30 00:00:00 |     0.01326   |        -20.9167   | NEUTRAL  | Kraken API    |
| GS         | 2026-12-29 00:00:00 |   813.62      |        -26.8333   | NEUTRAL  | Yahoo Finance |
| HBAR-USD   | 2026-12-30 00:00:00 |     0.04499   |        -16.25     | NEUTRAL  | Kraken API    |
| HON        | 2026-12-29 00:00:00 |   236.18      |         40.3333   | NEUTRAL  | Yahoo Finance |
| HYG        | 2026-12-29 00:00:00 |    76.28      |        -23.0833   | NEUTRAL  | Yahoo Finance |
| IBIT       | 2026-12-29 00:00:00 |    27.11      |         -5.33333  | NEUTRAL  | Yahoo Finance |
| ICP-USD    | 2026-12-30 00:00:00 |     1.426     |        -32.0833   | NEUTRAL  | Kraken API    |
| IEF        | 2026-12-29 00:00:00 |    90.51      |        -65.5      | NEUTRAL  | Yahoo Finance |
| IEMG       | 2026-12-29 00:00:00 |    69.06      |        -45.5      | NEUTRAL  | Yahoo Finance |
| INJ-USD    | 2026-12-30 00:00:00 |     5.075     |          0.666667 | NEUTRAL  | Kraken API    |
| INTC       | 2026-12-29 00:00:00 |    57.5       |        -19.8333   | NEUTRAL  | Yahoo Finance |
| INTU       | 2026-12-29 00:00:00 |   277.85      |        -25.1667   | NEUTRAL  | Yahoo Finance |
| ITA        | 2026-12-29 00:00:00 |    75.04      |         43.0833   | NEUTRAL  | Yahoo Finance |
| IWM        | 2026-12-29 00:00:00 |   266.58      |        -52        | NEUTRAL  | Yahoo Finance |
| JNJ        | 2026-12-29 00:00:00 |   259.8       |         -3.5      | NEUTRAL  | Yahoo Finance |
| JPM        | 2026-12-29 00:00:00 |   311.19      |         -0.25     | NEUTRAL  | Yahoo Finance |
| LDO-USD    | 2026-12-30 00:00:00 |     0.2192    |         25.6667   | NEUTRAL  | Kraken API    |
| LIN        | 2026-12-29 00:00:00 |   511.96      |         21.5      | NEUTRAL  | Yahoo Finance |
| LINK-USD   | 2026-12-30 00:00:00 |     7.49039   |         -7.08333  | NEUTRAL  | Kraken API    |
| LLY        | 2026-12-29 00:00:00 |  1350.39      |          1.41667  | NEUTRAL  | Yahoo Finance |
| LRCX       | 2026-12-29 00:00:00 |   181.22      |        -39.1667   | NEUTRAL  | Yahoo Finance |
| MCD        | 2026-12-29 00:00:00 |   290.14      |         52        | NEUTRAL  | Yahoo Finance |
| MPC        | 2026-12-29 00:00:00 |   376.57      |         42.4167   | NEUTRAL  | Yahoo Finance |
| MRK        | 2026-12-29 00:00:00 |   138.08      |         -9.41667  | NEUTRAL  | Yahoo Finance |
| MS         | 2026-12-29 00:00:00 |   166.79      |        -39.1667   | NEUTRAL  | Yahoo Finance |
| MSFT       | 2026-12-29 00:00:00 |   461.84      |          6.58333  | NEUTRAL  | Yahoo Finance |
| MU         | 2026-12-29 00:00:00 |   712.35      |         -7.58333  | NEUTRAL  | Yahoo Finance |
| NEAR-USD   | 2026-12-30 00:00:00 |     2.3086    |          3.91667  | NEUTRAL  | Kraken API    |
| NEM        | 2026-12-29 00:00:00 |   106.37      |        -57.9167   | NEUTRAL  | Yahoo Finance |
| NFLX       | 2026-12-29 00:00:00 |    63.03      |         15.9167   | NEUTRAL  | Yahoo Finance |
| NKE        | 2026-12-29 00:00:00 |    33.42      |        -20.25     | NEUTRAL  | Yahoo Finance |
| NOW        | 2026-12-29 00:00:00 |    80.25      |        -14.9167   | NEUTRAL  | Yahoo Finance |
| OP-USD     | 2026-12-30 00:00:00 |     0.06176   |        -13.4167   | NEUTRAL  | Kraken API    |
| ORCL       | 2026-12-29 00:00:00 |   115.26      |         12.25     | NEUTRAL  | Yahoo Finance |
| OXY        | 2026-12-29 00:00:00 |    53.34      |        -10.9167   | NEUTRAL  | Yahoo Finance |
| PEP        | 2026-12-29 00:00:00 |   141.85      |         50.5833   | NEUTRAL  | Yahoo Finance |
| PEPE-USD   | 2026-12-30 00:00:00 |     3.826e-06 |         27.1667   | NEUTRAL  | Kraken API    |
| PFE        | 2026-12-29 00:00:00 |    26.67      |        -27.25     | NEUTRAL  | Yahoo Finance |
| PG         | 2026-12-29 00:00:00 |   175.31      |         29.1667   | NEUTRAL  | Yahoo Finance |
| PM         | 2026-12-29 00:00:00 |   185.67      |         26.3333   | NEUTRAL  | Yahoo Finance |
| POL-USD    | 2026-12-30 00:00:00 |     0.05511   |        -16.6667   | NEUTRAL  | Kraken API    |
| QCOM       | 2026-12-29 00:00:00 |   163.08      |        -10.5833   | NEUTRAL  | Yahoo Finance |
| QQQ        | 2026-12-29 00:00:00 |   674.72      |         28.5833   | NEUTRAL  | Yahoo Finance |
| RENDER-USD | 2026-12-30 00:00:00 |     0.996     |        -15.75     | NEUTRAL  | Kraken API    |
| RTX        | 2026-12-29 00:00:00 |   208.96      |         39.3333   | NEUTRAL  | Yahoo Finance |
| SBUX       | 2026-12-29 00:00:00 |   107.82      |         18.3333   | NEUTRAL  | Yahoo Finance |
| SCHW       | 2026-12-29 00:00:00 |    94.92      |         20.0833   | NEUTRAL  | Yahoo Finance |
| SHIB-USD   | 2026-12-30 00:00:00 |     3.091e-06 |         -4.75     | NEUTRAL  | Kraken API    |
| SHY        | 2026-12-29 00:00:00 |    81.11      |        -56.5833   | NEUTRAL  | Yahoo Finance |
| SKY-USD    | 2026-12-30 00:00:00 |     0.04382   |        -13.5      | NEUTRAL  | Kraken API    |
| SLB        | 2026-12-29 00:00:00 |    47.66      |         -9.25     | NEUTRAL  | Yahoo Finance |
| SLV        | 2026-12-29 00:00:00 |    37.08      |        -51.6667   | NEUTRAL  | Yahoo Finance |
| SMH        | 2026-12-29 00:00:00 |   444.03      |        -19.5833   | NEUTRAL  | Yahoo Finance |
| SNX-USD    | 2026-12-30 00:00:00 |     0.1158    |          0.916667 | NEUTRAL  | Kraken API    |
| SOL-USD    | 2026-12-30 00:00:00 |    60.11      |        -17.5833   | NEUTRAL  | Kraken API    |
| SOXX       | 2026-12-29 00:00:00 |   139.97      |        -19.5833   | NEUTRAL  | Yahoo Finance |
| SPY        | 2026-12-29 00:00:00 |   736.27      |         48.5833   | NEUTRAL  | Yahoo Finance |
| SUSHI-USD  | 2026-12-30 00:00:00 |     0.1297    |          0.416667 | NEUTRAL  | Kraken API    |
| T          | 2026-12-29 00:00:00 |    24.41      |         50.5      | NEUTRAL  | Yahoo Finance |
| TGT        | 2026-12-29 00:00:00 |   161.96      |         -4.58333  | NEUTRAL  | Yahoo Finance |
| TIA-USD    | 2026-12-30 00:00:00 |     0.247     |        -12.5833   | NEUTRAL  | Kraken API    |
| TLT        | 2026-12-29 00:00:00 |    79.45      |        -65.5      | NEUTRAL  | Yahoo Finance |
| TMO        | 2026-12-29 00:00:00 |   729.65      |         58.3333   | NEUTRAL  | Yahoo Finance |
| TMUS       | 2026-12-29 00:00:00 |   171.6       |         26.8333   | NEUTRAL  | Yahoo Finance |
| TRX-USD    | 2026-12-30 00:00:00 |     0.285753  |         12        | NEUTRAL  | Kraken API    |
| TSLA       | 2026-12-29 00:00:00 |   384.24      |         48.0833   | NEUTRAL  | Yahoo Finance |
| TXN        | 2026-12-29 00:00:00 |   292.01      |         41.0833   | NEUTRAL  | Yahoo Finance |
| UNH        | 2026-12-29 00:00:00 |   353.85      |        -22.6667   | NEUTRAL  | Yahoo Finance |
| UPS        | 2026-12-29 00:00:00 |   115.86      |         53        | NEUTRAL  | Yahoo Finance |
| USO        | 2026-12-29 00:00:00 |   133.13      |        -19.25     | NEUTRAL  | Yahoo Finance |
| VEA        | 2026-12-29 00:00:00 |    66         |        -52        | NEUTRAL  | Yahoo Finance |
| VIXY       | 2026-12-29 00:00:00 |    17.1       |        -57.8333   | NEUTRAL  | Yahoo Finance |
| VNQ        | 2026-12-29 00:00:00 |    97.44      |         55.3333   | NEUTRAL  | Yahoo Finance |
| VTI        | 2026-12-29 00:00:00 |   362.76      |         48.5833   | NEUTRAL  | Yahoo Finance |
| VWO        | 2026-12-29 00:00:00 |    52.23      |        -51.6667   | NEUTRAL  | Yahoo Finance |
| WFC        | 2026-12-29 00:00:00 |    79.33      |          2        | NEUTRAL  | Yahoo Finance |
| WIF-USD    | 2026-12-30 00:00:00 |     0.1223    |         18.1667   | NEUTRAL  | Kraken API    |
| XBI        | 2026-12-29 00:00:00 |   154.72      |        -29.1667   | NEUTRAL  | Yahoo Finance |
| XLB        | 2026-12-29 00:00:00 |    49.98      |        -25.25     | NEUTRAL  | Yahoo Finance |
| XLE        | 2026-12-29 00:00:00 |    63.11      |         42.75     | NEUTRAL  | Yahoo Finance |
| XLF        | 2026-12-29 00:00:00 |    55.97      |         51.5      | NEUTRAL  | Yahoo Finance |
| XLI        | 2026-12-29 00:00:00 |   169.13      |         44.6667   | NEUTRAL  | Yahoo Finance |
| XLK        | 2026-12-29 00:00:00 |   166.3       |          6.83333  | NEUTRAL  | Yahoo Finance |
| XLM-USD    | 2026-12-30 00:00:00 |     0.110062  |        -61.5      | NEUTRAL  | Kraken API    |
| XLP        | 2026-12-29 00:00:00 |    89.24      |          2.66667  | NEUTRAL  | Yahoo Finance |
| XLU        | 2026-12-29 00:00:00 |    43.59      |         22.0833   | NEUTRAL  | Yahoo Finance |
| XOM        | 2026-12-29 00:00:00 |   162.84      |         42.75     | NEUTRAL  | Yahoo Finance |
| XRP-USD    | 2026-12-30 00:00:00 |     0.75597   |         -4.75     | NEUTRAL  | Kraken API    |
| YFI-USD    | 2026-12-30 00:00:00 |  1422.9       |         -1.25     | NEUTRAL  | Kraken API    |
| C          | 2026-12-29 00:00:00 |   111.68      |        -31.5      | SHORT    | Yahoo Finance |
| CRM        | 2026-12-29 00:00:00 |   156.29      |        -34.25     | SHORT    | Yahoo Finance |
| HD         | 2026-12-29 00:00:00 |   330.36      |        -40.1667   | SHORT    | Yahoo Finance |
| LTC-USD    | 2026-12-30 00:00:00 |    39.76      |        -31.6667   | SHORT    | Kraken API    |
| NVDA       | 2026-12-29 00:00:00 |   140.11      |        -17.5833   | SHORT    | Yahoo Finance |

## Edge Summary

- Symbols with trades: **161** of 161
- Beat buy-and-hold: **37.89%** of traded symbols
- Positive return: **32.30%** of traded symbols
- Median strategy return: **-8.75%** (benchmark **20.72%**)
- Median excess vs benchmark: **-26.56%**
- Median Sharpe: **-0.06**
- Median exposure: **44.59%**

> Edge is real only if both _beat buy-and-hold_ and _median excess_ are convincingly positive across many symbols. Treat a single high-return symbol as noise.

## Portfolio Backtest

Actual capital-allocation books (not per-symbol averages). Benchmarks: `equal_weight_buyhold` (whole tracked universe), `spy_buyhold` (100% SPY), and `sixty_forty` (60% SPY / 40% AGG). `high_conf_voltarget` inverse-vol-weights the HIGH-confidence book; `conviction_long_short` is market-neutral. Judge on **Sharpe** and **max_drawdown** out-of-sample, not raw return: a fully-invested long book wins on return in a bull market but carries all the risk.

| strategy              | scope         | ann_return   | ann_vol   |   sharpe | max_drawdown   | total_return   |   avg_gross_exposure |
|:----------------------|:--------------|:-------------|:----------|---------:|:---------------|:---------------|---------------------:|
| equal_weight_buyhold  | full          | -3.61%       | 28.09%    |    -0.13 | -39.53%        | -20.51%        |                 1    |
| equal_weight_buyhold  | out_of_sample | 2.02%        | 26.63%    |     0.08 | -28.57%        | -1.61%         |                 1    |
| all_signals_ew        | full          | -15.71%      | 24.35%    |    -0.65 | -55.58%        | -43.30%        |                 1    |
| all_signals_ew        | out_of_sample | -3.85%       | 23.76%    |    -0.16 | -22.67%        | -6.85%         |                 1    |
| high_conf_ew          | full          | -16.29%      | 29.94%    |    -0.54 | -51.81%        | -46.75%        |                 0.89 |
| high_conf_ew          | out_of_sample | -6.02%       | 26.14%    |    -0.23 | -32.68%        | -9.55%         |                 0.89 |
| high_conf_voltarget   | full          | -16.83%      | 26.52%    |    -0.63 | -49.23%        | -46.04%        |                 0.89 |
| high_conf_voltarget   | out_of_sample | -9.36%       | 20.99%    |    -0.45 | -29.85%        | -11.59%        |                 0.89 |
| conviction_long_short | full          | -24.32%      | 22.13%    |    -1.1  | -55.52%        | -55.70%        |                 0.96 |
| conviction_long_short | out_of_sample | -12.21%      | 18.76%    |    -0.65 | -18.15%        | -13.81%        |                 0.96 |
| spy_buyhold           | full          | 2.91%        | 14.20%    |     0.2  | -19.52%        | 5.95%          |                 0.79 |
| spy_buyhold           | out_of_sample | -2.25%       | 11.69%    |    -0.19 | -19.22%        | -3.07%         |                 0.79 |
| sixty_forty           | full          | 0.99%        | 8.84%     |     0.11 | -13.73%        | 1.85%          |                 0.79 |
| sixty_forty           | out_of_sample | -2.69%       | 7.32%     |    -0.37 | -12.66%        | -3.09%         |                 0.79 |

## Walk-Forward Robustness

Each book measured across contiguous time folds (each a different regime). A book has durable edge only if `mean_sharpe` is positive, `min_sharpe` isn't deeply negative, and `pct_positive_folds` is high — a single great fold doesn't count. `fold_sharpes` lists each fold oldest-to-newest.

| strategy              |   n_folds |   mean_sharpe |   median_sharpe |   min_sharpe | pct_positive_folds   | mean_return   | fold_sharpes                  |
|:----------------------|----------:|--------------:|----------------:|-------------:|:---------------------|:--------------|:------------------------------|
| equal_weight_buyhold  |         5 |          0.13 |           -0.13 |        -0.99 | 40.00%               | -3.59%        | 1.49;-0.38;-0.99;0.68;-0.13   |
| all_signals_ew        |         5 |         -1.02 |           -1.52 |        -2.83 | 40.00%               | -8.99%        | -1.86;-2.83;0.84;-1.52;0.29   |
| high_conf_ew          |         5 |         -0.63 |           -0.45 |        -2.77 | 40.00%               | -10.01%       | -0.63;-2.77;0.45;0.26;-0.45   |
| high_conf_voltarget   |         5 |         -0.7  |           -0.2  |        -3.08 | 40.00%               | -10.01%       | -0.20;-3.08;0.31;0.44;-0.98   |
| conviction_long_short |         5 |         -1.3  |           -1.46 |        -2.74 | 0.00%                | -14.60%       | -2.74;-1.86;-0.19;-1.46;-0.26 |
| spy_buyhold           |         5 |          0.01 |           -0.07 |        -1.23 | 40.00%               | 1.48%         | 1.10;0.99;-0.74;-0.07;-1.23   |
| sixty_forty           |         5 |         -0.1  |           -0.48 |        -1.41 | 40.00%               | 0.50%         | 1.01;1.00;-0.62;-0.48;-1.41   |

## Strategy Comparison

Each decision rule backtested over the same data. `out_of_sample` is the most recent ~35% of each symbol's history (unseen tail). A rule has real edge only if `median_excess` and `beat_benchmark_pct` stay positive out-of-sample, not just full-sample.

| strategy        | scope         |   symbols | beat_benchmark_pct   | positive_pct   | median_return   | median_benchmark   | median_excess   |   median_sharpe |   total_trades |
|:----------------|:--------------|----------:|:---------------------|:---------------|:----------------|:-------------------|:----------------|----------------:|---------------:|
| trend           | full          |       161 | 37.89%               | 32.30%         | -8.75%          | 20.72%             | -26.56%         |           -0.06 |          11438 |
| trend           | out_of_sample |       161 | 53.42%               | 39.13%         | -2.53%          | -4.36%             | 2.27%           |           -0.08 |           3934 |
| mean_reversion  | full          |       156 | 42.31%               | 50.64%         | 0.08%           | 17.44%             | -17.17%         |            0.03 |           1200 |
| mean_reversion  | out_of_sample |       130 | 62.31%               | 57.69%         | 0.33%           | -5.37%             | 4.70%           |            0.39 |            444 |
| regime_adaptive | full          |       161 | 37.27%               | 34.16%         | -9.64%          | 20.72%             | -25.81%         |           -0.04 |          11688 |
| regime_adaptive | out_of_sample |       161 | 51.55%               | 38.51%         | -2.53%          | -4.36%             | 0.99%           |           -0.08 |           4052 |

## Signal Calibration

Realized forward return in the signal's direction, grouped by confidence. HIGH should outrank LOW for the confidence score to be meaningful.

| confidence_level   |   horizon |     n | mean_return   | median_return   | win_rate   |
|:-------------------|----------:|------:|:--------------|:----------------|:-----------|
| HIGH               |         5 |  7243 | 0.11%         | 0.07%           | 51.22%     |
| MEDIUM             |         5 | 29671 | 0.12%         | 0.09%           | 51.04%     |
| LOW                |         5 |  3660 | -0.08%        | -0.08%          | 49.07%     |
| ALL                |         5 | 40574 | 0.10%         | 0.07%           | 50.89%     |
| HIGH               |        10 |  7228 | 0.52%         | 0.13%           | 51.58%     |
| MEDIUM             |        10 | 29534 | 0.49%         | 0.19%           | 51.62%     |
| LOW                |        10 |  3644 | 0.07%         | -0.03%          | 49.73%     |
| ALL                |        10 | 40406 | 0.46%         | 0.16%           | 51.44%     |
| HIGH               |        20 |  7189 | 1.22%         | 0.21%           | 51.62%     |
| MEDIUM             |        20 | 29153 | 1.50%         | 0.77%           | 54.44%     |
| LOW                |        20 |  3581 | 0.61%         | 0.21%           | 50.96%     |
| ALL                |        20 | 39923 | 1.37%         | 0.63%           | 53.62%     |

## Backtest Summary

### Data Quality / Signal Availability

- **ok**: 161 symbols

| symbol     |   trades | return   | benchmark_return   | mdd     |   sharpe | exposure   | skipped_reason   |
|:-----------|---------:|:---------|:-------------------|:--------|---------:|:-----------|:-----------------|
| AAPL       |       65 | -8.75%   | 63.66%             | -20.65% |    -0.09 | 44.93%     | ok               |
| AAVE-USD   |       73 | -46.09%  | -70.03%            | -66.32% |    -0.36 | 40.61%     | ok               |
| ABBV       |       64 | -17.41%  | 57.35%             | -30.52% |    -0.34 | 47.42%     | ok               |
| ADA-USD    |       76 | -31.84%  | -85.05%            | -52.70% |    -0.2  | 46.93%     | ok               |
| ADBE       |       72 | 2.55%    | -60.09%            | -31.20% |     0.18 | 52.75%     | ok               |
| AGG        |       68 | -7.23%   | -4.14%             | -10.31% |    -1.12 | 35.44%     | ok               |
| ALGO-USD   |       82 | -22.94%  | -59.74%            | -42.04% |    -0.03 | 41.19%     | ok               |
| AMAT       |       71 | -31.09%  | 66.96%             | -47.58% |    -0.18 | 49.75%     | ok               |
| AMD        |       58 | 15.61%   | 270.68%            | -38.64% |     0.36 | 34.94%     | ok               |
| AMGN       |       73 | -15.75%  | 52.51%             | -34.19% |    -0.27 | 51.25%     | ok               |
| AMZN       |       82 | -56.78%  | 68.33%             | -55.95% |    -1.69 | 37.10%     | ok               |
| APT-USD    |       70 | 24.18%   | -93.26%            | -56.14% |     0.47 | 43.49%     | ok               |
| ARB-USD    |       79 | -17.39%  | -79.21%            | -47.90% |     0.11 | 41.95%     | ok               |
| ARKK       |       84 | -32.22%  | 91.44%             | -33.18% |    -0.48 | 43.59%     | ok               |
| ATOM-USD   |       82 | -56.94%  | -81.32%            | -58.85% |    -0.78 | 46.74%     | ok               |
| AVAX-USD   |       70 | -51.65%  | -78.61%            | -51.03% |    -0.67 | 38.89%     | ok               |
| AVGO       |       68 | -13.68%  | 192.05%            | -46.33% |    -0    | 38.77%     | ok               |
| BA         |       57 | 30.96%   | -1.45%             | -24.47% |     0.57 | 53.58%     | ok               |
| BAC        |       84 | 0.49%    | 26.51%             | -18.32% |     0.09 | 50.08%     | ok               |
| BCH-USD    |       82 | -31.48%  | -69.22%            | -53.87% |    -0.19 | 45.02%     | ok               |
| BITO       |       76 | 18.90%   | -64.47%            | -31.98% |     0.38 | 42.60%     | ok               |
| BLK        |       81 | -14.26%  | 35.61%             | -26.90% |    -0.33 | 44.93%     | ok               |
| BND        |       76 | -8.75%   | -4.12%             | -11.70% |    -1.38 | 36.27%     | ok               |
| BONK-USD   |       70 | -22.89%  | -94.24%            | -41.53% |    -0.03 | 43.49%     | ok               |
| BTC-USD    |       77 | 5.65%    | -59.31%            | -23.58% |     0.24 | 53.45%     | ok               |
| C          |       79 | -32.67%  | 99.04%             | -33.23% |    -0.69 | 47.42%     | ok               |
| CAT        |       66 | 51.76%   | 79.25%             | -18.46% |     0.76 | 50.42%     | ok               |
| CL         |       58 | 7.60%    | -6.47%             | -14.32% |     0.29 | 39.27%     | ok               |
| CMCSA      |       88 | -39.07%  | -23.78%            | -45.88% |    -0.94 | 47.09%     | ok               |
| COMP-USD   |       97 | -18.81%  | -80.41%            | -52.17% |     0.04 | 47.32%     | ok               |
| COP        |       68 | -13.93%  | 30.52%             | -38.04% |    -0.16 | 44.26%     | ok               |
| COST       |       58 | 1.63%    | 30.42%             | -31.32% |     0.12 | 42.60%     | ok               |
| CRM        |       65 | -0.13%   | -34.89%            | -34.87% |     0.14 | 49.92%     | ok               |
| CRV-USD    |       66 | 61.73%   | -87.12%            | -39.04% |     0.72 | 35.82%     | ok               |
| CSCO       |       66 | 12.37%   | 199.09%            | -32.54% |     0.32 | 53.58%     | ok               |
| CVX        |       77 | -16.45%  | 51.06%             | -26.75% |    -0.36 | 44.93%     | ok               |
| DASH-USD   |       61 | -15.02%  | 32.65%             | -64.43% |     0.29 | 29.89%     | ok               |
| DBC        |       68 | -8.70%   | 27.06%             | -23.76% |    -0.22 | 36.27%     | ok               |
| DE         |       76 | -11.62%  | 83.86%             | -24.72% |    -0.15 | 42.76%     | ok               |
| DIA        |       72 | -12.33%  | 29.92%             | -16.71% |    -0.66 | 40.77%     | ok               |
| DIS        |       62 | 5.19%    | 57.63%             | -27.81% |     0.21 | 48.75%     | ok               |
| DOGE-USD   |       73 | -48.36%  | -80.59%            | -58.68% |    -0.54 | 45.40%     | ok               |
| DOT-USD    |       82 | -53.62%  | -87.52%            | -62.05% |    -0.53 | 42.15%     | ok               |
| DXY-INDEX  |       40 | 2.43%    | 0.02%              | -5.09%  |     0.4  | 36.36%     | ok               |
| EEM        |       68 | -2.87%   | 38.70%             | -23.46% |     0    | 41.43%     | ok               |
| EFA        |       66 | -12.08%  | 31.78%             | -14.87% |    -0.5  | 38.27%     | ok               |
| EOG        |       74 | -29.39%  | 22.19%             | -43.04% |    -0.62 | 40.93%     | ok               |
| ETC-USD    |       58 | -15.74%  | -79.98%            | -40.14% |    -0.07 | 35.82%     | ok               |
| ETH-USD    |       65 | 47.43%   | -59.39%            | -30.11% |     0.67 | 46.36%     | ok               |
| EWJ        |       68 | -22.61%  | 39.72%             | -22.49% |    -0.76 | 36.44%     | ok               |
| FCX        |       72 | -28.70%  | 28.47%             | -47.42% |    -0.26 | 47.59%     | ok               |
| FET-USD    |       81 | -40.60%  | -90.22%            | -66.52% |    -0.17 | 46.36%     | ok               |
| FIL-USD    |       61 | -3.02%   | -84.04%            | -59.76% |     0.19 | 38.70%     | ok               |
| FXI        |       50 | -2.30%   | 25.39%             | -23.91% |     0.03 | 34.11%     | ok               |
| GDX        |       64 | -0.19%   | 116.80%            | -34.29% |     0.14 | 43.09%     | ok               |
| GDXJ       |       68 | -24.08%  | 120.09%            | -37.37% |    -0.21 | 43.09%     | ok               |
| GE         |       87 | -18.72%  | 118.63%            | -33.43% |    -0.25 | 49.75%     | ok               |
| GLD        |       50 | 10.52%   | 47.01%             | -19.12% |     0.33 | 45.26%     | ok               |
| GOOGL      |       55 | 67.78%   | 79.66%             | -15.14% |     1.05 | 48.09%     | ok               |
| GRT-USD    |       75 | 90.26%   | -87.94%            | -31.54% |     0.89 | 44.44%     | ok               |
| GS         |       68 | 17.55%   | 72.01%             | -13.05% |     0.45 | 47.42%     | ok               |
| HBAR-USD   |       46 | -42.29%  | -56.38%            | -56.47% |    -0.62 | 38.82%     | ok               |
| HD         |       65 | 10.96%   | -3.52%             | -17.15% |     0.34 | 44.59%     | ok               |
| HON        |       84 | -28.58%  | 20.72%             | -33.49% |    -0.74 | 50.92%     | ok               |
| HYG        |       89 | -8.50%   | -1.78%             | -11.58% |    -0.99 | 37.77%     | ok               |
| IBIT       |       46 | 103.88%  | -28.68%            | -18.95% |     1.17 | 38.17%     | ok               |
| IBM        |       75 | -20.79%  | 52.31%             | -51.45% |    -0.19 | 50.42%     | ok               |
| ICP-USD    |       66 | 15.17%   | -75.43%            | -46.03% |     0.39 | 39.27%     | ok               |
| IEF        |       80 | -9.64%   | -6.27%             | -12.55% |    -1.28 | 35.27%     | ok               |
| IEMG       |       63 | -0.42%   | 34.51%             | -24.91% |     0.06 | 41.43%     | ok               |
| INJ-USD    |       56 | -18.07%  | -67.17%            | -62.05% |     0.06 | 38.31%     | ok               |
| INTC       |       72 | 2.46%    | 202.79%            | -59.51% |     0.27 | 48.59%     | ok               |
| INTU       |       73 | -11.06%  | -54.41%            | -34.32% |    -0.04 | 46.42%     | ok               |
| ITA        |       70 | 2.72%    | 64.91%             | -22.75% |     0.15 | 45.26%     | ok               |
| IWM        |       58 | 14.43%   | 31.98%             | -8.62%  |     0.59 | 32.95%     | ok               |
| JNJ        |       70 | 6.24%    | 63.50%             | -16.28% |     0.28 | 46.09%     | ok               |
| JPM        |       81 | -25.82%  | 55.28%             | -32.10% |    -0.75 | 45.26%     | ok               |
| KO         |       56 | 19.93%   | 38.33%             | -8.64%  |     0.71 | 38.94%     | ok               |
| LDO-USD    |       70 | 60.46%   | -80.69%            | -45.55% |     0.69 | 50.38%     | ok               |
| LIN        |       70 | -4.22%   | 15.86%             | -20.61% |    -0.08 | 40.93%     | ok               |
| LINK-USD   |       76 | -4.27%   | -61.08%            | -35.59% |     0.17 | 42.72%     | ok               |
| LLY        |       80 | -35.35%  | 74.89%             | -52.47% |    -0.56 | 48.09%     | ok               |
| LRCX       |       76 | -15.08%  | 142.26%            | -52.95% |     0.05 | 44.93%     | ok               |
| LTC-USD    |       67 | 4.15%    | -65.36%            | -30.29% |     0.25 | 47.89%     | ok               |
| MCD        |       77 | 5.71%    | 7.71%              | -22.20% |     0.25 | 41.93%     | ok               |
| META       |       72 | -32.56%  | 47.69%             | -44.69% |    -0.49 | 49.08%     | ok               |
| MPC        |       66 | 21.20%   | 122.36%            | -31.13% |     0.44 | 52.91%     | ok               |
| MRK        |       66 | -19.49%  | 22.75%             | -35.95% |    -0.38 | 42.76%     | ok               |
| MS         |       71 | -2.08%   | 81.08%             | -27.79% |     0.04 | 47.25%     | ok               |
| MSFT       |       85 | -28.88%  | 15.91%             | -35.36% |    -0.62 | 49.92%     | ok               |
| MU         |       55 | 59.31%   | 720.68%            | -62.48% |     0.64 | 50.58%     | ok               |
| NEAR-USD   |       73 | 84.03%   | -22.14%            | -46.40% |     0.79 | 42.91%     | ok               |
| NEM        |       76 | -40.56%  | 129.25%            | -41.31% |    -0.56 | 46.92%     | ok               |
| NFLX       |       88 | -5.53%   | 3.08%              | -27.17% |    -0.01 | 50.42%     | ok               |
| NKE        |       93 | -53.47%  | -53.98%            | -54.46% |    -1.02 | 45.59%     | ok               |
| NOW        |       75 | 0.47%    | -48.31%            | -42.66% |     0.21 | 50.75%     | ok               |
| NVDA       |       79 | -22.77%  | 14.05%             | -47.95% |    -0.06 | 55.61%     | ok               |
| OP-USD     |       66 | -1.25%   | -91.69%            | -53.52% |     0.21 | 36.02%     | ok               |
| ORCL       |       62 | 58.12%   | -8.45%             | -34.77% |     0.65 | 50.25%     | ok               |
| OXY        |       69 | 4.60%    | -4.94%             | -28.48% |     0.2  | 46.09%     | ok               |
| PEP        |       77 | 0.25%    | -17.43%            | -21.35% |     0.08 | 43.76%     | ok               |
| PEPE-USD   |       75 | -49.86%  | -70.10%            | -70.46% |    -0.31 | 47.13%     | ok               |
| PFE        |       81 | -42.91%  | -7.56%             | -48.86% |    -1.41 | 35.77%     | ok               |
| PG         |       59 | -13.00%  | 3.11%              | -23.92% |    -0.41 | 38.77%     | ok               |
| PM         |       79 | -17.88%  | 60.42%             | -38.30% |    -0.35 | 44.93%     | ok               |
| POL-USD    |       81 | 42.23%   | -77.06%            | -45.53% |     0.6  | 50.38%     | ok               |
| QCOM       |       75 | -33.15%  | 4.46%              | -46.47% |    -0.33 | 39.27%     | ok               |
| QQQ        |       70 | -0.13%   | 55.19%             | -15.84% |     0.08 | 41.93%     | ok               |
| RENDER-USD |       94 | -48.11%  | -77.02%            | -56.98% |    -0.36 | 46.17%     | ok               |
| RTX        |       73 | 8.35%    | 83.06%             | -16.99% |     0.28 | 50.42%     | ok               |
| SBUX       |       66 | -2.81%   | 43.21%             | -29.22% |     0.04 | 40.10%     | ok               |
| SCHW       |       80 | -17.26%  | 52.56%             | -28.37% |    -0.38 | 45.76%     | ok               |
| SHIB-USD   |       73 | -26.89%  | -78.19%            | -42.92% |    -0.2  | 50.77%     | ok               |
| SHY        |       54 | -2.53%   | -1.68%             | -3.30%  |    -0.89 | 37.10%     | ok               |
| SKY-USD    |       87 | -48.83%  | -54.62%            | -61.14% |    -0.6  | 45.59%     | ok               |
| SLB        |       74 | -43.59%  | 11.20%             | -55.82% |    -0.85 | 49.92%     | ok               |
| SLV        |       68 | 40.34%   | 52.40%             | -36.45% |     0.59 | 44.76%     | ok               |
| SMH        |       50 | 44.27%   | 109.97%            | -32.27% |     0.66 | 42.93%     | ok               |
| SNX-USD    |       58 | -3.83%   | -82.90%            | -50.74% |     0.16 | 34.29%     | ok               |
| SOL-USD    |       70 | -1.65%   | -68.15%            | -44.99% |     0.22 | 58.81%     | ok               |
| SOXX       |       63 | 36.77%   | 110.70%            | -35.73% |     0.57 | 40.77%     | ok               |
| SPY        |       65 | -5.29%   | 41.96%             | -16.47% |    -0.12 | 45.92%     | ok               |
| SUSHI-USD  |       91 | -67.39%  | -86.05%            | -74.98% |    -0.93 | 45.21%     | ok               |
| T          |       66 | 51.01%   | 26.81%             | -17.01% |     0.93 | 55.07%     | ok               |
| TGT        |       60 | -7.79%   | 21.35%             | -29.92% |    -0.07 | 39.77%     | ok               |
| TIA-USD    |       79 | -40.79%  | -88.06%            | -69.15% |    -0.17 | 41.95%     | ok               |
| TLT        |       78 | -21.39%  | -17.16%            | -25.32% |    -1.4  | 38.10%     | ok               |
| TMO        |       65 | 36.71%   | 24.22%             | -18.85% |     0.73 | 52.75%     | ok               |
| TMUS       |       70 | -6.74%   | -9.96%             | -33.05% |    -0.05 | 44.93%     | ok               |
| TRX-USD    |       58 | 13.32%   | -10.71%            | -22.90% |     0.45 | 50.00%     | ok               |
| TSLA       |       71 | -23.89%  | 100.38%            | -49.86% |    -0.15 | 37.44%     | ok               |
| TXN        |       81 | -23.33%  | 58.64%             | -45.45% |    -0.22 | 47.09%     | ok               |
| UNH        |       72 | 25.12%   | -37.49%            | -25.54% |     0.47 | 46.26%     | ok               |
| UNI-USD    |       84 | -19.82%  | -57.87%            | -58.26% |     0.09 | 50.38%     | ok               |
| UPS        |       72 | -27.06%  | -6.05%             | -34.61% |    -0.49 | 43.43%     | ok               |
| USO        |       67 | -6.81%   | 78.24%             | -39.57% |     0.04 | 31.95%     | ok               |
| VEA        |       64 | -3.52%   | 37.76%             | -16.17% |    -0.1  | 40.27%     | ok               |
| VIXY       |      106 | -88.48%  | -74.94%            | -88.84% |    -1.87 | 30.95%     | ok               |
| VNQ        |       70 | -18.04%  | 8.52%              | -24.84% |    -0.77 | 37.44%     | ok               |
| VTI        |       73 | -18.10%  | 41.81%             | -22.32% |    -0.64 | 45.59%     | ok               |
| VWO        |       76 | -14.23%  | 22.84%             | -25.04% |    -0.44 | 40.27%     | ok               |
| VZ         |       84 | -19.00%  | 27.73%             | -31.67% |    -0.55 | 43.26%     | ok               |
| WFC        |       90 | -25.44%  | 51.71%             | -33.61% |    -0.48 | 48.42%     | ok               |
| WIF-USD    |       68 | -19.99%  | -89.12%            | -46.77% |     0.08 | 45.02%     | ok               |
| WMT        |       67 | 7.73%    | 86.24%             | -25.96% |     0.28 | 47.59%     | ok               |
| XBI        |       58 | -7.63%   | 67.52%             | -18.56% |    -0.12 | 35.44%     | ok               |
| XLB        |       67 | -16.72%  | 14.53%             | -22.10% |    -0.55 | 35.77%     | ok               |
| XLC        |       59 | 0.67%    | 40.05%             | -13.63% |     0.09 | 46.76%     | ok               |
| XLE        |       76 | -5.83%   | 44.53%             | -34.77% |    -0.06 | 48.92%     | ok               |
| XLF        |       80 | -15.29%  | 34.71%             | -23.61% |    -0.54 | 47.59%     | ok               |
| XLI        |       86 | -11.55%  | 39.25%             | -23.06% |    -0.44 | 40.77%     | ok               |
| XLK        |       48 | 27.68%   | 68.54%             | -19.09% |     0.6  | 43.43%     | ok               |
| XLM-USD    |       75 | -37.62%  | -75.24%            | -54.58% |    -0.36 | 49.04%     | ok               |
| XLP        |       61 | 17.77%   | 13.94%             | -8.04%  |     0.84 | 40.60%     | ok               |
| XLU        |       73 | -6.85%   | 18.97%             | -20.40% |    -0.27 | 39.77%     | ok               |
| XLV        |       76 | -21.59%  | 24.45%             | -24.31% |    -0.99 | 37.10%     | ok               |
| XLY        |       84 | -12.55%  | 39.28%             | -23.49% |    -0.33 | 45.76%     | ok               |
| XOM        |       59 | 8.62%    | 40.77%             | -20.29% |     0.29 | 37.44%     | ok               |
| XRP-USD    |       68 | -10.27%  | -76.67%            | -32.02% |     0.04 | 35.25%     | ok               |
| YFI-USD    |       74 | -47.50%  | -75.08%            | -55.52% |    -0.66 | 41.95%     | ok               |
| ZEC-USD    |       56 | 69.17%   | 2137.35%           | -60.82% |     0.68 | 33.72%     | ok               |

## AAPL Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -1.85%   | 63.66%             | -21.71% |     0.07 |       76 | 50.08%     | ok               |
|          15 | -8.56%   | 63.66%             | -23.82% |    -0.06 |       87 | 57.24%     | ok               |
|          30 | -8.75%   | 63.66%             | -20.65% |    -0.09 |       65 | 44.93%     | ok               |
|          35 | -10.06%  | 63.66%             | -22.04% |    -0.12 |       65 | 43.59%     | ok               |
|          25 | -11.61%  | 63.66%             | -22.37% |    -0.15 |       75 | 47.25%     | ok               |

## AAVE-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -7.95%   | -70.03%            | -43.61% |     0.14 |       49 | 34.29%     | ok               |
|          50 | -8.21%   | -70.03%            | -42.98% |     0.08 |       44 | 21.26%     | ok               |
|          35 | -18.30%  | -70.03%            | -48.79% |     0.02 |       59 | 38.31%     | ok               |
|          15 | -29.37%  | -70.03%            | -55.30% |    -0.02 |       78 | 56.13%     | ok               |
|          45 | -19.15%  | -70.03%            | -46.87% |    -0.03 |       54 | 28.93%     | ok               |

## ABBV Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -8.41%   | 57.35%             | -28.51% |    -0.14 |       50 | 36.11%     | ok               |
|          20 | -13.74%  | 57.35%             | -28.73% |    -0.23 |       58 | 50.58%     | ok               |
|          25 | -13.84%  | 57.35%             | -30.04% |    -0.24 |       61 | 49.08%     | ok               |
|          30 | -17.41%  | 57.35%             | -30.52% |    -0.34 |       64 | 47.42%     | ok               |
|          40 | -16.55%  | 57.35%             | -27.36% |    -0.35 |       66 | 40.77%     | ok               |

## ADA-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -8.60%   | -85.05%            | -47.27% |     0.2  |       67 | 63.79%     | ok               |
|          35 | -14.15%  | -85.05%            | -44.07% |     0.04 |       68 | 40.61%     | ok               |
|          50 | -10.90%  | -85.05%            | -32.15% |    -0.01 |       46 | 21.07%     | ok               |
|          20 | -30.88%  | -85.05%            | -53.45% |    -0.08 |       87 | 57.09%     | ok               |
|          40 | -21.13%  | -85.05%            | -40.39% |    -0.09 |       64 | 35.06%     | ok               |

## ADBE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 19.53%   | -60.09%            | -29.07% |     0.41 |       55 | 57.24%     | ok               |
|          20 | 4.07%    | -60.09%            | -31.52% |     0.2  |       61 | 60.40%     | ok               |
|          30 | 2.55%    | -60.09%            | -31.20% |     0.18 |       72 | 52.75%     | ok               |
|          15 | 1.34%    | -60.09%            | -34.98% |     0.17 |       64 | 62.90%     | ok               |
|          35 | -5.28%   | -60.09%            | -34.68% |     0.04 |       73 | 44.93%     | ok               |

## AGG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -7.23%   | -4.14%             | -10.31% |    -1.12 |       68 | 35.44%     | ok               |
|          45 | -6.81%   | -4.14%             | -9.25%  |    -1.29 |       60 | 25.29%     | ok               |
|          35 | -8.49%   | -4.14%             | -11.21% |    -1.39 |       66 | 32.45%     | ok               |
|          25 | -9.35%   | -4.14%             | -12.35% |    -1.41 |       78 | 38.77%     | ok               |
|          20 | -10.04%  | -4.14%             | -12.41% |    -1.47 |       78 | 40.60%     | ok               |

## ALGO-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -14.59%  | -59.74%            | -38.72% |     0.09 |       84 | 45.98%     | ok               |
|          30 | -22.94%  | -59.74%            | -42.04% |    -0.03 |       82 | 41.19%     | ok               |
|          15 | -33.61%  | -59.74%            | -50.46% |    -0.13 |       84 | 52.30%     | ok               |
|          20 | -34.13%  | -59.74%            | -43.66% |    -0.15 |       83 | 48.85%     | ok               |
|          35 | -44.30%  | -59.74%            | -57.29% |    -0.42 |       72 | 35.82%     | ok               |

## AMAT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -32.44%  | 66.96%             | -49.30% |    -0.18 |       70 | 58.24%     | ok               |
|          30 | -31.09%  | 66.96%             | -47.58% |    -0.18 |       71 | 49.75%     | ok               |
|          35 | -33.40%  | 66.96%             | -45.20% |    -0.23 |       73 | 47.25%     | ok               |
|          20 | -39.37%  | 66.96%             | -50.43% |    -0.3  |       74 | 54.74%     | ok               |
|          50 | -36.94%  | 66.96%             | -41.02% |    -0.34 |       50 | 34.44%     | ok               |

## AMD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 41.82%   | 270.68%            | -37.12% |     0.57 |       52 | 29.45%     | ok               |
|          40 | 15.61%   | 270.68%            | -38.64% |     0.36 |       58 | 34.94%     | ok               |
|          45 | 11.06%   | 270.68%            | -38.94% |     0.31 |       62 | 32.78%     | ok               |
|          35 | 6.02%    | 270.68%            | -38.64% |     0.27 |       66 | 36.44%     | ok               |
|          30 | -9.31%   | 270.68%            | -43.09% |     0.12 |       67 | 39.27%     | ok               |

## AMGN Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -2.49%   | 52.51%             | -26.89% |     0.05 |       70 | 56.57%     | ok               |
|          15 | -9.57%   | 52.51%             | -28.21% |    -0.09 |       65 | 61.23%     | ok               |
|          25 | -12.74%  | 52.51%             | -33.47% |    -0.19 |       65 | 53.58%     | ok               |
|          35 | -14.67%  | 52.51%             | -31.29% |    -0.24 |       71 | 47.42%     | ok               |
|          30 | -15.75%  | 52.51%             | -34.19% |    -0.27 |       73 | 51.25%     | ok               |

## AMZN Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -29.06%  | 68.33%             | -29.85% |    -0.92 |       52 | 27.45%     | ok               |
|          50 | -31.57%  | 68.33%             | -33.63% |    -1.16 |       48 | 20.97%     | ok               |
|          45 | -34.70%  | 68.33%             | -36.67% |    -1.23 |       50 | 24.13%     | ok               |
|          35 | -52.49%  | 68.33%             | -51.57% |    -1.59 |       71 | 31.61%     | ok               |
|          30 | -56.78%  | 68.33%             | -55.95% |    -1.69 |       82 | 37.10%     | ok               |

## APT-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 105.90%  | -93.26%            | -20.45% |     1.28 |       40 | 19.92%     | ok               |
|          45 | 39.37%   | -93.26%            | -45.93% |     0.61 |       58 | 26.25%     | ok               |
|          35 | 42.93%   | -93.26%            | -47.74% |     0.61 |       68 | 38.70%     | ok               |
|          20 | 40.80%   | -93.26%            | -56.22% |     0.58 |       84 | 56.51%     | ok               |
|          30 | 24.18%   | -93.26%            | -56.14% |     0.47 |       70 | 43.49%     | ok               |

## ARB-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 50.25%   | -79.21%            | -35.02% |     0.63 |       56 | 25.10%     | ok               |
|          50 | 43.79%   | -79.21%            | -35.02% |     0.59 |       42 | 18.20%     | ok               |
|          40 | 31.24%   | -79.21%            | -39.80% |     0.5  |       57 | 32.57%     | ok               |
|          35 | 17.08%   | -79.21%            | -45.41% |     0.4  |       73 | 36.78%     | ok               |
|          15 | 0.02%    | -79.21%            | -61.26% |     0.3  |       95 | 57.66%     | ok               |

## ARKK Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -19.11%  | 91.44%             | -37.76% |    -0.15 |       89 | 54.91%     | ok               |
|          20 | -24.49%  | 91.44%             | -35.46% |    -0.26 |       84 | 49.92%     | ok               |
|          30 | -32.22%  | 91.44%             | -33.18% |    -0.48 |       84 | 43.59%     | ok               |
|          25 | -39.49%  | 91.44%             | -39.72% |    -0.64 |       94 | 45.92%     | ok               |
|          35 | -36.97%  | 91.44%             | -37.69% |    -0.65 |       94 | 39.60%     | ok               |

## ATOM-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -10.90%  | -81.32%            | -43.27% |     0.13 |       76 | 68.58%     | ok               |
|          20 | -34.09%  | -81.32%            | -50.80% |    -0.2  |       92 | 59.00%     | ok               |
|          25 | -46.74%  | -81.32%            | -50.43% |    -0.48 |       86 | 53.26%     | ok               |
|          30 | -56.94%  | -81.32%            | -58.85% |    -0.78 |       82 | 46.74%     | ok               |
|          35 | -55.81%  | -81.32%            | -59.03% |    -0.86 |       70 | 41.00%     | ok               |

## AVAX-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 35.13%   | -78.61%            | -22.06% |     0.66 |       32 | 15.90%     | ok               |
|          40 | -5.29%   | -78.61%            | -26.35% |     0.08 |       42 | 26.25%     | ok               |
|          45 | -7.15%   | -78.61%            | -28.62% |     0.03 |       36 | 22.22%     | ok               |
|          15 | -20.81%  | -78.61%            | -43.91% |    -0.01 |       75 | 53.26%     | ok               |
|          35 | -19.68%  | -78.61%            | -33.05% |    -0.11 |       54 | 32.57%     | ok               |

## AVGO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -13.68%  | 192.05%            | -46.33% |    -0    |       68 | 38.77%     | ok               |
|          15 | -16.19%  | 192.05%            | -46.82% |    -0.01 |       77 | 49.25%     | ok               |
|          25 | -14.68%  | 192.05%            | -46.93% |    -0.01 |       72 | 41.60%     | ok               |
|          20 | -17.54%  | 192.05%            | -47.42% |    -0.04 |       77 | 45.09%     | ok               |
|          50 | -19.84%  | 192.05%            | -45.76% |    -0.13 |       58 | 26.96%     | ok               |

## BA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 52.91%   | -1.45%             | -18.09% |     0.86 |       60 | 49.92%     | ok               |
|          25 | 48.56%   | -1.45%             | -26.02% |     0.77 |       59 | 56.74%     | ok               |
|          50 | 32.61%   | -1.45%             | -13.34% |     0.75 |       48 | 35.94%     | ok               |
|          20 | 39.49%   | -1.45%             | -26.02% |     0.66 |       61 | 59.73%     | ok               |
|          40 | 32.70%   | -1.45%             | -23.87% |     0.64 |       50 | 44.93%     | ok               |

## BAC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 8.19%    | 26.51%             | -19.20% |     0.3  |       72 | 45.26%     | ok               |
|          20 | 8.23%    | 26.51%             | -16.35% |     0.28 |       88 | 56.57%     | ok               |
|          45 | 5.51%    | 26.51%             | -13.44% |     0.24 |       54 | 34.61%     | ok               |
|          50 | 4.54%    | 26.51%             | -10.04% |     0.21 |       52 | 31.61%     | ok               |
|          40 | 2.44%    | 26.51%             | -14.80% |     0.14 |       66 | 38.44%     | ok               |

## BCH-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -5.96%   | -69.22%            | -45.51% |     0.17 |       84 | 54.60%     | ok               |
|          20 | -19.78%  | -69.22%            | -45.62% |     0.01 |       76 | 50.77%     | ok               |
|          25 | -27.83%  | -69.22%            | -51.09% |    -0.12 |       78 | 46.93%     | ok               |
|          35 | -28.03%  | -69.22%            | -57.74% |    -0.15 |       74 | 41.19%     | ok               |
|          30 | -31.48%  | -69.22%            | -53.87% |    -0.19 |       82 | 45.02%     | ok               |

## BITO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 20.19%   | -64.47%            | -26.27% |     0.41 |       56 | 29.12%     | ok               |
|          30 | 18.90%   | -64.47%            | -31.98% |     0.38 |       76 | 42.60%     | ok               |
|          35 | 9.71%    | -64.47%            | -35.22% |     0.28 |       70 | 38.77%     | ok               |
|          20 | 8.36%    | -64.47%            | -33.05% |     0.27 |       82 | 47.09%     | ok               |
|          40 | 4.74%    | -64.47%            | -35.03% |     0.22 |       66 | 34.11%     | ok               |

## BLK Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | -6.74%   | 35.61%             | -20.79% |    -0.12 |       88 | 40.10%     | ok               |
|          20 | -11.70%  | 35.61%             | -22.79% |    -0.22 |       84 | 50.08%     | ok               |
|          25 | -11.98%  | 35.61%             | -24.62% |    -0.25 |       77 | 47.59%     | ok               |
|          30 | -14.26%  | 35.61%             | -26.90% |    -0.33 |       81 | 44.93%     | ok               |
|          40 | -14.71%  | 35.61%             | -23.13% |    -0.4  |       82 | 35.27%     | ok               |

## BND Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -8.83%   | -4.12%             | -11.60% |    -1.3  |       74 | 42.26%     | ok               |
|          25 | -8.96%   | -4.12%             | -12.06% |    -1.37 |       78 | 39.60%     | ok               |
|          40 | -7.99%   | -4.12%             | -11.41% |    -1.38 |       66 | 30.95%     | ok               |
|          30 | -8.75%   | -4.12%             | -11.70% |    -1.38 |       76 | 36.27%     | ok               |
|          15 | -9.91%   | -4.12%             | -12.65% |    -1.44 |       76 | 44.26%     | ok               |

## BONK-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 53.05%   | -94.24%            | -27.05% |     0.78 |       40 | 17.43%     | ok               |
|          15 | -11.12%  | -94.24%            | -52.11% |     0.21 |       66 | 59.58%     | ok               |
|          40 | -6.24%   | -94.24%            | -40.46% |     0.13 |       54 | 32.95%     | ok               |
|          45 | -5.24%   | -94.24%            | -37.31% |     0.11 |       60 | 23.56%     | ok               |
|          35 | -16.81%  | -94.24%            | -46.22% |     0.02 |       58 | 38.51%     | ok               |

## BTC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 67.89%   | -59.31%            | -21.12% |     1.06 |       60 | 42.72%     | ok               |
|          40 | 45.82%   | -59.31%            | -17.26% |     0.84 |       54 | 36.02%     | ok               |
|          45 | 23.75%   | -59.31%            | -18.66% |     0.55 |       44 | 30.27%     | ok               |
|          30 | 25.23%   | -59.31%            | -22.34% |     0.52 |       72 | 48.85%     | ok               |
|          15 | 8.42%    | -59.31%            | -29.40% |     0.28 |       89 | 67.43%     | ok               |

## C Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -13.55%  | 99.04%             | -19.01% |    -0.33 |       68 | 30.28%     | ok               |
|          45 | -21.75%  | 99.04%             | -25.93% |    -0.55 |       78 | 35.77%     | ok               |
|          40 | -24.92%  | 99.04%             | -27.73% |    -0.6  |       72 | 38.94%     | ok               |
|          25 | -30.77%  | 99.04%             | -33.88% |    -0.62 |       69 | 49.92%     | ok               |
|          30 | -32.67%  | 99.04%             | -33.23% |    -0.69 |       79 | 47.42%     | ok               |

## CAT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 60.93%   | 79.25%             | -17.59% |     0.85 |       60 | 52.91%     | ok               |
|          15 | 61.50%   | 79.25%             | -17.88% |     0.83 |       62 | 60.90%     | ok               |
|          30 | 51.76%   | 79.25%             | -18.46% |     0.76 |       66 | 50.42%     | ok               |
|          20 | 50.81%   | 79.25%             | -17.74% |     0.75 |       64 | 55.57%     | ok               |
|          35 | 44.50%   | 79.25%             | -19.47% |     0.7  |       62 | 43.76%     | ok               |

## CL Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 8.82%    | -6.47%             | -13.51% |     0.37 |       38 | 24.29%     | ok               |
|          30 | 7.60%    | -6.47%             | -14.32% |     0.29 |       58 | 39.27%     | ok               |
|          45 | 4.74%    | -6.47%             | -13.13% |     0.22 |       40 | 27.45%     | ok               |
|          35 | 3.47%    | -6.47%             | -15.39% |     0.17 |       58 | 35.61%     | ok               |
|          40 | -1.01%   | -6.47%             | -15.09% |     0.03 |       50 | 30.62%     | ok               |

## CMCSA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -36.72%  | -23.78%            | -40.79% |    -0.75 |       94 | 61.90%     | ok               |
|          50 | -26.09%  | -23.78%            | -29.65% |    -0.91 |       56 | 17.97%     | ok               |
|          30 | -39.07%  | -23.78%            | -45.88% |    -0.94 |       88 | 47.09%     | ok               |
|          35 | -37.58%  | -23.78%            | -46.34% |    -0.97 |       99 | 41.43%     | ok               |
|          40 | -35.98%  | -23.78%            | -42.78% |    -1    |       97 | 30.62%     | ok               |

## COMP-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -18.81%  | -80.41%            | -52.17% |     0.04 |       97 | 47.32%     | ok               |
|          50 | -20.12%  | -80.41%            | -41.79% |    -0.13 |       46 | 20.31%     | ok               |
|          25 | -36.08%  | -80.41%            | -62.17% |    -0.18 |      100 | 55.75%     | ok               |
|          20 | -41.01%  | -80.41%            | -62.86% |    -0.24 |      106 | 62.45%     | ok               |
|          15 | -51.51%  | -80.41%            | -69.21% |    -0.38 |      106 | 67.43%     | ok               |

## COP Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -13.93%  | 30.52%             | -38.04% |    -0.16 |       68 | 44.26%     | ok               |
|          35 | -14.57%  | 30.52%             | -40.43% |    -0.18 |       67 | 41.10%     | ok               |
|          50 | -14.23%  | 30.52%             | -37.65% |    -0.22 |       48 | 30.28%     | ok               |
|          45 | -20.44%  | 30.52%             | -42.55% |    -0.35 |       60 | 34.11%     | ok               |
|          25 | -26.11%  | 30.52%             | -43.99% |    -0.41 |       79 | 47.75%     | ok               |

## COST Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 19.85%   | 30.42%             | -24.32% |     0.59 |       60 | 48.92%     | ok               |
|          25 | 13.77%   | 30.42%             | -24.93% |     0.45 |       57 | 45.92%     | ok               |
|          15 | 5.65%    | 30.42%             | -27.30% |     0.23 |       63 | 52.41%     | ok               |
|          35 | 5.03%    | 30.42%             | -30.16% |     0.22 |       58 | 39.77%     | ok               |
|          30 | 1.63%    | 30.42%             | -31.32% |     0.12 |       58 | 42.60%     | ok               |

## CRM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 6.10%    | -34.89%            | -47.54% |     0.23 |       84 | 60.73%     | ok               |
|          25 | 1.02%    | -34.89%            | -38.49% |     0.16 |       64 | 51.91%     | ok               |
|          30 | -0.13%   | -34.89%            | -34.87% |     0.14 |       65 | 49.92%     | ok               |
|          20 | -1.46%   | -34.89%            | -45.74% |     0.13 |       66 | 54.24%     | ok               |
|          35 | -0.83%   | -34.89%            | -25.04% |     0.12 |       66 | 44.09%     | ok               |

## CRV-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 61.73%   | -87.12%            | -39.04% |     0.72 |       66 | 35.82%     | ok               |
|          35 | 49.22%   | -87.12%            | -37.68% |     0.66 |       60 | 30.65%     | ok               |
|          40 | 38.28%   | -87.12%            | -33.49% |     0.58 |       50 | 27.20%     | ok               |
|          25 | 26.62%   | -87.12%            | -48.25% |     0.47 |       69 | 40.80%     | ok               |
|          20 | 23.02%   | -87.12%            | -50.73% |     0.44 |       73 | 44.64%     | ok               |

## CSCO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 31.63%   | 199.09%            | -25.12% |     0.64 |       62 | 41.43%     | ok               |
|          45 | 25.96%   | 199.09%            | -26.10% |     0.54 |       58 | 44.09%     | ok               |
|          20 | 17.28%   | 199.09%            | -32.07% |     0.39 |       73 | 57.07%     | ok               |
|          25 | 14.84%   | 199.09%            | -33.10% |     0.36 |       65 | 54.74%     | ok               |
|          15 | 13.82%   | 199.09%            | -29.20% |     0.34 |       76 | 62.73%     | ok               |

## CVX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -10.45%  | 51.06%             | -29.71% |    -0.26 |       58 | 31.61%     | ok               |
|          45 | -12.01%  | 51.06%             | -27.82% |    -0.26 |       67 | 36.27%     | ok               |
|          40 | -12.39%  | 51.06%             | -25.79% |    -0.27 |       79 | 40.10%     | ok               |
|          35 | -15.42%  | 51.06%             | -27.83% |    -0.34 |       75 | 42.10%     | ok               |
|          30 | -16.45%  | 51.06%             | -26.75% |    -0.36 |       77 | 44.93%     | ok               |

## DASH-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 116.04%  | 32.65%             | -43.46% |     0.88 |       40 | 16.28%     | ok               |
|          40 | 72.80%   | 32.65%             | -42.64% |     0.69 |       52 | 24.90%     | ok               |
|          45 | 51.47%   | 32.65%             | -46.93% |     0.6  |       46 | 19.35%     | ok               |
|          25 | -5.92%   | 32.65%             | -64.14% |     0.36 |       69 | 32.57%     | ok               |
|          30 | -15.02%  | 32.65%             | -64.43% |     0.29 |       61 | 29.89%     | ok               |

## DBC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -1.68%   | 27.06%             | -24.63% |     0.02 |       83 | 43.93%     | ok               |
|          25 | -6.49%   | 27.06%             | -23.98% |    -0.14 |       70 | 38.60%     | ok               |
|          20 | -6.66%   | 27.06%             | -24.30% |    -0.15 |       75 | 40.93%     | ok               |
|          30 | -8.70%   | 27.06%             | -23.76% |    -0.22 |       68 | 36.27%     | ok               |
|          50 | -7.56%   | 27.06%             | -18.84% |    -0.23 |       50 | 25.96%     | ok               |

## DE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -9.56%   | 83.86%             | -24.09% |    -0.1  |       74 | 45.59%     | ok               |
|          45 | -8.73%   | 83.86%             | -20.35% |    -0.12 |       60 | 33.94%     | ok               |
|          30 | -11.62%  | 83.86%             | -24.72% |    -0.15 |       76 | 42.76%     | ok               |
|          20 | -13.32%  | 83.86%             | -27.75% |    -0.18 |       70 | 48.75%     | ok               |
|          50 | -11.29%  | 83.86%             | -20.69% |    -0.22 |       64 | 30.12%     | ok               |

## DIA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -10.84%  | 29.92%             | -14.10% |    -0.56 |       68 | 42.26%     | ok               |
|          35 | -11.21%  | 29.92%             | -17.94% |    -0.61 |       70 | 37.77%     | ok               |
|          30 | -12.33%  | 29.92%             | -16.71% |    -0.66 |       72 | 40.77%     | ok               |
|          40 | -14.42%  | 29.92%             | -19.39% |    -0.85 |       74 | 34.44%     | ok               |
|          20 | -16.53%  | 29.92%             | -16.73% |    -0.85 |       74 | 45.76%     | ok               |

## DIS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 54.66%   | 57.63%             | -10.17% |     1.41 |       52 | 32.45%     | ok               |
|          40 | 27.64%   | 57.63%             | -18.75% |     0.66 |       63 | 39.93%     | ok               |
|          45 | 21.80%   | 57.63%             | -16.54% |     0.58 |       53 | 35.77%     | ok               |
|          35 | 12.11%   | 57.63%             | -25.30% |     0.35 |       71 | 45.76%     | ok               |
|          15 | 7.77%    | 57.63%             | -32.73% |     0.25 |       79 | 58.07%     | ok               |

## DOGE-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -28.09%  | -80.59%            | -51.84% |    -0.07 |       79 | 62.07%     | ok               |
|          20 | -34.65%  | -80.59%            | -51.93% |    -0.2  |       80 | 56.32%     | ok               |
|          50 | -24.21%  | -80.59%            | -40.42% |    -0.23 |       56 | 17.43%     | ok               |
|          25 | -48.65%  | -80.59%            | -52.46% |    -0.5  |       75 | 52.11%     | ok               |
|          30 | -48.36%  | -80.59%            | -58.68% |    -0.54 |       73 | 45.40%     | ok               |

## DOT-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -53.72%  | -87.52%            | -71.73% |    -0.35 |       74 | 56.90%     | ok               |
|          30 | -53.62%  | -87.52%            | -62.05% |    -0.53 |       82 | 42.15%     | ok               |
|          20 | -59.07%  | -87.52%            | -64.73% |    -0.57 |       85 | 51.92%     | ok               |
|          50 | -41.38%  | -87.52%            | -51.97% |    -0.61 |       54 | 19.73%     | ok               |
|          40 | -46.12%  | -87.52%            | -53.38% |    -0.61 |       58 | 29.69%     | ok               |

## DXY-INDEX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 2.43%    | 0.02%              | -5.09%  |     0.4  |       40 | 36.36%     | ok               |
|          40 | 0.35%    | 0.02%              | -6.56%  |     0.07 |       66 | 52.16%     | ok               |
|          45 | -0.04%   | 0.02%              | -6.69%  |     0.01 |       64 | 43.07%     | ok               |
|          15 | -1.20%   | 0.02%              | -11.14% |    -0.09 |       84 | 75.97%     | ok               |
|          30 | -1.93%   | 0.02%              | -9.30%  |    -0.21 |       74 | 62.34%     | ok               |

## EEM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 3.93%    | 38.70%             | -25.36% |     0.18 |       64 | 44.76%     | ok               |
|          15 | 0.19%    | 38.70%             | -26.18% |     0.09 |       68 | 48.42%     | ok               |
|          25 | -1.15%   | 38.70%             | -24.81% |     0.05 |       66 | 43.09%     | ok               |
|          30 | -2.87%   | 38.70%             | -23.46% |     0    |       68 | 41.43%     | ok               |
|          35 | -8.04%   | 38.70%             | -23.84% |    -0.15 |       70 | 38.94%     | ok               |

## EFA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -4.08%   | 31.78%             | -10.10% |    -0.1  |       59 | 49.08%     | ok               |
|          20 | -10.80%  | 31.78%             | -13.28% |    -0.4  |       69 | 46.26%     | ok               |
|          25 | -11.89%  | 31.78%             | -12.93% |    -0.48 |       68 | 42.26%     | ok               |
|          30 | -12.08%  | 31.78%             | -14.87% |    -0.5  |       66 | 38.27%     | ok               |
|          40 | -11.98%  | 31.78%             | -13.74% |    -0.54 |       56 | 33.78%     | ok               |

## EOG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | -12.10%  | 22.19%             | -34.41% |    -0.21 |       44 | 29.28%     | ok               |
|          40 | -16.35%  | 22.19%             | -36.18% |    -0.31 |       58 | 32.78%     | ok               |
|          35 | -20.89%  | 22.19%             | -38.79% |    -0.42 |       67 | 36.77%     | ok               |
|          50 | -19.28%  | 22.19%             | -35.63% |    -0.43 |       46 | 26.96%     | ok               |
|          30 | -29.39%  | 22.19%             | -43.04% |    -0.62 |       74 | 40.93%     | ok               |

## ETC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | -10.90%  | -79.98%            | -38.54% |    -0.01 |       50 | 32.38%     | ok               |
|          30 | -15.74%  | -79.98%            | -40.14% |    -0.07 |       58 | 35.82%     | ok               |
|          40 | -21.78%  | -79.98%            | -32.84% |    -0.26 |       52 | 26.05%     | ok               |
|          50 | -20.58%  | -79.98%            | -30.03% |    -0.31 |       32 | 16.86%     | ok               |
|          45 | -24.76%  | -79.98%            | -28.67% |    -0.36 |       38 | 20.50%     | ok               |

## ETH-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 47.43%   | -59.39%            | -30.11% |     0.67 |       65 | 46.36%     | ok               |
|          30 | 22.53%   | -59.39%            | -32.89% |     0.44 |       67 | 54.60%     | ok               |
|          40 | 17.95%   | -59.39%            | -33.11% |     0.4  |       64 | 38.12%     | ok               |
|          25 | 7.05%    | -59.39%            | -40.90% |     0.29 |       67 | 59.39%     | ok               |
|          50 | 6.90%    | -59.39%            | -31.32% |     0.26 |       66 | 27.39%     | ok               |

## EWJ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -18.50%  | 39.72%             | -24.16% |    -0.54 |       60 | 39.93%     | ok               |
|          15 | -22.94%  | 39.72%             | -25.52% |    -0.66 |       72 | 43.26%     | ok               |
|          25 | -22.13%  | 39.72%             | -22.84% |    -0.69 |       64 | 38.44%     | ok               |
|          30 | -22.61%  | 39.72%             | -22.49% |    -0.76 |       68 | 36.44%     | ok               |
|          35 | -26.46%  | 39.72%             | -25.03% |    -0.94 |       70 | 34.28%     | ok               |

## FCX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 9.88%    | 28.47%             | -29.27% |     0.28 |       54 | 34.94%     | ok               |
|          50 | 6.03%    | 28.47%             | -26.57% |     0.23 |       56 | 31.61%     | ok               |
|          40 | -5.73%   | 28.47%             | -38.61% |     0.07 |       64 | 38.94%     | ok               |
|          30 | -28.70%  | 28.47%             | -47.42% |    -0.26 |       72 | 47.59%     | ok               |
|          35 | -27.60%  | 28.47%             | -47.29% |    -0.26 |       73 | 44.43%     | ok               |

## FET-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 53.88%   | -90.22%            | -59.58% |     0.64 |       71 | 61.49%     | ok               |
|          20 | -28.54%  | -90.22%            | -66.17% |     0.03 |       88 | 56.70%     | ok               |
|          25 | -27.66%  | -90.22%            | -65.31% |     0.03 |       83 | 51.15%     | ok               |
|          30 | -40.60%  | -90.22%            | -66.52% |    -0.17 |       81 | 46.36%     | ok               |
|          45 | -43.97%  | -90.22%            | -51.74% |    -0.52 |       54 | 22.61%     | ok               |

## FIL-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -3.02%   | -84.04%            | -59.76% |     0.19 |       61 | 38.70%     | ok               |
|          40 | -10.46%  | -84.04%            | -57.60% |     0.08 |       46 | 29.12%     | ok               |
|          15 | -28.07%  | -84.04%            | -71.82% |    -0.01 |       95 | 53.83%     | ok               |
|          25 | -28.42%  | -84.04%            | -71.46% |    -0.06 |       78 | 43.30%     | ok               |
|          35 | -22.18%  | -84.04%            | -63.12% |    -0.06 |       58 | 32.95%     | ok               |

## FXI Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 1.93%    | 25.39%             | -21.68% |     0.14 |       51 | 39.10%     | ok               |
|          25 | -1.13%   | 25.39%             | -22.57% |     0.06 |       52 | 35.61%     | ok               |
|          20 | -1.28%   | 25.39%             | -24.53% |     0.06 |       48 | 37.10%     | ok               |
|          30 | -2.30%   | 25.39%             | -23.91% |     0.03 |       50 | 34.11%     | ok               |
|          35 | -7.93%   | 25.39%             | -27.53% |    -0.12 |       52 | 30.95%     | ok               |

## GDX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -0.19%   | 116.80%            | -34.29% |     0.14 |       64 | 43.09%     | ok               |
|          40 | 0.45%    | 116.80%            | -34.42% |     0.14 |       62 | 37.44%     | ok               |
|          35 | -5.36%   | 116.80%            | -38.67% |     0.05 |       70 | 40.10%     | ok               |
|          20 | -9.04%   | 116.80%            | -37.00% |     0.03 |       86 | 49.75%     | ok               |
|          45 | -12.77%  | 116.80%            | -37.53% |    -0.1  |       58 | 35.27%     | ok               |

## GDXJ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -20.43%  | 120.09%            | -38.72% |    -0.1  |       74 | 50.92%     | ok               |
|          30 | -24.08%  | 120.09%            | -37.37% |    -0.21 |       68 | 43.09%     | ok               |
|          35 | -26.39%  | 120.09%            | -39.40% |    -0.26 |       70 | 40.77%     | ok               |
|          25 | -30.04%  | 120.09%            | -42.08% |    -0.29 |       73 | 46.42%     | ok               |
|          40 | -29.20%  | 120.09%            | -47.30% |    -0.35 |       64 | 38.27%     | ok               |

## GE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 7.10%    | 118.63%            | -21.25% |     0.25 |       60 | 33.78%     | ok               |
|          45 | -6.21%   | 118.63%            | -21.88% |    -0.03 |       74 | 36.94%     | ok               |
|          20 | -15.52%  | 118.63%            | -31.72% |    -0.17 |       78 | 54.08%     | ok               |
|          25 | -17.76%  | 118.63%            | -33.61% |    -0.23 |       81 | 51.75%     | ok               |
|          30 | -18.72%  | 118.63%            | -33.43% |    -0.25 |       87 | 49.75%     | ok               |

## GLD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 13.59%   | 47.01%             | -18.29% |     0.39 |       52 | 46.92%     | ok               |
|          20 | 11.64%   | 47.01%             | -20.12% |     0.35 |       57 | 48.59%     | ok               |
|          30 | 10.52%   | 47.01%             | -19.12% |     0.33 |       50 | 45.26%     | ok               |
|          35 | 7.84%    | 47.01%             | -20.46% |     0.27 |       50 | 42.60%     | ok               |
|          15 | 2.62%    | 47.01%             | -23.50% |     0.15 |       61 | 52.41%     | ok               |

## GOOGL Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 75.98%   | 79.66%             | -14.60% |     1.12 |       57 | 50.75%     | ok               |
|          35 | 70.48%   | 79.66%             | -17.38% |     1.1  |       57 | 44.26%     | ok               |
|          20 | 72.37%   | 79.66%             | -14.60% |     1.07 |       63 | 52.91%     | ok               |
|          45 | 60.27%   | 79.66%             | -11.66% |     1.07 |       48 | 36.94%     | ok               |
|          30 | 67.78%   | 79.66%             | -15.14% |     1.05 |       55 | 48.09%     | ok               |

## GRT-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 136.11%  | -87.94%            | -35.73% |     1.04 |       66 | 61.88%     | ok               |
|          25 | 99.05%   | -87.94%            | -35.82% |     0.91 |       76 | 50.77%     | ok               |
|          30 | 90.26%   | -87.94%            | -31.54% |     0.89 |       75 | 44.44%     | ok               |
|          20 | 93.48%   | -87.94%            | -37.63% |     0.87 |       78 | 54.98%     | ok               |
|          35 | 72.29%   | -87.94%            | -31.27% |     0.81 |       66 | 38.89%     | ok               |

## GS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 31.73%   | 72.01%             | -20.73% |     0.64 |       68 | 55.41%     | ok               |
|          20 | 27.31%   | 72.01%             | -15.52% |     0.6  |       64 | 51.91%     | ok               |
|          25 | 20.80%   | 72.01%             | -15.85% |     0.5  |       68 | 50.08%     | ok               |
|          35 | 19.25%   | 72.01%             | -14.82% |     0.49 |       66 | 44.43%     | ok               |
|          30 | 17.55%   | 72.01%             | -13.05% |     0.45 |       68 | 47.42%     | ok               |

## HBAR-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -30.92%  | -56.38%            | -58.64% |    -0.28 |       62 | 56.76%     | ok               |
|          45 | -26.35%  | -56.38%            | -49.09% |    -0.36 |       30 | 25.29%     | ok               |
|          40 | -27.95%  | -56.38%            | -51.16% |    -0.38 |       34 | 30.29%     | ok               |
|          20 | -37.81%  | -56.38%            | -63.19% |    -0.45 |       65 | 51.47%     | ok               |
|          35 | -31.95%  | -56.38%            | -56.01% |    -0.46 |       32 | 34.71%     | ok               |

## HD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 11.99%   | -3.52%             | -13.34% |     0.41 |       48 | 29.12%     | ok               |
|          40 | 10.66%   | -3.52%             | -14.18% |     0.36 |       72 | 34.78%     | ok               |
|          30 | 10.96%   | -3.52%             | -17.15% |     0.34 |       65 | 44.59%     | ok               |
|          25 | 10.04%   | -3.52%             | -17.56% |     0.32 |       69 | 46.42%     | ok               |
|          35 | 8.93%    | -3.52%             | -17.48% |     0.3  |       70 | 40.10%     | ok               |

## HON Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -11.90%  | 20.72%             | -22.34% |    -0.32 |       62 | 29.62%     | ok               |
|          45 | -17.95%  | 20.72%             | -25.07% |    -0.49 |       62 | 33.78%     | ok               |
|          35 | -27.37%  | 20.72%             | -31.88% |    -0.73 |       84 | 46.09%     | ok               |
|          30 | -28.58%  | 20.72%             | -33.49% |    -0.74 |       84 | 50.92%     | ok               |
|          40 | -31.05%  | 20.72%             | -34.35% |    -0.91 |       74 | 38.27%     | ok               |

## HYG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -5.30%   | -1.78%             | -8.34%  |    -0.62 |       70 | 32.95%     | ok               |
|          15 | -7.56%   | -1.78%             | -11.36% |    -0.8  |       96 | 48.59%     | ok               |
|          45 | -6.71%   | -1.78%             | -9.17%  |    -0.82 |       70 | 29.45%     | ok               |
|          25 | -7.60%   | -1.78%             | -11.96% |    -0.84 |       87 | 42.10%     | ok               |
|          35 | -7.44%   | -1.78%             | -9.81%  |    -0.87 |       83 | 35.27%     | ok               |

## IBIT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 127.38%  | -28.68%            | -19.20% |     1.25 |       48 | 45.87%     | ok               |
|          45 | 96.99%   | -28.68%            | -17.37% |     1.21 |       40 | 27.89%     | ok               |
|          50 | 88.11%   | -28.68%            | -17.37% |     1.19 |       34 | 25.14%     | ok               |
|          30 | 103.88%  | -28.68%            | -18.95% |     1.17 |       46 | 38.17%     | ok               |
|          40 | 89.84%   | -28.68%            | -22.57% |     1.12 |       42 | 31.74%     | ok               |

## IBM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -14.10%  | 52.31%             | -51.25% |    -0.04 |       89 | 62.40%     | ok               |
|          35 | -16.63%  | 52.31%             | -47.14% |    -0.12 |       71 | 46.76%     | ok               |
|          30 | -20.79%  | 52.31%             | -51.45% |    -0.19 |       75 | 50.42%     | ok               |
|          20 | -26.86%  | 52.31%             | -55.94% |    -0.27 |       77 | 55.24%     | ok               |
|          50 | -25.04%  | 52.31%             | -45.97% |    -0.32 |       46 | 34.28%     | ok               |

## ICP-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 15.17%   | -75.43%            | -46.03% |     0.39 |       66 | 39.27%     | ok               |
|          35 | 6.06%    | -75.43%            | -52.13% |     0.29 |       64 | 34.67%     | ok               |
|          40 | 4.62%    | -75.43%            | -46.21% |     0.27 |       60 | 30.46%     | ok               |
|          20 | -31.85%  | -75.43%            | -69.15% |     0.01 |       83 | 47.32%     | ok               |
|          15 | -35.99%  | -75.43%            | -65.95% |    -0.02 |       79 | 51.72%     | ok               |

## IEF Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -5.77%   | -6.27%             | -9.87%  |    -0.66 |       78 | 42.93%     | ok               |
|          15 | -7.21%   | -6.27%             | -10.47% |    -0.82 |       76 | 44.43%     | ok               |
|          40 | -6.97%   | -6.27%             | -9.95%  |    -0.99 |       64 | 28.12%     | ok               |
|          45 | -6.92%   | -6.27%             | -9.66%  |    -1.03 |       62 | 24.96%     | ok               |
|          35 | -8.02%   | -6.27%             | -10.67% |    -1.09 |       76 | 32.28%     | ok               |

## IEMG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 2.91%    | 34.51%             | -24.01% |     0.16 |       62 | 43.93%     | ok               |
|          20 | 1.65%    | 34.51%             | -25.01% |     0.12 |       58 | 45.76%     | ok               |
|          30 | -0.42%   | 34.51%             | -24.91% |     0.06 |       63 | 41.43%     | ok               |
|          35 | -3.24%   | 34.51%             | -22.99% |    -0.02 |       66 | 39.43%     | ok               |
|          15 | -6.06%   | 34.51%             | -27.20% |    -0.08 |       65 | 49.58%     | ok               |

## INJ-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 25.46%   | -67.17%            | -29.76% |     0.46 |       44 | 32.18%     | ok               |
|          35 | 10.57%   | -67.17%            | -45.44% |     0.34 |       56 | 35.44%     | ok               |
|          45 | 11.69%   | -67.17%            | -32.61% |     0.33 |       50 | 26.82%     | ok               |
|          30 | -18.07%  | -67.17%            | -62.05% |     0.06 |       56 | 38.31%     | ok               |
|          25 | -24.02%  | -67.17%            | -59.52% |     0.01 |       62 | 41.76%     | ok               |

## INTC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 39.03%   | 202.79%            | -47.91% |     0.53 |       60 | 34.78%     | ok               |
|          50 | 34.72%   | 202.79%            | -46.91% |     0.5  |       64 | 30.95%     | ok               |
|          20 | 3.27%    | 202.79%            | -51.27% |     0.29 |       82 | 55.41%     | ok               |
|          25 | 3.16%    | 202.79%            | -55.20% |     0.28 |       81 | 51.25%     | ok               |
|          15 | 0.48%    | 202.79%            | -52.37% |     0.28 |       76 | 58.57%     | ok               |

## INTU Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 8.73%    | -54.41%            | -29.42% |     0.27 |       65 | 26.96%     | ok               |
|          45 | 3.87%    | -54.41%            | -31.81% |     0.18 |       61 | 31.11%     | ok               |
|          35 | 2.07%    | -54.41%            | -38.72% |     0.16 |       67 | 40.27%     | ok               |
|          15 | -2.45%   | -54.41%            | -35.59% |     0.11 |       82 | 55.91%     | ok               |
|          25 | -2.99%   | -54.41%            | -31.84% |     0.09 |       70 | 49.75%     | ok               |

## ITA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 6.81%    | 64.91%             | -20.49% |     0.28 |       64 | 33.11%     | ok               |
|          15 | 3.06%    | 64.91%             | -26.15% |     0.16 |       71 | 57.74%     | ok               |
|          30 | 2.72%    | 64.91%             | -22.75% |     0.15 |       70 | 45.26%     | ok               |
|          40 | 0.70%    | 64.91%             | -20.35% |     0.09 |       64 | 37.77%     | ok               |
|          45 | -1.58%   | 64.91%             | -21.07% |     0.01 |       66 | 35.44%     | ok               |

## IWM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd    |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:-------|---------:|---------:|:-----------|:-----------------|
|          25 | 18.90%   | 31.98%             | -8.02% |     0.72 |       58 | 35.27%     | ok               |
|          40 | 12.85%   | 31.98%             | -9.74% |     0.6  |       46 | 27.45%     | ok               |
|          30 | 14.43%   | 31.98%             | -8.62% |     0.59 |       58 | 32.95%     | ok               |
|          35 | 13.66%   | 31.98%             | -8.62% |     0.58 |       52 | 30.62%     | ok               |
|          50 | 9.52%    | 31.98%             | -8.54% |     0.49 |       40 | 22.96%     | ok               |

## JNJ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 15.23%   | 63.50%             | -10.97% |     0.65 |       42 | 32.11%     | ok               |
|          15 | 10.43%   | 63.50%             | -17.81% |     0.4  |       64 | 54.24%     | ok               |
|          30 | 6.24%    | 63.50%             | -16.28% |     0.28 |       70 | 46.09%     | ok               |
|          45 | 5.23%    | 63.50%             | -11.38% |     0.26 |       52 | 35.27%     | ok               |
|          40 | 4.66%    | 63.50%             | -14.27% |     0.23 |       58 | 40.10%     | ok               |

## JPM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -5.13%   | 55.28%             | -18.48% |    -0.14 |       50 | 30.12%     | ok               |
|          20 | -19.42%  | 55.28%             | -33.59% |    -0.41 |       88 | 49.92%     | ok               |
|          45 | -14.32%  | 55.28%             | -23.78% |    -0.44 |       54 | 33.11%     | ok               |
|          40 | -21.83%  | 55.28%             | -28.47% |    -0.67 |       68 | 36.77%     | ok               |
|          15 | -30.72%  | 55.28%             | -37.86% |    -0.7  |      105 | 57.40%     | ok               |

## KO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 19.93%   | 38.33%             | -8.64%  |     0.71 |       56 | 38.94%     | ok               |
|          40 | 15.60%   | 38.33%             | -9.28%  |     0.61 |       58 | 34.28%     | ok               |
|          35 | 16.09%   | 38.33%             | -8.73%  |     0.6  |       58 | 37.27%     | ok               |
|          25 | 14.09%   | 38.33%             | -10.61% |     0.53 |       62 | 41.60%     | ok               |
|          50 | 3.79%    | 38.33%             | -16.13% |     0.2  |       44 | 28.62%     | ok               |

## LDO-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 246.90%  | -80.69%            | -35.02% |     1.28 |       75 | 64.37%     | ok               |
|          20 | 185.49%  | -80.69%            | -40.22% |     1.14 |       74 | 59.77%     | ok               |
|          25 | 118.31%  | -80.69%            | -43.70% |     0.93 |       76 | 56.51%     | ok               |
|          30 | 60.46%   | -80.69%            | -45.55% |     0.69 |       70 | 50.38%     | ok               |
|          35 | 20.23%   | -80.69%            | -58.88% |     0.42 |       78 | 41.38%     | ok               |

## LIN Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -2.03%   | 15.86%             | -23.00% |    -0    |       65 | 47.25%     | ok               |
|          25 | -2.25%   | 15.86%             | -22.01% |    -0.01 |       70 | 44.09%     | ok               |
|          45 | -2.82%   | 15.86%             | -17.04% |    -0.06 |       44 | 24.29%     | ok               |
|          30 | -4.22%   | 15.86%             | -20.61% |    -0.08 |       70 | 40.93%     | ok               |
|          15 | -6.71%   | 15.86%             | -23.70% |    -0.15 |       72 | 50.25%     | ok               |

## LINK-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 6.76%    | -61.08%            | -37.64% |     0.28 |       66 | 38.12%     | ok               |
|          40 | 6.29%    | -61.08%            | -36.88% |     0.27 |       56 | 31.99%     | ok               |
|          45 | 2.34%    | -61.08%            | -35.24% |     0.22 |       54 | 28.93%     | ok               |
|          30 | -4.27%   | -61.08%            | -35.59% |     0.17 |       76 | 42.72%     | ok               |
|          50 | -3.01%   | -61.08%            | -34.55% |     0.13 |       50 | 23.18%     | ok               |

## LLY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -1.09%   | 74.89%             | -38.23% |     0.09 |       50 | 33.61%     | ok               |
|          15 | -14.34%  | 74.89%             | -48.12% |    -0.09 |       64 | 57.90%     | ok               |
|          45 | -16.44%  | 74.89%             | -42.99% |    -0.2  |       60 | 37.60%     | ok               |
|          20 | -27.00%  | 74.89%             | -51.14% |    -0.35 |       75 | 53.58%     | ok               |
|          40 | -26.08%  | 74.89%             | -45.23% |    -0.38 |       70 | 40.93%     | ok               |

## LRCX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | -8.68%   | 142.26%            | -49.55% |     0.12 |       74 | 44.09%     | ok               |
|          20 | -13.71%  | 142.26%            | -55.00% |     0.09 |       77 | 49.42%     | ok               |
|          15 | -17.80%  | 142.26%            | -53.52% |     0.05 |       80 | 52.58%     | ok               |
|          30 | -15.08%  | 142.26%            | -52.95% |     0.05 |       76 | 44.93%     | ok               |
|          40 | -17.61%  | 142.26%            | -43.08% |     0    |       70 | 41.60%     | ok               |

## LTC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 11.11%   | -65.36%            | -33.25% |     0.32 |       64 | 41.57%     | ok               |
|          45 | 10.10%   | -65.36%            | -36.44% |     0.31 |       54 | 31.42%     | ok               |
|          30 | 4.15%    | -65.36%            | -30.29% |     0.25 |       67 | 47.89%     | ok               |
|          25 | 2.06%    | -65.36%            | -33.29% |     0.22 |       65 | 51.15%     | ok               |
|          15 | -2.18%   | -65.36%            | -46.99% |     0.19 |       81 | 61.69%     | ok               |

## MCD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 5.71%    | 7.71%              | -22.20% |     0.25 |       77 | 41.93%     | ok               |
|          50 | 4.68%    | 7.71%              | -10.05% |     0.25 |       52 | 25.79%     | ok               |
|          35 | 4.84%    | 7.71%              | -17.53% |     0.23 |       69 | 38.60%     | ok               |
|          25 | 1.63%    | 7.71%              | -23.93% |     0.12 |       77 | 44.93%     | ok               |
|          20 | -2.11%   | 7.71%              | -25.25% |    -0    |       80 | 48.09%     | ok               |

## META Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -11.69%  | 47.69%             | -38.63% |    -0.11 |       64 | 33.78%     | ok               |
|          45 | -12.21%  | 47.69%             | -37.10% |    -0.12 |       64 | 38.10%     | ok               |
|          40 | -16.76%  | 47.69%             | -40.49% |    -0.19 |       66 | 41.26%     | ok               |
|          35 | -26.70%  | 47.69%             | -40.80% |    -0.39 |       77 | 46.59%     | ok               |
|          30 | -32.56%  | 47.69%             | -44.69% |    -0.49 |       72 | 49.08%     | ok               |

## MPC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 29.40%   | 122.36%            | -17.88% |     0.59 |       50 | 41.10%     | ok               |
|          40 | 27.27%   | 122.36%            | -18.41% |     0.54 |       60 | 47.75%     | ok               |
|          45 | 25.03%   | 122.36%            | -16.49% |     0.52 |       56 | 45.09%     | ok               |
|          35 | 26.37%   | 122.36%            | -28.36% |     0.51 |       66 | 50.42%     | ok               |
|          30 | 21.20%   | 122.36%            | -31.13% |     0.44 |       66 | 52.91%     | ok               |

## MRK Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -4.55%   | 22.75%             | -24.62% |     0.01 |       75 | 50.42%     | ok               |
|          25 | -7.88%   | 22.75%             | -31.07% |    -0.08 |       69 | 44.09%     | ok               |
|          50 | -6.98%   | 22.75%             | -21.97% |    -0.11 |       58 | 29.78%     | ok               |
|          45 | -9.01%   | 22.75%             | -25.38% |    -0.15 |       56 | 32.28%     | ok               |
|          20 | -12.39%  | 22.75%             | -29.34% |    -0.18 |       74 | 47.42%     | ok               |

## MS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 5.91%    | 81.08%             | -22.18% |     0.22 |       73 | 57.40%     | ok               |
|          40 | 4.43%    | 81.08%             | -21.03% |     0.19 |       60 | 37.94%     | ok               |
|          20 | 0.71%    | 81.08%             | -25.84% |     0.11 |       69 | 53.08%     | ok               |
|          30 | -2.08%   | 81.08%             | -27.79% |     0.04 |       71 | 47.25%     | ok               |
|          25 | -3.48%   | 81.08%             | -28.51% |     0.01 |       67 | 50.42%     | ok               |

## MSFT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | -16.97%  | 15.91%             | -21.16% |    -0.41 |       68 | 34.94%     | ok               |
|          50 | -19.78%  | 15.91%             | -24.51% |    -0.53 |       58 | 29.78%     | ok               |
|          35 | -25.79%  | 15.91%             | -31.45% |    -0.56 |       75 | 45.26%     | ok               |
|          40 | -24.92%  | 15.91%             | -31.59% |    -0.58 |       73 | 38.94%     | ok               |
|          30 | -28.88%  | 15.91%             | -35.36% |    -0.62 |       85 | 49.92%     | ok               |

## MU Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 74.45%   | 720.68%            | -58.95% |     0.72 |       60 | 45.76%     | ok               |
|          45 | 67.24%   | 720.68%            | -60.17% |     0.69 |       62 | 42.76%     | ok               |
|          30 | 59.31%   | 720.68%            | -62.48% |     0.64 |       55 | 50.58%     | ok               |
|          50 | 54.44%   | 720.68%            | -55.59% |     0.62 |       66 | 38.94%     | ok               |
|          35 | 53.63%   | 720.68%            | -63.18% |     0.61 |       67 | 48.42%     | ok               |

## NEAR-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 176.91%  | -22.14%            | -34.04% |     1.24 |       30 | 22.03%     | ok               |
|          40 | 159.31%  | -22.14%            | -45.29% |     1.11 |       46 | 31.23%     | ok               |
|          45 | 125.03%  | -22.14%            | -50.05% |     0.99 |       48 | 27.01%     | ok               |
|          30 | 84.03%   | -22.14%            | -46.40% |     0.79 |       73 | 42.91%     | ok               |
|          35 | 70.74%   | -22.14%            | -50.06% |     0.74 |       68 | 36.02%     | ok               |

## NEM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -22.81%  | 129.25%            | -37.37% |    -0.17 |       75 | 51.75%     | ok               |
|          15 | -25.01%  | 129.25%            | -42.83% |    -0.19 |       70 | 56.41%     | ok               |
|          50 | -24.04%  | 129.25%            | -30.62% |    -0.28 |       48 | 34.61%     | ok               |
|          25 | -34.84%  | 129.25%            | -45.23% |    -0.41 |       72 | 49.25%     | ok               |
|          30 | -40.56%  | 129.25%            | -41.31% |    -0.56 |       76 | 46.92%     | ok               |

## NFLX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 22.98%   | 3.08%              | -20.78% |     0.59 |       52 | 36.77%     | ok               |
|          35 | 19.81%   | 3.08%              | -18.30% |     0.5  |       84 | 42.43%     | ok               |
|          50 | 15.83%   | 3.08%              | -16.28% |     0.47 |       42 | 28.62%     | ok               |
|          15 | 10.78%   | 3.08%              | -26.59% |     0.3  |       78 | 64.06%     | ok               |
|          45 | 8.23%    | 3.08%              | -18.06% |     0.28 |       56 | 32.78%     | ok               |

## NKE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -26.15%  | -53.98%            | -30.65% |    -0.5  |       67 | 30.45%     | ok               |
|          50 | -17.90%  | -53.98%            | -30.78% |    -0.55 |       44 | 16.97%     | ok               |
|          45 | -25.46%  | -53.98%            | -33.69% |    -0.72 |       55 | 23.63%     | ok               |
|          25 | -46.77%  | -53.98%            | -49.86% |    -0.79 |       87 | 50.42%     | ok               |
|          20 | -47.57%  | -53.98%            | -49.20% |    -0.79 |       88 | 53.41%     | ok               |

## NOW Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 5.06%    | -48.31%            | -52.56% |     0.27 |       79 | 62.23%     | ok               |
|          20 | 2.77%    | -48.31%            | -49.77% |     0.24 |       73 | 58.07%     | ok               |
|          30 | 0.47%    | -48.31%            | -42.66% |     0.21 |       75 | 50.75%     | ok               |
|          25 | -10.26%  | -48.31%            | -47.93% |     0.1  |       73 | 54.91%     | ok               |
|          35 | -13.17%  | -48.31%            | -48.24% |     0.04 |       78 | 45.92%     | ok               |

## NVDA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -13.17%  | 14.05%             | -38.53% |     0.06 |       72 | 51.69%     | ok               |
|          15 | -22.77%  | 14.05%             | -47.95% |    -0.06 |       79 | 55.61%     | ok               |
|          25 | -24.53%  | 14.05%             | -44.52% |    -0.1  |       79 | 48.48%     | ok               |
|          30 | -25.05%  | 14.05%             | -43.72% |    -0.12 |       80 | 45.81%     | ok               |
|          35 | -35.14%  | 14.05%             | -51.29% |    -0.29 |       86 | 43.32%     | ok               |

## OP-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 89.98%   | -91.69%            | -28.24% |     1.02 |       38 | 17.24%     | ok               |
|          50 | 57.21%   | -91.69%            | -30.63% |     0.85 |       34 | 12.07%     | ok               |
|          40 | 64.71%   | -91.69%            | -43.68% |     0.79 |       44 | 25.48%     | ok               |
|          35 | 10.64%   | -91.69%            | -56.85% |     0.32 |       54 | 30.46%     | ok               |
|          30 | -1.25%   | -91.69%            | -53.52% |     0.21 |       66 | 36.02%     | ok               |

## ORCL Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 109.96%  | -8.45%             | -43.22% |     0.89 |       67 | 60.07%     | ok               |
|          45 | 84.63%   | -8.45%             | -32.35% |     0.84 |       56 | 37.60%     | ok               |
|          35 | 70.13%   | -8.45%             | -29.15% |     0.72 |       62 | 46.42%     | ok               |
|          25 | 70.52%   | -8.45%             | -36.11% |     0.71 |       61 | 52.41%     | ok               |
|          20 | 66.90%   | -8.45%             | -37.66% |     0.69 |       70 | 55.57%     | ok               |

## OXY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 4.60%    | -4.94%             | -28.48% |     0.2  |       69 | 46.09%     | ok               |
|          35 | 1.18%    | -4.94%             | -26.37% |     0.14 |       72 | 40.93%     | ok               |
|          25 | -9.70%   | -4.94%             | -38.51% |    -0.03 |       77 | 49.75%     | ok               |
|          40 | -10.02%  | -4.94%             | -28.30% |    -0.08 |       58 | 37.10%     | ok               |
|          50 | -10.34%  | -4.94%             | -26.34% |    -0.1  |       50 | 29.78%     | ok               |

## PEP Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 16.01%   | -17.43%            | -11.91% |     0.64 |       48 | 27.95%     | ok               |
|          45 | 4.88%    | -17.43%            | -14.50% |     0.24 |       56 | 30.78%     | ok               |
|          35 | 1.90%    | -17.43%            | -21.42% |     0.13 |       75 | 38.94%     | ok               |
|          30 | 0.25%    | -17.43%            | -21.35% |     0.08 |       77 | 43.76%     | ok               |
|          40 | -1.78%   | -17.43%            | -18.04% |    -0.01 |       66 | 33.94%     | ok               |

## PEPE-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -53.83%  | -70.10%            | -68.30% |    -0.23 |       79 | 61.30%     | ok               |
|          20 | -51.63%  | -70.10%            | -69.04% |    -0.27 |       85 | 57.09%     | ok               |
|          30 | -49.86%  | -70.10%            | -70.46% |    -0.31 |       75 | 47.13%     | ok               |
|          25 | -59.54%  | -70.10%            | -73.91% |    -0.48 |       87 | 52.11%     | ok               |
|          35 | -56.68%  | -70.10%            | -70.93% |    -0.54 |       70 | 42.72%     | ok               |

## PFE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -14.46%  | -7.56%             | -23.73% |    -0.49 |       38 | 17.47%     | ok               |
|          45 | -19.77%  | -7.56%             | -27.82% |    -0.62 |       50 | 20.97%     | ok               |
|          40 | -26.29%  | -7.56%             | -34.26% |    -0.84 |       80 | 26.79%     | ok               |
|          35 | -34.54%  | -7.56%             | -41.39% |    -1.12 |       90 | 33.61%     | ok               |
|          30 | -42.91%  | -7.56%             | -48.86% |    -1.41 |       81 | 35.77%     | ok               |

## PG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -2.15%   | 3.11%              | -19.77% |    -0.02 |       50 | 32.45%     | ok               |
|          35 | -5.49%   | 3.11%              | -18.66% |    -0.14 |       58 | 35.94%     | ok               |
|          45 | -10.45%  | 3.11%              | -21.69% |    -0.36 |       50 | 30.12%     | ok               |
|          30 | -13.00%  | 3.11%              | -23.92% |    -0.41 |       59 | 38.77%     | ok               |
|          25 | -14.49%  | 3.11%              | -25.23% |    -0.46 |       69 | 40.10%     | ok               |

## PM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | -15.22%  | 60.42%             | -35.28% |    -0.29 |       84 | 41.43%     | ok               |
|          20 | -18.53%  | 60.42%             | -37.08% |    -0.35 |       85 | 50.42%     | ok               |
|          30 | -17.88%  | 60.42%             | -38.30% |    -0.35 |       79 | 44.93%     | ok               |
|          50 | -16.90%  | 60.42%             | -36.94% |    -0.4  |       66 | 32.45%     | ok               |
|          45 | -19.13%  | 60.42%             | -39.97% |    -0.46 |       70 | 34.94%     | ok               |

## POL-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 45.04%   | -77.06%            | -45.53% |     0.61 |       73 | 55.75%     | ok               |
|          30 | 42.23%   | -77.06%            | -45.53% |     0.6  |       81 | 50.38%     | ok               |
|          20 | 26.36%   | -77.06%            | -48.58% |     0.47 |       84 | 59.39%     | ok               |
|          15 | 21.59%   | -77.06%            | -48.61% |     0.43 |       91 | 65.71%     | ok               |
|          40 | 18.73%   | -77.06%            | -35.54% |     0.4  |       60 | 33.33%     | ok               |

## QCOM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -17.93%  | 4.46%              | -44.31% |    -0.06 |       71 | 40.93%     | ok               |
|          35 | -18.67%  | 4.46%              | -34.53% |    -0.1  |       75 | 36.61%     | ok               |
|          20 | -23.97%  | 4.46%              | -44.15% |    -0.14 |       67 | 44.26%     | ok               |
|          50 | -25.18%  | 4.46%              | -33.08% |    -0.28 |       54 | 23.63%     | ok               |
|          15 | -33.15%  | 4.46%              | -48.52% |    -0.29 |       69 | 46.92%     | ok               |

## QQQ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 5.84%    | 55.19%             | -14.88% |     0.22 |       71 | 47.42%     | ok               |
|          25 | 4.24%    | 55.19%             | -14.05% |     0.19 |       63 | 44.59%     | ok               |
|          15 | 3.62%    | 55.19%             | -17.16% |     0.17 |       71 | 50.42%     | ok               |
|          30 | -0.13%   | 55.19%             | -15.84% |     0.08 |       70 | 41.93%     | ok               |
|          35 | -12.79%  | 55.19%             | -18.29% |    -0.27 |       76 | 37.44%     | ok               |

## RENDER-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 36.13%   | -77.02%            | -44.97% |     0.55 |       88 | 63.22%     | ok               |
|          20 | 19.28%   | -77.02%            | -51.80% |     0.43 |       93 | 58.43%     | ok               |
|          25 | -12.35%  | -77.02%            | -52.56% |     0.16 |       91 | 51.92%     | ok               |
|          30 | -48.11%  | -77.02%            | -56.98% |    -0.36 |       94 | 46.17%     | ok               |
|          40 | -51.52%  | -77.02%            | -52.43% |    -0.57 |       82 | 32.38%     | ok               |

## RTX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 15.22%   | 83.06%             | -18.59% |     0.41 |       64 | 53.41%     | ok               |
|          20 | 15.30%   | 83.06%             | -18.66% |     0.41 |       72 | 55.91%     | ok               |
|          15 | 9.92%    | 83.06%             | -19.55% |     0.3  |       65 | 58.90%     | ok               |
|          30 | 8.35%    | 83.06%             | -16.99% |     0.28 |       73 | 50.42%     | ok               |
|          50 | 2.91%    | 83.06%             | -18.42% |     0.16 |       62 | 37.10%     | ok               |

## SBUX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 9.66%    | 43.21%             | -25.43% |     0.31 |       56 | 32.95%     | ok               |
|          25 | 9.41%    | 43.21%             | -23.55% |     0.29 |       61 | 41.93%     | ok               |
|          45 | 8.17%    | 43.21%             | -27.26% |     0.28 |       58 | 28.45%     | ok               |
|          50 | 6.67%    | 43.21%             | -25.13% |     0.25 |       46 | 24.13%     | ok               |
|          20 | 2.45%    | 43.21%             | -30.94% |     0.16 |       58 | 43.59%     | ok               |

## SCHW Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -3.55%   | 52.56%             | -25.55% |     0    |       71 | 50.25%     | ok               |
|          25 | -4.19%   | 52.56%             | -25.04% |    -0.01 |       63 | 48.59%     | ok               |
|          50 | -3.72%   | 52.56%             | -13.28% |    -0.08 |       62 | 28.12%     | ok               |
|          45 | -5.80%   | 52.56%             | -16.53% |    -0.12 |       60 | 30.95%     | ok               |
|          15 | -10.15%  | 52.56%             | -27.79% |    -0.15 |       80 | 54.41%     | ok               |

## SHIB-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -2.47%   | -78.19%            | -38.40% |     0.19 |       78 | 67.43%     | ok               |
|          20 | -10.64%  | -78.19%            | -42.55% |     0.08 |       76 | 61.30%     | ok               |
|          35 | -12.15%  | -78.19%            | -34.45% |     0.01 |       65 | 43.87%     | ok               |
|          40 | -12.01%  | -78.19%            | -33.09% |    -0.01 |       62 | 35.82%     | ok               |
|          30 | -26.89%  | -78.19%            | -42.92% |    -0.2  |       73 | 50.77%     | ok               |

## SHY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd    |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:-------|---------:|---------:|:-----------|:-----------------|
|          30 | -2.53%   | -1.68%             | -3.30% |    -0.89 |       54 | 37.10%     | ok               |
|          40 | -2.76%   | -1.68%             | -3.58% |    -1.02 |       58 | 33.44%     | ok               |
|          35 | -3.06%   | -1.68%             | -3.61% |    -1.1  |       56 | 34.94%     | ok               |
|          45 | -2.83%   | -1.68%             | -3.43% |    -1.16 |       56 | 26.79%     | ok               |
|          50 | -2.83%   | -1.68%             | -3.40% |    -1.24 |       46 | 22.80%     | ok               |

## SKY-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -49.05%  | -54.62%            | -61.56% |    -0.51 |       85 | 56.90%     | ok               |
|          35 | -45.09%  | -54.62%            | -58.30% |    -0.56 |       78 | 37.55%     | ok               |
|          30 | -48.83%  | -54.62%            | -61.14% |    -0.6  |       87 | 45.59%     | ok               |
|          25 | -53.19%  | -54.62%            | -64.45% |    -0.67 |       78 | 48.28%     | ok               |
|          40 | -50.04%  | -54.62%            | -60.80% |    -0.72 |       66 | 34.10%     | ok               |

## SLB Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | -9.92%   | 11.20%             | -25.36% |    -0.1  |       60 | 32.95%     | ok               |
|          40 | -15.25%  | 11.20%             | -28.43% |    -0.21 |       52 | 35.77%     | ok               |
|          50 | -17.48%  | 11.20%             | -27.36% |    -0.34 |       52 | 27.29%     | ok               |
|          35 | -31.68%  | 11.20%             | -43.86% |    -0.58 |       74 | 43.26%     | ok               |
|          25 | -38.57%  | 11.20%             | -52.42% |    -0.69 |       85 | 54.24%     | ok               |

## SLV Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 63.27%   | 52.40%             | -28.72% |     0.81 |       52 | 32.78%     | ok               |
|          45 | 60.36%   | 52.40%             | -31.33% |     0.78 |       61 | 34.61%     | ok               |
|          40 | 54.03%   | 52.40%             | -34.28% |     0.73 |       65 | 36.77%     | ok               |
|          20 | 52.80%   | 52.40%             | -36.45% |     0.69 |       72 | 48.59%     | ok               |
|          30 | 40.34%   | 52.40%             | -36.45% |     0.59 |       68 | 44.76%     | ok               |

## SMH Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 49.05%   | 109.97%            | -31.19% |     0.7  |       44 | 44.43%     | ok               |
|          20 | 46.34%   | 109.97%            | -29.31% |     0.67 |       45 | 45.42%     | ok               |
|          30 | 44.27%   | 109.97%            | -32.27% |     0.66 |       50 | 42.93%     | ok               |
|          45 | 27.95%   | 109.97%            | -32.18% |     0.52 |       50 | 33.94%     | ok               |
|          35 | 27.67%   | 109.97%            | -32.64% |     0.5  |       60 | 40.43%     | ok               |

## SNX-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 21.91%   | -82.90%            | -53.03% |     0.44 |       69 | 43.68%     | ok               |
|          35 | 19.92%   | -82.90%            | -41.29% |     0.42 |       50 | 27.97%     | ok               |
|          40 | 14.25%   | -82.90%            | -25.07% |     0.36 |       46 | 23.37%     | ok               |
|          15 | -4.72%   | -82.90%            | -54.74% |     0.19 |       73 | 48.66%     | ok               |
|          30 | -3.83%   | -82.90%            | -50.74% |     0.16 |       58 | 34.29%     | ok               |

## SOL-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 39.92%   | -68.15%            | -37.98% |     0.6  |       54 | 38.89%     | ok               |
|          35 | 15.59%   | -68.15%            | -43.70% |     0.38 |       68 | 45.59%     | ok               |
|          15 | 6.61%    | -68.15%            | -45.15% |     0.3  |       79 | 64.37%     | ok               |
|          45 | 4.12%    | -68.15%            | -40.25% |     0.23 |       56 | 31.80%     | ok               |
|          20 | -1.65%   | -68.15%            | -44.99% |     0.22 |       70 | 58.81%     | ok               |

## SOXX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 40.68%   | 110.70%            | -35.20% |     0.61 |       61 | 42.93%     | ok               |
|          35 | 38.63%   | 110.70%            | -32.32% |     0.59 |       59 | 38.60%     | ok               |
|          30 | 36.77%   | 110.70%            | -35.73% |     0.57 |       63 | 40.77%     | ok               |
|          20 | 30.48%   | 110.70%            | -33.94% |     0.51 |       67 | 43.59%     | ok               |
|          40 | 23.64%   | 110.70%            | -34.61% |     0.45 |       56 | 35.61%     | ok               |

## SPY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 3.70%    | 41.96%             | -14.25% |     0.18 |       66 | 49.75%     | ok               |
|          25 | -0.43%   | 41.96%             | -15.22% |     0.05 |       62 | 48.42%     | ok               |
|          15 | -1.84%   | 41.96%             | -16.80% |     0.01 |       71 | 52.41%     | ok               |
|          30 | -5.29%   | 41.96%             | -16.47% |    -0.12 |       65 | 45.92%     | ok               |
|          35 | -9.91%   | 41.96%             | -16.53% |    -0.31 |       67 | 42.43%     | ok               |

## SUSHI-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -30.83%  | -86.05%            | -28.60% |    -0.4  |       68 | 16.48%     | ok               |
|          15 | -62.40%  | -86.05%            | -75.87% |    -0.59 |       89 | 57.28%     | ok               |
|          35 | -56.69%  | -86.05%            | -66.24% |    -0.7  |       81 | 38.89%     | ok               |
|          45 | -49.04%  | -86.05%            | -50.54% |    -0.71 |       70 | 23.95%     | ok               |
|          40 | -54.99%  | -86.05%            | -57.78% |    -0.77 |       70 | 32.57%     | ok               |

## T Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 59.40%   | 26.81%             | -15.08% |     0.98 |       74 | 65.06%     | ok               |
|          20 | 56.98%   | 26.81%             | -18.13% |     0.98 |       68 | 60.40%     | ok               |
|          25 | 55.16%   | 26.81%             | -17.66% |     0.97 |       68 | 57.74%     | ok               |
|          30 | 51.01%   | 26.81%             | -17.01% |     0.93 |       66 | 55.07%     | ok               |
|          35 | 33.24%   | 26.81%             | -14.49% |     0.7  |       74 | 49.92%     | ok               |

## TGT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -2.74%   | 21.35%             | -27.74% |     0.07 |       84 | 47.59%     | ok               |
|          45 | -4.58%   | 21.35%             | -22.21% |    -0.02 |       46 | 31.45%     | ok               |
|          15 | -10.24%  | 21.35%             | -27.10% |    -0.07 |       70 | 52.58%     | ok               |
|          30 | -7.79%   | 21.35%             | -29.92% |    -0.07 |       60 | 39.77%     | ok               |
|          25 | -9.62%   | 21.35%             | -31.65% |    -0.1  |       68 | 42.76%     | ok               |

## TIA-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 0.81%    | -88.06%            | -66.82% |     0.32 |       87 | 58.81%     | ok               |
|          20 | -24.03%  | -88.06%            | -68.67% |     0.08 |       84 | 52.30%     | ok               |
|          25 | -32.07%  | -88.06%            | -69.36% |    -0.03 |       84 | 46.55%     | ok               |
|          35 | -28.01%  | -88.06%            | -66.58% |    -0.08 |       70 | 35.82%     | ok               |
|          45 | -24.72%  | -88.06%            | -60.64% |    -0.13 |       58 | 23.37%     | ok               |

## TLT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -6.96%   | -17.16%            | -10.35% |    -0.73 |       34 | 17.97%     | ok               |
|          45 | -14.53%  | -17.16%            | -15.24% |    -1.4  |       48 | 22.80%     | ok               |
|          30 | -21.39%  | -17.16%            | -25.32% |    -1.4  |       78 | 38.10%     | ok               |
|          15 | -25.57%  | -17.16%            | -29.63% |    -1.55 |       71 | 46.42%     | ok               |
|          20 | -26.63%  | -17.16%            | -30.36% |    -1.66 |       77 | 44.93%     | ok               |

## TMO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 40.29%   | 24.22%             | -8.17%  |     0.92 |       54 | 33.94%     | ok               |
|          45 | 37.71%   | 24.22%             | -9.69%  |     0.84 |       52 | 38.27%     | ok               |
|          35 | 39.71%   | 24.22%             | -13.84% |     0.8  |       63 | 46.76%     | ok               |
|          20 | 41.42%   | 24.22%             | -22.89% |     0.76 |       72 | 58.74%     | ok               |
|          15 | 40.38%   | 24.22%             | -28.16% |     0.74 |       70 | 62.23%     | ok               |

## TMUS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -5.97%   | -9.96%             | -41.04% |    -0.01 |       66 | 58.07%     | ok               |
|          30 | -6.74%   | -9.96%             | -33.05% |    -0.05 |       70 | 44.93%     | ok               |
|          20 | -10.53%  | -9.96%             | -39.79% |    -0.11 |       70 | 52.25%     | ok               |
|          25 | -12.12%  | -9.96%             | -39.29% |    -0.16 |       73 | 48.09%     | ok               |
|          50 | -8.51%   | -9.96%             | -32.38% |    -0.17 |       52 | 30.78%     | ok               |

## TRX-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 14.07%   | -10.71%            | -19.01% |     0.49 |       54 | 39.46%     | ok               |
|          30 | 13.32%   | -10.71%            | -22.90% |     0.45 |       58 | 50.00%     | ok               |
|          35 | 12.88%   | -10.71%            | -21.77% |     0.44 |       58 | 47.13%     | ok               |
|          20 | 11.20%   | -10.71%            | -26.09% |     0.37 |       55 | 57.09%     | ok               |
|          25 | 8.08%    | -10.71%            | -26.84% |     0.31 |       60 | 53.83%     | ok               |

## TSLA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 11.92%   | 100.38%            | -31.41% |     0.31 |       62 | 32.61%     | ok               |
|          50 | 7.40%    | 100.38%            | -29.66% |     0.25 |       60 | 28.12%     | ok               |
|          45 | -0.19%   | 100.38%            | -34.99% |     0.16 |       66 | 29.95%     | ok               |
|          35 | -9.01%   | 100.38%            | -38.41% |     0.05 |       67 | 33.78%     | ok               |
|          30 | -23.89%  | 100.38%            | -49.86% |    -0.15 |       71 | 37.44%     | ok               |

## TXN Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 0.38%    | 58.64%             | -43.40% |     0.13 |       66 | 31.61%     | ok               |
|          35 | -5.70%   | 58.64%             | -40.07% |     0.05 |       80 | 43.93%     | ok               |
|          40 | -11.47%  | 58.64%             | -40.74% |    -0.05 |       74 | 41.43%     | ok               |
|          20 | -16.69%  | 58.64%             | -35.53% |    -0.08 |       75 | 54.24%     | ok               |
|          15 | -20.59%  | 58.64%             | -37.95% |    -0.14 |       80 | 58.07%     | ok               |

## UNH Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 25.12%   | -37.49%            | -25.54% |     0.47 |       72 | 46.26%     | ok               |
|          35 | 24.84%   | -37.49%            | -25.64% |     0.47 |       65 | 41.26%     | ok               |
|          40 | 19.65%   | -37.49%            | -32.38% |     0.41 |       61 | 37.27%     | ok               |
|          50 | 18.90%   | -37.49%            | -34.19% |     0.41 |       50 | 27.79%     | ok               |
|          15 | 19.19%   | -37.49%            | -26.07% |     0.39 |       80 | 61.40%     | ok               |

## UNI-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 84.97%   | -57.87%            | -22.21% |     0.9  |       52 | 24.90%     | ok               |
|          45 | 64.59%   | -57.87%            | -29.19% |     0.74 |       58 | 32.57%     | ok               |
|          40 | 35.19%   | -57.87%            | -40.94% |     0.54 |       68 | 39.46%     | ok               |
|          35 | 26.96%   | -57.87%            | -45.98% |     0.48 |       70 | 45.02%     | ok               |
|          25 | -5.64%   | -57.87%            | -60.08% |     0.24 |       86 | 55.17%     | ok               |

## UPS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -13.42%  | -6.05%             | -27.27% |    -0.15 |       77 | 50.42%     | ok               |
|          15 | -17.93%  | -6.05%             | -28.90% |    -0.24 |       81 | 54.58%     | ok               |
|          25 | -20.84%  | -6.05%             | -29.04% |    -0.33 |       72 | 47.09%     | ok               |
|          50 | -17.37%  | -6.05%             | -24.89% |    -0.33 |       46 | 24.63%     | ok               |
|          35 | -20.67%  | -6.05%             | -24.66% |    -0.36 |       70 | 37.44%     | ok               |

## USO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 7.17%    | 78.24%             | -32.37% |     0.24 |       46 | 23.96%     | ok               |
|          20 | 5.55%    | 78.24%             | -39.63% |     0.23 |       74 | 37.27%     | ok               |
|          15 | 5.02%    | 78.24%             | -34.56% |     0.22 |       66 | 41.43%     | ok               |
|          25 | -0.57%   | 78.24%             | -39.64% |     0.14 |       72 | 34.61%     | ok               |
|          50 | -2.59%   | 78.24%             | -28.41% |     0.09 |       48 | 22.30%     | ok               |

## VEA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 4.52%    | 37.76%             | -13.82% |     0.22 |       58 | 49.08%     | ok               |
|          20 | 1.57%    | 37.76%             | -13.82% |     0.12 |       60 | 46.42%     | ok               |
|          30 | -3.52%   | 37.76%             | -16.17% |    -0.1  |       64 | 40.27%     | ok               |
|          25 | -3.88%   | 37.76%             | -15.31% |    -0.11 |       64 | 44.59%     | ok               |
|          35 | -5.62%   | 37.76%             | -15.42% |    -0.2  |       52 | 37.77%     | ok               |

## VIXY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -61.99%  | -74.94%            | -59.25% |    -1.25 |       40 | 8.82%      | ok               |
|          45 | -68.59%  | -74.94%            | -68.68% |    -1.4  |       60 | 13.98%     | ok               |
|          40 | -75.34%  | -74.94%            | -75.41% |    -1.47 |       74 | 17.97%     | ok               |
|          35 | -81.28%  | -74.94%            | -81.42% |    -1.57 |       98 | 24.13%     | ok               |
|          15 | -93.54%  | -74.94%            | -93.58% |    -1.84 |      108 | 43.59%     | ok               |

## VNQ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -13.41%  | 8.52%              | -22.16% |    -0.53 |       72 | 40.60%     | ok               |
|          50 | -11.27%  | 8.52%              | -17.81% |    -0.56 |       42 | 20.47%     | ok               |
|          45 | -11.78%  | 8.52%              | -19.62% |    -0.57 |       52 | 23.13%     | ok               |
|          20 | -16.78%  | 8.52%              | -23.96% |    -0.67 |       74 | 43.76%     | ok               |
|          15 | -18.17%  | 8.52%              | -25.36% |    -0.73 |       69 | 45.26%     | ok               |

## VTI Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 0.25%    | 41.81%             | -13.96% |     0.07 |       65 | 50.42%     | ok               |
|          25 | -8.93%   | 41.81%             | -16.10% |    -0.25 |       61 | 48.42%     | ok               |
|          15 | -9.71%   | 41.81%             | -15.77% |    -0.25 |       71 | 52.75%     | ok               |
|          30 | -18.10%  | 41.81%             | -22.32% |    -0.64 |       73 | 45.59%     | ok               |
|          35 | -18.16%  | 41.81%             | -22.01% |    -0.69 |       72 | 41.93%     | ok               |

## VWO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -2.37%   | 22.84%             | -23.24% |    -0    |       64 | 46.26%     | ok               |
|          20 | -3.51%   | 22.84%             | -25.40% |    -0.04 |       63 | 44.76%     | ok               |
|          45 | -11.46%  | 22.84%             | -22.40% |    -0.36 |       56 | 31.95%     | ok               |
|          40 | -11.76%  | 22.84%             | -22.83% |    -0.37 |       64 | 34.44%     | ok               |
|          30 | -14.23%  | 22.84%             | -25.04% |    -0.44 |       76 | 40.27%     | ok               |

## VZ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 6.37%    | 27.73%             | -12.96% |     0.27 |       56 | 28.79%     | ok               |
|          25 | -9.31%   | 27.73%             | -26.32% |    -0.19 |       81 | 47.75%     | ok               |
|          20 | -12.86%  | 27.73%             | -35.02% |    -0.2  |       78 | 52.75%     | ok               |
|          35 | -10.95%  | 27.73%             | -26.97% |    -0.29 |       64 | 39.27%     | ok               |
|          45 | -10.66%  | 27.73%             | -26.23% |    -0.3  |       72 | 33.11%     | ok               |

## WFC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -8.60%   | 51.71%             | -20.08% |    -0.22 |       54 | 32.11%     | ok               |
|          35 | -16.09%  | 51.71%             | -30.11% |    -0.31 |       75 | 43.26%     | ok               |
|          20 | -21.84%  | 51.71%             | -33.14% |    -0.33 |       80 | 56.41%     | ok               |
|          45 | -17.42%  | 51.71%             | -28.81% |    -0.47 |       58 | 36.11%     | ok               |
|          30 | -25.44%  | 51.71%             | -33.61% |    -0.48 |       90 | 48.42%     | ok               |

## WIF-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 43.76%   | -89.12%            | -36.82% |     0.58 |       74 | 52.87%     | ok               |
|          15 | -2.04%   | -89.12%            | -36.67% |     0.29 |       84 | 56.70%     | ok               |
|          25 | -5.96%   | -89.12%            | -44.74% |     0.23 |       72 | 48.28%     | ok               |
|          30 | -19.99%  | -89.12%            | -46.77% |     0.08 |       68 | 45.02%     | ok               |
|          35 | -16.61%  | -89.12%            | -43.37% |     0.05 |       64 | 38.31%     | ok               |

## WMT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 33.80%   | 86.24%             | -14.82% |     0.96 |       42 | 36.11%     | ok               |
|          50 | 31.69%   | 86.24%             | -12.87% |     0.96 |       34 | 33.44%     | ok               |
|          35 | 31.75%   | 86.24%             | -18.90% |     0.86 |       60 | 43.59%     | ok               |
|          40 | 27.55%   | 86.24%             | -19.17% |     0.8  |       50 | 37.94%     | ok               |
|          15 | 10.71%   | 86.24%             | -26.82% |     0.32 |       80 | 58.24%     | ok               |

## XBI Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 2.96%    | 67.52%             | -16.08% |     0.16 |       50 | 31.45%     | ok               |
|          45 | 2.24%    | 67.52%             | -15.46% |     0.14 |       48 | 29.28%     | ok               |
|          25 | -6.91%   | 67.52%             | -24.31% |    -0.09 |       68 | 37.77%     | ok               |
|          35 | -6.56%   | 67.52%             | -18.14% |    -0.1  |       58 | 34.11%     | ok               |
|          30 | -7.63%   | 67.52%             | -18.56% |    -0.12 |       58 | 35.44%     | ok               |

## XLB Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -8.57%   | 14.53%             | -17.39% |    -0.25 |       56 | 30.12%     | ok               |
|          50 | -10.42%  | 14.53%             | -17.13% |    -0.35 |       46 | 25.29%     | ok               |
|          35 | -12.06%  | 14.53%             | -20.65% |    -0.38 |       56 | 33.11%     | ok               |
|          25 | -14.35%  | 14.53%             | -19.78% |    -0.44 |       61 | 40.10%     | ok               |
|          15 | -15.55%  | 14.53%             | -23.22% |    -0.45 |       68 | 45.92%     | ok               |

## XLC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 1.02%    | 40.05%             | -16.73% |     0.1  |       65 | 50.75%     | ok               |
|          30 | 0.67%    | 40.05%             | -13.63% |     0.09 |       59 | 46.76%     | ok               |
|          25 | 0.10%    | 40.05%             | -16.89% |     0.07 |       62 | 48.59%     | ok               |
|          50 | 0.04%    | 40.05%             | -13.89% |     0.05 |       64 | 34.94%     | ok               |
|          15 | -0.97%   | 40.05%             | -13.29% |     0.04 |       67 | 55.91%     | ok               |

## XLE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -0.76%   | 44.53%             | -25.98% |     0.06 |       58 | 38.60%     | ok               |
|          45 | -3.74%   | 44.53%             | -28.46% |    -0.02 |       62 | 41.26%     | ok               |
|          30 | -5.83%   | 44.53%             | -34.77% |    -0.06 |       76 | 48.92%     | ok               |
|          20 | -11.35%  | 44.53%             | -34.45% |    -0.18 |       85 | 54.58%     | ok               |
|          40 | -11.00%  | 44.53%             | -31.71% |    -0.22 |       64 | 43.59%     | ok               |

## XLF Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -4.88%   | 34.71%             | -19.58% |    -0.1  |       74 | 56.57%     | ok               |
|          20 | -6.29%   | 34.71%             | -18.01% |    -0.16 |       74 | 53.58%     | ok               |
|          25 | -14.32%  | 34.71%             | -23.22% |    -0.48 |       81 | 50.25%     | ok               |
|          30 | -15.29%  | 34.71%             | -23.61% |    -0.54 |       80 | 47.59%     | ok               |
|          45 | -17.78%  | 34.71%             | -25.44% |    -0.72 |       66 | 36.11%     | ok               |

## XLI Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -0.05%   | 39.25%             | -12.91% |     0.06 |       87 | 51.91%     | ok               |
|          20 | -7.89%   | 39.25%             | -15.82% |    -0.25 |       83 | 45.59%     | ok               |
|          35 | -7.53%   | 39.25%             | -17.92% |    -0.28 |       76 | 37.10%     | ok               |
|          40 | -7.34%   | 39.25%             | -16.04% |    -0.29 |       74 | 33.11%     | ok               |
|          45 | -7.38%   | 39.25%             | -18.10% |    -0.31 |       68 | 30.12%     | ok               |

## XLK Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 39.96%   | 68.54%             | -18.59% |     0.73 |       52 | 50.42%     | ok               |
|          25 | 36.98%   | 68.54%             | -15.09% |     0.72 |       50 | 45.26%     | ok               |
|          20 | 34.14%   | 68.54%             | -19.69% |     0.67 |       54 | 47.92%     | ok               |
|          30 | 27.68%   | 68.54%             | -19.09% |     0.6  |       48 | 43.43%     | ok               |
|          35 | 9.85%    | 68.54%             | -21.79% |     0.3  |       60 | 39.93%     | ok               |

## XLM-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -33.58%  | -75.24%            | -61.51% |    -0.2  |       70 | 60.92%     | ok               |
|          25 | -31.12%  | -75.24%            | -49.14% |    -0.23 |       69 | 52.30%     | ok               |
|          40 | -30.54%  | -75.24%            | -47.99% |    -0.3  |       60 | 33.91%     | ok               |
|          30 | -37.62%  | -75.24%            | -54.58% |    -0.36 |       75 | 49.04%     | ok               |
|          35 | -37.49%  | -75.24%            | -54.63% |    -0.38 |       66 | 43.30%     | ok               |

## XLP Threshold Sweep

|   threshold | return   | benchmark_return   | mdd    |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:-------|---------:|---------:|:-----------|:-----------------|
|          45 | 22.12%   | 13.94%             | -5.66% |     1.1  |       46 | 31.78%     | ok               |
|          40 | 20.24%   | 13.94%             | -7.32% |     1    |       62 | 34.94%     | ok               |
|          50 | 18.62%   | 13.94%             | -5.81% |     0.96 |       52 | 30.12%     | ok               |
|          30 | 17.77%   | 13.94%             | -8.04% |     0.84 |       61 | 40.60%     | ok               |
|          35 | 16.16%   | 13.94%             | -7.91% |     0.8  |       62 | 37.77%     | ok               |

## XLU Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 1.06%    | 18.97%             | -13.38% |     0.1  |       54 | 28.12%     | ok               |
|          45 | -0.05%   | 18.97%             | -14.33% |     0.04 |       58 | 29.28%     | ok               |
|          35 | -2.64%   | 18.97%             | -19.71% |    -0.08 |       68 | 36.27%     | ok               |
|          40 | -4.47%   | 18.97%             | -16.41% |    -0.19 |       72 | 32.28%     | ok               |
|          30 | -6.85%   | 18.97%             | -20.40% |    -0.27 |       73 | 39.77%     | ok               |

## XLV Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -21.59%  | 24.45%             | -24.31% |    -0.99 |       76 | 37.10%     | ok               |
|          45 | -20.28%  | 24.45%             | -23.51% |    -1.04 |       58 | 26.12%     | ok               |
|          25 | -22.90%  | 24.45%             | -25.57% |    -1.04 |       76 | 39.27%     | ok               |
|          15 | -24.32%  | 24.45%             | -27.45% |    -1.05 |       83 | 43.09%     | ok               |
|          50 | -20.29%  | 24.45%             | -23.94% |    -1.07 |       54 | 23.46%     | ok               |

## XLY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -9.25%   | 39.28%             | -19.88% |    -0.18 |       81 | 54.08%     | ok               |
|          50 | -8.84%   | 39.28%             | -12.94% |    -0.3  |       64 | 29.78%     | ok               |
|          20 | -13.57%  | 39.28%             | -23.29% |    -0.33 |       81 | 50.75%     | ok               |
|          30 | -12.55%  | 39.28%             | -23.49% |    -0.33 |       84 | 45.76%     | ok               |
|          35 | -15.09%  | 39.28%             | -25.33% |    -0.44 |       86 | 42.93%     | ok               |

## XOM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 9.81%    | 40.77%             | -19.90% |     0.32 |       59 | 38.27%     | ok               |
|          30 | 8.62%    | 40.77%             | -20.29% |     0.29 |       59 | 37.44%     | ok               |
|          50 | 3.48%    | 40.77%             | -21.35% |     0.17 |       40 | 29.28%     | ok               |
|          45 | -0.90%   | 40.77%             | -23.33% |     0.05 |       46 | 30.62%     | ok               |
|          40 | -2.36%   | 40.77%             | -21.45% |     0.01 |       56 | 33.94%     | ok               |

## XRP-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 1.86%    | -76.67%            | -34.08% |     0.21 |       76 | 43.87%     | ok               |
|          20 | -9.69%   | -76.67%            | -37.30% |     0.09 |       76 | 56.51%     | ok               |
|          15 | -14.00%  | -76.67%            | -38.27% |     0.05 |       79 | 61.30%     | ok               |
|          40 | -10.27%  | -76.67%            | -32.02% |     0.04 |       68 | 35.25%     | ok               |
|          30 | -16.93%  | -76.67%            | -34.26% |    -0.03 |       71 | 49.62%     | ok               |

## YFI-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -41.64%  | -75.08%            | -60.13% |    -0.45 |       79 | 47.89%     | ok               |
|          15 | -50.26%  | -75.08%            | -65.30% |    -0.56 |       85 | 58.43%     | ok               |
|          20 | -50.28%  | -75.08%            | -67.63% |    -0.61 |       81 | 52.68%     | ok               |
|          40 | -41.00%  | -75.08%            | -44.53% |    -0.63 |       60 | 28.74%     | ok               |
|          30 | -47.50%  | -75.08%            | -55.52% |    -0.66 |       74 | 41.95%     | ok               |

## ZEC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 182.08%  | 2137.35%           | -41.34% |     1.06 |       40 | 23.37%     | ok               |
|          45 | 179.58%  | 2137.35%           | -39.84% |     1.03 |       44 | 26.82%     | ok               |
|          40 | 111.95%  | 2137.35%           | -54.22% |     0.82 |       48 | 29.50%     | ok               |
|          35 | 82.99%   | 2137.35%           | -58.17% |     0.73 |       52 | 31.23%     | ok               |
|          30 | 69.17%   | 2137.35%           | -60.82% |     0.68 |       56 | 33.72%     | ok               |
