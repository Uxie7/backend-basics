# 04 - Environment Variables and Secrets

**Configuration** changes between environments (database URL, log level, allowed origins). **Secrets** are configuration values that grant access (passwords, API keys, signing keys, tokens). Neither belongs hard-coded in source code, and secrets must never be committed to version control.

| Item | Secret? | Example |
|---|---|---|
| Log level, feature flags, port | No | `LOG_LEVEL=INFO` |
| Allowed CORS origins | No | `https://app.example.com` |
| Database URL with password | Yes | `postgresql://app:pa55@db/prod` |
| JWT signing key, API keys, OAuth client secret | Yes | `JWT_SECRET=...` |
| Third-party tokens (Stripe, SendGrid) | Yes | `STRIPE_KEY=sk_live_...` |

---

## 1. The Twelve-Factor Rule

Store config in the **environment**, strictly separated from code. The same build artifact runs in development, staging, and production; only the environment differs.

```python
# Bad: hard-coded
DATABASE_URL = "postgresql://admin:SuperSecret@prod-db/app"

# Good: read from the environment
import os
DATABASE_URL = os.environ["DATABASE_URL"]            # KeyError if missing: fail fast
```

Why: committed secrets live forever in Git history, leak through forks and screenshots, and cannot be rotated without a deploy.

---

## 2. `.env` Files for Local Development

```bash
# .env  (local only; never committed)
DATABASE_URL=postgresql://app:localpass@localhost:5432/app_dev
JWT_SECRET=dev-only-change-me
REDIS_URL=redis://localhost:6379
CORS_ORIGINS=http://localhost:3000
DEBUG=true
```

```gitignore
# .gitignore
.env
.env.*
!.env.example
```

Commit a template with no real values:

```bash
# .env.example  (committed; documents the required variables)
DATABASE_URL=
JWT_SECRET=
REDIS_URL=
CORS_ORIGINS=
DEBUG=false
```

| Rule | Reason |
|---|---|
| `.env` in `.gitignore` before the first commit | Prevents accidental leaks |
| `.env.example` committed | Onboarding and documentation |
| Use different secrets per environment | A dev leak must not compromise production |
| `.env` files are for local use | In production use the platform's secret mechanism |

---

## 3. Typed Settings in Python (pydantic-settings)

```python
from functools import lru_cache

from pydantic import SecretStr
from pydantic_settings import BaseSettings, SettingsConfigDict


class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", env_file_encoding="utf-8", extra="ignore")

    database_url: SecretStr
    jwt_secret: SecretStr
    jwt_expire_minutes: int = 15
    redis_url: str = "redis://localhost:6379"
    cors_origins: list[str] = ["http://localhost:3000"]       # env value as JSON: ["https://a.com","https://b.com"]
    debug: bool = False


@lru_cache
def get_settings() -> Settings:
    return Settings()                                         # raises a clear error at startup if values are missing


settings = get_settings()
engine = create_engine(settings.database_url.get_secret_value())
```

| Benefit | Detail |
|---|---|
| Validation at startup | Missing or malformed config fails fast, not in the middle of a request |
| Types | `int`, `bool`, `list` parsed from strings |
| `SecretStr` | Value is hidden in logs and `repr` output (`**********`) |
| Single source | One `settings` object instead of scattered `os.getenv` calls |

FastAPI usage and test overrides:

```python
@app.get("/info")
def info(s: Settings = Depends(get_settings)):
    return {"debug": s.debug}

app.dependency_overrides[get_settings] = lambda: Settings(database_url="sqlite://", jwt_secret="test")
```

## 4. Node.js

```javascript
// Node 20+ can load a file natively: node --env-file=.env server.js
// or use dotenv:
require("dotenv").config();

const { z } = require("zod");

const Env = z.object({
  NODE_ENV: z.enum(["development", "test", "production"]).default("development"),
  PORT: z.coerce.number().default(3000),
  DATABASE_URL: z.string().url(),
  JWT_SECRET: z.string().min(32),
  CORS_ORIGINS: z.string().transform((s) => s.split(",")),
});

const env = Env.parse(process.env);          // throws with details if invalid
module.exports = env;
```

---

## 5. Where Secrets Live in Production

| Option | Description | Examples |
|---|---|---|
| Platform environment variables | Set in the hosting dashboard or deployment config | Render, Railway, Vercel, Heroku |
| Secret managers | Encrypted storage with access control, audit logs, rotation | AWS Secrets Manager / SSM Parameter Store, Google Secret Manager, Azure Key Vault, HashiCorp Vault, Doppler |
| Kubernetes Secrets | Mounted as env vars or files (enable encryption at rest; consider external secret operators) | `kubectl create secret`, External Secrets |
| CI/CD secrets | Encrypted variables available to pipelines | GitHub Actions secrets, GitLab CI variables |

Reading from a secret manager at startup (AWS example):

```python
import json, boto3

def load_secret(name: str) -> dict:
    client = boto3.client("secretsmanager")
    return json.loads(client.get_secret_value(SecretId=name)["SecretString"])

creds = load_secret("prod/app/database")
```

The application authenticates to the secret manager through its **identity** (IAM role, workload identity), not through another secret in a file.

### Docker

```dockerfile
# Bad: bakes secrets into the image layers
COPY .env /app/.env
ENV JWT_SECRET=hunter2

# Good: inject at runtime
# docker run --env-file .env.production myapp   (file kept outside the image and out of Git)
```

| Rule | Reason |
|---|---|
| Never `COPY .env` or `ENV SECRET=...` in a Dockerfile | Image layers expose them to anyone who can pull the image |
| Do not pass secrets as build args | Visible in image history |
| Add `.env` to `.dockerignore` | Keeps it out of the build context |
| Prefer runtime injection or orchestrator secrets | Rotation without rebuilding |

---

## 6. Secure Handling Practices

| Practice | Detail |
|---|---|
| Least privilege | Each service and key gets only the permissions it needs (database user with limited grants, scoped API keys) |
| Separate by environment | Distinct credentials for dev, staging, production |
| Rotation | Change secrets regularly and immediately after exposure; design the app to reload or restart cleanly |
| Fail fast | Refuse to start if required secrets are missing or weak |
| Strong values | Generate randomly: `python -c "import secrets; print(secrets.token_urlsafe(48))"` or `openssl rand -base64 48` |
| Never log secrets | Redact `Authorization`, passwords, tokens; use `SecretStr` |
| Never expose to the browser | Frontend env variables (for example `VITE_*`, `NEXT_PUBLIC_*`) are public in the bundle; keep real secrets on the server |
| No secrets in URLs | URLs are logged by proxies, browsers, and servers; use headers |
| Limit who can read production secrets | Audit access in the secret manager |
| Do not echo secrets in error messages or debug pages | Disable debug mode in production |

---

## 7. Preventing Leaks

| Tool | Purpose |
|---|---|
| `gitleaks`, `trufflehog`, `detect-secrets` | Scan code and history for secrets |
| Pre-commit hooks | Block commits containing secrets |
| GitHub secret scanning and push protection | Detect known token formats and block pushes |
| Dependency and CI hygiene | Never print env in CI logs; mask secrets |

```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/gitleaks/gitleaks
    rev: v8.18.4
    hooks:
      - id: gitleaks
```

---

## 8. If a Secret Leaks

```text
1. Revoke or rotate the secret immediately (assume it is compromised)
2. Deploy the new secret to all consumers
3. Audit usage logs for the exposure window (unauthorized access, data access)
4. Remove it from the repository and history (git filter-repo or BFG); rotation is still required
5. Notify affected parties if data was exposed
6. Add scanning and push protection so it cannot recur
```

Deleting the commit is not enough: the value may already be copied by clones, forks, or scrapers. **Rotation is the fix.**

---

## 9. Configuration by Environment

| Setting | Development | Production |
|---|---|---|
| `DEBUG` | true | false |
| Log level | DEBUG | INFO or WARNING |
| CORS origins | `http://localhost:3000` | Exact production origins |
| Database | Local or SQLite | Managed database with TLS |
| Secrets | Throwaway values | Secret manager, rotated |
| HTTPS | Optional | Required, with HSTS |

Select the environment with a variable such as `APP_ENV` and keep the logic in the settings layer, not scattered through the code.

---

## 10. Common Mistakes

| Mistake | Fix |
|---|---|
| Committing `.env` or a key file | `.gitignore` first; rotate if leaked |
| Default secrets in code (`os.getenv("JWT_SECRET", "secret")`) | No defaults for secrets; fail if missing |
| Same secret across environments | Separate per environment |
| Secrets in frontend code or `NEXT_PUBLIC_*` variables | Keep secrets server-side |
| Printing `os.environ` or settings in logs | Redact; use `SecretStr` |
| Long-lived, over-privileged keys | Scope tightly and rotate |
| Secrets in Docker image layers or build args | Runtime injection |
| Treating base64 as encryption (Kubernetes Secrets) | Enable encryption at rest; restrict access |

---

## Summary

| Question | Short answer |
|---|---|
| Why environment variables? | Keep config and secrets out of code so one build runs everywhere and secrets can be rotated without code changes |
| Should `.env` be committed? | No; commit `.env.example` instead |
| Where do production secrets live? | A secret manager or the platform's encrypted secret store, accessed via the app's identity |
| What if a key is committed? | Rotate immediately; cleaning history alone is not enough |
| How to validate configuration? | Typed settings (pydantic-settings, zod) at startup that fail fast |
| Are frontend env vars secret? | No; anything shipped to the browser is public |
