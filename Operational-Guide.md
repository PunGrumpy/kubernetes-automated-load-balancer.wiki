# 📋 Day-to-Day Operations

## System Access

```bash
# Access Kubernetes cluster
export KUBECONFIG=~/.kube/config

# Verify cluster status
kubectl cluster-info
kubectl get nodes
```

## Deployment Process

```bash
# Check ArgoCD sync status
argocd app list
argocd app sync <app-name>

# Monitor deployments
kubectl get deployments -A
kubectl describe deployment <deployment-name>
```

## Monitoring & Alerting

- Access Grafana dashboards
- Review Prometheus metrics
- Check alert configurations
- Analyze Loki logs

# 🔄 Routine Tasks

## Daily Checks

- [ ] Review system metrics
- [ ] Check pod health
- [ ] Verify backup status
- [ ] Monitor alert dashboard

## Weekly Tasks

- [ ] Review performance trends
- [ ] Check resource utilization
- [ ] Audit access logs
- [ ] Update documentation

## Monthly Tasks

- [ ] Security patches
- [ ] Capacity planning
- [ ] Backup testing
- [ ] Documentation review
