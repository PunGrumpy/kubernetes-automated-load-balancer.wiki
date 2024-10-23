# 📦 Deployment

## 🚀 Deployment Process

### 1️⃣ Infrastructure Setup

```bash
# Initialize Terraform
tofu init

# Deploy infrastructure
tofu apply
```

### 2️⃣ Core Components

```bash
# Install ArgoCD
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Configure Helm repositories
helm repo add traefik https://helm.traefik.io/traefik
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
```

### 3️⃣ Application Deployment

```bash
# Deploy Traefik
helm install traefik traefik/traefik -f helm/values.yaml

# Deploy monitoring stack
helm install prometheus prometheus-community/kube-prometheus-stack
```

## 📊 Monitoring Setup

### Prometheus Configuration

```yaml
prometheus:
  alertmanager:
    enabled: true
  server:
    retention: 15d
```

### Grafana Setup

```yaml
grafana:
  persistence:
    enabled: true
  dashboards:
    default: true
```

## 🔒 Security Configuration

### SSL/TLS Setup

```yaml
traefik:
  ssl:
    enabled: true
    certResolver: cloudflare
```

### Network Policies

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: default-deny
spec:
  podSelector: {}
  policyTypes:
    - Ingress
    - Egress
```

## 🔄 Updates and Rollbacks

### Update Process

1. Update configuration in Git
2. ArgoCD detects changes
3. Automatic deployment
4. Verify health status

### Rollback Procedure

```bash
# View history
kubectl rollout history deployment/app-name

# Rollback to previous version
kubectl rollout undo deployment/app-name
```

## 🔍 Validation Steps

### Infrastructure Check

```bash
kubectl get nodes
kubectl get pods -A
```

### Service Check

```bash
kubectl get svc
kubectl get ingressroute
```

### Monitoring Check

```bash
kubectl -n monitoring get pods
kubectl -n monitoring get svc
```
