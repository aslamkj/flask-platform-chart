# flask-platform-chart

Helm chart and GitOps manifests for deploying flask-platform-app and Redis on Kubernetes.

## Overview

Application code lives in aslamkj/flask-platform-app. GitHub Actions builds SHA-tagged images, pushes them to GHCR (ghcr.io/aslamkj/flask-platform-app:sha-<commit>), and opens a pull request here to update the image tag. Argo CD watches this repository (values-dev.yaml) and syncs changes into the flask-dev namespace with prune and selfHeal enabled.

Flow: flask-platform-app (GitHub Actions) -> GHCR image -> PR updating image tag -> flask-platform-chart -> Argo CD -> flask-dev namespace (flask-platform on port 8080 + redis 7.4-alpine).

## Repository Layout

- Chart.yaml: Helm chart metadata
- values.yaml: Default configuration (ClusterIP service on port 80 forwarding to targetPort 8080)
- values-dev.yaml: Dev environment overrides for image tag, resource limits, and Flask config
- templates/: Kubernetes manifests for ConfigMap, Secret, Service, Deployment, and Redis

## Setup and Commands

Prerequisites: Kubernetes cluster (Docker Desktop), kubectl, helm, Argo CD in argocd, and kube-prometheus-stack in monitoring.

Render manifests locally:
helm template flask-dev . -f values-dev.yaml -n flask-dev

Check Argo CD and workload status:
kubectl get application flask-dev -n argocd
kubectl get deploy,svc,pods -n flask-dev

## Health Probes and Monitoring

- Liveness: GET /healthz on port 8080
- Readiness: GET /readyz on port 8080 (checks Redis connectivity; returns 503 when Redis is unavailable)
- Metrics: GET /metrics on port 8080 (scraped via Prometheus ServiceMonitor, exposing flask_platform_redis_ready and flask_http_request_*)

### Dependency Failure Drill

Scaled Redis down to 0 replicas to verify dependency handling:
kubectl scale deployment flask-dev-flask-platform-redis -n flask-dev --replicas=0

The Flask pod stayed Running while /readyz returned 503 and took the pod out of service endpoints until Redis was scaled back to 1.