# Kubernetes Deployment Plan — Python REST API

## Directory Structure

```
devops/
  docker/
    Dockerfile              # Multi-stage build, non-root user
    .dockerignore
  k8s/
    base/                   # Environment-agnostic manifests
      namespace.yaml
      api/
        serviceaccount.yaml
        configmap.yaml      # Non-sensitive config
        secret.yaml         # Credential template (replace values!)
        deployment.yaml     # API pods, probes, resource limits
        service.yaml        # ClusterIP service
        hpa.yaml            # HorizontalPodAutoscaler (2–20 replicas)
        pdb.yaml            # PodDisruptionBudget (minAvailable: 1)
        network-policy.yaml # Zero-trust pod networking
      postgres/
        secret.yaml         # Postgres credentials template
        statefulset.yaml    # Postgres with PVC
        service.yaml        # Headless service for stable DNS
      ingress/
        cert-issuer.yaml    # cert-manager ClusterIssuer (Let's Encrypt)
        ingress.yaml        # NGINX Ingress + TLS
      kustomization.yaml
    overlays/
      staging/              # Patches: lower limits, 1 replica
        kustomization.yaml
      production/           # Patches: higher limits, 3 replicas baseline
        kustomization.yaml
    monitoring/
      service-monitor.yaml  # Prometheus scrape config
      alerts.yaml           # PrometheusRules (error rate, latency, HPA)
```

## Prerequisites

```bash
# 1. Ingress controller
helm upgrade --install ingress-nginx ingress-nginx/ingress-nginx \
  --namespace ingress-nginx --create-namespace

# 2. cert-manager (TLS automation)
helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager --create-namespace --set crds.enabled=true

# 3. Monitoring stack
helm install kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  --namespace monitoring --create-namespace
```

## Deploy

```bash
# Staging
kubectl apply -k k8s/overlays/staging

# Production
kubectl apply -k k8s/overlays/production

# Monitoring
kubectl apply -f k8s/monitoring/
```

## Secrets Management

**Do not use the placeholder secrets in production.**
Choose one of:

| Option | Command |
|---|---|
| Sealed Secrets | `kubeseal --format yaml < secret.yaml > sealed-secret.yaml` |
| External Secrets | Install `external-secrets` operator, point to AWS/GCP/Vault |
| Vault Agent | Deploy HashiCorp Vault, use sidecar injector |

## Image Tagging

Always tag images with the Git SHA — never use `:latest` in production:

```bash
docker build -t ghcr.io/org/api:$(git rev-parse --short HEAD) -f docker/Dockerfile .
docker push ghcr.io/org/api:$(git rev-parse --short HEAD)
```

Then patch the Deployment image in CI:

```bash
kubectl set image deployment/api api=ghcr.io/org/api:$(git rev-parse --short HEAD) \
  -n api-production
```

## Scaling

The HPA automatically scales between 2 and 20 replicas based on:
- CPU utilization > 60%
- Memory utilization > 70%

Scale-down is intentionally slow (5 min stabilization window) to avoid flapping.
