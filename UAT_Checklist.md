# User Acceptance Testing (UAT) – Sales Dashboard

Tested by: Wajiha Saherish | Date: Dec 2026 | Tool: Tableau Public

Status key: Pass / Fail

| Test ID | Jira Story | Test Step | Expected Result | Status | Notes |
|---|---|---|---|---|---|
| UAT-01 | SALES-2 KPI Overview | Select a year in the Year filter and look at the KPI cards | Total sales, total profit and total quantity show for the selected (current) year | Pass | 2023: Sales $733K, Profit $93.4K, Quantity 12.5K. Matches the data |
| UAT-02 | SALES-2 KPI Overview | Look at the KPI cards | Total sales, total profit and total quantity show for the previous year | Pass | Failed first, passed on retest (Defect 2 fixed). 2022 totals: Sales $609K, Profit $82K, Quantity 10K |
| UAT-03 | SALES-2 KPI Overview | Look at each KPI card | Each KPI shows the % change between the current and previous year | Pass | 2023: Sales +20.36%, Profit +14.24%, Quantity +26.83%. 2020 shows "None" because there is no 2019 data |
| UAT-04 | SALES-3 Monthly Trends | Look at the monthly trend chart for each KPI | Monthly sales, profit and quantity show for the current year | Pass | Dark line = current year |
| UAT-05 | SALES-3 Monthly Trends | Look at the monthly trend chart for each KPI | Monthly sales, profit and quantity show for the previous year | Pass | Grey line = previous year |
| UAT-06 | SALES-3 Monthly Trends | Look at the monthly trend chart for each KPI | The highest and lowest months are highlighted for each KPI | Pass | 2023 highest/lowest: Sales Nov/Feb, Profit Mar/Apr, Quantity Nov/Feb |
| UAT-07 | SALES-4 Subcategory Performance | Look at the subcategory chart | Sales and profit show for each subcategory for the current year | Pass | Sales and profit bars show for all 17 subcategories |
| UAT-08 | SALES-4 Subcategory Performance | Look at the subcategory chart | Sales and profit show for each subcategory for the previous year | Pass | Failed first, passed on retest (Defect 3 fixed). Previous year sales show as grey bars, previous year profit shows in the tooltip |
| UAT-09 | SALES-4 Subcategory Performance | Find a subcategory with negative profit | It is shown in a different color | Pass | 2023 losses show in orange: Tables, Machines, Supplies, Bookcases. Colors also stay correct when nothing has a loss (Defect 4 fixed) |
| UAT-10 | SALES-5 Weekly Trends | Look at the weekly trends chart | Weekly sales and weekly profit are shown | Pass | Both weekly charts show |
| UAT-11 | SALES-5 Weekly Trends | Look at the weekly trends chart | The average weekly sales and average weekly profit are shown | Pass | 2023 average lines: Sales $14K, Profit $2K |
| UAT-12 | SALES-5 Weekly Trends | Look at weeks above and below the average line | Weeks above and below average are highlighted for both sales and profit | Pass | Teal = above average, orange = below average |
| UAT-13 | SALES-6 Filters | Look at the filter panel | Filters for year, category, subcategory and region are available | Pass | All 4 are in the panel, plus State and City. Panel opens with the top right button |
| UAT-14 | SALES-6 Filters | Try selecting one year, then several categories, subcategories and regions | Only one year can be selected; several categories, subcategories and regions can be selected | Pass | Year takes one value; the others accept several |
| UAT-15 | SALES-6 Filters | Change each filter one at a time | All KPIs and charts update to match the filter | Pass | Failed first, passed on retest (Defect 1 fixed). Example: with Furniture selected, Total Sales changes to $215K |

## Result

All tests passed: 15 of 15 (12 on the first run, 3 after fixes)

Defects: 5 found, 5 fixed

## Defects

| Defect | Test ID | Problem | Fix | Status |
|---|---|---|---|---|
| 1 | UAT-15 | KPI totals and % change ignored the category, subcategory and region filters. Example: with Furniture selected, Total Sales stayed at $733K instead of $215K | On the Total Sales, Total Profit and Total Quantity sheets, right-click each filter and choose Add to Context | Fixed |
| 2 | UAT-02 | KPI cards did not show the previous year total | Add the previous year total to each KPI card title | Fixed |
| 3 | UAT-08 | Subcategory chart did not show previous year profit | Add the "py profit" field to the subcategory chart or its tooltip | Fixed |
| 4 | UAT-09 | When no subcategory had a loss, some profitable ones still showed in the orange Loss color. Example: 2023, Chairs and Phones only: Chairs was orange with a $7.6K profit | Subcategory sheet: Edit Colors on profit, Advanced, set Center to 0 | Fixed |
| 5 | None (cosmetic) | Typos in tooltips: "Differenc", "Heighest", "bellow" | Correct the spelling to "Difference", "Highest", "below" | Fixed |
