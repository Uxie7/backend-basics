# 01 - SQL vs NoSQL

A database stores data durably and lets applications query and modify it safely. The first design decision is the data model: relational (SQL) or one of the non-relational (NoSQL) families.

---

## 1. Relational Databases (SQL)

Data is stored in **tables** (rows and columns) with a fixed **schema**. Tables relate to each other through **keys**, and data is queried with SQL.

| Concept | Meaning | Example |
|---|---|---|
| Table | Collection of rows of one entity | `users` |
| Row | One record | `(1, 'Asha', 'asha@example.com')` |
| Column | One attribute with a type | `email VARCHAR(255)` |
| Primary key | Uniquely identifies a row | `users.id` |
| Foreign key | References a primary key in another table | `orders.user_id -> users.id` |
| Constraint | Rule enforced by the database | `NOT NULL`, `UNIQUE`, `CHECK`, `FOREIGN KEY` |

Examples: PostgreSQL, MySQL/MariaDB, SQLite, SQL Server, Oracle.

```sql
CREATE TABLE users (
    id      INTEGER PRIMARY KEY,
    name    VARCHAR(100) NOT NULL,
    email   VARCHAR(255) NOT NULL UNIQUE,
    created TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE orders (
    id       INTEGER PRIMARY KEY,
    user_id  INTEGER NOT NULL REFERENCES users(id) ON DELETE CASCADE,
    amount   NUMERIC(10,2) NOT NULL CHECK (amount >= 0)
);
```

### Relationship types

| Type | Meaning | Implementation |
|---|---|---|
| One-to-one | One user has one profile | Foreign key with `UNIQUE` on the child |
| One-to-many | One user has many orders | Foreign key on the "many" side |
| Many-to-many | Students and courses | Join table holding both foreign keys |

```sql
CREATE TABLE enrollments (
    student_id INTEGER REFERENCES students(id),
    course_id  INTEGER REFERENCES courses(id),
    PRIMARY KEY (student_id, course_id)
);
```

---

## 2. ACID Transactions

A **transaction** groups operations so they succeed or fail together. Relational databases guarantee ACID.

| Property | Meaning | Example |
|---|---|---|
| Atomicity | All operations succeed or none do | Money is debited and credited, or neither happens |
| Consistency | Data moves from one valid state to another; constraints hold | Balance cannot go negative if a `CHECK` forbids it |
| Isolation | Concurrent transactions do not see each other's partial work | Two transfers on one account do not corrupt it |
| Durability | Committed data survives crashes | Written to disk and logs |

```sql
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
COMMIT;            -- or ROLLBACK; to undo both
```

```python
import sqlite3
conn = sqlite3.connect("bank.db")
try:
    with conn:                                   # commits on success, rolls back on exception
        conn.execute("UPDATE accounts SET balance = balance - ? WHERE id = ?", (100, 1))
        conn.execute("UPDATE accounts SET balance = balance + ? WHERE id = ?", (100, 2))
except sqlite3.Error:
    print("Transfer failed; nothing was changed")
```

Isolation levels (trade consistency for concurrency):

| Level | Prevents | Still possible |
|---|---|---|
| Read uncommitted | Nothing | Dirty reads |
| Read committed | Dirty reads | Non-repeatable reads |
| Repeatable read | Dirty and non-repeatable reads | Phantom reads (engine dependent) |
| Serializable | All of the above | Lowest concurrency |

---

## 3. Normalization

Organizing tables to reduce redundancy and update anomalies.

| Normal form | Rule | Violation example |
|---|---|---|
| 1NF | Atomic values; no repeating groups | `phones = "111, 222"` in one column |
| 2NF | 1NF plus no partial dependency on part of a composite key | `order_items(order_id, product_id, product_name)`: name depends only on `product_id` |
| 3NF | 2NF plus no transitive dependency | `users(id, city, pincode)` where `pincode` determines `city` |

Denormalization (deliberate duplication) can improve read performance at the cost of write complexity; do it only with measured need.

---

## 4. NoSQL Families

NoSQL ("not only SQL") covers databases that do not use the relational table model. They typically favor flexible schemas and horizontal scaling.

| Family | Model | Examples | Best for |
|---|---|---|---|
| Document | JSON-like documents in collections | MongoDB, Couchbase, Firestore | Content, catalogs, user profiles, evolving schemas |
| Key-value | Key maps to an opaque value | Redis, DynamoDB, Memcached | Caching, sessions, counters, leaderboards, rate limiting |
| Wide-column | Rows with dynamic column families | Cassandra, HBase | Massive write throughput, time-series, IoT |
| Graph | Nodes and edges | Neo4j, Amazon Neptune | Social networks, recommendations, fraud detection |

Document example (MongoDB): related data embedded in one document.

```json
{
  "_id": "u1",
  "name": "Asha",
  "email": "asha@example.com",
  "addresses": [{ "city": "Jaipur", "pin": "302001" }],
  "orders": [{ "id": 101, "amount": 500 }, { "id": 102, "amount": 300 }]
}
```

```python
from pymongo import MongoClient                      # pip install pymongo

db = MongoClient("mongodb://localhost:27017")["shop"]
db.users.insert_one({"name": "Asha", "email": "asha@example.com"})   # Create
db.users.find_one({"email": "asha@example.com"})                     # Read
db.users.update_one({"name": "Asha"}, {"$set": {"city": "Jaipur"}})  # Update
db.users.delete_one({"name": "Asha"})                                # Delete
```

Key-value example (Redis) for caching and sessions:

```python
import redis, json                                    # pip install redis

r = redis.Redis()
r.set("session:a1b2", json.dumps({"user_id": 42}), ex=3600)   # expires in one hour
data = json.loads(r.get("session:a1b2"))
r.incr("rate:42:minute")                                       # atomic counter
```

---

## 5. SQL vs NoSQL Comparison

| Aspect | SQL (relational) | NoSQL |
|---|---|---|
| Data model | Tables, rows, columns | Documents, key-value, wide-column, graph |
| Schema | Fixed, enforced (schema-on-write) | Flexible (schema-on-read) |
| Relationships | First-class: foreign keys, joins | Embed or reference manually; joins limited or absent |
| Query language | SQL (standardized) | Varies per database |
| Transactions | Mature ACID, multi-row and multi-table | Often single-document ACID; multi-document varies by product |
| Scaling | Vertical first; horizontal is harder (sharding, replicas) | Designed for horizontal scaling |
| Consistency | Strong by default | Often tunable, frequently eventual |
| Best fit | Structured data with relationships and integrity needs | Large scale, flexible or hierarchical data, specific access patterns |

---

## 6. CAP Theorem and BASE

In a distributed system facing a network partition, you must choose between **consistency** and **availability**.

| Letter | Meaning |
|---|---|
| Consistency | Every read sees the latest write |
| Availability | Every request receives a response |
| Partition tolerance | System keeps working despite network splits (unavoidable in practice) |

| Approach | Meaning | Typical systems |
|---|---|---|
| CP | Prefer consistency; may reject requests during a partition | Traditional relational clusters, MongoDB (default settings), HBase |
| AP | Prefer availability; data may be temporarily stale | Cassandra, DynamoDB (eventually consistent reads) |

**BASE** (Basically Available, Soft state, Eventual consistency) describes the relaxed guarantees many NoSQL systems use in contrast to ACID.

---

## 7. How to Choose

| Situation | Better choice |
|---|---|
| Financial or order data needing strict integrity and joins | SQL |
| Complex reporting and ad-hoc queries | SQL |
| Well-understood structured schema | SQL |
| Rapidly changing or varied document structure | Document store |
| Very high write volume, huge scale, simple access patterns | Wide-column or key-value |
| Caching, sessions, rate limits, leaderboards | Redis |
| Highly connected data (friends of friends) | Graph |
| Unsure | Start with PostgreSQL; it handles relational and JSON (`jsonb`) workloads well |

Real systems usually combine them (polyglot persistence): PostgreSQL as the system of record, Redis for caching and sessions, Elasticsearch for search.

---

## 8. Common Misconceptions

| Myth | Reality |
|---|---|
| NoSQL is always faster | Depends on workload; a well-indexed SQL database is very fast for many patterns |
| SQL cannot scale | It scales with replicas, partitioning, and managed services; it is just harder to scale writes horizontally |
| NoSQL has no schema | The schema moves into application code, which still needs discipline |
| NoSQL has no transactions | Many support them, with varying scope |
| MongoDB replaces relational databases | Choose based on data shape and access patterns, not fashion |

---

## Summary

| Question | Short answer |
|---|---|
| SQL vs NoSQL in one line? | SQL: structured tables, relationships, ACID. NoSQL: flexible models built for scale and specific access patterns. |
| What is ACID? | Atomicity, Consistency, Isolation, Durability |
| What is normalization? | Structuring tables to remove redundancy (1NF, 2NF, 3NF) |
| What is CAP? | During a partition, choose consistency or availability |
| Default pick for a typical API backend? | PostgreSQL, adding Redis for caching and sessions when needed |
