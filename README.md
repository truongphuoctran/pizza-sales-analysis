# Retail Pizza Sales Performance and SKU Strategy Analysis

**Tools:** SQL Server (T-SQL) · Power Query · DAX · Power BI

> **Analytics Pipeline:**  
> `Raw POS CSV` -> `SQL Server / T-SQL` -> `Power Query` -> `DAX` -> `Power BI`

---

## Table of Contents
1. [Executive Summary](#executive-summary)
2. [Dataset and Granularity](#dataset-and-granularity)
3. [Executive KPIs](#executive-kpis)
4. [Business Questions, Findings, and Recommendations](#business-questions-findings-and-recommendations)
5. [Deep-Dive Tables](#deep-dive-tables)
6. [Tools and Technical Workflow](#tools-and-technical-workflow)
7. [KPI Data Dictionary](#kpi-data-dictionary)
8. [Scope, Limitations, and Future Improvements](#scope-limitations-and-future-improvements)
9. [Project Files and Attribution](#project-files-and-attribution)

---

## Executive Summary

Retail pizza operations face sharp mealtime demand spikes, perishable ingredient risk, and multi-size pricing across dozens of menu items. This project analyzes **21,350 distinct POS orders** across **48,620 line-item rows** from calendar year **2015** to support store-level decisions in shift scheduling, prep planning, inventory purchasing, and SKU portfolio management.

Overall revenue of **$817,860.05** is supported by multi-pizza baskets averaging **2.32 pizzas per order** and a **$38.31 average order value**, rather than single-pizza walk-in purchases. Demand pressure comes primarily from intra-day congestion rather than seasonality: lunch from 12:00 to 13:59 and dinner from 17:00 to 19:59 absorb **54.9%** of all orders inside five peak hours daily, peaking on **Friday** at 3,538 orders, or 68.0 orders per day. Once normalized for calendar days, demand stayed relatively steady from January through August, with February's 28-day pace at 60.2 orders per day ranking second-highest behind July at 62.4 orders per day.

At the product level, leadership splits between two items: **The Thai Chicken Pizza** led revenue at **$43,434.25** through strong Large-size demand of 1,410 out of 2,371 units, while **The Classic Deluxe Pizza** led unit volume with **2,453 units** and order count with **2,329 orders**. At the bottom, **The Brie Carre Pizza** generated $11,588.50 from 490 units across 480 orders. It is the only recipe restricted to **Size Small at $23.65**, sitting outside the Medium and Large tiers that drive **76.38%** of revenue. Category revenue spreads evenly from 23.68% to 26.91%, whereas size revenue concentrates heavily in **Large at 45.89%** and **Medium at 30.49%**.

### Dashboard Preview

**Page 1 — Home: Sales Overview & Trends**  
Displays headline 2015 KPIs, weekly and monthly order trends, category and size breakdowns, and interactive category and date filters.  
<img width="1330" height="730" alt="Screenshot 2026-12-18 165800" src="https://github.com/user-attachments/assets/3e0672a6-043c-49e8-a484-46315d636914" />


**Page 2 — Best/Worst Sellers: Product Performance**  
Compares the Top 5 and Bottom 5 pizzas across revenue, unit quantity, and total orders, highlighting The Thai Chicken Pizza, The Classic Deluxe Pizza, and The Brie Carre Pizza.  
<img width="1333" height="742" alt="Screenshot 2026-12-18 165819" src="https://github.com/user-attachments/assets/1e08b0a1-777f-489a-bf9e-fc8b7da9b7d9" />


---

## Dataset and Granularity

| Attribute | Specification |
| :--- | :--- |
| **Coverage** | Calendar year 2015, non-leap year with 365 days |
| **SQL Table** | `[dbo].[pizza_sales]` in Microsoft SQL Server |
| **Record Volume** | 48,620 line-item rows · 21,350 distinct orders · 49,574 total pizzas sold |
| **Table Grain** | **Order Line-Item Level.** Checking `order_id` multiplicity with `HAVING COUNT(*) > 1` confirmed multiple rows share the same `order_id`, such as `order_id = 2794` spanning 5 rows. Using `COUNT(DISTINCT order_id)` instead of `COUNT(*)` prevented double-counting orders. |
| **Data Quality Checks** | Verified 0 NULL values across all 12 queried columns: `pizza_id`, `order_id`, `pizza_name_id`, `quantity`, `order_date`, `order_time`, `unit_price`, `total_price`, `pizza_size`, `pizza_category`, `pizza_ingredients`, `pizza_name`. |
| **Calendar Nuances** | 28-day February and 53 Thursdays in 2015; all other weekdays occurred 52 times. |

---

## Executive KPIs

| Total Revenue | Total Orders | Total Pizzas Sold | Average Order Value | Avg Pizzas / Order | Derived Avg Unit Price | Daily Order Pace |
| :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| **$817,860.05** | **21,350** | **49,574** | **$38.31** | **2.32** | **$16.50** | **58.49 / day** |

---

## Business Questions, Findings, and Recommendations

### 1. Baseline Performance — What defined 2015 store revenue?
Across 2015, 21,350 distinct orders generated $817,860.05 from 49,574 pizzas sold. With an average realized price of $16.50 per pizza, the $38.31 average order value is supported by an average basket size of 2.32 pizzas per order. Because multi-pizza baskets act as a core contributor to order value, store workflows and bundle promotions should protect multi-pizza order throughput during peak service. Management should monitor AOV, average pizzas per order, and realized unit price; separating shared group orders from individual multi-item purchases requires customer IDs absent from the dataset.

### 2. Ordering Rhythms — When do true bottlenecks and lulls occur?
Five peak hours across lunch from 12:00 to 13:59 at 23.3% and dinner from 17:00 to 19:59 at 31.6% concentrate **54.9%** of all orders. Weekly traffic peaks on **Friday** at 3,538 orders, or 68.0 per day, and drops **25.8%** by **Sunday** at 2,624 orders, or 50.5 per day. After adjusting for calendar days, **Thursday** at 61.1 per day over 53 occurrences nearly matches **Saturday** at 60.7 per day over 52 occurrences, and **February** at 60.2 per day ranks second behind **July** at 62.4 per day. True daily lulls occur in **October at 53.1/day**, **December at 54.2/day**, and **September at 55.4/day**.

As a **high priority**, schedule kitchen and delivery reinforcement 30 minutes ahead of Thursday through Saturday lunch and dinner rushes, trim overlapping Sunday and mid-afternoon hours, and batch-prep high-velocity Large dough bases before Friday dinner. As a **medium priority**, scale perishable purchasing ahead of May through August run-rate peaks and test Large pizza plus side and drink bundles during September, October, and December lulls without discounting core menu prices. Validate progress through prep time, on-time fulfillment, stockouts, labor hours per order, monthly forecast error, food spoilage, and promo redemption lift against shift logs and multi-year sales records.

### 3. Product and SKU Outliers — Which pizzas lead or lag, and why?
**The Thai Chicken Pizza** leads revenue at $43,434.25 across 2,371 units, driven heavily by Large-size demand of 1,410 units, roughly 59.5% of its volume. **The Classic Deluxe Pizza** leads unit volume with 2,453 units and orders with 2,329 orders, totaling $38,180.50. **The Brie Carre Pizza** finishes last in revenue at $11,588.50, quantity at 490 units, and orders at 480 orders, compounded by being the only recipe restricted to **Size Small at $23.65**, higher than the Large price of both leading pizzas.

Before making any delisting decision, audit ingredient costs, oven bake times, and order-level basket co-occurrence for The Brie Carre Pizza. If unit margins and peak oven capacity allow, run a 60-day pilot testing Medium and Large formats with tiered pricing to evaluate demand expansion. Track incremental product revenue, size mix split, SKU gross margin, and potential cannibalization across specialty pizzas using supplier COGS and an A/B menu test.

### 4. Category and Size Mix — How do categories and formats contribute?
Category revenue distributes evenly across Classic at 26.91%, Supreme at 25.46%, Chicken at 23.96%, and Veggie at 23.68%, with Chicken out-earning Veggie despite selling fewer units: 11,050 versus 11,649. By size, **Large at 45.89%** and **Medium at 30.49%** generate **76.38%** of revenue, while XL and XXL account for just **1.84%** combined. Rather than assuming customers already buy them together, test cross-category meal bundles pairing high-volume Veggie pizzas with higher-revenue Chicken pizzas and measure their impact on basket value and attachment rate, while maintaining multi-size availability across core recipes.

---

## Deep-Dive Tables

### Daypart Concentration

| Window | Hours | Orders | Share | Operational Role |
| :--- | :---: | :---: | :---: | :--- |
| Lunch Rush | 12:00 – 13:59 | 4,975 | 23.3% | Midday surge peaking at 12:00 PM with 2,520 orders |
| Dinner Rush | 17:00 – 19:59 | 6,744 | 31.6% | Peak daily load at 6:00 PM with 2,399 orders |
| **Combined Peak** | **5 Hours Daily** | **11,719** | **54.9%** | Focus window for kitchen and delivery capacity |
| Off-Peak | All Other Hours | 9,631 | 45.1% | Prep, restocking, and lean shift coverage |

### Weekly Orders vs. Normalized Daily Pace

| Day | Occurrences in 2015 | Total Orders | Orders / Day |
| :--- | :---: | :---: | :---: |
| Monday | 52 | 2,794 | 53.7 |
| Tuesday | 52 | 2,973 | 57.2 |
| Wednesday | 52 | 3,024 | 58.2 |
| Thursday | 53 | 3,239 | 61.1 |
| Friday | 52 | **3,538** | **68.0** |
| Saturday | 52 | 3,158 | 60.7 |
| Sunday | 52 | **2,624** | **50.5** |

### Monthly Orders vs. Normalized Daily Pace

| Month | Days | Orders | Orders / Day | Month | Days | Orders | Orders / Day |
| :--- | :---: | :---: | :---: | :--- | :---: | :---: | :---: |
| January | 31 | 1,845 | 59.5 | July | 31 | **1,935** | **62.4** |
| February | 28 | 1,685 | **60.2** | August | 31 | 1,841 | 59.4 |
| March | 31 | 1,840 | 59.4 | September | 30 | 1,661 | 55.4 |
| April | 30 | 1,799 | 60.0 | October | 31 | **1,646** | **53.1** |
| May | 31 | 1,853 | 59.8 | November | 30 | 1,792 | 59.7 |
| June | 30 | 1,773 | 59.1 | December | 31 | 1,680 | 54.2 |

Monthly average is 1,779 orders; raw spread between July and October is 14.9%.

### SKU-Level Comparison

| Pizza Name | Small | Medium | Large | Total Units | Total Revenue | Total Orders |
| :--- | :---: | :---: | :---: | :---: | :---: | :---: |
| The Classic Deluxe Pizza | $12.00 · 799 | $16.00 · 1,181 | $20.50 · 473 | **2,453** · #1 | $38,180.50 · #4 | **2,329** · #1 |
| The Thai Chicken Pizza | $12.75 · 480 | $16.75 · 481 | $20.75 · **1,410** | 2,371 · #5 | **$43,434.25** · #1 | 2,225 · #5 |
| The Brie Carre Pizza | **$23.65** · 490 | Not Offered | Not Offered | **490** · Last | **$11,588.50** · Last | **480** · Last |

Comparing Small-size volume directly against multi-size items requires caution because peer recipes split demand across three sizes, whereas all Brie Carre demand funnels into Size Small.

### Revenue and Share by Category and Size

| Category | Revenue | Share | Units Sold | | Size | Revenue | Share |
| :--- | :---: | :---: | :---: | :---: | :--- | :---: | :---: |
| Classic | $220,053.10 | 26.91% | 14,888 | | Large | $375,318.70 | 45.89% |
| Supreme | $208,197.00 | 25.46% | 11,987 | | Medium | $249,382.25 | 30.49% |
| Chicken | $195,919.50 | 23.96% | 11,050 | | Small | $178,076.50 | 21.77% |
| Veggie | $193,690.45 | 23.68% | 11,649 | | X-Large | $14,076.00 | 1.72% |
| | | | | | XX-Large | $1,006.60 | 0.12% |

---

## Tools and Technical Workflow

The analysis follows a four-stage workflow where each tool handles a distinct analytical step.

**Microsoft SQL Server / T-SQL in SSMS:** Imported the POS data into `[dbo].[pizza_sales]`, ran a 12-column `NULL` audit returning 0 nulls across all columns, and executed `GROUP BY order_id HAVING COUNT(*) > 1` to confirm line-item granularity before aggregating orders. Core queries use `SUM`, `COUNT(DISTINCT order_id)`, `CAST`, `DATENAME`, `DATEPART`, `TOP 5`, and scalar subqueries for percentage shares to extract headline KPIs, weekday/hourly/monthly order trends, category and size revenue shares, Top 5 and Bottom 5 rankings across revenue, quantity, and orders, and the SKU-level breakdown for Classic Deluxe, Thai Chicken, and Brie Carre. Because these scripts rely on T-SQL syntax, they are specific to SQL Server.

**Power Query:** Standardized date, time, text, and numeric data types, cleaned display labels, and removed columns not required by the business questions to keep the reporting model lean.

**DAX:** Added derived calendar and daypart attributes for weekday, month, and hour slicing. Authored explicit measures for core KPIs and category/size percentage shares, then reconciled headline KPI measures and core breakdowns in Power BI against corresponding SQL Server outputs to verify numerical consistency.

**Power BI:** Built a two-page interactive dashboard featuring top-level KPI cards, weekly bar and monthly area trends, Top 5 and Bottom 5 horizontal bar rankings, and category/size visuals with dynamic cross-filtering and distinct adjacent color palettes for quick scanning.

---

## KPI Data Dictionary

| Metric | Formula / Calculation Logic | Description |
| :--- | :--- | :--- |
| **Total Revenue** | `SUM(total_price)` | Total gross revenue across all recorded POS line items |
| **Total Orders** | `COUNT(DISTINCT order_id)` | Distinct orders placed in 2015, preventing line-item double-counting |
| **Total Pizzas Sold** | `SUM(quantity)` | Total units sold across all line items |
| **Average Order Value** | `Total Revenue / Total Orders` | Average ticket value per distinct order |
| **Avg Pizzas per Order** | `Total Pizzas Sold / Total Orders` | Average basket size per distinct order |
| **Derived Avg Unit Price** | `Total Revenue / Total Pizzas Sold` | Realized average selling price per pizza sold |
| **Daily Order Pace** | `Period Orders / Exact Calendar Days` | Calendar-normalized order rate accounting for 28-day Feb and 53 Thursdays in 2015 |
| **Sales Share (%)** | `Segment Revenue / Total Revenue * 100` | Revenue contribution of each category or size tier |

---

## Scope, Limitations, and Future Improvements

**Limitations:** Because the dataset only records top-line POS revenue without ingredient COGS, labor expenses, or oven capacity logs showing peak-hour baking limits, revenue figures do not reflect net profit and internal cost accounting must be checked before adjusting prices or expanding The Brie Carre Pizza. revenue figures do not reflect net profit and internal cost accounting must be checked before adjusting prices or expanding The Brie Carre Pizza. In addition, the absence of `customer_id`, promo flags, order channels, and multi-store IDs prevents evaluating repeat rate, churn, CLV, or separating group orders from individual multi-item purchases. Finally, the data covers calendar year 2015 only and excludes external factors such as weather, local events, and competitor pricing; multi-year logs are needed to confirm whether September, October, and December dips recur annually.

**Future Improvements:** Subsequent iterations can append additional years of POS logs to test recurring autumn and year-end lulls, run SQL self-joins at the `order_id` level for market basket analysis before locking in bundle designs, and join supplier recipe cost records to shift reporting from gross revenue to contribution margin by SKU.

---

## Project Files and Attribution

All deliverables—the **T-SQL query document**, **Power BI `.pbix` dashboard**, and **English business analysis report**—are stored directly in this repository directory for review.

**Dataset Source:** Public Retail Pizza Sales Dataset, 2015 — [pizza_sales.csv](https://github.com/truongphuoctran/pizza-sales-analysis/blob/main/pizza_sales.csv)
**Author:** **Truong Phuoc Tran** — Data Analyst · SQL Server · Power Query · DAX · Power BI
