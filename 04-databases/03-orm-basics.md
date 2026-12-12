# 03 - ORM Basics

An **ORM (Object-Relational Mapper)** maps database tables to classes and rows to objects, so you work with Python or JavaScript objects instead of writing SQL strings for every operation.

| Database world | Code world |
|---|---|
| Table | Class (model) |
| Row | Object (instance) |
| Column | Attribute |
| Foreign key / relationship | Reference or collection attribute |
| SQL query | Method calls that generate SQL |

Popular ORMs: SQLAlchemy (Python), Django ORM (Python), Tortoise ORM (Python, async), Prisma, Sequelize, TypeORM (JavaScript/TypeScript).

---

## 1. Why Use an ORM (and Why Not)

| Advantages | Disadvantages |
|---|---|
| Less boilerplate for CRUD | Can generate inefficient queries (N+1) |
| Parameterized queries by default (reduces SQL injection) | Abstraction hides what SQL actually runs |
| Database portability (mostly) | Complex reports and analytics can be awkward |
| Models double as schema documentation and enable migrations | Learning curve and configuration overhead |
| Relationships and transactions handled consistently | Performance cost for bulk operations if misused |

Practical stance: use the ORM for ordinary CRUD and relationships, and drop to raw SQL for complex or performance-critical queries. Always inspect the generated SQL.

---

## 2. SQLAlchemy 2.x: Models

```python
from sqlalchemy import ForeignKey, String, create_engine
from sqlalchemy.orm import DeclarativeBase, Mapped, mapped_column, relationship


class Base(DeclarativeBase):
    pass


class User(Base):
    __tablename__ = "users"

    id: Mapped[int] = mapped_column(primary_key=True)
    name: Mapped[str] = mapped_column(String(100))
    email: Mapped[str] = mapped_column(String(255), unique=True, index=True)

    orders: Mapped[list["Order"]] = relationship(
        back_populates="user", cascade="all, delete-orphan"
    )


class Order(Base):
    __tablename__ = "orders"

    id: Mapped[int] = mapped_column(primary_key=True)
    user_id: Mapped[int] = mapped_column(ForeignKey("users.id"), index=True)
    amount: Mapped[float]

    user: Mapped["User"] = relationship(back_populates="orders")


engine = create_engine("sqlite:///app.db", echo=True)     # echo=True prints the generated SQL
Base.metadata.create_all(engine)                          # fine for demos; use migrations in real projects
```

---

## 3. CRUD with a Session

A `Session` tracks objects and sends changes to the database inside a transaction.

```python
from sqlalchemy import select
from sqlalchemy.orm import Session

with Session(engine) as session:
    # Create
    user = User(name="Asha", email="asha@example.com")
    user.orders.append(Order(amount=500))
    session.add(user)
    session.commit()

    # Read
    one = session.get(User, 1)                                           # by primary key
    asha = session.scalars(select(User).where(User.email == "asha@example.com")).first()
    many = session.scalars(select(User).order_by(User.name).limit(10)).all()

    # Update
    asha.name = "Asha K"                                                 # change attribute
    session.commit()                                                     # UPDATE is issued

    # Delete
    session.delete(asha)                                                 # orders removed via cascade
    session.commit()
```

Filtering, joining, and aggregating:

```python
from sqlalchemy import func

stmt = (
    select(User.name, func.count(Order.id).label("order_count"), func.sum(Order.amount).label("total"))
    .join(Order, Order.user_id == User.id, isouter=True)       # LEFT JOIN
    .group_by(User.id)
    .having(func.coalesce(func.sum(Order.amount), 0) > 250)
)
for name, order_count, total in session.execute(stmt):
    print(name, order_count, total)
```

Raw SQL escape hatch (parameterized):

```python
from sqlalchemy import text
rows = session.execute(text("SELECT id, name FROM users WHERE email = :e"), {"e": "asha@example.com"}).all()
```

---

## 4. Lazy vs Eager Loading and the N+1 Problem

By default, relationships are loaded **lazily**: accessing `user.orders` triggers a query the first time.

```python
users = session.scalars(select(User)).all()          # 1 query
for u in users:
    print(len(u.orders))                             # 1 additional query per user -> N+1
```

Fix with **eager loading**:

```python
from sqlalchemy.orm import selectinload, joinedload

stmt = select(User).options(selectinload(User.orders))     # 2 queries total: users, then orders IN (...)
users = session.scalars(stmt).all()

stmt = select(User).options(joinedload(User.orders))       # 1 query using a JOIN
users = session.scalars(stmt).unique().all()
```

| Strategy | Queries | Best for |
|---|---|---|
| Lazy (default) | 1 + N | Rarely accessed relationships |
| `selectinload` | 2 | Collections (one-to-many) |
| `joinedload` | 1 | Single related objects (many-to-one) |

Detect N+1 by enabling `echo=True` or query logging and counting statements per request.

---

## 5. Sessions and Transactions

| Concept | Meaning |
|---|---|
| Session | Unit of work; collects changes and flushes them as SQL |
| `commit()` | Persist changes and end the transaction |
| `rollback()` | Discard pending changes |
| Autoflush | Pending changes are flushed before queries so reads see them |
| Scope | One session per request; never share a session across threads or requests |

```python
with Session(engine) as session:
    try:
        session.add(Order(user_id=1, amount=100))
        session.add(Order(user_id=999, amount=50))      # violates foreign key
        session.commit()
    except Exception:
        session.rollback()                               # first insert is undone as well
        raise
```

Session per request in FastAPI:

```python
from fastapi import Depends

def get_db():
    with Session(engine) as session:
        yield session

@app.get("/users/{user_id}")
def read_user(user_id: int, db: Session = Depends(get_db)):
    user = db.get(User, user_id)
    if user is None:
        raise HTTPException(404, "User not found")
    return user
```

---

## 6. Migrations with Alembic

Never alter production schemas by hand or with `create_all`. Migrations are versioned, reviewable scripts that evolve the schema.

```bash
pip install alembic
alembic init migrations
# set sqlalchemy.url in alembic.ini and target_metadata = Base.metadata in migrations/env.py

alembic revision --autogenerate -m "add orders table"    # generates a migration from model changes
alembic upgrade head                                     # apply all pending migrations
alembic downgrade -1                                     # revert the last migration
```

| Practice | Reason |
|---|---|
| Commit migration files to version control | Reproducible schemas across environments |
| Review autogenerated migrations | Autogenerate can miss renames and data changes |
| Make migrations backward compatible when possible | Allows zero-downtime deploys (add column, deploy, then drop old) |
| Test migrations on a copy of production data | Catches slow or failing changes |

Equivalent tools: Flask-Migrate (wraps Alembic), Django migrations, Prisma Migrate, Sequelize CLI migrations.

---

## 7. Connection Pooling

Opening a database connection is expensive. Pools keep connections open and reuse them.

```python
engine = create_engine(
    "postgresql+psycopg://user:pass@localhost/app",
    pool_size=10, max_overflow=20, pool_pre_ping=True, pool_recycle=1800,
)
```

| Setting | Meaning |
|---|---|
| `pool_size` | Connections kept open |
| `max_overflow` | Extra connections allowed under load |
| `pool_pre_ping` | Test connections before use to avoid stale ones |
| `pool_recycle` | Replace connections older than N seconds |

Total connections across all app instances must stay below the database's connection limit.

---

## 8. Async SQLAlchemy (Brief)

```python
from sqlalchemy.ext.asyncio import create_async_engine, async_sessionmaker

engine = create_async_engine("postgresql+asyncpg://user:pass@localhost/app")
SessionLocal = async_sessionmaker(engine, expire_on_commit=False)

async def get_user(user_id: int):
    async with SessionLocal() as session:
        return await session.get(User, user_id)
```

Use it with `async def` FastAPI routes and async drivers (`asyncpg`, `aiosqlite`). Do not mix blocking drivers into async handlers.

---

## 9. JavaScript Equivalent: Prisma

```prisma
// schema.prisma
model User {
  id     Int     @id @default(autoincrement())
  name   String
  email  String  @unique
  orders Order[]
}

model Order {
  id     Int   @id @default(autoincrement())
  amount Float
  userId Int
  user   User  @relation(fields: [userId], references: [id])
  @@index([userId])
}
```

```javascript
const { PrismaClient } = require("@prisma/client");
const prisma = new PrismaClient();

// Create
const user = await prisma.user.create({
  data: { name: "Asha", email: "asha@example.com", orders: { create: [{ amount: 500 }] } },
});

// Read (eager load related orders in one call)
const withOrders = await prisma.user.findUnique({ where: { id: user.id }, include: { orders: true } });
const list = await prisma.user.findMany({ orderBy: { name: "asc" }, take: 10 });

// Update
await prisma.user.update({ where: { id: user.id }, data: { name: "Asha K" } });

// Delete
await prisma.user.delete({ where: { id: user.id } });
```

Migrations: `npx prisma migrate dev --name init`.

---

## 10. Repository Pattern (Keeping Routes Clean)

```python
class UserRepository:
    def __init__(self, db: Session):
        self.db = db

    def get(self, user_id: int) -> User | None:
        return self.db.get(User, user_id)

    def create(self, name: str, email: str) -> User:
        user = User(name=name, email=email)
        self.db.add(user)
        self.db.commit()
        self.db.refresh(user)
        return user
```

Routes call the repository; tests can substitute a fake. Keeps SQL and ORM details out of HTTP handlers.

---

## 11. Common Mistakes

| Mistake | Consequence | Fix |
|---|---|---|
| N+1 queries | Slow endpoints | Eager loading, check logs |
| Returning ORM objects with sensitive columns | Data leak | Response schemas (Pydantic `response_model`) |
| One global session | Cross-request state, thread-safety bugs | Session per request |
| Using `create_all` in production | Uncontrolled schema changes | Migrations |
| No indexes on foreign keys and filter columns | Slow joins and filters | Add indexes, verify with `EXPLAIN` |
| Loading entire tables | Memory and latency problems | Pagination, filters, streaming |
| Ignoring transaction boundaries | Partial writes | Commit once per unit of work, roll back on error |
| Building raw SQL with f-strings | SQL injection | Bound parameters |

---

## Summary

| Question | Short answer |
|---|---|
| What is an ORM? | A layer mapping tables to classes and rows to objects, generating SQL for you |
| Biggest ORM pitfall? | The N+1 query problem |
| How to fix N+1? | Eager loading (`selectinload`, `joinedload`) or a join |
| Why migrations? | Versioned, repeatable schema changes across environments |
| What is a session? | A unit of work that tracks changes and commits them in a transaction |
| ORM or raw SQL? | ORM for routine CRUD, raw SQL for complex or performance-critical queries |
