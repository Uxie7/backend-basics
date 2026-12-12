# 06 - Flask vs FastAPI

Both frameworks are production-ready. The differences lie in the interface standard, built-in features, and development style.

---

## 1. WSGI vs ASGI

| | WSGI (Flask) | ASGI (FastAPI) |
|---|---|---|
| Model | Synchronous: one request occupies one worker/thread until done | Asynchronous: event loop can serve other requests while one awaits I/O |
| Protocols | HTTP only | HTTP, WebSockets, Server-Sent Events |
| Servers | Gunicorn, uWSGI, Waitress | Uvicorn, Hypercorn, Daphne |
| Concurrency approach | More workers/threads | Event loop plus workers |

Async only helps when handlers spend time waiting on I/O (database, HTTP calls). For CPU-heavy work neither framework helps; use background workers or multiple processes.

---

## 2. Feature Comparison

| Feature | Flask | FastAPI |
|---|---|---|
| Release | 2010 | 2018 |
| Philosophy | Minimal core, choose your own parts | API-first, batteries included for APIs |
| Request validation | Manual / Pydantic / Marshmallow | Built in (Pydantic) |
| Response serialization | `jsonify`, manual | `response_model`, automatic |
| Interactive API docs | Extension required | Built in (`/docs`, `/redoc`) |
| Dependency injection | Extensions / manual | Built in (`Depends`) |
| Async support | Partial (`async def` views run in a thread-bridged way) | Native |
| WebSockets | Extension (Flask-SocketIO) | Native |
| HTML templates | Jinja2 built in | Available, secondary |
| Type hints | Optional | Central |
| Ecosystem and legacy code | Very large, mature | Large and growing quickly |

---

## 3. The Same Endpoint in Both

Flask:

```python
@app.post("/users")
def create_user():
    data = request.get_json(silent=True) or {}
    errors = []
    if not isinstance(data.get("name"), str) or len(data["name"]) < 2:
        errors.append("name must be at least 2 characters")
    if "@" not in str(data.get("email", "")):
        errors.append("email is invalid")
    if errors:
        return jsonify(error=errors), 422
    user = save_user(data)
    return jsonify(id=user.id, name=user.name), 201
```

FastAPI:

```python
class UserIn(BaseModel):
    name: str = Field(min_length=2)
    email: EmailStr

class UserOut(BaseModel):
    id: int
    name: str

@app.post("/users", response_model=UserOut, status_code=201)
def create_user(payload: UserIn):
    return save_user(payload)
```

FastAPI replaces the manual validation block, the status handling, and the serialization with declarations, and also documents the endpoint in Swagger automatically.

---

## 4. Concept Equivalents

| Concept | Flask | FastAPI |
|---|---|---|
| Route | `@app.get("/x/<int:id>")` | `@app.get("/x/{id}")` |
| Group routes | Blueprint | APIRouter |
| Before/after hooks | `before_request`, `after_request` | Middleware, dependencies |
| Error response | `abort(404)` / `errorhandler` | `raise HTTPException(404)` / `exception_handler` |
| Shared resources | `g`, app context, extensions | `Depends(...)` |
| Config | `app.config` | Settings class (`pydantic-settings`) |
| Test client | `app.test_client()` | `TestClient(app)` |
| Run in production | `gunicorn "app:create_app()"` | `uvicorn main:app --workers 4` |

---

## 5. Performance: What the Numbers Mean

| Claim | Reality |
|---|---|
| "FastAPI is much faster" | True in benchmarks dominated by concurrent I/O; for a typical CRUD API with a database the DB usually dominates latency |
| "Flask cannot scale" | It scales horizontally with more workers; it just uses more processes for the same concurrency |
| "Async is always better" | Not if you call blocking libraries inside `async def`; that can be slower than plain `def` |

---

## 6. Decision Guide

| Situation | Better fit |
|---|---|
| New REST/JSON API | FastAPI |
| Need automatic OpenAPI docs and validation | FastAPI |
| Many concurrent outbound calls (microservices, AI/LLM APIs) | FastAPI |
| WebSockets or streaming | FastAPI |
| Server-rendered pages with templates | Flask |
| Small internal tool or prototype where you already know Flask | Flask |
| Existing Flask codebase or extension ecosystem dependency | Flask |
| Maximum structural freedom | Flask |

---

## 7. Migrating Flask to FastAPI (Typical Steps)

```text
1. Convert each Blueprint into an APIRouter (same URL prefixes).
2. Replace manual request parsing with Pydantic models.
3. Replace jsonify(...) with return values plus response_model.
4. Replace abort()/errorhandler with HTTPException/exception_handler.
5. Move g/app-context resources into Depends() providers.
6. Switch the server from Gunicorn (WSGI) to Uvicorn (ASGI).
```

---

## 8. Interview-Ready Answer

"Flask is a minimal WSGI micro-framework where I pick the validation, ORM, and docs tooling myself. FastAPI is an ASGI framework that uses type hints and Pydantic for automatic validation and serialization, has built-in dependency injection, native async, and generates OpenAPI docs. For a new REST API I would choose FastAPI; for template-rendered apps or when maintaining existing Flask code, Flask is a solid choice. The core concepts (routing, methods, status codes, JSON) transfer directly between them."

---

## Summary

| Question | Short answer |
|---|---|
| Why is FastAPI considered faster? | ASGI plus async I/O handling; benefits show under many concurrent I/O-bound requests |
| What validates input in FastAPI? | Pydantic models and type hints; errors return `422` |
| Where do the docs come from? | The OpenAPI schema generated from routes and models |
| When is Flask the better choice? | Template-based sites, small tools, existing Flask code |
