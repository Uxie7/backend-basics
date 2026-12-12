# 04 - Interview Q&A: Caching and Performance

---

## 1. Caching Fundamentals

| # | Question | Answer |
|---|---|---|
| 1 | What is caching and why use it? | Storing results of expensive operations so repeated requests reuse them, reducing latency and load on databases and services. |
| 2 | What is a cache hit ratio? | Hits divided by total lookups; it shows how effective the cache is. |
| 3 | Name the layers where caching can occur. | Browser, CDN or edge, reverse proxy, application (Redis, in-process), and database internals. |
| 4 | What is TTL? | Time to live: how long a cache entry remains valid before it expires. |
| 5 | What are common eviction policies? | LRU, LFU, FIFO, random, and TTL-based; Redis commonly uses `allkeys-lru` for pure caches. |
| 6 | In-process cache vs Redis? | In-process is fastest but per worker and lost on restart; Redis is shared across workers and servers and easier to invalidate. |
| 7 | What should you not cache? | Highly volatile data needing strict freshness, cheap queries, per-request unique results, and sensitive data without isolation. |
| 8 | Why include the user in the cache key for personalized data? | Otherwise one user's response can be served to another, which is a data leak. |

---

## 2. Cache Patterns and Invalidation

| # | Question | Answer |
|---|---|---|
| 9 | Explain cache-aside. | Check the cache; on a miss read from the database, store the result, and return it; on writes update the database and invalidate the cache entry. |
| 10 | Write-through vs write-behind? | Write-through writes to cache and database together (consistent, slower writes); write-behind writes to cache and flushes asynchronously (fast, risks data loss). |
| 11 | Read-through vs cache-aside? | In read-through the cache layer loads data itself on a miss; in cache-aside the application does. |
| 12 | Why delete the cache entry after a write instead of updating it? | Deleting avoids caching values the database may have rejected and removes the need to recompute formats; the next read repopulates. |
| 13 | What is cache invalidation and why is it hard? | Removing or refreshing entries when source data changes; hard because you must find every dependent key and handle races between readers and writers. |
| 14 | What are versioned cache keys? | Keys that include a version (`product:v3:42`); bumping the version invalidates old entries without deleting them. |
| 15 | How do you choose TTLs? | By tolerance for staleness: long for reference data, short for volatile data, plus jitter to avoid synchronized expiry. |
| 16 | What is cache stampede and how do you prevent it? | A hot key expires and many requests rebuild it at once; use a lock so one request rebuilds, serve stale while refreshing, refresh ahead, and jitter TTLs. |
| 17 | What is cache penetration? | Repeated requests for non-existent keys bypass the cache each time; use negative caching, Bloom filters, and input validation. |
| 18 | What is cache avalanche? | Many keys expire together or the cache fails, flooding the database; use TTL jitter, replicas, and rate limiting. |
| 19 | How can a race leave stale data in the cache? | A reader loads old data, a writer updates and invalidates, then the reader writes the old data into the cache; mitigate with short TTLs and versioning. |
| 20 | Why use `SCAN` instead of `KEYS` in Redis? | `KEYS` blocks the single-threaded server while scanning all keys; `SCAN` iterates incrementally. |

---

## 3. HTTP Caching

| # | Question | Answer |
|---|---|---|
| 21 | `no-cache` vs `no-store`? | `no-cache` allows storing but requires revalidation before reuse; `no-store` forbids storing. |
| 22 | `public` vs `private`? | `public` can be stored by shared caches (CDN); `private` only by the user's browser. |
| 23 | `max-age` vs `s-maxage`? | `max-age` applies to all caches; `s-maxage` applies only to shared caches such as CDNs. |
| 24 | How does `ETag` work? | The server sends an identifier for the response version; the client revalidates with `If-None-Match` and gets `304 Not Modified` if unchanged. |
| 25 | What does `stale-while-revalidate` do? | Allows serving a stale response while a fresh copy is fetched in the background. |
| 26 | What is `Vary` for? | It tells caches which request headers change the response, so separate variants are stored. |
| 27 | How do you cache-bust static assets? | Put a content hash in the filename (`app.4f9a1c.js`) and serve with `max-age=31536000, immutable`. |
| 28 | Which HTTP methods are cacheable? | `GET` and `HEAD` normally; `POST` rarely. |

---

## 4. Pagination and Query Performance

| # | Question | Answer |
|---|---|---|
| 29 | Offset vs keyset pagination? | Offset is simple and supports page jumping but is slow on deep pages and unstable under changes; keyset seeks by an indexed cursor and stays fast and stable. |
| 30 | Why is `OFFSET 100000` slow? | The database must read and discard 100,000 rows first. |
| 31 | How do you paginate by a non-unique column? | Sort by that column plus the unique ID and compare the pair in the `WHERE` clause. |
| 32 | Why use opaque cursors? | They let you change cursor contents later without breaking clients. |
| 33 | Why is `COUNT(*)` for the total problematic? | It can scan huge tables; omit it, estimate, cap it, or cache it. |
| 34 | What is the N+1 problem? | One query for a list plus one query per item for related data; fix with joins or eager loading. |
| 35 | Why avoid `SELECT *`? | Wastes I/O and bandwidth, prevents covering indexes, and can leak sensitive columns. |
| 36 | Why set a maximum page size? | Prevents clients from requesting enormous pages that hurt the server. |
| 37 | How do you make an export of millions of rows safe? | Stream results in chunks, use background jobs for very large exports, and avoid loading everything into memory. |
| 38 | When use bulk or batch endpoints? | To reduce round trips for many items and use batch inserts or updates in the database. |

---

## 5. Performance Measurement

| # | Question | Answer |
|---|---|---|
| 39 | Latency vs throughput? | Latency is time per request; throughput is requests per second. |
| 40 | Why track p95 and p99 instead of the average? | Averages hide slow tail requests that affect real users. |
| 41 | What is an SLO? | A measurable target for service quality, such as 99 percent of requests under 500 ms. |
| 42 | Profiling vs load testing? | Profiling finds where time is spent in code; load testing shows system behavior and limits under many concurrent requests. |
| 43 | Smoke, load, stress, spike, soak tests? | Smoke verifies basics; load checks expected traffic; stress finds the breaking point; spike tests sudden surges; soak finds leaks over long periods. |
| 44 | High latency but low CPU. What does it suggest? | The service is waiting on I/O: slow queries, downstream calls, locks, or connection pool exhaustion. |
| 45 | What is Little's Law in this context? | Requests in flight equals throughput times latency; higher latency means more concurrency and resource use at the same traffic. |
| 46 | What tools profile Python and Node? | Python: cProfile, py-spy, pyinstrument. Node: `--prof`, clinic.js, Chrome DevTools via `--inspect`. |
| 47 | What order should you optimize in? | Measure, fix queries and indexes, remove N+1 and waste, add caching, then scale out, with sharding last. |
| 48 | Why run the load generator on a separate machine? | Otherwise it competes for CPU and network with the system under test and skews results. |

---

## 6. Scenario Questions

| # | Scenario | Good answer |
|---|---|---|
| 49 | A product page is slow under traffic and the database CPU is at 90 percent. | Check slow queries and indexes first, then add cache-aside with Redis for the product, a sensible TTL with jitter, invalidation on update, and CDN or HTTP caching for public responses. |
| 50 | After adding caching, users sometimes see old prices. | Prices are volatile; shorten the TTL or invalidate on every price change, use versioned keys, or avoid caching prices and cache only the static product data. |
| 51 | At midnight, a cached homepage expires and the database spikes. | Cache stampede: add locking or request coalescing, stale-while-revalidate, refresh-ahead, and jittered TTLs. |
| 52 | A feed endpoint using page numbers gets slower as users scroll deep. | Offset pagination cost grows with depth; move to keyset pagination with an indexed (created_at, id) cursor. |
| 53 | Users report logged-in data showing for the wrong account after enabling a CDN. | Personalized responses were cached as public; mark them `private` or `no-store`, and vary or include user identity in keys. |
| 54 | The API is fast in testing but slow in production with real data. | Data volume exposes missing indexes and N+1 patterns; test with production-sized data, use `EXPLAIN ANALYZE`, and review slow query logs. |
| 55 | Redis becomes unavailable. | The app should degrade gracefully (fall back to the database with rate limits and short timeouts), avoid cascading failures, and alert; consider replicas. |

---

## 7. Live-Coding Prompts

| Prompt | Target time |
|---|---|
| Implement cache-aside for `get_product` with Redis, TTL jitter, and invalidation on update | 15 minutes |
| Add ETag and conditional GET handling to an endpoint | 10 minutes |
| Write a `@cached(ttl)` decorator | 10 minutes |
| Implement keyset pagination with an opaque cursor | 15 minutes |
| Prevent a cache stampede with a Redis lock | 10 minutes |
| Write a k6 or Locust script with a p95 threshold | 10 minutes |

Starter for the cache-aside prompt:

```python
def get_product(product_id: int):
    key = f"product:v1:{product_id}"
    if (hit := r.get(key)) is not None:
        return json.loads(hit)
    product = db.fetch_product(product_id)
    r.set(key, json.dumps(product), ex=300 + random.randint(0, 60))
    return product

def update_product(product_id: int, data: dict):
    db.update_product(product_id, data)
    r.delete(f"product:v1:{product_id}")
```
