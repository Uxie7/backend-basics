# 04 - Interview Q&A: Async and Concurrency

---

## 1. Fundamentals

| # | Question | Answer |
|---|---|---|
| 1 | Synchronous vs asynchronous? | Synchronous code waits for each operation to finish before continuing; asynchronous code starts an operation and continues, handling the result when it is ready. |
| 2 | Blocking vs non-blocking? | A blocking call holds the thread until completion; a non-blocking call returns immediately and signals completion later. |
| 3 | Concurrency vs parallelism? | Concurrency is overlapping progress on multiple tasks (possibly on one core); parallelism is executing tasks at the same instant on multiple cores. |
| 4 | I/O-bound vs CPU-bound? | I/O-bound tasks spend time waiting for network, disk, or databases; CPU-bound tasks spend time computing. Async helps the former only. |
| 5 | What is the event loop? | A scheduler that runs ready tasks and resumes each suspended task when the I/O it awaits completes. |
| 6 | What does `await` do? | It suspends the current coroutine until the awaited operation completes and lets the event loop run other tasks meanwhile. |
| 7 | What does calling an `async def` function without `await` do? | It returns a coroutine object that never runs (Python warns "coroutine was never awaited"); in JavaScript it returns a pending Promise. |
| 8 | Why doesn't async speed up CPU-bound code? | Only one task runs at a time on the loop's thread; CPU work occupies it and blocks the others. |

---

## 2. Python

| # | Question | Answer |
|---|---|---|
| 9 | What is the GIL? | A lock in CPython permitting one thread to execute Python bytecode at a time, so threads do not speed up CPU-bound Python code. |
| 10 | Threads vs processes vs asyncio in Python? | Threads for blocking I/O with sync libraries, processes for CPU-bound parallelism, asyncio for very many concurrent I/O waits with async libraries. |
| 11 | `asyncio.gather` vs `create_task`? | `gather` runs several awaitables and collects results in order; `create_task` schedules one in the background and returns a handle to await later. |
| 12 | What is `TaskGroup`? | Python 3.11+ structured concurrency: waits for all tasks and cancels the others if one fails, raising an `ExceptionGroup`. |
| 13 | How do you add a timeout? | `async with asyncio.timeout(n)` (3.11+) or `asyncio.wait_for(coro, n)`. |
| 14 | How do you limit concurrency? | `asyncio.Semaphore` around the operation, or batching. |
| 15 | How do you run blocking code from async code? | `asyncio.to_thread(fn, ...)` or `loop.run_in_executor`; use a process pool for CPU-bound work. |
| 16 | Why is `time.sleep` bad in async code? | It blocks the thread running the loop, freezing every other task; use `await asyncio.sleep`. |
| 17 | Why is `requests.get` bad inside `async def`? | It is a blocking call; use `httpx.AsyncClient` or `aiohttp`, or wrap it in `to_thread`. |
| 18 | What happens if you create a task and drop the reference? | It may be garbage-collected before finishing; keep references (a set or `TaskGroup`). |
| 19 | How should `CancelledError` be handled? | Clean up with `try/finally` and re-raise rather than swallowing it. |
| 20 | `multiprocessing` caveats? | Arguments and results are pickled, startup is costly, and the entry point needs the `if __name__ == "__main__"` guard. |

---

## 3. JavaScript

| # | Question | Answer |
|---|---|---|
| 21 | Is JavaScript single-threaded? | JavaScript code runs on one thread with an event loop; I/O is handled by the runtime (and libuv's thread pool in Node), and `worker_threads` provide extra threads. |
| 22 | Microtasks vs macrotasks? | Microtasks (Promise callbacks, code after `await`) run to completion after the current task, before the next macrotask (`setTimeout`, I/O callbacks). |
| 23 | `Promise.all` vs `allSettled` vs `race` vs `any`? | `all`: all results, rejects on first failure. `allSettled`: waits for all and reports each outcome. `race`: first settled. `any`: first fulfilled. |
| 24 | Why does `forEach(async ...)` not wait? | `forEach` ignores returned promises; use `for...of` for sequence or `Promise.all(map(...))` for parallel. |
| 25 | How do you run async calls in parallel? | Start them without awaiting individually and `await Promise.all([...])`. |
| 26 | What happens on an unhandled promise rejection? | Node 15+ terminates the process by default; always handle rejections. |
| 27 | How do you cancel a `fetch`? | `AbortController` and pass its `signal`. |
| 28 | What blocks the Node event loop? | Synchronous CPU work, `*Sync` file and crypto calls, huge JSON parsing, catastrophic regex. |
| 29 | How do you use multiple cores in Node? | `cluster` or multiple processes behind a load balancer, and `worker_threads` for CPU-heavy tasks. |

Output prediction:

```javascript
console.log("A");
setTimeout(() => console.log("B"), 0);
Promise.resolve().then(() => console.log("C"));
(async () => { console.log("D"); await null; console.log("E"); })();
console.log("F");
```

Answer: `A D F C E B`. Synchronous code first (`A`, `D`, `F`), then microtasks in order (`C`, then the continuation after `await`, `E`), then the timer (`B`).

---

## 4. Concurrency Problems

| # | Question | Answer |
|---|---|---|
| 30 | What is a race condition? | The outcome depends on the timing of concurrent operations on shared state, such as two tasks doing read-modify-write on a counter. |
| 31 | How do you prevent races? | Locks, atomic operations (database `UPDATE x = x + 1`, Redis `INCR`), queues, immutability, or avoiding shared state. |
| 32 | Can race conditions occur in asyncio? | Yes, whenever state is checked, an `await` yields control, and the state is then modified; use `asyncio.Lock` or atomic database operations. |
| 33 | What is a deadlock and how do you avoid it? | Tasks wait on each other's locks in a cycle; acquire locks in a consistent order, hold them briefly, and use timeouts. |
| 34 | What is backpressure? | Slowing producers when consumers cannot keep up, for example with a bounded queue. |
| 35 | What is the producer-consumer pattern? | Producers put work on a queue and consumers take it, decoupling the rates at which they run. |
| 36 | What is thread safety? | Code that behaves correctly when called from multiple threads simultaneously, typically through locks, immutability, or atomic operations. |
| 37 | Why is in-process state unreliable with multiple workers? | Each worker process has separate memory, so caches, counters, and sessions diverge; use Redis or the database. |
| 38 | What is starvation? | A task never gets the resource or CPU time it needs because others keep taking it. |

---

## 5. Async in APIs

| # | Question | Answer |
|---|---|---|
| 39 | `def` vs `async def` in FastAPI? | `def` routes run in a thread pool and suit blocking libraries; `async def` runs on the event loop and requires async libraries throughout. |
| 40 | What happens if you call blocking code in an `async def` route? | The event loop blocks and all requests stall until it returns. |
| 41 | How do you speed up an endpoint that calls three services? | Share one async client, call them concurrently with `gather`, set timeouts, and handle partial failure. |
| 42 | Why reuse an HTTP client? | Connection pooling and keep-alive avoid repeated TCP and TLS handshakes. |
| 43 | When use `BackgroundTasks` vs Celery? | `BackgroundTasks` for quick non-critical follow-ups in the same process; Celery or another durable queue for important, slow, or retryable jobs. |
| 44 | Explain the 202 Accepted pattern. | Enqueue the work, return `202` with a status URL, let a worker process it, and let the client poll or receive a notification. |
| 45 | How do you make background jobs reliable? | Idempotency, retries with backoff and a dead-letter queue, small ID-only payloads, time limits, monitoring, and enqueue after the transaction commits. |
| 46 | How does async work in Flask? | Flask supports `async def` views, but WSGI still dedicates a worker thread per request, so concurrency is limited compared with ASGI frameworks. |
| 47 | How should database pools be sized with multiple workers? | `workers x pool_size` (plus overflow) must remain below the database connection limit. |
| 48 | What is graceful shutdown? | On SIGTERM, stop accepting new requests, finish in-flight work, and close clients and pools before exiting. |

---

## 6. Scenario Questions

| # | Scenario | Good answer |
|---|---|---|
| 49 | An async FastAPI endpoint becomes slow under light load. | Look for blocking calls in `async def` routes (sync DB driver, `requests`, `time.sleep`, CPU work); switch to async libraries, plain `def`, or `to_thread`. |
| 50 | An endpoint generating a PDF takes 40 seconds and times out. | Return `202`, enqueue the job in a worker, store the result, and let the client poll or receive a webhook; make the job idempotent. |
| 51 | Counters are inconsistent when running four Uvicorn workers. | The counter lives in per-process memory; move it to Redis (`INCR`) or the database. |
| 52 | You must fetch 5,000 URLs. | Use an async client with a semaphore (for example 50 concurrent), timeouts, retries with backoff, and process results incrementally. |
| 53 | The Node API freezes when one user requests a large export. | A CPU-heavy synchronous task blocks the event loop; offload to a worker thread or job queue and stream results. |
| 54 | A scheduled cleanup job runs four times at midnight. | Each of four instances runs its own scheduler; run a single scheduler or use a distributed lock. |
| 55 | Emails are lost when the service redeploys. | They were sent with in-process background tasks; use a durable queue with retries. |

---

## 7. Live-Coding Prompts

| Prompt | Target time |
|---|---|
| Fetch five URLs concurrently with `asyncio.gather` and a timeout | 10 minutes |
| Limit concurrency to 10 with a semaphore across 100 requests | 10 minutes |
| Implement a producer-consumer pipeline with `asyncio.Queue` | 15 minutes |
| Fix a counter race with `threading.Lock`, then with an atomic DB or Redis operation | 10 minutes |
| Convert sequential awaits to parallel in JavaScript with `Promise.all` | 5 minutes |
| Add a Celery task and a status endpoint using the 202 pattern | 15 minutes |

Starter skeleton to practice:

```python
import asyncio, httpx

async def fetch_all(urls, limit=10):
    sem = asyncio.Semaphore(limit)
    async with httpx.AsyncClient(timeout=5) as client:
        async def one(url):
            async with sem:
                try:
                    r = await client.get(url)
                    return url, r.status_code
                except httpx.HTTPError as e:
                    return url, str(e)
        return await asyncio.gather(*(one(u) for u in urls))

# asyncio.run(fetch_all(["https://example.com"] * 50))
```
