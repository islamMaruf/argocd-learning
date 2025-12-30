# Deploying Applications Using Declarative Approach: True GitOps

## Prerequisites

- ArgoCD installed and running on Kubernetes cluster
- kubectl CLI configured and authenticated
- ArgoCD CLI installed (optional for verification)
- Git repository with Kubernetes manifests
- Understanding of Kubernetes Custom Resources (CRDs)
- Completed UI and CLI deployment chapters (15, 16, 17)

## 1. Introduction

### Why This Topic Matters

You've learned two deployment methods: **UI** (visual but manual) and **CLI** (scriptable but imperative). Now it's time to master the **Declarative Approach**—the purest form of GitOps where even your ArgoCD Application definitions live in Git.

**The Holy Grail of GitOps**: Everything in Git, nothing outside Git.

**Instructor's Key Philosophy** (from the transcript):


> Translation: "Meaning I'll create such a file, such a YAML file in which ArgoCD's application—what should it be? What should its repository be? What should its cluster be?... All these things written in one manifest file. And this manifest file is kept in my Git. And this way I can do real GitOps where my ArgoCD setup is also in Git. My ArgoCD YAML is also in Git. My Kubernetes manifest file is also in Git. Everything is on Git. So Git becomes the single source of truth, making it pure GitOps."

### Real-World Scenario

**Traditional Approach (UI/CLI):**
- Developer creates application via UI/CLI
- No audit trail of who created what and when
- Configuration drift: production differs from what's documented
- Disaster recovery: "How was this configured again?"

**Declarative Approach:**
- Application definition committed to Git
- Full audit trail via Git history
- Infrastructure as Code: `git clone` → `kubectl apply` → deployed
- Disaster recovery: `kubectl apply -f applications/` restores everything

**After completing this chapter, you will:**
- Create Application YAML manifests from scratch
- Understand Application Custom Resource (CR) specification
- Deploy applications using `kubectl apply`
- Implement true GitOps: Git as single source of truth
- Experience self-healing and drift control firsthand
- Build foundation for App-of-Apps pattern (Chapter 21)

## 2. Concept Overview

### The Three Deployment Methods Compared

```
┌─────────────────────────────────────────────────────────────┐
│                    Deployment Methods                        │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  1. UI Approach (Imperative)                                │
│     Browser → Fill Form → Click Create                      │
│     ❌ Not in Git                                            │
│     ❌ No version control                                    │
│     ❌ Manual process                                        │
│                                                              │
│  2. CLI Approach (Imperative)                               │
│     Terminal → argocd app create --flags                    │
│     ❌ Not in Git (command might be in script)              │
│     ✅ Scriptable                                            │
│     ❌ Application state not version-controlled             │
│                                                              │
│  3. Declarative Approach (True GitOps)                      │
│     YAML file → Git commit → kubectl apply                  │
│     ✅ Everything in Git                                     │
│     ✅ Version controlled                                    │
│     ✅ Auditable                                             │
│     ✅ Reproducible                                          │
│     ✅ Self-documenting                                      │
│                                                              │
└─────────────────────────────────────────────────────────────┘
```

### Declarative Workflow Diagram

```
┌──────────────────────────────────────────────────────────────┐
│                   Declarative GitOps Flow                    │
├──────────────────────────────────────────────────────────────┤
│                                                              │
│  1. Developer creates YAML file                              │
│     ┌────────────────────────┐                              │
│     │ application.yaml       │                              │
│     │ ├─ apiVersion          │                              │
│     │ ├─ kind: Application   │                              │
│     │ ├─ metadata            │                              │
│     │ └─ spec                │                              │
│     └────────────────────────┘                              │
│              │                                               │
│              ▼                                               │
│  2. Commit to Git                                            │
│     git add application.yaml                                 │
│     git commit -m "Add online-shop app"                      │
│     git push                                                 │
│              │                                               │
│              ▼                                               │
│  3. Apply to Kubernetes                                      │
│     kubectl apply -f application.yaml                        │
│              │                                               │
│              ▼                                               │
│  4. Kubernetes creates Application CR                        │
│     ┌────────────────────────┐                              │
│     │ Custom Resource        │                              │
│     │ Kind: Application      │                              │
│     │ Namespace: argocd      │                              │
│     └────────────────────────┘                              │
│              │                                               │
│              ▼                                               │
│  5. ArgoCD Controller detects new Application                │
│     ┌────────────────────────┐                              │
│     │ Application Controller │                              │
│     │ Watches Application CRs│                              │
│     └────────────────────────┘                              │
│              │                                               │
│              ▼                                               │
│  6. Controller syncs resources from Git to cluster           │
│     Git Repo → Kubernetes Cluster                           │
│              │                                               │
│              ▼                                               │
│  7. Application running (pods, services, etc.)               │
│                                                              │
└──────────────────────────────────────────────────────────────┘
```

### Understanding Custom Resource Definitions (CRDs)

**From the transcript**, the instructor explains the foundation:


> Translation: "In Kubernetes In One Shot, I taught a concept called Custom Resource Definition (CRD)... So this YAML creates ArgoCD's Application CRD. This Application you're seeing, this one, a CRD for this thing is created."

**What is a CRD?**

Kubernetes comes with built-in resources: Pod, Service, Deployment, etc. But you can **extend** Kubernetes with your own custom resource types using CRDs.

ArgoCD installs an `Application` CRD that defines a new resource type: `kind: Application`

```yaml
# This is NOT a standard Kubernetes resource
# It's a custom resource created by ArgoCD
apiVersion: argoproj.io/v1alpha1
kind: Application  # ← Custom resource type
metadata:
  name: my-app
  namespace: argocd  # ← Must be in argocd namespace
spec:
  # ArgoCD-specific configuration
```

When you `kubectl apply` this YAML, Kubernetes stores it as a custom resource, and ArgoCD's controller watches for these resources and acts on them.

## 3. Core Theory

### Application Custom Resource Anatomy

```yaml
apiVersion: argoproj.io/v1alpha1  # ArgoCD API version
kind: Application                  # Resource type (CRD)
metadata:
  name: online-shop-app            # Application name (must be unique)
  namespace: argocd                # MUST be argocd namespace (where ArgoCD lives)
spec:
  project: default                 # ArgoCD project (RBAC grouping)
  
  source:                          # WHERE to get manifests (Git)
    repoURL: https://github.com/user/repo
    targetRevision: main           # Branch, tag, or commit SHA
    path: path/to/manifests        # Directory containing manifests
  
  destination:                     # WHERE to deploy (Kubernetes cluster)
    server: https://kubernetes.default.svc  # Cluster API URL
    namespace: default             # Target namespace
  
  syncPolicy:                      # HOW to sync (manual or automated)
    automated:                     # If present, enables auto-sync
      prune: true                  # Delete resources removed from Git
      selfHeal: true               # Revert manual changes
    syncOptions:
      - CreateNamespace=true       # Auto-create namespace if missing
```

### Why Namespace Must Be `argocd`

**From the transcript**, the instructor clarifies:


> Translation: "Namespace argocd why? Because you need to create this CRD, this custom resource, in ArgoCD's namespace within the Kubernetes cluster."

**Key Insight**: The Application CR is created in the `argocd` namespace (where ArgoCD components run), but the application itself deploys to `spec.destination.namespace` (which can be any namespace).

```
┌─────────────────────────────────────────────────────┐
│  Kubernetes Cluster                                 │
│                                                     │
│  ┌───────────────────────────────────────────────┐ │
│  │ argocd namespace                              │ │
│  │  ├─ argocd-server (pod)                       │ │
│  │  ├─ application-controller (pod)              │ │
│  │  └─ Application CR: online-shop-app ← HERE   │ │
│  └───────────────────────────────────────────────┘ │
│                                                     │
│  ┌───────────────────────────────────────────────┐ │
│  │ default namespace                             │ │
│  │  ├─ online-shop-deployment (from Git)         │ │
│  │  ├─ online-shop-service (from Git)            │ │
│  │  └─ online-shop-pods (3 replicas) ← DEPLOYED │ │
│  └───────────────────────────────────────────────┘ │
│                                                     │
└─────────────────────────────────────────────────────┘
```

### GitOps Single Source of Truth

**The Core Principle:**

```
Traditional Approach:
  Desired State = What someone remembers or what's documented
  Live State = What's actually running
  Problem: Drift, no enforcement

GitOps Approach:
  Desired State = Git repository (version-controlled, auditable)
  Live State = Kubernetes cluster (enforced by ArgoCD)
  Solution: Git is truth, cluster must match Git
```

**From the transcript**, the instructor demonstrates this powerfully:


> Translation: "That is known as single source of truth. So this way I can tell from Git what my truth is. How many replicas am I running? Five are running. Yes, five are running."

## 4. Step-by-Step Walkthrough

### Phase 1: Understand the Demo Repository Structure

**Repository**: `https://github.com/LondheShubham153/argocd-demos`

From the transcript:

> Translation: "In the declarative approach, I'm going to show you an example of an online shop."

**Repository Structure:**

```
argocd-demos/
├── ui-approach/
│   └── nginx/
│       ├── deployment.yaml
│       └── service.yaml
├── cli-approach/
│   └── apache/
│       ├── deployment.yaml
│       └── service.yaml
└── declarative/
    └── online-shop/
        ├── application.yaml        ← Application CR definition
        └── manifests/
            ├── deployment.yaml     ← Online shop deployment (3 replicas)
            └── service.yaml        ← Online shop service (port 3000)
```

**Key Files:**

1. **`application.yaml`**: The Application CR (what we'll `kubectl apply`)
2. **`manifests/`**: Kubernetes resources for the online shop app

### Phase 2: Examine the Application YAML

**From the instructor's repository** (shown in transcript):

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: online-shop-app
  namespace: argocd
spec:
  project: default
  
  source:
    repoURL: https://github.com/LondheShubham153/argocd-demos
    targetRevision: main
    path: declarative/online-shop/manifests
  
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

**Instructor's Explanation** (from transcript):


> Translation: "This YAML file is basically equivalent to what you write in these fields in the New App form, or the CLI command you ran like argocd app create. This is the equivalent YAML file."

**Breaking Down Each Field:**

```yaml
# 1. API Version - Where does this come from?
apiVersion: argoproj.io/v1alpha1
# Instructor's answer (from transcript):
# Translation: "Brother, where did you get this from? I'll tell you. So ArgoCD official YAML, when you write Application kind, you get the complete YAML there."
# Source: https://argo-cd.readthedocs.io/en/stable/operator-manual/application.yaml

# 2. Kind - The custom resource type
kind: Application
# This is the CRD that ArgoCD installed

# 3. Metadata - Identifying information
metadata:
  name: online-shop-app        # Application name (shows in ArgoCD UI)
  namespace: argocd            # MUST be argocd namespace

# 4. Spec - The application specification
spec:
  project: default             # ArgoCD project (default or custom)
  
  # Source: WHERE to get Kubernetes manifests
  source:
    repoURL: https://github.com/LondheShubham153/argocd-demos
    targetRevision: main       # Git branch (or tag, or commit SHA)
    path: declarative/online-shop/manifests  # Path in repo
  
  # Destination: WHERE to deploy
  destination:
    server: https://kubernetes.default.svc  # Cluster API URL
    namespace: default         # Namespace to deploy into
  
  # Sync Policy: HOW to sync
  syncPolicy:
    automated:                 # Auto-sync enabled
      prune: true              # Delete orphaned resources
      selfHeal: true           # Revert manual changes
    syncOptions:
      - CreateNamespace=true   # Auto-create namespace
```

### Phase 3: Clone the Repository (Optional)

**From the transcript:**

> Translation: "Or I can clone argocd-demos on my server."

```bash
# Clone the demo repository
git clone https://github.com/LondheShubham153/argocd-demos.git

# Navigate to declarative approach
cd argocd-demos/declarative/online-shop

# List files
ls -la
```

**Expected Output:**
```
application.yaml
manifests/
  ├── deployment.yaml
  └── service.yaml
```

**Inspect the Application YAML:**

```bash
cat application.yaml
```

**Inspect the Manifests:**

```bash
# Online shop deployment (Node.js application)
cat manifests/deployment.yaml
```

**Example Deployment:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: online-shop
spec:
  replicas: 3                    # 3 pods initially
  selector:
    matchLabels:
      app: online-shop
  template:
    metadata:
      labels:
        app: online-shop
    spec:
      containers:
      - name: online-shop
        image: amitabhsoni/online-shop:latest  # Contributor's image
        ports:
        - containerPort: 3000    # Node.js app on port 3000
```

**From the transcript**, the instructor credits the contributor:

> Translation: "I'm going to use this image... this image comes from there, which our brother Amitabh made."

### Phase 4: Customize the Application YAML (If Needed)

**From the transcript**, the instructor shows editing the file:


> Translation: "I've edited this according to my needs... What will be the server URL?... What will I put here? I'll put what I got from cluster list here."

**Steps to Customize:**

1. **Get your cluster server URL:**

```bash
# List clusters known to ArgoCD
argocd cluster list
```

**Expected Output:**
```
SERVER                          NAME              VERSION
https://kubernetes.default.svc  in-cluster        
https://172.18.0.2:6443         argocd-cluster    
```

2. **Update the Application YAML:**

```bash
# Edit the file
vim application.yaml

# Or use sed to replace
sed -i 's|https://kubernetes.default.svc|https://172.18.0.2:6443|g' application.yaml
```

**Updated YAML:**
```yaml
destination:
  server: https://172.18.0.2:6443  # Your cluster URL
  namespace: default
```

3. **Commit changes to Git (if you forked the repo):**

```bash
git add application.yaml
git commit -m "Update cluster URL for my environment"
git push
```

### Phase 5: Apply the Application to Kubernetes

**This is the magic moment—deploying via declarative approach!**

From the transcript:


> Translation: "Now what will I do with this? I'll apply it to my cluster. So kubectl apply -f which one? online-shop-app.yaml"

**Command:**

```bash
kubectl apply -f application.yaml
```

**Expected Output:**

```
application.argoproj.io/online-shop-app created
```

**What Just Happened?**

1. ✅ `kubectl` sent the YAML to Kubernetes API server
2. ✅ Kubernetes recognized `kind: Application` (because ArgoCD installed the CRD)
3. ✅ Application CR created in `argocd` namespace
4. ✅ ArgoCD Application Controller detected the new Application CR
5. ✅ Controller started sync process (because `syncPolicy.automated` is enabled)
6. ✅ Controller reads manifests from Git (`declarative/online-shop/manifests`)
7. ✅ Controller applies manifests to target cluster and namespace

**From the transcript**, the instructor's reaction:


> Translation: "Application argoproj online-shop-app created. Meaning if I look here... then the online shop application has been created. What a thing!"

### Phase 6: Verify in ArgoCD UI

**Open ArgoCD UI** and you'll see:

```
┌────────────────────────────────────────────────────┐
│  Applications Dashboard                            │
├────────────────────────────────────────────────────┤
│  ┌──────────────────┐  ┌──────────────────┐       │
│  │  nginx           │  │  apache-app      │       │
│  │  ● Healthy       │  │  ● Healthy       │       │
│  │  ⚡ Synced       │  │  ⚡ Synced       │       │
│  └──────────────────┘  └──────────────────┘       │
│                                                    │
│  ┌──────────────────┐        ← NEW!               │
│  │  online-shop-app │                             │
│  │  ● Healthy       │                             │
│  │  ⚡ Synced       │                             │
│  │  default project │                             │
│  └──────────────────┘                             │
└────────────────────────────────────────────────────┘
```

**From the transcript:**


> Translation: "So I showed you the UI method. I showed you CLI and I also showed you declarative. Declarative meaning by creating a YAML file."

### Phase 7: Verify in Kubernetes

**Check Pods:**

From the transcript:


> Translation: "How will we do it? kubectl get pods... OK, online shop's three things are running"

```bash
kubectl get pods -n default
```

**Expected Output:**
```
NAME                           READY   STATUS    RESTARTS   AGE
nginx-deployment-xxx           3/3     Running   0          30m
apache-deployment-xxx          4/4     Running   0          20m
online-shop-yyy-1              1/1     Running   0          2m
online-shop-yyy-2              1/1     Running   0          2m
online-shop-yyy-3              1/1     Running   0          2m
```

**Check Service:**

```bash
kubectl get svc -n default
```

**Expected Output:**
```
NAME              TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE
nginx-service     ClusterIP   10.96.1.10      <none>        80/TCP     30m
apache-service    ClusterIP   10.96.1.20      <none>        80/TCP     20m
online-shop-svc   ClusterIP   10.96.1.30      <none>        3000/TCP   2m
```

From the transcript:

> Translation: "Online shop service is running on port number 3000"

### Phase 8: Access the Online Shop Application

**Port-Forward the Service:**

From the transcript:


> Translation: "When I do port forward, instead of apache service, online shop's service will come. Its internal cluster port is 3000 and what I want to keep outside is 8083"

```bash
kubectl port-forward svc/online-shop-svc -n default 8083:3000 --address 0.0.0.0
```

**Expected Output:**
```
Forwarding from 0.0.0.0:8083 -> 3000
Forwarding from [::]:8083 -> 3000
```

**Configure Security Group (if using AWS EC2):**

```bash
# AWS Console → EC2 → Security Groups → Edit Inbound Rules
# Add Rule:
#   - Type: Custom TCP
#   - Port: 8083
#   - Source: My IP
#   - Description: Online shop access
# Save Rules
```

**Access in Browser:**

```
http://<PUBLIC_IP>:8083
```

**From the transcript:**

> Translation: "Online app is deployed. Your e-commerce application has also been deployed, friends."

## 5. Practical Examples

### Example 1: The Self-Healing Demonstration

**This is the most powerful demonstration of GitOps!**

From the transcript, the instructor performs an unforgettable demo:

**Step 1: Delete a Pod Manually**


> Translation: "This pod, I'll delete it. See, kubectl delete pod... deleted"

```bash
# Get pods
kubectl get pods -n default

# Delete one pod manually
kubectl delete pod online-shop-yyy-1 -n default
```

**Expected:** Pod deleted

**Step 2: Watch ArgoCD Self-Heal**


> Translation: "So it should also be deleted from here if I refresh... If I refresh here, what is Git saying? Git, which is the source of truth, says three. So here three are running."

```bash
# Check pods again after a few seconds
kubectl get pods -n default
```

**Expected Output:**
```
NAME                           READY   STATUS    RESTARTS   AGE
online-shop-yyy-1              1/1     Running   0          24s  ← NEW POD!
online-shop-yyy-2              1/1     Running   0          5m
online-shop-yyy-3              1/1     Running   0          5m
```

**From the transcript:**


> Translation: "The one I deleted was recreated within 24 seconds. How wonderful. So whatever is kept in Git becomes the source of truth."

### Example 2: Git-Driven Scale Change

**Step 1: Update Replicas in Git**

From the transcript:


> Translation: "Now what will I do? My online shop deployment has three replicas. I'll increase it to five replicas... Commit changes, committed"

```bash
# Clone or navigate to your repo
cd argocd-demos/declarative/online-shop/manifests

# Edit deployment
vim deployment.yaml

# Change replicas from 3 to 5
spec:
  replicas: 5  # Changed from 3

# Commit and push
git add deployment.yaml
git commit -m "Scale online-shop to 5 replicas"
git push
```

**Step 2: Sync in ArgoCD (Manual Trigger if Auto-Sync Not Working)**

From the transcript, the instructor notes:


> Translation: "This auto-sync is having some issue, I don't know why, but no problem... If you just click sync and click synchronize, what will happen?"

```bash
# Trigger sync via CLI (or click Sync in UI)
argocd app sync online-shop-app
```

**Step 3: Verify Scale Change**


> Translation: "It will pick up your latest commit... and add five pods. See, some pods show 'a few seconds ago'."

```bash
kubectl get pods -n default
```

**Expected Output:**
```
NAME                           READY   STATUS    RESTARTS   AGE
online-shop-yyy-1              1/1     Running   0          5m
online-shop-yyy-2              1/1     Running   0          5m
online-shop-yyy-3              1/1     Running   0          5m
online-shop-yyy-4              1/1     Running   0          10s  ← NEW
online-shop-yyy-5              1/1     Running   0          10s  ← NEW
```

**Key Insight**: Git changed → ArgoCD synced → Kubernetes updated. **Git drives the cluster.**

### Example 3: Drift Control (Fighting Manual Changes)

**The instructor demonstrates ArgoCD's enforcement of Git as truth:**

**Step 1: Manually Scale Down (Simulating Drift)**


> Translation: "Now what will I do?... kubectl scale deployment online-shop --replicas=10... Scaled."

```bash
# Manually scale to 10 (even though Git says 5)
kubectl scale deployment online-shop --replicas=10 -n default

# Check pods
kubectl get pods -n default
```

**Expected Output (Temporarily):**
```
NAME                           READY   STATUS    RESTARTS   AGE
online-shop-yyy-1 through 10   1/1     Running   0          Various
```

**Step 2: ArgoCD Self-Heals (Reverts to Git State)**


> Translation: "If you count running pods. One two three four five... What this means is even if I enter the cluster locally by breaching security and try to scale there... I still can't scale it. What's written in my Git. If Git says five, then only five will run."

```bash
# Wait 30-60 seconds, then check again
kubectl get pods -n default | grep online-shop
```

**Expected Output (After Self-Heal):**
```
NAME                           READY   STATUS        RESTARTS   AGE
online-shop-yyy-1              1/1     Running       0          10m
online-shop-yyy-2              1/1     Running       0          10m
online-shop-yyy-3              1/1     Running       0          10m
online-shop-yyy-4              1/1     Running       0          10m
online-shop-yyy-5              1/1     Running       0          10m
online-shop-yyy-6              1/1     Terminating   0          1m  ← Being removed
online-shop-yyy-7              1/1     Terminating   0          1m  ← Being removed
...
```

**Only 5 pods remain!** ArgoCD detected drift and corrected it.

**From the transcript:**


> Translation: "This is known as drift control. Tomorrow if someone mistakenly kills or messes up your pods. This becomes a single source of truth."

## 6. Deep Dive

### Complete Application CR Specification

**Full YAML with all options (not all required):**

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: my-app
  namespace: argocd
  # Optional: Labels for organization
  labels:
    environment: production
    team: platform
  # Optional: Annotations for metadata
  annotations:
    notifications.argoproj.io/subscribe.on-deployed.slack: my-channel

spec:
  # Project: RBAC grouping
  project: default

  # Source: Git repository configuration
  source:
    repoURL: https://github.com/myorg/myrepo
    targetRevision: main  # Branch, tag, or commit SHA
    path: path/to/manifests

    # For Helm charts
    helm:
      valueFiles:
        - values-prod.yaml
      parameters:
        - name: replicaCount
          value: "5"

    # For Kustomize
    kustomize:
      namePrefix: prod-
      commonLabels:
        env: production

    # For plain manifests with directory recursion
    directory:
      recurse: true
      jsonnet: {}

  # Destination: Target Kubernetes cluster
  destination:
    server: https://kubernetes.default.svc
    namespace: production

    # Alternative: use cluster name
    # name: prod-cluster

  # Sync Policy: How and when to sync
  syncPolicy:
    # Automated sync
    automated:
      prune: true       # Delete resources not in Git
      selfHeal: true    # Revert manual changes
      allowEmpty: false # Don't sync if source is empty

    # Sync options
    syncOptions:
      - CreateNamespace=true      # Auto-create namespace
      - PrunePropagationPolicy=foreground
      - PruneLast=true            # Prune resources last
      - RespectIgnoreDifferences=true

    # Retry configuration
    retry:
      limit: 5
      backoff:
        duration: 5s
        factor: 2
        maxDuration: 3m

  # Ignore differences (prevent OutOfSync for expected changes)
  ignoreDifferences:
    - group: apps
      kind: Deployment
      jsonPointers:
        - /spec/replicas  # Ignore HPA-controlled replicas

  # Health assessment info
  info:
    - name: url
      value: https://myapp.example.com
```

### Understanding syncPolicy Options

| Option | Purpose | Example Use Case |
|--------|---------|------------------|
| `automated.prune` | Delete resources removed from Git | Resource cleanup, no orphans |
| `automated.selfHeal` | Revert manual kubectl changes | Enforce GitOps, prevent drift |
| `automated.allowEmpty` | Sync even if Git path is empty | Useful for temp branches |
| `syncOptions.CreateNamespace` | Auto-create target namespace | Don't manually create namespaces |
| `syncOptions.PruneLast` | Delete resources after creating new ones | Zero-downtime deployments |
| `syncOptions.RespectIgnoreDifferences` | Honor ignoreDifferences during sync | Don't revert HPA changes |

### Where to Get the Official YAML Reference

**From the transcript**, the instructor shares his learning source:


> Translation: "Brother, where did you get this from? I'll tell you. So ArgoCD official YAML, Application kind, when you write all this, you get the complete... complete YAML there. How to do it? I learned all this from there. I learned everything from here."

**Official Documentation:**
- [Application YAML Specification](https://argo-cd.readthedocs.io/en/stable/operator-manual/application.yaml)
- [Application CRD Reference](https://argo-cd.readthedocs.io/en/stable/operator-manual/declarative-setup/)

## 7. Trade-offs & Pitfalls

### Pitfall 1: Wrong Namespace for Application CR

**Problem**: Creating Application CR in wrong namespace.

**Wrong:**
```yaml
metadata:
  name: my-app
  namespace: default  # ❌ Wrong!
```

**Error:**
```
The Application CR must be created in the 'argocd' namespace
```

**Correct:**
```yaml
metadata:
  name: my-app
  namespace: argocd  # ✅ Correct
spec:
  destination:
    namespace: default  # ← This is where app deploys
```

### Pitfall 2: Auto-Sync Not Working (HTTPS Issues)

**From the transcript**, the instructor encountered this:


> Translation: "This didn't auto-sync, yes this issue comes with auto-sync, yes this issue comes because your HTTPS is insecure, that's why sync [has issues]"

**Workaround:**
```bash
# Manually trigger sync
argocd app sync online-shop-app

# Or click Sync in UI
```

**Production Solution**: Use proper HTTPS with valid certificates (Chapter 29: SSO with Dex).

### Pitfall 3: Forgetting to Commit Changes to Git

**Problem**: Editing Application YAML locally but not pushing to Git.

**Workflow:**
```bash
# ❌ Wrong workflow
vim application.yaml
kubectl apply -f application.yaml  # Works locally only

# ✅ Correct workflow
vim application.yaml
git add application.yaml
git commit -m "Update application config"
git push
kubectl apply -f application.yaml  # Now it's in Git history
```

### Pitfall 4: Circular Dependency (Application Managing Itself)

**Problem**: Application CR stored in the same Git path it manages.

**Dangerous:**
```yaml
spec:
  source:
    path: applications/  # ← Contains this application.yaml file
  destination:
    namespace: argocd
```

**Why it's dangerous**: Deleting the application from Git would prevent ArgoCD from re-creating it.

**Better Approach**: Use App-of-Apps pattern (Chapter 21).

## 8. Mental Models & Analogies

### The Constitution Analogy

Think of Git as the **Constitution** of your infrastructure:

```
Git Repository = Constitution
├─ Defines the law (desired state)
├─ Written, ratified, version-controlled
├─ Changes require amendments (git commits)
└─ Supreme authority

ArgoCD = Judicial Branch
├─ Enforces the law
├─ Detects violations (drift)
├─ Restores compliance (self-heal)
└─ Cannot change the law, only enforce it

Kubernetes Cluster = Society
├─ Must comply with the law
├─ Citizens (pods) follow rules
├─ Violations corrected by judicial branch
└─ Real-world implementation
```

When someone does `kubectl scale` manually, it's like a **constitutional violation**—ArgoCD (the enforcer) restores the Git state (the law).

### The GPS Navigation Model

```
Git Repository = Destination you programmed into GPS
ArgoCD = GPS system
Kubernetes Cluster = Your car

Scenario 1: You follow GPS (automated sync)
  GPS: "Turn left"
  You: *Turn left*
  Result: You reach destination

Scenario 2: You ignore GPS (manual kubectl changes)
  GPS: "Turn left"
  You: "I know better" *Turn right*
  GPS: "Recalculating route" (self-heal activated)
  GPS: Forces you back on route
  Result: You still reach Git's destination

Scenario 3: Change destination (update Git)
  You: Change GPS destination (git commit)
  GPS: "New route calculated"
  You: Follow new route
  Result: Car (cluster) follows new Git state
```

**Key Insight**: Git is always the destination. You can't override it permanently.

## 9. Troubleshooting Guide

### Issue 1: "Application Created But No Resources Deployed"

**Symptoms**: Application shows up in ArgoCD but no pods/services created.

**Diagnosis**:

```bash
# Check application status
argocd app get online-shop-app

# Look for sync status
```

**Common Causes**:
- Manual sync policy (requires explicit sync)
- Invalid Git path (manifests not found)
- YAML syntax errors in manifests

**Solution**:

```bash
# Trigger manual sync
argocd app sync online-shop-app

# Check for errors
argocd app get online-shop-app --show-operation
```

### Issue 2: "Application Stuck in OutOfSync"

**Symptoms**: Application always shows OutOfSync even after sync.

**Diagnosis**:

```bash
# Check diff
argocd app diff online-shop-app
```

**Common Causes**:
- HPA (Horizontal Pod Autoscaler) changing replicas
- Cluster-assigned fields (e.g., node names, IPs)
- Mutating webhooks modifying resources

**Solution**: Use `ignoreDifferences`:

```yaml
spec:
  ignoreDifferences:
    - group: apps
      kind: Deployment
      jsonPointers:
        - /spec/replicas  # Ignore HPA-controlled field
```

### Issue 3: "Self-Heal Not Working"

**Symptoms**: Manual kubectl changes persist, not reverted.

**Diagnosis**:

```bash
# Check sync policy
kubectl get application online-shop-app -n argocd -o yaml | grep -A 5 syncPolicy
```

**Common Causes**:
- `selfHeal: false` or missing
- Application controller not running

**Solution**:

```bash
# Enable self-heal
argocd app set online-shop-app --self-heal

# Or edit YAML
kubectl edit application online-shop-app -n argocd

# Check controller is running
kubectl get pods -n argocd | grep application-controller
```

### Issue 4: "kubectl apply Says 'No Matches for Kind Application'"

**Symptoms**:
```
error: unable to recognize "application.yaml": no matches for kind "Application" in version "argoproj.io/v1alpha1"
```

**Diagnosis**: Application CRD not installed (ArgoCD not fully installed).

**Solution**:

```bash
# Check if ArgoCD CRDs are installed
kubectl get crd | grep argoproj

# If missing, reinstall ArgoCD
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

## 10. Key Takeaways

✅ **Declarative approach is true GitOps**: Application definitions live in Git

✅ **Application is a Custom Resource**: Enabled by ArgoCD's CRD installation

✅ **Two-level YAML structure**:
   1. Application CR (how to deploy)
   2. Kubernetes manifests (what to deploy)

✅ **Namespace matters**: Application CR goes in `argocd` namespace, app deploys to `destination.namespace`

✅ **Self-healing is powerful**: Git state always wins over manual changes

✅ **Drift control prevents chaos**: Manual kubectl changes are automatically reverted

✅ **Everything version-controlled**: Git history = infrastructure audit trail

✅ **Foundation for advanced patterns**: App-of-Apps, ApplicationSets built on this

## 11. Practice Exercises

### Exercise 1: Create Your Own Declarative Application

**Task**: Deploy a custom application using declarative approach.

```yaml
# Your task: Create application.yaml for:
# - Name: my-custom-app
# - Source: Your own Git repo (or fork argocd-demos)
# - Path: (choose any manifest directory)
# - Destination: default namespace
# - Sync: Automated with self-heal and prune

# Write the YAML here, then:
kubectl apply -f application.yaml
```

**Verification**:
```bash
argocd app list
kubectl get pods -n default
```

### Exercise 2: Test Self-Healing

**Setup**: Deploy an application with 3 replicas.

**Task**:
1. Manually scale to 10 replicas using kubectl
2. Wait and observe self-healing
3. Document time taken to self-heal
4. Explain what happened

**Commands**:
```bash
kubectl scale deployment <name> --replicas=10 -n default
# Wait...
kubectl get pods -n default --watch
```

### Exercise 3: Git-Driven Update

**Task**: Change application configuration via Git only (no kubectl except verify).

**Steps**:
1. Fork the argocd-demos repository
2. Modify replicas in deployment.yaml (change 3 → 7)
3. Commit and push to Git
4. Trigger sync (or wait for auto-sync)
5. Verify 7 pods are running

**Success Criteria**: Application updated without touching kubectl apply.

## 12. Further Reading

### Next Chapter
**Chapter 20: Projects in ArgoCD** – Learn how to organize applications into projects for RBAC, multi-tenancy, and team isolation.

### Key Commands Reference

```bash
# Application Management (Declarative)
kubectl apply -f application.yaml            # Create application
kubectl get application -n argocd            # List applications
kubectl get application <name> -n argocd -o yaml  # Get application YAML
kubectl edit application <name> -n argocd    # Edit application
kubectl delete application <name> -n argocd  # Delete application

# ArgoCD CLI (for verification)
argocd app list                              # List applications
argocd app get <name>                        # Get application details
argocd app sync <name>                       # Manually trigger sync
argocd app diff <name>                       # Show Git vs cluster diff

# Debugging
kubectl describe application <name> -n argocd  # Check application status
kubectl logs -n argocd deployment/argocd-application-controller  # Controller logs
```

### Official Documentation

- [Declarative Setup](https://argo-cd.readthedocs.io/en/stable/operator-manual/declarative-setup/)
- [Application Specification](https://argo-cd.readthedocs.io/en/stable/operator-manual/application.yaml)
- [Sync Strategies](https://argo-cd.readthedocs.io/en/stable/user-guide/sync-options/)

---

**Instructor's Final Message** (from the transcript):


> Translation: "Fun, wasn't it? And this way you can apply your manifests and create excellent applications."

**You've now mastered all three deployment approaches!** UI for learning, CLI for automation, and Declarative for true GitOps. You're ready for advanced ArgoCD features!
