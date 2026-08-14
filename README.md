# YOLO Full-Stack Application Deployment on Kubernetes (GKE)

This project demonstrates the containerization and multi-tier orchestration of the **YOLO** full-stack web application using Docker, Kubernetes, and Google Kubernetes Engine (GKE).

## Architecture Overview
* **Frontend (`yolo-client`):** React application served via Nginx, exposed externally via a Kubernetes `LoadBalancer` service.
* **Backend (`yolo-backend`):** Node.js/Express API service handling application logic and connected to the database via internal cluster networking.
* **Database (`mongo-database`):** MongoDB deployed as a stateful application using a Kubernetes `StatefulSet` backed by PersistentVolumeClaims for reliable data persistence.

---

## Deployment Details

### 1. External Access Endpoints
* **Frontend Application:** [http://34.30.20.244](http://34.30.20.244)
* **Backend API Service:** [http://23.251.145.140:5000](http://23.251.145.140:5000)

### 2. Kubernetes Manifests Summary
The complete infrastructure is defined in `k8s-manifest.yaml` utilizing:
* **StatefulSet** for MongoDB with a `1Gi` persistent storage claim (`ReadWriteOnce`).
* **Deployments** for both the client and backend tiers with configured replica counts.
* **Services** (`ClusterIP` and `LoadBalancer`) to manage internal routing and external traffic exposure.

---

## Quick Start & Verification

To verify the status of the running cluster resources:
```bash
kubectl get pods
kubectl get svc