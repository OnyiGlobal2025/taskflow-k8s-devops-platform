#  TaskFlow on Kubernetes: TLS, Monitoring, Alerting & CI/CD

A production-style DevOps upgrade of a full-stack Task Management application deployed on Kubernetes (KIND), enhanced with TLS, observability, alerting, health checks, and a CI pipeline using GitHub Actions.

---

##  Project Overview

This project demonstrates how a containerized application can be evolved into a more production-ready Kubernetes platform using modern DevOps practices.

Starting from a basic Kubernetes deployment, this upgrade introduces:

- Secure HTTPS access using TLS
- Monitoring and visualization with Prometheus and Grafana
- Alerting for system behavior (High CPU usage)
- Health management using readiness and liveness probes
- CI pipeline for automated build and image publishing
- Controlled deployment workflow using container registry images

---

##  Architecture Summary

User → NGINX Ingress (TLS) → Frontend Service → Backend Service → PostgreSQL

- **Frontend**: React (served via NGINX)
- **Backend**: Node.js / Express API
- **Database**: PostgreSQL (running inside Kubernetes)
- **Ingress**: NGINX Ingress Controller
- **Monitoring**: Prometheus + Grafana
- **CI**: GitHub Actions
- **Registry**: GitHub Container Registry (GHCR)

---

## 🖼️ Architecture Diagram

![Project 2 Architecture](/docs/screenshots/project 2-architecture.png)


---

## ⚙️ Tech Stack

- Kubernetes (KIND)
- Docker
- NGINX Ingress
- TLS (self-signed)
- Prometheus
- Grafana
- GitHub Actions
- GitHub Container Registry (GHCR)

---

##  Key Features Implemented

### 1. Containerized Full-Stack Application
- Frontend and backend fully containerized
- PostgreSQL deployed inside Kubernetes

### 2. Kubernetes Architecture
- Namespace isolation (`taskflow`)
- Deployments, Services, ConfigMaps, Secrets
- Persistent storage for database

### 3. Secure HTTPS Access (TLS)
- Local HTTPS enabled using TLS secret
- Access via:
https://taskflow.local:8443




### 4. Health Checks
- **Readiness probes** added to control when traffic should be sent to pods
- **Liveness probes** added to detect unhealthy containers and restart them automatically
- Rolling update strategy used to reduce downtime during deployment updates

Example:
- Frontend liveness/readiness managed through Kubernetes deployment health checks
- Backend health checks used to improve reliability during rollout and recovery



### 5. Monitoring & Observability
- Prometheus deployed using Helm
- Grafana dashboards configured
- Metrics collected from application pods

### 6. Alerting (Prometheus)
- Custom alert rule:
- `HighCPUUsage`
- Alert successfully triggered and verified in Prometheus

### 7. CI Pipeline (GitHub Actions)
- Automated workflow on push to `main`
- Steps include:
- Dependency installation
- Application validation
- Docker image build
- Image publishing to GHCR

### 8. Container Image Registry (GHCR)
- Images pushed to:
ghcr.io/onyiglobal2025/taskflow-frontend
ghcr.io/onyiglobal2025/taskflow-backend


### 8. Controlled Deployment Workflow (CD - Local)
- Images pulled from GHCR
- Loaded into KIND cluster
- Rolled out using Kubernetes deployments

---

## 🔄 CI/CD Workflow

### CI (Automated)
- GitHub Actions builds and publishes images to GHCR

### CD (Controlled)
- Images are:
1. Pulled locally
2. Loaded into KIND
3. Applied via Kubernetes deployments

---

##  How to Run Locally

### 1. Start KIND Cluster


kind create cluster --name taskflow-cluster

## 2. Apply Kubernetes Resources
kubectl apply -f k8s/

## 3. Run Ingress Port Forward
kubectl port-forward -n ingress-nginx service/ingress-nginx-controller 8443:443

## 4. Access the App
https://taskflow.local:8443


## Monitoring Access
## Grafana
kubectl port-forward -n monitoring svc/monitoring-grafana 3000:80

Then open:

http://localhost:3000
📸 Screenshots (Add these)
Kubernetes pods running
Grafana dashboard
Prometheus alerts (HighCPUUsage firing)
GitHub Actions successful workflow
GHCR images
App UI (working with Add/Delete)

## Challenges & Solutions

## 1. Image Pull Issues in KIND

Fixed by using:

- imagePullPolicy: IfNotPresent
- Loaded images manually into KIND

## 2. Node NotReady Issue
- Resolved by restarting Docker and stabilizing KIND cluster

## 3. Service 503 Errors
- Root cause: Services had no endpoints
- Fixed by ensuring:
    - Correct labels
    - Correct service selectors

## 4. Pod Scheduling Issues
- Cause: Node taints
- Fixed by adjusting cluster state and redeploying


## Key Learnings
- CI/CD is not just automation — environment matters
- Kubernetes debugging requires:
    - pods
    - services
    - endpoints
    - ingress
- Monitoring and alerting are critical in real systems
- Deployment issues often come from small misconfigurations


## Future Improvements
- Full GitOps deployment using ArgoCD
- Slack/Alertmanager integration
- Helm chart packaging
- Horizontal Pod Autoscaling (HPA)

## Next Project

## Project 3: GitOps with ArgoCD

This project will automate deployment fully using GitOps principles.

👩## Author

Onyedika Okoro
Cloud & DevOps Engineer
Open to remote DevOps / Cloud roles