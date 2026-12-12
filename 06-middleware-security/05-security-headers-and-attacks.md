# 05 - Security Headers and Common Attacks

Middleware is where most baseline web security is applied. This file covers the HTTP headers every API should set and the common attacks they defend against.

---

## 1. HTTPS and HSTS

| Item | Detail |
|---|---|
| HTTPS everywhere | Encrypts traffic and authenticates the server; terminate TLS at the proxy or load balancer |
| HTTP to HTTPS redirect | Redirect with `301`/`308`; FastAPI has `HTTPSRedirectMiddleware`, Express uses a proxy-aware redirect |
| HSTS | Tells browsers to use HTTPS only for this domain for a period |

```http
Strict-Transport-Security: max-age=31536000; includeSubDomains
```

Enable HSTS only after HTTPS works everywhere, since browsers will refuse plain HTTP for the whole max-age.

---

## 2. Security Headers

| Header | Purpose | Recommended value |
|---|---|---|
| `Strict-Transport-Security` | Force HTTPS | `max-age=31536000; includeSubDomains` |
| `X-Content-Type-Options` | Stop browsers guessing content types (MIME sniffing) | `nosniff` |
| `Content-Security-Policy` | Restrict where scripts, styles, frames, and connections may load from; mitigates XSS | For APIs returning JSON: `default-src 'none'; frame-ancestors 'none'`; for web pages a tailored policy |
| `X-Frame-Options` / CSP `frame-ancestors` | Prevent clickjacking (embedding your page in a malicious frame) | `DENY` or `frame-ancestors 'none'` |
| `Referrer-Policy` | Limit URL information sent in the `Referer` header | `strict-origin-when-cross-origin` or `no-referrer` |
| `Permissions-Policy` | Disable browser features not needed | `geolocation=(), camera=(), microphone=()` |
| `Cache-Control` | Prevent caching of sensitive responses | `no-store` for authenticated or personal data |
| `Cross-Origin-Resource-Policy` | Control who may embed your resources | `same-origin` or `same-site` |
| Remove `Server` / `X-Powered-By` | Reduce fingerprinting | Disable in framework or proxy |

### Express: Helmet

```javascript
const helmet = require("helmet");
app.use(helmet());                       // sets a sensible group of headers
app.disable("x-powered-by");             // helmet also removes it
```

### FastAPI middleware

```python
from fastapi import FastAPI, Request

app = FastAPI()

@app.middleware("http")
async def security_headers(request: Request, call_next):
    response = await call_next(request)
    response.headers["X-Content-Type-Options"] = "nosniff"
    response.headers["X-Frame-Options"] = "DENY"
    response.headers["Referrer-Policy"] = "strict-origin-when-cross-origin"
    response.headers["Strict-Transport-Security"] = "max-age=31536000; includeSubDomains"
    response.headers["Content-Security-Policy"] = "default-src 'none'; frame-ancestors 'none'"
    if request.url.path.startswith(("/auth", "/me", "/account")):
        response.headers["Cache-Control"] = "no-store"
    return response
```

Note: a strict CSP such as `default-src 'none'` would break the Swagger UI (`/docs`) page, which loads scripts and styles; relax or exclude the docs routes.

### Flask

```python
@app.after_request
def security_headers(response):
    response.headers["X-Content-Type-Options"] = "nosniff"
    response.headers["X-Frame-Options"] = "DENY"
    response.headers["Referrer-Policy"] = "strict-origin-when-cross-origin"
    return response
```

(`flask-talisman` configures this group, including HSTS and CSP.)

Check results with tools such as securityheaders.com or `curl -I https://yourdomain`.

---

## 3. Cookie Security

```http
Set-Cookie: session=abc123; HttpOnly; Secure; SameSite=Lax; Path=/; Max-Age=3600
```

| Attribute | Protects against |
|---|---|
| `HttpOnly` | JavaScript reading the cookie (XSS theft) |
| `Secure` | Sending over plain HTTP |
| `SameSite=Lax` or `Strict` | Cross-site request forgery (CSRF) |
| `__Host-` prefix | Forces `Secure`, `Path=/`, no `Domain`; prevents subdomain overrides |
| Short `Max-Age` and rotation on login | Session fixation and long-lived stolen sessions |

---

## 4. Common Attacks and Defenses

| Attack | What happens | Defense |
|---|---|---|
| SQL injection | Input alters the SQL query | Parameterized queries or an ORM; least-privilege database user |
| XSS (cross-site scripting) | Attacker script runs in a victim's browser | Escape output by context, CSP, `HttpOnly` cookies, sanitize rich text with an allow-list library |
| CSRF | Another site makes the victim's browser send authenticated requests (cookie auth) | `SameSite` cookies, CSRF tokens, custom header checks; bearer tokens in headers are not auto-sent |
| Broken authentication | Weak login, credential stuffing, session flaws | Password hashing, MFA, rate limiting, secure sessions and tokens |
| IDOR / BOLA | Access another user's object by changing an ID | Authorize ownership on every object access |
| Mass assignment | Client sets privileged fields | Explicit input schemas, forbid extra fields |
| SSRF | Server fetches an attacker-chosen internal URL | Allow-list destinations, block private IP ranges and metadata endpoints, validate URLs |
| Security misconfiguration | Debug mode, default credentials, open admin panels, verbose errors | Hardened config per environment, disable debug, generic errors |
| Sensitive data exposure | Secrets or personal data leak in responses, logs, URLs | Response schemas, redaction, TLS, encryption at rest |
| Vulnerable dependencies | Known CVEs in libraries | Dependency scanning and updates (`pip-audit`, `npm audit`, Dependabot) |
| Brute force / enumeration | Guessing passwords or IDs | Rate limiting, generic messages, non-guessable IDs |
| Clickjacking | Your page embedded in a hidden frame | `frame-ancestors` / `X-Frame-Options` |
| Path traversal | `../` in a filename reads arbitrary files | Never build paths from user input; resolve and verify within a base directory |
| Open redirect | `?next=https://evil.com` | Allow-list redirect targets or use relative paths only |
| Insecure deserialization | Untrusted data executes code (`pickle`) | Use JSON; never unpickle untrusted input |
| Host header attacks | Forged `Host` used in password-reset links | `TrustedHostMiddleware` and fixed base URL config |

Reference lists to know by name: the **OWASP Top 10** (web application risks) and the **OWASP API Security Top 10** (API-specific risks such as broken object-level authorization).

---

## 5. CSRF in Detail

CSRF applies when authentication is carried **automatically** by the browser (cookies).

```text
1. User is logged in to bank.com (session cookie stored)
2. User visits evil.com, which contains: <form action="https://bank.com/transfer" method="POST">
3. Browser submits it and attaches the bank.com cookie
4. Server sees a valid session and performs the transfer
```

Defenses:

| Defense | How |
|---|---|
| `SameSite=Lax/Strict` cookies | Browser withholds the cookie on cross-site POSTs |
| CSRF token | Server issues a random per-session token; client sends it in a header or form field; server verifies it |
| Double-submit cookie | Token in both a cookie and a header; server checks they match |
| Custom header requirement | Require a header such as `X-Requested-With`; cross-site forms cannot set it without a preflight |
| `Origin` / `Referer` verification | Reject state-changing requests from unexpected origins |
| Bearer tokens in `Authorization` | Not sent automatically, so not CSRF-prone (but then protect against XSS token theft) |

Remember: CORS does not prevent CSRF, because a simple cross-site form post is not blocked by CORS.

---

## 6. Other Middleware-Level Protections

```python
from fastapi.middleware.trustedhost import TrustedHostMiddleware
from fastapi.middleware.httpsredirect import HTTPSRedirectMiddleware

app.add_middleware(TrustedHostMiddleware, allowed_hosts=["api.example.com"])     # blocks forged Host headers
app.add_middleware(HTTPSRedirectMiddleware)                                      # when TLS is terminated at the app
```

| Protection | Where |
|---|---|
| Body size and field limits | Proxy (`client_max_body_size`) plus framework |
| Request timeouts | Proxy and server (`proxy_read_timeout`, Uvicorn `--timeout-keep-alive`) |
| Rate limiting | Edge, gateway, and app (see `03-rate-limiting.md`) |
| Disabling docs in production | `FastAPI(docs_url=None, redoc_url=None)` if the API is not public |
| Error handling that hides internals | See `05-validation-errors/02-error-handling.md` |

---

## 7. Baseline Security Checklist

```text
Transport
[ ] HTTPS enforced, HSTS enabled
[ ] TLS terminated correctly; proxy headers trusted only from known proxies

Headers and cookies
[ ] nosniff, frame protection, referrer policy, CSP appropriate to the app
[ ] Cookies: HttpOnly, Secure, SameSite

Access control
[ ] Authentication on every non-public route
[ ] Object-level authorization (ownership checks)
[ ] Role checks server-side on admin routes
[ ] CORS limited to known origins

Input and output
[ ] Schemas validate every input; unknown fields rejected
[ ] Parameterized queries only
[ ] Response models exclude sensitive fields
[ ] Generic error messages with request IDs

Abuse and operations
[ ] Rate limits, strict on login and reset flows
[ ] Body size limits and timeouts
[ ] Secrets in a secret manager; rotated; never in Git or logs
[ ] Dependency scanning and regular updates
[ ] Debug mode and verbose docs off in production
[ ] Security events logged (failed logins, denied access)
```

---

## Summary

| Question | Short answer |
|---|---|
| What does HSTS do? | Makes browsers use HTTPS only for the domain for a set time |
| What does `X-Content-Type-Options: nosniff` do? | Stops browsers from guessing a different content type than declared |
| What is CSP? | A policy limiting where scripts and resources may load from; mitigates XSS |
| CSRF vs XSS? | CSRF abuses the browser's automatic credentials to send forged requests; XSS injects attacker script into your pages |
| Does CORS stop CSRF? | No; use `SameSite` cookies and CSRF tokens |
| Which cookie flags matter? | `HttpOnly`, `Secure`, `SameSite` |
| What is SSRF? | Tricking the server into requesting internal or attacker-chosen URLs; prevent with destination allow-lists |
