# 03 - Environment Variables in Deployment

Environment variables are how one built artifact (a Docker image) behaves differently in development, staging, and production. General practices for configuration and secrets, `.env` files, typed settings, and leak response are covered in `06-middleware-security/04-env-secrets.md`; this file focuses on **how configuration reaches a running application through the deployment tooling**.

---

## 1. Build Time vs Run Time

| | Build time | Run time |
|---|---|---|
| When | While the image is built (`docker build`) | When the container starts |
| Mechanisms | `ARG`, files copied into the image | `-e`, `--env-file`, Compose `environment`, orchestrator config |
| Visible in the image? | Yes: build args and copied files remain in layers and history | No (not part of the image) |
| Right for | Non-sensitive build options (`APP_VERSION`, base image tag) | All configuration and **all secrets** |

Rule: **build once, configure at runtime.** An image that contains production values cannot safely be promoted between environments or shared.

Frontend note: variables baked into a browser bundle at build time (`VITE_*`, `NEXT_PUBLIC_*`, `REACT_APP_*`) are public to every visitor. Never put secrets in them, and remember that changing them requires a rebuild.

---

## 2. Passing Variables to Containers

```bash
docker run -e LOG_LEVEL=INFO -e DATABASE_URL="postgresql://..." myapi:1.0
docker run --env-file .env.production myapi:1.0
docker run -e JWT_SECRET myapi:1.0           # takes the value from the host environment without writing it on the command line
```

Command-line values appear in shell history and `ps` output; prefer `--env-file` or orchestrator secrets for sensitive values.

### Docker Compose

```yaml
services:
  api:
    image: myapi:${IMAGE_TAG:-dev}           # ${VAR:-default}: use IMAGE_TAG or fall back to "dev"
    env_file:
      - .env                                  # many variables from a file
    environment:
      LOG_LEVEL: INFO                         # explicit values override env_file
      DATABASE_URL: postgresql+psycopg://app:${DB_PASSWORD}@db:5432/app     # interpolated from the shell or .env
      JWT_SECRET:                             # no value: pass through from the host environment
```

| Precedence (highest first) | For variables inside the container |
|---|---|
| 1 | `docker compose run -e VAR=...` |
| 2 | `environment:` in the Compose file |
| 3 | `env_file:` |
| 4 | `ENV` in the Dockerfile |

For **interpolation** (`${VAR}` inside the Compose file itself), the shell environment overrides values in the project's `.env` file.

Check the result:

```bash
docker compose config                         # shows the final file with variables substituted
docker compose exec api printenv              # shows the actual environment of the running container (never paste this into public places)
```

---

## 3. Per-Environment Configuration

| Setting | Development | Staging | Production |
|---|---|---|---|
| `APP_ENV` | `development` | `staging` | `production` |
| `DEBUG` | `true` | `false` | `false` |
| `LOG_LEVEL` | `DEBUG` | `INFO` | `INFO` or `WARNING` |
| Database | Local container | Separate staging database | Managed database with backups |
| CORS origins | `http://localhost:3000` | Staging frontend URL | Exact production URLs |
| Secrets | Throwaway values | Distinct staging secrets | Secret manager, rotated |
| Third-party keys | Sandbox / test mode | Sandbox / test mode | Live keys |

Practical file layout:

```text
.env.example          committed: names only, no values
.env                  local, ignored by Git
docker-compose.yml    base configuration
docker-compose.override.yml    local development additions
```

Staging and production values live in the platform (not in the repository). Keep staging as close to production as possible so that it is a meaningful rehearsal.

---

## 4. Where Platforms Keep Configuration

| Platform | Mechanism |
|---|---|
| Render, Railway, Heroku | Environment variables and secrets in the dashboard or CLI (`heroku config:set KEY=value`) |
| Fly.io | `fly secrets set JWT_SECRET=...` (encrypted, injected at runtime) |
| AWS ECS/Fargate | Task definition `environment` for plain values and `secrets` referencing Secrets Manager or SSM Parameter Store |
| AWS Lambda | Function environment variables (encrypted at rest; use Secrets Manager for sensitive values) |
| Google Cloud Run | Environment variables and Secret Manager references |
| Kubernetes | ConfigMaps (non-sensitive) and Secrets (sensitive) |
| GitHub Actions | Repository, environment, and organization secrets and variables |
| Vercel / Netlify | Project environment variables per environment (preview, production) |

### Kubernetes ConfigMap and Secret

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: api-config
data:
  LOG_LEVEL: "INFO"
  CORS_ORIGINS: "https://app.example.com"
---
apiVersion: v1
kind: Secret
metadata:
  name: api-secrets
type: Opaque
stringData:
  DATABASE_URL: "postgresql://app:CHANGE_ME@db/app"
  JWT_SECRET: "CHANGE_ME"
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: api
spec:
  replicas: 3
  selector:
    matchLabels: { app: api }
  template:
    metadata:
      labels: { app: api }
    spec:
      containers:
        - name: api
          image: ghcr.io/me/myapi:3f9c1ab
          envFrom:
            - configMapRef: { name: api-config }
            - secretRef:    { name: api-secrets }
```

Kubernetes Secrets are only base64-encoded by default, not encrypted: enable encryption at rest, restrict access with RBAC, and avoid committing Secret manifests (use Sealed Secrets, External Secrets, or a cloud secret manager).

### GitHub Actions

```yaml
jobs:
  deploy:
    runs-on: ubuntu-latest
    environment: production                   # environment-scoped secrets and optional approval gates
    env:
      APP_ENV: production                     # non-sensitive variable
    steps:
      - run: ./deploy.sh
        env:
          DEPLOY_TOKEN: ${{ secrets.DEPLOY_TOKEN }}     # secret exposed only to this step
```

Secrets are masked in logs, but a script that transforms and prints them (for example base64) can defeat masking. Never `echo` secrets; do not give pull requests from forks access to secrets.

---

## 5. Startup Validation

Fail fast: refuse to start if required configuration is missing or invalid, instead of failing on the first request.

```python
from pydantic_settings import BaseSettings, SettingsConfigDict
from pydantic import SecretStr, Field

class Settings(BaseSettings):
    model_config = SettingsConfigDict(env_file=".env", extra="ignore")

    app_env: str = "development"
    database_url: SecretStr
    jwt_secret: SecretStr = Field(min_length=32)
    cors_origins: list[str] = []                    # env value as JSON: CORS_ORIGINS='["https://app.example.com"]'

settings = Settings()                               # raises a clear validation error at import/startup if something is wrong
```

```javascript
const { z } = require("zod");
const env = z.object({
  NODE_ENV: z.enum(["development", "test", "production"]),
  DATABASE_URL: z.string().url(),
  JWT_SECRET: z.string().min(32),
}).parse(process.env);                              // throws at startup if invalid
```

Pair it with a **readiness** endpoint that confirms dependencies (database, cache) are reachable before the instance receives traffic.

---

## 6. Common Problems

| Symptom | Likely cause | Fix |
|---|---|---|
| Variable is empty or missing in the container | Not passed (`env_file` path wrong, name misspelled) | `docker compose config`, `docker compose exec api printenv` |
| Value contains `$` and is mangled | Compose interpolation treats `$` specially | Escape as `$$` or quote appropriately |
| Quotes appear inside the value | `.env` parsers differ: Compose keeps or strips quotes depending on form | Use `KEY=value` without quotes unless needed; test with `docker compose config` |
| Password with special characters breaks the connection URL | Characters like `@`, `:`, `/`, `#` need URL encoding in a DSN | Percent-encode them or use separate host, user, password settings |
| Windows line endings (`CRLF`) in `.env` or scripts | Carriage return becomes part of the value | Convert files to LF |
| Change to `.env` has no effect | Container not recreated | `docker compose up -d --force-recreate` |
| Works locally, fails in production | Production variable not set or different type (`"false"` string treated as truthy) | Typed settings parsing; validate at startup |
| Secret visible in `docker inspect` or process list | Passed via command line or plain environment | Use secret managers or orchestrator secrets; restrict access to the Docker socket |
| Frontend shows an undefined value | Variable not prefixed or not available at build time | Use the framework's public prefix and rebuild |
| Secret committed accidentally | Missing `.gitignore` and scanning | Rotate immediately (see `06-middleware-security/04-env-secrets.md`) |

---

## Summary

| Question | Short answer |
|---|---|
| Build-time vs run-time configuration? | Build-time values are baked into the image; run-time values are injected when the container starts, which is where config and secrets belong |
| How do you pass env vars to a container? | `-e`, `--env-file`, Compose `environment` and `env_file`, or orchestrator ConfigMaps and Secrets |
| Which wins in Compose, `environment` or `env_file`? | `environment` |
| How do you inspect the final Compose configuration? | `docker compose config` |
| Why validate configuration at startup? | To fail fast on missing or malformed values |
| Are `VITE_*` or `NEXT_PUBLIC_*` variables secret? | No; they are embedded in the public bundle |
| Where do production secrets live? | A secret manager or the platform's encrypted secret store, never the repository or image |
