# 🧑‍💻 Development Environment

## 👷 Local Setup

```bash
# Install required tools
brew install kubectl helm k3d

# Create local cluster
k3d cluster create dev-cluster
```

## 🧪 Testing

```bash
# Load testing
k6 run scripts/load-tests.js
```

## 📦 Code Standards

- Kubernetes best practices
- Infrastructure as Code patterns
- Documentation requirements
