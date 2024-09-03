# 🏛️ Kubernetes Automated Load Balancer Architecture

This document describes the architecture of our Kubernetes Automated Load Balancer project, which aims to provide a scalable, secure, and automated system for managing and balancing traffic to our applications.

## 🖼️ Architecture Diagram

```mermaid
graph TD
    subgraph External["External"]
        Dev["Developers"]
        GitRepo["Git Repository"]
        GHA["GitHub Actions"]
        Users["Users"]
        LE["Let's Encrypt"]
        CF["Cloudflare"]
    end

    subgraph K8s["Kubernetes Cluster"]
        subgraph Deployment["Deployment"]
            ArgoCD["ArgoCD"]
            Helm["Helm"]
        end

        subgraph SecretManagement["Secret Management"]
            Vault["HashiCorp Vault"]
        end

        subgraph ProxyManagement["Proxy Management"]
            Traefik["Traefik Proxy"]
        end

        subgraph Apps["Applications"]
            App1["App 1"]
            App2["App 2"]
            App3["App 3"]
        end

        subgraph Monitoring["Monitoring and Logging"]
            Loki["Grafana Loki"]
            Prometheus["Prometheus"]
            Grafana["Grafana"]
        end
    end

    Dev -->|"Push changes"| GitRepo
    GitRepo -->|"CI/CD"| GHA
    GHA -->|"Customize"| ArgoCD
    ArgoCD -->|"Deploy"| Apps
    Helm --> Apps

    Users -->|"External Traffic"| Traefik
    Traefik -->|"Route"| Apps
    Traefik <-->|"Certificates"| LE
    Traefik <-->|"DNS Challenge"| CF

    Vault -->|"Provide Secret"| Traefik

    Apps -->|"Logs"| Loki
    Apps -->|"Metrics"| Prometheus
    Loki --> Grafana
    Prometheus --> Grafana

    classDef default fill:#f9f9f9,stroke:#333,stroke-width:1px;
    classDef k8s fill:#e6f3ff,stroke:#333,stroke-width:1px;
    classDef deployment fill:#fce4ec,stroke:#333,stroke-width:1px;
    classDef secret fill:#fff9c4,stroke:#333,stroke-width:1px;
    classDef proxy fill:#e8f5e9,stroke:#333,stroke-width:1px;
    classDef apps fill:#f5f5f5,stroke:#333,stroke-width:1px;
    classDef monitoring fill:#fff3e0,stroke:#333,stroke-width:1px;
    
    class K8s k8s;
    class Deployment,ArgoCD,Helm deployment;
    class SecretManagement,Vault secret;
    class ProxyManagement,Traefik proxy;
    class Apps,App1,App2,App3 apps;
    class Monitoring,Loki,Prometheus,Grafana monitoring;
```

## 🧩 Components

### 🌐 External Components

1. 👩‍💻 **Developers**: Push code changes and configurations to the Git repository.
2. 📁 **Git Repository**: Stores all code and configuration files for the project.
3. 🔄 **GitHub Actions**: Handles CI/CD pipelines, testing, and preparation for deployment.
4. 👥 **Users**: End-users accessing the applications.
5. 🔒 **Let's Encrypt**: Provides SSL/TLS certificates for secure communications.
6. ☁️ **Cloudflare**: Manages DNS and facilitates DNS challenges for certificate issuance.

### ☸️ Kubernetes Cluster Components

#### 🚢 Deployment

- 🚀 **ArgoCD**: Implements GitOps-based deployment, ensuring the cluster state matches the desired state defined in the Git repository.
- ⚓ **Helm**: Manages Kubernetes packages (charts) for easier application deployment and management.

#### 🔐 Secret Management

- 🔑 **HashiCorp Vault**: Securely stores and manages sensitive information such as API keys, passwords, and certificates.

#### 🚦 Proxy Management

- 🔀 **Traefik Proxy**: Acts as an ingress controller and load balancer, routing external traffic to the appropriate services within the cluster.

#### 💻 Applications

- Multiple applications (e.g., App 1, App 2, App 3) deployed within the cluster, representing our services.

#### 📊 Monitoring and Logging

- 📚 **Grafana Loki**: Aggregates and processes logs from all applications and services.
- 📈 **Prometheus**: Collects and stores metrics from the cluster and applications.
- 📉 **Grafana**: Visualizes logs and metrics through customizable dashboards.