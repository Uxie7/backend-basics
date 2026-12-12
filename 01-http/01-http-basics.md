# 01 - HTTP Basics

HTTP (HyperText Transfer Protocol) is an application-layer, request-response protocol. A client sends a request; a server returns a response. Each exchange is independent: HTTP itself is **stateless**.

---

## 1. The Client-Server Model

| Role | Examples | Responsibility |
|---|---|---|
| Client (user agent) | Browser, mobile app, `curl`, another backend service | Builds and sends requests, handles responses |
| Server | Nginx, a FastAPI or Flask app, Express | Receives requests, runs logic, returns responses |
| Intermediaries | Load balancers, reverse proxies, CDNs, API gateways | Route, cache, terminate TLS, rate-limit |

### What happens when you open `https://api.example.com/users`

| Step | Event |
|---|---|
| 1 | DNS resolves `api.example.com` to an IP address |
| 2 | TCP connection is opened to port 443 (three-way handshake) |
| 3 | TLS handshake negotiates encryption and verifies the server certificate |
| 4 | Client sends the HTTP request |
| 5 | Server processes it and sends the HTTP response |
| 6 | Connection is reused (keep-alive) or closed; client processes the body |

---

## 2. Anatomy of a URL

```text
https://user@api.example.com:8443/v1/users/42?active=true&sort=name#section
\___/   \__/ \_____________/ \__/\____________/\__________________/ \_____/
scheme userinfo     host     port     path            query         fragment
```

| Part | Purpose | Sent to server? |
|---|---|---|
| Scheme | Protocol (`http`, `https`) | Determines connection type |
| Host | Which server | Yes (in `Host` header) |
| Port | Network port (default 80 / 443) | Used to connect |
| Path | Resource location | Yes |
| Query string | Key-value parameters (filters, paging) | Yes |
| Fragment | Client-side anchor | No, never leaves the browser |

Special characters in URLs must be percent-encoded (`space` becomes `%20`).

---

## 3. HTTP Request

```http
POST /v1/users?notify=true HTTP/1.1
Host: api.example.com
Content-Type: application/json
Accept: application/json
Authorization: Bearer eyJhbGciOiJIUzI1NiJ9...
User-Agent: curl/8.4.0
Content-Length: 46

{"name": "Asha", "email": "asha@example.com"}
```

| Part | Example | Notes |
|---|---|---|
| Request line | `POST /v1/users?notify=true HTTP/1.1` | Method, target (path + query), protocol version |
| Headers | `Host`, `Content-Type`, ... | Metadata, one `Name: value` per line |
| Blank line | | Separates headers from body |
| Body (optional) | JSON, form data, file | Present on `POST`, `PUT`, `PATCH` |

## 4. HTTP Response

```http
HTTP/1.1 201 Created
Content-Type: application/json
Content-Length: 58
Location: /v1/users/42
Cache-Control: no-store

{"id": 42, "name": "Asha", "email": "asha@example.com"}
```

| Part | Example | Notes |
|---|---|---|
| Status line | `HTTP/1.1 201 Created` | Version, status code, reason phrase |
| Headers | `Content-Type`, `Location`, ... | Metadata about the response |
| Body | JSON, HTML, bytes | Optional (for example `204` has none) |

---

## 5. Methods

| Method | Purpose | Safe | Idempotent | Has request body | Cacheable |
|---|---|---|---|---|---|
| `GET` | Retrieve a representation | Yes | Yes | No | Yes |
| `HEAD` | Same as GET, headers only | Yes | Yes | No | Yes |
| `POST` | Create / process / trigger action | No | No | Yes | Rarely |
| `PUT` | Replace a resource at a known URI | No | Yes | Yes | No |
| `PATCH` | Partially modify a resource | No | Not guaranteed | Yes | No |
| `DELETE` | Remove a resource | No | Yes | Usually no | No |
| `OPTIONS` | Ask which methods are allowed (CORS preflight) | Yes | Yes | No | No |

| Term | Meaning |
|---|---|
| Safe | Does not change server state; clients and crawlers may call it freely |
| Idempotent | N identical requests have the same effect on the server as one |

Idempotency example: `PUT /users/42 {"name":"Asha"}` ten times leaves the user in the same state as once. `POST /orders` ten times can create ten orders.

---

## 6. Headers

Headers carry metadata. Names are case-insensitive.

### Common request headers

| Header | Purpose | Example |
|---|---|---|
| `Host` | Target host (required in HTTP/1.1) | `api.example.com` |
| `Accept` | Response formats the client understands | `application/json` |
| `Content-Type` | Format of the request body | `application/json` |
| `Content-Length` | Body size in bytes | `46` |
| `Authorization` | Credentials | `Bearer <token>` or `Basic <base64>` |
| `User-Agent` | Client software identification | `Mozilla/5.0 ...` |
| `Cookie` | Cookies stored for this site | `session=abc123` |
| `Origin` | Where a cross-origin request came from | `https://app.example.com` |
| `If-None-Match` | Conditional GET using an ETag | `"v7-a91f"` |
| `Accept-Encoding` | Compression the client supports | `gzip, br` |

### Common response headers

| Header | Purpose | Example |
|---|---|---|
| `Content-Type` | Format of the body | `application/json; charset=utf-8` |
| `Location` | URL of a created or redirected resource | `/v1/users/42` |
| `Set-Cookie` | Store a cookie in the client | `session=abc; HttpOnly; Secure` |
| `Cache-Control` | Caching rules | `max-age=60`, `no-store` |
| `ETag` | Version identifier of the representation | `"v7-a91f"` |
| `WWW-Authenticate` | How to authenticate (sent with `401`) | `Bearer realm="api"` |
| `Retry-After` | Seconds to wait (with `429`, `503`) | `30` |
| `Access-Control-Allow-Origin` | CORS permission | `https://app.example.com` |
| `Content-Encoding` | Compression applied to the body | `gzip` |

Custom headers conventionally use a descriptive name (for example `X-Request-ID`); the `X-` prefix is no longer recommended for new headers but is still widely seen.

---

## 7. Request Bodies and Content Types

| `Content-Type` | Used for | Example body |
|---|---|---|
| `application/json` | API payloads | `{"name":"Asha"}` |
| `application/x-www-form-urlencoded` | Simple HTML forms | `name=Asha&age=22` |
| `multipart/form-data` | File uploads and mixed forms | Boundary-separated parts |
| `text/plain`, `text/html` | Plain text / HTML | |
| `application/octet-stream` | Raw binary | |

Parameters can travel in four places:

| Location | Example | Typical use |
|---|---|---|
| Path | `/users/42` | Identify the resource |
| Query string | `?page=2&sort=name` | Filter, sort, paginate |
| Headers | `Authorization: Bearer ...` | Credentials, metadata |
| Body | JSON | Data to create or change |

---

## 8. Statelessness, Cookies, and Sessions

HTTP does not remember previous requests. State is layered on top:

| Mechanism | How it works | Typical use |
|---|---|---|
| Cookie | Server sends `Set-Cookie`; browser returns `Cookie` on every request | Server-side sessions |
| Bearer token (JWT) | Client stores token and sends `Authorization` header | Stateless API authentication |
| API key | Static key in a header or query | Service-to-service access |

Secure cookie attributes:

```http
Set-Cookie: session=abc123; HttpOnly; Secure; SameSite=Lax; Max-Age=3600; Path=/
```

| Attribute | Effect |
|---|---|
| `HttpOnly` | JavaScript cannot read the cookie (limits XSS theft) |
| `Secure` | Sent over HTTPS only |
| `SameSite` | Restricts cross-site sending (CSRF defense) |
| `Max-Age` / `Expires` | Lifetime |

---

## 9. Caching

| Mechanism | Header(s) | Behavior |
|---|---|---|
| Freshness | `Cache-Control: max-age=60` | Reuse the response for 60 seconds without asking the server |
| No caching | `Cache-Control: no-store` | Never store (sensitive data) |
| Validation | `ETag` + `If-None-Match` | Client asks "still valid?"; server answers `304 Not Modified` |
| Time-based validation | `Last-Modified` + `If-Modified-Since` | Same idea using timestamps |

```http
GET /v1/products HTTP/1.1
If-None-Match: "v7-a91f"

HTTP/1.1 304 Not Modified
ETag: "v7-a91f"
```

---

## 10. HTTPS and TLS

| Concept | Explanation |
|---|---|
| HTTPS | HTTP carried inside a TLS-encrypted connection |
| Confidentiality | Third parties cannot read the traffic |
| Integrity | Data cannot be altered undetected |
| Authentication | Certificate proves the server's identity |
| Certificate authority (CA) | Trusted issuer that signs server certificates |

Always use HTTPS for anything involving credentials or personal data; browsers also require it for many modern features.

---

## 11. HTTP Versions

| Version | Key characteristics |
|---|---|
| HTTP/1.0 | One request per connection |
| HTTP/1.1 | Persistent connections (keep-alive), `Host` header, chunked transfer; one request at a time per connection (head-of-line blocking) |
| HTTP/2 | Binary framing, multiplexing many requests over one connection, header compression |
| HTTP/3 | Runs over QUIC (UDP); faster connection setup, avoids TCP head-of-line blocking |

Application code usually does not change between versions; the semantics (methods, headers, status codes) are the same.

---

## 12. Redirects

| Code | Meaning | Method preserved? |
|---|---|---|
| `301` | Moved permanently | May change to GET |
| `302` | Found (temporary) | May change to GET |
| `303` | See Other | Changes to GET |
| `307` | Temporary redirect | Yes |
| `308` | Permanent redirect | Yes |

```http
HTTP/1.1 301 Moved Permanently
Location: https://example.com/new-path
```

---

## 13. Try It: Inspecting HTTP with curl

```bash
# -i prints response headers; -v shows the full request/response exchange
curl -i https://httpbin.org/get

# POST JSON
curl -i -X POST https://httpbin.org/post \
  -H "Content-Type: application/json" \
  -d '{"name":"Asha"}'

# Send a bearer token
curl -i https://httpbin.org/bearer -H "Authorization: Bearer test123"

# Conditional request and a custom header
curl -i https://httpbin.org/etag/abc -H 'If-None-Match: "abc"'
```

## 14. A Raw HTTP Server (Understanding What Frameworks Hide)

Python standard library:

```python
from http.server import BaseHTTPRequestHandler, HTTPServer
import json

class Handler(BaseHTTPRequestHandler):
    def do_GET(self):
        if self.path == "/health":
            body = json.dumps({"status": "ok"}).encode()
            self.send_response(200)
            self.send_header("Content-Type", "application/json")
            self.send_header("Content-Length", str(len(body)))
            self.end_headers()
            self.wfile.write(body)
        else:
            self.send_response(404)
            self.end_headers()

HTTPServer(("127.0.0.1", 8000), Handler).serve_forever()
```

Node.js standard library:

```javascript
const http = require("http");

http.createServer((req, res) => {
  if (req.method === "GET" && req.url === "/health") {
    res.writeHead(200, { "Content-Type": "application/json" });
    res.end(JSON.stringify({ status: "ok" }));
  } else {
    res.writeHead(404);
    res.end();
  }
}).listen(8000);
```

Flask, FastAPI, and Express are layers over exactly this: parse the request line and headers, route by method and path, write a status line, headers, and body.

---

## Summary

| Question | Short answer |
|---|---|
| What is HTTP? | A stateless, text-based request-response protocol between client and server |
| What are the parts of a request? | Method, path (+query), version, headers, optional body |
| What are the parts of a response? | Status code, headers, optional body |
| How is state kept? | Cookies, tokens, or API keys layered on top of HTTP |
| Difference between HTTP and HTTPS? | HTTPS is HTTP inside TLS: encrypted, integrity-protected, server-authenticated |
