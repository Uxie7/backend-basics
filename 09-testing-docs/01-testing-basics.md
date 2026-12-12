# 01 - Testing Basics

Automated tests are executable specifications: they prove the code does what you think, and they let you change code later without fear. For backend work, tests are also how you protect APIs from regressions.

| Benefit | Detail |
|---|---|
| Catch bugs early | Cheaper to fix before release than in production |
| Safe refactoring | Green tests show behavior has not changed |
| Living documentation | Tests show how the code is meant to be used |
| Faster development over time | Less manual re-checking and debugging |
| Confidence to deploy | CI blocks broken changes |

---

## 1. Types of Tests

| Type | Scope | Speed | Example |
|---|---|---|---|
| Unit | One function or class in isolation | Milliseconds | `calculate_discount(100, 0.2) == 80` |
| Integration | Several components together (API plus database) | Seconds | `POST /items` stores a row and returns 201 |
| End-to-end (E2E) | Whole system as a user would use it | Slowest | Browser test: sign up, add to cart, check out |
| Contract | Agreement between a provider and its consumers | Fast to medium | API responses match the published OpenAPI schema |
| Smoke | Minimal check that the system is alive | Seconds | `GET /health` returns 200 after deploy |
| Regression | Re-run tests for previously fixed bugs | Varies | Test added for a bug that reached production |
| Performance / load | Behavior under traffic | Minutes | See `08-caching-performance/03-profiling-and-load-testing.md` |
| Security | Vulnerabilities and access rules | Varies | Unauthorized users get 403 |

### The test pyramid

```text
        /  E2E  \          few: slow, brittle, high confidence in the whole flow
       /----------\
      / Integration \      some: API + database, real wiring
     /----------------\
    /      Unit         \  many: fast, precise, cheap to run
```

Keep many fast unit tests, a moderate number of integration tests, and few E2E tests. For API services, integration-style tests through the HTTP layer often give the best value.

---

## 2. Qualities of a Good Test (FIRST)

| Letter | Principle | Meaning |
|---|---|---|
| F | Fast | Runs in milliseconds so developers run it constantly |
| I | Isolated / Independent | Does not depend on other tests or their order |
| R | Repeatable | Same result every run, on any machine |
| S | Self-validating | Passes or fails by itself; no manual inspection |
| T | Timely | Written along with (or before) the code |

### Arrange, Act, Assert

```python
def test_apply_coupon_reduces_total():
    # Arrange
    cart = Cart(items=[Item("pen", price=100)])
    # Act
    cart.apply_coupon("SAVE20")
    # Assert
    assert cart.total == 80
```

One behavior per test, with a name that states the behavior: `test_create_item_without_name_returns_422`.

---

## 3. pytest Essentials

```bash
pip install pytest pytest-cov
pytest                         # discover and run tests (files named test_*.py, functions named test_*)
pytest -v -x                   # verbose, stop at first failure
pytest tests/test_items.py::test_create_item     # one test
pytest -k "create and not delete"                # by name expression
pytest --cov=app --cov-report=term-missing       # coverage with missing lines
```

### Assertions

```python
def test_basics():
    assert 1 + 1 == 2
    assert "pen" in ["pen", "book"]
    assert round(0.1 + 0.2, 2) == 0.3
    assert abs(0.1 + 0.2 - 0.3) < 1e-9           # or pytest.approx(0.3)

import pytest

def test_raises():
    with pytest.raises(ValueError, match="negative"):
        withdraw(-5)
```

Plain `assert` statements are enough; pytest rewrites them to show detailed failure output.

### Fixtures (reusable setup and teardown)

```python
import pytest

@pytest.fixture
def user():
    return {"id": 1, "name": "Asha"}

@pytest.fixture
def temp_file(tmp_path):                           # tmp_path is built in
    f = tmp_path / "data.txt"
    f.write_text("hello")
    return f

@pytest.fixture
def resource():
    r = open_resource()
    yield r                                        # test runs here
    r.close()                                      # teardown always runs

def test_uses_fixtures(user, temp_file):
    assert user["name"] == "Asha"
    assert temp_file.read_text() == "hello"
```

| Fixture scope | Created |
|---|---|
| `function` (default) | For every test |
| `module` | Once per file |
| `session` | Once per test run (for example start a container) |

Put shared fixtures in `conftest.py`; pytest finds them automatically.

### Parametrize (many cases, one test)

```python
@pytest.mark.parametrize(
    "price, rate, expected",
    [(100, 0.0, 100), (100, 0.2, 80), (50, 1.0, 0)],
)
def test_discount(price, rate, expected):
    assert apply_discount(price, rate) == expected
```

### Markers

```python
@pytest.mark.skip(reason="not implemented yet")
@pytest.mark.xfail(reason="known bug #123")
@pytest.mark.slow
```

```ini
# pytest.ini
[pytest]
markers =
    slow: marks tests as slow
addopts = -q
testpaths = tests
```

Run `pytest -m "not slow"` to exclude slow tests.

---

## 4. Test-Driven Development (TDD)

```text
1. Red:      write a failing test for the next small behavior
2. Green:    write the simplest code that makes it pass
3. Refactor: clean up while the tests stay green
```

Benefits: designs testable code, avoids over-engineering, produces tests as a by-product. It is a discipline, not a requirement; at minimum, add a test for every bug you fix.

---

## 5. What to Test in a Backend

| Area | Examples |
|---|---|
| Happy path | Valid create, read, update, delete return correct status and body |
| Validation | Missing fields, wrong types, boundary values (0, max length), unknown fields |
| Authentication | No token returns 401; expired token returns 401 |
| Authorization | Normal user on admin route returns 403; user cannot read another user's object |
| Not found and conflicts | 404 for missing ID; 409 for duplicates |
| Edge cases | Empty lists, large payloads, special characters, unicode, time zones |
| Error format | Errors follow the agreed envelope; no stack traces leak |
| Idempotency | Repeated `PUT`/`DELETE` behave as designed; retried `POST` with the same idempotency key does not duplicate |
| Pagination | Page sizes, last page, invalid cursors, maximum limit |
| Business rules | Stock cannot go negative; coupons expire |
| Side effects | Email queued, event published, audit record written |
| Concurrency-sensitive logic | Atomic updates and constraints (tested at database level) |

Test **behavior** (inputs and outputs, status codes, stored results), not implementation details such as which private function was called; behavior tests survive refactors.

---

## 6. Test Data

| Approach | Notes |
|---|---|
| Inline literals | Clearest for small tests |
| Fixtures | Reusable objects such as an authenticated user |
| Factories (`factory_boy`, Faker) | Generate valid objects with random or default values; override only what the test cares about |
| Database seeding scripts | For integration environments |
| Builders | Fluent helpers: `make_user(role="admin")` |

```python
import factory
from faker import Faker

fake = Faker()

def make_user(**overrides):
    data = {"name": fake.name(), "email": fake.unique.email(), "password": "Str0ng-pass!"}
    return {**data, **overrides}
```

Avoid sharing mutable data between tests; each test should create what it needs.

---

## 7. Coverage

```bash
pytest --cov=app --cov-report=term-missing --cov-fail-under=80
```

| Point | Detail |
|---|---|
| Line coverage | Percentage of lines executed by tests |
| Branch coverage | Whether both outcomes of conditions ran (`--cov-branch`) |
| Meaning | High coverage does not prove correctness; low coverage shows untested risk |
| Practical target | Strong coverage on business logic and critical paths; do not chase 100 percent for its own sake |
| Better signal | Mutation testing (`mutmut`) checks whether tests detect injected bugs |

---

## 8. Flaky Tests and Test Hygiene

| Cause of flakiness | Fix |
|---|---|
| Shared state between tests | Isolate data, reset after each test |
| Dependence on time (`now()`) | Freeze or inject the clock (`freezegun`, a clock parameter) |
| Randomness | Seed it or inject the generator |
| Network calls to real services | Mock or use a local fake |
| Order dependence | Make tests independent; run in random order (`pytest-randomly`) |
| Race conditions in async code | Await properly; avoid fixed `sleep`; poll with timeouts |

Delete or fix flaky tests promptly; ignored flaky tests teach the team to ignore failures.

---

## 9. Continuous Integration

```yaml
# .github/workflows/tests.yml
name: tests
on: [push, pull_request]

jobs:
  test:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: pip
      - run: pip install -r requirements.txt -r requirements-dev.txt
      - run: pytest --cov=app --cov-fail-under=80
```

| Practice | Reason |
|---|---|
| Run tests on every push and pull request | Catch regressions before merge |
| Require passing checks for merging | Protect the main branch |
| Keep the suite fast (parallelize with `pytest-xdist`) | Developers keep running it |
| Run linters, type checks, and security scans alongside | `ruff`, `mypy`, `pip-audit` |

---

## Summary

| Question | Short answer |
|---|---|
| Unit vs integration vs E2E? | Unit tests one piece in isolation, integration tests components together, E2E tests the whole system as a user |
| What is the test pyramid? | Many fast unit tests, fewer integration tests, fewest E2E tests |
| What is a fixture? | Reusable setup and teardown that pytest injects into tests |
| What is AAA? | Arrange, Act, Assert: the structure of a test |
| What is TDD? | Write a failing test, make it pass, refactor |
| Does 100 percent coverage mean no bugs? | No; it only shows lines were executed |
| What makes tests flaky? | Shared state, time, randomness, network calls, ordering |
