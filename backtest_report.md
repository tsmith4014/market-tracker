# Market Tracker Backtest Report

_Generated: 2026-12-10T14:24:23+00:00_

## Data Sources

- Crypto: Kraken -> Coinbase -> CoinGecko OHLC -> CoinPaprika fallback chain.
- Stocks / ETFs / indices: Stooq -> Yahoo Finance fallback chain.
- Data rows are generated from real market APIs. Mock OHLCV rows are not generated.

## Data Freshness

- Rows: **92,835**
- Symbols: **161**
- Date range: **2024-07-19** to **2026-12-10**

## Latest Signals

| symbol     | date                |         close |   composite_score | signal   | data_source   |
|:-----------|:--------------------|--------------:|------------------:|:---------|:--------------|
| CMCSA      | 2026-12-09 00:00:00 |    27.17      |        54.8333    | LONG     | Yahoo Finance |
| CSCO       | 2026-12-09 00:00:00 |   120.57      |        51.25      | LONG     | Yahoo Finance |
| DE         | 2026-12-09 00:00:00 |   663.88      |        49.0833    | LONG     | Yahoo Finance |
| DIS        | 2026-12-09 00:00:00 |   133.17      |        70.25      | LONG     | Yahoo Finance |
| DXY-INDEX  | 2026-12-10 00:00:00 |   105.151     |        76.3441    | LONG     | Yahoo Finance |
| IBM        | 2026-12-09 00:00:00 |   283.59      |        77         | LONG     | Yahoo Finance |
| NEM        | 2026-12-09 00:00:00 |   114.58      |        53.6667    | LONG     | Yahoo Finance |
| TGT        | 2026-12-09 00:00:00 |   171.77      |        56.0833    | LONG     | Yahoo Finance |
| XBI        | 2026-12-09 00:00:00 |   160.52      |        65.5833    | LONG     | Yahoo Finance |
| XLB        | 2026-12-09 00:00:00 |    51.78      |        61.8333    | LONG     | Yahoo Finance |
| XLE        | 2026-12-09 00:00:00 |    62.82      |        37.1667    | LONG     | Yahoo Finance |
| XLI        | 2026-12-09 00:00:00 |   168.58      |        34.8333    | LONG     | Yahoo Finance |
| AAPL       | 2026-12-09 00:00:00 |   352.27      |        21.3333    | NEUTRAL  | Yahoo Finance |
| AAVE-USD   | 2026-12-10 00:00:00 |    94.41      |         6.91667   | NEUTRAL  | Kraken API    |
| ABBV       | 2026-12-09 00:00:00 |   291.54      |        40.5       | NEUTRAL  | Yahoo Finance |
| ADA-USD    | 2026-12-10 00:00:00 |     0.128691  |       -27.6667    | NEUTRAL  | Kraken API    |
| AGG        | 2026-12-09 00:00:00 |    95.91      |        11.3333    | NEUTRAL  | Yahoo Finance |
| ALGO-USD   | 2026-12-10 00:00:00 |     0.09252   |         3.16667   | NEUTRAL  | Kraken API    |
| AMAT       | 2026-12-09 00:00:00 |   325.98      |       -47.6667    | NEUTRAL  | Yahoo Finance |
| AMD        | 2026-12-09 00:00:00 |   437.85      |       -43.9167    | NEUTRAL  | Yahoo Finance |
| AMGN       | 2026-12-09 00:00:00 |   481.92      |        67.3333    | NEUTRAL  | Yahoo Finance |
| AMZN       | 2026-12-09 00:00:00 |   257.55      |        23.1667    | NEUTRAL  | Yahoo Finance |
| APT-USD    | 2026-12-10 00:00:00 |     0.3542    |       -24.6667    | NEUTRAL  | Kraken API    |
| ARB-USD    | 2026-12-10 00:00:00 |     0.1005    |       -34.1667    | NEUTRAL  | Kraken API    |
| ARKK       | 2026-12-09 00:00:00 |    72.06      |        -2.58333   | NEUTRAL  | Yahoo Finance |
| AVAX-USD   | 2026-12-10 00:00:00 |     5.73      |       -22.6667    | NEUTRAL  | Kraken API    |
| AVGO       | 2026-12-09 00:00:00 |   316.37      |       -68.5       | NEUTRAL  | Yahoo Finance |
| BA         | 2026-12-09 00:00:00 |   162.4       |       -24.25      | NEUTRAL  | Yahoo Finance |
| BCH-USD    | 2026-12-10 00:00:00 |   183.94      |       -39.5       | NEUTRAL  | Kraken API    |
| BLK        | 2026-12-09 00:00:00 |  1139.51      |        -4.58333   | NEUTRAL  | Yahoo Finance |
| BND        | 2026-12-09 00:00:00 |    71.13      |        11.3333    | NEUTRAL  | Yahoo Finance |
| BONK-USD   | 2026-12-10 00:00:00 |     1.893e-06 |       -36.1667    | NEUTRAL  | Kraken API    |
| CAT        | 2026-12-09 00:00:00 |   574.87      |       -31.8333    | NEUTRAL  | Yahoo Finance |
| CL         | 2026-12-09 00:00:00 |    99.47      |        39         | NEUTRAL  | Yahoo Finance |
| COP        | 2026-12-09 00:00:00 |   136.12      |       -16.6667    | NEUTRAL  | Yahoo Finance |
| COST       | 2026-12-09 00:00:00 |  1081.25      |         9.16667   | NEUTRAL  | Yahoo Finance |
| CRV-USD    | 2026-12-10 00:00:00 |     0.13161   |       -28         | NEUTRAL  | Kraken API    |
| CVX        | 2026-12-09 00:00:00 |   212.37      |         2.16667   | NEUTRAL  | Yahoo Finance |
| DBC        | 2026-12-09 00:00:00 |    29.73      |        16.1667    | NEUTRAL  | Yahoo Finance |
| DIA        | 2026-12-09 00:00:00 |   507.6       |        11.6667    | NEUTRAL  | Yahoo Finance |
| DOGE-USD   | 2026-12-10 00:00:00 |     0.0484039 |       -60.25      | NEUTRAL  | Kraken API    |
| DOT-USD    | 2026-12-10 00:00:00 |     0.5413    |       -27.9167    | NEUTRAL  | Kraken API    |
| EEM        | 2026-12-09 00:00:00 |    59         |       -20.5833    | NEUTRAL  | Yahoo Finance |
| EFA        | 2026-12-09 00:00:00 |   101.8       |         2.66667   | NEUTRAL  | Yahoo Finance |
| EOG        | 2026-12-09 00:00:00 |   150.11      |       -10.3333    | NEUTRAL  | Yahoo Finance |
| ETC-USD    | 2026-12-10 00:00:00 |     4.616     |       -62.8333    | NEUTRAL  | Kraken API    |
| ETH-USD    | 2026-12-10 00:00:00 |  1468         |       -19         | NEUTRAL  | Kraken API    |
| EWJ        | 2026-12-09 00:00:00 |    90.12      |         3.16667   | NEUTRAL  | Yahoo Finance |
| FCX        | 2026-12-09 00:00:00 |    53.89      |       -15.0833    | NEUTRAL  | Yahoo Finance |
| FET-USD    | 2026-12-10 00:00:00 |     0.0914    |       -64.8333    | NEUTRAL  | Kraken API    |
| FIL-USD    | 2026-12-10 00:00:00 |     0.4021    |       -29.6667    | NEUTRAL  | Kraken API    |
| GDX        | 2026-12-09 00:00:00 |    84.27      |        26.6667    | NEUTRAL  | Yahoo Finance |
| GDXJ       | 2026-12-09 00:00:00 |   102.32      |        20.9167    | NEUTRAL  | Yahoo Finance |
| GE         | 2026-12-09 00:00:00 |   346.12      |        46.8333    | NEUTRAL  | Yahoo Finance |
| GLD        | 2026-12-09 00:00:00 |   352.71      |        -2.58333   | NEUTRAL  | Yahoo Finance |
| GOOGL      | 2026-12-09 00:00:00 |   282.54      |       -39.5       | NEUTRAL  | Yahoo Finance |
| GRT-USD    | 2026-12-10 00:00:00 |     0.01492   |       -35.25      | NEUTRAL  | Kraken API    |
| HBAR-USD   | 2026-12-10 00:00:00 |     0.04847   |       -33.9167    | NEUTRAL  | Kraken API    |
| HD         | 2026-12-09 00:00:00 |   350.62      |        47.8333    | NEUTRAL  | Yahoo Finance |
| HON        | 2026-12-09 00:00:00 |   235.83      |        54.3333    | NEUTRAL  | Yahoo Finance |
| HYG        | 2026-12-09 00:00:00 |    76.34      |       -26.75      | NEUTRAL  | Yahoo Finance |
| IEF        | 2026-12-09 00:00:00 |    91.26      |        18         | NEUTRAL  | Yahoo Finance |
| IEMG       | 2026-12-09 00:00:00 |    72.11      |       -31.8333    | NEUTRAL  | Yahoo Finance |
| INJ-USD    | 2026-12-10 00:00:00 |     5.17      |       -54.5833    | NEUTRAL  | Kraken API    |
| INTC       | 2026-12-09 00:00:00 |    57.55      |       -33.8333    | NEUTRAL  | Yahoo Finance |
| INTU       | 2026-12-09 00:00:00 |   284.44      |       -29.5833    | NEUTRAL  | Yahoo Finance |
| ITA        | 2026-12-09 00:00:00 |    74         |        58.0833    | NEUTRAL  | Yahoo Finance |
| IWM        | 2026-12-09 00:00:00 |   272.44      |        -5.83333   | NEUTRAL  | Yahoo Finance |
| JNJ        | 2026-12-09 00:00:00 |   266.58      |       -35.8333    | NEUTRAL  | Yahoo Finance |
| KO         | 2026-12-09 00:00:00 |    96.08      |        26.3333    | NEUTRAL  | Yahoo Finance |
| LDO-USD    | 2026-12-10 00:00:00 |     0.193     |       -26.6667    | NEUTRAL  | Kraken API    |
| LIN        | 2026-12-09 00:00:00 |   519.96      |         2.83333   | NEUTRAL  | Yahoo Finance |
| LINK-USD   | 2026-12-10 00:00:00 |     7.40385   |       -68.5833    | NEUTRAL  | Kraken API    |
| LLY        | 2026-12-09 00:00:00 |  1407.69      |        47         | NEUTRAL  | Yahoo Finance |
| LRCX       | 2026-12-09 00:00:00 |   191.72      |       -52.1667    | NEUTRAL  | Yahoo Finance |
| LTC-USD    | 2026-12-10 00:00:00 |    35.67      |       -60.8333    | NEUTRAL  | Kraken API    |
| MCD        | 2026-12-09 00:00:00 |   282.3       |        28.1667    | NEUTRAL  | Yahoo Finance |
| META       | 2026-12-09 00:00:00 |   651.17      |        56.5833    | NEUTRAL  | Yahoo Finance |
| MPC        | 2026-12-09 00:00:00 |   365.9       |         6.25      | NEUTRAL  | Yahoo Finance |
| MRK        | 2026-12-09 00:00:00 |   141.91      |        17.6667    | NEUTRAL  | Yahoo Finance |
| MU         | 2026-12-09 00:00:00 |   739.08      |       -10.5833    | NEUTRAL  | Yahoo Finance |
| NEAR-USD   | 2026-12-10 00:00:00 |     2.7371    |       -37.5833    | NEUTRAL  | Kraken API    |
| NFLX       | 2026-12-09 00:00:00 |    59.94      |       -21.0833    | NEUTRAL  | Yahoo Finance |
| NKE        | 2026-12-09 00:00:00 |    35.25      |       -37.3333    | NEUTRAL  | Yahoo Finance |
| NOW        | 2026-12-09 00:00:00 |    83.98      |       -19.25      | NEUTRAL  | Yahoo Finance |
| OP-USD     | 2026-12-10 00:00:00 |     0.06207   |       -22.6667    | NEUTRAL  | Kraken API    |
| OXY        | 2026-12-09 00:00:00 |    54.4       |       -22.8333    | NEUTRAL  | Yahoo Finance |
| PEP        | 2026-12-09 00:00:00 |   136.46      |       -64.5       | NEUTRAL  | Yahoo Finance |
| PEPE-USD   | 2026-12-10 00:00:00 |     3.668e-06 |         1.41667   | NEUTRAL  | Kraken API    |
| PFE        | 2026-12-09 00:00:00 |    28.37      |        17.9167    | NEUTRAL  | Yahoo Finance |
| PG         | 2026-12-09 00:00:00 |   176.53      |        46.1667    | NEUTRAL  | Yahoo Finance |
| PM         | 2026-12-09 00:00:00 |   187.47      |        15         | NEUTRAL  | Yahoo Finance |
| QCOM       | 2026-12-09 00:00:00 |   160.97      |       -56.8333    | NEUTRAL  | Yahoo Finance |
| QQQ        | 2026-12-09 00:00:00 |   653.69      |       -34.75      | NEUTRAL  | Yahoo Finance |
| RTX        | 2026-12-09 00:00:00 |   205.62      |        56.3333    | NEUTRAL  | Yahoo Finance |
| SBUX       | 2026-12-09 00:00:00 |   108.08      |         8.66667   | NEUTRAL  | Yahoo Finance |
| SCHW       | 2026-12-09 00:00:00 |    93.41      |       -11.8333    | NEUTRAL  | Yahoo Finance |
| SHIB-USD   | 2026-12-10 00:00:00 |     3.287e-06 |       -22.6667    | NEUTRAL  | Kraken API    |
| SHY        | 2026-12-09 00:00:00 |    81.28      |       -43.75      | NEUTRAL  | Yahoo Finance |
| SKY-USD    | 2026-12-10 00:00:00 |     0.04301   |       -30.9167    | NEUTRAL  | Kraken API    |
| SLB        | 2026-12-09 00:00:00 |    48.6       |       -15.0833    | NEUTRAL  | Yahoo Finance |
| SLV        | 2026-12-09 00:00:00 |    42.51      |        -4.58333   | NEUTRAL  | Yahoo Finance |
| SOL-USD    | 2026-12-10 00:00:00 |    60.26      |       -50.25      | NEUTRAL  | Kraken API    |
| SOXX       | 2026-12-09 00:00:00 |   135.55      |       -44         | NEUTRAL  | Yahoo Finance |
| T          | 2026-12-09 00:00:00 |    22.33      |       -17.5833    | NEUTRAL  | Yahoo Finance |
| TIA-USD    | 2026-12-10 00:00:00 |     0.2504    |       -52         | NEUTRAL  | Kraken API    |
| TLT        | 2026-12-09 00:00:00 |    81.07      |        15.0833    | NEUTRAL  | Yahoo Finance |
| TMO        | 2026-12-09 00:00:00 |   696.4       |        51.1667    | NEUTRAL  | Yahoo Finance |
| TMUS       | 2026-12-09 00:00:00 |   163.15      |       -57.8333    | NEUTRAL  | Yahoo Finance |
| TSLA       | 2026-12-09 00:00:00 |   349.02      |       -61.5833    | NEUTRAL  | Yahoo Finance |
| TXN        | 2026-12-09 00:00:00 |   284.52      |       -26.25      | NEUTRAL  | Yahoo Finance |
| UNH        | 2026-12-09 00:00:00 |   359.68      |        -3.33333   | NEUTRAL  | Yahoo Finance |
| UNI-USD    | 2026-12-10 00:00:00 |     3.8987    |       -26.6667    | NEUTRAL  | Kraken API    |
| UPS        | 2026-12-09 00:00:00 |   113.8       |        47         | NEUTRAL  | Yahoo Finance |
| USO        | 2026-12-09 00:00:00 |   137.22      |         6.16667   | NEUTRAL  | Yahoo Finance |
| VEA        | 2026-12-09 00:00:00 |    68.13      |         3.16667   | NEUTRAL  | Yahoo Finance |
| VIXY       | 2026-12-09 00:00:00 |    19.26      |       -29.5833    | NEUTRAL  | Yahoo Finance |
| VNQ        | 2026-12-09 00:00:00 |    96.28      |        38         | NEUTRAL  | Yahoo Finance |
| VTI        | 2026-12-09 00:00:00 |   357.97      |       -27.75      | NEUTRAL  | Yahoo Finance |
| VWO        | 2026-12-09 00:00:00 |    54.16      |       -20.5833    | NEUTRAL  | Yahoo Finance |
| VZ         | 2026-12-09 00:00:00 |    48.4       |        46.8333    | NEUTRAL  | Yahoo Finance |
| WFC        | 2026-12-09 00:00:00 |    79.37      |       -26.5833    | NEUTRAL  | Yahoo Finance |
| WIF-USD    | 2026-12-10 00:00:00 |     0.1191    |       -40.9167    | NEUTRAL  | Kraken API    |
| WMT        | 2026-12-09 00:00:00 |   126.22      |       -10.8333    | NEUTRAL  | Yahoo Finance |
| XLC        | 2026-12-09 00:00:00 |   111.34      |        52.25      | NEUTRAL  | Yahoo Finance |
| XLF        | 2026-12-09 00:00:00 |    56.2       |         2.41667   | NEUTRAL  | Yahoo Finance |
| XLK        | 2026-12-09 00:00:00 |   160.87      |       -27         | NEUTRAL  | Yahoo Finance |
| XLP        | 2026-12-09 00:00:00 |    91.39      |        42.5       | NEUTRAL  | Yahoo Finance |
| XLU        | 2026-12-09 00:00:00 |    43.72      |        24.75      | NEUTRAL  | Yahoo Finance |
| XLV        | 2026-12-09 00:00:00 |   183.81      |        49         | NEUTRAL  | Yahoo Finance |
| XLY        | 2026-12-09 00:00:00 |   116.71      |         0.0833333 | NEUTRAL  | Yahoo Finance |
| XOM        | 2026-12-09 00:00:00 |   163.31      |        19.1667    | NEUTRAL  | Yahoo Finance |
| XRP-USD    | 2026-12-10 00:00:00 |     0.80568   |       -38.3333    | NEUTRAL  | Kraken API    |
| YFI-USD    | 2026-12-10 00:00:00 |  1427.1       |       -20.6667    | NEUTRAL  | Kraken API    |
| ZEC-USD    | 2026-12-10 00:00:00 |   781         |       -20.0833    | NEUTRAL  | Kraken API    |
| ADBE       | 2026-12-09 00:00:00 |   208.1       |       -41.5       | SHORT    | Yahoo Finance |
| ATOM-USD   | 2026-12-10 00:00:00 |     1.014     |       -51.6667    | SHORT    | Kraken API    |
| BAC        | 2026-12-09 00:00:00 |    46.44      |       -51.3333    | SHORT    | Yahoo Finance |
| BITO       | 2026-12-09 00:00:00 |    13.29      |       -42.4167    | SHORT    | Yahoo Finance |
| BTC-USD    | 2026-12-10 00:00:00 | 48170.1       |       -50.6667    | SHORT    | Kraken API    |
| C          | 2026-12-09 00:00:00 |   112.55      |       -52.75      | SHORT    | Yahoo Finance |
| COMP-USD   | 2026-12-10 00:00:00 |    10.95      |       -57.3333    | SHORT    | Kraken API    |
| CRM        | 2026-12-09 00:00:00 |   174.77      |       -33.0833    | SHORT    | Yahoo Finance |
| DASH-USD   | 2026-12-10 00:00:00 |    29.028     |       -57.3333    | SHORT    | Kraken API    |
| FXI        | 2026-12-09 00:00:00 |    31.3       |       -52.4167    | SHORT    | Yahoo Finance |
| GS         | 2026-12-09 00:00:00 |   816.21      |       -47.4167    | SHORT    | Yahoo Finance |
| IBIT       | 2026-12-09 00:00:00 |    28.37      |       -42.4167    | SHORT    | Yahoo Finance |
| ICP-USD    | 2026-12-10 00:00:00 |     1.606     |       -55.3333    | SHORT    | Kraken API    |
| JPM        | 2026-12-09 00:00:00 |   312.69      |       -40.5833    | SHORT    | Yahoo Finance |
| MS         | 2026-12-09 00:00:00 |   168.44      |       -49.5833    | SHORT    | Yahoo Finance |
| MSFT       | 2026-12-09 00:00:00 |   457.89      |       -39.3333    | SHORT    | Yahoo Finance |
| NVDA       | 2026-12-09 00:00:00 |   132.82      |       -52.0833    | SHORT    | Yahoo Finance |
| ORCL       | 2026-12-09 00:00:00 |    99.35      |       -54.25      | SHORT    | Yahoo Finance |
| POL-USD    | 2026-12-10 00:00:00 |     0.06206   |       -49.5833    | SHORT    | Kraken API    |
| RENDER-USD | 2026-12-10 00:00:00 |     1.107     |       -50.3333    | SHORT    | Kraken API    |
| SMH        | 2026-12-09 00:00:00 |   435.76      |       -32.75      | SHORT    | Yahoo Finance |
| SNX-USD    | 2026-12-10 00:00:00 |     0.1196    |       -50.3333    | SHORT    | Kraken API    |
| SPY        | 2026-12-09 00:00:00 |   724.75      |       -31.25      | SHORT    | Yahoo Finance |
| SUSHI-USD  | 2026-12-10 00:00:00 |     0.1321    |       -33.1667    | SHORT    | Kraken API    |
| TRX-USD    | 2026-12-10 00:00:00 |     0.270751  |       -59.1667    | SHORT    | Kraken API    |
| XLM-USD    | 2026-12-10 00:00:00 |     0.11958   |       -34         | SHORT    | Kraken API    |

## Edge Summary

- Symbols with trades: **161** of 161
- Beat buy-and-hold: **38.51%** of traded symbols
- Positive return: **36.02%** of traded symbols
- Median strategy return: **-7.36%** (benchmark **16.14%**)
- Median excess vs benchmark: **-22.35%**
- Median Sharpe: **-0.03**
- Median exposure: **44.93%**

> Edge is real only if both _beat buy-and-hold_ and _median excess_ are convincingly positive across many symbols. Treat a single high-return symbol as noise.

## Portfolio Backtest

Actual capital-allocation books (not per-symbol averages). Benchmarks: `equal_weight_buyhold` (whole tracked universe), `spy_buyhold` (100% SPY), and `sixty_forty` (60% SPY / 40% AGG). `high_conf_voltarget` inverse-vol-weights the HIGH-confidence book; `conviction_long_short` is market-neutral. Judge on **Sharpe** and **max_drawdown** out-of-sample, not raw return: a fully-invested long book wins on return in a bull market but carries all the risk.

| strategy              | scope         | ann_return   | ann_vol   |   sharpe | max_drawdown   | total_return   |   avg_gross_exposure |
|:----------------------|:--------------|:-------------|:----------|---------:|:---------------|:---------------|---------------------:|
| equal_weight_buyhold  | full          | 3.10%        | 28.02%    |     0.11 | -39.53%        | -2.48%         |                 1    |
| equal_weight_buyhold  | out_of_sample | 12.84%       | 26.18%    |     0.49 | -24.61%        | 10.54%         |                 1    |
| all_signals_ew        | full          | -12.21%      | 24.14%    |    -0.51 | -51.15%        | -36.78%        |                 1    |
| all_signals_ew        | out_of_sample | -7.36%       | 22.70%    |    -0.32 | -22.67%        | -10.03%        |                 1    |
| high_conf_ew          | full          | -7.19%       | 30.09%    |    -0.24 | -42.95%        | -29.82%        |                 0.89 |
| high_conf_ew          | out_of_sample | 1.07%        | 26.61%    |     0.04 | -27.61%        | -2.60%         |                 0.89 |
| high_conf_voltarget   | full          | -9.29%       | 26.70%    |    -0.35 | -38.43%        | -32.18%        |                 0.89 |
| high_conf_voltarget   | out_of_sample | -4.55%       | 21.52%    |    -0.21 | -26.59%        | -7.06%         |                 0.89 |
| conviction_long_short | full          | -18.94%      | 22.17%    |    -0.85 | -52.92%        | -47.76%        |                 0.96 |
| conviction_long_short | out_of_sample | -10.30%      | 18.65%    |    -0.55 | -21.18%        | -12.02%        |                 0.96 |
| spy_buyhold           | full          | 0.15%        | 14.22%    |     0.01 | -19.00%        | -2.55%         |                 0.79 |
| spy_buyhold           | out_of_sample | -5.92%       | 11.40%    |    -0.52 | -16.27%        | -6.75%         |                 0.79 |
| sixty_forty           | full          | -0.43%       | 8.88%     |    -0.05 | -12.06%        | -2.45%         |                 0.79 |
| sixty_forty           | out_of_sample | -4.98%       | 7.33%     |    -0.68 | -10.97%        | -5.43%         |                 0.79 |

## Walk-Forward Robustness

Each book measured across contiguous time folds (each a different regime). A book has durable edge only if `mean_sharpe` is positive, `min_sharpe` isn't deeply negative, and `pct_positive_folds` is high — a single great fold doesn't count. `fold_sharpes` lists each fold oldest-to-newest.

| strategy              |   n_folds |   mean_sharpe |   median_sharpe |   min_sharpe | pct_positive_folds   | mean_return   | fold_sharpes                 |
|:----------------------|----------:|--------------:|----------------:|-------------:|:---------------------|:--------------|:-----------------------------|
| equal_weight_buyhold  |         5 |          0.31 |            0.47 |        -1.04 | 80.00%               | 0.56%         | 0.94;0.97;-1.04;0.47;0.19    |
| all_signals_ew        |         5 |         -0.75 |           -0.81 |        -1.82 | 20.00%               | -8.44%        | -1.82;-1.34;-0.01;-0.81;0.25 |
| high_conf_ew          |         5 |         -0.24 |           -0.15 |        -1.62 | 40.00%               | -6.09%        | 0.51;-1.62;0.36;-0.28;-0.15  |
| high_conf_voltarget   |         5 |         -0.38 |           -0.38 |        -1.73 | 40.00%               | -6.93%        | 0.57;-1.73;0.30;-0.38;-0.65  |
| conviction_long_short |         5 |         -1.01 |           -1.27 |        -2.18 | 40.00%               | -11.52%       | -2.18;-1.27;0.17;-2.07;0.27  |
| spy_buyhold           |         5 |         -0.18 |           -0.09 |        -1.73 | 40.00%               | -0.27%        | 0.81;0.64;-0.56;-0.09;-1.73  |
| sixty_forty           |         5 |         -0.27 |           -0.39 |        -1.85 | 40.00%               | -0.38%        | 0.83;0.66;-0.60;-0.39;-1.85  |

## Strategy Comparison

Each decision rule backtested over the same data. `out_of_sample` is the most recent ~35% of each symbol's history (unseen tail). A rule has real edge only if `median_excess` and `beat_benchmark_pct` stay positive out-of-sample, not just full-sample.

| strategy        | scope         |   symbols | beat_benchmark_pct   | positive_pct   | median_return   | median_benchmark   | median_excess   |   median_sharpe |   total_trades |
|:----------------|:--------------|----------:|:---------------------|:---------------|:----------------|:-------------------|:----------------|----------------:|---------------:|
| trend           | full          |       161 | 38.51%               | 36.02%         | -7.36%          | 16.14%             | -22.35%         |           -0.03 |          11431 |
| trend           | out_of_sample |       161 | 47.83%               | 44.72%         | -1.26%          | -4.49%             | -1.20%          |           -0.06 |           3968 |
| mean_reversion  | full          |       159 | 42.77%               | 50.31%         | 0.07%           | 16.14%             | -13.84%         |            0.04 |           1280 |
| mean_reversion  | out_of_sample |       131 | 62.60%               | 58.02%         | 0.41%           | -4.81%             | 4.63%           |            0.54 |            442 |
| regime_adaptive | full          |       161 | 38.51%               | 36.02%         | -8.04%          | 16.14%             | -22.78%         |           -0.03 |          11698 |
| regime_adaptive | out_of_sample |       161 | 48.45%               | 45.96%         | -1.25%          | -4.49%             | -1.18%          |           -0.06 |           4075 |

## Signal Calibration

Realized forward return in the signal's direction, grouped by confidence. HIGH should outrank LOW for the confidence score to be meaningful.

| confidence_level   |   horizon |     n | mean_return   | median_return   | win_rate   |
|:-------------------|----------:|------:|:--------------|:----------------|:-----------|
| HIGH               |         5 |  7472 | 0.18%         | 0.08%           | 51.26%     |
| MEDIUM             |         5 | 29865 | 0.15%         | 0.09%           | 50.97%     |
| LOW                |         5 |  3741 | -0.12%        | -0.17%          | 48.33%     |
| ALL                |         5 | 41078 | 0.13%         | 0.06%           | 50.78%     |
| HIGH               |        10 |  7439 | 0.54%         | 0.13%           | 51.51%     |
| MEDIUM             |        10 | 29649 | 0.44%         | 0.15%           | 51.30%     |
| LOW                |        10 |  3706 | -0.19%        | -0.12%          | 48.97%     |
| ALL                |        10 | 40794 | 0.40%         | 0.13%           | 51.13%     |
| HIGH               |        20 |  7339 | 1.29%         | 0.31%           | 52.43%     |
| MEDIUM             |        20 | 29033 | 1.40%         | 0.73%           | 54.23%     |
| LOW                |        20 |  3617 | 0.19%         | -0.17%          | 49.13%     |
| ALL                |        20 | 39989 | 1.27%         | 0.59%           | 53.44%     |

## Backtest Summary

### Data Quality / Signal Availability

- **ok**: 161 symbols

| symbol     |   trades | return   | benchmark_return   | mdd     |   sharpe | exposure   | skipped_reason   |
|:-----------|---------:|:---------|:-------------------|:--------|---------:|:-----------|:-----------------|
| AAPL       |       67 | -12.08%  | 57.05%             | -20.65% |    -0.16 | 45.26%     | ok               |
| AAVE-USD   |       77 | -50.30%  | -66.69%            | -68.71% |    -0.43 | 43.87%     | ok               |
| ABBV       |       64 | -14.99%  | 69.19%             | -30.52% |    -0.27 | 48.92%     | ok               |
| ADA-USD    |       74 | -20.94%  | -77.83%            | -52.70% |    -0.03 | 48.28%     | ok               |
| ADBE       |       72 | -0.05%   | -62.23%            | -31.20% |     0.14 | 52.75%     | ok               |
| AGG        |       66 | -7.36%   | -2.18%             | -10.55% |    -1.11 | 35.94%     | ok               |
| ALGO-USD   |       78 | -16.97%  | -47.39%            | -42.57% |     0.06 | 41.95%     | ok               |
| AMAT       |       71 | -29.86%  | 55.04%             | -51.11% |    -0.16 | 50.25%     | ok               |
| AMD        |       52 | 41.00%   | 188.86%            | -38.64% |     0.56 | 35.77%     | ok               |
| AMGN       |       65 | -14.86%  | 45.47%             | -34.19% |    -0.24 | 51.91%     | ok               |
| AMZN       |       82 | -55.49%  | 40.64%             | -57.23% |    -1.61 | 37.60%     | ok               |
| APT-USD    |       72 | 12.32%   | -92.04%            | -56.73% |     0.37 | 44.06%     | ok               |
| ARB-USD    |       77 | -5.41%   | -69.43%            | -44.81% |     0.23 | 44.44%     | ok               |
| ARKK       |       83 | -29.18%  | 54.54%             | -34.60% |    -0.4  | 44.93%     | ok               |
| ATOM-USD   |       86 | -65.57%  | -74.95%            | -69.94% |    -1.1  | 46.93%     | ok               |
| AVAX-USD   |       66 | -40.24%  | -68.17%            | -51.10% |    -0.4  | 40.80%     | ok               |
| AVGO       |       66 | -13.26%  | 101.06%            | -44.82% |     0    | 37.94%     | ok               |
| BA         |       59 | 23.79%   | -9.61%             | -24.47% |     0.48 | 53.74%     | ok               |
| BAC        |       84 | -1.78%   | 8.25%              | -19.95% |     0.03 | 49.58%     | ok               |
| BCH-USD    |       82 | -18.61%  | -62.89%            | -54.04% |     0    | 48.47%     | ok               |
| BITO       |       80 | 15.65%   | -71.77%            | -37.35% |     0.35 | 42.26%     | ok               |
| BLK        |       79 | -13.66%  | 37.17%             | -26.90% |    -0.31 | 45.26%     | ok               |
| BND        |       74 | -8.36%   | -2.19%             | -11.48% |    -1.26 | 36.61%     | ok               |
| BONK-USD   |       70 | 2.00%    | -91.70%            | -50.68% |     0.28 | 44.83%     | ok               |
| BTC-USD    |       77 | 4.09%    | -55.51%            | -25.52% |     0.21 | 55.36%     | ok               |
| C          |       83 | -35.14%  | 72.78%             | -37.41% |    -0.77 | 46.26%     | ok               |
| CAT        |       70 | 40.48%   | 65.37%             | -18.46% |     0.64 | 52.41%     | ok               |
| CL         |       58 | 6.47%    | 1.42%              | -14.32% |     0.26 | 38.94%     | ok               |
| CMCSA      |       86 | -35.62%  | -27.67%            | -45.88% |    -0.84 | 45.92%     | ok               |
| COMP-USD   |       95 | -31.64%  | -73.08%            | -52.17% |    -0.13 | 48.28%     | ok               |
| COP        |       68 | -16.35%  | 19.04%             | -39.33% |    -0.21 | 44.26%     | ok               |
| COST       |       58 | 2.67%    | 29.01%             | -31.32% |     0.15 | 42.76%     | ok               |
| CRM        |       68 | -14.48%  | -29.42%            | -34.87% |    -0.09 | 48.42%     | ok               |
| CRV-USD    |       64 | 166.67%  | -74.25%            | -39.49% |     1.17 | 37.93%     | ok               |
| CSCO       |       64 | 0.43%    | 154.80%            | -29.91% |     0.13 | 51.41%     | ok               |
| CVX        |       73 | -15.48%  | 33.44%             | -26.75% |    -0.33 | 44.59%     | ok               |
| DASH-USD   |       59 | -10.71%  | 46.33%             | -64.43% |     0.32 | 30.27%     | ok               |
| DBC        |       66 | -8.70%   | 31.67%             | -24.10% |    -0.22 | 37.27%     | ok               |
| DE         |       76 | -10.16%  | 75.60%             | -19.72% |    -0.12 | 42.93%     | ok               |
| DIA        |       72 | -12.00%  | 25.97%             | -15.12% |    -0.64 | 40.93%     | ok               |
| DIS        |       62 | 16.17%   | 39.10%             | -28.33% |     0.42 | 49.25%     | ok               |
| DOGE-USD   |       69 | -31.42%  | -71.19%            | -64.54% |    -0.18 | 47.13%     | ok               |
| DOT-USD    |       80 | -51.92%  | -83.93%            | -63.18% |    -0.48 | 43.30%     | ok               |
| DXY-INDEX  |       40 | 0.84%    | -2.60%             | -5.13%  |     0.16 | 33.77%     | ok               |
| EEM        |       68 | -5.92%   | 38.04%             | -23.19% |    -0.08 | 41.60%     | ok               |
| EFA        |       66 | -12.15%  | 28.00%             | -13.66% |    -0.51 | 37.60%     | ok               |
| EOG        |       77 | -33.75%  | 16.14%             | -46.23% |    -0.75 | 42.60%     | ok               |
| ETC-USD    |       56 | 8.93%    | -72.29%            | -45.54% |     0.29 | 37.93%     | ok               |
| ETH-USD    |       65 | 124.70%  | -42.26%            | -30.11% |     1.16 | 50.19%     | ok               |
| EWJ        |       72 | -28.19%  | 28.82%             | -29.29% |    -0.95 | 37.77%     | ok               |
| FCX        |       71 | -22.18%  | 17.41%             | -46.57% |    -0.15 | 48.59%     | ok               |
| FET-USD    |       81 | -34.58%  | -86.39%            | -66.52% |    -0.09 | 46.93%     | ok               |
| FIL-USD    |       61 | 9.80%    | -82.36%            | -58.54% |     0.33 | 39.08%     | ok               |
| FXI        |       48 | -1.13%   | 21.22%             | -23.91% |     0.06 | 32.78%     | ok               |
| GDX        |       68 | -5.37%   | 125.38%            | -34.29% |     0.06 | 44.26%     | ok               |
| GDXJ       |       72 | -29.45%  | 122.92%            | -37.37% |    -0.31 | 43.93%     | ok               |
| GE         |       89 | -22.74%  | 117.51%            | -33.43% |    -0.34 | 50.75%     | ok               |
| GLD        |       54 | 7.81%    | 59.07%             | -19.12% |     0.27 | 46.76%     | ok               |
| GOOGL      |       57 | 65.58%   | 59.03%             | -15.14% |     1.03 | 47.92%     | ok               |
| GRT-USD    |       69 | 74.68%   | -82.07%            | -35.55% |     0.8  | 44.83%     | ok               |
| GS         |       68 | 14.77%   | 68.32%             | -13.34% |     0.4  | 47.92%     | ok               |
| HBAR-USD   |       46 | -42.29%  | -53.00%            | -56.47% |    -0.64 | 41.25%     | ok               |
| HD         |       65 | 8.48%    | -3.51%             | -17.15% |     0.28 | 45.59%     | ok               |
| HON        |       84 | -27.93%  | 11.17%             | -33.49% |    -0.72 | 51.25%     | ok               |
| HYG        |       89 | -8.33%   | -2.10%             | -11.58% |    -0.96 | 38.60%     | ok               |
| IBIT       |       46 | 87.14%   | -25.36%            | -18.95% |     1.07 | 37.78%     | ok               |
| IBM        |       77 | -21.07%  | 54.76%             | -51.45% |    -0.19 | 50.08%     | ok               |
| ICP-USD    |       70 | -4.15%   | -66.40%            | -46.03% |     0.23 | 39.27%     | ok               |
| IEF        |       78 | -10.88%  | -3.51%             | -12.74% |    -1.43 | 35.44%     | ok               |
| IEMG       |       65 | -3.86%   | 34.41%             | -24.91% |    -0.03 | 41.93%     | ok               |
| INJ-USD    |       53 | -1.20%   | -50.79%            | -61.81% |     0.24 | 38.89%     | ok               |
| INTC       |       74 | 52.75%   | 74.50%             | -60.60% |     0.59 | 50.25%     | ok               |
| INTU       |       73 | -11.68%  | -55.32%            | -34.41% |    -0.05 | 46.42%     | ok               |
| ITA        |       72 | -0.37%   | 65.80%             | -23.02% |     0.07 | 46.42%     | ok               |
| IWM        |       58 | 14.70%   | 25.64%             | -8.62%  |     0.57 | 33.44%     | ok               |
| JNJ        |       64 | 8.54%    | 72.33%             | -17.51% |     0.34 | 47.75%     | ok               |
| JPM        |       83 | -29.65%  | 49.06%             | -33.12% |    -0.89 | 45.09%     | ok               |
| KO         |       54 | 24.52%   | 47.16%             | -8.64%  |     0.83 | 40.27%     | ok               |
| LDO-USD    |       68 | 109.51%  | -73.56%            | -48.55% |     0.92 | 50.19%     | ok               |
| LIN        |       72 | -5.95%   | 16.91%             | -20.61% |    -0.14 | 41.93%     | ok               |
| LINK-USD   |       70 | 30.27%   | -44.88%            | -35.01% |     0.51 | 43.68%     | ok               |
| LLY        |       80 | -36.64%  | 64.17%             | -53.42% |    -0.59 | 47.75%     | ok               |
| LRCX       |       80 | -9.26%   | 109.05%            | -53.29% |     0.12 | 45.42%     | ok               |
| LTC-USD    |       65 | 36.62%   | -58.57%            | -30.78% |     0.58 | 50.38%     | ok               |
| MCD        |       75 | 6.29%    | 9.72%              | -21.77% |     0.27 | 42.10%     | ok               |
| META       |       74 | -38.28%  | 36.57%             | -45.07% |    -0.63 | 48.59%     | ok               |
| MPC        |       70 | 11.57%   | 121.54%            | -33.74% |     0.31 | 53.41%     | ok               |
| MRK        |       67 | -25.76%  | 12.83%             | -35.95% |    -0.51 | 43.93%     | ok               |
| MS         |       69 | -0.37%   | 64.99%             | -27.79% |     0.08 | 47.25%     | ok               |
| MSFT       |       81 | -28.57%  | 4.75%              | -35.32% |    -0.63 | 49.08%     | ok               |
| MU         |       55 | 77.26%   | 546.84%            | -64.76% |     0.72 | 51.08%     | ok               |
| NEAR-USD   |       69 | 110.26%  | 26.72%             | -47.31% |     0.9  | 44.06%     | ok               |
| NEM        |       76 | -36.88%  | 143.79%            | -41.53% |    -0.47 | 48.25%     | ok               |
| NFLX       |       84 | -4.75%   | -5.36%             | -27.17% |     0    | 49.42%     | ok               |
| NKE        |       93 | -52.25%  | -51.51%            | -55.35% |    -0.97 | 45.92%     | ok               |
| NOW        |       75 | 0.47%    | -44.10%            | -42.66% |     0.21 | 50.75%     | ok               |
| NVDA       |       79 | -13.49%  | 13.74%             | -47.95% |     0.05 | 55.97%     | ok               |
| OP-USD     |       66 | 7.85%    | -88.61%            | -57.54% |     0.31 | 37.36%     | ok               |
| ORCL       |       60 | 72.44%   | -28.30%            | -33.21% |     0.73 | 48.92%     | ok               |
| OXY        |       65 | 6.11%    | -13.83%            | -28.48% |     0.23 | 44.59%     | ok               |
| PEP        |       74 | 0.59%    | -19.43%            | -21.35% |     0.09 | 46.26%     | ok               |
| PEPE-USD   |       77 | -40.90%  | -62.97%            | -69.21% |    -0.15 | 49.23%     | ok               |
| PFE        |       81 | -35.25%  | -5.34%             | -43.30% |    -1.08 | 37.77%     | ok               |
| PG         |       57 | -12.30%  | 5.10%              | -23.32% |    -0.38 | 39.10%     | ok               |
| PM         |       79 | -11.28%  | 75.01%             | -38.30% |    -0.17 | 47.09%     | ok               |
| POL-USD    |       83 | 26.41%   | -66.44%            | -45.53% |     0.47 | 50.96%     | ok               |
| QCOM       |       77 | -35.78%  | -13.55%            | -50.90% |    -0.37 | 40.10%     | ok               |
| QQQ        |       72 | -3.24%   | 37.55%             | -15.84% |     0.01 | 42.10%     | ok               |
| RENDER-USD |       94 | -39.57%  | -64.94%            | -56.14% |    -0.21 | 46.74%     | ok               |
| RTX        |       73 | 20.30%   | 100.00%            | -16.99% |     0.5  | 52.58%     | ok               |
| SBUX       |       66 | -5.97%   | 36.34%             | -30.19% |    -0.03 | 39.60%     | ok               |
| SCHW       |       80 | -17.84%  | 50.47%             | -28.37% |    -0.38 | 47.92%     | ok               |
| SHIB-USD   |       79 | -28.40%  | -71.71%            | -48.01% |    -0.21 | 52.87%     | ok               |
| SHY        |       54 | -2.08%   | -0.78%             | -3.47%  |    -0.69 | 38.60%     | ok               |
| SKY-USD    |       89 | -44.64%  | -45.73%            | -63.60% |    -0.48 | 47.32%     | ok               |
| SLB        |       72 | -42.34%  | -2.15%             | -55.82% |    -0.84 | 48.92%     | ok               |
| SLV        |       62 | 48.13%   | 59.27%             | -36.45% |     0.66 | 44.26%     | ok               |
| SMH        |       52 | 39.10%   | 75.61%             | -33.97% |     0.61 | 42.76%     | ok               |
| SNX-USD    |       62 | -12.95%  | -78.29%            | -50.74% |     0.05 | 35.06%     | ok               |
| SOL-USD    |       70 | 13.12%   | -59.53%            | -44.99% |     0.36 | 60.34%     | ok               |
| SOXX       |       59 | 40.16%   | 71.99%             | -40.34% |     0.6  | 41.93%     | ok               |
| SPY        |       67 | -8.73%   | 32.02%             | -16.47% |    -0.26 | 45.09%     | ok               |
| SUSHI-USD  |       91 | -61.34%  | -77.91%            | -78.67% |    -0.68 | 46.17%     | ok               |
| T          |       70 | 48.69%   | 16.79%             | -17.01% |     0.89 | 56.24%     | ok               |
| TGT        |       60 | -1.57%   | 14.72%             | -32.33% |     0.06 | 39.93%     | ok               |
| TIA-USD    |       85 | -44.16%  | -84.09%            | -73.30% |    -0.22 | 43.10%     | ok               |
| TLT        |       76 | -20.69%  | -12.75%            | -24.66% |    -1.35 | 38.27%     | ok               |
| TMO        |       63 | 46.18%   | 30.33%             | -18.85% |     0.84 | 55.07%     | ok               |
| TMUS       |       74 | -5.43%   | -10.38%            | -33.05% |    -0.02 | 45.76%     | ok               |
| TRX-USD    |       60 | 30.01%   | -5.55%             | -23.13% |     0.83 | 52.68%     | ok               |
| TSLA       |       76 | -48.63%  | 45.91%             | -57.75% |    -0.5  | 39.27%     | ok               |
| TXN        |       83 | -29.21%  | 42.90%             | -46.56% |    -0.33 | 47.92%     | ok               |
| UNH        |       72 | 26.20%   | -36.38%            | -25.54% |     0.48 | 48.09%     | ok               |
| UNI-USD    |       80 | 10.52%   | -47.23%            | -60.31% |     0.37 | 52.30%     | ok               |
| UPS        |       73 | -33.71%  | -21.61%            | -41.37% |    -0.61 | 45.42%     | ok               |
| USO        |       68 | -5.91%   | 75.92%             | -38.91% |     0.06 | 32.45%     | ok               |
| VEA        |       66 | -6.44%   | 35.39%             | -17.88% |    -0.23 | 40.77%     | ok               |
| VIXY       |      104 | -84.63%  | -57.87%            | -91.73% |    -1.13 | 32.45%     | ok               |
| VNQ        |       70 | -18.58%  | 8.44%              | -24.66% |    -0.77 | 39.77%     | ok               |
| VTI        |       73 | -18.83%  | 32.06%             | -20.96% |    -0.68 | 44.93%     | ok               |
| VWO        |       80 | -15.81%  | 23.29%             | -25.04% |    -0.49 | 40.60%     | ok               |
| VZ         |       84 | -25.48%  | 16.29%             | -31.67% |    -0.76 | 42.76%     | ok               |
| WFC        |       88 | -24.54%  | 34.00%             | -32.74% |    -0.46 | 47.09%     | ok               |
| WIF-USD    |       67 | -10.36%  | -85.86%            | -57.19% |     0.19 | 45.79%     | ok               |
| WMT        |       69 | 6.40%    | 78.40%             | -25.96% |     0.24 | 48.25%     | ok               |
| XBI        |       62 | -5.00%   | 64.62%             | -21.53% |    -0.05 | 36.94%     | ok               |
| XLB        |       66 | -10.93%  | 14.93%             | -22.10% |    -0.33 | 35.11%     | ok               |
| XLC        |       61 | 0.51%    | 30.82%             | -12.33% |     0.08 | 46.76%     | ok               |
| XLE        |       73 | 4.62%    | 36.02%             | -28.77% |     0.2  | 48.92%     | ok               |
| XLF        |       80 | -14.78%  | 31.16%             | -23.61% |    -0.51 | 48.42%     | ok               |
| XLI        |       82 | -12.33%  | 35.00%             | -20.11% |    -0.47 | 41.93%     | ok               |
| XLK        |       48 | 27.98%   | 45.67%             | -19.09% |     0.6  | 43.76%     | ok               |
| XLM-USD    |       71 | 4.48%    | -51.85%            | -54.74% |     0.27 | 50.77%     | ok               |
| XLP        |       61 | 17.79%   | 17.03%             | -8.04%  |     0.83 | 42.43%     | ok               |
| XLU        |       75 | -3.25%   | 24.68%             | -20.87% |    -0.09 | 41.76%     | ok               |
| XLV        |       76 | -23.36%  | 24.31%             | -24.31% |    -1.06 | 38.27%     | ok               |
| XLY        |       86 | -11.68%  | 24.29%             | -22.28% |    -0.29 | 46.09%     | ok               |
| XOM        |       59 | 4.26%    | 40.70%             | -20.29% |     0.19 | 37.44%     | ok               |
| XRP-USD    |       70 | 0.78%    | -64.52%            | -33.93% |     0.2  | 38.12%     | ok               |
| YFI-USD    |       76 | -46.60%  | -71.92%            | -55.00% |    -0.63 | 43.10%     | ok               |
| ZEC-USD    |       54 | 89.56%   | 1914.44%           | -56.50% |     0.75 | 34.87%     | ok               |

## AAPL Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -6.58%   | 57.05%             | -21.71% |    -0.03 |       76 | 50.08%     | ok               |
|          15 | -10.72%  | 57.05%             | -23.82% |    -0.1  |       85 | 57.57%     | ok               |
|          30 | -12.08%  | 57.05%             | -20.65% |    -0.16 |       67 | 45.26%     | ok               |
|          35 | -13.35%  | 57.05%             | -22.04% |    -0.2  |       67 | 43.93%     | ok               |
|          25 | -15.64%  | 57.05%             | -22.37% |    -0.24 |       77 | 47.42%     | ok               |

## AAVE-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -16.65%  | -66.69%            | -48.55% |     0.04 |       55 | 37.16%     | ok               |
|          50 | -12.33%  | -66.69%            | -48.22% |     0.03 |       48 | 23.75%     | ok               |
|          35 | -24.52%  | -66.69%            | -53.27% |    -0.05 |       65 | 41.38%     | ok               |
|          15 | -33.00%  | -66.69%            | -59.83% |    -0.06 |       80 | 57.66%     | ok               |
|          45 | -22.78%  | -66.69%            | -51.75% |    -0.08 |       58 | 31.42%     | ok               |

## ABBV Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -5.62%   | 69.19%             | -28.42% |    -0.06 |       52 | 37.44%     | ok               |
|          20 | -11.22%  | 69.19%             | -28.73% |    -0.16 |       58 | 52.08%     | ok               |
|          25 | -11.32%  | 69.19%             | -30.04% |    -0.17 |       61 | 50.58%     | ok               |
|          30 | -14.99%  | 69.19%             | -30.52% |    -0.27 |       64 | 48.92%     | ok               |
|          40 | -14.10%  | 69.19%             | -27.36% |    -0.27 |       66 | 42.26%     | ok               |

## ADA-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 15.43%   | -77.83%            | -47.98% |     0.4  |       67 | 64.56%     | ok               |
|          20 | -13.47%  | -77.83%            | -53.45% |     0.13 |       85 | 58.05%     | ok               |
|          35 | -7.50%   | -77.83%            | -44.47% |     0.13 |       64 | 42.53%     | ok               |
|          50 | -5.43%   | -77.83%            | -32.89% |     0.09 |       48 | 24.14%     | ok               |
|          40 | -11.79%  | -77.83%            | -42.52% |     0.06 |       60 | 37.74%     | ok               |

## ADBE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 17.06%   | -62.23%            | -29.07% |     0.38 |       56 | 56.74%     | ok               |
|          20 | 1.72%    | -62.23%            | -31.52% |     0.17 |       62 | 59.73%     | ok               |
|          30 | -0.05%   | -62.23%            | -31.20% |     0.14 |       72 | 52.75%     | ok               |
|          15 | -4.64%   | -62.23%            | -34.98% |     0.08 |       69 | 61.56%     | ok               |
|          35 | -7.57%   | -62.23%            | -34.68% |     0    |       74 | 44.76%     | ok               |

## AGG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -7.36%   | -2.18%             | -10.55% |    -1.11 |       66 | 35.94%     | ok               |
|          45 | -6.68%   | -2.18%             | -9.25%  |    -1.19 |       60 | 25.96%     | ok               |
|          35 | -8.09%   | -2.18%             | -10.95% |    -1.26 |       66 | 33.28%     | ok               |
|          50 | -6.15%   | -2.18%             | -8.22%  |    -1.36 |       64 | 19.13%     | ok               |
|          40 | -8.50%   | -2.18%             | -10.81% |    -1.45 |       64 | 29.95%     | ok               |

## ALGO-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -7.97%   | -47.39%            | -43.72% |     0.17 |       80 | 46.74%     | ok               |
|          30 | -16.97%  | -47.39%            | -42.57% |     0.06 |       78 | 41.95%     | ok               |
|          15 | -28.47%  | -47.39%            | -50.46% |    -0.05 |       80 | 53.07%     | ok               |
|          20 | -29.03%  | -47.39%            | -50.52% |    -0.07 |       79 | 49.62%     | ok               |
|          35 | -39.98%  | -47.39%            | -52.80% |    -0.32 |       68 | 36.59%     | ok               |

## AMAT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -23.81%  | 55.04%             | -52.01% |    -0.05 |       74 | 59.57%     | ok               |
|          30 | -29.86%  | 55.04%             | -51.11% |    -0.16 |       71 | 50.25%     | ok               |
|          35 | -32.22%  | 55.04%             | -48.89% |    -0.21 |       73 | 47.75%     | ok               |
|          20 | -39.38%  | 55.04%             | -53.80% |    -0.29 |       78 | 55.57%     | ok               |
|          25 | -39.94%  | 55.04%             | -54.08% |    -0.31 |       73 | 53.08%     | ok               |

## AMD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 59.85%   | 188.86%            | -37.12% |     0.7  |       50 | 30.95%     | ok               |
|          40 | 41.00%   | 188.86%            | -38.64% |     0.56 |       52 | 35.77%     | ok               |
|          35 | 29.30%   | 188.86%            | -38.64% |     0.47 |       60 | 37.27%     | ok               |
|          45 | 27.59%   | 188.86%            | -41.18% |     0.46 |       56 | 33.78%     | ok               |
|          30 | 6.77%    | 188.86%            | -47.20% |     0.28 |       65 | 40.10%     | ok               |

## AMGN Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -5.39%   | 45.47%             | -26.65% |    -0.01 |       64 | 57.40%     | ok               |
|          15 | -14.03%  | 45.47%             | -27.98% |    -0.18 |       63 | 61.73%     | ok               |
|          35 | -12.72%  | 45.47%             | -31.29% |    -0.19 |       67 | 48.59%     | ok               |
|          30 | -14.86%  | 45.47%             | -34.19% |    -0.24 |       65 | 51.91%     | ok               |
|          25 | -16.61%  | 45.47%             | -33.47% |    -0.28 |       61 | 54.08%     | ok               |

## AMZN Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -26.95%  | 40.64%             | -29.85% |    -0.82 |       52 | 27.95%     | ok               |
|          50 | -31.57%  | 40.64%             | -33.63% |    -1.16 |       48 | 20.97%     | ok               |
|          45 | -35.11%  | 40.64%             | -36.67% |    -1.25 |       52 | 24.29%     | ok               |
|          35 | -51.08%  | 40.64%             | -52.99% |    -1.5  |       71 | 32.11%     | ok               |
|          30 | -55.49%  | 40.64%             | -57.23% |    -1.61 |       82 | 37.60%     | ok               |

## APT-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 42.34%   | -92.04%            | -31.21% |     0.71 |       46 | 18.97%     | ok               |
|          20 | 48.01%   | -92.04%            | -56.22% |     0.62 |       84 | 55.94%     | ok               |
|          35 | 20.85%   | -92.04%            | -49.10% |     0.44 |       72 | 39.66%     | ok               |
|          30 | 12.32%   | -92.04%            | -56.73% |     0.37 |       72 | 44.06%     | ok               |
|          45 | 11.10%   | -92.04%            | -53.47% |     0.33 |       66 | 26.63%     | ok               |

## ARB-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 78.55%   | -69.43%            | -35.02% |     0.79 |       56 | 27.20%     | ok               |
|          40 | 41.78%   | -69.43%            | -38.69% |     0.57 |       57 | 34.67%     | ok               |
|          50 | 38.04%   | -69.43%            | -35.02% |     0.55 |       50 | 19.73%     | ok               |
|          35 | 34.04%   | -69.43%            | -40.80% |     0.52 |       71 | 39.27%     | ok               |
|          15 | 29.59%   | -69.43%            | -61.26% |     0.51 |       95 | 61.11%     | ok               |

## ARKK Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -14.56%  | 54.54%             | -37.76% |    -0.06 |       90 | 55.91%     | ok               |
|          20 | -19.75%  | 54.54%             | -35.46% |    -0.17 |       85 | 50.92%     | ok               |
|          30 | -29.18%  | 54.54%             | -34.60% |    -0.4  |       83 | 44.93%     | ok               |
|          35 | -33.75%  | 54.54%             | -39.66% |    -0.54 |       94 | 40.93%     | ok               |
|          25 | -36.79%  | 54.54%             | -41.62% |    -0.55 |       93 | 47.25%     | ok               |

## ATOM-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -28.30%  | -74.95%            | -54.86% |    -0.11 |       76 | 67.62%     | ok               |
|          20 | -44.07%  | -74.95%            | -60.83% |    -0.4  |       92 | 59.00%     | ok               |
|          25 | -55.86%  | -74.95%            | -61.46% |    -0.74 |       88 | 53.07%     | ok               |
|          45 | -51.96%  | -74.95%            | -57.60% |    -0.83 |       68 | 31.42%     | ok               |
|          40 | -57.40%  | -74.95%            | -62.80% |    -0.95 |       68 | 36.21%     | ok               |

## AVAX-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 58.55%   | -68.17%            | -22.06% |     0.9  |       34 | 17.82%     | ok               |
|          40 | 15.79%   | -68.17%            | -26.35% |     0.38 |       42 | 28.74%     | ok               |
|          45 | 11.88%   | -68.17%            | -28.62% |     0.33 |       38 | 24.52%     | ok               |
|          15 | 6.09%    | -68.17%            | -43.91% |     0.29 |       72 | 53.45%     | ok               |
|          35 | -1.80%   | -68.17%            | -33.05% |     0.16 |       54 | 35.06%     | ok               |

## AVGO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -13.26%  | 101.06%            | -44.82% |     0    |       66 | 37.94%     | ok               |
|          25 | -14.26%  | 101.06%            | -45.43% |    -0.01 |       70 | 40.77%     | ok               |
|          20 | -22.43%  | 101.06%            | -46.55% |    -0.11 |       79 | 44.43%     | ok               |
|          50 | -19.45%  | 101.06%            | -44.23% |    -0.12 |       56 | 26.12%     | ok               |
|          35 | -21.65%  | 101.06%            | -48.57% |    -0.13 |       76 | 35.11%     | ok               |

## BA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 44.54%   | -9.61%             | -18.09% |     0.75 |       62 | 50.08%     | ok               |
|          50 | 26.91%   | -9.61%             | -13.34% |     0.64 |       50 | 36.11%     | ok               |
|          25 | 33.75%   | -9.61%             | -26.02% |     0.6  |       61 | 56.91%     | ok               |
|          40 | 27.00%   | -9.61%             | -23.87% |     0.56 |       52 | 45.09%     | ok               |
|          20 | 24.65%   | -9.61%             | -26.02% |     0.48 |       65 | 60.23%     | ok               |

## BAC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 6.35%    | 8.25%              | -19.69% |     0.25 |       74 | 44.76%     | ok               |
|          20 | 5.79%    | 8.25%              | -16.35% |     0.22 |       88 | 56.07%     | ok               |
|          45 | 2.98%    | 8.25%              | -13.44% |     0.16 |       56 | 34.11%     | ok               |
|          50 | 2.03%    | 8.25%              | -10.04% |     0.13 |       54 | 31.11%     | ok               |
|          25 | -0.02%   | 8.25%              | -22.68% |     0.08 |       88 | 53.41%     | ok               |

## BCH-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 10.65%   | -62.89%            | -45.51% |     0.34 |       80 | 57.66%     | ok               |
|          20 | -0.16%   | -62.89%            | -45.82% |     0.23 |       74 | 54.02%     | ok               |
|          25 | -14.28%  | -62.89%            | -51.26% |     0.07 |       78 | 50.38%     | ok               |
|          35 | -13.73%  | -62.89%            | -57.75% |     0.06 |       72 | 44.64%     | ok               |
|          30 | -18.61%  | -62.89%            | -54.04% |     0    |       82 | 48.47%     | ok               |

## BITO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 31.12%   | -71.77%            | -32.05% |     0.53 |       54 | 28.79%     | ok               |
|          50 | 16.69%   | -71.77%            | -31.98% |     0.37 |       56 | 25.62%     | ok               |
|          30 | 15.65%   | -71.77%            | -37.35% |     0.35 |       80 | 42.26%     | ok               |
|          20 | 7.92%    | -71.77%            | -36.32% |     0.27 |       86 | 46.59%     | ok               |
|          15 | 5.51%    | -71.77%            | -48.26% |     0.25 |       80 | 50.25%     | ok               |

## BLK Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | -4.45%   | 37.17%             | -20.79% |    -0.05 |       86 | 40.77%     | ok               |
|          20 | -11.19%  | 37.17%             | -21.59% |    -0.21 |       82 | 50.58%     | ok               |
|          25 | -11.35%  | 37.17%             | -24.62% |    -0.22 |       75 | 47.92%     | ok               |
|          30 | -13.66%  | 37.17%             | -26.90% |    -0.31 |       79 | 45.26%     | ok               |
|          40 | -12.51%  | 37.17%             | -23.13% |    -0.32 |       78 | 36.27%     | ok               |

## BND Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -8.36%   | -2.19%             | -11.48% |    -1.26 |       74 | 36.61%     | ok               |
|          20 | -8.93%   | -2.19%             | -11.86% |    -1.27 |       74 | 42.43%     | ok               |
|          40 | -7.82%   | -2.19%             | -11.41% |    -1.28 |       66 | 31.61%     | ok               |
|          25 | -9.07%   | -2.19%             | -12.32% |    -1.34 |       78 | 39.77%     | ok               |
|          35 | -9.00%   | -2.19%             | -12.18% |    -1.39 |       74 | 34.44%     | ok               |

## BONK-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 108.56%  | -91.70%            | -35.57% |     1.03 |       42 | 19.54%     | ok               |
|          45 | 38.10%   | -91.70%            | -42.36% |     0.56 |       62 | 25.67%     | ok               |
|          15 | 35.90%   | -91.70%            | -60.36% |     0.55 |       64 | 60.73%     | ok               |
|          40 | 33.11%   | -91.70%            | -50.07% |     0.52 |       56 | 35.25%     | ok               |
|          35 | 27.52%   | -91.70%            | -51.30% |     0.48 |       56 | 40.42%     | ok               |

## BTC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 58.60%   | -55.51%            | -21.12% |     0.97 |       60 | 44.64%     | ok               |
|          40 | 45.05%   | -55.51%            | -17.26% |     0.83 |       48 | 37.93%     | ok               |
|          45 | 30.33%   | -55.51%            | -17.31% |     0.65 |       40 | 32.95%     | ok               |
|          30 | 24.05%   | -55.51%            | -22.34% |     0.51 |       72 | 50.57%     | ok               |
|          15 | 19.38%   | -55.51%            | -29.40% |     0.42 |       83 | 68.77%     | ok               |

## C Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -15.60%  | 72.78%             | -19.03% |    -0.42 |       68 | 29.12%     | ok               |
|          45 | -23.93%  | 72.78%             | -26.43% |    -0.64 |       80 | 34.61%     | ok               |
|          40 | -26.72%  | 72.78%             | -31.06% |    -0.67 |       76 | 37.44%     | ok               |
|          25 | -33.33%  | 72.78%             | -36.48% |    -0.71 |       73 | 49.08%     | ok               |
|          30 | -35.14%  | 72.78%             | -37.41% |    -0.77 |       83 | 46.26%     | ok               |

## CAT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 48.96%   | 65.37%             | -17.59% |     0.73 |       64 | 54.91%     | ok               |
|          15 | 49.61%   | 65.37%             | -17.88% |     0.72 |       66 | 62.90%     | ok               |
|          30 | 40.48%   | 65.37%             | -18.46% |     0.64 |       70 | 52.41%     | ok               |
|          20 | 38.27%   | 65.37%             | -17.74% |     0.61 |       68 | 57.74%     | ok               |
|          35 | 33.45%   | 65.37%             | -22.33% |     0.58 |       66 | 45.42%     | ok               |

## CL Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 9.72%    | 1.42%              | -12.82% |     0.38 |       40 | 24.96%     | ok               |
|          30 | 6.47%    | 1.42%              | -14.32% |     0.26 |       58 | 38.94%     | ok               |
|          45 | 5.59%    | 1.42%              | -12.44% |     0.25 |       42 | 28.12%     | ok               |
|          35 | 2.38%    | 1.42%              | -15.39% |     0.14 |       58 | 35.27%     | ok               |
|          40 | 0.86%    | 1.42%              | -15.09% |     0.09 |       48 | 30.78%     | ok               |

## CMCSA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -36.22%  | -27.67%            | -43.53% |    -0.74 |       92 | 61.06%     | ok               |
|          50 | -21.72%  | -27.67%            | -29.48% |    -0.74 |       54 | 17.14%     | ok               |
|          30 | -35.62%  | -27.67%            | -45.88% |    -0.84 |       86 | 45.92%     | ok               |
|          35 | -34.05%  | -27.67%            | -46.34% |    -0.85 |       97 | 40.43%     | ok               |
|          45 | -26.77%  | -27.67%            | -36.38% |    -0.87 |       68 | 21.80%     | ok               |

## COMP-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -31.64%  | -73.08%            | -52.17% |    -0.13 |       95 | 48.28%     | ok               |
|          50 | -26.25%  | -73.08%            | -41.68% |    -0.26 |       46 | 19.92%     | ok               |
|          25 | -50.84%  | -73.08%            | -63.48% |    -0.43 |      104 | 56.70%     | ok               |
|          20 | -52.13%  | -73.08%            | -64.75% |    -0.43 |      108 | 62.84%     | ok               |
|          15 | -55.93%  | -73.08%            | -69.49% |    -0.46 |      107 | 67.62%     | ok               |

## COP Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -7.72%   | 19.04%             | -34.61% |    -0.07 |       46 | 30.12%     | ok               |
|          35 | -14.62%  | 19.04%             | -40.05% |    -0.18 |       69 | 41.43%     | ok               |
|          30 | -16.35%  | 19.04%             | -39.33% |    -0.21 |       68 | 44.26%     | ok               |
|          45 | -15.57%  | 19.04%             | -39.75% |    -0.24 |       60 | 34.11%     | ok               |
|          40 | -20.90%  | 19.04%             | -46.32% |    -0.35 |       66 | 37.27%     | ok               |

## COST Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 17.15%   | 29.01%             | -24.32% |     0.53 |       60 | 48.75%     | ok               |
|          25 | 13.77%   | 29.01%             | -24.93% |     0.45 |       57 | 45.92%     | ok               |
|          35 | 6.10%    | 29.01%             | -30.16% |     0.26 |       58 | 39.93%     | ok               |
|          30 | 2.67%    | 29.01%             | -31.32% |     0.15 |       58 | 42.76%     | ok               |
|          15 | 1.27%    | 29.01%             | -27.30% |     0.11 |       65 | 52.41%     | ok               |

## CRM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | -5.21%   | -29.42%            | -25.04% |     0.05 |       68 | 43.43%     | ok               |
|          15 | -11.45%  | -29.42%            | -47.54% |    -0    |       90 | 59.40%     | ok               |
|          25 | -13.52%  | -29.42%            | -38.49% |    -0.06 |       69 | 50.42%     | ok               |
|          40 | -12.15%  | -29.42%            | -29.59% |    -0.08 |       70 | 38.27%     | ok               |
|          30 | -14.48%  | -29.42%            | -34.87% |    -0.09 |       68 | 48.42%     | ok               |

## CRV-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 155.69%  | -74.25%            | -37.68% |     1.18 |       58 | 33.52%     | ok               |
|          30 | 166.67%  | -74.25%            | -39.49% |     1.17 |       64 | 37.93%     | ok               |
|          20 | 136.73%  | -74.25%            | -55.63% |     1.03 |       71 | 45.79%     | ok               |
|          40 | 112.25%  | -74.25%            | -38.45% |     1    |       52 | 29.89%     | ok               |
|          25 | 122.41%  | -74.25%            | -50.92% |     0.98 |       69 | 42.34%     | ok               |

## CSCO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 19.98%   | 154.80%            | -22.18% |     0.46 |       58 | 39.77%     | ok               |
|          45 | 13.28%   | 154.80%            | -23.22% |     0.35 |       56 | 42.26%     | ok               |
|          20 | 4.13%    | 154.80%            | -29.42% |     0.19 |       71 | 54.74%     | ok               |
|          25 | 2.63%    | 154.80%            | -30.49% |     0.17 |       63 | 52.58%     | ok               |
|          30 | 0.43%    | 154.80%            | -29.91% |     0.13 |       64 | 51.41%     | ok               |

## CVX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -8.62%   | 33.44%             | -29.71% |    -0.2  |       56 | 31.45%     | ok               |
|          45 | -10.21%  | 33.44%             | -27.82% |    -0.21 |       65 | 36.11%     | ok               |
|          40 | -11.37%  | 33.44%             | -25.79% |    -0.24 |       75 | 39.77%     | ok               |
|          25 | -14.49%  | 33.44%             | -23.25% |    -0.29 |       77 | 47.75%     | ok               |
|          35 | -14.43%  | 33.44%             | -27.83% |    -0.31 |       71 | 41.76%     | ok               |

## DASH-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 96.88%   | 46.33%             | -43.46% |     0.8  |       40 | 16.48%     | ok               |
|          40 | 55.84%   | 46.33%             | -42.64% |     0.62 |       52 | 23.95%     | ok               |
|          45 | 34.95%   | 46.33%             | -46.93% |     0.51 |       46 | 19.73%     | ok               |
|          25 | 1.79%    | 46.33%             | -64.14% |     0.4  |       67 | 32.76%     | ok               |
|          30 | -10.71%  | 46.33%             | -64.43% |     0.32 |       59 | 30.27%     | ok               |

## DBC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -0.22%   | 31.67%             | -26.05% |     0.06 |       81 | 44.59%     | ok               |
|          25 | -6.47%   | 31.67%             | -24.84% |    -0.14 |       68 | 39.60%     | ok               |
|          20 | -6.63%   | 31.67%             | -25.69% |    -0.14 |       73 | 41.93%     | ok               |
|          30 | -8.70%   | 31.67%             | -24.10% |    -0.22 |       66 | 37.27%     | ok               |
|          50 | -7.56%   | 31.67%             | -18.84% |    -0.23 |       50 | 25.96%     | ok               |

## DE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | -3.96%   | 75.60%             | -17.81% |    -0.01 |       58 | 33.78%     | ok               |
|          25 | -7.13%   | 75.60%             | -18.48% |    -0.05 |       74 | 45.76%     | ok               |
|          20 | -9.41%   | 75.60%             | -21.03% |    -0.1  |       70 | 48.59%     | ok               |
|          30 | -10.16%  | 75.60%             | -19.72% |    -0.12 |       76 | 42.93%     | ok               |
|          40 | -10.56%  | 75.60%             | -23.26% |    -0.15 |       68 | 37.10%     | ok               |

## DIA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | -9.72%   | 25.97%             | -15.39% |    -0.52 |       70 | 38.27%     | ok               |
|          25 | -10.50%  | 25.97%             | -12.46% |    -0.54 |       68 | 42.43%     | ok               |
|          30 | -12.00%  | 25.97%             | -15.12% |    -0.64 |       72 | 40.93%     | ok               |
|          40 | -12.99%  | 25.97%             | -16.89% |    -0.75 |       74 | 34.94%     | ok               |
|          20 | -15.48%  | 25.97%             | -16.60% |    -0.8  |       74 | 45.76%     | ok               |

## DIS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 62.75%   | 39.10%             | -10.17% |     1.52 |       52 | 32.28%     | ok               |
|          40 | 32.05%   | 39.10%             | -18.75% |     0.72 |       63 | 40.10%     | ok               |
|          45 | 26.01%   | 39.10%             | -16.54% |     0.65 |       53 | 35.94%     | ok               |
|          35 | 23.78%   | 39.10%             | -25.30% |     0.56 |       71 | 45.92%     | ok               |
|          30 | 16.17%   | 39.10%             | -28.33% |     0.42 |       62 | 49.25%     | ok               |

## DOGE-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 19.42%   | -71.19%            | -60.27% |     0.43 |       74 | 63.98%     | ok               |
|          20 | -0.46%   | -71.19%            | -60.35% |     0.24 |       76 | 58.43%     | ok               |
|          50 | -10.07%  | -71.19%            | -48.12% |     0.04 |       56 | 18.97%     | ok               |
|          25 | -21.77%  | -71.19%            | -60.79% |    -0.01 |       71 | 54.21%     | ok               |
|          30 | -31.42%  | -71.19%            | -64.54% |    -0.18 |       69 | 47.13%     | ok               |

## DOT-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -48.84%  | -83.93%            | -73.05% |    -0.26 |       74 | 58.43%     | ok               |
|          20 | -53.69%  | -83.93%            | -65.96% |    -0.45 |       87 | 54.02%     | ok               |
|          30 | -51.92%  | -83.93%            | -63.18% |    -0.48 |       80 | 43.30%     | ok               |
|          25 | -60.81%  | -83.93%            | -71.03% |    -0.63 |       76 | 48.47%     | ok               |
|          50 | -43.63%  | -83.93%            | -53.14% |    -0.64 |       58 | 20.69%     | ok               |

## DXY-INDEX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 0.84%    | -2.60%             | -5.13%  |     0.16 |       40 | 33.77%     | ok               |
|          40 | -0.74%   | -2.60%             | -6.15%  |    -0.08 |       64 | 49.13%     | ok               |
|          15 | -1.66%   | -2.60%             | -10.46% |    -0.14 |       93 | 75.11%     | ok               |
|          45 | -1.54%   | -2.60%             | -6.67%  |    -0.21 |       62 | 40.48%     | ok               |
|          30 | -2.03%   | -2.60%             | -8.65%  |    -0.23 |       74 | 59.31%     | ok               |

## EEM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -5.20%   | 38.04%             | -24.58% |    -0.06 |       70 | 43.43%     | ok               |
|          20 | -5.32%   | 38.04%             | -25.13% |    -0.06 |       70 | 45.09%     | ok               |
|          30 | -5.92%   | 38.04%             | -23.19% |    -0.08 |       68 | 41.60%     | ok               |
|          15 | -10.14%  | 38.04%             | -26.03% |    -0.19 |       78 | 49.42%     | ok               |
|          35 | -9.18%   | 38.04%             | -23.84% |    -0.19 |       72 | 39.27%     | ok               |

## EFA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -6.31%   | 28.00%             | -10.81% |    -0.18 |       66 | 48.75%     | ok               |
|          20 | -13.00%  | 28.00%             | -14.06% |    -0.5  |       73 | 45.59%     | ok               |
|          30 | -12.15%  | 28.00%             | -13.66% |    -0.51 |       66 | 37.60%     | ok               |
|          40 | -11.98%  | 28.00%             | -13.79% |    -0.55 |       58 | 33.11%     | ok               |
|          25 | -14.07%  | 28.00%             | -15.75% |    -0.58 |       72 | 41.60%     | ok               |

## EOG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | -22.23%  | 16.14%             | -38.89% |    -0.49 |       50 | 29.78%     | ok               |
|          40 | -25.14%  | 16.14%             | -40.83% |    -0.56 |       62 | 33.28%     | ok               |
|          50 | -25.74%  | 16.14%             | -37.65% |    -0.62 |       50 | 27.45%     | ok               |
|          35 | -31.06%  | 16.14%             | -43.30% |    -0.72 |       75 | 37.77%     | ok               |
|          30 | -33.75%  | 16.14%             | -46.23% |    -0.75 |       77 | 42.60%     | ok               |

## ETC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 15.19%   | -72.29%            | -42.62% |     0.37 |       48 | 34.48%     | ok               |
|          30 | 8.93%    | -72.29%            | -45.54% |     0.29 |       56 | 37.93%     | ok               |
|          50 | -2.65%   | -72.29%            | -30.03% |     0.09 |       32 | 19.16%     | ok               |
|          40 | -4.12%   | -72.29%            | -40.48% |     0.09 |       52 | 28.35%     | ok               |
|          45 | -7.78%   | -72.29%            | -35.44% |     0.02 |       38 | 22.80%     | ok               |

## ETH-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 124.70%  | -42.26%            | -30.11% |     1.16 |       65 | 50.19%     | ok               |
|          40 | 79.77%   | -42.26%            | -33.11% |     0.94 |       64 | 41.95%     | ok               |
|          30 | 87.83%   | -42.26%            | -32.89% |     0.92 |       67 | 58.24%     | ok               |
|          50 | 62.80%   | -42.26%            | -31.38% |     0.87 |       68 | 31.03%     | ok               |
|          25 | 67.95%   | -42.26%            | -40.90% |     0.79 |       65 | 62.26%     | ok               |

## EWJ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -23.07%  | 28.82%             | -29.76% |    -0.68 |       62 | 40.93%     | ok               |
|          15 | -27.23%  | 28.82%             | -31.01% |    -0.79 |       74 | 44.26%     | ok               |
|          25 | -27.61%  | 28.82%             | -29.61% |    -0.87 |       66 | 39.60%     | ok               |
|          30 | -28.19%  | 28.82%             | -29.29% |    -0.95 |       72 | 37.77%     | ok               |
|          35 | -31.77%  | 28.82%             | -32.08% |    -1.13 |       74 | 35.61%     | ok               |

## FCX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 12.80%   | 17.41%             | -29.52% |     0.32 |       54 | 35.94%     | ok               |
|          50 | 5.62%    | 17.41%             | -26.57% |     0.23 |       58 | 31.95%     | ok               |
|          40 | -2.01%   | 17.41%             | -40.26% |     0.13 |       66 | 40.43%     | ok               |
|          30 | -22.18%  | 17.41%             | -46.57% |    -0.15 |       71 | 48.59%     | ok               |
|          35 | -26.19%  | 17.41%             | -49.52% |    -0.23 |       73 | 45.76%     | ok               |

## FET-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 53.27%   | -86.39%            | -59.58% |     0.63 |       71 | 61.49%     | ok               |
|          25 | -18.44%  | -86.39%            | -65.31% |     0.13 |       81 | 51.34%     | ok               |
|          20 | -20.96%  | -86.39%            | -66.17% |     0.11 |       86 | 56.70%     | ok               |
|          30 | -34.58%  | -86.39%            | -66.52% |    -0.09 |       81 | 46.93%     | ok               |
|          45 | -39.38%  | -86.39%            | -51.19% |    -0.41 |       54 | 23.56%     | ok               |

## FIL-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 9.80%    | -82.36%            | -58.54% |     0.33 |       61 | 39.08%     | ok               |
|          15 | -9.33%   | -82.36%            | -71.48% |     0.19 |       89 | 53.45%     | ok               |
|          25 | -7.98%   | -82.36%            | -70.65% |     0.17 |       74 | 42.91%     | ok               |
|          35 | -11.43%  | -82.36%            | -61.90% |     0.08 |       58 | 32.95%     | ok               |
|          40 | -12.55%  | -82.36%            | -57.60% |     0.05 |       48 | 29.31%     | ok               |

## FXI Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 2.85%    | 21.22%             | -21.68% |     0.16 |       51 | 37.44%     | ok               |
|          25 | 1.09%    | 21.22%             | -22.57% |     0.11 |       50 | 34.11%     | ok               |
|          20 | -0.39%   | 21.22%             | -24.53% |     0.08 |       48 | 35.44%     | ok               |
|          30 | -1.13%   | 21.22%             | -23.91% |     0.06 |       48 | 32.78%     | ok               |
|          35 | -5.38%   | 21.22%             | -27.53% |    -0.06 |       50 | 29.95%     | ok               |

## GDX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -5.39%   | 125.38%            | -31.77% |     0.08 |       84 | 50.92%     | ok               |
|          40 | -3.52%   | 125.38%            | -34.42% |     0.07 |       66 | 38.27%     | ok               |
|          30 | -5.37%   | 125.38%            | -34.29% |     0.06 |       68 | 44.26%     | ok               |
|          35 | -9.10%   | 125.38%            | -38.67% |    -0.01 |       74 | 40.93%     | ok               |
|          25 | -15.95%  | 125.38%            | -43.53% |    -0.11 |       74 | 46.26%     | ok               |

## GDXJ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -19.21%  | 122.92%            | -33.04% |    -0.09 |       74 | 51.41%     | ok               |
|          35 | -28.42%  | 122.92%            | -39.40% |    -0.3  |       74 | 41.10%     | ok               |
|          30 | -29.45%  | 122.92%            | -37.37% |    -0.31 |       72 | 43.93%     | ok               |
|          25 | -34.99%  | 122.92%            | -42.08% |    -0.38 |       77 | 47.25%     | ok               |
|          40 | -31.14%  | 122.92%            | -47.30% |    -0.39 |       68 | 38.60%     | ok               |

## GE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 1.03%    | 117.51%            | -21.25% |     0.12 |       62 | 34.61%     | ok               |
|          45 | -11.53%  | 117.51%            | -21.88% |    -0.15 |       76 | 37.77%     | ok               |
|          20 | -21.33%  | 117.51%            | -31.72% |    -0.29 |       80 | 55.24%     | ok               |
|          25 | -21.83%  | 117.51%            | -33.61% |    -0.31 |       83 | 52.75%     | ok               |
|          30 | -22.74%  | 117.51%            | -33.43% |    -0.34 |       89 | 50.75%     | ok               |

## GLD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 14.08%   | 59.07%             | -16.58% |     0.4  |       52 | 48.42%     | ok               |
|          20 | 12.53%   | 59.07%             | -18.45% |     0.37 |       53 | 50.08%     | ok               |
|          30 | 7.81%    | 59.07%             | -19.12% |     0.27 |       54 | 46.76%     | ok               |
|          35 | 5.19%    | 59.07%             | -20.46% |     0.21 |       54 | 44.09%     | ok               |
|          15 | 3.08%    | 59.07%             | -22.17% |     0.16 |       57 | 53.58%     | ok               |

## GOOGL Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 73.67%   | 59.03%             | -14.60% |     1.1  |       59 | 50.58%     | ok               |
|          35 | 69.68%   | 59.03%             | -17.38% |     1.09 |       59 | 44.43%     | ok               |
|          45 | 59.52%   | 59.03%             | -11.66% |     1.06 |       50 | 37.10%     | ok               |
|          15 | 73.69%   | 59.03%             | -15.62% |     1.05 |       66 | 57.74%     | ok               |
|          20 | 70.01%   | 59.03%             | -14.60% |     1.05 |       67 | 52.75%     | ok               |

## GRT-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 115.84%  | -82.07%            | -35.73% |     0.96 |       66 | 60.92%     | ok               |
|          35 | 89.09%   | -82.07%            | -28.74% |     0.91 |       60 | 39.46%     | ok               |
|          45 | 69.80%   | -82.07%            | -36.59% |     0.83 |       46 | 26.82%     | ok               |
|          25 | 78.69%   | -82.07%            | -35.82% |     0.8  |       74 | 50.00%     | ok               |
|          30 | 74.68%   | -82.07%            | -35.55% |     0.8  |       69 | 44.83%     | ok               |

## GS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 31.29%   | 68.32%             | -19.08% |     0.63 |       68 | 55.91%     | ok               |
|          20 | 26.80%   | 68.32%             | -13.82% |     0.59 |       66 | 52.41%     | ok               |
|          25 | 17.34%   | 68.32%             | -15.85% |     0.43 |       66 | 50.42%     | ok               |
|          35 | 15.77%   | 68.32%             | -14.82% |     0.42 |       68 | 45.09%     | ok               |
|          30 | 14.77%   | 68.32%             | -13.34% |     0.4  |       68 | 47.92%     | ok               |

## HBAR-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -26.86%  | -53.00%            | -58.64% |    -0.21 |       56 | 57.81%     | ok               |
|          45 | -26.35%  | -53.00%            | -49.09% |    -0.37 |       30 | 26.88%     | ok               |
|          40 | -27.95%  | -53.00%            | -51.16% |    -0.4  |       34 | 32.19%     | ok               |
|          20 | -36.96%  | -53.00%            | -63.19% |    -0.45 |       63 | 52.81%     | ok               |
|          35 | -31.95%  | -53.00%            | -56.01% |    -0.48 |       32 | 36.88%     | ok               |

## HD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 8.48%    | -3.51%             | -17.15% |     0.28 |       65 | 45.59%     | ok               |
|          40 | 7.19%    | -3.51%             | -14.18% |     0.27 |       74 | 35.44%     | ok               |
|          25 | 7.58%    | -3.51%             | -17.56% |     0.26 |       69 | 47.42%     | ok               |
|          45 | 5.98%    | -3.51%             | -13.34% |     0.24 |       50 | 30.28%     | ok               |
|          35 | 4.60%    | -3.51%             | -17.70% |     0.2  |       72 | 40.93%     | ok               |

## HON Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -11.90%  | 11.17%             | -22.34% |    -0.32 |       62 | 29.62%     | ok               |
|          45 | -17.21%  | 11.17%             | -25.07% |    -0.47 |       62 | 34.11%     | ok               |
|          35 | -26.71%  | 11.17%             | -31.88% |    -0.71 |       84 | 46.42%     | ok               |
|          30 | -27.93%  | 11.17%             | -33.49% |    -0.72 |       84 | 51.25%     | ok               |
|          40 | -30.43%  | 11.17%             | -34.35% |    -0.88 |       74 | 38.60%     | ok               |

## HYG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -5.36%   | -2.10%             | -8.51%  |    -0.62 |       72 | 34.44%     | ok               |
|          15 | -7.71%   | -2.10%             | -11.11% |    -0.81 |      100 | 47.59%     | ok               |
|          45 | -6.79%   | -2.10%             | -9.47%  |    -0.82 |       72 | 30.95%     | ok               |
|          35 | -7.19%   | -2.10%             | -9.91%  |    -0.83 |       81 | 36.27%     | ok               |
|          25 | -7.70%   | -2.10%             | -11.72% |    -0.85 |       89 | 41.93%     | ok               |

## IBIT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 128.52%  | -25.36%            | -19.20% |     1.3  |       48 | 44.92%     | ok               |
|          45 | 97.58%   | -25.36%            | -17.37% |     1.24 |       36 | 27.82%     | ok               |
|          50 | 88.11%   | -25.36%            | -17.37% |     1.2  |       34 | 25.75%     | ok               |
|          30 | 87.14%   | -25.36%            | -18.95% |     1.07 |       46 | 37.78%     | ok               |
|          40 | 74.25%   | -25.36%            | -22.57% |     1.02 |       42 | 31.20%     | ok               |

## IBM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -14.40%  | 54.76%             | -51.25% |    -0.04 |       91 | 62.23%     | ok               |
|          35 | -16.93%  | 54.76%             | -47.14% |    -0.13 |       73 | 46.42%     | ok               |
|          30 | -21.07%  | 54.76%             | -51.45% |    -0.19 |       77 | 50.08%     | ok               |
|          20 | -27.11%  | 54.76%             | -55.94% |    -0.28 |       79 | 55.07%     | ok               |
|          50 | -25.31%  | 54.76%             | -45.97% |    -0.32 |       48 | 33.94%     | ok               |

## ICP-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -4.15%   | -66.40%            | -46.03% |     0.23 |       70 | 39.27%     | ok               |
|          35 | -8.17%   | -66.40%            | -52.30% |     0.14 |       66 | 33.72%     | ok               |
|          40 | -7.97%   | -66.40%            | -46.01% |     0.13 |       58 | 29.50%     | ok               |
|          20 | -39.39%  | -66.40%            | -69.58% |    -0.08 |       82 | 47.70%     | ok               |
|          15 | -41.54%  | -66.40%            | -65.95% |    -0.09 |       80 | 50.96%     | ok               |

## IEF Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -7.05%   | -3.51%             | -9.87%  |    -0.81 |       76 | 43.09%     | ok               |
|          15 | -8.27%   | -3.51%             | -10.47% |    -0.94 |       76 | 44.93%     | ok               |
|          40 | -8.43%   | -3.51%             | -10.33% |    -1.19 |       64 | 28.45%     | ok               |
|          45 | -8.37%   | -3.51%             | -10.04% |    -1.23 |       62 | 25.29%     | ok               |
|          35 | -9.65%   | -3.51%             | -11.24% |    -1.31 |       74 | 32.28%     | ok               |

## IEMG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -0.86%   | 34.41%             | -24.18% |     0.05 |       64 | 44.09%     | ok               |
|          20 | -3.56%   | 34.41%             | -25.09% |    -0.02 |       62 | 45.92%     | ok               |
|          30 | -3.86%   | 34.41%             | -24.91% |    -0.03 |       65 | 41.93%     | ok               |
|          35 | -4.47%   | 34.41%             | -22.99% |    -0.06 |       68 | 39.77%     | ok               |
|          40 | -9.26%   | 34.41%             | -19.61% |    -0.22 |       66 | 37.27%     | ok               |

## INJ-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 41.64%   | -50.79%            | -33.82% |     0.59 |       42 | 32.95%     | ok               |
|          35 | 33.34%   | -50.79%            | -45.09% |     0.52 |       52 | 36.02%     | ok               |
|          45 | 22.37%   | -50.79%            | -36.52% |     0.44 |       48 | 27.78%     | ok               |
|          30 | -1.20%   | -50.79%            | -61.81% |     0.24 |       53 | 38.89%     | ok               |
|          25 | -2.93%   | -50.79%            | -59.26% |     0.24 |       59 | 42.15%     | ok               |

## INTC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 108.30%  | 74.50%             | -49.32% |     0.88 |       60 | 35.94%     | ok               |
|          50 | 101.83%  | 74.50%             | -48.35% |     0.86 |       64 | 32.11%     | ok               |
|          40 | 55.89%   | 74.50%             | -55.86% |     0.62 |       72 | 40.43%     | ok               |
|          20 | 56.88%   | 74.50%             | -52.47% |     0.61 |       84 | 57.24%     | ok               |
|          25 | 53.79%   | 74.50%             | -56.41% |     0.6  |       83 | 52.91%     | ok               |

## INTU Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 8.58%    | -55.32%            | -29.51% |     0.27 |       67 | 27.12%     | ok               |
|          45 | 3.73%    | -55.32%            | -31.90% |     0.18 |       63 | 31.28%     | ok               |
|          35 | 1.96%    | -55.32%            | -38.80% |     0.16 |       69 | 40.43%     | ok               |
|          40 | -2.87%   | -55.32%            | -35.70% |     0.07 |       71 | 35.94%     | ok               |
|          25 | -5.29%   | -55.32%            | -31.84% |     0.06 |       70 | 49.42%     | ok               |

## ITA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 2.76%    | 65.80%             | -22.00% |     0.15 |       64 | 33.78%     | ok               |
|          30 | -0.37%   | 65.80%             | -23.02% |     0.07 |       72 | 46.42%     | ok               |
|          15 | -4.39%   | 65.80%             | -29.61% |    -0.02 |       78 | 58.90%     | ok               |
|          40 | -4.42%   | 65.80%             | -22.88% |    -0.07 |       70 | 38.44%     | ok               |
|          35 | -6.56%   | 65.80%             | -23.90% |    -0.12 |       70 | 42.26%     | ok               |

## IWM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd    |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:-------|---------:|---------:|:-----------|:-----------------|
|          25 | 18.15%   | 25.64%             | -9.18% |     0.67 |       58 | 35.61%     | ok               |
|          40 | 13.99%   | 25.64%             | -7.87% |     0.61 |       44 | 28.12%     | ok               |
|          30 | 14.70%   | 25.64%             | -8.62% |     0.57 |       58 | 33.44%     | ok               |
|          20 | 14.80%   | 25.64%             | -9.67% |     0.55 |       68 | 37.10%     | ok               |
|          35 | 12.63%   | 25.64%             | -8.73% |     0.52 |       52 | 30.95%     | ok               |

## JNJ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 14.56%   | 72.33%             | -10.97% |     0.59 |       40 | 35.27%     | ok               |
|          15 | 13.08%   | 72.33%             | -18.02% |     0.46 |       62 | 54.74%     | ok               |
|          30 | 8.54%    | 72.33%             | -17.51% |     0.34 |       64 | 47.75%     | ok               |
|          20 | 7.86%    | 72.33%             | -17.61% |     0.32 |       68 | 51.25%     | ok               |
|          40 | 5.17%    | 72.33%             | -14.77% |     0.24 |       58 | 43.09%     | ok               |

## JPM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -0.95%   | 49.06%             | -15.90% |     0.02 |       52 | 30.78%     | ok               |
|          45 | -11.16%  | 49.06%             | -21.91% |    -0.32 |       56 | 33.44%     | ok               |
|          20 | -23.58%  | 49.06%             | -33.59% |    -0.53 |       90 | 49.75%     | ok               |
|          40 | -21.39%  | 49.06%             | -28.47% |    -0.66 |       70 | 36.77%     | ok               |
|          35 | -25.37%  | 49.06%             | -30.79% |    -0.79 |       82 | 40.77%     | ok               |

## KO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 24.52%   | 47.16%             | -8.64%  |     0.83 |       54 | 40.27%     | ok               |
|          40 | 19.78%   | 47.16%             | -9.28%  |     0.73 |       58 | 35.77%     | ok               |
|          35 | 20.29%   | 47.16%             | -8.73%  |     0.72 |       58 | 38.77%     | ok               |
|          25 | 18.45%   | 47.16%             | -10.61% |     0.65 |       60 | 42.93%     | ok               |
|          50 | 7.54%    | 47.16%             | -16.13% |     0.34 |       44 | 30.12%     | ok               |

## LDO-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 292.12%  | -73.56%            | -38.70% |     1.36 |       73 | 63.22%     | ok               |
|          20 | 201.26%  | -73.56%            | -41.80% |     1.17 |       75 | 58.43%     | ok               |
|          25 | 145.94%  | -73.56%            | -46.04% |     1.02 |       72 | 55.56%     | ok               |
|          30 | 109.51%  | -73.56%            | -48.55% |     0.92 |       68 | 50.19%     | ok               |
|          35 | 39.90%   | -73.56%            | -58.88% |     0.57 |       82 | 42.72%     | ok               |

## LIN Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -2.31%   | 16.91%             | -23.00% |    -0.01 |       64 | 47.92%     | ok               |
|          25 | -2.23%   | 16.91%             | -22.01% |    -0.01 |       71 | 44.93%     | ok               |
|          45 | -4.57%   | 16.91%             | -17.04% |    -0.13 |       46 | 25.29%     | ok               |
|          30 | -5.95%   | 16.91%             | -20.61% |    -0.14 |       72 | 41.93%     | ok               |
|          15 | -6.95%   | 16.91%             | -23.68% |    -0.16 |       72 | 51.08%     | ok               |

## LINK-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 33.08%   | -44.88%            | -35.24% |     0.53 |       62 | 39.08%     | ok               |
|          30 | 30.27%   | -44.88%            | -35.01% |     0.51 |       70 | 43.68%     | ok               |
|          45 | 26.00%   | -44.88%            | -34.16% |     0.48 |       52 | 30.46%     | ok               |
|          40 | 24.81%   | -44.88%            | -36.88% |     0.46 |       52 | 33.52%     | ok               |
|          50 | 20.23%   | -44.88%            | -28.65% |     0.42 |       48 | 24.52%     | ok               |

## LLY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -1.09%   | 64.17%             | -38.23% |     0.09 |       50 | 33.61%     | ok               |
|          15 | -8.70%   | 64.17%             | -48.12% |     0.01 |       68 | 59.07%     | ok               |
|          45 | -16.09%  | 64.17%             | -42.75% |    -0.2  |       60 | 37.44%     | ok               |
|          20 | -26.40%  | 64.17%             | -52.31% |    -0.33 |       77 | 53.58%     | ok               |
|          40 | -27.55%  | 64.17%             | -46.32% |    -0.42 |       70 | 40.60%     | ok               |

## LRCX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -2.59%   | 109.05%            | -56.69% |     0.21 |       80 | 54.24%     | ok               |
|          35 | -2.89%   | 109.05%            | -50.16% |     0.18 |       76 | 44.76%     | ok               |
|          20 | -8.12%   | 109.05%            | -55.49% |     0.15 |       81 | 50.08%     | ok               |
|          30 | -9.26%   | 109.05%            | -53.29% |     0.12 |       80 | 45.42%     | ok               |
|          25 | -18.32%  | 109.05%            | -55.45% |     0.04 |       80 | 47.92%     | ok               |

## LTC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 37.51%   | -58.57%            | -34.94% |     0.6  |       64 | 44.44%     | ok               |
|          30 | 36.62%   | -58.57%            | -30.78% |     0.58 |       65 | 50.38%     | ok               |
|          45 | 33.46%   | -58.57%            | -36.44% |     0.58 |       54 | 34.10%     | ok               |
|          25 | 34.15%   | -58.57%            | -34.22% |     0.55 |       63 | 53.07%     | ok               |
|          15 | 27.00%   | -58.57%            | -46.99% |     0.48 |       79 | 62.64%     | ok               |

## MCD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 6.29%    | 9.72%              | -21.77% |     0.27 |       75 | 42.10%     | ok               |
|          50 | 4.68%    | 9.72%              | -10.05% |     0.25 |       52 | 25.79%     | ok               |
|          35 | 4.84%    | 9.72%              | -17.53% |     0.23 |       69 | 38.60%     | ok               |
|          25 | 2.19%    | 9.72%              | -23.51% |     0.13 |       75 | 45.09%     | ok               |
|          20 | -1.57%   | 9.72%              | -24.84% |     0.01 |       78 | 48.25%     | ok               |

## META Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | -15.89%  | 36.57%             | -37.54% |    -0.19 |       64 | 37.27%     | ok               |
|          50 | -15.77%  | 36.57%             | -39.33% |    -0.2  |       64 | 33.11%     | ok               |
|          40 | -20.25%  | 36.57%             | -40.90% |    -0.27 |       66 | 40.43%     | ok               |
|          35 | -31.60%  | 36.57%             | -41.21% |    -0.51 |       79 | 45.92%     | ok               |
|          30 | -38.28%  | 36.57%             | -45.07% |    -0.63 |       74 | 48.59%     | ok               |

## MPC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 19.12%   | 121.54%            | -19.02% |     0.43 |       54 | 41.60%     | ok               |
|          40 | 17.16%   | 121.54%            | -20.88% |     0.39 |       64 | 48.25%     | ok               |
|          35 | 16.33%   | 121.54%            | -31.08% |     0.38 |       70 | 50.92%     | ok               |
|          45 | 15.10%   | 121.54%            | -20.23% |     0.37 |       60 | 45.59%     | ok               |
|          30 | 11.57%   | 121.54%            | -33.74% |     0.31 |       70 | 53.41%     | ok               |

## MRK Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -12.21%  | 12.83%             | -26.57% |    -0.14 |       78 | 51.91%     | ok               |
|          25 | -15.04%  | 12.83%             | -31.07% |    -0.22 |       70 | 45.26%     | ok               |
|          20 | -19.21%  | 12.83%             | -29.34% |    -0.32 |       75 | 48.59%     | ok               |
|          50 | -15.56%  | 12.83%             | -22.57% |    -0.32 |       60 | 30.12%     | ok               |
|          45 | -17.66%  | 12.83%             | -25.38% |    -0.36 |       61 | 33.44%     | ok               |

## MS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 6.00%    | 64.99%             | -21.03% |     0.23 |       64 | 38.44%     | ok               |
|          20 | 2.10%    | 64.99%             | -25.84% |     0.14 |       71 | 52.25%     | ok               |
|          15 | 1.50%    | 64.99%             | -22.18% |     0.13 |       74 | 56.57%     | ok               |
|          30 | -0.37%   | 64.99%             | -27.79% |     0.08 |       69 | 47.25%     | ok               |
|          25 | -2.15%   | 64.99%             | -28.51% |     0.04 |       69 | 49.58%     | ok               |

## MSFT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | -15.85%  | 4.75%              | -21.96% |    -0.38 |       66 | 34.78%     | ok               |
|          40 | -23.52%  | 4.75%              | -32.13% |    -0.54 |       69 | 38.44%     | ok               |
|          50 | -20.93%  | 4.75%              | -24.63% |    -0.56 |       60 | 30.12%     | ok               |
|          35 | -25.37%  | 4.75%              | -31.31% |    -0.57 |       73 | 44.26%     | ok               |
|          30 | -28.57%  | 4.75%              | -35.32% |    -0.63 |       81 | 49.08%     | ok               |

## MU Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 94.11%   | 546.84%            | -61.44% |     0.8  |       60 | 46.26%     | ok               |
|          45 | 82.67%   | 546.84%            | -62.59% |     0.76 |       62 | 43.43%     | ok               |
|          15 | 87.08%   | 546.84%            | -61.96% |     0.74 |       60 | 59.07%     | ok               |
|          30 | 77.26%   | 546.84%            | -64.76% |     0.72 |       55 | 51.08%     | ok               |
|          35 | 70.95%   | 546.84%            | -65.41% |     0.69 |       67 | 48.92%     | ok               |

## NEAR-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 145.69%  | 26.72%             | -37.88% |     1.12 |       28 | 21.65%     | ok               |
|          40 | 149.34%  | 26.72%             | -43.54% |     1.07 |       44 | 31.80%     | ok               |
|          45 | 116.38%  | 26.72%             | -48.45% |     0.95 |       46 | 27.59%     | ok               |
|          30 | 110.26%  | 26.72%             | -47.31% |     0.9  |       69 | 44.06%     | ok               |
|          35 | 95.02%   | 26.72%             | -52.62% |     0.85 |       66 | 36.97%     | ok               |

## NEM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -20.76%  | 143.79%            | -40.00% |    -0.12 |       72 | 57.57%     | ok               |
|          20 | -20.95%  | 143.79%            | -34.86% |    -0.14 |       77 | 52.58%     | ok               |
|          50 | -23.53%  | 143.79%            | -35.31% |    -0.26 |       50 | 36.27%     | ok               |
|          25 | -33.02%  | 143.79%            | -42.29% |    -0.38 |       74 | 50.25%     | ok               |
|          30 | -36.88%  | 143.79%            | -41.53% |    -0.47 |       76 | 48.25%     | ok               |

## NFLX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 18.75%   | -5.36%             | -16.28% |     0.54 |       40 | 27.95%     | ok               |
|          40 | 19.48%   | -5.36%             | -20.78% |     0.52 |       52 | 36.27%     | ok               |
|          35 | 14.46%   | -5.36%             | -18.30% |     0.4  |       80 | 41.43%     | ok               |
|          15 | 8.72%    | -5.36%             | -26.59% |     0.27 |       78 | 62.56%     | ok               |
|          45 | 6.50%    | -5.36%             | -18.06% |     0.24 |       56 | 31.95%     | ok               |

## NKE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -28.51%  | -51.51%            | -32.70% |    -0.56 |       69 | 30.28%     | ok               |
|          35 | -37.87%  | -51.51%            | -42.13% |    -0.74 |       75 | 37.60%     | ok               |
|          25 | -46.24%  | -51.51%            | -51.20% |    -0.77 |       89 | 50.92%     | ok               |
|          20 | -47.85%  | -51.51%            | -49.69% |    -0.79 |       92 | 53.91%     | ok               |
|          50 | -28.02%  | -51.51%            | -36.28% |    -0.9  |       50 | 17.47%     | ok               |

## NOW Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 2.82%    | -44.10%            | -49.77% |     0.24 |       73 | 57.07%     | ok               |
|          30 | 0.47%    | -44.10%            | -42.66% |     0.21 |       75 | 50.75%     | ok               |
|          15 | -2.09%   | -44.10%            | -52.56% |     0.2  |       79 | 60.40%     | ok               |
|          25 | -4.26%   | -44.10%            | -47.93% |     0.17 |       67 | 54.24%     | ok               |
|          35 | -13.17%  | -44.10%            | -48.24% |     0.04 |       78 | 45.92%     | ok               |

## NVDA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -2.74%   | 13.74%             | -38.53% |     0.18 |       72 | 52.05%     | ok               |
|          25 | -11.57%  | 13.74%             | -44.52% |     0.07 |       79 | 49.02%     | ok               |
|          30 | -11.23%  | 13.74%             | -43.72% |     0.07 |       78 | 46.17%     | ok               |
|          15 | -13.49%  | 13.74%             | -47.95% |     0.05 |       79 | 55.97%     | ok               |
|          35 | -23.39%  | 13.74%             | -51.29% |    -0.11 |       86 | 43.49%     | ok               |

## OP-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 57.21%   | -88.61%            | -30.63% |     0.85 |       34 | 12.07%     | ok               |
|          45 | 63.48%   | -88.61%            | -28.24% |     0.81 |       40 | 17.43%     | ok               |
|          40 | 41.74%   | -88.61%            | -43.68% |     0.61 |       46 | 25.67%     | ok               |
|          30 | 7.85%    | -88.61%            | -57.54% |     0.31 |       66 | 37.36%     | ok               |
|          35 | -0.99%   | -88.61%            | -56.85% |     0.2  |       56 | 31.03%     | ok               |

## ORCL Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 147.07%  | -28.30%            | -39.54% |     1.05 |       67 | 58.24%     | ok               |
|          45 | 95.50%   | -28.30%            | -32.35% |     0.91 |       56 | 36.77%     | ok               |
|          25 | 97.65%   | -28.30%            | -33.21% |     0.85 |       59 | 51.08%     | ok               |
|          20 | 93.85%   | -28.30%            | -34.70% |     0.83 |       68 | 54.08%     | ok               |
|          35 | 85.26%   | -28.30%            | -31.95% |     0.81 |       62 | 45.42%     | ok               |

## OXY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 6.11%    | -13.83%            | -28.48% |     0.23 |       65 | 44.59%     | ok               |
|          35 | 2.61%    | -13.83%            | -26.37% |     0.16 |       68 | 39.43%     | ok               |
|          40 | -5.63%   | -13.83%            | -28.30% |     0.01 |       56 | 35.94%     | ok               |
|          25 | -8.39%   | -13.83%            | -38.51% |    -0.01 |       73 | 48.25%     | ok               |
|          50 | -6.04%   | -13.83%            | -27.38% |    -0.01 |       48 | 28.95%     | ok               |

## PEP Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 19.50%   | -19.43%            | -11.91% |     0.75 |       42 | 29.12%     | ok               |
|          45 | 8.02%    | -19.43%            | -14.50% |     0.34 |       50 | 32.11%     | ok               |
|          30 | 0.59%    | -19.43%            | -21.35% |     0.09 |       74 | 46.26%     | ok               |
|          35 | -0.67%   | -19.43%            | -21.42% |     0.05 |       73 | 40.60%     | ok               |
|          40 | -1.62%   | -19.43%            | -18.04% |    -0    |       66 | 36.11%     | ok               |

## PEPE-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -38.20%  | -62.97%            | -67.67% |    -0    |       79 | 64.18%     | ok               |
|          20 | -35.25%  | -62.97%            | -67.73% |    -0.02 |       85 | 59.96%     | ok               |
|          30 | -40.90%  | -62.97%            | -69.21% |    -0.15 |       77 | 49.23%     | ok               |
|          25 | -52.30%  | -62.97%            | -72.80% |    -0.31 |       89 | 54.21%     | ok               |
|          35 | -50.10%  | -62.97%            | -69.70% |    -0.37 |       70 | 45.02%     | ok               |

## PFE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | -17.20%  | -5.34%             | -26.73% |    -0.52 |       54 | 23.13%     | ok               |
|          50 | -16.29%  | -5.34%             | -29.60% |    -0.54 |       42 | 19.80%     | ok               |
|          40 | -20.14%  | -5.34%             | -30.60% |    -0.6  |       76 | 28.29%     | ok               |
|          35 | -27.83%  | -5.34%             | -36.83% |    -0.85 |       86 | 34.78%     | ok               |
|          30 | -35.25%  | -5.34%             | -43.30% |    -1.08 |       81 | 37.77%     | ok               |

## PG Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -2.15%   | 5.10%              | -19.77% |    -0.02 |       50 | 32.45%     | ok               |
|          35 | -5.49%   | 5.10%              | -18.66% |    -0.14 |       58 | 35.94%     | ok               |
|          45 | -10.45%  | 5.10%              | -21.69% |    -0.36 |       50 | 30.12%     | ok               |
|          30 | -12.30%  | 5.10%              | -23.32% |    -0.38 |       57 | 39.10%     | ok               |
|          25 | -13.81%  | 5.10%              | -24.63% |    -0.43 |       67 | 40.43%     | ok               |

## PM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | -8.40%   | 75.01%             | -35.28% |    -0.11 |       84 | 43.59%     | ok               |
|          20 | -11.39%  | 75.01%             | -36.74% |    -0.16 |       83 | 52.25%     | ok               |
|          30 | -11.28%  | 75.01%             | -38.30% |    -0.17 |       79 | 47.09%     | ok               |
|          50 | -10.21%  | 75.01%             | -36.94% |    -0.19 |       66 | 34.61%     | ok               |
|          45 | -12.63%  | 75.01%             | -39.97% |    -0.25 |       70 | 37.10%     | ok               |

## POL-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 28.64%   | -66.44%            | -45.53% |     0.49 |       75 | 56.32%     | ok               |
|          30 | 26.41%   | -66.44%            | -45.53% |     0.47 |       83 | 50.96%     | ok               |
|          20 | 21.31%   | -66.44%            | -48.58% |     0.43 |       84 | 60.34%     | ok               |
|          15 | 17.87%   | -66.44%            | -48.61% |     0.4  |       87 | 65.33%     | ok               |
|          40 | 12.87%   | -66.44%            | -35.54% |     0.34 |       60 | 33.91%     | ok               |

## QCOM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -21.17%  | -13.55%            | -48.91% |    -0.1  |       73 | 41.76%     | ok               |
|          20 | -26.96%  | -13.55%            | -48.77% |    -0.18 |       69 | 45.09%     | ok               |
|          35 | -27.29%  | -13.55%            | -44.11% |    -0.23 |       79 | 37.60%     | ok               |
|          15 | -35.79%  | -13.55%            | -52.77% |    -0.32 |       71 | 47.75%     | ok               |
|          30 | -35.78%  | -13.55%            | -50.90% |    -0.37 |       77 | 40.10%     | ok               |

## QQQ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -0.34%   | 37.55%             | -17.16% |     0.09 |       77 | 51.91%     | ok               |
|          25 | -2.06%   | 37.55%             | -14.05% |     0.04 |       67 | 44.76%     | ok               |
|          30 | -3.24%   | 37.55%             | -15.84% |     0.01 |       72 | 42.10%     | ok               |
|          20 | -4.60%   | 37.55%             | -14.88% |    -0.02 |       79 | 47.92%     | ok               |
|          35 | -15.50%  | 37.55%             | -18.29% |    -0.35 |       78 | 37.60%     | ok               |

## RENDER-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 43.69%   | -64.94%            | -44.97% |     0.59 |       84 | 62.84%     | ok               |
|          20 | 32.62%   | -64.94%            | -51.80% |     0.52 |       91 | 58.24%     | ok               |
|          25 | 2.13%    | -64.94%            | -51.59% |     0.29 |       89 | 52.49%     | ok               |
|          30 | -39.57%  | -64.94%            | -56.14% |    -0.21 |       94 | 46.74%     | ok               |
|          35 | -49.25%  | -64.94%            | -58.98% |    -0.45 |       86 | 40.80%     | ok               |

## RTX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 28.28%   | 100.00%            | -18.59% |     0.63 |       64 | 55.91%     | ok               |
|          20 | 28.37%   | 100.00%            | -18.66% |     0.63 |       72 | 58.40%     | ok               |
|          15 | 22.38%   | 100.00%            | -19.55% |     0.52 |       65 | 61.40%     | ok               |
|          30 | 20.30%   | 100.00%            | -16.99% |     0.5  |       73 | 52.58%     | ok               |
|          50 | 14.26%   | 100.00%            | -18.42% |     0.46 |       62 | 39.27%     | ok               |

## SBUX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 6.67%    | 36.34%             | -25.13% |     0.25 |       46 | 24.13%     | ok               |
|          40 | 6.16%    | 36.34%             | -26.45% |     0.23 |       54 | 32.45%     | ok               |
|          25 | 5.85%    | 36.34%             | -24.59% |     0.22 |       61 | 41.43%     | ok               |
|          45 | 4.20%    | 36.34%             | -28.26% |     0.19 |       58 | 28.12%     | ok               |
|          35 | -1.66%   | 36.34%             | -27.55% |     0.06 |       66 | 36.27%     | ok               |

## SCHW Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -4.22%   | 50.47%             | -25.55% |    -0.01 |       71 | 52.41%     | ok               |
|          25 | -4.86%   | 50.47%             | -25.04% |    -0.02 |       63 | 50.75%     | ok               |
|          50 | -4.27%   | 50.47%             | -13.28% |    -0.1  |       60 | 28.79%     | ok               |
|          45 | -6.89%   | 50.47%             | -16.53% |    -0.15 |       62 | 31.78%     | ok               |
|          15 | -10.78%  | 50.47%             | -27.79% |    -0.16 |       80 | 56.57%     | ok               |

## SHIB-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 4.41%    | -71.71%            | -41.39% |     0.27 |       78 | 68.58%     | ok               |
|          20 | -5.76%   | -71.71%            | -45.34% |     0.15 |       74 | 62.64%     | ok               |
|          35 | -16.92%  | -71.71%            | -41.90% |    -0.05 |       73 | 45.79%     | ok               |
|          25 | -23.89%  | -71.71%            | -44.41% |    -0.12 |       76 | 58.81%     | ok               |
|          40 | -20.48%  | -71.71%            | -40.95% |    -0.14 |       64 | 36.78%     | ok               |

## SHY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd    |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:-------|---------:|---------:|:-----------|:-----------------|
|          30 | -2.08%   | -0.78%             | -3.47% |    -0.69 |       54 | 38.60%     | ok               |
|          40 | -2.07%   | -0.78%             | -3.52% |    -0.71 |       58 | 35.44%     | ok               |
|          45 | -2.14%   | -0.78%             | -3.37% |    -0.81 |       56 | 28.79%     | ok               |
|          35 | -2.50%   | -0.78%             | -3.68% |    -0.85 |       56 | 36.61%     | ok               |
|          50 | -2.14%   | -0.78%             | -3.34% |    -0.86 |       46 | 24.79%     | ok               |

## SKY-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -45.80%  | -45.73%            | -65.72% |    -0.43 |       83 | 58.05%     | ok               |
|          35 | -40.60%  | -45.73%            | -60.94% |    -0.44 |       80 | 39.27%     | ok               |
|          30 | -44.64%  | -45.73%            | -63.60% |    -0.48 |       89 | 47.32%     | ok               |
|          40 | -45.95%  | -45.73%            | -63.28% |    -0.59 |       68 | 35.82%     | ok               |
|          25 | -50.90%  | -45.73%            | -66.89% |    -0.6  |       82 | 50.57%     | ok               |

## SLB Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | -5.04%   | -2.15%             | -25.36% |    -0    |       58 | 31.78%     | ok               |
|          40 | -10.65%  | -2.15%             | -28.43% |    -0.12 |       50 | 34.61%     | ok               |
|          50 | -10.24%  | -2.15%             | -27.36% |    -0.16 |       50 | 26.12%     | ok               |
|          35 | -30.16%  | -2.15%             | -44.49% |    -0.56 |       72 | 42.26%     | ok               |
|          25 | -37.80%  | -2.15%             | -52.42% |    -0.68 |       85 | 53.58%     | ok               |

## SLV Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 63.27%   | 59.27%             | -28.72% |     0.81 |       52 | 32.78%     | ok               |
|          45 | 60.36%   | 59.27%             | -31.33% |     0.78 |       61 | 34.61%     | ok               |
|          40 | 58.56%   | 59.27%             | -34.28% |     0.76 |       63 | 36.61%     | ok               |
|          20 | 57.21%   | 59.27%             | -38.05% |     0.72 |       66 | 47.92%     | ok               |
|          30 | 48.13%   | 59.27%             | -36.45% |     0.66 |       62 | 44.26%     | ok               |

## SMH Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 58.00%   | 75.61%             | -31.01% |     0.78 |       49 | 45.76%     | ok               |
|          25 | 43.71%   | 75.61%             | -32.92% |     0.66 |       46 | 44.26%     | ok               |
|          30 | 39.10%   | 75.61%             | -33.97% |     0.61 |       52 | 42.76%     | ok               |
|          35 | 29.42%   | 75.61%             | -34.34% |     0.52 |       60 | 40.43%     | ok               |
|          45 | 25.39%   | 75.61%             | -32.22% |     0.49 |       52 | 34.11%     | ok               |

## SNX-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 14.54%   | -78.29%            | -42.92% |     0.37 |       52 | 28.54%     | ok               |
|          40 | 14.60%   | -78.29%            | -29.01% |     0.36 |       46 | 24.33%     | ok               |
|          20 | 6.18%    | -78.29%            | -53.03% |     0.3  |       73 | 44.64%     | ok               |
|          15 | -10.71%  | -78.29%            | -54.74% |     0.13 |       76 | 49.43%     | ok               |
|          30 | -12.95%  | -78.29%            | -50.74% |     0.05 |       62 | 35.06%     | ok               |

## SOL-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 56.55%   | -59.53%            | -39.83% |     0.73 |       54 | 40.61%     | ok               |
|          35 | 29.25%   | -59.53%            | -43.79% |     0.5  |       70 | 47.32%     | ok               |
|          45 | 22.27%   | -59.53%            | -46.91% |     0.45 |       52 | 34.10%     | ok               |
|          15 | 22.17%   | -59.53%            | -46.84% |     0.44 |       73 | 65.52%     | ok               |
|          20 | 13.12%   | -59.53%            | -44.99% |     0.36 |       70 | 60.34%     | ok               |

## SOXX Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 44.17%   | 71.99%             | -39.85% |     0.64 |       57 | 44.09%     | ok               |
|          30 | 40.16%   | 71.99%             | -40.34% |     0.6  |       59 | 41.93%     | ok               |
|          35 | 38.80%   | 71.99%             | -38.63% |     0.59 |       59 | 39.60%     | ok               |
|          20 | 33.72%   | 71.99%             | -38.67% |     0.54 |       63 | 44.76%     | ok               |
|          40 | 23.79%   | 71.99%             | -40.71% |     0.45 |       56 | 36.61%     | ok               |

## SPY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 1.54%    | 32.02%             | -14.25% |     0.12 |       66 | 48.59%     | ok               |
|          15 | -1.40%   | 32.02%             | -16.80% |     0.02 |       73 | 51.75%     | ok               |
|          25 | -4.05%   | 32.02%             | -15.22% |    -0.08 |       64 | 47.59%     | ok               |
|          30 | -8.73%   | 32.02%             | -16.47% |    -0.26 |       67 | 45.09%     | ok               |
|          35 | -9.14%   | 32.02%             | -16.53% |    -0.29 |       63 | 41.60%     | ok               |

## SUSHI-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -56.06%  | -77.91%            | -79.80% |    -0.41 |       89 | 57.85%     | ok               |
|          50 | -33.07%  | -77.91%            | -42.50% |    -0.42 |       68 | 17.24%     | ok               |
|          35 | -47.95%  | -77.91%            | -71.33% |    -0.44 |       77 | 40.04%     | ok               |
|          40 | -44.56%  | -77.91%            | -63.59% |    -0.44 |       70 | 34.48%     | ok               |
|          45 | -43.76%  | -77.91%            | -61.79% |    -0.5  |       70 | 25.10%     | ok               |

## T Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 54.63%   | 16.79%             | -18.13% |     0.95 |       72 | 61.56%     | ok               |
|          25 | 52.83%   | 16.79%             | -17.66% |     0.93 |       72 | 58.90%     | ok               |
|          15 | 55.20%   | 16.79%             | -15.08% |     0.93 |       77 | 66.22%     | ok               |
|          30 | 48.69%   | 16.79%             | -17.01% |     0.89 |       70 | 56.24%     | ok               |
|          35 | 31.20%   | 16.79%             | -14.49% |     0.66 |       78 | 51.08%     | ok               |

## TGT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 4.26%    | 14.72%             | -28.77% |     0.19 |       84 | 47.59%     | ok               |
|          15 | -2.93%   | 14.72%             | -28.14% |     0.07 |       70 | 52.41%     | ok               |
|          30 | -1.57%   | 14.72%             | -32.33% |     0.06 |       60 | 39.93%     | ok               |
|          25 | -3.52%   | 14.72%             | -34.00% |     0.03 |       68 | 42.93%     | ok               |
|          45 | -3.69%   | 14.72%             | -24.92% |     0    |       48 | 31.61%     | ok               |

## TIA-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -21.21%  | -84.09%            | -66.82% |     0.15 |       90 | 60.15%     | ok               |
|          25 | -33.69%  | -84.09%            | -69.36% |    -0.04 |       86 | 48.28%     | ok               |
|          35 | -26.28%  | -84.09%            | -66.58% |    -0.06 |       72 | 36.21%     | ok               |
|          20 | -41.92%  | -84.09%            | -68.67% |    -0.11 |       88 | 54.02%     | ok               |
|          30 | -44.16%  | -84.09%            | -73.30% |    -0.22 |       85 | 43.10%     | ok               |

## TLT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -6.04%   | -12.75%            | -11.07% |    -0.6  |       34 | 18.30%     | ok               |
|          45 | -13.69%  | -12.75%            | -14.54% |    -1.26 |       48 | 23.13%     | ok               |
|          30 | -20.69%  | -12.75%            | -24.66% |    -1.35 |       76 | 38.27%     | ok               |
|          15 | -25.12%  | -12.75%            | -29.20% |    -1.52 |       69 | 46.59%     | ok               |
|          40 | -18.10%  | -12.75%            | -18.77% |    -1.53 |       56 | 27.79%     | ok               |

## TMO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 45.90%   | 30.33%             | -8.17%  |     0.99 |       50 | 35.11%     | ok               |
|          45 | 46.19%   | 30.33%             | -9.69%  |     0.95 |       52 | 39.93%     | ok               |
|          35 | 48.23%   | 30.33%             | -13.84% |     0.9  |       63 | 49.25%     | ok               |
|          20 | 50.98%   | 30.33%             | -22.89% |     0.87 |       72 | 60.73%     | ok               |
|          30 | 46.18%   | 30.33%             | -18.85% |     0.84 |       63 | 55.07%     | ok               |

## TMUS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -5.89%   | -10.38%            | -41.04% |    -0.01 |       70 | 59.40%     | ok               |
|          30 | -5.43%   | -10.38%            | -33.05% |    -0.02 |       74 | 45.76%     | ok               |
|          20 | -10.45%  | -10.38%            | -39.79% |    -0.11 |       74 | 53.58%     | ok               |
|          25 | -11.33%  | -10.38%            | -39.29% |    -0.14 |       77 | 49.08%     | ok               |
|          50 | -9.61%   | -10.38%            | -32.38% |    -0.2  |       56 | 31.45%     | ok               |

## TRX-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 31.00%   | -5.55%             | -19.01% |     0.89 |       54 | 42.53%     | ok               |
|          30 | 30.01%   | -5.55%             | -23.13% |     0.83 |       60 | 52.68%     | ok               |
|          35 | 29.24%   | -5.55%             | -22.00% |     0.82 |       60 | 50.00%     | ok               |
|          20 | 28.87%   | -5.55%             | -26.09% |     0.75 |       55 | 59.39%     | ok               |
|          25 | 24.87%   | -5.55%             | -27.06% |     0.7  |       62 | 55.94%     | ok               |

## TSLA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 22.88%   | 45.91%             | -27.35% |     0.43 |       62 | 27.62%     | ok               |
|          40 | -7.57%   | 45.91%             | -47.79% |     0.1  |       61 | 32.61%     | ok               |
|          45 | -22.28%  | 45.91%             | -49.79% |    -0.11 |       67 | 30.12%     | ok               |
|          35 | -36.84%  | 45.91%             | -58.26% |    -0.3  |       74 | 34.94%     | ok               |
|          30 | -48.63%  | 45.91%             | -57.75% |    -0.5  |       76 | 39.27%     | ok               |

## TXN Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -2.83%   | 42.90%             | -43.40% |     0.08 |       68 | 31.11%     | ok               |
|          35 | -16.52%  | 42.90%             | -41.87% |    -0.13 |       84 | 44.59%     | ok               |
|          20 | -25.34%  | 42.90%             | -36.96% |    -0.22 |       76 | 54.74%     | ok               |
|          40 | -21.63%  | 42.90%             | -44.32% |    -0.23 |       78 | 42.10%     | ok               |
|          15 | -27.04%  | 42.90%             | -37.80% |    -0.24 |       81 | 59.07%     | ok               |

## UNH Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 26.20%   | -36.38%            | -25.54% |     0.48 |       72 | 48.09%     | ok               |
|          35 | 23.87%   | -36.38%            | -26.45% |     0.46 |       69 | 42.93%     | ok               |
|          15 | 23.60%   | -36.38%            | -26.07% |     0.44 |       78 | 63.23%     | ok               |
|          50 | 20.34%   | -36.38%            | -35.31% |     0.43 |       52 | 29.62%     | ok               |
|          20 | 21.35%   | -36.38%            | -26.96% |     0.42 |       73 | 56.91%     | ok               |

## UNI-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 138.73%  | -47.23%            | -22.21% |     1.16 |       52 | 27.59%     | ok               |
|          45 | 105.05%  | -47.23%            | -30.17% |     0.95 |       60 | 35.44%     | ok               |
|          40 | 76.66%   | -47.23%            | -43.84% |     0.79 |       66 | 42.15%     | ok               |
|          35 | 66.69%   | -47.23%            | -48.64% |     0.73 |       66 | 47.51%     | ok               |
|          25 | 24.91%   | -47.23%            | -62.04% |     0.48 |       80 | 56.13%     | ok               |

## UPS Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -14.07%  | -21.61%            | -24.11% |    -0.24 |       46 | 25.62%     | ok               |
|          40 | -16.07%  | -21.61%            | -25.98% |    -0.25 |       62 | 35.11%     | ok               |
|          20 | -22.18%  | -21.61%            | -33.47% |    -0.31 |       80 | 52.58%     | ok               |
|          15 | -24.74%  | -21.61%            | -35.66% |    -0.36 |       82 | 56.07%     | ok               |
|          25 | -28.06%  | -21.61%            | -36.37% |    -0.46 |       73 | 49.08%     | ok               |

## USO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 7.75%    | 75.92%             | -38.55% |     0.26 |       73 | 37.94%     | ok               |
|          45 | 7.36%    | 75.92%             | -32.66% |     0.24 |       44 | 23.63%     | ok               |
|          15 | 4.48%    | 75.92%             | -35.08% |     0.22 |       66 | 41.76%     | ok               |
|          25 | 1.51%    | 75.92%             | -38.55% |     0.17 |       71 | 35.27%     | ok               |
|          50 | -2.42%   | 75.92%             | -28.71% |     0.09 |       46 | 21.96%     | ok               |

## VEA Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -0.80%   | 35.39%             | -18.22% |     0.03 |       62 | 49.58%     | ok               |
|          20 | -2.75%   | 35.39%             | -18.42% |    -0.05 |       63 | 46.92%     | ok               |
|          30 | -6.44%   | 35.39%             | -17.88% |    -0.23 |       66 | 40.77%     | ok               |
|          25 | -7.54%   | 35.39%             | -19.46% |    -0.26 |       65 | 44.93%     | ok               |
|          35 | -8.47%   | 35.39%             | -18.15% |    -0.32 |       54 | 38.27%     | ok               |

## VIXY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -48.78%  | -57.87%            | -71.11% |    -0.41 |       38 | 9.32%      | ok               |
|          45 | -56.14%  | -57.87%            | -77.30% |    -0.52 |       58 | 14.48%     | ok               |
|          40 | -65.57%  | -57.87%            | -82.18% |    -0.66 |       72 | 18.47%     | ok               |
|          35 | -74.72%  | -57.87%            | -86.23% |    -0.83 |       98 | 25.12%     | ok               |
|          30 | -84.63%  | -57.87%            | -91.73% |    -1.13 |      104 | 32.45%     | ok               |

## VNQ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -11.20%  | 8.44%              | -17.58% |    -0.53 |       42 | 22.13%     | ok               |
|          25 | -13.98%  | 8.44%              | -22.16% |    -0.53 |       72 | 42.93%     | ok               |
|          45 | -12.33%  | 8.44%              | -19.51% |    -0.57 |       54 | 24.96%     | ok               |
|          20 | -15.65%  | 8.44%              | -23.83% |    -0.59 |       72 | 46.26%     | ok               |
|          15 | -16.55%  | 8.44%              | -24.73% |    -0.62 |       67 | 47.59%     | ok               |

## VTI Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 0.10%    | 32.06%             | -13.96% |     0.07 |       67 | 49.25%     | ok               |
|          15 | -7.67%   | 32.06%             | -15.70% |    -0.19 |       70 | 51.91%     | ok               |
|          25 | -11.34%  | 32.06%             | -16.10% |    -0.35 |       61 | 47.42%     | ok               |
|          35 | -16.60%  | 32.06%             | -21.19% |    -0.63 |       68 | 41.26%     | ok               |
|          40 | -16.56%  | 32.06%             | -20.73% |    -0.66 |       74 | 36.27%     | ok               |

## VWO Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | -9.23%   | 23.29%             | -25.84% |    -0.23 |       69 | 44.59%     | ok               |
|          15 | -9.89%   | 23.29%             | -23.70% |    -0.25 |       74 | 46.76%     | ok               |
|          45 | -12.23%  | 23.29%             | -23.08% |    -0.4  |       56 | 31.78%     | ok               |
|          40 | -13.19%  | 23.29%             | -23.50% |    -0.43 |       66 | 34.44%     | ok               |
|          30 | -15.81%  | 23.29%             | -25.04% |    -0.49 |       80 | 40.60%     | ok               |

## VZ Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -2.15%   | 16.29%             | -12.96% |    -0.01 |       56 | 28.29%     | ok               |
|          25 | -16.57%  | 16.29%             | -26.32% |    -0.4  |       81 | 47.25%     | ok               |
|          20 | -21.49%  | 16.29%             | -35.02% |    -0.41 |       80 | 52.41%     | ok               |
|          35 | -18.08%  | 16.29%             | -26.97% |    -0.52 |       64 | 38.77%     | ok               |
|          45 | -17.81%  | 16.29%             | -26.23% |    -0.54 |       72 | 32.61%     | ok               |

## WFC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | -8.53%   | 34.00%             | -20.02% |    -0.22 |       54 | 31.95%     | ok               |
|          35 | -13.60%  | 34.00%             | -27.31% |    -0.25 |       73 | 42.26%     | ok               |
|          20 | -22.13%  | 34.00%             | -33.29% |    -0.35 |       78 | 54.24%     | ok               |
|          45 | -13.80%  | 34.00%             | -25.69% |    -0.35 |       56 | 35.44%     | ok               |
|          40 | -15.45%  | 34.00%             | -24.56% |    -0.39 |       62 | 38.44%     | ok               |

## WIF-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          20 | 38.97%   | -85.86%            | -46.37% |     0.56 |       70 | 52.68%     | ok               |
|          25 | 8.34%    | -85.86%            | -48.78% |     0.35 |       68 | 48.85%     | ok               |
|          15 | -0.34%   | -85.86%            | -51.53% |     0.3  |       82 | 56.13%     | ok               |
|          30 | -10.36%  | -85.86%            | -57.19% |     0.19 |       67 | 45.79%     | ok               |
|          35 | -10.60%  | -85.86%            | -60.80% |     0.13 |       65 | 39.27%     | ok               |

## WMT Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 32.34%   | 78.40%             | -14.82% |     0.93 |       44 | 36.77%     | ok               |
|          50 | 30.26%   | 78.40%             | -12.87% |     0.92 |       36 | 34.11%     | ok               |
|          35 | 26.98%   | 78.40%             | -18.90% |     0.76 |       62 | 44.59%     | ok               |
|          40 | 23.68%   | 78.40%             | -19.17% |     0.7  |       54 | 38.77%     | ok               |
|          15 | 8.67%    | 78.40%             | -26.82% |     0.28 |       82 | 59.07%     | ok               |

## XBI Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | 6.90%    | 64.62%             | -16.08% |     0.26 |       52 | 32.78%     | ok               |
|          45 | 6.15%    | 64.62%             | -17.35% |     0.24 |       50 | 30.62%     | ok               |
|          35 | -2.98%   | 64.62%             | -20.38% |     0    |       60 | 35.44%     | ok               |
|          50 | -2.87%   | 64.62%             | -18.20% |    -0.01 |       48 | 27.62%     | ok               |
|          30 | -5.00%   | 64.62%             | -21.53% |    -0.05 |       62 | 36.94%     | ok               |

## XLB Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          40 | -2.55%   | 14.93%             | -17.39% |    -0.03 |       54 | 29.45%     | ok               |
|          50 | -4.52%   | 14.93%             | -17.13% |    -0.12 |       44 | 24.63%     | ok               |
|          35 | -6.21%   | 14.93%             | -20.65% |    -0.16 |       56 | 32.61%     | ok               |
|          15 | -8.55%   | 14.93%             | -22.48% |    -0.21 |       66 | 44.26%     | ok               |
|          25 | -8.22%   | 14.93%             | -19.78% |    -0.22 |       60 | 39.27%     | ok               |

## XLC Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 0.51%    | 30.82%             | -12.33% |     0.08 |       61 | 46.76%     | ok               |
|          25 | -2.27%   | 30.82%             | -15.42% |    -0.01 |       64 | 48.92%     | ok               |
|          20 | -2.87%   | 30.82%             | -15.26% |    -0.02 |       69 | 51.41%     | ok               |
|          45 | -2.44%   | 30.82%             | -13.21% |    -0.04 |       60 | 37.27%     | ok               |
|          15 | -4.78%   | 30.82%             | -13.29% |    -0.07 |       71 | 56.57%     | ok               |

## XLE Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | 4.62%    | 36.02%             | -28.77% |     0.2  |       73 | 48.92%     | ok               |
|          50 | -0.76%   | 36.02%             | -25.98% |     0.06 |       58 | 38.60%     | ok               |
|          35 | -2.41%   | 36.02%             | -26.44% |     0.03 |       71 | 45.59%     | ok               |
|          25 | -4.31%   | 36.02%             | -31.76% |    -0.01 |       81 | 52.58%     | ok               |
|          45 | -3.45%   | 36.02%             | -28.46% |    -0.01 |       62 | 41.10%     | ok               |

## XLF Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -6.05%   | 31.16%             | -19.58% |    -0.14 |       74 | 57.07%     | ok               |
|          20 | -7.45%   | 31.16%             | -18.01% |    -0.2  |       74 | 54.08%     | ok               |
|          25 | -14.32%  | 31.16%             | -23.22% |    -0.47 |       79 | 50.92%     | ok               |
|          30 | -14.78%  | 31.16%             | -23.61% |    -0.51 |       80 | 48.42%     | ok               |
|          35 | -18.04%  | 31.16%             | -25.07% |    -0.67 |       72 | 44.43%     | ok               |

## XLI Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 1.32%    | 35.00%             | -9.07%  |     0.11 |       86 | 52.41%     | ok               |
|          20 | -7.25%   | 35.00%             | -12.74% |    -0.22 |       81 | 46.26%     | ok               |
|          40 | -11.22%  | 35.00%             | -16.04% |    -0.46 |       80 | 34.78%     | ok               |
|          30 | -12.33%  | 35.00%             | -20.11% |    -0.47 |       82 | 41.93%     | ok               |
|          45 | -11.26%  | 35.00%             | -18.10% |    -0.48 |       74 | 31.78%     | ok               |

## XLK Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | 41.08%   | 45.67%             | -18.59% |     0.74 |       54 | 51.41%     | ok               |
|          25 | 31.89%   | 45.67%             | -15.09% |     0.65 |       50 | 45.42%     | ok               |
|          20 | 32.31%   | 45.67%             | -19.69% |     0.64 |       56 | 48.25%     | ok               |
|          30 | 27.98%   | 45.67%             | -19.09% |     0.6  |       48 | 43.76%     | ok               |
|          35 | 10.11%   | 45.67%             | -21.79% |     0.3  |       60 | 40.27%     | ok               |

## XLM-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 21.82%   | -51.85%            | -51.61% |     0.43 |       69 | 53.45%     | ok               |
|          15 | 17.47%   | -51.85%            | -61.51% |     0.4  |       70 | 62.07%     | ok               |
|          30 | 4.48%    | -51.85%            | -54.74% |     0.27 |       71 | 50.77%     | ok               |
|          40 | 1.27%    | -51.85%            | -51.08% |     0.23 |       62 | 36.97%     | ok               |
|          20 | -2.29%   | -51.85%            | -63.17% |     0.22 |       70 | 56.13%     | ok               |

## XLP Threshold Sweep

|   threshold | return   | benchmark_return   | mdd    |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:-------|---------:|---------:|:-----------|:-----------------|
|          45 | 21.08%   | 17.03%             | -5.66% |     1.03 |       52 | 33.44%     | ok               |
|          40 | 19.28%   | 17.03%             | -7.32% |     0.94 |       66 | 36.61%     | ok               |
|          50 | 17.61%   | 17.03%             | -5.81% |     0.9  |       58 | 31.78%     | ok               |
|          30 | 17.79%   | 17.03%             | -8.04% |     0.83 |       61 | 42.43%     | ok               |
|          35 | 16.11%   | 17.03%             | -8.57% |     0.78 |       64 | 39.60%     | ok               |

## XLU Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          50 | 2.99%    | 24.68%             | -14.36% |     0.19 |       54 | 30.12%     | ok               |
|          45 | 1.86%    | 24.68%             | -15.30% |     0.13 |       58 | 31.28%     | ok               |
|          35 | 1.13%    | 24.68%             | -20.19% |     0.1  |       70 | 38.27%     | ok               |
|          40 | -2.63%   | 24.68%             | -18.38% |    -0.09 |       72 | 34.28%     | ok               |
|          30 | -3.25%   | 24.68%             | -20.87% |    -0.09 |       75 | 41.76%     | ok               |

## XLV Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          30 | -23.36%  | 24.31%             | -24.31% |    -1.06 |       76 | 38.27%     | ok               |
|          45 | -21.94%  | 24.31%             | -23.51% |    -1.11 |       60 | 27.45%     | ok               |
|          25 | -24.64%  | 24.31%             | -25.57% |    -1.11 |       76 | 40.43%     | ok               |
|          50 | -21.95%  | 24.31%             | -23.94% |    -1.15 |       56 | 24.79%     | ok               |
|          15 | -26.82%  | 24.31%             | -27.93% |    -1.16 |       85 | 44.43%     | ok               |

## XLY Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          15 | -8.64%   | 24.29%             | -18.98% |    -0.15 |       82 | 53.58%     | ok               |
|          30 | -11.68%  | 24.29%             | -22.28% |    -0.29 |       86 | 46.09%     | ok               |
|          20 | -13.91%  | 24.29%             | -22.50% |    -0.33 |       80 | 50.08%     | ok               |
|          35 | -14.00%  | 24.29%             | -23.94% |    -0.38 |       88 | 43.43%     | ok               |
|          50 | -11.96%  | 24.29%             | -13.09% |    -0.42 |       64 | 30.12%     | ok               |

## XOM Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | 5.40%    | 40.70%             | -19.90% |     0.22 |       59 | 38.27%     | ok               |
|          30 | 4.26%    | 40.70%             | -20.29% |     0.19 |       59 | 37.44%     | ok               |
|          50 | 3.48%    | 40.70%             | -21.35% |     0.17 |       40 | 29.28%     | ok               |
|          45 | -1.68%   | 40.70%             | -23.33% |     0.03 |       44 | 30.45%     | ok               |
|          40 | -3.14%   | 40.70%             | -21.45% |    -0.01 |       54 | 33.78%     | ok               |

## XRP-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          35 | 13.69%   | -64.52%            | -34.08% |     0.35 |       76 | 45.40%     | ok               |
|          20 | 5.88%    | -64.52%            | -37.30% |     0.28 |       74 | 57.47%     | ok               |
|          15 | 4.35%    | -64.52%            | -38.27% |     0.27 |       75 | 62.07%     | ok               |
|          40 | 0.78%    | -64.52%            | -33.93% |     0.2  |       70 | 38.12%     | ok               |
|          45 | -2.53%   | -64.52%            | -32.85% |     0.15 |       60 | 31.80%     | ok               |

## YFI-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          25 | -39.10%  | -71.92%            | -57.61% |    -0.4  |       76 | 48.66%     | ok               |
|          15 | -48.18%  | -71.92%            | -65.43% |    -0.53 |       82 | 57.66%     | ok               |
|          30 | -46.60%  | -71.92%            | -55.00% |    -0.63 |       76 | 43.10%     | ok               |
|          20 | -53.99%  | -71.92%            | -67.74% |    -0.7  |       82 | 52.68%     | ok               |
|          35 | -49.30%  | -71.92%            | -52.19% |    -0.77 |       68 | 37.93%     | ok               |

## ZEC-USD Threshold Sweep

|   threshold | return   | benchmark_return   | mdd     |   sharpe |   trades | exposure   | skipped_reason   |
|------------:|:---------|:-------------------|:--------|---------:|---------:|:-----------|:-----------------|
|          45 | 164.97%  | 1914.44%           | -30.64% |     0.99 |       44 | 27.78%     | ok               |
|          50 | 136.12%  | 1914.44%           | -41.34% |     0.92 |       40 | 24.33%     | ok               |
|          35 | 107.52%  | 1914.44%           | -50.84% |     0.81 |       52 | 32.18%     | ok               |
|          40 | 97.98%   | 1914.44%           | -54.22% |     0.78 |       50 | 30.65%     | ok               |
|          30 | 89.56%   | 1914.44%           | -56.50% |     0.75 |       54 | 34.87%     | ok               |
