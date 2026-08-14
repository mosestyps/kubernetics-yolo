# Deployment Architecture & Configuration Explanation

## 1. Components & Workflow

### MongoDB StatefulSet & Persistent Storage
MongoDB is deployed using a Kubernetes `StatefulSet` (`mongo-database`) coupled with a `volumeClaimTemplates` block requesting `1Gi` of persistent storage. This ensures that database files reside on persistent volumes (`/data/db`), meaning data integrity is preserved even if the database pod is restarted or rescheduled.

### Backend API Deployment
The backend runs a Node.js container configured via environment variables to communicate directly with the database using the internal cluster DNS name (`mongodb://mongo-service:27017/yolodb`). It is exposed internally and externally via its LoadBalancer service configuration.

### Frontend Client & Nginx Reverse Proxy
The frontend React application is packaged into an Nginx Alpine container. A custom Nginx reverse proxy configuration handles routing so that API requests made from the client-side seamlessly route through the internal cluster infrastructure to the backend service, preventing typical CORS or network resolution failures.

---

## 2. Verification and Troubleshooting Steps

1. **Check Pod Status:**
   Ensure all deployment pods, stateful sets, and clients report a `Running` status with `1/1` readiness:
   ```bash
   kubectl get pods