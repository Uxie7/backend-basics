# 01 - What is CRUD?

CRUD stands for **Create, Read, Update, Delete**: the four fundamental operations performed on persistent data. The term is used at three levels: database operations, application logic, and API endpoints.

| Operation | Meaning | Example |
|---|---|---|
| Create | Add a new record | Register a user |
| Read | Retrieve one or many records | Load a profile, list orders |
| Update | Modify an existing record | Change an email address |
| Delete | Remove a record | Close an account |

---

## 1. Mapping Across Layers

| Operation | HTTP method | SQL | Typical route | Success status |
|---|---|---|---|---|
| Create | `POST` | `INSERT` | `POST /users` | `201 Created` |
| Read (collection) | `GET` | `SELECT` | `GET /users` | `200 OK` |
| Read (single) | `GET` | `SELECT ... WHERE id = ?` | `GET /users/42` | `200 OK` |
| Update (full) | `PUT` | `UPDATE` (all columns) | `PUT /users/42` | `200 OK` |
| Update (partial) | `PATCH` | `UPDATE` (some columns) | `PATCH /users/42` | `200 OK` |
| Delete | `DELETE` | `DELETE` | `DELETE /users/42` | `204 No Content` |

---

## 2. CRUD at the Database Level

```sql
-- Create
INSERT INTO users (name, email) VALUES ('Asha', 'asha@example.com');

-- Read
SELECT id, name, email FROM users WHERE id = 1;
SELECT * FROM users ORDER BY id LIMIT 10 OFFSET 0;

-- Update
UPDATE users SET email = 'asha@new.com' WHERE id = 1;

-- Delete
DELETE FROM users WHERE id = 1;
```

The same four operations using Python's built-in `sqlite3` with parameterized queries (never build SQL with string formatting; it enables SQL injection):

```python
import sqlite3

conn = sqlite3.connect("app.db")
conn.row_factory = sqlite3.Row
conn.execute("CREATE TABLE IF NOT EXISTS users (id INTEGER PRIMARY KEY, name TEXT, email TEXT UNIQUE)")

def create_user(name, email):
    cur = conn.execute("INSERT INTO users (name, email) VALUES (?, ?)", (name, email))
    conn.commit()
    return cur.lastrowid

def get_user(user_id):
    return conn.execute("SELECT * FROM users WHERE id = ?", (user_id,)).fetchone()

def update_user(user_id, email):
    cur = conn.execute("UPDATE users SET email = ? WHERE id = ?", (email, user_id))
    conn.commit()
    return cur.rowcount          # 0 means no such user -> respond 404

def delete_user(user_id):
    cur = conn.execute("DELETE FROM users WHERE id = ?", (user_id,))
    conn.commit()
    return cur.rowcount
```

`rowcount` is how an API layer decides between `200/204` and `404`.

---

## 3. Details That Matter for Each Operation

### Create
| Point | Detail |
|---|---|
| Who assigns the ID? | Normally the server (auto-increment or UUID); the client does not choose it with `POST` |
| Response | `201 Created`, a `Location: /users/42` header, and the created resource in the body |
| Duplicates | Enforce with a unique constraint; return `409 Conflict` on violation |
| Retries | `POST` is not idempotent; a retried request can create a duplicate unless an idempotency key is used |

### Read
| Point | Detail |
|---|---|
| Safe | Must never change server state |
| Collections | Always paginate, filter, and sort |
| Missing record | `404 Not Found`, not `200` with an empty body |
| Caching | `GET` responses can be cached; use `ETag` or `Cache-Control` |

### Update
| Point | Detail |
|---|---|
| `PUT` | Replaces the entire resource; omitted fields are reset |
| `PATCH` | Changes only the supplied fields |
| Idempotency | Repeating the same `PUT` yields the same final state |
| Concurrency | Two clients updating the same record can overwrite each other; use a `version` column or `ETag` with `If-Match` |

### Delete
| Point | Detail |
|---|---|
| Idempotent | Deleting twice leaves the same final state; the second call may return `404` |
| Hard delete | Row is physically removed |
| Soft delete | Row is flagged (`deleted_at` timestamp) and hidden from queries; allows recovery and audit |
| Referential integrity | Decide between `ON DELETE CASCADE`, `RESTRICT`, or `SET NULL` for related rows |

Soft delete example:

```sql
ALTER TABLE users ADD COLUMN deleted_at TIMESTAMP NULL;
UPDATE users SET deleted_at = CURRENT_TIMESTAMP WHERE id = 1;
SELECT * FROM users WHERE deleted_at IS NULL;
```

---

## 4. CRUD vs CRUD API vs REST API

| Term | Definition |
|---|---|
| CRUD | The four data operations; a concept independent of any protocol |
| CRUD API | A network interface (usually HTTP) that exposes those operations |
| REST API | An API that follows REST constraints: resource-oriented URLs, standard methods, stateless requests, correct status codes |

A CRUD API can be badly designed (`POST /createUser`, `POST /deleteUser`). A REST API normally implements CRUD through resources and methods. See `02-rest-principles.md`.

---

## 5. Where CRUD Falls Short

Not every business action is a plain create/read/update/delete.

| Action | Poor CRUD modelling | Better modelling |
|---|---|---|
| Cancel an order | `PUT /orders/7` with `status=cancelled` | `POST /orders/7/cancel` (action sub-resource) |
| Transfer money | Update two accounts separately | `POST /transfers` (create a transfer resource) |
| Log in | `GET /login` | `POST /sessions` (create a session) |

Rule of thumb: if an operation has side effects beyond changing one record, model it as creating a new resource or as an explicit action endpoint.

---

## 6. Common Mistakes

| Mistake | Consequence | Fix |
|---|---|---|
| Returning `200` for everything | Clients cannot detect failures | Use accurate status codes |
| Using `GET` to modify data | Crawlers and prefetchers trigger changes | Use `POST`/`PUT`/`PATCH`/`DELETE` |
| Building SQL with string concatenation | SQL injection | Parameterized queries or an ORM |
| Unbounded `GET /users` | Slow responses, memory pressure | Pagination with a maximum page size |
| Exposing internal columns | Data leaks (password hashes) | Separate response schemas |
| No validation on create/update | Corrupt data | Validate at the API boundary |

---

## Summary

| Question | Short answer |
|---|---|
| What is CRUD? | Create, Read, Update, Delete: the basic persistent-data operations |
| How does it map to HTTP? | POST, GET, PUT/PATCH, DELETE |
| Is CRUD the same as REST? | No; CRUD defines operations, REST defines how to design the API around resources |
