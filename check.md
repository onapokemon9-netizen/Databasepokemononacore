# Small-Business Inventory & Orders System
## Project Summary Checklist

---

## Project Overview

**Theme 5: Small-Business Inventory & Orders**
A shop management system that tracks stock, records sales, flags low inventory, and provides a sales dashboard. Built for staff use with role-based access.

---

## Required Features Checklist

| # | Feature | Status |
|---|---|---|
| 1 | Staff login (authentication) | ☐ |
| 2 | CRUD for products (name, SKU, price, quantity, category) | ☐ |
| 3 | Record a sale that reduces stock across one or more products | ☐ |
| 4 | Automatic low-stock flag below a threshold | ☐ |
| 5 | Order/sales history list | ☐ |
| 6 | Dashboard with totals: revenue, units sold, low-stock items | ☐ |

---

## Signature Logic (Viva Demo)

| Demo Step | What to Show |
|---|---|
| 1 | Record a sale → stock quantity decreases in real time |
| 2 | Stock drops below threshold → low-stock flag appears automatically |
| 3 | Dashboard aggregates totals live from the database |

---

## Database Design (5 Tables)

### Table 1: `users`
**Purpose:** Staff login and authentication

| Column | Type | Notes |
|---|---|---|
| id | INTEGER | Primary Key, Auto-increment |
| username | TEXT | Unique |
| password | TEXT | Hashed |
| role | TEXT | 'admin' or 'staff' |
| created_at | DATETIME | Default now |

---

### Table 2: `products`
**Purpose:** CRUD for all inventory items + low-stock tracking

| Column | Type | Notes |
|---|---|---|
| id | INTEGER | Primary Key |
| name | TEXT | Product name |
| sku | TEXT | Unique identifier |
| price | REAL | Unit price |
| quantity | INTEGER | Current stock level |
| category | TEXT | e.g. Electronics, Clothing |
| low_stock_threshold | INTEGER | Default 10 |
| low_stock_flag | BOOLEAN | Auto-set when qty < threshold |
| created_at | DATETIME | Timestamp |

---

### Table 3: `orders`
**Purpose:** One record per sale transaction

| Column | Type | Notes |
|---|---|---|
| id | INTEGER | Primary Key |
| order_number | TEXT | Unique e.g. ORD-001 |
| total_amount | REAL | Sum of all line items |
| created_by | INTEGER | FK → users.id |
| created_at | DATETIME | Sale timestamp |

---

### Table 4: `order_items`
**Purpose:** Line items within each order (supports multi-product sales)

| Column | Type | Notes |
|---|---|---|
| id | INTEGER | Primary Key |
| order_id | INTEGER | FK → orders.id |
| product_id | INTEGER | FK → products.id |
| quantity_sold | INTEGER | Units sold |
| unit_price | REAL | Price at time of sale |
| subtotal | REAL | qty × unit_price |

---

### Table 5: `stock_logs`
**Purpose:** Audit trail for every stock change

| Column | Type | Notes |
|---|---|---|
| id | INTEGER | Primary Key |
| product_id | INTEGER | FK → products.id |
| change_type | TEXT | 'sale', 'restock', 'adjustment' |
| quantity_change | INTEGER | Negative = reduction |
| quantity_after | INTEGER | Stock level after change |
| reference_id | INTEGER | FK → orders.id (if sale) |
| created_at | DATETIME | Timestamp |

---

### Table Relationships

```
users ──< orders ──< order_items >── products
                                         │
                                    stock_logs
```

| Relationship | Type |
|---|---|
| users → orders | One-to-Many (one staff creates many orders) |
| orders → order_items | One-to-Many (one order has many line items) |
| order_items → products | Many-to-One (each line item references a product) |
| products → stock_logs | One-to-Many (every stock movement is logged) |

---

## Frontend Pages & Table Mapping

### Page 1: Login Page
- **Tables used:** `users`
- Login form (username + password)
- Session/token stored after authentication
- Role check ('admin'/'staff') to show/hide admin-only controls

---

### Page 2: Products Page
- **Tables used:** `products`
- Display all products in a table
- Add Product form → INSERT into `products`
- Edit Product form → UPDATE `products` by id
- Delete button → DELETE from `products`
- Low-stock badge/highlight when `low_stock_flag = true`

---

### Page 3: Record a Sale Page
- **Tables used:** `products`, `orders`, `order_items`, `stock_logs`
- Product dropdown pulls from `products` (name + current qty)
- On submit:
  - INSERT new row into `orders`
  - INSERT line items into `order_items`
  - UPDATE `products.quantity` (reduce stock)
  - UPDATE `products.low_stock_flag` if qty < threshold
  - INSERT audit row into `stock_logs`

---

### Page 4: Orders / Sales History Page
- **Tables used:** `orders`, `order_items`
- List all past orders (order number, date, total, staff name)
- Expandable order detail showing each product line item

---

### Page 5: Stock Log / Audit Page
- **Tables used:** `stock_logs`, `products`
- Full audit trail of every stock movement
- Filter by product or change type
- Shows quantity before/after for each change

---

### Page 6: Dashboard Page
- **Tables used:** `orders`, `order_items`, `products`

| Dashboard Card | Source |
|---|---|
| Total Revenue | SUM(total_amount) FROM orders |
| Total Orders | COUNT(*) FROM orders |
| Total Units Sold | SUM(quantity_sold) FROM order_items |
| Low-Stock Items | COUNT(*) FROM products WHERE low_stock_flag = true |
| Category Breakdown | GROUP BY category FROM products |

---

## Full Table-to-Page Matrix

| Page | users | products | orders | order_items | stock_logs |
|---|:---:|:---:|:---:|:---:|:---:|
| Login | ✅ | | | | |
| Products | | ✅ | | | |
| Record Sale | | ✅ | ✅ | ✅ | ✅ |
| Order History | | | ✅ | ✅ | |
| Stock Log | | ✅ | | | ✅ |
| Dashboard | | ✅ | ✅ | ✅ | |

---

## Key Business Logic

### Low-Stock Auto-Flag Logic
```
After every sale:
  IF products.quantity < products.low_stock_threshold
    SET products.low_stock_flag = TRUE
  ELSE
    SET products.low_stock_flag = FALSE
```

### Sale Recording Flow
```
1. Staff selects products + quantities on Record Sale page
2. System checks stock availability
3. Creates ORDER record
4. Creates ORDER_ITEMS records (one per product)
5. Reduces PRODUCTS.quantity for each item
6. Checks and updates low_stock_flag for each product
7. Writes STOCK_LOGS entry for each product change
8. Dashboard totals update automatically
```

### Dashboard Aggregation Queries
```sql
-- Total Revenue
SELECT SUM(total_amount) FROM orders;

-- Total Units Sold
SELECT SUM(quantity_sold) FROM order_items;

-- Low-Stock Count
SELECT COUNT(*) FROM products WHERE low_stock_flag = TRUE;

-- Total Orders
SELECT COUNT(*) FROM orders;
```

---

## Notes
- All 5 database tables are required for full feature coverage
- The `stock_logs` table is critical for the viva demo (audit trail)
- Dashboard reads live from DB — no cached values
- Low-stock flag is auto-updated on every sale, not manually set
- `order_items` enables multi-product sales in a single transaction
