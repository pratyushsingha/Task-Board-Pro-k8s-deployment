# Task Board Pro – Kubernetes Deployment

A production-style deployment of a MERN stack Task Management application on Vultr Kubernetes Engine (VKE).

## Architecture

The application is deployed using Kubernetes with separate frontend, backend, and database workloads.

- **Frontend:** React + Vite served through Nginx.
- **Backend:** Node.js + Express + Socket.IO.
- **Database:** MongoDB StatefulSet with persistent block storage.
- **Ingress:** Traefik Ingress Controller.
- **TLS:** cert-manager with Let's Encrypt.
- **Storage:** PersistentVolumeClaim backed by Vultr Block Storage.

## Kubernetes Features Implemented

- Deployments and replica management
- ClusterIP Services
- StatefulSets
- PersistentVolumes and PersistentVolumeClaims
- ConfigMaps and Secrets
- Kubernetes Jobs
- Ingress routing
- DNS configuration
- HTTPS certificates and automatic renewal
- Readiness probes
- Rolling updates and rollout management

## Domains

- Frontend: https://taskboard-k8s.zenux.in
- Backend: https://api.taskboard-k8s.zenux.in

## Repository Structure

- `frontend/` – React frontend
- `backend/` – Node.js backend
- `k8s/` – Kubernetes manifests

## Author

DevOps learning project demonstrating container orchestration, Kubernetes networking, persistent storage, and application deployment.