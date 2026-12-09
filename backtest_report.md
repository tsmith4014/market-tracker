# Market Tracker Backtest Report

_Generated: 2026-12-09T11:11:02+00:00_

## Data Sources

- Crypto: Kraken -> Coinbase -> CoinGecko OHLC -> CoinPaprika fallback chain.
- Stocks / ETFs / indices: Stooq -> Yahoo Finance fallback chain.
- Data rows are generated from real market APIs. Mock OHLCV rows are not generated.

## Data Freshness

- Rows: **92,833**
- Symbols: **161**
- Date range: **2024-07-18** to **2026-12-09**

## Latest Signals

| symbol     | date                |         close |   composite_score | signal   | data_source   |
|:-----------|:--------------------|--------------:|------------------:|:---------|:--------------|
| CMCSA      | 2026-12-08 00:00:00 |    27.31      |        58.8333    | LONG     | Yahoo Finance |
| DIS        | 2026-12-08 00:00:00 |   133.07      |        75.25      | LONG     | Yahoo Finance |
| DXY-INDEX  | 2026-12-09 00:00:00 |   104.758     |        70.9677    | LONG     | Yahoo Finance |
| IBM        | 2026-12-08 00:00:00 |   286.19      |        81         | LONG     | Yahoo Finance |
| TGT        | 2026-12-08 00:00:00 |   173.68      |        74.4167    | LONG     | Yahoo Finance |
| XBI        | 2026-12-08 00:00:00 |   157.57      |        62.5833    | LONG     | Yahoo Finance |
| AAPL       | 2026-12-08 00:00:00 |   354.05      |        30.5       | NEUTRAL  | Yahoo Finance |
| AAVE-USD   | 2026-12-09 00:00:00 |    88.8       |       -25         | NEUTRAL  | Kraken API    |
| ABBV       | 2026-12-08 00:00:00 |   290.91      |        21.3333    | NEUTRAL  | Yahoo Finance |
| ADA-USD    | 2026-12-09 00:00:00 |     0.128738  |       -22.6667    | NEUTRAL  | Kraken API    |
| AGG        | 2026-12-08 00:00:00 |    95.56      |       -32.4167    | NEUTRAL  | Yahoo Finance |
| ALGO-USD   | 2026-12-09 00:00:00 |     0.09643   |        39.1667    | NEUTRAL  | Kraken API    |
| AMAT       | 2026-12-08 00:00:00 |   316.38      |       -52.6667    | NEUTRAL  | Yahoo Finance |
| AMD        | 2026-12-08 00:00:00 |   418.96      |       -62         | NEUTRAL  | Yahoo Finance |
| AMGN       | 2026-12-08 00:00:00 |   481.12      |        65.3333    | NEUTRAL  | Yahoo Finance |
| AMZN       | 2026-12-08 00:00:00 |   259.43      |        37.5       | NEUTRAL  | Yahoo Finance |
| APT-USD    | 2026-12-09 00:00:00 |     0.3504    |       -23.5       | NEUTRAL  | Kraken API    |
| ARB-USD    | 2026-12-09 00:00:00 |     0.1008    |       -36.4167    | NEUTRAL  | Kraken API    |
| ARKK       | 2026-12-08 00:00:00 |    70.98      |        -6.58333   | NEUTRAL  | Yahoo Finance |
| AVAX-USD   | 2026-12-09 00:00:00 |     5.71      |       -20.6667    | NEUTRAL  | Kraken API    |
| AVGO       | 2026-12-08 00:00:00 |   312.04      |       -69         | NEUTRAL  | Yahoo Finance |
| BA         | 2026-12-08 00:00:00 |   163.92      |       -17.5833    | NEUTRAL  | Yahoo Finance |
| BCH-USD    | 2026-12-09 00:00:00 |   188.11      |       -35.9167    | NEUTRAL  | Kraken API    |
| BLK        | 2026-12-08 00:00:00 |  1135.08      |        -4.58333   | NEUTRAL  | Yahoo Finance |
| BND        | 2026-12-08 00:00:00 |    70.88      |       -30.6667    | NEUTRAL  | Yahoo Finance |
| BONK-USD   | 2026-12-09 00:00:00 |     1.889e-06 |       -37.9167    | NEUTRAL  | Kraken API    |
| CAT        | 2026-12-08 00:00:00 |   563.4       |       -44.5       | NEUTRAL  | Yahoo Finance |
| CL         | 2026-12-08 00:00:00 |    99.05      |        30.3333    | NEUTRAL  | Yahoo Finance |
| COP        | 2026-12-08 00:00:00 |   136.75      |       -19.1667    | NEUTRAL  | Yahoo Finance |
| COST       | 2026-12-08 00:00:00 |  1085.86      |        26.6667    | NEUTRAL  | Yahoo Finance |
| CRM        | 2026-12-08 00:00:00 |   183.38      |       -28.5833    | NEUTRAL  | Yahoo Finance |
| CSCO       | 2026-12-08 00:00:00 |   117.01      |        40         | NEUTRAL  | Yahoo Finance |
| CVX        | 2026-12-08 00:00:00 |   212.45      |        -2.41667   | NEUTRAL  | Yahoo Finance |
| DBC        | 2026-12-08 00:00:00 |    29.54      |       -25.5       | NEUTRAL  | Yahoo Finance |
| DE         | 2026-12-08 00:00:00 |   652.69      |         0.0833333 | NEUTRAL  | Yahoo Finance |
| DIA        | 2026-12-08 00:00:00 |   507.52      |        11.6667    | NEUTRAL  | Yahoo Finance |
| DOGE-USD   | 2026-12-09 00:00:00 |     0.0488888 |       -49.25      | NEUTRAL  | Kraken API    |
| EEM        | 2026-12-08 00:00:00 |    58.42      |       -20.5833    | NEUTRAL  | Yahoo Finance |
| EFA        | 2026-12-08 00:00:00 |   101.55      |         2.66667   | NEUTRAL  | Yahoo Finance |
| EOG        | 2026-12-08 00:00:00 |   149.72      |       -41.0833    | NEUTRAL  | Yahoo Finance |
| ETC-USD    | 2026-12-09 00:00:00 |     4.649     |       -68.5833    | NEUTRAL  | Kraken API    |
| ETH-USD    | 2026-12-09 00:00:00 |  1447.2       |       -21.5       | NEUTRAL  | Kraken API    |
| EWJ        | 2026-12-08 00:00:00 |    89.65      |       -17.3333    | NEUTRAL  | Yahoo Finance |
| FET-USD    | 2026-12-09 00:00:00 |     0.0816    |       -56.75      | NEUTRAL  | Kraken API    |
| GDX        | 2026-12-08 00:00:00 |    81.49      |        -5.08333   | NEUTRAL  | Yahoo Finance |
| GDXJ       | 2026-12-08 00:00:00 |    98.32      |        -7.08333   | NEUTRAL  | Yahoo Finance |
| GE         | 2026-12-08 00:00:00 |   334.71      |        37.75      | NEUTRAL  | Yahoo Finance |
| GLD        | 2026-12-08 00:00:00 |   344.61      |       -29.75      | NEUTRAL  | Yahoo Finance |
| GOOGL      | 2026-12-08 00:00:00 |   284.55      |       -32.5       | NEUTRAL  | Yahoo Finance |
| GRT-USD    | 2026-12-09 00:00:00 |     0.01462   |       -35.25      | NEUTRAL  | Kraken API    |
| HBAR-USD   | 2026-12-09 00:00:00 |     0.04749   |       -35.9167    | NEUTRAL  | Kraken API    |
| HD         | 2026-12-08 00:00:00 |   348.43      |        20.5       | NEUTRAL  | Yahoo Finance |
| HON        | 2026-12-08 00:00:00 |   231.7       |        53.8333    | NEUTRAL  | Yahoo Finance |
| IEF        | 2026-12-08 00:00:00 |    90.87      |       -30.6667    | NEUTRAL  | Yahoo Finance |
| IEMG       | 2026-12-08 00:00:00 |    71.34      |       -20.5833    | NEUTRAL  | Yahoo Finance |
| INJ-USD    | 2026-12-09 00:00:00 |     5.125     |       -51.25      | NEUTRAL  | Kraken API    |
| INTC       | 2026-12-08 00:00:00 |    55.35      |       -43.8333    | NEUTRAL  | Yahoo Finance |
| ITA        | 2026-12-08 00:00:00 |    72.5       |        19.3333    | NEUTRAL  | Yahoo Finance |
| IWM        | 2026-12-08 00:00:00 |   270.49      |       -11.8333    | NEUTRAL  | Yahoo Finance |
| JNJ        | 2026-12-08 00:00:00 |   267.84      |       -35.8333    | NEUTRAL  | Yahoo Finance |
| KO         | 2026-12-08 00:00:00 |    97.05      |        31.1667    | NEUTRAL  | Yahoo Finance |
| LDO-USD    | 2026-12-09 00:00:00 |     0.1914    |       -26.6667    | NEUTRAL  | Kraken API    |
| LIN        | 2026-12-08 00:00:00 |   517.4       |        -3         | NEUTRAL  | Yahoo Finance |
| LINK-USD   | 2026-12-09 00:00:00 |     7.304     |       -68.5833    | NEUTRAL  | Kraken API    |
| LLY        | 2026-12-08 00:00:00 |  1424.1       |        42.5       | NEUTRAL  | Yahoo Finance |
| LRCX       | 2026-12-08 00:00:00 |   188.97      |       -52.1667    | NEUTRAL  | Yahoo Finance |
| LTC-USD    | 2026-12-09 00:00:00 |    35.43      |       -55.9167    | NEUTRAL  | Kraken API    |
| MCD        | 2026-12-08 00:00:00 |   283.35      |        26.5       | NEUTRAL  | Yahoo Finance |
| META       | 2026-12-08 00:00:00 |   660.62      |        66.5833    | NEUTRAL  | Yahoo Finance |
| MPC        | 2026-12-08 00:00:00 |   362.08      |        10         | NEUTRAL  | Yahoo Finance |
| MRK        | 2026-12-08 00:00:00 |   143.85      |        45.3333    | NEUTRAL  | Yahoo Finance |
| MSFT       | 2026-12-08 00:00:00 |   476.88      |        -9.33333   | NEUTRAL  | Yahoo Finance |
| MU         | 2026-12-08 00:00:00 |   665.15      |       -54.1667    | NEUTRAL  | Yahoo Finance |
| NEAR-USD   | 2026-12-09 00:00:00 |     2.8084    |       -30.5833    | NEUTRAL  | Kraken API    |
| NEM        | 2026-12-08 00:00:00 |   111.36      |        25.6667    | NEUTRAL  | Yahoo Finance |
| NOW        | 2026-12-08 00:00:00 |    86.17      |       -14.75      | NEUTRAL  | Yahoo Finance |
| OP-USD     | 2026-12-09 00:00:00 |     0.06203   |       -23.5       | NEUTRAL  | Kraken API    |
| PEP        | 2026-12-08 00:00:00 |   137.1       |       -55.8333    | NEUTRAL  | Yahoo Finance |
| PEPE-USD   | 2026-12-09 00:00:00 |     3.669e-06 |         1.41667   | NEUTRAL  | Kraken API    |
| PFE        | 2026-12-08 00:00:00 |    28.73      |        54.1667    | NEUTRAL  | Yahoo Finance |
| PG         | 2026-12-08 00:00:00 |   177.08      |        59.8333    | NEUTRAL  | Yahoo Finance |
| PM         | 2026-12-08 00:00:00 |   188.61      |        19         | NEUTRAL  | Yahoo Finance |
| QCOM       | 2026-12-08 00:00:00 |   156.7       |       -52.5       | NEUTRAL  | Yahoo Finance |
| QQQ        | 2026-12-08 00:00:00 |   649.73      |       -38.25      | NEUTRAL  | Yahoo Finance |
| RTX        | 2026-12-08 00:00:00 |   203.59      |        57.5833    | NEUTRAL  | Yahoo Finance |
| SBUX       | 2026-12-08 00:00:00 |   108.55      |        17         | NEUTRAL  | Yahoo Finance |
| SCHW       | 2026-12-08 00:00:00 |    94.17      |         6.66667   | NEUTRAL  | Yahoo Finance |
| SHIB-USD   | 2026-12-09 00:00:00 |     3.313e-06 |       -19         | NEUTRAL  | Kraken API    |
| SHY        | 2026-12-08 00:00:00 |    81.24      |       -36.75      | NEUTRAL  | Yahoo Finance |
| SKY-USD    | 2026-12-09 00:00:00 |     0.04431   |       -22.0833    | NEUTRAL  | Kraken API    |
| SLB        | 2026-12-08 00:00:00 |    48.12      |       -22.25      | NEUTRAL  | Yahoo Finance |
| SOXX       | 2026-12-08 00:00:00 |   130.95      |       -48.1667    | NEUTRAL  | Yahoo Finance |
| T          | 2026-12-08 00:00:00 |    22.89      |        29.1667    | NEUTRAL  | Yahoo Finance |
| TIA-USD    | 2026-12-09 00:00:00 |     0.2429    |       -57.3333    | NEUTRAL  | Kraken API    |
| TLT        | 2026-12-08 00:00:00 |    80.38      |       -31.1667    | NEUTRAL  | Yahoo Finance |
| TMO        | 2026-12-08 00:00:00 |   714.15      |        62.8333    | NEUTRAL  | Yahoo Finance |
| TMUS       | 2026-12-08 00:00:00 |   165.34      |       -58.3333    | NEUTRAL  | Yahoo Finance |
| TSLA       | 2026-12-08 00:00:00 |   364.7       |       -42.0833    | NEUTRAL  | Yahoo Finance |
| TXN        | 2026-12-08 00:00:00 |   276.17      |       -26.5       | NEUTRAL  | Yahoo Finance |
| UNH        | 2026-12-08 00:00:00 |   361.58      |       -20.3333    | NEUTRAL  | Yahoo Finance |
| UPS        | 2026-12-08 00:00:00 |   114.55      |        63.1667    | NEUTRAL  | Yahoo Finance |
| USO        | 2026-12-08 00:00:00 |   137.17      |        -3.91667   | NEUTRAL  | Yahoo Finance |
| VEA        | 2026-12-08 00:00:00 |    67.81      |         2.66667   | NEUTRAL  | Yahoo Finance |
| VNQ        | 2026-12-08 00:00:00 |    95.93      |        37.75      | NEUTRAL  | Yahoo Finance |
| VTI        | 2026-12-08 00:00:00 |   357.76      |       -29.25      | NEUTRAL  | Yahoo Finance |
| VWO        | 2026-12-08 00:00:00 |    53.86      |       -27.25      | NEUTRAL  | Yahoo Finance |
| VZ         | 2026-12-08 00:00:00 |    49.03      |        47.1667    | NEUTRAL  | Yahoo Finance |
| WIF-USD    | 2026-12-09 00:00:00 |     0.1155    |       -38.4167    | NEUTRAL  | Kraken API    |
| WMT        | 2026-12-08 00:00:00 |   126.31      |       -12.8333    | NEUTRAL  | Yahoo Finance |
| XLB        | 2026-12-08 00:00:00 |    51.13      |        19.3333    | NEUTRAL  | Yahoo Finance |
| XLC        | 2026-12-08 00:00:00 |   111.77      |        58.0833    | NEUTRAL  | Yahoo Finance |
| XLE        | 2026-12-08 00:00:00 |    62.66      |         1.33333   | NEUTRAL  | Yahoo Finance |
| XLF        | 2026-12-08 00:00:00 |    56.37      |        -4.58333   | NEUTRAL  | Yahoo Finance |
| XLI        | 2026-12-08 00:00:00 |   166.77      |        -7.41667   | NEUTRAL  | Yahoo Finance |
| XLK        | 2026-12-08 00:00:00 |   159.55      |       -27         | NEUTRAL  | Yahoo Finance |
| XLP        | 2026-12-08 00:00:00 |    91.98      |        46.5       | NEUTRAL  | Yahoo Finance |
| XLU        | 2026-12-08 00:00:00 |    43.72      |        24.25      | NEUTRAL  | Yahoo Finance |
| XLV        | 2026-12-08 00:00:00 |   185.1       |        32         | NEUTRAL  | Yahoo Finance |
| XLY        | 2026-12-08 00:00:00 |   117.19      |        13.5       | NEUTRAL  | Yahoo Finance |
| XOM        | 2026-12-08 00:00:00 |   162.74      |        -2.16667   | NEUTRAL  | Yahoo Finance |
| YFI-USD    | 2026-12-09 00:00:00 |  1409.4       |       -22.6667    | NEUTRAL  | Kraken API    |
| ZEC-USD    | 2026-12-09 00:00:00 |   773.48      |       -21.75      | NEUTRAL  | Kraken API    |
| ADBE       | 2026-12-08 00:00:00 |   220.58      |       -37.25      | SHORT    | Yahoo Finance |
| ATOM-USD   | 2026-12-09 00:00:00 |     1.0034    |       -53.3333    | SHORT    | Kraken API    |
| BAC        | 2026-12-08 00:00:00 |    46.54      |       -56.6667    | SHORT    | Yahoo Finance |
| BITO       | 2026-12-08 00:00:00 |    12.58      |       -44.5833    | SHORT    | Yahoo Finance |
| BTC-USD    | 2026-12-09 00:00:00 | 48561.5       |       -45.8333    | SHORT    | Kraken API    |
| C          | 2026-12-08 00:00:00 |   113.36      |       -45         | SHORT    | Yahoo Finance |
| COMP-USD   | 2026-12-09 00:00:00 |    10.96      |       -57.8333    | SHORT    | Kraken API    |
| CRV-USD    | 2026-12-09 00:00:00 |     0.12795   |       -43.3333    | SHORT    | Kraken API    |
| DASH-USD   | 2026-12-09 00:00:00 |    28.874     |       -48.3333    | SHORT    | Kraken API    |
| DOT-USD    | 2026-12-09 00:00:00 |     0.5185    |       -45         | SHORT    | Kraken API    |
| FCX        | 2026-12-08 00:00:00 |    52.81      |       -31.75      | SHORT    | Yahoo Finance |
| FIL-USD    | 2026-12-09 00:00:00 |     0.3952    |       -48.3333    | SHORT    | Kraken API    |
| FXI        | 2026-12-08 00:00:00 |    31.37      |       -52.0833    | SHORT    | Yahoo Finance |
| GS         | 2026-12-08 00:00:00 |   806.23      |       -49.5833    | SHORT    | Yahoo Finance |
| HYG        | 2026-12-08 00:00:00 |    76.21      |       -44.25      | SHORT    | Yahoo Finance |
| IBIT       | 2026-12-08 00:00:00 |    26.85      |       -44.5833    | SHORT    | Yahoo Finance |
| ICP-USD    | 2026-12-09 00:00:00 |     1.57      |       -57.3333    | SHORT    | Kraken API    |
| INTU       | 2026-12-08 00:00:00 |   283         |       -44.5833    | SHORT    | Yahoo Finance |
| JPM        | 2026-12-08 00:00:00 |   311.53      |       -43.0833    | SHORT    | Yahoo Finance |
| MS         | 2026-12-08 00:00:00 |   168.5       |       -49.5833    | SHORT    | Yahoo Finance |
| NFLX       | 2026-12-08 00:00:00 |    59.46      |       -31.25      | SHORT    | Yahoo Finance |
| NKE        | 2026-12-08 00:00:00 |    34.38      |       -31.9167    | SHORT    | Yahoo Finance |
| NVDA       | 2026-12-08 00:00:00 |   129.86      |       -54.5833    | SHORT    | Yahoo Finance |
| ORCL       | 2026-12-08 00:00:00 |    97.18      |       -54.25      | SHORT    | Yahoo Finance |
| OXY        | 2026-12-08 00:00:00 |    54.42      |       -31.1667    | SHORT    | Yahoo Finance |
| POL-USD    | 2026-12-09 00:00:00 |     0.06057   |       -53.3333    | SHORT    | Kraken API    |
| RENDER-USD | 2026-12-09 00:00:00 |     1.069     |       -57.3333    | SHORT    | Kraken API    |
| SLV        | 2026-12-08 00:00:00 |    40.72      |       -31.75      | SHORT    | Yahoo Finance |
| SMH        | 2026-12-08 00:00:00 |   422.91      |       -34.9167    | SHORT    | Yahoo Finance |
| SNX-USD    | 2026-12-09 00:00:00 |     0.115     |       -55.6667    | SHORT    | Kraken API    |
| SOL-USD    | 2026-12-09 00:00:00 |    60.52      |       -54.25      | SHORT    | Kraken API    |
| SPY        | 2026-12-08 00:00:00 |   724.36      |       -31.25      | SHORT    | Yahoo Finance |
| SUSHI-USD  | 2026-12-09 00:00:00 |     0.1209    |       -57.3333    | SHORT    | Kraken API    |
| TRX-USD    | 2026-12-09 00:00:00 |     0.270368  |       -59.1667    | SHORT    | Kraken API    |
| UNI-USD    | 2026-12-09 00:00:00 |     3.841     |       -45         | SHORT    | Kraken API    |
| VIXY       | 2026-12-08 00:00:00 |    19.77      |       -31.3333    | SHORT    | Yahoo Finance |
| WFC        | 2026-12-08 00:00:00 |    79.4       |       -33.5833    | SHORT    | Yahoo Finance |
| XLM-USD    | 2026-12-09 00:00:00 |     0.122369  |       -33.5       | SHORT    | Kraken API    |
| XRP-USD    | 2026-12-09 00:00:00 |     0.80064   |       -49.6667    | SHORT    | Kraken API    |

## Edge Summary

- Symbols with trades: **161** of 161
- Beat buy-and-hold: **38.51%** of traded symbols
- Positive return: **35.40%** of traded symbols
- Median strategy return: **-7.39%** (benchmark **15.00%**)
- Median excess vs benchmark: **-20.40%**
- Median Sharpe: **-0.05**
- Median exposure: **45.09%**

> Edge is real only if both _beat buy-and-hold_ and _median excess_ are convincingly positive across many symbols. Treat a single high-return symbol as noise.

## Portfolio Backtest

Actual capital-allocation books (not per-symbol averages). Benchmarks: `equal_weight_buyhold` (whole tracked universe), `spy_buyhold` (100% SPY), and `sixty_forty` (60% SPY / 40% AGG). `high_conf_voltarget` inverse-vol-weights the HIGH-confidence book; `conviction_long_short` is market-neutral. Judge on **Sharpe** and **max_drawdown** out-of-sample, not raw return: a fully-invested long book wins on return in a bull market but carries all the risk.

| strategy              | scope         | ann_return   | ann_vol   |   sharpe | max_drawdown   | total_return   |   avg_gross_exposure |
|:----------------------|:--------------|:-------------|:----------|---------:|:---------------|:---------------|---------------------:|
| equal_weight_buyhold  | full          | 2.56%        | 28.00%    |     0.09 | -39.53%        | -4.08%         |                 1    |
| equal_weight_buyhold  | out_of_sample | 10.12%       | 26.25%    |     0.39 | -24.61%        | 7.37%          |                 1    |
| all_signals_ew        | full          | -11.35%      | 24.18%    |    -0.47 | -50.92%        | -35.16%        |                 1    |
| all_signals_ew        | out_of_sample | -6.44%       | 22.65%    |    -0.28 | -22.67%        | -9.13%         |                 1    |
| high_conf_ew          | full          | -7.85%       | 30.05%    |    -0.26 | -42.88%        | -31.22%        |                 0.89 |
| high_conf_ew          | out_of_sample | 2.18%        | 26.60%    |     0.08 | -27.61%        | -1.44%         |                 0.89 |
| high_conf_voltarget   | full          | -9.99%       | 26.59%    |    -0.38 | -38.63%        | -33.58%        |                 0.89 |
| high_conf_voltarget   | out_of_sample | -3.76%       | 21.52%    |    -0.17 | -26.59%        | -6.29%         |                 0.89 |
| conviction_long_short | full          | -18.45%      | 22.27%    |    -0.83 | -52.14%        | -47.06%        |                 0.96 |
| conviction_long_short | out_of_sample | -8.87%       | 18.61%    |    -0.48 | -21.15%        | -10.67%        |                 0.96 |
| spy_buyhold           | full          | 0.14%        | 14.21%    |     0.01 | -19.00%        | -2.58%         |                 0.79 |
| spy_buyhold           | out_of_sample | -7.29%       | 11.48%    |    -0.63 | -16.27%        | -8.10%         |                 0.79 |
| sixty_forty           | full          | -0.47%       | 8.87%     |    -0.05 | -12.06%        | -2.57%         |                 0.79 |
| sixty_forty           | out_of_sample | -6.09%       | 7.39%     |    -0.82 | -10.97%        | -6.55%         |                 0.79 |

## Walk-Forward Robustness

Each book measured across contiguous time folds (each a different regime). A book has durable edge only if `mean_sharpe` is positive, `min_sharpe` isn't deeply negative, and `pct_positive_folds` is high — a single great fold doesn't count. `fold_sharpes` lists each fold oldest-to-newest.

| strategy              |   n_folds |   mean_sharpe |   median_sharpe |   min_sharpe | pct_positive_folds   | mean_return   | fold_sharpes                 |
|:----------------------|----------:|--------------:|----------------:|-------------:|:---------------------|:--------------|:-----------------------------|
| equal_weight_buyhold  |         5 |          0.28 |            0.39 |        -0.85 | 80.00%               | -0.09%        | 1.01;0.73;-0.85;0.39;0.14    |
| all_signals_ew        |         5 |         -0.71 |           -0.7  |        -1.94 | 20.00%               | -8.07%        | -1.94;-1.06;-0.20;-0.70;0.34 |
| high_conf_ew          |         5 |         -0.28 |           -0.11 |        -1.9  | 40.00%               | -6.29%        | 0.35;-1.90;0.38;-0.11;-0.12  |
| high_conf_voltarget   |         5 |         -0.45 |           -0.2  |        -2.17 | 40.00%               | -7.13%        | 0.38;-2.17;0.36;-0.20;-0.63  |
| conviction_long_short |         5 |         -0.97 |           -0.97 |        -2.32 | 40.00%               | -11.26%       | -2.32;-0.97;0.06;-2.00;0.40  |
| spy_buyhold           |         5 |         -0.17 |           -0.09 |        -1.74 | 40.00%               | -0.28%        | 0.93;0.56;-0.51;-0.09;-1.74  |
| sixty_forty           |         5 |         -0.27 |           -0.4  |        -1.89 | 40.00%               | -0.41%        | 0.94;0.60;-0.58;-0.40;-1.89  |

## Strategy Comparison

Each decision rule backtested over the same data. `out_of_sample` is the most recent ~35% of each symbol's history (unseen tail). A rule has real edge only if `median_excess` and `beat_benchmark_pct` stay positive out-of-sample, not just full-sample.

| strategy        | scope         |   symbols | beat_benchmark_pct   | positive_pct   | median_return   | median_benchmark   | median_excess   |   median_sharpe |   total_trades |
|:----------------|:--------------|----------:|:---------------------|:---------------|:----------------|:-------------------|:----------------|----------------:|---------------:|
| trend           | full          |       161 | 38.51%               | 35.40%         | -7.39%          | 15.00%             | -20.40%         |           -0.05 |          11438 |
| trend           | out_of_sample |       161 | 48.45%               | 44.72%         | -1.06%          | -4.13%             | -0.77%          |           -0.03 |           3972 |
| mean_reversion  | full          |       159 | 42.77%               | 50.31%         | 0.07%           | 15.00%             | -13.82%         |            0.04 |           1280 |
| mean_reversion  | out_of_sample |       131 | 60.31%               | 58.02%         | 0.41%           | -4.37%             | 4.55%           |            0.54 |            442 |
| regime_adaptive | full          |       161 | 37.89%               | 34.78%         | -8.04%          | 15.00%             | -18.40%         |           -0.03 |          11705 |
| regime_adaptive | out_of_sample |       161 | 48.45%               | 45.34%         | -1.08%          | -4.13%             | -0.93%          |           -0.03 |           4079 |

## Signal Calibration

Realized forward return in the signal's direction, grouped by confidence. HIGH should outrank LOW for the confidence score to be meaningful.

| confidence_level   |   horizon |     n | mean_return   | median_return   | win_rate   |
|:-------------------|----------:|------:|:--------------|:----------------|:-----------|
| HIGH               |         5 |  7525 | 0.18%         | 0.07%           | 51.16%     |
| MEDIUM             |         5 | 29818 | 0.15%         | 0.09%           | 51.00%     |
| LOW                |         5 |  3740 | -0.13%        | -0.19%          | 48.24%     |
| ALL                |         5 | 41083 | 0.13%         | 0.06%           | 50.78%     |
| HIGH               |        10 |  7496 | 0.54%         | 0.12%           | 51.44%     |
| MEDIUM             |        10 | 29605 | 0.45%         | 0.16%           | 51.34%     |
| LOW                |        10 |  3706 | -0.18%        | -0.13%          | 48.87%     |
| ALL                |        10 | 40807 | 0.41%         | 0.13%           | 51.14%     |
| HIGH               |        20 |  7382 | 1.27%         | 0.31%           | 52.52%     |
| MEDIUM             |        20 | 28964 | 1.39%         | 0.73%           | 54.17%     |
| LOW                |        20 |  3619 | 0.20%         | -0.23%          | 48.85%     |
| ALL                |        20 | 39965 | 1.26%         | 0.58%           | 53.38%     |

## Backtest Summary

### Data Quality / Signal Availability

- **ok**: 161 symbols

| symbol     |   trades | return   | benchmark_return   | mdd     |   sharpe | exposure   | skipped_reason   |
|:-----------|---------:|:---------|:-------------------|:--------|---------:|:-----------|:-----------------|
| AAPL       |       67 | -12.03%  | 57.93%             | -20.65% |    -0.16 | 45.42%     | ok               |
| AAVE-USD   |       77 | -50.30%  | -69.12%            | -68.71% |    -0.43 | 43.87%     | ok               |
| ABBV       |       64 | -14.99%  | 69.98%             | -30.52% |    -0.27 | 48.92%     | ok               |
| ADA-USD    |       74 | -18.90%  | -78.02%            | -52.70% |    -0    | 48.08%     | ok               |
| ADBE       |       74 | -6.45%   | -60.39%            | -31.20% |     0.04 | 52.75%     | ok               |
| AGG        |       66 | -6.98%   | -2.74%             | -10.18% |    -1.05 | 35.11%     | ok               |
| ALGO-USD   |       78 | -16.97%  | -45.57%            | -42.57% |     0.06 | 41.95%     | ok               |
| AMAT       |       71 | -29.86%  | 45.36%             | -51.11% |    -0.16 | 50.25%     | ok               |
| AMD        |       52 | 41.00%   | 168.96%            | -38.64% |     0.56 | 35.77%     | ok               |
| AMGN       |       65 | -14.78%  | 45.37%             | -34.19% |    -0.24 | 52.08%     | ok               |
| AMZN       |       83 | -56.64%  | 41.19%             | -58.34% |    -1.64 | 38.44%     | ok               |
| APT-USD    |       72 | 12.32%   | -92.16%            | -56.73% |     0.37 | 44.06%     | ok               |
| ARB-USD    |       77 | -5.41%   | -69.85%            | -44.81% |     0.23 | 44.44%     | ok               |
| ARKK       |       87 | -31.72%  | 52.42%             | -36.50% |    -0.45 | 45.09%     | ok               |
| ATOM-USD   |       86 | -65.21%  | -75.41%            | -69.94% |    -1.09 | 46.74%     | ok               |
| AVAX-USD   |       66 | -39.48%  | -68.76%            | -50.48% |    -0.39 | 40.80%     | ok               |
| AVGO       |       66 | -13.26%  | 94.39%             | -44.82% |     0    | 37.94%     | ok               |
| BA         |       59 | 23.79%   | -9.05%             | -24.47% |     0.48 | 53.74%     | ok               |
| BAC        |       84 | -2.24%   | 8.21%              | -20.86% |     0.02 | 49.58%     | ok               |
| BCH-USD    |       82 | -18.08%  | -61.80%            | -54.04% |     0.01 | 48.66%     | ok               |
| BITO       |       81 | 16.14%   | -71.69%            | -37.32% |     0.35 | 42.43%     | ok               |
| BLK        |       79 | -13.48%  | 36.92%             | -26.90% |    -0.3  | 45.42%     | ok               |
| BND        |       74 | -8.33%   | -2.78%             | -11.46% |    -1.26 | 35.77%     | ok               |
| BONK-USD   |       70 | 21.92%   | -91.43%            | -45.22% |     0.44 | 45.40%     | ok               |
| BTC-USD    |       77 | 3.85%    | -55.54%            | -25.52% |     0.21 | 55.17%     | ok               |
| C          |       83 | -35.36%  | 74.70%             | -37.87% |    -0.78 | 46.26%     | ok               |
| CAT        |       72 | 33.37%   | 58.25%             | -19.26% |     0.57 | 52.41%     | ok               |
| CL         |       58 | 6.47%    | 0.55%              | -14.32% |     0.26 | 38.94%     | ok               |
| CMCSA      |       84 | -35.27%  | -27.40%            | -45.88% |    -0.82 | 45.76%     | ok               |
| COMP-USD   |       95 | -28.47%  | -73.49%            | -52.17% |    -0.08 | 48.08%     | ok               |
| COP        |       70 | -18.02%  | 17.27%             | -39.35% |    -0.24 | 44.43%     | ok               |
| COST       |       57 | 5.45%    | 29.37%             | -31.32% |     0.23 | 42.60%     | ok               |
| CRM        |       68 | -14.55%  | -25.86%            | -35.16% |    -0.09 | 48.59%     | ok               |
| CRV-USD    |       64 | 166.67%  | -74.45%            | -39.49% |     1.17 | 37.93%     | ok               |
| CSCO       |       63 | 2.35%    | 143.57%            | -29.91% |     0.16 | 51.58%     | ok               |
| CVX        |       73 | -15.48%  | 31.17%             | -26.75% |    -0.33 | 44.59%     | ok               |
| DASH-USD   |       59 | -10.13%  | 44.18%             | -64.43% |     0.32 | 30.08%     | ok               |
| DBC        |       66 | -8.70%   | 29.05%             | -24.10% |    -0.22 | 37.27%     | ok               |
| DE         |       76 | -10.13%  | 71.47%             | -19.70% |    -0.12 | 42.93%     | ok               |
| DIA        |       74 | -14.39%  | 24.78%             | -16.65% |    -0.79 | 40.93%     | ok               |
| DIS        |       60 | 16.93%   | 37.48%             | -27.81% |     0.43 | 48.92%     | ok               |
| DOGE-USD   |       69 | -31.42%  | -71.58%            | -64.54% |    -0.18 | 47.13%     | ok               |
| DOT-USD    |       80 | -49.78%  | -84.73%            | -63.18% |    -0.43 | 43.10%     | ok               |
| DXY-INDEX  |       40 | 0.47%    | -3.29%             | -5.13%  |     0.1  | 33.55%     | ok               |
| EEM        |       70 | -6.86%   | 35.36%             | -23.19% |    -0.11 | 41.76%     | ok               |
| EFA        |       66 | -12.69%  | 26.91%             | -13.66% |    -0.54 | 37.77%     | ok               |
| EOG        |       75 | -33.47%  | 13.23%             | -45.75% |    -0.74 | 42.60%     | ok               |
| ETC-USD    |       56 | 8.93%    | -72.05%            | -45.54% |     0.29 | 37.93%     | ok               |
| ETH-USD    |       65 | 132.55%  | -43.74%            | -30.11% |     1.21 | 50.38%     | ok               |
| EWJ        |       70 | -28.50%  | 27.34%             | -29.16% |    -0.97 | 38.10%     | ok               |
| FCX        |       69 | -20.02%  | 15.00%             | -46.21% |    -0.11 | 48.25%     | ok               |
| FET-USD    |       81 | -34.58%  | -88.02%            | -66.52% |    -0.09 | 46.93%     | ok               |
| FIL-USD    |       63 | 4.85%    | -82.75%            | -59.25% |     0.28 | 39.27%     | ok               |
| FXI        |       48 | -1.35%   | 20.61%             | -23.91% |     0.05 | 32.61%     | ok               |
| GDX        |       68 | -6.57%   | 115.18%            | -34.29% |     0.04 | 44.43%     | ok               |
| GDXJ       |       72 | -30.56%  | 110.85%            | -37.37% |    -0.33 | 44.09%     | ok               |
| GE         |       89 | -22.74%  | 110.79%            | -33.43% |    -0.34 | 50.75%     | ok               |
| GLD        |       54 | 5.87%    | 52.63%             | -19.12% |     0.22 | 46.92%     | ok               |
| GOOGL      |       57 | 65.80%   | 60.14%             | -15.14% |     1.03 | 48.09%     | ok               |
| GRT-USD    |       69 | 88.49%   | -82.74%            | -33.58% |     0.88 | 45.02%     | ok               |
| GS         |       68 | 15.91%   | 65.82%             | -13.34% |     0.42 | 47.92%     | ok               |
| HBAR-USD   |       46 | -42.29%  | -53.95%            | -56.47% |    -0.64 | 41.38%     | ok               |
| HD         |       63 | 11.55%   | -4.82%             | -17.15% |     0.35 | 45.76%     | ok               |
| HON        |       84 | -27.46%  | 7.69%              | -33.05% |    -0.7  | 51.41%     | ok               |
| HYG        |       87 | -7.04%   | -2.34%             | -10.45% |    -0.79 | 39.27%     | ok               |
| IBIT       |       46 | 98.37%   | -29.36%            | -18.95% |     1.17 | 37.66%     | ok               |
| IBM        |       77 | -21.19%  | 54.51%             | -51.45% |    -0.2  | 50.08%     | ok               |
| ICP-USD    |       72 | -4.89%   | -67.55%            | -46.03% |     0.22 | 38.89%     | ok               |
| IEF        |       78 | -10.88%  | -4.23%             | -12.74% |    -1.43 | 35.44%     | ok               |
| IEMG       |       66 | -5.12%   | 31.65%             | -25.12% |    -0.07 | 41.93%     | ok               |
| INJ-USD    |       53 | -1.20%   | -51.78%            | -61.81% |     0.24 | 38.89%     | ok               |
| INTC       |       76 | 44.38%   | 58.73%             | -60.60% |     0.55 | 50.42%     | ok               |
| INTU       |       73 | -11.33%  | -55.61%            | -34.49% |    -0.05 | 46.42%     | ok               |
| ITA        |       72 | -0.37%   | 61.41%             | -23.02% |     0.07 | 46.42%     | ok               |
| IWM        |       56 | 14.32%   | 24.11%             | -8.62%  |     0.56 | 33.94%     | ok               |
| JNJ        |       64 | 8.54%    | 72.33%             | -17.51% |     0.34 | 47.75%     | ok               |
| JPM        |       81 | -29.17%  | 48.36%             | -32.85% |    -0.88 | 44.93%     | ok               |
| KO         |       54 | 24.52%   | 48.87%             | -8.64%  |     0.83 | 40.27%     | ok               |
| LDO-USD    |       66 | 120.52%  | -74.17%            | -46.85% |     0.96 | 50.96%     | ok               |
| LIN        |       72 | -5.95%   | 16.00%             | -20.61% |    -0.14 | 41.93%     | ok               |
| LINK-USD   |       72 | 15.18%   | -45.91%            | -35.01% |     0.37 | 43.87%     | ok               |
| LLY        |       80 | -36.64%  | 67.76%             | -53.42% |    -0.59 | 47.75%     | ok               |
| LRCX       |       82 | -11.22%  | 98.37%             | -54.32% |     0.1  | 45.59%     | ok               |
| LTC-USD    |       65 | 36.62%   | -59.45%            | -30.78% |     0.58 | 50.38%     | ok               |
| MCD        |       77 | 5.71%    | 9.18%              | -22.20% |     0.25 | 41.93%     | ok               |
| META       |       72 | -37.85%  | 38.83%             | -44.69% |    -0.62 | 48.42%     | ok               |
| MPC        |       70 | 11.57%   | 120.08%            | -33.74% |     0.31 | 53.41%     | ok               |
| MRK        |       67 | -25.76%  | 15.77%             | -35.95% |    -0.51 | 43.93%     | ok               |
| MS         |       73 | -6.68%   | 60.77%             | -27.79% |    -0.07 | 47.59%     | ok               |
| MSFT       |       81 | -30.06%  | 8.29%              | -36.69% |    -0.68 | 49.25%     | ok               |
| MU         |       55 | 77.31%   | 466.33%            | -64.76% |     0.72 | 51.08%     | ok               |
| NEAR-USD   |       69 | 110.62%  | 28.71%             | -47.03% |     0.9  | 44.06%     | ok               |
| NEM        |       76 | -37.54%  | 134.39%            | -41.53% |    -0.49 | 48.42%     | ok               |
| NFLX       |       84 | -3.98%   | -7.53%             | -27.17% |     0.02 | 49.25%     | ok               |
| NKE        |       89 | -50.41%  | -52.50%            | -54.61% |    -0.92 | 45.76%     | ok               |
| NOW        |       75 | 0.47%    | -41.68%            | -42.66% |     0.21 | 50.75%     | ok               |
| NVDA       |       79 | -13.20%  | 9.03%              | -47.95% |     0.06 | 55.97%     | ok               |
| OP-USD     |       66 | 7.85%    | -88.54%            | -57.54% |     0.31 | 37.36%     | ok               |
| ORCL       |       60 | 76.38%   | -29.60%            | -33.21% |     0.75 | 48.75%     | ok               |
| OXY        |       63 | 6.11%    | -14.61%            | -28.48% |     0.23 | 44.43%     | ok               |
| PEP        |       74 | 0.59%    | -19.53%            | -21.35% |     0.09 | 46.26%     | ok               |
| PEPE-USD   |       77 | -42.28%  | -63.41%            | -69.21% |    -0.17 | 49.43%     | ok               |
| PFE        |       79 | -33.58%  | -3.30%             | -42.77% |    -1.02 | 37.60%     | ok               |
| PG         |       57 | -12.30%  | 5.13%              | -23.32% |    -0.38 | 39.10%     | ok               |
| PM         |       79 | -11.56%  | 75.52%             | -38.30% |    -0.18 | 47.25%     | ok               |
| POL-USD    |       83 | 37.44%   | -67.02%            | -45.53% |     0.56 | 50.96%     | ok               |
| QCOM       |       77 | -35.78%  | -18.16%            | -50.90% |    -0.37 | 40.10%     | ok               |
| QQQ        |       72 | -2.89%   | 35.50%             | -15.84% |     0.01 | 42.10%     | ok               |
| RENDER-USD |       94 | -36.20%  | -66.89%            | -56.14% |    -0.16 | 46.74%     | ok               |
| RTX        |       73 | 19.11%   | 96.06%             | -16.99% |     0.48 | 52.75%     | ok               |
| SBUX       |       68 | -11.24%  | 46.31%             | -29.22% |    -0.14 | 39.93%     | ok               |
| SCHW       |       82 | -21.67%  | 51.23%             | -31.92% |    -0.48 | 48.25%     | ok               |
| SHIB-USD   |       77 | -25.86%  | -71.99%            | -46.16% |    -0.17 | 53.07%     | ok               |
| SHY        |       54 | -2.08%   | -0.88%             | -3.47%  |    -0.69 | 38.60%     | ok               |
| SKY-USD    |       89 | -44.64%  | -44.40%            | -63.60% |    -0.48 | 47.32%     | ok               |
| SLB        |       72 | -39.10%  | -1.23%             | -54.52% |    -0.74 | 48.92%     | ok               |
| SLV        |       64 | 51.94%   | 49.71%             | -36.45% |     0.69 | 44.26%     | ok               |
| SMH        |       52 | 43.46%   | 65.50%             | -33.97% |     0.66 | 42.60%     | ok               |
| SNX-USD    |       60 | -11.49%  | -79.75%            | -50.74% |     0.07 | 34.87%     | ok               |
| SOL-USD    |       70 | 16.76%   | -60.16%            | -44.99% |     0.39 | 60.34%     | ok               |
| SOXX       |       60 | 40.67%   | 61.07%             | -40.14% |     0.61 | 41.76%     | ok               |
| SPY        |       67 | -9.29%   | 31.07%             | -16.47% |    -0.28 | 45.09%     | ok               |
| SUSHI-USD  |       91 | -58.21%  | -80.02%            | -78.98% |    -0.61 | 46.36%     | ok               |
| T          |       70 | 48.51%   | 19.53%             | -17.01% |     0.89 | 56.41%     | ok               |
| TGT        |       62 | -2.92%   | 14.20%             | -32.37% |     0.04 | 39.77%     | ok               |
| TIA-USD    |       85 | -44.16%  | -84.99%            | -73.30% |    -0.22 | 43.10%     | ok               |
| TLT        |       78 | -23.82%  | -14.00%            | -25.55% |    -1.7  | 37.27%     | ok               |
| TMO        |       63 | 46.18%   | 32.10%             | -18.85% |     0.84 | 55.07%     | ok               |
| TMUS       |       74 | -5.56%   | -9.30%             | -33.05% |    -0.02 | 45.92%     | ok               |
| TRX-USD    |       58 | 32.91%   | -5.80%             | -21.53% |     0.89 | 52.30%     | ok               |
| TSLA       |       76 | -50.70%  | 46.33%             | -57.75% |    -0.54 | 39.43%     | ok               |
| TXN        |       83 | -31.54%  | 34.15%             | -46.56% |    -0.38 | 48.09%     | ok               |
| UNH        |       72 | 26.42%   | -35.93%            | -25.54% |     0.48 | 48.25%     | ok               |
| UNI-USD    |       80 | 13.42%   | -48.22%            | -60.31% |     0.39 | 52.30%     | ok               |
| UPS        |       73 | -33.71%  | -20.87%            | -41.37% |    -0.61 | 45.42%     | ok               |
| USO        |       69 | -7.39%   | 71.68%             | -38.38% |     0.04 | 32.45%     | ok               |
| VEA        |       66 | -6.99%   | 33.96%             | -17.88% |    -0.25 | 40.93%     | ok               |
| VIXY       |      102 | -85.02%  | -54.86%            | -91.74% |    -1.15 | 32.45%     | ok               |
| VNQ        |       70 | -18.72%  | 7.85%              | -24.66% |    -0.77 | 39.93%     | ok               |
| VTI        |       73 | -18.08%  | 31.16%             | -20.96% |    -0.64 | 45.42%     | ok               |
| VWO        |       82 | -16.65%  | 21.42%             | -25.04% |    -0.53 | 40.77%     | ok               |
| VZ         |       84 | -26.28%  | 16.54%             | -31.67% |    -0.79 | 42.93%     | ok               |
| WFC        |       88 | -23.80%  | 34.03%             | -32.74% |    -0.44 | 47.09%     | ok               |
| WIF-USD    |       67 | -10.36%  | -86.85%            | -57.19% |     0.19 | 45.79%     | ok               |
| WMT        |       69 | 6.29%    | 78.35%             | -25.96% |     0.24 | 48.42%     | ok               |
| XBI        |       62 | -6.78%   | 61.54%             | -21.53% |    -0.1  | 36.94%     | ok               |
| XLB        |       66 | -11.70%  | 12.47%             | -22.10% |    -0.36 | 35.27%     | ok               |
| XLC        |       61 | 0.51%    | 30.74%             | -12.33% |     0.08 | 46.76%     | ok               |
| XLE        |       73 | 4.62%    | 34.19%             | -28.77% |     0.2  | 48.92%     | ok               |
| XLF        |       80 | -15.65%  | 30.21%             | -23.61% |    -0.55 | 48.59%     | ok               |
| XLI        |       82 | -12.33%  | 32.82%             | -20.11% |    -0.47 | 41.93%     | ok               |
| XLK        |       48 | 28.02%   | 42.21%             | -19.09% |     0.61 | 43.76%     | ok               |
| XLM-USD    |       71 | 2.19%    | -51.12%            | -54.74% |     0.25 | 50.57%     | ok               |
| XLP        |       61 | 17.17%   | 17.40%             | -8.04%  |     0.8  | 42.60%     | ok               |
| XLU        |       75 | -3.25%   | 24.83%             | -20.87% |    -0.09 | 41.76%     | ok               |
| XLV        |       76 | -22.15%  | 25.82%             | -23.11% |    -0.99 | 38.44%     | ok               |
| XLY        |       84 | -11.84%  | 23.68%             | -22.28% |    -0.29 | 46.59%     | ok               |
| XOM        |       59 | 4.26%    | 36.99%             | -20.29% |     0.19 | 37.44%     | ok               |
| XRP-USD    |       72 | -0.26%   | -64.77%            | -33.93% |     0.19 | 38.31%     | ok               |
| YFI-USD    |       76 | -46.16%  | -73.02%            | -55.00% |    -0.62 | 43.10%     | ok               |
| ZEC-USD    |       54 | 89.56%   | 1867.14%           | -56.50% |     0.75 | 34.87%     | ok               |

## AAPL Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -6.53%   | 57.93%             | -21.71% |    -0.02 |       76 | 50.25%     | ok               |
|          15 | -10.66%  | 57.93%             | -23.82% |    -0.1  |       85 | 57.74%     | ok               |
|          30 | -12.03%  | 57.93%             | -20.65% |    -0.16 |       67 | 45.42%     | ok               |
|          35 | -13.30%  | 57.93%             | -22.04% |    -0.2  |       67 | 44.09%     | ok               |
|          25 | -15.59%  | 57.93%             | -22.37% |    -0.24 |       77 | 47.59%     | ok               |

## AAVE-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -16.65%  | -69.12%            | -48.55% |     0.04 |       55 | 37.16%     | ok               |
|          50 | -12.33%  | -69.12%            | -48.22% |     0.03 |       48 | 23.75%     | ok               |
|          15 | -29.83%  | -69.12%            | -59.83% |    -0.02 |       80 | 57.66%     | ok               |
|          35 | -24.52%  | -69.12%            | -53.27% |    -0.05 |       65 | 41.38%     | ok               |
|          45 | -22.78%  | -69.12%            | -51.75% |    -0.08 |       58 | 31.42%     | ok               |

## ABBV Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -5.62%   | 69.98%             | -28.42% |    -0.06 |       52 | 37.44%     | ok               |
|          20 | -11.22%  | 69.98%             | -28.73% |    -0.16 |       58 | 52.08%     | ok               |
|          25 | -11.32%  | 69.98%             | -30.04% |    -0.17 |       61 | 50.58%     | ok               |
|          30 | -14.99%  | 69.98%             | -30.52% |    -0.27 |       64 | 48.92%     | ok               |
|          40 | -14.10%  | 69.98%             | -27.36% |    -0.27 |       66 | 42.26%     | ok               |

## ADA-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 23.74%   | -78.02%            | -47.27% |     0.46 |       67 | 64.37%     | ok               |
|          50 | 0.52%    | -78.02%            | -32.15% |     0.18 |       48 | 23.75%     | ok               |
|          35 | -3.89%   | -78.02%            | -44.07% |     0.17 |       64 | 42.15%     | ok               |
|          20 | -14.95%  | -78.02%            | -53.45% |     0.12 |       85 | 57.85%     | ok               |
|          40 | -8.35%   | -78.02%            | -40.39% |     0.1  |       60 | 37.36%     | ok               |

## ADBE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 12.89%   | -60.39%            | -29.07% |     0.32 |       58 | 56.91%     | ok               |
|          20 | -1.90%   | -60.39%            | -31.52% |     0.12 |       64 | 59.90%     | ok               |
|          15 | -6.16%   | -60.39%            | -34.98% |     0.06 |       69 | 61.90%     | ok               |
|          30 | -6.45%   | -60.39%            | -31.20% |     0.04 |       74 | 52.75%     | ok               |
|          35 | -11.01%  | -60.39%            | -34.68% |    -0.06 |       75 | 44.93%     | ok               |

## AGG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -6.98%   | -2.74%             | -10.18% |    -1.05 |       66 | 35.11%     | ok               |
|          45 | -6.68%   | -2.74%             | -9.25%  |    -1.19 |       60 | 25.96%     | ok               |
|          35 | -8.10%   | -2.74%             | -10.95% |    -1.26 |       64 | 33.11%     | ok               |
|          50 | -6.15%   | -2.74%             | -8.22%  |    -1.36 |       64 | 19.13%     | ok               |
|          25 | -9.58%   | -2.74%             | -12.68% |    -1.42 |       78 | 38.10%     | ok               |

## ALGO-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -7.97%   | -45.57%            | -43.72% |     0.17 |       80 | 46.74%     | ok               |
|          30 | -16.97%  | -45.57%            | -42.57% |     0.06 |       78 | 41.95%     | ok               |
|          15 | -28.47%  | -45.57%            | -50.46% |    -0.05 |       80 | 53.07%     | ok               |
|          20 | -29.03%  | -45.57%            | -50.52% |    -0.07 |       79 | 49.62%     | ok               |
|          35 | -41.78%  | -45.57%            | -52.80% |    -0.36 |       70 | 36.40%     | ok               |

## AMAT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -23.81%  | 45.36%             | -52.01% |    -0.05 |       74 | 59.57%     | ok               |
|          30 | -29.86%  | 45.36%             | -51.11% |    -0.16 |       71 | 50.25%     | ok               |
|          35 | -31.45%  | 45.36%             | -48.31% |    -0.2  |       71 | 47.59%     | ok               |
|          20 | -39.38%  | 45.36%             | -53.80% |    -0.29 |       78 | 55.57%     | ok               |
|          25 | -39.94%  | 45.36%             | -54.08% |    -0.31 |       73 | 53.08%     | ok               |

## AMD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 59.85%   | 168.96%            | -37.12% |     0.7  |       50 | 30.95%     | ok               |
|          40 | 41.00%   | 168.96%            | -38.64% |     0.56 |       52 | 35.77%     | ok               |
|          35 | 29.30%   | 168.96%            | -38.64% |     0.47 |       60 | 37.27%     | ok               |
|          45 | 27.59%   | 168.96%            | -41.18% |     0.46 |       56 | 33.78%     | ok               |
|          30 | 9.85%    | 168.96%            | -45.67% |     0.31 |       63 | 39.93%     | ok               |

## AMGN Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -5.60%   | 45.37%             | -26.89% |    -0.01 |       64 | 57.40%     | ok               |
|          15 | -14.22%  | 45.37%             | -28.21% |    -0.19 |       63 | 61.73%     | ok               |
|          35 | -12.63%  | 45.37%             | -31.29% |    -0.19 |       67 | 48.75%     | ok               |
|          30 | -14.78%  | 45.37%             | -34.19% |    -0.24 |       65 | 52.08%     | ok               |
|          50 | -11.45%  | 45.37%             | -23.21% |    -0.24 |       54 | 32.61%     | ok               |

## AMZN Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -28.76%  | 41.19%             | -31.58% |    -0.89 |       54 | 28.12%     | ok               |
|          50 | -31.57%  | 41.19%             | -33.63% |    -1.16 |       48 | 20.97%     | ok               |
|          45 | -36.72%  | 41.19%             | -38.23% |    -1.32 |       54 | 24.46%     | ok               |
|          35 | -51.27%  | 41.19%             | -53.18% |    -1.5  |       75 | 32.61%     | ok               |
|          30 | -56.64%  | 41.19%             | -58.34% |    -1.64 |       83 | 38.44%     | ok               |

## APT-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 42.34%   | -92.16%            | -31.21% |     0.71 |       46 | 18.97%     | ok               |
|          20 | 49.60%   | -92.16%            | -56.22% |     0.63 |       84 | 55.75%     | ok               |
|          35 | 20.85%   | -92.16%            | -49.10% |     0.44 |       72 | 39.66%     | ok               |
|          30 | 12.32%   | -92.16%            | -56.73% |     0.37 |       72 | 44.06%     | ok               |
|          15 | 7.84%    | -92.16%            | -58.22% |     0.37 |       79 | 62.07%     | ok               |

## ARB-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 81.92%   | -69.85%            | -35.02% |     0.81 |       56 | 27.01%     | ok               |
|          50 | 53.77%   | -69.85%            | -35.02% |     0.65 |       48 | 19.73%     | ok               |
|          40 | 44.45%   | -69.85%            | -38.69% |     0.59 |       57 | 34.48%     | ok               |
|          35 | 36.49%   | -69.85%            | -40.80% |     0.54 |       73 | 39.08%     | ok               |
|          15 | 33.14%   | -69.85%            | -61.26% |     0.53 |       95 | 61.11%     | ok               |

## ARKK Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -16.48%  | 52.42%             | -37.76% |    -0.09 |       92 | 55.91%     | ok               |
|          20 | -22.62%  | 52.42%             | -35.46% |    -0.22 |       89 | 51.08%     | ok               |
|          30 | -31.72%  | 52.42%             | -36.50% |    -0.45 |       87 | 45.09%     | ok               |
|          35 | -35.63%  | 52.42%             | -40.67% |    -0.59 |       94 | 41.43%     | ok               |
|          25 | -39.05%  | 52.42%             | -43.32% |    -0.61 |       97 | 47.42%     | ok               |

## ATOM-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -27.54%  | -75.41%            | -54.86% |    -0.1  |       76 | 67.43%     | ok               |
|          20 | -43.48%  | -75.41%            | -60.83% |    -0.39 |       92 | 58.81%     | ok               |
|          25 | -55.40%  | -75.41%            | -61.46% |    -0.73 |       88 | 52.87%     | ok               |
|          45 | -54.59%  | -75.41%            | -60.34% |    -0.9  |       68 | 31.42%     | ok               |
|          40 | -56.95%  | -75.41%            | -62.80% |    -0.93 |       68 | 36.02%     | ok               |

## AVAX-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 55.97%   | -68.76%            | -22.06% |     0.88 |       34 | 17.82%     | ok               |
|          15 | 10.90%   | -68.76%            | -43.91% |     0.34 |       73 | 53.26%     | ok               |
|          40 | 9.61%    | -68.76%            | -26.35% |     0.3  |       42 | 28.54%     | ok               |
|          45 | 5.92%    | -68.76%            | -28.62% |     0.24 |       38 | 24.33%     | ok               |
|          35 | -1.80%   | -68.76%            | -33.05% |     0.16 |       54 | 35.06%     | ok               |

## AVGO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -13.26%  | 94.39%             | -44.82% |     0    |       66 | 37.94%     | ok               |
|          25 | -14.26%  | 94.39%             | -45.43% |    -0.01 |       70 | 40.77%     | ok               |
|          20 | -20.90%  | 94.39%             | -45.94% |    -0.08 |       79 | 44.59%     | ok               |
|          50 | -19.45%  | 94.39%             | -44.23% |    -0.12 |       56 | 26.12%     | ok               |
|          35 | -21.65%  | 94.39%             | -48.57% |    -0.13 |       76 | 35.11%     | ok               |

## BA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 44.54%   | -9.05%             | -18.09% |     0.75 |       62 | 50.08%     | ok               |
|          50 | 26.91%   | -9.05%             | -13.34% |     0.64 |       50 | 36.11%     | ok               |
|          25 | 34.16%   | -9.05%             | -26.02% |     0.6  |       61 | 57.07%     | ok               |
|          40 | 27.00%   | -9.05%             | -23.87% |     0.56 |       52 | 45.09%     | ok               |
|          20 | 25.08%   | -9.05%             | -26.02% |     0.49 |       65 | 60.40%     | ok               |

## BAC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 5.85%    | 8.21%              | -20.60% |     0.24 |       74 | 44.76%     | ok               |
|          20 | 5.29%    | 8.21%              | -16.89% |     0.21 |       88 | 56.07%     | ok               |
|          45 | 2.49%    | 8.21%              | -13.44% |     0.14 |       56 | 34.11%     | ok               |
|          50 | 1.55%    | 8.21%              | -10.04% |     0.11 |       54 | 31.11%     | ok               |
|          15 | -0.70%   | 8.21%              | -20.55% |     0.08 |       95 | 62.06%     | ok               |

## BCH-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 11.37%   | -61.80%            | -45.51% |     0.34 |       80 | 57.85%     | ok               |
|          20 | 0.49%    | -61.80%            | -45.82% |     0.24 |       74 | 54.21%     | ok               |
|          25 | -13.72%  | -61.80%            | -51.26% |     0.08 |       78 | 50.57%     | ok               |
|          35 | -13.16%  | -61.80%            | -57.75% |     0.07 |       72 | 44.83%     | ok               |
|          30 | -18.08%  | -61.80%            | -54.04% |     0.01 |       82 | 48.66%     | ok               |

## BITO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 31.16%   | -71.69%            | -32.05% |     0.53 |       54 | 28.79%     | ok               |
|          50 | 16.69%   | -71.69%            | -31.98% |     0.37 |       56 | 25.62%     | ok               |
|          30 | 16.14%   | -71.69%            | -37.32% |     0.35 |       81 | 42.43%     | ok               |
|          35 | 14.03%   | -71.69%            | -40.31% |     0.33 |       72 | 38.10%     | ok               |
|          40 | 13.50%   | -71.69%            | -40.13% |     0.32 |       66 | 33.28%     | ok               |

## BLK Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | -4.26%   | 36.92%             | -20.79% |    -0.04 |       86 | 40.93%     | ok               |
|          20 | -11.01%  | 36.92%             | -21.59% |    -0.2  |       82 | 50.75%     | ok               |
|          25 | -11.17%  | 36.92%             | -24.62% |    -0.22 |       75 | 48.09%     | ok               |
|          40 | -11.45%  | 36.92%             | -22.83% |    -0.28 |       76 | 36.27%     | ok               |
|          30 | -13.48%  | 36.92%             | -26.90% |    -0.3  |       79 | 45.42%     | ok               |

## BND Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -8.33%   | -2.78%             | -11.46% |    -1.26 |       74 | 35.77%     | ok               |
|          20 | -8.91%   | -2.78%             | -11.83% |    -1.27 |       74 | 41.60%     | ok               |
|          40 | -8.00%   | -2.78%             | -11.58% |    -1.32 |       66 | 31.11%     | ok               |
|          25 | -9.04%   | -2.78%             | -12.29% |    -1.34 |       78 | 38.94%     | ok               |
|          35 | -8.99%   | -2.78%             | -12.18% |    -1.4  |       72 | 33.94%     | ok               |

## BONK-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 115.96%  | -91.43%            | -35.57% |     1.07 |       42 | 19.73%     | ok               |
|          45 | 43.00%   | -91.43%            | -42.36% |     0.6  |       62 | 25.86%     | ok               |
|          40 | 37.83%   | -91.43%            | -50.07% |     0.55 |       56 | 35.44%     | ok               |
|          15 | 30.91%   | -91.43%            | -63.45% |     0.52 |       63 | 61.11%     | ok               |
|          35 | 30.76%   | -91.43%            | -51.78% |     0.5  |       58 | 40.80%     | ok               |

## BTC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 58.22%   | -55.54%            | -21.12% |     0.97 |       60 | 44.44%     | ok               |
|          40 | 51.24%   | -55.54%            | -17.26% |     0.92 |       48 | 37.93%     | ok               |
|          45 | 35.89%   | -55.54%            | -13.79% |     0.75 |       40 | 32.95%     | ok               |
|          30 | 23.76%   | -55.54%            | -22.34% |     0.5  |       72 | 50.38%     | ok               |
|          15 | 19.10%   | -55.54%            | -29.40% |     0.42 |       83 | 68.58%     | ok               |

## C Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -15.27%  | 74.70%             | -19.83% |    -0.4  |       68 | 29.28%     | ok               |
|          45 | -24.16%  | 74.70%             | -27.15% |    -0.65 |       78 | 34.61%     | ok               |
|          40 | -26.96%  | 74.70%             | -31.73% |    -0.68 |       76 | 37.44%     | ok               |
|          25 | -33.55%  | 74.70%             | -36.95% |    -0.71 |       73 | 49.08%     | ok               |
|          30 | -35.36%  | 74.70%             | -37.87% |    -0.78 |       83 | 46.26%     | ok               |

## CAT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 41.43%   | 58.25%             | -18.67% |     0.65 |       66 | 54.91%     | ok               |
|          15 | 41.02%   | 58.25%             | -20.25% |     0.63 |       66 | 63.06%     | ok               |
|          30 | 33.37%   | 58.25%             | -19.26% |     0.57 |       72 | 52.41%     | ok               |
|          35 | 30.30%   | 58.25%             | -22.33% |     0.54 |       66 | 45.59%     | ok               |
|          20 | 26.62%   | 58.25%             | -22.35% |     0.49 |       72 | 57.74%     | ok               |

## CL Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 9.72%    | 0.55%              | -12.82% |     0.38 |       40 | 24.96%     | ok               |
|          30 | 6.47%    | 0.55%              | -14.32% |     0.26 |       58 | 38.94%     | ok               |
|          45 | 5.59%    | 0.55%              | -12.44% |     0.25 |       42 | 28.12%     | ok               |
|          35 | 2.38%    | 0.55%              | -15.39% |     0.14 |       58 | 35.27%     | ok               |
|          40 | 0.86%    | 0.55%              | -15.09% |     0.09 |       48 | 30.78%     | ok               |

## CMCSA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -20.12%  | -27.40%            | -28.74% |    -0.67 |       52 | 17.14%     | ok               |
|          15 | -35.88%  | -27.40%            | -43.53% |    -0.73 |       90 | 60.90%     | ok               |
|          45 | -25.27%  | -27.40%            | -35.43% |    -0.8  |       66 | 21.80%     | ok               |
|          30 | -35.27%  | -27.40%            | -45.88% |    -0.82 |       84 | 45.76%     | ok               |
|          35 | -33.69%  | -27.40%            | -46.34% |    -0.84 |       95 | 40.27%     | ok               |

## COMP-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -28.47%  | -73.49%            | -52.17% |    -0.08 |       95 | 48.08%     | ok               |
|          50 | -32.47%  | -73.49%            | -40.01% |    -0.37 |       46 | 19.92%     | ok               |
|          25 | -48.55%  | -73.49%            | -62.74% |    -0.38 |      104 | 56.51%     | ok               |
|          20 | -51.39%  | -73.49%            | -65.00% |    -0.42 |      108 | 62.84%     | ok               |
|          15 | -57.23%  | -73.49%            | -70.31% |    -0.49 |      108 | 67.43%     | ok               |

## COP Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -9.56%   | 17.27%             | -34.61% |    -0.11 |       48 | 30.28%     | ok               |
|          35 | -16.33%  | 17.27%             | -40.07% |    -0.22 |       71 | 41.60%     | ok               |
|          30 | -18.02%  | 17.27%             | -39.35% |    -0.24 |       70 | 44.43%     | ok               |
|          45 | -17.26%  | 17.27%             | -39.75% |    -0.28 |       62 | 34.28%     | ok               |
|          40 | -22.48%  | 17.27%             | -46.32% |    -0.39 |       68 | 37.44%     | ok               |

## COST Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 20.32%   | 29.37%             | -24.32% |     0.61 |       59 | 48.59%     | ok               |
|          25 | 16.85%   | 29.37%             | -24.93% |     0.53 |       56 | 45.76%     | ok               |
|          35 | 6.13%    | 29.37%             | -30.16% |     0.26 |       58 | 39.93%     | ok               |
|          30 | 5.45%    | 29.37%             | -31.32% |     0.23 |       57 | 42.60%     | ok               |
|          15 | 4.01%    | 29.37%             | -27.30% |     0.18 |       64 | 52.25%     | ok               |

## CRM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | -5.18%   | -25.86%            | -25.04% |     0.05 |       68 | 43.43%     | ok               |
|          15 | -13.34%  | -25.86%            | -47.54% |    -0.03 |       89 | 59.23%     | ok               |
|          40 | -12.15%  | -25.86%            | -29.75% |    -0.08 |       70 | 38.27%     | ok               |
|          30 | -14.55%  | -25.86%            | -35.16% |    -0.09 |       68 | 48.59%     | ok               |
|          25 | -17.49%  | -25.86%            | -39.06% |    -0.13 |       69 | 50.42%     | ok               |

## CRV-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 155.69%  | -74.45%            | -37.68% |     1.18 |       58 | 33.52%     | ok               |
|          30 | 166.67%  | -74.45%            | -39.49% |     1.17 |       64 | 37.93%     | ok               |
|          20 | 133.72%  | -74.45%            | -55.63% |     1.02 |       69 | 45.59%     | ok               |
|          40 | 112.25%  | -74.45%            | -38.45% |     1    |       52 | 29.89%     | ok               |
|          25 | 119.58%  | -74.45%            | -50.92% |     0.97 |       67 | 42.15%     | ok               |

## CSCO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 20.30%   | 143.57%            | -23.22% |     0.46 |       54 | 41.60%     | ok               |
|          50 | 19.50%   | 143.57%            | -22.18% |     0.46 |       56 | 39.60%     | ok               |
|          40 | 8.58%    | 143.57%            | -29.25% |     0.27 |       58 | 44.76%     | ok               |
|          35 | 6.82%    | 143.57%            | -28.74% |     0.24 |       58 | 48.59%     | ok               |
|          25 | 2.63%    | 143.57%            | -30.49% |     0.17 |       63 | 52.58%     | ok               |

## CVX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -8.62%   | 31.17%             | -29.71% |    -0.2  |       56 | 31.45%     | ok               |
|          45 | -10.21%  | 31.17%             | -27.82% |    -0.21 |       65 | 36.11%     | ok               |
|          40 | -11.37%  | 31.17%             | -25.79% |    -0.24 |       75 | 39.77%     | ok               |
|          25 | -14.49%  | 31.17%             | -23.25% |    -0.29 |       77 | 47.75%     | ok               |
|          35 | -14.43%  | 31.17%             | -27.83% |    -0.31 |       71 | 41.76%     | ok               |

## DASH-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 96.88%   | 44.18%             | -43.46% |     0.8  |       40 | 16.48%     | ok               |
|          40 | 56.86%   | 44.18%             | -42.64% |     0.62 |       52 | 23.75%     | ok               |
|          45 | 34.95%   | 44.18%             | -46.93% |     0.51 |       46 | 19.73%     | ok               |
|          25 | 2.45%    | 44.18%             | -64.14% |     0.41 |       67 | 32.57%     | ok               |
|          30 | -10.13%  | 44.18%             | -64.43% |     0.32 |       59 | 30.08%     | ok               |

## DBC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 0.47%    | 29.05%             | -26.01% |     0.08 |       81 | 44.59%     | ok               |
|          25 | -5.83%   | 29.05%             | -24.84% |    -0.12 |       66 | 39.43%     | ok               |
|          20 | -6.03%   | 29.05%             | -25.69% |    -0.12 |       73 | 41.76%     | ok               |
|          30 | -8.70%   | 29.05%             | -24.10% |    -0.22 |       66 | 37.27%     | ok               |
|          50 | -7.56%   | 29.05%             | -18.84% |    -0.23 |       50 | 25.96%     | ok               |

## DE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | -3.96%   | 71.47%             | -17.81% |    -0.01 |       58 | 33.78%     | ok               |
|          25 | -7.10%   | 71.47%             | -18.46% |    -0.05 |       74 | 45.76%     | ok               |
|          20 | -10.00%  | 71.47%             | -21.01% |    -0.11 |       70 | 48.75%     | ok               |
|          30 | -10.13%  | 71.47%             | -19.70% |    -0.12 |       76 | 42.93%     | ok               |
|          40 | -10.56%  | 71.47%             | -23.26% |    -0.15 |       68 | 37.10%     | ok               |

## DIA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -12.93%  | 24.78%             | -14.04% |    -0.69 |       70 | 42.43%     | ok               |
|          35 | -12.76%  | 24.78%             | -16.94% |    -0.71 |       72 | 38.10%     | ok               |
|          30 | -14.39%  | 24.78%             | -16.65% |    -0.79 |       74 | 40.93%     | ok               |
|          20 | -16.18%  | 24.78%             | -16.52% |    -0.86 |       76 | 45.42%     | ok               |
|          40 | -15.91%  | 24.78%             | -18.41% |    -0.96 |       76 | 34.78%     | ok               |

## DIS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 66.43%   | 37.48%             | -10.17% |     1.59 |       50 | 31.95%     | ok               |
|          40 | 35.04%   | 37.48%             | -18.75% |     0.77 |       61 | 39.77%     | ok               |
|          45 | 28.86%   | 37.48%             | -16.54% |     0.7  |       51 | 35.61%     | ok               |
|          35 | 23.69%   | 37.48%             | -25.30% |     0.56 |       71 | 45.76%     | ok               |
|          30 | 16.93%   | 37.48%             | -27.81% |     0.43 |       60 | 48.92%     | ok               |

## DOGE-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 19.42%   | -71.58%            | -60.27% |     0.43 |       74 | 63.98%     | ok               |
|          20 | -0.46%   | -71.58%            | -60.35% |     0.24 |       76 | 58.43%     | ok               |
|          50 | -12.12%  | -71.58%            | -48.12% |     0.01 |       56 | 18.77%     | ok               |
|          25 | -21.77%  | -71.58%            | -60.79% |    -0.01 |       71 | 54.21%     | ok               |
|          30 | -31.42%  | -71.58%            | -64.54% |    -0.18 |       69 | 47.13%     | ok               |

## DOT-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -46.15%  | -84.73%            | -73.05% |    -0.22 |       74 | 58.43%     | ok               |
|          20 | -51.63%  | -84.73%            | -65.96% |    -0.41 |       87 | 53.83%     | ok               |
|          30 | -49.78%  | -84.73%            | -63.18% |    -0.43 |       80 | 43.10%     | ok               |
|          25 | -59.06%  | -84.73%            | -71.03% |    -0.59 |       76 | 48.28%     | ok               |
|          35 | -58.21%  | -84.73%            | -63.90% |    -0.65 |       80 | 37.74%     | ok               |

## DXY-INDEX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 0.47%    | -3.29%             | -5.13%  |     0.1  |       40 | 33.55%     | ok               |
|          40 | -1.50%   | -3.29%             | -6.15%  |    -0.19 |       66 | 49.13%     | ok               |
|          45 | -1.90%   | -3.29%             | -6.67%  |    -0.27 |       62 | 40.26%     | ok               |
|          30 | -2.78%   | -3.29%             | -8.65%  |    -0.32 |       76 | 59.31%     | ok               |
|          15 | -3.80%   | -3.29%             | -11.26% |    -0.36 |       95 | 74.89%     | ok               |

## EEM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -4.74%   | 35.36%             | -24.64% |    -0.05 |       72 | 45.09%     | ok               |
|          25 | -5.73%   | 35.36%             | -24.24% |    -0.08 |       70 | 43.43%     | ok               |
|          30 | -6.86%   | 35.36%             | -23.19% |    -0.11 |       70 | 41.76%     | ok               |
|          15 | -9.54%   | 35.36%             | -25.53% |    -0.17 |       78 | 49.42%     | ok               |
|          35 | -9.18%   | 35.36%             | -23.84% |    -0.19 |       72 | 39.27%     | ok               |

## EFA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -5.25%   | 26.91%             | -10.10% |    -0.14 |       64 | 48.59%     | ok               |
|          20 | -12.05%  | 26.91%             | -12.59% |    -0.46 |       71 | 45.42%     | ok               |
|          25 | -13.13%  | 26.91%             | -14.30% |    -0.54 |       70 | 41.43%     | ok               |
|          30 | -12.69%  | 26.91%             | -13.66% |    -0.54 |       66 | 37.77%     | ok               |
|          40 | -12.58%  | 26.91%             | -13.79% |    -0.58 |       60 | 33.28%     | ok               |

## EOG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | -22.81%  | 13.23%             | -38.89% |    -0.51 |       50 | 29.78%     | ok               |
|          40 | -25.70%  | 13.23%             | -40.83% |    -0.58 |       62 | 33.28%     | ok               |
|          50 | -26.30%  | 13.23%             | -37.65% |    -0.64 |       50 | 27.45%     | ok               |
|          35 | -30.77%  | 13.23%             | -41.75% |    -0.71 |       73 | 37.77%     | ok               |
|          30 | -33.47%  | 13.23%             | -45.75% |    -0.74 |       75 | 42.60%     | ok               |

## ETC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 15.19%   | -72.05%            | -42.62% |     0.37 |       48 | 34.48%     | ok               |
|          30 | 8.93%    | -72.05%            | -45.54% |     0.29 |       56 | 37.93%     | ok               |
|          40 | -8.18%   | -72.05%            | -40.48% |     0.03 |       52 | 28.16%     | ok               |
|          50 | -6.77%   | -72.05%            | -30.03% |     0.02 |       32 | 18.97%     | ok               |
|          20 | -17.93%  | -72.05%            | -60.29% |    -0.03 |       68 | 46.17%     | ok               |

## ETH-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 132.55%  | -43.74%            | -30.11% |     1.21 |       65 | 50.38%     | ok               |
|          30 | 94.39%   | -43.74%            | -32.89% |     0.96 |       67 | 58.43%     | ok               |
|          40 | 77.70%   | -43.74%            | -33.11% |     0.93 |       64 | 42.15%     | ok               |
|          50 | 60.92%   | -43.74%            | -31.38% |     0.85 |       68 | 31.23%     | ok               |
|          25 | 73.81%   | -43.74%            | -40.90% |     0.83 |       65 | 62.45%     | ok               |

## EWJ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -23.53%  | 27.34%             | -29.76% |    -0.7  |       62 | 41.10%     | ok               |
|          15 | -27.31%  | 27.34%             | -31.01% |    -0.8  |       74 | 44.26%     | ok               |
|          25 | -28.04%  | 27.34%             | -29.61% |    -0.89 |       66 | 39.77%     | ok               |
|          30 | -28.50%  | 27.34%             | -29.16% |    -0.97 |       70 | 38.10%     | ok               |
|          35 | -32.11%  | 27.34%             | -31.99% |    -1.14 |       74 | 35.94%     | ok               |

## FCX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 12.80%   | 15.00%             | -29.52% |     0.32 |       54 | 35.94%     | ok               |
|          50 | 5.62%    | 15.00%             | -26.57% |     0.23 |       58 | 31.95%     | ok               |
|          40 | -2.01%   | 15.00%             | -40.26% |     0.13 |       66 | 40.43%     | ok               |
|          30 | -20.02%  | 15.00%             | -46.21% |    -0.11 |       69 | 48.25%     | ok               |
|          35 | -26.17%  | 15.00%             | -49.52% |    -0.23 |       73 | 45.76%     | ok               |

## FET-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 53.27%   | -88.02%            | -59.58% |     0.63 |       71 | 61.49%     | ok               |
|          25 | -18.44%  | -88.02%            | -65.31% |     0.13 |       81 | 51.34%     | ok               |
|          20 | -20.96%  | -88.02%            | -66.17% |     0.11 |       86 | 56.70%     | ok               |
|          30 | -34.58%  | -88.02%            | -66.52% |    -0.09 |       81 | 46.93%     | ok               |
|          45 | -39.38%  | -88.02%            | -51.19% |    -0.41 |       54 | 23.56%     | ok               |

## FIL-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 4.85%    | -82.75%            | -59.25% |     0.28 |       63 | 39.27%     | ok               |
|          15 | -8.39%   | -82.75%            | -71.82% |     0.2  |       91 | 53.64%     | ok               |
|          25 | -14.15%  | -82.75%            | -72.64% |     0.11 |       76 | 43.10%     | ok               |
|          40 | -8.82%   | -82.75%            | -57.60% |     0.1  |       46 | 29.12%     | ok               |
|          35 | -14.33%  | -82.75%            | -62.66% |     0.04 |       58 | 32.95%     | ok               |

## FXI Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 2.62%    | 20.61%             | -21.68% |     0.15 |       51 | 37.27%     | ok               |
|          25 | 0.86%    | 20.61%             | -22.57% |     0.11 |       50 | 33.94%     | ok               |
|          20 | -0.61%   | 20.61%             | -24.53% |     0.07 |       48 | 35.27%     | ok               |
|          30 | -1.35%   | 20.61%             | -23.91% |     0.05 |       48 | 32.61%     | ok               |
|          35 | -5.60%   | 20.61%             | -27.53% |    -0.06 |       50 | 29.78%     | ok               |

## GDX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -6.59%   | 115.18%            | -31.77% |     0.06 |       84 | 51.08%     | ok               |
|          40 | -4.74%   | 115.18%            | -34.42% |     0.05 |       66 | 38.44%     | ok               |
|          30 | -6.57%   | 115.18%            | -34.29% |     0.04 |       68 | 44.43%     | ok               |
|          35 | -10.25%  | 115.18%            | -38.67% |    -0.03 |       74 | 41.10%     | ok               |
|          25 | -17.02%  | 115.18%            | -43.53% |    -0.13 |       74 | 46.42%     | ok               |

## GDXJ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -20.48%  | 110.85%            | -33.04% |    -0.11 |       74 | 51.58%     | ok               |
|          35 | -29.54%  | 110.85%            | -39.40% |    -0.32 |       74 | 41.26%     | ok               |
|          30 | -30.56%  | 110.85%            | -37.37% |    -0.33 |       72 | 44.09%     | ok               |
|          25 | -36.01%  | 110.85%            | -42.08% |    -0.4  |       77 | 47.42%     | ok               |
|          40 | -32.22%  | 110.85%            | -47.30% |    -0.41 |       68 | 38.77%     | ok               |

## GE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 1.03%    | 110.79%            | -21.25% |     0.12 |       62 | 34.61%     | ok               |
|          45 | -11.53%  | 110.79%            | -21.88% |    -0.15 |       76 | 37.77%     | ok               |
|          20 | -21.33%  | 110.79%            | -31.72% |    -0.29 |       80 | 55.24%     | ok               |
|          25 | -21.83%  | 110.79%            | -33.61% |    -0.31 |       83 | 52.75%     | ok               |
|          30 | -22.74%  | 110.79%            | -33.43% |    -0.34 |       89 | 50.75%     | ok               |

## GLD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 14.77%   | 52.63%             | -14.55% |     0.41 |       50 | 48.42%     | ok               |
|          20 | 13.21%   | 52.63%             | -16.46% |     0.38 |       51 | 50.08%     | ok               |
|          30 | 5.87%    | 52.63%             | -19.12% |     0.22 |       54 | 46.92%     | ok               |
|          15 | 3.70%    | 52.63%             | -20.37% |     0.18 |       55 | 53.58%     | ok               |
|          35 | 3.30%    | 52.63%             | -20.46% |     0.17 |       54 | 44.26%     | ok               |

## GOOGL Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 73.91%   | 60.14%             | -14.60% |     1.1  |       59 | 50.75%     | ok               |
|          35 | 69.68%   | 60.14%             | -17.38% |     1.09 |       59 | 44.43%     | ok               |
|          45 | 59.52%   | 60.14%             | -11.66% |     1.06 |       50 | 37.10%     | ok               |
|          15 | 73.69%   | 60.14%             | -15.62% |     1.05 |       66 | 57.74%     | ok               |
|          20 | 70.24%   | 60.14%             | -14.60% |     1.05 |       67 | 52.91%     | ok               |

## GRT-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 148.07%  | -82.74%            | -35.73% |     1.09 |       66 | 61.49%     | ok               |
|          25 | 105.37%  | -82.74%            | -35.82% |     0.93 |       74 | 50.57%     | ok               |
|          20 | 102.41%  | -82.74%            | -37.63% |     0.91 |       78 | 54.79%     | ok               |
|          30 | 88.49%   | -82.74%            | -33.58% |     0.88 |       69 | 45.02%     | ok               |
|          35 | 80.22%   | -82.74%            | -28.74% |     0.85 |       62 | 39.27%     | ok               |

## GS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 32.59%   | 65.82%             | -19.08% |     0.65 |       68 | 55.91%     | ok               |
|          20 | 28.05%   | 65.82%             | -13.82% |     0.61 |       66 | 52.41%     | ok               |
|          25 | 18.49%   | 65.82%             | -15.85% |     0.46 |       66 | 50.42%     | ok               |
|          35 | 16.91%   | 65.82%             | -14.82% |     0.44 |       68 | 45.09%     | ok               |
|          30 | 15.91%   | 65.82%             | -13.34% |     0.42 |       68 | 47.92%     | ok               |

## HBAR-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -24.66%  | -53.95%            | -58.64% |    -0.17 |       56 | 57.99%     | ok               |
|          45 | -26.35%  | -53.95%            | -49.09% |    -0.37 |       30 | 26.96%     | ok               |
|          40 | -27.95%  | -53.95%            | -51.16% |    -0.4  |       34 | 32.29%     | ok               |
|          20 | -35.06%  | -53.95%            | -63.19% |    -0.4  |       63 | 52.98%     | ok               |
|          35 | -31.95%  | -53.95%            | -56.01% |    -0.48 |       32 | 36.99%     | ok               |

## HD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 12.02%   | -4.82%             | -16.67% |     0.36 |       65 | 47.75%     | ok               |
|          30 | 11.55%   | -4.82%             | -17.15% |     0.35 |       63 | 45.76%     | ok               |
|          40 | 9.59%    | -4.82%             | -14.18% |     0.33 |       72 | 35.44%     | ok               |
|          35 | 6.93%    | -4.82%             | -15.36% |     0.25 |       70 | 40.93%     | ok               |
|          45 | 5.19%    | -4.82%             | -13.34% |     0.22 |       50 | 30.45%     | ok               |

## HON Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -10.96%  | 7.69%              | -20.43% |    -0.28 |       62 | 29.45%     | ok               |
|          45 | -14.49%  | 7.69%              | -22.88% |    -0.37 |       62 | 34.44%     | ok               |
|          35 | -26.23%  | 7.69%              | -31.43% |    -0.69 |       84 | 46.59%     | ok               |
|          30 | -27.46%  | 7.69%              | -33.05% |    -0.7  |       84 | 51.41%     | ok               |
|          40 | -28.14%  | 7.69%              | -32.19% |    -0.79 |       74 | 38.94%     | ok               |

## HYG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -5.37%   | -2.34%             | -8.62%  |    -0.62 |       72 | 34.28%     | ok               |
|          25 | -6.56%   | -2.34%             | -10.71% |    -0.7  |       87 | 42.60%     | ok               |
|          20 | -7.11%   | -2.34%             | -11.24% |    -0.76 |       90 | 44.76%     | ok               |
|          30 | -7.04%   | -2.34%             | -10.45% |    -0.79 |       87 | 39.27%     | ok               |
|          35 | -7.21%   | -2.34%             | -10.01% |    -0.83 |       81 | 36.11%     | ok               |

## IBIT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 142.24%  | -29.36%            | -19.20% |     1.39 |       48 | 44.82%     | ok               |
|          45 | 97.64%   | -29.36%            | -17.37% |     1.24 |       36 | 27.87%     | ok               |
|          50 | 88.16%   | -29.36%            | -17.37% |     1.2  |       34 | 25.80%     | ok               |
|          30 | 98.37%   | -29.36%            | -18.95% |     1.17 |       46 | 37.66%     | ok               |
|          40 | 84.71%   | -29.36%            | -22.57% |     1.12 |       42 | 31.07%     | ok               |

## IBM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -14.53%  | 54.51%             | -51.25% |    -0.05 |       91 | 62.23%     | ok               |
|          35 | -17.06%  | 54.51%             | -47.14% |    -0.13 |       73 | 46.42%     | ok               |
|          30 | -21.19%  | 54.51%             | -51.45% |    -0.2  |       77 | 50.08%     | ok               |
|          20 | -27.23%  | 54.51%             | -55.94% |    -0.28 |       79 | 55.07%     | ok               |
|          50 | -25.42%  | 54.51%             | -45.97% |    -0.33 |       48 | 33.94%     | ok               |

## ICP-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -4.89%   | -67.55%            | -46.03% |     0.22 |       72 | 38.89%     | ok               |
|          35 | -10.54%  | -67.55%            | -51.96% |     0.11 |       68 | 33.33%     | ok               |
|          40 | -10.34%  | -67.55%            | -46.01% |     0.1  |       60 | 29.12%     | ok               |
|          20 | -37.24%  | -67.55%            | -69.58% |    -0.05 |       82 | 47.70%     | ok               |
|          15 | -39.46%  | -67.55%            | -65.95% |    -0.06 |       80 | 50.96%     | ok               |

## IEF Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -7.05%   | -4.23%             | -9.87%  |    -0.81 |       76 | 43.09%     | ok               |
|          15 | -8.27%   | -4.23%             | -10.47% |    -0.94 |       76 | 44.93%     | ok               |
|          40 | -8.49%   | -4.23%             | -10.39% |    -1.21 |       64 | 28.12%     | ok               |
|          45 | -8.44%   | -4.23%             | -10.11% |    -1.26 |       62 | 24.96%     | ok               |
|          35 | -10.10%  | -4.23%             | -11.68% |    -1.38 |       76 | 32.11%     | ok               |

## IEMG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -2.16%   | 31.65%             | -24.39% |     0.02 |       65 | 44.09%     | ok               |
|          20 | -3.81%   | 31.65%             | -25.30% |    -0.03 |       63 | 45.76%     | ok               |
|          30 | -5.12%   | 31.65%             | -25.12% |    -0.07 |       66 | 41.93%     | ok               |
|          35 | -6.19%   | 31.65%             | -23.57% |    -0.11 |       71 | 40.10%     | ok               |
|          40 | -9.94%   | 31.65%             | -20.21% |    -0.24 |       68 | 37.44%     | ok               |

## INJ-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 41.64%   | -51.78%            | -33.82% |     0.59 |       42 | 32.95%     | ok               |
|          35 | 33.34%   | -51.78%            | -45.09% |     0.52 |       52 | 36.02%     | ok               |
|          45 | 22.37%   | -51.78%            | -36.52% |     0.44 |       48 | 27.78%     | ok               |
|          30 | -1.20%   | -51.78%            | -61.81% |     0.24 |       53 | 38.89%     | ok               |
|          25 | -2.93%   | -51.78%            | -59.26% |     0.24 |       59 | 42.15%     | ok               |

## INTC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 108.30%  | 58.73%             | -49.32% |     0.88 |       60 | 35.94%     | ok               |
|          50 | 101.83%  | 58.73%             | -48.35% |     0.86 |       64 | 32.11%     | ok               |
|          40 | 55.89%   | 58.73%             | -55.86% |     0.62 |       72 | 40.43%     | ok               |
|          20 | 48.29%   | 58.73%             | -52.47% |     0.57 |       86 | 57.40%     | ok               |
|          25 | 45.37%   | 58.73%             | -56.41% |     0.56 |       85 | 53.08%     | ok               |

## INTU Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 8.62%    | -55.61%            | -29.51% |     0.27 |       67 | 27.12%     | ok               |
|          45 | 3.76%    | -55.61%            | -31.90% |     0.18 |       63 | 31.28%     | ok               |
|          35 | 2.36%    | -55.61%            | -38.88% |     0.17 |       69 | 40.43%     | ok               |
|          40 | -2.37%   | -55.61%            | -35.70% |     0.08 |       71 | 35.77%     | ok               |
|          25 | -4.92%   | -55.61%            | -31.92% |     0.06 |       70 | 49.42%     | ok               |

## ITA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 3.43%    | 61.41%             | -21.48% |     0.18 |       62 | 33.94%     | ok               |
|          30 | -0.37%   | 61.41%             | -23.02% |     0.07 |       72 | 46.42%     | ok               |
|          15 | -3.56%   | 61.41%             | -29.00% |     0    |       76 | 58.74%     | ok               |
|          40 | -3.79%   | 61.41%             | -22.37% |    -0.05 |       68 | 38.60%     | ok               |
|          45 | -5.71%   | 61.41%             | -22.88% |    -0.12 |       66 | 36.27%     | ok               |

## IWM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd    |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:-------|---------:|---------:|:-----------|:-----------------|
|          25 | 19.15%   | 24.11%             | -8.02% |     0.7  |       56 | 35.94%     | ok               |
|          30 | 14.32%   | 24.11%             | -8.62% |     0.56 |       56 | 33.94%     | ok               |
|          40 | 12.55%   | 24.11%             | -8.58% |     0.55 |       44 | 28.79%     | ok               |
|          20 | 14.24%   | 24.11%             | -9.67% |     0.54 |       68 | 37.27%     | ok               |
|          35 | 12.19%   | 24.11%             | -8.62% |     0.5  |       52 | 31.45%     | ok               |

## JNJ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 17.58%   | 72.33%             | -10.97% |     0.68 |       38 | 35.44%     | ok               |
|          15 | 13.08%   | 72.33%             | -18.02% |     0.46 |       62 | 54.74%     | ok               |
|          30 | 8.54%    | 72.33%             | -17.51% |     0.34 |       64 | 47.75%     | ok               |
|          40 | 7.95%    | 72.33%             | -14.77% |     0.33 |       56 | 43.26%     | ok               |
|          20 | 7.86%    | 72.33%             | -17.61% |     0.32 |       68 | 51.25%     | ok               |

## JPM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -1.05%   | 48.36%             | -15.90% |     0.02 |       52 | 30.95%     | ok               |
|          45 | -11.25%  | 48.36%             | -21.91% |    -0.32 |       56 | 33.61%     | ok               |
|          20 | -23.06%  | 48.36%             | -33.59% |    -0.51 |       88 | 49.58%     | ok               |
|          40 | -21.17%  | 48.36%             | -28.47% |    -0.65 |       70 | 36.77%     | ok               |
|          35 | -25.16%  | 48.36%             | -30.79% |    -0.78 |       82 | 40.77%     | ok               |

## KO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 24.52%   | 48.87%             | -8.64%  |     0.83 |       54 | 40.27%     | ok               |
|          40 | 19.78%   | 48.87%             | -9.28%  |     0.73 |       58 | 35.77%     | ok               |
|          35 | 20.29%   | 48.87%             | -8.73%  |     0.72 |       58 | 38.77%     | ok               |
|          25 | 18.45%   | 48.87%             | -10.61% |     0.65 |       60 | 42.93%     | ok               |
|          50 | 7.54%    | 48.87%             | -16.13% |     0.34 |       44 | 30.12%     | ok               |

## LDO-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 302.44%  | -74.17%            | -36.52% |     1.38 |       73 | 63.60%     | ok               |
|          20 | 225.76%  | -74.17%            | -40.22% |     1.23 |       74 | 59.00%     | ok               |
|          25 | 153.74%  | -74.17%            | -43.70% |     1.04 |       72 | 56.13%     | ok               |
|          30 | 120.52%  | -74.17%            | -46.85% |     0.96 |       66 | 50.96%     | ok               |
|          35 | 48.40%   | -74.17%            | -58.88% |     0.62 |       80 | 43.30%     | ok               |

## LIN Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -2.31%   | 16.00%             | -23.00% |    -0.01 |       64 | 47.92%     | ok               |
|          25 | -2.23%   | 16.00%             | -22.01% |    -0.01 |       71 | 44.93%     | ok               |
|          45 | -4.57%   | 16.00%             | -17.04% |    -0.13 |       46 | 25.29%     | ok               |
|          30 | -5.95%   | 16.00%             | -20.61% |    -0.14 |       72 | 41.93%     | ok               |
|          15 | -6.98%   | 16.00%             | -23.70% |    -0.16 |       71 | 50.92%     | ok               |

## LINK-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 30.40%   | -45.91%            | -34.16% |     0.52 |       52 | 30.65%     | ok               |
|          40 | 29.17%   | -45.91%            | -36.88% |     0.5  |       52 | 33.72%     | ok               |
|          50 | 24.44%   | -45.91%            | -28.65% |     0.47 |       48 | 24.71%     | ok               |
|          35 | 17.67%   | -45.91%            | -35.69% |     0.4  |       64 | 39.27%     | ok               |
|          30 | 15.18%   | -45.91%            | -35.01% |     0.37 |       72 | 43.87%     | ok               |

## LLY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -1.09%   | 67.76%             | -38.23% |     0.09 |       50 | 33.61%     | ok               |
|          15 | -8.70%   | 67.76%             | -48.12% |     0.01 |       68 | 59.07%     | ok               |
|          45 | -16.09%  | 67.76%             | -42.75% |    -0.2  |       60 | 37.44%     | ok               |
|          20 | -26.40%  | 67.76%             | -52.31% |    -0.33 |       77 | 53.58%     | ok               |
|          40 | -27.55%  | 67.76%             | -46.32% |    -0.42 |       70 | 40.60%     | ok               |

## LRCX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -2.56%   | 98.37%             | -56.69% |     0.21 |       80 | 54.24%     | ok               |
|          35 | -4.99%   | 98.37%             | -51.25% |     0.16 |       78 | 44.93%     | ok               |
|          20 | -10.11%  | 98.37%             | -56.46% |     0.13 |       83 | 50.25%     | ok               |
|          30 | -11.22%  | 98.37%             | -54.32% |     0.1  |       82 | 45.59%     | ok               |
|          25 | -20.09%  | 98.37%             | -56.42% |     0.02 |       82 | 48.09%     | ok               |

## LTC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 37.51%   | -59.45%            | -34.94% |     0.6  |       64 | 44.44%     | ok               |
|          30 | 36.62%   | -59.45%            | -30.78% |     0.58 |       65 | 50.38%     | ok               |
|          45 | 33.46%   | -59.45%            | -36.44% |     0.58 |       54 | 34.10%     | ok               |
|          25 | 34.15%   | -59.45%            | -34.22% |     0.55 |       63 | 53.07%     | ok               |
|          50 | 23.55%   | -59.45%            | -33.81% |     0.48 |       50 | 25.48%     | ok               |

## MCD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 5.71%    | 9.18%              | -22.20% |     0.25 |       77 | 41.93%     | ok               |
|          50 | 4.68%    | 9.18%              | -10.05% |     0.25 |       52 | 25.79%     | ok               |
|          35 | 4.84%    | 9.18%              | -17.53% |     0.23 |       69 | 38.60%     | ok               |
|          25 | 1.63%    | 9.18%              | -23.93% |     0.12 |       77 | 44.93%     | ok               |
|          20 | -2.11%   | 9.18%              | -25.25% |    -0    |       80 | 48.09%     | ok               |

## META Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -14.80%  | 38.83%             | -38.63% |    -0.18 |       62 | 32.78%     | ok               |
|          45 | -15.30%  | 38.83%             | -37.10% |    -0.18 |       62 | 37.10%     | ok               |
|          40 | -19.69%  | 38.83%             | -40.49% |    -0.25 |       64 | 40.27%     | ok               |
|          35 | -31.12%  | 38.83%             | -40.80% |    -0.49 |       77 | 45.76%     | ok               |
|          30 | -37.85%  | 38.83%             | -44.69% |    -0.62 |       72 | 48.42%     | ok               |

## MPC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 19.12%   | 120.08%            | -19.02% |     0.43 |       54 | 41.60%     | ok               |
|          40 | 17.16%   | 120.08%            | -20.88% |     0.39 |       64 | 48.25%     | ok               |
|          35 | 16.33%   | 120.08%            | -31.08% |     0.38 |       70 | 50.92%     | ok               |
|          45 | 15.10%   | 120.08%            | -20.23% |     0.37 |       60 | 45.59%     | ok               |
|          30 | 11.57%   | 120.08%            | -33.74% |     0.31 |       70 | 53.41%     | ok               |

## MRK Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -13.34%  | 15.77%             | -26.57% |    -0.16 |       80 | 52.08%     | ok               |
|          25 | -15.04%  | 15.77%             | -31.07% |    -0.22 |       70 | 45.26%     | ok               |
|          20 | -19.21%  | 15.77%             | -29.34% |    -0.32 |       75 | 48.59%     | ok               |
|          50 | -16.15%  | 15.77%             | -23.12% |    -0.34 |       60 | 29.95%     | ok               |
|          45 | -18.24%  | 15.77%             | -25.38% |    -0.37 |       61 | 33.28%     | ok               |

## MS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 0.33%    | 60.77%             | -21.03% |     0.09 |       66 | 38.60%     | ok               |
|          15 | -1.98%   | 60.77%             | -22.02% |     0.06 |       74 | 56.57%     | ok               |
|          20 | -4.16%   | 60.77%             | -25.68% |    -0    |       73 | 52.41%     | ok               |
|          30 | -6.68%   | 60.77%             | -27.79% |    -0.07 |       73 | 47.59%     | ok               |
|          25 | -8.15%   | 60.77%             | -28.36% |    -0.11 |       71 | 49.75%     | ok               |

## MSFT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | -16.15%  | 8.29%              | -22.24% |    -0.39 |       68 | 34.61%     | ok               |
|          40 | -23.52%  | 8.29%              | -32.13% |    -0.54 |       69 | 38.44%     | ok               |
|          50 | -20.31%  | 8.29%              | -24.51% |    -0.54 |       60 | 29.78%     | ok               |
|          35 | -26.93%  | 8.29%              | -32.77% |    -0.61 |       73 | 44.43%     | ok               |
|          30 | -30.06%  | 8.29%              | -36.69% |    -0.68 |       81 | 49.25%     | ok               |

## MU Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 94.11%   | 466.33%            | -61.44% |     0.8  |       60 | 46.26%     | ok               |
|          45 | 82.67%   | 466.33%            | -62.59% |     0.76 |       62 | 43.43%     | ok               |
|          15 | 87.14%   | 466.33%            | -61.96% |     0.74 |       60 | 59.07%     | ok               |
|          30 | 77.31%   | 466.33%            | -64.76% |     0.72 |       55 | 51.08%     | ok               |
|          35 | 71.00%   | 466.33%            | -65.41% |     0.69 |       67 | 48.92%     | ok               |

## NEAR-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 145.69%  | 28.71%             | -37.88% |     1.12 |       28 | 21.65%     | ok               |
|          40 | 144.81%  | 28.71%             | -43.54% |     1.06 |       44 | 31.61%     | ok               |
|          45 | 112.45%  | 28.71%             | -48.45% |     0.94 |       46 | 27.39%     | ok               |
|          30 | 110.62%  | 28.71%             | -47.03% |     0.9  |       69 | 44.06%     | ok               |
|          35 | 91.81%   | 28.71%             | -52.37% |     0.84 |       66 | 36.78%     | ok               |

## NEM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -23.81%  | 134.39%            | -40.00% |    -0.17 |       72 | 57.57%     | ok               |
|          20 | -24.00%  | 134.39%            | -34.86% |    -0.19 |       77 | 52.58%     | ok               |
|          50 | -24.35%  | 134.39%            | -35.31% |    -0.28 |       50 | 36.44%     | ok               |
|          25 | -35.60%  | 134.39%            | -42.29% |    -0.43 |       74 | 50.25%     | ok               |
|          30 | -37.54%  | 134.39%            | -41.53% |    -0.49 |       76 | 48.42%     | ok               |

## NFLX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 19.48%   | -7.53%             | -20.78% |     0.52 |       52 | 36.27%     | ok               |
|          50 | 16.32%   | -7.53%             | -16.28% |     0.48 |       40 | 28.29%     | ok               |
|          35 | 14.46%   | -7.53%             | -18.30% |     0.4  |       80 | 41.43%     | ok               |
|          15 | 9.60%    | -7.53%             | -26.59% |     0.28 |       78 | 62.40%     | ok               |
|          45 | 7.18%    | -7.53%             | -18.06% |     0.26 |       54 | 32.11%     | ok               |

## NKE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -27.65%  | -52.50%            | -31.58% |    -0.54 |       67 | 30.28%     | ok               |
|          25 | -44.16%  | -52.50%            | -50.39% |    -0.71 |       85 | 50.75%     | ok               |
|          35 | -37.12%  | -52.50%            | -41.17% |    -0.72 |       73 | 37.60%     | ok               |
|          20 | -48.27%  | -52.50%            | -51.16% |    -0.81 |       92 | 53.74%     | ok               |
|          50 | -28.34%  | -52.50%            | -38.17% |    -0.92 |       50 | 17.64%     | ok               |

## NOW Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 2.85%    | -41.68%            | -49.77% |     0.24 |       73 | 57.07%     | ok               |
|          30 | 0.47%    | -41.68%            | -42.66% |     0.21 |       75 | 50.75%     | ok               |
|          15 | -3.76%   | -41.68%            | -52.56% |     0.18 |       81 | 60.57%     | ok               |
|          25 | -4.26%   | -41.68%            | -47.93% |     0.17 |       67 | 54.24%     | ok               |
|          35 | -13.17%  | -41.68%            | -48.24% |     0.04 |       78 | 45.92%     | ok               |

## NVDA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -2.41%   | 9.03%              | -38.53% |     0.19 |       72 | 52.05%     | ok               |
|          25 | -11.27%  | 9.03%              | -44.52% |     0.07 |       79 | 49.02%     | ok               |
|          30 | -10.98%  | 9.03%              | -43.72% |     0.07 |       80 | 46.17%     | ok               |
|          15 | -13.20%  | 9.03%              | -47.95% |     0.06 |       79 | 55.97%     | ok               |
|          35 | -23.17%  | 9.03%              | -51.29% |    -0.11 |       88 | 43.49%     | ok               |

## OP-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 57.21%   | -88.54%            | -30.63% |     0.85 |       34 | 12.07%     | ok               |
|          45 | 63.48%   | -88.54%            | -28.24% |     0.81 |       40 | 17.43%     | ok               |
|          40 | 41.74%   | -88.54%            | -43.68% |     0.61 |       46 | 25.67%     | ok               |
|          30 | 7.85%    | -88.54%            | -57.54% |     0.31 |       66 | 37.36%     | ok               |
|          35 | -0.99%   | -88.54%            | -56.85% |     0.2  |       56 | 31.03%     | ok               |

## ORCL Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 153.53%  | -29.60%            | -39.54% |     1.07 |       69 | 58.24%     | ok               |
|          45 | 99.96%   | -29.60%            | -32.35% |     0.94 |       56 | 36.61%     | ok               |
|          25 | 102.16%  | -29.60%            | -33.21% |     0.88 |       59 | 50.92%     | ok               |
|          20 | 98.28%   | -29.60%            | -34.70% |     0.85 |       68 | 53.91%     | ok               |
|          35 | 89.49%   | -29.60%            | -31.95% |     0.83 |       62 | 45.26%     | ok               |

## OXY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 6.11%    | -14.61%            | -28.48% |     0.23 |       63 | 44.43%     | ok               |
|          35 | 2.61%    | -14.61%            | -26.37% |     0.16 |       68 | 39.43%     | ok               |
|          40 | -5.63%   | -14.61%            | -28.30% |     0.01 |       56 | 35.94%     | ok               |
|          25 | -8.42%   | -14.61%            | -38.51% |    -0.01 |       73 | 48.09%     | ok               |
|          50 | -6.04%   | -14.61%            | -27.38% |    -0.01 |       48 | 28.95%     | ok               |

## PEP Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 19.69%   | -19.53%            | -11.91% |     0.75 |       42 | 28.79%     | ok               |
|          45 | 8.02%    | -19.53%            | -14.50% |     0.34 |       50 | 32.11%     | ok               |
|          30 | 0.59%    | -19.53%            | -21.35% |     0.09 |       74 | 46.26%     | ok               |
|          35 | -0.67%   | -19.53%            | -21.42% |     0.05 |       73 | 40.60%     | ok               |
|          40 | -1.62%   | -19.53%            | -18.04% |    -0    |       66 | 36.11%     | ok               |

## PEPE-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -39.60%  | -63.41%            | -67.67% |    -0.02 |       77 | 64.37%     | ok               |
|          20 | -36.72%  | -63.41%            | -67.73% |    -0.04 |       83 | 60.15%     | ok               |
|          30 | -42.28%  | -63.41%            | -69.21% |    -0.17 |       77 | 49.43%     | ok               |
|          25 | -53.42%  | -63.41%            | -72.80% |    -0.33 |       89 | 54.41%     | ok               |
|          35 | -50.10%  | -63.41%            | -69.70% |    -0.37 |       70 | 45.02%     | ok               |

## PFE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | -15.07%  | -3.30%             | -25.81% |    -0.45 |       52 | 22.96%     | ok               |
|          50 | -14.14%  | -3.30%             | -27.79% |    -0.46 |       40 | 19.63%     | ok               |
|          40 | -18.08%  | -3.30%             | -30.60% |    -0.53 |       74 | 28.12%     | ok               |
|          35 | -25.97%  | -3.30%             | -36.12% |    -0.78 |       84 | 34.61%     | ok               |
|          30 | -33.58%  | -3.30%             | -42.77% |    -1.02 |       79 | 37.60%     | ok               |

## PG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -2.15%   | 5.13%              | -19.77% |    -0.02 |       50 | 32.45%     | ok               |
|          35 | -5.49%   | 5.13%              | -18.66% |    -0.14 |       58 | 35.94%     | ok               |
|          45 | -10.45%  | 5.13%              | -21.69% |    -0.36 |       50 | 30.12%     | ok               |
|          30 | -12.30%  | 5.13%              | -23.32% |    -0.38 |       57 | 39.10%     | ok               |
|          25 | -13.81%  | 5.13%              | -24.63% |    -0.43 |       67 | 40.43%     | ok               |

## PM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | -8.69%   | 75.52%             | -35.28% |    -0.12 |       84 | 43.76%     | ok               |
|          20 | -11.67%  | 75.52%             | -36.74% |    -0.17 |       83 | 52.41%     | ok               |
|          30 | -11.56%  | 75.52%             | -38.30% |    -0.18 |       79 | 47.25%     | ok               |
|          50 | -10.49%  | 75.52%             | -36.94% |    -0.2  |       66 | 34.78%     | ok               |
|          45 | -12.90%  | 75.52%             | -39.97% |    -0.26 |       70 | 37.27%     | ok               |

## POL-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 39.87%   | -67.02%            | -45.53% |     0.57 |       75 | 56.32%     | ok               |
|          30 | 37.44%   | -67.02%            | -45.53% |     0.56 |       83 | 50.96%     | ok               |
|          20 | 24.39%   | -67.02%            | -48.58% |     0.46 |       84 | 60.15%     | ok               |
|          15 | 19.95%   | -67.02%            | -48.61% |     0.42 |       89 | 65.33%     | ok               |
|          40 | 19.38%   | -67.02%            | -35.54% |     0.41 |       60 | 33.14%     | ok               |

## QCOM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -20.59%  | -18.16%            | -48.54% |    -0.09 |       71 | 41.93%     | ok               |
|          20 | -26.43%  | -18.16%            | -48.40% |    -0.18 |       67 | 45.26%     | ok               |
|          35 | -27.29%  | -18.16%            | -44.11% |    -0.23 |       79 | 37.60%     | ok               |
|          15 | -35.32%  | -18.16%            | -52.43% |    -0.31 |       69 | 47.92%     | ok               |
|          30 | -35.78%  | -18.16%            | -50.90% |    -0.37 |       77 | 40.10%     | ok               |

## QQQ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 3.33%    | 35.50%             | -17.16% |     0.17 |       75 | 51.58%     | ok               |
|          25 | 1.42%    | 35.50%             | -14.05% |     0.12 |       67 | 44.43%     | ok               |
|          20 | -1.21%   | 35.50%             | -14.88% |     0.06 |       79 | 47.59%     | ok               |
|          30 | -2.89%   | 35.50%             | -15.84% |     0.01 |       72 | 42.10%     | ok               |
|          35 | -16.36%  | 35.50%             | -18.29% |    -0.38 |       80 | 37.77%     | ok               |

## RENDER-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 52.46%   | -66.89%            | -44.97% |     0.64 |       86 | 62.84%     | ok               |
|          20 | 40.02%   | -66.89%            | -51.80% |     0.57 |       91 | 58.24%     | ok               |
|          25 | 7.83%    | -66.89%            | -51.59% |     0.34 |       89 | 52.49%     | ok               |
|          30 | -36.20%  | -66.89%            | -56.14% |    -0.16 |       94 | 46.74%     | ok               |
|          35 | -46.45%  | -66.89%            | -57.21% |    -0.39 |       88 | 40.80%     | ok               |

## RTX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 27.39%   | 96.06%             | -18.59% |     0.61 |       64 | 55.91%     | ok               |
|          20 | 27.49%   | 96.06%             | -18.66% |     0.61 |       72 | 58.40%     | ok               |
|          15 | 21.53%   | 96.06%             | -19.55% |     0.51 |       65 | 61.40%     | ok               |
|          30 | 19.11%   | 96.06%             | -16.99% |     0.48 |       73 | 52.75%     | ok               |
|          50 | 13.13%   | 96.06%             | -18.42% |     0.43 |       62 | 39.43%     | ok               |

## SBUX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -0.09%   | 46.31%             | -23.55% |     0.1  |       63 | 41.76%     | ok               |
|          40 | 0.20%    | 46.31%             | -25.43% |     0.1  |       56 | 32.78%     | ok               |
|          50 | -0.70%   | 46.31%             | -25.13% |     0.06 |       48 | 24.29%     | ok               |
|          45 | -1.64%   | 46.31%             | -27.26% |     0.04 |       60 | 28.45%     | ok               |
|          20 | -8.52%   | 46.31%             | -30.94% |    -0.06 |       64 | 44.26%     | ok               |

## SCHW Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -8.69%   | 51.23%             | -29.24% |    -0.11 |       73 | 52.75%     | ok               |
|          25 | -9.30%   | 51.23%             | -28.76% |    -0.13 |       65 | 51.08%     | ok               |
|          45 | -6.81%   | 51.23%             | -16.53% |    -0.15 |       66 | 31.61%     | ok               |
|          50 | -5.99%   | 51.23%             | -13.28% |    -0.16 |       60 | 28.29%     | ok               |
|          15 | -14.94%  | 51.23%             | -31.37% |    -0.26 |       82 | 56.91%     | ok               |

## SHIB-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 3.60%    | -71.99%            | -41.39% |     0.26 |       78 | 68.39%     | ok               |
|          20 | -5.76%   | -71.99%            | -45.34% |     0.15 |       74 | 62.64%     | ok               |
|          35 | -17.91%  | -71.99%            | -40.22% |    -0.07 |       73 | 45.79%     | ok               |
|          25 | -23.89%  | -71.99%            | -44.41% |    -0.12 |       76 | 58.81%     | ok               |
|          30 | -25.86%  | -71.99%            | -46.16% |    -0.17 |       77 | 53.07%     | ok               |

## SHY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd    |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:-------|---------:|---------:|:-----------|:-----------------|
|          30 | -2.08%   | -0.88%             | -3.47% |    -0.69 |       54 | 38.60%     | ok               |
|          40 | -2.07%   | -0.88%             | -3.52% |    -0.71 |       58 | 35.44%     | ok               |
|          45 | -2.14%   | -0.88%             | -3.37% |    -0.81 |       56 | 28.79%     | ok               |
|          35 | -2.50%   | -0.88%             | -3.68% |    -0.85 |       56 | 36.61%     | ok               |
|          50 | -2.14%   | -0.88%             | -3.34% |    -0.86 |       46 | 24.79%     | ok               |

## SKY-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -45.80%  | -44.40%            | -65.72% |    -0.43 |       83 | 58.05%     | ok               |
|          35 | -40.60%  | -44.40%            | -60.94% |    -0.44 |       80 | 39.27%     | ok               |
|          30 | -44.64%  | -44.40%            | -63.60% |    -0.48 |       89 | 47.32%     | ok               |
|          40 | -45.95%  | -44.40%            | -63.28% |    -0.59 |       68 | 35.82%     | ok               |
|          25 | -50.90%  | -44.40%            | -66.89% |    -0.6  |       82 | 50.57%     | ok               |

## SLB Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | -0.08%   | -1.23%             | -23.11% |     0.1  |       58 | 32.61%     | ok               |
|          40 | -6.03%   | -1.23%             | -26.32% |    -0.02 |       52 | 35.44%     | ok               |
|          50 | -8.75%   | -1.23%             | -27.36% |    -0.12 |       52 | 27.29%     | ok               |
|          35 | -26.24%  | -1.23%             | -42.85% |    -0.46 |       72 | 42.26%     | ok               |
|          25 | -37.67%  | -1.23%             | -52.33% |    -0.68 |       87 | 53.74%     | ok               |

## SLV Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 63.27%   | 49.71%             | -28.72% |     0.81 |       52 | 32.78%     | ok               |
|          45 | 60.36%   | 49.71%             | -31.33% |     0.78 |       61 | 34.61%     | ok               |
|          40 | 58.56%   | 49.71%             | -34.28% |     0.76 |       63 | 36.61%     | ok               |
|          20 | 61.26%   | 49.71%             | -38.05% |     0.76 |       68 | 47.92%     | ok               |
|          30 | 51.94%   | 49.71%             | -36.45% |     0.69 |       64 | 44.26%     | ok               |

## SMH Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 62.95%   | 65.50%             | -31.01% |     0.82 |       49 | 45.59%     | ok               |
|          25 | 48.22%   | 65.50%             | -32.92% |     0.7  |       46 | 44.09%     | ok               |
|          30 | 43.46%   | 65.50%             | -33.97% |     0.66 |       52 | 42.60%     | ok               |
|          35 | 29.46%   | 65.50%             | -34.34% |     0.52 |       60 | 40.43%     | ok               |
|          45 | 23.65%   | 65.50%             | -33.16% |     0.47 |       54 | 34.28%     | ok               |

## SNX-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 16.52%   | -79.75%            | -29.01% |     0.39 |       44 | 24.14%     | ok               |
|          35 | 16.45%   | -79.75%            | -42.92% |     0.39 |       50 | 28.35%     | ok               |
|          20 | 7.96%    | -79.75%            | -53.03% |     0.32 |       71 | 44.44%     | ok               |
|          15 | -9.21%   | -79.75%            | -54.74% |     0.14 |       74 | 49.23%     | ok               |
|          45 | -3.83%   | -79.75%            | -34.25% |     0.07 |       44 | 19.16%     | ok               |

## SOL-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 61.60%   | -60.16%            | -39.83% |     0.77 |       54 | 40.61%     | ok               |
|          35 | 33.41%   | -60.16%            | -43.79% |     0.54 |       70 | 47.32%     | ok               |
|          45 | 26.21%   | -60.16%            | -46.91% |     0.49 |       52 | 34.10%     | ok               |
|          15 | 26.11%   | -60.16%            | -46.84% |     0.47 |       73 | 65.52%     | ok               |
|          20 | 16.76%   | -60.16%            | -44.99% |     0.39 |       70 | 60.34%     | ok               |

## SOXX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 44.69%   | 61.07%             | -39.65% |     0.64 |       58 | 43.93%     | ok               |
|          30 | 40.67%   | 61.07%             | -40.14% |     0.61 |       60 | 41.76%     | ok               |
|          35 | 39.30%   | 61.07%             | -38.43% |     0.6  |       60 | 39.43%     | ok               |
|          20 | 33.76%   | 61.07%             | -38.67% |     0.54 |       63 | 44.76%     | ok               |
|          40 | 23.79%   | 61.07%             | -40.71% |     0.45 |       56 | 36.61%     | ok               |

## SPY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 0.92%    | 31.07%             | -14.25% |     0.09 |       66 | 48.59%     | ok               |
|          15 | -2.01%   | 31.07%             | -16.80% |     0    |       73 | 51.75%     | ok               |
|          25 | -4.63%   | 31.07%             | -15.22% |    -0.1  |       64 | 47.59%     | ok               |
|          30 | -9.29%   | 31.07%             | -16.47% |    -0.28 |       67 | 45.09%     | ok               |
|          35 | -9.80%   | 31.07%             | -16.53% |    -0.31 |       65 | 41.76%     | ok               |

## SUSHI-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -24.61%  | -80.02%            | -40.29% |    -0.24 |       68 | 18.20%     | ok               |
|          45 | -33.21%  | -80.02%            | -58.64% |    -0.29 |       70 | 25.86%     | ok               |
|          15 | -51.02%  | -80.02%            | -79.47% |    -0.32 |       89 | 57.85%     | ok               |
|          35 | -43.76%  | -80.02%            | -71.77% |    -0.36 |       79 | 40.23%     | ok               |
|          40 | -41.02%  | -80.02%            | -64.69% |    -0.38 |       70 | 34.48%     | ok               |

## T Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 58.26%   | 19.53%             | -18.13% |     0.99 |       72 | 61.56%     | ok               |
|          25 | 56.42%   | 19.53%             | -17.66% |     0.98 |       72 | 58.90%     | ok               |
|          15 | 58.84%   | 19.53%             | -15.08% |     0.97 |       77 | 66.22%     | ok               |
|          30 | 48.51%   | 19.53%             | -17.01% |     0.89 |       70 | 56.41%     | ok               |
|          35 | 31.00%   | 19.53%             | -14.49% |     0.66 |       78 | 51.25%     | ok               |

## TGT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 3.78%    | 14.20%             | -28.77% |     0.18 |       84 | 47.59%     | ok               |
|          15 | -3.37%   | 14.20%             | -28.14% |     0.06 |       70 | 52.41%     | ok               |
|          30 | -2.92%   | 14.20%             | -32.37% |     0.04 |       62 | 39.77%     | ok               |
|          25 | -3.96%   | 14.20%             | -34.00% |     0.02 |       68 | 42.93%     | ok               |
|          45 | -4.19%   | 14.20%             | -24.94% |    -0.01 |       50 | 31.61%     | ok               |

## TIA-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -21.21%  | -84.99%            | -66.82% |     0.15 |       90 | 60.15%     | ok               |
|          25 | -33.69%  | -84.99%            | -69.36% |    -0.04 |       86 | 48.28%     | ok               |
|          35 | -26.28%  | -84.99%            | -66.58% |    -0.06 |       72 | 36.21%     | ok               |
|          20 | -41.92%  | -84.99%            | -68.67% |    -0.11 |       88 | 54.02%     | ok               |
|          30 | -44.16%  | -84.99%            | -73.30% |    -0.22 |       85 | 43.10%     | ok               |

## TLT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -7.14%   | -14.00%            | -11.47% |    -0.74 |       34 | 17.97%     | ok               |
|          45 | -13.63%  | -14.00%            | -14.92% |    -1.34 |       46 | 21.96%     | ok               |
|          40 | -16.46%  | -14.00%            | -18.39% |    -1.4  |       52 | 27.12%     | ok               |
|          35 | -18.72%  | -14.00%            | -21.31% |    -1.49 |       66 | 31.28%     | ok               |
|          30 | -23.82%  | -14.00%            | -25.55% |    -1.7  |       78 | 37.27%     | ok               |

## TMO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 45.90%   | 32.10%             | -8.17%  |     0.99 |       50 | 35.11%     | ok               |
|          45 | 46.19%   | 32.10%             | -9.69%  |     0.95 |       52 | 39.93%     | ok               |
|          35 | 48.23%   | 32.10%             | -13.84% |     0.9  |       63 | 49.25%     | ok               |
|          20 | 52.58%   | 32.10%             | -22.89% |     0.89 |       72 | 60.90%     | ok               |
|          15 | 50.90%   | 32.10%             | -28.16% |     0.86 |       70 | 64.23%     | ok               |

## TMUS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -6.01%   | -9.30%             | -41.04% |    -0.01 |       70 | 59.57%     | ok               |
|          30 | -5.56%   | -9.30%             | -33.05% |    -0.02 |       74 | 45.92%     | ok               |
|          20 | -10.57%  | -9.30%             | -39.79% |    -0.11 |       74 | 53.74%     | ok               |
|          25 | -11.45%  | -9.30%             | -39.29% |    -0.14 |       77 | 49.25%     | ok               |
|          50 | -9.72%   | -9.30%             | -32.38% |    -0.2  |       56 | 31.61%     | ok               |

## TRX-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 31.20%   | -5.80%             | -19.01% |     0.89 |       54 | 42.34%     | ok               |
|          30 | 32.91%   | -5.80%             | -21.53% |     0.89 |       58 | 52.30%     | ok               |
|          35 | 32.13%   | -5.80%             | -20.38% |     0.88 |       58 | 49.62%     | ok               |
|          20 | 31.58%   | -5.80%             | -24.64% |     0.8  |       57 | 59.00%     | ok               |
|          25 | 27.59%   | -5.80%             | -25.59% |     0.76 |       62 | 55.56%     | ok               |

## TSLA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 24.00%   | 46.33%             | -27.33% |     0.44 |       62 | 27.95%     | ok               |
|          40 | -6.73%   | 46.33%             | -47.77% |     0.11 |       61 | 32.95%     | ok               |
|          45 | -21.57%  | 46.33%             | -49.77% |    -0.1  |       67 | 30.45%     | ok               |
|          35 | -39.38%  | 46.33%             | -58.26% |    -0.35 |       74 | 35.11%     | ok               |
|          25 | -50.38%  | 46.33%             | -54.96% |    -0.52 |       72 | 42.26%     | ok               |

## TXN Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -6.08%   | 34.15%             | -43.40% |     0.03 |       70 | 31.28%     | ok               |
|          35 | -19.27%  | 34.15%             | -41.87% |    -0.18 |       84 | 44.76%     | ok               |
|          20 | -25.55%  | 34.15%             | -36.96% |    -0.23 |       76 | 54.74%     | ok               |
|          15 | -27.24%  | 34.15%             | -37.80% |    -0.24 |       81 | 59.07%     | ok               |
|          40 | -24.21%  | 34.15%             | -44.32% |    -0.28 |       78 | 42.26%     | ok               |

## UNH Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 26.42%   | -35.93%            | -25.54% |     0.48 |       72 | 48.25%     | ok               |
|          35 | 25.61%   | -35.93%            | -25.64% |     0.48 |       67 | 43.26%     | ok               |
|          15 | 23.17%   | -35.93%            | -26.07% |     0.44 |       78 | 63.23%     | ok               |
|          40 | 20.39%   | -35.93%            | -32.38% |     0.42 |       63 | 39.27%     | ok               |
|          20 | 20.93%   | -35.93%            | -26.96% |     0.42 |       73 | 56.91%     | ok               |

## UNI-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 138.73%  | -48.22%            | -22.21% |     1.16 |       52 | 27.59%     | ok               |
|          45 | 112.42%  | -48.22%            | -30.17% |     0.99 |       58 | 35.25%     | ok               |
|          40 | 87.70%   | -48.22%            | -43.84% |     0.85 |       66 | 41.95%     | ok               |
|          35 | 77.00%   | -48.22%            | -48.64% |     0.78 |       68 | 47.32%     | ok               |
|          25 | 28.19%   | -48.22%            | -62.04% |     0.5  |       80 | 56.13%     | ok               |

## UPS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -14.07%  | -20.87%            | -24.11% |    -0.24 |       46 | 25.62%     | ok               |
|          40 | -16.07%  | -20.87%            | -25.98% |    -0.25 |       62 | 35.11%     | ok               |
|          20 | -22.18%  | -20.87%            | -33.47% |    -0.31 |       80 | 52.58%     | ok               |
|          15 | -24.74%  | -20.87%            | -35.66% |    -0.36 |       82 | 56.07%     | ok               |
|          25 | -28.06%  | -20.87%            | -36.37% |    -0.46 |       73 | 49.08%     | ok               |

## USO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 6.06%    | 71.68%             | -38.00% |     0.23 |       74 | 37.94%     | ok               |
|          45 | 4.74%    | 71.68%             | -32.66% |     0.21 |       46 | 23.79%     | ok               |
|          15 | 2.84%    | 71.68%             | -34.50% |     0.2  |       67 | 41.76%     | ok               |
|          25 | -0.09%   | 71.68%             | -38.01% |     0.15 |       72 | 35.27%     | ok               |
|          50 | -2.42%   | 71.68%             | -28.71% |     0.09 |       46 | 21.96%     | ok               |

## VEA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 0.35%    | 33.96%             | -16.78% |     0.07 |       60 | 49.42%     | ok               |
|          20 | -1.62%   | 33.96%             | -16.98% |    -0.01 |       61 | 46.76%     | ok               |
|          25 | -6.47%   | 33.96%             | -18.04% |    -0.22 |       63 | 44.76%     | ok               |
|          30 | -6.99%   | 33.96%             | -17.88% |    -0.25 |       66 | 40.93%     | ok               |
|          35 | -9.01%   | 33.96%             | -18.15% |    -0.35 |       54 | 38.44%     | ok               |

## VIXY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -58.68%  | -54.86%            | -71.11% |    -0.67 |       38 | 9.15%      | ok               |
|          45 | -67.54%  | -54.86%            | -77.30% |    -0.87 |       58 | 14.14%     | ok               |
|          40 | -74.52%  | -54.86%            | -82.18% |    -0.99 |       72 | 18.14%     | ok               |
|          30 | -85.02%  | -54.86%            | -91.74% |    -1.15 |      102 | 32.45%     | ok               |
|          35 | -81.31%  | -54.86%            | -86.25% |    -1.16 |       98 | 24.96%     | ok               |

## VNQ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -14.14%  | 7.85%              | -22.16% |    -0.54 |       72 | 43.09%     | ok               |
|          20 | -15.80%  | 7.85%              | -23.83% |    -0.6  |       72 | 46.42%     | ok               |
|          15 | -16.70%  | 7.85%              | -24.73% |    -0.63 |       67 | 47.75%     | ok               |
|          50 | -13.42%  | 7.85%              | -19.49% |    -0.65 |       44 | 22.80%     | ok               |
|          45 | -14.52%  | 7.85%              | -21.38% |    -0.68 |       56 | 25.62%     | ok               |

## VTI Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 0.36%    | 31.16%             | -13.96% |     0.08 |       67 | 49.42%     | ok               |
|          15 | -7.42%   | 31.16%             | -15.70% |    -0.18 |       70 | 52.08%     | ok               |
|          25 | -11.10%  | 31.16%             | -16.10% |    -0.34 |       61 | 47.59%     | ok               |
|          35 | -16.38%  | 31.16%             | -21.19% |    -0.61 |       68 | 41.76%     | ok               |
|          40 | -16.25%  | 31.16%             | -20.73% |    -0.64 |       74 | 36.94%     | ok               |

## VWO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -9.66%   | 21.42%             | -25.84% |    -0.25 |       71 | 44.59%     | ok               |
|          15 | -10.32%  | 21.42%             | -23.70% |    -0.26 |       76 | 46.76%     | ok               |
|          45 | -12.37%  | 21.42%             | -23.20% |    -0.4  |       56 | 31.61%     | ok               |
|          40 | -13.19%  | 21.42%             | -23.50% |    -0.43 |       66 | 34.44%     | ok               |
|          30 | -16.65%  | 21.42%             | -25.04% |    -0.53 |       82 | 40.77%     | ok               |

## VZ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -3.19%   | 16.54%             | -12.96% |    -0.04 |       56 | 28.45%     | ok               |
|          25 | -17.46%  | 16.54%             | -26.32% |    -0.42 |       81 | 47.42%     | ok               |
|          20 | -22.33%  | 16.54%             | -35.02% |    -0.43 |       80 | 52.58%     | ok               |
|          35 | -18.96%  | 16.54%             | -26.97% |    -0.56 |       64 | 38.94%     | ok               |
|          45 | -18.69%  | 16.54%             | -26.23% |    -0.57 |       72 | 32.78%     | ok               |

## WFC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -8.60%   | 34.03%             | -20.08% |    -0.22 |       54 | 32.11%     | ok               |
|          35 | -12.72%  | 34.03%             | -27.31% |    -0.22 |       73 | 42.43%     | ok               |
|          45 | -13.87%  | 34.03%             | -25.74% |    -0.36 |       56 | 35.61%     | ok               |
|          20 | -22.61%  | 34.03%             | -33.14% |    -0.36 |       80 | 54.74%     | ok               |
|          40 | -14.71%  | 34.03%             | -24.62% |    -0.37 |       64 | 38.77%     | ok               |

## WIF-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 38.97%   | -86.85%            | -46.37% |     0.56 |       70 | 52.68%     | ok               |
|          25 | 8.34%    | -86.85%            | -48.78% |     0.35 |       68 | 48.85%     | ok               |
|          15 | -0.34%   | -86.85%            | -51.53% |     0.3  |       82 | 56.13%     | ok               |
|          30 | -10.36%  | -86.85%            | -57.19% |     0.19 |       67 | 45.79%     | ok               |
|          35 | -10.60%  | -86.85%            | -60.80% |     0.13 |       65 | 39.27%     | ok               |

## WMT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 33.20%   | 78.35%             | -12.87% |     0.99 |       38 | 34.44%     | ok               |
|          45 | 32.20%   | 78.35%             | -14.82% |     0.93 |       44 | 36.94%     | ok               |
|          35 | 26.85%   | 78.35%             | -18.90% |     0.75 |       62 | 44.76%     | ok               |
|          40 | 23.56%   | 78.35%             | -19.17% |     0.7  |       54 | 38.94%     | ok               |
|          15 | 8.56%    | 78.35%             | -26.82% |     0.28 |       82 | 59.23%     | ok               |

## XBI Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 4.90%    | 61.54%             | -16.08% |     0.21 |       52 | 32.78%     | ok               |
|          45 | 4.16%    | 61.54%             | -17.35% |     0.19 |       50 | 30.62%     | ok               |
|          35 | -4.79%   | 61.54%             | -20.38% |    -0.05 |       60 | 35.44%     | ok               |
|          50 | -4.69%   | 61.54%             | -18.20% |    -0.06 |       48 | 27.62%     | ok               |
|          30 | -6.78%   | 61.54%             | -21.53% |    -0.1  |       62 | 36.94%     | ok               |

## XLB Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -3.39%   | 12.47%             | -17.39% |    -0.06 |       54 | 29.62%     | ok               |
|          50 | -5.34%   | 12.47%             | -17.13% |    -0.15 |       44 | 24.79%     | ok               |
|          35 | -7.02%   | 12.47%             | -20.65% |    -0.19 |       56 | 32.78%     | ok               |
|          25 | -9.01%   | 12.47%             | -19.78% |    -0.25 |       60 | 39.43%     | ok               |
|          15 | -10.50%  | 12.47%             | -22.48% |    -0.28 |       66 | 44.26%     | ok               |

## XLC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 1.81%    | 30.74%             | -12.48% |     0.13 |       62 | 34.61%     | ok               |
|          30 | 0.51%    | 30.74%             | -12.33% |     0.08 |       61 | 46.76%     | ok               |
|          45 | -1.06%   | 30.74%             | -13.21% |     0.01 |       58 | 37.44%     | ok               |
|          25 | -2.76%   | 30.74%             | -15.42% |    -0.03 |       66 | 49.08%     | ok               |
|          20 | -3.30%   | 30.74%             | -15.26% |    -0.04 |       69 | 51.58%     | ok               |

## XLE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 4.62%    | 34.19%             | -28.77% |     0.2  |       73 | 48.92%     | ok               |
|          50 | -0.76%   | 34.19%             | -25.98% |     0.06 |       58 | 38.60%     | ok               |
|          35 | -2.41%   | 34.19%             | -26.44% |     0.03 |       71 | 45.59%     | ok               |
|          25 | -4.31%   | 34.19%             | -31.76% |    -0.01 |       81 | 52.58%     | ok               |
|          45 | -3.45%   | 34.19%             | -28.46% |    -0.01 |       62 | 41.10%     | ok               |

## XLF Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -7.01%   | 30.21%             | -19.58% |    -0.17 |       74 | 57.24%     | ok               |
|          20 | -8.39%   | 30.21%             | -18.01% |    -0.23 |       74 | 54.24%     | ok               |
|          25 | -15.19%  | 30.21%             | -23.22% |    -0.51 |       79 | 51.08%     | ok               |
|          30 | -15.65%  | 30.21%             | -23.61% |    -0.55 |       80 | 48.59%     | ok               |
|          35 | -18.88%  | 30.21%             | -25.07% |    -0.7  |       72 | 44.59%     | ok               |

## XLI Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 1.22%    | 32.82%             | -9.48%  |     0.1  |       85 | 51.91%     | ok               |
|          20 | -6.91%   | 32.82%             | -12.74% |    -0.21 |       79 | 45.92%     | ok               |
|          40 | -10.14%  | 32.82%             | -16.04% |    -0.4  |       80 | 34.94%     | ok               |
|          45 | -10.18%  | 32.82%             | -18.10% |    -0.43 |       74 | 31.95%     | ok               |
|          30 | -12.33%  | 32.82%             | -20.11% |    -0.47 |       82 | 41.93%     | ok               |

## XLK Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 42.25%   | 42.21%             | -18.51% |     0.75 |       54 | 51.25%     | ok               |
|          25 | 32.99%   | 42.21%             | -15.06% |     0.67 |       50 | 45.26%     | ok               |
|          20 | 33.42%   | 42.21%             | -19.61% |     0.66 |       56 | 48.09%     | ok               |
|          30 | 28.02%   | 42.21%             | -19.09% |     0.61 |       48 | 43.76%     | ok               |
|          35 | 10.11%   | 42.21%             | -21.79% |     0.3  |       60 | 40.27%     | ok               |

## XLM-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 19.15%   | -51.12%            | -51.61% |     0.41 |       69 | 53.26%     | ok               |
|          15 | 14.90%   | -51.12%            | -61.51% |     0.38 |       70 | 61.88%     | ok               |
|          30 | 2.19%    | -51.12%            | -54.74% |     0.25 |       71 | 50.57%     | ok               |
|          40 | 1.27%    | -51.12%            | -51.08% |     0.23 |       62 | 36.97%     | ok               |
|          20 | -4.43%   | -51.12%            | -63.17% |     0.2  |       70 | 55.94%     | ok               |

## XLP Threshold Sweep

|   threshold | return   | benchmark_return   | mdd    |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:-------|---------:|---------:|:-----------|:-----------------|
|          45 | 20.54%   | 17.40%             | -5.66% |     1.01 |       50 | 33.61%     | ok               |
|          40 | 18.66%   | 17.40%             | -7.32% |     0.91 |       66 | 36.77%     | ok               |
|          50 | 17.69%   | 17.40%             | -6.08% |     0.9  |       56 | 31.78%     | ok               |
|          30 | 17.17%   | 17.40%             | -8.04% |     0.8  |       61 | 42.60%     | ok               |
|          35 | 15.50%   | 17.40%             | -9.05% |     0.76 |       64 | 39.77%     | ok               |

## XLU Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 2.99%    | 24.83%             | -14.36% |     0.19 |       54 | 30.12%     | ok               |
|          45 | 1.86%    | 24.83%             | -15.30% |     0.13 |       58 | 31.28%     | ok               |
|          35 | 1.13%    | 24.83%             | -20.19% |     0.1  |       70 | 38.27%     | ok               |
|          40 | -2.63%   | 24.83%             | -18.38% |    -0.09 |       72 | 34.28%     | ok               |
|          30 | -3.25%   | 24.83%             | -20.87% |    -0.09 |       75 | 41.76%     | ok               |

## XLV Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -22.15%  | 25.82%             | -23.11% |    -0.99 |       76 | 38.44%     | ok               |
|          25 | -23.45%  | 25.82%             | -24.40% |    -1.04 |       76 | 40.60%     | ok               |
|          15 | -25.63%  | 25.82%             | -26.76% |    -1.09 |       83 | 44.59%     | ok               |
|          45 | -21.94%  | 25.82%             | -23.51% |    -1.11 |       60 | 27.45%     | ok               |
|          50 | -21.95%  | 25.82%             | -23.94% |    -1.15 |       56 | 24.79%     | ok               |

## XLY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -9.46%   | 23.68%             | -18.98% |    -0.18 |       82 | 53.74%     | ok               |
|          30 | -11.84%  | 23.68%             | -22.28% |    -0.29 |       84 | 46.59%     | ok               |
|          20 | -14.25%  | 23.68%             | -22.50% |    -0.34 |       78 | 50.42%     | ok               |
|          35 | -14.15%  | 23.68%             | -23.94% |    -0.39 |       86 | 43.93%     | ok               |
|          50 | -11.72%  | 23.68%             | -12.94% |    -0.41 |       66 | 30.12%     | ok               |

## XOM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 5.40%    | 36.99%             | -19.90% |     0.22 |       59 | 38.27%     | ok               |
|          30 | 4.26%    | 36.99%             | -20.29% |     0.19 |       59 | 37.44%     | ok               |
|          50 | 3.48%    | 36.99%             | -21.35% |     0.17 |       40 | 29.28%     | ok               |
|          45 | -1.68%   | 36.99%             | -23.33% |     0.03 |       44 | 30.45%     | ok               |
|          40 | -3.14%   | 36.99%             | -21.45% |    -0.01 |       54 | 33.78%     | ok               |

## XRP-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 12.59%   | -64.77%            | -33.31% |     0.34 |       76 | 45.59%     | ok               |
|          20 | 6.66%    | -64.77%            | -37.30% |     0.29 |       74 | 57.28%     | ok               |
|          15 | 5.11%    | -64.77%            | -38.27% |     0.28 |       75 | 61.88%     | ok               |
|          40 | -0.26%   | -64.77%            | -33.93% |     0.19 |       72 | 38.31%     | ok               |
|          45 | -2.51%   | -64.77%            | -34.12% |     0.15 |       62 | 31.99%     | ok               |

## YFI-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -38.61%  | -73.02%            | -57.62% |    -0.39 |       75 | 48.47%     | ok               |
|          15 | -47.54%  | -73.02%            | -65.43% |    -0.51 |       81 | 57.28%     | ok               |
|          30 | -46.16%  | -73.02%            | -55.00% |    -0.62 |       76 | 43.10%     | ok               |
|          20 | -53.43%  | -73.02%            | -67.75% |    -0.69 |       81 | 52.30%     | ok               |
|          35 | -49.30%  | -73.02%            | -52.19% |    -0.77 |       68 | 37.93%     | ok               |

## ZEC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 166.12%  | 1867.14%           | -30.64% |     0.99 |       44 | 27.97%     | ok               |
|          50 | 132.22%  | 1867.14%           | -41.34% |     0.91 |       42 | 24.71%     | ok               |
|          35 | 107.52%  | 1867.14%           | -50.84% |     0.81 |       52 | 32.18%     | ok               |
|          40 | 98.85%   | 1867.14%           | -54.22% |     0.78 |       50 | 30.84%     | ok               |
|          30 | 89.56%   | 1867.14%           | -56.50% |     0.75 |       54 | 34.87%     | ok               |
