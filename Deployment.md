# 🚀 Kubernetes Automated Load Balancer Deployment

## ⛪ Project Structure

Helm structure is as follows:

```sh
.
helm/
├── Chart.yaml
├── values.yaml
├── templates/
│   ├── _helpers.tpl
│   ├── deployment.yaml
│   ├── service.yaml
│   ├── ingressroute.yaml
│   ├── hpa.yaml
│   ├── configmap.yaml
│   ├── NOTES.txt
│   └── serviceaccount.yaml
└── .helmignore
```

## 💪 Components

### 1. Deployment ([`deployment.yaml`](helm/templates/deployment.yaml))

- Configure Pods and Containers
- Use Rolling Update strategy
- Determine Readiness and Liveness probes

### 2. Service ([`service.yaml`](helm/templates/service.yaml))

- Configure ClusterIP service for access within the cluster

### 3. IngressRoute ([`ingressroute.yaml`](helm/templates/ingressroute.yaml))

- Use Traefik IngressRoute CRD for traffic management

### 4. Horizontal Pod Autoscaler ([`hpa.yaml`](helm/templates/hpa.yaml))

- Automatically scale the number of Pods based on CPU utilization

## 📃 Usage

1. Edit `values.yaml` to configure the deployment
2. Install the Helm chart:

```sh
helm install kalb ./helm
```

3. Upgrade the Helm chart:

```sh
helm upgrade kalb ./helm
```

## 🧪 Testing

1. Test the **Rolling Update** strategy:

- Change the image tag in `values.yaml`
- Upgrade the Helm chart
- Check the Pods status `kubectl get pods -w`

2. Test the **Autoscaling** feature:

- Create a load test tool (e.g. [`hey`](https://github.com/rakyll/hey), [`ab`](https://httpd.apache.org/docs/2.4/programs/ab.html), [`vegeta`](https://github.com/tsenart/vegeta))
- Check the HPA status `kubectl get hpa -w`

3. Test the **IngressRoute**:

- Access the application using the IngressRoute URL

## 💻 Monitoring

- Use Prometheus for store metrics
- Use Grafana for visualize metrics
- Create dashboards for monitoring

## 📚 References

- [Helm Documentation](https://helm.sh/docs/)
- [Horizontal Pod Autoscaler](https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/)
- [Kubernetes Ingress](https://kubernetes.io/docs/concepts/services-networking/ingress/)
- [Kubernetes Service](https://kubernetes.io/docs/concepts/services-networking/service/)
- [Kubernetes Deployment](https://kubernetes.io/docs/concepts/workloads/controllers/deployment/)
- [Traefik IngressRoute](https://doc.traefik.io/traefik/routing/providers/kubernetes-crd/)
- [Grafana Dashboards](https://grafana.com/grafana/dashboards)
- [Prometheus Metrics](https://prometheus.io/docs/prometheus/latest/querying/basics/)
