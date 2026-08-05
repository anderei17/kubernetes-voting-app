# 🗳️ Kubernetes Voting Application | Spring Boot + Go + PostgreSQL + Kafka

![Kubernetes](https://img.shields.io/badge/Kubernetes-v1.35-blue?logo=kubernetes)
![Docker](https://img.shields.io/badge/Docker-29-blue?logo=docker)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.x-brightgreen?logo=springboot)
![Go](https://img.shields.io/badge/Go-1.24-blue?logo=go)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-16-blue?logo=postgresql)
![Kafka](https://img.shields.io/badge/Apache-Kafka-black?logo=apachekafka)
![NGINX](https://img.shields.io/badge/NGINX-Ingress-green?logo=nginx)
![License](https://img.shields.io/badge/License-MIT-success)

A cloud-native microservices voting application deployed on **Kubernetes (Minikube)** using **Docker**, **Spring Boot**, **Go**, **Apache Kafka**, and **PostgreSQL**.

This project demonstrates how to build, deploy, configure, and troubleshoot a complete Kubernetes-based microservices application using Deployments, Services, Ingress, Secrets, Persistent Volumes, and Docker images.

---

# ✨ Features

- Microservices Architecture
- Spring Boot Voting Application
- Go Worker Service
- Apache Kafka Message Broker
- PostgreSQL Database
- Kubernetes Deployments
- ClusterIP Services
- NGINX Ingress Controller
- Kubernetes Secrets
- Persistent Volume Claims (PVC)
- Docker Image Deployment
- Kubernetes Troubleshooting

---

# 🛠 Tech Stack

- Kubernetes
- Docker
- Minikube
- Spring Boot
- Go
- PostgreSQL
- Apache Kafka
- NGINX Ingress Controller
- YAML
- Linux (Ubuntu)

---

# 📌 Architecture

![Architecture](screenshots/architecture.png)

---

# 🔄 Application Workflow

```text
                    User
                      │
                      ▼
         NGINX Ingress Controller
                      │
        ┌─────────────┴─────────────┐
        ▼                           ▼
  Vote Service                 Result Service
(Spring Boot)                        ▲
        │                            │
        ▼                            │
      Kafka ─────────► Worker (Go) ──┘
                           │
                           ▼
                      PostgreSQL
```

---

# 📂 Project Structure

```text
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
- Accepts user votes
- Publishes messages to Kafka

---

## Kafka

- Message Broker
- Buffers vote events
- Sends messages to Worker Service

---

## Worker Service

- Written in Go
- Consumes Kafka messages
- Stores votes into PostgreSQL

---

## PostgreSQL

- Stores vote results
- Uses PersistentVolumeClaim (PVC)
- Data persists after Pod recreation

---

## Result Service

- Reads voting data
- Displays live voting statistics

---

## Ingress

Routes external HTTP traffic.

| Host | Destination |
|------|-------------|
| vote.local | Vote Service |
| result.local | Result Service |

---

# ☸ Kubernetes Resources

This project uses:

- Deployment
- ClusterIP Service
- Ingress
- Secret
- PersistentVolumeClaim (PVC)

---

# 📋 Prerequisites

Install the following tools:

- Docker
- Minikube
- kubectl
- Git
- Ubuntu Linux (recommended)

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

## 3. Load Images

```bash
minikube image load vote:1.0

minikube image load worker:1.0

minikube image load result:1.0
```

---

## 4. Create Kubernetes Secret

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

Expected output

```text
NAME         READY
vote         1/1
worker       1/1
result       1/1
postgresql   1/1
kafka        1/1
```

---

# 🌐 Access the Application

Update your hosts file.

Linux

```bash
sudo nano /etc/hosts
```

Windows

```text
C:\Windows\System32\drivers\etc\hosts
```

Add

```text
<MINIKUBE_IP> vote.local result.local
```

Find your Minikube IP.

```bash
minikube ip
```

Open your browser.

```
http://vote.local
```

```
http://result.local
```

Or use curl.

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

![Resources](screenshots/03-kubernetes-resources.png)

---

## Vote Application

![Vote](screenshots/04-vote-application.png)

---

## Result Application

![Result](screenshots/05-result-application.png)

---

## Ingress Test

![Ingress](screenshots/06-ingress-test.png)

---

## Minikube Status

![Minikube](screenshots/07-minikube-status.png)

---

## Docker Images

![Docker Images](screenshots/08-docker-images.png)

---

# 🔐 Kubernetes Secret

Sensitive database credentials are stored securely using Kubernetes Secrets.

```text
POSTGRES_HOST
POSTGRES_DB
POSTGRES_USER
POSTGRES_PASSWORD
POSTGRES_PORT
```

---

# 💾 Persistent Storage

The PostgreSQL database uses a PersistentVolumeClaim (PVC) to ensure data is retained even when Pods are recreated.

---

# 🧩 Troubleshooting Experience

During development, several real-world Kubernetes deployment issues were identified and resolved, including:

- ErrImageNeverPull
- CreateContainerConfigError
- Secret configuration issues
- Kafka connectivity
- PostgreSQL configuration
- Image version mismatch
- PersistentVolumeClaim provisioning
- Pod debugging
- Service discovery
- NGINX Ingress configuration

These troubleshooting experiences provided valuable hands-on knowledge of Kubernetes operations and cloud-native deployments.

---

# 🎯 Skills Demonstrated

- Docker
- Kubernetes
- Minikube
- Spring Boot
- Go
- PostgreSQL
- Apache Kafka
- NGINX Ingress
- Kubernetes Secrets
- PersistentVolumeClaims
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

# 📄 License

This project is licensed under the MIT License.

---

# 👨‍💻 Author

**Andre Maulana**

GitHub

https://github.com/anderei17

LinkedIn

https://www.linkedin.com/in/andre-maulana-87311b154

---

⭐ If you found this project useful, consider giving it a Star on GitHub.
