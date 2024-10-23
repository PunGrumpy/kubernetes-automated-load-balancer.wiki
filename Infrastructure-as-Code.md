# 🌍 Infrastructure as Code

## 📁 Project Structure

```
.
├── main.tf
├── modules
│  ├── helm_releases
│  │  ├── main.tf
│  │  ├── outputs.tf
│  │  ├── values
│  │  │  ├── argocd.yml
│  │  │  ├── grafana.yml
│  │  │  ├── prometheus.yml
│  │  │  └── traefik.yml
│  │  └── variables.tf
│  ├── ingress_routes
│  │  ├── main.tf
│  │  ├── outputs.tf
│  │  ├── templates
│  │  │  └── ingress-route.yml
│  │  └── variables.tf
│  └── k3s
│     ├── main.tf
│     ├── outputs.tf
│     └── variables.tf
├── outputs.tf
├── provides.tf
├── README.md
├── scripts
│  ├── install_docker.sh
│  └── install_k3s.sh
├── tofu.auto.tfvars.example
└── variables.tf
```

## 🧩 Module Details

### 🔧 K3s Module

```hcl
module "k3s" {
  source          = "./modules/k3s"
  server_ip       = var.server_ip
  ssh_user        = var.ssh_user
  ssh_private_key = var.ssh_private_key
}
```

### 📦 Helm Releases Module

```hcl
module "helm_releases" {
  source             = "./modules/helm_releases"
  depends_on         = [module.k3s]
  cloudflare_email   = var.cloudflare_email
  cloudflare_api_key = var.cloudflare_api_key
}
```

### 🌐 Ingress Routes Module

```hcl
module "ingress_routes" {
  source         = "./modules/ingress_routes"
  depends_on     = [module.helm_releases]
  argocd_domain  = var.argocd_domain
  grafana_domain = var.grafana_domain
}
```

## 🚀 Deployment Steps

### 1️⃣ Initialize

```bash
tofu init
```

### 2️⃣ Plan Changes

```bash
tofu plan
```

### 3️⃣ Apply Configuration

```bash
tofu apply
```

## ⚙️ Configuration Reference

### Required Variables

| Variable           | Description        |
| ------------------ | ------------------ |
| server_ip          | Server IP address  |
| ssh_user           | SSH username       |
| cloudflare_email   | Cloudflare email   |
| cloudflare_api_key | Cloudflare API key |

### Outputs

| Output      | Description           |
| ----------- | --------------------- |
| argocd_url  | ArgoCD server URL     |
| grafana_url | Grafana dashboard URL |

## 🔍 Troubleshooting Guide

### Common Issues

1. **Provider Initialization**

```bash
tofu init -upgrade
```

2. **State Issues**

```bash
tofu refresh
```

3. **Authentication**

```bash
# Check credentials
env | grep TF_VAR
```
