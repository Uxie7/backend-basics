# 05 - Production Readiness and Hosting Options

Getting code to run on a server is the easy part. A production-ready service stays up, recovers from failure, can be diagnosed, and can be changed safely. This file covers hosting choices and a practical checklist.

---

## 1. Hosting Options

| Option | Examples | You manage | Strengths | Trade-offs | Good for |
|---|---|---|---|---|---|
| PaaS | Render, Railway, Fly.io, Heroku | Code and configuration | Fastest to production, managed TLS, deploy from Git or image | Less control, cost grows with scale | Side projects, startups, MVPs |
| Managed containers | AWS ECS/Fargate, App Runner, Google Cloud Run, Azure Container Apps | Container image and settings | No servers to patch, autoscaling, pay for usage (Cloud Run can scale to zero) | Cloud-specific concepts, cold starts on scale-to-zero | Containerized APIs at moderate to large scale |
| Virtual machines | AWS EC2, DigitalOcean Droplets, Linode | OS, patches, Docker, proxy, backups | Full control, predictable cost | Most operational work and responsibility | Learning, cost-sensitive setups, special requirements |
| Kubernetes | EKS, GKE, AKS, self-hosted | Cluster configuration (control plane managed in cloud offerings) | Autoscaling, self-healing, rich ecosystem | High complexity and operational overhead | Many services, large teams |
| Serverless functions | AWS Lambda + API Gateway, Cloud Functions, Vercel/Netlify functions | Function code | Scales to zero, pay per request | Cold starts, execution time limits, awkward for long-lived connections and local state | Spiky or event-driven workloads |
| Static and edge | CDN, Cloudflare Pages, Vercel | Built assets | Fast, cheap, global | Static or edge-limited logic | Frontends, docs |

Typical progression: start on a PaaS, move to managed containers as needs grow, adopt Kubernetes only if the number of services and team size justify the operational cost.

### Managed data services

Prefer managed databases and caches (RDS, Cloud SQL, Neon, Supabase, Upstash, ElastiCache) over running them yourself: automated backups, patching, failover, and monitoring come built in.

---

## 2. Running a Service Without Docker (VM Basics)

Containers are common but not mandatory. A process manager keeps the app running on a plain Linux server.

```ini
# /etc/systemd/system/myapi.service
[Unit]
Description=My API
After=network.target

[Service]
User=appuser
WorkingDirectory=/srv/myapi
EnvironmentFile=/etc/myapi/env                 # file readable only by root and the service user
ExecStart=/srv/myapi/.venv/bin/gunicorn app.main:app -k uvicorn.workers.UvicornWorker -w 4 -b 127.0.0.1:8000
Restart=always
RestartSec=3
KillSignal=SIGTERM
TimeoutStopSec=30

[Install]
WantedBy=multi-user.target
```

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now myapi
sudo systemctl status myapi
journalctl -u myapi -f                          # logs
```

Server hardening basics: non-root service user, SSH keys only (disable password login), firewall allowing only 22, 80, 443 (`ufw`), automatic security updates, Nginx or Caddy in front, fail2ban for brute-force protection, regular backups.

---

## 3. Production Readiness Checklist

### Process and runtime

| Item | Detail |
|---|---|
| Production server | Gunicorn/Uvicorn, or Node with a process manager; never a development server |
| Worker sizing | Based on CPU and measured load; database pool size matched to worker count |
| Restart policy | `restart: unless-stopped`, systemd `Restart=always`, or orchestrator self-healing |
| Resource limits | CPU and memory limits (`deploy.resources` in Compose, Kubernetes requests and limits) so one service cannot starve others |
| Graceful shutdown | Handle `SIGTERM`: stop accepting requests, finish in-flight work, close connections |
| Timeouts everywhere | Request timeouts at the proxy and server, client timeouts on outbound calls, database statement timeouts |
| Debug off | `DEBUG=false`, docs endpoints restricted or disabled if the API is private |

### Health and reliability

| Item | Detail |
|---|---|
| Liveness endpoint | `/health`: the process is up |
| Readiness endpoint | `/ready`: dependencies (database, cache) reachable; only then receive traffic |
| Multiple instances | At least two behind a load balancer for availability and zero-downtime deploys |
| Stateless design | Sessions, caches, and files outside process memory and local disk |
| Retries with backoff, circuit breakers | Resilience to flaky dependencies |
| Idempotent operations and jobs | Safe retries |
| Rate limiting and body size limits | Protect against overload and abuse |

### Data

| Item | Detail |
|---|---|
| Automated backups | Daily at minimum, with point-in-time recovery for important databases |
| Restore drills | Practice restoring; a backup you have never restored is unproven |
| Backups stored elsewhere | Separate account or region from the primary data |
| Migrations | Versioned, reviewed, backward-compatible, run as a controlled step |
| Retention and deletion | Policies for logs and personal data |

### Security

| Item | Detail |
|---|---|
| HTTPS everywhere with HSTS | Managed or automated certificate renewal |
| Secrets in a secret manager | Rotated, scoped, never in the repo or image |
| Least privilege | Database users, cloud roles, API keys limited to what is needed |
| Security headers, CORS restricted to known origins | See `06-middleware-security/05-security-headers-and-attacks.md` |
| Dependency and image scanning | `pip-audit`, `npm audit`, `trivy`; automated updates (Dependabot, Renovate) |
| Network isolation | Database and cache not exposed publicly; only the proxy or load balancer is |
| Access control for admin tools | VPN, IP allow-lists, or SSO |
| Audit logging | Who did what and when for sensitive actions |

### Observability

| Item | Detail |
|---|---|
| Structured logs to stdout with request IDs | Shipped to a central system |
| Metrics | Latency percentiles, traffic, errors, saturation per endpoint |
| Error tracking | Sentry or equivalent, with release tracking |
| Tracing | OpenTelemetry for multi-service request paths |
| Alerts | On symptoms users feel (error rate, latency, availability), routed to someone who can act |
| Dashboards | One for service health, one for business flows |
| Uptime monitoring | External checks from outside your network |

### Delivery and operations

| Item | Detail |
|---|---|
| CI/CD pipeline | Automated tests, image build, deploy, smoke test |
| Rollback plan | Previous image tag ready, tested procedure |
| Environments | Staging resembling production |
| Infrastructure as code | Reproducible environments |
| Runbooks | Documented steps for common incidents (restart, rollback, failover, rotate a secret) |
| On-call and escalation | Clear ownership |
| Capacity plan | Load tested with headroom; autoscaling or a scaling procedure |
| Cost monitoring | Budgets and alerts to avoid surprises |

---

## 4. DNS, Domains, and Edge Services

| Item | Detail |
|---|---|
| `A` record | Domain to an IPv4 address (server or load balancer) |
| `AAAA` record | Domain to an IPv6 address |
| `CNAME` | Alias to another hostname (managed platforms and load balancers) |
| TTL | Time DNS answers are cached; lower it before planned migrations |
| CDN (Cloudflare, CloudFront) | Caches static content and public responses at the edge, absorbs traffic, adds DDoS protection and TLS |
| Load balancer | Distributes traffic across instances, runs health checks, terminates TLS |
| WAF | Filters common attack patterns before they reach the app |

---

## 5. Scaling in Practice

| Step | Action |
|---|---|
| 1 | Measure and fix obvious bottlenecks (queries, indexes, N+1, blocking calls) |
| 2 | Add caching and a CDN |
| 3 | Scale the app horizontally (more containers behind a load balancer); ensure statelessness |
| 4 | Scale the database vertically, add read replicas, use connection pooling (for example PgBouncer) |
| 5 | Move slow work to queues and workers; scale workers independently |
| 6 | Autoscale based on CPU, request rate, or queue depth |
| 7 | Partition or shard data only when single-database limits are truly reached |

Know the failure modes: database connection exhaustion, memory growth, slow dependency causing thread or connection pile-up, and thundering herds after restarts or cache flushes.

---

## 6. Incident Basics

| Phase | Actions |
|---|---|
| Detect | Alerts, dashboards, user reports |
| Triage | Assess impact and severity; assign an incident lead |
| Mitigate | Roll back, disable a feature flag, scale up, fail over; restore service first, find root cause second |
| Communicate | Status updates to stakeholders and users |
| Resolve | Confirm metrics return to normal |
| Learn | Blameless postmortem: timeline, root causes, contributing factors, action items with owners |

Metrics worth knowing: **RTO** (recovery time objective: how quickly service must be restored) and **RPO** (recovery point objective: how much data loss is acceptable), which determine backup and replication design.

---

## 7. Pre-Launch Checklist

```text
Functionality
[ ] Core flows verified in staging with production-like data
[ ] Migrations tested and applied in the right order

Reliability
[ ] Health and readiness checks configured; at least two instances
[ ] Timeouts, retries, rate limits in place
[ ] Load tested at expected peak with headroom

Security
[ ] HTTPS and HSTS; secrets in a secret manager
[ ] CORS, headers, authentication, authorization reviewed
[ ] Debug off; database not publicly reachable

Operations
[ ] Backups running and a restore tested
[ ] Logs, metrics, error tracking, and alerts live
[ ] Rollback procedure rehearsed
[ ] Runbook and on-call contact documented
[ ] Domain, DNS, certificates verified
```

---

## Summary

| Question | Short answer |
|---|---|
| PaaS vs VM vs Kubernetes? | PaaS is fastest with least control; VMs give full control and full responsibility; Kubernetes suits many services at the cost of complexity |
| What makes a service production-ready? | Reliable process management, health checks, graceful shutdown, backups, security, observability, and a tested rollback |
| Liveness vs readiness? | Liveness says the process is running; readiness says it can serve traffic |
| Why avoid running your own database early on? | Managed services provide backups, patching, and failover with less effort |
| What are RTO and RPO? | Acceptable recovery time and acceptable data loss after a failure |
| First scaling steps? | Measure, fix queries, add caching, then scale horizontally with stateless services |
| Why practice restores? | Backups are unproven until a restore succeeds |
