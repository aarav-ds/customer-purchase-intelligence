# Customer Purchase Intelligence

### Spending Trends | Customer Segments | Revenue Insights

An end-to-end, **tutorial-inspired customer shopping behaviour analysis** using **Python, MySQL and Power BI**. This portfolio project explores purchasing patterns, revenue contribution, popular products and subscription behaviour, with a customized interactive dashboard.

![Customer Purchase Intelligence Power BI Dashboard](dashboard/dashboard.png)

## Business problem

A retail business needs to understand what customers buy, which categories contribute the most revenue, and how purchasing patterns differ across customer groups. This project uses descriptive analysis to help frame questions about merchandising, customer engagement and subscription strategy.

## Objectives

- Measure the number of customer records, total recorded purchase amount and average purchase amount.
- Identify the highest-revenue product categories and most frequently purchased items.
- Compare revenue across age groups and subscription statuses.
- Explore customer segments through interactive dashboard filters.
- Translate analysis into practical business recommendations.

## Tools and workflow

| Tool | Purpose |
|---|---|
| Python / pandas / Jupyter Notebook | Data inspection, cleaning and feature preparation |
| MySQL | SQL-based exploratory and business analysis |
| Power BI / DAX | KPIs, interactive visualizations and dashboard |
| GitHub | Project documentation and portfolio presentation |

**Workflow:** Raw dataset → Python cleaning → Cleaned dataset → MySQL analysis → Power BI dashboard → Business findings.

## Dataset overview

- **3,900** customer records
- **$233,081** total recorded purchase amount
- **$59.76** average purchase amount
- Customer attributes include age, gender, category, product, subscription status, shipping type and purchase amount.

The data is a sample for descriptive analysis; recorded purchase amount is not the same as profit. The dataset should only be redistributed where its source permissions allow it.

## Dashboard highlights

### Key performance indicators

| KPI | Result |
|---|---:|
| Number of customers | 3,900 |
| Total revenue (recorded purchase amount) | $233,081 |
| Average purchase amount | $59.76 |

### Key findings

1. **Clothing leads category revenue**, contributing **$104,264** of the recorded purchase amount.
2. **Top five products by purchase count** in the final dashboard: Blouse (**171**), Jewelry (**171**), Pants (**171**), Shirt (**169**) and Dress (**166**). These are **counts of customer records**, not sums of customer IDs. The first three products are tied.
3. **Subscription mix:** 1,053 subscribed customers (approximately **27%**) and 2,847 non-subscribed customers (approximately **73%**).
4. **Revenue by subscription status:** Non-subscribers contribute **$170,436** and subscribers contribute **$62,645**. The non-subscribed group is also much larger, so total revenue should not be confused with average spending per customer.
5. **Age-group comparison:** The dashboard compares recorded purchase amount across age groups and shows Young Adult as the highest displayed group.

The dashboard includes slicers for **Subscription Status, Gender, Category and Shipping Type**. KPI and chart values may change when filters are applied.

## Business recommendations

- Review popular products and high-revenue categories when considering assortment and inventory priorities, alongside margin and stock data.
- Investigate subscription engagement further, comparing both group size and per-customer spending before proposing retention campaigns.
- Explore age-group preferences in greater detail, rather than relying on total revenue alone.
- Use additional time-series and customer-level data before making claims about loyalty, growth or causation.

## Repository structure

```text
customer-purchase-intelligence/
├── README.md
├── BUSINESS_PROBLEM.md
├── BUSINESS_QUESTIONS.md
├── PUBLISHING_CHECKLIST.md
├── data/
│   ├── customer_shopping_behavior_raw.csv
│   └── polished_customer_data.csv
├── notebooks/
│   └── customer_behaviour_analysis.ipynb
├── sql/
│   └── customer_shopping_analysis_queries.sql
├── dashboard/
│   ├── dashboard.pbix
│   └── dashboard.png
└── reports/
    └── BUSINESS_ANALYSIS_REPORT.md
```

*If your actual Power BI file or report uses a different name or location, adjust the corresponding path above. Dataset files should be included only if redistribution is permitted.*

## Explore the project

- [Python data cleaning notebook](notebooks/customer_behaviour_analysis.ipynb)
- [MySQL analysis queries](sql/customer_shopping_analysis_queries.sql)
- [Power BI dashboard file](dashboard/dashboard.pbix)
- [Dashboard screenshot](dashboard/dashboard.png)
- [Business problem](BUSINESS_PROBLEM.md)
- [Business questions](BUSINESS_QUESTIONS.md)
- [Business analysis report](reports/BUSINESS_ANALYSIS_REPORT.md)

## Limitations

- This is descriptive analysis of a sample dataset, not a causal study.
- Revenue refers to the sum of recorded purchase amounts, not net profit.
- The Top 5 product ranking includes tied purchase counts; a different tie-breaking rule may change which equally ranked items appear.
- Customer counts assume the dataset's customer IDs identify individual records as intended.
- Insights should be validated against additional business data before operational decisions.

## Attribution

This project was **inspired by a customer shopping behaviour analysis tutorial by Amlan Mohanty**. The original tutorial provided the learning foundation. I worked through the Python, SQL and Power BI workflow and customized the dashboard's design, chart choices, business questions and documentation for my portfolio. This is a **tutorial-inspired project**, not a claim that the original concept or dataset was created independently.

## Author

**Aarav Shyam Rai**  
Aspiring Data Analyst | Python · MySQL · Power BI
