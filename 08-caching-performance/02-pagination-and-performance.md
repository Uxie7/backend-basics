# 02 - Pagination and Performance

Fast APIs come from returning only what is needed, reading it efficiently, and sending it compactly. This file covers pagination in depth and the main levers for API and database performance.

---

## 1. Why Paginate

Returning an entire table is slow for the database, the network, and the client, and a single request for a million rows can take a server down.

| Rule | Detail |
|---|---|
| Every list endpoint is paginated | Even if the table is small today |
| Default page size and a hard maximum | For example default 20, maximum 100 |
| Stable ordering | Pagination without a deterministic `ORDER BY` returns inconsistent pages |

---

## 2. Offset Pagination

```http
GET /items?limit=20&offset=40
```

```sql
SELECT id, name FROM items ORDER BY id LIMIT 20 OFFSET 40;
```

```python
from fastapi import Query

@app.get("/items")
def list_items(limit: int = Query(20, ge=1, le=100), offset: int = Query(0, ge=0), db=Depends(get_db)):
    rows = db.execute(text("SELECT id, name FROM items ORDER BY id LIMIT :l OFFSET :o"),
                      {"l": limit, "o": offset}).mappings().all()
    total = db.execute(text("SELECT COUNT(*) FROM items")).scalar_one()
    return {"data": [dict(r) for r in rows], "total": total, "limit": limit, "offset": offset}
```

| Pros | Cons |
|---|---|
| Simple; supports jumping to page N | The database reads and discards `offset` rows: page 10,000 is slow |
| Easy to display page numbers | Items inserted or deleted during browsing cause duplicates or skipped rows |

---

## 3. Keyset (Cursor) Pagination

Continue **after the last item seen**, using an indexed column. Cost does not grow with depth.

```http
GET /items?limit=20&cursor=eyJpZCI6IDQwfQ
```

```sql
SELECT id, name FROM items WHERE id > :last_id ORDER BY id LIMIT 21;     -- fetch one extra row to detect more pages
```

```python
import base64, json

def encode_cursor(values: dict) -> str:
    return base64.urlsafe_b64encode(json.dumps(values).encode()).decode()

def decode_cursor(cursor: str) -> dict:
    return json.loads(base64.urlsafe_b64decode(cursor.encode()))

@app.get("/items")
def list_items(cursor: str | None = None, limit: int = Query(20, ge=1, le=100), db=Depends(get_db)):
    last_id = decode_cursor(cursor)["id"] if cursor else 0
    rows = db.execute(text("SELECT id, name FROM items WHERE id > :last ORDER BY id LIMIT :n"),
                      {"last": last_id, "n": limit + 1}).mappings().all()
    has_more = len(rows) > limit
    page = [dict(r) for r in rows[:limit]]
    return {"data": page, "next_cursor": encode_cursor({"id": page[-1]["id"]}) if has_more and page else None}
```

### Sorting by a non-unique column

Sort by a column plus a unique tiebreaker (the ID), and compare both:

```sql
SELECT id, title, created_at FROM posts
WHERE (created_at, id) < (:last_created_at, :last_id)           -- row-value comparison (PostgreSQL, MySQL, SQLite 3.15+)
ORDER BY created_at DESC, id DESC
LIMIT 21;

CREATE INDEX idx_posts_created_id ON posts (created_at DESC, id DESC);
```

| Pros | Cons |
|---|---|
| Fast at any depth, uses the index | No jumping to an arbitrary page |
| Stable when data changes | Cursor depends on the sort key; changing the sort needs new cursors |
| Ideal for feeds and infinite scroll | Slightly more complex client logic |

Cursors should be **opaque** to clients so you can change their contents later.

### Comparison

| | Offset | Keyset |
|---|---|---|
| Deep pages | Slow | Fast |
| Random page access | Yes | No |
| Stable under inserts and deletes | No | Yes |
| Complexity | Low | Medium |
| Best for | Small datasets, admin tables with page numbers | Large tables, feeds, public APIs |

---

## 4. Response Design and the Cost of Counts

```json
{
  "data": [ { "id": 41, "name": "Pen" } ],
  "pagination": { "limit": 20, "next_cursor": "eyJpZCI6IDYwfQ", "has_more": true }
}
```

Alternative: `Link` headers (`Link: <...?cursor=abc>; rel="next"`).

`COUNT(*)` on a large table scans many rows and can be slower than the page query itself.

| Option | Detail |
|---|---|
| Omit the total | Provide `has_more` only; fine for infinite scroll |
| Approximate count | PostgreSQL planner estimate (`reltuples`) or cached counts |
| Capped count | `SELECT COUNT(*) FROM (SELECT 1 FROM items WHERE ... LIMIT 10001) t` and show "10,000+" |
| Cached or precomputed count | Update periodically or via triggers |

---

## 5. Return Less Data

| Technique | Example |
|---|---|
| Select only needed columns | `SELECT id, name` instead of `SELECT *` (also avoids leaking columns) |
| Field selection | `GET /users?fields=id,name` |
| Summary vs detail representations | List endpoint returns small objects; the detail endpoint returns everything |
| Avoid deep nesting by default | Allow `?include=orders` explicitly |
| Filter in the database | Never load everything and filter in Python or JavaScript |
| Compress responses | gzip or brotli |

```python
from fastapi.middleware.gzip import GZipMiddleware
app.add_middleware(GZipMiddleware, minimum_size=1000)         # compress responses larger than 1 KB
```

```javascript
const compression = require("compression");
app.use(compression());
```

JSON compresses very well (often 70 to 90 percent smaller). Terminating compression at Nginx or the CDN is also common.

---

## 6. Reduce Round Trips

| Problem | Fix |
|---|---|
| Chatty APIs (client makes 10 calls to render one screen) | Aggregate endpoints, `include`/expand parameters, or GraphQL |
| N+1 queries | Joins or eager loading (see `04-databases/02-indexes-and-joins.md` and `03-orm-basics.md`) |
| Sequential calls to downstream services | Concurrent calls (see `07-async-basics/03-async-in-apis-and-background-jobs.md`) |
| One request per item for bulk updates | Bulk endpoints and `executemany` / batch inserts |
| Repeated TLS handshakes | Keep-alive, HTTP/2, connection pools |

Batch insert:

```python
# Slow: one round trip per row
for row in rows:
    db.execute(text("INSERT INTO items (name) VALUES (:n)"), {"n": row})

# Fast: one statement with many parameter sets
db.execute(text("INSERT INTO items (name) VALUES (:n)"), [{"n": row} for row in rows])
db.commit()
```

---

## 7. Database Performance Essentials

| Lever | Detail |
|---|---|
| Indexes | On columns used in `WHERE`, `JOIN`, `ORDER BY`; verify with `EXPLAIN ANALYZE` |
| Query shape | Avoid `SELECT *`, functions on indexed columns, leading-wildcard `LIKE` |
| Connection pooling | Reuse connections; size pools against the database limit |
| Slow query log / `pg_stat_statements` | Find the real offenders by total time |
| Read replicas | Send read-heavy traffic to replicas (accept replication lag) |
| Materialized views / summary tables | Precompute expensive aggregates |
| Denormalization | Duplicate data deliberately when joins are the bottleneck |
| Partitioning and archiving | Keep hot tables small; move old data out |
| Short transactions | Avoid long locks |

---

## 8. Application-Level Performance

| Area | Practice |
|---|---|
| Async I/O | Do not block the event loop; use async drivers or threads for blocking code |
| Serialization | Avoid converting huge objects repeatedly; return only needed fields; consider faster JSON libraries for very large payloads |
| Streaming | Stream large files and exports instead of building them in memory (`StreamingResponse`, Node streams) |
| Background work | Move slow, non-essential work to queues |
| Caching | See `01-caching.md` |
| Static assets | Serve from a CDN with long-lived immutable caching |
| HTTP features | HTTP/2 or HTTP/3, keep-alive |
| Payload hygiene | Avoid sending base64 images inside JSON; use URLs |

Streaming a large CSV:

```python
from fastapi.responses import StreamingResponse

def csv_rows():
    yield "id,name\n"
    for row in db.execute(text("SELECT id, name FROM items ORDER BY id")).yield_per(1000):
        yield f"{row.id},{row.name}\n"

@app.get("/export.csv")
def export():
    return StreamingResponse(csv_rows(), media_type="text/csv")
```

(Escape or quote CSV fields properly with the `csv` module in real code.)

---

## 9. Latency vs Throughput and Percentiles

| Term | Meaning |
|---|---|
| Latency | Time to complete one request |
| Throughput | Requests completed per second |
| p50 / p95 / p99 | Percentiles: 95 percent of requests are faster than the p95 value |
| Tail latency | The slow end (p99); affects real users far more than the average suggests |
| Saturation | How full a resource (CPU, connections, memory) is |

Averages hide problems: a service with a 50 ms average can still have a 3 s p99. Track percentiles.

Little's Law: `concurrent requests in flight = throughput x average latency`. If latency doubles while throughput holds, concurrency (and resource use) doubles, which is how slow dependencies cascade into outages.

---

## 10. Common Mistakes

| Mistake | Fix |
|---|---|
| Unbounded list endpoints | Pagination with a maximum limit |
| Deep offset pagination on large tables | Keyset pagination |
| `ORDER BY` without a unique tiebreaker | Add `id` as the final sort key |
| `COUNT(*)` on every request for huge tables | Omit, approximate, cap, or cache |
| Returning full objects in lists | Summary representations and field selection |
| Optimizing without measuring | Profile and load test first (see `03-profiling-and-load-testing.md`) |
| Caching before fixing the slow query | Fix indexes and queries first, then cache |
| Ignoring p95 and p99 | Monitor percentiles |

---

## Summary

| Question | Short answer |
|---|---|
| Offset vs keyset pagination? | Offset is simple but slow for deep pages and unstable; keyset uses an indexed cursor and stays fast and stable |
| Why does `OFFSET 100000` hurt? | The database reads and discards 100,000 rows before returning the page |
| How to paginate a non-unique sort column? | Sort by column plus ID and compare the pair in the `WHERE` clause |
| Why is `COUNT(*)` a problem? | It scans many rows; omit, estimate, cap, or cache the total |
| Fastest ways to shrink payloads? | Select needed fields, paginate, compress |
| Why track p99? | Tail latency affects users and hides behind averages |
