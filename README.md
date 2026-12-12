# CurrentIQ | ERCOT Point-to-Point Trading

**Systematic electricity-market trading research for capital and execution partners.**

CurrentIQ develops proprietary research and proposed daily portfolios for ERCOT point-to-point (PTP) trading. We are seeking a partner with qualified market access, execution capacity, collateral and an agreed risk mandate.

**[Read the investor brief (PDF)](data/docs/currentiq-ercot-investor-brief.pdf)** · **[Explore the detailed overview](data/docs/ercot-investor-overview.md)**

The results below reflect the latest published ledger; investor documents may cover an earlier reporting period.

## Latest published paper results

January 1, 2024–December 11, 2026 · 1,076 calendar days

| Portfolio | Modeled P&L | Maximum modeled drawdown |
| --- | ---: | ---: |
| **50-path limit** | **$5,456,415** | **$177,139** |
| 100-path limit | $6,725,230 | $221,863 |

### Annual results at the November 30, 2026 snapshot

| Period | 50-path limit | 100-path limit |
| --- | ---: | ---: |
| 2024 | $1,651,556 | $2,076,918 |
| 2025 | $2,070,800 | $2,486,979 |
| 2026 through November 30 | $1,731,290 | $2,147,638 |
| **Total** | **$5,453,646** | **$6,711,536** |

The 50-path portfolio retains approximately **81%** of the broader portfolio's modeled P&L in the latest ledger.

### Annualized daily P&L Sharpe at the November 30, 2026 snapshot

Common comparison window: **January 1, 2024–November 30, 2026** · 1,065 published daily observations.

| Portfolio | Published-series Sharpe |
| --- | ---: |
| **50-path limit** | **4.777** |
| 100-path limit | 5.230 |

Calculated as mean daily published modeled P&L divided by its sample standard deviation, multiplied by √365, with a zero benchmark. The published series includes the priced portion of 13 dates with pending prices for 50 paths and 26 for 100 paths. These are dollar-P&L statistics before costs. [50-path source](https://github.com/jameskim247/ptp-track-record/blob/bdca977fca4ada5261d89313d1d538c2c2909998/data/pairs-50/daily.csv) · [100-path source](https://github.com/jameskim247/ptp-track-record/blob/bdca977fca4ada5261d89313d1d538c2c2909998/data/pairs-100/daily.csv)

**Basis.** Hypothetical paper results, not executed trades. Retrospective development research uses modeled price-taking awards at twice the source-order quantities. P&L is before costs and market impact; unresolved awards can change the results. Drawdown is based on daily modeled P&L. [Evidence and assumptions](data/docs/evidence.md)

## Data and verification

[50-path ledger](data/pairs-50/) · [100-path ledger](data/pairs-100/) · [Risk and stress tests](data/risk/stress.md) · [Submission credit](data/docs/submission-credit.md)

[Execution assumptions](data/docs/ercot-investor-overview.md#execution-costs-and-credit)

Run `python3 scripts/verify.py` to check published-file bindings, calendar coverage, calculations and evidence.

## Explore a partnership

Begin with a technical review of how the portfolio fits your execution, settlement, credit and risk limits. An execution and capital assessment can then define a constrained forward evaluation.

**James Kim, PhD · CurrentIQ LLC · [james@currentiq.app](mailto:james@currentiq.app)** · [currentiq.app](https://currentiq.app)
