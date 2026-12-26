# CurrentIQ | ERCOT Point-to-Point Trading

Jan 1, 2023 to Dec 25, 2026 · 1,455 daily observations

Simulated P&L in USD.

[Investor brief (PDF)](currentiq-ercot-investor-brief.pdf) · [Repository](../../README.md)

| Cumulative P&L | Annualized Sharpe | Maximum drawdown | Worst day |
|---:|---:|---:|---:|
| **$8,094,238** | **3.316** | **-$429,490** | **-$287,906** |

![Cumulative P&L and drawdown](assets/performance.svg)

## Annual results

| Year | P&L | Sharpe | Max drawdown | Worst day | Required capital | ROC |
|---|---:|---:|---:|---:|---:|---:|
| 2023 | $2,674,159.95 | 2.618 | -$429,490 | -$287,906 | $3,880,780.82 | 73.17% |
| 2024 | $1,685,615.47 | 4.689 | -$177,139 | -$171,180 | $935,779.95 | 185.69% |
| 2025 | $2,070,824.49 | 5.723 | -$131,343 | -$118,389 | $860,876.24 | 246.21% |
| 2026 YTD | $1,663,638.12 | 3.814 | -$139,913 | -$102,022 | $894,854.68 | 191.78% |

Capital includes operating cash and a risk reserve. ROC includes 4% annual interest on available cash. Credit factors are set to 1.

Sharpe uses daily P&L and sample volatility, annualized by √365. Annual drawdowns reset each January.

## Data

[Daily](../core/daily.csv) · [Weekly](../core/weekly.csv) · [Monthly](../core/monthly.csv) · [Annual](../core/summary.csv) · [Capital and ROC](../core/capital.csv) · [Performance](../core/performance.csv)
