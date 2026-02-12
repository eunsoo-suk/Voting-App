# Kubernetes Voting Application

A microservices-based voting application deployed on Kubernetes using Pod and Service manifests. Users vote between two options via a web UI, and results are displayed in real-time on a separate result page.

## Architecture

```mermaid
graph TB
    subgraph Frontend["⬡ Frontend — NodePort Services"]
        VA["🗳️ Voting App\nPython · Flask\nNodePort :30004"]
        RA["📊 Result App\nNode.js · Express\nNodePort :30005"]
    end

    subgraph Data["⬡ Data — ClusterIP Services"]
        RD["⚡ Redis\nIn-Memory Queue\nClusterIP :6379"]
        PG["🐘 PostgreSQL 9.6\nPersistent Storage\nClusterIP :5432"]
    end

    subgraph Processing["⬡ Processing — Background Worker"]
        WK["⚙️ Worker App\n.NET · Background Process\nNo Service"]
    end

    VA -- "votes" --> RD
    RD -- "consumes" --> WK
    WK -- "writes" --> PG
    PG -- "reads" --> RA

    style Frontend fill:#111827,stroke:#1e293b,color:#e2e8f0
    style Data fill:#111827,stroke:#1e293b,color:#e2e8f0
    style Processing fill:#111827,stroke:#1e293b,color:#e2e8f0
    style VA fill:#1e3a5f,stroke:#3b82f6,color:#93c5fd
    style RA fill:#1a3a2a,stroke:#10b981,color:#6ee7b7
    style RD fill:#3b1a1a,stroke:#ef4444,color:#fca5a5
    style PG fill:#2d1f5e,stroke:#8b5cf6,color:#c4b5fd
    style WK fill:#3b2a0a,stroke:#f59e0b,color:#fcd34d
```

### Data Flow

```
Vote → Redis → Worker → PostgreSQL → Result
```

> **User votes** through the Voting App → vote is queued in **Redis** → **Worker** consumes the queue and writes to **PostgreSQL** → **Result App** reads from PostgreSQL and displays results.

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
