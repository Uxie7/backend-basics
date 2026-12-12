# 05 - Transactions and Concurrency

Correctness bugs in backends often appear only under concurrent load: double spending, overselling stock, lost updates. This document explains how databases prevent them and how your code should use those mechanisms.

---

## 1. Transaction Control

A transaction groups statements into one atomic unit.

```sql
BEGIN;
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
SAVEPOINT after_debit;
UPDATE accounts SET balance = balance + 100 WHERE id = 2;
-- something goes wrong with the second step only:
ROLLBACK TO after_debit;        -- undo back to the savepoint, transaction still open
COMMIT;                         -- or ROLLBACK; to discard everything
```

| Command | Effect |
|---|---|
| `BEGIN` / `START TRANSACTION` | Start a transaction |
| `COMMIT` | Make all changes permanent |
| `ROLLBACK` | Undo all changes since `BEGIN` |
| `SAVEPOINT name` / `ROLLBACK TO name` | Partial rollback within a transaction |

Most drivers start a transaction implicitly on the first write and require an explicit `commit()`.

```python
# Correct pattern: commit on success, roll back on any error
with Session(engine) as session:
    try:
        transfer(session, src=1, dst=2, amount=100)
        session.commit()
    except Exception:
        session.rollback()
        raise
```

---

## 2. Concurrency Anomalies

Two transactions running at the same time can interfere.

| Anomaly | Description | Example |
|---|---|---|
| Dirty read | Reading data another transaction has not committed | See a balance that is later rolled back |
| Non-repeatable read | Re-reading a row gives a different value | Balance changes between two reads |
| Phantom read | Re-running a query returns different rows | New matching row appears mid-transaction |
| Lost update | Two transactions read, then both write, and one overwrites the other | Two admins edit stock simultaneously |
| Write skew | Two transactions each check a condition and write different rows, jointly breaking a rule | Two doctors both go off call, leaving nobody on call |

### Lost update timeline

```text
Stock = 10
T1: read stock (10)
T2: read stock (10)
T1: write stock = 10 - 1 = 9
T2: write stock = 10 - 1 = 9     <- should be 8; T1's update is lost
```

---

## 3. Isolation Levels

| Level | Dirty read | Non-repeatable read | Phantom read | Notes |
|---|---|---|---|---|
| Read uncommitted | Possible | Possible | Possible | Rarely used |
| Read committed | Prevented | Possible | Possible | Default in PostgreSQL and Oracle |
| Repeatable read | Prevented | Prevented | Engine dependent | Default in MySQL InnoDB; PostgreSQL's version also prevents phantoms |
| Serializable | Prevented | Prevented | Prevented | Behaves as if transactions ran one at a time; may abort with serialization errors that must be retried |

```sql
BEGIN ISOLATION LEVEL SERIALIZABLE;
-- ...
COMMIT;
```

```python
engine = create_engine(url, isolation_level="REPEATABLE READ")
```

Higher isolation means fewer anomalies but lower concurrency and more retries.

### MVCC

Most modern engines (PostgreSQL, MySQL InnoDB, Oracle) use **multi-version concurrency control**: readers see a consistent snapshot while writers create new row versions, so reads do not block writes and writes do not block reads.

---

## 4. Fixing Lost Updates

### Option 1: Atomic update in SQL (preferred when possible)

```sql
UPDATE products SET stock = stock - 1 WHERE id = 7 AND stock > 0;
```

```python
result = session.execute(
    text("UPDATE products SET stock = stock - 1 WHERE id = :id AND stock > 0"), {"id": 7}
)
session.commit()
if result.rowcount == 0:
    raise HTTPException(409, "Out of stock")
```

The database performs read-modify-write atomically and the `WHERE stock > 0` prevents overselling. No explicit lock needed.

### Option 2: Pessimistic locking (`SELECT ... FOR UPDATE`)

Lock the row up front so others wait.

```sql
BEGIN;
SELECT balance FROM accounts WHERE id = 1 FOR UPDATE;    -- other writers to this row wait here
UPDATE accounts SET balance = balance - 100 WHERE id = 1;
COMMIT;
```

```python
account = session.scalars(
    select(Account).where(Account.id == 1).with_for_update()
).one()
account.balance -= 100
session.commit()
```

| Variant | Meaning |
|---|---|
| `FOR UPDATE` | Exclusive row lock |
| `FOR SHARE` | Shared lock; blocks writers, allows other readers |
| `NOWAIT` | Fail immediately if the row is locked |
| `SKIP LOCKED` | Skip locked rows; ideal for job queues |

Job queue pattern with `SKIP LOCKED`:

```sql
SELECT id FROM jobs WHERE status = 'pending' ORDER BY id LIMIT 1 FOR UPDATE SKIP LOCKED;
```

### Option 3: Optimistic locking (version column)

Assume conflicts are rare; detect them at write time.

```sql
UPDATE documents
SET body = :body, version = version + 1
WHERE id = :id AND version = :version_read_earlier;
-- 0 rows affected means someone else changed it first: return 409 or retry
```

SQLAlchemy has built-in support:

```python
class Document(Base):
    __tablename__ = "documents"
    id: Mapped[int] = mapped_column(primary_key=True)
    body: Mapped[str]
    version_id: Mapped[int] = mapped_column(nullable=False)
    __mapper_args__ = {"version_id_col": version_id}

# On conflict SQLAlchemy raises sqlalchemy.orm.exc.StaleDataError
```

HTTP form: send the version as an `ETag`, require `If-Match` on `PUT`, and return `412 Precondition Failed` (or `409`) on mismatch.

| Approach | Best when | Trade-off |
|---|---|---|
| Atomic SQL update | Simple counters and balances | Limited to what one statement can express |
| Pessimistic lock | High contention, critical sections | Blocking, risk of deadlocks, lower throughput |
| Optimistic lock | Low contention, user edits | Must handle and retry conflicts |
| Higher isolation (serializable) | Complex invariants | Retries on serialization failures |

---

## 5. Locks and Deadlocks

| Lock type | Description |
|---|---|
| Shared (read) lock | Many holders; blocks writers |
| Exclusive (write) lock | One holder; blocks everyone else |
| Row-level lock | Locks specific rows (InnoDB, PostgreSQL) |
| Table-level lock | Locks the whole table (DDL, some operations) |

A **deadlock** occurs when transactions wait for each other in a cycle.

```text
T1: locks row A          T2: locks row B
T1: wants row B (waits)  T2: wants row A (waits)    -> cycle; database aborts one transaction
```

Prevention:

| Practice | Reason |
|---|---|
| Acquire locks in a consistent order (for example by ascending id) | Breaks the cycle |
| Keep transactions short | Less time holding locks |
| Do not call external services or wait for user input inside a transaction | Holds locks for unpredictable time |
| Retry after a deadlock error | The database picks a victim; the retry usually succeeds |

```python
def transfer(session, src_id, dst_id, amount):
    first, second = sorted((src_id, dst_id))             # consistent lock ordering
    accounts = {
        a.id: a for a in session.scalars(
            select(Account).where(Account.id.in_([first, second])).order_by(Account.id).with_for_update()
        )
    }
    if accounts[src_id].balance < amount:
        raise ValueError("Insufficient funds")
    accounts[src_id].balance -= amount
    accounts[dst_id].balance += amount
```

---

## 6. Retrying Transient Failures

Serialization failures and deadlocks are expected under concurrency and should be retried.

```python
import time
from sqlalchemy.exc import OperationalError

def run_with_retry(fn, attempts=3):
    for attempt in range(attempts):
        try:
            with Session(engine) as session:
                result = fn(session)
                session.commit()
                return result
        except OperationalError:                          # deadlock / serialization failure
            if attempt == attempts - 1:
                raise
            time.sleep(0.05 * (2 ** attempt))             # short exponential backoff
```

Only retry operations that are safe to repeat (the whole transaction is rolled back, so re-running it is safe if it has no external side effects).

---

## 7. Constraints as Concurrency Protection

Application-level checks race; database constraints do not.

```python
# Racy: two requests can both pass the check, then both insert
if not repo.email_exists(email):
    repo.create(email)

# Safe: rely on a UNIQUE constraint and handle the error
try:
    repo.create(email)
except IntegrityError:
    raise HTTPException(409, "Email already registered")
```

| Mechanism | Protects against |
|---|---|
| `UNIQUE` | Duplicate rows |
| `CHECK (balance >= 0)` | Invalid values |
| Foreign keys | Orphaned rows |
| Unique idempotency key column | Duplicate processing of retried requests |

---

## 8. Transactions in an API

| Practice | Reason |
|---|---|
| One session and one transaction per request | Clear unit of work, no shared state |
| Commit once at the end; roll back on any exception | Prevents partial writes |
| Validate input before opening the transaction | Shorter transactions |
| Do not hold a transaction while calling slow external APIs | Avoids long locks |
| Side effects (emails, messages) after commit | Avoids sending for rolled-back work |

Outbox pattern: write the event to an `outbox` table inside the same transaction as the business change; a separate worker publishes it. This guarantees the change and the event are never out of sync.

---

## 9. Across Services: Distributed Transactions

A single database transaction cannot span multiple services or databases.

| Approach | Idea | Trade-off |
|---|---|---|
| Two-phase commit (2PC) | Coordinator asks all participants to prepare, then commit | Strong consistency, blocking, rarely used in microservices |
| Saga | Sequence of local transactions with compensating actions on failure (for example refund if shipping fails) | Eventual consistency; compensation logic needed |
| Outbox plus idempotent consumers | Reliable event delivery with safe re-processing | More moving parts |

---

## 10. Worked Example: Prevent Overselling

```python
@app.post("/orders", status_code=201)
def place_order(payload: OrderIn, db: Session = Depends(get_db)):
    try:
        updated = db.execute(
            text("UPDATE products SET stock = stock - :q WHERE id = :id AND stock >= :q"),
            {"q": payload.quantity, "id": payload.product_id},
        ).rowcount
        if updated == 0:
            db.rollback()
            raise HTTPException(409, "Insufficient stock")
        order = Order(product_id=payload.product_id, quantity=payload.quantity)
        db.add(order)
        db.commit()                                   # stock decrement and order succeed together
        return order
    except HTTPException:
        raise
    except Exception:
        db.rollback()
        raise
```

Two concurrent buyers of the last unit: the first `UPDATE` succeeds; the second sees `stock` already 0 and affects 0 rows, so it is rejected with `409`.

---

## Summary

| Question | Short answer |
|---|---|
| What is a lost update? | Two transactions overwrite each other's read-modify-write; fix with atomic updates, locking, or versioning |
| Optimistic vs pessimistic locking? | Optimistic detects conflicts at write time with a version; pessimistic locks rows up front |
| What is a deadlock and how to avoid it? | Circular lock wait; lock in a consistent order, keep transactions short, and retry |
| Default isolation level? | Read committed in PostgreSQL; repeatable read in MySQL InnoDB |
| Best way to prevent overselling? | Conditional atomic update (`stock >= qty`) and check the affected row count |
| Why constraints over app checks? | Application checks race under concurrency; constraints are enforced atomically |
