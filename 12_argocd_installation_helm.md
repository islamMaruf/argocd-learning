# Installing ArgoCD Using Helm: Production-Grade Method

## Prerequisites

**What you need before starting:**
- Running Kind cluster (multi-node recommended)
- Helm 3.x installed on your machine
- kubectl configured to access your cluster
- Basic understanding of Helm concepts
- Terminal access

**Required setup:**
- Kind cluster with port mappings (30080, 30443)
- Minimum 8GB RAM available
- Internet connection for downloading Helm charts

**Estimated reading time:** 30-35 minutes

---

## 1. Introduction

### Why This Topic Matters

Installing ArgoCD with Helm is the **production-recommended approach** that provides flexibility, easy upgrades, and powerful customization options. This chapter shows you the **professional way** to deploy ArgoCD.

**What makes Helm installation superior:**
- One-command installation
- Easy version management and upgrades
- Customizable via values.yaml
- Built-in rollback capabilities
- Production-ready configurations
- Maintained by ArgoCD community

**Helm vs Manifest Comparison:**
```
Helm Installation:
✓ helm install argocd (one command)
✓ Easy upgrades: helm upgrade
✓ Rollback: helm rollback
✓ Customization: values.yaml
✓ Version management built-in
✓ Production recommended

Manifest Installation:
✓ Simple for beginners
✓ kubectl apply -f URL
✗ Manual upgrades
✗ No rollback mechanism
✗ Less flexible customization
✗ More error-prone
```

### What You'll Learn in This Chapter

1. **Understanding Helm basics** for Kubernetes
2. **Adding ArgoCD Helm repository** to your system
3. **Creating dedicated namespace** for ArgoCD
4. **Installing ArgoCD** with default configuration
5. **Customizing installation** using values.yaml
6. **Accessing ArgoCD UI** via port-forwarding and NodePort
7. **Retrieving initial admin password**
8. **Verifying installation** and troubleshooting
9. **Upgrading and managing** ArgoCD versions

### The Problem Being Solved

**Without Helm:**
```
❌ Manual YAML file management
❌ Complex multi-file installations
❌ Difficult version upgrades
❌ No easy rollback
❌ Hard to customize configurations
❌ Prone to human errors
```

**With Helm:**
```
✅ Single command installation
✅ Automated dependency management
✅ One-command upgrades
✅ Built-in rollback
✅ Clean uninstallation
✅ Community-maintained charts
✅ Production-ready defaults
```

---

## 2. Concept Overview

### Understanding Helm

**What is Helm?**
```
Helm = Package Manager for Kubernetes

Similar to:
├─ apt/yum for Linux
├─ npm for Node.js
├─ pip for Python
└─ brew for macOS

Purpose:
├─ Simplify Kubernetes application deployment
├─ Manage complex applications with multiple components
├─ Version control for deployments
└─ Templating for reusable configurations
```

**Helm Architecture:**
```
┌─────────────────────────────────────────┐
│         Your Local Machine              │
│                                         │
│  ┌───────────────────────────────────┐ │
│  │   Helm CLI (helm command)         │ │
│  └────────────┬──────────────────────┘ │
│               │                         │
└───────────────┼─────────────────────────┘
                │
                ▼
┌───────────────────────────────────────────┐
│     Kubernetes Cluster (Kind)             │
│                                           │
│  ┌─────────────────────────────────────┐ │
│  │  Helm Chart (ArgoCD)                │ │
│  │  ├─ Deployment manifests            │ │
│  │  ├─ Service definitions             │ │
│  │  ├─ ConfigMaps                      │ │
│  │  ├─ Secrets                         │ │
│  │  └─ RBAC resources                  │ │
│  └─────────────────────────────────────┘ │
│                                           │
│  Creates:                                 │
│  - argocd-server (Deployment)             │
│  - argocd-repo-server (Deployment)        │
│  - argocd-application-controller (SS)     │
│  - argocd-redis (Deployment)              │
│  - argocd-dex-server (Deployment)         │
│  - Services, ConfigMaps, Secrets          │
└───────────────────────────────────────────┘
```

### Helm Terminology

**Chart:**
```
A Helm package containing:
├─ Chart.yaml (metadata)
├─ values.yaml (default configuration)
├─ templates/ (Kubernetes manifest templates)
└─ README.md (documentation)

Example: argo/argo-cd chart
```

**Release:**
```
An instance of a chart running in your cluster
├─ Release name: argocd
├─ Chart: argo/argo-cd
├─ Version: 5.51.0
└─ Namespace: argocd

You can install same chart multiple times with different names
```

**Repository:**
```
A collection of Helm charts
├─ Official ArgoCD repo: https://argoproj.github.io/argo-helm
├─ Contains: argo-cd, argo-workflows, argo-rollouts
└─ Updated by ArgoCD maintainers
```

**Values:**
```
Configuration parameters for a chart
├─ Default values in chart's values.yaml
├─ Override with custom values.yaml
├─ Or use --set flag for individual values
└─ Allows customization without modifying chart
```

---

## 3. Core Theory

### Why Helm for ArgoCD?

**Flexibility:**
```
Helm allows easy customization:
├─ Change resource limits
├─ Enable/disable components (Dex, Notifications)
├─ Configure ingress
├─ Set replicas for HA
└─ All without editing raw YAML
```

**Upgradeability:**
```
ArgoCD releases new versions regularly:
├─ Bug fixes
├─ Security patches
├─ New features
└─ Helm makes upgrades painless
```

**Example Upgrade:**
```bash
# Current: v2.8.0
helm upgrade argocd argo/argo-cd --version 5.51.0

# Upgrades to: v2.9.0
# Preserves your configurations
# Takes ~30 seconds
```

### Helm Installation Flow

**Step-by-Step Process:**
```
1. Add Helm Repository
   └─ helm repo add argo https://argoproj.github.io/argo-helm

2. Update Repository Cache
   └─ helm repo update

3. Create Namespace
   └─ kubectl create namespace argocd

4. Install Chart
   └─ helm install argocd argo/argo-cd -n argocd

What Happens:
├─ Helm downloads chart from repository
├─ Templates are rendered with default values
├─ Kubernetes resources are created:
│  ├─ Deployments (5x)
│  ├─ StatefulSet (1x)
│  ├─ Services (7x)
│  ├─ ConfigMaps (4x)
│  ├─ Secrets (2x)
│  └─ RBAC (ServiceAccounts, Roles, RoleBindings)
└─ ArgoCD starts and becomes ready
```

### ArgoCD Components Installed

```
┌─────────────────────────────────────────────┐
│         ArgoCD Namespace                    │
│                                             │
│  ┌───────────────────────────────────────┐ │
│  │  argocd-server                        │ │
│  │  - Web UI                             │ │
│  │  - API endpoints                      │ │
│  │  - Port: 8080 (HTTP), 8083 (metrics) │ │
│  └───────────────────────────────────────┘ │
│                                             │
│  ┌───────────────────────────────────────┐ │
│  │  argocd-repo-server                   │ │
│  │  - Clones Git repositories            │ │
│  │  - Generates manifests                │ │
│  │  - Caches repo data                   │ │
│  └───────────────────────────────────────┘ │
│                                             │
│  ┌───────────────────────────────────────┐ │
│  │  argocd-application-controller        │ │
│  │  - Monitors apps (reconciliation)     │ │
│  │  - Syncs desired vs actual state      │ │
│  │  - StatefulSet (persistent)           │ │
│  └───────────────────────────────────────┘ │
│                                             │
│  ┌───────────────────────────────────────┐ │
│  │  argocd-redis                         │ │
│  │  - Caching layer                      │ │
│  │  - Session storage                    │ │
│  └───────────────────────────────────────┘ │
│                                             │
│  ┌───────────────────────────────────────┐ │
│  │  argocd-dex-server (Optional)         │ │
│  │  - SSO/OIDC integration               │ │
│  │  - External authentication            │ │
│  └───────────────────────────────────────┘ │
└─────────────────────────────────────────────┘
```

---

## 4. Step-by-Step Walkthrough

### Phase 1: Verify Prerequisites

**Check Helm Installation:**
```bash
# Verify Helm is installed
helm version

# Expected output:
# version.BuildInfo{Version:"v3.13.1", GitCommit:"...", GoVersion:"go1.20.8"}

# If not installed, install from prerequisites chapter
```

**Check Cluster Access:**
```bash
# Verify kubectl can access cluster
kubectl cluster-info

# Expected output:
# Kubernetes control plane is running at https://127.0.0.1:xxxxx
# CoreDNS is running at...

# Check nodes are ready
kubectl get nodes

# All nodes should show STATUS: Ready
```

**Check Available Resources:**
```bash
# Check cluster resources (optional)
kubectl top nodes

# Ensure sufficient resources:
# - At least 2GB RAM free
# - Some CPU headroom
```

---

### Phase 2: Add ArgoCD Helm Repository

**Add Repository:**
```bash
# Add ArgoCD Helm repository
helm repo add argo https://argoproj.github.io/argo-helm

# Expected output:
# "argo" has been added to your repositories

# This adds the official ArgoCD Helm repository
# URL: https://argoproj.github.io/argo-helm
```

**What This Does:**
```
Before:
└─ Helm doesn't know where to find ArgoCD charts

After:
└─ Helm knows to look at https://argoproj.github.io/argo-helm
   ├─ When you search for "argo-cd"
   ├─ When you install "argo/argo-cd"
   └─ When you upgrade releases
```

**Update Repository Cache:**
```bash
# Update all Helm repositories
helm repo update

# Expected output:
# Hang tight while we grab the latest from your chart repositories...
# ...Successfully got an update from the "argo" chart repository
# Update Complete. ⎈Happy Helming!⎈

# This fetches latest chart versions from repository
# Similar to 'apt update' or 'brew update'
```

**Verify Repository Added:**
```bash
# List all Helm repositories
helm repo list

# Expected output:
# NAME    URL
# argo    https://argoproj.github.io/argo-helm

# Search for ArgoCD charts
helm search repo argo-cd

# Expected output:
# NAME            CHART VERSION   APP VERSION     DESCRIPTION
# argo/argo-cd    5.51.0          v2.9.0          A Helm chart for ArgoCD, a GitOps continuous...
# argo/argocd-...  (other related charts)
```

---

### Phase 3: Create Dedicated Namespace

**Why Dedicated Namespace?**
```
Benefits:
✓ Isolation from other applications
✓ Easy resource management
✓ RBAC boundaries
✓ Simplified cleanup (delete namespace = delete all)
✓ Standard practice for ArgoCD
✓ Easier troubleshooting
```

**Create Namespace:**
```bash
# Create argocd namespace
kubectl create namespace argocd

# Expected output:
# namespace/argocd created

# This is the standard namespace name for ArgoCD
# You can use a different name, but 'argocd' is conventional
```

**Verify Namespace:**
```bash
# List all namespaces
kubectl get namespaces

# Should show:
# NAME              STATUS   AGE
# default           Active   10m
# kube-system       Active   10m
# kube-public       Active   10m
# kube-node-lease   Active   10m
# argocd            Active   5s    ← Your new namespace

# Check namespace details
kubectl describe namespace argocd

# Shows labels, status, and resource quotas (if any)
```

---

### Phase 4: Install ArgoCD Using Helm

**Basic Installation:**
```bash
# Install ArgoCD with default configuration
helm install argocd argo/argo-cd --namespace argocd

# Breakdown:
# helm install       : Helm install command
# argocd            : Release name (your choice)
# argo/argo-cd      : Chart (repo/chart-name)
# --namespace argocd: Install in argocd namespace

# Expected output:
# NAME: argocd
# LAST DEPLOYED: Mon Dec 30 10:30:45 2024
# NAMESPACE: argocd
# STATUS: deployed
# REVISION: 1
# NOTES:
# In order to access the server UI you have the following options:
# 
# 1. kubectl port-forward service/argocd-server -n argocd 8080:443
# 
#    and then open the browser on http://localhost:8080 and accept the certificate
# 
# 2. enable ingress in the values file `server.ingress.enabled` and add host name
# 
# ... (more instructions)

# Installation time: 30-60 seconds
```

**What Just Happened:**
```
Helm Created:
├─ 5 Deployments:
│  ├─ argocd-server
│  ├─ argocd-repo-server
│  ├─ argocd-redis
│  ├─ argocd-dex-server
│  └─ argocd-notifications-controller
│
├─ 1 StatefulSet:
│  └─ argocd-application-controller
│
├─ 7+ Services:
│  ├─ argocd-server (UI/API)
│  ├─ argocd-repo-server
│  ├─ argocd-redis
│  ├─ argocd-dex-server
│  └─ ... (metrics services)
│
├─ ConfigMaps and Secrets
├─ RBAC Resources
└─ All in 'argocd' namespace
```

**Monitor Installation Progress:**
```bash
# Watch pods being created
kubectl get pods -n argocd --watch

# Expected progression:
# NAME                                              READY   STATUS              AGE
# argocd-application-controller-0                   0/1     ContainerCreating   5s
# argocd-dex-server-5d6b8c8f8b-xxxxx               0/1     ContainerCreating   5s
# argocd-redis-74cb89f466-xxxxx                    0/1     ContainerCreating   5s
# argocd-repo-server-6b6b8f8b8b-xxxxx              0/1     ContainerCreating   5s
# argocd-server-7d6b8c8f8b-xxxxx                   0/1     ContainerCreating   5s
# argocd-notifications-controller-xxxxx            0/1     ContainerCreating   5s

# After 30-60 seconds, all should be Running:
# argocd-application-controller-0                   1/1     Running   0          1m
# argocd-dex-server-5d6b8c8f8b-xxxxx               1/1     Running   0          1m
# argocd-redis-74cb89f466-xxxxx                    1/1     Running   0          1m
# argocd-repo-server-6b6b8f8b8b-xxxxx              1/1     Running   0          1m
# argocd-server-7d6b8c8f8b-xxxxx                   1/1     Running   0          1m
# argocd-notifications-controller-xxxxx            1/1     Running   0          1m

# Press Ctrl+C to stop watching
```

**Verify Installation:**
```bash
# Check all resources in argocd namespace
kubectl get all -n argocd

# Shows:
# - All pods (should be Running)
# - All services
# - All deployments (with desired/current replicas)
# - StatefulSet

# Check specific components
kubectl get deployments -n argocd
kubectl get services -n argocd
kubectl get statefulsets -n argocd
```

**Check Helm Release:**
```bash
# List Helm releases
helm list -n argocd

# Expected output:
# NAME    NAMESPACE   REVISION   UPDATED                STATUS     CHART           APP VERSION
# argocd  argocd      1          2024-12-30 10:30:45    deployed   argo-cd-5.51.0  v2.9.0

# Get release details
helm status argocd -n argocd

# Shows installation notes and status
```

---

### Phase 5: Retrieve Initial Admin Password

**Why Password Needed:**
```
ArgoCD generates a random admin password on first install
├─ Stored in Kubernetes Secret
├─ Password is the pod name of argocd-server (initially)
├─ You must retrieve it before first login
└─ Best practice: Change it after first login
```

**Get Initial Password:**
```bash
# Method 1: Using kubectl (recommended)
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d

# Expected output: (random string)
# a1b2c3d4e5f6g7h8

# Copy this password for login

# Method 2: View full secret
kubectl get secret argocd-initial-admin-secret -n argocd -o yaml

# Shows base64 encoded password in data.password field
```

**Understanding the Secret:**
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: argocd-initial-admin-secret
  namespace: argocd
type: Opaque
data:
  password: YTFiMmMzZDRlNWY2ZzdoOA==  # Base64 encoded

# To decode manually:
# echo "YTFiMmMzZDRlNWY2ZzdoOA==" | base64 -d
```

**Save Password Securely:**
```bash
# Save to file (optional)
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d > argocd-password.txt

# Warning: Don't commit this file to Git!
# Add to .gitignore

# Read when needed
cat argocd-password.txt
```

---

### Phase 6: Access ArgoCD UI

**Method 1: Port Forwarding (Quick Access)**

```bash
# Forward local port to argocd-server service
kubectl port-forward svc/argocd-server -n argocd 8080:443

# Expected output:
# Forwarding from 127.0.0.1:8080 -> 8080
# Forwarding from [::1]:8080 -> 8080
# Handling connection for 8080...

# Keep this terminal open!
# Port forwarding runs in foreground
```

**Access UI:**
```
1. Open browser
2. Navigate to: http://localhost:8080
3. You'll see SSL certificate warning (expected)
4. Click "Advanced" → "Proceed to localhost" (Chrome)
   OR "Accept Risk and Continue" (Firefox)
5. ArgoCD login page appears

Login credentials:
Username: admin
Password: (the one you retrieved earlier)
```

**Method 2: NodePort Service (Persistent Access)**

**Why NodePort?**
```
Port-forward:
├─ Quick and easy
├─ Works immediately
├─ Must keep terminal open
└─ Stops when terminal closes

NodePort:
├─ Persistent access
├─ Works even after terminal closes
├─ Uses our Kind port mapping (30080)
└─ Production-like setup
```

**Patch Service to NodePort:**
```bash
# Change argocd-server service to NodePort
kubectl patch svc argocd-server -n argocd -p '{"spec": {"type": "NodePort"}}'

# Expected output:
# service/argocd-server patched

# Verify service type changed
kubectl get svc argocd-server -n argocd

# Expected output:
# NAME            TYPE       CLUSTER-IP      EXTERNAL-IP   PORT(S)          AGE
# argocd-server   NodePort   10.96.123.45    <none>        80:31234/TCP...  5m

# Note the NodePort (31234 in this example)
# This is randomly assigned from range 30000-32767
```

**Set Specific NodePort (Using Port Mapping):**
```bash
# If you configured Kind with port 30080 mapping
# Patch to use specific port
kubectl patch svc argocd-server -n argocd --type='json' -p='[{"op": "replace", "path": "/spec/ports/0/nodePort", "value":30080}]'

# Or edit service directly
kubectl edit svc argocd-server -n argocd

# Change:
#   ports:
#   - port: 80
#     targetPort: 8080
#     nodePort: 31234  ← Change this to 30080

# Save and exit
```

**Access via NodePort:**
```
Browser: http://localhost:30080

Why this works:
├─ Kind control-plane has port mapping: 30080→30080
├─ Service exposes on NodePort 30080
├─ Traffic flows: Browser → Docker → Kind → ArgoCD
└─ No port-forward needed!

Login:
Username: admin
Password: (your retrieved password)
```

---

### Phase 7: First Login and Configuration

**Login to ArgoCD:**
```
1. Open http://localhost:8080 or http://localhost:30080
2. Username: admin
3. Password: (initial password from secret)
4. Click "Sign In"
5. You're in! Empty dashboard appears
```

**Change Admin Password (Recommended):**

**Via UI:**
```
1. Click "User Info" (top-right corner, admin icon)
2. Click "Update Password"
3. Current Password: (initial password)
4. New Password: (your secure password)
5. Confirm Password: (repeat new password)
6. Click "Update"
7. Password changed successfully!
```

**Via CLI:**
```bash
# Install argocd CLI first (if not already done)
# See prerequisites chapter for installation

# Login to ArgoCD from CLI
argocd login localhost:8080 --username admin --password <initial-password> --insecure

# Expected output:
# 'admin:login' logged in successfully
# Context 'localhost:8080' updated

# Change password
argocd account update-password --current-password <old> --new-password <new>

# Expected output:
# Password updated

# Logout
argocd logout localhost:8080
```

**For Learning Environment (Test Password):**
```
In video, instructor uses: test@123
This is ONLY for learning environments!

Production: Use strong passwords
- 16+ characters
- Mix of letters, numbers, symbols
- Password manager recommended
```

---

### Phase 8: Verify Installation

**Check All Pods Running:**
```bash
kubectl get pods -n argocd

# All pods should show:
# READY: 1/1 (or 2/2 for some)
# STATUS: Running
# RESTARTS: 0 (or low number)

# If any pod shows Error or CrashLoopBackOff:
kubectl logs <pod-name> -n argocd
kubectl describe pod <pod-name> -n argocd
```

**Check Services:**
```bash
kubectl get svc -n argocd

# Should see:
# argocd-server (NodePort or ClusterIP)
# argocd-repo-server (ClusterIP)
# argocd-redis (ClusterIP)
# argocd-dex-server (ClusterIP)
# ... (metrics services)
```

**Test API Access:**
```bash
# Using argocd CLI
argocd version

# Expected output:
# argocd: v2.9.0+xxxxx
# BuildDate: 2024-xx-xx
# ...
# argocd-server: v2.9.0+xxxxx

# If you see both client and server versions = SUCCESS!
```

**Check ArgoCD Logs:**
```bash
# argocd-server logs
kubectl logs -n argocd deployment/argocd-server

# Should show: "Starting server..."
# No error messages

# argocd-application-controller logs
kubectl logs -n argocd statefulset/argocd-application-controller

# Should show: "Starting Application controller"
```

---

## 5. Practical Examples

### Example 1: Custom Installation with Values File

**Create Custom Values File:**
```yaml
# argocd-values.yaml
server:
  # Increase replicas for HA
  replicas: 2
  
  # Resource limits
  resources:
    limits:
      cpu: 500m
      memory: 512Mi
    requests:
      cpu: 250m
      memory: 256Mi
  
  # Service configuration
  service:
    type: NodePort
    nodePort: 30080

repoServer:
  replicas: 2
  resources:
    limits:
      cpu: 500m
      memory: 512Mi

redis:
  resources:
    limits:
      memory: 256Mi
    requests:
      memory: 128Mi

# Disable Dex (if not using SSO)
dex:
  enabled: false

# Enable notifications
notifications:
  enabled: true
```

**Install with Custom Values:**
```bash
helm install argocd argo/argo-cd \
  --namespace argocd \
  --values argocd-values.yaml

# Or upgrade existing installation
helm upgrade argocd argo/argo-cd \
  --namespace argocd \
  --values argocd-values.yaml
```

---

### Example 2: Minimal Installation (Learning)

**Minimal Values:**
```yaml
# argocd-minimal.yaml
server:
  replicas: 1
  resources:
    limits:
      cpu: 200m
      memory: 256Mi

repoServer:
  replicas: 1
  resources:
    limits:
      cpu: 200m
      memory: 256Mi

controller:
  resources:
    limits:
      cpu: 500m
      memory: 512Mi

redis:
  resources:
    limits:
      memory: 128Mi

dex:
  enabled: false

notifications:
  enabled: false
```

**Install:**
```bash
helm install argocd argo/argo-cd -n argocd -f argocd-minimal.yaml
```

**Benefits:**
- Lower resource usage (~1GB RAM total)
- Faster startup
- Perfect for learning
- Single replicas (non-HA)

---

## 6. Deep Dive

### Helm Chart Internals

**What's Inside argo-cd Chart:**
```
argo-cd/
├── Chart.yaml              # Chart metadata
├── values.yaml             # Default configuration
├── templates/              # Kubernetes manifest templates
│   ├── argocd-server/
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   └── serviceaccount.yaml
│   ├── argocd-repo-server/
│   ├── argocd-application-controller/
│   ├── redis/
│   └── ... (all components)
└── README.md
```

**Helm Templating:**
```yaml
# Template example from chart
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ include "argo-cd.server.fullname" . }}
spec:
  replicas: {{ .Values.server.replicas | default 1 }}
  template:
    spec:
      containers:
      - name: argocd-server
        resources:
          {{- toYaml .Values.server.resources | nindent 10 }}

# Values are injected during installation
# {{ .Values.server.replicas }} → replaced with your value
```

### Understanding Helm Upgrade vs Rollback

**Upgrade Process:**
```bash
# Check current version
helm list -n argocd

# Upgrade to new version
helm upgrade argocd argo/argo-cd --version 5.52.0 -n argocd

# What happens:
# 1. Helm compares current state vs new chart
# 2. Calculates differences (added/changed/removed resources)
# 3. Applies changes incrementally
# 4. Kubernetes rolls out new pods
# 5. Old pods terminated when new ones ready
# 6. Zero-downtime upgrade (if replicas > 1)
```

**Rollback Process:**
```bash
# View release history
helm history argocd -n argocd

# Output:
# REVISION  UPDATED                  STATUS      CHART           DESCRIPTION
# 1         Mon Dec 30 10:30         deployed    argo-cd-5.51.0  Install complete
# 2         Mon Dec 30 11:00         deployed    argo-cd-5.52.0  Upgrade complete

# Rollback to revision 1
helm rollback argocd 1 -n argocd

# Kubernetes reverts to previous manifests
# Rollback takes ~30 seconds
```

---

## 7. Trade-offs & Pitfalls

**Pitfall 1: Forgot to Create Namespace**
```
Symptom: helm install fails with "namespace not found"

Error:
Error: create: failed to create: namespaces "argocd" not found

Solution:
kubectl create namespace argocd
# Then retry helm install
```

**Pitfall 2: Password Secret Not Found**
```
Symptom: Can't retrieve initial password

Error:
Error from server (NotFound): secrets "argocd-initial-admin-secret" not found

Cause: 
- Pods not fully started yet
- Secret not created

Solution:
# Wait for all pods to be Running
kubectl get pods -n argocd --watch

# Then retry password retrieval
```

**Pitfall 3: Port Already in Use**
```
Symptom: Port-forward fails

Error:
Unable to listen on port 8080: address already in use

Solution:
# Use different port
kubectl port-forward svc/argocd-server -n argocd 8081:443

# Access via http://localhost:8081
```

**Pitfall 4: SSL Certificate Warnings**
```
Symptom: Browser shows security warning

Cause:
ArgoCD uses self-signed certificate by default

Solution:
# Click "Advanced" → "Proceed"
# This is expected for local development
# For production, configure proper TLS certificate
```

---

## 8. Mental Models & Analogies

### The Restaurant Franchise Analogy

```
Helm = Restaurant Franchise System

Chart (argo-cd):
└─ Complete restaurant blueprint
   ├─ Floor plan (Kubernetes manifests)
   ├─ Equipment list (containers)
   ├─ Staff requirements (resources)
   └─ Standard operating procedures

Values (values.yaml):
└─ Location-specific customization
   ├─ Number of tables (replicas)
   ├─ Kitchen size (resource limits)
   ├─ Menu variations (enabled features)
   └─ Opening hours (service configuration)

Installation (helm install):
└─ Opening a new franchise location
   ├─ Follow blueprint
   ├─ Apply customizations
   ├─ Hire staff (start pods)
   └─ Open for business (ready to use)

Upgrade (helm upgrade):
└─ Renovating existing location
   ├─ Keep restaurant open
   ├─ Update sections gradually
   ├─ Minimal disruption
   └─ Same location, better features
```

---

## 9. Troubleshooting Guide

**Q: "Pods stuck in Pending state"**

**A:**
```bash
# Check pod events
kubectl describe pod <pod-name> -n argocd

# Common causes:
# 1. Insufficient resources
kubectl top nodes  # Check if nodes have capacity

# 2. Image pull issues
kubectl get events -n argocd | grep Pull

# Solution: Wait or add resources to cluster
```

**Q: "helm install times out"**

**A:**
```bash
# Increase timeout
helm install argocd argo/argo-cd -n argocd --timeout 10m

# Check what's happening
kubectl get pods -n argocd --watch

# Check events
kubectl get events -n argocd --sort-by='.lastTimestamp'
```

**Q: "Can't access UI after installation"**

**A:**
```bash
# Verify pods are running
kubectl get pods -n argocd

# Check service exists
kubectl get svc argocd-server -n argocd

# Test port-forward
kubectl port-forward svc/argocd-server -n argocd 8080:443

# Check firewall/security groups if on cloud
```

---

## 10. Key Takeaways

✅ **Helm is production-recommended** for ArgoCD installation

✅ **Three main steps:** Add repo → Create namespace → Install chart

✅ **Installation takes 1-2 minutes** with default configuration

✅ **Initial password** stored in Secret, retrieve before first login

✅ **NodePort service** provides persistent UI access

✅ **Easy upgrades** with `helm upgrade` command

✅ **Rollback capability** with `helm rollback` command

✅ **Customization** via values.yaml for production needs

---

## 11. Practice Exercises

### Exercise 1: Fresh Installation

1. Delete existing ArgoCD (if installed)
2. Install using Helm with default values
3. Access UI and change password
4. Verify all components healthy

### Exercise 2: Custom Configuration

1. Create custom values.yaml with:
   - 2 server replicas
   - Specific resource limits
   - NodePort 30080
2. Install ArgoCD with custom values
3. Verify customizations applied

### Exercise 3: Upgrade Simulation

1. Install specific older version
2. Upgrade to latest version
3. Check release history
4. Practice rollback

---

## 12. Further Reading

**Next Chapter:** Installing ArgoCD via Manifest (alternative method)

**Useful Commands Reference:**
```bash
# Repository management
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
helm search repo argo-cd

# Installation
helm install argocd argo/argo-cd -n argocd
helm install argocd argo/argo-cd -n argocd -f values.yaml

# Management
helm list -n argocd
helm status argocd -n argocd
helm history argocd -n argocd

# Upgrade/Rollback
helm upgrade argocd argo/argo-cd -n argocd
helm rollback argocd <revision> -n argocd

# Uninstallation
helm uninstall argocd -n argocd
kubectl delete namespace argocd
```

---

## Conclusion

**What You Accomplished:**

You now have:
- ✅ ArgoCD installed via Helm (production method)
- ✅ Understanding of Helm chart management
- ✅ Accessible ArgoCD UI
- ✅ Admin credentials configured
- ✅ Ability to upgrade and rollback
- ✅ Foundation for deploying applications

**Installation Summary:**
```bash
# Quick install commands:
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
kubectl create namespace argocd
helm install argocd argo/argo-cd -n argocd
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

**Your ArgoCD is production-ready!**

Next chapter: Alternative installation method using raw Kubernetes manifests. 🚀
