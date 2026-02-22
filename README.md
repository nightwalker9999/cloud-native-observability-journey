# 🚀 Cloud-Native EDA Learning Project
> **Arjun Sharma** | Started: February 2026

A structured learning journey through enterprise-grade observability, event-driven architecture, and cloud-native DevOps — using a real production-quality open source project as the foundation.

---

## 📌 Project Reference
**Base Repo:** https://github.com/sloweyyy/cloud-native-ecommerce-platform
**My Fork:** *(add your fork URL here after forking)*
**Goal:** Learn → Operate → Break → Extend with Agentic AI

---

## 🧱 The Stack

| Layer | Technology | Purpose |
|---|---|---|
| **EDA / Messaging** | RabbitMQ + MassTransit | Async event bus between services |
| **API Gateway** | Ocelot | Single entry point, routing, auth |
| **Microservices** | .NET 8 (4 services) | Catalog, Basket, Discount, Ordering |
| **Databases** | MongoDB, Redis, PostgreSQL, SQL Server | Per-service data stores |
| **Logs** | Serilog → Elasticsearch → Kibana | Centralized log aggregation |
| **Metrics** | Prometheus + Grafana | Dashboards, alerting |
| **Tracing** | Jaeger + Istio/Envoy | Distributed trace correlation |
| **Service Mesh** | Istio + Kiali | Traffic topology, mTLS |
| **Orchestration** | Kubernetes (Minikube locally) | Container orchestration |
| **Packaging** | Helm (14 charts) | K8s deployment management |
| **Frontend** | React/Nx Microfrontends | 5 independent MFEs |

---

## 💻 My Environment

| Tool | Version |
|---|---|
| macOS | Apple Silicon (arm64 / M-series) |
| Docker | 29.2.0 |
| Docker Compose | v5.0.2 |
| kubectl | v1.34.1 |
| Minikube | v1.38.1 |
| Helm | v4.1.1 |
| Git | 2.51.0 |

---

## 🗺️ Learning Roadmap (8 Weeks @ 1-2 hrs/day)

| Phase | Week | Focus | Status |
|---|---|---|---|
| 1 | Week 1 | Setup & Orientation — get full stack running | 🔄 In Progress |
| 2 | Week 2 | EDA & RabbitMQ — trace events end to end | ⬜ Not Started |
| 3 | Week 3 | ELK Stack — centralized logging & Kibana dashboards | ⬜ Not Started |
| 4 | Week 4 | Prometheus + Grafana — metrics, PromQL, alerting | ⬜ Not Started |
| 5 | Week 5 | Jaeger + Tracing — distributed trace analysis | ⬜ Not Started |
| 6 | Week 6-7 | Ops Simulation — chaos, k6 load tests, incidents | ⬜ Not Started |
| 7 | Week 8 | Portfolio Polish + Advanced Extensions | ⬜ Not Started |

---

## 📅 Progress Journal

### Session 1 — Feb 22, 2026
**Goal:** Environment setup, install prerequisites

**What we did:**
- Decided on base project: `sloweyyy/cloud-native-ecommerce-platform`
- Confirmed existing tools: Docker 29.2, Docker Compose v5, kubectl v1.34, git 2.51
- Installed missing tools via Homebrew: `minikube v1.38.1`, `helm v4.1.1`
- Confirmed machine: Apple Silicon (arm64) — important for image compatibility

**Key decisions made:**
- Follow the project exactly as-is first (using `deploy.sh` + Minikube as intended)
- After completing all phases, extend with Agentic AI for log analysis
- Using Docker Compose path initially, will graduate to Minikube for K8s simulation

**Blockers / Notes:**
- Machine is arm64 — need `--driver=docker` flag for Minikube on Apple Silicon
- Some .NET images are `linux/amd64` and may need emulation flags

**Next session:**
- Clone the repo
- Start Minikube with correct arm64 flags
- Run `./deploy.sh` and get all services healthy

---

## 🔧 Key Commands Reference

### Minikube (arm64 Mac)
```bash
# Start with Docker driver (best for Apple Silicon)
minikube start --driver=docker --cpus=4 --memory=8192 --disk-size=30g

# Check status
minikube status
kubectl get nodes
kubectl get pods -A

# Access services
minikube tunnel          # Run in separate terminal for LoadBalancer access
./access-services.sh     # Project's built-in access script

# Teardown
minikube stop
minikube delete
```

### Deploy & Cleanup
```bash
git clone https://github.com/sloweyyy/cloud-native-ecommerce-platform.git
cd cloud-native-ecommerce-platform
cp .env.example .env

chmod +x deploy.sh
./deploy.sh              # Full stack deploy via Helm on Minikube

chmod +x cleanup.sh
./cleanup.sh             # Tear everything down cleanly
```

### Observability URLs (once running)
```
Grafana      → localhost:3000   (admin/admin)
Kibana       → localhost:5601
Prometheus   → localhost:9090
Jaeger       → localhost:16686
RabbitMQ     → localhost:15672  (guest/guest)
Kiali        → localhost:20001
API Gateway  → localhost:8010/swagger
```

### Helm Basics
```bash
helm list                          # See all deployed releases
helm status <release-name>         # Check a specific release
helm rollback <release> <version>  # Roll back a deployment
helm upgrade <release> ./chart     # Upgrade a chart
```

### Kubectl Essentials
```bash
kubectl get pods -A                          # All pods across namespaces
kubectl describe pod <pod-name>              # Debug a pod
kubectl logs <pod-name> -f                   # Stream pod logs
kubectl exec -it <pod-name> -- /bin/sh       # Shell into a pod
kubectl get events --sort-by=.lastTimestamp  # Recent cluster events
```

---

## 🎯 Services Architecture (Quick Reference)

```
Client (React MFEs: 4200-4204)
        ↓
  Ocelot API Gateway (:8010)
        ↓
  ┌─────┬──────┬──────┬────────┐
  │     │      │      │        │
Catalog Basket Discount Ordering
(:8000) (:8001) (:8002) (:8003)
  │     │      │      │
MongoDB Redis  PG   SQL Server
              ↑      ↑
          gRPC    RabbitMQ (EDA)
                  MassTransit
```

**EDA Event Flow:**
```
User checks out basket
  → Basket.API publishes BasketCheckoutEvent
  → RabbitMQ routes to Ordering queue
  → Ordering.API consumes event
  → Creates order in SQL Server
  → Publishes OrderPlacedEvent (future notifications)
```

---

## 🔍 Observability: The 3 Pillars

| Pillar | Tool Chain | What to look for |
|---|---|---|
| **Logs** | Serilog → ES → Kibana | Errors, slow queries, service activity |
| **Metrics** | App → Prometheus → Grafana | Request rate, error rate, latency (RED) |
| **Traces** | Istio → Jaeger → UI | End-to-end request path across services |

**Golden Signals to monitor:**
- **Latency** — how long requests take
- **Traffic** — how many requests per second
- **Errors** — rate of failed requests
- **Saturation** — how full the service is (CPU, memory, queue depth)

---

## 🌱 Open Source Contribution Plan

**Target repo:** https://github.com/bregman-arie/devops-exercises (67k ⭐)

**Plan:** After each learning phase, contribute 3-5 new Q&A entries to the relevant topic file based on real hands-on experience:
- Week 3 → `topics/elasticsearch/` questions from ELK work
- Week 4 → `topics/prometheus/` questions from Grafana/PromQL work
- Week 5 → `topics/kubernetes/` questions from Jaeger/tracing work

---

## 🚀 Future Extensions (Post Phase 7)

- [ ] **Agentic AI for log analysis** — LLM reads Kibana/Elasticsearch logs, identifies anomalies, auto-generates incident reports
- [ ] **AI-powered alerting** — Claude API integration to explain Prometheus alerts in plain English
- [ ] **Chaos engineering** — Automated failure injection + AI-assisted RCA (Root Cause Analysis)
- [ ] **Auto-remediation** — AI agent detects issues and triggers Helm rollbacks automatically
- [ ] **Custom Grafana plugin** — AI-powered dashboard that explains metric spikes

---

## 📚 Resources

- [Project README](https://github.com/sloweyyy/cloud-native-ecommerce-platform)
- [Deployment Guide](https://github.com/sloweyyy/cloud-native-ecommerce-platform/blob/main/DEPLOYMENT-GUIDE.md)
- [Prometheus Docs](https://prometheus.io/docs/)
- [Elastic Stack Docs](https://www.elastic.co/guide/index.html)
- [Jaeger Docs](https://www.jaegertracing.io/docs/)
- [MassTransit + RabbitMQ](https://masstransit.io/documentation/transports/rabbitmq)
- [Minikube on Apple Silicon](https://minikube.sigs.k8s.io/docs/drivers/docker/)
