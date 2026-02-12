# Kubernetes Voting Application

A microservices-based voting application deployed on Kubernetes using Pod and Service manifests. Users vote between two options via a web UI, and results are displayed in real-time on a separate result page.

## Architecture

```
┌─────────────────┐         ┌─────────────────┐         ┌─────────────────┐
│  Voting App     │         │   Worker App    │         │  Result App     │
│  (Python)       │         │   (.NET)        │         │  (Node.js)      │
│  Port: 30004    │         │                 │         │  Port: 30005    │
└────────┬────────┘         └───┬─────────┬───┘         └────────┬────────┘
         │                      │         │                      │
         ▼                      ▼         ▼                      ▼
┌─────────────────┐         ┌─────────────────┐
│     Redis       │         │   PostgreSQL    │
│   (In-Memory)   │         │   (Database)    │
│   Port: 6379    │         │   Port: 5432    │
└─────────────────┘         └─────────────────┘
```

**Flow:** Voting App → Redis → Worker App → PostgreSQL → Result App

## Components

| Component | Image | Service Type | Port |
|-----------|-------|-------------|------|
| Voting App | `kodekloud/examplevotingapp_vote:v1` | NodePort | 30004 |
| Result App | `kodekloud/examplevotingapp_result:v1` | NodePort | 30005 |
| Worker App | `kodekloud/examplevotingapp_worker:v1` | — | — |
| Redis | `redis` | ClusterIP | 6379 |
| PostgreSQL | `postgres:9.6` | ClusterIP | 5432 |

> **Note:** PostgreSQL uses version 9.6 specifically because the worker app's .NET Npgsql driver does not support the `scram-sha-256` authentication method introduced in PostgreSQL 14+.

## Prerequisites

- [Docker Desktop](https://www.docker.com/products/docker-desktop/) with Kubernetes enabled
- `kubectl` CLI configured

## Deployment

Deploy resources in the following order to ensure dependencies are ready:

```bash
# 1. Deploy Redis
kubectl create -f redis-pod.yaml
kubectl create -f redis-service.yaml

# 2. Deploy PostgreSQL
kubectl create -f postgres-pod.yaml
kubectl create -f postgres-service.yaml

# 3. Deploy Worker
kubectl create -f worker-app-pod.yaml

# 4. Deploy Voting App
kubectl create -f voting-app-pod.yaml
kubectl create -f voting-app-service.yaml

# 5. Deploy Result App
kubectl create -f result-app-pod.yaml
kubectl create -f result-app-service.yaml
```

## Verify

```bash
kubectl get pods,svc
```

All pods should show `1/1 Running` status.

## Access

| App | URL |
|-----|-----|
| Voting Page | http://localhost:30004 |
| Result Page | http://localhost:30005 |

## Cleanup

```bash
kubectl delete -f .
```

## Troubleshooting

- **Worker CrashLoopBackOff with `Authentication method not supported (Received: 10)`**: The PostgreSQL image version is too new. Use `postgres:9.6` instead of `postgres:latest`.
- **Port already in use**: NodePort is already bound — no need to use `kubectl port-forward` separately.
- **Pods not connecting**: Ensure Redis and PostgreSQL pods are `Running` before deploying the worker app.
