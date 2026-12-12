# 03 - Interview Q&A: HTTP

---

## 1. Fundamentals

| # | Question | Answer |
|---|---|---|
| 1 | What is HTTP? | An application-layer, request-response protocol used by clients and servers to exchange resources on the web. It is stateless and text-based at the header level. |
| 2 | What does stateless mean in HTTP? | The server treats each request independently and keeps no memory of previous ones. Sessions, cookies, or tokens add state on top. |
| 3 | What happens when you type a URL in the browser? | DNS lookup, TCP connection, TLS handshake (for HTTPS), HTTP request, server processing, HTTP response, then the browser renders the result. |
| 4 | HTTP vs HTTPS? | HTTPS is HTTP over TLS: encrypted, integrity-protected, and the server is authenticated by a certificate. |
| 5 | What are the parts of an HTTP request? | Request line (method, path, version), headers, blank line, optional body. |
| 6 | What are the parts of an HTTP response? | Status line (version, code, reason), headers, blank line, optional body. |
| 7 | Default ports? | 80 for HTTP, 443 for HTTPS. |
| 8 | HTTP/1.1 vs HTTP/2 vs HTTP/3? | 1.1: persistent connections but one request at a time per connection. 2: multiplexing and header compression over one connection. 3: runs over QUIC (UDP) for faster setup and no TCP head-of-line blocking. |

---

## 2. Methods

| # | Question | Answer |
|---|---|---|
| 9 | GET vs POST? | `GET` retrieves, is safe and idempotent, has no body, and is cacheable. `POST` submits data or triggers processing, is not idempotent, and carries a body. |
| 10 | PUT vs PATCH? | `PUT` replaces the entire resource; `PATCH` changes only the supplied fields. |
| 11 | PUT vs POST? | `PUT` targets a specific URI and is idempotent. `POST` targets a collection or processor and is not. |
| 12 | What is idempotency? | Repeating the same request leaves the server in the same state as sending it once. `GET`, `PUT`, `DELETE`, `HEAD`, `OPTIONS` are idempotent. |
| 13 | What is a safe method? | One that does not modify server state: `GET`, `HEAD`, `OPTIONS`. |
| 14 | Is DELETE idempotent? | Yes. The final state (resource absent) is the same even if later calls return `404`. |
| 15 | Why should `GET` never change data? | Browsers, crawlers, link prefetchers, and caches assume it is safe and may repeat it automatically. |
| 16 | What does OPTIONS do? | Reports the methods and headers a resource supports; browsers send it as a CORS preflight before certain cross-origin requests. |
| 17 | Can GET have a body? | The spec does not forbid it, but semantics are undefined and many servers and proxies ignore or reject it. Avoid it. |

---

## 3. Headers, Cookies, Caching

| # | Question | Answer |
|---|---|---|
| 18 | `Content-Type` vs `Accept`? | `Content-Type` describes the format of the body being sent; `Accept` lists the formats the client wants back. |
| 19 | What is the `Authorization` header? | Carries credentials, for example `Bearer <token>` or `Basic <base64>`. |
| 20 | How do cookies work? | The server sends `Set-Cookie`; the browser stores it and sends it back in `Cookie` on later requests to that site. |
| 21 | What do `HttpOnly`, `Secure`, `SameSite` do? | `HttpOnly` hides the cookie from JavaScript, `Secure` restricts it to HTTPS, `SameSite` limits cross-site sending to reduce CSRF. |
| 22 | Cookies vs tokens (JWT)? | Cookies are stored and sent automatically by the browser, typically with server-side sessions. A JWT is sent explicitly in a header and keeps the server stateless. |
| 23 | What is `ETag`? | An identifier for a version of a resource. Clients send it back with `If-None-Match`; if unchanged, the server returns `304` with no body. |
| 24 | What do `max-age` and `no-store` mean in `Cache-Control`? | `max-age=N` allows reuse for N seconds without asking the server; `no-store` forbids storing the response at all. |
| 25 | What is keep-alive? | Reusing one TCP connection for multiple requests to avoid repeated handshakes. |
| 26 | What is CORS in one sentence? | A browser mechanism where the server uses headers such as `Access-Control-Allow-Origin` to permit cross-origin requests that would otherwise be blocked by the same-origin policy. |

---

## 4. Status Codes

| # | Question | Answer |
|---|---|---|
| 27 | What do the five classes mean? | 1xx informational, 2xx success, 3xx redirection, 4xx client error, 5xx server error. |
| 28 | 200 vs 201 vs 204? | `200` success with body, `201` resource created (with `Location`), `204` success with no body. |
| 29 | 401 vs 403? | `401`: not authenticated. `403`: authenticated but not authorized. |
| 30 | 400 vs 422? | `400`: malformed request. `422`: well-formed but fails validation or business rules. |
| 31 | 301 vs 302 vs 307? | `301` permanent, `302` temporary (may change method to GET), `307` temporary with method preserved. |
| 32 | 502 vs 503 vs 504? | `502`: invalid response from upstream. `503`: unavailable or overloaded. `504`: upstream timed out. |
| 33 | When return 409? | Duplicate unique values or conflicting state, such as an update based on stale data. |
| 34 | When return 429? | Rate limit exceeded; include `Retry-After`. |
| 35 | Should a missing record return 404 or empty 200? | A missing single resource returns `404`. An empty collection returns `200` with an empty list. |
| 36 | Why not return 200 with an error message? | Clients, load balancers, and monitoring rely on status codes; hiding failures in `200` breaks retries, alerting, and error handling. |

---

## 5. Scenario Questions

| # | Scenario | Good answer |
|---|---|---|
| 37 | A client retries a payment `POST` after a timeout and the customer is charged twice. How do you prevent it? | Require an `Idempotency-Key` header; store the result for that key and return the stored response for repeats. |
| 38 | A browser reports a CORS error but the API works in Postman. Why? | CORS is enforced by browsers only. The server must return the right `Access-Control-Allow-*` headers and handle the `OPTIONS` preflight; Postman does not enforce it. |
| 39 | An endpoint returns a large JSON list that rarely changes. How do you make it cheaper? | Add `ETag` or `Last-Modified` with conditional requests (`304`), `Cache-Control` where appropriate, compression, and pagination. |
| 40 | Users report random logouts behind a load balancer. | With server-side in-memory sessions, requests may hit different instances. Use a shared session store, sticky sessions, or stateless tokens. |
| 41 | A long report takes 2 minutes to generate. How do you design the endpoint? | Return `202 Accepted` with `Location: /jobs/<id>`; the client polls the job endpoint, or you use a webhook or WebSocket for completion. |
| 42 | An API returns 500 for invalid email input. What is wrong? | Validation failures are client errors: return `400` or `422` with details. Reserve `5xx` for server faults. |

---

## 6. Debugging an API Call: Checklist

```bash
curl -i -X POST https://api.example.com/v1/users \
  -H "Content-Type: application/json" \
  -H "Authorization: Bearer $TOKEN" \
  -d '{"name":"Asha","email":"asha@example.com"}'
```

| Symptom | Likely cause | What to check |
|---|---|---|
| `400` | Invalid JSON | Quotes, trailing commas, `Content-Type` header |
| `401` | Missing or expired token | `Authorization` header format |
| `403` | Insufficient permission | Role or scope of the token |
| `404` | Wrong path or ID | Base URL, version prefix, trailing slash |
| `405` | Wrong method | Method vs route definition; `Allow` header |
| `415` | Wrong body format | `Content-Type: application/json` |
| `422` | Failed validation | Response `details` for the failing field |
| `429` | Rate limited | `Retry-After`, request volume |
| `500` | Server bug | Server logs, using the `request_id` |
| `502`/`504` | Upstream failure or timeout | Proxy and upstream service health |
| CORS error in browser | Missing CORS headers | `Access-Control-Allow-Origin`, preflight handling |

---

## 7. Rapid-Fire Answers

| Prompt | Expected answer |
|---|---|
| Name three safe methods | GET, HEAD, OPTIONS |
| Name three idempotent unsafe methods | PUT, DELETE (and arguably PATCH depending on design) |
| Which header carries a JWT? | `Authorization: Bearer <token>` |
| Which header tells where a created resource is? | `Location` |
| Which code for a successful delete? | `204` |
| Which code after exceeding a rate limit? | `429` |
| What proves a server's identity in HTTPS? | Its TLS certificate signed by a trusted CA |
| What does `304` mean? | Cached copy is still valid; no body sent |
