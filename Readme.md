# 🚀 Multi-App Kubernetes Project

A hands-on cloud-native project that demonstrates how to build, containerize, deploy, monitor, and continuously deliver a multi-service application using **Docker, Kubernetes, Argo CD, Prometheus, Grafana, and GitHub Actions**.

This project follows a microservices architecture with four independently deployable Flask services:

| Service | Purpose |
|---|---|
| 🌐 Frontend | Main user-facing application |
| 🔐 Login | Mock authentication service |
| 💳 Payment | Mock payment service |
| 📦 Product | Product catalog service |

---

## 🎯 Project Objective

The main goal of this project is to understand and demonstrate a complete **Cloud Native DevOps workflow**:

```text
Code → GitHub → GitHub Actions → Container Registry → Argo CD → Kubernetes → Prometheus → Grafana
```

Instead of manually deploying applications, Argo CD continuously syncs the desired state stored in Git with the actual state running in the Kubernetes cluster.

---

## 🧩 Architecture Overview

```mermaid
flowchart LR
    A[Developer] --> B[GitHub Repository]
    B --> C[GitHub Actions]
    C --> D[Build Docker Images]
    D --> E[Push to GHCR]
    E --> F[Update Kubernetes Manifests]
    F --> G[Argo CD]
    G --> H[Kubernetes Cluster]
    H --> I[Frontend]
    H --> J[Login Service]
    H --> K[Payment Service]
    H --> L[Product Service]
    H --> M[Prometheus]
    M --> N[Grafana Dashboards]
```

### Application Communication

```mermaid
flowchart TD
    User[User] --> FE[Frontend Service]

    FE --> Login[Login Service]
    FE --> Payment[Payment Service]
    FE --> Product[Product Service]

    Login --> FE
    Payment --> FE
    Product --> FE
```

---

## 📦 Services

| Service | Description | Main Endpoints | Port |
|---|---|---|---:|
| **Frontend** | Entry point for users; calls all backend services | `/`, `/login`, `/payment`, `/products`, `/health` | 8000 |
| **Login** | Mock login service; no real authentication or password storage | `/login`, `/health` | 5000 |
| **Payment** | Mock payment service; does not process real payments | `/payment`, `/health` | 5001 |
| **Product** | Returns a sample product catalog | `/products`, `/health` | 5002 |

---

## 🗂️ Project Structure

```text
multi-app-kubernetes/
├── .github/
│   └── workflows/
│       └── GitHub Actions CI/CD workflows
├── frontend/
│   ├── app.py
│   ├── requirements.txt
│   └── Dockerfile
├── login/
│   ├── app.py
│   ├── requirements.txt
│   └── Dockerfile
├── payment/
│   ├── app.py
│   ├── requirements.txt
│   └── Dockerfile
├── product/
│   ├── app.py
│   ├── requirements.txt
│   └── Dockerfile
├── k8s/
│   ├── Deployment manifests
│   ├── Service manifests
│   └── HTTPRoute configuration
├── argocd/
│   └── Argo CD application manifests
├── monitoring/
│   ├── Prometheus configuration
│   └── Grafana dashboards
├── kind-cilium-config.yaml
└── README.md
```

---

## 🛠️ Technologies Used

| Category | Tools |
|---|---|
| Programming | Python, Flask |
| Containerization | Docker |
| Orchestration | Kubernetes |
| Local Cluster | Kind |
| Networking | Cilium |
| GitOps Deployment | Argo CD |
| CI/CD | GitHub Actions |
| Container Registry | GitHub Container Registry (GHCR) |
| Monitoring | Prometheus |
| Visualization | Grafana |
| Routing | HTTPRoute / Gateway API |

---

## 🚀 Deployment Flow

### 1. Developer Pushes Code

```text
Developer → GitHub
```

When a developer pushes changes to the repository, GitHub detects the update.

### 2. GitHub Actions Builds Images

```text
GitHub → GitHub Actions → Docker Build
```

GitHub Actions builds a new Docker image for the updated service.

### 3. Images Are Published

```text
Docker Build → GitHub Container Registry
```

The newly built images are pushed to GHCR.

### 4. Argo CD Deploys Changes

```text
GHCR → Argo CD → Kubernetes
```

Argo CD monitors the Git repository and automatically applies the desired Kubernetes configuration.

### 5. Kubernetes Runs the Application

```text
Argo CD → Deployments → Pods → Services
```

Kubernetes creates and manages the application Pods and Services.

### 6. Prometheus Collects Metrics

```text
Kubernetes Pods → Prometheus
```

Prometheus collects metrics such as CPU usage, memory usage, request rates, and application health.

### 7. Grafana Visualizes Metrics

```text
Prometheus → Grafana Dashboards
```

Grafana provides visual dashboards for monitoring the health and performance of the cluster and applications.

---

## 🔁 GitOps with Argo CD

Argo CD follows the **GitOps** approach:

```text
Git Repository = Single Source of Truth
Kubernetes Cluster = Desired State
Argo CD = Continuous Deployment Controller
```

### Benefits of Argo CD

- Automated Kubernetes deployments
- Declarative configuration using Git
- Easy rollback to a previous application version
- Improved visibility into deployment status
- Reduced manual deployment errors
- Better consistency between Git and the cluster

### Argo CD Workflow

```mermaid
flowchart LR
    A[Git Repository] --> B[Argo CD]
    B --> C[Kubernetes Cluster]
    C --> D[Application Pods]
    D --> E[Application Services]
```

---

## 📊 Observability with Prometheus and Grafana

Observability helps you understand what is happening inside the Kubernetes cluster and application services.

### Prometheus

Prometheus collects and stores time-series metrics from Kubernetes components and applications.

It can monitor:

- CPU utilization
- Memory utilization
- Pod status
- Node health
- Network traffic
- HTTP request rates
- Error rates
- Application response times

### Grafana

Grafana connects to Prometheus and turns raw metrics into visual dashboards.

It helps you monitor:

- Cluster health
- Pod performance
- Service availability
- Resource consumption
- Application traffic
- Errors and alerts

### Monitoring Flow

```mermaid
flowchart LR
    A[Kubernetes Cluster] --> B[Prometheus]
    B --> C[Grafana]
    C --> D[Visual Dashboards]
    D --> E[Developer / DevOps Team]
```

---

## 🐳 Docker Build Commands

Build each application image locally:

```bash
docker build -t multi-app-frontend ./frontend
docker build -t multi-app-login ./login
docker build -t multi-app-payment ./payment
docker build -t multi-app-product ./product
```

---

## ☸️ Kubernetes Deployment

### Create a Kind Cluster

```bash
kind create cluster --config kind-cilium-config.yaml
```

### Apply Kubernetes Resources

```bash
kubectl apply -f k8s/
```

### Verify Deployment

```bash
kubectl get pods
kubectl get services
kubectl get deployments
kubectl get httproutes
```

---

## 🔄 Argo CD Deployment

### Install Argo CD

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f [https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml](https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml)
```

### Access Argo CD UI

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

Open:

```text
[https://localhost:8080](https://localhost:8080)
```

### Apply Argo CD Application

```bash
kubectl apply -f argocd/
```

### Check Application Status

```bash
argocd app list
argocd app get multi-app-kubernetes
```

---

## 📈 Monitoring Setup

### Install Prometheus and Grafana

```bash
helm repo add prometheus-community [https://prometheus-community.github.io/helm-charts](https://prometheus-community.github.io/helm-charts)
helm repo add grafana [https://grafana.github.io/helm-charts](https://grafana.github.io/helm-charts)
helm repo update

helm install prometheus prometheus-community/kube-prometheus-stack \
  --namespace monitoring \
  --create-namespace
```

### Access Grafana

```bash
kubectl port-forward svc/prometheus-grafana -n monitoring 3000:80
```

Open:

```text
http://localhost:3000
```

Default Grafana credentials are usually:

```text
Username: admin
Password: prom-operator
```

---

## 🧪 Local Testing

Run the Login service locally:

```bash
cd login
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

Test the endpoints:

```bash
curl http://localhost:5000/login
curl http://localhost:5000/health
```

---

## 📦 Published Container Images

This project publishes the following images to GitHub Container Registry:

- `multi-app-kubernetes-frontend`
- `multi-app-kubernetes-login`
- `multi-app-kubernetes-payment`
- `multi-app-kubernetes-product`

---

## ✅ Key Learnings

Through this project, I learned how to:

- Build microservices using Python and Flask
- Containerize applications using Docker
- Deploy applications to Kubernetes
- Use Kind for local Kubernetes testing
- Configure Cilium networking
- Use GitHub Actions for CI/CD
- Implement GitOps deployment using Argo CD
- Monitor Kubernetes workloads using Prometheus
- Visualize metrics using Grafana dashboards
- Use HTTPRoute for application routing

---

## 🔮 Future Improvements

- Add a real database for products and users
- Implement secure authentication using JWT or OAuth
- Add unit and integration tests
- Add alerting rules in Prometheus
- Create custom Grafana dashboards
- Use Helm charts for application deployment
- Add centralized logging using Loki
- Add tracing using Jaeger or Tempo
- Implement autoscaling using HPA
- Add security scanning using Trivy or Snyk

---

## 👤 Author

**Rajendra Mutyala**  
GitHub: https://github.com/RajendraMutyala

---

## ⭐ Show Your Support

If you found this project useful, please consider giving it a ⭐ on GitHub!
