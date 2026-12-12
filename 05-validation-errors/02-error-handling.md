# 02 - Error Handling

Good error handling means: failures are caught in one place, clients get consistent and useful responses, internals are never leaked, and developers can diagnose problems from logs.

---

## 1. Types of Errors

| Type | Cause | Examples | Response |
|---|---|---|---|
| Client errors (4xx) | Caller sent something wrong | Invalid input, missing auth, resource not found | Explain what to fix |
| Operational server errors | Environment failed at runtime | Database down, upstream timeout, disk full | `5xx`, log, possibly retry or degrade |
| Programmer errors (bugs) | Faulty code | `None` access, wrong type, bad query | `500`, log with stack trace, fix the code |

Principles:

| Principle | Meaning |
|---|---|
| Fail fast | Detect and reject bad state early |
| Handle where you can recover; propagate otherwise | Do not catch an exception unless you can act on it |
| Never swallow errors | No bare `except: pass` |
| Log once, at the boundary | Avoid duplicate logs at every layer |
| Do not leak internals | No stack traces, SQL, or file paths in responses |

---

## 2. Consistent Error Response Format

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Request validation failed",
    "details": [{ "field": "email", "issue": "must be a valid email address" }],
    "request_id": "9f1c2e7a"
  }
}
```

| Field | Purpose |
|---|---|
| `code` | Stable machine-readable identifier clients can switch on |
| `message` | Short human-readable text |
| `details` | Optional field-level information |
| `request_id` | Correlates the response with logs |

Standard alternative: **Problem Details** (RFC 9457, which replaces RFC 7807) with media type `application/problem+json`:

```json
{
  "type": "https://api.example.com/errors/insufficient-stock",
  "title": "Insufficient stock",
  "status": 409,
  "detail": "Only 2 units of product 7 are available.",
  "instance": "/orders/123"
}
```

Pick one format and use it for every error, including framework-generated ones (404, 405, validation).

---

## 3. Application Exception Hierarchy

Define your own exceptions that carry status and code, and raise them from services. Handlers translate them to HTTP.

```python
class AppError(Exception):
    status_code = 500
    code = "INTERNAL_ERROR"

    def __init__(self, message: str | None = None, details: list[dict] | None = None):
        self.message = message or "An unexpected error occurred"
        self.details = details or []
        super().__init__(self.message)


class BadRequestError(AppError):    status_code, code = 400, "BAD_REQUEST"
class UnauthorizedError(AppError):  status_code, code = 401, "UNAUTHORIZED"
class ForbiddenError(AppError):     status_code, code = 403, "FORBIDDEN"
class NotFoundError(AppError):      status_code, code = 404, "NOT_FOUND"
class ConflictError(AppError):      status_code, code = 409, "CONFLICT"
class UnprocessableError(AppError): status_code, code = 422, "UNPROCESSABLE"
class RateLimitedError(AppError):   status_code, code = 429, "RATE_LIMITED"
```

Services stay framework-independent:

```python
def get_order(db, user, order_id):
    order = db.get(Order, order_id)
    if order is None or order.user_id != user.id:
        raise NotFoundError("Order not found")
    return order
```

---

## 4. Global Handlers in FastAPI

```python
import logging
from fastapi import FastAPI, Request
from fastapi.exceptions import RequestValidationError
from fastapi.responses import JSONResponse
from starlette.exceptions import HTTPException as StarletteHTTPException

logger = logging.getLogger("app")
app = FastAPI()


def error_body(request: Request, code: str, message: str, details=None):
    return {"error": {"code": code, "message": message, "details": details or [],
                      "request_id": getattr(request.state, "request_id", None)}}


@app.exception_handler(AppError)
async def app_error_handler(request: Request, exc: AppError):
    return JSONResponse(status_code=exc.status_code,
                        content=error_body(request, exc.code, exc.message, exc.details))


@app.exception_handler(RequestValidationError)
async def validation_error_handler(request: Request, exc: RequestValidationError):
    details = [{"field": ".".join(str(p) for p in e["loc"] if p != "body"), "issue": e["msg"]}
               for e in exc.errors()]
    return JSONResponse(status_code=422,
                        content=error_body(request, "VALIDATION_ERROR", "Request validation failed", details))


@app.exception_handler(StarletteHTTPException)                 # covers HTTPException, 404, 405
async def http_error_handler(request: Request, exc: StarletteHTTPException):
    return JSONResponse(status_code=exc.status_code,
                        content=error_body(request, f"HTTP_{exc.status_code}", str(exc.detail)),
                        headers=getattr(exc, "headers", None))


@app.exception_handler(Exception)                              # last resort
async def unhandled_error_handler(request: Request, exc: Exception):
    logger.exception("Unhandled error on %s %s", request.method, request.url.path)
    return JSONResponse(status_code=500,
                        content=error_body(request, "INTERNAL_ERROR", "Something went wrong"))
```

Usage in routes stays clean:

```python
@app.get("/orders/{order_id}")
def read_order(order_id: int, user=Depends(get_current_user), db=Depends(get_db)):
    return get_order(db, user, order_id)           # raises NotFoundError -> handled globally
```

---

## 5. Global Handlers in Flask

```python
from flask import Flask, g, jsonify
from werkzeug.exceptions import HTTPException

app = Flask(__name__)

def error_response(status, code, message, details=None):
    return jsonify(error={"code": code, "message": message, "details": details or [],
                          "request_id": getattr(g, "request_id", None)}), status

@app.errorhandler(AppError)
def handle_app_error(e):
    return error_response(e.status_code, e.code, e.message, e.details)

@app.errorhandler(HTTPException)                  # 404, 405, abort(...)
def handle_http_error(e):
    return error_response(e.code, e.name.upper().replace(" ", "_"), e.description)

@app.errorhandler(Exception)
def handle_unexpected(e):
    app.logger.exception("Unhandled error")
    return error_response(500, "INTERNAL_ERROR", "Something went wrong")
```

---

## 6. Global Handler in Express

```javascript
class AppError extends Error {
  constructor(status, code, message, details = []) {
    super(message);
    this.status = status; this.code = code; this.details = details;
  }
}
const NotFound = (msg = "Not found") => new AppError(404, "NOT_FOUND", msg);

// Wrapper so async route errors reach the error handler (Express 4; Express 5 handles rejections natively)
const asyncHandler = (fn) => (req, res, next) => Promise.resolve(fn(req, res, next)).catch(next);

app.get("/orders/:id", asyncHandler(async (req, res) => {
  const order = await orders.find(req.params.id);
  if (!order) throw NotFound("Order not found");
  res.json(order);
}));

// 404 for unknown routes
app.use((req, res, next) => next(new AppError(404, "NOT_FOUND", "Route not found")));

// Error-handling middleware: four arguments, registered last
app.use((err, req, res, next) => {
  if (!(err instanceof AppError)) {
    console.error(err);                                        // log unexpected errors with stack
    err = new AppError(500, "INTERNAL_ERROR", "Something went wrong");
  }
  res.status(err.status).json({ error: { code: err.code, message: err.message, details: err.details,
                                         request_id: req.id } });
});
```

---

## 7. Mapping Low-Level Errors to HTTP

| Source error | HTTP response |
|---|---|
| `IntegrityError` (unique violation) | `409 Conflict` |
| `IntegrityError` (foreign key violation) | `409` or `422` |
| Record not found | `404` |
| JWT expired or invalid | `401` |
| Permission check failed | `403` |
| Upstream timeout | `504` (or `502`), do not blame the client |
| Database unavailable | `503` with `Retry-After` |
| Anything unexpected | `500` with a generic message |

```python
from sqlalchemy.exc import IntegrityError

try:
    db.add(User(email=payload.email, password_hash=hashed))
    db.commit()
except IntegrityError:
    db.rollback()
    raise ConflictError("Email already registered")
```

---

## 8. Calling Other Services Safely

External calls fail. Always set timeouts and decide what happens on failure.

```python
import httpx

try:
    async with httpx.AsyncClient(timeout=httpx.Timeout(5.0, connect=2.0)) as client:
        res = await client.get("https://payments.example.com/status/42")
        res.raise_for_status()
except httpx.TimeoutException:
    raise AppError("Payment service timed out")        # map to 504 with a dedicated subclass if desired
except httpx.HTTPStatusError as e:
    logger.warning("Upstream returned %s", e.response.status_code)
    raise AppError("Payment service error")
```

| Technique | Purpose |
|---|---|
| Timeouts on every outbound call | Prevent hanging requests and resource exhaustion |
| Retries with exponential backoff and jitter (for idempotent calls only) | Survive transient failures |
| Circuit breaker | Stop calling a failing service for a while |
| Fallback or graceful degradation | Return cached or partial data instead of failing entirely |
| Idempotency keys | Make retried `POST` calls safe |

---

## 9. Cleanup and Transactions

```python
def get_db():
    db = SessionLocal()
    try:
        yield db
    except Exception:
        db.rollback()                 # undo partial writes
        raise
    finally:
        db.close()                    # always release the connection
```

Use `try/finally` or context managers (`with`) so files, connections, and locks are always released.

---

## 10. Common Mistakes

| Mistake | Problem | Fix |
|---|---|---|
| `except Exception: pass` | Hides bugs silently | Catch specific exceptions; log or re-raise |
| Returning `200` with an error body | Breaks clients and monitoring | Use proper status codes |
| `500` for bad user input | Alerts on client mistakes | `4xx` |
| Returning `str(exception)` to clients | Leaks internals | Generic message plus `request_id`; details in logs |
| Different error shapes per endpoint | Clients need special cases | One envelope for everything |
| Logging the same error at every layer | Noisy, duplicate logs | Log once at the boundary |
| No timeout on outbound calls | Threads or connections pile up | Always set timeouts |
| Catching and re-raising without context | Lost stack trace | Use `raise ... from e` |

---

## Summary

| Question | Short answer |
|---|---|
| Where should errors be handled? | Raise domain exceptions in services; translate to HTTP in global handlers |
| What should an error response contain? | Stable `code`, message, optional field details, `request_id` |
| What must never be in an error response? | Stack traces, SQL, internal paths, secrets |
| Client vs server error? | `4xx` means fix the request; `5xx` means the server failed |
| How to handle failing dependencies? | Timeouts, retries with backoff, circuit breaker, fallback |
