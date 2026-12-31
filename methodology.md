# ERCOT PTP · Methodology

[Results](README.md) · [Investor brief](investor-brief.pdf) · [CSV definitions](data/README.md)

**Simulation · January 1, 2023 – December 30, 2026**. These results replace the previous reporting format. Changes to strategy selection, sizing, clearing and charges make earlier series unsuitable for splicing into this record.

## Market inputs and coverage

A path spread equals the sink price minus the source price. Each awarded MWh earns the real-time spread less the day-ahead spread before charges. A negative day-ahead spread pays the trader at the auction. The position can then owe money in real time.

- **Balanced** — Trades both paths that cost money and paths that pay money at the day-ahead auction.
- **Long** — Emphasizes paths expected to cost money day-ahead and gain if the spread widens in real time.
- **Short** — Emphasizes paths expected to pay money day-ahead and gain if the offsetting real-time payment is smaller.

The model prices all component bids together and applies make-whole and debt allocations to awarded volume. Credit combines bid exposure with the common account’s settlement schedule. The historical planning limit was 750 bid IDs per day. Price impact is modeled for strategies and portfolios. The training period behind part of the path selection is unconfirmed.

Price impact is the modeled change in clearing price caused by the submitted orders. A portfolio is evaluated as one account, including interacting orders and common charges. Its results cannot be reproduced by adding the component returns. Historical market data cannot establish actual incremental fills, participant-specific credit terms or final invoices.

## Capital and return

For the reference size, operating funding is the greater of a $1M planning floor and peak modeled collateral plus the shortfall from the high-water mark of settled cash before final liquidation. The risk reserve is twice the observed maximum trading drawdown. The floor is a study assumption, not a universal exchange minimum. Funding uses full-history information and may understate future needs.

| Choice | Operating | Reserve | Funding | Adverse P&L / year | Adverse Sharpe | Adverse ROC |
| :--- | ---: | ---: | ---: | ---: | ---: | ---: |
| Long + Short | $2,350,381 | $367,028 | $2,717,409 | $1,013,629 | 2.45 | 33.10% |
| Balanced + Long | $2,400,893 | $547,314 | $2,948,207 | $877,706 | 1.97 | 23.18% |
| Balanced | $1,997,987 | $451,265 | $2,449,251 | $642,493 | 2.13 | 20.85% |
| Short | $1,877,446 | $374,923 | $2,252,369 | $491,098 | 1.50 | 17.86% |
| Long | $1,169,022 | $585,720 | $1,754,742 | $340,844 | 1.10 | 17.92% |

Annualized trading ROC equals average daily trading P&L times 365 divided by modeled funding. Calendar returns use each period’s actual P&L over that same fixed denominator. Figures exclude interest, financing, business overhead, taxes, management fees and partner compensation. The adverse sensitivity uses a funding denominator at least as large as the reference case.

A hosted pilot requires a separate replay with the desk’s budget, trade increments, fees and credit terms. The [starting-size Long + Short record](data/starting/daily.csv) assumes an existing ERCOT desk with available credit. Each day, the model accounts for outstanding obligations and sizes new bids within the remaining limit. It excludes bids below 1 MW. Annualized trading ROC uses fixed account capital, which includes a cash reserve. A new market participant would need a separate funding assessment. Any arrangement to share losses requires separate written terms.

## Selection and risk

The strategies were developed with knowledge of 2023–2026. We evaluated three individual strategies and four combinations. This page shows selected results, including at most two portfolios. The selection favors historical winners. The record provides no independent test of future profitability.

At selection, each calendar segment had to be profitable, as did the full record without its five largest daily gains. Maximum drawdown and worst daily loss could not exceed 20% and 10% of modeled funding. We also checked submission counts and required an adverse Sharpe of at least 1.0 and adverse trading ROC of at least 15%. The adverse scenario models reduced market depth and weaker trading results. It is a sensitivity test, not a loss bound.

The original choices were ordered by the geometric mean of ordinary and adverse Sharpe and trading ROC. Sharpe equals mean daily trading P&L divided by its sample standard deviation times the square root of 365. It includes zero days and does not adjust for serial correlation. Maximum drawdown is the largest decline in cumulative P&L from the preceding high, including a zero opening balance. Correlations use daily P&L on matching dates.

## Record verification

All results are modeled. Estimates and reconstructed orders may be included. [Verify a daily ID](data/README.md#decision-verification).
