# Setting up ArgoCD on Kind Cluster: Complete Installation Guide

## Prerequisites

**What you need to know before reading this:**
- Completion of Chapters 1-9 (especially Chapter 8: Architecture)
- Basic Linux command line skills
- Understanding of Kubernetes concepts
- Familiarity with kubectl commands

**Required setup or installations:**
- A Linux machine (Ubuntu recommended) or macOS
- AWS EC2 instance (t2.large - 2 CPU, 8GB RAM) OR local machine with 8GB+ RAM
- Internet connection for downloading packages
- GitHub/GitLab account for Git operations

**Estimated reading time:** 45-50 minutes (setup time: 30-45 minutes)

---

## 1. Introduction

### Why This Topic Matters

You've learned the theory - now it's time to **get your hands dirty**!

This chapter transforms concepts into reality. You'll:
1. Set up a complete environment from scratch
2. Install all prerequisites step by step
3. Create a local Kubernetes cluster using Kind
4. Install ArgoCD (two methods)
5. Access the ArgoCD UI
6. Deploy your first application

By the end, you'll have a **fully functional ArgoCD setup** ready for the rest of the course.

### What You'll Learn in This Chapter

1. **Environment setup** (AWS EC2 or local machine)
2. **Installing prerequisites:** Docker, Kind, kubectl, Helm
3. **Creating Kind cluster** with custom configuration
4. **Installing ArgoCD via Helm** (production method)
5. **Installing ArgoCD via manifests** (alternative method)
6. **Accessing ArgoCD UI** via port forwarding
7. **Initial ArgoCD configuration** and login
8. **Troubleshooting common issues** during setup

### Why Use Kind (Kubernetes in Docker)?

**Kind = Kubernetes in Docker**

```
Benefits:
├── Runs locally (no cloud costs)
├── Fast to create/destroy
├── Perfect for learning and testing
├── Multi-node clusters supported
├── Production-like setup
└── Works on Linux, macOS, Windows

Perfect for this course!
```

**Production Alternative:**
- In production, you'd use EKS, GKE, AKS, or self-managed K8s
- Everything we learn works the same way
- Kind is just for learning environment

---

## 2. Concept Overview

### Our Target Architecture

```
┌──────────────────────────────────────────────────┐
│         AWS EC2 Instance (or Local Machine)       │
│         Ubuntu 24.04, t2.large (2 CPU, 8GB RAM)  │
│                                                   │
│  ┌─────────────────────────────────────────────┐ │
│  │            Docker Engine                     │ │
│  │                                              │ │
│  │  ┌────────────────────────────────────────┐ │ │
│  │  │    Kind Cluster (Kubernetes)           │ │ │
│  │  │                                        │ │ │
│  │  │  ┌──────────┐  ┌──────────┐          │ │ │
│  │  │  │ Control  │  │ Worker   │          │ │ │
│  │  │  │ Plane    │  │ Node 1   │          │ │ │
│  │  │  └──────────┘  └──────────┘          │ │ │
│  │  │       ┌──────────┐                    │ │ │
│  │  │       │ Worker   │                    │ │ │
│  │  │       │ Node 2   │                    │ │ │
│  │  │       └──────────┘                    │ │ │
│  │  │                                        │ │ │
│  │  │  ┌──────────────────────────────────┐ │ │ │
│  │  │  │   ArgoCD (in argocd namespace)   │ │ │ │
│  │  │  │   - API Server                   │ │ │ │
│  │  │  │   - Repository Server            │ │ │ │
│  │  │  │   - Application Controller       │ │ │ │
│  │  │  └──────────────────────────────────┘ │ │ │
│  │  └────────────────────────────────────────┘ │ │
│  └─────────────────────────────────────────────┘ │
└──────────────────────────────────────────────────┘
```

### Installation Options

**Method 1: Helm (Recommended for Production)**
```
Pros:
✓ Version management
✓ Easy upgrades
✓ Customizable values
✓ Production-ready
✓ Rollback support

Cons:
✗ Requires Helm installation
```

**Method 2: Manifest Files**
```
Pros:
✓ Simple kubectl apply
✓ No extra tools needed
✓ Quick for testing

Cons:
✗ Harder to manage
✗ Manual upgrades
✗ Less flexible
```

**We'll show BOTH methods!**

---

## 3. Core Theory

### Prerequisites Breakdown

**1. Docker**
```
Purpose: Container runtime for Kind
Why needed: Kind runs Kubernetes nodes as Docker containers
Installation: sudo apt install docker.io
```

**2. Kind (Kubernetes in Docker)**
```
Purpose: Create local Kubernetes clusters
Why needed: Our test environment
Installation: Download binary, make executable
```

**3. kubectl**
```
Purpose: Kubernetes command-line tool
Why needed: Interact with cluster (create, read, update, delete resources)
Installation: Download binary, make executable
```

**4. Helm (Optional but Recommended)**
```
Purpose: Kubernetes package manager
Why needed: Install ArgoCD via Helm chart
Installation: Download script, execute
```

### Kind Configuration File

Kind uses a YAML config to define cluster structure:

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
networking:
  apiServerAddress: "172.31.X.X"  # Private IP of EC2 instance
  apiServerPort: 6443
nodes:
- role: control-plane
- role: worker
- role: worker
```

**Explanation:**
- **apiServerAddress:** Private IP of your EC2 instance (for internal communication)
- **apiServerPort:** Default Kubernetes API port
- **nodes:** 1 control plane + 2 workers = 3 node cluster

---

## 4. Step-by-Step Walkthrough

### Phase 1: AWS EC2 Setup (or Skip if Local)

**Step 1: Launch EC2 Instance**

```
1. Go to AWS Console → EC2
2. Click "Launch Instance"
3. Name: "argocd-in-one-shot"
4. AMI: Ubuntu 24.04 LTS
5. Instance Type: t2.large (IMPORTANT!)
   ├── 2 vCPUs
   ├── 8 GB RAM
   └── Don't use t2.micro (too small)
6. Key Pair: Create new or select existing
   └── Download .pem file
7. Network Settings:
   ├── Allow SSH traffic ✓
   ├── Allow HTTP (optional)
   └── Allow HTTPS (optional)
8. Storage: 20 GB (default 8 GB too small)
9. Click "Launch Instance"
```

**Why t2.large?**
```
Kind + Kubernetes + ArgoCD needs:
├── Minimum 2 CPU
├── Minimum 8 GB RAM
└── t2.micro (1 CPU, 1GB) will fail!

Cost: ~$0.09/hour (remember to stop after course)
```

**Step 2: Connect to EC2 Instance**

```bash
# On your local machine
cd Downloads/  # Where .pem file was downloaded

# Set permissions on key file
chmod 400 argocd-in-one-shot.pem

# Connect via SSH
ssh -i argocd-in-one-shot.pem ubuntu@<PUBLIC_IP>

# Accept fingerprint: yes
# You're now in EC2 instance!
```

**If using local machine:** Skip to Phase 2

---

### Phase 2: Install Prerequisites

**Step 3: Update System**

```bash
# Update package lists
sudo apt-get update

# This fetches latest package information
# Takes 5-10 seconds
```

**Output:**
```
Hit:1 http://archive.ubuntu.com/ubuntu jammy InRelease
Get:2 http://archive.ubuntu.com/ubuntu jammy-updates InRelease
...
Reading package lists... Done
```

**Step 4: Install Docker**

```bash
# Install Docker engine
sudo apt install docker.io -y

# This installs Docker runtime
# Takes 1-2 minutes
```

**Step 5: Grant Docker Permissions**

```bash
# Add current user to docker group
sudo usermod -aG docker $USER

# This allows running docker without sudo
# IMPORTANT: Logout and login again OR:
newgrp docker

# Test Docker
docker ps

# Should show empty list (no containers yet)
# If you see "permission denied", logout/login
```

**Why this matters:**
```
Without this step:
docker ps → permission denied

With this step:
docker ps → works!
```

**Step 6: Install Kind**

```bash
# Download Kind binary (Linux x86_64)
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.20.0/kind-linux-amd64

# Make it executable
chmod +x ./kind

# Move to system binaries path
sudo mv ./kind /usr/local/bin/kind

# Verify installation
kind version

# Output: kind v0.20.0 go1.20.4 linux/amd64
```

**For macOS:**
```bash
# Download macOS version instead
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.20.0/kind-darwin-amd64
# Rest same as above
```

**Step 7: Install kubectl**

```bash
# Download kubectl binary
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"

# Make it executable
chmod +x kubectl

# Move to system binaries
sudo mv kubectl /usr/local/bin/kubectl

# Verify installation
kubectl version --client

# Output: Client Version: v1.28.x
```

**Step 8: Install Helm (Optional for Method 1)**

```bash
# Download Helm installation script
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3

# Make script executable
chmod 700 get_helm.sh

# Run installation script
./get_helm.sh

# Verify installation
helm version

# Output: version.BuildInfo{Version:"v3.13.x", ...}
```

**Checkpoint: All Prerequisites Installed**
```bash
# Verify everything
docker --version   # Docker version 24.0.x
kind version       # kind v0.20.0
kubectl version --client  # Client Version: v1.28.x
helm version       # version.BuildInfo{Version:"v3.13.x"}

# All commands should work without errors
```

---

### Phase 3: Create Kind Cluster

**Step 9: Create Kind Configuration File**

```bash
# Create configuration file
vi kind-config.yaml

# Press 'i' to enter insert mode
# Paste the following:
```

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
networking:
  apiServerAddress: "172.31.XX.XX"  # REPLACE with your EC2 private IP
  apiServerPort: 6443
nodes:
- role: control-plane
- role: worker
- role: worker
```

**Get your EC2 private IP:**
```bash
# Go to AWS Console → EC2 → Instances
# Click your instance
# Find "Private IPv4 addresses": 172.31.X.X
# Copy this IP

# OR use this command on EC2:
hostname -I | awk '{print $1}'
```

**Replace IP in kind-config.yaml:**
```yaml
# If your private IP is 172.31.45.123
apiServerAddress: "172.31.45.123"
```

```bash
# Save and exit vi:
# Press Esc
# Type :wq
# Press Enter
```

**Step 10: Create Kind Cluster**

```bash
# Create cluster using configuration
kind create cluster --name argocd-cluster --config kind-config.yaml

# This takes 2-3 minutes
# Output shows:
# Creating cluster "argocd-cluster" ...
# ✓ Ensuring node image (kindest/node:v1.27.3)
# ✓ Preparing nodes 📦 📦 📦
# ✓ Writing configuration 📜
# ✓ Starting control-plane 🕹️
# ✓ Installing CNI 🔌
# ✓ Installing StorageClass 💾
# ✓ Joining worker nodes 🚜
# Set kubectl context to "kind-argocd-cluster"
# Cluster creation complete!
```

**Step 11: Verify Cluster**

```bash
# Check cluster info
kubectl cluster-info

# Output:
# Kubernetes control plane is running at https://172.31.X.X:6443
# CoreDNS is running at https://...

# Check nodes
kubectl get nodes

# Output:
# NAME                           STATUS   ROLES           AGE
# argocd-cluster-control-plane   Ready    control-plane   2m
# argocd-cluster-worker          Ready    <none>          1m
# argocd-cluster-worker2         Ready    <none>          1m

# All nodes should show "Ready"
```

**Troubleshooting:**
```bash
# If cluster creation fails:
kind delete cluster --name argocd-cluster
# Fix issue, try again

# If nodes not ready:
kubectl get nodes
kubectl describe node <node-name>
# Check events for errors
```

---

### Phase 4: Install ArgoCD (Method 1 - Helm)

**This is the RECOMMENDED method for production**

**Step 12: Create argocd Namespace**

```bash
# Create dedicated namespace
kubectl create namespace argocd

# Output: namespace/argocd created

# Verify
kubectl get namespaces

# Should see: argocd in the list
```

**Step 13: Add ArgoCD Helm Repository**

```bash
# Add Argo Helm repo
helm repo add argo https://argoproj.github.io/argo-helm

# Output: "argo" has been added to your repositories

# Update Helm repos to get latest charts
helm repo update

# Output:
# Hang tight while we grab the latest from your chart repositories...
# ...Successfully got an update from the "argo" chart repository
# Update Complete. ⎈Happy Helming!⎈
```

**Step 14: Install ArgoCD via Helm**

```bash
# Install ArgoCD using Helm chart
helm install argocd argo/argo-cd \
  --namespace argocd \
  --create-namespace

# This takes 1-2 minutes
# Output:
# NAME: argocd
# LAST DEPLOYED: <timestamp>
# NAMESPACE: argocd
# STATUS: deployed
# REVISION: 1
# ...
```

**Step 15: Verify ArgoCD Installation**

```bash
# Check ArgoCD pods
kubectl get pods -n argocd

# Wait until all pods show Running (2-3 minutes)
# Output:
# NAME                                  READY   STATUS    RESTARTS
# argocd-application-controller-0       1/1     Running   0
# argocd-applicationset-controller-x    1/1     Running   0
# argocd-dex-server-x                   1/1     Running   0
# argocd-notifications-controller-x     1/1     Running   0
# argocd-redis-x                        1/1     Running   0
# argocd-repo-server-x                  1/1     Running   0
# argocd-server-x                       1/1     Running   0

# Check services
kubectl get svc -n argocd

# Output shows argocd-server service (ClusterIP)
```

**If pods are not running:**
```bash
# Check pod status
kubectl describe pod <pod-name> -n argocd

# Check events
kubectl get events -n argocd

# Common issues:
# - Image pull failures (check internet)
# - Resource constraints (use t2.large)
# - Node not ready (check cluster health)
```

---

### Phase 5: Install ArgoCD (Method 2 - Manifests)

**Alternative to Helm - simpler but less flexible**

**If you used Helm above, SKIP this section**

**Step 12 (Alternative): Install via Manifest**

```bash
# Create namespace
kubectl create namespace argocd

# Install ArgoCD using official manifest
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# This downloads and applies all ArgoCD resources
# Takes 2-3 minutes

# Verify
kubectl get pods -n argocd

# Wait for all pods to be Running
```

**Differences from Helm:**
```
Helm Method:
✓ Version control (helm list)
✓ Easy upgrades (helm upgrade)
✓ Customizable (values.yaml)
✓ Rollback (helm rollback)

Manifest Method:
✓ Simpler (one command)
✓ No Helm required
✗ Harder to upgrade
✗ Less customizable
```

---

### Phase 6: Access ArgoCD UI

**Step 16: Port Forward to Access UI**

```bash
# Port forward argocd-server service
kubectl port-forward svc/argocd-server -n argocd 8080:443

# Output:
# Forwarding from 127.0.0.1:8080 -> 8080
# Forwarding from [::1]:8080 -> 8080

# This terminal is now "stuck" - it's actively forwarding
# This is expected!
```

**Important:** This terminal must stay open

**Step 17: Open New Terminal (Keep Port Forward Running)**

```bash
# On your local machine, open NEW terminal window
# Do NOT close the port forwarding terminal

# If on EC2:
cd Downloads/
ssh -i argocd-in-one-shot.pem ubuntu@<PUBLIC_IP>

# You now have two SSH sessions:
# Terminal 1: Port forwarding (keep open)
# Terminal 2: Run other commands
```

**Step 18: Get ArgoCD Admin Password**

```bash
# In the NEW terminal (not the port forwarding one)

# Get initial admin password
kubectl get secret argocd-initial-admin-secret \
  -n argocd \
  -o jsonpath="{.data.password}" | base64 -d

# Output: <random-password>
# Example: hS9vK2mN8xQ4pLwE

# SAVE THIS PASSWORD!
```

**Step 19: Access ArgoCD UI**

**If on EC2:**
```
1. Open browser on your local machine
2. Navigate to: http://<EC2_PUBLIC_IP>:8080
3. Accept security warning (self-signed cert)
4. Login:
   Username: admin
   Password: <password-from-step-18>
```

**If on local machine:**
```
1. Open browser
2. Navigate to: http://localhost:8080
3. Accept security warning
4. Login:
   Username: admin
   Password: <password-from-step-18>
```

**What you'll see:**
```
┌─────────────────────────────────────────┐
│        ArgoCD Login Page                │
│                                         │
│  Username: [admin              ]        │
│  Password: [******************]        │
│                                         │
│           [ Sign In ]                   │
└─────────────────────────────────────────┘
```

**After login:**
```
┌─────────────────────────────────────────┐
│  ArgoCD Dashboard                       │
│                                         │
│  + NEW APP                              │
│                                         │
│  Applications (0)                       │
│  No applications yet                    │
│                                         │
│  Ready to deploy your first app!        │
└─────────────────────────────────────────┘
```

**Congratulations! 🎉 ArgoCD is running!**

---

## 5. Practical Examples

### Example 1: Verify Installation Components

```bash
# Check all ArgoCD components
kubectl get all -n argocd

# You should see:
# - Deployments (7-8 total)
# - ReplicaSets
# - Pods (7-8 total)
# - Services (7-8 total)

# Check specific components:
kubectl get deployment -n argocd
# argocd-applicationset-controller
# argocd-dex-server
# argocd-notifications-controller
# argocd-redis
# argocd-repo-server
# argocd-server

kubectl get statefulset -n argocd
# argocd-application-controller

# All should show READY status
```

### Example 2: Check ArgoCD Server Health

```bash
# Port forward in one terminal (if not already)
kubectl port-forward svc/argocd-server -n argocd 8080:443

# In another terminal:
curl -k https://localhost:8080/healthz

# Output: ok

# Check version:
curl -k https://localhost:8080/version

# Output: {"Version":"v2.x.x",...}
```

### Example 3: ArgoCD CLI Installation (Optional)

```bash
# Install ArgoCD CLI for command-line access
curl -sSL -o argocd-linux-amd64 https://github.com/argoproj/argo-cd/releases/latest/download/argocd-linux-amd64

chmod +x argocd-linux-amd64
sudo mv argocd-linux-amd64 /usr/local/bin/argocd

# Verify
argocd version

# Login via CLI
argocd login localhost:8080 --username admin --password <your-password> --insecure

# List apps (should be empty)
argocd app list

# Output: No applications found
```

---

## 6. Deep Dive

### Understanding Kind Configuration

**Why Private IP?**
```yaml
apiServerAddress: "172.31.XX.XX"  # Private IP

Why not 127.0.0.1?
├── 127.0.0.1 is localhost (only accessible from same machine)
├── Private IP allows internal AWS communication
├── Kubernetes API needs reachable address
└── Other pods/nodes need to contact control plane
```

**Multi-Node Benefits:**
```
1 Control Plane + 2 Workers:
├── Simulates real production
├── Tests pod distribution
├── Tests node failures
├── Learns scheduling
└── More realistic than single node
```

### ArgoCD Components Explanation

**What Was Installed:**

```
argocd-server:
├── Web UI hosting
├── REST API
├── gRPC API
└── Authentication

argocd-repo-server:
├── Git repository cloning
├── Manifest rendering (Helm, Kustomize)
└── Repository caching

argocd-application-controller:
├── Monitors applications
├── Compares Git vs Cluster
├── Performs sync operations
└── Reconciliation loop

argocd-redis:
├── Caching
├── Performance optimization
└── Optional but recommended

argocd-dex-server:
├── SSO authentication
├── OAuth/OIDC provider
└── Optional (for SSO)

argocd-notifications-controller:
├── Sends notifications
├── Slack, email, webhooks
└── Optional

argocd-applicationset-controller:
├── Manages ApplicationSets
├── Templating and generation
└── Multi-app management
```

---

## 7. Trade-offs & Pitfalls

### Common Setup Pitfalls

**Pitfall 1: Instance Too Small**
```
Mistake: Using t2.micro (1 CPU, 1GB RAM)
Result: Pods fail to start, OutOfMemory errors
Solution: Use t2.large (2 CPU, 8GB RAM) minimum
Cost: ~$0.09/hour vs free tier
```

**Pitfall 2: Docker Permission Not Set**
```
Mistake: Skip usermod -aG docker step
Result: "permission denied" errors
Solution: Run sudo usermod -aG docker $USER
Remember: Logout/login or newgrp docker
```

**Pitfall 3: Wrong Private IP**
```
Mistake: Using public IP or wrong private IP
Result: Cluster creation fails
Solution: Use EC2 private IP (172.31.X.X)
Find: AWS Console → EC2 → Instance details
```

**Pitfall 4: Port Forwarding Stops**
```
Mistake: Closing terminal with port forwarding
Result: Can't access UI anymore
Solution: Keep port forward terminal open
Alternative: Run in background with nohup
```

**Pitfall 5: Forgetting to Delete Cluster**
```
Mistake: Leaving EC2 instance running
Result: AWS charges accumulate
Solution: Stop instance when not in use
Remember: kind delete cluster --name argocd-cluster
```

---

## 8. Mental Models & Analogies

### The Installation Journey

```
Think of it like building a house:

1. Buy land (Launch EC2 instance)
2. Prepare ground (Install Docker)
3. Build foundation (Create Kind cluster)
4. Build house (Install ArgoCD)
5. Open door (Port forwarding)
6. Move in (Access UI, deploy apps)

Each step depends on previous
Skip one = everything fails
```

---

## 9. Troubleshooting Guide

### Problem: Pods Not Starting

**Symptoms:**
```bash
kubectl get pods -n argocd
# Some pods show: CrashLoopBackOff, Pending, or Error
```

**Diagnosis:**
```bash
# Check pod details
kubectl describe pod <pod-name> -n argocd

# Check logs
kubectl logs <pod-name> -n argocd

# Check node resources
kubectl top nodes  # Requires metrics-server
```

**Common Causes:**
```
1. Insufficient memory
   Solution: Use larger instance (t2.large)

2. Image pull failure
   Solution: Check internet connectivity
   
3. Node not ready
   Solution: kubectl get nodes, investigate node issues
```

### Problem: Can't Access UI

**Symptoms:**
```
Browser shows: "This site can't be reached"
```

**Diagnosis:**
```bash
# Check port forwarding is running
# Should see: Forwarding from...

# Check argocd-server pod
kubectl get pods -n argocd | grep argocd-server
# Should be Running

# Check service
kubectl get svc argocd-server -n argocd
# Should exist
```

**Solutions:**
```
1. Restart port forwarding
   Ctrl+C (stop)
   Run command again

2. Check EC2 security group
   Allow inbound on port 8080

3. Use correct IP
   EC2 public IP for remote access
   localhost for local
```

### Problem: Forgot Admin Password

**Solution:**
```bash
# Regenerate password
kubectl delete secret argocd-initial-admin-secret -n argocd

# Restart argocd-server
kubectl rollout restart deployment argocd-server -n argocd

# Get new password
kubectl get secret argocd-initial-admin-secret \
  -n argocd \
  -o jsonpath="{.data.password}" | base64 -d
```

---

## 10. Key Takeaways

✅ **t2.large instance** required (2 CPU, 8GB RAM minimum)

✅ **Four prerequisites:** Docker, Kind, kubectl, Helm

✅ **Kind creates local K8s** cluster (1 control plane, 2 workers)

✅ **Two installation methods:** Helm (recommended) or manifests

✅ **Port forwarding** enables UI access

✅ **Default credentials:** admin / <random-password>

✅ **Setup takes:** 30-45 minutes total

---

## 11. Practice Exercises

### Exercise 1: Clean Installation Practice

```bash
# Delete cluster
kind delete cluster --name argocd-cluster

# Recreate from scratch
# Follow all steps again
# Time yourself - aim for < 20 minutes

# This builds muscle memory!
```

### Exercise 2: Explore ArgoCD Components

```bash
# Investigate each pod
kubectl get pods -n argocd
kubectl describe pod <each-pod-name> -n argocd

# Understand what each does
# Review Chapter 8 (Architecture) while exploring
```

### Exercise 3: Alternative Access Methods

```bash
# Try NodePort service (instead of port forwarding)
kubectl patch svc argocd-server -n argocd \
  -p '{"spec": {"type": "NodePort"}}'

kubectl get svc argocd-server -n argocd
# Note the NodePort (30000-32767)

# Access via: http://<EC2-IP>:<NodePort>
```

---

## 12. Further Reading

**Next Chapter:** Deploying Your First Application with ArgoCD

**Setup Resources:**
- Kind documentation: https://kind.sigs.k8s.io
- ArgoCD installation guide: https://argo-cd.readthedocs.io/en/stable/getting_started/
- kubectl cheat sheet
- Helm documentation

---

## Conclusion

**What You Accomplished:**

You now have:
- ✅ Fully functional Kubernetes cluster (Kind)
- ✅ ArgoCD installed and running
- ✅ Access to ArgoCD UI
- ✅ Understanding of all components
- ✅ Ready for deploying applications

**Setup Summary:**
```
EC2 Instance (or Local)
    └─ Docker
        └─ Kind Cluster
            └─ ArgoCD
                └─ Ready to deploy apps!
```

**Next Steps:**
In the next chapter, we'll deploy our first application using ArgoCD. You'll see GitOps in action - commit to Git, watch ArgoCD automatically deploy. This is where the magic happens! 🚀

**Don't forget:**
- Keep EC2 instance running for next chapters
- Or: Save your work and recreate when needed
- Practice setup again for mastery

**You're now ready for the exciting part - deploying real applications!**
