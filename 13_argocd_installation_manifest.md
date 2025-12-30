# Installing ArgoCD Using Manifest Files: Simple Alternative Method

## Prerequisites

**What you need before starting:**
- Running Kind cluster (multi-node recommended)
- kubectl configured to access your cluster
- Basic understanding of Kubernetes manifests
- Terminal access
- Internet connection for downloading manifest files

**Required setup:**
- Kind cluster running and accessible
- Minimum 8GB RAM available
- kubectl version 1.20+

**Estimated reading time:** 20-25 minutes

---

## 1. Introduction

### Why This Topic Matters

Installing ArgoCD via manifest files is the **simplest approach** for beginners. With just **one kubectl command**, you can have ArgoCD running. This chapter teaches the **quick-start method** that requires no Helm knowledge.

**What makes manifest installation valuable:**
- Extremely simple (one command)
- No additional tools required (just kubectl)
- Perfect for learning and testing
- Official ArgoCD installation method
- Works on any Kubernetes cluster
- Great for getting started quickly

**Comparing Installation Methods:**
```
Manifest Method:
✓ One command: kubectl apply -f URL
✓ No Helm required
✓ Beginner-friendly
✓ Quick setup (30 seconds)
✓ Perfect for learning
✗ Manual upgrades
✗ Less flexible customization
✗ No built-in rollback

Helm Method:
✓ Easy upgrades and rollbacks
✓ Flexible customization
✓ Production recommended
✓ Version management
✗ Requires Helm knowledge
✗ More complex initially
```

### What You'll Learn in This Chapter

1. **Understanding Kubernetes manifests** and their purpose
2. **Installing ArgoCD** with a single kubectl command
3. **What gets installed** - components breakdown
4. **Accessing ArgoCD UI** via port-forwarding
5. **Retrieving initial admin password**
6. **When to use manifest vs Helm** installation
7. **Upgrading ArgoCD** installed via manifests
8. **Troubleshooting common issues**

### The Problem Being Solved

**Learning Complexity:**
```
Beginners often face:
❌ Overwhelmed by Helm concepts
❌ Too many installation options
❌ Complex configuration files
❌ Want to start quickly
❌ Just need basic ArgoCD running
```

**Manifest Installation Solution:**
```
✅ One command to install
✅ No new tools to learn
✅ Official ArgoCD method
✅ Get started in minutes
✅ Same features as Helm install
✅ Perfect for course/learning
```

---

## 2. Concept Overview

### Understanding Kubernetes Manifests

**What is a Manifest?**
```
A Kubernetes manifest is a YAML file describing resources:
├─ Deployments
├─ Services
├─ ConfigMaps
├─ Secrets
├─ RBAC (ServiceAccounts, Roles)
└─ Other Kubernetes objects

Example:
apiVersion: apps/v1
kind: Deployment
metadata:
  name: argocd-server
spec:
  replicas: 1
  ...
```

**ArgoCD Manifest File:**
```
Official URL:
https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

Contains:
├─ All ArgoCD components
├─ ~8000+ lines of YAML
├─ Pre-configured settings
├─ Production-ready defaults
└─ Updated with each ArgoCD release

One file, complete installation!
```

### Installation Architecture

```
┌──────────────────────────────────────────────┐
│         kubectl apply -f URL                 │
│                                              │
│  Downloads manifest file from GitHub        │
│  ↓                                           │
│  Parses YAML (all resources)                │
│  ↓                                           │
│  Sends to Kubernetes API                    │
│  ↓                                           │
│  Kubernetes creates resources               │
└──────────────────────────────────────────────┘
                    ↓
┌──────────────────────────────────────────────┐
│       Kubernetes Cluster                     │
│                                              │
│  Creates in 'argocd' namespace:              │
│  ├─ 5 Deployments                            │
│  ├─ 1 StatefulSet                            │
│  ├─ 7 Services                               │
│  ├─ ConfigMaps & Secrets                     │
│  └─ RBAC resources                           │
└──────────────────────────────────────────────┘
```

### Comparison: Manifest vs Helm

```
┌─────────────────┬──────────────┬─────────────┐
│ Feature         │ Manifest     │ Helm        │
├─────────────────┼──────────────┼─────────────┤
│ Installation    │ 1 command    │ 2-3 cmds    │
│ Complexity      │ Very Simple  │ Moderate    │
│ Customization   │ Edit YAML    │ values.yaml │
│ Upgrades        │ Manual       │ helm upgrade│
│ Rollback        │ Manual       │ helm rollback│
│ Prerequisites   │ kubectl only │ kubectl+Helm│
│ Learning Curve  │ Minimal      │ Moderate    │
│ Production Use  │ OK           │ Recommended │
│ Quick Testing   │ Excellent    │ Good        │
└─────────────────┴──────────────┴─────────────┘
```

**Instructor's Recommendation (from video):**
```
"Helm is more flexible. I prefer Helm. 
But if you're a beginner, you can use manifest also."

Translation:
├─ Helm: Better for production, long-term use
├─ Manifest: Perfect for beginners, learning
├─ Both work great
└─ Choose based on your comfort level
```

---

## 3. Core Theory

### What the Manifest Contains

**High-Level Components:**
```yaml
# Simplified view of install.yaml structure

# 1. Namespace (created automatically)
---
apiVersion: v1
kind: Namespace
metadata:
  name: argocd

# 2. Custom Resource Definitions (CRDs)
---
apiVersion: apiextensions.k8s.io/v1
kind: CustomResourceDefinition
metadata:
  name: applications.argoproj.io
# ... (5 CRDs total)

# 3. ServiceAccounts, Roles, RoleBindings
---
apiVersion: v1
kind: ServiceAccount
metadata:
  name: argocd-server
# ... (many RBAC resources)

# 4. ConfigMaps
---
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-cm
data:
  # ArgoCD configuration

# 5. Secrets
---
apiVersion: v1
kind: Secret
metadata:
  name: argocd-secret
# ... (TLS certificates, passwords)

# 6. Deployments
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: argocd-server
spec:
  replicas: 1
  # ... (server configuration)

# And so on... (~8000 lines total)
```

### Installation Flow

**Step-by-Step Process:**
```
1. kubectl apply command issued
   ↓
2. kubectl downloads manifest from GitHub
   ↓
3. kubectl parses YAML (validates syntax)
   ↓
4. kubectl sends to Kubernetes API server
   ↓
5. API server creates resources in order:
   ├─ Namespace (if not exists)
   ├─ CRDs (Custom Resource Definitions)
   ├─ RBAC (ServiceAccounts, Roles)
   ├─ ConfigMaps
   ├─ Secrets
   ├─ Services
   ├─ Deployments
   └─ StatefulSets
   ↓
6. Kubernetes scheduler assigns pods to nodes
   ↓
7. Kubelet on nodes pulls container images
   ↓
8. Containers start and become ready
   ↓
9. ArgoCD is fully operational

Total time: 1-2 minutes
```

### Why This Method Works

**Simplicity Advantage:**
```
No intermediate tools:
├─ kubectl talks directly to Kubernetes
├─ No Helm templating
├─ No package management layer
├─ Direct resource creation
└─ What you see (YAML) is what you get

Perfect for:
├─ Learning ArgoCD features
├─ Quick testing
├─ Demo environments
├─ Understanding Kubernetes resources
└─ When you don't need frequent upgrades
```

---

## 4. Step-by-Step Walkthrough

### Phase 1: Pre-Installation Verification

**Verify Cluster is Running:**
```bash
# Check cluster access
kubectl cluster-info

# Expected output:
# Kubernetes control plane is running at https://127.0.0.1:xxxxx
# CoreDNS is running at...

# If error, start your Kind cluster:
# kind create cluster --name argocd-cluster --config kind-config.yaml
```

**Check Available Resources:**
```bash
# View current nodes
kubectl get nodes

# Expected output:
# NAME                          STATUS   ROLES           AGE   VERSION
# argocd-cluster-control-plane  Ready    control-plane   10m   v1.27.3
# argocd-cluster-worker         Ready    <none>          10m   v1.27.3
# argocd-cluster-worker2        Ready    <none>          10m   v1.27.3

# All nodes should be Ready
```

**Check Existing Namespaces:**
```bash
# List namespaces
kubectl get namespaces

# Should see default system namespaces:
# default, kube-system, kube-public, kube-node-lease

# argocd namespace will be created by installation
```

---

### Phase 2: Install ArgoCD (The Magic Command!)

**The One-Command Installation:**
```bash
# Install ArgoCD with official manifest
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Breakdown:
# kubectl create namespace argocd
#   └─ Creates argocd namespace first
#
# kubectl apply -n argocd -f URL
#   ├─ -n argocd: Target namespace
#   ├─ -f: File (can be URL)
#   └─ URL: Official ArgoCD manifest

# Expected output:
# customresourcedefinition.apiextensions.k8s.io/applications.argoproj.io created
# customresourcedefinition.apiextensions.k8s.io/applicationsets.argoproj.io created
# customresourcedefinition.apiextensions.k8s.io/appprojects.argoproj.io created
# serviceaccount/argocd-application-controller created
# serviceaccount/argocd-server created
# ... (100+ resources created)
# deployment.apps/argocd-server created
# deployment.apps/argocd-repo-server created
# statefulset.apps/argocd-application-controller created
# ... continues for ~100 lines

# Installation time: 10-20 seconds (downloading + creating resources)
```

**What Just Happened:**
```
Kubernetes Created:
├─ Namespace: argocd
├─ 5 Custom Resource Definitions (CRDs):
│  ├─ Application
│  ├─ ApplicationSet
│  ├─ AppProject
│  ├─ ArgoCDExport
│  └─ ... 
├─ ServiceAccounts (6x)
├─ Roles and RoleBindings (15+)
├─ ClusterRoles and ClusterRoleBindings (10+)
├─ ConfigMaps (4x):
│  ├─ argocd-cm (main config)
│  ├─ argocd-rbac-cm (RBAC config)
│  ├─ argocd-cmd-params-cm (command params)
│  └─ argocd-gpg-keys-cm (GPG keys)
├─ Secrets (3x):
│  ├─ argocd-secret (main secret)
│  ├─ argocd-initial-admin-secret (password)
│  └─ argocd-notifications-secret
├─ Services (7x):
│  ├─ argocd-server (UI/API)
│  ├─ argocd-repo-server
│  ├─ argocd-redis
│  ├─ argocd-metrics (monitoring)
│  └─ ... (metrics services)
├─ Deployments (5x):
│  ├─ argocd-server (1 replica)
│  ├─ argocd-repo-server (1 replica)
│  ├─ argocd-redis (1 replica)
│  ├─ argocd-dex-server (1 replica)
│  └─ argocd-notifications-controller (1 replica)
└─ StatefulSet (1x):
   └─ argocd-application-controller (1 replica)

Total: 100+ Kubernetes resources created!
```

---

### Phase 3: Monitor Installation Progress

**Watch Pods Being Created:**
```bash
# Watch pods in argocd namespace
kubectl get pods -n argocd --watch

# Expected progression:
# NAME                                              READY   STATUS              AGE
# argocd-application-controller-0                   0/1     ContainerCreating   5s
# argocd-dex-server-6b5d8f8b8b-xxxxx               0/1     ContainerCreating   5s
# argocd-redis-74cb89f466-xxxxx                    0/1     ContainerCreating   5s
# argocd-repo-server-6c6b8f8b8b-xxxxx              0/1     ContainerCreating   5s
# argocd-server-7d6b8c8f8b-xxxxx                   0/1     ContainerCreating   5s
# argocd-notifications-controller-xxxxx            0/1     ContainerCreating   5s

# After image pulls complete (~30-60 seconds):
# argocd-application-controller-0                   1/1     Running   0          1m
# argocd-dex-server-6b5d8f8b8b-xxxxx               1/1     Running   0          1m
# argocd-redis-74cb89f466-xxxxx                    1/1     Running   0          1m
# argocd-repo-server-6c6b8f8b8b-xxxxx              1/1     Running   0          1m
# argocd-server-7d6b8c8f8b-xxxxx                   1/1     Running   0          1m
# argocd-notifications-controller-xxxxx            1/1     Running   0          1m

# All should show READY: 1/1 and STATUS: Running
# Press Ctrl+C to stop watching
```

**Check All Resources:**
```bash
# View all resources in argocd namespace
kubectl get all -n argocd

# Shows:
# - Pods (6 pods running)
# - Services (7 services)
# - Deployments (5 deployments)
# - StatefulSets (1 statefulset)
# - ReplicaSets (5 replicasets)
```

**Verify Installation Completeness:**
```bash
# Check pods are all running
kubectl get pods -n argocd | grep -v Running

# Empty output = all pods running ✓

# Check deployments are ready
kubectl get deployments -n argocd

# Expected output:
# NAME                            READY   UP-TO-DATE   AVAILABLE   AGE
# argocd-server                   1/1     1            1           2m
# argocd-repo-server              1/1     1            1           2m
# argocd-redis                    1/1     1            1           2m
# argocd-dex-server               1/1     1            1           2m
# argocd-notifications-controller 1/1     1            1           2m

# All should show READY: 1/1
```

---

### Phase 4: Retrieve Initial Admin Password

**Get Password from Secret:**
```bash
# Extract password from Kubernetes secret
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d

# Expected output: (random string)
# 5xR9mK8pL3qT2vN

# This is your initial admin password
# Copy it for login

# Store in variable (optional)
ARGOCD_PASSWORD=$(kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d)
echo $ARGOCD_PASSWORD
```

**Understanding the Password:**
```
Secret Details:
├─ Name: argocd-initial-admin-secret
├─ Namespace: argocd
├─ Type: Opaque
├─ Data: password (base64 encoded)
└─ Auto-generated during installation

Security Note:
├─ Password is randomly generated
├─ Unique for each installation
├─ Change after first login
└─ For production, use strong password
```

**Alternative Methods to View Password:**
```bash
# Method 2: View full secret
kubectl get secret argocd-initial-admin-secret -n argocd -o yaml

# Shows:
# data:
#   password: NXhSOW1LOHBMM3FUMnZO  (base64 encoded)

# Method 3: Decode manually
echo "NXhSOW1LOHBMM3FUMnZO" | base64 -d

# Method 4: Save to file
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d > argocd-password.txt
cat argocd-password.txt
```

---

### Phase 5: Access ArgoCD UI

**Method 1: Port Forwarding (Quickest)**

```bash
# Forward local port 8080 to argocd-server service
kubectl port-forward svc/argocd-server -n argocd 8080:443

# Expected output:
# Forwarding from 127.0.0.1:8080 -> 8080
# Forwarding from [::1]:8080 -> 8080

# Keep this terminal open!
# Port forwarding runs in foreground
```

**Access in Browser:**
```
1. Open browser
2. Navigate to: http://localhost:8080
3. Accept SSL certificate warning (self-signed cert)
4. ArgoCD login page appears

Login credentials:
├─ Username: admin
└─ Password: (from secret above)

After login:
└─ Empty ArgoCD dashboard appears
   └─ This is normal - no applications yet!
```

**Method 2: NodePort Service (Persistent)**

**Patch Service to NodePort:**
```bash
# Change service type to NodePort
kubectl patch svc argocd-server -n argocd -p '{"spec": {"type": "NodePort"}}'

# Expected output:
# service/argocd-server patched

# Check assigned port
kubectl get svc argocd-server -n argocd

# Expected output:
# NAME            TYPE       CLUSTER-IP     EXTERNAL-IP   PORT(S)                      AGE
# argocd-server   NodePort   10.96.50.123   <none>        80:31234/TCP,443:32123/TCP   5m

# Note the NodePort (31234 for HTTP, 32123 for HTTPS)
```

**Set Specific NodePort (30080 as configured in Kind):**
```bash
# Edit service to use specific port
kubectl edit svc argocd-server -n argocd

# In editor, find the ports section:
spec:
  ports:
  - name: http
    port: 80
    protocol: TCP
    targetPort: 8080
    nodePort: 30080    # Add this line (or modify existing)
  - name: https
    port: 443
    protocol: TCP
    targetPort: 8080
    nodePort: 30443    # Add this line

# Save and exit (:wq in vi)

# Or use patch command:
kubectl patch svc argocd-server -n argocd --type='json' \
  -p='[{"op": "replace", "path": "/spec/ports/0/nodePort", "value":30080}]'
```

**Access via NodePort:**
```
Browser: http://localhost:30080

Login:
├─ Username: admin
└─ Password: (from secret)

Advantage:
├─ No port-forward needed
├─ Works even after closing terminal
└─ More production-like setup
```

---

### Phase 6: First Login and Setup

**Initial Login:**
```
1. Open ArgoCD UI (localhost:8080 or localhost:30080)
2. Username: admin
3. Password: (your retrieved password)
4. Click "Sign In"
5. Success! Empty dashboard appears
```

**Change Admin Password (Recommended):**

**Via UI:**
```
1. Click user icon (top-right, shows "admin")
2. Select "User Info"
3. Click "Update Password"
4. Fill form:
   ├─ Current Password: (initial password)
   ├─ New Password: (your secure password)
   └─ Confirm Password: (repeat new)
5. Click "Save"
6. Password changed successfully!
7. Logout and login with new password
```

**Learning Environment Password (Instructor's Example):**
```
In the video course, instructor uses: test@123

This is ONLY acceptable for:
✓ Learning environments
✓ Local development
✓ Temporary testing

NEVER use in:
✗ Production
✗ Shared environments
✗ Internet-accessible systems

Production passwords should be:
├─ 16+ characters
├─ Mix of upper/lower/numbers/symbols
├─ Managed by password manager
└─ Rotated regularly
```

---

### Phase 7: Verify Installation

**Check All Components:**
```bash
# View all pods
kubectl get pods -n argocd

# Expected: All Running, READY 1/1

# Check services
kubectl get svc -n argocd

# Expected: 7 services (argocd-server, redis, repo-server, etc.)

# Check configmaps
kubectl get cm -n argocd

# Expected: argocd-cm, argocd-rbac-cm, etc.

# Check secrets
kubectl get secrets -n argocd

# Expected: argocd-secret, argocd-initial-admin-secret, etc.
```

**Test ArgoCD API:**
```bash
# Port-forward (if not already running)
kubectl port-forward svc/argocd-server -n argocd 8080:443 &

# Test API endpoint
curl -k https://localhost:8080/api/version

# Expected output:
# {"Version":"v2.9.0+xxxxx","BuildDate":"2024-xx-xx","GitCommit":"..."}

# Kill background port-forward
kill %1
```

**Check Logs for Errors:**
```bash
# Check argocd-server logs
kubectl logs -n argocd deployment/argocd-server --tail=20

# Should show: "Argo CD server is now running"
# No error messages

# Check application-controller logs
kubectl logs -n argocd statefulset/argocd-application-controller --tail=20

# Should show: "Starting Application controller"
# No critical errors
```

---

## 5. Practical Examples

### Example 1: Complete Fresh Installation Script

```bash
#!/bin/bash
# install-argocd-manifest.sh

echo "=== Installing ArgoCD via Manifest ==="

# Step 1: Create namespace
echo "Creating namespace..."
kubectl create namespace argocd

# Step 2: Install ArgoCD
echo "Installing ArgoCD..."
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Step 3: Wait for pods to be ready
echo "Waiting for pods to be ready..."
kubectl wait --for=condition=ready pod -l app.kubernetes.io/name=argocd-server -n argocd --timeout=300s

# Step 4: Get initial password
echo "Retrieving initial admin password..."
ARGOCD_PASSWORD=$(kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d)

# Step 5: Setup NodePort
echo "Setting up NodePort on 30080..."
kubectl patch svc argocd-server -n argocd -p '{"spec": {"type": "NodePort"}}'
kubectl patch svc argocd-server -n argocd --type='json' -p='[{"op": "replace", "path": "/spec/ports/0/nodePort", "value":30080}]'

# Step 6: Display info
echo ""
echo "=== ArgoCD Installation Complete ==="
echo "Access URL: http://localhost:30080"
echo "Username: admin"
echo "Password: $ARGOCD_PASSWORD"
echo ""
echo "Save this password securely!"
echo "================================="
```

**Run Script:**
```bash
chmod +x install-argocd-manifest.sh
./install-argocd-manifest.sh
```

---

### Example 2: Upgrading ArgoCD

**Check Current Version:**
```bash
# View current ArgoCD version
kubectl get deployment argocd-server -n argocd -o jsonpath='{.spec.template.spec.containers[0].image}'

# Output: quay.io/argoproj/argocd:v2.9.0
```

**Upgrade to New Version:**
```bash
# Upgrade by applying new manifest
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/v2.10.0/manifests/install.yaml

# Kubernetes updates resources to new version
# Pods restart with new image
# Takes 1-2 minutes

# Verify new version
kubectl get deployment argocd-server -n argocd -o jsonpath='{.spec.template.spec.containers[0].image}'
# Output: quay.io/argoproj/argocd:v2.10.0
```

**Downgrade (if needed):**
```bash
# Apply older version manifest
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/v2.9.0/manifests/install.yaml

# Reverts to v2.9.0
```

---

## 6. Deep Dive

### Understanding kubectl apply

**How kubectl apply Works:**
```
kubectl apply -f manifest.yaml

Process:
1. kubectl reads YAML file
2. Parses and validates syntax
3. For each resource:
   ├─ Check if resource exists
   ├─ If exists: Calculate diff
   │  └─ Apply changes (update)
   └─ If not exists: Create new
4. Applies changes to cluster
5. Kubernetes reconciles state

Idempotent:
├─ Can run multiple times safely
├─ Only applies necessary changes
└─ No errors if already exists
```

**apply vs create:**
```bash
# create: Fails if resource exists
kubectl create -f manifest.yaml
# Error: already exists

# apply: Updates if exists, creates if not
kubectl apply -f manifest.yaml
# Success: configured or created

Recommendation: Use apply for manifests
```

### Manifest File Structure

**Viewing the Manifest:**
```bash
# Download manifest to examine
curl -O https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# View first 100 lines
head -n 100 install.yaml

# Count resources
grep "^kind:" install.yaml | sort | uniq -c

# Output example:
#   5 kind: ClusterRole
#   5 kind: ClusterRoleBinding
#   4 kind: ConfigMap
#   5 kind: CustomResourceDefinition
#   5 kind: Deployment
#  10 kind: Role
#  10 kind: RoleBinding
#   7 kind: Service
#   6 kind: ServiceAccount
#   1 kind: StatefulSet
# ... etc
```

---

## 7. Trade-offs & Pitfalls

**Pitfall 1: Namespace Already Exists**
```
Symptom: Error creating namespace

Error:
Error from server (AlreadyExists): namespaces "argocd" already exists

Solution:
# Just continue with kubectl apply
kubectl apply -n argocd -f <manifest URL>
# apply is idempotent - safe to run again
```

**Pitfall 2: ImagePullBackOff Errors**
```
Symptom: Pods stuck in ImagePullBackOff

Cause:
├─ Network issues
├─ Rate limiting (Docker Hub)
└─ Slow internet

Solution:
# Wait longer - images are large (~200MB)
kubectl get pods -n argocd --watch

# Check pod events
kubectl describe pod <pod-name> -n argocd

# Usually resolves after few minutes
```

**Pitfall 3: Lost Initial Password**
```
Symptom: Forgot to save initial password

Solution:
# Retrieve it again from secret
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d

# If secret was deleted:
# Reset via argocd-server pod
kubectl -n argocd exec -it deployment/argocd-server -- argocd admin initial-password
```

**Pitfall 4: Port Already in Use**
```
Symptom: Port-forward fails

Error:
Unable to listen on port 8080: address already in use

Solution:
# Use different port
kubectl port-forward svc/argocd-server -n argocd 8081:443

# Or find and kill process using 8080
lsof -ti:8080 | xargs kill
```

---

## 8. Mental Models & Analogies

### The Pre-Packaged Meal Analogy

```
Manifest Installation = Pre-Packaged Complete Meal

Characteristics:
├─ Everything included in one package
├─ Just heat and serve (kubectl apply)
├─ No customization needed
├─ Perfect for busy people (beginners)
├─ Standard portions (default configs)
└─ Can't easily adjust ingredients

Helm Installation = Meal Kit with Recipe:
├─ Choose ingredients (values)
├─ Follow recipe (Helm chart)
├─ Customize to taste (custom values)
├─ More control, more steps
└─ Can easily modify portions

Both give same meal (ArgoCD), different prep!
```

---

## 9. Troubleshooting Guide

**Q: "Pods not starting - stuck in Pending"**

**A:**
```bash
# Check node resources
kubectl top nodes

# Check pod events
kubectl describe pod <pod-name> -n argocd

# Common causes:
# - Insufficient resources
# - Image pull issues
# - Node issues

# Solution: Wait or check cluster health
```

**Q: "Can't access UI after installation"**

**A:**
```bash
# Verify pods are running
kubectl get pods -n argocd

# Check service exists
kubectl get svc argocd-server -n argocd

# Try port-forward
kubectl port-forward svc/argocd-server -n argocd 8080:443

# Access http://localhost:8080
```

**Q: "How to completely uninstall ArgoCD?"**

**A:**
```bash
# Delete all resources via manifest
kubectl delete -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Delete namespace
kubectl delete namespace argocd

# Verify deletion
kubectl get all -n argocd
# Should show: No resources found
```

---

## 10. Key Takeaways

✅ **Manifest installation is the simplest method** - one command!

✅ **Perfect for beginners** learning ArgoCD

✅ **kubectl apply is idempotent** - safe to run multiple times

✅ **Same features as Helm** installation

✅ **Official ArgoCD method** - maintained by project

✅ **Upgrading requires manual manifest application**

✅ **NodePort or port-forward** for UI access

✅ **Initial password in Secret** - retrieve before first login

---

## 11. Practice Exercises

### Exercise 1: Clean Installation

1. Delete any existing ArgoCD
2. Install via manifest method
3. Verify all pods running
4. Access UI and change password
5. Document any issues encountered

### Exercise 2: Installation Script

Create automated installation script with:
- Namespace creation
- Manifest application
- Password retrieval
- NodePort setup
- Health check

### Exercise 3: Comparison

Install ArgoCD twice:
- Once with manifest
- Once with Helm (different cluster)

Compare:
- Installation complexity
- Time taken
- Resources created
- Ease of customization

---

## 12. Further Reading

**Next Chapter:** Deploying Your First Application with ArgoCD

**Useful Commands Reference:**
```bash
# Installation
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Password retrieval
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d

# Access
kubectl port-forward svc/argocd-server -n argocd 8080:443

# Upgrade
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/v2.10.0/manifests/install.yaml

# Uninstall
kubectl delete -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl delete namespace argocd
```

**Official Resources:**
- ArgoCD Getting Started: https://argo-cd.readthedocs.io/en/stable/getting_started/
- Installation Manifest: https://github.com/argoproj/argo-cd/tree/master/manifests

---

## Conclusion

**What You Accomplished:**

You now have:
- ✅ ArgoCD installed via manifest method
- ✅ Understanding of kubectl apply
- ✅ Accessible ArgoCD UI
- ✅ Admin credentials configured
- ✅ Knowledge of when to use manifest vs Helm
- ✅ Ready to deploy applications!

**Quick Install Summary:**
```bash
# Three commands to running ArgoCD:
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d

# That's it! Access via:
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

**Comparison Complete:**

You've now learned **both installation methods**:
- **Helm:** Production-recommended, flexible, easy upgrades
- **Manifest:** Beginner-friendly, simple, quick start

**Choose based on your needs!**

Next: Let's deploy your first application with ArgoCD! 🚀
