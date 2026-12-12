# 02 - HTTP Status Codes

A status code is a three-digit number in the response that tells the client what happened. Clients use it for logic (retry, re-authenticate, show an error); humans use it for debugging. Returning the correct code is one of the clearest signs of a well-built API.

| Class | Range | Meaning | Who is at fault |
|---|---|---|---|
| 1xx | 100-199 | Informational: request received, continue | n/a |
| 2xx | 200-299 | Success | n/a |
| 3xx | 300-399 | Redirection: further action needed | n/a |
| 4xx | 400-499 | Client error | The caller |
| 5xx | 500-599 | Server error | The server |

---

## 1. 1xx - Informational

| Code | Name | Use |
|---|---|---|
| `100` | Continue | Server accepted the headers; client may send the body (used with `Expect: 100-continue` for large uploads) |
| `101` | Switching Protocols | Upgrade to another protocol, for example WebSocket |
| `103` | Early Hints | Lets the browser preload resources before the final response |

Rarely handled by application code.

---

## 2. 2xx - Success

| Code | Name | Use when | Body? |
|---|---|---|---|
| `200` | OK | Successful `GET`, or `PUT`/`PATCH` returning the updated resource | Yes |
| `201` | Created | A resource was created (`POST`); include `Location` | Usually the new resource |
| `202` | Accepted | Request accepted but processing is asynchronous (job queued) | Optional job info |
| `204` | No Content | Success with nothing to return (`DELETE`, some `PUT`) | No |
| `206` | Partial Content | Range request (video streaming, resumable downloads) | Partial bytes |

```python
# Flask
return jsonify(user), 201, {"Location": f"/users/{user['id']}"}
return "", 204
```

```python
# FastAPI
@app.post("/users", status_code=201)
@app.delete("/users/{id}", status_code=204)
```

Asynchronous work with `202`:

```http
POST /reports HTTP/1.1

HTTP/1.1 202 Accepted
Location: /jobs/55
```

The client then polls `GET /jobs/55` until it reports completion.

---

## 3. 3xx - Redirection

| Code | Name | Meaning | Method preserved |
|---|---|---|---|
| `301` | Moved Permanently | Resource has a new permanent URL; clients and search engines update | May become GET |
| `302` | Found | Temporary redirect | May become GET |
| `303` | See Other | After a `POST`, go `GET` another URL | Becomes GET |
| `304` | Not Modified | Conditional request: cached copy is still valid; no body | n/a |
| `307` | Temporary Redirect | Temporary; repeat the same method and body | Yes |
| `308` | Permanent Redirect | Permanent; repeat the same method and body | Yes |

Use `307`/`308` when you must keep a `POST` a `POST`.

---

## 4. 4xx - Client Errors

| Code | Name | Use when |
|---|---|---|
| `400` | Bad Request | Malformed syntax, invalid JSON, invalid parameter values |
| `401` | Unauthorized | Missing, expired, or invalid credentials (really "unauthenticated") |
| `403` | Forbidden | Authenticated, but not permitted to do this |
| `404` | Not Found | Resource does not exist (or is deliberately hidden) |
| `405` | Method Not Allowed | Route exists, method does not; include `Allow` header |
| `406` | Not Acceptable | Cannot produce a format the client accepts |
| `408` | Request Timeout | Client took too long to send the request |
| `409` | Conflict | Duplicate unique value, or state conflict (stale update) |
| `410` | Gone | Resource existed but was permanently removed |
| `413` | Payload Too Large | Body exceeds the limit |
| `415` | Unsupported Media Type | `Content-Type` not supported |
| `422` | Unprocessable Entity | Well-formed request that fails validation or business rules |
| `429` | Too Many Requests | Rate limit exceeded; include `Retry-After` |

---

## 5. 5xx - Server Errors

| Code | Name | Use when |
|---|---|---|
| `500` | Internal Server Error | Unhandled exception or bug |
| `501` | Not Implemented | Endpoint or method not supported by the server |
| `502` | Bad Gateway | A proxy or gateway got an invalid response from the upstream service |
| `503` | Service Unavailable | Server overloaded or in maintenance; include `Retry-After` |
| `504` | Gateway Timeout | A proxy timed out waiting for the upstream service |

A `5xx` should always mean "the fault is ours". Never return `500` for bad user input; that belongs in `4xx`.

---

## 6. Commonly Confused Pairs

| Pair | Distinction |
|---|---|
| `401` vs `403` | `401`: we do not know who you are (log in). `403`: we know who you are and you may not do this. |
| `400` vs `422` | `400`: the request is unreadable or structurally wrong. `422`: readable but semantically invalid (for example `age: -5`). Many APIs use `400` for both; be consistent. |
| `404` vs `410` | `404`: not found (maybe never existed). `410`: existed and was deliberately removed. |
| `200` vs `201` vs `204` | `200`: success with body. `201`: created. `204`: success without body. |
| `301` vs `302` | `301`: permanent; clients cache it. `302`: temporary. |
| `302` vs `307` | `307` guarantees the method and body are preserved. |
| `502` vs `503` vs `504` | `502`: bad upstream reply. `503`: unavailable or overloaded. `504`: upstream timed out. |
| `403` vs `404` | Return `404` instead of `403` to avoid revealing that a private resource exists. |

---

## 7. Choosing the Right Code: Decision Flow

```text
Did the request succeed?
 |- Yes
 |   |- Created something?            -> 201 (+ Location)
 |   |- Accepted for later work?      -> 202
 |   |- Nothing to return?            -> 204
 |   |- Otherwise                     -> 200
 |
 |- No, caller's fault?
 |   |- Malformed / bad syntax        -> 400
 |   |- Not logged in / bad token     -> 401
 |   |- Logged in, not allowed        -> 403
 |   |- Resource missing              -> 404
 |   |- Duplicate / state conflict    -> 409
 |   |- Fails validation rules        -> 422
 |   |- Too many requests             -> 429
 |
 |- No, server's fault?
     |- Unexpected bug                -> 500
     |- Upstream broken               -> 502
     |- Overloaded / maintenance      -> 503
     |- Upstream timed out            -> 504
```

---

## 8. CRUD Endpoint to Status Code Map

| Endpoint | Success | Typical failures |
|---|---|---|
| `POST /users` | `201` | `400` bad JSON, `409` duplicate email, `422` invalid field, `401` unauthenticated |
| `GET /users` | `200` | `401`, `403` |
| `GET /users/42` | `200` | `404`, `401`, `403` |
| `PUT /users/42` | `200` or `204` | `404`, `422`, `409`, `401`, `403` |
| `PATCH /users/42` | `200` | `404`, `422`, `409`, `401`, `403` |
| `DELETE /users/42` | `204` | `404`, `409` (still referenced), `401`, `403` |

---

## 9. Returning Codes in Code

FastAPI:

```python
from fastapi import FastAPI, HTTPException, status

app = FastAPI()

@app.get("/users/{user_id}")
def get_user(user_id: int):
    user = repo.find(user_id)
    if user is None:
        raise HTTPException(status_code=status.HTTP_404_NOT_FOUND, detail="User not found")
    return user

@app.post("/users", status_code=status.HTTP_201_CREATED)
def create_user(payload: UserIn):
    if repo.email_exists(payload.email):
        raise HTTPException(status_code=status.HTTP_409_CONFLICT, detail="Email already registered")
    return repo.create(payload)
```

Flask:

```python
@app.get("/users/<int:user_id>")
def get_user(user_id):
    user = repo.find(user_id)
    if user is None:
        return jsonify(error="User not found"), 404
    return jsonify(user), 200
```

Express:

```javascript
app.get("/users/:id", (req, res) => {
  const user = repo.find(Number(req.params.id));
  if (!user) return res.status(404).json({ error: "User not found" });
  res.status(200).json(user);
});
```

Rate limiting response:

```http
HTTP/1.1 429 Too Many Requests
Retry-After: 30
Content-Type: application/json

{"error": {"code": "RATE_LIMITED", "message": "Try again in 30 seconds"}}
```

---

## 10. Common Mistakes

| Mistake | Problem | Correct approach |
|---|---|---|
| `200` with `{"error": "..."}` | Clients and monitoring cannot detect failures | Use the proper `4xx`/`5xx` |
| `500` for validation errors | Hides client mistakes as server faults, triggers false alerts | `400` or `422` |
| `404` for an empty list | An empty collection is a valid result | `200` with `[]` |
| `401` for permission problems | Causes clients to redirect to login repeatedly | `403` |
| `200` for creation | Loses the semantic and `Location` information | `201` |
| Leaking stack traces in `5xx` bodies | Security risk | Log server-side; return a generic message and `request_id` |

---

## Summary

| Question | Short answer |
|---|---|
| What do the classes mean? | 2xx success, 3xx redirect, 4xx client fault, 5xx server fault |
| Create succeeded? | `201` with `Location` |
| Delete succeeded? | `204` |
| Not logged in vs not allowed? | `401` vs `403` |
| Bad input? | `400` (malformed) or `422` (fails validation) |
| Too many requests? | `429` with `Retry-After` |
