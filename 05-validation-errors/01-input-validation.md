# 01 - Input Validation

**Rule: never trust input.** Everything that crosses the API boundary (body, query string, path, headers, cookies, uploaded files, webhooks, even data from other internal services) must be validated before use. Validation protects data integrity, security, and gives clients clear feedback.

---

## 1. Validation vs Sanitization vs Authorization

| Concept | Purpose | Example |
|---|---|---|
| Validation | Check input meets the rules; **reject** if not | Email must be a valid address, age between 0 and 120 |
| Sanitization | Clean or transform input to make it safe | Strip HTML tags, trim whitespace, normalize case |
| Escaping / encoding | Make data safe for a specific output context | HTML-escape when rendering, parameterize SQL |
| Authorization | Check the caller may do this | Only the owner can edit this order |

Prefer **allow-list** validation (define what is valid) over deny-list (try to block what is bad).

---

## 2. Levels of Validation

| Level | What it checks | Example | Where |
|---|---|---|---|
| Syntactic | Well-formed JSON, correct types | `age` is an integer | Schema layer (Pydantic, Zod) |
| Constraints | Length, range, format, enum | `name` 2 to 50 chars, `status` in a fixed set | Schema layer |
| Cross-field | Relationships between fields | `end_date` after `start_date`, `password == confirm` | Schema validator |
| Business rules | Domain rules needing data or state | Coupon not expired, stock available | Service layer |
| Database constraints | Final safety net under concurrency | `UNIQUE(email)`, `CHECK(price >= 0)` | Database |

Client-side validation improves user experience but is **never** security; always validate on the server.

---

## 3. Pydantic (FastAPI and Flask)

```python
from datetime import date
from enum import Enum
from typing import Annotated, Literal

from pydantic import BaseModel, ConfigDict, EmailStr, Field, field_validator, model_validator


class Role(str, Enum):
    user = "user"
    admin = "admin"


class UserCreate(BaseModel):
    model_config = ConfigDict(extra="forbid", str_strip_whitespace=True)   # reject unknown fields

    name: Annotated[str, Field(min_length=2, max_length=50)]
    email: EmailStr                                                        # pip install email-validator
    age: int = Field(ge=0, le=120)
    password: str = Field(min_length=8, max_length=128)
    confirm_password: str
    role: Role = Role.user
    birth_date: date | None = None
    tags: list[str] = Field(default_factory=list, max_length=10)

    @field_validator("name")
    @classmethod
    def name_must_not_be_blank(cls, v: str) -> str:
        if not v.strip():
            raise ValueError("name must not be blank")
        return v.title()

    @model_validator(mode="after")
    def passwords_match(self):
        if self.password != self.confirm_password:
            raise ValueError("passwords do not match")
        return self
```

| Feature | Purpose |
|---|---|
| `Field(min_length, max_length, ge, le, pattern)` | Declarative constraints |
| `EmailStr`, `HttpUrl`, `UUID`, `date` | Built-in typed formats |
| `Enum` / `Literal["a", "b"]` | Allow-list of values |
| `extra="forbid"` | Reject unexpected fields (defends against mass assignment) |
| `@field_validator` | Custom single-field rule |
| `@model_validator` | Cross-field rule |

Separate input and output models so privileged fields cannot be set by the client:

```python
class UserCreate(BaseModel):      # what the client may send
    name: str
    email: EmailStr
    password: str

class UserOut(BaseModel):         # what the client receives
    id: int
    name: str
    email: EmailStr
```

---

## 4. Validating Every Input Location in FastAPI

```python
from typing import Annotated
from fastapi import FastAPI, Header, Path, Query

app = FastAPI()

@app.get("/users/{user_id}/orders")
def list_orders(
    user_id: Annotated[int, Path(gt=0)],
    status: Literal["pending", "paid", "shipped"] | None = None,
    page: Annotated[int, Query(ge=1)] = 1,
    size: Annotated[int, Query(ge=1, le=100)] = 20,              # cap page size
    x_request_id: Annotated[str | None, Header(max_length=64)] = None,
):
    ...
```

| Input | Validate |
|---|---|
| Path params | Type, positive IDs |
| Query params | Enums, ranges, page-size maximum |
| Body | Pydantic model |
| Headers and cookies | Presence and format |
| Files | Size, type, count |

Invalid input produces `422` automatically with a list of errors:

```json
{
  "detail": [
    {"type": "string_too_short", "loc": ["body", "name"], "msg": "String should have at least 2 characters",
     "input": "A", "ctx": {"min_length": 2}}
  ]
}
```

---

## 5. Zod and Joi (Express)

Zod:

```javascript
const { z } = require("zod");

const UserCreate = z.object({
  name: z.string().trim().min(2).max(50),
  email: z.string().email(),
  age: z.number().int().min(0).max(120),
  role: z.enum(["user", "admin"]).default("user"),
  password: z.string().min(8).max(128),
  confirmPassword: z.string(),
}).strict()                                                         // reject unknown keys
  .refine((d) => d.password === d.confirmPassword, {
    path: ["confirmPassword"], message: "passwords do not match",
  });

const validate = (schema) => (req, res, next) => {
  const result = schema.safeParse(req.body);
  if (!result.success) {
    return res.status(422).json({
      error: {
        code: "VALIDATION_ERROR",
        message: "Request validation failed",
        details: result.error.issues.map((i) => ({ field: i.path.join("."), issue: i.message })),
      },
    });
  }
  req.body = result.data;                                           // parsed, trimmed, defaulted values
  next();
};

app.post("/users", validate(UserCreate), createUser);
```

Joi:

```javascript
const Joi = require("joi");

const schema = Joi.object({
  name: Joi.string().trim().min(2).max(50).required(),
  email: Joi.string().email().required(),
  age: Joi.number().integer().min(0).max(120),
});

const { error, value } = schema.validate(req.body, { abortEarly: false, stripUnknown: true });
if (error) {
  return res.status(422).json({ error: { code: "VALIDATION_ERROR",
    details: error.details.map((d) => ({ field: d.path.join("."), issue: d.message })) } });
}
```

`abortEarly: false` returns all errors at once instead of only the first.

---

## 6. Business-Rule Validation

Rules that need data access belong in the service layer, not the schema.

```python
def place_order(db, user, payload: OrderIn):
    product = db.get(Product, payload.product_id)
    if product is None:
        raise NotFoundError("Product not found")
    if not product.is_active:
        raise UnprocessableError("Product is not available")
    if payload.quantity > product.stock:
        raise ConflictError("Insufficient stock")
    if payload.coupon and not coupon_is_valid(db, payload.coupon, user):
        raise UnprocessableError("Coupon is invalid or expired")
    ...
```

Check-then-act is racy; enforce the final guarantee with a database constraint or atomic update (see `04-databases/05-transactions-and-concurrency.md`).

---

## 7. Choosing 400 vs 422

| Situation | Status |
|---|---|
| Body is not valid JSON, wrong `Content-Type` | `400` (or `415` for content type) |
| JSON is valid but a field fails a rule | `422` (many teams use `400`; choose one and be consistent) |
| Unique value already exists | `409` |
| Referenced resource does not exist | `404` or `422`, per team convention |

---

## 8. Security-Focused Validation

| Threat | Validation practice |
|---|---|
| Mass assignment (`{"is_admin": true}`) | Explicit input schemas; `extra="forbid"` |
| Oversized payloads (DoS) | Max body size at the proxy and framework, max list lengths, max string lengths |
| SQL injection | Parameterized queries or ORM; validation alone is not enough |
| XSS | Escape on output; sanitize HTML if you accept rich text (allow-list library) |
| Path traversal (`../../etc/passwd`) | Never build file paths from user input; use generated IDs and `Path.resolve()` checks |
| SSRF (user-supplied URLs) | Allow-list hosts and schemes; block internal IP ranges |
| ReDoS (catastrophic regex) | Avoid nested quantifiers; use simple patterns; set timeouts |
| NoSQL injection (`{"$gt": ""}`) | Validate that fields are strings or primitives, not objects |
| Number abuse | Bound ranges (page size, quantity, amounts); use `Decimal` for money |
| Enumeration | Generic messages on login and password reset |

### File uploads

```python
from fastapi import File, HTTPException, UploadFile

ALLOWED = {"image/png", "image/jpeg"}
MAX_BYTES = 5 * 1024 * 1024

@app.post("/avatar")
async def upload_avatar(file: UploadFile = File(...)):
    if file.content_type not in ALLOWED:
        raise HTTPException(415, "Only PNG or JPEG images are allowed")
    data = await file.read(MAX_BYTES + 1)
    if len(data) > MAX_BYTES:
        raise HTTPException(413, "File too large (max 5 MB)")
    # verify real file type from content (magic bytes), generate a new random filename,
    # store outside the web root or in object storage; never trust the client's filename
```

The client-provided `Content-Type` and filename can be forged; check the actual content (for example with `imghdr`/Pillow) and store under a server-generated name.

---

## 9. Validation Checklist

```text
[ ] Every endpoint has a schema for body, query, and path inputs
[ ] Unknown fields are rejected or stripped
[ ] Strings have max length; lists have max size; numbers have ranges
[ ] Enumerated values use allow-lists
[ ] Page size has a maximum
[ ] Business rules checked in the service layer
[ ] Database constraints back every important rule
[ ] Validation errors return one consistent format with field-level details
[ ] File uploads: size, type by content, generated names
[ ] No sensitive values echoed back in error messages
```

---

## Summary

| Question | Short answer |
|---|---|
| Validation vs sanitization? | Validation rejects bad input; sanitization cleans input |
| Where to validate? | At the API boundary on the server, plus business rules in services and constraints in the database |
| Why `extra="forbid"`? | Prevents mass assignment and typos silently being ignored |
| Does validation stop SQL injection? | No; use parameterized queries |
| Which status for validation failure? | `422` (or `400` consistently); `409` for conflicts |
