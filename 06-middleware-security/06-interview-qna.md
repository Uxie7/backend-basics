# 06 - Interview Q&A: Middleware, CORS, Rate Limiting, Secrets, Security

---

## 1. Middleware

| # | Question | Answer |
|---|---|---|
| 1 | What is middleware? | Code in the request and response pipeline that handles cross-cutting concerns (logging, auth, CORS, compression) for many routes without repeating it in each handler. |
| 2 | How does the middleware pipeline work? | Layers wrap each other: the request passes inward through each layer to the handler and the response travels back outward in reverse; any layer can short-circuit by returning a response. |
| 3 | Why does middleware order matter? | Layers depend on each other. CORS must run before authentication so preflights are not rejected, body parsers before handlers, and the error handler last. |
| 4 | What happens if Express middleware does not call `next()` or respond? | The request hangs until timeout. |
| 5 | What is an Express error-handling middleware? | A function with four arguments `(err, req, res, next)` registered after the routes. |
| 6 | Middleware vs dependency in FastAPI? | Middleware is global and operates on raw requests and responses; dependencies run per route or router, can take typed parameters, and are better for auth and DB sessions. |
| 7 | In `add_middleware`, which runs first? | The last one added is outermost and sees the request first. |
| 8 | How do Flask's `before_request` and `after_request` work? | `before_request` runs before each request (returning a response short-circuits); `after_request` receives and must return the response; `teardown_request` runs even after errors. |
| 9 | Pure ASGI middleware vs `@app.middleware("http")`? | The decorator is simpler but built on `BaseHTTPMiddleware`, which can interfere with background tasks, `contextvars`, and streaming; pure ASGI gives full control and better performance. |
| 10 | What belongs in middleware and what does not? | Cross-cutting, route-independent concerns belong; business logic does not. |
| 11 | Give five examples of middleware. | Request ID, access logging, CORS, compression, rate limiting, security headers, authentication, error handling. |

---

## 2. CORS

| # | Question | Answer |
|---|---|---|
| 12 | What is CORS? | A browser mechanism where the server uses response headers to say which other origins may read its responses. |
| 13 | What is an origin? | Scheme plus host plus port. |
| 14 | What is the same-origin policy? | Browsers block scripts from one origin from reading responses from another by default; CORS relaxes this selectively. |
| 15 | What is a preflight request? | An automatic `OPTIONS` request the browser sends before a non-simple cross-origin request to ask whether the method and headers are allowed. |
| 16 | Which requests trigger a preflight? | Methods other than GET, HEAD, POST; custom headers such as `Authorization`; `Content-Type` other than form, multipart, or text/plain (so `application/json`). |
| 17 | Why does my API work in Postman but not in the browser? | CORS is enforced only by browsers; Postman and curl ignore it. |
| 18 | Can you use `Access-Control-Allow-Origin: *` with cookies? | No. With credentials the origin must be explicit and `Access-Control-Allow-Credentials: true` is required. |
| 19 | How do you send cookies cross-origin? | Frontend `credentials: "include"`, server `Allow-Credentials: true` plus explicit origin, and cookies set with `SameSite=None; Secure`. |
| 20 | What does `Access-Control-Max-Age` do? | Lets the browser cache the preflight result so it does not repeat `OPTIONS` for every call. |
| 21 | What does `Access-Control-Expose-Headers` do? | Lets JavaScript read response headers beyond the safelisted ones, such as `X-Request-ID`. |
| 22 | Why might errors (401, 500) appear as CORS errors? | The error response was generated outside the CORS layer so it lacks CORS headers; make CORS the outermost middleware and use global exception handlers. |
| 23 | Does CORS protect the API? | No. It protects users' browsers; non-browser clients bypass it, so authenticate and authorize every request. |
| 24 | Is CORS the same as CSRF protection? | No. Simple cross-site form posts are not blocked by CORS; use `SameSite` cookies and CSRF tokens. |
| 25 | How do you avoid CORS during development? | Use a dev-server proxy so API calls are same-origin, or serve frontend and API behind one domain. |
| 26 | What is dangerous about reflecting the `Origin` header? | It effectively allows every origin; with credentials it lets any site read authenticated responses. |
| 27 | Why `Vary: Origin`? | When the allowed origin varies per request, caches must not serve one origin's CORS headers to another. |

---

## 3. Rate Limiting

| # | Question | Answer |
|---|---|---|
| 28 | What is rate limiting and why use it? | Capping requests per client per window to protect availability, stop brute force, ensure fair use, and control cost. |
| 29 | Which status code and headers? | `429 Too Many Requests` with `Retry-After` and `X-RateLimit-Limit/Remaining/Reset`. |
| 30 | Fixed window vs sliding window vs token bucket? | Fixed window is simple but allows boundary bursts; sliding window is more accurate; token bucket permits bursts up to a capacity with a steady refill. |
| 31 | How do you rate limit across multiple servers? | Keep counters in shared storage such as Redis using atomic operations (`INCR`, Lua scripts). |
| 32 | What should you key limits on? | IP before authentication, user ID or API key after; combine IP and account for login. |
| 33 | Why can IP-based limiting be unreliable? | Shared NAT addresses punish many users, attackers rotate IPs, and behind proxies you see the proxy IP unless trusted forwarding headers are configured. |
| 34 | Why not trust `X-Forwarded-For` blindly? | Clients can spoof it to dodge limits; trust it only from configured proxies. |
| 35 | Rate limiting vs throttling? | Limiting rejects excess requests; throttling slows or queues them. |
| 36 | Where should rate limiting be enforced? | Layered: edge/CDN/WAF for floods, gateway or reverse proxy for general limits, application for per-user and per-plan logic. |
| 37 | What if the rate limiter store is down? | Decide fail-open or fail-closed per endpoint and alert; login endpoints may warrant fail-closed or a local fallback. |
| 38 | How should clients react to 429? | Respect `Retry-After`, use exponential backoff with jitter. |
| 39 | Does rate limiting stop DDoS? | Not alone; large distributed attacks need CDN, WAF, and upstream protection. |

---

## 4. Environment Variables and Secrets

| # | Question | Answer |
|---|---|---|
| 40 | Why use environment variables for configuration? | One build runs in every environment, secrets stay out of code and Git, and values can change without redeploying code. |
| 41 | Should `.env` be committed? | No; add it to `.gitignore` and commit a `.env.example` listing required variables without values. |
| 42 | Where do production secrets live? | In a secret manager (AWS Secrets Manager, Vault, GCP Secret Manager) or the platform's encrypted secret store, accessed with the app's identity. |
| 43 | A key was committed to GitHub. What do you do? | Rotate it immediately, audit usage, remove it from history, notify if needed, and add secret scanning; rotation is the real fix because the value may already be copied. |
| 44 | Why validate config at startup? | Fail fast on missing or malformed values rather than failing mid-request. |
| 45 | Are frontend environment variables secret? | No; anything bundled for the browser (`VITE_*`, `NEXT_PUBLIC_*`) is public. |
| 46 | How do you keep secrets out of Docker images? | Never `COPY .env` or use `ENV`/build args for secrets; inject at runtime and use `.dockerignore`. |
| 47 | What are good secret-handling practices? | Least privilege, per-environment secrets, rotation, no secrets in logs or URLs, `SecretStr`-style wrappers. |
| 48 | Why avoid default values for secrets in code? | A forgotten override silently runs production with a weak known secret; require them and fail if missing. |

---

## 5. Security Headers and Attacks

| # | Question | Answer |
|---|---|---|
| 49 | What does HSTS do? | Instructs browsers to use HTTPS only for the domain for a period, preventing downgrade attacks. |
| 50 | What does `nosniff` do? | Prevents browsers from MIME-sniffing a response into a different type. |
| 51 | What is CSP? | A header restricting sources of scripts and other resources; a strong mitigation against XSS. |
| 52 | What are the cookie security flags? | `HttpOnly` (no JavaScript access), `Secure` (HTTPS only), `SameSite` (limits cross-site sending). |
| 53 | Explain CSRF and its defenses. | A malicious site makes the victim's browser send authenticated requests using automatic cookies; defend with `SameSite` cookies, CSRF tokens, and origin checks. |
| 54 | Explain XSS and its defenses. | Injected script runs in a victim's browser; defend with output escaping, CSP, `HttpOnly` cookies, and sanitizing rich text. |
| 55 | What is SSRF? | Tricking the server into making requests to internal or attacker-chosen URLs; defend with destination allow-lists and blocking private ranges. |
| 56 | What is IDOR/BOLA? | Accessing another user's object by changing an identifier because ownership is not checked; fix with per-object authorization. |
| 57 | How do you prevent SQL injection? | Parameterized queries or an ORM, never string concatenation; least-privilege database accounts. |
| 58 | Name the OWASP lists you know. | OWASP Top 10 for web apps and the OWASP API Security Top 10. |

---

## 6. Scenario Questions

| # | Scenario | Good answer |
|---|---|---|
| 59 | The React app gets a CORS error calling `POST /users` with JSON and a bearer token. | The JSON content type and `Authorization` header cause a preflight. Handle `OPTIONS` without requiring auth, allow the origin, method, and headers, and keep CORS as the outermost middleware. |
| 60 | Login works in Postman but cookies are never set in the browser app. | Need `credentials: "include"`, explicit origin with `Allow-Credentials: true`, and `SameSite=None; Secure` cookies (or host frontend and API on the same site). |
| 61 | Attackers try thousands of passwords against your login endpoint. | Strict rate limits per IP and per account, MFA, generic error messages, breached-password checks, monitoring and alerts. |
| 62 | Rate limits do not work after scaling to four instances. | Counters are in per-process memory; move them to Redis or enforce at the gateway. |
| 63 | You find the production database password in the Git history. | Rotate, audit access logs, purge history, enable secret scanning and pre-commit hooks, move secrets to a secret manager. |
| 64 | Security scan reports missing headers. | Add HSTS, `nosniff`, frame protection, referrer policy, CSP via Helmet or middleware, and verify with a header checker; exclude docs routes from a strict CSP. |
| 65 | Design the middleware stack for a public API. | Security headers, CORS, request ID, access logging, compression, body size limit, rate limiting, authentication (as middleware or dependency), routes, then global error handlers. |

---

## 7. Live-Coding Prompts

| Prompt | Target time |
|---|---|
| Write a timing and request-ID middleware in FastAPI | 10 minutes |
| Configure CORS correctly for a React frontend with cookies | 5 minutes |
| Implement an in-memory token bucket limiter and use it as a dependency | 15 minutes |
| Implement a Redis fixed-window limiter | 10 minutes |
| Create a typed `Settings` class loading from `.env` | 10 minutes |
| Add security headers middleware | 5 minutes |

Express stack to practice from memory:

```javascript
app.use(helmet());
app.use(cors({ origin: allowedOrigins, credentials: true }));
app.use(express.json({ limit: "100kb" }));
app.use("/api", rateLimit({ windowMs: 60_000, limit: 100 }));
app.use("/api", routes);
app.use(notFound);
app.use(errorHandler);
```
