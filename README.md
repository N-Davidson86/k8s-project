# K8s Project

Учебный проект: деплой nginx в Kubernetes (k3s) на VM.

## 🏗️ Архитектура

- **k3s** — лёгкий Kubernetes (1 нода: `k3s-node`, IP `192.168.1.101`).
- **nginx** — Deployment (2 реплики) + Service (NodePort `32750`).

## 🚀 Как запустить

```bash
kubectl apply -f nginx-deployment.yaml
kubectl apply -f nginx-service.yaml
