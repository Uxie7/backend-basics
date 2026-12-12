# 02 - Sessions vs JWT

Both answer the same question: after the user logs in once, how does the server recognize later requests? HTTP is stateless, so some proof of identity must travel with every request.

---

## 1. Session-Based Authentication

```text
1. Client  -> POST /login (email, password)
2. Server  verifies, creates a session record: {sid: "a1b2", user_id: 42, expires: ...}
3. Server  -> Set-Cookie: session=a1b2; HttpOnly; Secure; SameSite=Lax
4. Client  -> every later request automatically carries Cookie: session=a1b2
5. Server  looks up "a1b2" in the session store -> knows it is user 42
6. Logout  -> server deletes the session record
```

| Aspect | Detail |
|---|---|
| State lives | On the server (memory, Redis, database) |
| Client holds | Only an opaque, random session ID |
| Revocation | Immediate: delete the session |
| Scaling | Needs a shared session store across servers (Redis), or sticky sessions |

Flask example (signed cookie sessions):

```python
from flask import Flask, session, jsonify, request

app = Flask(__name__)
app.secret_key = os.environ["SECRET_KEY"]
app.config.update(SESSION_COOKIE_HTTPONLY=True, SESSION_COOKIE_SECURE=True, SESSION_COOKIE_SAMESITE="Lax")

@app.post("/login")
def login():
    user = verify_credentials(request.json["email"], request.json["password"])
    if not user:
        return jsonify(error="Invalid credentials"), 401
    session.clear()
    session["user_id"] = user.id
    return jsonify(ok=True)

@app.get("/me")
def me():
    if "user_id" not in session:
        return jsonify(error="Unauthenticated"), 401
    return jsonify(id=session["user_id"])
```

Note: Flask's default session stores data in a signed (not encrypted) cookie; use server-side sessions (Flask-Session with Redis) when you need revocation or sensitive data.

---

## 2. JWT (JSON Web Token)

A JWT is a compact, signed token that carries claims about the user. The server can verify it without storing anything.

```text
xxxxx.yyyyy.zzzzz
 header . payload . signature
```

| Part | Content | Example (decoded) |
|---|---|---|
| Header | Algorithm and type | `{"alg": "HS256", "typ": "JWT"}` |
| Payload | Claims | `{"sub": "42", "role": "admin", "iat": 1760000000, "exp": 1760000900}` |
| Signature | `HMAC(secret, base64url(header) + "." + base64url(payload))` | Detects tampering |

Important: the header and payload are **Base64URL encoded, not encrypted**. Anyone can read them. Never put secrets or sensitive personal data in a JWT.

Standard claims:

| Claim | Meaning |
|---|---|
| `sub` | Subject (user ID) |
| `iat` | Issued at |
| `exp` | Expiration time |
| `nbf` | Not valid before |
| `iss` | Issuer |
| `aud` | Intended audience |
| `jti` | Unique token ID (useful for revocation lists) |

Signing algorithms:

| Algorithm | Type | Use |
|---|---|---|
| HS256 | Symmetric (shared secret) | One service both signs and verifies |
| RS256 / ES256 | Asymmetric (private key signs, public key verifies) | Many services verify tokens issued by an identity provider |

Request flow:

```http
GET /orders HTTP/1.1
Authorization: Bearer eyJhbGciOiJIUzI1NiIs...
```

The server checks the signature and `exp`, then trusts the claims.

---

## 3. JWT in FastAPI (PyJWT)

```python
import os
from datetime import datetime, timedelta, timezone

import jwt                                   # pip install pyjwt
from fastapi import Depends, FastAPI, HTTPException
from fastapi.security import OAuth2PasswordBearer, OAuth2PasswordRequestForm

SECRET = os.environ["JWT_SECRET"]            # long random value, never hard-coded
ALGORITHM = "HS256"
oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/auth/login")
app = FastAPI()


def create_access_token(user_id: int, minutes: int = 15) -> str:
    now = datetime.now(timezone.utc)
    payload = {"sub": str(user_id), "iat": now, "exp": now + timedelta(minutes=minutes)}
    return jwt.encode(payload, SECRET, algorithm=ALGORITHM)


def get_current_user(token: str = Depends(oauth2_scheme)):
    try:
        payload = jwt.decode(token, SECRET, algorithms=[ALGORITHM])   # always pin algorithms
    except jwt.ExpiredSignatureError:
        raise HTTPException(401, "Token expired", headers={"WWW-Authenticate": "Bearer"})
    except jwt.InvalidTokenError:
        raise HTTPException(401, "Invalid token", headers={"WWW-Authenticate": "Bearer"})
    user = repo.get_user(int(payload["sub"]))
    if user is None:
        raise HTTPException(401, "User not found", headers={"WWW-Authenticate": "Bearer"})
    return user


@app.post("/auth/login")
def login(form: OAuth2PasswordRequestForm = Depends()):
    user = repo.find_by_email(form.username)
    if not user or not verify_password(form.password, user.password_hash):
        raise HTTPException(401, "Invalid credentials")
    return {"access_token": create_access_token(user.id), "token_type": "bearer"}


@app.get("/me")
def me(user=Depends(get_current_user)):
    return {"id": user.id, "email": user.email}
```

## 4. JWT in Express (jsonwebtoken)

```javascript
const jwt = require("jsonwebtoken");
const SECRET = process.env.JWT_SECRET;

const signAccessToken = (userId) =>
  jwt.sign({ sub: String(userId) }, SECRET, { algorithm: "HS256", expiresIn: "15m" });

const requireAuth = (req, res, next) => {
  const [scheme, token] = (req.headers.authorization || "").split(" ");
  if (scheme !== "Bearer" || !token) return res.status(401).json({ error: "Missing token" });
  try {
    req.user = jwt.verify(token, SECRET, { algorithms: ["HS256"] });
    next();
  } catch (err) {
    res.status(401).json({ error: err.name === "TokenExpiredError" ? "Token expired" : "Invalid token" });
  }
};
```

---

## 5. Access Tokens and Refresh Tokens

JWTs cannot be revoked before expiry without extra state, so access tokens are kept short-lived and paired with a refresh token.

| Token | Lifetime | Purpose | Storage |
|---|---|---|---|
| Access token | Minutes (for example 15) | Sent with API requests | Memory (SPA) or secure storage (mobile) |
| Refresh token | Days to weeks | Obtain new access tokens | `HttpOnly` cookie or secure storage; tracked server-side |

```text
1. Login          -> access token (15 min) + refresh token (7 days)
2. API calls      -> Authorization: Bearer <access>
3. Access expires -> POST /auth/refresh with refresh token
4. Server         -> verifies, rotates: issues new access + new refresh, invalidates old refresh
5. Logout         -> delete refresh token record (access token dies within minutes)
```

Refresh token rotation with reuse detection: each refresh token is single-use. If an already-used refresh token appears again, assume theft and revoke the whole token family.

---

## 6. Where to Store Tokens in Browsers

| Storage | XSS risk | CSRF risk | Notes |
|---|---|---|---|
| `localStorage` | High: any injected script can read it | None (not sent automatically) | Common but riskiest against XSS |
| In-memory variable | Lower | None | Lost on refresh; pair with an `HttpOnly` refresh cookie |
| `HttpOnly` cookie | JavaScript cannot read it | Yes: sent automatically | Use `SameSite` and CSRF tokens |

A widely recommended pattern: short-lived access token in memory plus refresh token in an `HttpOnly; Secure; SameSite` cookie.

---

## 7. Comparison

| Aspect | Session (cookie + store) | JWT (bearer token) |
|---|---|---|
| Server state | Required (session store) | None for access tokens |
| Revocation | Immediate | Hard until expiry (use short life, denylist, rotation) |
| Scalability | Needs shared store | Any instance can verify |
| Payload | Data lives on the server | Claims travel in the token (size grows) |
| Best for | Server-rendered web apps, same-domain sites | APIs, SPAs, mobile apps, microservices, third-party clients |
| Cross-domain / mobile | Awkward (cookies) | Natural (header) |
| Main risks | CSRF, session fixation | Theft of the token, weak secrets, bad validation, no revocation |
| Logout | Delete session | Client discards token; server must track refresh tokens |

JWT is not automatically better. For a single web app on one domain, sessions are simpler and safer.

---

## 8. JWT Pitfalls Checklist

| Pitfall | Fix |
|---|---|
| Accepting `alg: none` or letting the token choose the algorithm | Pin `algorithms=["HS256"]` (or your chosen one) on verification |
| Weak or hard-coded secret | Long random secret from environment or secret manager; rotate periodically |
| No expiration | Always set `exp`; keep it short |
| Sensitive data in payload | Payload is readable; store only identifiers and minimal claims |
| Not validating `iss` and `aud` | Verify them when multiple services or providers are involved |
| Storing tokens in `localStorage` with weak XSS defenses | Prefer memory plus `HttpOnly` refresh cookie, and apply a strict CSP |
| Long-lived access tokens | Use 5 to 15 minutes plus refresh tokens |
| Treating a decoded token as verified | Always verify the signature before trusting claims |

---

## Summary

| Question | Short answer |
|---|---|
| Session vs JWT in one line? | Sessions keep state on the server and give the client an opaque ID; JWTs put signed claims in the token so the server stays stateless. |
| Is a JWT encrypted? | No, only signed; payload is readable. |
| How do you log out with JWT? | Short access expiry, delete or rotate refresh tokens, optionally a denylist by `jti`. |
| Why a refresh token? | Allows short-lived access tokens without forcing frequent logins, and gives a revocation point. |
| HS256 vs RS256? | Shared secret vs public/private key pair. |
