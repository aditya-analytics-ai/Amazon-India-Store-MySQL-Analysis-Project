# 🛒 Amazon India Store — MySQL Analysis Project

A comprehensive **end-to-end MySQL project** simulating an Amazon India e-commerce database. Covers database design, data cleaning & validation, and multi-domain business analysis across sales, customers, products, returns, sellers, and payments.

---

## 📁 Project Structure

```
amazon-india-store/
├── amazon_india_store_dataset.sql   # Full database schema + seed data
├── Cleaning.sql                     # Data quality & validation queries
└── Analysis.sql                     # Business intelligence queries
```

---

## 🗄️ Database Schema

The database consists of **7 core tables**:

| Table          | Description                                      |
|----------------|--------------------------------------------------|
| `customers`    | Customer profiles, location, Prime membership    |
| `products`     | Listings, pricing, GST, ratings, stock           |
| `sellers`      | Seller details, health metrics, fulfillment type |
| `orders`       | Order transactions, shipping, totals             |
| `returns`      | Return requests, refund amounts, reasons         |
| `transactions` | Payment records, UPI/card/COD details            |
| `reviews`      | Customer reviews, ratings, verified status       |

---

## 🧹 Data Cleaning (`Cleaning.sql`)

Systematic validation across **7 categories**:

### 1. Duplicate & Integrity Checks
- Duplicate `order_id`, `email/mobile`, and product `ASIN` detection

### 2. NULL & Missing Value Checks
- Delivered orders missing `delivery_date`
- Credit/Debit card transactions without `bank_name`
- UPI transactions without `upi_id`
- Orders with discounts but no `promo_applied`

### 3. Business Logic Inconsistencies
- Order total mismatch: `subtotal + shipping + GST − discount ≠ order_total`
- Prime members charged shipping fees
- GST amount vs. expected `subtotal × gst_percent`
- Temporal violations: reviews, returns, or transactions dated before the order
- Returns exceeding product's `return_window_days`
- `ship_date` or `delivery_date` earlier than `order_date`

### 4. Price & Financial Anomalies
- `selling_price > mrp_inr`
- `cost_price > selling_price` (negative margin products)
- `discount_pct = 0` but `selling_price < mrp_inr`
- `discount_inr > subtotal_inr`
- `refund_amount_inr > order_total_inr`
- Transaction amount ≠ linked order total
- Orders marked "Returned" with no return record
- Refunded transactions without a `linked_return_id`
- Verified purchases on cancelled orders
- Sellers with `Critical` health but rating > 4.5

### 5. Outlier & Range Validation
- Customers with `lifetime_spend_inr < ₹100`
- Customers with `total_orders = 0` but spend > 0
- Sellers with combined `return_rate + defect_rate > 15%` but marked "Healthy"
- Orders with `quantity > 10`
- Products with `weight_kg = 0` or unrealistically high
- Reviews where `helpful_votes > total_votes`
- Sellers with `total_listings = 0` but `total_sales > 0`

### 6. Formatting & Standardisation
- Gender values outside `M` / `F`
- Mobile numbers not matching `+91XXXXXXXXXX` format
- Pincodes not exactly 6 digits
- Emails missing `@`
- `account_created` date later than the customer's first `order_date`
- Seller `joined_date` after product `launch_date`

---

## 📊 Business Analysis (`Analysis.sql`)

### 1. 💰 Sales & Revenue
- **KPIs**: Total revenue, total orders, average order value
- Monthly revenue trend
- Revenue breakdown by product category
- Top 10 best-selling products by revenue and quantity

### 2. 👥 Customer Behaviour
- Prime vs. Non-Prime spending comparison
- Top 10 customers by lifetime spend
- City-wise order distribution
- Repeat buyers vs. one-time buyers segmentation

### 3. 📦 Product Performance
- Average rating by category
- Profit margin per product (`selling_price − cost_price`)
- Low-rated but high-order products (quality risk signals)

### 4. 🔄 Returns & Refunds
- Return rate by category
- Top return reasons
- Monthly refund amount trend
- Customers with the most returns

### 5. 🏪 Seller Performance
- Top 10 sellers by revenue and quantity sold
- Seller health score vs. return rate
- Sellers with zero active listings

### 6. 💳 Payment & Orders
- Payment method distribution by revenue (UPI, COD, Credit/Debit Card, etc.)
- Order status breakdown (Delivered, Cancelled, Pending, Returned)
- Average delivery time by shipping type
- COD revenue by city

---

## ⚙️ Setup & Usage

### Prerequisites
- MySQL 8.0+
- MySQL Workbench or any MySQL-compatible client

### Getting Started

```sql
-- 1. Create and select the database
CREATE DATABASE amazon_india_store;
USE amazon_india_store;

-- 2. Load the schema and data
SOURCE amazon_india_store_dataset.sql;

-- 3. Run data cleaning checks
SOURCE Cleaning.sql;

-- 4. Run business analysis queries
SOURCE Analysis.sql;
```

---

## 🔍 Key SQL Concepts Used

| Concept                  | Usage                                                  |
|--------------------------|--------------------------------------------------------|
| `JOIN` (INNER, LEFT)     | Multi-table analysis across all 7 tables               |
| `GROUP BY` + `HAVING`    | Aggregations with filters                              |
| `DATE_FORMAT`, `DATEDIFF`| Date-based trend analysis and delivery time calculation|
| `CASE WHEN`              | Buyer segmentation (repeat vs. one-time)               |
| `REGEXP`                 | Mobile number and email format validation              |
| `ROUND`, `CONCAT`        | Formatted output (e.g., return rate as percentage)     |
| Subqueries               | Nested logic for buyer type classification             |
| Window-ready aggregates  | Grouped metrics by seller, category, city, month       |

---

## 📌 Sample Insights

- Identify which **product categories** have the highest return rates
- Spot **sellers with poor health metrics** despite high ratings
- Find **Prime members being incorrectly charged** shipping fees
- Detect **financial data integrity issues** before reporting
- Understand **payment method preferences** across Indian cities

---

## 🛠️ Tech Stack

- **Database**: MySQL 8.0
- **Dataset**: Synthetic Amazon India e-commerce data (Indian locale)
- **Tools**: MySQL Workbench

---

## 👤 Author

**Singh**
Data Analyst | Power BI • MySQL • Python • React

---

> 💡 *This project demonstrates end-to-end SQL skills: schema design, data quality auditing, and multi-domain business intelligence — all within a realistic Indian e-commerce context.*
