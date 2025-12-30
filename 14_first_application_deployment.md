# Deploying Your First Application with ArgoCD: Complete Walkthrough

## Prerequisites

**What you need before starting:**
- ArgoCD installed and running (Helm or Manifest)
- ArgoCD UI accessible (via port-forward or NodePort)
- Admin credentials and logged in
- Kind cluster running with ArgoCD
- kubectl CLI configured
- ArgoCD CLI installed (optional but recommended)

**Required knowledge:**
- Basic Git concepts
- Basic Kubernetes resources (Deployments, Services)
- Understanding of ArgoCD architecture

**Estimated reading time:** 35-40 minutes

---

## 1. Introduction

### Why This Topic Matters

Deploying your first application is the **breakthrough moment** where ArgoCD's power becomes real. This is where theory transforms into practice, and you see **GitOps in action**.

**What makes this chapter transformative:**
- See ArgoCD pull-based deployment live
- Understand the complete application lifecycle
- Learn the UI, CLI, and declarative approaches
- Experience automatic synchronization
- Master troubleshooting deployment issues
- Build confidence for complex deployments

**The Magic of GitOps Deployment:**
```
Traditional Way:
1. Write Kubernetes YAML
2. Run kubectl apply -f deployment.yaml
3. Manual process, error-prone
4. No tracking, no history
5. Hard to replicate

ArgoCD GitOps Way:
1. Commit YAML to Git repository
2. Create ArgoCD Application
3. ArgoCD automatically deploys
4. Continuous monitoring and sync
5. Full history and audit trail
6. One-click rollback
```

### What You'll Learn in This Chapter

1. **Connecting Git repositories** to ArgoCD
2. **Creating ArgoCD Applications** via UI and CLI
3. **Understanding Application concepts** (Source, Destination, Sync Policy)
4. **Deploying Nginx application** step-by-step
5. **Verifying deployment** in Kubernetes cluster
6. **Manual vs Automatic sync** policies
7. **Troubleshooting common issues**
8. **Updating applications** and observing sync
9. **Deleting applications** safely

### The Problem Being Solved

**Deployment Complexity:**
```
Before ArgoCD:
❌ Manual kubectl commands
❌ No deployment history
❌ Environment drift undetected
❌ No easy rollback
❌ Manual monitoring required
❌ Team coordination difficult

With ArgoCD:
✅ Git as single source of truth
✅ Automatic deployment from Git
✅ Drift detection and alerting
✅ One-click rollback
✅ Continuous synchronization
✅ Collaborative via Git workflows
```

---

## 2. Concept Overview

### ArgoCD Application Architecture

```
┌─────────────────────────────────────────────┐
│            Git Repository                   │
│  (Single Source of Truth)                   │
│                                             │
│  ┌───────────────────────────────────────┐ │
│  │  Kubernetes Manifests                 │ │
│  │  ├─ deployment.yaml                   │ │
│  │  ├─ service.yaml                      │ │
│  │  └─ configmap.yaml                    │ │
│  └───────────────────────────────────────┘ │
└─────────────────────────────────────────────┘
              │
              │ ArgoCD monitors
              │ (pull-based)
              ▼
┌─────────────────────────────────────────────┐
│         ArgoCD Server                       │
│  ┌───────────────────────────────────────┐ │
│  │   Application CR                      │ │
│  │   ├─ Source: Git repo + path          │ │
│  │   ├─ Destination: K8s cluster         │ │
│  │   └─ Sync Policy: manual/auto         │ │
│  └───────────────────────────────────────┘ │
└─────────────────────────────────────────────┘
              │
              │ Deploys to
              ▼
┌─────────────────────────────────────────────┐
│      Kubernetes Cluster                     │
│  ┌───────────────────────────────────────┐ │
│  │  Running Application                  │ │
│  │  ├─ nginx Deployment (3 replicas)     │ │
│  │  ├─ nginx Service (ClusterIP)         │ │
│  │  └─ Pods running                      │ │
│  └───────────────────────────────────────┘ │
└─────────────────────────────────────────────┘
```

### ArgoCD Application Concepts

**1. Application (Custom Resource)**
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: nginx
  namespace: argocd
spec:
  # Where is the source code?
  source:
    repoURL: https://github.com/user/repo
    path: ui-approach/nginx
    targetRevision: main
  
  # Where to deploy?
  destination:
    server: https://kubernetes.default.svc
    namespace: default
  
  # How to sync?
  syncPolicy:
    automated: {}  # or manual
```

**2. Source (Where manifests live)**
```
Source Components:
├─ repoURL: Git repository URL
├─ path: Directory containing manifests
├─ targetRevision: Branch, tag, or commit SHA
└─ Can be Helm chart, Kustomize, or plain YAML
```

**3. Destination (Where to deploy)**
```
Destination Components:
├─ server: Kubernetes cluster API endpoint
│  └─ In-cluster: https://kubernetes.default.svc
│  └─ External: https://my-cluster.example.com
├─ namespace: Target namespace in cluster
└─ Can deploy to multiple clusters
```

**4. Sync Policy**
```
Manual Sync:
├─ User clicks "Sync" button
├─ Or runs: argocd app sync APP_NAME
├─ Good for: Production, controlled deployments
└─ More control, deliberate changes

Automated Sync:
├─ ArgoCD syncs automatically on Git changes
├─ No manual intervention
├─ Good for: Development, CI/CD pipelines
└─ Fast feedback, continuous deployment
```

### Application States

**Health Status:**
```
Healthy:
└─ All resources running properly
   └─ Deployments: Available replicas match desired
   └─ Pods: Running and ready

Progressing:
└─ Resources being created/updated
   └─ Deployment rolling out
   └─ Pods starting

Degraded:
└─ Resources not healthy
   └─ Pods crashing
   └─ Image pull failures

Suspended:
└─ Application paused
   └─ Zero replicas
```

**Sync Status:**
```
Synced:
└─ Git matches Kubernetes cluster
   └─ Desired state = Actual state

OutOfSync:
└─ Git differs from cluster
   └─ Manual changes in cluster
   └─ New commits in Git
   └─ Configuration drift

Unknown:
└─ ArgoCD can't determine status
   └─ Network issues
   └─ Permissions problems
```

---

## 3. Core Theory

### GitOps Workflow with ArgoCD

**Step-by-Step Flow:**
```
1. Developer commits changes to Git
   ├─ Modifies deployment.yaml
   ├─ Changes image version
   └─ Pushes to main branch

2. ArgoCD detects changes
   ├─ Polls Git repository (every 3 minutes by default)
   ├─ Or webhook triggers immediate check
   └─ Compares Git vs Cluster state

3. ArgoCD shows OutOfSync status
   ├─ UI displays differences
   ├─ Shows what will change
   └─ Waits for sync (manual) or syncs (auto)

4. Sync operation executes
   ├─ ArgoCD applies changes to cluster
   ├─ kubectl apply behind the scenes
   └─ Monitors progress

5. Application becomes Synced and Healthy
   ├─ New pods running
   ├─ Old pods terminated
   └─ Service updated
```

### Three Ways to Deploy

**Method 1: UI Approach (Visual)**
```
Best for:
✓ Beginners learning ArgoCD
✓ Quick testing and exploration
✓ Visualizing application state
✓ Troubleshooting deployments

Steps:
1. Click "New App"
2. Fill in form (name, source, destination)
3. Click "Create"
4. Watch deployment in UI
```

**Method 2: CLI Approach (Command-line)**
```
Best for:
✓ Automation and scripting
✓ CI/CD pipeline integration
✓ Power users
✓ Batch operations

Steps:
1. argocd app create APP_NAME
2. Specify source and destination
3. Sync application
4. Monitor via CLI
```

**Method 3: Declarative Approach (GitOps for Apps)**
```
Best for:
✓ Production environments
✓ Infrastructure as Code
✓ Version-controlled app configs
✓ App-of-Apps pattern

Steps:
1. Write Application YAML
2. Commit to Git
3. Apply to cluster
4. ArgoCD manages itself!
```

---

## 4. Step-by-Step Walkthrough

### Phase 1: Prepare Git Repository

**Use Demo Repository:**
```
Repository: https://github.com/LondheShubham153/argocd-demos
Structure:
├─ ui-approach/
│  └─ nginx/
│     └─ deployment.yaml    ← We'll use this!
├─ cli-approach/
│  └─ apache/
│     └─ deployment.yaml
├─ declarative/
│  └─ online-shop/
│     └─ application.yaml
└─ README.md

This repository contains demo applications
specifically designed for this course!
```

**Inspect Nginx Manifest:**
```yaml
# ui-approach/nginx/deployment.yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 3                    # 3 nginx pods
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.25        # Nginx version 1.25
        ports:
        - containerPort: 80
        resources:
          requests:
            memory: "64Mi"
            cpu: "100m"
          limits:
            memory: "128Mi"
            cpu: "200m"
---
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: ClusterIP
```

**What This Deploys:**
```
Deployment:
├─ 3 replicas of nginx
├─ Image: nginx:1.25
├─ Resource limits set
└─ Exposes port 80

Service:
├─ ClusterIP type
├─ Routes traffic to nginx pods
└─ Accessible within cluster
```

---

### Phase 2: Connect Repository to ArgoCD

**Via UI:**
```
1. Login to ArgoCD UI (http://localhost:8080 or :30080)
2. Click "Settings" (gear icon, left sidebar)
3. Click "Repositories"
4. Click "Connect Repo"
5. Fill in repository details:
   ├─ Method: HTTPS
   ├─ Type: Git
   ├─ Name: argocd-demos
   ├─ Repository URL: https://github.com/LondheShubham153/argocd-demos
   ├─ Project: default
   ├─ Username: (leave empty for public repo)
   └─ Password: (leave empty for public repo)
6. Click "Connect"
7. Status shows "Successful" ✓
```

**Via CLI:**
```bash
# Add repository using argocd CLI
argocd repo add https://github.com/LondheShubham153/argocd-demos \
  --name argocd-demos \
  --project default

# Expected output:
# Repository 'https://github.com/LondheShubham153/argocd-demos' added

# List repositories
argocd repo list

# Expected output:
# TYPE  NAME           REPO                                              INSECURE  OCI    LFS    CREDS  STATUS
# git   argocd-demos   https://github.com/...argocd-demos               false     false  false  false  Successful
```

**Verify Repository Connection:**
```bash
# Check repository status
argocd repo get https://github.com/LondheShubham153/argocd-demos

# Shows:
# - Connection status
# - Last synced time
# - Any errors (if present)
```

---

### Phase 3: Add Kubernetes Cluster (if not already done)

**Check Current Clusters:**
```bash
# List clusters known to ArgoCD
argocd cluster list

# Expected output might show:
# SERVER                          NAME              VERSION  STATUS
# https://kubernetes.default.svc  in-cluster                 Successful

# "in-cluster" = ArgoCD's own cluster (where ArgoCD is installed)
```

**Add Kind Cluster:**
```bash
# Get kubectl context name
kubectl config get-contexts

# Expected output:
# CURRENT   NAME                  CLUSTER               AUTHINFO
# *         kind-argocd-cluster   kind-argocd-cluster   kind-argocd-cluster

# Add cluster to ArgoCD
argocd cluster add kind-argocd-cluster --name argocd-cluster --insecure

# Breakdown:
# argocd cluster add              : Add cluster command
# kind-argocd-cluster            : kubectl context name
# --name argocd-cluster          : Friendly name for ArgoCD
# --insecure                     : Skip TLS verification (for local)

# Expected output:
# WARNING: This will create a service account `argocd-manager` on the cluster referenced by context `kind-argocd-cluster` with full cluster level privileges. Do you want to continue [y/N]? y
# INFO[0001] ServiceAccount "argocd-manager" created in namespace "kube-system"
# INFO[0001] ClusterRole "argocd-manager-role" created
# INFO[0001] ClusterRoleBinding "argocd-manager-role-binding" created
# Cluster 'https://xxx.xxx.xxx.xxx:xxxx' added
```

**What Just Happened:**
```
ArgoCD created in your cluster:
├─ ServiceAccount: argocd-manager (in kube-system)
├─ ClusterRole: argocd-manager-role
│  └─ Permissions: Full cluster access
│     └─ get, list, create, update, delete resources
└─ ClusterRoleBinding: argocd-manager-role-binding
   └─ Links ServiceAccount to ClusterRole

Why?
├─ ArgoCD needs permissions to deploy
├─ ServiceAccount authenticates ArgoCD
├─ ClusterRole defines what ArgoCD can do
└─ Production: Use more restrictive permissions
```

**Verify Cluster Added:**
```bash
# List clusters again
argocd cluster list

# Now shows both:
# SERVER                          NAME              VERSION  STATUS
# https://kubernetes.default.svc  in-cluster                 Successful
# https://172.18.0.2:6443         argocd-cluster    1.27     Successful
```

---

### Phase 4: Create Application via UI (Method 1)

**Step-by-Step UI Creation:**

**1. Navigate to Applications:**
```
1. Go to ArgoCD UI home page
2. Click "Applications" (left sidebar, or you're already there)
3. Empty screen shows (no applications yet)
4. Click "+ New App" button (top-right)
```

**2. Fill General Section:**
```
Application Name: nginx
├─ This is the app identifier in ArgoCD
├─ Must be unique
└─ Lowercase, hyphens allowed

Project: default
├─ ArgoCD project for grouping apps
├─ default project exists by default
└─ Can create custom projects later

Sync Policy: Manual
├─ Manual: You click "Sync" to deploy
├─ Automatic: Auto-syncs on Git changes
└─ Start with Manual for learning

Auto-Create Namespace: ✓ (checked)
├─ Creates namespace if doesn't exist
├─ Prevents errors
└─ Good practice
```

**3. Fill Source Section:**
```
Repository URL: https://github.com/LondheShubham153/argocd-demos
├─ Select from dropdown (already connected)
├─ Or paste URL

Revision: main
├─ Git branch to track
├─ Can use: branch, tag, or commit SHA
└─ main = latest code on main branch

Path: ui-approach/nginx
├─ Directory containing manifests
├─ Relative to repository root
└─ ArgoCD deploys all YAML files in this path
```

**4. Fill Destination Section:**
```
Cluster URL: https://172.18.0.2:6443 (or in-cluster)
├─ Select your added cluster
├─ Or use in-cluster (ArgoCD's own cluster)
└─ We'll use argocd-cluster

Namespace: default
├─ Target namespace for deployment
├─ Will be auto-created if doesn't exist
└─ Can use any namespace name
```

**5. Review and Create:**
```
1. Scroll down to review all settings
2. Click "Create" button (top of form)
3. ArgoCD creates Application CR
4. Redirected to application view
5. Application shows "OutOfSync" status (expected)
```

**Application View Explanation:**
```
Top Status Bar:
├─ Health: Unknown/Progressing/Healthy/Degraded
├─ Sync Status: Synced/OutOfSync
├─ Last Synced: Timestamp
└─ Buttons: Sync, Refresh, Delete, etc.

Resource Tree (Middle):
├─ Visual graph of all resources
├─ Deployment → ReplicaSet → Pods
├─ Service
└─ Color-coded by status

Details Panel (Bottom):
├─ Events log
├─ Manifest diff
└─ Sync result
```

---

### Phase 5: Sync and Deploy Application

**Manual Sync (First Deployment):**

**Via UI:**
```
1. Click "Sync" button (top-right)
2. Sync options panel appears:
   ├─ Revision: main (current)
   ├─ Prune: Delete resources not in Git
   ├─ Dry Run: Preview without applying
   └─ Resources: Select all (default)
3. Click "Synchronize" button
4. Watch deployment happen!
```

**What You'll See:**
```
1. Sync Status changes to "Syncing"
2. Resources appear in tree:
   ├─ Deployment (creating)
   ├─ ReplicaSet (creating)
   ├─ Pods (progressing)
   └─ Service (healthy)
3. Pods progress through states:
   ├─ ContainerCreating
   ├─ Running
   └─ Healthy (green check)
4. Overall status becomes:
   ├─ Sync Status: Synced ✓
   └─ Health Status: Healthy ✓

Time taken: 30-60 seconds (depends on image pull)
```

**Via CLI:**
```bash
# Sync application
argocd app sync nginx

# Expected output:
# Name:               nginx
# Project:            default
# Server:             https://172.18.0.2:6443
# Namespace:          default
# URL:                https://localhost:8080/applications/nginx
# Repo:               https://github.com/LondheShubham153/argocd-demos
# Target:             main
# Path:               ui-approach/nginx
# SyncWindow:         Sync Allowed
# Sync Policy:        <none>
# Sync Status:        Synced to main (abc1234)
# Health Status:      Progressing
# 
# GROUP  KIND        NAMESPACE  NAME               STATUS     HEALTH       HOOK  MESSAGE
#        Service     default    nginx-service      Synced     Healthy            service/nginx-service created
# apps   Deployment  default    nginx-deployment   OutOfSync  Progressing        deployment.apps/nginx-deployment created

# Wait a minute, then check status
argocd app get nginx

# Shows full status including pods
```

---

### Phase 6: Verify Deployment in Kubernetes

**Check Pods:**
```bash
# List pods in default namespace
kubectl get pods -n default

# Expected output:
# NAME                                READY   STATUS    RESTARTS   AGE
# nginx-deployment-5d6f8b8b8b-abc12   1/1     Running   0          2m
# nginx-deployment-5d6f8b8b8b-def34   1/1     Running   0          2m
# nginx-deployment-5d6f8b8b8b-ghi56   1/1     Running   0          2m

# 3 nginx pods running (replicas: 3)
```

**Check Deployment:**
```bash
# Get deployment details
kubectl get deployment nginx-deployment -n default

# Expected output:
# NAME               READY   UP-TO-DATE   AVAILABLE   AGE
# nginx-deployment   3/3     3            3           3m

# READY 3/3 = All replicas running
```

**Check Service:**
```bash
# Get service details
kubectl get svc nginx-service -n default

# Expected output:
# NAME            TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
# nginx-service   ClusterIP   10.96.123.45    <none>        80/TCP    3m
```

**Test Nginx Application:**
```bash
# Port-forward to access nginx
kubectl port-forward svc/nginx-service -n default 8081:80

# Open another terminal
curl http://localhost:8081

# Expected output:
# <!DOCTYPE html>
# <html>
# <head>
# <title>Welcome to nginx!</title>
# ...

# Success! Nginx is running!
```

**View Logs:**
```bash
# Get logs from one pod
kubectl logs -n default deployment/nginx-deployment --tail=20

# Shows nginx access logs
# Empty if no traffic yet

# After curl:
# 127.0.0.1 - - [30/Dec/2024:10:30:00 +0000] "GET / HTTP/1.1" 200 615
```

---

### Phase 7: Understanding Application Status

**Health Status Details:**

**In ArgoCD UI:**
```
Healthy (Green):
├─ Deployment: desired replicas = available replicas
├─ Service: endpoints exist
├─ Pods: all running and ready
└─ ConfigMaps/Secrets: exist

Progressing (Blue):
├─ Deployment: rolling update in progress
├─ Pods: starting up
└─ Temporary state

Degraded (Red/Orange):
├─ Deployment: replicas not available
├─ Pods: crashing or failing
└─ Image pull errors

Suspended:
├─ Replicas set to 0
├─ Application paused
```

**Sync Status Details:**
```
Synced:
├─ Git SHA matches deployed resources
├─ No differences detected
└─ Green checkmark

OutOfSync:
├─ Git differs from cluster
├─ Shows what changed
├─ Need to sync (manual or auto)

Unknown:
├─ Can't determine status
├─ Check ArgoCD logs
```

---

## 5. Practical Examples

### Example 1: Creating Application via CLI

```bash
# Create nginx application using CLI
argocd app create nginx-cli \
  --repo https://github.com/LondheShubham153/argocd-demos \
  --path ui-approach/nginx \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace default \
  --sync-policy manual

# Breakdown:
# nginx-cli                        : Application name
# --repo                           : Git repository URL
# --path                           : Path to manifests
# --dest-server                    : Target cluster
# --dest-namespace                 : Target namespace
# --sync-policy manual             : Manual sync (not automated)

# Expected output:
# application 'nginx-cli' created

# Sync the application
argocd app sync nginx-cli

# Get application status
argocd app get nginx-cli
```

---

### Example 2: Automatic Sync Policy

**Enable Auto-Sync via UI:**
```
1. Go to application view (nginx)
2. Click "App Details" button
3. Find "Sync Policy" section
4. Click "Enable Auto-Sync"
5. Optionally enable:
   ├─ Prune Resources (delete removed resources)
   └─ Self Heal (revert manual changes)
6. Click "OK"
```

**Enable Auto-Sync via CLI:**
```bash
# Update sync policy to automated
argocd app set nginx --sync-policy automated

# With prune and self-heal
argocd app set nginx --sync-policy automated --auto-prune --self-heal

# Verify
argocd app get nginx | grep "Sync Policy"
# Output: Sync Policy:        Automated (Prune)
```

**Test Auto-Sync:**
```bash
# Make change in Git (if you forked repo)
# Or watch what happens when instructor makes change

# ArgoCD detects change within 3 minutes (default)
# Automatically syncs
# Application updates without manual intervention!
```

---

### Example 3: Declarative Application Creation

**Create Application YAML:**
```yaml
# nginx-app.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: nginx-declarative
  namespace: argocd
spec:
  project: default
  
  source:
    repoURL: https://github.com/LondheShubham153/argocd-demos
    targetRevision: main
    path: ui-approach/nginx
  
  destination:
    server: https://kubernetes.default.svc
    namespace: default
  
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

**Apply Application:**
```bash
# Apply Application CR to cluster
kubectl apply -f nginx-app.yaml -n argocd

# ArgoCD detects new Application resource
# Automatically syncs (because automated: true)

# Check application
argocd app get nginx-declarative

# This is "App-of-Apps" pattern foundation!
```

---

## 6. Deep Dive

### Application Resource Structure

**Complete Application Spec:**
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app
  namespace: argocd
  finalizers:
    - resources-finalizer.argocd.argoproj.io  # Cascade delete

spec:
  # Project
  project: default
  
  # Source
  source:
    repoURL: https://github.com/user/repo
    targetRevision: HEAD  # or branch, tag, SHA
    path: path/to/manifests
    
    # For Helm charts:
    helm:
      valueFiles:
        - values.yaml
      parameters:
        - name: image.tag
          value: v1.2.3
    
    # For Kustomize:
    kustomize:
      namePrefix: prod-
      commonLabels:
        env: production
  
  # Destination
  destination:
    server: https://kubernetes.default.svc
    namespace: my-namespace
  
  # Sync Policy
  syncPolicy:
    automated:
      prune: true      # Delete resources not in Git
      selfHeal: true   # Revert manual cluster changes
      allowEmpty: false
    
    syncOptions:
      - CreateNamespace=true
      - PrunePropagationPolicy=foreground
      - PruneLast=true
    
    retry:
      limit: 5
      backoff:
        duration: 5s
        factor: 2
        maxDuration: 3m
  
  # Health assessment
  ignoreDifferences:
    - group: apps
      kind: Deployment
      jsonPointers:
        - /spec/replicas  # Ignore replica differences
```

### Sync Strategies

**Sync Options:**
```
CreateNamespace:
├─ Auto-create namespace if doesn't exist
└─ Prevents sync failures

Prune:
├─ Delete resources removed from Git
└─ Keeps cluster clean

PruneLast:
├─ Prune resources after new ones are healthy
└─ Prevents downtime

Replace:
├─ Use replace instead of apply
└─ For resources that don't support strategic merge

ServerSideApply:
├─ Use server-side apply (K8s 1.16+)
└─ Better conflict resolution
```

---

## 7. Trade-offs & Pitfalls

**Pitfall 1: OutOfSync But Actually Synced**
```
Symptom: ArgoCD shows OutOfSync even after sync

Causes:
├─ Kubernetes modifies resources (e.g., replicas by HPA)
├─ Default values added by K8s
└─ Timestamps and generated fields

Solution:
# Use ignoreDifferences in Application spec
ignoreDifferences:
  - group: apps
    kind: Deployment
    jsonPointers:
      - /spec/replicas
```

**Pitfall 2: Image Pull Errors**
```
Symptom: Pods stuck in ImagePullBackOff

Cause:
├─ Wrong image name
├─ Private registry without secrets
├─ Network issues

Solution:
kubectl describe pod <pod-name> -n default
# Check Events section for exact error
# Fix image name or add imagePullSecrets
```

**Pitfall 3: Namespace Not Created**
```
Symptom: Sync fails with "namespace not found"

Cause: Auto-create namespace not enabled

Solution:
# Enable in UI: App Details → Sync Options → CreateNamespace
# Or in YAML:
syncPolicy:
  syncOptions:
    - CreateNamespace=true
```

---

## 8. Mental Models & Analogies

### The Recipe Book Analogy

```
Git Repository = Recipe Book
├─ Contains all recipes (manifests)
├─ Version controlled
└─ Single source of truth

ArgoCD = Chef
├─ Reads recipe book
├─ Prepares dishes (deployments)
├─ Ensures dishes match recipe
└─ Continuously checks and adjusts

Kubernetes Cluster = Kitchen
├─ Where dishes are served (apps running)
├─ Has ingredients (containers)
└─ Customers use dishes (users access apps)

Sync Process = Cooking
├─ Chef reads recipe
├─ Prepares ingredients
├─ Cooks dish
├─ Serves to customers
└─ Checks quality

OutOfSync = Recipe Changed
├─ New version of recipe
├─ Chef needs to recook
└─ Click "Sync" = Start cooking!
```

---

## 9. Troubleshooting Guide

**Q: "Application stuck in Progressing state"**

**A:**
```bash
# Check pod status
kubectl get pods -n default

# Describe pod for events
kubectl describe pod <pod-name> -n default

# Common issues:
# - Image pull (check image name)
# - Resource limits (insufficient cluster resources)
# - Config errors (check logs)

# View ArgoCD application events
argocd app get nginx --refresh

# Check logs
kubectl logs -n default <pod-name>
```

**Q: "Sync operation failed"**

**A:**
```bash
# Get detailed sync result
argocd app get nginx

# Look at last sync result
# Shows which resources failed and why

# Common causes:
# - RBAC permissions (ArgoCD ServiceAccount)
# - Invalid YAML syntax
# - Resource conflicts

# View ArgoCD logs
kubectl logs -n argocd deployment/argocd-application-controller
```

**Q: "Can't access application after deployment"**

**A:**
```bash
# Verify pods are running
kubectl get pods -n default

# Check service exists
kubectl get svc nginx-service -n default

# Port-forward to test
kubectl port-forward svc/nginx-service -n default 8081:80

# Test access
curl http://localhost:8081

# For external access, change service type to NodePort or LoadBalancer
```

---

## 10. Key Takeaways

✅ **ArgoCD Applications connect Git to Kubernetes** via Application CR

✅ **Three creation methods**: UI (visual), CLI (automation), Declarative (GitOps)

✅ **Sync policies**: Manual (controlled) vs Automated (continuous)

✅ **Application has three core components**: Source, Destination, Sync Policy

✅ **Health and Sync status** provide deployment visibility

✅ **GitOps workflow**: Commit → ArgoCD detects → Sync → Deploy

✅ **Troubleshooting**: Check pods, events, and ArgoCD logs

✅ **Production best practice**: Use automated sync with prune and self-heal

---

## 11. Practice Exercises

### Exercise 1: Deploy Second Application

1. Deploy Apache application from `cli-approach/apache` path
2. Use CLI method this time
3. Enable automatic sync
4. Verify deployment
5. Access Apache via port-forward

### Exercise 2: Update Application

1. Fork the demo repository
2. Change nginx replicas from 3 to 5
3. Commit and push
4. Watch ArgoCD detect and sync
5. Verify 5 pods running

### Exercise 3: Declarative Application

Create YAML files for both nginx and apache applications
Apply them to ArgoCD
Manage applications via Git

---

## 12. Further Reading

**Next Chapter:** ArgoCD UI Deep Dive

**Useful Commands Reference:**
```bash
# Repository management
argocd repo add URL
argocd repo list

# Cluster management
argocd cluster add CONTEXT --name NAME
argocd cluster list

# Application creation
argocd app create APP_NAME --repo URL --path PATH --dest-server SERVER --dest-namespace NS

# Application management
argocd app list
argocd app get APP_NAME
argocd app sync APP_NAME
argocd app delete APP_NAME

# Auto-sync
argocd app set APP_NAME --sync-policy automated --auto-prune --self-heal

# Logs and troubleshooting
argocd app logs APP_NAME
argocd app manifests APP_NAME
argocd app diff APP_NAME
```

---

## Conclusion

**What You Accomplished:**

You now have:
- ✅ First application deployed via ArgoCD
- ✅ Understanding of Application CR components
- ✅ Experience with UI, CLI, and declarative methods
- ✅ Knowledge of sync policies and health status
- ✅ Ability to troubleshoot deployments
- ✅ Foundation for complex GitOps workflows

**Quick Deployment Summary:**
```bash
# Three steps to deploy:
1. argocd repo add <REPO_URL>
2. argocd cluster add <CONTEXT>
3. argocd app create APP --repo <URL> --path <PATH> --dest-server <SERVER> --dest-namespace <NS>
4. argocd app sync APP

# That's it! GitOps in action! 🚀
```

**You've experienced the ArgoCD magic!**

Your application deployed from Git, continuously monitored, and kept in sync automatically. This is GitOps, and this is just the beginning!

Next: Master the ArgoCD UI and explore advanced features! 🎯
