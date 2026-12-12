# 01 - Async and Await

Asynchronous programming lets a program start a slow operation (network call, database query, file read) and do other work while waiting, instead of sitting idle. It is the foundation of high-throughput API servers.

---

## 1. Core Concepts

| Term | Meaning |
|---|---|
| Synchronous | Each step finishes before the next begins; the caller waits |
| Asynchronous | A step is started and the program continues; the result arrives later |
| Blocking | A call that holds the thread until it completes (`time.sleep`, `requests.get`) |
| Non-blocking | A call that returns control immediately and signals completion later |
| I/O-bound work | Time is spent waiting on external resources (network, disk, database) |
| CPU-bound work | Time is spent computing (image processing, hashing, ML inference) |
| Event loop | A scheduler that runs tasks and resumes each one when what it awaits is ready |
| Coroutine / Promise | An object representing work that will complete later |

Async helps with **I/O-bound** work. It does **not** speed up CPU-bound work, because only one task runs at a time on the loop.

### Analogy

A waiter who takes one order, waits at the kitchen until it is ready, and only then serves the next table is synchronous. A waiter who submits an order and goes to take other orders while the kitchen cooks is asynchronous: same single waiter, far more tables served.

### Why it matters for APIs

Typical request: 2 ms of CPU and 200 ms waiting on a database or another service. A synchronous worker handles about 5 requests per second per worker. An async worker can have hundreds of requests waiting simultaneously on one thread.

---

## 2. Python: asyncio

### Basics

```python
import asyncio
import time


async def fetch(name: str, delay: float) -> str:
    await asyncio.sleep(delay)              # yields control to the event loop while waiting
    return f"{name} done"


async def main():
    start = time.perf_counter()

    # Sequential: total is about 3 seconds
    a = await fetch("a", 1)
    b = await fetch("b", 1)
    c = await fetch("c", 1)

    print(f"sequential: {time.perf_counter() - start:.1f}s")

    # Concurrent: total is about 1 second
    start = time.perf_counter()
    results = await asyncio.gather(fetch("a", 1), fetch("b", 1), fetch("c", 1))
    print(results, f"concurrent: {time.perf_counter() - start:.1f}s")


asyncio.run(main())                          # starts the event loop; call once at the top level
```

| Keyword / function | Meaning |
|---|---|
| `async def` | Defines a coroutine function; calling it returns a coroutine object and does **not** run it |
| `await` | Suspend this coroutine until the awaited one finishes; only allowed inside `async def` |
| `asyncio.run(main())` | Entry point that creates and runs the event loop |
| `asyncio.gather(*coros)` | Run several awaitables concurrently and collect results in order |
| `asyncio.create_task(coro)` | Schedule a coroutine to run in the background |
| `asyncio.TaskGroup` (3.11+) | Structured concurrency: wait for all tasks, cancel the rest if one fails |
| `asyncio.timeout()` / `wait_for` | Limit how long to wait |
| `asyncio.Semaphore` | Limit concurrent operations |
| `asyncio.to_thread(fn, ...)` | Run blocking code in a thread without blocking the loop |

### Tasks and TaskGroup

```python
async def main():
    # create_task starts running immediately in the background
    task = asyncio.create_task(fetch("bg", 2))
    print("doing other work")
    result = await task                                   # wait for it when needed

    # Structured concurrency (Python 3.11+)
    async with asyncio.TaskGroup() as tg:
        t1 = tg.create_task(fetch("a", 1))
        t2 = tg.create_task(fetch("b", 2))
    print(t1.result(), t2.result())                       # both done when the block exits
```

Keep a reference to tasks created with `create_task`; an unreferenced task can be garbage-collected before it finishes.

### Error handling with `gather`

```python
results = await asyncio.gather(fetch_a(), fetch_b(), return_exceptions=True)
for r in results:
    if isinstance(r, Exception):
        log.warning("one call failed: %s", r)
```

| `gather` setting | Behavior |
|---|---|
| Default | First exception propagates; other tasks keep running (not cancelled automatically) |
| `return_exceptions=True` | Exceptions are returned as values; all results collected |

`TaskGroup` is usually safer: if one task fails, the others are cancelled and the errors are raised together as an `ExceptionGroup`.

### Timeouts and cancellation

```python
try:
    async with asyncio.timeout(2):                        # Python 3.11+
        data = await slow_call()
except TimeoutError:
    data = None

# Older style
result = await asyncio.wait_for(slow_call(), timeout=2)   # raises asyncio.TimeoutError

# Cancellation
task = asyncio.create_task(slow_call())
task.cancel()
try:
    await task
except asyncio.CancelledError:
    pass                                                  # clean up and, in general, re-raise
```

### Limiting concurrency with a semaphore

Launching 10,000 requests at once will overwhelm a server or exhaust sockets. Bound concurrency:

```python
import httpx

sem = asyncio.Semaphore(20)                               # at most 20 requests in flight


async def fetch_url(client: httpx.AsyncClient, url: str):
    async with sem:
        res = await client.get(url, timeout=5)
        return res.status_code


async def main(urls):
    async with httpx.AsyncClient() as client:
        return await asyncio.gather(*(fetch_url(client, u) for u in urls))
```

### Async context managers, iterators, generators

```python
async with session.begin():                               # async with: async setup and cleanup
    ...

async for row in stream_rows():                           # async for: consume an async iterator
    process(row)

async def ticker(n):
    for i in range(n):
        await asyncio.sleep(1)
        yield i                                           # async generator
```

### Running blocking code without freezing the loop

```python
import asyncio, hashlib

def hash_big_file(path):                                  # blocking function
    ...

async def handler():
    digest = await asyncio.to_thread(hash_big_file, "big.bin")   # runs in a worker thread
```

For CPU-heavy work use a process pool instead:

```python
loop = asyncio.get_running_loop()
with concurrent.futures.ProcessPoolExecutor() as pool:
    result = await loop.run_in_executor(pool, cpu_heavy, data)
```

### Common Python mistakes

| Mistake | Effect | Fix |
|---|---|---|
| Forgetting `await` | Coroutine object returned, never run; warning "coroutine was never awaited" | Add `await` |
| `time.sleep()` inside async code | Freezes the whole event loop | `await asyncio.sleep()` |
| `requests.get()` inside `async def` | Blocks the loop for every request | Use `httpx.AsyncClient` / `aiohttp`, or `to_thread` |
| Calling `asyncio.run()` inside a running loop (Jupyter, FastAPI) | `RuntimeError` | Use `await` directly |
| Awaiting in a loop when calls are independent | Sequential, slow | `gather` or `TaskGroup` |
| Unbounded `gather` over huge lists | Resource exhaustion | Semaphore or batching |
| CPU-heavy work in coroutines | Loop is blocked, latency spikes for everyone | Process pool or separate worker |
| Swallowing `CancelledError` | Task cannot be cancelled properly | Re-raise after cleanup |

---

## 3. JavaScript: Promises and async/await

JavaScript runs on a single thread with an event loop. Asynchronous APIs return **Promises**; `async`/`await` is syntax over them.

### Evolution

```javascript
// 1. Callbacks (nesting leads to "callback hell")
getUser(id, (err, user) => {
  if (err) return handle(err);
  getOrders(user.id, (err, orders) => { /* ... */ });
});

// 2. Promises
getUser(id).then((user) => getOrders(user.id)).then(console.log).catch(handle);

// 3. async/await
async function load(id) {
  try {
    const user = await getUser(id);
    return await getOrders(user.id);
  } catch (err) {
    handle(err);
  }
}
```

An `async` function always returns a Promise; `await` pauses that function (not the whole program) until the Promise settles.

### Sequential vs parallel

```javascript
// Sequential: about 3 seconds if each call takes 1 second
const a = await fetchA();
const b = await fetchB();
const c = await fetchC();

// Parallel: about 1 second
const [a2, b2, c2] = await Promise.all([fetchA(), fetchB(), fetchC()]);
```

| Combinator | Behavior |
|---|---|
| `Promise.all` | Resolves with all results; rejects immediately if any rejects |
| `Promise.allSettled` | Waits for all; returns status and value or reason for each |
| `Promise.race` | Settles with the first promise to settle |
| `Promise.any` | Resolves with the first fulfilled; rejects only if all reject |

### Loops

```javascript
// Wrong: forEach ignores the returned promises, so it does not wait
items.forEach(async (item) => { await save(item); });

// Sequential, in order
for (const item of items) { await save(item); }

// Parallel
await Promise.all(items.map((item) => save(item)));

// Parallel with a limit: use a library such as p-limit
const limit = pLimit(10);
await Promise.all(items.map((item) => limit(() => save(item))));
```

### Timeouts and cancellation

```javascript
const controller = new AbortController();
const timer = setTimeout(() => controller.abort(), 3000);
try {
  const res = await fetch(url, { signal: controller.signal });
  return await res.json();
} catch (err) {
  if (err.name === "AbortError") return null;
  throw err;
} finally {
  clearTimeout(timer);
}
```

### The event loop and execution order

```javascript
console.log("1");
setTimeout(() => console.log("2"), 0);
Promise.resolve().then(() => console.log("3"));
console.log("4");
// Output: 1, 4, 3, 2
```

| Stage | Contents |
|---|---|
| Call stack | Currently running synchronous code |
| Microtask queue | Promise callbacks (`.then`, code after `await`); drained completely after each task |
| Macrotask queue | `setTimeout`, `setInterval`, I/O callbacks |

Order: run the synchronous code, then all microtasks, then the next macrotask. This is why `3` prints before `2`.

### Common JavaScript mistakes

| Mistake | Effect | Fix |
|---|---|---|
| Missing `await` | Gets a pending Promise instead of the value | Add `await` |
| `async` callback in `forEach` | Does not wait; errors are unhandled | `for...of` or `Promise.all(map)` |
| Unhandled promise rejection | Process warning or crash (Node 15+ exits by default) | `try/catch`, `.catch`, global `unhandledRejection` logging |
| Sequential awaits for independent calls | Slow | `Promise.all` |
| `await` inside `Promise.all` argument construction | Defeats parallelism | Pass promises, not awaited values |
| Blocking the loop (huge loops, sync crypto, big JSON parse) | All requests stall | Offload to worker threads or chunk the work |
| Throwing inside callbacks | Not caught by outer `try/catch` | Use promises or `async` functions |

---

## 4. Python vs JavaScript Mapping

| Concept | Python | JavaScript |
|---|---|---|
| Define async function | `async def f():` | `async function f() {}` |
| Wait for result | `await coro` | `await promise` |
| Start without waiting | `asyncio.create_task(f())` | Call `f()` without awaiting (keep the promise) |
| Run concurrently, collect all | `asyncio.gather(...)` / `TaskGroup` | `Promise.all([...])` |
| Wait for all, tolerate failures | `gather(return_exceptions=True)` | `Promise.allSettled` |
| First to finish | `asyncio.wait(..., return_when=FIRST_COMPLETED)` | `Promise.race` |
| Timeout | `asyncio.timeout()` / `wait_for` | `AbortController` / `Promise.race` with timer |
| Offload blocking work | `asyncio.to_thread`, executors | `worker_threads` |
| Entry point | `asyncio.run(main())` | Top-level `await` in ES modules |

---

## Summary

| Question | Short answer |
|---|---|
| What problem does async solve? | Waiting on slow I/O without blocking: one thread can progress many tasks while others wait |
| Does async make CPU work faster? | No; it helps only I/O-bound work |
| What does `await` do? | Suspends the current coroutine until the awaited operation completes, letting the event loop run others |
| How do you run calls concurrently? | `asyncio.gather` / `TaskGroup` in Python, `Promise.all` in JavaScript |
| Biggest mistake in async code? | Calling blocking functions (`time.sleep`, `requests`) inside async code |
