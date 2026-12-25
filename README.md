# Percona XtraDB Cluster (PXC) & PMM Orchestration Stack

This repository provides an enterprise-ready, fully automated orchestration blueprint for deploying a highly available **Percona XtraDB Cluster (PXC 8.0)**, managed by **ProxySQL** with intelligent Read/Write splitting, monitored via **Percona Monitoring and Management (PMM)**, and automatically kept up to date using **Watchtower**.

## 🏗️ Architecture Blueprint

```
                 [ Client Application ]
                           │
                           ▼
                 [ ProxySQL (Port 6033) ]
                 ├── Query Rules (R/W Split)
                 └── Health Checks
                           │
         ┌─────────────────┼─────────────────┐
         ▼                 ▼                 ▼
   [ PXC Node 1 ]    [ PXC Node 2 ]    [ PXC Node 3 ]
   (Galera Multi-Master Synchronous Replication)
         │                 │                 │
         └─────────────────┼─────────────────┘
                           ▼
             [ PMM Client / PMM Server ]
```

## 📂 Repository Components

- **Docker Compose (`docker-compose.yml`)**: Perfect for localized development, staging emulation, and integration testing.
- **Ansible Automation (`ansible/`)**: Bare-metal, VM, or hybrid cloud multi-node deployment with integrated **Percona XtraBackup** automated cron configurations.
- **Kubernetes Manifests (`kubernetes/`)**: Production-grade orchestration using StatefulSets, anti-affinity guarantees, and persistent cloud storage volume mounts.

## 🚀 Quick Start (Docker Compose)

### 1. Provision the Environment
```bash
docker compose up -d
```

### 2. Verify ProxySQL Routing
Connect to the ProxySQL data port using the configured application credentials:
```bash
mysql -h 127.0.0.1 -P 6033 -u app_user -papp_password -e "SELECT @@wsrep_node_name;"
```

---
*Maintained with professional DevOps benchmarks for highly scalable relational database architectures.*
