# 04 - Password Hashing

Passwords must never be stored in plain text, and never encrypted in a way the server can reverse. They are stored as **slow, salted, one-way hashes**, so that even a database leak does not immediately expose user passwords.

---

## 1. Hashing vs Encryption vs Encoding

| Concept | Reversible? | Needs a key? | Purpose |
|---|---|---|---|
| Encoding (Base64) | Yes | No | Representation; not security |
| Encryption (AES) | Yes, with the key | Yes | Confidentiality of data you need to read back |
| Hashing | No (one-way) | No | Verification and integrity |
| Password hashing (bcrypt, Argon2) | No | No (uses salt) | Verify passwords while resisting brute force |

Login works by hashing the submitted password and comparing it to the stored hash; the original password is never recoverable.

---

## 2. Why Not Plain SHA-256 or MD5?

General-purpose hashes are designed to be fast. Attackers with GPUs can test billions of guesses per second.

| Attack | How it works | Defense |
|---|---|---|
| Brute force / dictionary | Try many candidate passwords against stolen hashes | Slow, tunable algorithms (work factor) |
| Rainbow tables | Precomputed hash lookups | Unique random salt per password |
| Credential stuffing | Reuse leaked email/password pairs on other sites | Rate limiting, MFA, breached-password checks |
| Timing attacks | Measure comparison time to guess hashes | Constant-time comparison (provided by the libraries) |

---

## 3. Key Concepts

| Term | Meaning |
|---|---|
| Salt | Random per-password value mixed into the hash; makes identical passwords produce different hashes and defeats rainbow tables. Stored alongside the hash. |
| Pepper | Secret value stored outside the database (environment or HSM) and mixed into hashing; adds protection if only the database leaks. |
| Work factor / cost | Tunable parameter that makes hashing deliberately slow (iterations, memory, parallelism). |
| Memory-hard | Requires a lot of RAM per hash, which limits GPU and ASIC cracking (Argon2, scrypt). |

Stored hash example (Argon2 encodes algorithm, parameters, salt, and hash in one string):

```text
$argon2id$v=19$m=65536,t=3,p=4$c29tZXNhbHQ$RdescudvJCsgt3ub+b+dWRWJTmaaJObG
```

---

## 4. Algorithm Comparison

| Algorithm | Status | Notes |
|---|---|---|
| Argon2id | Recommended first choice | Memory-hard; winner of the Password Hashing Competition |
| scrypt | Good | Memory-hard |
| bcrypt | Good, widely supported | Cost factor 12 or higher is typical; input limited to 72 bytes |
| PBKDF2 | Acceptable (needed for some compliance regimes) | Use a very high iteration count; not memory-hard |
| MD5, SHA-1, plain SHA-256/512 | Not acceptable for passwords | Too fast |
| Plain text or reversible encryption | Never | |

---

## 5. Implementation: Python

Argon2 (recommended):

```python
from argon2 import PasswordHasher                # pip install argon2-cffi
from argon2.exceptions import VerifyMismatchError

ph = PasswordHasher()                            # sensible defaults (argon2id)

def hash_password(password: str) -> str:
    return ph.hash(password)                     # salt generated and embedded automatically

def verify_password(password: str, stored_hash: str) -> bool:
    try:
        ph.verify(stored_hash, password)
    except VerifyMismatchError:
        return False
    if ph.check_needs_rehash(stored_hash):       # parameters strengthened since this hash was made
        update_hash_in_db(ph.hash(password))
    return True
```

bcrypt:

```python
import bcrypt                                    # pip install bcrypt

def hash_password(password: str) -> bytes:
    return bcrypt.hashpw(password.encode("utf-8"), bcrypt.gensalt(rounds=12))

def verify_password(password: str, stored_hash: bytes) -> bool:
    return bcrypt.checkpw(password.encode("utf-8"), stored_hash)
```

## 6. Implementation: JavaScript

```javascript
const bcrypt = require("bcrypt");                // npm install bcrypt
const COST = 12;

const hashPassword = (password) => bcrypt.hash(password, COST);
const verifyPassword = (password, hash) => bcrypt.compare(password, hash);
```

For Argon2 in Node, use the `argon2` package: `await argon2.hash(password)` and `await argon2.verify(hash, password)`.

---

## 7. Registration and Login Flow

```python
from fastapi import FastAPI, HTTPException

@app.post("/auth/register", status_code=201)
def register(payload: RegisterIn):
    if repo.email_exists(payload.email):
        raise HTTPException(409, "Email already registered")
    user = repo.create(email=payload.email, password_hash=hash_password(payload.password))
    return {"id": user.id, "email": user.email}              # never return the hash

@app.post("/auth/login")
def login(payload: LoginIn):
    user = repo.find_by_email(payload.email)
    # Same generic message for unknown email and wrong password
    if user is None or not verify_password(payload.password, user.password_hash):
        raise HTTPException(401, "Invalid credentials")
    return {"access_token": create_access_token(user.id), "token_type": "bearer"}
```

Table of design points:

| Point | Reason |
|---|---|
| Generic error: "Invalid credentials" | Prevents account enumeration |
| Never log or return passwords or hashes | Avoid accidental leakage |
| Hash only on the server | Client-side hashing alone does not replace server-side hashing; always use HTTPS |
| Use response models that exclude `password_hash` | Defense against accidental exposure |
| Rehash when parameters improve | Keeps stored hashes up to date |
| Hash in a threadpool or worker if needed | Hashing is intentionally slow and blocks the event loop in async servers |

Dummy-hash trick to reduce user-enumeration timing differences: when the user does not exist, still perform a hash verification against a dummy hash so that the response time is similar.

---

## 8. Password Policy (Modern Guidance)

| Recommendation | Reason |
|---|---|
| Minimum length of at least 8, ideally 12 or more; allow long passphrases (up to 64+ characters) | Length matters more than complexity |
| Do not force periodic rotation | Leads to weak predictable changes; rotate on evidence of compromise |
| Do not require arbitrary composition rules | Encourages `Password1!` patterns |
| Check against breached-password lists (for example Have I Been Pwned k-anonymity API) | Blocks known-compromised passwords |
| Offer MFA | Limits damage from stolen passwords |
| Rate limit and lock out gently on repeated failures | Slows online guessing and credential stuffing |
| Allow paste and password managers | Improves security and usability |

---

## 9. Password Reset Flow

| Step | Detail |
|---|---|
| 1 | User submits email; respond with the same message whether or not the account exists |
| 2 | Generate a cryptographically random token (`secrets.token_urlsafe(32)`) |
| 3 | Store only a hash of the token with an expiry (for example 15 to 60 minutes) and mark single-use |
| 4 | Email a link containing the raw token |
| 5 | On submit, verify the token hash and expiry, set the new password hash, invalidate the token and existing sessions |

```python
import hashlib, secrets
from datetime import datetime, timedelta, timezone

raw = secrets.token_urlsafe(32)
record = {"user_id": user.id,
          "token_hash": hashlib.sha256(raw.encode()).hexdigest(),
          "expires_at": datetime.now(timezone.utc) + timedelta(minutes=30)}
send_email(user.email, f"https://app.example.com/reset?token={raw}")
```

---

## Summary

| Question | Short answer |
|---|---|
| How should passwords be stored? | As salted hashes from a slow algorithm: Argon2id, bcrypt, or scrypt |
| Why not SHA-256? | It is fast, making brute force cheap |
| What is a salt? | Random per-user value that makes identical passwords hash differently and defeats rainbow tables |
| Salt vs pepper? | Salt is stored with the hash; pepper is a secret kept outside the database |
| Hashing vs encryption? | One-way verification vs reversible confidentiality |
| How to avoid user enumeration? | Generic login and reset messages, and similar response timing |
