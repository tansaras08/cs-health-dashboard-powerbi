# Customer Health Dashboard (Power BI)

A three-page Power BI dashboard that shows which customers are healthy, which are at risk before renewal, and how well a SaaS portfolio keeps its revenue.

> **Self-initiated project on fictional sample data.** All company names, people and figures are made up. This is not client or employer work.

## The business question

A Customer Success team at a fictional company selling policy, claims and billing software to insurers wants to know:

1. Is the portfolio keeping and growing its revenue?
2. Which customers are using the product less over time?
3. Which upcoming renewals need attention first?

## The data

Fictional data for 30 insurance-software customers (P&C, Life, Health, brokers and MGAs) across three segments and three regions.

| Table | What it holds | Rows |
|---|---|---|
| Accounts | Segment, region, licensed seats, CSM, contract and renewal dates, NPS | 30 |
| Monthly usage | Active users, logins and features used per month, July to December 2026 | 176 |
| Support tickets | Priority, category, status and days to resolve | 97 |
| ARR movements | FY2026 starting ARR, expansion, contraction, churn and ending ARR | 30 |

The tables are in the [data](data) folder as CSV files.

## What I built

- **Three linked report pages:** portfolio overview, adoption and renewal risk
- **DAX measures** for Net Revenue Retention (NRR), Gross Revenue Retention (GRR), adoption rate and open tickets
- **A Red/Green health flag** that combines NPS with usage trends
- **Slicers** for segment, region and CSM, plus conditional formatting

**Tools:** Power BI Desktop, Power Query, DAX, Excel

## Screenshots

**Page 1: Portfolio overview.** Revenue, retention and adoption at a glance.

![Portfolio overview](images/01_portfolio_overview.png)

**Page 2: Adoption.** The monthly trend and the accounts slipping furthest.

![Adoption](images/02_adoption.png)

**Page 3: Renewal risk.** Renewals in the next six months, coloured by health flag.

![Renewal risk](images/03_renewal_risk.png)

**Data model.** The four tables linked on Account ID.

![Data model](images/04_data_model.png)

**DAX measure.** Net Revenue Retention (NRR), calculated as the retained base plus expansion, minus contraction and churn, divided by the retained base.

![NRR DAX measure](images/05_dax_measure_nrr.png)

## Key findings

| Finding | What it means for the CS team |
|---|---|
| **NRR 95.7%, GRR 88.3%.** Expansion of $285K did not cover $451K lost to downgrades and churn. | Protecting existing customers comes before new upsells. |
| **Adoption rose from 68.8% to 75.9% overall, but 6 customers fell from about 80% to below 50%.** | A healthy average can hide accounts heading towards a lost renewal. |
| **The health flag marks 5 of 22 upcoming renewals as at risk; 3 of them renew by February.** | These three get adoption recovery plans first. |

## What I learned

- How NRR and GRR are calculated, and why both matter: GRR shows what is kept, NRR shows whether growth covers the losses.
- How to link several tables in a data model and write DAX measures that respond to slicers.
- How a simple health flag turns a long renewal list into a priority list.

## Files in this repository

| Folder | Contents |
|---|---|
| [dashboard](dashboard) | The Power BI file (`cs_health_dashboard.pbix`). Open it in Power BI Desktop (free) to explore the report |
| [data](data) | The four sample data tables (CSV) |
| [images](images) | Screenshots of the three dashboard pages, the data model and a DAX measure |
