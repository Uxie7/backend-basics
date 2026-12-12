# 04 - Interview Q&A: Validation, Errors, Logging

---

## 1. Validation

| # | Question | Answer |
|---|---|---|
| 1 | Why validate on the server if the client already validates? | Client checks can be bypassed (curl, modified clients, other callers). Server validation is the only security boundary; client validation is for usability. |
| 2 | Validation vs sanitization? | Validation rejects input that breaks rules; sanitization modifies input to make it safe or normalized. |
| 3 | Allow-list vs deny-list validation? | Allow-list defines exactly what is accepted and is safer; deny-list tries to block known bad input and is easy to bypass. |
| 4 | What is mass assignment and how do you prevent it? | A client sets fields it should not (`is_admin: true`) because the server binds input directly to a model. Use explicit input schemas and reject unknown fields. |
| 5 | How does FastAPI validate requests? | Type hints and Pydantic models; invalid input returns `422` with field-level errors automatically. |
| 6 | How do you validate across fields? | Pydantic `model_validator`, Zod `refine`, or Joi `valid`/`ref`; for rules needing data, in the service layer. |
| 7 | Where do business-rule checks go? | In the service layer (needs data access), backed by database constraints for concurrency safety. |
| 8 | Why are database constraints still needed? | Application checks race under concurrent requests; `UNIQUE`, `CHECK`, and foreign keys are enforced atomically. |
| 9 | 400 vs 422 vs 409? | `400` malformed request; `422` well-formed but failing validation rules; `409` conflict with current state, such as a duplicate. |
| 10 | How do you validate file uploads? | Limit size, check type by content rather than client-supplied headers or extension, generate your own filename, store outside the web root or in object storage. |
| 11 | How do you protect against oversized payloads? | Body size limits at the proxy and framework, maximum string and list lengths, maximum page sizes. |
| 12 | Does validation prevent SQL injection or XSS? | No. Use parameterized queries for SQL and context-aware output escaping for XSS; validation is an additional layer. |
| 13 | What is ReDoS? | A crafted input makes a poorly written regex take exponential time. Avoid nested quantifiers and bound input length. |
| 14 | How do you validate money values? | Use `Decimal` or integer minor units (cents), set ranges, and never floating point. |

---

## 2. Error Handling

| # | Question | Answer |
|---|---|---|
| 15 | How do you structure error handling in an API? | Raise domain exceptions in services; register global handlers that map them to a consistent JSON error format with proper status codes. |
| 16 | What should an error response contain? | Stable error `code`, readable `message`, optional field `details`, and a `request_id`. |
| 17 | What should never appear in an error response? | Stack traces, SQL, file paths, internal hostnames, secrets. |
| 18 | Operational vs programmer errors? | Operational: expected runtime failures (network, database) that you handle. Programmer errors: bugs that you log and fix. |
| 19 | What is Problem Details (RFC 9457)? | A standard JSON error format (`type`, `title`, `status`, `detail`, `instance`) with media type `application/problem+json`. |
| 20 | Why is `except Exception: pass` bad? | It hides failures, making bugs invisible and debugging nearly impossible. |
| 21 | How do you map a unique-constraint violation? | Catch the integrity error, roll back, return `409 Conflict`. |
| 22 | How are async errors handled in Express? | Express 5 forwards rejected promises to the error handler; in Express 4 wrap handlers (`asyncHandler`) or use `express-async-errors`. |
| 23 | How do you handle failing external services? | Timeouts, retries with exponential backoff and jitter for idempotent calls, circuit breaker, fallback or degraded response, and clear 502/503/504 status. |
| 24 | What is a circuit breaker? | A wrapper that stops calling a repeatedly failing dependency for a cool-down period, failing fast and allowing recovery. |
| 25 | What does `raise ... from e` do? | Preserves the original exception as the cause, keeping the full context in the traceback. |
| 26 | Why return `404` instead of `403` for other users' resources sometimes? | To avoid revealing that the resource exists. |
| 27 | When should an endpoint return 500 vs 503? | `500` for unexpected server errors; `503` when the service is temporarily unavailable or overloaded, ideally with `Retry-After`. |
| 28 | How do you ensure resources are released on errors? | Use `try/finally`, context managers, and dependency teardown (for example `yield` dependencies in FastAPI). |

---

## 3. Logging and Observability

| # | Question | Answer |
|---|---|---|
| 29 | What is structured logging? | Emitting logs as key-value records (usually JSON) so they can be searched and aggregated. |
| 30 | What is a request ID and why use it? | A unique ID per request included in logs and responses; it correlates all log lines of a failing request across layers and services. |
| 31 | What should you not log? | Passwords, tokens, API keys, card numbers, and unneeded personal data. |
| 32 | Where should containerized apps write logs? | To stdout/stderr, with the platform collecting and shipping them. |
| 33 | Log levels and when to use them? | DEBUG diagnostics, INFO normal events, WARNING handled anomalies, ERROR failed operations, CRITICAL system-wide failures. |
| 34 | Logs vs metrics vs traces? | Logs are event records; metrics are numeric time series (rates, latency); traces follow one request across services. |
| 35 | What are the four golden signals? | Latency, traffic, errors, saturation. |
| 36 | Liveness vs readiness probes? | Liveness: process is running. Readiness: it can handle traffic (dependencies reachable). |
| 37 | What is log injection? | User input containing newlines or control characters forges log entries; structured logging escapes it. |

---

## 4. Scenario Questions

| # | Scenario | Good answer |
|---|---|---|
| 38 | A customer reports "the app gave an error at 3 pm". How do you find it? | Ask for the `request_id` shown in the error response (or user ID and time), search the centralized logs by that ID, follow the trace to the failing component. |
| 39 | Your API returns 500 with a SQL error message. What is wrong and what do you do? | Internals are leaking and it is likely a bug or unhandled constraint. Add a global handler returning a generic message with a request ID, log details server-side, map known database errors (for example unique violations) to `409`. |
| 40 | A downstream payment service is slow and your threads are exhausted. | Missing timeouts and isolation. Add strict timeouts, a circuit breaker, bulkheads (limits on concurrent calls), async or queued processing, and return `503`/`504` quickly. |
| 41 | Clients complain error formats differ between endpoints. | Introduce one error envelope, centralize handlers (including framework 404, 405, and validation errors), and add tests that assert the format. |
| 42 | A registration endpoint accepts `{"role": "admin"}`. | Mass assignment. Use a dedicated input schema without `role`, forbid extra fields, and set privileged fields server-side. |
| 43 | Users upload a `.png` that is actually a script. | Verify the real content type (magic bytes or image library), rename with a generated name, store outside the executable path, set size limits, and serve with correct `Content-Type` and `X-Content-Type-Options: nosniff`. |

---

## 5. Live-Coding Prompts

| Prompt | Target time |
|---|---|
| Add Pydantic validation to a create endpoint with custom rules | 10 minutes |
| Write a custom exception hierarchy and global handlers | 10 minutes |
| Return a consistent error format for validation, 404, and 500 | 10 minutes |
| Add request-ID middleware and structured logging | 10 minutes |
| Map `IntegrityError` to `409` and roll back correctly | 5 minutes |
| Add a timeout and retry with backoff to an outbound call | 10 minutes |

Retry with exponential backoff and jitter to practice:

```python
import random, time

def call_with_retry(fn, attempts=4, base=0.2):
    for attempt in range(attempts):
        try:
            return fn()
        except TransientError:
            if attempt == attempts - 1:
                raise
            time.sleep(base * (2 ** attempt) + random.uniform(0, base))     # backoff plus jitter
```
