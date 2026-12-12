# 04 - Interview Q&A: Databases

---

## 1. SQL vs NoSQL

| # | Question | Answer |
|---|---|---|
| 1 | SQL vs NoSQL? | SQL databases use structured tables, fixed schemas, relationships, and ACID transactions. NoSQL covers document, key-value, wide-column, and graph stores with flexible schemas and designs for horizontal scale. |
| 2 | What is ACID? | Atomicity, Consistency, Isolation, Durability: guarantees that a transaction is all-or-nothing, preserves valid state, does not see concurrent partial work, and survives crashes. |
| 3 | What is CAP theorem? | Under a network partition, a distributed system must choose between consistency and availability; partition tolerance is unavoidable. |
| 4 | What is BASE? | Basically Available, Soft state, Eventual consistency: the relaxed model many NoSQL systems use. |
| 5 | When choose MongoDB over PostgreSQL? | Varied or evolving document structures and hierarchical data accessed as a unit. If you need relations, integrity, and joins, prefer PostgreSQL. |
| 6 | What is Redis used for? | In-memory key-value store for caching, sessions, counters, rate limiting, queues, and leaderboards. |
| 7 | What are the four NoSQL families? | Document, key-value, wide-column, graph. |
| 8 | What is a transaction isolation level? | A setting that controls what concurrent transactions can see (read uncommitted, read committed, repeatable read, serializable) trading consistency for concurrency. |
| 9 | What are dirty, non-repeatable, and phantom reads? | Dirty: reading uncommitted data. Non-repeatable: the same row read twice gives different values. Phantom: the same query returns different sets of rows. |

---

## 2. Schema Design

| # | Question | Answer |
|---|---|---|
| 10 | Primary key vs foreign key? | Primary key uniquely identifies a row; a foreign key references another table's primary key to enforce relationships. |
| 11 | Primary key vs unique key? | A table has one primary key (not null); it can have many unique constraints. |
| 12 | What is normalization? | Organizing data to reduce redundancy and anomalies (1NF atomic values, 2NF no partial dependencies, 3NF no transitive dependencies). |
| 13 | What is denormalization and when use it? | Deliberate duplication to speed reads; use it when measurements show joins are a bottleneck and you accept more complex writes. |
| 14 | How model many-to-many? | A join table with foreign keys to both tables, usually with a composite primary key. |
| 15 | UUID vs auto-increment IDs? | Auto-increment is compact and index-friendly but guessable and hard to merge across systems. UUIDs are globally unique and non-guessable but larger and less index-friendly (time-ordered UUIDs help). |
| 16 | Soft delete vs hard delete? | Soft delete flags rows (`deleted_at`) enabling recovery and audit but complicating queries; hard delete removes them permanently. |
| 17 | What are `ON DELETE CASCADE`, `RESTRICT`, `SET NULL`? | Behaviors when a referenced row is deleted: delete children, block the delete, or null the foreign key. |

---

## 3. Joins and Queries

| # | Question | Answer |
|---|---|---|
| 18 | Explain INNER, LEFT, RIGHT, FULL joins. | INNER: matches only. LEFT: all left rows plus matches (nulls otherwise). RIGHT: mirror of LEFT. FULL: all rows from both sides. |
| 19 | WHERE vs HAVING? | `WHERE` filters rows before grouping; `HAVING` filters aggregated groups. |
| 20 | `COUNT(*)` vs `COUNT(column)`? | `COUNT(*)` counts rows; `COUNT(column)` counts non-null values. |
| 21 | `UNION` vs `UNION ALL`? | `UNION` removes duplicates (extra sort/hash cost); `UNION ALL` keeps all rows and is faster. |
| 22 | `DELETE` vs `TRUNCATE` vs `DROP`? | `DELETE` removes selected rows and can be rolled back; `TRUNCATE` empties the table quickly; `DROP` removes the table itself. |
| 23 | What is a view? | A stored query presented as a virtual table; materialized views store the result physically. |
| 24 | What is a CTE? | A named temporary result set (`WITH ...`) that makes complex queries readable; recursive CTEs handle hierarchies. |
| 25 | How does `NULL` behave in comparisons? | `NULL = NULL` is unknown, not true; use `IS NULL`. `NOT IN` with a `NULL` in the list returns no rows. |
| 26 | What is a window function? | A function computed across related rows without collapsing them, for example `ROW_NUMBER() OVER (PARTITION BY ... ORDER BY ...)`. |

---

## 4. Indexes and Performance

| # | Question | Answer |
|---|---|---|
| 27 | What is an index? | A separate structure (usually a B-tree) that lets the database find rows quickly without scanning the table. |
| 28 | What is the downside of indexes? | Slower writes, extra storage, and maintenance; too many indexes hurt. |
| 29 | What is a composite index and the leftmost prefix rule? | An index over several columns; it helps queries that use its leading columns in order. |
| 30 | What is a covering index? | An index containing all columns a query needs, so the table is never read. |
| 31 | Why might the database ignore an index? | Function on the column, leading wildcard in `LIKE`, type mismatch, low selectivity, or a small table. |
| 32 | How do you find a slow query? | Slow query logs and `EXPLAIN ANALYZE` to inspect plans; then add or adjust indexes or rewrite the query. |
| 33 | What is the N+1 query problem? | One query for a list followed by one query per item for related data; fix with a join or eager loading. |
| 34 | Offset vs keyset pagination? | Offset scans and discards rows (slow deep pages, unstable on changing data); keyset seeks by an indexed column (fast and stable). |
| 35 | What is connection pooling? | Reusing open database connections to avoid the cost of creating one per request and to cap load on the database. |
| 36 | What is caching strategy for databases? | Cache read-heavy results in Redis with TTLs and invalidation on writes (cache-aside), accepting some staleness. |
| 37 | Replication vs sharding? | Replication copies data to other nodes for availability and read scaling; sharding splits data across nodes to scale writes and storage. |

---

## 5. ORM and Application Layer

| # | Question | Answer |
|---|---|---|
| 38 | What is an ORM and its trade-offs? | A mapper from tables to objects. It reduces boilerplate and helps prevent injection but can hide inefficient queries and complicate complex reports. |
| 39 | Lazy vs eager loading? | Lazy loads related data on first access (can cause N+1); eager loads it up front with joins or batched queries. |
| 40 | What are migrations? | Versioned scripts that evolve the schema reproducibly across environments (Alembic, Prisma Migrate). |
| 41 | How do you prevent SQL injection? | Parameterized queries or an ORM; never concatenate user input into SQL. |
| 42 | How do you handle concurrent updates to a record? | Optimistic locking with a version column (update only if the version matches) or pessimistic locking (`SELECT ... FOR UPDATE`). |
| 43 | What is a deadlock? | Two transactions each hold a lock the other needs; the database aborts one. Reduce by acquiring locks in a consistent order and keeping transactions short. |
| 44 | How do you design a transaction around an API call? | One session per request; commit once at the end of the unit of work; roll back on exceptions. |

---

## 6. Classic SQL Practice Problems

Sample tables: `employees(id, name, salary, department_id, manager_id)` and `departments(id, name)`.

```sql
-- Second highest salary
SELECT MAX(salary) FROM employees
WHERE salary < (SELECT MAX(salary) FROM employees);

-- Nth highest salary using a window function (N = 3)
SELECT DISTINCT salary FROM (
    SELECT salary, DENSE_RANK() OVER (ORDER BY salary DESC) AS rnk FROM employees
) t WHERE rnk = 3;

-- Duplicate emails
SELECT email, COUNT(*) FROM users GROUP BY email HAVING COUNT(*) > 1;

-- Delete duplicates, keeping the lowest id
DELETE FROM users
WHERE id NOT IN (SELECT MIN(id) FROM users GROUP BY email);

-- Employees earning more than their manager
SELECT e.name FROM employees e
JOIN employees m ON e.manager_id = m.id
WHERE e.salary > m.salary;

-- Department with the highest average salary
SELECT d.name, AVG(e.salary) AS avg_salary
FROM employees e JOIN departments d ON e.department_id = d.id
GROUP BY d.id, d.name
ORDER BY avg_salary DESC
LIMIT 1;

-- Departments with no employees
SELECT d.name FROM departments d
LEFT JOIN employees e ON e.department_id = d.id
WHERE e.id IS NULL;

-- Top 3 salaries per department
SELECT * FROM (
    SELECT e.*, ROW_NUMBER() OVER (PARTITION BY department_id ORDER BY salary DESC) AS rn
    FROM employees e
) t WHERE rn <= 3;
```

---

## 7. Scenario Questions

| # | Scenario | Good answer |
|---|---|---|
| 45 | An endpoint listing orders got slow as the table grew. What do you check? | Look at the query plan, ensure indexes on filter, join, and sort columns, replace offset with keyset pagination, check for N+1, select only needed columns, consider caching. |
| 46 | Choose a database for an e-commerce site. | PostgreSQL for orders, inventory, and payments (ACID, relations), Redis for sessions and caching, optionally Elasticsearch for product search. |
| 47 | Two users buy the last item simultaneously. | Use a transaction with row locking (`SELECT ... FOR UPDATE`) or an atomic conditional update (`UPDATE stock SET qty = qty - 1 WHERE id = ? AND qty > 0`) and check affected rows. |
| 48 | You must rename a column in production with zero downtime. | Add the new column, write to both, backfill, switch reads, then remove the old column in a later release, each as a migration. |
| 49 | Design a schema for a blog with tags. | `posts`, `tags`, and a join table `post_tags(post_id, tag_id)` with a composite primary key; index `post_tags.tag_id` for tag lookups. |
| 50 | The API opens too many connections and the database rejects them. | Use pooling with capped size, one session per request, and make sure sessions are closed; consider a pooler such as PgBouncer. |

---

## 8. Practice Plan

| Exercise | Target |
|---|---|
| Write the eight SQL problems above from memory | 30 minutes |
| Design a schema for users, orders, products with correct keys and indexes | 15 minutes |
| Build SQLAlchemy models with a relationship and CRUD | 20 minutes |
| Demonstrate and fix an N+1 query | 10 minutes |
| Explain ACID, CAP, and index trade-offs aloud | 5 minutes |
