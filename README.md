# IT Help Desk Performance Dashboard — Excel

An interactive Excel dashboard built on **12,089 real IT support tickets** (Mar 2021 – Mar 2023). It answers the questions a support team lead asks every week: how many tickets, how fast they get solved, which priorities wait longest, and when the team is busiest.

![Dashboard](dashboard.png)

## Key numbers
| Metric | Value |
|---|---|
| Total tickets | 12,089 |
| Resolution rate | 94.1% |
| Median time to resolve | 6.1 days |
| Solved within 3 days | 37.0% |
| Urgent tickets | 49.8% |
| Reopen rate | 4.2% |

## Insights
- **Monday** is the busiest day and **11:00** is the peak hour, so staffing should be heaviest at the start of the week and late morning.
- Blocker and Highest tickets are solved in about 3 days, while Medium tickets take a median of **8.8 days**: the largest category is also the slowest.
- Ticket volume roughly doubled from spring 2021 to a peak in **January 2023**.

## Features
- **Year filter** (All / 2021 / 2022 / 2023) — a dropdown that updates every KPI, chart and table
- 6 KPI cards, an insights strip and 6 charts (monthly trend, priority, resolve time, weekday, hour, top regions, outcome)
- Top agents table with data bars
- Fully formula-driven: `COUNTIFS`, `SUMIFS`, array `MEDIAN(IF(...))`, data validation, conditional formatting — no macros, no pivot tables
- Times converted to Riyadh time (UTC+3)

## Files
| File | Description |
|---|---|
| `IT_Help_Desk_Dashboard.xlsx` | The dashboard (sheets: Dashboard, About, Analysis, Data) |
| `dashboard.png` | Preview |

## Data source
Help Desk Tickets — M. Abdellatif, Mendeley Data, V2. DOI: [10.17632/btm76zndnt.2](https://doi.org/10.17632/btm76zndnt.2). Region and agent names are anonymised in the source.

---
Built by **Abdulkarim Almalki** · [LinkedIn](https://www.linkedin.com/in/abdulkarim-almalki-) · [GitHub](https://github.com/abdulkarim-almalki)
