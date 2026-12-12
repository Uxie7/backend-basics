# 05 - Interview Q&A: Authentication

---

## 1. Concepts

| # | Question | Answer |
|---|---|---|
| 1 | Authentication vs authorization? | Authentication verifies who you are; authorization decides what you may do. Authentication comes first. |
| 2 | 401 vs 403? | `401`: not authenticated or invalid credentials. `403`: authenticated but not permitted. |
| 3 | What is MFA? | Requiring two or more different factor types: knowledge, possession, inherence. |
| 4 | RBAC vs ABAC? | RBAC grants permissions through roles. ABAC evaluates attributes of the user, resource, and context. |
| 5 | What is a scope? | A named permission granted to a token, such as `read:orders`. |
| 6 | What is IDOR/BOLA? | Accessing another user's object by changing an ID because ownership is not checked. Fix: authorize every object access. |
| 7 | Why return a generic "invalid credentials" message? | To avoid revealing which emails are registered (account enumeration). |

---

## 2. Sessions and JWT

| # | Question | Answer |
|---|---|---|
| 8 | How do sessions work? | The server stores session data and gives the client an opaque ID in a cookie; each request is matched to the stored session. |
| 9 | How does JWT authentication work? | After login the server issues a signed token with claims; the client sends it in the `Authorization` header and the server verifies the signature and expiry without storing state. |
| 10 | What are the three parts of a JWT? | Header, payload, signature, Base64URL-encoded and joined with dots. |
| 11 | Is a JWT encrypted? | No, only signed. The payload is readable by anyone, so keep sensitive data out. |
| 12 | HS256 vs RS256? | HS256 uses one shared secret for signing and verifying. RS256 signs with a private key and verifies with a public key, which suits many verifying services. |
| 13 | How do you log out with JWT? | Short access token lifetime, discard client tokens, delete or rotate refresh tokens server-side, optionally a denylist by `jti`. |
| 14 | Why use refresh tokens? | They allow short-lived access tokens while keeping users logged in, and give the server a point of revocation. |
| 15 | What is refresh token rotation? | Each refresh issues a new refresh token and invalidates the old one; reuse of an old token signals theft and revokes the family. |
| 16 | Sessions vs JWT: when to choose which? | Sessions for server-rendered apps on one domain and when immediate revocation matters. JWT for APIs, SPAs, mobile apps, and microservices. |
| 17 | Where should a browser store tokens? | Preferably the access token in memory and the refresh token in an `HttpOnly; Secure; SameSite` cookie. `localStorage` is exposed to XSS. |
| 18 | What JWT mistakes are common? | Unpinned algorithms or `alg: none`, weak secrets, no expiry, sensitive payload data, skipping `aud`/`iss` validation. |
| 19 | What is CSRF and when does it apply? | A malicious site triggers requests that carry the browser's cookies. It affects cookie-based authentication; mitigate with `SameSite`, CSRF tokens. Bearer headers are not sent automatically, so they are not CSRF-prone. |
| 20 | What is XSS and how does it relate to tokens? | Injected script runs in your page and can read anything JavaScript can access, such as `localStorage` tokens. `HttpOnly` cookies are not readable by scripts. |

---

## 3. OAuth 2.0 and OIDC

| # | Question | Answer |
|---|---|---|
| 21 | What is OAuth 2.0? | A framework for delegated, scoped access to resources without sharing the user's password. |
| 22 | OAuth vs OIDC? | OAuth is for authorization; OIDC adds authentication through an ID token and the `openid` scope. |
| 23 | Name the OAuth roles. | Resource owner, client, authorization server, resource server. |
| 24 | Describe the authorization code flow. | Client redirects the user to the authorization server, the user logs in and consents, the server redirects back with a code, the client exchanges the code for tokens over a back channel. |
| 25 | What is PKCE and why use it? | A per-request secret (`code_verifier` and its hash `code_challenge`) that binds the code to the client that started the flow, preventing code interception. Required for public clients. |
| 26 | What is the `state` parameter? | A random value stored before redirecting and checked on callback to prevent CSRF. |
| 27 | Which grant for machine-to-machine calls? | Client Credentials. |
| 28 | Why is the implicit flow discouraged? | Tokens exposed in URLs and browser history; replaced by authorization code with PKCE. |
| 29 | Access token vs ID token? | The access token authorizes API calls; the ID token tells the client who the user is and is not for calling APIs. |
| 30 | How does an API validate an access token? | Verify the signature (JWKS), `exp`, `iss`, `aud`, and scopes, or call the introspection endpoint for opaque tokens. |

---

## 4. Passwords

| # | Question | Answer |
|---|---|---|
| 31 | How should you store passwords? | As salted hashes from a slow, purpose-built algorithm: Argon2id, bcrypt, or scrypt. |
| 32 | Why not SHA-256 or MD5? | They are fast, so attackers can brute-force billions of guesses per second. |
| 33 | What is a salt? | A random per-password value mixed into the hash to make identical passwords differ and defeat rainbow tables. |
| 34 | Salt vs pepper? | The salt is stored with the hash; the pepper is a secret kept outside the database. |
| 35 | Hashing vs encryption? | Hashing is one-way; encryption is reversible with a key. Passwords should be hashed. |
| 36 | What is the work factor? | A tunable cost (iterations, memory) making each hash deliberately slow; increase it over time. |
| 37 | How do you handle a forgotten password? | Single-use, expiring, random reset token stored hashed; generic response; invalidate sessions after reset. |
| 38 | How do you protect against credential stuffing? | Rate limiting, MFA, breached-password checks, and anomaly detection. |

---

## 5. Scenario Questions

| # | Scenario | Good answer |
|---|---|---|
| 39 | A user's JWT is stolen. What now? | Short expiry limits the window; revoke refresh tokens, optionally denylist the `jti`, rotate the signing key if a secret leaked, and force re-authentication. |
| 40 | Design login for a React SPA with a FastAPI backend. | Login endpoint verifies the password hash and returns a short-lived access token in the response body plus a refresh token in an `HttpOnly; Secure; SameSite` cookie; refresh endpoint rotates tokens; CORS allows the SPA origin with credentials. |
| 41 | Admins and regular users share an API. How do you restrict admin endpoints? | Role claim or database lookup in a dependency or middleware (`require_role("admin")`) returning `403`, plus object-level ownership checks for user data. |
| 42 | You need "Sign in with Google". Outline the approach. | OIDC authorization code flow with PKCE using a maintained library; validate the ID token; map the Google `sub` to a local user; create your own session or tokens. |
| 43 | Microservices must trust the same login. | An identity provider issues asymmetric-signed JWTs; services verify signatures with the public JWKS and check `iss`, `aud`, and scopes. |
| 44 | How do you secure service-to-service calls? | OAuth client credentials with scoped short-lived tokens, or mutual TLS, with secrets in a secret manager. |

---

## 6. Live-Coding Prompts

| Prompt | Target time |
|---|---|
| Register and login endpoints with password hashing | 15 minutes |
| JWT creation and a `get_current_user` dependency | 10 minutes |
| `require_role("admin")` authorization dependency | 5 minutes |
| Refresh token endpoint with rotation | 15 minutes |
| Protected route with an ownership check | 5 minutes |
| Explain JWT structure and verification aloud | 3 minutes |

Minimal protected-route skeleton to practice:

```python
@app.post("/auth/login")
def login(data: LoginIn):
    user = repo.find_by_email(data.email)
    if not user or not verify_password(data.password, user.password_hash):
        raise HTTPException(401, "Invalid credentials")
    return {"access_token": create_access_token(user.id), "token_type": "bearer"}

@app.get("/me")
def me(user=Depends(get_current_user)):
    return {"id": user.id, "email": user.email}
```
