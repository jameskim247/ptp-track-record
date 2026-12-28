# CurrentIQ · ERCOT Point-to-Point Trading

These strategies trade changes in the price spread between two Texas locations from day-ahead to real time.

**Simulated results · January 1, 2023 – December 27, 2026 · 1,457 days**  
After modeled price impact and settlement charges. The strategies were developed and ranked with knowledge of this history.

[One-page brief](investor-brief.pdf) · [Daily records and CSV guide](data/README.md) · [Methodology](methodology.md) · [All markets](https://github.com/jameskim247/currentiq-power-trading)

## Results

| Choice | P&L / year | Sharpe | ROC | Max drawdown | Worst day | Positive months |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **[Long + Short](data/portfolios/long-short/daily.csv)** | $2.34M | 4.66 | 86.2% | -6.8% | -$148K | 42 / 48 |
| **[Balanced + Long](data/portfolios/balanced-long/daily.csv)** | $2.30M | 4.26 | 78.0% | -9.3% | -$184K | 42 / 48 |
| [Balanced](data/strategies/balanced/daily.csv) | $1.43M | 4.15 | 58.6% | -9.2% | -$142K | 42 / 48 |
| [Short](data/strategies/short/daily.csv) | $1.35M | 3.63 | 59.9% | -8.3% | -$152K | 43 / 48 |
| [Long](data/strategies/long/daily.csv) | $1.06M | 2.84 | 60.5% | -16.7% | -$108K | 35 / 48 |

P&L, Sharpe and return on capital (ROC) are annualized. Drawdown is measured against modeled funding. The first two rows led the ranking at the original selection date.

**Included in the record** · December 1–27 · Long + Short -$140,551.

![Cumulative simulated trading P&L and drawdown for Long + Short and Balanced + Long](assets/performance.png)

## Trading P&L by year

| Choice | 2023 | 2024 | 2025 | 2026 to Dec 27 | Total |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Long + Short | $2,724,875 | $1,930,453 | $2,664,757 | $2,028,033 | $9,348,119 |
| Balanced + Long | $2,688,540 | $1,767,566 | $2,746,407 | $1,971,276 | $9,173,789 |
| Balanced | $1,462,193 | $1,282,987 | $1,758,279 | $1,223,102 | $5,726,562 |
| Short | $1,363,424 | $1,317,631 | $1,542,206 | $1,162,035 | $5,385,296 |
| Long | $1,408,243 | $654,656 | $1,194,722 | $979,059 | $4,236,679 |

Dollar results cover only the dates shown. Individual years are not annualized. Price impact is modeled for strategies and portfolios. The training period behind part of the path selection is unconfirmed.

## Daily P&L correlation

| Strategy | Balanced | Long | Short |
| :--- | ---: | ---: | ---: |
| Balanced | — | +0.18 | +0.89 |
| Long | +0.18 | — | -0.04 |
| Short | +0.89 | -0.04 | — |

The portfolios model all component orders in the same auction. They are alternatives to the individual strategies and overlap with them. Low average correlation can coexist with large losses on the same day.

## Hosting a strategy or portfolio

[Contact James Kim, PhD](mailto:info@currentiq.app) to evaluate a complete strategy or portfolio at your desk’s proposed size. A smaller pilot requires its own execution and funding review.

Historical simulations do not establish achievable fills or future returns. [CurrentIQ](https://currentiq.app/)

[Daily IDs](data/decisions.csv) · [How to verify a result](data/README.md#decision-verification)
