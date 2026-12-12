# 02 - CORS (Cross-Origin Resource Sharing)

CORS is a **browser** mechanism that lets a server declare which other origins may read its responses. Without it, browsers block frontend JavaScript from reading responses of cross-origin requests.

---

## 1. Origins and the Same-Origin Policy

An **origin** is the combination of **scheme + host + port**.

| URL | Same origin as `https://app.example.com`? | Reason |
|---|---|---|
| `https://app.example.com/page` | Yes | Same scheme, host, port |
| `http://app.example.com` | No | Different scheme |
| `https://api.example.com` | No | Different host (subdomain) |
| `https://app.example.com:8443` | No | Different port |

The **same-origin policy** stops a page from `https://evil.com` from reading data from `https://bank.com` using the visitor's logged-in browser. CORS is the controlled relaxation of that policy.

A typical development case: React on `http://localhost:3000` calls a FastAPI backend on `http://localhost:8000`. Different ports, so cross-origin, so the backend must send CORS headers.

---

## 2. What CORS Is and Is Not

| CORS is | CORS is not |
|---|---|
| A browser-enforced rule about **who may read responses** | Server-side protection against other clients |
| Configured with response headers by the server | Authentication or authorization |
| Skipped by tools like curl, Postman, and server-to-server calls | A firewall; an attacker can call your API directly without a browser |

That is why an API call works in Postman but fails in the browser with a CORS error: Postman does not enforce CORS.

---

## 3. Simple vs Preflighted Requests

The browser decides whether it can send the request directly or must first ask permission with a **preflight** `OPTIONS` request.

A request is **simple** only if all of these hold:

| Condition | Simple |
|---|---|
| Method | `GET`, `HEAD`, or `POST` |
| Headers | Only safelisted ones (`Accept`, `Accept-Language`, `Content-Language`, `Content-Type` restricted below) |
| `Content-Type` | `application/x-www-form-urlencoded`, `multipart/form-data`, or `text/plain` |

Anything else triggers a preflight, which includes:

| Trigger | Example |
|---|---|
| `Content-Type: application/json` | Nearly every JSON API call |
| `Authorization` header | Bearer tokens |
| Custom headers | `X-Request-ID`, `X-API-Key` |
| Methods `PUT`, `PATCH`, `DELETE` | Most CRUD updates |

### Preflight exchange

```http
OPTIONS /api/v1/users HTTP/1.1
Host: api.example.com
Origin: https://app.example.com
Access-Control-Request-Method: POST
Access-Control-Request-Headers: authorization, content-type
```

```http
HTTP/1.1 204 No Content
Access-Control-Allow-Origin: https://app.example.com
Access-Control-Allow-Methods: GET, POST, PUT, PATCH, DELETE
Access-Control-Allow-Headers: Authorization, Content-Type
Access-Control-Max-Age: 600
Vary: Origin
```

If the answer permits the request, the browser sends the real one:

```http
POST /api/v1/users HTTP/1.1
Origin: https://app.example.com
Authorization: Bearer eyJ...
Content-Type: application/json

HTTP/1.1 201 Created
Access-Control-Allow-Origin: https://app.example.com
Vary: Origin
```

The actual response **also** needs `Access-Control-Allow-Origin`; otherwise the browser hides it from JavaScript.

```text
Browser                               Server
  | -- OPTIONS (preflight) ---------> |
  | <-- 204 + Allow-* headers ------- |   permitted?
  | -- POST /users (real request) --> |
  | <-- 201 + Allow-Origin ---------- |   JavaScript may read it
```

---

## 4. CORS Response Headers

| Header | Meaning |
|---|---|
| `Access-Control-Allow-Origin` | Which origin may read the response: one specific origin, or `*` |
| `Access-Control-Allow-Methods` | Methods allowed (preflight response) |
| `Access-Control-Allow-Headers` | Request headers allowed (preflight response) |
| `Access-Control-Allow-Credentials` | `true` allows cookies and HTTP authentication to be sent and used |
| `Access-Control-Expose-Headers` | Response headers JavaScript may read beyond the safelisted ones (for example `X-Request-ID`) |
| `Access-Control-Max-Age` | Seconds the browser may cache the preflight result (browsers cap it) |
| `Vary: Origin` | Tells caches the response depends on the `Origin` header (required when the allowed origin is dynamic) |

### Credentials rules

| Rule | Detail |
|---|---|
| Frontend must opt in | `fetch(url, { credentials: "include" })` or `axios` `withCredentials: true` |
| Server must allow it | `Access-Control-Allow-Credentials: true` |
| Wildcard is forbidden with credentials | `Access-Control-Allow-Origin: *` is rejected by browsers when credentials are included; use an explicit origin |
| Wildcards for headers and methods also not honored with credentials | List them explicitly |
| Cross-site cookies need `SameSite=None; Secure` | And browsers may restrict third-party cookies; same-site deployments (same registrable domain) avoid this |

```javascript
fetch("https://api.example.com/me", {
  method: "GET",
  credentials: "include",                       // send cookies cross-origin
  headers: { "Content-Type": "application/json" },
});
```

---

## 5. Configuration

### FastAPI

```python
from fastapi import FastAPI
from fastapi.middleware.cors import CORSMiddleware

app = FastAPI()

origins = ["http://localhost:3000", "https://app.example.com"]    # load from environment in real apps

app.add_middleware(
    CORSMiddleware,
    allow_origins=origins,
    allow_credentials=True,
    allow_methods=["GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"],
    allow_headers=["Authorization", "Content-Type", "X-Request-ID"],
    expose_headers=["X-Request-ID"],
    max_age=600,
)
```

| Option | Notes |
|---|---|
| `allow_origins` | Exact list; `["*"]` allows any origin (do not combine with credentials in practice) |
| `allow_origin_regex` | For patterns such as `r"https://.*\.example\.com"` (preview deployments, subdomains) |
| Position | Add it last so it is the outermost middleware (see `01-middleware.md`) |

Unhandled exceptions that produce a plain `500` come from an outer error layer and may lack CORS headers, which the browser then reports as a CORS error. Register a global exception handler (see `05-validation-errors/02-error-handling.md`) so errors flow through the normal response path.

### Flask (flask-cors)

```python
from flask import Flask
from flask_cors import CORS

app = Flask(__name__)

CORS(
    app,
    resources={r"/api/*": {"origins": ["http://localhost:3000", "https://app.example.com"]}},
    supports_credentials=True,
    methods=["GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"],
    allow_headers=["Authorization", "Content-Type"],
    expose_headers=["X-Request-ID"],
    max_age=600,
)
```

### Express (cors)

```javascript
const cors = require("cors");

const allowed = ["http://localhost:3000", "https://app.example.com"];

app.use(cors({
  origin: (origin, callback) => {
    if (!origin || allowed.includes(origin)) return callback(null, true);   // no Origin = non-browser client
    callback(new Error("Not allowed by CORS"));
  },
  credentials: true,
  methods: ["GET", "POST", "PUT", "PATCH", "DELETE", "OPTIONS"],
  allowedHeaders: ["Authorization", "Content-Type"],
  exposedHeaders: ["X-Request-ID"],
  maxAge: 600,
}));                                                                           // register before routes and auth
```

### Configurable origins via environment

```python
import os
origins = [o.strip() for o in os.getenv("CORS_ORIGINS", "http://localhost:3000").split(",") if o.strip()]
```

### Nginx / gateway level

```nginx
location /api/ {
    if ($request_method = OPTIONS) {
        add_header Access-Control-Allow-Origin  "https://app.example.com" always;
        add_header Access-Control-Allow-Methods "GET, POST, PUT, PATCH, DELETE, OPTIONS" always;
        add_header Access-Control-Allow-Headers "Authorization, Content-Type" always;
        add_header Access-Control-Max-Age 600 always;
        return 204;
    }
    add_header Access-Control-Allow-Origin "https://app.example.com" always;
    proxy_pass http://backend;
}
```

Configure CORS in **one** place (app or gateway), not both, or you will send duplicate headers, which browsers reject.

---

## 6. Common Errors and Fixes

| Browser message | Cause | Fix |
|---|---|---|
| "No 'Access-Control-Allow-Origin' header is present" | Server sent no CORS headers, or origin not in the allowed list | Add the exact origin to the allow list; check scheme, host, and port |
| "Response to preflight request doesn't pass access control check" | `OPTIONS` handler missing, returns 401/403/404/405, or lacks Allow headers | Handle `OPTIONS` before auth; allow the requested method and headers |
| "Request header field authorization is not allowed" | `Authorization` not in `Access-Control-Allow-Headers` | Add it to `allow_headers` |
| "Method PUT is not allowed" | Method missing in `Access-Control-Allow-Methods` | Add the method |
| "Wildcard '*' cannot be used when credentials mode is 'include'" | `*` with cookies or auth | Use an explicit origin and `Allow-Credentials: true` |
| "The 'Access-Control-Allow-Origin' header contains multiple values" | CORS configured in both app and proxy | Keep one source |
| CORS error only on 500 or 401 responses | Error responses created outside the CORS layer | Put CORS outermost; use global exception handlers |
| Works in Postman, fails in browser | Postman ignores CORS | Fix server headers |
| Cookie not sent or stored | Missing `credentials: "include"`, `SameSite=None; Secure`, or `Allow-Credentials` | Fix all three sides |
| Redirects break preflight | Preflight must not redirect (for example trailing-slash redirect) | Use the exact canonical URL |

### Debugging steps

```text
1. Open DevTools > Network. Find the failing request and its OPTIONS preflight.
2. Check the preflight status (should be 200 or 204) and its Access-Control-* headers.
3. Compare the request Origin value with Access-Control-Allow-Origin exactly.
4. Check Access-Control-Request-Headers against Access-Control-Allow-Headers.
5. Test the preflight manually:
```

```bash
curl -i -X OPTIONS https://api.example.com/api/v1/users \
  -H "Origin: https://app.example.com" \
  -H "Access-Control-Request-Method: POST" \
  -H "Access-Control-Request-Headers: authorization,content-type"
```

---

## 7. Security Considerations

| Practice | Reason |
|---|---|
| Allow specific origins, not `*`, for authenticated APIs | Prevents arbitrary sites from reading authenticated data |
| Never reflect the `Origin` header blindly | Equivalent to allowing every origin (and with credentials, disastrous) |
| Validate dynamic origins against an allow-list or strict regex | Avoid `evil-example.com` matching a loose `endswith("example.com")` check |
| Do not rely on CORS for authorization | Non-browser clients ignore it; authenticate and authorize every request |
| Keep `Allow-Credentials` off unless you need cookies | Reduces exposure |
| Use `Vary: Origin` with dynamic origins | Prevents caches serving one origin's headers to another |
| Understand CSRF | CORS does not stop cross-site form posts that send cookies; use `SameSite` and CSRF tokens for cookie auth |

---

## 8. Alternatives to Avoid CORS in Development

| Approach | How |
|---|---|
| Dev proxy | Frontend dev server forwards `/api` to the backend (Vite `server.proxy`, CRA `proxy`), making requests same-origin |
| Reverse proxy in production | Serve frontend and API under one domain (`/` and `/api`) behind Nginx |

```javascript
// vite.config.js
export default { server: { proxy: { "/api": "http://localhost:8000" } } };
```

---

## Summary

| Question | Short answer |
|---|---|
| What is CORS? | A browser mechanism where the server uses headers to allow specific other origins to read its responses |
| What is an origin? | Scheme + host + port |
| What is a preflight? | An `OPTIONS` request the browser sends before non-simple requests to ask permission |
| Why does JSON POST trigger a preflight? | `Content-Type: application/json` is not a safelisted content type |
| Why does it work in Postman? | Only browsers enforce CORS |
| Can you use `*` with cookies? | No; specify the exact origin and enable credentials |
| Is CORS a security feature for the API? | It protects users' browsers, not the server; always authenticate requests |
