# Online Bookstore — Kubernetes Deployment & Monitoring (SET A — SSED AI316B)

- **Student Name:** Navishka
- **University Roll Number:** 123
- **Forked Repository:** https://github.com/N4Navi/SSED-ESE-Set-A
- **Docker Hub Images:**
  - Backend: [`navishka1/bookstore-backend:1.0.0`](https://hub.docker.com/r/navishka1/bookstore-backend)
  - Frontend: [`navishka1/bookstore-frontend:1.0.0`](https://hub.docker.com/r/navishka1/bookstore-frontend)

---

## Application & Access URLs (Local Kubernetes via `kubectl port-forward`)

| Service | Namespace | Service / NodePort | Port-Forward URL | Credentials |
|---|---|---|---|---|
| **Bookstore Frontend (React + Nginx)** | `bookstore` | `svc/frontend` (`NodePort 30080`) | http://localhost:8080 | — |
| **Backend API (via Frontend Proxy)** | `bookstore` | `svc/backend` (`ClusterIP 3000`) | http://localhost:8080/api/books, `/health`, `/metrics` | — |
| **Prometheus UI** | `monitoring` | `svc/prometheus` (`NodePort 30090`) | http://localhost:9090 | — |
| **Grafana UI** | `monitoring` | `svc/grafana` (`NodePort 30300`) | http://localhost:3000 | `admin` / `admin` |

> **Note:** On Docker Desktop Kubernetes (`desktop-control-plane`), `kubectl port-forward` reliably exposes Services to `localhost`:
> ```powershell
> kubectl port-forward -n bookstore svc/frontend 8080:80
> kubectl port-forward -n monitoring svc/prometheus 9090:9090
> kubectl port-forward -n monitoring svc/grafana 3000:3000
> ```

---

## Q1 — Containerization and Kubernetes Deployment

### Part A — Docker Containerization
- **Backend ([`backend/Dockerfile`](backend/Dockerfile)):** Multi-stage `node:20-alpine` image installing production dependencies only (`npm install --omit=dev`), running as a non-root `app` user on port `3000`. Supports `DATABASE_URL` or individual `DB_HOST`, `DB_PORT`, `DB_NAME`, `POSTGRES_USER`, `POSTGRES_PASSWORD` environment variables with startup retry logic in [`backend/src/server.js`](backend/src/server.js).
- **Frontend ([`frontend/Dockerfile`](frontend/Dockerfile)):** Multi-stage build using `node:20-alpine` to compile the React/Vite bundle (`npm run build`), then copying `dist/` into `nginx:1.27-alpine` with [`frontend/nginx.conf`](frontend/nginx.conf) proxying `/api/`, `/health`, and `/metrics` to `http://backend:3000`.

#### Build, Tag, and Push Commands
```powershell
docker build -t navishka1/bookstore-backend:1.0.0 ./backend
docker build -t navishka1/bookstore-frontend:1.0.0 ./frontend
docker push navishka1/bookstore-backend:1.0.0
docker push navishka1/bookstore-frontend:1.0.0
```

### Part B — Kubernetes Manifests (`k8s/`)
| Manifest | Resource | Purpose |
|---|---|---|
| [`k8s/00-namespace.yaml`](k8s/00-namespace.yaml) | `Namespace/bookstore` | Isolated namespace for Bookstore workloads |
| [`k8s/01-configmap.yaml`](k8s/01-configmap.yaml) | `ConfigMap/bookstore-config` | Non-sensitive config: `DB_HOST=postgres.bookstore.svc.cluster.local`, `DB_PORT=5432`, `DB_NAME=bookstore`, `PORT=3000` |
| [`k8s/02-secret.yaml`](k8s/02-secret.yaml) | `Secret/bookstore-secret` | Credentials: `POSTGRES_USER`, `POSTGRES_PASSWORD` |
| [`k8s/03-database-pvc.yaml`](k8s/03-database-pvc.yaml) | `PVC/postgres-pvc` | `1Gi` `ReadWriteOnce` persistent storage for PostgreSQL |
| [`k8s/04-database.yaml`](k8s/04-database.yaml) | `Deployment/postgres`, `Service/postgres` | PostgreSQL 16 (`ClusterIP` on `5432`) mounted to `postgres-pvc` |
| [`k8s/05-backend.yaml`](k8s/05-backend.yaml) | `Deployment/backend`, `Service/backend` | Node.js API (`ClusterIP` on `3000`), CPU/memory requests & limits, `/health` readiness & liveness probes, `DATABASE_URL` injected from ConfigMap + Secret |
| [`k8s/06-frontend.yaml`](k8s/06-frontend.yaml) | `Deployment/frontend`, `Service/frontend` | React/Nginx (`NodePort` `30080`), CPU/memory requests & limits, HTTP probes |
| [`k8s/07-ingress.yaml`](k8s/07-ingress.yaml) | `Ingress/bookstore-ingress` | Standard `networking.k8s.io/v1` Ingress for `bookstore.local` |
| [`k8s/08-hpa.yaml`](k8s/08-hpa.yaml) | `HorizontalPodAutoscaler/backend-hpa` | CPU-based autoscaling (1–3 replicas) for `backend` |

#### Deploy Q1 Resources
```powershell
kubectl apply -f ./k8s
kubectl get pods,svc,pvc,ingress -n bookstore
```

#### Verified Q1 Deployment & API Tests
- `kubectl get pods -n bookstore`: `backend`, `frontend`, and `postgres` all `1/1 Running`.
- `kubectl get pvc -n bookstore`: `postgres-pvc` `Bound` (`1Gi`, `standard`).
- `GET http://localhost:8080/health` → `{"status":"ok"}`
- `GET http://localhost:8080/api/books` → returns seeded books (`The Kubernetes Book`, `Designing Data-Intensive Applications`).
- `POST http://localhost:8080/api/orders` (`{"bookIds":[1]}`) → `201 Created`: `{"message":"Demo order accepted","bookIds":[1],"orderId":"ORD-..."}`.

---

## Q2 — Monitoring, Dashboarding, and Alerting

### Part A — Application Metrics & Prometheus
The backend uses `prom-client` at `/metrics` exposing `http_requests_total{method,route,status_code}` and default Node.js process metrics (`process_cpu_seconds_total`, heap/GC metrics).

The monitoring stack in the `monitoring` namespace deploys:
- [`monitoring/00-namespace.yaml`](monitoring/00-namespace.yaml) — `monitoring` Namespace
- [`monitoring/01-kube-state-metrics.yaml`](monitoring/01-kube-state-metrics.yaml) — `kube-state-metrics` v2.13.0 + RBAC
- [`monitoring/02-prometheus.yaml`](monitoring/02-prometheus.yaml) & [`prometheus/prometheus.yml`](prometheus/prometheus.yml) — Prometheus v2.55.1 scraping:
  - `bookstore-backend` (`backend.bookstore.svc.cluster.local:3000/metrics`)
  - `kube-state-metrics` (`kube-state-metrics.monitoring.svc.cluster.local:8080`)
  - `kubernetes-cadvisor` (via Kubernetes API node proxy `/api/v1/nodes/<node>/proxy/metrics/cadvisor`)
  - `prometheus` (`localhost:9090/metrics`)

#### Deploy Q2 Monitoring Stack
```powershell
kubectl apply -f ./monitoring/00-namespace.yaml
kubectl apply -f ./monitoring/01-kube-state-metrics.yaml
kubectl apply -f ./monitoring/02-prometheus.yaml
kubectl create configmap grafana-dashboard-bookstore -n monitoring --from-file=online-bookstore.json=./monitoring/grafana-dashboard.json --dry-run=client -o yaml | kubectl apply -f -
kubectl create configmap grafana-alerting -n monitoring --from-file=alert-rules.yaml=./monitoring/grafana-alert-rule.yaml --dry-run=client -o yaml | kubectl apply -f -
kubectl apply -f ./monitoring/03-grafana.yaml
```

#### PromQL Queries & Interpretation
1. **HTTP Request Rate**
   ```promql
   sum(rate(http_requests_total[5m]))
   ```
   Computes the aggregate per-second rate of incoming HTTP requests across all routes and status codes over a 5-minute sliding window. (Observed: `0.112 req/s` under baseline traffic; `0.287 req/s` during test burst.)

2. **HTTP Requests Grouped by Status Code**
   ```promql
   sum by (status_code) (http_requests_total)
   ```
   Aggregates total cumulative HTTP responses broken down by `status_code` (`200`, `201`, `500`), enabling quick identification of success vs. client/server error counts.

3. **CPU Usage for Containers in `bookstore` Namespace**
   ```promql
   sum(rate(container_cpu_usage_seconds_total{namespace="bookstore", container!="", container!="POD"}[5m]))
   ```
   Measures total CPU cores consumed per second by application containers (`frontend`, `backend`, `postgres`) in `bookstore` while excluding pause (`POD`) and empty cgroup entries. (Observed: `~0.0658` cores.)

### Part B — Grafana Dashboard (`Online Bookstore Monitoring`)
Provisioned automatically via [`monitoring/03-grafana.yaml`](monitoring/03-grafana.yaml) and exported in [`monitoring/grafana-dashboard.json`](monitoring/grafana-dashboard.json):
1. **HTTP Request Rate Over Time** (Time series, `reqps`): `sum(rate(http_requests_total[5m]))`
2. **HTTP Requests Grouped by Status Code** (Time series): `sum by (status_code) (http_requests_total)`
3. **Backend CPU Usage** (Time series, cores): `sum(rate(container_cpu_usage_seconds_total{namespace="bookstore", container="backend"}[5m]))`
4. **Backend Pod Readiness** (Stat panel via `kube-state-metrics`): `sum(kube_pod_status_ready{namespace="bookstore", pod=~"backend-.*", condition="true"})`

### Part C — Alerting (`High HTTP 5xx Error Rate (>5%)`)
Configured in [`monitoring/grafana-alert-rule.yaml`](monitoring/grafana-alert-rule.yaml):
- **Evaluation interval:** `1m` (`for: 2m`, i.e., 2 consecutive minutes)
- **Error Rate Expression (`A`):**
  ```promql
  (
    (sum(rate(http_requests_total{status_code=~"5.."}[5m])) or vector(0))
    /
    clamp_min(sum(rate(http_requests_total[5m])), 0.001)
  ) * 100
  ```
- **Minimum Traffic Guard (`B` & `E`):** `sum(rate(http_requests_total[5m]))` with condition `$C > 5 && $D >= 0.05`. Requiring total request rate `>= 0.05 req/s` prevents false-positive alerts during zero-traffic or very low-traffic periods, and `or vector(0)` ensures normal traffic with zero 5xx errors evaluates cleanly to `0%` instead of `NoData`.
- **Controlled Verification:** Sending invalid `POST /api/books` payloads (`price: "not-a-number"`) triggered PostgreSQL parse errors returning HTTP `500`, raising the 5xx error rate to `25.72%` at `0.287 req/s`. Grafana transitioned the rule from `Normal` → `Pending` → `Firing` (`Alerting`) after 2 consecutive minutes.

---

## Pull Request Description Template
```markdown
- **Name:** Navishka
- **University Roll Number:** 123
- **Forked Repository:** https://github.com/N4Navi/SSED-ESE-Set-A
- **Docker Hub Images:** `navishka1/bookstore-backend:1.0.0`, `navishka1/bookstore-frontend:1.0.0`
- **Deployment Details:** Deployed on Docker Desktop Kubernetes (`bookstore` and `monitoring` namespaces) with `kubectl port-forward` URLs: Bookstore Frontend (`http://localhost:8080`), Prometheus (`http://localhost:9090`), Grafana (`http://localhost:3000`).
- **Summary of Completed Tasks:**
  - Containerized backend (optimized Alpine Node.js image) and frontend (multi-stage Vite + Nginx build) and pushed both images to Docker Hub.
  - Created Kubernetes manifests (`Namespace`, `ConfigMap`, `Secret`, `PVC`, `Deployments`, `ClusterIP`/`NodePort` `Services`, `Ingress`, `HPA`) with resource limits, `/health` probes, and Service DNS (`postgres.bookstore.svc.cluster.local`).
  - Deployed Prometheus, `kube-state-metrics`, and Grafana with auto-provisioned datasource, `Online Bookstore Monitoring` dashboard JSON, and the `High HTTP 5xx Error Rate (>5%)` alert rule with minimum-traffic guard, verified through live firing.
```
