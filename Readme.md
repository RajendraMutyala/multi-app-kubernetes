# 🚀 Multi-App Kubernetes

A cloud-native DevOps project demonstrating how to build, secure, deploy, scale, monitor, and continuously deliver a multi-service application using **Docker, Kubernetes, Envoy Gateway, Cilium, GitHub Actions, Trivy, Argo CD, Prometheus, and Grafana**.

The project uses a microservices architecture with four independently deployable Python Flask services:

| Service | Purpose |
|---|---|
| 🌐 Frontend | User-facing entry point |
| 🔐 Login | Mock authentication service |
| 💳 Payment | Mock payment service |
| 📦 Product | Product catalog service |

---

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

---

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

---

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
└── README.md
```

---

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
| Scaling | Kubernetes Deployments |

---

## 📦 Applications

| Service | Description | Main Endpoints | Port |
|---|---|---|---:|
| **Frontend** | Main application entry point; calls backend services | `/`, `/login`, `/payment`, `/products`, `/health` | 8000 |
| **Login** | Mock login service; no real authentication or password storage | `/login`, `/health` | 5000 |
| **Payment** | Mock payment service; does not process real payments | `/payment`, `/health` | 5001 |
| **Product** | Returns a sample product catalog | `/products`, `/health` | 5002 |

---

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
This endpoint is used for Kubernetes health checks.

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
This endpoint allows Kubernetes to check the health of the Payment Pod.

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
This endpoint is used for Kubernetes health checks.

---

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

### Explanation

| Instruction | Purpose |
|---|---|
| `FROM python:3.11-slim` | Uses a lightweight Python base image |
| `WORKDIR /app` | Sets the working directory inside the container |
| `COPY requirements.txt .` | Copies the dependency file first for better Docker caching |
| `RUN pip install` | Installs Python dependencies |
| `COPY . .` | Copies application source code into the image |
| `EXPOSE` | Documents the port used by the service |
| `CMD ["python", "app.py"]` | Starts the Flask application |

---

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

---

## ☸️ Kubernetes Deployment

### Namespace

The `namespace.yaml` file creates a dedicated Kubernetes namespace for the application.

```yaml
apiVersion: v1
kind: Namespace
metadata:
  name: multi-app
```

**Explanation:**  
A namespace helps organize and isolate Kubernetes resources for this project.

### Deployments

Each service has a Kubernetes Deployment:

- `frontend.yaml`
- `login.yaml`
- `payment.yaml`
- `product.yaml`

A Deployment ensures that the required number of Pods are running and automatically replaces unhealthy Pods.

### Services

Kubernetes Services provide stable internal networking for the applications.

```text
Frontend Service → Login Service
Frontend Service → Payment Service
Frontend Service → Product Service
```

### Environment Variables

The frontend uses environment variables to discover backend services:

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
Kubernetes DNS allows services to communicate using their Service names instead of hard-coded IP addresses.

---

## 📈 Horizontal Scaling

The project implements horizontal scaling by running multiple replicas of each application Deployment.

Instead of increasing resources for a single Pod, Kubernetes creates additional Pod replicas for a service.

```text
Low Traffic → 1 Pod
High Traffic → Multiple Pods
```

### Frontend Deployment Replicas

```yaml
replicas: 3
```

The Frontend runs **three replicas**, allowing Kubernetes to distribute traffic across multiple Pods. If one Pod fails, the remaining Pods continue serving user requests.

```text
User Traffic → frontend-service → Frontend Pod 1 / Frontend Pod 2 / Frontend Pod 3
```

### Kubernetes Service Load Balancing

A Kubernetes Service distributes incoming requests across all healthy Pods behind it.

```mermaid
flowchart LR
    A[User Traffic] --> B[Frontend Service]
    B --> C[Frontend Pod 1]
    B --> D[Frontend Pod 2]
    B --> E[Frontend Pod 3]
```

**Explanation:**  
This improves application availability and allows the system to handle more concurrent requests.

### Verify Scaling

```bash
kubectl get deployments -n multi-app
kubectl get pods -n multi-app -o wide
```

---

## 🛡️ Production-Grade Frontend Deployment

The Frontend Deployment implements industry-standard Kubernetes practices for security, reliability, resource management, and high availability.

### High Availability and Horizontal Scaling

```yaml
replicas: 3
```

The Frontend runs **three replicas**, allowing Kubernetes to distribute traffic across multiple Pods. If one Pod fails, the remaining Pods continue serving user requests.

```text
User Traffic → frontend-service → Frontend Pod 1 / Frontend Pod 2 / Frontend Pod 3
```

This improves availability and enables the application to handle more concurrent requests.

### Zero-Downtime Deployments

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxUnavailable: 1
    maxSurge: 1
```

The Deployment uses a **RollingUpdate** strategy to replace old Pods gradually with new Pods.

| Setting | Purpose |
|---|---|
| `maxUnavailable: 1` | Ensures that at most one Pod is unavailable during an update |
| `maxSurge: 1` | Allows Kubernetes to create one additional temporary Pod during rollout |

For example, when updating the Frontend from three replicas to a new version, Kubernetes can temporarily run four Pods while replacing one old Pod. This helps maintain service availability during deployments.

### Rollback Support

```yaml
revisionHistoryLimit: 5
```

Kubernetes retains the last **five ReplicaSet revisions** for the Frontend Deployment.

This makes it possible to inspect previous versions or roll back to a stable release if a new deployment causes issues.

```bash
kubectl rollout history deployment/frontend -n multi-app
kubectl rollout undo deployment/frontend -n multi-app
```

### Least-Privilege Service Account

```yaml
serviceAccountName: frontend-sa
automountServiceAccountToken: false
```

The Frontend Pod uses a dedicated `frontend-sa` ServiceAccount instead of the default ServiceAccount.

Automatic ServiceAccount token mounting is disabled because the Frontend application does not need to communicate with the Kubernetes API.

This reduces the risk of token misuse if the Pod is compromised.

### Pod-Level Security Hardening

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 10001
  runAsGroup: 10001
  seccompProfile:
    type: RuntimeDefault
```

The Frontend Pod is configured to:

- Run as a non-root user
- Use a non-root UID and GID (`10001`)
- Apply the Kubernetes default secure seccomp profile

Running as a non-root user reduces the impact of a container compromise because the process does not have root-level permissions.

The `RuntimeDefault` seccomp profile restricts potentially dangerous Linux system calls and improves container security.

### Container-Level Security Hardening

```yaml
securityContext:
  allowPrivilegeEscalation: false
  readOnlyRootFilesystem: true
  capabilities:
    drop:
      - ALL
```

The Frontend container is hardened using:

- `allowPrivilegeEscalation: false` — prevents a process from gaining additional privileges
- `readOnlyRootFilesystem: true` — prevents modification of the container filesystem
- `capabilities.drop: ALL` — removes all Linux capabilities

This is a strong **defense-in-depth** approach. Even if an attacker exploits the application, they have limited ability to escalate privileges, modify system files, or abuse kernel capabilities.

### Resource Requests and Limits

```yaml
resources:
  requests:
    cpu: "50m"
    memory: "64Mi"
  limits:
    cpu: "250m"
    memory: "128Mi"
```

The Frontend container defines CPU and memory requests and limits.

| Setting | Purpose |
|---|---|
| `requests.cpu: 50m` | Reserves 0.05 CPU core for scheduling |
| `requests.memory: 64Mi` | Reserves 64 MiB of memory |
| `limits.cpu: 250m` | Limits the container to 0.25 CPU core |
| `limits.memory: 128Mi` | Limits the container to 128 MiB of memory |

Resource requests help the Kubernetes scheduler place Pods on nodes with enough available capacity. Resource limits prevent a single Frontend Pod from consuming excessive resources and affecting other workloads.

### Temporary Writable Storage

```yaml
volumeMounts:
  - name: tmp
    mountPath: /tmp

volumes:
  - name: tmp
    emptyDir: {}
```

Because the container uses a read-only root filesystem, an `emptyDir` volume is mounted at `/tmp`.

This provides temporary writable storage for the application without allowing writes to the main container filesystem.

The data in this volume is deleted when the Pod is removed.

### Internal Service Exposure

```yaml
type: ClusterIP
```

The Frontend Service uses a `ClusterIP`, meaning it is accessible only inside the Kubernetes cluster.

External user traffic reaches the Frontend through **Envoy Gateway** and the HTTPRoute, rather than directly exposing the Frontend Service to the internet.

```text
External User → Envoy Gateway → HTTPRoute → frontend-service → Frontend Pods
```

The Service selects Frontend Pods using the `app: frontend` label and forwards traffic from Service port `8000` to container port `8000`.

### Recommended Improvement: Health Probes

The Frontend Deployment can be improved by adding liveness and readiness probes:

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 8000
  initialDelaySeconds: 5
  periodSeconds: 10

readinessProbe:
  httpGet:
    path: /health
    port: 8000
  initialDelaySeconds: 3
  periodSeconds: 5
```

- **Liveness probe:** Restarts unhealthy containers.
- **Readiness probe:** Prevents traffic from being routed to Pods that are not ready.

These probes improve application reliability and help Kubernetes make better traffic-routing decisions.

---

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

---

## 🛡️ Cilium Network Policies

The project implements a zero-trust networking model using Cilium NetworkPolicies.

| File | Purpose |
|---|---|
| `01-default-deny.yaml` | Denies all incoming traffic by default |
| `02-allow-dns.yaml` | Allows DNS resolution |
| `03-allow-frontend-entry.yaml` | Allows external traffic to reach the Frontend |
| `04-frontend-to-backends.yaml` | Allows Frontend to communicate with backend services |
| `05-backends-from-frontend.yaml` | Allows backend services to receive traffic from Frontend |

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

---

## 👤 Kubernetes Service Accounts

The project uses Kubernetes Service Accounts to provide workload identity for application Pods.

```text
Pod → Service Account → Kubernetes API / Cloud Resources
```

Service Accounts help follow the principle of least privilege by assigning only the permissions required by each workload.

---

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

---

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

---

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

### 5. Apply Kubernetes Resources

```bash
kubectl apply -f k8s/
```

### 6. Verify Resources

```bash
kubectl get namespaces
kubectl get pods
kubectl get services
kubectl get deployments
kubectl get gatewayclass
kubectl get gateway
kubectl get httproute
kubectl get ciliumnetworkpolicies
```

---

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

---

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

### Access Prometheus

```bash
kubectl port-forward svc/prometheus-kube-prometheus-prometheus -n monitoring 9090:9090
```

Open:

```text
http://localhost:9090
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

Test the endpoint:

```bash
curl http://localhost:5000/login
curl http://localhost:5000/health
```

Repeat the same process for the other services using their respective ports.

---

## 📦 Container Images

The project publishes container images to GitHub Container Registry:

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
- Monitor Kubernetes workloads using Prometheus
- Visualize metrics using Grafana dashboards

---

## 🔮 Future Improvements

- Add a real database for products and users
- Implement secure authentication using JWT or OAuth
- Add unit and integration tests
- Add liveness, readiness, and startup probes for improved application reliability
- Add topology spread constraints to distribute Pods across worker nodes
- Add Prometheus alerting rules
- Create custom Grafana dashboards
- Use Helm charts for application deployment
- Add centralized logging using Loki
- Add distributed tracing using Jaeger or Tempo
- Add image signing and supply-chain security
- Add secret management using External Secrets or Vault

---

## 👤 Author

**Rajendra Mutyala**  
GitHub: https://github.com/RajendraMutyala

---

## ⭐ Show Your Support

If you found this project useful, please consider giving it a ⭐ on GitHub!
