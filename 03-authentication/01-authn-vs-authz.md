# 01 - Authentication vs Authorization

| | Authentication (AuthN) | Authorization (AuthZ) |
|---|---|---|
| Question answered | Who are you? | What are you allowed to do? |
| Happens | First | After authentication |
| Input | Credentials: password, token, key, biometric | Identity plus roles, permissions, policies, resource ownership |
| Failure response | `401 Unauthorized` | `403 Forbidden` |
| Example | Logging in with email and password | A regular user trying to delete another user's account |
| Typical tooling | Passwords, JWT, sessions, OAuth/OIDC, MFA | RBAC, ABAC, ACLs, ownership checks |

Analogy: showing your ID at the airport entrance proves who you are (authentication); your boarding pass decides which gate you may enter (authorization).

---

## 1. Authentication

Authentication verifies a claimed identity. Factors of authentication:

| Factor | Description | Examples |
|---|---|---|
| Knowledge | Something you know | Password, PIN |
| Possession | Something you have | Phone (OTP app), hardware key, email link |
| Inherence | Something you are | Fingerprint, face |

Multi-factor authentication (MFA) combines two or more different factors. Two passwords are not MFA.

Common authentication mechanisms for APIs:

| Mechanism | How it works | Typical use |
|---|---|---|
| Session cookie | Server stores session; browser sends session ID cookie | Traditional web apps |
| Bearer token (JWT) | Client sends a signed token in `Authorization` header | SPAs, mobile apps, APIs |
| API key | Static secret identifying an application | Server-to-server, third-party developers |
| Basic auth | Base64 `username:password` on every request | Internal tools only, always over HTTPS |
| OAuth 2.0 / OpenID Connect | Delegated login through an identity provider | "Sign in with Google" |
| mTLS | Client certificate verifies the caller | Service-to-service in zero-trust networks |

---

## 2. Authorization

Authorization decides whether an authenticated identity may perform an action on a resource.

| Model | Idea | Example |
|---|---|---|
| ACL (access control list) | Each resource lists who may access it | File shared with specific users |
| RBAC (role-based) | Permissions attached to roles; users hold roles | `admin`, `editor`, `viewer` |
| ABAC (attribute-based) | Decisions from attributes of user, resource, context | "Doctors may read records of patients in their own department during working hours" |
| Ownership checks | User may act only on resources they own | `order.user_id == current_user.id` |
| Scopes | Permissions granted to a token | `read:orders`, `write:orders` |

---

## 3. 401 vs 403

```http
HTTP/1.1 401 Unauthorized
WWW-Authenticate: Bearer
```
No or invalid credentials: the client should authenticate (log in, refresh token).

```http
HTTP/1.1 403 Forbidden
```
Identity is known but permission is missing: logging in again will not help.

To avoid revealing that a private resource exists, some APIs return `404` instead of `403` for resources the caller may not know about.

---

## 4. Request Flow in an API

```text
Request
  |
  v
[1] Authentication: read credential, verify it, identify the user   -> fail: 401
  |
  v
[2] Authorization: role / scope / ownership check                   -> fail: 403
  |
  v
[3] Validation and business logic
  |
  v
Response
```

---

## 5. Implementation: FastAPI

Authentication dependency (JWT handling is covered in `02-sessions-vs-jwt.md`):

```python
from fastapi import Depends, HTTPException, status
from fastapi.security import OAuth2PasswordBearer

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="/auth/login")

def get_current_user(token: str = Depends(oauth2_scheme)) -> User:
    user = verify_token_and_load_user(token)          # raises on failure
    if user is None:
        raise HTTPException(
            status_code=status.HTTP_401_UNAUTHORIZED,
            detail="Invalid or expired credentials",
            headers={"WWW-Authenticate": "Bearer"},
        )
    return user
```

Role-based authorization dependency:

```python
def require_role(*roles: str):
    def checker(user: User = Depends(get_current_user)) -> User:
        if user.role not in roles:
            raise HTTPException(status_code=403, detail="Insufficient permissions")
        return user
    return checker

@app.delete("/users/{user_id}")
def delete_user(user_id: int, admin: User = Depends(require_role("admin"))):
    ...
```

Ownership check (prevents IDOR):

```python
@app.get("/orders/{order_id}")
def get_order(order_id: int, user: User = Depends(get_current_user), db=Depends(get_db)):
    order = db.get(Order, order_id)
    if order is None or order.user_id != user.id:
        raise HTTPException(status_code=404, detail="Order not found")
    return order
```

## 6. Implementation: Flask and Express

Flask decorator:

```python
from functools import wraps
from flask import g, jsonify

def login_required(fn):
    @wraps(fn)
    def wrapper(*args, **kwargs):
        user = authenticate_request()           # reads Authorization header
        if user is None:
            return jsonify(error="Unauthenticated"), 401
        g.user = user
        return fn(*args, **kwargs)
    return wrapper

def roles_required(*roles):
    def decorator(fn):
        @wraps(fn)
        @login_required
        def wrapper(*args, **kwargs):
            if g.user.role not in roles:
                return jsonify(error="Forbidden"), 403
            return fn(*args, **kwargs)
        return wrapper
    return decorator
```

Express middleware:

```javascript
const requireAuth = (req, res, next) => {
  const user = authenticate(req.headers.authorization);
  if (!user) return res.status(401).json({ error: "Unauthenticated" });
  req.user = user;
  next();
};

const requireRole = (...roles) => (req, res, next) =>
  roles.includes(req.user.role) ? next() : res.status(403).json({ error: "Forbidden" });

app.delete("/users/:id", requireAuth, requireRole("admin"), deleteUser);
```

---

## 7. Common Vulnerabilities and Mistakes

| Issue | Description | Prevention |
|---|---|---|
| IDOR / BOLA | Changing `/orders/7` to `/orders/8` exposes another user's data | Check ownership on every object access |
| Broken function-level authorization | Normal users can call admin endpoints | Enforce roles server-side on every route |
| Trusting the client | Role sent in the request body or stored in an editable cookie | Take identity and role from verified server-side data or signed token |
| Authorization only in the UI | Hidden buttons are not security | Enforce on the API |
| Mass assignment | Client sets `is_admin: true` in a payload | Use explicit input schemas that exclude privileged fields |
| Confusing 401 and 403 | Causes redirect loops or leaks information | Use each as defined above |
| Verbose login errors | "Email not found" reveals which accounts exist | Return a generic "Invalid credentials" |

---

## Summary

| Question | Short answer |
|---|---|
| AuthN vs AuthZ? | Identity verification vs permission checking |
| Which comes first? | Authentication |
| 401 vs 403? | Unauthenticated vs authenticated but not permitted |
| RBAC vs ABAC? | Permissions by role vs by attributes and context |
| Biggest API authorization bug? | Missing object-level ownership checks (IDOR/BOLA) |
