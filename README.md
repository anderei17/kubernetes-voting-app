# 🗳️ Kubernetes Voting Application

A cloud-native microservices voting application deployed on **Kubernetes (Minikube)** using **Docker**, **Apache Kafka**, and **PostgreSQL**.

This project demonstrates how to deploy, configure, and troubleshoot a multi-container application in Kubernetes, including Ingress, Persistent Volumes, Secrets, and inter-service communication.

---

# 📌 Architecture

![Architecture](docs/architecture.png)

---

# 🏗️ System Architecture

```
                User
                  │
                  ▼
        NGINX Ingress Controller
                  │
      ┌───────────┴───────────┐
      ▼                       ▼
 Vote Service            Result Service
      │                       ▲
      ▼                       │
     Kafka ───────► Worker ───┘
                      │
                      ▼
                 PostgreSQL
```

---

# 🚀 Technologies

- Kubernetes
- Minikube
- Docker
- Apache Kafka
- PostgreSQL
- NGINX Ingress
- YAML
- Linux (Ubuntu)

---

# 📂 Project Structure

```
challenge-adinusa
│
├── kubernetes
│   ├── database
│   │   ├── kafka.yaml
│   │   └── postgresql.yaml
│   │
│   ├── deployment
│   │   ├── vote.yaml
│   │   ├── worker.yaml
│   │   └── result.yaml
│   │
│   └── ingress
│       └── ingress.yaml
│
├── vote
├── worker
├── result
│
└── docs
```

---

# ⚙️ Components

## Vote Service

- Frontend voting application
- Receives votes from users
- Sends messages to Kafka

---

## Kafka

- Message Broker
- Buffers incoming vote requests
- Sends vote events to Worker Service

---

## Worker

- Consumes Kafka messages
- Processes vote data
- Stores results into PostgreSQL

---

## PostgreSQL

- Stores voting results
- Uses Persistent Volume Claim (PVC)
- Data remains after Pod restart

---

## Result Service

- Reads vote data from PostgreSQL
- Displays voting statistics
- Updates result page

---

## Ingress

Routes incoming traffic.

```
/
→ Vote Service

/result
→ Result Service
```

---

# 🔐 Kubernetes Resources

This project uses:

- Deployment
- ClusterIP Service
- Ingress
- Secret
- PersistentVolumeClaim (PVC)

---

# 🔒 Kubernetes Secret

Database credentials are stored securely using Kubernetes Secret.

Environment Variables:

```
POSTGRES_HOST
POSTGRES_DB
POSTGRES_USER
POSTGRES_PASSWORD
POSTGRES_PORT
```

---

# 💾 Persistent Storage

PostgreSQL uses PersistentVolumeClaim (PVC).

This ensures database data persists even if the Pod restarts.

---

# 🚀 Deployment

## 1. Start Minikube

```bash
minikube start --driver=docker
```

Enable Ingress

```bash
minikube addons enable ingress
```

---

## 2. Build Docker Images

```bash
docker build -t vote:1.0 ./vote

docker build -t worker:1.0 ./worker

docker build -t result:1.0 ./result
```

---

## 3. Load Images into Minikube

```bash
minikube image load vote:1.0

minikube image load worker:1.0

minikube image load result:1.0
```

---

## 4. Create Database Secret

```bash
kubectl create secret generic ndre4-database-secret \
--from-literal=POSTGRES_HOST=postgresql \
--from-literal=POSTGRES_DB=votes \
--from-literal=POSTGRES_USER=postgres \
--from-literal=POSTGRES_PASSWORD=postgres \
--from-literal=POSTGRES_PORT=5432
```

---

## 5. Deploy Database

```bash
kubectl apply -f kubernetes/database/postgresql.yaml

kubectl apply -f kubernetes/database/kafka.yaml
```

---

## 6. Deploy Applications

```bash
kubectl apply -f kubernetes/deployment/vote.yaml

kubectl apply -f kubernetes/deployment/worker.yaml

kubectl apply -f kubernetes/deployment/result.yaml
```

---

## 7. Deploy Ingress

```bash
kubectl apply -f kubernetes/ingress/ingress.yaml
```

---

# 📊 Verify Deployment

```bash
kubectl get pods
```

Example:

```
NAME                            READY   STATUS
postgresql                      1/1     Running
kafka                           1/1     Running
ndre4-votes                     1/1     Running
ndre4-worker                    1/1     Running
ndre4-result                    1/1     Running
```

---

# 📷 Screenshots

## Application

Add screenshots here.

```
docs/vote.png

docs/result.png
```

---

## Kubernetes

```
docs/kubectl-get-pods.png
```

---

## Architecture

```
docs/architecture.png
```

---

# 🧩 Challenges Solved

During this project, several deployment issues were encountered and successfully resolved:

- ErrImageNeverPull
- CreateContainerConfigError
- Secret configuration errors
- Image version mismatch
- PersistentVolumeClaim provisioning
- Kubernetes Deployment troubleshooting
- Pod debugging
- Service communication

These troubleshooting experiences provided practical knowledge of Kubernetes operations and containerized application deployment.

---

# 🎯 Skills Demonstrated

- Docker
- Kubernetes
- Minikube
- Linux
- YAML
- PostgreSQL
- Apache Kafka
- Ingress
- Kubernetes Secret
- PersistentVolumeClaim
- Containerization
- Container Orchestration
- Microservices
- DevOps
- Cloud Native
- Infrastructure Troubleshooting

---

# 👨‍💻 Author

**Andre Maulana**

LinkedIn:
https://linkedin.com/in/andre-maulana-87311b154

GitHub:
https://github.com/anderei17

---
