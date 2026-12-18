# CurrentIQ | ERCOT Point-to-Point Trading

Jan 1, 2023 to Dec 17, 2026 · 1,447 daily observations  
Simulated P&L in USD.

[Investor brief (PDF)](data/docs/currentiq-ercot-investor-brief.pdf) · [Investor overview](data/docs/ercot-investor-overview.md)

| Cumulative P&L | Annualized Sharpe | Maximum drawdown | Worst day |
|---:|---:|---:|---:|
| **$8,149,017** | **3.353** | **-$429,490** | **-$287,906** |

![Cumulative P&L and drawdown](data/docs/assets/performance.svg)

## Annual results

| Year | P&L | Sharpe | Max drawdown | Worst day | Required capital | ROC |
|---|---:|---:|---:|---:|---:|---:|
| 2023 | $2,674,159.95 | 2.618 | -$429,490 | -$287,906 | $3,880,780.82 | 73.17% |
| 2024 | $1,685,615.47 | 4.689 | -$177,139 | -$171,180 | $935,779.95 | 185.69% |
| 2025 | $2,070,824.49 | 5.723 | -$131,343 | -$118,389 | $860,876.24 | 246.21% |
| 2026 YTD | $1,718,417.59 | 4.032 | -$139,913 | -$102,022 | $894,854.68 | 197.68% |

Capital includes operating cash and a risk reserve. ROC includes 4% annual interest on available cash. Credit factors are set to 1.

## Coverage

Paper dates cover Nov 20-30 and Dec 11-17, 2026. Other dates are simulated. Five days use provisional prices.

Blank amounts are pending and excluded from totals. A zero is a reported result. Each period shows reported days and calendar days within the dates shown. Partial periods include only reported days.

## Risk

Market prices and trading costs can change results. Losses can exceed the drawdown shown.

Sharpe uses daily P&L and sample volatility, annualized by √365. Annual drawdowns reset each January.

## Data

[Daily](data/core/daily.csv) · [Weekly](data/core/weekly.csv) · [Monthly](data/core/monthly.csv) · [Annual](data/core/summary.csv) · [Capital and ROC](data/core/capital.csv) · [Performance](data/core/performance.csv)
