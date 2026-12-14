# E-Commerce Sales Performance Dashboard

An interactive Power BI dashboard that turns raw e-commerce order records into a clear picture of sales, profit, customers and payment behavior. A manager can see how the business is doing at a glance, and an analyst can drill down to the individual orders behind every number.

![Dashboard overview](images/dashboard-overview.png)
<img width="836" height="499" alt="image" src="https://github.com/user-attachments/assets/dedde79e-b821-4861-b24d-d89d35353a3a" />
<img width="774" height="476" alt="image" src="https://github.com/user-attachments/assets/8dcb5867-058b-4fb3-9705-3dfcabc08925" />

## Contents

- [Project Overview](#project-overview)
- [Dashboard at a Glance](#dashboard-at-a-glance)
- [Dashboard Pages](#dashboard-pages)
- [Key Interactive Features](#key-interactive-features)
- [What the Data Shows](#what-the-data-shows)
- [How to Read and Explain This Dashboard](#how-to-read-and-explain-this-dashboard)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Glossary](#glossary)
- [Author](#author)

## Project Overview

Online stores collect thousands of order records, but a table of raw rows doesn't tell a leader where the money comes from or where it is slipping away. This project answers that with one report that is simple to read and still deep enough to investigate.

**Goal:** let a non-technical person understand business performance in under a minute, then explore further only when they want to.

**Questions the dashboard answers**

- How much did we sell, and how much of it was profit?
- Which states bring in the most sales?
- Which months are strong and which are weak?
- Which product categories and sub-categories sell best?
- How do customers prefer to pay?
- Do payment habits differ by product?

**About the data:** the report is built on a sample e-commerce transaction dataset (order ID, order date, customer, city, state, category, sub-category, quantity, amount, payment mode, plus profit figures). It is a practice dataset, not live company data. Values appear in the dataset's own currency units, and **K = thousand**.

## Dashboard at a Glance

The five KPI cards at the top of the main page summarize the whole business:

| KPI | Value | What it means |
|---|---|---|
| Total Sales | 438K | Total value of all orders |
| Total Profit | 113K | Sales minus costs (about 26% of sales) |
| Total Quantity | 5,615 | Number of items sold |
| Total Orders | 500 | Number of separate purchases |
| Total Customers | 336 | Unique customers who ordered |

## Dashboard Pages

The report has four pages, moving from the big picture to the raw records.

| Page | Purpose | What's on it |
|---|---|---|
| **Dashboard** | High-level summary | KPI cards, sales by state, profit and sales by month, sales by payment mode, sales by category, sales by sub-category, quantity by month |
| **Long Dashboard** | Detailed view | Extended charts, including sales by sub-category split by payment mode, sales by category, top 5 states, quantity by month and profit vs. sales by month |
| **Decomposition Tree** | Drill-down | Starts at total sales and breaks it down by category, then by sub-category |
| **Raw Data** | Verification | The underlying order-level table, with totals, so any number on the dashboard can be checked |

![Long dashboard](images/long-dashboard.png)
<img width="505" height="510" alt="image" src="https://github.com/user-attachments/assets/cb7be49c-6843-4a81-89dd-23cde119775b" />

![Decomposition tree](images/decomposition-tree.png)
<img width="476" height="481" alt="image" src="https://github.com/user-attachments/assets/c9594fe1-6a59-49b4-86ed-24b7043c2221" />

![Raw data page](images/raw-data.png)
<img width="886" height="496" alt="image" src="https://github.com/user-attachments/assets/539e5d3c-476b-4e58-82f9-a976faf98312" />

## Key Interactive Features

### Slicers (filters)

Slicers are the dropdown boxes at the top of the report. Pick a value and **every chart and KPI card updates together**.

| Slicer | Filters by | Example use |
|---|---|---|
| State | Region of the order | See how a single state performs |
| City | City of the order | Compare cities inside one state |
| Category | Electronics, Clothing, Furniture | Look at one product family |
| Sub-Category | Printers, Saree, Bookcases, Phones and more | Check a single product type |
| PaymentMode | COD, Credit Card, Debit Card, EMI, UPI | See how one payment method behaves |

Slicers can be combined. For example, choose a state and a category to see only that category's sales in that state.

### Other interactive features

- **Dual-view layout:** a clean summary page for quick decisions and a longer detailed page for deeper questions.
- **Summary-to-raw-data navigation:** the Raw Data page includes a **Summary** button that jumps back to the summary page (in Power BI Desktop, hold `Ctrl` and click it). This lets you move between the headline numbers and the order records behind them.
- **Decomposition tree:** click through total sales to category to sub-category to see what is driving a number.
- **Hover details:** hover over any bar, slice or point to see its exact value.

## What the Data Shows

These findings come from the sample dataset and show the kinds of insight the dashboard surfaces.

1. **Sales are concentrated in two states.** Maharashtra (102K) and Madhya Pradesh (87K) together make up roughly 43% of sales. Uttar Pradesh (38K), Delhi (23K) and Rajasthan (22K) are much smaller.
2. **Sales are seasonal.** Monthly sales peak in January (62K) and March (61K), fall to their lowest point in July (13K), and recover in November (48K). Quantity sold follows the same shape.
3. **Categories are well balanced.** Electronics (166K, 38%), Clothing (144K, 33%) and Furniture (127K, 29%) are close, so the business doesn't depend on one category. Printers and Saree lead the sub-categories at 59K each, followed by Bookcases at 57K.
4. **Cash on delivery is the most common payment mode.** COD brings in 155K (about 35% of sales), followed by Credit Card (87K), EMI (78K), UPI (69K) and Debit Card.
5. **Payment habits differ by product.** Saree is paid for with COD far more than any other method (27K of its 59K), while Phones lean toward credit card.
6. **Furniture sales are led by one item.** In the decomposition tree, Bookcases account for 56,861 of the 127,181 in Furniture sales, about 45%.
7. **The numbers reconcile.** Total sales of 437,771 appears on the summary card, in the decomposition tree and in the Raw Data table, and the three category totals add up to the same figure.

## How to Read and Explain This Dashboard

**In 60 seconds:** start at the KPI cards for the overall picture, then look at *where* (sales by state), *when* (profit and sales by month), *what* (category and sub-category) and *how* (payment mode). If a number looks surprising, use the slicers or the decomposition tree to dig in, and check the Raw Data page to confirm it.

**Try it yourself**

| Question | Where to look | What to do |
|---|---|---|
| Which state sells the most? | Total Sales by State | Read the tallest bar, then pick that state in the State slicer to see its categories |
| Which is the slowest month? | Profit & Sales by Month | Find the shortest pair of bars, then check Quantity by Month to see if volume dropped too |
| Do high-sales months also earn the most profit? | Profit & Sales by Month | Compare the profit bar to the sales bar for each month |
| Who pays by cash on delivery? | Total Sales by PaymentMode | Select COD in the PaymentMode slicer and watch how categories and states change |
| What is driving Furniture sales? | Decomposition Tree | Expand Furniture to see its sub-categories |
| Can I trust this number? | Raw Data page | Compare the total at the bottom of the table with the KPI card |

## Tech Stack

| Area | Tool |
|---|---|
| Business intelligence | Microsoft Power BI Desktop |
| Data modeling and calculations | DAX: custom measures, calculated columns and table relationships |
| Visuals | KPI cards, slicers, bar, column, pie, donut and area charts, decomposition tree, table |
| Data source | E-commerce transaction and sales dataset |
| Version control | Git and GitHub |

## Getting Started

1. Install [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free, Windows).
2. Download or clone this repository:
   ```bash
   git clone https://github.com/radhapawarofficial/E-commerce-Sales-Analytics.git
   ```
3. Open the `.pbix` report file in Power BI Desktop.
4. Start on the **Dashboard** page, use the slicers to filter, and use the page tabs at the bottom to move between views.


## Glossary

- **KPI (Key Performance Indicator):** a headline number that shows how the business is doing.
- **Slicer:** a filter control that updates every visual on the page.
- **Cross-filtering:** when selecting something in one chart automatically filters the others.
- **DAX:** the formula language Power BI uses to calculate measures such as total sales.
- **Decomposition tree:** a visual that breaks a total into its parts step by step.
- **COD:** cash on delivery, where the customer pays when the order arrives.

## Author

**Radha Pawar**
[GitHub](https://github.com/radhapawarofficial) · [LinkedIn](https://www.linkedin.com/in/radhapawar01)

