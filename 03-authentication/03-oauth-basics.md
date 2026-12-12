# 03 - OAuth 2.0 and OpenID Connect Basics

**OAuth 2.0** is an authorization framework that lets an application obtain limited access to a user's resources on another service **without receiving the user's password**. **OpenID Connect (OIDC)** is a thin identity layer on top of OAuth 2.0 that adds authentication ("who is this user?").

| | OAuth 2.0 | OpenID Connect |
|---|---|---|
| Purpose | Delegated authorization (access to resources) | Authentication (login, identity) |
| Main artifact | Access token | ID token (a JWT) plus access token |
| Example | "Let this app read my Google Calendar" | "Sign in with Google" |
| Key addition | Scopes and grants | `openid` scope, ID token, `userinfo` endpoint |

---

## 1. Roles

| Role | Description | Example |
|---|---|---|
| Resource owner | The user who owns the data | You |
| Client | The application requesting access | A scheduling web app |
| Authorization server | Authenticates the user and issues tokens | Google accounts |
| Resource server | The API that holds the data and validates access tokens | Google Calendar API |

Why it exists: before OAuth, apps asked for your Google password directly, giving them full, unrevocable access. OAuth gives them a scoped, revocable token instead.

---

## 2. Key Terms

| Term | Meaning |
|---|---|
| Scope | A permission string requested by the client, such as `read:calendar` or `openid email profile` |
| Access token | Short-lived credential used to call the API |
| Refresh token | Long-lived credential used to get new access tokens |
| ID token | OIDC JWT proving the user's identity (claims such as `sub`, `email`) |
| Client ID | Public identifier of the application |
| Client secret | Confidential credential of server-side clients (never in browsers or mobile apps) |
| Redirect URI | Pre-registered URL where the authorization server sends the user back |
| Grant type | The flow used to obtain tokens |
| `state` | Random value that protects against CSRF in the redirect |

---

## 3. Authorization Code Flow (with PKCE)

The recommended flow for web apps, SPAs, and mobile apps.

```text
User        Client app                 Authorization server            Resource server
 |  click "Sign in with X"                       |                              |
 |------------>|                                  |                              |
 |             | 1. redirect to /authorize  ----->|                              |
 |<-------------------------------------------- login + consent screen          |
 |  approve                                       |                              |
 |------------------------------------------------>|                              |
 |             |<---- 2. redirect to redirect_uri?code=AUTH_CODE&state=...        |
 |             | 3. POST /token (code + code_verifier + client_id) ------------->|
 |             |<---- 4. access_token (+ refresh_token, id_token)                |
 |             | 5. GET /api/resource  Authorization: Bearer access_token ------>|
 |             |<---- 6. protected data                                          |
```

Step 1: authorization request.

```text
GET https://auth.example.com/authorize
  ?response_type=code
  &client_id=abc123
  &redirect_uri=https%3A%2F%2Fapp.example.com%2Fcallback
  &scope=openid%20email%20profile
  &state=Zq81xk...
  &code_challenge=E9Melhoa2OwvFrEMTJguCHaoeK1t8URWbuGJSstw-cM
  &code_challenge_method=S256
```

Step 3: token exchange.

```http
POST /token HTTP/1.1
Host: auth.example.com
Content-Type: application/x-www-form-urlencoded

grant_type=authorization_code&code=AUTH_CODE&redirect_uri=https%3A%2F%2Fapp.example.com%2Fcallback
&client_id=abc123&code_verifier=dBjftJeZ4CVP-mB92K27uhbUJU1p1r_wW1gFWFOEjXk
```

Step 4: response.

```json
{
  "access_token": "eyJhbGciOi...",
  "token_type": "Bearer",
  "expires_in": 3600,
  "refresh_token": "8xLOxBtZp8",
  "id_token": "eyJhbGciOi..."
}
```

### Why the authorization code instead of returning the token directly?

The code travels through the browser (redirect URL, visible in history and logs) but is useless alone: it must be exchanged over a direct back-channel request, which in confidential clients also requires the client secret, and with PKCE requires the original `code_verifier`.

---

## 4. PKCE (Proof Key for Code Exchange)

PKCE protects public clients (SPAs, mobile apps) that cannot keep a secret, by binding the authorization code to the client instance that started the flow.

```python
import base64, hashlib, secrets

code_verifier = secrets.token_urlsafe(64)                      # kept by the client
digest = hashlib.sha256(code_verifier.encode()).digest()
code_challenge = base64.urlsafe_b64encode(digest).rstrip(b"=").decode()   # sent in step 1
# code_verifier is sent in step 3; the server recomputes the challenge and compares
```

An attacker who steals the authorization code cannot redeem it without the verifier.

---

## 5. Grant Types

| Grant | Use case | Status |
|---|---|---|
| Authorization Code + PKCE | User-facing apps (web, SPA, mobile) | Recommended |
| Client Credentials | Machine-to-machine; no user involved | Recommended for services |
| Device Code | Devices without a browser or keyboard (smart TV, CLI) | Recommended for those cases |
| Refresh Token | Obtain new access tokens | Standard companion flow |
| Implicit | Token returned in the URL fragment | Deprecated; do not use |
| Resource Owner Password | App collects username and password directly | Deprecated; avoid |

Client credentials example (service to service):

```python
import requests

res = requests.post(
    "https://auth.example.com/token",
    data={"grant_type": "client_credentials", "scope": "read:reports"},
    auth=(CLIENT_ID, CLIENT_SECRET),
    timeout=10,
)
token = res.json()["access_token"]
requests.get("https://api.example.com/reports", headers={"Authorization": f"Bearer {token}"})
```

---

## 6. Implementing the Client Side in FastAPI (Authorization Code Flow)

```python
import secrets
import requests
from fastapi import FastAPI, HTTPException, Request
from fastapi.responses import RedirectResponse
from starlette.middleware.sessions import SessionMiddleware
from urllib.parse import urlencode

app = FastAPI()
app.add_middleware(SessionMiddleware, secret_key=os.environ["SESSION_SECRET"])

AUTH_URL = "https://auth.example.com/authorize"
TOKEN_URL = "https://auth.example.com/token"
REDIRECT_URI = "http://localhost:8000/callback"


@app.get("/login")
def login(request: Request):
    state = secrets.token_urlsafe(16)
    request.session["oauth_state"] = state
    params = {
        "response_type": "code", "client_id": CLIENT_ID, "redirect_uri": REDIRECT_URI,
        "scope": "openid email profile", "state": state,
    }
    return RedirectResponse(f"{AUTH_URL}?{urlencode(params)}")


@app.get("/callback")
def callback(request: Request, code: str, state: str):
    if state != request.session.pop("oauth_state", None):
        raise HTTPException(400, "Invalid state")                   # CSRF protection
    res = requests.post(TOKEN_URL, data={
        "grant_type": "authorization_code", "code": code, "redirect_uri": REDIRECT_URI,
        "client_id": CLIENT_ID, "client_secret": CLIENT_SECRET,
    }, timeout=10)
    res.raise_for_status()
    tokens = res.json()
    # Validate the id_token signature, iss, aud, exp, then create your own app session
    request.session["user"] = extract_identity(tokens["id_token"])
    return RedirectResponse("/")
```

In production, use a maintained library (Authlib, `python-social-auth`, `passport.js`, Auth.js) rather than hand-rolling token validation.

---

## 7. Validating Tokens on the Resource Server

| Check | Reason |
|---|---|
| Signature (using the provider's public keys, JWKS) | Token is genuine and untampered |
| `exp`, `nbf` | Token is currently valid |
| `iss` | Issued by the expected authorization server |
| `aud` | Token was meant for this API |
| `scope` | Token grants the permission needed for this endpoint |

Opaque (non-JWT) access tokens are validated by calling the provider's introspection endpoint instead.

---

## 8. OAuth 2.0 vs JWT vs Sessions

| Concept | What it is |
|---|---|
| OAuth 2.0 | A protocol for obtaining tokens (a process) |
| JWT | A token format (often used as an access token or ID token) |
| Session | A server-side record plus cookie (a different way to maintain login) |

They are not alternatives at the same level: an OAuth flow can issue JWT access tokens, and after an OIDC login an app often creates its own session.

---

## 9. Common Security Issues

| Issue | Prevention |
|---|---|
| Missing `state` check (login CSRF) | Generate, store, and verify `state` |
| Open redirect or loose redirect URI matching | Register exact redirect URIs; match exactly |
| Authorization code interception | PKCE for all clients |
| Client secret in a SPA or mobile app | Public clients must not rely on secrets; use PKCE |
| Over-broad scopes | Request least privilege |
| Not validating `aud` and `iss` of tokens | Always validate |
| Storing tokens insecurely | Short lifetimes, secure storage, refresh rotation |

---

## Summary

| Question | Short answer |
|---|---|
| What is OAuth 2.0? | A framework for delegated, scoped access to resources without sharing passwords |
| OAuth vs OIDC? | OAuth authorizes access; OIDC adds authentication with an ID token |
| Which flow for a SPA or mobile app? | Authorization Code with PKCE |
| Which flow for service-to-service? | Client Credentials |
| What does `state` prevent? | CSRF on the redirect callback |
| What does PKCE prevent? | Authorization code interception and replay |
