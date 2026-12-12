# 03 - API Design

A well-designed API is predictable, consistent, evolvable, and hard to misuse. This document starts with what an API is and how web APIs work, then covers the design decisions that come up in almost every REST API.

---

## 1. What is an API?

An **API (Application Programming Interface)** is a defined contract that lets one piece of software request services or data from another without knowing how it is implemented internally.

| Aspect | Explanation |
|---|---|
| Purpose | Expose capabilities (data, actions) through a stable, documented interface |
| Contract | Defines what can be requested, the input format, the output format, and the possible errors |
| Abstraction | The consumer does not need to know the database, language, or internal logic behind it |
| Analogy | A restaurant menu and waiter: the customer orders from the menu (API) and never enters the kitchen (implementation) |

Why APIs matter:

| Benefit | Example |
|---|---|
| Decoupling | A mobile app and a website use the same backend |
| Reuse | One payments API serves many products |
| Integration | Your app uses third-party services (maps, payments, email) |
| Independent evolution | The backend can be rewritten while the contract stays the same |
| Security boundary | Access, validation, and rate limits are enforced in one place |

---

## 2. Types of APIs

| Type | Description | Example |
|---|---|---|
| Library / language API | Functions and classes exposed by a package | `requests.get(...)`, Python's `os` module |
| Operating system API | System calls exposed to programs | File and network operations |
| Web API | Accessed over a network, usually HTTP | Stripe, GitHub, your own FastAPI service |

By audience:

| Visibility | Who uses it |
|---|---|
| Private (internal) | Only your own teams and services |
| Partner | Selected external organizations |
| Public (open) | Any registered developer |

Common web API styles:

| Style | Idea | Typical use |
|---|---|---|
| REST | Resources and standard HTTP methods | General-purpose web and mobile backends |
| GraphQL | Single endpoint; client specifies the exact fields | Complex or nested data needs |
| gRPC | Binary protocol with strict contracts (Protocol Buffers) | Service-to-service communication |
| WebSocket | Persistent two-way connection | Chat, live updates |
| Webhook | Server calls your URL when an event happens | Payment confirmations, CI notifications |

---

## 3. How a Web API Works

```text
Client (browser / mobile app / another service)
        |  1. HTTP request
        v
   API server  --->  validates, authenticates, applies business logic
        |                         |
        |  3. HTTP response       |  2. reads/writes
        v                         v
Client receives JSON          Database / other services
```

| Step | What happens |
|---|---|
| 1 | The client sends an HTTP request: method, URL, headers, optional body |
| 2 | The server authenticates the caller, validates input, runs logic, and talks to the database |
| 3 | The server returns an HTTP response: status code, headers, body (usually JSON) |

---

## 4. Anatomy of a Request and Response

```http
POST /api/v1/users HTTP/1.1
Host: api.example.com
Content-Type: application/json
Authorization: Bearer eyJhbGciOi...

{"name": "Asha", "email": "asha@example.com"}
```

```http
HTTP/1.1 201 Created
Content-Type: application/json
Location: /api/v1/users/42

{"id": 42, "name": "Asha", "email": "asha@example.com"}
```

| Part | Request | Response |
|---|---|---|
| Start line | Method + path (`POST /api/v1/users`) | Status code + reason (`201 Created`) |
| Headers | Metadata: `Content-Type`, `Authorization`, `Accept` | Metadata: `Content-Type`, `Location`, `Cache-Control` |
| Body | Data sent to the server (JSON) | Data returned to the client (JSON) |
| Query string | `?page=2&limit=10` for filtering and paging | Not applicable |

Calling an API from code:

```python
import requests

res = requests.post(
    "https://api.example.com/api/v1/users",
    json={"name": "Asha", "email": "asha@example.com"},
    headers={"Authorization": "Bearer <token>"},
    timeout=10,
)
print(res.status_code, res.json())
```

```javascript
const res = await fetch("https://api.example.com/api/v1/users", {
  method: "POST",
  headers: { "Content-Type": "application/json", Authorization: "Bearer <token>" },
  body: JSON.stringify({ name: "Asha", email: "asha@example.com" }),
});
console.log(res.status, await res.json());
```

---

## 5. What Makes an API Good

| Quality | Meaning |
|---|---|
| Consistent | Same naming, error format, and conventions everywhere |
| Predictable | Behavior matches what the URL and method suggest |
| Well documented | Every endpoint, parameter, and error is described (OpenAPI) |
| Secure | Authentication, authorization, validation, rate limits |
| Evolvable | Versioned; changes do not silently break clients |
| Observable | Request IDs, logging, and meaningful errors |

---

## 6. Naming and URL Structure

| Rule | Example |
|---|---|
| Plural nouns for collections | `/users`, `/products` |
| Lowercase with hyphens | `/order-items` (not `/orderItems` or `/order_items`) |
| No verbs in the path | `GET /users`, not `GET /getUsers` |
| Identify items by ID | `/users/42` |
| Nest only true ownership, max two levels | `/users/42/orders` |
| No trailing slashes or file extensions | `/users`, not `/users/` or `/users.json` |
| Actions that are not CRUD as sub-resources | `POST /orders/7/cancel` |

Query parameters are for filtering, sorting, and paging the collection, never for identifying the resource itself.

---

## 7. HTTP Methods: Semantics

| Method | Purpose | Safe | Idempotent | Request body | Typical success |
|---|---|---|---|---|---|
| `GET` | Retrieve | Yes | Yes | No | `200` |
| `POST` | Create / trigger action | No | No | Yes | `201`, `202` |
| `PUT` | Replace entire resource | No | Yes | Yes | `200`, `204` |
| `PATCH` | Partial update | No | Not guaranteed | Yes | `200` |
| `DELETE` | Remove | No | Yes | Usually no | `204` |
| `HEAD` | Like GET, headers only | Yes | Yes | No | `200` |
| `OPTIONS` | Describe allowed methods (CORS preflight) | Yes | Yes | No | `204` |

Definitions: **safe** means the call does not change server state; **idempotent** means N identical calls leave the same final state as one call.

PUT versus PATCH on a stored user `{"name":"Asha","age":22,"city":"Jaipur"}`:

```http
PUT /users/42
{"name": "Asha K"}
```
Result: `age` and `city` are cleared or defaulted, because `PUT` replaces the whole resource.

```http
PATCH /users/42
{"name": "Asha K"}
```
Result: only `name` changes; `age` and `city` stay.

---

## 8. Versioning

| Strategy | Example | Pros | Cons |
|---|---|---|---|
| URL path | `/api/v1/users` | Explicit, easy to route and test | URL changes between versions |
| Header | `Accept: application/vnd.myapp.v2+json` | Clean URLs | Harder to test in a browser |
| Query parameter | `/users?version=2` | Easy | Pollutes the URL; weak convention |

URL-path versioning is the most widely used. Increment the major version only for breaking changes. Adding optional fields or new endpoints is non-breaking.

| Breaking change | Non-breaking change |
|---|---|
| Removing or renaming a field | Adding an optional response field |
| Changing a field's type | Adding a new endpoint |
| Making an optional parameter required | Adding an optional query parameter |
| Changing error semantics | Adding a new enum value (if clients tolerate unknowns) |

---

## 9. Pagination

| Type | Request | Pros | Cons |
|---|---|---|---|
| Offset / limit | `?offset=40&limit=20` | Simple, random page access | Slow for large offsets; rows shift if data changes mid-browse |
| Page number | `?page=3&size=20` | UI-friendly | Same as offset |
| Cursor (keyset) | `?after=1042&limit=20` | Fast and stable on large or live data | No jumping to arbitrary page |

Keyset pagination in SQL (uses the index; cost does not grow with page depth):

```sql
SELECT id, name FROM products
WHERE id > :last_seen_id
ORDER BY id
LIMIT 20;
```

Typical response envelope:

```json
{
  "data": [ { "id": 1043, "name": "Pen" } ],
  "pagination": { "limit": 20, "next_cursor": "1062", "has_more": true }
}
```

Always enforce a maximum `limit` (for example 100) to protect the server.

---

## 10. Filtering, Sorting, Searching, Field Selection

| Need | Convention |
|---|---|
| Filter | `GET /products?category=books&min_price=100` |
| Sort | `GET /products?sort=-price,name` (prefix `-` for descending) |
| Search | `GET /products?q=python` |
| Sparse fields | `GET /users?fields=id,name` |
| Date ranges | `GET /orders?created_from=2026-01-01&created_to=2026-01-31` |

Whitelist sortable and filterable fields on the server; never pass raw user input into `ORDER BY` or `WHERE` clauses.

---

## 11. Status Codes

| Range | Code | Name | Use when |
|---|---|---|---|
| 2xx | `200` | OK | Successful read or update |
| | `201` | Created | Resource created (include `Location`) |
| | `202` | Accepted | Request accepted for asynchronous processing |
| | `204` | No Content | Success with no body (delete, some updates) |
| 3xx | `304` | Not Modified | Conditional GET; client cache still valid |
| 4xx | `400` | Bad Request | Malformed syntax or invalid parameters |
| | `401` | Unauthorized | Missing or invalid credentials |
| | `403` | Forbidden | Authenticated but not permitted |
| | `404` | Not Found | Resource does not exist |
| | `405` | Method Not Allowed | Method not supported on this route |
| | `409` | Conflict | Duplicate or state conflict |
| | `415` | Unsupported Media Type | Body format not supported |
| | `422` | Unprocessable Entity | Well-formed but fails validation |
| | `429` | Too Many Requests | Rate limit exceeded |
| 5xx | `500` | Internal Server Error | Unexpected server fault |
| | `502` / `503` / `504` | Bad Gateway / Unavailable / Timeout | Upstream or capacity problems |

---

## 12. Error Format

Use one structure everywhere. A pragmatic JSON shape, loosely based on RFC 7807 (Problem Details):

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Request validation failed",
    "details": [
      { "field": "email", "issue": "must be a valid email address" }
    ],
    "request_id": "c1f3a7e2"
  }
}
```

| Element | Purpose |
|---|---|
| `code` | Stable machine-readable identifier for client logic |
| `message` | Human-readable summary |
| `details` | Per-field information for validation errors |
| `request_id` | Correlates the response with server logs |

Never leak stack traces or SQL errors to clients.

---

## 13. Idempotency Keys for Safe Retries

`POST` is not idempotent, so a network retry can create duplicates. The client sends a unique key; the server stores the first result and replays it.

```http
POST /payments
Idempotency-Key: 8f14e45f-ceea-467a-9575-1a7a6c1b6a0d
```

```python
def create_payment(key, payload):
    saved = store.get(key)
    if saved:
        return saved                 # same response, no second charge
    result = process(payload)
    store.set(key, result, ttl=86400)
    return result
```

---

## 14. Rate Limiting and Response Headers

| Header | Meaning |
|---|---|
| `X-RateLimit-Limit` | Requests allowed per window |
| `X-RateLimit-Remaining` | Requests left in the window |
| `Retry-After` | Seconds to wait after a `429` |

---

## 15. Bulk Operations and Long-Running Work

| Scenario | Approach |
|---|---|
| Create many items | `POST /items/bulk` with an array; return per-item results |
| Long-running task (report, import) | Return `202 Accepted` with `Location: /jobs/55`; client polls `GET /jobs/55` |
| Large file upload | `multipart/form-data` or pre-signed storage URLs |

---

## 16. Security Baseline

| Concern | Practice |
|---|---|
| Transport | HTTPS only |
| Authentication | JWT or OAuth 2.0 bearer tokens |
| Authorization | Check ownership on every resource access, not only at login |
| Input | Validate type, length, range, and format; reject unknown fields where appropriate |
| Output | Return only intended fields; never password hashes |
| Abuse | Rate limiting and request size limits |
| Browsers | Configure CORS to specific origins |

---

## 17. Documentation

Publish an OpenAPI (Swagger) specification. FastAPI generates it automatically; Flask needs an extension such as `flask-smorest` or `flasgger`.

---

## Design Checklist

```text
[ ] Plural nouns, no verbs in URLs
[ ] Correct method and status code per action
[ ] Versioned under /api/v1
[ ] Pagination with a maximum page size
[ ] Whitelisted filters and sort fields
[ ] Consistent error envelope with request_id
[ ] Idempotency strategy for POSTs that matter
[ ] Rate limiting and authentication in place
[ ] OpenAPI documentation published
```
