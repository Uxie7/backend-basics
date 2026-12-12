# 02 - Indexes and Joins

Two topics that decide whether a database-backed API is correct (joins) and fast (indexes).

---

## Part A: Joins

A join combines rows from two tables based on a related column.

### Sample data

`users`

| id | name |
|---|---|
| 1 | Asha |
| 2 | Ravi |
| 3 | Meera |

`orders`

| id | user_id | amount |
|---|---|---|
| 101 | 1 | 500 |
| 102 | 1 | 300 |
| 103 | 2 | 200 |
| 104 | NULL | 150 |

### Join types

| Join | Returns | Typical use |
|---|---|---|
| `INNER JOIN` | Only rows with a match in both tables | Users with their orders |
| `LEFT JOIN` | All rows from the left table, matched right rows or `NULL` | All users, including those with no orders |
| `RIGHT JOIN` | All rows from the right table, matched left rows or `NULL` | Rarely used; rewrite as a `LEFT JOIN` |
| `FULL OUTER JOIN` | All rows from both, `NULL` where unmatched | Data reconciliation |
| `CROSS JOIN` | Cartesian product (every combination) | Generating combinations |
| Self join | A table joined to itself | Employee and manager hierarchy |

```sql
-- INNER JOIN
SELECT u.name, o.amount
FROM users u
INNER JOIN orders o ON o.user_id = u.id;
```

| name | amount |
|---|---|
| Asha | 500 |
| Asha | 300 |
| Ravi | 200 |

```sql
-- LEFT JOIN: keeps Meera even though she has no orders
SELECT u.name, o.amount
FROM users u
LEFT JOIN orders o ON o.user_id = u.id;
```

| name | amount |
|---|---|
| Asha | 500 |
| Asha | 300 |
| Ravi | 200 |
| Meera | NULL |

```sql
-- Users with no orders (anti-join)
SELECT u.name
FROM users u
LEFT JOIN orders o ON o.user_id = u.id
WHERE o.id IS NULL;
```

| name |
|---|
| Meera |

`FULL OUTER JOIN` would additionally return the row `(NULL, 150)` for the order with no user. MySQL does not support `FULL OUTER JOIN` directly; emulate it with `LEFT JOIN UNION RIGHT JOIN`.

```sql
-- Self join: employee and their manager
SELECT e.name AS employee, m.name AS manager
FROM employees e
LEFT JOIN employees m ON e.manager_id = m.id;
```

### Aggregation with joins

```sql
SELECT u.name, COUNT(o.id) AS order_count, COALESCE(SUM(o.amount), 0) AS total
FROM users u
LEFT JOIN orders o ON o.user_id = u.id
GROUP BY u.id, u.name
HAVING COALESCE(SUM(o.amount), 0) > 250
ORDER BY total DESC;
```

| Clause | Role |
|---|---|
| `WHERE` | Filters rows before grouping |
| `GROUP BY` | Groups rows for aggregate functions |
| `HAVING` | Filters groups after aggregation |
| `ORDER BY`, `LIMIT` | Sort and cap results |

Note: `COUNT(o.id)` counts only non-null matches, so Meera correctly gets `0`; `COUNT(*)` would count her null-extended row as `1`.

### Query execution order (logical)

```text
FROM / JOIN -> WHERE -> GROUP BY -> HAVING -> SELECT -> DISTINCT -> ORDER BY -> LIMIT
```

### Joins vs subqueries

| Approach | Notes |
|---|---|
| Join | Usually clear and well optimized; use when you need columns from both tables |
| `EXISTS` subquery | Efficient for "has at least one related row" checks |
| `IN` subquery | Fine for small lists; watch `NULL` behavior in `NOT IN` |
| CTE (`WITH`) | Improves readability of multi-step queries |

```sql
SELECT name FROM users u
WHERE EXISTS (SELECT 1 FROM orders o WHERE o.user_id = u.id AND o.amount > 400);
```

---

## Part B: Indexes

An **index** is a separate data structure (usually a B-tree) that lets the database find rows without scanning the whole table, like the index of a book.

| Without index | With index |
|---|---|
| Full table scan: O(n) | B-tree lookup: O(log n) |
| Slow on large tables | Fast reads for matching queries |

```sql
CREATE INDEX idx_orders_user_id ON orders (user_id);
CREATE UNIQUE INDEX idx_users_email ON users (email);
DROP INDEX idx_orders_user_id;
```

Primary keys and `UNIQUE` constraints are indexed automatically. Foreign key columns are usually **not** indexed automatically in PostgreSQL and SQLite, so index them yourself when you join or filter on them.

### Index types

| Type | Description | Use |
|---|---|---|
| B-tree (default) | Balanced tree; supports `=`, ranges, sorting, prefix `LIKE 'abc%'` | Most columns |
| Hash | Equality lookups only | Exact-match lookups in some engines |
| Composite | Index on several columns | Queries filtering on multiple columns |
| Unique | Enforces uniqueness | Emails, usernames |
| Partial / filtered | Indexes a subset of rows | `WHERE deleted_at IS NULL` |
| Covering | Index contains every column the query needs | Avoids reading the table |
| Full-text | Word-based search | Text search (or use Elasticsearch) |
| GIN (PostgreSQL) | Inverted index | `jsonb`, arrays, full-text |

### Composite indexes and the leftmost prefix rule

```sql
CREATE INDEX idx_orders_user_status_created ON orders (user_id, status, created_at);
```

| Query filters on | Can use the index? |
|---|---|
| `user_id` | Yes |
| `user_id, status` | Yes |
| `user_id, status, created_at` | Yes |
| `status` only | No (leftmost column missing) |
| `user_id, created_at` | Partially (`user_id` only) |

Column order matters: put equality-filter columns first, then range or sort columns.

### Inspecting query plans

```sql
EXPLAIN QUERY PLAN SELECT * FROM orders WHERE user_id = 1;          -- SQLite
EXPLAIN ANALYZE   SELECT * FROM orders WHERE user_id = 1;          -- PostgreSQL (actually runs the query)
```

| Plan wording | Meaning |
|---|---|
| `SCAN` / `Seq Scan` | Full table scan |
| `SEARCH ... USING INDEX` / `Index Scan` | Index used |
| `Index Only Scan` | Covering index, table not touched |

### When an index is not used

| Cause | Example | Fix |
|---|---|---|
| Function on the column | `WHERE LOWER(email) = 'a@b.c'` | Functional index or store normalized value |
| Leading wildcard | `WHERE name LIKE '%sha'` | Full-text search or trigram index |
| Type mismatch | Comparing text column to a number | Match types |
| Low selectivity | Index on a boolean column | Usually not worth it; consider a partial index |
| Leftmost prefix violated | See composite table above | Reorder or add an index |
| Small table | Scan is cheaper | Nothing to fix |

### Costs of indexes

| Cost | Detail |
|---|---|
| Slower writes | Every `INSERT`/`UPDATE`/`DELETE` must also update the indexes |
| Storage | Each index uses disk and memory |
| Maintenance | Too many indexes harm write performance and confuse the planner |

Rule: index columns used in `WHERE`, `JOIN`, `ORDER BY` of frequent queries; verify with `EXPLAIN`; avoid indexing everything.

### Indexes and pagination

Offset pagination scans and discards rows; keyset pagination uses the index:

```sql
-- Slow for deep pages
SELECT * FROM orders ORDER BY id LIMIT 20 OFFSET 100000;

-- Fast: seek directly using the index on id
SELECT * FROM orders WHERE id > 100020 ORDER BY id LIMIT 20;
```

---

## Part C: Practical Problems

### The N+1 query problem

Fetching 100 users and then querying each user's orders separately issues 1 + 100 queries.

```python
users = db.execute("SELECT * FROM users").fetchall()              # 1 query
for u in users:
    orders = db.execute("SELECT * FROM orders WHERE user_id = ?", (u["id"],)).fetchall()   # N queries
```

Fix with a single join or a batched `IN` query:

```python
rows = db.execute("""
    SELECT u.id, u.name, o.id AS order_id, o.amount
    FROM users u LEFT JOIN orders o ON o.user_id = u.id
""").fetchall()
```

### SQL injection

```python
# Vulnerable
db.execute(f"SELECT * FROM users WHERE email = '{email}'")

# Safe: parameterized query
db.execute("SELECT * FROM users WHERE email = ?", (email,))
```

Always pass user input as parameters, never concatenate it into SQL.

---

## Summary

| Question | Short answer |
|---|---|
| INNER vs LEFT join? | INNER keeps matches only; LEFT keeps all left rows and fills unmatched right columns with `NULL`. |
| What is an index? | A B-tree structure that speeds up lookups at the cost of slower writes and extra storage. |
| Which columns to index? | Those used in `WHERE`, `JOIN`, and `ORDER BY` of frequent queries, especially foreign keys. |
| Leftmost prefix rule? | A composite index helps only queries that use its leading columns in order. |
| How do you check index usage? | `EXPLAIN` / `EXPLAIN ANALYZE` |
| WHERE vs HAVING? | `WHERE` filters rows before grouping; `HAVING` filters groups after. |
