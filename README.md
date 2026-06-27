# Kubernetes Microservices Deployment using Helm Umbrella Chart

## Project Overview

This project demonstrates the deployment of a three-tier microservices application on Kubernetes using **Helm Umbrella Charts**. The application consists of independent Frontend, Backend, and Database services that are deployed and managed through Helm.

The project showcases several core Kubernetes concepts including Deployments, StatefulSets, Services, Ingress, Horizontal Pod Autoscaling (HPA), ConfigMaps, Secrets, Persistent Volume Claims (PVCs), Health Probes, and Rolling Updates.

This project was developed as part of a Kubernetes and Helm deployment assignment to demonstrate cloud-native application deployment and management.

---

# Project Architecture

```
                    +----------------------+
                    |      Ingress         |
                    |   frontend.local     |
                    +----------+-----------+
                               |
                     +---------v---------+
                     | Frontend Service  |
                     +---------+---------+
                               |
                     +---------v---------+
                     | Backend Service   |
                     +---------+---------+
                               |
                     +---------v---------+
                     | Database Service  |
                     |    (Redis)        |
                     +-------------------+
```

---

# Project Structure

```
microservices-umbrella/
│
├── Chart.yaml
├── values.yaml
├── README.md
├── charts/
│
├── frontend/
│   ├── Chart.yaml
│   ├── values.yaml
│   └── templates/
│       ├── deployment.yaml
│       ├── service.yaml
│       ├── ingress.yaml
│       ├── configmap.yaml
│       └── ...
│
├── backend/
│   ├── Chart.yaml
│   ├── values.yaml
│   └── templates/
│       ├── deployment.yaml
│       ├── service.yaml
│       ├── configmap.yaml
│       ├── secret.yaml
│       ├── hpa.yaml
│       └── ...
│
└── database/
    ├── Chart.yaml
    ├── values.yaml
    └── templates/
        ├── service.yaml
        ├── statefulset.yaml
        └── ...
```

---

# Technologies Used

* Kubernetes
* Helm
* Minikube
* Docker
* NGINX
* Redis
* HashiCorp HTTP Echo
* Git
* GitHub

---

# Features Implemented

## Environment Setup

* Docker
* kubectl
* Helm
* Minikube
* Kubernetes Cluster
* Metrics Server
* NGINX Ingress Controller

---

## Helm Umbrella Chart

The project uses a Helm Umbrella Chart that manages multiple child Helm charts.

Child charts include:

* Frontend
* Backend
* Database

This enables centralized deployment and management of the entire application stack.

---

## Frontend Service

Implemented using a Kubernetes Deployment.

Features:

* Replica Count
* Service
* Labels
* Selectors
* ClusterIP Service
* Ingress Routing
* Liveness Probe
* Readiness Probe

Image Used:

```
nginx:alpine
```

---

## Backend Service

Implemented using a Kubernetes Deployment.

Features:

* Replica Count
* ClusterIP Service
* Resource Requests
* Resource Limits
* Health Probes
* Horizontal Pod Autoscaler
* ConfigMap
* Secret
* Environment Variable Injection
* Rolling Updates

Image Used:

```
hashicorp/http-echo:1.0
```

---

## Database Service

Implemented using a Kubernetes StatefulSet.

Features:

* StatefulSet
* Persistent Volume Claim
* Persistent Storage
* Headless Service
* ClusterIP Service

Image Used:

```
redis:7-alpine
```

---

# Networking

Implemented networking components include:

* ClusterIP Services
* NGINX Ingress Controller
* Host-based Routing

Host:

```
frontend.local
```

---

# Reliability Features

Implemented:

* Readiness Probe
* Liveness Probe
* Replica Count
* Kubernetes Self Healing
* Automatic Pod Restart

---

# Auto Scaling

Horizontal Pod Autoscaler (HPA) was configured for the backend deployment.

Features:

* CPU Requests
* CPU Limits
* Metrics Server
* Dynamic Scaling
* Automatic Replica Adjustment

Scaling Range:

```
Minimum Replicas : 2

Maximum Replicas : 5
```

---

# Configuration Management

Application configuration is managed using Kubernetes ConfigMaps and Secrets.

Implemented:

* ConfigMap
* Secret
* Environment Variable Injection

---

# Deployment Strategy

Deployment was managed using Helm.

Operations performed:

* Helm Install
* Helm Upgrade
* Rolling Updates
* Rollout Verification

No downtime occurred during rolling updates.

---

# Kubernetes Resources Created

* Helm Umbrella Chart
* Helm Child Charts
* Deployments
* StatefulSet
* Services
* Ingress
* Horizontal Pod Autoscaler
* ConfigMaps
* Secrets
* Persistent Volume Claims
* ReplicaSets
* Pods

---

# Verification Commands

## Cluster

```bash
kubectl get nodes
```

## Pods

```bash
kubectl get pods
```

## Deployments

```bash
kubectl get deployments
```

## StatefulSets

```bash
kubectl get statefulsets
```

## Services

```bash
kubectl get svc
```

## Ingress

```bash
kubectl get ingress
```

## Persistent Volume Claims

```bash
kubectl get pvc
```

## Horizontal Pod Autoscaler

```bash
kubectl get hpa
```

## Resource Usage

```bash
kubectl top pod

kubectl top node
```

## Helm Releases

```bash
helm list
```

---

# Installation

Clone the repository

```bash
git clone https://github.com/<your-username>/microservices-umbrella.git
```

Go to the project

```bash
cd microservices-umbrella
```

Build dependencies

```bash
helm dependency build
```

Install the application

```bash
helm install my-app .
```

Verify

```bash
kubectl get all
```

---

# Learning Outcomes

Through this project, I gained practical experience with:

* Kubernetes Architecture
* Helm Charts
* Helm Umbrella Charts
* Kubernetes Deployments
* StatefulSets
* Persistent Storage
* ConfigMaps
* Secrets
* Ingress
* Horizontal Pod Autoscaling
* Resource Management
* Rolling Updates
* Service Discovery
* Kubernetes Networking
* Cloud Native Application Deployment

---

# Future Improvements

* HTTPS with TLS
* Prometheus Monitoring
* Grafana Dashboards
* CI/CD using GitHub Actions
* ArgoCD GitOps Deployment
* Multi-Environment Helm Values
* External Secrets Management
* Service Mesh Integration (Istio)

---

# Author

**Gowthami Akula**

GitHub: https://github.com/GowthamiAkula

LinkedIn: https://www.linkedin.com/in/gowthamiakula/

---

# License

This project is developed for educational and learning purposes.
