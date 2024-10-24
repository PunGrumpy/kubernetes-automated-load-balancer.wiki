# 🚀 Getting Started

## 📋 Prerequisites

### 🛠️ Required Tools

- 🐋 Docker
- ☸️ Kubernetes CLI (kubectl)
- 📦 Helm
- 🏗️ OpenTofu/Terraform
- 🔑 SSH key pair

### 👤 Required Accounts

- 🐱 GitHub account
- ☁️ Cloudflare account
- 🐳 Docker Hub account (optional)

### 💻 System Requirements

- 🔲 CPU: 2 cores minimum
- 💾 RAM: 8GB minimum
- 💿 Storage: 50GB minimum
- 🐧 Ubuntu 20.04 or later

## ⚡ Quick Start

### 1️⃣ Clone Repository

```bash
git clone https://github.com/PunGrumpy/kubernetes-auto-loadbalancer.git
cd k8s-auto-loadbalancer
```

### 2️⃣ Configure Infrastructure

#### 🔧 Set up environment variables

```bash
# Create .env file
cat << EOF > .env
export TF_VAR_server_ip="your-server-ip"
export TF_VAR_ssh_user="your-ssh-user"
export TF_VAR_cloudflare_email="your-cloudflare-email"
export TF_VAR_cloudflare_api_key="your-cloudflare-api-key"
export TF_VAR_argocd_domain="argocd.yourdomain.com"
export TF_VAR_grafana_domain="grafana.yourdomain.com"
EOF

# Load variables
source .env
```

#### 🏗️ Deploy infrastructure

```bash
tofu init
tofu plan
tofu apply
```

### 3️⃣ Access Services

#### 🔧 Set up kubectl

```bash
mkdir -p ~/.kube
scp ${TF_VAR_ssh_user}@${TF_VAR_server_ip}:/etc/rancher/k3s/k3s.yaml ~/.kube/config
kubectl cluster-info
```

#### 🚀 Access ArgoCD

```bash
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
echo "ArgoCD URL: https://${TF_VAR_argocd_domain}"
```

## 👣 Next Steps

1. 🔧 Review [Configuration Guide](./Infrastructure-as-Code#%EF%B8%8F-configuration-reference)
2. 📊 Set up [Monitoring](./Deployment#-monitoring-setup)
3. 🔒 Configure [Security](./Deployment#security)
