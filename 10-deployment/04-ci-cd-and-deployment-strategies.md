# 04 - CI/CD and Deployment Strategies

Shipping manually (copy files, restart, hope) is slow and error-prone. **CI/CD** automates building, testing, and releasing so every change follows the same safe path, and **deployment strategies** control how new versions replace old ones without downtime.

---

## 1. CI, Continuous Delivery, and Continuous Deployment

| Term | Meaning |
|---|---|
| Continuous Integration (CI) | Every push is automatically built, linted, and tested so integration problems surface within minutes |
| Continuous Delivery | Every passing change is automatically prepared for release; a human approves the production deploy |
| Continuous Deployment | Every passing change is deployed to production automatically |

A typical pipeline:

```text
push / pull request
   |
   v
[1 Lint + type check] -> [2 Unit + integration tests] -> [3 Security scans]
   |
   v (main branch only)
[4 Build Docker image] -> [5 Push to registry, tagged with the git SHA]
   |
   v
[6 Deploy to staging] -> [7 Smoke tests] -> [8 Approval (optional)] -> [9 Deploy to production] -> [10 Smoke test + monitor]
```

| Stage | Purpose | Examples |
|---|---|---|
| Lint and format | Consistent, clean code | `ruff`, `black`, `eslint` |
| Type check | Catch type errors | `mypy`, `tsc` |
| Test | Prove behavior | `pytest --cov`, `jest` |
| Security scan | Find vulnerable dependencies and secrets | `pip-audit`, `npm audit`, `trivy`, `gitleaks` |
| Build | Produce an immutable artifact | `docker build` |
| Publish | Store the artifact | GHCR, ECR, Docker Hub |
| Deploy | Roll out to an environment | SSH + Compose, platform CLI, Kubernetes, Terraform |
| Verify | Confirm the release works | Health check, smoke tests, error-rate monitoring |

Principle: **build once, promote the same artifact** through staging to production; do not rebuild per environment.

---

## 2. Example: GitHub Actions Pipeline

```yaml
# .github/workflows/ci-cd.yml
name: ci-cd

on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    runs-on: ubuntu-latest
    services:
      postgres:
        image: postgres:16
        env:
          POSTGRES_PASSWORD: test
          POSTGRES_DB: test
        ports: ["5432:5432"]
        options: >-
          --health-cmd "pg_isready -U postgres"
          --health-interval 5s --health-timeout 3s --health-retries 10
    steps:
      - uses: actions/checkout@v4
      - uses: actions/setup-python@v5
        with:
          python-version: "3.12"
          cache: pip
      - run: pip install -r requirements.txt -r requirements-dev.txt
      - run: ruff check .
      - run: pytest --cov=app --cov-fail-under=80
        env:
          DATABASE_URL: postgresql+psycopg://postgres:test@localhost:5432/test
          JWT_SECRET: test-secret-for-ci-only-0123456789abcdef

  build-and-push:
    needs: test
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    permissions:
      contents: read
      packages: write
    steps:
      - uses: actions/checkout@v4
      - uses: docker/login-action@v3
        with:
          registry: ghcr.io
          username: ${{ github.actor }}
          password: ${{ secrets.GITHUB_TOKEN }}
      - uses: docker/build-push-action@v6
        with:
          context: .
          push: true
          tags: |
            ghcr.io/${{ github.repository }}:${{ github.sha }}
            ghcr.io/${{ github.repository }}:latest

  deploy:
    needs: build-and-push
    runs-on: ubuntu-latest
    environment: production                      # supports required reviewers and environment secrets
    steps:
      - name: Deploy over SSH
        env:
          SSH_KEY: ${{ secrets.DEPLOY_SSH_KEY }}
          HOST: ${{ secrets.DEPLOY_HOST }}
        run: |
          echo "$SSH_KEY" > key && chmod 600 key
          ssh -i key -o StrictHostKeyChecking=accept-new deploy@"$HOST" \
            "cd /srv/app && IMAGE_TAG=${{ github.sha }} docker compose pull && \
             docker compose run --rm api alembic upgrade head && \
             IMAGE_TAG=${{ github.sha }} docker compose up -d"
      - name: Smoke test
        run: curl --fail --retry 10 --retry-delay 3 https://api.example.com/health
```

| Practice | Reason |
|---|---|
| Tag images with the commit SHA | Exact traceability and trivial rollback |
| Gate deploy on tests | Broken code never ships |
| Use environments with approvals for production | Human check where needed |
| Store credentials as secrets, never in the repo | Pipelines are common leak points |
| Cache dependencies | Faster pipelines |
| Smoke test after deploy | Detect a bad release immediately |
| Pin third-party actions to versions or commit SHAs | Supply-chain safety |
| Do not expose secrets to pull requests from forks | Prevent secret exfiltration |

---

## 3. Deployment Strategies

| Strategy | How it works | Downtime | Rollback | Cost / complexity | Best for |
|---|---|---|---|---|---|
| Recreate | Stop the old version, start the new one | Yes | Redeploy old | Lowest | Dev, internal tools, tolerable maintenance windows |
| Rolling update | Replace instances gradually, a few at a time | None, if health checks gate traffic | Roll back instance by instance | Low | Default for orchestrators and PaaS |
| Blue-green | Run the new version (green) next to the old (blue), then switch traffic at the load balancer | None | Instant: switch back | Higher (two full environments) | Fast, low-risk cutovers |
| Canary | Send a small percentage of traffic (1 to 10 percent) to the new version, watch metrics, then increase | None | Route traffic back | Medium to high (needs traffic splitting and metrics) | High-traffic or risky changes |
| Feature flags | Deploy code dark; enable features per user or percentage at runtime | None | Turn the flag off | Needs a flag system | Decoupling deploy from release |
| Shadow (mirroring) | Copy real traffic to the new version without returning its responses | None | n/a | High | Validating a rewrite under real load |

Deploy and release are different: deploying puts code on servers; releasing exposes it to users. Feature flags separate the two.

### Requirements for zero-downtime deploys

| Requirement | Detail |
|---|---|
| At least two instances behind a load balancer | One can be replaced while the other serves |
| Readiness checks | New instances receive traffic only after they report ready |
| Graceful shutdown | Old instances finish in-flight requests on `SIGTERM` before exiting |
| Backward-compatible database changes | Old and new versions run against the same schema simultaneously |
| Stateless services | State in the database or Redis, not in process memory |
| Backward-compatible APIs | Clients with the previous version keep working |

Graceful shutdown handling:

```javascript
const server = app.listen(3000);
process.on("SIGTERM", () => {
  console.log("SIGTERM received, draining connections");
  server.close(() => process.exit(0));                 // stop accepting new connections, finish in-flight ones
  setTimeout(() => process.exit(1), 25000).unref();    // hard stop before the orchestrator's kill timeout
});
```

Uvicorn and Gunicorn handle `SIGTERM` gracefully when started in exec form (so they receive the signal); tune the grace period (`--timeout-graceful-shutdown`, orchestrator `terminationGracePeriodSeconds`).

---

## 4. Database Migrations During Deploys

Schema changes are the riskiest part of a release because old and new code may run at the same time.

**Expand and contract** (parallel change) pattern, for example renaming `full_name` to `name`:

| Step | Release | Change |
|---|---|---|
| 1. Expand | A | Add the new column `name` (nullable); keep `full_name` |
| 2. Dual write | B | Application writes both columns, reads the old one; backfill existing rows |
| 3. Switch reads | C | Application reads the new column |
| 4. Contract | D | Remove the old column once nothing uses it |

Rules of thumb:

| Do | Avoid |
|---|---|
| Make migrations additive and backward compatible | Dropping or renaming columns in the same release that stops using them |
| Run migrations as a separate pipeline step before switching traffic | Running migrations at the start of every app instance (races with several replicas) |
| Add new columns as nullable or with a default | `NOT NULL` without a default on large tables (long locks) |
| Create indexes concurrently on big tables (`CREATE INDEX CONCURRENTLY` in PostgreSQL) | Blocking index builds during peak traffic |
| Backfill in small batches | One giant `UPDATE` that locks the table |
| Take a backup or snapshot before risky migrations | Assuming the down migration will always work |
| Test migrations on production-sized data in staging | Discovering a 30-minute lock in production |

---

## 5. Rollback

| Approach | Detail |
|---|---|
| Redeploy the previous image tag | Fast and exact thanks to SHA tags (`IMAGE_TAG=<previous sha> docker compose up -d`) |
| Blue-green switch back | Instant if the old environment is still running |
| Flip a feature flag | Fastest for feature-level problems |
| Database | Prefer forward fixes and backward-compatible migrations; down migrations that drop data are dangerous |

Decide the rollback trigger in advance: for example error rate above 2 percent or p95 latency doubling for five minutes after a deploy.

---

## 6. After Deploying: Verify and Observe

| Check | How |
|---|---|
| Health and readiness endpoints | Automated smoke test in the pipeline |
| Key business flows | A few synthetic requests (login, create, read) |
| Error rate and latency | Compare with the pre-deploy baseline in dashboards |
| Logs | Watch for new exceptions grouped by release (Sentry release tracking) |
| Mark the deploy on dashboards | Correlate changes with regressions |
| Alerting | Notify on SLO burn rather than on every blip |

---

## 7. Environments and Branching

| Environment | Purpose | Notes |
|---|---|---|
| Local | Development | Docker Compose with disposable data |
| CI | Automated tests | Ephemeral, created per run |
| Preview / review apps | Per pull request previews | Supported by many PaaS providers |
| Staging | Production-like rehearsal | Same configuration shape, separate data and secrets |
| Production | Real users | Restricted access, monitoring, backups |

| Branching model | Description |
|---|---|
| Trunk-based development | Short-lived branches merged to main frequently; deploy from main; pairs well with feature flags |
| Git Flow | Long-lived `develop` and release branches; heavier process |

Versioning: tag releases with semantic versions (`v1.4.2`), keep a changelog, and map each running deployment to a commit SHA.

---

## 8. Infrastructure as Code

| Tool | Purpose |
|---|---|
| Terraform, OpenTofu, Pulumi | Declare cloud resources (networks, databases, load balancers) as code and apply them repeatably |
| CloudFormation, Bicep | Provider-specific equivalents |
| Ansible | Configure servers |
| Helm, Kustomize | Package and customize Kubernetes manifests |

Benefits: reviewable infrastructure changes, reproducible environments, disaster recovery, and no hand-configured servers that nobody can rebuild.

---

## Summary

| Question | Short answer |
|---|---|
| CI vs CD? | CI automatically builds and tests every change; CD automatically delivers (or deploys) passing builds |
| What is a typical pipeline? | Lint, test, scan, build image, push to registry, deploy to staging, smoke test, deploy to production, verify |
| Rolling vs blue-green vs canary? | Rolling replaces instances gradually; blue-green switches traffic between two full environments; canary exposes a small share of traffic to the new version first |
| How do you deploy without downtime? | Multiple instances, readiness checks, graceful shutdown, backward-compatible migrations |
| How do you change a database schema safely? | Expand and contract: additive changes first, migrate code, then remove old structures later |
| How do you roll back? | Redeploy the previous tagged image, switch blue-green back, or turn off a feature flag |
| Why tag images with the commit SHA? | Traceability and instant, exact rollbacks |
