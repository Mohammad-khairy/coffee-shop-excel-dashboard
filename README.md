# Coffee Shop Sales Dashboard

![Coffee Shop Sales](header.svg)

![Microsoft Excel](https://img.shields.io/badge/Microsoft%20Excel-dashboard-217346?logo=microsoft-excel&logoColor=white)
![Power Query](https://img.shields.io/badge/Power%20Query-data%20prep-3d2716)
![Pivot Table](https://img.shields.io/badge/Pivot%20Table%20%2B%20Slicers-interactive-3d2716)
![DAX](https://img.shields.io/badge/DAX-measures-c98a4b)
![Status](https://img.shields.io/badge/status-complete-c98a4b)

## The project

A sales analytics workbook for a chain of 10 coffee shops, built in Excel over the 2023 trading year. It answers the questions a retail operator actually asks: Are we hitting target? Which stores pull their weight? When do customers buy - which months, quarters, weekdays versus weekends? Who are our customers, and which products make the money?

Headline numbers for the year:

- **5,008,512** net sales against a **5,254,990** target - about 4.7% under plan
- **2,110,479** net profit
- **8.03%** return rate and **8.75%** refund rate
- **10** stores, **12** months, **3** dashboard pages

The workbook is organized as three dashboard pages - **Store Performance**, **Revenue Analysis** and **Customer &amp; Product Analysis** - navigated with on-sheet arrow buttons, with a filter panel for month and age group.

## At a glance

<div align="center">
  <img src="insights.svg" alt="Headline metrics and chart" width="100%"/>
</div>

## The dashboard in motion

<div align="center">
  <img src="demo.gif" alt="Animated dashboard walkthrough" width="100%"/>
</div>

*Animated preview of the live dashboard - the full tour is in [demo.mp4](demo.mp4).*

## Page 1 - Store Performance

![Store Performance page](page-store-performance.jpg)

- **Actual vs Target KPI cards** - the 5,008,512 actual against the 5,254,990 target, always on screen.
- **Monthly Revenue Analysis** - the year's rhythm: revenue peaks in May and again in August, with the softest months at the start of the year.
- **Variance (Actual - Target)** - month-by-month columns of net sales against monthly target with a variance % line, so a good month in absolute terms is not confused with a good month against plan.
- **Revenue vs Target per Store** - all 10 stores ranked, pairing each store's net sales against its target so underperformers stand out at a glance.

## Page 2 - Revenue Analysis

![Revenue Analysis page](page-revenue-analysis.jpg)

- **Quarterly Revenue Analysis** - Q2 is the strongest quarter of 2023; the second half holds roughly flat.
- **Weekdays vs Weekend Revenue** - the business is weekday-driven: **72%** of revenue lands Monday to Friday, **28%** on weekends, the classic commuter-coffee pattern.
- **Monthly Revenue vs Target** - every month's actual bar next to its target bar, sorted to show where the gap to plan opened up.

## Page 3 - Customer &amp; Product Analysis

![Customer and Product Analysis page](page-customer-product.jpg)

A full KPI strip (Net Sales, Net Profit, Return Rate, Refund Rate) on top, a filter panel for age group and month on the left, then:

- **Profit by Gender** - how profit splits between male and female customers.
- **Average Spending by Age Groups** - average spend climbs steadily with age: the 46+ group spends the most per customer, the 18-25 group the least.
- **Most Profitable Age Group** - the 36-45 band contributes the largest share of profit; 18-25 the smallest.
- **Monthly Profit Trend** and **Month-over-Month Growth** - profit through the year with the growth line overlaid, so slowdowns are visible before they show up in the totals.
- **Profit by Day of Week** - profit ranked across the seven days.
- **Top 10 Selling Products** and **Top 10 Profitable Products** - the bestsellers by volume next to the bestsellers by profit, which are not the same list.

## Full walkthrough video

[Watch the dashboard being navigated end to end](demo.mp4) (25 seconds, no audio).

## Tools and techniques

- **Microsoft Excel** - Pivot Table, Pivot Charts, slicers and a filter panel over a transactional dataset cleaned and shaped in **Power Query**, with **DAX** measures
- Multi-page dashboard design with on-sheet navigation buttons
- Actual-vs-target variance analysis with a variance % axis
- Customer segmentation by gender and age band, product ranking by both volume and profit

## Files in this repo

| File | What it is |
| --- | --- |
| `page-store-performance.jpg` | Store Performance page |
| `page-revenue-analysis.jpg` | Revenue Analysis page |
| `page-customer-product.jpg` | Customer &amp; Product Analysis page |
| `demo.mp4` | Full walkthrough video |
