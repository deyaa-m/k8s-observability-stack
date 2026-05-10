# k8s-observability-stack

Helmfile-based full observability stack for Kubernetes. Deploys and configures Prometheus, Grafana, Loki, Jaeger, and OpenTelemetry Collector as a unified platform with multi-environment support.

## Stack

| Component | Chart | Purpose |
|-----------|-------|---------|
| Prometheus + Grafana + AlertManager | `kube-prometheus-stack` | Metrics collection and dashboards |
| Loki + Promtail | `loki-stack` | Log aggregation |
| Jaeger | `jaeger` | Distributed tracing |
| OpenTelemetry Collector | `opentelemetry-collector` | Unified telemetry receiver (traces → Jaeger, metrics → Prometheus, logs → Loki) |

## Prerequisites

```bash
helm plugin install https://github.com/databus23/helm-diff
brew install helmfile   # or: https://github.com/helmfile/helmfile
```

## Deploy

```bash
# staging
helmfile -e staging sync

# production
helmfile -e production sync

# single component
helmfile -e production -l name=kube-prometheus-stack sync
```

## Environment differences

| Setting | Staging | Production |
|---------|---------|------------|
| Prometheus retention | 7 days | 30 days |
| Prometheus storage | 15Gi | 50Gi |
| Loki retention | 7 days | 30 days |
| Loki storage | 5Gi | 20Gi |
| Grafana storage | — | 10Gi |

## OTel pipeline

```
Application (OTLP gRPC/HTTP)
        ↓
OpenTelemetry Collector (DaemonSet)
    ├── traces  → Jaeger Collector (port 4317)
    ├── metrics → Prometheus (port 8889)
    └── logs    → Loki (push API)
```

## Instrumentation

Point your services at the OTel collector on the node:

```yaml
env:
  - name: OTEL_EXPORTER_OTLP_ENDPOINT
    value: "http://$(NODE_IP):4317"
  - name: NODE_IP
    valueFrom:
      fieldRef:
        fieldPath: status.hostIP
```

## Grafana admin password

Set via environment variable before deploying:

```bash
export GRAFANA_ADMIN_PASSWORD="your-secure-password"
helmfile -e production sync
```

## Requirements

| Tool | Version |
|------|---------|
| Helmfile | >= 0.160 |
| Helm | >= 3.10 |
| Kubernetes | >= 1.25 |

## About

This stack reflects the observability platform I built and maintain across a production Kubernetes environment with 40+ services. The OTel-first pipeline — routing traces to Jaeger, metrics to Prometheus, and logs to Loki through a single collector — replaced fragmented per-service instrumentation and became the foundation for incident response and SLO monitoring. Published here as a reference with all environment-specific configuration removed.
