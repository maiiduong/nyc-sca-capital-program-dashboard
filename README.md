# NYC School Construction Capital Program: Cost & Schedule Performance Dashboard

A Power BI project-controls dashboard built on public data from the NYC School Construction Authority (SCA). It reports cost and schedule performance across ~14,000 project phases, flags at-risk work, and recommends a mitigation action for each high-risk phase, the way a PMO reports on a capital program.

**Tools:** Power BI (Power Query, DAX), NYC Open Data
**Data:** [SCA Capital Project Schedules and Budgets](https://data.cityofnewyork.us/d/2xh6-psuq), as of Nov 5, 2026

![Portfolio Overview](portfolio_overview.png)

## Key findings
- **Portfolio:** $17.99B in tracked phase budgets is forecast to finish **$875M (4.9%) under budget** overall, but **$305M of forecast overruns sit in phases still in progress**, $297M of it in the SCA CIP program.
- **Schedule:** only **51% of completed phases finished on time**, with no lasting improvement since 2015 (yearly rate ranged 34%–67%). **1,042 in-progress phases are past their planned end; 508 are more than a year late.**
- **Risk:** the **10 largest in-progress overruns (about $123M)** are all Construction phases, and every one is more than a year late *and* more than 10% over budget, so all 10 are flagged for escalation and re-baselining.
- **By phase:** Construction phases are forecast ~$400M under budget, while Scope phases run slightly over.

## Dashboard pages
| Page | Question it answers |
|---|---|
| Portfolio Overview | Are we on budget overall, and which projects carry the most forecast overrun? |
| Schedule Performance | How late do phases run, and is on-time delivery improving? |
| Risk Register | Which phases are both late and over budget, and what should the PMO do about each? |
| Phase Detail | Row-level detail for every phase |

![Schedule Performance](schedule_performance.png)
![Risk Register](risk_register.png)

## Method

### Data cleaning (Power Query)
- Renamed and trimmed 13 columns (two source headers carried trailing spaces).
- Found that budget and date fields held **program codes instead of values** (IEH, FTK, DOER, DOES, DIIR, PNS), marking phases whose budget or schedule is not tracked in this dataset. Captured the codes in separate `Budget Code` and `Schedule Code` columns before converting, so no information was lost.
- Converted money and dates with locale-safe parsing (`en-US`), turning codes into blanks instead of errors: **0% conversion errors** after cleaning.

### Measures (DAX)
| Measure | Definition |
|---|---|
| Estimate at Completion (EAC) | Source field: current forecast final cost per phase |
| Variance at Completion | Budget − EAC (positive = under budget) |
| Overrun % / Overrun $ | (EAC − Budget) / Budget; dollars over budget where EAC > Budget |
| Days Late | Completed: actual end − planned end. In progress and past due: as-of date − planned end |
| On-Time Completion % | Completed phases with Days Late ≤ 0 ÷ completed phases with a planned end |
| Dollars at Risk | Sum of Overrun $ on in-progress phases |
| Risk Quadrant | Late & over budget / Over budget / Late / On track |
| Mitigation | Rule-based action: escalate (>365 days late and >10% over), value-engineer (>10% over), recovery schedule (>90 days late), monitor (any overrun) |

The dataset has no percent-complete field, so true earned-value metrics (CPI/SPI) are not possible. EAC vs. budget and days past planned end are used instead.

## Data quality notes
- **Validation:** measures were tested against known rows (e.g., K004 New School construction: 63 days late; K001 design phase: 36.5% over budget).
- **Bug caught:** an early version of On-Time Completion % counted phases with no planned end as "on time" (DAX treats blank as ≤ 0), inflating the rate to 79%. Cross-checking the KPI card against the lateness chart exposed it; the corrected rate is 51%.
- **To verify with the source:** K134 Demolition shows a 773% forecast overrun, and some in-progress phases are 4,000+ days (10+ years) past their planned end, likely records never closed out.

## Files
- `dashboard.pbix`: the Power BI report
- `Capital_Project_Schedules_and_Budgets_20261203.csv`: source data downloaded from NYC Open Data
- `*.png`: page screenshots
