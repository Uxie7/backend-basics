# 07 - Interview Q&A: REST and CRUD

Answers are written the way they would be spoken in an interview: direct first, detail second.

---

## 1. Fundamentals

| # | Question | Answer |
|---|---|---|
| 1 | What is CRUD? | Create, Read, Update, Delete: the four basic operations on persistent data. It applies at the database, application, and API level. |
| 2 | Map CRUD to HTTP and SQL. | Create: `POST`/`INSERT`. Read: `GET`/`SELECT`. Update: `PUT` or `PATCH`/`UPDATE`. Delete: `DELETE`/`DELETE`. |
| 3 | What is a REST API? | An API that models the system as resources identified by URIs and manipulated through standard HTTP methods, with stateless requests and appropriate status codes. |
| 4 | Is CRUD the same as REST? | No. CRUD describes what operations exist; REST describes how to design an API around resources. A REST API usually implements CRUD, but a CRUD API is not automatically RESTful (for example `POST /deleteUser`). |
| 5 | What does stateless mean? | The server stores no client session state between requests; each request carries what is needed (such as a bearer token). This lets any instance serve any request. |
| 6 | Name the REST constraints. | Client-server, stateless, cacheable, uniform interface, layered system, and optional code on demand. |
| 7 | What is a resource? | Any addressable concept in the domain, such as a user or an order, identified by a URI like `/users/42`. |

---

## 2. HTTP Semantics

| # | Question | Answer |
|---|---|---|
| 8 | PUT vs PATCH? | `PUT` replaces the entire resource (omitted fields are reset); `PATCH` modifies only the fields sent. |
| 9 | PUT vs POST? | `POST` creates under a collection and the server picks the ID; it is not idempotent. `PUT` targets a specific URI and is idempotent. |
| 10 | What is idempotency? | Making the same request multiple times has the same effect as making it once. `GET`, `PUT`, `DELETE` are idempotent; `POST` is not. |
| 11 | What are safe methods? | Methods that do not change server state: `GET`, `HEAD`, `OPTIONS`. |
| 12 | Is DELETE idempotent if the second call returns 404? | Yes. Idempotency is about server state, not the response code. After one or many deletes the resource is gone. |
| 13 | Status code for a successful create? | `201 Created`, with a `Location` header and the new resource in the body. |
| 14 | Status code for a successful delete? | `204 No Content` (or `200` if a body is returned). |
| 15 | 401 vs 403? | `401`: not authenticated (missing or invalid credentials). `403`: authenticated but not allowed to do this. |
| 16 | 400 vs 422? | `400`: request is malformed (bad JSON, bad syntax). `422`: syntactically valid but fails validation rules. |
| 17 | When use 409? | State conflicts: duplicate unique value, or an update based on stale data. |
| 18 | When use 202? | The request was accepted for asynchronous processing; return a job URL to poll. |
| 19 | Why must GET not modify data? | Browsers, crawlers, caches, and prefetchers assume `GET` is safe and may call it repeatedly. |

---

## 3. API Design

| # | Question | Answer |
|---|---|---|
| 20 | Why plural nouns in URLs? | Consistency: `/users` is the collection and `/users/42` is one member. |
| 21 | How do you model an action like "cancel order"? | As a sub-resource action, `POST /orders/7/cancel`, or by creating a resource such as `POST /cancellations`. |
| 22 | How do you version an API? | Usually in the path (`/api/v1/`). Bump the version only for breaking changes; additive changes do not need one. |
| 23 | Offset vs cursor pagination? | Offset is simple but gets slow on deep pages and can skip or repeat rows when data changes. Cursor (keyset) uses an indexed column, stays fast, and is stable, but cannot jump to arbitrary pages. |
| 24 | How do you prevent duplicate POSTs on retry? | Idempotency keys: the client sends a unique key, the server stores the first result and replays it for repeats. |
| 25 | How do you design error responses? | One consistent envelope with a stable `code`, a `message`, optional per-field `details`, and a `request_id`; correct HTTP status; no stack traces. |
| 26 | How do you filter and sort safely? | Whitelist allowed fields and map them to columns; never interpolate user input into SQL. |
| 27 | What is HATEOAS? | Responses include links to related actions and resources so clients can navigate the API dynamically. Rarely fully implemented. |
| 28 | What is the Richardson Maturity Model? | A scale from Level 0 (single endpoint RPC) through resources (1), proper verbs and status codes (2), to hypermedia (3). Level 2 is the common practical target. |

---

## 4. Concurrency, Caching, Performance

| # | Question | Answer |
|---|---|---|
| 29 | How do you handle two clients updating the same record? | Optimistic locking: include a `version` or `ETag`; the update succeeds only if the version matches, otherwise return `409` or `412 Precondition Failed`. |
| 30 | How does HTTP caching work for GET? | The server sends `ETag` and `Cache-Control`; the client revalidates with `If-None-Match` and receives `304 Not Modified` if nothing changed. |
| 31 | How do you protect a list endpoint from abuse? | Pagination with a maximum page size, rate limiting, and indexed queries. |
| 32 | Soft delete vs hard delete? | Soft delete flags the row (`deleted_at`) for recovery and audit but needs filtered queries; hard delete removes it permanently and saves space. |

---

## 5. Security

| # | Question | Answer |
|---|---|---|
| 33 | How do you secure a REST API? | HTTPS, authentication (JWT or OAuth 2.0), per-resource authorization, input validation, rate limiting, restrictive CORS, and secrets kept out of code. |
| 34 | What is an IDOR vulnerability? | Insecure direct object reference: a user changes `/orders/7` to `/orders/8` and sees someone else's data because ownership was not checked. Fix by authorizing every access. |
| 35 | How do you prevent SQL injection? | Parameterized queries or an ORM; never build SQL with string formatting. |

---

## 6. Flask and FastAPI

| # | Question | Answer |
|---|---|---|
| 36 | Flask vs FastAPI? | Flask: minimal WSGI micro-framework, you pick the tooling. FastAPI: ASGI, Pydantic validation, dependency injection, native async, automatic OpenAPI docs. |
| 37 | How does FastAPI validate requests? | Type hints and Pydantic models; failures return `422` with structured error details. |
| 38 | What does `response_model` do? | Validates and filters the response so only declared fields are returned (for example, hides password hashes). |
| 39 | `def` vs `async def` in FastAPI? | `def` runs in a thread pool and is right for blocking libraries. `async def` runs on the event loop and requires awaiting async libraries; blocking calls inside it stall all requests. |
| 40 | What are Flask Blueprints / FastAPI Routers? | Mechanisms to group related routes into modules with a shared URL prefix. |
| 41 | What is the Flask application factory? | A `create_app()` function that builds and configures the app, enabling multiple configs and clean testing. |
| 42 | How do you test the APIs? | Flask: `app.test_client()`. FastAPI: `TestClient(app)`. Use an in-memory database and, in FastAPI, `dependency_overrides` to swap dependencies. |

---

## 7. Common Whiteboard Problems

### Implement a CRUD API quickly (FastAPI skeleton to memorize)

```python
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel

app = FastAPI()

class Item(BaseModel):
    name: str

db: dict[int, dict] = {}
counter = 0

@app.post("/items", status_code=201)
def create(item: Item):
    global counter
    counter += 1
    db[counter] = {"id": counter, **item.model_dump()}
    return db[counter]

@app.get("/items/{item_id}")
def read(item_id: int):
    if item_id not in db:
        raise HTTPException(404, "Not found")
    return db[item_id]

@app.put("/items/{item_id}")
def update(item_id: int, item: Item):
    if item_id not in db:
        raise HTTPException(404, "Not found")
    db[item_id] = {"id": item_id, **item.model_dump()}
    return db[item_id]

@app.delete("/items/{item_id}", status_code=204)
def delete(item_id: int):
    if db.pop(item_id, None) is None:
        raise HTTPException(404, "Not found")
```

### Typical follow-up requests and where to extend

| Follow-up | What to add |
|---|---|
| "Add pagination" | `skip` and `limit` query params, slice the list, cap `limit` |
| "Add search" | `q: str | None = None`, filter by substring |
| "Add partial update" | `PATCH` with optional fields and `exclude_unset=True` |
| "Add validation" | `Field(min_length=..., ge=...)` on the model |
| "Persist to a database" | SQLAlchemy model plus a `get_db` dependency |
| "Protect the routes" | A `Depends(get_current_user)` that decodes a JWT |
| "Handle errors consistently" | Custom exception class and exception handler |

---

## 8. Practice Plan

| Exercise | Target |
|---|---|
| Blank-file CRUD API in FastAPI | 10 minutes |
| Same in Flask | 10 minutes |
| Add pagination, search, and validation | 10 minutes |
| Swap in-memory store for SQLite | 15 minutes |
| Explain PUT vs PATCH vs POST aloud | 2 minutes |
| Explain REST vs CRUD aloud | 2 minutes |
