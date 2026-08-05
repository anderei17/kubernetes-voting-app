# 🗳️ Kubernetes Voting Application

![Kubernetes](https://img.shields.io/badge/Kubernetes-v1.35-blue?logo=kubernetes)
![Docker](https://img.shields.io/badge/Docker-29-blue?logo=docker)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-green?logo=springboot)
![Go](https://img.shields.io/badge/Go-1.24-blue?logo=go)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-blue?logo=postgresql)
![Kafka](https://img.shields.io/badge/Apache-Kafka-black?logo=apachekafka)
![NGINX](https://img.shields.io/badge/NGINX-Ingress-green?logo=nginx)
![License](https://img.shields.io/badge/License-MIT-success)

A cloud-native microservices voting application deployed on **Kubernetes (Minikube)** using **Spring Boot**, **Go**, **Apache Kafka**, **PostgreSQL**, and **NGINX Ingress**.

This project demonstrates how to deploy, configure, troubleshoot, and manage a production-style Kubernetes application using Deployments, Services, Ingress, Secrets, and Persistent Volume Claims (PVC).

---

# ✨ Features

- Microservices Architecture
- Spring Boot Vote Application
- Go Worker Service
- Node.js Result Service
- Apache Kafka Message Broker
- PostgreSQL Database
- Kubernetes Deployments
- ClusterIP Services
- Kubernetes Secrets
- Persistent Volume Claims (PVC)
- NGINX Ingress Controller
- Docker Containerization
- Kubernetes Troubleshooting

---

# 📌 Architecture

![Architecture](screenshots/architecture.png)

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
- Docker
- Minikube
- Spring Boot
- Go
- Node.js
- PostgreSQL
- Apache Kafka
- NGINX Ingress Controller
- YAML
- Linux (Ubuntu)

---

# 📂 Project Structure

```
kubernetes-voting-app
│
├── docs
│   ├── deployment.md
│   └── troubleshooting.md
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
├── screenshots
│   ├── architecture.png
│   ├── 02-project-structure.png
│   ├── 03-kubernetes-resources.png
│   ├── 04-vote-application.png
│   ├── 05-result-application.png
│   ├── 06-ingress-test.png
│   ├── 07-minikube-status.png
│   └── 08-docker-images.png
│
├── LICENSE
└── README.md
```

---

# ⚙️ Application Components

## Vote Service

- Spring Boot web application
- Receives user votes
- Publishes vote events to Apache Kafka

---

## Kafka

- Message broker
- Stores vote events
- Sends events to Worker Service

---

## Worker

- Written in Go
- Consumes Kafka messages
- Stores voting results into PostgreSQL

---

## PostgreSQL

- Persistent relational database
- Uses Persistent Volume Claim (PVC)
- Data survives Pod recreation

---

## Result Service

- Node.js web application
- Reads voting data from PostgreSQL
- Displays real-time voting statistics

---

## Ingress

Routes external HTTP requests.

| Host | Service |
|------|---------|
| vote.local | Vote Service |
| result.local | Result Service |

---

# ☸ Kubernetes Resources

This project uses:

- Deployment
- ClusterIP Service
- Secret
- PersistentVolumeClaim (PVC)
- Ingress

---

# 📋 Prerequisites

Install:

- Docker
- Minikube
- kubectl
- Git

Ubuntu Linux is recommended.

---

# 🚀 Deployment

## 1. Start Minikube

```bash
minikube start --driver=docker
```

Enable Ingress.

```bash
minikube addons enable ingress
```

---

## 2. Build Images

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
kubectl create secret generic database-secret \
--from-literal=POSTGRES_HOST=postgresql \
--from-literal=POSTGRES_DB=votes \
--from-literal=POSTGRES_USER=postgres \
--from-literal=POSTGRES_PASSWORD=postgres \
--from-literal=POSTGRES_PORT=5432
```

---

## 5. Deploy Resources

```bash
kubectl apply -R -f kubernetes/
```

---

## 6. Verify Deployment

```bash
kubectl get deploy
kubectl get svc
kubectl get ingress
kubectl get pods
```

Expected Deployments:

```
vote
worker
result
postgresql
kafka
```

---

# 🌐 Access Application

Add the Minikube IP to your hosts file.

Example:

```
192.168.49.2 vote.local result.local
```

Open:

```
http://vote.local
```

```
http://result.local
```

Or test with curl.

```bash
curl -H "Host: vote.local" http://$(minikube ip)

curl -H "Host: result.local" http://$(minikube ip)
```

---

# 📷 Screenshots

## Project Structure

![Project Structure](screenshots/02-project-structure.png)

---

## Kubernetes Resources

![Kubernetes Resources](screenshots/03-kubernetes-resources.png)

---

## Vote Application

![Vote Application](screenshots/04-vote-application.png)

---

## Result Application

![Result Application](screenshots/05-result-application.png)

---

## Ingress Test

![Ingress Test](screenshots/06-ingress-test.png)

---

## Minikube Status

![Minikube Status](screenshots/07-minikube-status.png)

---

## Docker Images

![Docker Images](screenshots/08-docker-images.png)

---

# 🔐 Kubernetes Secret

Sensitive database credentials are stored using Kubernetes Secrets.

```
POSTGRES_HOST
POSTGRES_DB
POSTGRES_USER
POSTGRES_PASSWORD
POSTGRES_PORT
```

---

# 💾 Persistent Storage

PostgreSQL stores its data using a PersistentVolumeClaim (PVC), ensuring data remains available after Pod restarts.

---

# 🧩 Challenges Solved

During development, the following issues were successfully diagnosed and resolved:

- ErrImageNeverPull
- CreateContainerConfigError
- Kubernetes Secret configuration
- Kafka connectivity
- PostgreSQL configuration
- Docker image version mismatch
- PersistentVolumeClaim provisioning
- Kubernetes Deployment debugging
- Pod troubleshooting
- Service communication
- NGINX Ingress configuration

These troubleshooting experiences provided practical knowledge of deploying and maintaining containerized applications on Kubernetes.

---

# 🎯 Skills Demonstrated

- Kubernetes
- Docker
- Minikube
- Spring Boot
- Go
- Node.js
- PostgreSQL
- Apache Kafka
- Kubernetes Secrets
- PersistentVolumeClaims
- NGINX Ingress
- YAML
- Linux
- Containerization
- Container Orchestration
- Cloud Native
- DevOps
- Infrastructure Troubleshooting

---

# 🧹 Cleanup

```bash
kubectl delete -R -f kubernetes/

kubectl delete secret database-secret
```

---

# 👨‍💻 Author

**Andre Maulana**

GitHub

https://github.com/anderei17

LinkedIn

https://www.linkedin.com/in/andre-maulana-87311b154

---

⭐ If you found this project useful, consider giving it a **Star** on GitHub.
