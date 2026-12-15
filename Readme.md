# 🚀 Multi-App Kubernetes

![Kubernetes](https://img.shields.io/badge/Kubernetes-Production%20Ready-326CE5?logo=kubernetes&logoColor=white)
![Security](https://img.shields.io/badge/Security-Hardened-green)
![Health Checks](https://img.shields.io/badge/Health%20Checks-Enabled-blue)
![Secrets](https://img.shields.io/badge/Secrets-Managed-orange)
![Rolling Updates](https://img.shields.io/badge/Deployments-Rolling%20Update-purple)
![CI/CD](https://img.shields.io/badge/CI%2FCD-GitHub%20Actions-blue)
![GitOps](https://img.shields.io/badge/GitOps-Argo%20CD-orange)
![Observability](https://img.shields.io/badge/Observability-Prometheus%20%7C%20Grafana-red)

This repository demonstrates a **production-oriented Kubernetes deployment setup** for a multi-service application. It includes Frontend, Login, Payment, and Product workloads deployed in the `multi-app` namespace, with security hardening, resource governance, health checks, secret-based configuration, rolling updates, internal service discovery, GitOps deployment, container security scanning, and observability.

## 🎯 Project Overview

This project demonstrates an end-to-end Cloud Native DevOps workflow:

```text
Developer Push
      ↓
GitHub Repository
      ↓
GitHub Actions
      ↓
Docker Image Build
      ↓
Trivy Security Scan
      ↓
GitHub Container Registry (GHCR)
      ↓
Argo CD GitOps Deployment
      ↓
Kubernetes Cluster
      ↓
Envoy Gateway Traffic Routing
      ↓
Prometheus Metrics
      ↓
Grafana Dashboards
```

Instead of manually deploying applications, **Argo CD** continuously compares the desired state stored in Git with the actual state running in Kubernetes and automatically syncs changes.

## 🧩 Architecture

```mermaid
flowchart LR
    A[Developer] --> B[GitHub Repository]
    B --> C[GitHub Actions]
    C --> D[Docker Build]
    D --> E[Trivy Security Scan]
    E --> F[GitHub Container Registry]
    F --> G[Argo CD]
    G --> H[Kubernetes Cluster]
    H --> I[Envoy Gateway]
    I --> J[Frontend]
    J --> K[Login Service]
    J --> L[Payment Service]
    J --> M[Product Service]
    H --> N[Prometheus]
    N --> O[Grafana]
```

### Service Communication

```mermaid
flowchart TD
    User[User] --> EG[Envoy Gateway]
    EG --> FE[Frontend Service]

    FE --> Login[Login Service]
    FE --> Payment[Payment Service]
    FE --> Product[Product Service]

    Login --> FE
    Payment --> FE
    Product --> FE
```

### Observability Flow

```mermaid
flowchart LR
    A[Kubernetes Pods] --> B[Prometheus]
    B --> C[Grafana]
    C --> D[Dashboards and Alerts]
    D --> E[Developer / DevOps Team]
```

## 📁 Project Structure

```text
multi-app-kubernetes/
├── .github/
│   └── workflows/
│       ├── deploy.yml
│       ├── deploy-ubuntu.yaml
│       └── trivy-scan.yaml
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
│   ├── gateway/
│   │   ├── gateway.yaml
│   │   └── routes.yaml
│   ├── network/
│   │   ├── 01-default-deny.yaml
│   │   ├── 02-allow-dns.yaml
│   │   ├── 03-allow-frontend-entry.yaml
│   │   ├── 04-frontend-to-backends.yaml
│   │   └── 05-backends-from-frontend.yaml
│   ├── security/
│   │   └── service-accouts.yaml
│   ├── frontend.yaml
│   ├── ingress.yaml
│   ├── login.yaml
│   ├── namespace.yaml
│   ├── payment.yaml
│   ├── product.yaml
│   └── serviceaccounts.yaml
├── kind-cilium-config.yaml
```

## 🛠️ Technologies Used

| Category | Tools |
|---|---|
| Programming | Python, Flask |
| Containerization | Docker |
| Orchestration | Kubernetes |
| Local Kubernetes | Kind |
| Networking | Cilium |
| Traffic Routing | Envoy Gateway, Gateway API, HTTPRoute |
| GitOps | Argo CD |
| CI/CD | GitHub Actions |
| Container Registry | GitHub Container Registry (GHCR) |
| Container Security | Trivy |
| Observability | Prometheus, Grafana |
| Network Policy | Cilium NetworkPolicy |
| Secret Management | Kubernetes Secrets |
| Scaling | Kubernetes Deployments |

## 📦 Application Architecture

```text
                    ┌──────────────────────────┐
                    │      multi-app           │
                    │       Namespace          │
                    └──────────────────────────┘
                                   │
     ┌───────────────┬─────────────┼─────────────┬───────────────┐
     │               │             │             │               │
┌────────────────┐ ┌────────────┐ ┌──────────────┐ ┌──────────────┐ ┌──────────────┐
│frontend-service│ │login-service│ │payment-service│ │product-service│ │Envoy Gateway │
│   ClusterIP    │ │  ClusterIP │ │   ClusterIP  │ │   ClusterIP  │ │              │
│     :8000      │ │    :5000   │ │     :5001    │ │     :5002    │ │              │
└────────────────┘ └────────────┘ └──────────────┘ └──────────────┘ └──────────────┘
       │               │             │               │
┌────────────────┐ ┌────────────┐ ┌──────────────┐ ┌──────────────┐
│ frontend Pods  │ │ login Pods │ │ payment Pods │ │ product Pods │
└────────────────┘ └────────────┘ └──────────────┘ └──────────────┘
```

<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/82ff7950-85ab-44d0-9890-5611178fb6e7" />


## 🧩 Services

| Service | Deployment | Replicas | Internal Service | Port | Description |
|---|---:|---:|---|---:|---|
| Frontend | `frontend` | 3 | `frontend-service` | 8000 | User-facing entry point; communicates with Login, Payment, and Product services |
| Login | `login` | 2 | `login-service` | 5000 | Mock authentication service |
| Payment | `payment` | 2 | `payment-service` | 5001 | Mock payment service |
| Product | `product` | 2 | `product-service` | 5002 | Product catalog service |

All services are deployed as Kubernetes `Deployment` resources and accessed through `ClusterIP` Services inside the `multi-app` namespace.

## 🧠 Application Code Explanation

### Frontend Service

The frontend is the main user-facing service. It receives requests from users and communicates with the Login, Payment, and Product services.

```python
@app.route("/")
def home():
    return render_template("index.html")
```

**Explanation:**  
This route handles requests to the root URL (`/`) and renders the main frontend page.

```python
@app.route("/login")
def login():
    response = requests.get(LOGIN_URL)
    return response.json()
```

**Explanation:**  
This route calls the Login service using the `LOGIN_URL` environment variable. The frontend receives the response from the Login service and returns it to the user.

```python
@app.route("/payment")
def payment():
    response = requests.get(PAYMENT_URL)
    return response.json()
```

**Explanation:**  
This route calls the Payment service through the `PAYMENT_URL` environment variable.

```python
@app.route("/products")
def products():
    response = requests.get(PRODUCT_URL)
    return response.json()
```

**Explanation:**  
This route calls the Product service through the `PRODUCT_URL` environment variable.

```python
@app.route("/health")
def health():
    return {"status": "healthy"}
```

**Explanation:**  
This is a health-check endpoint. Kubernetes can use it to verify whether the Frontend Pod is running properly.

### Login Service

```python
@app.route("/login")
def login():
    return {"message": "Login successful"}
```

**Explanation:**  
This is a mock login endpoint. It returns a success response without performing real authentication.

```python
@app.route("/health")
def health():
    return {"status": "healthy"}
```

**Explanation:**  
This endpoint is used for Kubernetes readiness and liveness probes.

### Payment Service

```python
@app.route("/payment")
def payment():
    return {"message": "Payment processed successfully"}
```

**Explanation:**  
This is a mock payment endpoint. It simulates a successful payment response but does not process real transactions.

```python
@app.route("/health")
def health():
    return {"status": "healthy"}
```

**Explanation:**  
This endpoint allows Kubernetes readiness and liveness probes to verify that the Payment Pod is healthy.

> ⚠️ This service does not process real payments or store sensitive payment information.

### Product Service

```python
@app.route("/products")
def products():
    return {"products": PRODUCTS}
```

**Explanation:**  
This endpoint returns a sample product catalog to the frontend service.

```python
@app.route("/health")
def health():
    return {"status": "healthy"}
```

**Explanation:**  
This endpoint allows Kubernetes readiness and liveness probes to verify that the Product Pod is healthy.

### Environment Variables

The Frontend uses environment variables to discover backend services:

```yaml
env:
  - name: LOGIN_URL
    value: "http://login-service:5000/login"

  - name: PAYMENT_URL
    value: "http://payment-service:5001/payment"

  - name: PRODUCT_URL
    value: "http://product-service:5002/products"
```

**Explanation:**  
Kubernetes DNS allows the Frontend to communicate with backend services using their Service names instead of hard-coded Pod IP addresses.

## 🐳 Dockerfile Explanation

Each service has its own Dockerfile. The general structure is:

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE <service-port>

CMD ["python", "app.py"]
```

| Instruction | Purpose |
|---|---|
| `FROM python:3.11-slim` | Uses a lightweight Python base image |
| `WORKDIR /app` | Sets the working directory inside the container |
| `COPY requirements.txt .` | Copies the dependency file first for better Docker caching |
| `RUN pip install` | Installs Python dependencies |
| `COPY . .` | Copies application source code into the image |
| `EXPOSE` | Documents the port used by the service |
| `CMD ["python", "app.py"]` | Starts the Flask application |

## 🔐 CI/CD and Security Workflow

When code is pushed to GitHub, GitHub Actions performs the following steps:

```mermaid
flowchart LR
    A[Code Push] --> B[GitHub Actions]
    B --> C[Docker Build]
    C --> D[Trivy Vulnerability Scan]
    D --> E[Push Image to GHCR]
    E --> F[Argo CD]
    F --> G[Kubernetes Deployment]
```

### GitHub Actions

The repository includes the following workflows:

- `deploy.yml`
- `deploy-ubuntu.yaml`
- `trivy-scan.yaml`

### Trivy Image Scanning

**Trivy** scans container images before deployment to detect security vulnerabilities.

Trivy can identify:

- Known CVEs
- Operating system package vulnerabilities
- Python dependency vulnerabilities
- Container image misconfigurations
- Potential secrets or sensitive data

```text
Docker Build → Trivy Scan → GHCR Push → Argo CD Deployment
```
This ensures that only scanned images move through the CI/CD pipeline.

<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/455f274c-71fc-44d1-b4b1-376768c5afb6" />


## ☸️ Kubernetes Best Practices Implemented

### 🏗️ Namespace Isolation

All application resources are deployed in the dedicated `multi-app` namespace.

```yaml
metadata:
  name: frontend
  namespace: multi-app
```

**Why this matters:**

- Separates application workloads from other projects or environments
- Makes RBAC, resource quotas, network policies, and cleanup easier to manage
- Provides logical isolation between services
- Reduces the risk of naming conflicts across applications

### 🔁 High Availability

The frontend runs with `3` replicas, while the login service runs with `2` replicas. Payment and Product replica counts are configured in their respective Kubernetes manifests.

```yaml
spec:
  replicas: 3
```

**Why this matters:**

- Provides redundancy if a Pod or node fails
- Allows Kubernetes to distribute traffic across multiple instances
- Supports rolling updates without taking the entire service offline
- Improves availability for stateless application workloads

### 🚦 Controlled Rolling Updates

Deployments use a controlled `RollingUpdate` strategy.

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxUnavailable: 1
    maxSurge: 1
```

**Deployment behavior:**

```text
Current state:  [Pod 1] [Pod 2] [Pod 3]

During update:  [Old Pod] [Old Pod] [New Pod]
                          [Old Pod] [New Pod] [New Pod]

Final state:    [New Pod] [New Pod] [New Pod]
```

**Why this matters:**

- Replaces old Pods gradually with new versions
- Limits temporary capacity loss during deployments
- Prevents excessive resource consumption during a release
- Supports safe application updates without a full outage
- Allows Kubernetes to maintain service availability while deploying changes

### ⏪ Rollback Support

Each Deployment retains the last five revision histories.

```yaml
revisionHistoryLimit: 5
```

**Why this matters:**

- Preserves recent ReplicaSets for rollback
- Enables `kubectl rollout undo` if a release causes issues
- Prevents unbounded revision history from accumulating
- Makes release management safer and more predictable

**Rollback command:**

```bash
kubectl rollout undo deployment/frontend -n multi-app
kubectl rollout undo deployment/login -n multi-app
kubectl rollout undo deployment/payment -n multi-app
kubectl rollout undo deployment/product -n multi-app
```

### 🏷️ Label-Based Workload Ownership

Each Deployment uses explicit labels and selectors.

```yaml
selector:
  matchLabels:
    app: frontend
```

**Why this matters:**

- Ensures the Deployment manages only its intended Pods
- Prevents accidental adoption of unrelated Pods
- Keeps Service routing consistent with the application workload
- Provides a reliable relationship between Deployments, Pods, and Services

## 📊 Resource Management

CPU and memory requests and limits are defined for the application services.

```yaml
resources:
  requests:
    cpu: "50m"
    memory: "64Mi"
  limits:
    cpu: "250m"
    memory: "128Mi"
```

| Resource | Request | Limit | Purpose |
|---|---:|---:|---|
| CPU | `50m` | `250m` | Guarantees baseline CPU capacity and prevents excessive CPU consumption |
| Memory | `64Mi` | `128Mi` | Guarantees baseline memory capacity and prevents memory exhaustion |

**Why this matters:**

- Requests reserve minimum CPU and memory capacity for scheduling
- Limits prevent a container from consuming excessive node resources
- Improves cluster capacity planning and workload isolation
- Reduces the risk of resource contention between services
- Helps the Kubernetes scheduler make better placement decisions

## 🔐 Security Hardening

### 👤 Dedicated Service Accounts

The workloads use dedicated Kubernetes ServiceAccounts.

```yaml
serviceAccountName: frontend-sa
serviceAccountName: login-sa
```

**Why this matters:**

- Avoids using the default ServiceAccount
- Enables fine-grained RBAC permissions per workload
- Follows the principle of least privilege
- Makes it easier to audit and restrict workload permissions

### 🚫 No Automatic API Token Mounting

Automatic ServiceAccount token mounting is disabled.

```yaml
automountServiceAccountToken: false
```

**Why this matters:**

- Prevents unnecessary Kubernetes API credentials from being available inside Pods
- Reduces the attack surface if a container is compromised
- Follows security best practices for workloads that do not need Kubernetes API access
- Reduces the chance of accidental or malicious cluster API usage

### 🔒 Non-Root Container Execution

Pods run as non-root users and groups.

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 10001
  runAsGroup: 10001
```

**Why this matters:**

- Prevents containers from running with root privileges
- Reduces the impact of a container compromise
- Aligns with common container security baselines
- Improves isolation between the container and the host node

### 🛡️ Seccomp Profile

The `RuntimeDefault` seccomp profile is enabled.

```yaml
seccompProfile:
  type: RuntimeDefault
```

**Why this matters:**

- Restricts potentially dangerous system calls
- Adds an additional layer of runtime protection
- Uses a secure default profile supported by container runtimes
- Reduces the kernel attack surface available to the container

### ⛔ Privilege Escalation Disabled

Privilege escalation is disabled at the container level.

```yaml
allowPrivilegeEscalation: false
```

**Why this matters:**

- Prevents a process from gaining more privileges than its parent process
- Reduces the risk of privilege-escalation attacks
- Supports a least-privilege container security model
- Helps enforce stronger runtime isolation

### 📁 Read-Only Root Filesystem

The root filesystem is mounted as read-only.

```yaml
readOnlyRootFilesystem: true
```

**Why this matters:**

- Prevents attackers or application bugs from modifying system files
- Encourages immutable container behavior
- Makes the container runtime more secure and predictable
- Reduces the chance of malicious or accidental file modification

### 🧹 Linux Capabilities Dropped

All Linux capabilities are dropped.

```yaml
capabilities:
  drop:
    - ALL
```

**Why this matters:**

- Removes unnecessary kernel-level privileges
- Reduces the potential impact of a container compromise
- Follows the principle of least privilege
- Prevents containers from performing privileged operations they do not need

### 💾 Temporary Writable Storage

Because the root filesystem is read-only, each Pod mounts an `emptyDir` volume at `/tmp`.

```yaml
volumeMounts:
  - name: tmp
    mountPath: /tmp

volumes:
  - name: tmp
    emptyDir: {}
```

**Why this matters:**

- Provides a writable location for temporary files
- Preserves the read-only root filesystem security control
- Uses ephemeral storage that is automatically removed with the Pod
- Keeps temporary application data isolated from the container image

### 🐍 Python Runtime Optimization

Python bytecode generation is disabled.

```yaml
env:
  - name: PYTHONDONTWRITEBYTECODE
    value: "1"
```

**Why this matters:**

- Prevents Python from writing `.pyc` files at runtime
- Complements the read-only root filesystem configuration
- Reduces unnecessary writes inside the container
- Helps keep the container filesystem clean and immutable

## 🩺 Health Checks

The application services include readiness and liveness probes.

### ✅ Readiness Probe

The readiness probe determines whether a Pod is ready to receive traffic.

```yaml
readinessProbe:
  httpGet:
    path: /health
    port: 5000
  initialDelaySeconds: 5
  periodSeconds: 10
```

**Why this matters:**

- Prevents traffic from being routed to a Pod before it is ready
- Protects users from failed or incomplete application instances
- Improves reliability during startup, restarts, and rolling updates
- Allows the Service to remove unhealthy Pods from its endpoints

### ❤️ Liveness Probe

The liveness probe detects whether an application is still healthy.

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 5000
  initialDelaySeconds: 10
  periodSeconds: 20
```

**Why this matters:**

- Automatically restarts unhealthy or hung containers
- Improves application self-healing
- Helps maintain service availability during runtime failures
- Detects deadlocks, frozen processes, or unrecoverable application states

### Health Check Flow

```text
Pod starts
    ↓
Readiness probe checks /health
    ↓
Pod becomes Ready → Service routes traffic
    ↓
Liveness probe continuously checks /health
    ↓
If unhealthy → Kubernetes restarts the container
```

## 🔑 Secret-Based Configuration

The Login service injects credentials from a Kubernetes Secret instead of hard-coding them in the manifest.

```yaml
env:
  - name: USERNAME
    valueFrom:
      secretKeyRef:
        name: login-credentials
        key: USERNAME

  - name: PASSWORD
    valueFrom:
      secretKeyRef:
        name: login-credentials
        key: PASSWORD
```

**Why this matters:**

- Keeps sensitive values out of the container image
- Separates configuration from application code
- Enables Kubernetes-native secret management
- Reduces the risk of exposing credentials in source control
- Makes it easier to rotate credentials without rebuilding the application image

### Create the Secret

```bash
kubectl create secret generic login-credentials \
  --namespace multi-app \
  --from-literal=USERNAME='your-username' \
  --from-literal=PASSWORD='your-password'
```

> ⚠️ **Production recommendation:** Use a secrets-management solution such as External Secrets Operator, HashiCorp Vault, AWS Secrets Manager, or Google Secret Manager where appropriate.

## 🌐 Service Discovery

All application services are exposed through internal `ClusterIP` Services.

### Frontend Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: frontend-service
  namespace: multi-app
spec:
  type: ClusterIP
  selector:
    app: frontend
  ports:
    - port: 8000
      targetPort: 8000
      protocol: TCP
```

### Login Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: login-service
  namespace: multi-app
spec:
  type: ClusterIP
  selector:
    app: login
  ports:
    - port: 5000
      targetPort: 5000
      protocol: TCP
```

### Payment Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: payment-service
  namespace: multi-app
spec:
  type: ClusterIP
  selector:
    app: payment
  ports:
    - port: 5001
      targetPort: 5001
      protocol: TCP
```

### Product Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: product-service
  namespace: multi-app
spec:
  type: ClusterIP
  selector:
    app: product
  ports:
    - port: 5002
      targetPort: 5002
      protocol: TCP
```

**Why this matters:**

- Provides stable internal DNS names for services
- Load-balances traffic across healthy Pods
- Keeps services private within the cluster
- Enables service-to-service communication without exposing services publicly
- Decouples consumers from individual Pod IP addresses

### Internal DNS Names

```text
frontend-service.multi-app.svc.cluster.local:8000
login-service.multi-app.svc.cluster.local:5000
payment-service.multi-app.svc.cluster.local:5001
product-service.multi-app.svc.cluster.local:5002
```

## 🌐 Traffic Routing with Envoy Gateway

The project uses **Envoy Gateway** as the Gateway API implementation for managing external traffic into the Kubernetes cluster.

Envoy Gateway deploys and manages Envoy Proxy, which acts as the data plane for incoming requests.

```text
External User → Envoy Gateway → Gateway API → HTTPRoute → Frontend Service
```

### Gateway API

The project uses Kubernetes Gateway API resources:

- `Gateway`
- `HTTPRoute`

The `Gateway` defines the entry point for external traffic, while the `HTTPRoute` defines how requests are routed to the Frontend service.

### Envoy Gateway Benefits

- Kubernetes-native traffic routing
- Declarative Gateway API configuration
- Advanced traffic management using Envoy Proxy
- Support for HTTP routing and traffic policies
- Improved observability and control over ingress traffic
- Integration with Cilium-based Kubernetes networking

### Routing Flow

```mermaid
flowchart LR
    A[External User] --> B[Envoy Gateway]
    B --> C[Gateway API]
    C --> D[HTTPRoute]
    D --> E[Frontend Service]
    E --> F[Login Service]
    E --> G[Payment Service]
    E --> H[Product Service]
```

### Files Used

| File | Purpose |
|---|---|
| `k8s/gateway/gateway.yaml` | Defines the Envoy Gateway resource |
| `k8s/gateway/routes.yaml` | Defines HTTPRoute rules for routing traffic |
| `k8s/ingress.yaml` | May contain additional ingress or routing configuration |

### Install Envoy Gateway

```bash
helm install eg oci://docker.io/envoyproxy/gateway-helm \
  --namespace envoy-gateway-system \
  --create-namespace
```

### Verify Envoy Gateway

```bash
kubectl get gatewayclass
kubectl get gateway
kubectl get httproute
kubectl get pods -n envoy-gateway-system
```

## 🛡️ Cilium Network Policies

The project implements a zero-trust networking model using Cilium NetworkPolicies.

| File | Purpose |
|---|---|
| `01-default-deny.yaml` | Denies all incoming traffic by default |
| `02-allow-dns.yaml` | Allows DNS resolution |
| `03-allow-frontend-entry.yaml` | Allows external traffic to reach the Frontend |
| `04-frontend-to-backends.yaml` | Allows Frontend to communicate with Login, Payment, and Product |
| `05-backends-from-frontend.yaml` | Allows Login, Payment, and Product to receive traffic from Frontend |

### Network Security Flow

```mermaid
flowchart LR
    A[External Traffic] --> B[Frontend]
    B --> C[Login]
    B --> D[Payment]
    B --> E[Product]

    F[Unauthorized Traffic] -.-> X[Blocked by Cilium Policy]
```

**Explanation:**  
By default, traffic is denied. Only explicitly allowed communication paths are permitted, improving the security posture of the cluster.

## 👤 Kubernetes Service Accounts

The project uses Kubernetes ServiceAccounts to provide workload identity for application Pods.

```text
Pod → Service Account → Kubernetes API / Cloud Resources
```

ServiceAccounts help follow the principle of least privilege by assigning only the permissions required by each workload.

## 🔄 GitOps with Argo CD

Argo CD continuously deploys and manages the Kubernetes resources defined in this repository.

```mermaid
flowchart LR
    A[Git Repository] --> B[Argo CD]
    B --> C[Kubernetes Cluster]
    C --> D[Application Workloads]
```

### Argo CD Benefits

- Automated Kubernetes deployment
- Git as the single source of truth
- Declarative infrastructure management
- Easy rollback to previous versions
- Improved deployment visibility
- Reduced manual deployment errors

### Argo CD Deployment Flow

```text
Git Update → Argo CD Detects Change → Kubernetes Sync → Updated Application
```

## 📊 Observability with Prometheus and Grafana

Observability provides visibility into the health, performance, and behavior of the Kubernetes cluster and applications.

### Prometheus

Prometheus collects and stores time-series metrics from Kubernetes and application workloads.

It monitors:

- CPU usage
- Memory usage
- Pod status
- Node health
- Network traffic
- HTTP request rates
- Error rates
- Application response times

### Grafana

Grafana connects to Prometheus and visualizes metrics through dashboards.

It helps monitor:

- Cluster health
- Pod performance
- Service availability
- Resource consumption
- Application traffic
- Errors and alerts

### Observability Workflow

```mermaid
flowchart LR
    A[Kubernetes Workloads] --> B[Prometheus]
    B --> C[Grafana]
    C --> D[Visual Dashboards]
    D --> E[DevOps Team]
```

## 🚀 Local Setup

### 1. Clone the Repository

```bash
git clone [https://github.com/RajendraMutyala/multi-app-kubernetes.git](https://github.com/RajendraMutyala/multi-app-kubernetes.git)
cd multi-app-kubernetes
```

### 2. Create a Kind Cluster

```bash
kind create cluster --config kind-cilium-config.yaml
```

The Kind configuration creates:

- 1 control-plane node
- 2 worker nodes
- A cluster with the default CNI disabled

### 3. Install Cilium

After creating the Kind cluster, install Cilium as the networking layer.

### 4. Install Envoy Gateway

```bash
helm install eg oci://docker.io/envoyproxy/gateway-helm \
  --namespace envoy-gateway-system \
  --create-namespace
```

### 5. Create the Login Secret

```bash
kubectl create secret generic login-credentials \
  --namespace multi-app \
  --from-literal=USERNAME='your-username' \
  --from-literal=PASSWORD='your-password'
```

### 6. Apply Kubernetes Resources

```bash
kubectl apply -f k8s/
```

### 7. Verify Resources

```bash
kubectl get namespaces
kubectl get pods -n multi-app
kubectl get services -n multi-app
kubectl get deployments -n multi-app
kubectl get secrets -n multi-app
kubectl get gatewayclass
kubectl get gateway
kubectl get httproute
kubectl get ciliumnetworkpolicies
```

## 🔄 Argo CD Setup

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

### Deploy Application Using Argo CD

```bash
argocd app create multi-app-kubernetes \
  --repo [https://github.com/RajendraMutyala/multi-app-kubernetes.git](https://github.com/RajendraMutyala/multi-app-kubernetes.git) \
  --path k8s \
  --dest-server [https://kubernetes.default.svc](https://kubernetes.default.svc) \
  --dest-namespace multi-app
```

### Check Application Status

```bash
argocd app list
argocd app get multi-app-kubernetes
```
<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/8a53be46-6a8a-4761-a859-91ed60e4fe39" />


## 📈 Prometheus and Grafana Setup

### Install Prometheus and Grafana

```bash
helm repo add prometheus-community [https://prometheus-community.github.io/helm-charts](https://prometheus-community.github.io/helm-charts)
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

### Default Grafana Login

```text
Username: admin
Password: prom-operator
```

<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/5bae08c6-5833-4a84-8626-94279c5e28da" />

### Access Prometheus

```bash
kubectl port-forward svc/prometheus-kube-prometheus-prometheus -n monitoring 9090:9090
```

Open:

```text
http://localhost:9090
```
<img width="2880" height="1800" alt="image" src="https://github.com/user-attachments/assets/4d137a15-7707-4a92-be35-8e66bc60388d" />


## 🧪 Local Testing

### Login Service

```bash
cd login
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

Test the endpoint:

```bash
curl http://localhost:5000/login
curl http://localhost:5000/health
```

### Payment Service

```bash
cd payment
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

Test the endpoint:

```bash
curl http://localhost:5001/payment
curl http://localhost:5001/health
```

### Product Service

```bash
cd product
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```

Test the endpoint:

```bash
curl http://localhost:5002/products
curl http://localhost:5002/health
```

## 📦 Container Images

The project publishes container images to GitHub Container Registry:

- `multi-app-kubernetes-frontend`
- `multi-app-kubernetes-login`
- `multi-app-kubernetes-payment`
- `multi-app-kubernetes-product`

## 🛠️ Deployment Commands

### Apply Manifests

```bash
kubectl apply -f k8s/frontend.yaml
kubectl apply -f k8s/login.yaml
kubectl apply -f k8s/payment.yaml
kubectl apply -f k8s/product.yaml
```

### Verify Resources

```bash
kubectl get deployments -n multi-app
kubectl get pods -n multi-app
kubectl get services -n multi-app
```

### Check Rollout Status

```bash
kubectl rollout status deployment/frontend -n multi-app
kubectl rollout status deployment/login -n multi-app
kubectl rollout status deployment/payment -n multi-app
kubectl rollout status deployment/product -n multi-app
```

### View Logs

```bash
kubectl logs -l app=frontend -n multi-app
kubectl logs -l app=login -n multi-app
kubectl logs -l app=payment -n multi-app
kubectl logs -l app=product -n multi-app
```

## ✅ Key Learnings

Through this project, I learned how to:

- Build microservices using Python and Flask
- Containerize applications using Docker
- Deploy applications to Kubernetes
- Use Kind for local Kubernetes testing
- Configure Cilium networking and NetworkPolicies
- Use GitHub Actions for CI/CD automation
- Scan container images using Trivy before deployment
- Implement GitOps deployment using Argo CD
- Use Envoy Gateway and Gateway API for Kubernetes traffic routing
- Implement horizontal scaling using Kubernetes Deployment replicas
- Implement zero-downtime rolling updates using Kubernetes Deployment strategies
- Harden containers using non-root users, read-only filesystems, seccomp profiles, and capability restrictions
- Define CPU and memory requests and limits for reliable resource management
- Use dedicated ServiceAccounts and disable unnecessary token automounting
- Use Kubernetes Secrets for sensitive application configuration
- Implement readiness and liveness probes for application reliability
- Monitor Kubernetes workloads using Prometheus
- Visualize metrics using Grafana dashboards

## 🔮 Future Enhancements

- Add a `startupProbe` for applications that require additional initialization time
- Add `PodDisruptionBudget` resources to protect availability during node drains or cluster upgrades
- Add topology spread constraints or Pod anti-affinity to distribute replicas across nodes or availability zones
- Add graceful shutdown configuration using `terminationGracePeriodSeconds` and optional `preStop` hooks
- Pin container images using immutable digests for stronger supply-chain integrity
- Use separate readiness and liveness endpoints, such as `/readyz` and `/healthz`
- Add Horizontal Pod Autoscaler (HPA) for automatic scaling based on CPU, memory, or custom metrics
- Integrate external secret management for credential rotation and auditing
- Add a real database for products and users
- Implement secure authentication using JWT or OAuth
- Add unit and integration tests
- Add Prometheus alerting rules
- Create custom Grafana dashboards
- Use Helm charts for application deployment
- Add centralized logging using Loki
- Add distributed tracing using Jaeger or Tempo
- Add image signing and supply-chain security

## 👤 Author

**Rajendra Mutyala**  
GitHub: https://github.com/RajendraMutyala
