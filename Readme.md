# Multi-App Kubernetes

This repository demonstrates a production-oriented Kubernetes deployment setup for a multi-service application. It includes frontend and login workloads deployed in the `multi-app` namespace, with security hardening, resource governance, health checks, secret-based configuration, rolling updates, and internal service discovery.

## Overview

The application consists of:

- **Frontend service** — exposed internally through `frontend-service` on port `8000`
- **Login service** — exposed internally through `login-service` on port `5000`

Both services are deployed as Kubernetes `Deployment` resources and accessed through `ClusterIP` Services inside the `multi-app` namespace.

## Kubernetes Implementations

### Namespace Isolation

All application resources are deployed in the dedicated `multi-app` namespace.

```yaml
metadata:
  name: frontend
  namespace: multi-app
```

Benefits:

- Separates application workloads from other projects or environments
- Makes RBAC, resource quotas, network policies, and cleanup easier to manage
- Provides logical isolation between services

### High Availability

The frontend runs with `3` replicas, while the login service runs with `2` replicas.

```yaml
spec:
  replicas: 3
```

Benefits:

- Provides redundancy if a pod or node fails
- Allows Kubernetes to distribute traffic across multiple instances
- Supports rolling updates without taking the entire service offline

### Rolling Updates

Both Deployments use a controlled `RollingUpdate` strategy.

```yaml
strategy:
  type: RollingUpdate
  rollingUpdate:
    maxUnavailable: 1
    maxSurge: 1
```

Benefits:

- Replaces old pods gradually with new versions
- Limits temporary capacity loss during deployments
- Prevents excessive resource consumption during a release
- Supports safe application updates without a full outage

### Rollback Support

Each Deployment retains the last five revision histories.

```yaml
revisionHistoryLimit: 5
```

Benefits:

- Preserves recent ReplicaSets for rollback
- Enables `kubectl rollout undo` if a release causes issues
- Prevents unbounded revision history from accumulating

Example rollback command:

```bash
kubectl rollout undo deployment/frontend -n multi-app
kubectl rollout undo deployment/login -n multi-app
```

### Label-Based Workload Ownership

Each Deployment uses explicit labels and selectors.

```yaml
selector:
  matchLabels:
    app: frontend
```

Benefits:

- Ensures the Deployment manages only its intended pods
- Prevents accidental adoption of unrelated pods
- Keeps Service routing consistent with the application workload

## Resource Management

CPU and memory requests and limits are defined for both services.

```yaml
resources:
  requests:
    cpu: "50m"
    memory: "64Mi"
  limits:
    cpu: "250m"
    memory: "128Mi"
```

Benefits:

- **Requests** reserve minimum CPU and memory capacity for scheduling
- **Limits** prevent a container from consuming excessive node resources
- Improves cluster capacity planning and workload isolation
- Reduces the risk of resource contention between services

## Security Hardening

### Dedicated Service Accounts

Both workloads use dedicated Kubernetes service accounts.

```yaml
serviceAccountName: frontend-sa
serviceAccountName: login-sa
```

Benefits:

- Avoids using the default service account
- Enables fine-grained RBAC permissions per workload
- Follows the principle of least privilege

### No Automatic API Token Mounting

Automatic service account token mounting is disabled.

```yaml
automountServiceAccountToken: false
```

Benefits:

- Prevents unnecessary Kubernetes API credentials from being available inside pods
- Reduces the attack surface if a container is compromised
- Follows security best practices for workloads that do not need Kubernetes API access

### Non-Root Container Execution

Both pods run as non-root users and groups.

```yaml
securityContext:
  runAsNonRoot: true
  runAsUser: 10001
  runAsGroup: 10001
```

Benefits:

- Prevents containers from running with root privileges
- Reduces the impact of a container compromise
- Aligns with common container security baselines

### Seccomp Profile

The `RuntimeDefault` seccomp profile is enabled.

```yaml
seccompProfile:
  type: RuntimeDefault
```

Benefits:

- Restricts potentially dangerous system calls
- Adds an additional layer of runtime protection
- Uses a secure default profile supported by container runtimes

### Privilege Escalation Disabled

Privilege escalation is disabled at the container level.

```yaml
allowPrivilegeEscalation: false
```

Benefits:

- Prevents a process from gaining more privileges than its parent process
- Reduces the risk of privilege-escalation attacks
- Supports a least-privilege container security model

### Read-Only Root Filesystem

The root filesystem is mounted as read-only.

```yaml
readOnlyRootFilesystem: true
```

Benefits:

- Prevents attackers or application bugs from modifying system files
- Encourages immutable container behavior
- Makes the container runtime more secure and predictable

### Linux Capabilities Dropped

All Linux capabilities are dropped.

```yaml
capabilities:
  drop:
    - ALL
```

Benefits:

- Removes unnecessary kernel-level privileges
- Reduces the potential impact of a container compromise
- Follows the principle of least privilege

### Temporary Writable Storage

Because the root filesystem is read-only, each pod mounts an `emptyDir` volume at `/tmp`.

```yaml
volumeMounts:
  - name: tmp
    mountPath: /tmp

volumes:
  - name: tmp
    emptyDir: {}
```

Benefits:

- Provides a writable location for temporary files
- Preserves the read-only root filesystem security control
- Uses ephemeral storage that is automatically removed with the pod

### Python Runtime Optimization

Python bytecode generation is disabled.

```yaml
env:
  - name: PYTHONDONTWRITEBYTECODE
    value: "1"
```

Benefits:

- Prevents Python from writing `.pyc` files at runtime
- Complements the read-only root filesystem configuration
- Reduces unnecessary writes inside the container

## Health Checks

The login service includes both readiness and liveness probes.

### Readiness Probe

The readiness probe determines whether a pod is ready to receive traffic.

```yaml
readinessProbe:
  httpGet:
    path: /health
    port: 5000
  initialDelaySeconds: 5
  periodSeconds: 10
```

Benefits:

- Prevents traffic from being routed to a pod before it is ready
- Protects users from failed or incomplete application instances
- Improves reliability during startup, restarts, and rolling updates

### Liveness Probe

The liveness probe detects whether an application is still healthy.

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 5000
  initialDelaySeconds: 10
  periodSeconds: 20
```

Benefits:

- Automatically restarts unhealthy or hung containers
- Improves application self-healing
- Helps maintain service availability during runtime failures

## Secret-Based Configuration

The login service injects credentials from a Kubernetes Secret instead of hard-coding them in the manifest.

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

Benefits:

- Keeps sensitive values out of the container image
- Separates configuration from application code
- Enables Kubernetes-native secret management
- Reduces the risk of exposing credentials in source control

The expected Secret can be created as follows:

```bash
kubectl create secret generic login-credentials \
  --namespace multi-app \
  --from-literal=USERNAME='your-username' \
  --from-literal=PASSWORD='your-password'
```

For production, use a secrets-management solution such as External Secrets Operator, HashiCorp Vault, AWS Secrets Manager, or Google Secret Manager where appropriate.

## Service Discovery

Both applications are exposed through internal `ClusterIP` Services.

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

Benefits:

- Provides stable internal DNS names for services
- Load-balances traffic across healthy pods
- Keeps services private within the cluster
- Enables service-to-service communication without exposing services publicly

Example internal DNS names:

```text
frontend-service.multi-app.svc.cluster.local:8000
login-service.multi-app.svc.cluster.local:5000
```

## Deployment Commands

Apply the Kubernetes manifests:

```bash
kubectl apply -f k8s/frontend.yaml
kubectl apply -f k8s/login.yaml
```

Verify Deployments:

```bash
kubectl get deployments -n multi-app
```

Verify pods:

```bash
kubectl get pods -n multi-app
```

Verify Services:

```bash
kubectl get services -n multi-app
```

Check rollout status:

```bash
kubectl rollout status deployment/frontend -n multi-app
kubectl rollout status deployment/login -n multi-app
```

View pod logs:

```bash
kubectl logs -l app=frontend -n multi-app
kubectl logs -l app=login -n multi-app
```

## Future Enhancements

The following improvements can further strengthen the deployment:

- Add a `startupProbe` for applications that require additional initialization time
- Add `PodDisruptionBudget` resources to protect availability during node drains or cluster upgrades
- Add topology spread constraints or pod anti-affinity to distribute replicas across nodes or availability zones
- Add `NetworkPolicy` resources to restrict which workloads can communicate with the frontend and login services
- Add graceful shutdown configuration using `terminationGracePeriodSeconds` and optional `preStop` hooks
- Pin container images using immutable digests for stronger supply-chain integrity
- Use separate readiness and liveness endpoints, such as `/readyz` and `/healthz`
- Add Horizontal Pod Autoscaler (HPA) for automatic scaling based on CPU, memory, or custom metrics
- Integrate external secret management for credential rotation and auditing
- Add ingress or API gateway configuration for controlled external access
