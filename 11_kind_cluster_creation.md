# Creating a Kind Cluster: Step-by-Step Guide

## Prerequisites

**What you need before starting:**
- Docker installed and running
- Kind binary installed
- kubectl installed
- Basic understanding of Kubernetes concepts
- Terminal access with proper permissions

**Required setup:**
- Minimum 8GB RAM available
- 2 CPU cores minimum
- 20GB free disk space
- Docker daemon running

**Estimated reading time:** 25-30 minutes

---

## 1. Introduction

### Why This Topic Matters

Creating a local Kubernetes cluster is the **first hands-on step** toward learning ArgoCD. Kind (Kubernetes in Docker) provides a **production-like environment** on your laptop without expensive cloud costs.

**What makes this chapter crucial:**
- Learn to create multi-node Kubernetes clusters locally
- Understand cluster configuration options
- Practice troubleshooting cluster issues
- Build foundation for ArgoCD installation
- Zero cloud costs while learning

**Real-World Value:**
```
Local Kind Cluster:
✓ Test configurations before production
✓ Practice disaster recovery
✓ Learn Kubernetes safely
✓ Save cloud costs (~$100+/month)
✓ Work offline
✓ Fast cluster creation/destruction
```

### What You'll Learn in This Chapter

1. **Understanding Kind architecture** and how it works
2. **Creating simple single-node clusters** for quick testing
3. **Building multi-node clusters** (1 control plane + 2 workers)
4. **Configuring Kind** with custom YAML files
5. **Port mapping** for accessing services
6. **Verifying cluster health** and troubleshooting
7. **Managing multiple clusters** simultaneously
8. **Deleting and recreating clusters**

### The Problem Being Solved

**Without Kind:**
```
❌ Expensive cloud Kubernetes ($100+/month)
❌ Complex local setup (minikube, k3s alternatives)
❌ Can't practice destructive testing safely
❌ Slow feedback loops deploying to cloud
❌ Need internet connection always
```

**With Kind:**
```
✅ Free local Kubernetes
✅ Create cluster in 1-2 minutes
✅ Delete and recreate anytime
✅ Multi-cluster testing on one machine
✅ Work offline after initial setup
✅ Perfect for learning and CI/CD pipelines
```

---

## 2. Concept Overview

### Understanding Kind Architecture

```
Your Machine (Linux/macOS/Windows WSL)
│
├─ Docker Engine (Container Runtime)
│  │
│  ├─ Kind Control Plane Container
│  │  └─ Kubernetes Master Components
│  │     ├─ API Server
│  │     ├─ Scheduler
│  │     ├─ Controller Manager
│  │     └─ etcd
│  │
│  ├─ Kind Worker Node Container 1
│  │  └─ Kubernetes Node Components
│  │     ├─ kubelet
│  │     ├─ kube-proxy
│  │     └─ Container runtime (containerd)
│  │
│  └─ Kind Worker Node Container 2
│     └─ Kubernetes Node Components
│        ├─ kubelet
│        ├─ kube-proxy
│        └─ Container runtime
│
└─ kubectl (Your local machine)
   └─ Communicates with API Server
```

### How Kind Works

**The Magic:**
```
1. Kind creates Docker containers
2. Each container runs systemd
3. Inside systemd, Kubernetes components run
4. Containers act like separate machines
5. Networking between containers = cluster networking
6. Result: Full Kubernetes cluster in Docker!
```

**Why Containers as Nodes?**
```
Traditional VM-based K8s:
├─ Each node = separate VM
├─ Heavy resource usage
├─ Slow startup (minutes)
└─ Complex networking

Kind (Containers as Nodes):
├─ Each node = Docker container
├─ Light resource usage
├─ Fast startup (30-60 seconds)
└─ Simple networking
```

### Kind vs Other Local Kubernetes Solutions

```
┌──────────────┬─────────┬───────────┬──────────────┬─────────┐
│ Tool         │ Speed   │ Resources │ Multi-Node   │ CI/CD   │
├──────────────┼─────────┼───────────┼──────────────┼─────────┤
│ Kind         │ ⚡⚡⚡    │ Low       │ ✅ Easy      │ ✅ Yes  │
│ Minikube     │ ⚡⚡     │ Medium    │ ⚠️ Complex   │ ⚠️ OK   │
│ k3d          │ ⚡⚡⚡    │ Low       │ ✅ Easy      │ ✅ Yes  │
│ Docker Desk. │ ⚡      │ High      │ ❌ No        │ ❌ No   │
│ MicroK8s     │ ⚡⚡     │ Medium    │ ⚠️ Complex   │ ⚠️ OK   │
└──────────────┴─────────┴───────────┴──────────────┴─────────┘
```

**Why Kind for This Course:**
- Fast and lightweight
- True multi-node clusters
- Used in Kubernetes project itself
- Perfect for CI/CD pipelines
- Great documentation

---

## 3. Core Theory

### Cluster Topologies

**Single-Node Cluster (Development):**
```
┌─────────────────────────────────┐
│  Control Plane + Worker (1 node)│
│  ├─ API Server                  │
│  ├─ Scheduler                   │
│  ├─ Controller Manager          │
│  ├─ etcd                        │
│  └─ Can also run workloads      │
└─────────────────────────────────┘

Use case: Quick testing, learning basics
```

**Multi-Node Cluster (Recommended):**
```
┌─────────────────────┐
│  Control Plane      │
│  (Master node only) │
│  ├─ API Server      │
│  ├─ Scheduler       │
│  ├─ etcd            │
│  └─ No workloads    │
└─────────────────────┘
         │
    ┌────┴────┐
    │         │
┌───▼───┐ ┌──▼────┐
│Worker1│ │Worker2│
│Runs   │ │Runs   │
│Pods   │ │Pods   │
└───────┘ └───────┘

Use case: Production-like testing, learning scheduling
```

### Port Mapping Concept

**Why Port Mapping Matters:**
```
Problem:
├─ Services run inside containers
├─ Containers have internal IPs
├─ Your machine can't access directly
└─ Need to expose ports

Solution (Port Mapping):
├─ Map container port → host machine port
├─ Example: Container:8080 → Host:8080
├─ Now access via localhost:8080
└─ Essential for ArgoCD UI access
```

**Port Mapping Example:**
```yaml
extraPortMappings:
  - containerPort: 30080    # Port inside container
    hostPort: 30080         # Port on your machine
    protocol: TCP
```

### Networking in Kind

**Default CNI: kindnet**
```
What it provides:
├─ Pod-to-Pod communication
├─ Service discovery
├─ Simple and lightweight
├─ Sufficient for most learning
└─ Can replace with Calico, Flannel, etc.
```

---

## 4. Step-by-Step Walkthrough

### Phase 1: Create a Simple Cluster (Quick Start)

**Simplest Command (One Node):**
```bash
# Create default cluster named "kind"
kind create cluster

# Expected output:
# Creating cluster "kind" ...
# ✓ Ensuring node image (kindest/node:v1.27.3) 🖼
# ✓ Preparing nodes 📦
# ✓ Writing configuration 📜
# ✓ Starting control-plane 🕹️
# ✓ Installing CNI 🔌
# ✓ Installing StorageClass 💾
# Set kubectl context to "kind-kind"
# You can now use your cluster with:
# kubectl cluster-info --context kind-kind

# Time taken: 30-60 seconds
```

**What Just Happened:**
```
1. Kind downloaded node image (if not cached)
   └─ Image: kindest/node:v1.27.3 (~300MB)
   
2. Created one Docker container
   └─ Acting as control-plane + worker
   
3. Installed networking (CNI)
   └─ Pods can communicate
   
4. Configured kubectl context
   └─ kubectl commands now target this cluster
   
5. Cluster is ready!
```

**Verify the Cluster:**
```bash
# Check cluster info
kubectl cluster-info

# Expected output:
# Kubernetes control plane is running at https://127.0.0.1:xxxxx
# CoreDNS is running at https://127.0.0.1:xxxxx/api/v1/namespaces/kube-system/services/kube-dns:dns/proxy

# Get nodes
kubectl get nodes

# Expected output:
# NAME                 STATUS   ROLES           AGE   VERSION
# kind-control-plane   Ready    control-plane   1m    v1.27.3

# Check running pods
kubectl get pods -A

# Shows system pods:
# - kube-apiserver
# - kube-controller-manager
# - kube-scheduler
# - etcd
# - coredns
# - kindnet (CNI)
# - kube-proxy
```

---

### Phase 2: Create Multi-Node Cluster with Configuration

**Why Multi-Node?**
```
Benefits:
✓ Learn pod scheduling across nodes
✓ Test node affinity and taints
✓ Understand service load balancing
✓ Practice node failures
✓ More realistic environment
```

#### Step 2.1: Create Configuration File

```bash
# Create configuration file
vi kind-config.yaml

# Or use nano/your preferred editor
```

**Basic Multi-Node Configuration:**
```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
  - role: worker
  - role: worker
```

**This Creates:**
- 1 control-plane node (master)
- 2 worker nodes
- Total: 3 containers

#### Step 2.2: Enhanced Configuration with Port Mapping

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  # Control plane node
  - role: control-plane
    extraPortMappings:
      # Map port 30080 for accessing services
      - containerPort: 30080
        hostPort: 30080
        protocol: TCP
      # Map port 30443 for HTTPS services
      - containerPort: 30443
        hostPort: 30443
        protocol: TCP
  
  # Worker node 1
  - role: worker
  
  # Worker node 2
  - role: worker
```

**Configuration Explained:**
```yaml
kind: Cluster                           # Resource type
apiVersion: kind.x-k8s.io/v1alpha4     # API version

nodes:                                  # List of nodes to create
  - role: control-plane                # Master node
    extraPortMappings:                 # Expose ports
      - containerPort: 30080           # Port inside container
        hostPort: 30080                # Port on your machine
        protocol: TCP                  # Protocol type
      - containerPort: 30443
        hostPort: 30443
        protocol: TCP
  
  - role: worker                       # Worker node 1
  - role: worker                       # Worker node 2
```

**Why Port 30080 and 30443?**
```
Kubernetes NodePort range: 30000-32767

30080: HTTP services (common convention)
30443: HTTPS services (common convention)

Later we'll use these for ArgoCD UI access!
```

#### Step 2.3: Create Cluster with Configuration

```bash
# Create cluster with custom config
kind create cluster --name argocd-cluster --config kind-config.yaml

# Breakdown:
# --name argocd-cluster : Custom cluster name
# --config kind-config.yaml : Use our configuration file

# Expected output:
# Creating cluster "argocd-cluster" ...
# ✓ Ensuring node image (kindest/node:v1.27.3) 🖼
# ✓ Preparing nodes 📦 📦 📦
# ✓ Writing configuration 📜
# ✓ Starting control-plane 🕹️
# ✓ Installing CNI 🔌
# ✓ Installing StorageClass 💾
# ✓ Joining worker nodes 🚜
# Set kubectl context to "kind-argocd-cluster"
# You can now use your cluster with:
# kubectl cluster-info --context kind-argocd-cluster

# Notice: 📦 📦 📦 (3 nodes being prepared!)
# Time: 1-2 minutes
```

**What's Happening Behind the Scenes:**
```
1. Kind creates 3 Docker containers
   ├─ argocd-cluster-control-plane
   ├─ argocd-cluster-worker
   └─ argocd-cluster-worker2

2. Control plane container starts
   ├─ Initializes Kubernetes
   ├─ Creates certificates
   └─ Starts API server, scheduler, etcd

3. Worker nodes join cluster
   ├─ Connect to API server
   ├─ Start kubelet
   └─ Ready to run workloads

4. Networking configured
   ├─ CNI installed
   ├─ Pod network established
   └─ Service network configured

5. kubectl context updated
   └─ Points to new cluster
```

---

### Phase 3: Verify Multi-Node Cluster

**Check Cluster Nodes:**
```bash
# List all nodes
kubectl get nodes

# Expected output:
# NAME                           STATUS   ROLES           AGE   VERSION
# argocd-cluster-control-plane   Ready    control-plane   2m    v1.27.3
# argocd-cluster-worker          Ready    <none>          2m    v1.27.3
# argocd-cluster-worker2         Ready    <none>          2m    v1.27.3

# Status: Ready = Node is healthy and ready
# Roles: control-plane vs <none> (worker)
# Age: Time since node joined cluster
```

**Check Node Details:**
```bash
# Detailed info about nodes
kubectl get nodes -o wide

# Shows:
# - Internal IPs
# - OS
# - Kernel version
# - Container runtime
# - Kubelet version
```

**Check Docker Containers:**
```bash
# List Kind containers
docker ps

# Expected output:
# CONTAINER ID   IMAGE                  STATUS    PORTS                       NAMES
# abc123         kindest/node:v1.27.3   Up 3min   0.0.0.0:30080->30080/tcp   argocd-cluster-control-plane
# def456         kindest/node:v1.27.3   Up 3min                               argocd-cluster-worker
# ghi789         kindest/node:v1.27.3   Up 3min                               argocd-cluster-worker2

# Notice: Port mapping on control-plane (0.0.0.0:30080->30080/tcp)
```

**Check System Pods:**
```bash
# View all system pods
kubectl get pods -A

# Or namespace-specific:
kubectl get pods -n kube-system

# Should see:
# - coredns pods (DNS)
# - etcd-xxx (Database)
# - kube-apiserver-xxx
# - kube-controller-manager-xxx
# - kube-proxy-xxx (on each node)
# - kube-scheduler-xxx
# - kindnet-xxx (CNI, on each node)

# All should be Running
```

**Check Cluster Info:**
```bash
# Cluster information
kubectl cluster-info

# Shows:
# - Kubernetes control plane URL
# - CoreDNS URL
# - Confirms cluster is accessible
```

---

### Phase 4: Understanding the Created Cluster

**Inspect a Node Container:**
```bash
# Enter control-plane container
docker exec -it argocd-cluster-control-plane bash

# You're now inside the "node"
# Run commands:
crictl ps          # List containers (Kubernetes pods)
systemctl status kubelet  # Check kubelet service
ps aux | grep kube        # See Kubernetes processes

# Exit container
exit
```

**Check Kubernetes Versions:**
```bash
# kubectl version
kubectl version --short

# Output shows:
# Client Version: v1.28.4  (your kubectl)
# Server Version: v1.27.3  (Kind cluster)

# Note: Client and server can have minor version differences
```

**View Node Resources:**
```bash
# Resource usage
kubectl top nodes

# If metrics-server not installed:
# Error: Metrics API not available

# Install metrics-server (optional):
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml

# Wait 1 minute, then:
kubectl top nodes
# Shows CPU and Memory usage per node
```

---

### Phase 5: Testing the Cluster

**Deploy a Test Application:**
```bash
# Create nginx deployment
kubectl create deployment nginx --image=nginx

# Wait for pod to be ready
kubectl wait --for=condition=ready pod -l app=nginx --timeout=60s

# Check deployment
kubectl get deployments
# NAME    READY   UP-TO-DATE   AVAILABLE   AGE
# nginx   1/1     1            1           30s

# Check which node pod is running on
kubectl get pods -o wide
# Shows node assignment (worker or worker2)
```

**Expose as Service:**
```bash
# Expose deployment
kubectl expose deployment nginx --port=80 --type=NodePort

# Get service details
kubectl get svc nginx
# Shows NodePort (30000-32767 range)

# Test access (from within cluster)
kubectl run curl --image=curlimages/curl -i --tty --rm -- curl http://nginx
# Should show nginx welcome page HTML
```

**Clean Up Test:**
```bash
# Delete test resources
kubectl delete deployment nginx
kubectl delete service nginx

# Verify deletion
kubectl get deployments
kubectl get services
```

---

### Phase 6: Managing Multiple Clusters

**List All Clusters:**
```bash
# Show all Kind clusters
kind get clusters

# Output might show:
# argocd-cluster
# kind (if you created default earlier)
```

**Switch Between Clusters:**
```bash
# List kubectl contexts
kubectl config get-contexts

# Shows all available clusters
# * marks current cluster

# Switch to different cluster
kubectl config use-context kind-kind

# Switch back to argocd-cluster
kubectl config use-context kind-argocd-cluster

# Verify current context
kubectl config current-context
# Output: kind-argocd-cluster
```

**Create Additional Cluster:**
```bash
# Create another cluster for testing
kind create cluster --name testing-cluster

# Now you have multiple clusters
kind get clusters
# Output:
# argocd-cluster
# testing-cluster
```

---

### Phase 7: Cluster Cleanup

**Delete Specific Cluster:**
```bash
# Delete the testing cluster
kind delete cluster --name testing-cluster

# Confirmation output:
# Deleting cluster "testing-cluster" ...

# Verify deletion
kind get clusters
# Should not show testing-cluster

# Docker containers also removed
docker ps | grep testing-cluster
# (empty output)
```

**Delete All Clusters:**
```bash
# Delete argocd-cluster
kind delete cluster --name argocd-cluster

# Time: 5-10 seconds
# Completely removes:
# - All Docker containers
# - kubectl context
# - Cluster configuration
```

**When to Delete Clusters:**
```
Delete when:
✓ Cluster is corrupted
✓ Testing different configurations
✓ Freeing system resources
✓ Starting fresh

Keep when:
✓ Actively using for ArgoCD
✓ Running applications
✓ During this course
```

---

## 5. Practical Examples

### Example 1: Cluster for ArgoCD Course

```yaml
# kind-argocd-config.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
name: argocd-learning
nodes:
  - role: control-plane
    extraPortMappings:
      # ArgoCD UI HTTP
      - containerPort: 30080
        hostPort: 30080
        protocol: TCP
      # ArgoCD UI HTTPS
      - containerPort: 30443
        hostPort: 30443
        protocol: TCP
      # Custom app port
      - containerPort: 30090
        hostPort: 30090
        protocol: TCP
  - role: worker
    labels:
      workload-type: frontend
  - role: worker
    labels:
      workload-type: backend
```

**Create cluster:**
```bash
kind create cluster --config kind-argocd-config.yaml
```

**Benefits:**
- Custom node labels for pod scheduling
- Multiple exposed ports
- Production-like multi-node setup

---

### Example 2: High-Availability Cluster (Advanced)

```yaml
# kind-ha-config.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  # 3 control-plane nodes for HA
  - role: control-plane
  - role: control-plane
  - role: control-plane
  # 3 worker nodes
  - role: worker
  - role: worker
  - role: worker
```

**Use case:**
- Learning HA Kubernetes
- Testing control plane failures
- Advanced ArgoCD setup

---

## 6. Deep Dive

### How Kind Manages Networking

**Container Networking:**
```
Docker creates a bridge network:
├─ Name: kind
├─ Subnet: 172.18.0.0/16 (typical)
├─ All Kind containers connected
└─ Containers can communicate

Within cluster:
├─ Pod Network: 10.244.0.0/16 (managed by CNI)
├─ Service Network: 10.96.0.0/12
└─ DNS: CoreDNS resolves service names
```

**Port Mapping Flow:**
```
Browser: localhost:30080
    ↓
Host Machine: Port 30080
    ↓
Docker Port Forward
    ↓
Container: Port 30080
    ↓
Kubernetes NodePort Service
    ↓
Pod: Port 8080 (ArgoCD)
```

### Resource Allocation

**Per-Node Resource Usage:**
```
Control Plane Container:
├─ RAM: ~500MB base + workload
├─ CPU: ~0.2 cores base
└─ Disk: ~500MB

Worker Container:
├─ RAM: ~300MB base + pods
├─ CPU: ~0.1 cores base
└─ Disk: ~300MB

3-Node Cluster Total:
├─ RAM: ~2-3GB (including workloads)
├─ CPU: ~0.5-1 core
└─ Disk: ~2GB
```

---

## 7. Trade-offs & Pitfalls

**Pitfall 1: Insufficient Resources**
```
Symptom: Cluster creation hangs or fails

Cause: Not enough RAM/CPU

Solution:
- Close unnecessary applications
- Increase Docker Desktop resources
- Use single-node cluster for testing
```

**Pitfall 2: Forgot Port Mapping**
```
Symptom: Can't access ArgoCD UI later

Problem: Created cluster without port mapping

Solution:
# Can't modify existing cluster
# Must delete and recreate
kind delete cluster --name argocd-cluster
kind create cluster --name argocd-cluster --config kind-config.yaml

Prevention: Always use config file!
```

**Pitfall 3: Multiple Clusters Confusion**
```
Symptom: kubectl commands affect wrong cluster

Cause: Wrong context active

Solution:
# Always check current context
kubectl config current-context

# Switch explicitly
kubectl config use-context kind-argocd-cluster
```

---

## 8. Mental Models & Analogies

### The Office Building Analogy

```
Kubernetes Cluster = Office Building

Control Plane (Master):
└─ Building management office
   ├─ Assigns employees to floors (Scheduler)
   ├─ Maintains building records (etcd)
   └─ Manages building operations (Controller)

Worker Nodes:
└─ Office floors where work happens
   ├─ Employees (Pods) work here
   ├─ Floor manager (kubelet) oversees
   └─ Each floor has resources (CPU/RAM)

Kind Trick:
└─ Each "floor" is actually a container
   └─ Entire building runs in Docker!
   └─ Fast to build/demolish entire building
```

---

## 9. Troubleshooting Guide

**Q: "kind create cluster fails with 'Docker not running'"**

**A:**
```bash
# Check Docker status
docker ps

# If error, start Docker
sudo systemctl start docker  # Linux
# OR start Docker Desktop app  # macOS/Windows

# Retry cluster creation
```

**Q: "Nodes show NotReady status"**

**A:**
```bash
# Check node details
kubectl describe node argocd-cluster-control-plane

# Look for events/errors

# Common causes:
# - CNI not installed (kindnet issue)
# - Resource exhaustion

# Solution: Delete and recreate
kind delete cluster --name argocd-cluster
kind create cluster --name argocd-cluster --config kind-config.yaml
```

**Q: "Can't access services on NodePort"**

**A:**
```bash
# Verify port mapping in config
cat kind-config.yaml | grep -A 3 extraPortMappings

# Check Docker port mapping
docker ps | grep control-plane

# Ensure service uses mapped port range
kubectl get svc
# NodePort should match extraPortMappings
```

---

## 10. Key Takeaways

✅ **Kind creates K8s clusters using Docker containers** as nodes

✅ **Multi-node clusters** provide realistic production-like environment

✅ **Port mapping essential** for accessing services (ArgoCD UI)

✅ **Configuration files** make cluster creation reproducible

✅ **Cluster creation takes 1-2 minutes** - very fast!

✅ **Use `kind get clusters`** to list all clusters

✅ **Always verify with `kubectl get nodes`** after creation

✅ **Delete and recreate freely** - no cloud costs!

---

## 11. Practice Exercises

### Exercise 1: Create and Verify Cluster

1. Create a 3-node cluster with port mapping
2. Verify all nodes are Ready
3. Deploy nginx and check which node it runs on
4. Delete the cluster

### Exercise 2: Multiple Clusters

1. Create 2 different clusters (dev, staging)
2. Practice switching kubectl context
3. Deploy different apps to each
4. Compare resource usage

### Exercise 3: Configuration Mastery

Create a cluster with:
- 1 control plane
- 3 workers with custom labels
- Port mappings: 30080, 30443, 31000-31003
- Test deploying apps to specific labeled nodes

---

## 12. Further Reading

**Next Chapter:** Installing ArgoCD using Helm

**Official Documentation:**
- Kind: https://kind.sigs.k8s.io/
- Kind Configuration: https://kind.sigs.k8s.io/docs/user/configuration/

**Useful Commands Reference:**
```bash
# Create cluster
kind create cluster --name NAME --config FILE

# Delete cluster
kind delete cluster --name NAME

# List clusters
kind get clusters

# Get kubeconfig
kind get kubeconfig --name NAME

# Load Docker image into cluster
kind load docker-image IMAGE:TAG --name NAME
```

---

## Conclusion

**What You Accomplished:**

You now have:
- ✅ Working multi-node Kubernetes cluster
- ✅ Understanding of Kind architecture
- ✅ Ability to create/delete clusters quickly
- ✅ Port mapping configured for ArgoCD
- ✅ Cluster verification skills

**Cluster Configuration Used:**
```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
    extraPortMappings:
      - containerPort: 30080
        hostPort: 30080
      - containerPort: 30443
        hostPort: 30443
  - role: worker
  - role: worker
```

**Your Cluster is Ready for ArgoCD Installation!**

In the next chapter, we'll install ArgoCD using Helm on this cluster. 🚀
