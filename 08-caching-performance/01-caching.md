# 01 - Caching

**Caching** stores the result of an expensive operation (database query, computation, remote call) so later requests can reuse it instead of repeating the work. It is the single most effective way to cut latency and load, and also the most common source of stale-data bugs.

| Benefit | Detail |
|---|---|
| Lower latency | Memory reads take microseconds; database or network calls take milliseconds |
| Less load | Fewer queries and computations reach the database and downstream services |
| Higher throughput | The same hardware serves more requests |
| Resilience | Cached data can keep serving during short backend outages |

| Key term | Meaning |
|---|---|
| Cache hit | Requested data found in the cache |
| Cache miss | Not found; data is loaded from the source and usually stored |
| Hit ratio | `hits / (hits + misses)`; the main health metric (aim high for read-heavy data) |
| TTL (time to live) | How long an entry stays valid before expiring |
| Eviction | Removing entries to free memory |
| Invalidation | Removing or updating entries when the source data changes |

> "There are only two hard things in computer science: cache invalidation and naming things." Design the invalidation strategy before adding a cache.

---

## 1. Where Caching Happens (Layers)

```text
Browser cache -> CDN / edge -> Reverse proxy (Nginx) -> Application cache (Redis, in-memory) -> Database cache / buffer pool
```

| Layer | What is cached | Controlled by |
|---|---|---|
| Browser | Static files, GET responses | `Cache-Control`, `ETag` headers |
| CDN / edge | Static assets, public API responses | `Cache-Control` (`s-maxage`), CDN rules |
| Reverse proxy | Full responses | Nginx `proxy_cache`, Varnish |
| Application | Query results, computed objects, sessions | Your code with Redis, Memcached, in-process caches |
| Database | Pages, query plans | Engine internals (buffer pool) |

Cache as close to the user as is safe: an edge hit never reaches your servers at all.

---

## 2. HTTP Caching

### `Cache-Control` directives

| Directive | Meaning |
|---|---|
| `max-age=N` | Fresh for N seconds in any cache (browser or shared) |
| `s-maxage=N` | Like `max-age` but for shared caches (CDN, proxies) only |
| `public` | Any cache may store it |
| `private` | Only the user's browser may store it (personalized data) |
| `no-cache` | May be stored, but must be revalidated with the server before each reuse |
| `no-store` | Never store (sensitive data) |
| `must-revalidate` | Once stale, must revalidate; do not serve stale |
| `immutable` | Will never change during its freshness lifetime (versioned static files) |
| `stale-while-revalidate=N` | Serve stale for N seconds while refreshing in the background |

Note: `no-cache` does **not** mean "do not cache"; `no-store` does.

```http
# Versioned static asset (app.4f9a1c.js)
Cache-Control: public, max-age=31536000, immutable

# Public API list that may be 60 seconds old
Cache-Control: public, max-age=60, stale-while-revalidate=30

# Personalized response
Cache-Control: private, max-age=0, must-revalidate

# Sensitive data
Cache-Control: no-store
```

### Validation with `ETag` and `Last-Modified`

After expiry the client asks "has it changed?". If not, the server answers `304 Not Modified` with no body.

```http
GET /products HTTP/1.1
If-None-Match: "a91f3c"

HTTP/1.1 304 Not Modified
ETag: "a91f3c"
```

```python
import hashlib, json
from fastapi import FastAPI, Request, Response

@app.get("/products")
def list_products(request: Request):
    body = json.dumps(load_products(), sort_keys=True).encode()
    etag = '"' + hashlib.sha256(body).hexdigest()[:16] + '"'
    if request.headers.get("if-none-match") == etag:
        return Response(status_code=304, headers={"ETag": etag})
    return Response(content=body, media_type="application/json",
                    headers={"ETag": etag, "Cache-Control": "public, max-age=60"})
```

### `Vary`

`Vary: Accept-Encoding, Accept-Language` tells caches that the response differs by those request headers, so they store separate versions. Forgetting `Vary` can serve the wrong variant to users.

### Express

```javascript
app.get("/products", (req, res) => {
  res.set("Cache-Control", "public, max-age=60, stale-while-revalidate=30");
  res.json(products);                       // Express adds a weak ETag automatically
});
```

---

## 3. Application Caching Patterns

| Pattern | How it works | Best for |
|---|---|---|
| Cache-aside (lazy loading) | App checks the cache; on a miss loads from the database and stores it | Most common; read-heavy data |
| Read-through | Cache layer itself loads from the source on a miss | Libraries and managed caches that support loaders |
| Write-through | Writes go to cache and database together | Data read immediately after writing; adds write latency |
| Write-behind (write-back) | Write to cache, flush to database asynchronously | Very high write rates; risk of data loss on failure |
| Refresh-ahead | Proactively refresh popular entries before they expire | Hot keys with predictable access |

### Cache-aside with Redis

```python
import json
import random
import redis

r = redis.Redis(decode_responses=True)

def get_product(product_id: int) -> dict | None:
    key = f"product:v1:{product_id}"
    cached = r.get(key)
    if cached is not None:
        return json.loads(cached)                                   # hit ("null" decodes to None)

    product = db.fetch_product(product_id)                          # miss: load from the source of truth
    if product is None:
        r.set(key, "null", ex=60)                                   # negative caching for missing items
        return None
    r.set(key, json.dumps(product), ex=300 + random.randint(0, 60)) # TTL with jitter
    return product


def update_product(product_id: int, data: dict) -> None:
    db.update_product(product_id, data)                             # update the source of truth first
    r.delete(f"product:v1:{product_id}")                            # then invalidate; next read repopulates
```

Rule: **write to the database, then delete the cache entry** (rather than trying to update both), so the cache cannot hold data the database never accepted.

### A reusable decorator

```python
import functools, hashlib, json

def cached(ttl: int = 60, prefix: str = "fn"):
    def decorator(fn):
        @functools.wraps(fn)
        def wrapper(*args, **kwargs):
            raw = json.dumps([args, kwargs], sort_keys=True, default=str)
            key = f"{prefix}:{fn.__name__}:{hashlib.sha256(raw.encode()).hexdigest()[:16]}"
            hit = r.get(key)
            if hit is not None:
                return json.loads(hit)
            result = fn(*args, **kwargs)
            r.set(key, json.dumps(result), ex=ttl)
            return result
        return wrapper
    return decorator

@cached(ttl=120, prefix="stats")
def dashboard_stats(team_id: int):
    return run_expensive_query(team_id)
```

### In-process caches

```python
from functools import lru_cache
from cachetools import TTLCache, cached

@lru_cache(maxsize=1024)                      # no expiry; good for pure functions and static config
def parse_config(name: str): ...

ttl_cache = TTLCache(maxsize=1000, ttl=60)

@cached(ttl_cache)
def get_exchange_rate(currency: str): ...
```

| In-process cache | Distributed cache (Redis, Memcached) |
|---|---|
| Fastest (no network) | Network hop (still sub-millisecond to a few ms) |
| Per process: each worker has its own copy, values diverge | Shared across all workers and servers |
| Lost on restart | Survives app restarts (Redis can persist) |
| Invalidation across servers is hard | Single place to invalidate |
| Good for small, rarely changing, tolerance for staleness | Good for shared state and larger data |

Layering both (small in-process L1 in front of Redis L2) works but multiplies invalidation complexity.

### Node.js with Redis

```javascript
const Redis = require("ioredis");
const redis = new Redis(process.env.REDIS_URL);

const cacheJson = (ttlSeconds) => async (req, res, next) => {
  const key = `http:${req.originalUrl}`;                    // never use for per-user responses without including the user in the key
  const hit = await redis.get(key);
  if (hit) {
    res.set("X-Cache", "HIT");
    return res.type("json").send(hit);
  }
  const send = res.json.bind(res);
  res.json = (body) => {
    redis.set(key, JSON.stringify(body), "EX", ttlSeconds);
    res.set("X-Cache", "MISS");
    return send(body);
  };
  next();
};

app.get("/products", cacheJson(60), listProducts);
```

---

## 4. TTL and Invalidation Strategies

| Strategy | Description | Trade-off |
|---|---|---|
| TTL only | Entries expire after a fixed time | Simple; data can be stale up to the TTL |
| Explicit invalidation on write | Delete or update keys when data changes | Fresh data; you must find every key affected |
| Versioned keys | Include a version in the key (`product:v3:42`, or a per-user version counter) and bump it to invalidate | Cheap bulk invalidation; old keys expire on their own |
| Event-driven invalidation | Publish change events; subscribers clear caches | Works across services; more infrastructure |
| Tag-based | Associate keys with tags and clear by tag | Needs support from the cache library |

Choosing TTLs:

| Data | TTL guidance |
|---|---|
| Static reference data (countries, categories) | Hours to days |
| Product catalog, public content | Minutes to an hour |
| User-specific dashboards | Seconds to minutes |
| Prices, inventory, balances | Very short or do not cache; cache only with explicit invalidation |
| Authorization decisions | Short, and invalidate on role changes |

Add random **jitter** to TTLs so many keys do not expire at the same moment.

---

## 5. Classic Cache Problems

| Problem | What happens | Mitigations |
|---|---|---|
| Cache stampede (thundering herd) | A hot key expires and hundreds of requests all miss and hit the database simultaneously | Lock so only one request rebuilds; serve stale while refreshing; refresh-ahead; jittered TTLs |
| Cache penetration | Requests for keys that never exist bypass the cache every time (often an attack) | Negative caching (short TTL), Bloom filter, input validation |
| Cache avalanche | Many keys expire together or the cache goes down, flooding the database | TTL jitter, replicas or clusters, rate limiting, graceful degradation |
| Stale data | Cache returns outdated values | Shorter TTL, explicit invalidation, versioned keys |
| Inconsistency from races | A read repopulates the cache with old data right after an update invalidated it | Short TTLs as a safety net, versioning, delete after write, accept eventual consistency |
| Hot key | One key receives disproportionate traffic and overloads a cache node | Local replica of the hot value, key splitting |
| Memory growth | Unbounded keys fill memory | TTLs on every key, `maxmemory` with an eviction policy |

Stampede protection with a lock:

```python
import time

def get_with_lock(key: str, loader, ttl: int = 300, wait_attempts: int = 20):
    for _ in range(wait_attempts):
        cached = r.get(key)
        if cached is not None:
            return json.loads(cached)
        if r.set(f"lock:{key}", "1", nx=True, ex=10):                 # only one request wins the lock
            try:
                data = loader()
                r.set(key, json.dumps(data), ex=ttl)
                return data
            finally:
                r.delete(f"lock:{key}")
        time.sleep(0.05)                                              # others wait briefly, then re-check
    return loader()                                                   # fallback if the lock holder is slow
```

---

## 6. Eviction Policies and Redis Configuration

| Policy | Evicts |
|---|---|
| LRU (least recently used) | The entry unused for the longest time |
| LFU (least frequently used) | The entry used the least often |
| FIFO | The oldest inserted entry |
| TTL-based | Entries closest to expiry |
| Random | A random entry |

```text
# redis.conf
maxmemory 512mb
maxmemory-policy allkeys-lru        # evict any key by LRU when full (typical for a pure cache)
# volatile-lru: evict only keys that have a TTL
# noeviction: return errors when full (use when Redis holds data you cannot lose, such as a queue)
```

Useful Redis commands:

| Command | Purpose |
|---|---|
| `SET key value EX 60` | Store with a 60-second TTL |
| `GET key`, `DEL key` | Read, delete |
| `EXISTS`, `TTL key` | Check existence, remaining TTL |
| `INCR key` | Atomic counter |
| `SCAN 0 MATCH product:* COUNT 100` | Iterate keys safely (never use `KEYS *` in production; it blocks the server) |
| `INFO stats` | Hit and miss counters (`keyspace_hits`, `keyspace_misses`) |

---

## 7. What to Cache and What Not To

| Good candidates | Poor candidates |
|---|---|
| Read-heavy, rarely changing data | Highly volatile data needing strict freshness (balances, stock counts) |
| Expensive queries and aggregations | Cheap queries that are already fast |
| Results of slow third-party calls | Per-request unique results (low hit ratio) |
| Rendered fragments, computed reports | Sensitive data without proper isolation |
| Authentication keys (JWKS), config | Data that must be transactionally consistent |

Per-user data: include the user (or tenant) in the cache key, or mark responses `private`; otherwise one user's data can be served to another, a serious security bug.

---

## 8. Measuring a Cache

| Metric | Why |
|---|---|
| Hit ratio | Low ratio means the cache is not helping (bad keys, short TTLs, wrong data) |
| Latency with and without cache | Confirms the benefit |
| Eviction count | High evictions mean the cache is too small |
| Memory usage | Capacity planning |
| Database load before and after | The real objective |

Expose a debug header (`X-Cache: HIT|MISS`) to verify behavior while developing.

---

## Summary

| Question | Short answer |
|---|---|
| What is caching? | Storing computed or fetched results to reuse them instead of repeating expensive work |
| What is cache-aside? | Check the cache first; on a miss load from the database and store it; invalidate on writes |
| `no-cache` vs `no-store`? | `no-cache` allows storing but requires revalidation; `no-store` forbids storing |
| What is a cache stampede? | Many simultaneous misses for an expired hot key overwhelming the database |
| How do you invalidate? | TTL, explicit delete after writes, versioned keys, or events |
| In-process vs Redis? | In-process is fastest but per-worker; Redis is shared across workers and servers |
| Biggest caching risk? | Serving stale or another user's data |
