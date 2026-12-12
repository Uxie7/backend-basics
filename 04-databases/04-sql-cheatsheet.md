# 04 - SQL Cheat Sheet

A compact reference for the SQL you are expected to write fluently in interviews and daily backend work. Examples target PostgreSQL and SQLite unless noted.

---

## 1. Statement Categories

| Category | Statements | Purpose |
|---|---|---|
| DDL (Data Definition) | `CREATE`, `ALTER`, `DROP`, `TRUNCATE` | Define and change structure |
| DML (Data Manipulation) | `INSERT`, `UPDATE`, `DELETE` | Change data |
| DQL (Data Query) | `SELECT` | Read data |
| TCL (Transaction Control) | `BEGIN`, `COMMIT`, `ROLLBACK`, `SAVEPOINT` | Control transactions |
| DCL (Data Control) | `GRANT`, `REVOKE` | Manage permissions |

---

## 2. Common Data Types

| Purpose | PostgreSQL | MySQL | SQLite |
|---|---|---|---|
| Integer | `INTEGER`, `BIGINT`, `SERIAL` / `GENERATED ... AS IDENTITY` | `INT`, `BIGINT AUTO_INCREMENT` | `INTEGER PRIMARY KEY` |
| Exact decimal (money) | `NUMERIC(10,2)` | `DECIMAL(10,2)` | `NUMERIC` |
| Floating point | `REAL`, `DOUBLE PRECISION` | `FLOAT`, `DOUBLE` | `REAL` |
| Text | `VARCHAR(n)`, `TEXT` | `VARCHAR(n)`, `TEXT` | `TEXT` |
| Boolean | `BOOLEAN` | `BOOLEAN` (alias of `TINYINT(1)`) | `INTEGER` (0/1) |
| Date and time | `DATE`, `TIMESTAMP`, `TIMESTAMPTZ` | `DATE`, `DATETIME`, `TIMESTAMP` | `TEXT` / `INTEGER` |
| UUID | `UUID` | `CHAR(36)` / `BINARY(16)` | `TEXT` |
| JSON | `JSONB` (indexed, preferred), `JSON` | `JSON` | `TEXT` with JSON functions |

Store money as `NUMERIC`/`DECIMAL` or integer cents, never as floating point.

---

## 3. DDL: Defining Structure

```sql
CREATE TABLE products (
    id          INTEGER PRIMARY KEY,
    sku         VARCHAR(40)  NOT NULL UNIQUE,
    name        VARCHAR(120) NOT NULL,
    price       NUMERIC(10,2) NOT NULL CHECK (price >= 0),
    category_id INTEGER REFERENCES categories(id) ON DELETE SET NULL,
    is_active   BOOLEAN NOT NULL DEFAULT TRUE,
    created_at  TIMESTAMP NOT NULL DEFAULT CURRENT_TIMESTAMP
);

ALTER TABLE products ADD COLUMN stock INTEGER NOT NULL DEFAULT 0;
ALTER TABLE products RENAME COLUMN name TO title;
ALTER TABLE products DROP COLUMN stock;

DROP TABLE IF EXISTS products;
```

| Constraint | Effect |
|---|---|
| `PRIMARY KEY` | Unique, not null, identifies the row |
| `FOREIGN KEY ... REFERENCES` | Value must exist in the referenced table |
| `UNIQUE` | No duplicate values |
| `NOT NULL` | Value required |
| `CHECK (expr)` | Value must satisfy a condition |
| `DEFAULT` | Value used when none is supplied |

---

## 4. DML: Changing Data

```sql
-- Insert one or many rows
INSERT INTO users (name, email) VALUES ('Asha', 'asha@example.com');
INSERT INTO users (name, email) VALUES ('Ravi', 'ravi@example.com'), ('Meera', 'meera@example.com');

-- Insert from a query
INSERT INTO archived_orders SELECT * FROM orders WHERE created_at < '2025-01-01';

-- Update (always include WHERE)
UPDATE users SET name = 'Asha K' WHERE id = 1;

-- Delete (always include WHERE)
DELETE FROM users WHERE id = 3;

-- Return affected rows (PostgreSQL, SQLite 3.35+)
INSERT INTO users (name, email) VALUES ('Dev', 'dev@example.com') RETURNING id;
```

Upsert (insert or update on conflict):

```sql
-- PostgreSQL / SQLite
INSERT INTO users (email, name) VALUES ('asha@example.com', 'Asha')
ON CONFLICT (email) DO UPDATE SET name = EXCLUDED.name;

-- MySQL
INSERT INTO users (email, name) VALUES ('asha@example.com', 'Asha')
ON DUPLICATE KEY UPDATE name = VALUES(name);
```

Run `UPDATE` and `DELETE` first as a `SELECT` with the same `WHERE` to verify what will change.

---

## 5. SELECT Essentials

```sql
SELECT DISTINCT category_id, COUNT(*) AS items, AVG(price) AS avg_price
FROM products
WHERE is_active = TRUE AND price BETWEEN 100 AND 1000
GROUP BY category_id
HAVING COUNT(*) >= 5
ORDER BY avg_price DESC
LIMIT 10 OFFSET 0;
```

Filter operators:

| Operator | Example |
|---|---|
| Comparison | `=`, `<>` (or `!=`), `<`, `<=`, `>`, `>=` |
| Range | `price BETWEEN 100 AND 500` (inclusive) |
| Set | `category_id IN (1, 2, 3)` |
| Pattern | `name LIKE 'Pen%'` (`%` any length, `_` one character); `ILIKE` is case-insensitive in PostgreSQL |
| Null test | `deleted_at IS NULL`, `IS NOT NULL` |
| Logic | `AND`, `OR`, `NOT` (use parentheses to control precedence) |

Aggregate functions: `COUNT`, `SUM`, `AVG`, `MIN`, `MAX`. All ignore `NULL` except `COUNT(*)`.

### CASE expressions

```sql
SELECT name, price,
       CASE WHEN price < 100 THEN 'budget'
            WHEN price < 500 THEN 'standard'
            ELSE 'premium' END AS tier
FROM products;
```

### Handling NULL

```sql
SELECT COALESCE(nickname, name) AS display_name FROM users;      -- first non-null
SELECT NULLIF(stock, 0) FROM products;                           -- returns NULL if equal (avoid divide by zero)
```

### Common functions

| Area | Examples |
|---|---|
| String | `LOWER`, `UPPER`, `TRIM`, `LENGTH`, `SUBSTRING`, `CONCAT` or `\|\|` |
| Numeric | `ROUND`, `CEIL`, `FLOOR`, `ABS` |
| Date | `CURRENT_DATE`, `NOW()`, `DATE_TRUNC('month', ts)` (PostgreSQL), `strftime('%Y-%m', ts)` (SQLite) |
| Cast | `CAST(x AS INTEGER)`, `x::integer` (PostgreSQL) |

---

## 6. Subqueries and CTEs

```sql
-- Scalar subquery
SELECT name FROM products WHERE price > (SELECT AVG(price) FROM products);

-- Correlated subquery: each product vs its own category average
SELECT p.name FROM products p
WHERE p.price > (SELECT AVG(price) FROM products WHERE category_id = p.category_id);

-- EXISTS
SELECT name FROM users u WHERE EXISTS (SELECT 1 FROM orders o WHERE o.user_id = u.id);

-- CTE: name an intermediate result
WITH monthly AS (
    SELECT user_id, SUM(amount) AS total
    FROM orders
    WHERE created_at >= DATE '2026-10-01'
    GROUP BY user_id
)
SELECT u.name, m.total FROM monthly m JOIN users u ON u.id = m.user_id WHERE m.total > 1000;
```

Recursive CTE for hierarchies (org charts, category trees):

```sql
WITH RECURSIVE org AS (
    SELECT id, name, manager_id, 1 AS level
    FROM employees WHERE manager_id IS NULL
    UNION ALL
    SELECT e.id, e.name, e.manager_id, o.level + 1
    FROM employees e JOIN org o ON e.manager_id = o.id
)
SELECT * FROM org ORDER BY level, name;
```

---

## 7. Window Functions

A window function computes a value across related rows **without collapsing them** (unlike `GROUP BY`).

```sql
function() OVER (PARTITION BY group_col ORDER BY sort_col [frame])
```

| Function | Purpose |
|---|---|
| `ROW_NUMBER()` | Unique sequence within the partition |
| `RANK()` | Rank with gaps after ties |
| `DENSE_RANK()` | Rank without gaps |
| `LAG(col, n)` / `LEAD(col, n)` | Value from a previous / next row |
| `SUM() OVER`, `AVG() OVER` | Running or partition totals |
| `NTILE(n)` | Split into n buckets |

```sql
-- Rank employees by salary within each department
SELECT name, department_id, salary,
       RANK() OVER (PARTITION BY department_id ORDER BY salary DESC) AS dept_rank
FROM employees;

-- Running total of daily revenue
SELECT day, revenue, SUM(revenue) OVER (ORDER BY day) AS running_total FROM daily_revenue;

-- Day-over-day change
SELECT day, revenue, revenue - LAG(revenue) OVER (ORDER BY day) AS change FROM daily_revenue;
```

---

## 8. Set Operations

| Operation | Result |
|---|---|
| `UNION` | Rows from both queries, duplicates removed |
| `UNION ALL` | Rows from both queries, duplicates kept (faster) |
| `INTERSECT` | Rows present in both |
| `EXCEPT` (`MINUS` in Oracle) | Rows in the first but not the second |

Both queries must return the same number of columns with compatible types.

---

## 9. Views

```sql
CREATE VIEW active_customers AS
SELECT u.id, u.name, COUNT(o.id) AS orders
FROM users u JOIN orders o ON o.user_id = u.id
GROUP BY u.id, u.name;

SELECT * FROM active_customers WHERE orders > 5;
```

A view stores the query, not the data. A **materialized view** (PostgreSQL) stores results and must be refreshed (`REFRESH MATERIALIZED VIEW`).

---

## 10. Everyday Patterns

```sql
-- Top N per group (3 most expensive products per category)
SELECT * FROM (
    SELECT p.*, ROW_NUMBER() OVER (PARTITION BY category_id ORDER BY price DESC) AS rn
    FROM products p
) t WHERE rn <= 3;

-- Find and remove duplicates, keeping the lowest id
DELETE FROM users WHERE id NOT IN (SELECT MIN(id) FROM users GROUP BY email);

-- Count by status with conditional aggregation (pivot-like)
SELECT COUNT(*) AS total,
       SUM(CASE WHEN status = 'paid' THEN 1 ELSE 0 END) AS paid,
       SUM(CASE WHEN status = 'pending' THEN 1 ELSE 0 END) AS pending
FROM orders;

-- Latest order per user
SELECT DISTINCT ON (user_id) * FROM orders ORDER BY user_id, created_at DESC;     -- PostgreSQL
-- Portable alternative: ROW_NUMBER() OVER (PARTITION BY user_id ORDER BY created_at DESC) = 1

-- Keyset pagination
SELECT * FROM products WHERE id > :last_id ORDER BY id LIMIT 20;
```

---

## 11. Using SQL from Python Safely

```python
import sqlite3

conn = sqlite3.connect("shop.db")
conn.row_factory = sqlite3.Row

email = "asha@example.com"
row = conn.execute("SELECT id, name FROM users WHERE email = ?", (email,)).fetchone()

conn.executemany(
    "INSERT INTO products (sku, name, price) VALUES (?, ?, ?)",
    [("P1", "Pen", 10), ("P2", "Notebook", 60)],
)
conn.commit()
```

Placeholders differ by driver: `?` (sqlite3), `%s` (psycopg, MySQL drivers), `:name` (SQLAlchemy `text()`). Values are always passed separately from the SQL string.

---

## 12. Dialect Differences to Remember

| Feature | PostgreSQL | MySQL | SQLite |
|---|---|---|---|
| Auto ID | `GENERATED ... AS IDENTITY` / `SERIAL` | `AUTO_INCREMENT` | `INTEGER PRIMARY KEY` |
| Upsert | `ON CONFLICT` | `ON DUPLICATE KEY UPDATE` | `ON CONFLICT` |
| `FULL OUTER JOIN` | Yes | No (emulate) | Yes (3.39+) |
| `RETURNING` | Yes | No (MariaDB has it) | Yes (3.35+) |
| String concat | `\|\|` or `CONCAT` | `CONCAT` | `\|\|` |
| Limit rows | `LIMIT n OFFSET m` | `LIMIT m, n` or `LIMIT n OFFSET m` | `LIMIT n OFFSET m` |
| Case-insensitive match | `ILIKE` | `LIKE` (collation dependent) | `LIKE` (ASCII case-insensitive) |

---

## Summary

| Question | Short answer |
|---|---|
| Order of clauses in `SELECT`? | `SELECT`, `FROM`, `WHERE`, `GROUP BY`, `HAVING`, `ORDER BY`, `LIMIT` |
| `UPDATE` safety rule? | Always include `WHERE`; test it as a `SELECT` first |
| Window function vs `GROUP BY`? | Window functions keep every row; `GROUP BY` collapses rows |
| How to dedupe? | `ROW_NUMBER()` or `GROUP BY` with `MIN(id)` |
| How to pass user input? | Bound parameters, never string formatting |
