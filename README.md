# CurrentIQ | ERCOT Point-to-Point Trading

Jan 1, 2023 to Dec 17, 2026 · 1,447 daily observations  
Simulated P&L in USD before transaction costs.

[Investor brief (PDF)](data/docs/currentiq-ercot-investor-brief.pdf) · [Investor overview](data/docs/ercot-investor-overview.md)

| Cumulative P&L | Annualized Sharpe | Maximum drawdown | Worst day |
|---:|---:|---:|---:|
| **$8,112,600** | **3.336** | **-$429,518** | **-$287,906** |

![Cumulative P&L and drawdown](data/docs/assets/performance.svg)

## Annual results

| Year | P&L | Maximum drawdown | Worst day | Required capital | ROC |
|---|---:|---:|---:|---:|---:|
| 2023 | $2,674,230 | -$429,518 | -$287,906 | Pending | Pending |
| 2024 | $1,651,556 | -$177,139 | -$171,180 | Pending | Pending |
| 2025 | $2,070,800 | -$131,343 | -$118,389 | Pending | Pending |
| 2026 | $1,716,014 | -$139,913 | -$102,022 | Pending | Pending |

## Coverage

Blank amounts are pending and excluded from totals. A zero is a reported result. Each period shows reported days and calendar days within the dates shown. Partial periods include only reported days.

Required capital covers operating needs plus twice maximum drawdown. ROC includes 4% annual interest on available cash. Trading P&L excludes interest.

Simulated fills exclude own-price impact. Executable depth remains unverified. No execution or partner fee is modeled. Some real-time settlement prices remain under review.

## Risk

Market prices, liquidity and execution costs can change results. Losses can exceed the drawdown shown.

Partial totals use reported days only. Blanks are pending. Estimates may be revised. Sharpe uses daily P&L and sample volatility, annualized by √365. Annual drawdowns reset each January.

## Data

[Daily](data/core/daily.csv) · [Weekly](data/core/weekly.csv) · [Monthly](data/core/monthly.csv) · [Annual](data/core/summary.csv)
