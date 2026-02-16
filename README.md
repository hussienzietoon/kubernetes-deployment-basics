# Task 11 - Kubernetes Deployment and Service Setup

This repository contains Kubernetes configuration files for deploying an echo server application using Minikube.

## Components

### 1. Namespace

- Created a new namespace named `app` to isolate the application resources

### 2. Deployment (`deployment.yaml`)

- Name: `hello-minikube`
- Image: `kicbase/echo-server`
- Replicas: 2
- Container Port: 8080

### 3. Service (`service.yaml`)

- Type: NodePort
- Port Mapping:
  - Service Port: 80
  - Target Port: 8080
  - Node Port: 30002
- Selector: Targets pods with label `app: hello-minikube`

## Commands Used

```bash
# Create deployment YAML file
kubectl create deployment hello-minikube --image=kicbase/echo-server --dry-run=client -o yaml > deployment.yaml

# Create namespace
kubectl create ns app

# Apply deployment in the app namespace
kubectl apply -f deployment.yaml -n app

# Apply service in the app namespace
kubectl apply -f service.yaml -n app

# Access the service through Minikube
minikube service service -n app
```

## Accessing the Application

The application can be accessed through the NodePort service on port 30002. When using Minikube, use the `minikube service` command to get the appropriate URL and port mapping.

## Notes

- The deployment creates 2 replicas of the echo-server for high availability
- The service exposes the application using NodePort type, making it accessible from outside the cluster
- The application runs in an isolated namespace called `app`

## Kubernetes Research

### Main Kubernetes Components

1. **Control Plane Components**

   - `kube-apiserver`: API server that exposes the Kubernetes API
   - `etcd`: Consistent and highly-available key-value store for cluster data
   - `kube-scheduler`: Watches for newly created Pods and selects nodes for them to run on
   - `kube-controller-manager`: Runs controller processes (Node Controller, Replication Controller, etc.)
   - `cloud-controller-manager`: Integrates with cloud provider APIs

2. **Node Components**
   - `kubelet`: Agent that runs on each node, ensures containers are running in a Pod
   - `kube-proxy`: Network proxy that maintains network rules on nodes
   - `Container Runtime`: Software responsible for running containers (Docker, containerd, etc.)

### Pod vs Deployment

**Pod**

- Smallest deployable unit in Kubernetes
- Can contain one or more containers
- Shares network namespace and storage
- Ephemeral by nature (no self-healing)
- Direct pod creation is not recommended for production

**Deployment**

- Manages a set of identical pods (replicas)
- Provides declarative updates for Pods
- Ensures desired number of pods are running
- Supports rolling updates and rollbacks
- Manages ReplicaSets under the hood

**Deployment Rollout**

```bash
# Create a deployment
kubectl create deployment myapp --image=myapp:v1

# Update the deployment
kubectl set image deployment/myapp myapp=myapp:v2

# Rollout commands
kubectl rollout status deployment/myapp  # Check status
kubectl rollout history deployment/myapp # View history
kubectl rollout undo deployment/myapp    # Rollback to previous version
kubectl rollout pause deployment/myapp   # Pause rollout
kubectl rollout resume deployment/myapp  # Resume rollout
```

### Volume Types

1. **Ephemeral Volumes**

   - `emptyDir`: Temporary storage for pod lifetime
   - `configMap`: Inject configuration data
   - `secret`: Inject sensitive data
   - `downwardAPI`: Expose pod/container information

2. **Persistent Volumes**

   - `hostPath`: Mounts from host node's filesystem
   - `local`: Local storage device
   - `nfs`: Network File System
   - Cloud Provider Volumes:
     - AWS EBS
     - Azure Disk
     - Google Persistent Disk

3. **Persistent Volume Claims (PVC)**
   - Request for storage by a user
   - Can specify size and access modes
   - Abstracts storage implementation details

### Service Types

1. **ClusterIP (Default)**

   - Internal cluster IP only
   - Accessible only within cluster
   - Used for internal service communication

2. **NodePort**

   - Exposes service on each node's IP
   - Port range: 30000-32767
   - Automatically creates ClusterIP

3. **LoadBalancer**

   - Exposes service externally using cloud provider's load balancer
   - Automatically creates NodePort and ClusterIP

4. **ExternalName**
   - Maps service to DNS name
   - Used for service discovery
   - No proxying involved

### ReplicaSet vs StatefulSet vs DaemonSet

**ReplicaSet**

- Maintains a stable set of replica Pods
- Ensures specified number of identical Pods
- Used by Deployments to manage Pod lifecycle
- Good for stateless applications

**StatefulSet**

- Manages stateful applications
- Provides unique network identities
- Stable, persistent storage
- Ordered deployment and scaling
- Use cases:
  - Databases
  - Distributed systems
  - Applications requiring stable network identifiers

**DaemonSet**

- Ensures all (or some) nodes run a copy of a Pod
- One Pod per node
- Automatically handles new nodes
- Use cases:
  - Monitoring agents
  - Log collectors
  - Node-level storage daemons

**Comparison**
| Feature | ReplicaSet | StatefulSet | DaemonSet |
|---------|------------|-------------|-----------|
| Scaling | Random | Ordered | Node-based |
| Identity | No | Yes | No |
| Storage | Shared | Per Pod | Optional |
| Use Case | Stateless | Stateful | Per-node |
| Naming | Random | Predictable | Node-based |
