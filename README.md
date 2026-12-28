# Sales Performance Analysis: From Business Requirements to Tableau Dashboard

**Live dashboard:** [View on Tableau Public](https://public.tableau.com/views/SalesDashboard_17984546517020/Salesdashboard)

![Sales Dashboard](dashboard.png)

**Tools:** Tableau Public, Jira, GitHub

## Business Problem
Sales managers and executives need Tableau dashboards to analyse sales performance and customers, and to compare this year's results with last year's.

## Sales Dashboard – Business Requirements
1. **KPI Overview:** The dashboard must display total sales, total profit, and total quantity sold for the current and previous years so that stakeholders can evaluate year-over-year business performance.
2. **Monthly Sales Trends:** The dashboard must display monthly trends for each KPI for the current and previous years and highlight the highest and lowest performing months so that stakeholders can identify seasonal patterns and performance fluctuations.
3. **Product Subcategory Performance:** The dashboard must compare sales and profits across product subcategories for the current and previous years so that stakeholders can identify high-performing and underperforming products.
4. **Weekly Sales and Profit Trends:** The dashboard must display weekly sales and profit, calculate weekly averages, and highlight weeks performing above and below their respective averages so that stakeholders can monitor short-term performance.
5. **Interactivity and Filters:** The dashboard must allow stakeholders to interact with the data and apply relevant filters, such as year, product category, subcategory, and region, so that they can analyze specific business segments and make informed decisions.

## Success Measures
1. **Product Performance:** The sales manager can identify the top 5 and bottom 5 performing product subcategories based on sales and profit within 1 minute.
2. **Weekly Profit Analysis:** The sales manager can identify all weeks with profits above and below the weekly average within 1 minute.
3. **Year-over-Year Performance:** The sales manager can determine whether sales, profits, and quantities have increased or decreased compared to the previous year within 1 minute.

## Project Tracking (Jira)
I turned the 5 business requirements into user stories in Jira, each with testable acceptance criteria and a priority, grouped under one epic (Sales Performance Dashboard) on a Kanban board. Each story moved from To Do → In Progress → Done as that part of the dashboard was built and passed testing.

**Board at project start:**

![Jira Kanban board at project start](jira-board-start.png)

**Board at project end:**

![Jira Kanban board at project end](jira-board-finished.png)

## User Acceptance Testing (UAT)
I turned each story's acceptance criteria into a UAT checklist of 15 test cases (3 per story) and tested the finished dashboard against it.

- **First run:** 12 of 15 passed
- **Defects found:** 5 (KPI totals ignored the category, subcategory and region filters; KPI cards were missing the previous year totals; the subcategory chart was missing previous year profit; the loss color showed on profitable subcategories; tooltip typos)
- **After fixes:** 15 of 15 passed, 5 of 5 defects fixed

Full test cases, results and defect log: [UAT_Checklist.md](UAT_Checklist.md)

## Findings and Recommendations (2023)
**1. KPIs**
- **Finding:** When I looked at 2023, I noticed that sales grew 20.36% but profit only grew 14.24%. So we're selling more, but we're not keeping as much of it as I'd expect. It could be because of bigger discounts, higher costs, or selling more products that don't make much profit.
- **Recommendation:** I'd suggest the sales manager start by reviewing the discounts we gave in 2023 to see if they're cutting into our profit.

**2. Subcategories**
- **Finding:** I found four subcategories that lost money in 2023: Tables, Machines, Supplies and Bookcases. Tables was the worst, with a loss of about $8K even though it brought in about $61K in sales. So people are buying tables, but we're losing money on them.
- **Recommendation:** I'd start with Tables, since that's the biggest loss. I recommend the sales manager check the pricing and discounts on them before deciding whether to keep selling all of them.

**3. Monthly trends**
- **Finding:** November was our highest month, with about $118K in sales, and February was the lowest, with about $20K. Sales were also strongest in the last four months of the year, from September to December.
- **Recommendation:** I'd suggest stocking up on our best sellers in August so we're ready before it gets busy. For February, we could try a small promotion to bring in more sales during the slow time.

## Project Status
Complete: requirements, Jira tracking, dashboard build, UAT, and findings and recommendations.

## Credits
Dataset and dashboard design based on the Tableau project by [Data With Baraa](https://www.youtube.com/@DataWithBaraa). I rebuilt the dashboard myself and wrote the requirements, success measures, Jira user stories, UAT test cases, and findings and recommendations.
