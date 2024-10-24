# 🔍 Common Issues

## 🔃 Load Balancer Issues

- Check Traefik logs
- Verify IngressRoute configuration
- Validate SSL certificates
- Check DNS records

## 🚀 Deployment Issues

- ArgoCD sync status
- Kubernetes events
- Container logs
- Resource constraints

## 📊 Monitoring Issues

- Prometheus targets
- Grafana datasources
- Alert manager configuration
- Log aggregation

# ⚡ Quick Solutions

| Issue             | Solution                                           |
| ----------------- | -------------------------------------------------- |
| Pod crash         | `kubectl describe pod <pod-name>`                  |
| Network issues    | `kubectl get events --field-selector type=Warning` |
| Resource pressure | `kubectl top nodes`                                |
| Sync failures     | `argocd app sync <app-name> --force`               |
