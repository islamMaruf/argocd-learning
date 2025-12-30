# Chapter 30: Application Deployment and GitOps Workflows

## Prerequisites

Before diving into ArgoCD application management and GitOps workflows, ensure you have:
- **Completed Chapter 29** (Production deployment with Terraform and EKS Auto Mode)
- **Running EKS cluster** with ArgoCD installed
- **Understanding of Docker** (containerization basics)
- **Familiarity with Helm** (charts, templates, values)
- **Git knowledge** (commits, branches, pull/push)
- **AWS CLI configured** with ECR access
- **kubectl access** to your EKS cluster
- **Basic microservices** understanding

## Introduction

You've successfully deployed infrastructure and ArgoCD in Chapter 29. Now comes the critical phase: understanding **what's actually running**, how microservices communicate, and mastering GitOps workflows for continuous deployment.


**Why This Deep Dive Matters:**


1. **Business Purpose**: What does each microservice do?
2. **Technology Stack**: Which language, database, caching?
3. **Communication Patterns**: How do services talk to each other?
4. **Configuration Management**: How are values injected?
5. **CI/CD Workflows**: How do code changes reach production?


## Concept Overview

### The Deployed Application Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                  Internet Traffic                               │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                           ↓
┌─────────────────────────────────────────────────────────────────┐
│               AWS Load Balancer                                 │
│           (Created by Ingress Controller)                       │
└──────────────────────────┬──────────────────────────────────────┘
                           │
                           ↓
┌─────────────────────────────────────────────────────────────────┐
│            Nginx Ingress Controller                             │
│         (Routes traffic to services on port 80)                 │
└───┬────────┬─────────┬─────────┬──────────┬─────────────────────┘
    │        │         │         │          │
    ↓        ↓         ↓         ↓          ↓
┌────────┐ ┌──────┐ ┌────────┐ ┌────────┐ ┌────────┐
│   UI   │ │Orders│ │  Cart  │ │Catalog │ │Checkout│
│ Service│ │Service│ │Service │ │Service │ │Service │
│(Java)  │ │(Java)│ │(Java)  │ │  (Go)  │ │(Node.js)
└────┬───┘ └───┬──┘ └────┬───┘ └───┬────┘ └────┬───┘
     │         │         │         │          │
     │         ↓         ↓         ↓          ↓
     │    ┌─────────┐ ┌──────┐ ┌──────┐ ┌─────────┐
     │    │Postgres │ │Dynamo│ │ MySQL│ │  Redis  │
     │    │   DB    │ │  DB  │ │  DB  │ │ Cache   │
     │    └─────────┘ └──────┘ └──────┘ └─────────┘
     │
     └─────► Makes API calls to all backend services
```

**Key Components:**

1. **UI Service**: Frontend (Java Spring Boot + HTML/CSS)
   - Entry point for users
   - Makes API calls to backend microservices
   - Exposed via Ingress

2. **Orders Service**: Order management (Java + PostgreSQL)
   - Handles order creation and tracking
   - Persists order data in PostgreSQL

3. **Cart Service**: Shopping cart (Java + DynamoDB)
   - Manages user cart items
   - Uses DynamoDB for scalable storage

4. **Catalog Service**: Product catalog (Go + MySQL)
   - Provides product information
   - Stores catalog data in MySQL

5. **Checkout Service**: Payment processing (Node.js + Redis)
   - Manages checkout workflow
   - Uses Redis for temporary session data

### GitOps Workflow

```
┌──────────────────────────────────────────────────────────────┐
│                    DEVELOPER WORKFLOW                         │
└──────────────────────────────────────────────────────────────┘

1. Developer pushes code to GitHub (main branch)
                     │
                     ↓
2. CI Pipeline (Manual or GitHub Actions)
   ├─ Detect changes in source code
   ├─ Build Docker image (docker build)
   ├─ Tag image with version (docker tag)
   ├─ Push to ECR (docker push)
   └─ Update Helm chart values.yaml with new image tag
                     │
                     ↓
3. Git commit triggers ArgoCD sync
                     │
                     ↓
4. ArgoCD detects change in Helm values
                     │
                     ↓
5. ArgoCD pulls new image from ECR
                     │
                     ↓
6. ArgoCD applies Helm chart to EKS cluster
                     │
                     ↓
7. Kubernetes performs rolling update
                     │
                     ↓
8. New pods running with updated code
                     │
                     ↓
9. ArgoCD reports "Synced" and "Healthy"
```

**GitOps Principles Applied:**

- **Git as Single Source of Truth**: All configuration in Git repository
- **Declarative Configuration**: Desired state defined in YAML
- **Automated Sync**: ArgoCD continuously reconciles cluster state with Git
- **Auditability**: Every change tracked via Git commits
- **Rollback Capability**: Revert Git commit = revert deployment

### Continuous Integration (CI) vs Continuous Deployment (CD)

**Continuous Deployment (CD)** - Already implemented via ArgoCD:
- Detects changes in Git repository
- Applies changes to Kubernetes cluster
- Ensures cluster matches Git state

**Continuous Integration (CI)** - The missing piece:
- Detects code changes in source repository
- Builds Docker image
- Pushes to container registry (ECR)
- Updates Helm values with new image tag

**Together they form CI/CD:**

```
Code → Build → Test → Push → Update Config → Deploy → Monitor
 └──────────── CI ────────────┘ └────────── CD ──────────┘
```

## Core Theory

### Microservices Deep Dive

#### 1. Cart Service (Java + DynamoDB)

**Dockerfile Analysis** (`src/cart/Dockerfile`):

```dockerfile
# Stage 1: Build
FROM amazonlinux:2023 AS builder

# Install Java 21 and Maven
RUN yum install -y maven java-21-amazon-corretto-devel

WORKDIR /app
COPY pom.xml .
COPY src ./src

# Build JAR file
RUN mvn clean install -DskipTests

# Stage 2: Runtime
FROM amazonlinux:2023

RUN yum install -y java-21-amazon-corretto-headless

# Create non-root user for security
RUN useradd -u 1000 appuser

WORKDIR /app
COPY --from=builder /app/target/*.jar app.jar

USER appuser
EXPOSE 8080

CMD ["java", "-jar", "app.jar"]
```

**Key Observations:**
- **Multi-stage build**: Reduces final image size
- **Amazon Linux 2023**: Base operating system
- **Java 21**: Modern JDK version
- **Maven build**: `mvn clean install` compiles code and packages JAR
- **Security**: Non-root user (appuser) for running application
- **Port 8080**: Standard Java application port

**Helm Values** (`src/cart/charts/values.yaml`):

```yaml
image:
  repository: public.ecr.aws/aws-containers/retail-store-sample-cart
  tag: 0.4.0

replicaCount: 1

resources:
  requests:
    memory: "256Mi"
    cpu: "250m"
  limits:
    memory: "512Mi"
    cpu: "500m"

service:
  type: ClusterIP
  port: 80
  targetPort: 8080

# DynamoDB configuration
dynamodb:
  enabled: true
  image:
    repository: amazon/dynamodb-local
    tag: latest
  port: 8000
  storage: 1Gi
```

**Understanding the Configuration:**
- **Image**: Public image from AWS ECR (we'll replace with private later)
- **Resources**: Memory and CPU requests/limits for scheduling
- **Service**: ClusterIP (internal only), exposed on port 80
- **DynamoDB**: Local DynamoDB instance for development/testing

#### 2. Catalog Service (Go + MySQL)

**Dockerfile Analysis** (`src/catalog/Dockerfile`):

```dockerfile
FROM amazonlinux:2023 AS builder

# Install Go
RUN yum install -y golang

WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download

COPY . .
RUN go build -o catalog-service main.go

# Runtime
FROM amazonlinux:2023

WORKDIR /app
COPY --from=builder /app/catalog-service .

EXPOSE 8080
CMD ["./catalog-service"]
```

**Key Observations:**
- **Go compilation**: Produces single binary (`catalog-service`)
- **No dependencies in runtime**: Go binaries are self-contained
- **Fast startup**: Go applications start instantly
- **Small image size**: Compiled binary is compact

**Technology Detection:**

When you see `main.go`, `go.mod`, `go.sum` files, you know:
- Language: **Go (Golang)**
- Build tool: **go build**
- Package manager: **go mod**

**Helm Values** (`src/catalog/charts/values.yaml`):

```yaml
image:
  repository: public.ecr.aws/aws-containers/retail-store-sample-catalog
  tag: 0.4.0

mysql:
  enabled: true
  image:
    repository: mysql
    tag: 8.0
  port: 3306
  database: catalog
  user: catalog_user
  password: "default_password"  # Change in production!
  storage: 5Gi
  resources:
    requests:
      memory: "256Mi"
      cpu: "250m"
```

**Understanding Database Configuration:**
- **MySQL 8.0**: Relational database for product catalog
- **Persistent storage**: 5Gi volume for data persistence
- **Credentials**: Username and password (should use Secrets in production)
- **Dedicated resources**: Memory and CPU for database container

#### 3. Orders Service (Java + PostgreSQL)

**Similar to Cart service:**
- Built with Maven
- Uses Spring Boot
- Connects to PostgreSQL database
- Exposes REST APIs

#### 4. Checkout Service (Node.js + Redis)

**Dockerfile hints:**
```dockerfile
FROM amazonlinux:2023
RUN yum install -y nodejs npm
COPY package.json package-lock.json ./
RUN npm install
```

**Technology Stack:**
- **Node.js**: JavaScript runtime for backend
- **npm**: Package manager
- **Redis**: In-memory cache for fast session data

#### 5. UI Service (Java Spring Boot)

**Entry point for all user interactions:**
- Serves HTML/CSS/JavaScript frontend
- Makes API calls to backend microservices
- Orchestrates user workflows

### Service-to-Service Communication

**How Services Discover Each Other:**

Kubernetes DNS resolution enables service discovery:

```yaml
# In UI service configuration
env:
  - name: CATALOG_SERVICE_URL
    value: "http://catalog:80"
  - name: CART_SERVICE_URL
    value: "http://cart:80"
  - name: CHECKOUT_SERVICE_URL
    value: "http://checkout:80"
  - name: ORDERS_SERVICE_URL
    value: "http://orders:80"
```

**Communication Flow Example:**

1. User clicks "Add to Cart" on UI
2. UI service makes HTTP POST: `http://cart:80/api/cart/items`
3. Kubernetes DNS resolves `cart` to Cart service ClusterIP
4. Cart service receives request, processes, stores in DynamoDB
5. Cart service returns response to UI
6. UI displays updated cart count

**Why Port 80?**

All microservices expose on **port 80** for simplicity:

```yaml
# Service configuration (same for all)
service:
  type: ClusterIP
  port: 80        # External port (what other services call)
  targetPort: 8080 # Internal port (what app listens on)
```

**Ingress routing** (`src/ui/charts/templates/ingress.yaml`):

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: retail-store-ingress
  annotations:
    nginx.ingress.kubernetes.io/rewrite-target: /
spec:
  ingressClassName: nginx
  rules:
  - http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: ui
            port:
              number: 80
      - path: /api/cart
        pathType: Prefix
        backend:
          service:
            name: cart
            port:
              number: 80
      - path: /api/catalog
        pathType: Prefix
        backend:
          service:
            name: catalog
            port:
              number: 80
```

**Traffic flow:**
- `http://loadbalancer.com/` → UI service
- `http://loadbalancer.com/api/cart` → Cart service
- `http://loadbalancer.com/api/catalog` → Catalog service

### ArgoCD Application Definitions

**Project Definition** (`argocd/projects/retail-store-project.yaml`):

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: retail-store
  namespace: argocd
spec:
  description: Retail Store Sample Application
  
  sourceRepos:
    - 'https://github.com/yourusername/retail-store-sample-app'
  
  destinations:
    - namespace: '*'
      server: 'https://kubernetes.default.svc'
  
  clusterResourceWhitelist:
    - group: '*'
      kind: '*'
```

**Application Definition** (`argocd/applications/cart-application.yaml`):

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: cart
  namespace: argocd
spec:
  project: retail-store
  
  source:
    repoURL: https://github.com/yourusername/retail-store-sample-app
    targetRevision: main
    path: src/cart/charts
    helm:
      valueFiles:
        - values.yaml
  
  destination:
    server: https://kubernetes.default.svc
    namespace: default
  
  syncPolicy:
    automated:
      prune: true      # Delete resources not in Git
      selfHeal: true   # Auto-correct manual changes
    syncOptions:
      - CreateNamespace=true
```

**Key Configuration:**
- **project**: Links to retail-store project
- **source.path**: Points to Helm chart location
- **automated sync**: ArgoCD applies changes automatically
- **prune**: Removes resources deleted from Git
- **selfHeal**: Reverts manual kubectl changes


## Step-by-Step Walkthrough

### Step 1: Verify Deployed Applications

**List all pods across namespaces:**

```bash
kubectl get pods --all-namespaces
```

**Expected output:**

```
NAMESPACE         NAME                              READY   STATUS    RESTARTS   AGE
cert-manager      cert-manager-xxx                  1/1     Running   0          10m
ingress-nginx     ingress-nginx-controller-xxx      1/1     Running   0          10m
argocd            argocd-server-xxx                 1/1     Running   0          8m
argocd            argocd-repo-server-xxx            1/1     Running   0          8m
argocd            argocd-application-controller-xxx 1/1     Running   0          8m
default           cart-xxx                          1/1     Running   0          5m
default           catalog-xxx                       1/1     Running   0          5m
default           checkout-xxx                      1/1     Running   0          5m
default           orders-xxx                        1/1     Running   0          5m
default           ui-xxx                            1/1     Running   0          5m
```


**Components identified:**
- ✅ cert-manager: SSL certificate management
- ✅ ingress-nginx: Traffic routing
- ✅ ArgoCD: GitOps controller
- ✅ Retail store microservices: All 5 running

### Step 2: Access ArgoCD UI

**Port-forward to ArgoCD:**

```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

**Retrieve admin password:**

```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d; echo
```

**Login:**
- URL: `https://localhost:8080`
- Username: `admin`
- Password: (from above command)


**Verify all applications synced:**

```bash
kubectl get applications -n argocd
```

**Output:**

```
NAME       SYNC STATUS   HEALTH STATUS   AGE
ui         Synced        Healthy         10m
orders     Synced        Healthy         10m
cart       Synced        Healthy         10m
catalog    Synced        Healthy         10m
checkout   Synced        Healthy         10m
```

### Step 3: Access the Application

**Get LoadBalancer URL:**

```bash
kubectl get svc -n ingress-nginx ingress-nginx-controller
```

**Output:**

```
NAME                       TYPE           EXTERNAL-IP                                                              
ingress-nginx-controller   LoadBalancer   a1b2c3d4e5f6g7h8-123456789.us-west-2.elb.amazonaws.com
```

**Copy the EXTERNAL-IP and open in browser:**

```
http://a1b2c3d4e5f6g7h8-123456789.us-west-2.elb.amazonaws.com
```

**Test the application:**


1. **Browse products**: Click on catalog items
5. **Checkout**: Fill shipping details


### Step 4: Understand ArgoCD Sync Mechanism

**View application details in ArgoCD UI:**

1. Click on any application (e.g., `cart`)
2. View **Desired Manifest**: What Git says should exist
3. View **Live Manifest**: What actually exists in cluster
4. ArgoCD compares these every 3 minutes

**Sync status meanings:**

- **Synced**: Cluster matches Git
- **OutOfSync**: Differences detected
- **Syncing**: Applying changes
- **Unknown**: Cannot determine state

**Health status meanings:**

- **Healthy**: All resources running correctly
- **Progressing**: Deployment in progress
- **Degraded**: Some resources failed
- **Suspended**: Deliberately paused

### Step 5: Make a Code Change (GitOps in Action)

**Scenario**: Update UI homepage text.

**Edit file** (`src/ui/src/main/resources/templates/index.html`):

```html
<h1>The Most Public Secret Shop</h1>
```

Change to:

```html
<h1>The Most Public Secret Shop by Train with Shubham</h1>
```

**Commit and push:**

```bash
git add src/ui/src/main/resources/templates/index.html
git commit -m "Update UI homepage branding"
git push origin main
```


**Problem**: Changes won't appear automatically!

**Why?**


ArgoCD is deploying the **public image** from ECR:

```yaml
image:
  repository: public.ecr.aws/aws-containers/retail-store-sample-ui
  tag: 0.4.0
```

**To see your changes, you need:**
1. Build new Docker image with your changes
2. Push to your private ECR
3. Update Helm values.yaml with new image tag
4. ArgoCD will detect the values change and deploy

This is where **Continuous Integration (CI)** comes in!

### Step 6: Set Up Private ECR Repository

**Navigate to ECR:**

```bash
# Via AWS Console
Go to ECR → Repositories → Create repository
```

**Create repository:**

```
Name: demo-private-ui
Visibility: Private
Tag immutability: Mutable
Encryption: AES-256
```

Click **Create repository**.

**View push commands:**

Click on `demo-private-ui` → **View push commands**

You'll see 4 commands:

```bash
# 1. Authenticate Docker to ECR
aws ecr get-login-password --region us-west-2 | \
  docker login --username AWS --password-stdin \
  123456789012.dkr.ecr.us-west-2.amazonaws.com

# 2. Build Docker image
docker build -t demo-private-ui .

# 3. Tag image
docker tag demo-private-ui:latest \
  123456789012.dkr.ecr.us-west-2.amazonaws.com/demo-private-ui:latest

# 4. Push to ECR
docker push \
  123456789012.dkr.ecr.us-west-2.amazonaws.com/demo-private-ui:latest
```

### Step 7: Build and Push Custom Image

**Navigate to UI directory:**

```bash
cd src/ui
```

**Authenticate to ECR:**

```bash
aws ecr get-login-password --region us-west-2 | \
  docker login --username AWS --password-stdin \
  123456789012.dkr.ecr.us-west-2.amazonaws.com
```

**Output:**
```
Login Succeeded
```

**Build Docker image:**

```bash
docker build -t demo-private-ui:v1.0 .
```

**This will take several minutes** as it:
1. Downloads Amazon Linux base image
2. Installs Java 21 and Maven
3. Downloads Maven dependencies
4. Compiles Java code
5. Packages JAR file
6. Creates final image with runtime dependencies


**Tag image:**

```bash
docker tag demo-private-ui:v1.0 \
  123456789012.dkr.ecr.us-west-2.amazonaws.com/demo-private-ui:v1.0
```

**Push to ECR:**

```bash
docker push \
  123456789012.dkr.ecr.us-west-2.amazonaws.com/demo-private-ui:v1.0
```

**Wait for upload to complete** (image size ~500MB-1GB).

**Verify in ECR:**

```bash
aws ecr describe-images \
  --repository-name demo-private-ui \
  --region us-west-2
```

### Step 8: Update Helm Values

**Edit** `src/ui/charts/values.yaml`:

```yaml
image:
  repository: 123456789012.dkr.ecr.us-west-2.amazonaws.com/demo-private-ui
  tag: v1.0  # Changed from 0.4.0
```

**Commit and push:**

```bash
git add src/ui/charts/values.yaml
git commit -m "Update UI image to custom build v1.0"
git push origin main
```

**ArgoCD will detect this change within 3 minutes!**

### Step 9: Watch ArgoCD Sync

**Monitor in terminal:**

```bash
watch kubectl get pods -l app=ui
```

**Or in ArgoCD UI:**

1. Application `ui` status changes to **OutOfSync**
2. Then **Syncing**
3. Old pod terminates
4. New pod starts with your custom image
5. Status becomes **Synced** and **Healthy**

**Verify new image:**

```bash
kubectl describe pod <ui-pod-name> | grep Image:
```

**Output:**
```
Image: 123456789012.dkr.ecr.us-west-2.amazonaws.com/demo-private-ui:v1.0
```

**Refresh browser** - your text change now appears!


## Practical Examples

### Example 1: Scale Microservice Horizontally

**Scenario**: Catalog service needs more replicas for high traffic.

**Edit** `src/catalog/charts/values.yaml`:

```yaml
replicaCount: 3  # Changed from 1
```

**Commit and push:**

```bash
git add src/catalog/charts/values.yaml
git commit -m "Scale catalog service to 3 replicas"
git push origin main
```

**ArgoCD automatically:**
1. Detects change
2. Updates Deployment
3. Kubernetes creates 2 more pods
4. Load balancer distributes traffic across 3 pods

**Verify:**

```bash
kubectl get pods -l app=catalog
```

**Output:**
```
NAME                       READY   STATUS    RESTARTS   AGE
catalog-5f6g7h8i9-abc12    1/1     Running   0          5m
catalog-5f6g7h8i9-def34    1/1     Running   0          30s
catalog-5f6g7h8i9-ghi56    1/1     Running   0          30s
```

### Example 2: Update Database Configuration

**Scenario**: Change MySQL storage size for catalog.

**Edit** `src/catalog/charts/values.yaml`:

```yaml
mysql:
  storage: 10Gi  # Changed from 5Gi
```

**Warning**: PVC resize may require manual intervention depending on storage class.

**Commit and push:**

```bash
git add src/catalog/charts/values.yaml
git commit -m "Increase catalog MySQL storage to 10Gi"
git push origin main
```

**ArgoCD syncs**, but PVC might need manual expansion:

```bash
kubectl edit pvc mysql-catalog
# Change storage request to 10Gi
```

### Example 3: Add Environment Variable

**Scenario**: Configure feature flag for checkout service.

**Edit** `src/checkout/charts/values.yaml`:

```yaml
env:
  - name: ENABLE_DISCOUNT_CODE
    value: "true"
  - name: MAX_DISCOUNT_PERCENT
    value: "20"
```

**Commit and push** - ArgoCD applies configuration and restarts pods.

**Verify:**

```bash
kubectl exec -it <checkout-pod> -- env | grep DISCOUNT
```

### Example 4: Implement Canary Deployment

**Create two versions in ArgoCD:**

**Version 1** (stable):
```yaml
# argocd/applications/ui-stable.yaml
metadata:
  name: ui-stable
spec:
  source:
    helm:
      values: |
        replicaCount: 3
        image:
          tag: v1.0
```

**Version 2** (canary):
```yaml
# argocd/applications/ui-canary.yaml
metadata:
  name: ui-canary
spec:
  source:
    helm:
      values: |
        replicaCount: 1
        image:
          tag: v2.0
```

**Ingress splits traffic 75/25:**

```yaml
nginx.ingress.kubernetes.io/canary: "true"
nginx.ingress.kubernetes.io/canary-weight: "25"
```

**Monitor metrics**, then promote canary if successful.

### Example 5: Using AI for Code Understanding

The instructor demonstrates Amazon Q integration:

**Press Q in Cursor IDE:**

```
Q: Can you explain the microservices in the src folder in short?
```

**Amazon Q response:**


(Microservice overview:
- Catalog service: Uses Go and MySQL, provides product catalog API
- Cart service: Uses Java DynamoDB to store customer cart data
- Checkout service: Provides temporary customer data in Redis caching
- Orders service: Manages orders in Java with MySQL data
- UI: Your frontend that makes API calls)

**Benefits of AI assistance:**


## Deep Dive

### The Manual Deployment Problem

The instructor highlights a critical issue:


**Manual steps required:**
1. `aws ecr get-login-password` - Authenticate
2. `docker build` - Build image (10-20 minutes)
3. `docker tag` - Tag with version
4. `docker push` - Upload to ECR (5-10 minutes)
5. Edit `values.yaml` - Update image tag
6. `git commit && git push` - Trigger ArgoCD sync

**Total time: 30-45 minutes per deployment!**


### Continuous Integration Requirements

**What CI should automate:**

```
┌─────────────────────────────────────────────────────────────┐
│               CONTINUOUS INTEGRATION PIPELINE                │
├─────────────────────────────────────────────────────────────┤
│                                                              │
│  1. Code Checkout                                            │
│     └─ git clone/pull from main branch                      │
│                                                              │
│  2. Detect Changes                                           │
│     └─ Compare with previous commit                         │
│     └─ Identify which microservice changed                  │
│                                                              │
│  3. Docker Build                                             │
│     └─ docker build -t service:$TAG .                       │
│                                                              │
│  4. Docker Tag                                               │
│     └─ docker tag service:$TAG ecr.../service:$TAG          │
│                                                              │
│  5. Docker Push to ECR                                       │
│     └─ docker push ecr.../service:$TAG                      │
│                                                              │
│  6. Update Helm Chart Values                                 │
│     └─ sed -i "s/tag: .*/tag: $TAG/" values.yaml           │
│     └─ git commit -m "Update image tag to $TAG"            │
│     └─ git push                                             │
│                                                              │
│  Total time: 5-10 minutes (automated)                        │
└─────────────────────────────────────────────────────────────┘
```

**CI Pipeline triggers:**
- GitHub Actions on push to main
- GitLab CI/CD pipeline
- Jenkins webhook
- AWS CodePipeline
- CircleCI

### The Configuration Drift Problem

The instructor identifies a critical DevOps anti-pattern:


(What's the problem? If I go and directly change values here and ArgoCD deploys it, your application will definitely run. But do those values match the code in GitHub? No.)

**Scenario:**

```
Git Repository (values.yaml):
  image:
    tag: v1.0

Kubernetes Cluster (actual):
  image:
    tag: v2.0  # Manually changed by engineer
```

**Consequences:**
1. **Inconsistency**: Cluster doesn't match Git
2. **Auditability lost**: No record of who changed what
3. **Rollback impossible**: Can't revert to previous Git state
4. **Team confusion**: "Which version is deployed?"
5. **Disaster recovery fails**: Rebuilding cluster deploys wrong version

**Solution: Enforce GitOps discipline**

```yaml
# ArgoCD Application
syncPolicy:
  automated:
    selfHeal: true  # Revert manual changes back to Git state
```

**With selfHeal enabled:**
- Engineer manually edits Deployment in cluster
- ArgoCD detects drift within 3 minutes
- ArgoCD reverts change back to Git version
- Alert sent: "Manual change detected and reverted"

### Understanding Helm Template Rendering

**How values flow through system:**

**1. values.yaml (source of truth):**
```yaml
image:
  repository: myregistry.io/app
  tag: v1.0
replicaCount: 3
```

**2. Deployment template:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: {{ .Values.name }}
spec:
  replicas: {{ .Values.replicaCount }}
  template:
    spec:
      containers:
      - name: app
        image: {{ .Values.image.repository }}:{{ .Values.image.tag }}
```

**3. ArgoCD renders template:**
```bash
helm template src/ui/charts --values src/ui/charts/values.yaml
```

**4. Final manifest applied to cluster:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ui
spec:
  replicas: 3
  template:
    spec:
      containers:
      - name: app
        image: myregistry.io/app:v1.0
```

**ArgoCD stores both:**
- **Desired Manifest**: Rendered from Git
- **Live Manifest**: Actual state in cluster

**Comparison every 3 minutes** determines sync status.

### Service Mesh Alternative (Advanced)

**Current architecture:**
- Direct HTTP calls between services
- No retry logic
- No circuit breakers
- No mutual TLS

**With Istio/Linkerd service mesh:**

```yaml
apiVersion: networking.istio.io/v1beta1
kind: VirtualService
metadata:
  name: cart
spec:
  hosts:
  - cart
  http:
  - retries:
      attempts: 3
      perTryTimeout: 2s
    route:
    - destination:
        host: cart
        subset: v1
      weight: 90
    - destination:
        host: cart
        subset: v2
      weight: 10  # Canary 10% traffic
```

**Benefits:**
- Automatic retries
- Circuit breaking
- Mutual TLS encryption
- Traffic splitting (canary deployments)
- Observability (traces, metrics)

**Trade-off**: Added complexity and resource overhead.

## Trade-offs & Pitfalls

### Trade-offs

**Manual Image Build vs CI/CD Automation**

| Aspect | Manual | Automated CI/CD |
|--------|--------|-----------------|
| **Initial setup** | None | 2-4 hours |
| **Per-deployment time** | 30-45 minutes | 5-10 minutes |
| **Human error risk** | High | Low |
| **Auditability** | Poor | Excellent |
| **Rollback speed** | 45 minutes | 5 minutes |
| **Team scaling** | Doesn't scale | Scales well |
| **Best for** | Prototypes, demos | Production, teams |

**Public vs Private ECR Images**

| Aspect | Public | Private |
|--------|--------|---------|
| **Access control** | Anyone can pull | IAM-based access |
| **Cost** | Free | $0.10/GB storage |
| **Bandwidth** | Free 500GB/month | $0.09/GB |
| **Security** | Low | High |
| **Use case** | Open source demos | Production apps |

### Common Pitfalls

**1. Forgetting to Update Image Tag**

**Problem**: Built new image but forgot to update `values.yaml`.

```yaml
# Still pointing to old image
image:
  tag: v1.0  # Forgot to change to v1.1
```

**Result**: ArgoCD deploys old version, changes not visible.

**Solution**: Automate tag updates in CI pipeline:

```bash
# In CI script
NEW_TAG=$(git rev-parse --short HEAD)
sed -i "s/tag: .*/tag: $NEW_TAG/" charts/values.yaml
git commit -m "Update image tag to $NEW_TAG"
```

**2. Image Pull Errors**

**Problem**: EKS cluster can't pull from private ECR.

**Error in pod:**
```
Failed to pull image "123456789012.dkr.ecr.us-west-2.amazonaws.com/demo-private-ui:v1.0": 
rpc error: code = Unknown desc = Error response from daemon: 
pull access denied for 123456789012.dkr.ecr.us-west-2.amazonaws.com/demo-private-ui
```

**Cause**: Missing IAM permissions for EKS node role.

**Solution**: Attach ECR policy to node IAM role:

```bash
aws iam attach-role-policy \
  --role-name eks-node-role \
  --policy-arn arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryReadOnly
```

**3. Wrong Namespace in ArgoCD Application**

**Problem**: Application deployed to wrong namespace.

```yaml
# Application definition
destination:
  namespace: production  # Oops, should be "default"
```

**Result**: Pods created in `production` namespace, LoadBalancer routes to `default`.

**Solution**: Always verify destination namespace matches Ingress configuration.

**4. Sync Out of Phase**

**Problem**: ArgoCD shows "OutOfSync" but cluster state looks correct.

**Cause**: Manual kubectl changes + ArgoCD cache lag.

**Solution:**
```bash
# Force refresh
kubectl patch application cart -n argocd \
  --type merge \
  -p '{"operation":{"sync":{"revision":"HEAD"}}}'
```

**5. Database Connection Failures**

**Problem**: Cart service can't connect to DynamoDB.

**Logs:**
```
Unable to connect to dynamodb:8000: connection refused
```

**Cause**: DynamoDB pod not ready when cart pod started.

**Solution**: Add init container to wait for database:

```yaml
initContainers:
- name: wait-for-db
  image: busybox
  command: ['sh', '-c', 'until nc -z dynamodb 8000; do sleep 1; done']
```

**6. Resource Exhaustion**

**Problem**: Nodes run out of memory, pods evicted.

**Cause**: No resource limits set, memory leak in application.

**Solution**: Set requests and limits:

```yaml
resources:
  requests:
    memory: "256Mi"
    cpu: "250m"
  limits:
    memory: "512Mi"  # Hard limit
    cpu: "500m"
```

**Monitor:**
```bash
kubectl top nodes
kubectl top pods
```

**7. Git Credential Expiration**

**Problem**: ArgoCD can't sync after password changed.

**Error**: `authentication failed: invalid credentials`

**Solution**: Update Git credentials in ArgoCD:

```bash
argocd repo add https://github.com/user/repo \
  --username user \
  --password $NEW_TOKEN
```

**8. Image Tag "latest" Anti-Pattern**

**Problem**: Using `image.tag: latest` in production.

```yaml
image:
  tag: latest  # DON'T DO THIS
```

**Consequences:**
- No rollback capability
- Unclear which version is deployed
- Cached "latest" causes inconsistency

**Solution**: Use semantic versioning:

```yaml
image:
  tag: v1.2.3  # Immutable, traceable
```

## Key Takeaways

1. **Understand Every Component**: Don't blindly deploy—know what each microservice does, which tech stack it uses, and how it communicates

2. **GitOps Discipline is Critical**: Git must be single source of truth; manual kubectl changes break auditability and rollback

3. **Continuous Integration Completes CI/CD**: ArgoCD handles CD, but CI (build + push) must be automated for real productivity

4. **Deep Dive with AI**: Use tools like Amazon Q to quickly understand codebases without wasting 100 hours reading

5. **Service-to-Service Communication via DNS**: Kubernetes DNS resolves service names (e.g., `cart:80`) to ClusterIP addresses

6. **Helm Values Drive Configuration**: Single `values.yaml` controls images, replicas, resources, environment variables

7. **ArgoCD selfHeal Prevents Drift**: Enable automated sync with selfHeal to revert manual cluster changes

8. **Private ECR for Production**: Public images are fine for demos, but production needs access-controlled private registries

9. **Image Tags Must Be Immutable**: Never use `latest` in production; use semantic versioning for traceability

10. **Resource Limits Prevent Cascading Failures**: Always set requests and limits to protect cluster from resource exhaustion

**DevOps Mindset:**


(A true DevOps engineer has a DevOps mindset. What does DevOps mean? It simplifies Development and Operations.)

**You don't need to be a developer**, but you must understand:
- How code is built (Maven, npm, go build)
- Which databases are used (PostgreSQL, MySQL, DynamoDB, Redis)
- How services communicate (HTTP APIs, DNS resolution)
- How configuration flows (environment variables, Helm values)

**This knowledge separates junior engineers from senior engineers.**

## Practice Exercises

### Exercise 1: Complete Manual Deployment
**Objective**: Experience the pain of manual deployment to appreciate automation

**Tasks:**
1. Make code change in any microservice
2. Manually build Docker image
3. Tag and push to private ECR
4. Update Helm values.yaml
5. Commit and push to Git
6. Wait for ArgoCD sync
7. Verify deployment

**Time yourself**: Record how long it takes.

**Success criteria**: Changes visible in application within 45 minutes

### Exercise 2: Analyze All Microservices
**Objective**: Deep understanding of each component

**For each service (cart, catalog, orders, checkout, ui):**
1. Identify programming language from Dockerfile
2. List required build tools (Maven, npm, go)
3. Identify database/cache used
4. Document exposed ports
5. List environment variables needed
6. Draw service dependency diagram

**Deliverable**: README.md documenting architecture

### Exercise 3: Implement Health Checks
**Objective**: Improve reliability with Kubernetes health probes

**Add to Deployment template:**

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 30
  periodSeconds: 10

readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  initialDelaySeconds: 10
  periodSeconds: 5
```

**Test:**
- Kill database pod
- Verify cart service marked "Not Ready"
- Restore database
- Verify cart service returns to "Ready"

### Exercise 4: Set Up Resource Quotas
**Objective**: Prevent resource exhaustion

**Create namespace with quota:**

```yaml
apiVersion: v1
kind: ResourceQuota
metadata:
  name: app-quota
spec:
  hard:
    requests.cpu: "4"
    requests.memory: 8Gi
    limits.cpu: "8"
    limits.memory: 16Gi
```

**Try deploying 10 replicas** - should hit quota limit.

### Exercise 5: Implement Configuration Drift Detection
**Objective**: Catch manual changes

**Enable ArgoCD webhooks:**

```yaml
syncPolicy:
  automated:
    selfHeal: true
```

**Test:**
1. Manually change replica count: `kubectl scale deployment cart --replicas=5`
2. Wait 3 minutes
3. Verify ArgoCD reverts to Git value (1 replica)

**Set up Slack notification** for drift events.

### Exercise 6: Service Mesh with Istio (Advanced)
**Objective**: Learn advanced traffic management

**Install Istio:**

```bash
istioctl install --set profile=demo
kubectl label namespace default istio-injection=enabled
```

**Implement canary deployment:**
- 90% traffic to v1.0
- 10% traffic to v2.0

**Monitor with Kiali dashboard:**

```bash
kubectl port-forward svc/kiali 20001:20001 -n istio-system
```

## Further Reading

**Microservices Architecture:**
- [Martin Fowler - Microservices](https://martinfowler.com/articles/microservices.html)
- [12-Factor App Methodology](https://12factor.net/)
- [Microservices Patterns by Chris Richardson](https://microservices.io/patterns/)

**GitOps:**
- [GitOps Principles](https://www.weave.works/technologies/gitops/)
- [ArgoCD Best Practices](https://argo-cd.readthedocs.io/en/stable/user-guide/best_practices/)
- [Flux vs ArgoCD Comparison](https://thenewstack.io/gitops-comparison-argo-cd-vs-flux/)

**Container Registries:**
- [AWS ECR Documentation](https://docs.aws.amazon.com/ecr/)
- [Docker Security Best Practices](https://docs.docker.com/develop/security-best-practices/)
- [Image Scanning with Trivy](https://github.com/aquasecurity/trivy)

**CI/CD Pipelines:**
- [GitHub Actions for Docker](https://docs.github.com/en/actions/publishing-packages/publishing-docker-images)
- [AWS CodePipeline](https://aws.amazon.com/codepipeline/)
- [Jenkins CI/CD](https://www.jenkins.io/doc/book/pipeline/)

**Kubernetes Patterns:**
- [Kubernetes Patterns Book](https://www.redhat.com/en/resources/oreilly-kubernetes-patterns-guide)
- [Init Containers](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/)
- [Sidecar Pattern](https://kubernetes.io/docs/concepts/workloads/pods/#workload-resources-for-managing-pods)

**Service Discovery:**
- [Kubernetes DNS](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/)
- [CoreDNS](https://coredns.io/)
- [Service Mesh Comparison](https://servicemesh.es/)

**Instructor's Resources:**
- [Kube-Starter Repository](https://github.com/LondheShubham153/kube-starter) - Kubernetes basics with projects
- [Retail Store Sample App](https://github.com/aws-containers/retail-store-sample-app) - Full microservices project
- [Train with Shubham YouTube](https://www.youtube.com/@TrainWithShubham) - DevOps full course

**Video Reference:**
- Timestamp: ~6:25:00 - 7:02:00 (Application deployment and GitOps)
- Instructor: Shubham Londhe
- Course: "ArgoCD In One Shot | Full CICD Pipeline | ArgoCD & GitHub Actions"

---

**Next Chapter Preview:**

In Chapter 31, we'll build the missing piece: **Continuous Integration with GitHub Actions**. You'll learn how to:
- Automate Docker image builds
- Push to private ECR automatically
- Update Helm values programmatically
- Complete the full CI/CD pipeline
- Implement image scanning and testing
- Set up multi-environment deployments


