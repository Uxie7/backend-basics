# 05 - FastAPI Guide

FastAPI is an ASGI framework built on Starlette (web layer) and Pydantic (data validation). It uses Python type hints to validate input, serialize output, and generate OpenAPI documentation automatically.

| Aspect | FastAPI |
|---|---|
| Interface | ASGI (async-capable) |
| Validation | Automatic via Pydantic models and type hints |
| API docs | Swagger UI at `/docs`, ReDoc at `/redoc`, schema at `/openapi.json` |
| Install | `pip install "fastapi[standard]" sqlalchemy` |
| Dev server | `fastapi dev main.py` or `uvicorn main:app --reload` |
| Production | `uvicorn main:app --workers 4` or Gunicorn with Uvicorn workers |

---

## 1. Minimal CRUD API (in-memory)

```python
from fastapi import FastAPI, HTTPException, Query, status
from pydantic import BaseModel, Field

app = FastAPI(title="Items API", version="1.0.0")


class ItemCreate(BaseModel):
    name: str = Field(min_length=1, max_length=100)
    price: float = Field(ge=0, default=0)


class ItemUpdate(BaseModel):                 # every field optional for PATCH
    name: str | None = Field(default=None, min_length=1, max_length=100)
    price: float | None = Field(default=None, ge=0)


class Item(ItemCreate):
    id: int


db: dict[int, Item] = {}
next_id = 1


@app.post("/items", response_model=Item, status_code=status.HTTP_201_CREATED)
def create_item(payload: ItemCreate):
    global next_id
    item = Item(id=next_id, **payload.model_dump())
    db[next_id] = item
    next_id += 1
    return item


@app.get("/items", response_model=list[Item])
def list_items(skip: int = 0, limit: int = Query(10, le=100)):
    return list(db.values())[skip : skip + limit]


@app.get("/items/{item_id}", response_model=Item)
def get_item(item_id: int):
    if item_id not in db:
        raise HTTPException(status_code=404, detail="Item not found")
    return db[item_id]


@app.put("/items/{item_id}", response_model=Item)
def replace_item(item_id: int, payload: ItemCreate):
    if item_id not in db:
        raise HTTPException(status_code=404, detail="Item not found")
    db[item_id] = Item(id=item_id, **payload.model_dump())
    return db[item_id]


@app.patch("/items/{item_id}", response_model=Item)
def update_item(item_id: int, payload: ItemUpdate):
    if item_id not in db:
        raise HTTPException(status_code=404, detail="Item not found")
    updated = db[item_id].model_copy(update=payload.model_dump(exclude_unset=True))
    db[item_id] = updated
    return updated


@app.delete("/items/{item_id}", status_code=status.HTTP_204_NO_CONTENT)
def delete_item(item_id: int):
    if db.pop(item_id, None) is None:
        raise HTTPException(status_code=404, detail="Item not found")
```

`exclude_unset=True` is the key to correct `PATCH`: it applies only the fields the client actually sent.

---

## 2. How FastAPI Maps Function Arguments

| Argument form | Interpreted as |
|---|---|
| Name appears in the path (`/items/{item_id}`) | Path parameter |
| Simple type not in path (`skip: int = 0`) | Query parameter |
| Pydantic model (`payload: ItemCreate`) | JSON request body |
| `Header(...)`, `Cookie(...)` | Header / cookie value |
| `Depends(...)` | Injected dependency |

```python
from fastapi import Query, Header

@app.get("/search")
def search(q: str = Query(min_length=2), page: int = Query(1, ge=1),
           x_request_id: str | None = Header(default=None)):
    return {"q": q, "page": page, "request_id": x_request_id}
```

Invalid input returns `422 Unprocessable Entity` with a structured list of errors, produced automatically.

---

## 3. Models: Separate Input, Output, and Database Shapes

```python
class UserCreate(BaseModel):
    email: str
    password: str                    # accepted on input only

class UserOut(BaseModel):
    id: int
    email: str                       # no password field

    model_config = {"from_attributes": True}   # allow ORM objects
```

`response_model=UserOut` guarantees the password hash can never leak, even if the returned object contains it.

---

## 4. CRUD with SQLAlchemy and Dependency Injection

```python
# database.py
from sqlalchemy import create_engine
from sqlalchemy.orm import sessionmaker, DeclarativeBase

engine = create_engine("sqlite:///./app.db", connect_args={"check_same_thread": False})
SessionLocal = sessionmaker(bind=engine, autoflush=False)

class Base(DeclarativeBase):
    pass
```

```python
# models.py
from sqlalchemy.orm import Mapped, mapped_column
from database import Base

class ItemModel(Base):
    __tablename__ = "items"
    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(index=True)
    price: Mapped[float] = mapped_column(default=0.0)
```

```python
# main.py
from fastapi import Depends, FastAPI, HTTPException
from sqlalchemy.orm import Session
from database import Base, SessionLocal, engine
from models import ItemModel

Base.metadata.create_all(bind=engine)
app = FastAPI()

def get_db():
    db = SessionLocal()
    try:
        yield db                     # request runs here
    finally:
        db.close()                   # always executed

@app.post("/items", response_model=Item, status_code=201)
def create(payload: ItemCreate, db: Session = Depends(get_db)):
    row = ItemModel(**payload.model_dump())
    db.add(row)
    db.commit()
    db.refresh(row)
    return row

@app.get("/items/{item_id}", response_model=Item)
def read(item_id: int, db: Session = Depends(get_db)):
    row = db.get(ItemModel, item_id)
    if row is None:
        raise HTTPException(404, "Item not found")
    return row
```

(`Item` and `ItemCreate` are the Pydantic models from section 1; set `model_config = {"from_attributes": True}` on `Item` when returning ORM rows.)

---

## 5. Dependency Injection

A dependency is any callable that FastAPI runs before the route and whose return value is passed in.

| Use | Example |
|---|---|
| Database session | `db: Session = Depends(get_db)` |
| Authenticated user | `user = Depends(get_current_user)` |
| Shared pagination | `page: Pagination = Depends()` |
| Permission checks | `Depends(require_role("admin"))` |

```python
def pagination(skip: int = 0, limit: int = Query(10, le=100)):
    return {"skip": skip, "limit": limit}

@app.get("/items")
def list_items(p: dict = Depends(pagination), db: Session = Depends(get_db)):
    return db.query(ItemModel).offset(p["skip"]).limit(p["limit"]).all()
```

Dependencies can be overridden in tests (`app.dependency_overrides[get_db] = test_db`).

---

## 6. Routers

```python
# routers/items.py
from fastapi import APIRouter
router = APIRouter(prefix="/api/v1/items", tags=["items"])

@router.get("")
def list_items(): ...

# main.py
from routers import items
app.include_router(items.router)
```

---

## 7. Error Handling

```python
from fastapi import Request
from fastapi.responses import JSONResponse

class AppError(Exception):
    def __init__(self, code: str, message: str, status: int = 400):
        self.code, self.message, self.status = code, message, status

@app.exception_handler(AppError)
async def app_error_handler(request: Request, exc: AppError):
    return JSONResponse(status_code=exc.status,
                        content={"error": {"code": exc.code, "message": exc.message}})
```

---

## 8. Async vs Sync Handlers

| Handler | Runs on | Use when |
|---|---|---|
| `def` | Worker thread pool | Blocking libraries (sync SQLAlchemy, `requests`) |
| `async def` | Event loop | Async libraries (`httpx`, `asyncpg`, async SQLAlchemy) |

Calling blocking code inside `async def` stalls every concurrent request, because the event loop is blocked. When unsure, prefer plain `def`.

---

## 9. Background Tasks

```python
from fastapi import BackgroundTasks

def send_welcome_email(email: str): ...

@app.post("/users", status_code=201)
def register(user: UserCreate, tasks: BackgroundTasks):
    tasks.add_task(send_welcome_email, user.email)   # runs after the response is sent
    return {"status": "created"}
```

For heavy or critical jobs use a real queue (Celery, RQ, Arq).

---

## 10. Testing

```python
from fastapi.testclient import TestClient
from main import app

client = TestClient(app)

def test_create_and_read():
    r = client.post("/items", json={"name": "pen", "price": 5})
    assert r.status_code == 201
    item_id = r.json()["id"]
    assert client.get(f"/items/{item_id}").json()["name"] == "pen"

def test_validation_error():
    assert client.post("/items", json={"price": -1}).status_code == 422
```

---

## 11. CORS (Preview)

```python
from fastapi.middleware.cors import CORSMiddleware

app.add_middleware(
    CORSMiddleware,
    allow_origins=["http://localhost:3000"],
    allow_methods=["*"],
    allow_headers=["*"],
)
```

Full treatment in `06-middleware-security`.

---

## Summary

| Question | Short answer |
|---|---|
| Why is FastAPI fast to develop in? | Type hints drive validation, serialization, and docs automatically |
| What does `response_model` do? | Filters and validates the output; hides fields not in the model |
| Correct way to implement `PATCH`? | Optional-field model plus `model_dump(exclude_unset=True)` |
| `def` or `async def`? | `async def` only with async libraries; otherwise `def` |
