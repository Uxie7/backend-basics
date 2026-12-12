# 02 - Docker Compose and Reverse Proxy

Real applications are several services: API, database, cache, reverse proxy, workers. **Docker Compose** describes them in one file and starts them together. A **reverse proxy** such as Nginx sits in front of the API to terminate TLS, route traffic, and add protections.

---

## 1. Docker Compose

```yaml
# docker-compose.yml
services:
  api:
    build: .
    image: myapi:${IMAGE_TAG:-dev}
    env_file: .env
    environment:
      DATABASE_URL: postgresql+psycopg://app:${DB_PASSWORD}@db:5432/app    # "db" is the service name
      REDIS_URL: redis://redis:6379/0
    depends_on:
      db:
        condition: service_healthy
      redis:
        condition: service_started
    restart: unless-stopped
    expose:
      - "8000"                                    # reachable by other containers, not published to the host

  worker:
    image: myapi:${IMAGE_TAG:-dev}
    command: celery -A app.tasks worker --loglevel=info
    env_file: .env
    environment:
      DATABASE_URL: postgresql+psycopg://app:${DB_PASSWORD}@db:5432/app
      REDIS_URL: redis://redis:6379/0
    depends_on: [db, redis]
    restart: unless-stopped

  db:
    image: postgres:16
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: ${DB_PASSWORD}
      POSTGRES_DB: app
    volumes:
      - pgdata:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U app -d app"]
      interval: 5s
      timeout: 3s
      retries: 10
    restart: unless-stopped

  redis:
    image: redis:7
    restart: unless-stopped

  nginx:
    image: nginx:1.27
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./nginx/conf.d:/etc/nginx/conf.d:ro
      - ./certs:/etc/letsencrypt:ro
    depends_on: [api]
    restart: unless-stopped

volumes:
  pgdata:
```

| Key | Purpose |
|---|---|
| `build` / `image` | Build locally or pull an image |
| `env_file`, `environment` | Pass configuration (values in `environment` override `env_file`) |
| `depends_on` with `condition: service_healthy` | Wait until the dependency is actually ready, not merely started |
| `healthcheck` | Defines how readiness is tested |
| `volumes` | Persist data (named) or mount files (bind) |
| `ports` | Publish container ports to the host |
| `expose` | Make a port available only to other services on the network |
| `restart` | Restart policy after crashes or reboots |
| `command` | Override the image's default command |

Services reach each other by **service name** on the default network (`db`, `redis`, `api`).

### Commands

```bash
docker compose up -d                 # create and start everything in the background
docker compose up -d --build         # rebuild images first
docker compose ps                    # service status
docker compose logs -f api           # follow one service's logs
docker compose exec api sh           # shell in a running service
docker compose run --rm api alembic upgrade head      # one-off command (for example run migrations)
docker compose pull                  # fetch newer images
docker compose down                  # stop and remove containers and networks (volumes are kept)
docker compose down -v               # also remove named volumes (deletes data)
docker compose config                # print the final resolved configuration (great for debugging variables)
```

### Development override

`docker-compose.override.yml` is merged automatically for local work:

```yaml
services:
  api:
    build: .
    command: uvicorn app.main:app --host 0.0.0.0 --port 8000 --reload
    volumes:
      - ./:/app                         # live code reload
    ports:
      - "8000:8000"
  db:
    ports:
      - "5432:5432"                     # expose the database to local tools in development only
```

Run production with explicit files: `docker compose -f docker-compose.yml up -d`.

---

## 2. Application Server Setup

| Framework | Production server | Notes |
|---|---|---|
| FastAPI | `gunicorn -k uvicorn.workers.UvicornWorker -w 4` or `uvicorn --workers 4` | ASGI workers |
| Flask | `gunicorn -w 4` (WSGI) | Sync workers, optionally `--threads` |
| Express | `node server.js` under a process manager, or one process per container | Scale by running multiple containers; PM2 or `cluster` for multi-core hosts |

| Setting | Guidance |
|---|---|
| Workers | Start near the CPU count (sync workers often use `2 x cores + 1`); measure under load |
| Timeouts | Set explicit request timeouts at the proxy and server |
| Behind a proxy | Enable forwarded-header handling for the proxy only (`--proxy-headers --forwarded-allow-ips <proxy ip>`) |
| Database pools | `workers x pool_size` must stay below the database connection limit |
| Containers | Prefer one process type per container and scale by adding containers |

---

## 3. Reverse Proxy (Nginx)

Why use one:

| Function | Benefit |
|---|---|
| TLS termination | Handles HTTPS certificates in one place |
| Routing | `/api` to the backend, `/` to the frontend |
| Load balancing | Spread requests across several API containers |
| Static files and caching | Serve assets without involving the app |
| Compression and HTTP/2 | Offload from the app |
| Protection | Request size limits, rate limiting, header sanitization, hiding the app server |

```nginx
# nginx/conf.d/api.conf
upstream api_backend {
    server api:8000;                       # Docker service name; add more servers to load balance
}

server {
    listen 80;
    server_name api.example.com;
    return 301 https://$host$request_uri;                 # force HTTPS
}

server {
    listen 443 ssl;
    http2 on;
    server_name api.example.com;

    ssl_certificate     /etc/letsencrypt/live/api.example.com/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/api.example.com/privkey.pem;

    client_max_body_size 10m;
    gzip on;
    gzip_types application/json text/plain text/css application/javascript;

    add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
    add_header X-Content-Type-Options "nosniff" always;

    location / {
        proxy_pass http://api_backend;
        proxy_http_version 1.1;
        proxy_set_header Host              $host;
        proxy_set_header X-Real-IP         $remote_addr;
        proxy_set_header X-Forwarded-For   $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_connect_timeout 5s;
        proxy_read_timeout    60s;
    }

    # WebSockets / SSE need upgrade headers and longer timeouts
    location /ws/ {
        proxy_pass http://api_backend;
        proxy_http_version 1.1;
        proxy_set_header Upgrade    $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_read_timeout 3600s;
    }
}
```

Important: pass `X-Forwarded-For` and `X-Forwarded-Proto` so the app sees the real client IP (rate limiting, logging) and knows the request was HTTPS (correct redirect and cookie behavior). Configure the app to trust those headers only from the proxy.

### Rate limiting at the proxy

```nginx
limit_req_zone $binary_remote_addr zone=api:10m rate=10r/s;

location / {
    limit_req zone=api burst=20 nodelay;
    limit_req_status 429;
    proxy_pass http://api_backend;
}
```

---

## 4. HTTPS and Certificates

| Option | Notes |
|---|---|
| Caddy as the proxy | Obtains and renews Let's Encrypt certificates automatically with almost no configuration |
| Nginx + Certbot (Let's Encrypt) | Free certificates, automated renewal through a cron job or timer |
| Managed TLS | Cloud load balancers (AWS ALB with ACM, Cloud Run, Render, Fly.io, Cloudflare) issue and renew certificates for you |

Caddy example (automatic HTTPS):

```text
api.example.com {
    reverse_proxy api:8000
    encode gzip
}
```

Checklist: DNS `A` or `CNAME` record points to the server, ports 80 and 443 are open, certificates renew automatically, HTTP redirects to HTTPS, HSTS enabled after confirming HTTPS works.

---

## 5. Database Migrations in Compose

Run migrations as an explicit step, not on every app container start (multiple replicas would race).

```bash
docker compose run --rm api alembic upgrade head
docker compose up -d
```

Or define a one-shot service:

```yaml
  migrate:
    image: myapi:${IMAGE_TAG:-dev}
    command: alembic upgrade head
    env_file: .env
    depends_on:
      db:
        condition: service_healthy
    restart: "no"
```

---

## 6. Backups and Persistence

| Item | Practice |
|---|---|
| Database volume | Use a named volume; never rely on the container filesystem |
| Backups | Scheduled `pg_dump` (or managed snapshots) copied off the host; keep multiple generations |
| Restore testing | Practice restoring; an untested backup is not a backup |
| Redis | Treat as a cache unless you rely on it for queues, in which case enable persistence (AOF or RDB) |

```bash
docker compose exec -T db pg_dump -U app app | gzip > backup_$(date +%F).sql.gz
gunzip -c backup_2026-10-27.sql.gz | docker compose exec -T db psql -U app app
```

---

## 7. Compose vs Orchestrators

| Tool | When it fits |
|---|---|
| Docker Compose | Local development, small single-host deployments |
| Managed container services (AWS ECS/Fargate, Google Cloud Run, Azure Container Apps) | Production containers without managing servers |
| Kubernetes | Many services, autoscaling, self-healing, complex deployments (higher operational cost) |
| PaaS (Render, Railway, Fly.io, Heroku) | Fastest path to production; deploy from a repo or an image |

Start simple; adopt orchestration when scaling or reliability needs justify the complexity.

---

## Summary

| Question | Short answer |
|---|---|
| What does Compose do? | Defines and runs multi-container applications from one YAML file |
| How do containers find each other? | By service name on the shared Compose network |
| Why `service_healthy` in `depends_on`? | Ensures the dependency is ready, not just started |
| Why a reverse proxy? | TLS termination, routing, load balancing, compression, request limits, and shielding the app |
| Which headers must the proxy forward? | `Host`, `X-Forwarded-For`, `X-Forwarded-Proto`, and `X-Real-IP` |
| Where should migrations run? | As an explicit one-off step during deploy, not in every app container |
| How do you get HTTPS easily? | Caddy, Certbot with Let's Encrypt, or managed TLS from the platform |
