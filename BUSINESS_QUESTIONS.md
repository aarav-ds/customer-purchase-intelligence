# Business questions

1. How many customer records are in the dataset?
2. What is total recorded purchase amount?
3. What is average purchase amount?
4. Which product categories generate the most revenue?
5. Which five products are purchased most frequently?
6. How many customers are subscribed versus not subscribed?
7. How much total revenue comes from each subscription group?
8. Which age groups contribute the most revenue?
9. How does average purchase amount vary by subscription status?
10. How do category and shipping selections change the dashboard results?

## MySQL queries for the updated visuals
These examples assume the cleaned table is named `customer` with fields `customer_id`, `item_purchased`, `subscription_status`, `purchase_amount`.

```sql
SELECT item_purchased, COUNT(customer_id) AS purchase_count
FROM customer
GROUP BY item_purchased
ORDER BY purchase_count DESC, item_purchased
LIMIT 5;

SELECT subscription_status,
       COUNT(*) AS customer_count,
       SUM(purchase_amount) AS total_revenue,
       ROUND(AVG(purchase_amount), 2) AS avg_purchase
FROM customer
GROUP BY subscription_status
ORDER BY total_revenue DESC;
```

**Tie note:** Multiple products can share the same count. The five shown in the Power BI screenshot are a valid displayed selection; SQL tie-breaking can select different tied items unless the sort rule is specified consistently.
