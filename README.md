# CI/CD Pipeline with Jenkins

This project demonstrates a CI/CD pipeline using Jenkins, Docker, and Kubernetes.

## Technologies Used

- Jenkins
- Docker
- Kubernetes
- GitHub
- AWS

---

# Features

- Automated Build Pipeline
- Docker Image Build
- Kubernetes Deployment
- CI/CD Automation
- Jenkins Pipeline Integration

---

# Run Jenkins using Docker

```bash
docker-compose up -d
```

Access Jenkins:
```bash
http://localhost:8080
```

---

# Deploy Kubernetes Application

```bash
kubectl apply -f deployment.yaml
kubectl apply -f service.yaml
```

Verify Deployment:
```bash
kubectl get pods
kubectl get svc
```

---

# Jenkins Pipeline Stages

- Clone Repository
- Build Docker Image
- Run Docker Container
- Deploy to Kubernetes

---

# Project Architecture

GitHub → Jenkins → Docker → Kubernetes