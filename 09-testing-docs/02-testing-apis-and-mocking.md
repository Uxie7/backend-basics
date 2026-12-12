# 02 - Testing APIs and Mocking

This file applies testing concepts to FastAPI, Flask, and Express services: test clients, isolated databases, authentication, mocking external services, and what to assert.

---

## 1. FastAPI

### Basic tests with `TestClient`

```python
# tests/test_items.py
from fastapi.testclient import TestClient
from app.main import app

client = TestClient(app)

def test_health():
    res = client.get("/health")
    assert res.status_code == 200
    assert res.json() == {"status": "ok"}

def test_create_item():
    res = client.post("/items", json={"name": "pen", "price": 10})
    assert res.status_code == 201
    body = res.json()
    assert body["name"] == "pen"
    assert "id" in body
```

### Isolated test database with dependency overrides

Tests must never touch the real database. Replace the `get_db` dependency with an in-memory SQLite session.

```python
# tests/conftest.py
import pytest
from fastapi.testclient import TestClient
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker
from sqlalchemy.pool import StaticPool

from app.main import app
from app.database import Base, get_db

engine = create_engine("sqlite://", connect_args={"check_same_thread": False}, poolclass=StaticPool)
TestingSession = sessionmaker(bind=engine, autoflush=False)


@pytest.fixture
def db():
    Base.metadata.create_all(engine)               # fresh schema for every test
    session = TestingSession()
    try:
        yield session
    finally:
        session.close()
        Base.metadata.drop_all(engine)


@pytest.fixture
def client(db):
    def override_get_db():
        yield db
    app.dependency_overrides[get_db] = override_get_db
    with TestClient(app) as c:
        yield c
    app.dependency_overrides.clear()
```

`StaticPool` keeps one in-memory database shared across connections within the test. For behavior that depends on PostgreSQL specifics (JSONB, locking, `ON CONFLICT`), test against a real PostgreSQL using a container (Testcontainers or a CI service) instead of SQLite.

### Authentication in tests

```python
# conftest.py (continued)
from app.security import create_access_token, hash_password
from app.models import User

@pytest.fixture
def user(db):
    u = User(email="asha@example.com", password_hash=hash_password("Str0ng-pass!"), role="user")
    db.add(u); db.commit(); db.refresh(u)
    return u

@pytest.fixture
def auth_headers(user):
    return {"Authorization": f"Bearer {create_access_token(user.id)}"}

@pytest.fixture
def admin_headers(db):
    admin = User(email="admin@example.com", password_hash=hash_password("x"), role="admin")
    db.add(admin); db.commit(); db.refresh(admin)
    return {"Authorization": f"Bearer {create_access_token(admin.id)}"}
```

Alternative: override the authentication dependency directly for tests that do not care about login:

```python
from app.deps import get_current_user
app.dependency_overrides[get_current_user] = lambda: User(id=1, email="t@t.com", role="admin")
```

### Parametrized validation and permission tests

```python
import pytest

@pytest.mark.parametrize("payload, expected", [
    ({"name": "pen", "price": 10}, 201),
    ({"name": "", "price": 10}, 422),
    ({"price": 10}, 422),
    ({"name": "pen", "price": -1}, 422),
    ({"name": "pen", "price": 10, "is_admin": True}, 422),      # unknown field rejected
])
def test_create_item_validation(client, auth_headers, payload, expected):
    assert client.post("/items", json=payload, headers=auth_headers).status_code == expected


def test_requires_authentication(client):
    assert client.get("/me").status_code == 401

def test_cannot_read_other_users_order(client, auth_headers, other_users_order):
    res = client.get(f"/orders/{other_users_order.id}", headers=auth_headers)
    assert res.status_code == 404                                 # hides existence

def test_admin_route_forbidden_for_normal_user(client, auth_headers):
    assert client.delete("/users/5", headers=auth_headers).status_code == 403
```

### Full CRUD flow

```python
def test_item_lifecycle(client, auth_headers):
    created = client.post("/items", json={"name": "pen", "price": 10}, headers=auth_headers)
    assert created.status_code == 201
    item_id = created.json()["id"]

    assert client.get(f"/items/{item_id}", headers=auth_headers).json()["name"] == "pen"

    updated = client.patch(f"/items/{item_id}", json={"price": 12}, headers=auth_headers)
    assert updated.status_code == 200 and updated.json()["price"] == 12

    assert client.delete(f"/items/{item_id}", headers=auth_headers).status_code == 204
    assert client.get(f"/items/{item_id}", headers=auth_headers).status_code == 404
```

### Async tests

```python
import httpx, pytest

@pytest.mark.anyio                                  # requires the anyio pytest plugin (installed with httpx/anyio)
async def test_async_client():
    transport = httpx.ASGITransport(app=app)
    async with httpx.AsyncClient(transport=transport, base_url="http://test") as ac:
        res = await ac.get("/health")
    assert res.status_code == 200
```

Use async tests when the code under test needs a running event loop (async database sessions, lifespan-managed clients); otherwise `TestClient` is simpler.

---

## 2. Flask

```python
# tests/conftest.py
import pytest
from app import create_app
from app.extensions import db as _db

@pytest.fixture
def app():
    app = create_app({"TESTING": True, "SQLALCHEMY_DATABASE_URI": "sqlite:///:memory:"})
    with app.app_context():
        _db.create_all()
        yield app
        _db.drop_all()

@pytest.fixture
def client(app):
    return app.test_client()
```

```python
def test_create_and_get(client):
    res = client.post("/api/v1/items", json={"name": "pen", "price": 5})
    assert res.status_code == 201
    item_id = res.get_json()["id"]
    assert client.get(f"/api/v1/items/{item_id}").get_json()["name"] == "pen"

def test_missing_item(client):
    res = client.get("/api/v1/items/999")
    assert res.status_code == 404
    assert res.get_json()["error"]["code"] == "NOT_FOUND"
```

The application factory pattern (`create_app`) is what makes per-test configuration easy.

---

## 3. Express (Jest and Supertest)

Export the app without calling `listen()` so tests can mount it.

```javascript
// app.js
const express = require("express");
const app = express();
app.use(express.json());
// ...routes...
module.exports = app;

// server.js
const app = require("./app");
app.listen(process.env.PORT || 3000);
```

```javascript
// tests/items.test.js
const request = require("supertest");
const app = require("../app");

describe("POST /items", () => {
  it("creates an item", async () => {
    const res = await request(app)
      .post("/items")
      .set("Authorization", `Bearer ${token}`)
      .send({ name: "pen", price: 10 })
      .expect(201);
    expect(res.body).toMatchObject({ name: "pen", price: 10 });
  });

  it("rejects invalid input", async () => {
    const res = await request(app).post("/items").send({}).expect(422);
    expect(res.body.error.code).toBe("VALIDATION_ERROR");
  });
});
```

```bash
npm install --save-dev jest supertest
npx jest --coverage
```

---

## 4. Mocking and Test Doubles

| Double | Purpose |
|---|---|
| Stub | Returns canned answers to calls |
| Mock | Stub that also records calls so tests can assert on them |
| Fake | Lightweight working implementation (in-memory repository, SQLite) |
| Spy | Wraps the real object to record calls |

Mock **boundaries you do not control** (external APIs, email, payment providers, the clock). Avoid mocking your own internals heavily; tests become coupled to implementation and pass even when behavior is broken.

### Python: `unittest.mock`

```python
from unittest.mock import patch, MagicMock

def test_checkout_charges_card(client, auth_headers):
    with patch("app.services.payments.charge") as charge:              # patch where it is used, not where it is defined
        charge.return_value = {"status": "succeeded", "id": "ch_1"}
        res = client.post("/checkout", json={"amount": 500}, headers=auth_headers)
    assert res.status_code == 200
    charge.assert_called_once_with(amount=500, user_id=1)

def test_payment_failure_returns_502(client, auth_headers):
    with patch("app.services.payments.charge", side_effect=TimeoutError):
        res = client.post("/checkout", json={"amount": 500}, headers=auth_headers)
    assert res.status_code == 502
```

pytest's `monkeypatch` is an alternative:

```python
def test_with_env(monkeypatch):
    monkeypatch.setenv("JWT_SECRET", "test-secret")
    monkeypatch.setattr("app.services.mailer.send", lambda *a, **k: None)
```

### Mocking HTTP calls

```python
import httpx, respx

@respx.mock                                                          # for httpx; use `responses` for requests
def test_weather_proxy(client):
    respx.get("https://api.example.com/weather").mock(
        return_value=httpx.Response(200, json={"temp": 31})
    )
    assert client.get("/weather?city=Jaipur").json()["temp"] == 31

@respx.mock
def test_upstream_timeout(client):
    respx.get("https://api.example.com/weather").mock(side_effect=httpx.ConnectTimeout)
    assert client.get("/weather?city=Jaipur").status_code == 504
```

### JavaScript: Jest mocks

```javascript
jest.mock("../services/payments");
const payments = require("../services/payments");

it("returns 502 when the payment provider fails", async () => {
  payments.charge.mockRejectedValue(new Error("timeout"));
  await request(app).post("/checkout").send({ amount: 500 }).expect(502);
});
```

For HTTP-level mocking in Node use `nock` or `msw`.

### Time and randomness

```python
from freezegun import freeze_time

@freeze_time("2026-10-27 12:00:00")
def test_token_expiry():
    token = create_access_token(1, minutes=15)
    with freeze_time("2026-10-27 12:16:00"):
        assert decode_token(token) is None                             # expired
```

---

## 5. Database Testing Strategies

| Strategy | Speed | Realism | Notes |
|---|---|---|---|
| In-memory SQLite, schema per test | Fast | Medium | Differences from PostgreSQL (types, JSON, locking) can hide bugs |
| Real PostgreSQL in a container (Testcontainers, CI service) | Slower | High | Best for query, constraint, and concurrency behavior |
| Transaction rollback per test | Fast | High | Wrap each test in a transaction and roll back, so no cleanup is needed |
| Truncate tables between tests | Medium | High | Simple and reliable |

Transaction-rollback fixture pattern:

```python
@pytest.fixture
def db():
    connection = engine.connect()
    transaction = connection.begin()
    session = Session(bind=connection, join_transaction_mode="create_savepoint")
    yield session
    session.close()
    transaction.rollback()
    connection.close()
```

Test migrations too: apply `alembic upgrade head` on an empty database in CI to catch broken migration chains.

---

## 6. Assertions That Matter for APIs

| Assert on | Example |
|---|---|
| Status code | `assert res.status_code == 201` |
| Body shape and values | `assert res.json()["name"] == "pen"` |
| Headers | `assert res.headers["Location"] == f"/items/{id}"` |
| Error structure | `assert res.json()["error"]["code"] == "VALIDATION_ERROR"` |
| No sensitive fields | `assert "password_hash" not in res.json()` |
| Persisted state | Query the database and check the row exists or was removed |
| Side effects | The mocked mailer or queue was called once with the right arguments |
| Schema conformance | Response validates against the OpenAPI schema (see `03-openapi-swagger.md`) |

---

## 7. Contract and Property-Based Testing

| Technique | Description | Tool |
|---|---|---|
| Schema-based fuzzing | Generates many inputs from the OpenAPI schema and checks that responses conform and no 5xx occurs | Schemathesis |
| Consumer-driven contracts | Consumers state what they need from a provider; the provider verifies it | Pact |
| Property-based tests | State a property ("decode(encode(x)) == x") and let the tool generate cases | Hypothesis |

```bash
schemathesis run http://localhost:8000/openapi.json --checks all
```

---

## 8. Organizing Tests

```text
project/
  app/
  tests/
    conftest.py              # shared fixtures: client, db, auth_headers
    unit/
      test_pricing.py        # pure logic, no I/O
    integration/
      test_items_api.py      # HTTP + database
      test_auth_api.py
    factories.py             # test data builders
  pytest.ini
```

| Guideline | Reason |
|---|---|
| Mirror the app structure | Easy to find tests |
| Separate fast unit tests from slower integration tests | Run quick feedback loops locally |
| Name tests by behavior | Failures read like specifications |
| Keep fixtures small and composable | Easier to understand |
| Do not test the framework or third-party libraries | Test your own behavior |

---

## Summary

| Question | Short answer |
|---|---|
| How do you test a FastAPI endpoint? | `TestClient`, with `dependency_overrides` to swap the database and authentication |
| How do you isolate the database in tests? | In-memory SQLite or a containerized PostgreSQL, fresh schema or rolled-back transaction per test |
| What should be mocked? | External boundaries: third-party APIs, email, payments, time; not your own internals |
| Where do you patch in `unittest.mock`? | Where the name is used, not where it is defined |
| How do you test authentication? | Fixtures that create users and tokens; assert 401 and 403 cases |
| How do you test an Express app? | Jest with Supertest against an exported app |
| What is contract testing? | Verifying that provider and consumers agree on the API shape, for example with Schemathesis or Pact |
