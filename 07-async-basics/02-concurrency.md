# 02 - Concurrency and Parallelism

| Term | Meaning | Example |
|---|---|---|
| Concurrency | Making progress on multiple tasks in overlapping time periods (not necessarily simultaneously) | One cook switching between several dishes |
| Parallelism | Executing multiple tasks at the same instant on multiple CPU cores | Several cooks each cooking a dish |
| Asynchrony | A way of structuring concurrency: start work, continue, handle the result later | Placing an order and doing other things while it is prepared |

Concurrency is about **structure and waiting**; parallelism is about **simultaneous computation**.

---

## 1. Processes, Threads, and Async Tasks

| Model | Memory | Overhead | Scheduling | Best for |
|---|---|---|---|---|
| Process | Separate memory per process | Highest | Operating system, true parallelism on multiple cores | CPU-bound work, isolation |
| Thread | Shared memory within a process | Medium | Operating system (preemptive) | Blocking I/O with libraries that are not async |
| Async task (coroutine) | Shared, single thread | Lowest | Event loop (cooperative; tasks yield at `await`) | Very many concurrent I/O waits |

Cooperative scheduling means a task runs until it awaits; a task that never yields blocks everything else on the loop.

---

## 2. The Python GIL

CPython has a **Global Interpreter Lock (GIL)**: only one thread executes Python bytecode at a time within a process.

| Workload | Threads | Processes | asyncio |
|---|---|---|---|
| I/O-bound (HTTP calls, DB queries) | Good: the GIL is released while waiting on I/O | Works, heavier | Best for very high concurrency |
| CPU-bound (hashing, image work, number crunching) | No speedup (threads take turns) | Real parallelism across cores | No speedup (single thread) |

Optional free-threaded builds of CPython that remove the GIL exist (introduced in Python 3.13), but the standard build and most deployments still run with the GIL, so design as if it is present. Libraries like NumPy release the GIL in native code.

### Choosing in Python

| Situation | Choose |
|---|---|
| Thousands of concurrent network calls | `asyncio` with async libraries |
| A few blocking calls with a sync-only library | `ThreadPoolExecutor` or `asyncio.to_thread` |
| Heavy computation across cores | `multiprocessing` / `ProcessPoolExecutor` |
| Work that should survive request lifecycle | A task queue (see `03-async-in-apis-and-background-jobs.md`) |

### Threads for blocking I/O

```python
from concurrent.futures import ThreadPoolExecutor
import requests

urls = ["https://example.com"] * 20

def fetch(url):
    return requests.get(url, timeout=5).status_code

with ThreadPoolExecutor(max_workers=10) as pool:
    codes = list(pool.map(fetch, urls))                    # about 2 rounds instead of 20 sequential calls
```

### Processes for CPU-bound work

```python
from concurrent.futures import ProcessPoolExecutor

def heavy(n: int) -> int:
    return sum(i * i for i in range(n))

if __name__ == "__main__":                                  # required on platforms that spawn processes
    with ProcessPoolExecutor() as pool:
        results = list(pool.map(heavy, [10_000_000] * 4))   # runs on several cores
```

Arguments and results are pickled between processes, so passing large objects is expensive.

---

## 3. Node.js Concurrency Model

| Aspect | Detail |
|---|---|
| JavaScript execution | Single thread running an event loop |
| I/O | Delegated to the OS or libuv's thread pool (default 4 threads for file system, DNS, some crypto); your callbacks run on the main thread |
| CPU-bound code | Blocks the event loop and freezes all requests |
| Parallel CPU work | `worker_threads` (threads with separate JS heaps), child processes |
| Multi-core servers | `cluster` module or process managers (PM2), or run multiple containers behind a load balancer |

```javascript
// worker.js
const { parentPort, workerData } = require("worker_threads");
parentPort.postMessage(heavyComputation(workerData));

// main.js
const { Worker } = require("worker_threads");

function runWorker(data) {
  return new Promise((resolve, reject) => {
    const worker = new Worker("./worker.js", { workerData: data });
    worker.on("message", resolve);
    worker.on("error", reject);
  });
}

app.get("/report", async (req, res) => res.json(await runWorker(req.query)));
```

Never run long synchronous loops, `fs.readFileSync` on large files, `crypto.pbkdf2Sync`, or huge `JSON.parse` calls in request handlers.

---

## 4. Shared State, Race Conditions, and Locks

A **race condition** occurs when the result depends on the unpredictable timing of concurrent operations.

```python
import threading

counter = 0

def increment():
    global counter
    for _ in range(100_000):
        counter += 1                          # read, add, write: not atomic

threads = [threading.Thread(target=increment) for _ in range(4)]
for t in threads: t.start()
for t in threads: t.join()
print(counter)                                # may be less than 400000
```

Fix with a lock:

```python
lock = threading.Lock()

def increment():
    global counter
    for _ in range(100_000):
        with lock:                            # only one thread at a time in this block
            counter += 1
```

| Tool | Purpose |
|---|---|
| `threading.Lock` / `RLock` | Mutual exclusion between threads |
| `asyncio.Lock` | Mutual exclusion between coroutines (needed when state is modified across an `await`) |
| `asyncio.Semaphore` / `threading.Semaphore` | Limit how many may enter at once |
| `queue.Queue` / `asyncio.Queue` | Thread-safe or task-safe handoff of work |
| Atomic operations in the database or Redis (`UPDATE ... SET x = x + 1`, `INCR`) | Safe shared counters across processes and servers |

In async code a race can still occur when state is read, an `await` happens, and then state is written, because another task may run during the `await`:

```python
async def withdraw(account, amount):
    if account.balance >= amount:             # check
        await audit_log(account)              # another task may run here and also pass the check
        account.balance -= amount             # act
```

### Deadlock

Two tasks each hold a lock the other needs and wait forever.

| Prevention | Detail |
|---|---|
| Acquire locks in a consistent global order | Breaks the circular wait |
| Hold locks briefly; never across slow I/O | Reduces contention |
| Use timeouts when acquiring locks | Detect and recover |
| Prefer message passing (queues) to shared state | Avoids many lock problems |

---

## 5. Producer-Consumer with a Queue

```python
import asyncio

async def producer(q: asyncio.Queue):
    for i in range(10):
        await q.put(i)
    await q.put(None)                                       # sentinel to stop the consumer

async def consumer(q: asyncio.Queue):
    while (item := await q.get()) is not None:
        await process(item)
        q.task_done()

async def main():
    q = asyncio.Queue(maxsize=5)                            # bounded: producer waits when full (backpressure)
    await asyncio.gather(producer(q), consumer(q))
```

**Backpressure**: a bounded queue slows producers when consumers fall behind, preventing unbounded memory growth. The same idea applies to rate limits, connection pools, and worker pools.

---

## 6. Concurrency in a Web Server

Handling many requests is itself a concurrency design decision.

| Server model | How requests are served | Example |
|---|---|---|
| Sync worker processes | One request per worker at a time; scale by adding workers | `gunicorn -w 4` (Flask) |
| Threaded workers | Several threads per worker process | `gunicorn --threads 8` |
| Async event loop | One loop per process handles many concurrent requests | `uvicorn` (FastAPI), Node.js |
| Multiple processes plus event loop | One loop per core | `uvicorn --workers 4`, `gunicorn -k uvicorn.workers.UvicornWorker -w 4` |

A common starting point for CPU-count sizing of sync workers is `2 x cores + 1`; measure rather than guess.

### Important consequence: memory is per process

Each worker process has its own memory. In-process globals (caches, counters, rate-limit state, sessions) are **not shared** across workers or servers.

| Need | Use instead |
|---|---|
| Shared cache | Redis or Memcached |
| Shared rate limits | Redis counters |
| Sessions | Redis or a database, or stateless tokens |
| Counters and locks | Database atomic operations, Redis |
| Background job state | A queue and result store |

### Sizing resources together

| Resource | Rule |
|---|---|
| Database connections | `workers x pool_size` (plus overflow) must stay below the database limit |
| Outbound concurrency | Cap with semaphores so you do not overwhelm downstream services |
| Memory | Each worker process multiplies memory use |

---

## 7. Choosing a Model

| Workload | Recommended approach |
|---|---|
| Many network or database waits per request | Async framework and async drivers (FastAPI, Node) |
| Sync-only libraries in an async app | `to_thread` or `def` routes (run in a thread pool) |
| CPU-heavy per-request work | Move it off the request path: process pool, worker threads, or a job queue |
| Long-running or must-complete work | Task queue (Celery, RQ, Arq) with retries |
| Scheduled work | Cron, APScheduler, Celery beat |
| Parallel analytics or data processing | Multiprocessing, or specialized tools (Dask, Spark) |

---

## Summary

| Question | Short answer |
|---|---|
| Concurrency vs parallelism? | Concurrency is overlapping progress on several tasks; parallelism is literally running at the same time on multiple cores |
| Thread vs process vs async? | Threads share memory and suit blocking I/O; processes give parallelism for CPU work; async tasks are lightweight and suit huge numbers of I/O waits |
| What is the GIL? | A lock in CPython allowing one thread to run Python bytecode at a time, so threads do not speed up CPU-bound code |
| What is a race condition? | A bug where the outcome depends on unpredictable timing of concurrent access to shared state |
| Why is in-memory state dangerous with multiple workers? | Each process has separate memory; use Redis or the database for shared state |
| What is backpressure? | Slowing producers when consumers cannot keep up, typically through bounded queues |
