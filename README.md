# Backend Basics

 
A hands-on reference for the core concepts every backend developer should know: crisp theory, interview questions with concise answers, and working code snippets in Python (Flask, FastAPI) and JavaScript (Express).
 
It is not a textbook. Each topic gives enough understanding to explain the idea clearly in an interview and to implement it from scratch when asked.

---

## Purpose

| Goal | How this repo helps |
|---|---|
| Explain concepts in interviews | Short, plain-language theory notes per topic |
| Implement APIs live | Reference code in Python (Flask, FastAPI) and JavaScript (Express) |
| Revise quickly | Every folder has a Q&A sheet with likely questions |
| Learn by building | Code is written topic by topic, in the order shown below |

---

## Topics at a Glance

| # | Folder | Covers | Priority |
|---|---|---|---|
| 01 | `01-http` | Methods, headers, request/response cycle, idempotency, status codes | 🔴 Core |
| 02 | `02-rest-and-crud` | CRUD, REST principles, API design, Flask and FastAPI guides | 🔴 Core |
| 03 | `03-authentication` | AuthN vs AuthZ, sessions vs JWT, OAuth, password hashing | 🔴 Core |
| 04 | `04-databases` | SQL vs NoSQL, indexes, joins, ORMs | 🔴 Core |
| 05 | `05-validation-errors` | Input validation, error formats, exception handling | 🔴 Core |
| 06 | `06-middleware-security` | Middleware, CORS, rate limiting, env secrets | 🔴 Core |
| 07 | `07-async-basics` | async/await, concurrency, blocking vs non-blocking | 🟠 Often asked |
| 08 | `08-caching-performance` | Caching strategies, pagination, performance basics | 🟠 Often asked |
| 09 | `09-testing-docs` | Unit and API tests, Swagger/OpenAPI | 🟡 Nice to have |
| 10 | `10-deployment` | Docker, environment variables, deployment basics | 🟡 Nice to have |

---

## 📁 Repository Structure

```
backend-basics/
├── README.md                          ← you are here
│
├── 01-http/
│   ├── README.md                      ← topic overview
│   ├── http-basics.md                 ← request/response, headers, methods
│   ├── status-codes.md                ← 2xx, 4xx, 5xx and when to use each
│   ├── interview-qna.md
│   ├── python/
│   └── javascript/
│
├── 02-rest-and-crud/
│   ├── README.md
│   ├── what-is-crud.md                ← CRUD, HTTP and SQL mapping
│   ├── rest-principles.md             ← REST rules, REST vs CRUD API
│   ├── api-design.md                  ← naming, versioning, pagination
│   ├── flask-guide.md                 ← Flask API notes
│   ├── fastapi-guide.md               ← FastAPI API notes
│   ├── flask-vs-fastapi.md            ← when to pick which
│   ├── interview-qna.md
│   ├── python/
│   │   ├── flask/
│   │   └── fastapi/
│   └── javascript/
│       └── express/
│
├── 03-authentication/
│   ├── README.md
│   ├── authn-vs-authz.md
│   ├── sessions-vs-jwt.md
│   ├── oauth-basics.md
│   ├── password-hashing.md
│   ├── interview-qna.md
│   ├── python/
│   └── javascript/
│
├── 04-databases/
│   ├── README.md
│   ├── sql-vs-nosql.md
│   ├── indexes-and-joins.md
│   ├── orm-basics.md
│   ├── interview-qna.md
│   ├── python/
│   └── javascript/
│
├── 05-validation-errors/
│   ├── README.md
│   ├── input-validation.md
│   ├── error-handling.md
│   ├── interview-qna.md
│   ├── python/
│   └── javascript/
│
├── 06-middleware-security/
│   ├── README.md
│   ├── middleware.md                  ← what it is, request pipeline, examples
│   ├── cors.md                        ← CORS, preflight, common fixes
│   ├── rate-limiting.md
│   ├── env-secrets.md
│   ├── interview-qna.md
│   ├── python/                        ← FastAPI/Flask middleware and CORS setup
│   └── javascript/                    ← Express middleware and cors package
│
├── 07-async-basics/
│   ├── README.md
│   ├── async-await.md
│   ├── concurrency.md
│   ├── interview-qna.md
│   ├── python/
│   └── javascript/
│
├── 08-caching-performance/
│   ├── README.md
│   ├── caching.md
│   ├── pagination-and-performance.md
│   ├── interview-qna.md
│   ├── python/
│   └── javascript/
│
├── 09-testing-docs/
│   ├── README.md
│   ├── testing-basics.md
│   ├── openapi-swagger.md
│   ├── interview-qna.md
│   ├── python/
│   └── javascript/
│
└── 10-deployment/
    ├── README.md
    ├── docker-basics.md
    ├── env-variables.md
    ├── interview-qna.md
    └── ...
```

---

## 🧩 Folder Template

Every topic folder follows the same layout, so you always know where to look.

| Item | Purpose |
|---|---|
| `README.md` | Short overview of the topic and what is inside |
| Concept files (`*.md`) | Crisp theory, written for understanding rather than memorizing |
| `interview-qna.md` | Likely interview questions with concise answers |
| `python/` | Implementations in Python (Flask, FastAPI where relevant) |
| `javascript/` | Implementations in JavaScript (Express where relevant) |

---

## Suggested Learning Path

| Stage | Folders | Goal |
|---|---|---|
| 1. Foundations | 01, 02 | Understand HTTP and build a CRUD API |
| 2. Secure it | 03, 05, 06 | Add auth, validation, middleware, CORS |
| 3. Persist it | 04 | Connect a real database |
| 4. Scale it | 07, 08 | Async, caching, pagination |
| 5. Ship it | 09, 10 | Test, document, containerize |

---

## Frameworks Used

 
| Area | Tools |
|---|---|
| Python web | Flask, FastAPI, Pydantic, SQLAlchemy, Alembic, Celery |
| JavaScript web | Express, Zod, Joi, Prisma, Jest, Supertest |
| Data | PostgreSQL, SQLite, MongoDB, Redis |
| Operations | Docker, Docker Compose, Nginx, GitHub Actions |
| Quality | pytest, k6, Locust, OpenAPI, Swagger UI |

---

## 👩‍💻It's ME!

### Vaibhavi Srivastava [Github](https://github.com/archangel2006)
