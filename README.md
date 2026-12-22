# Sales Performance Dashboard

![Cover](cover.jpg)

**829,262 toy sales across 50 stores. The product that sells the most is not the one that earns the most, and one alarming chart turned out to be a false alarm.**

[See the full project on my portfolio](https://ahmedfakher-analytics.vercel.app/#/projects/sales-performance-dashboard)

| Total revenue | Total profit | Profit margin | Units sold |
| --- | --- | --- | --- |
| **$14.44M** | **$4.01M** | **27.8%** | **1.09M** |

## Overview

A one-page Power BI report for a chain of 50 toy stores. It brings four separate Excel tables together (sales, products, stores and dates) and shows where revenue comes from, which products really make money, and how sales move through the year.

**The problem:** The sales sat in four separate tables, so simple questions took work: which stores carry the business, which products earn the most profit, and is the chain growing?

**The goal:** Join everything into one model, then show revenue and profit side by side, so decisions follow what a product earns and not only what it sells.

## Dashboard

![Power BI sales dashboard with KPI cards, revenue by category bar chart, location sales donut, top 5 products and monthly revenue line](Dashboard.png)
*The dashboard. In the monthly chart, January to September add up two years and October to December hold 2022 only, which explains the drop.*

## What the data says

* **The best seller is not the best earner.** Lego Bricks lead on revenue at $2.39M but keep only 12.5% of it. Colorbuds sell $1.56M and earn $835K in profit, a 53% margin and almost three times the profit of Lego Bricks.
* **Electronics earn far above their size.** They bring in 16% of revenue and 25% of profit, with the highest margin of any category at 45%. Toys lead revenue at $5.09M with the lowest margin, 21%.
* **Downtown is big because it has the most stores.** Downtown brings in 57% of revenue ($8.22M), but it also has 29 of the 50 stores. Per store, airport locations earn the most: about $430K each against $283K downtown.
* **The October drop is not real.** The monthly chart falls sharply in October because the data ends in September 2023, so the last three months hold one year and not two. Compared fairly, the first nine months of 2023 grew 30.9% over 2022.

## Recommendations

* Give Colorbuds and other high-margin electronics more shelf space and promotion.
* Review the cost and price of Lego Bricks. A small change in margin on the top seller would be worth a lot.
* Study what makes the three airport stores work before opening more downtown.
* Always compare full periods with full periods before acting on a trend.

## The data and how it was prepared

829,262 transactions from January 2022 to September 2023, with 35 products in 5 categories and 50 stores in 4 types of location.

* Loaded and shaped the four Excel tables in Power Query.
* Related sales to products, stores and dates in a single model.
* Added revenue, cost and profit for every sale, then built DAX measures for total revenue, total profit, units sold and profit margin.

## Files

* `Sales Dashboard.pbix`: the Power BI report
* `dataset.xlsx`: sales, products, stores and dates

## Tools

Power BI, Power Query, DAX, Data Modeling
