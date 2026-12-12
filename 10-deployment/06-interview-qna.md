# 06 - Interview Q&A: Deployment, Docker, CI/CD

---

## 1. Docker

| # | Question | Answer |
|---|---|---|
| 1 | What is Docker and why use it? | A platform for packaging an app with its dependencies into an image that runs identically across environments, removing "works on my machine" problems. |
| 2 | Image vs container? | An image is an immutable template; a container is a running instance of an image. |
| 3 | Container vs virtual machine? | Containers share the host kernel and isolate processes (light, fast); VMs run a full OS on virtualized hardware (heavier, stronger isolation). |
| 4 | What is a Dockerfile? | A set of instructions (`FROM`, `COPY`, `RUN`, `CMD`, and so on) that builds an image layer by layer. |
| 5 | Why copy `requirements.txt` or `package.json` before the source code? | To cache the dependency-install layer so code changes do not trigger a full reinstall. |
| 6 | `CMD` vs `ENTRYPOINT`? | `CMD` is the default, overridable command; `ENTRYPOINT` is the fixed executable, with `CMD` as default arguments. |
| 7 | `COPY` vs `ADD`? | `COPY` copies files; `ADD` also fetches URLs and extracts archives. Prefer `COPY`. |
| 8 | `ARG` vs `ENV`? | `ARG` exists only at build time; `ENV` persists into the running container. Neither should hold secrets. |
| 9 | What is a multi-stage build? | A Dockerfile with several `FROM` stages where only needed artifacts are copied into the final stage, producing smaller and safer images. |
| 10 | What is `.dockerignore`? | A file listing paths excluded from the build context (`.git`, `.env`, `node_modules`), speeding builds and avoiding leaks. |
| 11 | How do you persist data? | Volumes (named volumes for databases, bind mounts for development); the container filesystem is ephemeral. |
| 12 | Why does `localhost` not reach another container? | Inside a container `localhost` is the container itself; use the service name on a shared network. |
| 13 | Why bind the app to `0.0.0.0`? | `127.0.0.1` inside a container is not reachable from outside it. |
| 14 | `EXPOSE` vs `-p`? | `EXPOSE` only documents a port; `-p host:container` actually publishes it. |
| 15 | Why use exec-form `CMD`? | The app becomes PID 1 and receives `SIGTERM` for graceful shutdown; shell form wraps it in `/bin/sh`. |
| 16 | How do you reduce image size? | Slim base images, multi-stage builds, no build tools in the final image, cleaning caches, `.dockerignore`. |
| 17 | How do you secure containers? | Non-root user, minimal base images, no secrets in layers, image scanning, pinned versions, read-only filesystems, minimal ports and privileges. |
| 18 | Why not use `latest` in production? | It is a moving tag; you cannot tell or reproduce which version is running. Use version or commit SHA tags. |
| 19 | What is a `HEALTHCHECK`? | A command Docker runs periodically to mark a container healthy or unhealthy. |
| 20 | Why does my container exit immediately? | The main process finished or crashed; check `docker logs` and make sure `CMD` runs a foreground process. |

---

## 2. Docker Compose, Proxy, and HTTPS

| # | Question | Answer |
|---|---|---|
| 21 | What is Docker Compose? | A tool to define and run multi-container applications (API, database, cache) in one YAML file. |
| 22 | How do services find each other in Compose? | By service name through the default network's DNS. |
| 23 | Why use `depends_on` with `condition: service_healthy`? | Plain `depends_on` only orders start; the condition waits until the dependency is actually ready. |
| 24 | `docker compose down` vs `down -v`? | `down` removes containers and networks; `-v` also deletes named volumes (data loss). |
| 25 | What is a reverse proxy and why use one? | A server in front of the app handling TLS termination, routing, load balancing, compression, request limits, and hiding the app server. |
| 26 | Which headers should the proxy forward? | `Host`, `X-Forwarded-For`, `X-Forwarded-Proto`, `X-Real-IP`, and the app must trust them only from the proxy. |
| 27 | How do you get HTTPS? | Let's Encrypt with Certbot, Caddy's automatic HTTPS, or managed certificates from the cloud platform; redirect HTTP to HTTPS and enable HSTS. |
| 28 | Where should database migrations run in a Compose or CI deploy? | As an explicit one-off step before switching to the new version, not inside every app container at startup. |
| 29 | How do you size Gunicorn or Uvicorn workers? | Start near the CPU count (sync workers often `2 x cores + 1`), measure under load, and keep `workers x pool_size` under the database connection limit. |
| 30 | When is Compose enough and when do you need Kubernetes? | Compose suits local development and small single-host deployments; Kubernetes suits many services, autoscaling, and self-healing at the cost of complexity. |

---

## 3. Environment Variables and Configuration

| # | Question | Answer |
|---|---|---|
| 31 | Build-time vs runtime configuration? | Build-time values are baked into the image; runtime values are injected at start. Configuration and secrets belong at runtime. |
| 32 | How do you pass environment variables to a container? | `-e`, `--env-file`, Compose `environment`/`env_file`, or Kubernetes ConfigMaps and Secrets. |
| 33 | Compose precedence between `environment` and `env_file`? | `environment` overrides `env_file`. |
| 34 | How do you debug missing variables? | `docker compose config` for the resolved file and `docker compose exec <svc> printenv` for the running environment. |
| 35 | Are frontend `VITE_*` or `NEXT_PUBLIC_*` variables secret? | No; they are embedded in the public bundle. |
| 36 | Why validate configuration at startup? | To fail fast on missing or malformed values instead of failing on the first request. |
| 37 | Where do production secrets live? | A secret manager or the platform's encrypted secret store, not the repo, image, or plain Compose files. |
| 38 | Are Kubernetes Secrets encrypted? | Only base64-encoded by default; enable encryption at rest and RBAC, and avoid committing manifests. |

---

## 4. CI/CD and Deployment Strategies

| # | Question | Answer |
|---|---|---|
| 39 | CI vs continuous delivery vs continuous deployment? | CI builds and tests every change automatically; continuous delivery keeps every passing build releasable with manual approval; continuous deployment releases automatically. |
| 40 | Describe a typical CI/CD pipeline. | Lint, test, security scan, build the image, push it tagged with the commit SHA, deploy to staging, smoke test, deploy to production, verify. |
| 41 | Why tag images with the commit SHA? | Exact traceability and instant, precise rollbacks. |
| 42 | Why build once and promote the same image? | The tested artifact is exactly what reaches production; rebuilding per environment can introduce differences. |
| 43 | Rolling vs blue-green vs canary deployments? | Rolling replaces instances gradually; blue-green switches traffic between two full environments for instant rollback; canary sends a small share of traffic to the new version to watch metrics first. |
| 44 | What is the difference between deploy and release? | Deploy puts code on servers; release exposes it to users. Feature flags separate them. |
| 45 | What is needed for zero-downtime deployments? | Multiple instances, readiness checks, graceful shutdown, stateless services, and backward-compatible database and API changes. |
| 46 | How do you change a database schema safely? | Expand and contract: add new structures, dual write and backfill, switch reads, then remove old structures in a later release; run migrations as a separate step. |
| 47 | How do you roll back? | Redeploy the previous image tag, switch blue-green back, or disable a feature flag; prefer backward-compatible migrations so code rollbacks are possible. |
| 48 | What should happen after a deploy? | Smoke tests, health checks, watching error rate and latency against baseline, and quick rollback if thresholds are breached. |
| 49 | How do you protect secrets in CI? | Use encrypted secrets, scope them to environments, mask logs, never echo them, and do not expose them to pull requests from forks. |
| 50 | What is infrastructure as code? | Defining infrastructure in version-controlled files (Terraform, Pulumi) so environments are reproducible and changes are reviewable. |

---

## 5. Production Operations

| # | Question | Answer |
|---|---|---|
| 51 | Liveness vs readiness probes? | Liveness: the process is alive (restart if not). Readiness: it can serve traffic (remove from the load balancer if not). |
| 52 | What is graceful shutdown? | On `SIGTERM`, stop accepting new requests, finish in-flight ones, close connections, then exit within the grace period. |
| 53 | What belongs in a production-readiness checklist? | Production server, health checks, multiple instances, timeouts, backups with tested restores, HTTPS, secrets management, observability, alerts, rollback plan. |
| 54 | What are RTO and RPO? | Recovery time objective (how fast service must return) and recovery point objective (how much data loss is acceptable). |
| 55 | Why test backup restores? | An unrestored backup is unproven; restore drills reveal gaps before an incident. |
| 56 | PaaS vs VM vs managed containers vs serverless? | PaaS: fastest, least control. VMs: full control and responsibility. Managed containers: no server management with container flexibility. Serverless: pay per request and scale to zero, with limits and cold starts. |
| 57 | How do you scale a stateless API? | Run more instances behind a load balancer, with shared state in the database or Redis. |
| 58 | What are common production failure modes? | Database connection exhaustion, memory leaks, slow dependencies causing pile-ups, expired certificates, full disks, and bad deploys. |
| 59 | What goes in a blameless postmortem? | Timeline, impact, root cause and contributing factors, what worked, and action items with owners, without blaming individuals. |
| 60 | What do you monitor? | Latency percentiles, traffic, error rate, saturation, plus dependency health, queue depth, and business metrics, with alerts on user-visible symptoms. |

---

## 6. Scenario Questions

| # | Scenario | Good answer |
|---|---|---|
| 61 | The container works locally but cannot connect to Postgres in Compose. | The host is probably `localhost`; use the service name (`db`), wait for the database healthcheck, and verify credentials and network. |
| 62 | After a deploy, error rate spikes. | Roll back to the previous SHA-tagged image, investigate logs and traces by release, and add a smoke test or canary stage to catch it earlier. |
| 63 | A migration drops a column and old pods crash during a rolling deploy. | Old and new versions ran together against an incompatible schema; use expand-and-contract so the column is removed only after no version uses it. |
| 64 | Users get HTTP redirects to `http://` behind the load balancer. | The app does not know the original scheme; forward `X-Forwarded-Proto` and enable trusted proxy header handling. |
| 65 | Memory climbs until containers are OOM-killed. | Look for leaks and unbounded caches, set memory limits and restart policies, profile the process, and use a soak test to reproduce. |
| 66 | A teammate committed a `.env` with live keys to GitHub. | Rotate the keys immediately, audit usage, purge history, add `.gitignore`, secret scanning, and pre-commit hooks, and move secrets to a manager. |
| 67 | Deploys cause a few seconds of 502 errors. | Instances are killed before draining; add readiness checks, graceful shutdown, a proper `terminationGracePeriod`, and shift traffic only to ready instances. |
| 68 | Design deployment for a startup API with one engineer. | PaaS or managed containers, managed Postgres, GitHub Actions building an image tagged with the SHA, automatic deploys from main, health checks, Sentry, backups, and a documented rollback. |

---

## 7. Live-Coding and Hands-On Prompts

| Prompt | Target time |
|---|---|
| Write a Dockerfile for a FastAPI app with caching, a non-root user, and a healthcheck | 10 minutes |
| Convert it to a multi-stage build | 10 minutes |
| Write a Compose file with API, Postgres (healthcheck), and Redis | 15 minutes |
| Configure Nginx as a reverse proxy with HTTPS redirect and forwarded headers | 10 minutes |
| Write a GitHub Actions workflow that tests, builds, and pushes an image tagged with the SHA | 15 minutes |
| Add startup validation for environment variables | 10 minutes |
| Explain expand-and-contract by renaming a column | 5 minutes |

Starter for the Dockerfile prompt:

```dockerfile
FROM python:3.12-slim
ENV PYTHONUNBUFFERED=1
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
RUN adduser --disabled-password --gecos "" appuser && chown -R appuser /app
USER appuser
EXPOSE 8000
HEALTHCHECK CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/health')" || exit 1
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```
