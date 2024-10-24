# 🚀 Getting Started Guide

## 📋 Prerequisites

### 🛠️ Required Tools & Versions

See our [System Overview](./System-Overview#components-overview) for detailed version requirements.

```bash
# Core tools
docker --version      # >= 24.0.7
kubectl version      # >= v1.28.3
helm version         # >= v3.13.2
tofu version        # >= 1.6.0

# Optional but recommended
k9s --version       # For cluster management
kubectx --version   # For context switching
```

[View full installation guide](./Development-Guide#local-setup)

### 💻 System Requirements

See our [System Overview](./System-Overview#components-overview) for detailed requirements.

### 🔑 Required Access

1. GitHub account with repository access
2. Cloudflare account with API access
3. Docker Hub account (optional)
4. Vault access credentials

[View access setup guide](./Operational-Guide#system-access)

## ⚡ Quick Start

```bash
# Clone repository
git clone https://github.com/PunGrumpy/kubernetes-automated-load-balancer.git
cd kubernetes-automated-load-balancer
git checkout setup/server

# Configure environment
cp tofu.auto.tfvars.example tofu.auto.tfvars
```

[View detailed configuration guide](./Infrastructure-as-Code)
