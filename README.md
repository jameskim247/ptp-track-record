# CurrentIQ · ERCOT Point-to-Point Trading

These strategies trade changes in the price spread between two Texas locations from day-ahead to real time.

**Simulated results · January 1, 2023 – December 18, 2026 · 1,448 days**  
After modeled price impact and settlement charges. The strategies were developed and ranked with knowledge of this history.

[One-page brief](investor-brief.pdf) · [Daily records and CSV guide](data/README.md) · [Methodology](methodology.md) · [All markets](https://github.com/jameskim247/currentiq-power-trading)

## Results

| Choice | P&L / year | Sharpe | ROC | Max drawdown | Worst day | Positive months |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| **[Long + Short](data/portfolios/long-short/daily.csv)** | $2.35M | 4.68 | 87.2% | -6.5% | -$148K | 42 / 48 |
| **[Balanced + Long](data/portfolios/balanced-long/daily.csv)** | $2.31M | 4.28 | 78.5% | -9.3% | -$184K | 42 / 48 |
| [Balanced](data/strategies/balanced/daily.csv) | $1.44M | 4.15 | 58.7% | -9.2% | -$142K | 42 / 48 |
| [Short](data/strategies/short/daily.csv) | $1.35M | 3.62 | 59.8% | -8.3% | -$152K | 43 / 48 |
| [Long](data/strategies/long/daily.csv) | $1.08M | 2.87 | 61.3% | -16.7% | -$108K | 35 / 48 |

P&L, Sharpe and return on capital (ROC) are annualized. Drawdown is measured against modeled funding. The first two rows lead the full-period ranking.

**Included in the record** · December 1–18 · Long + Short -$149,312.

![Cumulative simulated trading P&L and drawdown for Long + Short and Balanced + Long](assets/performance.png)

## Trading P&L by year

| Choice | 2023 | 2024 | 2025 | 2026 to Dec 18 | Total |
| :--- | ---: | ---: | ---: | ---: | ---: |
| Long + Short | $2,724,875 | $1,930,453 | $2,664,757 | $2,019,272 | $9,339,357 |
| Balanced + Long | $2,688,540 | $1,767,566 | $2,746,407 | $1,980,883 | $9,183,397 |
| Balanced | $1,462,193 | $1,282,987 | $1,758,279 | $1,199,002 | $5,702,462 |
| Short | $1,363,424 | $1,317,631 | $1,542,206 | $1,122,380 | $5,345,641 |
| Long | $1,408,243 | $654,656 | $1,194,722 | $1,007,947 | $4,265,568 |

Dollar results cover only the dates shown. Individual years are not annualized. Impact is estimated from October 2026 for portfolios and from October 26 for individual strategies. The training period behind part of the path selection is unconfirmed.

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
