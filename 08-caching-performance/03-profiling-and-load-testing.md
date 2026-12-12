# 03 - Profiling and Load Testing

**Measure first, optimize second.** Guessing where time goes usually leads to effort spent on the wrong place. Profiling shows where a single request spends time; load testing shows how the whole system behaves under many requests.

| Tool category | Question answered |
|---|---|
| Profiler | Which functions or queries consume the time in this code? |
| Load test | How many users or requests can the system handle, and where does it break? |
| Monitoring / APM | What is happening in production right now and over time? |

---

## 1. Metrics That Matter

| Metric | Meaning | Typical target |
|---|---|---|
| Latency (p50, p95, p99) | Response time percentiles | Defined per endpoint, for example p95 under 300 ms |
| Throughput (RPS) | Requests per second sustained | Based on expected peak traffic plus headroom |
| Error rate | Share of failed requests (5xx, timeouts) | Under 1 percent, ideally far lower |
| Saturation | Utilization of CPU, memory, DB connections, threads | Keep headroom (for example CPU below 70 percent at peak) |
| Apdex or SLO compliance | Share of requests meeting a latency goal | For example 99 percent under 500 ms |

An **SLO** (service level objective) turns a vague wish ("fast") into a measurable target ("99 percent of requests under 500 ms over 30 days").

---

## 2. A Method for Finding Bottlenecks

```text
1. Define the goal (for example "p95 under 300 ms at 200 RPS")
2. Measure the baseline under realistic load
3. Find the bottleneck (profiler, query stats, resource graphs)
4. Fix the single biggest one
5. Re-measure; repeat until the goal is met
```

Likely culprits, roughly in order of how often they matter for CRUD APIs:

| Suspect | Evidence | Typical fix |
|---|---|---|
| Slow or missing database indexes | Slow query log, `EXPLAIN` shows scans | Add or fix indexes |
| N+1 queries | Hundreds of queries per request in logs | Joins or eager loading |
| Too much data returned | Large payloads, slow serialization | Pagination, field selection, compression |
| Blocking calls in async code | Latency spikes for everyone, loop lag | Async libraries, threads, workers |
| Slow downstream services | Spans or timing show waiting on HTTP calls | Timeouts, caching, concurrency, circuit breaker |
| Connection pool exhaustion | Requests waiting for a connection | Right-size pools, shorten transactions |
| CPU-heavy work in the request path | CPU saturated, profiler shows hot function | Offload to workers, optimize algorithm, cache |
| Cold starts or missing cache | Low cache hit ratio | Tune keys and TTLs, warm caches |

---

## 3. Profiling Python

### cProfile (built in)

```bash
python -m cProfile -o out.prof -m uvicorn app.main:app      # run, exercise the app, stop it
python -c "import pstats; pstats.Stats('out.prof').sort_stats('cumulative').print_stats(20)"
```

Visualize with `snakeviz out.prof`.

| Column | Meaning |
|---|---|
| `ncalls` | Number of calls |
| `tottime` | Time inside the function itself (excluding callees) |
| `cumtime` | Time including everything it called |

### py-spy (sampling profiler, attach to a running process)

```bash
py-spy top --pid 12345                                  # live view of hot functions
py-spy record -o profile.svg --pid 12345 --duration 30  # flame graph, low overhead, safe for production
```

### pyinstrument middleware for one slow endpoint

```python
from pyinstrument import Profiler
from fastapi import Request

@app.middleware("http")
async def profile_request(request: Request, call_next):
    if request.query_params.get("profile") == "1":          # enable only in development or behind auth
        profiler = Profiler(async_mode="enabled")
        profiler.start()
        response = await call_next(request)
        profiler.stop()
        print(profiler.output_text(unicode=True, color=False))
        return response
    return await call_next(request)
```

### Quick timing and memory

```python
import time
start = time.perf_counter()
result = work()
print(f"work took {(time.perf_counter() - start) * 1000:.1f} ms")
```

| Tool | Use |
|---|---|
| `line_profiler` | Time per line inside a hot function |
| `memory_profiler`, `tracemalloc` | Memory growth and leaks |
| `timeit` | Micro-benchmarks of small snippets |

### SQL-level profiling

```sql
-- PostgreSQL
EXPLAIN (ANALYZE, BUFFERS) SELECT ...;
SELECT query, calls, total_exec_time, mean_exec_time
FROM pg_stat_statements ORDER BY total_exec_time DESC LIMIT 10;   -- needs the extension enabled
```

```python
# SQLAlchemy: log every statement and count them per request to detect N+1
engine = create_engine(url, echo=True)
```

---

## 4. Profiling Node.js

```bash
node --prof server.js                         # V8 profiler; process the log: node --prof-process isolate-*.log
npx clinic doctor -- node server.js           # diagnoses event loop delay, CPU, memory
npx clinic flame -- node server.js            # flame graph
node --inspect server.js                      # attach Chrome DevTools (Performance and Memory tabs)
```

Detect event loop blocking:

```javascript
const { monitorEventLoopDelay } = require("perf_hooks");
const histogram = monitorEventLoopDelay({ resolution: 20 });
histogram.enable();
setInterval(() => {
  console.log("event loop p99 delay (ms):", (histogram.percentile(99) / 1e6).toFixed(1));
  histogram.reset();
}, 5000);
```

Sustained p99 delay above tens of milliseconds means synchronous work is blocking the loop.

---

## 5. Types of Load Tests

| Test | Pattern | Purpose |
|---|---|---|
| Smoke | Minimal load for a minute | Verify the test script and system work |
| Load | Expected normal and peak traffic for a sustained period | Confirm targets are met |
| Stress | Increase load until the system fails | Find the breaking point and failure mode |
| Spike | Sudden jump in load | Test elasticity and recovery (flash sale, viral post) |
| Soak (endurance) | Moderate load for hours | Reveal memory leaks, connection leaks, slow degradation |
| Capacity | Step up load gradually, record where latency degrades | Plan scaling |

---

## 6. Load Testing Tools

| Tool | Language | Notes |
|---|---|---|
| k6 | JavaScript scripts | Modern, scriptable, thresholds for pass/fail, good for CI |
| Locust | Python | Define user behavior in Python, web UI |
| wrk, hey, `ab` | CLI | Quick single-endpoint benchmarks |
| JMeter, Gatling | GUI / Scala | Heavier, enterprise scenarios |
| Artillery | YAML and JS | Easy Node-friendly scenarios |

### k6

```javascript
import http from "k6/http";
import { check, sleep } from "k6";

export const options = {
  stages: [
    { duration: "30s", target: 50 },        // ramp up to 50 virtual users
    { duration: "2m",  target: 50 },        // hold
    { duration: "20s", target: 0 },         // ramp down
  ],
  thresholds: {
    http_req_failed:   ["rate<0.01"],       // under 1% errors
    http_req_duration: ["p(95)<300"],       // p95 under 300 ms
  },
};

export default function () {
  const res = http.get("http://localhost:8000/items?limit=20");
  check(res, { "status is 200": (r) => r.status === 200 });
  sleep(1);                                  // think time between actions
}
```

```bash
k6 run script.js
```

### Locust

```python
# locustfile.py
from locust import HttpUser, task, between

class ApiUser(HttpUser):
    wait_time = between(1, 3)

    def on_start(self):
        res = self.client.post("/auth/login", data={"username": "demo", "password": "demo-pass"})
        self.headers = {"Authorization": f"Bearer {res.json()['access_token']}"}

    @task(5)
    def list_items(self):
        self.client.get("/items?limit=20", headers=self.headers)

    @task(1)
    def create_item(self):
        self.client.post("/items", json={"name": "pen"}, headers=self.headers)
```

```bash
locust -f locustfile.py --host http://localhost:8000
```

### Quick single-endpoint check

```bash
hey -z 30s -c 50 http://localhost:8000/items         # 50 concurrent connections for 30 seconds
wrk -t4 -c100 -d30s http://localhost:8000/items
```

---

## 7. Running Load Tests Properly

| Practice | Reason |
|---|---|
| Test an environment that resembles production (same instance sizes, database size, configuration) | A laptop result does not predict production |
| Use realistic data volumes | Queries behave differently on 100 rows vs 10 million |
| Mix of realistic operations and ratios | Reads vs writes, hot vs cold keys |
| Include authentication and think time | Real clients do not hammer in a tight loop |
| Run the load generator on a separate machine | Otherwise it competes for CPU with the system under test |
| Warm up before measuring | Caches, connection pools, JIT |
| Watch the whole system (app, database, cache, queue) while testing | Find which component saturates first |
| Do not load test third-party services without permission | Use stubs or mocks |
| Never run destructive tests against production data | Use isolated environments |
| Record results and compare over time | Catch regressions; integrate thresholds in CI |

### Reading the results

```text
Throughput rises with load, then plateaus (saturation).
Latency stays flat, then climbs sharply past the "knee".
Errors appear after the knee (timeouts, 5xx, connection refused).
```

| Observation | Likely cause |
|---|---|
| Latency rises while CPU is low | Waiting on I/O: database, downstream service, locks, pool exhaustion |
| CPU saturated, latency rising | CPU-bound code; optimize or scale out |
| Throughput flat, errors increase | Hard limit reached (connections, file descriptors, thread pool) |
| Memory climbing steadily in a soak test | Leak or unbounded cache |
| Good average, bad p99 | Contention, garbage collection pauses, cold caches, occasional slow queries |

---

## 8. Monitoring in Production

| Practice | Detail |
|---|---|
| Golden signals | Latency, traffic, errors, saturation, per endpoint |
| APM and tracing | Distributed traces show time spent per span (database, cache, HTTP calls); OpenTelemetry is the common standard |
| Dashboards and alerts | Alert on SLO burn (error rate, p95), not on every blip |
| Slow query monitoring | `pg_stat_statements`, slow query log |
| Release tracking | Mark deployments on graphs to correlate regressions |
| Performance budgets in CI | Fail builds when key thresholds regress |

---

## 9. Scaling Approaches (After Optimizing)

| Approach | Description | Consideration |
|---|---|---|
| Vertical scaling | Bigger machine | Simple; has a ceiling and cost cliff |
| Horizontal scaling | More instances behind a load balancer | Requires stateless services and shared state in Redis or the database |
| Read replicas | Offload reads | Replication lag |
| Caching and CDN | Reduce backend work | Invalidation complexity |
| Queues and workers | Decouple slow work | Eventual completion and retries |
| Sharding / partitioning | Split data across databases | Significant complexity; use last |
| Autoscaling | Add or remove capacity by load | Needs good metrics and startup speed |

Order of operations: fix queries and indexes, remove waste, add caching, then scale out, and only then consider sharding.

---

## Summary

| Question | Short answer |
|---|---|
| Where do you start optimizing? | Measure: define a target, take a baseline, find the biggest bottleneck, fix it, re-measure |
| Profiling vs load testing? | Profiling shows where one request spends time; load testing shows system behavior under many concurrent requests |
| Which percentiles matter? | p95 and p99, because averages hide slow tail requests |
| Types of load tests? | Smoke, load, stress, spike, soak |
| High latency with low CPU suggests? | Waiting on I/O: database, downstream calls, locks, or pool exhaustion |
| Common first fixes for CRUD APIs? | Indexes, removing N+1, pagination, caching, async or offloading |
