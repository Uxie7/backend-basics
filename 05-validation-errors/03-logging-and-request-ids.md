# 03 - Logging and Request IDs

Error handling is only useful if you can diagnose failures afterward. Logging turns a vague report ("it failed around 3 pm") into a traceable event. This file covers structured logging, request correlation, and what to keep out of logs.

---

## 1. Log Levels

| Level | Use for | Example |
|---|---|---|
| `DEBUG` | Detailed diagnostic data during development | Query parameters, intermediate values |
| `INFO` | Normal significant events | Request completed, user registered |
| `WARNING` | Unexpected but handled situations | Retry succeeded, deprecated endpoint called |
| `ERROR` | An operation failed | Payment call failed, unhandled exception |
| `CRITICAL` | System-wide failure | Cannot reach the database at all |

Production typically runs at `INFO`; raise to `DEBUG` temporarily when investigating.

---

## 2. Structured (JSON) Logging

Plain text logs are hard to search. Structured logs are key-value records that tools (ELK, Loki, Datadog, CloudWatch) can filter and aggregate.

Plain: `User 42 failed login from 10.0.0.5`

Structured:

```json
{"ts": "2026-10-27T07:55:01Z", "level": "WARNING", "logger": "auth", "msg": "login_failed",
 "user_id": 42, "ip": "10.0.0.5", "request_id": "9f1c2e7a"}
```

Python setup with the standard library:

```python
import json, logging, contextvars

request_id_var = contextvars.ContextVar("request_id", default="-")


class JsonFormatter(logging.Formatter):
    def format(self, record: logging.LogRecord) -> str:
        payload = {
            "ts": self.formatTime(record, "%Y-%m-%dT%H:%M:%S%z"),
            "level": record.levelname,
            "logger": record.name,
            "msg": record.getMessage(),
            "request_id": request_id_var.get(),
        }
        payload.update(getattr(record, "extra_fields", {}))
        if record.exc_info:
            payload["exception"] = self.formatException(record.exc_info)
        return json.dumps(payload)


handler = logging.StreamHandler()                    # write to stdout; the platform collects it
handler.setFormatter(JsonFormatter())
logging.basicConfig(level=logging.INFO, handlers=[handler])

logger = logging.getLogger("app")
logger.info("order_created", extra={"extra_fields": {"order_id": 101, "user_id": 42}})
```

In containers, log to **stdout/stderr** and let the platform ship the logs; avoid managing log files inside the app.

Useful libraries: `structlog` (Python), `pino` or `winston` (Node.js).

---

## 3. Request IDs (Correlation IDs)

A request ID is a unique value attached to every request, included in every log line and returned to the client. It lets you find all logs for one failing request, even across services.

```text
Client request  ->  X-Request-ID: 9f1c2e7a (generated if absent)
                    API logs:  {..., "request_id": "9f1c2e7a"}
                    Calls to other services forward the same header
Client response <-  X-Request-ID: 9f1c2e7a, and error body contains request_id
```

FastAPI middleware:

```python
import time, uuid
from fastapi import FastAPI, Request

app = FastAPI()

@app.middleware("http")
async def request_context(request: Request, call_next):
    rid = request.headers.get("X-Request-ID") or uuid.uuid4().hex
    request.state.request_id = rid
    token = request_id_var.set(rid)
    start = time.perf_counter()
    try:
        response = await call_next(request)
    except Exception:
        logger.exception("unhandled_exception")
        raise
    finally:
        duration_ms = round((time.perf_counter() - start) * 1000, 1)
        request_id_var.reset(token)
    response.headers["X-Request-ID"] = rid
    logger.info("request_completed", extra={"extra_fields": {
        "method": request.method, "path": request.url.path,
        "status": response.status_code, "duration_ms": duration_ms}})
    return response
```

Express middleware:

```javascript
const { randomUUID } = require("crypto");

app.use((req, res, next) => {
  req.id = req.headers["x-request-id"] || randomUUID();
  res.setHeader("X-Request-ID", req.id);
  const start = process.hrtime.bigint();
  res.on("finish", () => {
    const ms = Number(process.hrtime.bigint() - start) / 1e6;
    console.log(JSON.stringify({ level: "info", msg: "request_completed", request_id: req.id,
      method: req.method, path: req.originalUrl, status: res.statusCode, duration_ms: +ms.toFixed(1) }));
  });
  next();
});
```

Flask equivalent: generate the ID in `before_request`, store it on `g`, and add the response header in `after_request`.

Only trust an incoming `X-Request-ID` if it is well-formed (length-limited, safe characters); otherwise generate your own.

---

## 4. What to Log

| Log | Fields |
|---|---|
| Every request (access log) | Method, path, status, duration, request ID, user ID (if authenticated), client IP |
| Errors | Exception type, message, stack trace, request ID, relevant identifiers |
| Security events | Failed logins, permission denials, token validation failures, password changes |
| Business events | Order created, payment succeeded or failed |
| Dependencies | Slow or failed calls to databases and external services, with durations |

## 5. What Never to Log

| Do not log | Reason |
|---|---|
| Passwords, tokens, API keys, session IDs, secrets | Logs are widely accessible and long-lived |
| Full card numbers, government IDs | Compliance (PCI DSS, privacy laws) |
| Full request bodies by default | May contain personal data |
| Personal data (emails, phone numbers) without need | Privacy and retention obligations; mask or hash where required |
| Stack traces in API responses | Information leakage (keep them in logs only) |

Redaction helper:

```python
SENSITIVE = {"password", "token", "authorization", "api_key", "secret"}

def redact(data: dict) -> dict:
    return {k: ("***" if k.lower() in SENSITIVE else v) for k, v in data.items()}
```

Also beware of **log injection**: a user-supplied value containing newlines can forge log lines. Structured JSON logging escapes these automatically.

---

## 6. Error Tracking and Monitoring

| Tool category | Purpose | Examples |
|---|---|---|
| Error tracking | Capture exceptions with context, group duplicates, alert | Sentry, Rollbar |
| Log aggregation | Search and analyze logs centrally | ELK/OpenSearch, Grafana Loki, Datadog, CloudWatch |
| Metrics | Numeric time series: request rate, error rate, latency | Prometheus + Grafana, Datadog |
| Tracing | Follow a request across services | OpenTelemetry, Jaeger |
| Health checks | Let orchestrators detect unhealthy instances | `/health` (liveness), `/ready` (readiness) |

Sentry in FastAPI:

```python
import sentry_sdk
sentry_sdk.init(dsn=os.environ["SENTRY_DSN"], traces_sample_rate=0.1, send_default_pii=False)
```

Key service-level metrics (the "golden signals"): **latency**, **traffic**, **errors**, **saturation**.

Health endpoints:

```python
@app.get("/health")                       # is the process alive?
def health():
    return {"status": "ok"}

@app.get("/ready")                        # can it serve traffic (database reachable)?
def ready(db=Depends(get_db)):
    db.execute(text("SELECT 1"))
    return {"status": "ready"}
```

---

## 7. Logging Pitfalls

| Pitfall | Fix |
|---|---|
| `print()` debugging left in production | Use the logging framework with levels |
| Logging inside tight loops | Sample or aggregate |
| String formatting before the log call (`logger.debug(f"...")`) | Use lazy formatting: `logger.debug("user %s", user_id)` |
| Same exception logged at every layer | Log once where it is handled |
| Missing request ID | Add middleware early so every log line has it |
| Logs only on local disk in containers | Write to stdout and ship centrally |
| Unbounded log retention with personal data | Set retention policies |

---

## Summary

| Question | Short answer |
|---|---|
| Why structured logs? | Machine-searchable key-value records instead of free text |
| What is a request ID? | A unique ID attached to each request and its logs, returned in the response, used to trace failures |
| What must not be logged? | Secrets, tokens, passwords, card numbers, unnecessary personal data |
| Log levels order? | DEBUG, INFO, WARNING, ERROR, CRITICAL |
| Liveness vs readiness? | Liveness: process is up. Readiness: dependencies are reachable and it can take traffic. |
