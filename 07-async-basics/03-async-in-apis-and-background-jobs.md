# 03 - Async in APIs and Background Jobs

This file connects async and concurrency concepts to real API work: choosing `def` vs `async def`, making outbound calls efficiently, and moving slow work out of the request cycle.

---

## 1. `def` vs `async def` in FastAPI

| Route type | Runs on | Use when |
|---|---|---|
| `def` | A worker thread from a thread pool (default limit about 40 threads in AnyIO) | The route uses blocking libraries: sync SQLAlchemy, `requests`, file operations, CPU work of short duration |
| `async def` | The event loop itself | The route awaits async libraries: `httpx`, `asyncpg`, async SQLAlchemy, async Redis |

```python
# Correct: blocking library in a plain def route (FastAPI runs it in a thread pool)
@app.get("/report")
def report():
    rows = db.execute("SELECT ...").fetchall()          # blocking is fine here
    return rows

# Correct: async library in an async route
@app.get("/weather")
async def weather(city: str):
    async with httpx.AsyncClient(timeout=5) as client:
        res = await client.get("https://api.example.com/weather", params={"q": city})
    return res.json()

# WRONG: blocking call inside async def freezes the event loop for every request
@app.get("/bad")
async def bad():
    time.sleep(5)                                       # or requests.get(...), or a sync DB query
    return {"ok": True}
```

If you must call blocking code from an `async def` route:

```python
from fastapi.concurrency import run_in_threadpool

@app.get("/mixed")
async def mixed():
    data = await run_in_threadpool(blocking_function, arg)       # or asyncio.to_thread
    return data
```

When unsure, prefer plain `def`: it is safe with blocking libraries. Use `async def` only when everything awaited inside is truly async.

---

## 2. Efficient Outbound Calls

### Reuse one HTTP client

Creating a client per request wastes connections. Create one at startup and share it.

```python
from contextlib import asynccontextmanager
import httpx
from fastapi import FastAPI, Request

@asynccontextmanager
async def lifespan(app: FastAPI):
    app.state.http = httpx.AsyncClient(timeout=httpx.Timeout(5.0, connect=2.0),
                                       limits=httpx.Limits(max_connections=100, max_keepalive_connections=20))
    yield
    await app.state.http.aclose()                       # graceful shutdown

app = FastAPI(lifespan=lifespan)

@app.get("/profile/{user_id}")
async def profile(user_id: int, request: Request):
    client: httpx.AsyncClient = request.app.state.http
    user, orders, recs = await asyncio.gather(          # three independent calls in parallel
        client.get(f"{USERS}/{user_id}"),
        client.get(f"{ORDERS}?user={user_id}"),
        client.get(f"{RECS}/{user_id}"),
    )
    return {"user": user.json(), "orders": orders.json(), "recommendations": recs.json()}
```

Latency becomes roughly the slowest call instead of the sum of all three.

### Tolerate partial failure

```python
results = await asyncio.gather(fetch_orders(), fetch_recs(), return_exceptions=True)
orders = results[0] if not isinstance(results[0], Exception) else []
recs = results[1] if not isinstance(results[1], Exception) else []
```

Combine with timeouts, retries with backoff, and fallbacks (see `05-validation-errors/02-error-handling.md`).

### Async database access

| Stack | Driver | Notes |
|---|---|---|
| PostgreSQL | `asyncpg`, `psycopg` (async mode) | With SQLAlchemy `create_async_engine("postgresql+asyncpg://...")` |
| SQLite | `aiosqlite` | Development and tests |
| MongoDB | `motor` (async) | |
| Redis | `redis.asyncio` | |

```python
from sqlalchemy.ext.asyncio import AsyncSession, async_sessionmaker, create_async_engine
from sqlalchemy import select

engine = create_async_engine("postgresql+asyncpg://user:pass@localhost/app", pool_size=10)
SessionLocal = async_sessionmaker(engine, expire_on_commit=False)

async def get_db():
    async with SessionLocal() as session:
        yield session

@app.get("/users/{user_id}")
async def get_user(user_id: int, db: AsyncSession = Depends(get_db)):
    user = (await db.execute(select(User).where(User.id == user_id))).scalar_one_or_none()
    if user is None:
        raise HTTPException(404, "User not found")
    return user
```

Async ORMs cannot lazy-load relationships implicitly (no hidden `await`), so load needed relations explicitly with `selectinload` or `joinedload`.

---

## 3. Flask and Async

Flask is WSGI-based. Since Flask 2.0, `async def` views are supported (install `flask[async]`), but each request still occupies a worker thread while the coroutine runs in its own event loop, so you do not get the high concurrency of an ASGI framework.

| Need | Recommendation |
|---|---|
| Occasional async call inside a Flask view | `async def` view works |
| Large numbers of concurrent I/O-bound requests | Prefer FastAPI, Quart (async Flask-like), or Node |
| Scale a Flask app | More workers or threads (Gunicorn), push slow work to a queue |

---

## 4. Express and the Event Loop

Node handles concurrent I/O well, but only if the event loop is never blocked.

```javascript
// WRONG: blocks the whole server while hashing
app.post("/hash", (req, res) => {
  const hash = crypto.pbkdf2Sync(req.body.pw, salt, 1_000_000, 64, "sha512");
  res.json({ hash: hash.toString("hex") });
});

// Better: async version runs in the libuv thread pool
app.post("/hash", async (req, res) => {
  const hash = await util.promisify(crypto.pbkdf2)(req.body.pw, salt, 1_000_000, 64, "sha512");
  res.json({ hash: hash.toString("hex") });
});
```

| Blocking pattern in Node | Alternative |
|---|---|
| `fs.readFileSync`, `*Sync` functions in handlers | Promise-based `fs.promises`, streams |
| Large `JSON.parse` / `JSON.stringify` | Streaming parsers, pagination |
| Heavy loops and CPU work | `worker_threads`, job queue |
| Catastrophic regex | Simplify the pattern, limit input size |

Detect loop blockage by monitoring event loop lag (`perf_hooks.monitorEventLoopDelay`).

---

## 5. Background Work: Choosing the Mechanism

Some work should not make the client wait: sending emails, generating reports, resizing images, calling slow third parties, webhooks.

| Mechanism | Survives restart? | Retries | Scales across servers | Best for |
|---|---|---|---|---|
| FastAPI `BackgroundTasks` | No | No | No | Quick, non-critical follow-ups (a log entry, a short email) |
| `asyncio.create_task` | No | No | No | Fire-and-forget within one process; risky |
| Task queue (Celery, RQ, Arq, Dramatiq, BullMQ in Node) | Yes (broker persists) | Yes | Yes | Anything important, slow, or retry-worthy |
| Scheduler (cron, Celery beat, APScheduler) | Depends | Depends | Depends | Periodic jobs |
| Message broker and consumers (Kafka, RabbitMQ, SQS) | Yes | Yes | Yes | Event-driven architectures and service integration |

### FastAPI BackgroundTasks (lightweight)

```python
from fastapi import BackgroundTasks

def send_welcome_email(email: str):
    ...

@app.post("/users", status_code=201)
def register(payload: UserCreate, tasks: BackgroundTasks):
    user = create_user(payload)
    tasks.add_task(send_welcome_email, user.email)       # runs after the response is sent
    return {"id": user.id}
```

If the process crashes or restarts, the task is lost. Do not use it for payments, order fulfillment, or anything that must complete.

### Task queue with Celery and Redis

```python
# tasks.py
from celery import Celery

celery_app = Celery("tasks", broker="redis://localhost:6379/0", backend="redis://localhost:6379/1")

@celery_app.task(bind=True, autoretry_for=(ConnectionError,), retry_backoff=True, retry_kwargs={"max_retries": 5})
def generate_report(self, user_id: int) -> str:
    path = build_report(user_id)                          # slow work
    return path
```

```python
# API
@app.post("/reports", status_code=202)
def request_report(user=Depends(get_current_user)):
    task = generate_report.delay(user.id)                 # enqueue and return immediately
    return {"task_id": task.id, "status_url": f"/reports/{task.id}"}

@app.get("/reports/{task_id}")
def report_status(task_id: str):
    result = celery_app.AsyncResult(task_id)
    return {"status": result.status, "result": result.result if result.successful() else None}
```

```bash
celery -A tasks worker --loglevel=info --concurrency=4        # run worker processes separately from the API
```

### The 202 Accepted pattern

```text
1. Client:  POST /reports
2. Server:  enqueue job, respond 202 Accepted with Location: /reports/{id}
3. Worker:  processes the job in the background, stores the result
4. Client:  polls GET /reports/{id} (or receives a webhook / WebSocket / SSE notification)
5. Server:  returns status: pending | running | succeeded | failed (with result URL or error)
```

### Making jobs reliable

| Principle | Detail |
|---|---|
| Idempotent jobs | Running a job twice must not duplicate effects; use idempotency keys or check state first |
| Retries with backoff | Transient errors should retry; poison messages go to a dead-letter queue after max attempts |
| Pass IDs, not objects | Send `user_id`, load fresh data in the worker; payloads stay small and current |
| Time limits | Set per-task time limits so stuck jobs do not hold workers |
| Visibility | Log task IDs, durations, failures; monitor queue length |
| Enqueue after commit | Queue the job only after the database transaction commits, or use the outbox pattern, so workers never see missing rows |
| Separate worker scaling | Scale workers independently of the API |

### Scheduled jobs

```python
# Celery beat schedule
celery_app.conf.beat_schedule = {
    "nightly-cleanup": {"task": "tasks.cleanup_expired_sessions", "schedule": 60 * 60 * 24},
}
```

In multi-instance deployments ensure only **one** scheduler runs (or use a lock), otherwise each instance fires the job.

---

## 6. Streaming and Real-Time (Overview)

| Technique | Use case | Notes |
|---|---|---|
| Server-Sent Events (SSE) | One-way server push: progress updates, notifications, LLM token streaming | Plain HTTP, auto-reconnect, simple |
| WebSockets | Two-way real-time: chat, collaborative editing | Stateful connections; scale with sticky routing or a pub/sub backend (Redis) |
| Long polling | Fallback for push | Simple but less efficient |
| Webhooks | Server-to-server event callbacks | Verify signatures, make handlers idempotent |

```python
from fastapi.responses import StreamingResponse

async def event_stream():
    for i in range(5):
        yield f"data: step {i}\n\n"
        await asyncio.sleep(1)

@app.get("/progress")
async def progress():
    return StreamingResponse(event_stream(), media_type="text/event-stream")
```

---

## 7. Common Pitfalls

| Pitfall | Consequence | Fix |
|---|---|---|
| Blocking call inside `async def` route | All requests stall | `def` route, `to_thread`, or async library |
| New HTTP client for every request | Slow, exhausts sockets | Shared client created in lifespan |
| Sequential awaits for independent calls | High latency | `gather` / `Promise.all` |
| No timeouts on outbound calls | Requests hang, resources pile up | Timeouts everywhere |
| Unbounded concurrency | Overwhelms downstream services | Semaphores, pool limits |
| Using `BackgroundTasks` for critical work | Lost on crash or deploy | Durable task queue |
| Non-idempotent retried jobs | Duplicate emails or charges | Idempotency keys |
| In-memory job or session state with several workers | Inconsistent behavior | Redis or database |
| Long synchronous work in Node handlers | Entire server freezes | Worker threads or queue |
| Pool sizes ignoring worker count | Database connection exhaustion | `workers x pool_size` below the database limit |
| Graceful shutdown ignored | Dropped requests and jobs during deploys | Handle SIGTERM, drain in-flight work, close clients in lifespan |

---

## Summary

| Question | Short answer |
|---|---|
| `def` or `async def` in FastAPI? | `async def` only when everything awaited is async; use `def` for blocking libraries |
| How to speed up an endpoint calling three services? | Call them concurrently with `gather` using a shared async client and timeouts |
| What is wrong with `time.sleep` in an async route? | It blocks the event loop and freezes all requests |
| `BackgroundTasks` vs Celery? | `BackgroundTasks` is in-process and lost on crash; Celery is durable, retryable, and scalable |
| What is the 202 pattern? | Accept the request, enqueue the work, return a status URL the client polls |
| How keep background jobs safe? | Idempotent, retried with backoff, small ID payloads, time limits, monitoring |
