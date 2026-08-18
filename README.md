-- Retail Sales & Customer Performance Analytics
-- PostgreSQL presentation/demo queries

-- 1. Overall KPIs
SELECT
    COUNT(DISTINCT order_id) AS total_orders,
    COUNT(DISTINCT customer_id) AS total_customers,
    ROUND(SUM(revenue), 2) AS total_revenue,
    ROUND(SUM(profit), 2) AS total_profit,
    ROUND(SUM(profit) / NULLIF(SUM(revenue), 0) * 100, 2) AS profit_margin_pct
FROM sales_data;

-- 2. Monthly sales trend
SELECT
    DATE_TRUNC('month', order_date)::date AS month,
    ROUND(SUM(revenue), 2) AS revenue,
    ROUND(SUM(profit), 2) AS profit,
    COUNT(DISTINCT order_id) AS orders
FROM sales_data
GROUP BY 1
ORDER BY 1;

-- 3. Product performance
SELECT
    product,
    category,
    ROUND(SUM(revenue), 2) AS revenue,
    ROUND(SUM(profit), 2) AS profit,
    SUM(quantity) AS units_sold,
    ROUND(SUM(profit) / NULLIF(SUM(revenue), 0) * 100, 2) AS profit_margin_pct
FROM sales_data
GROUP BY product, category
ORDER BY revenue DESC;

-- 4. Regional performance
SELECT
    region,
    ROUND(SUM(revenue), 2) AS revenue,
    ROUND(SUM(profit), 2) AS profit,
    COUNT(DISTINCT order_id) AS orders,
    ROUND(SUM(profit) / NULLIF(SUM(revenue), 0) * 100, 2) AS profit_margin_pct
FROM sales_data
GROUP BY region
ORDER BY revenue DESC;

-- 5. Customer ranking using a window function
WITH customer_sales AS (
    SELECT
        customer_id,
        SUM(revenue) AS revenue,
        SUM(profit) AS profit,
        COUNT(DISTINCT order_id) AS orders
    FROM sales_data
    GROUP BY customer_id
)
SELECT
    customer_id,
    ROUND(revenue, 2) AS revenue,
    ROUND(profit, 2) AS profit,
    orders,
    RANK() OVER (ORDER BY revenue DESC) AS revenue_rank
FROM customer_sales
ORDER BY revenue_rank;
