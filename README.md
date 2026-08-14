
# 🛒 Amazon Brazil E-Commerce Analytics — 20-Query SQL Deep Dive

![SQL](https://img.shields.io/badge/SQL-MySQL-4479A1?style=flat-square&logo=mysql&logoColor=white)
![Queries](https://img.shields.io/badge/Queries-20-orange?style=flat-square)
![Status](https://img.shields.io/badge/Status-Complete-brightgreen?style=flat-square)
![Difficulty](https://img.shields.io/badge/Difficulty-5%20Easy%20%7C%209%20Medium%20%7C%206%20Hard-blue?style=flat-square)

<p align="center">
  <img src="Cover.png" alt="Amazon E-Commerce Analytics — 20-Query SQL Deep Dive" width="100%">
</p>

A 20-query SQL analytics project exploring Amazon Brazil's e-commerce operations — payments, sellers, products, fulfillment, and reviews — using a relational snapshot of ~100K orders. Every query is framed as a real business question, answered with MySQL, and closed out with a business insight.

---

## 📌 Project Overview

Amazon Brazil is scaling rapidly across Latin America's e-commerce market, but the operations and strategy teams lack a clear picture of how the platform is actually performing — which customers drive revenue, which sellers deliver, and where fulfillment is breaking down.

This project steps into the role of a Data Analyst with access to Amazon Brazil's internal order database (customers, orders, products, sellers, payments, and reviews) and answers 20 business questions of increasing complexity — from foundational metrics to window-function-driven analysis.

**What this project covers:**
- 🟢 **Foundational metrics** — payment mix, order volume by geography, order/state health
- 🟠 **Category performance** — satisfaction by category, top revenue categories, freight economics, dormant sellers/products
- 🔴 **Window-function analysis** — seller rankings, cumulative revenue, median delivery time, month-over-month growth, revenue concentration

---

## 🧠 Business Insights Summary

| # | Insight |
|---|---------|
| 1 | Revenue is credit-card and Southeast-driven — credit card dominates payment volume and value, and São Paulo alone out-fulfills every other state combined on the seller side. |
| 2 | Fulfillment health is strong, retention is the gap — ~97% of orders deliver successfully, but most customers order only once. |
| 3 | Freight cost is a margin lever in bulky categories — home comfort, flowers, and furniture carry freight costs of 35–54% of item price. |
| 4 | Revenue concentration is moderate, not fragile — the top 10% of customers drive ~38.5% of revenue. |
| 5 | A clear tier of top sellers already exists — a defined group fulfills well above the platform average. |
| 6 | November is the platform's seasonal peak — order volume spikes sharply around Black Friday season. |

## ✅ Key Recommendations

1. **Prioritize credit-card partner terms** — the single biggest lever in payment renegotiations.
2. **Anchor fulfillment investment in the Southeast** — São Paulo, Minas Gerais, and Paraná carry the bulk of seller-side volume.
3. **Launch a national repeat-purchase program** — retention, not acquisition, is the biggest untapped growth lever.
4. **Repackage or renegotiate freight for bulky categories** — protect margin where freight-to-price ratio is highest.
5. **Stand up a VIP support track for top spenders** — the top 10% of customers already drive ~38.5% of revenue.
6. **Automate review-reminder nudges post-delivery** — lift review volume and product trust at low cost.

---

## 🗂️ The 20 Questions

| # | Difficulty | Question |
|---|------------|----------|
| 1 | 🟢 Easy | Which payment method do customers use the most, and what is the average order value for each payment type? |
| 2 | 🟢 Easy | Find the total number of orders fulfilled by each seller state. |
| 3 | 🟢 Easy | Find the total number of orders placed by each customer, broken down by state. |
| 4 | 🟢 Easy | Find the month with the highest number of orders placed across the entire platform. |
| 5 | 🟢 Easy | Find the distribution of orders by order status. |
| 6 | 🟠 Medium | Find the average review score for each product category. |
| 7 | 🟠 Medium | Find which Brazilian states have the highest average customer review score for orders delivered there. |
| 8 | 🟠 Medium | Find the top 5 product categories by total revenue. |
| 9 | 🟠 Medium | Find the customer who has spent the most money across all their orders. |
| 10 | 🟠 Medium | For each product category, find freight cost as a percentage of item price. |
| 11 | 🟠 Medium | Find the number of late deliveries (delivered after the estimated delivery date) by customer state. |
| 12 | 🟠 Medium | Identify sellers who registered on the platform but have never fulfilled a single order. |
| 13 | 🟠 Medium | Find all products that have never been ordered. |
| 14 | 🟠 Medium | Identify customers who have placed orders but never left a review. |
| 15 | 🔴 Hard | Find sellers who have fulfilled more orders than the average seller on the platform. |
| 16 | 🔴 Hard | For each product category, calculate the cumulative revenue generated as orders came in over time. |
| 17 | 🔴 Hard | Find the median delivery time (in days) between order placement and actual delivery. |
| 18 | 🔴 Hard | Within each seller state, rank sellers by their total revenue. |
| 19 | 🔴 Hard | Calculate month-over-month platform revenue growth rate. |
| 20 | 🔴 Hard | What percentage of total platform revenue comes from the top 10% of customers by spend? |

---

## 🧰 Tech Stack

```
Amazon-SQL-Analytics/
├── SQL
│   └── MySQL — joins, subqueries, CTEs, window functions
├── Presentation
│   └── PPTX — query, output, business context & insight per question
└── Documentation
    └── README.md
```

- **Database:** MySQL
- **Core techniques:** JOINs & LEFT JOINs, anti-joins, GROUP BY / HAVING, CTEs, window functions (`ROW_NUMBER`, `RANK`, `NTILE`, `LAG`, running `SUM() OVER`), `DATEDIFF`, `DATE_FORMAT`

---

## 📊 Dataset

A relational snapshot of Amazon Brazil's order system covering customers, orders, order items, payments, reviews, products, sellers, and product category translations — roughly 100K orders.

| Table | Description |
|-------|-------------|
| `customers` | Customer identity and location |
| `orders` | Order lifecycle timestamps and status |
| `order_items` | Line-item level product, seller, price, and freight data |
| `order_payments` | Payment type and value per order |
| `order_reviews` | Post-delivery review scores |
| `products` | Product-level category and attributes |
| `sellers` | Seller identity and location |
| `product_category_name_translation` | English category name mapping |

---


## 👤 Author

**Yatharth Aphale**
Business Analyst & Data Analyst | 
[GitHub](https://github.com/Yatharth-2206) · [LinkedIn](https://www.linkedin.com/in/yatharth-aphale-338b203b8)
