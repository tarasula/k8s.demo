# 🚀 k8s.demo — Minikube Demo Setup Guide

---

## 1. Project Analysis

| Aspect | Details |
|---|---|
| **Framework** | Spring Boot **4.0.1** (Java 25) |
| **Build** | Gradle (Groovy DSL) |
| **Dependencies** | `spring-boot-starter-webmvc`, `spring-boot-starter-actuator`, Lombok |
| **Static Content** | Served via Spring Boot from `src/main/resources/static/` |
| **Container** | Multi-stage Dockerfile (JDK → JRE Alpine) |
| **Port** | `8085` |

### Improvements Applied ✅
- **Beautiful landing page** — replaced the basic HTML with a polished Tailwind CSS SaaS-style page with interactive pod scaler, deploy simulation with confetti, and a live terminal log
- **Actuator probes** — enabled Kubernetes liveness & readiness probe endpoints in `application.yaml`
- **Dockerfile** — added dependency caching layer + Docker `HEALTHCHECK`
- **K8s manifests** — created `deployment.yaml` (2 replicas, resource limits, health probes) and `service.yaml` (NodePort 30080)

---

## 2. Files Created / Modified

| File | Action |
|---|---|
| `src/main/resources/static/index.html` | 🔄 **Replaced** — New Tailwind CSS interactive demo page |
| `src/main/resources/application.yaml` | 🔄 **Updated** — Added actuator health probes config |
| `Dockerfile` | 🔄 **Updated** — Added dep caching + HEALTHCHECK |
| `k8s/deployment.yaml` | 🆕 **Created** — K8s Deployment with 2 replicas |
| `k8s/service.yaml` | 🆕 **Created** — K8s NodePort Service on port 30080 |

---

## 3. Step-by-Step Deployment Guide (< 5 minutes)

### Prerequisites
- [Docker Desktop](https://www.docker.com/products/docker-desktop/) installed
- [Minikube](https://minikube.sigs.k8s.io/docs/start/) installed (`brew install minikube`)
- [kubectl](https://kubernetes.io/docs/tasks/tools/) installed (`brew install kubectl`)

---

### Step 1 — Start Minikube

```bash
minikube start --driver=docker --memory=4096 --cpus=2
```

> 💡 `docker` driver is the most reliable on macOS. Alternatively use `--driver=hyperkit`.

Verify it's running:
```bash
minikube status
```

---

### Step 2 — Point Docker to Minikube's daemon

This makes Docker build images **directly inside** Minikube (no push needed):

```bash
eval $(minikube docker-env)
```

> ⚠️ This only applies to the **current terminal session**. Run it again if you open a new tab.

---

### Step 3 — Build the Docker image

```bash
cd /Users/andrey/IdeaProjects/k8s.demo
docker build -t k8s-demo:latest .
```

This takes ~1-2 min on first build (Gradle downloads dependencies). Subsequent builds use cache.

---

### Step 4 — Deploy to Kubernetes

```bash
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
```

Check status:
```bash
kubectl get pods -w
```

Wait until you see `2/2 Running`. Press `Ctrl+C` to stop watching.

---

### Step 5 — Open in Browser 🎉

```bash
minikube service k8s-demo
```

This automatically opens the demo page in your default browser!

**Alternative** (manual URL):
```bash
minikube service k8s-demo --url
```
Copy the URL and open it manually.

---

## 4. Bonus Commands

### 📋 View logs
```bash
kubectl logs -f deployment/k8s-demo
```

### 📊 Check deployment details
```bash
kubectl describe deployment k8s-demo
kubectl describe service k8s-demo
```

### 🔄 Scale pods
```bash
kubectl scale deployment k8s-demo --replicas=5
```

### 🔁 Redeploy after code changes
```bash
eval $(minikube docker-env)
docker build -t k8s-demo:latest .
kubectl rollout restart deployment/k8s-demo
kubectl rollout status deployment/k8s-demo
```

### 🧹 Delete everything
```bash
kubectl delete -f k8s/
```

### 🛑 Stop Minikube
```bash
minikube stop
```

### 💣 Full reset
```bash
minikube delete
```

---

## 5. Project Structure (Final)

```
k8s.demo/
├── Dockerfile                          # Multi-stage build (JDK → JRE Alpine)
├── k8s/
│   ├── deployment.yaml                 # 2 replicas, health probes, resource limits
│   └── service.yaml                    # NodePort on 30080
├── src/main/
│   ├── java/com/k8s/demo/
│   │   └── Application.java           # Spring Boot entry point
│   └── resources/
│       ├── application.yaml            # Server config + actuator probes
│       └── static/
│           └── index.html              # ✨ Beautiful interactive demo page
├── build.gradle
└── ...
```

---

**Total setup time: ~3-5 minutes** ⏱️  
**Result: A stunning, interactive Kubernetes demo running locally** 🎨☸️
