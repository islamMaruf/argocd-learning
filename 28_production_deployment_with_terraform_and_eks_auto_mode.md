# Chapter 29: Production Deployment with Terraform and EKS Auto Mode

## Prerequisites

Before starting this production deployment project, ensure you have:
- **AWS Account** with billing enabled ($100-200 credits available for new accounts)
- **AWS CLI v2** installed and configured
- **Terraform** installed (v1.5+)
- **kubectl** installed (v1.30+)
- **Helm** installed (v3.0+)
- **Docker** installed (for local testing)
- **Completed Chapters 27-28** (EKS fundamentals, HTTPS, SSO)
- **Basic understanding** of infrastructure as code
- **GitHub account** for repository access

## Introduction

After learning ArgoCD fundamentals, HTTPS setup, and SSO integration in previous chapters, you're now ready to deploy a complete production application. This chapter introduces the "Kubes to Production" project—a comprehensive example that demonstrates how to deploy a real-world e-commerce application on AWS EKS using modern DevOps practices.


**What Makes This Project Special:**

1. **Infrastructure as Code**: Everything defined in Terraform—no manual clicking
2. **EKS Auto Mode**: AWS manages compute, storage, networking automatically  
3. **Microservices Architecture**: Real-world multi-tier application with 5 services
4. **Helm Charts**: Kubernetes manifests templatized for reusability
5. **ArgoCD GitOps**: Continuous delivery from Git to cluster
6. **Production Patterns**: Security groups, VPCs, load balancers, SSL certificates

**The Retail Store Application:**

You'll deploy a fully functional e-commerce platform with:
- **UI Service**: Frontend built with Java Spring Boot + HTML/CSS
- **Orders Service**: Order processing (Java + PostgreSQL)
- **Checkout Service**: Payment workflow (Node.js + Redis)
- **Cart Service**: Shopping cart (Python + DynamoDB)
- **Catalog Service**: Product catalog (Go + MySQL)

## Concept Overview

### Infrastructure as Code (IaC)

Instead of manually creating resources through AWS console, you define your entire infrastructure in code files that can be version controlled, reviewed, and reproduced.

**Traditional Manual Approach:**
```
1. Login to AWS Console
2. Click "Create VPC" → Fill 20+ fields
3. Click "Create Subnets" → Repeat for each AZ
4. Click "Create Internet Gateway" → Attach to VPC
5. Click "Create NAT Gateway" → Wait 5 minutes
6. Click "Create EKS Cluster" → Fill 30+ fields
7. Wait 15 minutes
8. Click "Add Node Group" → Configure everything
9. Repeat steps 1-8 for staging/production
```

**Infrastructure as Code Approach:**
```hcl
module "vpc" {
  source = "terraform-aws-modules/vpc/aws"
  # ... configuration ...
}

module "eks" {
  source = "terraform-aws-modules/eks/aws"
  # ... configuration ...
}
```

```bash
terraform apply  # Creates everything in 10 minutes
```

**Benefits:**
- **Reproducible**: Same code = same infrastructure every time
- **Version Controlled**: Track changes in Git
- **Reviewable**: Team can review infrastructure changes like code
- **Testable**: Validate before applying
- **Documented**: Code IS the documentation
- **Destroyable**: `terraform destroy` removes everything cleanly

### EKS Auto Mode

AWS EKS Auto Mode is a revolutionary feature that eliminates most Kubernetes cluster management overhead.

**Traditional EKS:**
```
Control Plane: AWS manages
Data Plane: YOU manage
  ├── EC2 instances (choose type, size, AMI)
  ├── EBS volumes (configure IOPS, size)
  ├── VPC networking (subnets, route tables)
  ├── Load balancers (create, configure)
  ├── Security groups (define rules)
  └── Node upgrades (manually patch)
```

**EKS Auto Mode:**
```
Control Plane: AWS manages
Data Plane: AWS ALSO manages!
  ├── Compute: Auto-scaled based on pods
  ├── Storage: Auto-provisioned EBS
  ├── Networking: Auto-configured CNI
  ├── Load Balancers: Auto-created
  ├── Security: Immutable AMIs, auto-patched
  └── Upgrades: Automatic every 21 days
```

**What Auto Mode Provides:**

1. **Auto-Scaling Compute**: Nodes appear/disappear based on workload
2. **Immutable Infrastructure**: AMIs never modified, always replaced
3. **Security by Default**: Nodes refresh every 21 days
4. **Cost Optimization**: No idle nodes when no workloads
5. **Karpenter Integration**: Advanced scheduling and bin-packing
6. **Faster Provisioning**: Cluster ready in <10 minutes

**Configuration:**
```hcl
module "eks" {
  # ... other config ...
  
  cluster_compute_config = {
    enabled = true  # This single line enables Auto Mode!
  }
}
```

### Terraform Modules

Modules are reusable Terraform configurations that encapsulate related resources.

**Without Modules (600+ lines):**
```hcl
resource "aws_vpc" "main" {
  cidr_block = "10.0.0.0/16"
  # ... 50 lines ...
}

resource "aws_subnet" "public_1" {
  # ... 30 lines ...
}

resource "aws_subnet" "public_2" {
  # ... 30 lines ...
}

resource "aws_subnet" "private_1" {
  # ... 30 lines ...
}

# ... 20 more resources ...
```

**With Modules (20 lines):**
```hcl
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "5.0.0"
  
  name = "my-vpc"
  cidr = "10.0.0.0/16"
  
  azs             = ["us-west-2a", "us-west-2b"]
  public_subnets  = ["10.0.1.0/24", "10.0.2.0/24"]
  private_subnets = ["10.0.11.0/24", "10.0.12.0/24"]
  
  enable_nat_gateway = true
  enable_dns_hostnames = true
}
```


### Helm Charts

Helm is the package manager for Kubernetes. Instead of writing separate YAML files for Deployment, Service, Ingress, ConfigMap, etc., you create templates with values.

**Traditional Approach (5 files):**
```
deployment.yaml    (80 lines)
service.yaml       (20 lines)  
ingress.yaml       (30 lines)
configmap.yaml     (15 lines)
hpa.yaml          (25 lines)
Total: 170 lines × 5 microservices = 850 lines
```

**Helm Chart Approach:**
```
charts/
  ui/
    templates/       # Reusable templates (same for all services)
      deployment.yaml
      service.yaml
      ingress.yaml
    values.yaml      # Only values change (30 lines)
```

**Values Example:**
```yaml
image:
  repository: public.ecr.aws/aws-containers/retail-store-sample-ui
  tag: 0.4.0

replicaCount: 2

resources:
  requests:
    memory: "128Mi"
    cpu: "100m"
  limits:
    memory: "256Mi"
    cpu: "200m"
```


## Core Theory

### Project Architecture

The Kubes to Production project follows this layered architecture:

```
┌─────────────────────────────────────────────────────────────┐
│                         Internet                            │
└───────────────────────────┬─────────────────────────────────┘
                            │
                            ↓
┌─────────────────────────────────────────────────────────────┐
│              AWS Load Balancer (Auto-created)               │
│                    (SSL Termination)                        │
└───────────────────────────┬─────────────────────────────────┘
                            │
                            ↓
┌─────────────────────────────────────────────────────────────┐
│         Nginx Ingress Controller (Helm Deployed)            │
│              (Routes traffic to services)                   │
└───────────────────────────┬─────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
        ↓                   ↓                   ↓
   ┌────────┐          ┌────────┐         ┌────────┐
   │   UI   │          │ Orders │         │  Cart  │
   │Service │          │Service │         │Service │
   └────┬───┘          └────┬───┘         └────┬───┘
        │                   │                   │
        ↓                   ↓                   ↓
   ┌────────┐          ┌────────┐         ┌────────┐
   │        │          │Postgres│         │DynamoDB│
   │        │          │   DB   │         │        │
   └────────┘          └────────┘         └────────┘

All deployed via ArgoCD watching Git repository
All running on EKS Auto Mode cluster
All infrastructure defined in Terraform
```

### Terraform File Structure

```
terraform/
├── main.tf           # Main resources (VPC, EKS)
├── variables.tf      # Input variables
├── versions.tf       # Provider configurations
├── outputs.tf        # Output values
├── security.tf       # Security groups and policies
├── addons.tf         # ArgoCD, Helm installations
└── locals.tf         # Local computed values
```

**main.tf** - Core Infrastructure:
```hcl
# VPC Module
module "vpc" {
  source = "terraform-aws-modules/vpc/aws"
  
  name = var.cluster_name
  cidr = var.vpc_cidr
  
  azs             = data.aws_availability_zones.available.names
  public_subnets  = ["10.0.1.0/24", "10.0.2.0/24"]
  private_subnets = ["10.0.11.0/24", "10.0.12.0/24"]
  
  enable_nat_gateway   = true
  enable_dns_hostnames = true
}

# EKS Cluster Module
module "eks" {
  source = "terraform-aws-modules/eks/aws"
  
  cluster_name    = var.cluster_name
  cluster_version = var.kubernetes_version
  
  vpc_id     = module.vpc.vpc_id
  subnet_ids = module.vpc.private_subnets
  
  # Enable Auto Mode
  cluster_compute_config = {
    enabled = true
  }
  
  enable_cluster_creator_admin_permissions = true
}
```

**versions.tf** - Providers:
```hcl
terraform {
  required_version = ">= 1.5.0"
  
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5.0"
    }
    kubernetes = {
      source  = "hashicorp/kubernetes"
      version = "~> 2.23"
    }
    helm = {
      source  = "hashicorp/helm"
      version = "~> 2.11"
    }
  }
}

# Configure providers to use EKS cluster
provider "kubernetes" {
  host                   = module.eks.cluster_endpoint
  cluster_ca_certificate = base64decode(module.eks.cluster_certificate_authority_data)
  token                  = data.aws_eks_cluster_auth.cluster.token
}

provider "helm" {
  kubernetes {
    host                   = module.eks.cluster_endpoint
    cluster_ca_certificate = base64decode(module.eks.cluster_certificate_authority_data)
    token                  = data.aws_eks_cluster_auth.cluster.token
  }
}
```

This configuration allows Terraform to install Helm charts directly into the EKS cluster it creates.

### ArgoCD Integration

**ArgoCD Projects** (`argocd/projects/retail-store-project.yaml`):
```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: retail-store
  namespace: argocd
spec:
  description: Retail Store Application
  
  sourceRepos:
    - 'https://github.com/yourusername/retail-store-sample-app'
  
  destinations:
    - namespace: '*'
      server: https://kubernetes.default.svc
  
  clusterResourceWhitelist:
    - group: '*'
      kind: '*'
```

**ArgoCD Applications** (`argocd/applications/ui-application.yaml`):
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: ui
  namespace: argocd
spec:
  project: retail-store
  
  source:
    repoURL: https://github.com/yourusername/retail-store-sample-app
    targetRevision: main
    path: src/ui/charts  # Path to Helm chart
  
  destination:
    server: https://kubernetes.default.svc
    namespace: default
  
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```


## Step-by-Step Walkthrough

### Step 1: Clone the Repository

```bash
cd ~/Documents/work/trainwithshubham/projects
git clone https://github.com/LondheShubham153/retail-store-sample-app.git
cd retail-store-sample-app
```

**Repository Structure:**
```
retail-store-sample-app/
├── src/                    # Application source code
│   ├── ui/
│   │   ├── charts/        # Helm chart for UI service
│   │   ├── Dockerfile     # Container image definition
│   │   └── src/           # Java Spring Boot code
│   ├── orders/
│   ├── checkout/
│   ├── cart/
│   └── catalog/
├── terraform/              # Infrastructure as Code
│   ├── main.tf
│   ├── variables.tf
│   └── ...
├── argocd/                 # GitOps definitions
│   ├── projects/
│   └── applications/
└── README.md
```

### Step 2: Configure AWS Credentials

**Create IAM User:**
1. AWS Console → IAM → Users → Create User
2. User name: `tws-cli-user`
3. Skip console access (CLI only)
4. Next → Attach policies directly
5. Select: `AdministratorAccess` (for this demo; use least privilege in production)
6. Create user

**Generate Access Keys:**
1. Click on `tws-cli-user`
2. Security credentials tab
3. Create access key → CLI
4. Confirm and Create
5. **Copy Access Key ID and Secret Access Key immediately**

**Configure AWS CLI:**
```bash
aws configure
```

Enter:
- **AWS Access Key ID**: (paste your key)
- **AWS Secret Access Key**: (paste your secret)
- **Default region name**: `us-west-2`
- **Default output format**: `json` (or leave blank)

**Verify Configuration:**
```bash
aws s3 ls
```

If it lists your S3 buckets (or shows empty), configuration succeeded!

### Step 3: Review Terraform Configuration

Open the project in your IDE (instructor uses Cursor IDE):

**Install Terraform Extension:**
- VS Code: HashiCorp Terraform extension
- Provides syntax highlighting and autocomplete

**Review main.tf:**
```hcl
# VPC Module - Creates networking infrastructure
module "vpc" {
  source  = "terraform-aws-modules/vpc/aws"
  version = "5.0.0"
  
  name = "${var.cluster_name}-vpc"
  cidr = var.vpc_cidr
  
  azs              = data.aws_availability_zones.available.names
  public_subnets   = [for k, v in data.aws_availability_zones.available.names : cidrsubnet(var.vpc_cidr, 8, k)]
  private_subnets  = [for k, v in data.aws_availability_zones.available.names : cidrsubnet(var.vpc_cidr, 8, k + 10)]
  
  enable_nat_gateway   = true
  single_nat_gateway   = false
  enable_dns_hostnames = true
  enable_dns_support   = true
  
  public_subnet_tags = {
    "kubernetes.io/role/elb" = 1
  }
  
  private_subnet_tags = {
    "kubernetes.io/role/internal-elb" = 1
  }
}

# EKS Cluster Module
module "retail_app_eks" {
  source  = "terraform-aws-modules/eks/aws"
  version = "~> 20.0"
  
  cluster_name    = var.cluster_name
  cluster_version = var.kubernetes_version
  
  vpc_id     = module.vpc.vpc_id
  subnet_ids = module.vpc.private_subnets
  
  cluster_endpoint_public_access  = true
  cluster_endpoint_private_access = true
  
  enable_cluster_creator_admin_permissions = true
  
  # CRITICAL: Enable Auto Mode
  cluster_compute_config = {
    enabled = true
  }
  
  cluster_addons = {
    coredns = {
      most_recent = true
    }
    kube-proxy = {
      most_recent = true
    }
    vpc-cni = {
      most_recent = true
    }
  }
  
  enable_cluster_logging = true
}
```

**Review variables.tf:**
```hcl
variable "cluster_name" {
  description = "Name of the EKS cluster"
  type        = string
  default     = "retail-store-dev"
}

variable "kubernetes_version" {
  description = "Kubernetes version to use"
  type        = string
  default     = "1.30"
}

variable "vpc_cidr" {
  description = "CIDR block for VPC"
  type        = string
  default     = "10.0.0.0/16"
}

variable "argocd_namespace" {
  description = "Namespace for ArgoCD"
  type        = string
  default     = "argocd"
}
```

You can customize these values or leave defaults.

### Step 4: Initialize Terraform

```bash
cd terraform
terraform init
```

**What happens:**
- Downloads required provider plugins (AWS, Kubernetes, Helm)
- Downloads module code from Terraform Registry
- Creates `.terraform/` directory with dependencies
- Creates `.terraform.lock.hcl` lockfile

**Output:**
```
Initializing modules...
Downloading terraform-aws-modules/vpc/aws 5.0.0 for vpc...
Downloading terraform-aws-modules/eks/aws 20.0.0 for retail_app_eks...

Initializing provider plugins...
- Finding hashicorp/aws versions matching "~> 5.0"...
- Finding hashicorp/kubernetes versions matching "~> 2.23"...
- Finding hashicorp/helm versions matching "~> 2.11"...

Terraform has been successfully initialized!
```

### Step 5: Deploy VPC First (Phase 1)

**Why Phase-by-Phase?**


Dependencies:
```
VPC → EKS Cluster → ArgoCD/Helm → Applications
```

EKS needs VPC to exist first, ArgoCD needs EKS cluster, etc.

**Deploy VPC Only:**
```bash
terraform apply -target=module.vpc
```

**What this does:**
- Reads all `.tf` files
- Identifies only VPC-related resources
- Shows plan for 24 resources
- Asks for confirmation

**Review the plan:**
```
Terraform will perform the following actions:

  # module.vpc.aws_vpc.this[0] will be created
  + resource "aws_vpc" "this" {
      + cidr_block = "10.0.0.0/16"
      + enable_dns_hostnames = true
      + enable_dns_support   = true
    }
  
  # module.vpc.aws_subnet.public[0] will be created
  # module.vpc.aws_subnet.public[1] will be created
  # module.vpc.aws_subnet.private[0] will be created
  # module.vpc.aws_subnet.private[1] will be created
  # module.vpc.aws_internet_gateway.this[0] will be created
  # module.vpc.aws_nat_gateway.this[0] will be created
  # module.vpc.aws_nat_gateway.this[1] will be created
  
  Plan: 24 to add, 0 to change, 0 to destroy.
```

Type `yes` and press Enter.

**Wait ~2-3 minutes** for VPC creation.

**Success Output:**
```
Apply complete! Resources: 24 added, 0 changed, 0 destroyed.

Outputs:

vpc_id = "vpc-0a1b2c3d4e5f6g7h8"
vpc_cidr_block = "10.0.0.0/16"
```

**Verify in AWS Console:**
1. Go to VPC Dashboard
2. Search for VPC ID: `vpc-0a1b2c3d4e5f6g7h8`
3. You'll see `retail-store-vpc` created!

### Step 6: Deploy EKS Cluster (Phase 2)

```bash
terraform apply -target=module.retail_app_eks
```

**What this creates:**
- EKS control plane (managed by AWS)
- IAM roles for cluster
- Security groups
- OIDC provider for service accounts
- Cluster addons (CoreDNS, kube-proxy, VPC-CNI)

**Auto Mode Difference:**
- NO node groups created initially
- Nodes appear automatically when workloads scheduled
- First deployment takes 30-60s to provision node

**Review plan:**
```
Plan: 40 to add, 0 to change, 0 to destroy.
```

Type `yes` and press Enter.

**Wait ~10-12 minutes** (EKS cluster creation time).


**Success Output:**
```
Apply complete! Resources: 40 added, 0 changed, 0 destroyed.

Outputs:

cluster_name = "retail-store-dev-71h9"
cluster_endpoint = "https://ABC123.gr7.us-west-2.eks.amazonaws.com"
cluster_version = "1.30"
```

**Verify in AWS Console:**
1. Go to EKS → Clusters
2. You'll see `retail-store-dev-71h9` with status "Active"
3. Click on it → Overview → Cluster is ready!

### Step 7: Configure kubectl Access

```bash
aws eks update-kubeconfig --region us-west-2 --name retail-store-dev-71h9
```

Replace `retail-store-dev-71h9` with your actual cluster name from outputs.

**What this does:**
- Adds cluster context to `~/.kube/config`
- Configures authentication via AWS IAM
- Sets current context to new cluster

**Output:**
```
Added new context arn:aws:eks:us-west-2:123456789:cluster/retail-store-dev-71h9 to ~/.kube/config
```

**Verify Connection:**
```bash
kubectl get nodes
```

**Expected Output (Auto Mode):**
```
No resources found
```

**This is NORMAL with Auto Mode!** Nodes don't exist until workloads are scheduled.


**Test by Creating a Pod:**
```bash
kubectl create namespace demo-nginx
kubectl run nginx --image=nginx --namespace=demo-nginx
```

**Watch Node Creation:**
```bash
watch kubectl get nodes
```

After 30-60 seconds:
```
NAME                          STATUS   ROLES    AGE   VERSION
ip-10-0-11-123.ec2.internal   Ready    <none>   45s   v1.30.0-eks-auto
```

A node automatically appeared to run your pod!

**Clean up test:**
```bash
kubectl delete namespace demo-nginx
```

After a few minutes, the node will automatically terminate (Auto Mode scales to zero).

### Step 8: Deploy Platform Services (Phase 3)

Now deploy ArgoCD, Helm, and Ingress Controller:

```bash
terraform apply
```

**Why no `-target` now?**
- VPC: Already created (will be refreshed)
- EKS: Already created (will be refreshed)
- ArgoCD/Helm/Ingress: Will be created

**What this deploys:**
1. **Nginx Ingress Controller** (via Helm)
2. **cert-manager** (via Helm)
3. **ArgoCD** (via kubectl)
4. **ArgoCD Projects** (from `argocd/projects/`)
5. **ArgoCD Applications** (from `argocd/applications/`)

**Review plan:**
```
Plan: 16 to add, 2 to change, 0 to destroy.
```

Type `yes` and press Enter.

**Wait ~5 minutes** for Helm charts to install and load balancer to provision.

**Success Output:**
```
Apply complete! Resources: 16 added, 2 changed, 0 destroyed.

Outputs:

argocd_server_url = "https://a1b2c3d4e5f6.us-west-2.elb.amazonaws.com"
ingress_controller_lb = "a1b2c3d4e5f6.us-west-2.elb.amazonaws.com"
```

### Step 9: Access ArgoCD

**Get Initial Admin Password:**
```bash
kubectl -n argocd get secret argocd-initial-admin-secret \
  -o jsonpath="{.data.password}" | base64 -d; echo
```

**Copy the password.**

**Port-Forward to ArgoCD:**
```bash
kubectl port-forward svc/argocd-server -n argocd 8080:443
```

**Open Browser:**
```
https://localhost:8080
```

Accept the self-signed certificate warning.

**Login:**
- Username: `admin`
- Password: (paste the password from above)

You'll see ArgoCD UI with your applications!

### Step 10: Verify Deployed Applications

In ArgoCD UI, you should see:
- `ui` - Retail Store UI
- `orders` - Order Service
- `checkout` - Checkout Service
- `cart` - Cart Service
- `catalog` - Catalog Service

All should show "Synced" and "Healthy" status.

**From CLI:**
```bash
kubectl get applications -n argocd
```

**Output:**
```
NAME       SYNC STATUS   HEALTH STATUS
ui         Synced        Healthy
orders     Synced        Healthy
checkout   Synced        Healthy
cart       Synced        Healthy
catalog    Synced        Healthy
```

**Check Pods:**
```bash
kubectl get pods
```

**Output:**
```
NAME                        READY   STATUS    RESTARTS   AGE
ui-7d4f8b9c5-abc12          1/1     Running   0          5m
orders-5f6g7h8i9-def34      1/1     Running   0          5m
checkout-1a2b3c4d-ghi56     1/1     Running   0          5m
cart-9j8k7l6m5-jkl78        1/1     Running   0          5m
catalog-4n3o2p1q-mno90      1/1     Running   0          5m
```

**Check Nodes (Auto Mode in Action):**
```bash
kubectl get nodes
```

You'll now see 1-2 nodes automatically created to run these pods!

### Step 11: Access the Application

**Get LoadBalancer URL:**
```bash
kubectl get svc -n ingress-nginx
```

Look for `EXTERNAL-IP`:
```
NAME                                 TYPE           EXTERNAL-IP
ingress-nginx-controller             LoadBalancer   a1b2c3d4e5f6.elb.amazonaws.com
```

**Access in Browser:**
```
http://a1b2c3d4e5f6.elb.amazonaws.com
```

You'll see the Retail Store homepage!

**Explore the Application:**
- Browse products (Catalog service)
- Add items to cart (Cart service)
- Proceed to checkout (Checkout service)
- Place order (Orders service)

All microservices working together!

## Practical Examples

### Example 1: Update Application Image

**Scenario**: New UI version released with bug fixes.

**Edit values file:**
```bash
vim src/ui/charts/values.yaml
```

Change:
```yaml
image:
  repository: public.ecr.aws/aws-containers/retail-store-sample-ui
  tag: 0.4.0  # Old version
```

To:
```yaml
image:
  repository: public.ecr.aws/aws-containers/retail-store-sample-ui
  tag: 0.5.0  # New version
```

**Commit and Push:**
```bash
git add src/ui/charts/values.yaml
git commit -m "Update UI to v0.5.0"
git push origin main
```

**ArgoCD Auto-Sync:**
Within 3 minutes, ArgoCD detects the change and:
1. Pulls new image
2. Updates deployment
3. Performs rolling update
4. Verifies health

**Monitor in ArgoCD UI:**
- Application status changes to "OutOfSync"
- Then "Syncing"
- Then "Synced" and "Healthy"

**Verify:**
```bash
kubectl describe pod ui-7d4f8b9c5-new123 | grep Image:
```

Output shows: `0.5.0`

### Example 2: Scale a Microservice

**Scenario**: Cart service experiencing high load.

**Edit values file:**
```yaml
replicaCount: 2  # Increase from 1 to 2
```

Commit, push, wait for ArgoCD sync.

**Verify:**
```bash
kubectl get pods -l app=cart
```

Output:
```
NAME                    READY   STATUS    RESTARTS   AGE
cart-9j8k7l6m5-jkl78    1/1     Running   0          10m
cart-9j8k7l6m5-abc12    1/1     Running   0          1m
```

Two cart pods now running!

**Auto Mode automatically provisions additional node capacity if needed.**

### Example 3: Enable Horizontal Pod Autoscaling

**Edit values file:**
```yaml
autoscaling:
  enabled: true
  minReplicas: 2
  maxReplicas: 10
  targetCPUUtilizationPercentage: 80
```

ArgoCD deploys HorizontalPodAutoscaler:

```bash
kubectl get hpa
```

Output:
```
NAME   REFERENCE       TARGETS   MINPODS   MAXPODS   REPLICAS
cart   Deployment/cart 15%/80%   2         10        2
```

Under load, pods auto-scale from 2 → 10, and Auto Mode provisions nodes automatically.

### Example 4: Add Environment Variables

**Scenario**: Configure database connection for orders service.

**Edit values.yaml:**
```yaml
env:
  - name: DB_HOST
    value: "orders-db.rds.amazonaws.com"
  - name: DB_PORT
    value: "5432"
  - name: DB_NAME
    value: "orders"
  - name: DB_USER
    valueFrom:
      secretKeyRef:
        name: db-credentials
        key: username
  - name: DB_PASSWORD
    valueFrom:
      secretKeyRef:
        name: db-credentials
        key: password
```

Commit and push. ArgoCD updates deployment with new environment variables.

### Example 5: Configure Ingress with Custom Domain

**Create Ingress values:**
```yaml
ingress:
  enabled: true
  className: nginx
  annotations:
    cert-manager.io/cluster-issuer: letsencrypt-prod
  hosts:
    - host: shop.example.com
      paths:
        - path: /
          pathType: Prefix
  tls:
    - secretName: shop-tls
      hosts:
        - shop.example.com
```

**Update DNS:**
Point `shop.example.com` CNAME to LoadBalancer hostname.

**cert-manager automatically requests SSL certificate from Let's Encrypt.**

Access: `https://shop.example.com` with valid SSL!

## Deep Dive

### How Auto Mode Determines Node Requirements

When you deploy a pod with resource requests:

```yaml
resources:
  requests:
    memory: "256Mi"
    cpu: "250m"
```

Auto Mode (via Karpenter) calculates:
1. **Total requested resources** across all pending pods
2. **Optimal instance type** (e.g., t3.medium, m5.large)
3. **Number of instances** needed
4. **Availability zone** for distribution

**Example Calculation:**
- 5 pods × 256Mi memory = 1.28GB memory needed
- 5 pods × 250m CPU = 1.25 CPU cores needed
- **Decision**: Launch 1 × t3.medium (2 vCPU, 4GB RAM)

### Terraform State Management

Terraform maintains state in `terraform.tfstate`:

```json
{
  "version": 4,
  "terraform_version": "1.5.7",
  "resources": [
    {
      "module": "module.vpc",
      "mode": "managed",
      "type": "aws_vpc",
      "name": "this",
      "provider": "provider[\"registry.terraform.io/hashicorp/aws\"]",
      "instances": [
        {
          "attributes": {
            "id": "vpc-0a1b2c3d4e5f6g7h8",
            "cidr_block": "10.0.0.0/16",
            ...
          }
        }
      ]
    }
  ]
}
```

**Why State Matters:**
- **Tracks resource IDs**: Knows which AWS resources belong to this project
- **Detects drift**: Identifies manual changes made outside Terraform
- **Plans changes**: Compares desired state (code) with actual state (AWS)
- **Prevents duplicates**: Won't create VPC twice

**Best Practice**: Store state remotely (S3 + DynamoDB) for team collaboration:

```hcl
terraform {
  backend "s3" {
    bucket         = "my-terraform-state"
    key            = "retail-store/terraform.tfstate"
    region         = "us-west-2"
    dynamodb_table = "terraform-locks"
    encrypt        = true
  }
}
```

### Helm Template Rendering

When ArgoCD deploys a Helm chart, it renders templates with values:

**Template** (`deployment.yaml`):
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
      - name: {{ .Values.name }}
        image: {{ .Values.image.repository }}:{{ .Values.image.tag }}
        resources:
          {{- toYaml .Values.resources | nindent 10 }}
```

**Values** (`values.yaml`):
```yaml
name: ui
replicaCount: 2
image:
  repository: public.ecr.aws/aws-containers/retail-store-sample-ui
  tag: 0.4.0
resources:
  requests:
    memory: "128Mi"
    cpu: "100m"
```

**Rendered Output:**
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: ui
spec:
  replicas: 2
  template:
    spec:
      containers:
      - name: ui
        image: public.ecr.aws/aws-containers/retail-store-sample-ui:0.4.0
        resources:
          requests:
            memory: "128Mi"
            cpu: "100m"
```

This is the actual manifest applied to Kubernetes.

### ArgoCD Sync Mechanics

**Reconciliation Loop:**
```
1. ArgoCD polls Git repository every 3 minutes (configurable)
2. Detects changes to manifests
3. Compares Git state with cluster state
4. If different:
   a. Generates diff
   b. Shows in UI as "OutOfSync"
   c. If auto-sync enabled: applies changes
   d. If manual sync: waits for user click
5. Monitors resource health
6. Updates application status
```

**Health Assessment:**
```
Deployment: Healthy if all replicas ready
Service: Healthy if endpoints exist
Ingress: Healthy if address assigned
Pod: Healthy if Running and Ready
```

**Sync Strategies:**
- **Apply**: `kubectl apply` (merges changes)
- **Replace**: `kubectl replace` (replaces entire resource)
- **Force**: Deletes and recreates resource

### Cost Analysis

**Monthly AWS Costs for This Setup:**

| Resource | Quantity | Unit Cost | Monthly Cost |
|----------|----------|-----------|--------------|
| EKS Control Plane | 1 | $73/month | $73 |
| EC2 Instances (t3.medium) | 1-2 auto | $0.0416/hour | ~$30-60 |
| EBS Volumes (gp3) | ~50GB | $0.08/GB-month | $4 |
| NAT Gateway | 2 | $32.40/month | $65 |
| Application Load Balancer | 1 | $22.50/month | $23 |
| Data Transfer | ~100GB | $0.09/GB | $9 |
| **TOTAL** | | | **$204-234/month** |

**Cost Optimization Tips:**
- Use single NAT Gateway for dev ($33 savings)
- Use spot instances for worker nodes (60-70% discount)
- Enable cluster autoscaler to scale to zero overnight
- Use S3 instead of EBS where possible
- Delete test clusters promptly


## Trade-offs & Pitfalls

### Trade-offs

**Auto Mode vs Manual Node Groups:**

| Aspect | Auto Mode | Manual Node Groups |
|--------|-----------|-------------------|
| **Setup Complexity** | Simple (one flag) | Complex (instance types, ASGs) |
| **Cost** | Pay only when running | May pay for idle nodes |
| **Control** | AWS decides | You decide everything |
| **Scaling Speed** | 30-60 seconds | 1-3 minutes |
| **Maintenance** | Automatic | Manual patches |
| **Customization** | Limited | Full control |
| **Best For** | Dev/test, variable workloads | Production, predictable workloads |

**Terraform Modules vs Raw Resources:**

| Aspect | Modules | Raw Resources |
|--------|---------|---------------|
| **Code Length** | 20 lines | 600+ lines |
| **Flexibility** | Limited by module | Unlimited |
| **Maintenance** | Module author updates | You maintain |
| **Learning Curve** | Easy to use | Steep |
| **Best Practices** | Built-in | You implement |
| **Debugging** | Harder (abstraction) | Easier (explicit) |

### Common Pitfalls

**1. Forgetting to Delete Resources**


**Cost**: Forgot cluster for 2 months = $400+ bill

**Solution**:
```bash
terraform destroy  # Deletes ALL resources
```

Set AWS Budget alerts:
1. AWS Console → Billing → Budgets
2. Create budget: $50/month
3. Alert at 80% threshold

**2. Insufficient IAM Permissions**

**Problem**: `tws-cli-user` lacks EKS permissions.

**Error**:
```
Error: Cannot list resource nodes in API group
```

**Solution**: Grant necessary permissions or use IAM role with EKS access.

**Using Amazon Q for troubleshooting:**
```
q: "I created an EKS cluster tws-eks-cluster in us-west-2 and my user is not able to list nodes"
```

Amazon Q provides exact commands to fix IAM access!

**3. Terraform State Lock**

**Problem**: Running `terraform apply` from two terminals simultaneously.

**Error**:
```
Error: Error acquiring the state lock
Lock Info:
  ID:        abc123...
  Operation: OperationTypeApply
  Who:       user@hostname
```

**Solution**:
```bash
# Wait for other operation to complete, or
terraform force-unlock abc123
```

**4. Targeting Wrong Module**

**Problem**: Typo in module name.

```bash
terraform apply -target=module.ekss  # Typo: "ekss" not "eks"
```

**Error**:
```
Error: Module not found: module.ekss
```

**Solution**: Use tab completion or check `main.tf` for exact module name.

**5. Git Repository Not Updated**

**Problem**: Changed Helm values locally, ArgoCD shows old version.

**Cause**: Forgot to `git push`.

**ArgoCD syncs from Git, not your local files!**

**Solution**:
```bash
git add .
git commit -m "Update values"
git push origin main
```

Wait 3 minutes for ArgoCD to detect change, or click "Refresh" in UI.

**6. Node Not Scaling Down**

**Problem**: Deleted all pods, but node still running after 10 minutes.

**Cause**: Auto Mode has grace period before terminating nodes.

**Default**: Nodes persist for 10 minutes after becoming empty.

**Not a problem**: AWS will terminate eventually, or deploy a pod to reuse it.

**7. LoadBalancer Not Receiving Traffic**

**Problem**: Can access pods via port-forward, but not via LoadBalancer.

**Check Security Groups:**
```bash
aws ec2 describe-security-groups \
  --filters "Name=group-name,Values=*eks*" \
  --query 'SecurityGroups[*].[GroupId,GroupName,IpPermissions]'
```

Ensure ports 80/443 allowed from `0.0.0.0/0`.

**Check Ingress:**
```bash
kubectl describe ingress
```

Verify backend service endpoints are healthy.

**8. Resource Quotas Exceeded**

**Problem**: Hitting AWS service quotas.

**Error**:
```
Error creating EKS Cluster: LimitExceededException: 
Cannot exceed quota for EKS clusters per account per region: 10
```

**Solution**:
- Delete unused clusters: `terraform destroy` in other projects
- Request quota increase: AWS Console → Service Quotas → Amazon EKS

## Key Takeaways

1. **Infrastructure as Code Transforms Operations**: What takes hours manually takes minutes with Terraform
2. **EKS Auto Mode Eliminates Toil**: No more managing node groups, AMIs, or scaling policies
3. **Modules Enable Reuse**: 20 lines of module code replaces 600 lines of raw resources
4. **GitOps with ArgoCD**: Git becomes single source of truth for application state
5. **Helm Simplifies Kubernetes**: Templatized manifests reduce duplication across services
6. **Phase-by-Phase Deployment**: Deploy infrastructure in stages to handle dependencies
7. **Terraform State Is Critical**: Tracks what exists in AWS, enables idempotent operations
8. **Cost Management Required**: Set budgets, delete test resources, use spot instances
9. **Plug-and-Play Architecture**: Fork repository, change values, deploy ANY application
10. **Automation Over Manual**: Every manual step is a future mistake waiting to happen

**Production Checklist:**
- ✅ AWS credentials configured with least privilege
- ✅ Terraform remote state backend (S3 + DynamoDB)
- ✅ EKS cluster with Auto Mode enabled
- ✅ VPC with public/private subnets across AZs
- ✅ Ingress Controller with LoadBalancer
- ✅ ArgoCD with GitOps applications
- ✅ Helm charts for all microservices
- ✅ SSL certificates via cert-manager
- ✅ Monitoring and logging configured
- ✅ Cost budgets and alerts set up


## Practice Exercises

### Exercise 1: Deploy the Full Stack
**Objective**: Complete end-to-end deployment

**Steps:**
1. Clone repository
2. Configure AWS credentials
3. Run `terraform init`
4. Deploy VPC: `terraform apply -target=module.vpc`
5. Deploy EKS: `terraform apply -target=module.retail_app_eks`
6. Deploy platform services: `terraform apply`
7. Access ArgoCD and verify applications
8. Access retail store via LoadBalancer
9. Browse products and place test order

**Success criteria**: All 5 microservices running and accessible via web browser

### Exercise 2: Customize Application Configuration
**Objective**: Modify application behavior via Helm values

**Tasks:**
1. Change UI service replica count to 3
2. Update UI service resource limits
3. Add environment variable to orders service
4. Enable HPA for cart service
5. Commit and push changes
6. Verify ArgoCD syncs automatically

**Success criteria**: Changes reflected in cluster within 5 minutes

### Exercise 3: Implement Blue-Green Deployment
**Objective**: Deploy new version without downtime

**Scenario**: Update UI from v0.4.0 to v0.5.0

**Steps:**
1. Create new Helm release with v0.5.0
2. Deploy alongside v0.4.0 (both running)
3. Switch Ingress to point to v0.5.0
4. Verify no errors in logs
5. Delete v0.4.0 deployment

**Success criteria**: Zero-downtime update verified by continuous monitoring

### Exercise 4: Debug Auto Mode Scaling
**Objective**: Understand Auto Mode node provisioning

**Steps:**
1. Start with empty cluster (no nodes)
2. Deploy workload requesting 2 vCPU, 4GB RAM
3. Watch node creation: `watch kubectl get nodes`
4. Record time from pod pending to running
5. Delete workload
6. Observe node termination after grace period

**Success criteria**: Document scaling behavior with timestamps

### Exercise 5: Implement SSL with Custom Domain
**Objective**: Configure HTTPS with Let's Encrypt

**Prerequisites**: Own a domain name

**Steps:**
1. Install cert-manager via Terraform
2. Create ClusterIssuer for Let's Encrypt
3. Update Ingress with TLS configuration
4. Point domain DNS to LoadBalancer
5. Verify certificate issued
6. Access application via HTTPS

**Success criteria**: Valid SSL certificate on custom domain

### Exercise 6: Cost Optimization
**Objective**: Reduce monthly AWS bill

**Tasks:**
1. Calculate current costs using AWS Cost Explorer
2. Switch from 2 NAT Gateways to 1
3. Configure cluster autoscaler to scale to zero at night
4. Implement spot instances for worker nodes
5. Measure cost reduction after 1 week

**Success criteria**: Achieve 30%+ cost reduction

## Further Reading

**Terraform:**
- [Terraform AWS Provider Documentation](https://registry.terraform.io/providers/hashicorp/aws/latest/docs)
- [Terraform Modules Best Practices](https://www.terraform.io/docs/modules/index.html)
- [Terraform AWS VPC Module](https://registry.terraform.io/modules/terraform-aws-modules/vpc/aws/latest)
- [Terraform AWS EKS Module](https://registry.terraform.io/modules/terraform-aws-modules/eks/aws/latest)

**AWS EKS:**
- [EKS Auto Mode Documentation](https://docs.aws.amazon.com/eks/latest/userguide/auto-mode.html)
- [EKS Best Practices Guide](https://aws.github.io/aws-eks-best-practices/)
- [Karpenter Documentation](https://karpenter.sh/)

**Helm:**
- [Helm Official Documentation](https://helm.sh/docs/)
- [Helm Chart Best Practices](https://helm.sh/docs/chart_best_practices/)
- [Artifact Hub](https://artifacthub.io/) - Find Helm charts

**ArgoCD:**
- [ArgoCD with Helm](https://argo-cd.readthedocs.io/en/stable/user-guide/helm/)
- [GitOps Principles](https://www.weave.works/technologies/gitops/)

**Project Repository:**
- [Retail Store Sample App](https://github.com/aws-containers/retail-store-sample-app)
- Fork and customize for your own deployments

**Cost Management:**
- [AWS Cost Explorer](https://aws.amazon.com/aws-cost-management/aws-cost-explorer/)
- [AWS Budgets](https://aws.amazon.com/aws-cost-management/aws-budgets/)
- [EKS Cost Optimization](https://aws.amazon.com/blogs/containers/cost-optimization-for-kubernetes-on-aws/)

**Video Reference:**
- Original video timestamp: ~5:49:00 - 6:25:00 (Project deployment walkthrough)
- Instructor: Shubham Londhe (TrainWithShubham)
- Course: "ArgoCD In One Shot | Full CICD Pipeline | ArgoCD & GitHub Actions"

---

**Next Steps:**

Congratulations! You've deployed a production-grade application on AWS EKS using infrastructure as code, GitOps, and Auto Mode. You now have a reusable framework that can deploy ANY application by simply changing Helm values.

In the next chapters, we'll explore:
- **Chapter 30**: Best practices for production ArgoCD deployments
- **Chapter 31**: Advanced scaling and performance optimization
- **Chapter 32**: Final project and course wrap-up

