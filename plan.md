# Kubernetes Deployment Plan — Python REST API

---

## 1. Infrastructure

### Kubernetes Objects Overview

| Object | Purpose |
|---|---|
| `Namespace` | Isolates environments (`api-production`, `api-staging`, `monitoring`) |
| `Deployment` | Manages API pod replicas, rolling updates, self-healing |
| `StatefulSet` | Manages PostgreSQL — stable identity, ordered start/stop |
| `PersistentVolumeClaim` | Durable disk storage bound to the Postgres pod |
| `Service` (ClusterIP) | Stable internal DNS for API and Postgres pods |
| `Ingress` | HTTP/HTTPS routing from the outside world into the cluster |
| `ConfigMap` | Non-sensitive configuration (env vars, hostnames, log level) |
| `Secret` | Sensitive values (DB password, Django secret key) |
| `HorizontalPodAutoscaler` | Automatically scales API replica count based on CPU/memory |
| `PodDisruptionBudget` | Guarantees minimum availability during node drains or upgrades |
| `NetworkPolicy` | Zero-trust firewall between pods — only allowed traffic passes |
| `ServiceAccount` | Least-privilege identity attached to API pods |

### Structure

Objects are split into a `base/` layer (environment-agnostic) and `overlays/` per environment
(staging, production). Kustomize applies environment-specific patches (replica count, resource
limits) on top of the base without duplicating YAML.

```
k8s/
  base/           <- shared across all environments
    api/          <- Deployment, Service, HPA, PDB, NetworkPolicy, ConfigMap, Secret
    postgres/     <- StatefulSet, Service, Secret
    ingress/      <- Ingress, cert-manager ClusterIssuer
  overlays/
    staging/      <- patch: 1 replica, lower resource limits
    production/   <- patch: 3 replicas baseline, higher resource limits
  monitoring/     <- ServiceMonitor, PrometheusRule
```

---

## 2. Containerization

### Dockerfile Strategy: Multi-Stage Build

The application is built using a **two-stage Dockerfile**:

- **Stage 1 (builder):** Installs `uv`, resolves and installs all Python dependencies from the
  locked `uv.lock` file. Build tools, compilers, and `uv` itself stay in this stage only.
- **Stage 2 (runtime):** Copies only the installed virtual environment from the builder. No build
  tooling reaches the final image, reducing its size and attack surface.

### Base Image Choice

`python:3.13-slim` is chosen for the following reasons:

- **`slim`** strips documentation, tests, and unnecessary system packages from the full image,
  reducing size to ~150 MB vs ~800 MB for `full`.
- **Not `alpine`** — Alpine uses musl libc which causes silent incompatibilities with compiled
  Python extensions (e.g., numpy, psycopg). `slim` uses glibc and avoids this class of bugs.
- **Python 3.13** — current stable release with the latest performance and security improvements.
- **Pinned tag** — base image is pinned to a specific version (not `latest`) so builds are
  reproducible and not broken by upstream changes.

### Security Hardening

- The container runs as a **non-root user** (`appuser`, UID 1000). This prevents container escape
  from writing to host paths if a vulnerability is exploited.
- `PYTHONUNBUFFERED=1` ensures logs are flushed immediately and never lost on crash.
- `PYTHONDONTWRITEBYTECODE=1` prevents `.pyc` files from being written inside the container.

### Application Server

**Gunicorn** with **Uvicorn workers** is used as the production ASGI server:

```
gunicorn app.asgi:application --worker-class uvicorn.workers.UvicornWorker --workers 2
```

This gives async request handling (via Uvicorn) with process-level stability and graceful restart
management (via Gunicorn).

### Image Tagging

Images are tagged with the **Git SHA**, never with `latest`:

```
ghcr.io/org/api:a1b2c3d
```

This makes every deployment traceable to an exact commit and makes rollbacks unambiguous.

---

## 3. Database

### Approach: StatefulSet (self-managed)

PostgreSQL is deployed inside the cluster as a **StatefulSet** with a `PersistentVolumeClaim`.

**Why StatefulSet over Deployment:**
- Gives each pod a **stable network identity** (`postgres-0`) and stable DNS:
  `postgres-0.postgres.api-production.svc.cluster.local`
- `volumeClaimTemplates` binds a PVC permanently to `postgres-0` — data survives pod restarts.
- Ordered, graceful shutdown prevents data corruption on scale-down.

**Image:** `postgres:16-alpine` — official, minimal, well-maintained.

**Storage:** A `PersistentVolumeClaim` of 50 Gi backed by a fast `StorageClass` (e.g. `ssd` on GKE,
`gp3` on EKS). `accessModes: ReadWriteOnce` — one node at a time, appropriate for a single primary.

**Probes:** Both liveness and readiness run `pg_isready` to report the actual database state, not
just whether the process is alive.

### Alternative for Production HA

For high-availability requirements, replace the StatefulSet with **CloudNativePG**:

```bash
helm install cnpg cloudnative-pg/cloudnative-pg --namespace cnpg-system --create-namespace
```

CloudNativePG adds streaming replication, automatic failover, point-in-time recovery, and
S3 backups — all declaratively configured as a `Cluster` custom resource. No custom scripting.

### Alternative: Managed Database

For teams that do not want to operate Postgres, provision **Cloud SQL (GCP)**, **RDS (AWS)**, or
**Azure Database for PostgreSQL** externally and connect via a Kubernetes `ExternalName` Service or
a Cloud SQL Auth Proxy sidecar. This offloads all backup, failover, and patching responsibility.

---

## 4. Environment Configuration

### Three-tier separation

| Tier | Object | Contents |
|---|---|---|
| Non-sensitive config | `ConfigMap` | `DJANGO_SETTINGS_MODULE`, `ALLOWED_HOSTS`, `LOG_LEVEL`, `DB_HOST`, `DB_PORT`, `DB_NAME` |
| Sensitive config | `Secret` | `POSTGRES_PASSWORD`, `DATABASE_URL`, `SECRET_KEY` |
| Runtime injection | `envFrom` in Deployment | Both ConfigMap and Secret are mounted as environment variables |

### How Secrets Are Managed

Plain Kubernetes `Secret` YAML must **never be committed to git** with real values. Three
production-grade strategies, in order of preference:

1. **External Secrets Operator** — a controller that pulls values from AWS Secrets Manager,
   GCP Secret Manager, or HashiCorp Vault at deploy time and creates a Kubernetes `Secret`
   automatically. The git repo stores only a reference, not the value.

2. **Sealed Secrets (`kubeseal`)** — encrypts the Secret with a cluster-specific public key.
   The encrypted `SealedSecret` YAML is safe to commit. Only the cluster can decrypt it.

3. **Vault Agent Injector** — HashiCorp Vault sidecar writes secrets as files into the pod at
   startup. Useful when secrets need rotation without pod restarts.

The `secret.yaml` files in this repo are **templates** with `REPLACE_ME` placeholders. They are
replaced by the CI pipeline before `kubectl apply` runs — never stored with real values.

### Config Across Environments

Kustomize overlays carry environment-specific ConfigMap patches (e.g. different `ALLOWED_HOSTS`
for staging vs production) without duplicating the full manifest.

---

## 5. Networking

### Internal Communication (API → Postgres)

Postgres is exposed via a **headless ClusterIP Service** (`clusterIP: None`). This gives the API
a stable DNS name (`postgres.api-production.svc.cluster.local`) that resolves directly to the pod
IP. Traffic never leaves the cluster and is never exposed externally.

### External Communication (Internet → API)

Traffic flows through three layers:

```
Internet
  └─► Cloud Load Balancer (provisioned by the NGINX Ingress controller)
        └─► NGINX Ingress (handles TLS, rate limiting, routing rules)
              └─► api Service (ClusterIP, port 80)
                    └─► API pods (port 8000)
```

- **Service type:** `ClusterIP` for the API — the Ingress controller is the only external entry
  point. Using `LoadBalancer` per Service would provision a separate cloud load balancer per
  endpoint, which is expensive and harder to manage.
- **Ingress:** NGINX Ingress Controller routes by `Host` header and path prefix. TLS is terminated
  at the Ingress layer.
- **TLS:** `cert-manager` with a `ClusterIssuer` automates Let's Encrypt certificate issuance and
  renewal. The certificate is stored in a Kubernetes `Secret` and referenced by the Ingress.

### DNS

- **Internal:** Kubernetes CoreDNS resolves service names automatically within the cluster.
  Services are reachable at `<service>.<namespace>.svc.cluster.local`.
- **External:** A DNS A record for `api.example.com` points to the cloud load balancer's IP,
  which is provisioned automatically when the NGINX Ingress controller's `Service` of type
  `LoadBalancer` is created.

### Zero-Trust NetworkPolicy

By default, all pod-to-pod traffic is allowed in Kubernetes. `NetworkPolicy` resources lock this
down to explicit allowlists:

- Ingress controller → API pods (port 8000) — allowed
- API pods → Postgres (port 5432) — allowed
- API pods → CoreDNS (port 53 UDP/TCP) — allowed for name resolution
- Everything else — denied

---

## 6. Scaling

### Horizontal Pod Autoscaler (HPA)

The API `Deployment` is managed by an HPA that scales between **2 and 20 replicas**:

| Metric | Target | Behaviour |
|---|---|---|
| CPU utilization | 60% average | Scale up when pods are CPU-hot |
| Memory utilization | 70% average | Scale up when pods approach memory limit |

**Scale-up** is fast (30s stabilization window, doubles replicas each period) to absorb traffic
spikes quickly.

**Scale-down** is slow (300s stabilization window, removes 1 pod per minute) to avoid flapping
when traffic drops briefly.

### Resource Requests and Limits

Every pod declares explicit `requests` (scheduler uses these to place pods) and `limits`
(hard cap enforced by the kernel):

```
requests:  cpu: 100m   memory: 256Mi
limits:    cpu: 500m   memory: 512Mi
```

Requests are set conservatively so the scheduler can pack pods efficiently. Limits prevent a
single runaway pod from starving neighbours.

### Topology Spread

`topologySpreadConstraints` ensures pods are spread across different nodes (`kubernetes.io/hostname`).
No single node failure takes down all API replicas.

### PodDisruptionBudget

`minAvailable: 1` guarantees at least one API pod remains running during voluntary disruptions
(node drain, cluster upgrade, rolling restart). Combined with `maxUnavailable: 0` on the
`RollingUpdate` strategy, the API is never fully down during a deploy.

### Postgres Scaling

Postgres scales **vertically** by default (increase CPU/memory on the StatefulSet pod). For
read-heavy workloads, CloudNativePG adds read replicas declaratively. For connection spike handling,
**PgBouncer** (connection pooler) is deployed as a sidecar or separate Deployment in front of
Postgres.

---

## 7. Monitoring and Logging

### Metrics — Prometheus + Grafana

**Stack:** `kube-prometheus-stack` Helm chart installs Prometheus, Alertmanager, Grafana,
`kube-state-metrics`, and `node-exporter` in one command.

**Application metrics:** The Python API exposes a `/metrics` endpoint via `django-prometheus`.
A `ServiceMonitor` custom resource tells Prometheus to scrape it every 15 seconds.

**Key dashboards:**
- Request rate, error rate, latency p50/p95/p99 (RED method)
- HPA replica count over time
- Pod CPU and memory vs limits
- Postgres connection pool saturation

### Alerting — Alertmanager

Five alert rules are defined in `k8s/monitoring/alerts.yaml`:

| Alert | Condition | Severity |
|---|---|---|
| `HighErrorRate` | 5xx rate > 5% for 5 min | critical |
| `HighLatencyP99` | p99 latency > 2s for 5 min | warning |
| `PodNotReady` | Any pod not ready for 2 min | warning |
| `PostgresDown` | StatefulSet has 0 ready replicas | critical |
| `HPAMaxedOut` | HPA at max replicas for 10 min | warning |

Alertmanager routes alerts to PagerDuty, Slack, or email depending on severity.

### Logging — Loki + Promtail

**Promtail** runs as a `DaemonSet` on every node and ships pod stdout/stderr to **Loki**.
Logs are queryable directly from Grafana alongside metrics (no context switching).

**Structured logging:** The application emits JSON-formatted logs so Loki can extract labels
(e.g. `level`, `request_id`, `user_id`) and LogQL queries are precise:

```logql
{app="api"} | json | level="ERROR" | line_format "{{.message}}"
```

### Summary

| Concern | Tool |
|---|---|
| Metrics collection | Prometheus (via kube-prometheus-stack) |
| Dashboards | Grafana |
| Alerting | Alertmanager → PagerDuty / Slack |
| Log aggregation | Loki + Promtail |
| Application metrics | django-prometheus (`/metrics`) |
| Cluster-level metrics | kube-state-metrics, node-exporter |
