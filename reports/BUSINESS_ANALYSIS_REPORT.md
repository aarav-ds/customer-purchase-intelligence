# Business Analysis Report

## Executive summary
The customer shopping dataset contains **3,900 records** and **$233,081** in recorded purchase amount, with an average of **$59.76** per record. The Power BI dashboard summarizes revenue, purchasing preferences and customer segments.

## Findings

### 1. Category performance
**Clothing** is the highest-revenue category. The category comparison measures the sum of purchase amount, not the number of distinct products.

### 2. Frequently purchased products
The corrected dashboard uses **Count of customer_id**, not Sum of customer_id. The displayed top five are **Blouse (171), Jewelry (171), Pants (171), Shirt (169), Dress (166)**. The first three are tied. A different tie-breaking method may change which equally frequent products appear.

### 3. Subscription mix and revenue
The dashboard shows approximately **27% subscribed** and **73% non-subscribed**. Non-subscribed customers contribute more **total** recorded revenue, primarily in the context of a larger group. Do not interpret the total-revenue chart as evidence that an individual non-subscriber spends more.

### 4. Age-group contribution
The age-group revenue chart indicates Young Adult is the highest of the displayed groups. The group totals should be understood as descriptive totals, which can reflect differing group sizes.

## Recommendations
- Explore retention or subscription opportunities with customer-level and longitudinal data before investing in campaigns.
- Use category and item counts for assortment planning, while considering margins and inventory before acting.
- Investigate whether customer-group revenue differences persist after normalizing for group size.

## Limitations
- Observational sample: no causal conclusions.
- Revenue means recorded purchase amount, not profit.
- Counts assume one dataset row represents one recorded purchase/customer record.
- Product ranking has ties and can vary by tie-break sorting.
- Dashboard slicers alter the values shown.
- Project was tutorial-inspired; changes to visual presentation and interpretation are documented.
