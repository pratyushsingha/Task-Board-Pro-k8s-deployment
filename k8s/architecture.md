# Task Board Pro — Kubernetes Architecture

## Overview

Everything runs in a single namespace, `node-app`, behind a Traefik ingress
controller with cert-manager issuing TLS certs. Three tiers:

- **frontend** — static site (React build) served by nginx, 3 replicas
- **backend** — Node/Express API + Socket.IO, 3 replicas
- **database** — single MongoDB instance (StatefulSet + PVC)

```
                        ┌─────────────────────────┐
                        │   Traefik Ingress        │
                        │ taskboard-k8s.zenux.in   │
                        │ api.taskboard-k8s.zenux.in│
                        └────────────┬─────────────┘
                 ┌────────────────────┴───────────────────┐
                 │                                         │
        host: taskboard-k8s.zenux.in         host: api.taskboard-k8s.zenux.in
        path: /                               path: /api, /socket.io
                 │                                         │
                 ▼                                         ▼
    task-board-frontend-service (80)        task-board-backend-service (5000)
                 │                                         │
                 ▼                                         ▼
    Deployment: task-board-frontend         Deployment: task-board-backend
    (3 replicas, nginx)                     (3 replicas, Node/Express)
                                                            │
                                                            ▼
                                             task-board-database-service (27017)
                                                            │
                                                            ▼
                                             StatefulSet: task-board-database
                                             (1 replica, MongoDB 8.0)
                                                            │
                                                            ▼
                                             PVC: task-board-db-pvc (40Gi,
                                             vultr-block-storage-hdd-retain)
```