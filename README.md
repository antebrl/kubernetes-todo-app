# Kubernetes Todo Application

A production-ready, cloud-native todo application demonstrating enterprise Kubernetes features including high availability, scalability, security, and GitOps deployment.

## 📋 Table of Contents
- [Architecture Overview](#architecture-overview)
- [Application Stack](#application-stack)
- [Kubernetes Features](#kubernetes-features)
- [Requirements Implementation](#requirements-implementation)
- [Deployment Architecture](#deployment-architecture)
- [Monitoring & Observability](#monitoring--observability)
- [Getting Started](#getting-started)

---

## 🏗️ Architecture Overview

![Overall Architecture](docs/pictures/overall-architecture.png)

### System Components
- **Frontend**: React/TypeScript application with Tailwind CSS
- **Backend**: FastAPI (Python) REST API
- **Database**: MongoDB ReplicaSet (3 replicas) with persistent NFS storage
- **CI/CD**: GitLab pipeline with ArgoCD for GitOps
- **Monitoring**: Prometheus & Grafana stack with Loki for logging

![Nodes Architecture](docs/pictures/nodes-architecture.png)

---

## 🚀 Application Stack

![Application Overview](docs/pictures/application.png)

### Frontend
- **Technology**: React 18 + TypeScript + Vite
- **Styling**: Tailwind CSS
- **Deployment**: 3 replicas with HPA (1-10 pods)
- **Port**: NodePort 30080

### Backend
- **Framework**: FastAPI
- **Language**: Python 3.11
- **Deployment**: 3 replicas with HPA (1-10 pods)
- **Port**: NodePort 30090

### Database
- **Type**: MongoDB 8.0.0 StatefulSet
- **Replicas**: 3-node ReplicaSet
- **Storage**: NFS-backed persistent volumes (1Gi per pod)
- **Service**: Headless ClusterIP for direct pod communication

---

## ☸️ Kubernetes Features

### Core Resources
```yaml
✓ Namespace (todo-app)
✓ Deployments (Frontend & Backend)
✓ StatefulSet (MongoDB)
✓ Services (ClusterIP, NodePort)
✓ PersistentVolumes & PersistentVolumeClaims
✓ StorageClass (NFS-CSI)
✓ ConfigMaps & Secrets
✓ NetworkPolicies
✓ HorizontalPodAutoscaler
✓ ResourceQuota & LimitRange
✓ RBAC (ClusterRole & RoleBindings)
```

![Services with HPA](docs/pictures/services-overview-with-hpa.png)

---

## 📊 Requirements Implementation

### 1️⃣ Scalability
- **Worker Nodes**: Multi-node cluster architecture
- **HorizontalPodAutoscaler**: 
  - Frontend & Backend: 1-10 replicas
  - CPU threshold: 60%
  - Automatic scaling based on load

### 2️⃣ Availability
- **Pod Distribution**: Spread across multiple nodes
- **Replica Count**: 3 pods per service (Frontend/Backend)
- **Rolling Updates**: Zero-downtime deployments
  - Strategy: RollingUpdate
  - Max surge/unavailable configured

### 3️⃣ Security

#### RBAC
- **Read-Only Support User**: Limited cluster access
- **ClusterRole**: `kube-reader-cluster-role`
- **Permissions**: GET, LIST, WATCH on resources

#### Resource Management
```yaml
ResourceQuota:
  - CPU requests: 2 cores
  - Memory requests: 4Gi
  - CPU limits: 4 cores
  - Memory limits: 8Gi
  - Max services: 5

LimitRange (per container):
  - Default CPU: 200m
  - Default Memory: 512Mi
  - Max CPU: 500m
  - Max Memory: 512Mi
```

#### Network Security
- **Namespaces**: Isolated `todo-app` namespace
- **NetworkPolicies**: 
  - Namespace isolation
  - Controlled ingress to Frontend (port 80)
  - Controlled ingress to Backend (port 8000)

#### Secrets Management
- **GitLab Registry Credentials**: Secure image pull
- **Type**: `kubernetes.io/dockerconfigjson`

### 4️⃣ Resilience

- **Self-Healing**: Kubernetes automatic pod restart & rescheduling
- **GitOps**: ArgoCD continuous deployment from GitLab
- **Load Balancing**: Service-level load distribution
- **CI/CD Pipeline**: Automated testing and deployment

![GitOps Flow](docs/pictures/gitops.png)

### 5️⃣ Backup & Disaster Recovery

- **Version Control**: All configuration in GitLab repository
- **Persistent Storage**: 
  - NFS-backed volumes
  - ReclaimPolicy: Retain
  - Data survives pod deletion
- **StatefulSet**: Stable pod identities for database
- **MongoDB ReplicaSet**: Data redundancy across 3 nodes

![StatefulSet Architecture](docs/pictures/statefulset.png)

---

## 🌐 Deployment Architecture

The application is deployed on a Google Cloud Platform (GCP) Kubernetes cluster with the following nodes:

![GCP Deployment](docs/pictures/gcp-deployment.png)

### NFS Storage Configuration

![NFS Architecture](docs/pictures/nfs.png)

- **NFS Server**: 10.156.0.6
- **Share Path**: `/mnt/disks/todoapp-database-disk/kubernetes/todo-app`
- **StorageClass**: `nfs-csi` with NFSv4.1
- **Persistent Volumes**: 3 dedicated PVs (pv-nfs-0, pv-nfs-1, pv-nfs-2)
- **Reclaim Policy**: Retain

---

## 📈 Monitoring & Observability

### Prometheus & Grafana
- Metrics collection and visualization
- Resource usage monitoring
- Custom dashboards for application metrics

### Loki
- Centralized logging
- Log aggregation from all pods
- Query and analysis capabilities

