# Prometheus Grafana Monitoring Stack

Production Kubernetes monitoring stack deployed via Helm — **kube-prometheus-stack** with Grafana dashboards, Loki for log aggregation, and custom alerting rules. Includes cost-optimized Prometheus configuration that reduced monitoring costs by **85%** while retaining full cluster health visibility.

---

## Problem Statement

Default Prometheus installations on GKE scrape everything — 11 component types generating thousands of time series, most of which are never queried. Combined with Google Managed Prometheus pricing per metric ingested, this creates unnecessary monitoring costs. Need a tuned monitoring stack that provides actionable cluster health visibility without paying for unused metrics.

## Solution

Deployed and optimized a full observability stack:
- **Prometheus** — Tuned scrape targets to system-only metrics (node, kubelet, kube-state-metrics)
- **Grafana** — Custom dashboards for cluster health, pod resources, and cost tracking
- **Loki + Promtail** — Centralized log aggregation with GCS backend
- **Alerting** — PagerDuty/Slack alerts for node pressure, pod crashes, and disk usage

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    GKE Cluster                              │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                 Monitoring Namespace                  │   │
│  │                                                       │   │
│  │  ┌──────────────┐  ┌──────────┐  ┌───────────────┐  │   │
│  │  │  Prometheus   │  │  Grafana │  │ Alertmanager  │  │   │
│  │  │  (Tuned)      │  │          │  │               │  │   │
│  │  │  Scrape:      │←─┤ Dashboard│  │  → Slack      │  │   │
│  │  │  - kubelet    │  │  Queries │  │  → PagerDuty  │  │   │
│  │  │  - node-exp   │  │          │  │               │  │   │
│  │  │  - kube-state │  │          │  │               │  │   │
│  │  └──────┬───────┘  └──────────┘  └───────────────┘  │   │
│  │         │                                             │   │
│  │  ┌──────▼────────────────────────────────────────┐   │   │
│  │  │            ServiceMonitors                     │   │   │
│  │  │  ┌──────┐ ┌────────┐ ┌──────────────────┐    │   │   │
│  │  │  │ Node │ │Kubelet │ │ Kube-State-Metrics│    │   │   │
│  │  │  └──────┘ └────────┘ └──────────────────┘    │   │   │
│  │  └────────────────────────────────────────────────┘   │   │
│  └───────────────────────────────────────────────────────┘   │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │                  Loki Namespace                       │   │
│  │                                                       │   │
│  │  ┌──────────┐    ┌───────────┐    ┌───────────────┐  │   │
│  │  │ Promtail │ →  │   Loki    │ →  │  GCS Bucket   │  │   │
│  │  │ (DaemonSet│    │ (Single-  │    │  (Log Store)  │  │   │
│  │  │  all nodes│    │  Binary)  │    │               │  │   │
│  │  └──────────┘    └───────────┘    └───────────────┘  │   │
│  └───────────────────────────────────────────────────────┘   │
└─────────────────────────────────────────────────────────────┘
```

---

## Repository Structure

```
prometheus-grafana-monitoring/
├── helm-values/
│   ├── kube-prometheus-stack.yaml        # Prometheus + Grafana values
│   ├── loki-stack.yaml                   # Loki + Promtail values
│   └── alertmanager.yaml                 # Alerting routes + receivers
├── dashboards/
│   ├── cluster-overview.json             # Node CPU/memory/disk
│   ├── pod-resources.json                # Per-pod resource usage
│   ├── cost-tracking.json                # Resource cost estimation
│   ├── ingress-traffic.json              # NGINX ingress metrics
│   └── database-health.json             # PostgreSQL metrics
├── alerting-rules/
│   ├── node-alerts.yaml                  # Node pressure, disk full
│   ├── pod-alerts.yaml                   # CrashLoopBackOff, OOMKill
│   ├── deployment-alerts.yaml            # Replica mismatch, failed rollout
│   └── custom-alerts.yaml               # App-specific alerts
├── docs/
│   ├── cost-optimization.md              # How we reduced monitoring cost 85%
│   ├── scrape-target-audit.md            # Which targets to keep/remove
│   └── grafana-setup.md                  # Dashboard import guide
├── scripts/
│   ├── install.sh                        # Helm install monitoring stack
│   ├── export-dashboards.sh              # Export Grafana dashboards
│   └── metric-cardinality-check.sh       # Find high-cardinality metrics
├── Makefile
└── README.md
```

---

## Key Features

### Cost-Optimized Prometheus

| Metric | Before | After |
|---|---|---|
| Scrape targets | 11 component types | 3 (system-only) |
| Active time series | ~50,000 | ~8,000 |
| Monitoring cost | $X/month | 85% reduction |
| Cluster visibility | Full (unused) | Full (actionable) |

**What we kept:** node-exporter, kubelet, kube-state-metrics  
**What we removed:** apiserver, controller-manager, etcd, scheduler, coredns, proxy (metrics not used in any dashboard or alert)

### Grafana Dashboards

- **Cluster Overview** — Node count, CPU/memory utilization, pod counts, disk IOPS
- **Pod Resources** — Per-namespace resource usage vs requests vs limits
- **Cost Tracking** — Estimated cost per namespace based on resource consumption
- **Ingress Traffic** — Request rate, latency percentiles, error rates per host
- **Database Health** — PostgreSQL connections, query duration, replication lag

### Log Aggregation (Loki)

- **Promtail DaemonSet** — Collects logs from all nodes
- **Loki Single-Binary** — Lightweight deployment for small-medium clusters
- **GCS Backend** — Durable log storage in Google Cloud Storage bucket
- **1GB PVC** — Local index cache for fast queries

### Alerting

```yaml
# Example: Pod CrashLoopBackOff Alert
- alert: PodCrashLoopBackOff
  expr: rate(kube_pod_container_status_restarts_total[15m]) > 0
  for: 5m
  labels:
    severity: warning
  annotations:
    summary: "Pod {{ $labels.pod }} is crash-looping"
    description: "Pod {{ $labels.pod }} in namespace {{ $labels.namespace }} has been restarting."
```

---

## Tech Stack

| Component | Technology | Version |
|---|---|---|
| **Metrics** | kube-prometheus-stack | v77.12.0 |
| **Dashboards** | Grafana | Bundled |
| **Logging** | Loki + Promtail | v6.24.0 / v6.16.6 |
| **Alerting** | Alertmanager | Bundled |
| **Deployment** | Helm v3 | |
| **Storage** | GCS (logs), PVC (index) | |
| **Platform** | GKE | |

---

## Quick Start

```bash
# Add Helm repos
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo add grafana https://grafana.github.io/helm-charts

# Install kube-prometheus-stack
helm install monitoring prometheus-community/kube-prometheus-stack \
  -n monitoring --create-namespace \
  -f helm-values/kube-prometheus-stack.yaml

# Install Loki stack
helm install loki grafana/loki-stack \
  -n loki --create-namespace \
  -f helm-values/loki-stack.yaml

# Import dashboards
kubectl apply -f dashboards/
```

---

## Screenshots (Suggested)

- Grafana: Cluster overview dashboard with node utilization
- Grafana: Pod resource usage dashboard
- Alertmanager: Alert routing configuration
- Loki: Log query interface in Grafana Explore
- Before/after metric cardinality comparison

---

## Author

**Sanket Raut** — DevOps Engineer  
[LinkedIn](https://linkedin.com/in/sanket-raut) · [Email](mailto:sanketraut.cloud@gmail.com)
