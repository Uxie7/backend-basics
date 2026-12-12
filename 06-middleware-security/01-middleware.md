# 01 - Middleware

**Middleware** is code that sits between the incoming request and your route handler (and again between the handler and the outgoing response). It handles cross-cutting concerns once, instead of repeating them in every endpoint.

| Concern | Typical middleware |
|---|---|
| Logging and timing | Access logs, request IDs |
| Security | CORS, security headers, authentication, rate limiting |
| Parsing | JSON and form body parsing, cookies, sessions |
| Performance | Compression (gzip), caching headers |
| Reliability | Error handling, timeouts |
| Infrastructure | HTTPS redirect, trusted hosts, proxy headers |

---

## 1. The Onion (Pipeline) Model

Each middleware wraps the next one. The request travels inward; the response travels back outward in reverse order.

```text
Request
  |
  v
[ Middleware A: logging ]  --> before: note start time
  |
  v
[ Middleware B: CORS ]
  |
  v
[ Middleware C: authentication ]  --> can stop here and return 401
  |
  v
[ Route handler ]  --> produces the response
  |
  v
[ Middleware C ]  <-- after: nothing
  |
[ Middleware B ]  <-- after: add CORS headers
  |
[ Middleware A ]  <-- after: log status and duration
  |
  v
Response
```

| Capability | Description |
|---|---|
| Inspect or modify the request | Add `request.user`, parse the body, read headers |
| Short-circuit | Return a response immediately (401, 429) without calling the handler |
| Inspect or modify the response | Add headers, compress, log status |
| Pass control | Call the next layer (`next()`, `call_next`) |

**Order matters.** Authentication that runs before CORS would reject a browser's preflight request, so CORS belongs outside (earlier than) authentication.

---

## 2. Middleware vs Dependencies vs Decorators

| Mechanism | Scope | Best for |
|---|---|---|
| Middleware | Every request (global) | Logging, CORS, request IDs, compression, security headers |
| FastAPI dependency (`Depends`) | Per route or router | Authentication, DB sessions, permission checks, pagination params |
| Flask decorator / Express route middleware | Per route | Route-specific guards such as `@login_required` |
| Framework hooks (`before_request`) | Every request | Simple global behavior in Flask |

Rule of thumb: global and unconditional goes in middleware; needs route information, typed parameters, or per-route variation goes in dependencies.

---

## 3. Express

Express is built entirely on middleware: every handler is `(req, res, next)`.

```javascript
const express = require("express");
const app = express();

// 1. Application-level middleware: runs for every request, in the order registered
app.use((req, res, next) => {
  req.startTime = Date.now();
  res.on("finish", () => console.log(`${req.method} ${req.originalUrl} ${res.statusCode} ${Date.now() - req.startTime}ms`));
  next();                                    // pass control; forgetting this hangs the request
});

app.use(express.json({ limit: "100kb" }));  // built-in body parser

// 2. Route-level middleware: only for specific routes
const requireAuth = (req, res, next) => {
  const user = authenticate(req.headers.authorization);
  if (!user) return res.status(401).json({ error: "Unauthenticated" });   // short-circuit
  req.user = user;
  next();
};

app.get("/profile", requireAuth, (req, res) => res.json(req.user));
app.use("/admin", requireAuth, requireRole("admin"), adminRouter);         // mounted on a path

// 3. Error-handling middleware: four arguments, registered last
app.use((err, req, res, next) => {
  console.error(err);
  res.status(err.status || 500).json({ error: { message: "Something went wrong" } });
});
```

Common third-party middleware:

| Package | Purpose |
|---|---|
| `helmet` | Sets security headers |
| `cors` | CORS handling |
| `morgan` | HTTP request logging |
| `compression` | gzip/brotli responses |
| `express-rate-limit` | Rate limiting |
| `cookie-parser`, `express-session` | Cookies and sessions |
| `multer` | Multipart file uploads |

A typical registration order:

```javascript
app.use(helmet());
app.use(cors(corsOptions));
app.use(compression());
app.use(requestId);
app.use(morgan("combined"));
app.use(express.json({ limit: "100kb" }));
app.use("/api", rateLimiter);
app.use("/api", routes);
app.use(notFoundHandler);
app.use(errorHandler);
```

---

## 4. FastAPI (Starlette)

### Function-style middleware

```python
import time
from fastapi import FastAPI, Request

app = FastAPI()

@app.middleware("http")
async def add_process_time(request: Request, call_next):
    start = time.perf_counter()
    response = await call_next(request)                      # run the rest of the pipeline
    response.headers["X-Process-Time"] = f"{(time.perf_counter() - start) * 1000:.1f}ms"
    return response
```

### Short-circuiting

```python
from fastapi.responses import JSONResponse

@app.middleware("http")
async def require_api_key(request: Request, call_next):
    if request.url.path.startswith("/internal") and request.headers.get("X-API-Key") != settings.internal_key:
        return JSONResponse({"error": {"code": "UNAUTHORIZED", "message": "Invalid API key"}}, status_code=401)
    return await call_next(request)
```

### Built-in middleware

```python
from fastapi.middleware.cors import CORSMiddleware
from fastapi.middleware.gzip import GZipMiddleware
from fastapi.middleware.trustedhost import TrustedHostMiddleware
from fastapi.middleware.httpsredirect import HTTPSRedirectMiddleware

app.add_middleware(GZipMiddleware, minimum_size=1000)
app.add_middleware(TrustedHostMiddleware, allowed_hosts=["api.example.com", "localhost"])
app.add_middleware(CORSMiddleware, allow_origins=["https://app.example.com"], allow_credentials=True,
                   allow_methods=["*"], allow_headers=["*"])
```

### Ordering

With `add_middleware`, the **last one added becomes the outermost** layer (runs first on the request, last on the response).

```python
app.add_middleware(A)    # innermost (closest to the routes)
app.add_middleware(B)
app.add_middleware(C)    # outermost: request goes C -> B -> A -> route
```

Add CORS last (outermost) so that even error and authentication-rejection responses carry CORS headers.

### Pure ASGI middleware (more control and performance)

`@app.middleware("http")` is convenient but wraps the request in extra machinery; for high-throughput or streaming use cases, write ASGI middleware directly.

```python
import time
from starlette.datastructures import MutableHeaders

class TimingMiddleware:
    def __init__(self, app):
        self.app = app

    async def __call__(self, scope, receive, send):
        if scope["type"] != "http":                          # pass websockets/lifespan through
            await self.app(scope, receive, send)
            return
        start = time.perf_counter()

        async def send_wrapper(message):
            if message["type"] == "http.response.start":
                headers = MutableHeaders(scope=message)
                headers["X-Process-Time"] = f"{(time.perf_counter() - start) * 1000:.1f}ms"
            await send(message)

        await self.app(scope, receive, send_wrapper)

app.add_middleware(TimingMiddleware)
```

### Notes on `@app.middleware("http")`

| Point | Detail |
|---|---|
| Based on `BaseHTTPMiddleware` | Convenient, but can interfere with background tasks and `contextvars`, and consumes streaming responses |
| Reading `request.body()` in middleware | Can consume the stream; avoid unless necessary |
| Heavy work | Blocks every request; keep it light |

---

## 5. Flask (WSGI)

Flask hooks cover most needs:

```python
import time
from flask import Flask, g, request, jsonify

app = Flask(__name__)

@app.before_request
def before():
    g.start = time.perf_counter()
    if request.path.startswith("/admin") and not is_admin(request):
        return jsonify(error="Forbidden"), 403              # returning a response short-circuits

@app.after_request
def after(response):
    response.headers["X-Process-Time"] = f"{(time.perf_counter() - g.start) * 1000:.1f}ms"
    return response                                          # must return the response

@app.teardown_request
def teardown(exc):
    release_resources()                                      # runs even when an exception occurred
```

WSGI middleware wraps the whole app and works with any WSGI framework:

```python
class ProxyFixLike:
    def __init__(self, app):
        self.app = app

    def __call__(self, environ, start_response):
        # modify the request environment before Flask sees it
        environ["wsgi.url_scheme"] = environ.get("HTTP_X_FORWARDED_PROTO", environ["wsgi.url_scheme"])
        return self.app(environ, start_response)

app.wsgi_app = ProxyFixLike(app.wsgi_app)
```

For real deployments behind a proxy use `werkzeug.middleware.proxy_fix.ProxyFix` with the exact number of trusted proxies.

Per-route decorators for guards:

```python
from functools import wraps

def login_required(fn):
    @wraps(fn)
    def wrapper(*args, **kwargs):
        if not current_user():
            return jsonify(error="Unauthenticated"), 401
        return fn(*args, **kwargs)
    return wrapper
```

---

## 6. Common Middleware Recipes

| Recipe | Implementation idea |
|---|---|
| Request ID | Read or generate `X-Request-ID`, store on request, add to logs and response (see `05-validation-errors/03-logging-and-request-ids.md`) |
| Access logging | Log method, path, status, duration after the response |
| Authentication | Parse `Authorization`, verify token, attach user (often better as a dependency in FastAPI) |
| Security headers | Add HSTS, `X-Content-Type-Options`, CSP on every response |
| Compression | `GZipMiddleware` / `compression` for large JSON responses |
| Body size limit | Reject requests with `Content-Length` over the limit with `413` |
| Maintenance mode | Return `503` for all non-health routes when a flag is set |
| Trusted proxy handling | Respect `X-Forwarded-For` / `X-Forwarded-Proto` only from known proxies |
| Timeouts | Abort requests that exceed a maximum duration |

Body size limit example:

```python
MAX_BYTES = 1_000_000

@app.middleware("http")
async def limit_body_size(request: Request, call_next):
    length = request.headers.get("content-length")
    if length and int(length) > MAX_BYTES:
        return JSONResponse({"error": {"code": "PAYLOAD_TOO_LARGE", "message": "Body too large"}}, status_code=413)
    return await call_next(request)
```

(Clients using chunked transfer have no `Content-Length`; enforce limits at the reverse proxy as well, for example `client_max_body_size` in Nginx.)

---

## 7. Common Pitfalls

| Pitfall | Consequence | Fix |
|---|---|---|
| Forgetting `next()` / not returning the response | Requests hang or return nothing | Always call `next()` or send a response, exactly once |
| Wrong order (auth before CORS, body parser after the route) | Preflights fail; `req.body` undefined | Order: security headers, CORS, logging, parsers, rate limit, auth, routes, error handler |
| Calling `next()` and also responding | "Headers already sent" errors | Return after responding |
| Doing slow or blocking work in middleware | Latency on every request | Keep it fast; use background tasks or queues |
| Error handlers registered before routes (Express) | Errors not caught | Register error middleware last |
| Reading and consuming the request body in middleware | Handler gets an empty body | Avoid or cache the body deliberately |
| Putting business logic in middleware | Hard to test and reason about | Keep middleware cross-cutting; logic in services |
| Trusting `X-Forwarded-*` headers from anyone | Spoofed IPs and schemes | Trust only configured proxies |

---

## Summary

| Question | Short answer |
|---|---|
| What is middleware? | Code in the request and response pipeline that handles cross-cutting concerns for every request |
| How does the pipeline work? | Layers wrap each other; the request goes inward, the response comes back outward; any layer can short-circuit |
| Middleware vs dependency (FastAPI)? | Middleware is global and request-level; dependencies are per route and can use typed parameters |
| Why does order matter? | Layers depend on each other: CORS before auth, body parsing before handlers, error handler last |
| What happens if you forget `next()` in Express? | The request hangs |
