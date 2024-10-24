# 📦 Deployment

## 🚀 Deployment Process

You can deploy the infrastructure using the following steps:

```bash
# Initialize Terraform
tofu init

# Deploy infrastructure
tofu apply
```

## 📊 Monitoring Setup

### Prometheus Configuration

> [!NOTE]
> Prometheus is configured in [Prometheus Value](https://github.com/PunGrumpy/kubernetes-automated-load-balancer/blob/setup/server/modules/helm_releases/values/prometheus.yml)

### Grafana Setup

> [!NOTE]
> Grafana is configured in [Grafana Value](https://github.com/PunGrumpy/kubernetes-automated-load-balancer/blob/setup/server/modules/helm_releases/values/grafana.yml)

## 🔄 Updates and Rollbacks

### Update Process

1. Update configuration in Git
2. ArgoCD detects changes
3. Automatic deployment
4. Verify health status

### Rollback Procedure

```bash
# View history
kubectl rollout history -n <namespace> deployment/<deployment-name>

# Rollback to previous version
kubectl rollout undo -n <namespace> deployment/<deployment-name>
```

## 🔍 Validation Steps

### Infrastructure Check

```bash
kubectl get nodes
kubectl get pods -A
```

### Service Check

```bash
kubectl get svc -A
kubectl get ingressroute -A
```

### Monitoring Check

```bash
kubectl -n monitoring get pods
kubectl -n monitoring get svc
```
