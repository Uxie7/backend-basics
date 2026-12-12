# 01 - Docker Basics

**Docker** packages an application together with its runtime, libraries, and system dependencies into an **image** that runs the same way everywhere: your laptop, CI, and production. It removes the "works on my machine" problem.

---

## 1. Core Concepts

| Term | Meaning |
|---|---|
| Image | Read-only template containing the app, dependencies, and filesystem; built from a Dockerfile |
| Container | A running instance of an image: an isolated process with its own filesystem, network, and process space |
| Dockerfile | Text file of instructions that builds an image |
| Registry | Server that stores and distributes images (Docker Hub, GitHub Container Registry, AWS ECR) |
| Layer | Each Dockerfile instruction creates a cached, reusable layer |
| Volume | Persistent storage that outlives a container |
| Network | Virtual network that lets containers talk to each other by name |
| Docker Compose | Tool to define and run multi-container applications from one YAML file |

### Containers vs virtual machines

| | Container | Virtual machine |
|---|---|---|
| Isolation | Process-level, shares the host kernel | Full OS per VM with its own kernel |
| Size | Megabytes | Gigabytes |
| Startup | Seconds or less | Minutes |
| Overhead | Low | Higher |
| Use | Packaging and running applications | Strong isolation, different operating systems |

Images are immutable; containers are disposable. Anything written inside a container's filesystem is lost when it is removed unless it is stored in a volume.

---

## 2. Dockerfile Instructions

| Instruction | Purpose |
|---|---|
| `FROM` | Base image to start from (`python:3.12-slim`, `node:22-slim`) |
| `WORKDIR` | Set the working directory for following instructions |
| `COPY` | Copy files from the build context into the image |
| `RUN` | Execute a command at build time (install packages) |
| `ENV` | Set an environment variable (avoid for secrets) |
| `ARG` | Build-time variable (not available at runtime unless copied to `ENV`; visible in image history) |
| `EXPOSE` | Documents the port the app listens on (does not publish it) |
| `USER` | Run following instructions and the container as this user |
| `CMD` | Default command when the container starts (overridable) |
| `ENTRYPOINT` | Fixed executable; `CMD` supplies default arguments |
| `HEALTHCHECK` | Command Docker runs to determine container health |

`COPY` vs `ADD`: prefer `COPY`; `ADD` has extra behaviors (URL fetching, tar extraction) that are rarely needed.

`CMD`/`ENTRYPOINT` exec form versus shell form:

```dockerfile
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0"]     # exec form (preferred): the app is PID 1 and receives SIGTERM
CMD uvicorn app.main:app --host 0.0.0.0                  # shell form: wrapped in /bin/sh, signals may not reach the app
```

---

## 3. Example: FastAPI Image

```dockerfile
FROM python:3.12-slim

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1

WORKDIR /app

# Copy only the dependency list first so this layer is cached until requirements change
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

# Run as a non-root user
RUN adduser --disabled-password --gecos "" appuser && chown -R appuser /app
USER appuser

EXPOSE 8000
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD python -c "import urllib.request; urllib.request.urlopen('http://localhost:8000/health')" || exit 1

CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

| Choice | Reason |
|---|---|
| `python:3.12-slim` | Much smaller than the full image, fewer attack surfaces |
| Copy `requirements.txt` before the code | Code changes do not invalidate the dependency layer, so rebuilds are fast |
| `--no-cache-dir` | Keeps pip's cache out of the image |
| `PYTHONUNBUFFERED=1` | Logs appear immediately on stdout |
| Non-root user | A compromised app cannot act as root inside the container |
| `--host 0.0.0.0` | Listens on all interfaces; `127.0.0.1` would be unreachable from outside the container |

Production process model: run multiple workers.

```dockerfile
CMD ["gunicorn", "app.main:app", "-k", "uvicorn.workers.UvicornWorker", "-w", "4", "-b", "0.0.0.0:8000"]
```

### Flask

```dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["gunicorn", "-w", "4", "-b", "0.0.0.0:8000", "app:create_app()"]
```

Never use `flask run` or the development server in production.

---

## 4. Example: Node.js Image (Multi-Stage)

```dockerfile
# Stage 1: build (has dev dependencies and build tools)
FROM node:22-slim AS build
WORKDIR /app
COPY package*.json ./
RUN npm ci
COPY . .
RUN npm run build

# Stage 2: runtime (only what is needed to run)
FROM node:22-slim
ENV NODE_ENV=production
WORKDIR /app
COPY package*.json ./
RUN npm ci --omit=dev
COPY --from=build /app/dist ./dist
USER node
EXPOSE 3000
CMD ["node", "dist/server.js"]
```

### Multi-stage builds

Build tools and development dependencies stay in the first stage and are discarded; the final image contains only the runtime essentials. Result: smaller, faster to pull, smaller attack surface.

Python equivalent using wheels:

```dockerfile
FROM python:3.12-slim AS builder
WORKDIR /build
COPY requirements.txt .
RUN pip wheel --no-cache-dir --wheel-dir /wheels -r requirements.txt

FROM python:3.12-slim
WORKDIR /app
COPY --from=builder /wheels /wheels
COPY requirements.txt .
RUN pip install --no-cache-dir --no-index --find-links=/wheels -r requirements.txt && rm -rf /wheels
COPY . .
USER nobody
CMD ["uvicorn", "app.main:app", "--host", "0.0.0.0", "--port", "8000"]
```

---

## 5. `.dockerignore`

Keeps junk and secrets out of the build context (faster builds, smaller images, no leaked files).

```text
.git
.gitignore
.env
.env.*
__pycache__/
*.pyc
.venv/
node_modules/
tests/
docs/
*.md
Dockerfile
docker-compose*.yml
```

---

## 6. Essential Commands

```bash
docker build -t myapi:1.0 .                         # build an image from the Dockerfile in the current folder
docker run -d --name api -p 8000:8000 myapi:1.0     # run detached, publish host port 8000 to container port 8000
docker run --rm -it myapi:1.0 sh                    # throwaway interactive shell
docker run -d -p 8000:8000 --env-file .env myapi:1.0

docker ps                                           # running containers (add -a for all)
docker logs -f api                                  # follow logs
docker exec -it api sh                              # shell inside a running container
docker stop api && docker rm api                    # stop and remove
docker images                                       # list images
docker rmi myapi:1.0                                # remove an image
docker system prune                                 # remove unused data (be careful)

docker tag myapi:1.0 ghcr.io/me/myapi:1.0           # name for a registry
docker push ghcr.io/me/myapi:1.0
docker pull ghcr.io/me/myapi:1.0
```

| Flag | Meaning |
|---|---|
| `-d` | Detached (background) |
| `-p host:container` | Publish a port |
| `--name` | Name the container |
| `--rm` | Remove the container when it exits |
| `-e KEY=value`, `--env-file` | Pass environment variables |
| `-v` | Mount a volume or bind mount |
| `--network` | Attach to a network |
| `--restart unless-stopped` | Restart policy |
| `--memory`, `--cpus` | Resource limits |

---

## 7. Data, Networking, and Ports

### Volumes

```bash
docker volume create pgdata
docker run -d -v pgdata:/var/lib/postgresql/data postgres:16          # named volume: managed by Docker, persists data
docker run -d -v "$(pwd)":/app myapi:dev                              # bind mount: host folder (development live reload)
```

| Type | Use |
|---|---|
| Named volume | Databases and persistent app data |
| Bind mount | Local development with live code reload |
| tmpfs | In-memory scratch space |

Never rely on a container's writable layer for important data.

### Networking

| Concept | Detail |
|---|---|
| Port publishing (`-p 8000:8000`) | Makes a container port reachable from the host |
| User-defined networks | Containers on the same network reach each other by container or service name (`db`, `redis`) |
| `localhost` inside a container | Refers to the container itself, not the host or other containers; the database host is `db`, not `localhost` |
| Reaching the host from a container | `host.docker.internal` (Docker Desktop) |

---

## 8. Image Tagging and Registries

| Practice | Reason |
|---|---|
| Tag with a version or commit SHA (`myapi:1.4.2`, `myapi:3f9c1ab`) | Reproducible, traceable deploys and easy rollbacks |
| Avoid relying on `latest` in production | It is a moving target; you cannot tell which version runs |
| Pin base image versions (`python:3.12-slim`, ideally by digest for strict reproducibility) | Predictable builds |
| Use a private registry for private code | Docker Hub, GHCR, ECR, GCR/Artifact Registry |
| Scan images for vulnerabilities | `trivy image myapi:1.0`, `docker scout` |

---

## 9. Build Performance and Image Size

| Technique | Effect |
|---|---|
| Order Dockerfile steps from least to most frequently changing | Maximizes layer cache hits |
| Copy dependency manifests before source code | Dependencies reinstall only when they change |
| Multi-stage builds | Exclude build tools from the final image |
| Slim or distroless base images | Smaller and safer |
| Combine related `RUN` commands and clean caches in the same layer | Avoid bloated layers |
| `.dockerignore` | Smaller build context |
| BuildKit cache mounts (`RUN --mount=type=cache,target=/root/.cache/pip ...`) | Faster repeated dependency installs |

---

## 10. Security Practices

| Practice | Detail |
|---|---|
| Run as non-root (`USER`) | Limits damage from a container compromise |
| Minimal base images | Fewer packages, fewer vulnerabilities |
| No secrets in the image (`ENV`, `ARG`, copied `.env`) | Image layers are inspectable by anyone who can pull the image; inject at runtime |
| Scan and update images regularly | Patch known CVEs |
| Read-only root filesystem where possible (`--read-only`) | Prevents tampering |
| Drop capabilities and avoid `--privileged` | Principle of least privilege |
| Do not expose unnecessary ports | Smaller attack surface |
| Pin dependencies | Reproducible and auditable builds |

---

## 11. Common Problems

| Symptom | Likely cause | Fix |
|---|---|---|
| Container starts then exits immediately | The main process ended or crashed | `docker logs <name>`; make sure `CMD` runs a foreground process |
| "Connection refused" from the host | App bound to `127.0.0.1` inside the container or port not published | Bind to `0.0.0.0` and use `-p` |
| App cannot reach the database | Using `localhost` as the DB host | Use the service name on the shared network |
| Changes not visible after rebuild | Cached layer or old container still running | `docker build --no-cache`, recreate the container |
| Data disappeared after restart | Data stored in the container filesystem | Use a named volume |
| Slow rebuilds on every code change | Dependency install is after `COPY . .` | Copy manifests first |
| Permission denied on mounted files | UID mismatch between host and container | Align users or fix ownership |
| Logs missing or delayed (Python) | Output buffering | Set `PYTHONUNBUFFERED=1`, log to stdout |
| Container ignores `docker stop` for 10 seconds | Shell-form `CMD` or app not handling SIGTERM | Use exec form and handle shutdown signals |

---

## Summary

| Question | Short answer |
|---|---|
| Image vs container? | An image is the immutable template; a container is a running instance of it |
| Why copy `requirements.txt` first? | To cache the dependency layer so code changes rebuild quickly |
| What does a multi-stage build achieve? | Smaller, safer final images that exclude build tooling |
| `CMD` vs `ENTRYPOINT`? | `CMD` is the overridable default command; `ENTRYPOINT` is the fixed executable with `CMD` as default arguments |
| Why bind to `0.0.0.0`? | `127.0.0.1` inside a container is unreachable from outside it |
| How to persist database data? | Named volumes |
| Should secrets go in the image? | No; inject them at runtime |
