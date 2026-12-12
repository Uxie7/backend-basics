# 04 - Interview Q&A: Testing and API Documentation

---

## 1. Testing Fundamentals

| # | Question | Answer |
|---|---|---|
| 1 | Why write automated tests? | They catch bugs early, enable safe refactoring, document behavior, and give confidence to deploy continuously. |
| 2 | Unit vs integration vs end-to-end tests? | Unit tests check one piece in isolation; integration tests check components working together (for example API plus database); end-to-end tests exercise the whole system like a user. |
| 3 | What is the test pyramid? | Many fast unit tests, fewer integration tests, and the fewest slow end-to-end tests. |
| 4 | What does AAA stand for? | Arrange, Act, Assert: set up, perform the action, verify the outcome. |
| 5 | What are the FIRST principles? | Fast, Isolated, Repeatable, Self-validating, Timely. |
| 6 | What is TDD? | Write a failing test (red), make it pass with minimal code (green), then refactor. |
| 7 | What should a good test name look like? | It states the behavior and condition, for example `test_create_item_without_name_returns_422`. |
| 8 | What is a regression test? | A test that protects against a bug returning, usually written when a bug is fixed. |
| 9 | What is a smoke test? | A minimal check that the deployed system is alive and basic functions work. |
| 10 | Test behavior or implementation? | Behavior: inputs and outputs, status codes, stored results. Testing internals makes tests brittle against refactors. |

---

## 2. pytest and Tooling

| # | Question | Answer |
|---|---|---|
| 11 | What is a pytest fixture? | A function that provides setup (and teardown through `yield`) that tests receive by naming it as a parameter; shared fixtures live in `conftest.py`. |
| 12 | What is `parametrize`? | A decorator that runs one test function with multiple input and expected-output sets. |
| 13 | How do you test that an exception is raised? | `with pytest.raises(ValueError, match="...")`. |
| 14 | What are fixture scopes? | `function` (default, per test), `module`, `session`, determining how often the fixture is created. |
| 15 | What are markers used for? | Labeling tests (`slow`, `integration`) to select or skip them, and `skip` and `xfail` for known cases. |
| 16 | What does code coverage measure? | The percentage of lines or branches executed by tests; it does not prove correctness. |
| 17 | What is mutation testing? | Injecting small code changes and checking whether tests fail, which measures test effectiveness. |
| 18 | How do you speed up a large test suite? | Parallelize with `pytest-xdist`, use in-memory or transaction-rollback databases, avoid real network calls, and keep fixtures cheap. |

---

## 3. Testing APIs

| # | Question | Answer |
|---|---|---|
| 19 | How do you test a FastAPI endpoint? | Use `TestClient(app)`, override dependencies such as `get_db` and authentication with `app.dependency_overrides`, and assert on status and body. |
| 20 | How do you isolate the database in tests? | Use a separate test database: in-memory SQLite or a containerized PostgreSQL, with a fresh schema or rolled-back transaction per test. |
| 21 | Why might SQLite tests be misleading? | SQLite differs from PostgreSQL in types, JSON support, locking, and constraints, so some bugs only appear on the real engine. |
| 22 | How do you test authentication and authorization? | Fixtures that create users and tokens; test missing or expired tokens (401), insufficient role (403), and access to other users' objects (404 or 403). |
| 23 | How do you test an Express app? | Export the app without `listen`, then use Supertest with Jest to make requests against it. |
| 24 | What should you assert on an API response? | Status code, body values and shape, headers like `Location`, error structure, absence of sensitive fields, and persisted state. |
| 25 | What is a mock vs a stub vs a fake? | A stub returns canned data; a mock also records calls for assertions; a fake is a lightweight working implementation like an in-memory repository. |
| 26 | What should you mock? | Boundaries you do not control: third-party APIs, email, payment providers, the clock; avoid mocking your own internals heavily. |
| 27 | Where do you patch with `unittest.mock.patch`? | Where the name is looked up and used, not where it is defined. |
| 28 | How do you test code that depends on the current time? | Freeze or inject the clock (`freezegun`, a clock parameter) so tests are deterministic. |
| 29 | What is contract testing? | Verifying that a provider and its consumers agree on the API shape, using tools like Pact or schema-based tests such as Schemathesis. |
| 30 | What is property-based testing? | Stating general properties and letting a tool such as Hypothesis generate many inputs, finding edge cases you did not think of. |
| 31 | What causes flaky tests? | Shared state, dependence on time or randomness, real network calls, test order dependence, and async timing assumptions. |
| 32 | How do you test background jobs? | Run tasks synchronously in tests (Celery eager mode), test the task function directly, and assert on the side effects. |

---

## 4. OpenAPI and Swagger

| # | Question | Answer |
|---|---|---|
| 33 | What is OpenAPI? | A standard, machine-readable format (YAML or JSON) for describing HTTP APIs: paths, parameters, schemas, responses, and security. |
| 34 | OpenAPI vs Swagger? | OpenAPI is the specification; Swagger is its former name and now the toolset (Swagger UI, Editor, Codegen). |
| 35 | What is Swagger UI? | Interactive documentation generated from an OpenAPI document that lets you try endpoints in the browser. |
| 36 | How does FastAPI provide docs automatically? | It generates the OpenAPI schema from route signatures and Pydantic models and serves it at `/openapi.json`, with UI at `/docs` and `/redoc`. |
| 37 | How do you document additional error responses in FastAPI? | Use the `responses={404: {...}, 409: {...}}` parameter on the route decorator with model definitions. |
| 38 | What is `components` in OpenAPI used for? | Reusable definitions (schemas, responses, parameters, security schemes) referenced with `$ref`. |
| 39 | What is `operationId`? | A unique identifier for an operation, used for function names in generated client SDKs. |
| 40 | Design-first vs code-first? | Design-first writes and reviews the spec before implementing; code-first generates the spec from code. Design-first suits multi-team contracts; code-first suits fast-moving internal services. |
| 41 | How do you document authentication in OpenAPI? | Define a `securitySchemes` entry (for example HTTP bearer or OAuth2) and reference it with `security` globally or per operation. |
| 42 | What can you generate from an OpenAPI spec? | Interactive docs, client SDKs, server stubs, mock servers, validation, and contract tests. |
| 43 | How do you keep documentation accurate? | Generate it from code or validate code against the spec in CI, lint the spec, and diff versions to catch breaking changes. |
| 44 | How do you document Flask or Express APIs? | Flask: `flask-smorest`, `apiflask`, `spectree`; Express: `swagger-jsdoc` with `swagger-ui-express`, or schema-first libraries. |
| 45 | What is a breaking change in an API? | Removing or renaming a field or endpoint, changing a type, or making an optional parameter required; adding optional fields is not breaking. |
| 46 | Why disable `/docs` in production sometimes? | A private API may not want to expose its full surface; set `docs_url=None` or protect the docs behind authentication. |
| 47 | What makes API documentation good? | Clear descriptions, realistic examples, documented errors, authentication and pagination rules, a quick-start, and deprecation notices. |

---

## 5. Scenario Questions

| # | Scenario | Good answer |
|---|---|---|
| 48 | A bug reached production in the discount logic. What do you do beyond fixing it? | Write a failing regression test that reproduces it first, fix the code until it passes, and consider adding boundary and property-based cases around that logic. |
| 49 | Tests pass locally but fail in CI intermittently. | Look for shared state, time or order dependence, async timing, and environment differences; run tests in random order, freeze time, and make fixtures isolated. |
| 50 | Your API tests are slow. | Move logic tests to fast unit tests, use in-memory databases or rollback fixtures, mock external services, parallelize with xdist, and reduce E2E scope. |
| 51 | The frontend team needs the API before it is built. | Write the OpenAPI spec first, share it for review, run a mock server (Prism), and generate TypeScript types from it. |
| 52 | A client says the docs do not match behavior. | Add contract tests (Schemathesis) in CI that validate responses against the spec, and generate docs from code where possible. |
| 53 | You must change a response field name without breaking clients. | Add the new field alongside the old one, deprecate the old one in the spec with a removal date, monitor usage, and remove it in a later major version. |
| 54 | A test for the checkout endpoint calls the real payment provider. | Replace the provider call with a mock or fake at the boundary, test success, failure, and timeout paths, and keep one separate, clearly marked sandbox test if needed. |

---

## 6. Live-Coding Prompts

| Prompt | Target time |
|---|---|
| Write pytest tests for create, read, update, delete endpoints with a test client | 15 minutes |
| Create fixtures for an in-memory database and an authenticated client | 10 minutes |
| Parametrize validation tests covering missing fields, wrong types, and boundaries | 10 minutes |
| Mock a payment call and test success and failure paths | 10 minutes |
| Add `responses`, tags, and field examples so a FastAPI endpoint is fully documented | 10 minutes |
| Write a Supertest test for an Express route | 10 minutes |

Starter skeleton for the first prompt:

```python
def test_item_crud(client, auth_headers):
    created = client.post("/items", json={"name": "pen", "price": 10}, headers=auth_headers)
    assert created.status_code == 201
    item_id = created.json()["id"]

    assert client.get(f"/items/{item_id}", headers=auth_headers).status_code == 200
    assert client.patch(f"/items/{item_id}", json={"price": 12}, headers=auth_headers).json()["price"] == 12
    assert client.delete(f"/items/{item_id}", headers=auth_headers).status_code == 204
    assert client.get(f"/items/{item_id}", headers=auth_headers).status_code == 404
```
