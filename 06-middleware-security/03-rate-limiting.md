# 03 - Rate Limiting

**Rate limiting** restricts how many requests a client may make in a given time window. It protects the service from overload and abuse, keeps usage fair among clients, and limits the damage of brute-force and scraping attacks.

| Goal | Example |
|---|---|
| Protect availability | A buggy client in a retry loop cannot take down the API |
| Stop brute force | 5 login attempts per minute per account or IP |
| Fair usage | Each API key gets 1,000 requests per hour |
| Control cost | Expensive endpoints (search, AI calls, exports) get tighter limits |
| Monetization | Free tier vs paid tier quotas |

Related terms:

| Term | Meaning |
|---|---|
| Rate limiting | Cap on requests per time window; excess requests are rejected with `429` |
| Throttling | Slowing requests down (queueing or delaying) instead of rejecting |
| Quota | Longer-term allowance (per day or month) |
| Backoff | Client waiting progressively longer between retries |

---

## 1. Response Contract

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 30
X-RateLimit-Limit: 100
X-RateLimit-Remaining: 0
X-RateLimit-Reset: 1761552060
Content-Type: application/json

{"error": {"code": "RATE_LIMITED", "message": "Too many requests. Retry in 30 seconds."}}
```

| Header | Meaning |
|---|---|
| `429 Too Many Requests` | Status for exceeded limits |
| `Retry-After` | Seconds (or a date) after which to retry |
| `X-RateLimit-Limit` | Allowed requests per window |
| `X-RateLimit-Remaining` | Requests left in the current window |
| `X-RateLimit-Reset` | When the window resets (epoch seconds) |

Send the limit headers on successful responses too, so well-behaved clients can pace themselves. (An IETF draft standardizes `RateLimit-*` headers; many APIs still use the `X-RateLimit-*` form.)

---

## 2. Algorithms

| Algorithm | How it works | Pros | Cons |
|---|---|---|---|
| Fixed window | Count requests per fixed interval (for example per calendar minute); reset at the boundary | Simple, cheap | Burst at boundaries: 100 requests at 12:00:59 plus 100 at 12:01:00 gives 200 in two seconds |
| Sliding window log | Store the timestamp of each request; count those within the last N seconds | Exact | Memory heavy for high limits |
| Sliding window counter | Weight the previous window's count by overlap and add the current count | Good accuracy, low memory | Approximation |
| Token bucket | Bucket refills at a steady rate up to a capacity; each request consumes a token | Allows controlled bursts, widely used | Two parameters to tune |
| Leaky bucket | Requests enter a queue processed at a constant rate | Smooth, constant output rate | Adds latency, bursts are queued or dropped |

Token bucket in practice: rate 10 tokens per second, capacity 20. A client can burst 20 requests at once, then sustain 10 per second.

### Token bucket implementation (single process)

```python
import threading
import time


class TokenBucket:
    def __init__(self, rate_per_sec: float, capacity: int):
        self.rate = rate_per_sec
        self.capacity = capacity
        self.tokens = float(capacity)
        self.updated = time.monotonic()
        self.lock = threading.Lock()

    def allow(self, cost: int = 1) -> bool:
        with self.lock:
            now = time.monotonic()
            self.tokens = min(self.capacity, self.tokens + (now - self.updated) * self.rate)
            self.updated = now
            if self.tokens >= cost:
                self.tokens -= cost
                return True
            return False


buckets: dict[str, TokenBucket] = {}

def check(key: str) -> bool:
    bucket = buckets.setdefault(key, TokenBucket(rate_per_sec=5, capacity=10))
    return bucket.allow()
```

This works only inside one process. With multiple workers or servers, each has its own counters, so the effective limit multiplies. Use a shared store such as Redis.

---

## 3. Distributed Rate Limiting with Redis

### Fixed window with `INCR`

```python
import time
import redis

r = redis.Redis(decode_responses=True)

def allow_fixed_window(key: str, limit: int, window_seconds: int) -> tuple[bool, int]:
    bucket = int(time.time() // window_seconds)
    redis_key = f"rl:{key}:{bucket}"
    pipe = r.pipeline()
    pipe.incr(redis_key)
    pipe.expire(redis_key, window_seconds)
    count, _ = pipe.execute()
    return count <= limit, max(0, limit - count)
```

`INCR` is atomic, so concurrent requests are counted correctly.

### Sliding window log with a sorted set

```python
def allow_sliding_window(key: str, limit: int, window_seconds: int) -> bool:
    now = time.time()
    redis_key = f"rl:sw:{key}"
    pipe = r.pipeline()
    pipe.zremrangebyscore(redis_key, 0, now - window_seconds)    # drop old entries
    pipe.zadd(redis_key, {f"{now}:{id(object())}": now})          # record this request
    pipe.zcard(redis_key)
    pipe.expire(redis_key, window_seconds)
    _, _, count, _ = pipe.execute()
    return count <= limit
```

For strict atomic multi-step logic (token bucket), run the steps in a **Lua script** so no other client interleaves.

---

## 4. FastAPI

### Dependency-based limiter

```python
from fastapi import Depends, FastAPI, HTTPException, Request

app = FastAPI()

def rate_limit(limit: int, window: int = 60):
    def dependency(request: Request):
        identity = getattr(request.state, "user_id", None) or request.client.host
        allowed, remaining = allow_fixed_window(f"{request.url.path}:{identity}", limit, window)
        request.state.rate_remaining = remaining
        if not allowed:
            raise HTTPException(status_code=429, detail="Too many requests",
                                headers={"Retry-After": str(window)})
    return dependency


@app.post("/auth/login", dependencies=[Depends(rate_limit(limit=5, window=60))])     # strict
def login(): ...

@app.get("/search", dependencies=[Depends(rate_limit(limit=30, window=60))])         # moderate
def search(): ...
```

### SlowAPI library

```python
from slowapi import Limiter, _rate_limit_exceeded_handler
from slowapi.errors import RateLimitExceeded
from slowapi.util import get_remote_address

limiter = Limiter(key_func=get_remote_address, default_limits=["100/minute"],
                  storage_uri="redis://localhost:6379")
app.state.limiter = limiter
app.add_exception_handler(RateLimitExceeded, _rate_limit_exceeded_handler)

@app.get("/search")
@limiter.limit("10/minute")
def search(request: Request):          # the endpoint must accept `request`
    ...
```

## 5. Flask (Flask-Limiter)

```python
from flask import Flask
from flask_limiter import Limiter
from flask_limiter.util import get_remote_address

app = Flask(__name__)
limiter = Limiter(get_remote_address, app=app,
                  default_limits=["200 per day", "50 per hour"],
                  storage_uri="redis://localhost:6379")

@app.post("/login")
@limiter.limit("5 per minute")
def login(): ...
```

## 6. Express (express-rate-limit)

```javascript
const rateLimit = require("express-rate-limit");

const apiLimiter = rateLimit({
  windowMs: 60 * 1000,
  limit: 100,                                  // `max` in older versions
  standardHeaders: true,                       // RateLimit-* headers
  legacyHeaders: false,
  message: { error: { code: "RATE_LIMITED", message: "Too many requests" } },
});

const loginLimiter = rateLimit({ windowMs: 15 * 60 * 1000, limit: 10, skipSuccessfulRequests: true });

app.use("/api", apiLimiter);
app.post("/auth/login", loginLimiter, loginHandler);
```

For multiple instances use a shared store (for example `rate-limit-redis`).

---

## 7. Design Decisions

### What to key the limit on

| Key | Pros | Cons |
|---|---|---|
| IP address | Works before authentication | Many users share an IP (NAT, offices); attackers rotate IPs |
| User ID | Fair per account | Only after authentication |
| API key | Natural for developer APIs and plans | Leaked keys are used by others |
| Composite (IP + account for login) | Stops credential stuffing from one IP and attacks on one account | More complexity |

### Per-endpoint limits

| Endpoint type | Suggested approach |
|---|---|
| Login, password reset, OTP | Very strict, short windows, per IP and per account |
| Read endpoints | Generous limits |
| Write endpoints | Moderate |
| Expensive operations (reports, AI, search) | Tight limits and queueing |
| Health checks | Exempt (or separate) |

### Behind proxies and load balancers

`request.client.host` is the proxy's IP unless you configure trusted proxy headers.

| Rule | Detail |
|---|---|
| Use `X-Forwarded-For` only from trusted proxies | Otherwise clients can spoof it to dodge limits |
| FastAPI/Uvicorn | `--proxy-headers --forwarded-allow-ips <proxy ip>` |
| Express | `app.set("trust proxy", <hops or ip>)` |
| Flask | `ProxyFix(app.wsgi_app, x_for=1)` |

### Where to enforce

| Layer | Examples | Strength |
|---|---|---|
| Edge / CDN / WAF | Cloudflare, AWS WAF | Blocks floods before they reach you |
| API gateway / reverse proxy | Nginx `limit_req`, Kong, API Gateway | Central, language-independent |
| Application | Middleware or dependency | Business-aware limits (per user, per plan) |

Use layers together: coarse limits at the edge, fine-grained limits in the app.

Nginx example:

```nginx
limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;

location /api/ {
    limit_req zone=api burst=20 nodelay;
    limit_req_status 429;
    proxy_pass http://backend;
}
```

### Failure behavior

If Redis is unavailable, decide explicitly: **fail open** (allow requests, risk abuse) or **fail closed** (reject requests, risk outage). Most public APIs fail open with alerting; sensitive endpoints such as login may fail closed or fall back to a local in-memory limiter.

---

## 8. Client-Side Handling

Well-behaved clients respect `Retry-After` and use exponential backoff with jitter.

```python
import random, time, requests

def get_with_backoff(url, attempts=5):
    for attempt in range(attempts):
        res = requests.get(url, timeout=10)
        if res.status_code != 429:
            return res
        wait = float(res.headers.get("Retry-After", 2 ** attempt)) + random.uniform(0, 0.5)
        time.sleep(wait)
    raise RuntimeError("Rate limited too many times")
```

---

## 9. Rate Limiting vs Related Defenses

| Problem | Rate limiting alone? | Also needed |
|---|---|---|
| Credential stuffing and brute force | Helps | MFA, breached-password checks, account lockout with care |
| Scraping | Helps | Authentication, bot detection |
| DDoS (large distributed floods) | Not enough | CDN, WAF, upstream DDoS protection |
| Expensive-query abuse | Helps | Query cost limits, pagination caps, timeouts |
| Resource exhaustion by large payloads | No | Body size limits, timeouts |

---

## Summary

| Question | Short answer |
|---|---|
| What is rate limiting? | Capping requests per client per time window and rejecting extras with `429` |
| Fixed window vs token bucket? | Fixed window is simple but allows boundary bursts; token bucket allows controlled bursts with a steady refill rate |
| How in a multi-server setup? | Shared counters in Redis with atomic operations (`INCR`, Lua scripts) |
| What headers? | `429`, `Retry-After`, and `X-RateLimit-*` |
| What to key on? | IP before authentication, user or API key after; composite for login |
| What if Redis is down? | Choose fail-open or fail-closed deliberately and alert |
