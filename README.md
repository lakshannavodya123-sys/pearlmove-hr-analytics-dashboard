# PearlMove HR Analytics Dashboard

A Power BI HR KPI dashboard for PearlMove Technologies, a made-up Sri Lankan tech and delivery company. All people and numbers are fictional.

![Home page](screenshots/1-home.png)

## Pages

### Workforce
Headcount, new hires, female share and tenure, with gauges for headcount vs budget and female share vs the 35% target.

![Workforce page](screenshots/2-workforce.png)

### Attrition
Attrition vs the 15% target, voluntary attrition, regrettable leavers, and why people leave (Sankey chart).

![Attrition page](screenshots/3-attrition.png)

### Recruitment
Positions filled, time to hire vs the 30-day target, offer acceptance and the hiring funnel.

![Recruitment page](screenshots/4-recruitment.png)

### Pay and performance
Fair pay by gender (compa-ratio), salary by job level, rating mix, absenteeism and training hours.

![Pay and performance page](screenshots/5-pay-and-performance.png)

A hidden **Department Profile** page opens when you right-click a department and choose **Drill through**.

## Main findings

- Headcount was 1,469 at the end of 2025, just under the budget of 1,500.
- Attrition fell from 20.7% in 2022 to 14.4% in 2025, inside the 15% target.
- In 2025, 300 people were hired and roles took about 23 days to fill (target 30 days).
- Women made up 36.1% of the workforce, above the 35% target.
- Absenteeism was 4.24%, a little above the 4% target.

## Features

| Feature | Where it is used |
|---------|------------------|
| Dark theme | Custom navy theme on every page |
| Clean Power Query | Data types set, labels fixed, 140 duplicate leave rows removed |
| Tooltips | Hover over a chart for month, department or hiring source details |
| Drill through | Right-click a department to open its profile page |
| Drill down | Year > Quarter > Month, and Division > Department > Job level |
| Conditional formatting | KPI numbers and gauges turn green, amber or red against target |
| Bookmarks | Buttons to switch between chart view and table view |
| Slicers | Year, division, office, gender, job level and more, plus a reset button |
| DAX measures | 184 measures in one measure table, in 7 levels |
| Custom visuals | Chiclet Slicer, Bullet Chart, Sankey chart and Word Cloud |

## How to open it

1. Download this repository (green **Code** button > **Download ZIP**) and unzip it.
2. Open the `.pbip` file inside `power-bi-project` in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free).
3. If Power BI asks about custom visuals, click **Enable**.
4. Click **Refresh**. If the data file is not found, go to **Home > Transform data > Edit parameters** and set `ExcelFilePath` to the Excel file in the `data` folder.

## More Power BI projects

- [Sri Lanka Tourism Story Dashboard](https://github.com/lakshannavodya123-sys/sri-lanka-tourism-dashboard)
- [PearlMove HR Analytics Dashboard](https://github.com/lakshannavodya123-sys/pearlmove-hr-analytics-dashboard)
- [Agro Company Sales Dashboard](https://github.com/lakshannavodya123-sys/agro-company-sales-dashboard)
- [Sample Sales Dashboard](https://github.com/lakshannavodya123-sys/power-bi-sample-sales-dashboard)
