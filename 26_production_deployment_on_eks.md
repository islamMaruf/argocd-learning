# Chapter 27: Production Deployment on AWS EKS with HTTPS

> **Video Timestamps**: 04:23:32 - 05:04:40  
> **Key Topics**: AWS EKS, Production Setup, HTTPS/TLS, Ingress Controller, Certificate Manager, Domain Configuration

## Prerequisites

Before diving into this chapter, you should:
- Have an AWS account with billing enabled
- Understand basic AWS services (EC2, VPC, IAM)
- Have `aws-cli`, `eksctl`, `kubectl`, and `helm` installed locally
- Own a domain name (or be willing to purchase one)
- Have completed previous chapters on ArgoCD basics
- Understand Kubernetes fundamentals (Ingress, Services, Certificates)
- Have access to a DNS provider (GoDaddy, Route53, Cloudflare, etc.)

## Introduction


Production deployments require:
- **HTTPS/TLS encryption** for secure communication
- **Scalable infrastructure** that can handle load
- **High availability** across multiple availability zones
- **Professional domain names** instead of IP addresses
- **Proper certificate management** with automated renewal
- **Load balancing** for distributing traffic
- **Managed infrastructure** that reduces operational overhead

This chapter will guide you through deploying ArgoCD on **Amazon EKS (Elastic Kubernetes Service)**, configuring it with a custom domain, securing it with Let's Encrypt SSL certificates, and setting up Ingress for external access. By the end, you'll have a production-grade ArgoCD installation that's ready for enterprise use.

## Concept Overview

### Why AWS EKS for Production?

**Amazon Elastic Kubernetes Service (EKS)** is a managed Kubernetes service that simplifies running Kubernetes on AWS without needing to install and operate your own control plane. Key benefits:

**Control Plane Management**
- AWS manages the Kubernetes control plane (API server, etcd, scheduler)
- Automatic upgrades and patching
- Multi-AZ deployment for high availability
- You only manage worker nodes

**Integration with AWS Services**
- Native integration with IAM for authentication
- ALB/NLB integration for load balancing
- EBS/EFS for persistent storage
- CloudWatch for monitoring and logging

**Scalability**
- Auto-scaling groups for worker nodes
- Cluster autoscaler for dynamic scaling
- Support for thousands of nodes

**Security**
- OIDC provider for service account authentication
- VPC isolation
- Security group integration
- Encryption at rest and in transit

### Production Architecture Components

Our production deployment will consist of:

```
Internet → Route53/DNS → Load Balancer → Ingress Controller → ArgoCD Server
                                                             → ArgoCD UI
                                                             → ArgoCD API
```

**1. EKS Cluster**
- Managed Kubernetes control plane
- Worker nodes in multiple AZs
- OIDC provider for authentication

**2. Ingress Controller (Nginx)**
- Routes external traffic to internal services
- SSL/TLS termination
- Load balancing across pods

**3. Certificate Manager (cert-manager)**
- Automated SSL certificate provisioning
- Let's Encrypt integration
- Automatic certificate renewal

**4. DNS Configuration**
- Custom domain pointing to load balancer
- CNAME records for service routing

**5. ArgoCD Installation**
- Highly available deployment
- Redis for caching
- Multiple replicas for redundancy

### HTTPS/TLS in Production

**Why HTTPS is Non-Negotiable:**

1. **Data Encryption**: Prevents man-in-the-middle attacks
2. **Authentication**: Verifies server identity
3. **Trust**: Modern browsers require it
4. **Compliance**: Required by security standards (PCI DSS, HIPAA, SOC 2)
5. **SEO**: Search engines favor HTTPS sites
6. **OAuth/SSO**: Many identity providers require HTTPS callbacks


### Let's Encrypt Certificate Flow

```
1. Create ClusterIssuer → 2. Apply Ingress with TLS → 3. cert-manager detects
↓                                                                    ↓
6. Certificate Ready ← 5. Store in Secret ← 4. Request from Let's Encrypt
```

## Core Theory

### EKS Architecture Deep Dive

**Control Plane (AWS Managed)**
```
┌─────────────────────────────────────┐
│       AWS Managed Control Plane     │
│  ┌──────────┐  ┌──────────────┐    │
│  │ API      │  │ etcd         │    │
│  │ Server   │  │ (distributed)│    │
│  └──────────┘  └──────────────┘    │
│  ┌──────────┐  ┌──────────────┐    │
│  │Scheduler │  │ Controller   │    │
│  │          │  │ Manager      │    │
│  └──────────┘  └──────────────┘    │
└─────────────────────────────────────┘
           ↓ (API calls)
┌─────────────────────────────────────┐
│       Worker Nodes (You Manage)     │
│  ┌─────────┐  ┌─────────┐          │
│  │ Node 1  │  │ Node 2  │  ...     │
│  │ kubelet │  │ kubelet │          │
│  └─────────┘  └─────────┘          │
└─────────────────────────────────────┘
```

**Data Plane (Your Responsibility)**
- EC2 instances running as worker nodes
- Node groups for organizing workers
- Managed node groups (AWS handles updates)
- Self-managed nodes (full control)

### Ingress vs. Service Types

**Service Type: LoadBalancer**
```yaml
apiVersion: v1
kind: Service
metadata:
  name: argocd-server
spec:
  type: LoadBalancer  # Creates AWS ELB/ALB
  ports:
  - port: 80
```
**Drawback**: One LoadBalancer per service = expensive

**Ingress Resource**
```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: argocd-ingress
spec:
  rules:
  - host: argocd.example.com
    http:
      paths:
      - path: /
        backend:
          service:
            name: argocd-server
            port: 80
```
**Benefit**: Single LoadBalancer for multiple services = cost-effective

**How Ingress Works:**
```
External Request → AWS Load Balancer → Ingress Controller Pod → Service → ArgoCD Pod
```

The Ingress Controller (Nginx in our case) watches for Ingress resources and configures routing rules accordingly.

### Certificate Manager (cert-manager)

cert-manager is a Kubernetes add-on that automates certificate management:

**Components:**

1. **ClusterIssuer/Issuer**: Defines who can issue certificates
   - Let's Encrypt (free, automated)
   - Self-signed
   - CA (Certificate Authority)
   - Vault

2. **Certificate Resource**: Requests a certificate
   ```yaml
   apiVersion: cert-manager.io/v1
   kind: Certificate
   metadata:
     name: argocd-cert
   spec:
     secretName: argocd-tls
     issuerRef:
       name: letsencrypt-prod
       kind: ClusterIssuer
     dnsNames:
     - argocd.example.com
   ```

3. **Certificate Controller**: Watches Certificate resources and:
   - Generates private key
   - Creates CSR (Certificate Signing Request)
   - Submits to issuer (Let's Encrypt)
   - Stores certificate in Secret

4. **Challenge Solver**: Proves domain ownership
   - HTTP-01: Places file at `http://domain/.well-known/acme-challenge/`
   - DNS-01: Creates TXT record

### Let's Encrypt Rate Limits

**Production vs. Staging:**

Let's Encrypt has strict rate limits:
- **Certificates per domain**: 50/week
- **Failed validations**: 5/hour
- **Duplicate certificates**: 5/week

**Best Practice**: Test with Let's Encrypt staging first:
```yaml
server: https://acme-staging-v02.api.letsencrypt.org/directory  # Staging
# server: https://acme-v02.api.letsencrypt.org/directory        # Production
```

Staging certificates won't be trusted by browsers but won't count against rate limits.

### DNS Propagation

After creating DNS records, changes take time to propagate:
- **TTL (Time To Live)**: How long DNS servers cache the record
- **Propagation Time**: 5 minutes to 48 hours (typically 15-30 minutes)
- **Check propagation**: `nslookup argocd.example.com` or `dig argocd.example.com`

## Step-by-Step Walkthrough

### Step 1: Install Required Tools

**AWS CLI:**
```bash
# macOS
brew install awscli

# Linux
curl "https://awscli.amazonaws.com/awscli-exe-linux-x86_64.zip" -o "awscliv2.zip"
unzip awscliv2.zip
sudo ./aws/install

# Verify
aws --version
```

**eksctl (EKS CLI):**
```bash
# macOS
brew tap weaveworks/tap
brew install weaveworks/tap/eksctl

# Linux
curl --silent --location "https://github.com/weaveworks/eksctl/releases/latest/download/eksctl_$(uname -s)_amd64.tar.gz" | tar xz -C /tmp
sudo mv /tmp/eksctl /usr/local/bin

# Verify
eksctl version
```

**kubectl:**
```bash
# macOS
brew install kubectl

# Linux
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl

# Verify
kubectl version --client
```

**Helm:**
```bash
# macOS
brew install helm

# Linux
curl https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3 | bash

# Verify
helm version
```

### Step 2: Configure AWS Credentials

Create an IAM user with Administrator access (for this tutorial):

1. Go to AWS Console → IAM → Users → Create User
2. User name: `eks-admin`
3. Attach policy: `AdministratorAccess` (for full EKS creation permissions)
4. Create user
5. Security credentials → Create access key → CLI → Create
6. Download credentials

**Configure AWS CLI:**
```bash
aws configure
# AWS Access Key ID: [your-access-key]
# AWS Secret Access Key: [your-secret-key]
# Default region name: us-west-2
# Default output format: json
```

**Verify configuration:**
```bash
aws sts get-caller-identity
```

Expected output:
```json
{
    "UserId": "AIDASAMPLEUSERID",
    "Account": "123456789012",
    "Arn": "arn:aws:iam::123456789012:user/eks-admin"
}
```

### Step 3: Create EKS Cluster

**Create cluster with eksctl:**

```bash
eksctl create cluster \
  --name argocd-cluster \
  --region us-west-2 \
  --nodegroup-name standard-workers \
  --node-type t3.medium \
  --nodes 2 \
  --nodes-min 2 \
  --nodes-max 3 \
  --managed
```

**What this command does:**
- **--name**: Cluster name (argocd-cluster)
- **--region**: AWS region (us-west-2)
- **--nodegroup-name**: Name for worker node group
- **--node-type**: EC2 instance type (t3.medium = 2 vCPU, 4GB RAM)
- **--nodes**: Initial node count (2)
- **--nodes-min/max**: Auto-scaling boundaries
- **--managed**: Uses AWS managed node groups (recommended)

**Creation time**: ~12-15 minutes

During creation, eksctl:
1. Creates VPC with subnets across 2-3 AZs
2. Sets up security groups
3. Creates IAM roles for cluster and nodes
4. Provisions EKS control plane
5. Launches worker nodes
6. Configures kubectl context


**Monitor progress:**
```bash
# Watch CloudFormation stacks
aws cloudformation list-stacks --region us-west-2 --stack-status-filter CREATE_IN_PROGRESS

# Or just wait for eksctl to complete
```

**Verify cluster creation:**
```bash
eksctl get cluster --region us-west-2
```

Output:
```
NAME              REGION      EKSCTL CREATED
argocd-cluster    us-west-2   True
```

### Step 4: Configure kubectl Context

After cluster creation, eksctl automatically configures kubectl. Verify:

```bash
# Update kubeconfig (if needed)
aws eks update-kubeconfig --region us-west-2 --name argocd-cluster

# Verify context
kubectl config current-context
# Output: arn:aws:eks:us-west-2:123456789012:cluster/argocd-cluster

# Check nodes
kubectl get nodes
```

Expected output:
```
NAME                                         STATUS   ROLES    AGE   VERSION
ip-192-168-1-100.us-west-2.compute.internal  Ready    <none>   2m    v1.27.0
ip-192-168-2-100.us-west-2.compute.internal  Ready    <none>   2m    v1.27.0
```

You should see 2 nodes in Ready state.

### Step 5: Associate OIDC Provider

OIDC allows Kubernetes service accounts to assume IAM roles (needed for some integrations):

```bash
eksctl utils associate-iam-oidc-provider \
  --cluster argocd-cluster \
  --region us-west-2 \
  --approve
```

Output:
```
[ℹ]  will create IAM Open ID Connect provider for cluster "argocd-cluster"
[✔]  created IAM Open ID Connect provider for cluster "argocd-cluster"
```

### Step 6: Create Additional Node Group (Optional)

If you need more capacity:

```bash
eksctl create nodegroup \
  --cluster argocd-cluster \
  --region us-west-2 \
  --name extra-nodes \
  --node-type t3.medium \
  --nodes 2 \
  --node-volume-size 20
```

This creates 2 additional nodes with 20GB disk each. Wait for completion (~5 minutes).

### Step 7: Install ArgoCD

**Create namespace:**
```bash
kubectl create namespace argocd
```

**Install ArgoCD:**

**Option 1: Manifest installation (shown in video)**
```bash
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

**Option 2: Helm installation (recommended)**
```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update
helm install argocd argo/argo-cd --namespace argocd --create-namespace
```

**Wait for pods to be ready:**
```bash
kubectl wait --for=condition=Ready pods --all -n argocd --timeout=300s
```

**Verify installation:**
```bash
kubectl get pods -n argocd
```

Expected output (all Running):
```
NAME                                  READY   STATUS    RESTARTS   AGE
argocd-application-controller-0       1/1     Running   0          2m
argocd-applicationset-controller-...  1/1     Running   0          2m
argocd-dex-server-...                 1/1     Running   0          2m
argocd-notifications-controller-...   1/1     Running   0          2m
argocd-redis-...                      1/1     Running   0          2m
argocd-repo-server-...                1/1     Running   0          2m
argocd-server-...                     1/1     Running   0          2m
```


### Step 8: Install Nginx Ingress Controller

```bash
# Add Helm repository
helm repo add ingress-nginx https://kubernetes.github.io/ingress-nginx
helm repo update

# Install with SSL passthrough enabled
helm install ingress-controller ingress-nginx/ingress-nginx \
  --namespace ingress-nginx \
  --create-namespace \
  --set controller.service.type=LoadBalancer \
  --set controller.extraArgs.enable-ssl-passthrough=true
```

**What this installs:**
- Nginx Ingress Controller deployment
- Service of type LoadBalancer (creates AWS ELB)
- ConfigMaps for configuration

**Wait for LoadBalancer to be provisioned:**
```bash
kubectl get svc -n ingress-nginx --watch
```

Wait until `EXTERNAL-IP` shows an AWS hostname (not `<pending>`):
```
NAME                                 TYPE           EXTERNAL-IP
ingress-nginx-controller             LoadBalancer   a1b2c3...us-west-2.elb.amazonaws.com
```

This AWS ELB (Elastic Load Balancer) is your entry point. Copy this hostname - you'll need it for DNS configuration.

### Step 9: Install cert-manager

cert-manager automates certificate management:

```bash
# Install cert-manager CRDs
kubectl apply -f https://github.com/cert-manager/cert-manager/releases/download/v1.13.0/cert-manager.crds.yaml

# Install cert-manager
helm repo add jetstack https://charts.jetstack.io
helm repo update

helm install cert-manager jetstack/cert-manager \
  --namespace cert-manager \
  --create-namespace \
  --version v1.13.0
```

**Wait for pods:**
```bash
kubectl wait --for=condition=Ready pods --all -n cert-manager --timeout=300s
```

**Verify installation:**
```bash
kubectl get pods -n cert-manager
```

Expected output:
```
NAME                                     READY   STATUS    RESTARTS   AGE
cert-manager-...                         1/1     Running   0          1m
cert-manager-cainjector-...              1/1     Running   0          1m
cert-manager-webhook-...                 1/1     Running   0          1m
```

### Step 10: Create Let's Encrypt ClusterIssuer

Create a file `letsencrypt-prod.yaml`:

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-prod
spec:
  acme:
    # Let's Encrypt production server
    server: https://acme-v02.api.letsencrypt.org/directory
    
    # Your email (for expiration notifications)
    email: your-email@example.com  # CHANGE THIS
    
    # Secret to store ACME account private key
    privateKeySecretRef:
      name: letsencrypt-prod
    
    # HTTP-01 challenge solver
    solvers:
    - http01:
        ingress:
          class: nginx
```


**Apply the ClusterIssuer:**
```bash
kubectl apply -f letsencrypt-prod.yaml
```

**Verify:**
```bash
kubectl get clusterissuer
```

Output:
```
NAME               READY   AGE
letsencrypt-prod   True    30s
```

**Optional: Create staging issuer for testing:**

```yaml
apiVersion: cert-manager.io/v1
kind: ClusterIssuer
metadata:
  name: letsencrypt-staging
spec:
  acme:
    server: https://acme-staging-v02.api.letsencrypt.org/directory
    email: your-email@example.com
    privateKeySecretRef:
      name: letsencrypt-staging
    solvers:
    - http01:
        ingress:
          class: nginx
```

### Step 11: Configure DNS

Get your LoadBalancer hostname:

```bash
kubectl get svc -n ingress-nginx ingress-nginx-controller -o jsonpath='{.status.loadBalancer.ingress[0].hostname}'
```

Copy the output (e.g., `a1b2c3...us-west-2.elb.amazonaws.com`)

**Configure DNS in your domain provider (GoDaddy, Route53, etc.):**

1. Log into your domain provider
2. Navigate to DNS Management
3. Add a CNAME record:
   - **Type**: CNAME
   - **Name**: `argocd` (or whatever subdomain you want)
   - **Value**: `a1b2c3...us-west-2.elb.amazonaws.com` (your LoadBalancer hostname)
   - **TTL**: 600 (10 minutes)

**Example for Route53:**
```bash
# Create Route53 hosted zone record
aws route53 change-resource-record-sets \
  --hosted-zone-id Z1234567890ABC \
  --change-batch '{
    "Changes": [{
      "Action": "CREATE",
      "ResourceRecordSet": {
        "Name": "argocd.example.com",
        "Type": "CNAME",
        "TTL": 600,
        "ResourceRecords": [{"Value": "a1b2c3...us-west-2.elb.amazonaws.com"}]
      }
    }]
  }'
```

**Wait for DNS propagation:**
```bash
# Check DNS resolution
nslookup argocd.example.com

# Or use dig
dig argocd.example.com
```

Repeat until you see the CNAME pointing to your LoadBalancer. This can take 5-30 minutes depending on TTL and DNS provider.

### Step 12: Create ArgoCD Ingress with TLS

Create `argocd-ingress.yaml`:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: argocd-server-ingress
  namespace: argocd
  annotations:
    # Use Nginx ingress controller
    kubernetes.io/ingress.class: nginx
    
    # Enable SSL passthrough (ArgoCD handles TLS)
    nginx.ingress.kubernetes.io/ssl-passthrough: "true"
    
    # Backend protocol (ArgoCD uses HTTPS)
    nginx.ingress.kubernetes.io/backend-protocol: "HTTPS"
    
    # Certificate issuer
    cert-manager.io/cluster-issuer: letsencrypt-prod
spec:
  # Enable TLS
  tls:
  - hosts:
    - argocd.example.com  # CHANGE THIS to your domain
    secretName: argocd-server-tls
  
  rules:
  - host: argocd.example.com  # CHANGE THIS to your domain
    http:
      paths:
      - path: /
        pathType: Prefix
        backend:
          service:
            name: argocd-server
            port:
              number: 443
```

**Important**: Replace `argocd.example.com` with your actual domain (e.g., `argocd.trainwithshubham.com`).

**Apply the Ingress:**
```bash
kubectl apply -f argocd-ingress.yaml
```

### Step 13: Verify Certificate Issuance

cert-manager will automatically request a certificate from Let's Encrypt:

```bash
# Watch certificate creation
kubectl get certificate -n argocd --watch
```

Initial status:
```
NAME                READY   SECRET              AGE
argocd-server-tls   False   argocd-server-tls   10s
```

After 1-2 minutes:
```
NAME                READY   SECRET              AGE
argocd-server-tls   True    argocd-server-tls   2m
```

**Check certificate details:**
```bash
kubectl describe certificate argocd-server-tls -n argocd
```

Look for:
```
Events:
  Type    Reason     Age   Message
  ----    ------     ----  -------
  Normal  Issuing    2m    Issuing certificate as Secret does not exist
  Normal  Generated  2m    Stored new private key in Secret
  Normal  Requested  2m    Created new CertificateRequest
  Normal  Issued     1m    Certificate issued successfully
```

**Troubleshooting certificate issues:**
```bash
# Check CertificateRequest
kubectl get certificaterequest -n argocd

# Check Order (Let's Encrypt order)
kubectl get order -n argocd

# Check Challenge (domain validation)
kubectl get challenge -n argocd

# View detailed logs
kubectl describe challenge -n argocd
```

### Step 14: Access ArgoCD via HTTPS

**Get initial admin password:**
```bash
kubectl get secret argocd-initial-admin-secret -n argocd -o jsonpath='{.data.password}' | base64 -d
```

Copy the password.

**Access ArgoCD:**

Open browser and navigate to: `https://argocd.example.com`

You should see:
- 🔒 **Secure connection** (padlock icon in browser)
- Valid SSL certificate from Let's Encrypt
- ArgoCD login page

**Login:**
- Username: `admin`
- Password: [paste the password from above]


**Change admin password:**
```bash
argocd login argocd.example.com
argocd account update-password
```

### Step 15: Verify EKS Resources in AWS Console

**Check EKS Cluster:**
1. Go to AWS Console → EKS
2. Select your region (us-west-2)
3. See your cluster: `argocd-cluster`
4. Check node groups, networking, logging

**Check EC2 Instances:**
1. AWS Console → EC2 → Instances
2. Filter by: `eks:cluster-name: argocd-cluster`
3. See your worker nodes running

**Check Load Balancers:**
1. AWS Console → EC2 → Load Balancers
2. Find the ELB created by ingress-nginx
3. Check health checks, listeners, target groups

**Estimated Costs:**
- **EKS Control Plane**: $0.10/hour (~$73/month)
- **t3.medium instances** (2 nodes): $0.0416/hour each (~$60/month)
- **ELB**: $0.025/hour + data transfer (~$20/month)
- **Total**: ~$150-200/month

**Cost optimization tips:**
- Use Spot instances for non-production
- Scale down to 1 node for dev environments
- Delete cluster when not in use: `eksctl delete cluster --name argocd-cluster --region us-west-2`

## Practical Examples

### Example 1: Deploy Sample Application

Now that ArgoCD is running on EKS, deploy an application:

**Create application via UI:**
1. Login to https://argocd.example.com
2. Click "New App"
3. Application Name: `guestbook`
4. Project: `default`
5. Sync Policy: `Automatic`
6. Repository URL: `https://github.com/argoproj/argocd-example-apps`
7. Path: `guestbook`
8. Cluster URL: `https://kubernetes.default.svc`
9. Namespace: `default`
10. Click "Create"

Watch the application sync and deploy to your EKS cluster.

### Example 2: Multi-Environment Setup

Create separate namespaces for different environments:

```bash
kubectl create namespace dev
kubectl create namespace staging
kubectl create namespace prod
```

Deploy the same app to different environments:

```yaml
# dev-app.yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: myapp-dev
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/myorg/myapp
    targetRevision: develop
    path: manifests
  destination:
    server: https://kubernetes.default.svc
    namespace: dev
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

### Example 3: Add External Cluster

Add another Kubernetes cluster to manage from this ArgoCD:

```bash
# Get kubeconfig for second cluster
aws eks update-kubeconfig --name other-cluster --region us-east-1

# Add to ArgoCD
argocd cluster add arn:aws:eks:us-east-1:123456789012:cluster/other-cluster
```

Now you can deploy applications to multiple clusters from one ArgoCD instance.

### Example 4: Backup ArgoCD

Create backup of ArgoCD configuration:

```bash
# Backup all ArgoCD resources
kubectl get applications -n argocd -o yaml > argocd-apps-backup.yaml
kubectl get projects -n argocd -o yaml > argocd-projects-backup.yaml
kubectl get configmap argocd-cm -n argocd -o yaml > argocd-config-backup.yaml
kubectl get secret -n argocd -o yaml > argocd-secrets-backup.yaml
```

Store these in a private Git repository.

### Example 5: Scale ArgoCD

Increase ArgoCD replicas for high availability:

```bash
kubectl scale deployment argocd-server -n argocd --replicas=3
kubectl scale deployment argocd-repo-server -n argocd --replicas=3
kubectl scale statefulset argocd-application-controller -n argocd --replicas=3
```

This ensures ArgoCD remains available if a pod or node fails.

## Deep Dive

### EKS Networking Architecture

**VPC Structure:**
```
VPC (10.0.0.0/16)
├── Public Subnet 1 (10.0.1.0/24) - AZ us-west-2a
│   ├── NAT Gateway
│   └── Internet Gateway attachment
├── Public Subnet 2 (10.0.2.0/24) - AZ us-west-2b
│   └── NAT Gateway
├── Private Subnet 1 (10.0.10.0/24) - AZ us-west-2a
│   └── Worker Nodes
└── Private Subnet 2 (10.0.20.0/24) - AZ us-west-2b
    └── Worker Nodes
```

**Traffic Flow:**
```
Internet → Internet Gateway → ALB/NLB (Public Subnet) 
→ Ingress Controller (Private Subnet) → ArgoCD Service → ArgoCD Pods
```

Worker nodes in private subnets access internet via NAT Gateway for pulling images, etc.

### Certificate Renewal Process

Let's Encrypt certificates are valid for 90 days. cert-manager automatically renews them:

**Renewal Timeline:**
- Day 1: Certificate issued
- Day 60: cert-manager begins renewal attempts
- Day 75: More aggressive renewal attempts
- Day 85: Critical renewal period
- Day 90: Certificate expires (if not renewed)

**Renewal Process:**
1. cert-manager checks certificate expiration daily
2. 30 days before expiry, creates new CertificateRequest
3. Performs domain validation (HTTP-01 or DNS-01 challenge)
4. Requests new certificate from Let's Encrypt
5. Stores new certificate in Secret
6. Kubernetes automatically reloads the certificate

**Monitor renewal:**
```bash
kubectl get certificate -n argocd -o wide
kubectl describe certificate argocd-server-tls -n argocd
```

### Ingress Controller Deep Dive

**Nginx Ingress Controller Architecture:**

```
┌─────────────────────────────────────────┐
│          AWS Load Balancer              │
│  (Created by Service type=LoadBalancer) │
└────────────────┬────────────────────────┘
                 │
        ┌────────▼────────┐
        │  Ingress        │
        │  Controller     │
        │  (Nginx Pod)    │
        └────────┬────────┘
                 │
    ┌────────────┴────────────┐
    │                         │
┌───▼────┐            ┌──────▼─────┐
│ArgoCD  │            │ Other      │
│Service │            │ Services   │
└───┬────┘            └──────┬─────┘
    │                        │
┌───▼────┐            ┌──────▼─────┐
│ArgoCD  │            │ Other      │
│Pods    │            │ Pods       │
└────────┘            └────────────┘
```

**How Nginx routes traffic:**

1. **Watch Ingress Resources**: Controller watches for Ingress objects
2. **Generate Nginx Config**: Converts Ingress rules to nginx.conf
3. **Reload Nginx**: Applies new configuration
4. **Route Requests**: Matches Host header to rules, proxies to backend Service

**Example nginx.conf snippet generated:**
```nginx
server {
    listen 443 ssl;
    server_name argocd.example.com;
    
    ssl_certificate /etc/ingress-controller/ssl/argocd-server-tls.crt;
    ssl_certificate_key /etc/ingress-controller/ssl/argocd-server-tls.key;
    
    location / {
        proxy_pass https://argocd-server.argocd.svc.cluster.local:443;
        proxy_set_header Host $host;
        proxy_set_header X-Real-IP $remote_addr;
    }
}
```

### ArgoCD High Availability on EKS

**Components for HA:**

1. **Multiple Replicas:**
   ```bash
   # API Server
   kubectl scale deployment argocd-server -n argocd --replicas=3
   
   # Repository Server
   kubectl scale deployment argocd-repo-server -n argocd --replicas=3
   
   # Application Controller (StatefulSet)
   # Only 1 active, others standby with leader election
   ```

2. **Redis Sentinel** (for shared state):
   ```yaml
   apiVersion: v1
   kind: ConfigMap
   metadata:
     name: argocd-redis-ha-configmap
   data:
     redis.conf: |
       sentinel monitor mymaster redis-ha-server 6379 2
       sentinel down-after-milliseconds mymaster 5000
   ```

3. **Pod Disruption Budgets:**
   ```yaml
   apiVersion: policy/v1
   kind: PodDisruptionBudget
   metadata:
     name: argocd-server-pdb
   spec:
     minAvailable: 2
     selector:
       matchLabels:
         app.kubernetes.io/name: argocd-server
   ```

4. **Node Affinity** (spread across AZs):
   ```yaml
   affinity:
     podAntiAffinity:
       requiredDuringSchedulingIgnoredDuringExecution:
       - labelSelector:
           matchExpressions:
           - key: app.kubernetes.io/name
             operator: In
             values:
             - argocd-server
         topologyKey: topology.kubernetes.io/zone
   ```

### EKS Cost Optimization

**1. Use Spot Instances:**
```bash
eksctl create nodegroup \
  --cluster argocd-cluster \
  --spot \
  --instance-types t3.medium,t3a.medium \
  --nodes 2 \
  --nodes-min 2 \
  --nodes-max 5
```

Savings: Up to 90% off On-Demand pricing

**2. Cluster Autoscaler:**
```bash
# Install cluster autoscaler
kubectl apply -f https://raw.githubusercontent.com/kubernetes/autoscaler/master/cluster-autoscaler/cloudprovider/aws/examples/cluster-autoscaler-autodiscover.yaml

# Annotate deployment
kubectl annotate deployment cluster-autoscaler \
  -n kube-system \
  cluster-autoscaler.kubernetes.io/safe-to-evict="false"
```

Automatically scales nodes based on pod resource requests.

**3. Fargate for Serverless:**
```bash
eksctl create fargateprofile \
  --cluster argocd-cluster \
  --name argocd-profile \
  --namespace argocd
```

Pay only for pod resources, no idle node costs.

**4. Reserved Instances:**

For long-running production clusters, purchase 1-year or 3-year Reserved Instances for significant savings (40-60%).

## Trade-offs & Pitfalls

### Trade-offs

**1. EKS vs. Self-Managed Kubernetes**

**EKS Advantages:**
- ✅ Managed control plane (no maintenance)
- ✅ Automatic upgrades
- ✅ AWS integration (IAM, VPC, EBS)
- ✅ Multi-AZ high availability
- ✅ Security patches handled by AWS

**EKS Disadvantages:**
- ❌ Control plane costs ($73/month)
- ❌ Less control over control plane
- ❌ AWS vendor lock-in
- ❌ Limited customization options

**2. Managed vs. Self-Managed Nodes**

**Managed Node Groups:**
- ✅ Automated updates
- ✅ Simplified node lifecycle
- ✅ Automatic AMI upgrades
- ❌ Less customization
- ❌ Cannot use custom AMIs

**Self-Managed Nodes:**
- ✅ Full customization
- ✅ Custom AMIs
- ✅ Lower costs (can use Spot)
- ❌ Manual updates required
- ❌ More operational overhead

**3. cert-manager vs. AWS Certificate Manager (ACM)**

**cert-manager:**
- ✅ Works with any Kubernetes
- ✅ Free (Let's Encrypt)
- ✅ Automatic renewal
- ❌ 90-day validity (vs. ACM's 1 year)
- ❌ Rate limits

**ACM:**
- ✅ AWS integrated
- ✅ Free for AWS services
- ✅ Longer validity
- ❌ Only works with ALB/CLB
- ❌ AWS locked

**4. Public vs. Private EKS API**

**Public API:**
- ✅ Easy to access from anywhere
- ✅ Simple kubectl usage
- ❌ Security risk if not restricted
- ❌ Exposed to internet

**Private API:**
- ✅ More secure
- ✅ Not exposed to internet
- ❌ Requires VPN or bastion host
- ❌ More complex setup

### Common Pitfalls

**1. Forgetting to Delete Cluster**

❌ **Mistake**: Creating EKS cluster and forgetting to delete it

```bash
# Left running for 2 months
# Cost: $150/month × 2 = $300
```

✅ **Solution**: Set billing alerts, use auto-shutdown for dev clusters

```bash
# Delete cluster when done
eksctl delete cluster --name argocd-cluster --region us-west-2
```

**2. DNS Propagation Not Complete**

❌ **Mistake**: Applying Ingress immediately after DNS change

```
Error: Failed to verify ownership of domain
```

✅ **Solution**: Wait for DNS propagation, verify with nslookup

```bash
# Check DNS resolution
nslookup argocd.example.com

# Wait if still showing old values
sleep 300  # 5 minutes
```

**3. Wrong ClusterIssuer in Ingress**

❌ **Mistake**: Typo in annotation

```yaml
cert-manager.io/cluster-issuer: letsencrypt-prod  # Correct
cert-manager.io/cluster-issuer: lets-encrypt-prod  # Wrong - typo
```

**Result**: Certificate never issued, Ingress doesn't get TLS

✅ **Solution**: Double-check ClusterIssuer name matches exactly

```bash
kubectl get clusterissuer  # Verify name
```

**4. Insufficient IAM Permissions**

❌ **Mistake**: IAM user doesn't have EKS permissions

```
Error: User is not authorized to perform: eks:CreateCluster
```

✅ **Solution**: Attach proper policies or use AdministratorAccess for setup

**5. Node Group in Wrong Subnets**

❌ **Mistake**: Nodes in public subnets (security risk)

✅ **Solution**: Always use private subnets for worker nodes

```bash
eksctl create cluster --vpc-private-subnets=subnet-xxx,subnet-yyy
```

**6. Let's Encrypt Rate Limit Hit**

❌ **Mistake**: Testing with production issuer, hitting rate limits

```
Error: too many certificates already issued for: example.com
```

✅ **Solution**: Use staging issuer for testing

```yaml
cert-manager.io/cluster-issuer: letsencrypt-staging  # For testing
```

**7. LoadBalancer Service Type Overuse**

❌ **Mistake**: Creating LoadBalancer Service for every application

```yaml
# Bad: 10 apps = 10 LoadBalancers = $250/month
kind: Service
type: LoadBalancer
```

✅ **Solution**: Use Ingress with one LoadBalancer

```yaml
# Good: 10 apps = 1 LoadBalancer = $25/month + Ingress overhead
kind: Ingress
```

**8. Not Setting Resource Requests/Limits**

❌ **Mistake**: Pods without resource specifications

**Result**: Cluster autoscaler can't make scaling decisions, OOM kills

✅ **Solution**: Always set resources

```yaml
resources:
  requests:
    memory: "256Mi"
    cpu: "100m"
  limits:
    memory: "512Mi"
    cpu: "200m"
```

## Mental Models & Analogies

### The Corporate Office Building Model

Think of EKS as a **corporate office building**:

- **AWS (Building Management)**: Owns and maintains the building, handles elevators (control plane), security systems, utilities
- **You (Tenant Company)**: Rent office space (worker nodes), arrange furniture (deploy apps), hire employees (pods)
- **Control Plane**: Building infrastructure you don't maintain
- **Worker Nodes**: Your office floors where your team works
- **Ingress Controller**: Reception desk that routes visitors to correct departments
- **Load Balancer**: Main building entrance that distributes people across multiple elevators

You focus on your business (applications) while building management (AWS) handles infrastructure.

### The Restaurant Analogy

EKS deployment is like running a **restaurant with delivery**:

- **EKS Cluster**: The restaurant kitchen
- **Worker Nodes**: Cooking stations
- **ArgoCD**: Head chef managing recipes and orders
- **Ingress Controller**: Delivery dispatch coordinating drivers
- **Load Balancer**: Restaurant entrance where customers arrive
- **cert-manager**: Health inspector ensuring food safety (security certificates)
- **DNS**: Restaurant address in phone book
- **HTTPS**: Tamper-proof delivery bags

Customers (users) place orders online (HTTPS) → dispatch routes to kitchen → chef prepares meal → secure delivery to customer.

### The Airport Security Model

HTTPS certificate process is like **airport security**:

- **Domain**: Your passport identity
- **Let's Encrypt**: Passport issuing office
- **ClusterIssuer**: Authorization to apply for passport
- **cert-manager**: Passport application agent
- **HTTP-01 Challenge**: Identity verification (showing utility bill)
- **Certificate**: Issued passport
- **90-day validity**: Passport expiration requiring renewal
- **Browser padlock**: Security checkpoint approval

Every 90 days, you "renew your passport" automatically through cert-manager.

## Troubleshooting Guide

### Issue 1: eksctl Cluster Creation Hangs

**Symptoms:**
- `eksctl create cluster` runs for over 20 minutes
- CloudFormation stack stuck in CREATE_IN_PROGRESS

**Diagnosis:**
```bash
# Check CloudFormation events
aws cloudformation describe-stack-events \
  --stack-name eksctl-argocd-cluster-cluster \
  --region us-west-2 \
  --max-items 10
```

**Common Causes:**
1. IAM permission issues
2. VPC CIDR conflicts
3. Insufficient EC2 capacity in AZ
4. Service quota limits reached

**Solution:**

**For IAM issues:**
```bash
# Ensure user has proper permissions
aws iam attach-user-policy \
  --user-name eks-admin \
  --policy-arn arn:aws:iam::aws:policy/AdministratorAccess
```

**For capacity issues:**
```bash
# Try different AZs or instance types
eksctl create cluster \
  --zones us-west-2a,us-west-2b \  # Specify different AZs
  --node-type t3.small              # Try different instance type
```

**For stuck creation:**
```bash
# Delete and retry
eksctl delete cluster --name argocd-cluster --wait
```

### Issue 2: Certificate Stuck in Pending State

**Symptoms:**
- `kubectl get certificate` shows `READY: False`
- Certificate never transitions to Ready
- Ingress without TLS

**Diagnosis:**
```bash
# Check certificate status
kubectl describe certificate argocd-server-tls -n argocd

# Check CertificateRequest
kubectl get certificaterequest -n argocd

# Check Order
kubectl describe order -n argocd

# Check Challenge
kubectl describe challenge -n argocd
```

**Common Causes:**

1. **DNS not propagated**: Let's Encrypt can't reach your domain
   ```
   Error: DNS record not found
   ```
   
   **Solution**: Wait for DNS propagation (up to 48 hours, typically 15-30 min)
   ```bash
   nslookup argocd.example.com  # Verify DNS works
   ```

2. **Firewall blocking HTTP challenge**:
   ```
   Error: Connection refused on port 80
   ```
   
   **Solution**: Ensure port 80 is open for HTTP-01 challenge
   ```bash
   # Check security groups allow port 80
   ```

3. **Wrong ClusterIssuer**:
   ```
   Error: ClusterIssuer 'letsencrypt-prod' not found
   ```
   
   **Solution**: Verify ClusterIssuer exists
   ```bash
   kubectl get clusterissuer
   kubectl describe clusterissuer letsencrypt-prod
   ```

4. **Rate limit exceeded**:
   ```
   Error: too many certificates already issued
   ```
   
   **Solution**: Wait 7 days or use different subdomain
   ```bash
   # Use staging for testing
   cert-manager.io/cluster-issuer: letsencrypt-staging
   ```

### Issue 3: Ingress Returns 503 Service Unavailable

**Symptoms:**
- Browser shows "503 Service Unavailable"
- curl returns 503
- DNS resolves correctly

**Diagnosis:**
```bash
# Check Ingress
kubectl describe ingress argocd-server-ingress -n argocd

# Check backend service
kubectl get svc argocd-server -n argocd

# Check endpoints
kubectl get endpoints argocd-server -n argocd

# Check pods
kubectl get pods -n argocd
```

**Common Causes:**

1. **ArgoCD pods not ready**:
   ```bash
   NAME                    READY   STATUS
   argocd-server-...       0/1     CrashLoopBackOff
   ```
   
   **Solution**: Check pod logs
   ```bash
   kubectl logs -n argocd deployment/argocd-server
   ```

2. **Service selector mismatch**:
   ```yaml
   # Service selector doesn't match pod labels
   ```
   
   **Solution**: Verify selector matches pod labels
   ```bash
   kubectl get svc argocd-server -n argocd -o yaml | grep selector
   kubectl get pods -n argocd --show-labels
   ```

3. **Backend protocol mismatch**:
   ```yaml
   # Ingress trying HTTP to HTTPS backend
   ```
   
   **Solution**: Add annotation
   ```yaml
   nginx.ingress.kubernetes.io/backend-protocol: "HTTPS"
   ```

### Issue 4: LoadBalancer Stuck in Pending

**Symptoms:**
- `kubectl get svc` shows `<pending>` for EXTERNAL-IP
- Ingress controller service never gets IP
- Waited over 10 minutes

**Diagnosis:**
```bash
kubectl describe svc ingress-nginx-controller -n ingress-nginx
```

**Common Causes:**

1. **Service quota exceeded**: Account limit for ELBs reached
   
   **Solution**: Request quota increase or delete unused ELBs
   ```bash
   aws elbv2 describe-load-balancers --region us-west-2
   ```

2. **VPC CIDR full**: No available IPs
   
   **Solution**: Use larger CIDR or create new cluster with bigger VPC

3. **Insufficient IAM permissions**: Node can't create ELB
   
   **Solution**: Verify node IAM role has `elasticloadbalancing:*` permissions

### Issue 5: HTTPS Works, But Browser Shows "Not Secure"

**Symptoms:**
- HTTPS connection established
- Browser shows warning: "Your connection is not private"
- Certificate error in browser

**Diagnosis:**
```bash
# Check certificate
openssl s_client -connect argocd.example.com:443 -servername argocd.example.com

# Verify certificate details
kubectl get secret argocd-server-tls -n argocd -o yaml
```

**Common Causes:**

1. **Using staging certificate**: Let's Encrypt staging certs aren't trusted
   
   **Solution**: Switch to production issuer
   ```yaml
   cert-manager.io/cluster-issuer: letsencrypt-prod  # Not staging
   ```
   
   Delete old certificate and recreate:
   ```bash
   kubectl delete certificate argocd-server-tls -n argocd
   kubectl delete secret argocd-server-tls -n argocd
   kubectl delete ingress argocd-server-ingress -n argocd
   kubectl apply -f argocd-ingress.yaml
   ```

2. **Certificate for wrong domain**: Common Name mismatch
   
   **Solution**: Ensure Ingress host matches certificate dnsNames

3. **Self-signed certificate**: Using self-signed instead of Let's Encrypt
   
   **Solution**: Verify ClusterIssuer is configured correctly

### Issue 6: Can't Access ArgoCD UI After Setup

**Symptoms:**
- HTTPS works
- Login page appears
- Can't login with admin password
- "Invalid username or password"

**Diagnosis:**
```bash
# Get correct password
kubectl get secret argocd-initial-admin-secret -n argocd -o jsonpath='{.data.password}' | base64 -d

# Check ArgoCD server logs
kubectl logs -n argocd deployment/argocd-server
```

**Common Causes:**

1. **Wrong password**: Using incorrect initial password
   
   **Solution**: Get password again, copy carefully
   ```bash
   kubectl get secret argocd-initial-admin-secret -n argocd -o jsonpath='{.data.password}' | base64 -d && echo
   ```

2. **Secret doesn't exist**: Deleted accidentally
   
   **Solution**: Password is also stored in argocd-secret
   ```bash
   kubectl get secret argocd-secret -n argocd -o jsonpath='{.data.admin\.password}' | base64 -d
   ```

3. **Already changed password**: Password changed but forgot
   
   **Solution**: Reset admin password
   ```bash
   # Update password
   kubectl -n argocd patch secret argocd-secret \
     -p '{"stringData": {
       "admin.password": "'$(htpasswd -bnBC 10 "" newpassword | tr -d ':\n' | sed 's/$2y/$2a/')'",
       "admin.passwordMtime": "'$(date +%FT%T%Z)'"
     }}'
   ```

### Issue 7: High EKS Costs

**Symptoms:**
- Unexpected AWS bill
- EKS charges higher than expected
- Multiple LoadBalancers created

**Diagnosis:**
```bash
# Check running resources
aws eks list-clusters --region us-west-2
aws ec2 describe-instances --region us-west-2 --filters "Name=instance-state-name,Values=running"
aws elbv2 describe-load-balancers --region us-west-2

# Cost Explorer in AWS Console
```

**Solutions:**

1. **Delete unused clusters:**
   ```bash
   eksctl delete cluster --name old-cluster --region us-west-2
   ```

2. **Use Spot instances:**
   ```bash
   eksctl create nodegroup --spot --instance-types t3.medium
   ```

3. **Scale down when not in use:**
   ```bash
   eksctl scale nodegroup --cluster=argocd-cluster --name=standard-workers --nodes=0
   ```

4. **Consolidate LoadBalancers:**
   Use Ingress instead of LoadBalancer services for each app

5. **Set up billing alerts:**
   AWS Console → Billing → Budgets → Create Budget

## Key Takeaways

1. **EKS simplifies Kubernetes** - Managed control plane eliminates operational overhead

2. **Production requires HTTPS** - Let's Encrypt provides free, automated SSL certificates

3. **cert-manager automates certificates** - 90-day renewal happens automatically

4. **Ingress reduces costs** - One LoadBalancer for multiple services vs. one per service

5. **DNS propagation takes time** - Wait 15-30 minutes after DNS changes before testing

6. **EKS costs add up** - ~$150-200/month for small cluster, delete when not needed

7. **Multiple AZs = High Availability** - Worker nodes spread across zones for redundancy

8. **OIDC enables IAM integration** - Service accounts can assume IAM roles

9. **Testing with staging is crucial** - Use Let's Encrypt staging to avoid rate limits

10. **Managed nodes simplify operations** - Automatic updates and lifecycle management

11. **Security groups matter** - Ensure ports 80, 443 open for Ingress and challenges

12. **Monitor certificate expiry** - Even with auto-renewal, verify certificates stay valid

13. **ClusterIssuer vs Issuer** - ClusterIssuer works cluster-wide, Issuer per-namespace

14. **HTTP-01 challenge is easiest** - DNS-01 required for wildcard certificates

15. **Production-ready takes steps** - Domain, DNS, TLS, Ingress, monitoring all necessary

## Practice Exercises

### Exercise 1: Basic EKS Setup
Deploy ArgoCD on EKS following this chapter:
1. Create EKS cluster with 2 nodes
2. Install ArgoCD
3. Expose via LoadBalancer (no Ingress yet)
4. Access via port-forward
5. Deploy sample application

**Deliverable**: Screenshot of running ArgoCD and deployed app

### Exercise 2: HTTPS Configuration
Add HTTPS to your deployment:
1. Purchase/use existing domain
2. Install cert-manager
3. Create ClusterIssuer (staging first)
4. Create Ingress with TLS
5. Verify certificate issued
6. Switch to production issuer

**Deliverable**: Browser screenshot showing padlock icon and valid certificate

### Exercise 3: Multi-Cluster Management
Set up multi-cluster management:
1. Create second EKS cluster in different region
2. Add as external cluster to ArgoCD
3. Deploy application to both clusters
4. Verify sync status

**Deliverable**: ArgoCD UI showing apps in two different clusters

### Exercise 4: Cost Optimization
Optimize your EKS setup:
1. Analyze current costs
2. Implement Spot instances
3. Set up cluster autoscaler
4. Configure pod resource limits
5. Consolidate LoadBalancers with Ingress

**Deliverable**: Before/after cost comparison

### Exercise 5: Disaster Recovery
Test backup and recovery:
1. Backup all ArgoCD resources
2. Delete ArgoCD namespace
3. Reinstall ArgoCD
4. Restore from backup
5. Verify applications redeploy

**Deliverable**: Documentation of recovery procedure

### Exercise 6: Monitoring Setup
Add comprehensive monitoring:
1. Install Prometheus on EKS
2. Install Grafana
3. Configure ArgoCD metrics
4. Create/import Grafana dashboards
5. Set up alerts

**Deliverable**: Grafana dashboard showing ArgoCD metrics

## Further Reading

**AWS EKS Documentation:**
- [Amazon EKS User Guide](https://docs.aws.amazon.com/eks/latest/userguide/)
- [eksctl Documentation](https://eksctl.io/)
- [EKS Best Practices Guide](https://aws.github.io/aws-eks-best-practices/)

**Ingress and TLS:**
- [Nginx Ingress Controller](https://kubernetes.github.io/ingress-nginx/)
- [cert-manager Documentation](https://cert-manager.io/docs/)
- [Let's Encrypt Documentation](https://letsencrypt.org/docs/)

**ArgoCD on EKS:**
- [ArgoCD High Availability](https://argo-cd.readthedocs.io/en/stable/operator-manual/high_availability/)
- [ArgoCD on AWS Guide](https://aws.amazon.com/blogs/opensource/argo-cd-application-controller-scalability-testing-on-amazon-eks/)

**Cost Optimization:**
- [EKS Cost Optimization](https://aws.amazon.com/blogs/containers/amazon-eks-cost-optimization/)
- [AWS Spot Instances](https://aws.amazon.com/ec2/spot/)
- [Cluster Autoscaler](https://github.com/kubernetes/autoscaler/tree/master/cluster-autoscaler)

**Community Resources:**
- [AWS Containers Roadmap](https://github.com/aws/containers-roadmap)
- [CNCF Slack #eks](https://cloud-native.slack.com/)
- [r/aws on Reddit](https://reddit.com/r/aws)

---

**Chapter Summary**: You've successfully deployed ArgoCD on production-grade AWS EKS infrastructure with HTTPS, custom domains, and automated certificate management. From creating an EKS cluster with eksctl to configuring Nginx Ingress, cert-manager, and Let's Encrypt certificates, you now have the skills to run ArgoCD at enterprise scale. The instructor's progression from local development to production deployment demonstrates the real-world requirements for secure, scalable GitOps infrastructure. With this foundation, you're ready to integrate advanced features like SSO authentication (covered in the next chapter) and manage multiple clusters from a single ArgoCD instance. Your production deployment is no longer theoretical—it's running, secured, and ready for your team.
