# Deploying Apache Application Using ArgoCD CLI: Command-Line Mastery

## Prerequisites

- ArgoCD installed and running on Kubernetes cluster
- ArgoCD CLI installed and configured on your local machine or server
- Admin credentials and logged in via CLI (`argocd login`)
- Kind cluster running with ArgoCD
- kubectl configured to access the cluster
- Git repository connected to ArgoCD (from Chapter 15)
- Basic understanding of application deployment workflow (Chapter 15)

## 1. Introduction

### Why This Topic Matters

While the UI approach (Chapter 16) is excellent for learning and visualization, the **CLI (Command-Line Interface)** approach is where real power lies for:

- **Automation**: Script deployments in CI/CD pipelines
- **Speed**: No clicking through forms, just one command
- **Reproducibility**: Commands can be version-controlled and shared
- **Remote Access**: Works over SSH without GUI access
- **Consistency**: Eliminates human errors from manual form filling

**Instructor's Key Quote** (from the transcript):

> Translation: "Look, using the UI method increases the chances of mistakes happening. So you can also run through CLI. The CLI approach is even easier."

### Real-World Scenario

Imagine you need to deploy 10 applications across 5 environments (dev, staging, prod). Using the UI:
- **Time**: 10 apps × 5 environments × 2 minutes per app = **100 minutes**
- **Error-prone**: Manual entry, copy-paste mistakes

Using the CLI:
- **Time**: Write one script, run 50 times = **5 minutes** (automated)
- **Error-free**: Script is tested once, works every time

**After completing this chapter, you will:**
- Deploy applications using `argocd app create` command
- Understand all CLI flags and their purposes
- Monitor deployments through CLI commands
- Troubleshoot applications via CLI
- Automate ArgoCD workflows with scripts

## 2. Concept Overview

### CLI vs UI vs Declarative: The Three Pillars

```
┌─────────────────────────────────────────────────────────────┐
│              Application Deployment Methods                 │
├─────────────────────────────────────────────────────────────┤
│                                                             │
│  1. UI Approach (Chapter 16)                                │
│     ┌──────────┐                                            │
│     │  Browser │ → Click forms → ArgoCD creates app         │
│     └──────────┘                                            │
│     ✅ Visual, beginner-friendly                            │
│     ❌ Manual, not scriptable                               │
│                                                             │
│  2. CLI Approach (This Chapter)                             │
│     ┌──────────┐                                            │
│     │ Terminal │ → argocd app create → App created          │
│     └──────────┘                                            │
│     ✅ Scriptable, fast                                     │
│     ❌ Less visual feedback                                 │
│                                                             │
│  3. Declarative Approach (Chapter 19)                       │
│     ┌──────────┐                                            │
│     │ YAML file│ → kubectl apply → App created              │
│     └──────────┘                                            │
│     ✅ True GitOps, version-controlled                      │
│     ❌ Requires YAML knowledge                              │
│                                                             │
└─────────────────────────────────────────────────────────────┘
```

### ArgoCD CLI Architecture

```
┌──────────────────────────────────────────────────────────┐
│                    Your Terminal                         │
│  $ argocd app create apache-app --repo ... --path ...    │
└────────────────────┬─────────────────────────────────────┘
                     │ gRPC/REST API
                     ▼
┌──────────────────────────────────────────────────────────┐
│              ArgoCD Server (API Endpoint)                │
│  Authentication → RBAC Check → Create Application CR     │
└────────────────────┬─────────────────────────────────────┘
                     │
                     ▼
┌──────────────────────────────────────────────────────────┐
│          Kubernetes API (Application Resource)           │
│  Application CR created in argocd namespace              │
└────────────────────┬─────────────────────────────────────┘
                     │
                     ▼
┌──────────────────────────────────────────────────────────┐
│        Application Controller (Starts Sync)              │
│  Reads Git → Compares with cluster → Deploys resources   │
└──────────────────────────────────────────────────────────┘
```

### Key CLI Commands Overview

```bash
# Application Management
argocd app create <name>       # Create new application
argocd app list                # List all applications
argocd app get <name>          # Get application details
argocd app sync <name>         # Sync application
argocd app delete <name>       # Delete application

# Cluster Management
argocd cluster add <context>   # Add Kubernetes cluster
argocd cluster list            # List connected clusters

# Repository Management
argocd repo add <url>          # Add Git repository
argocd repo list               # List repositories

# Authentication
argocd login <server>          # Login to ArgoCD server
argocd account get-user-info   # Get current user info
```

## 3. Core Theory

### The CLI Application Creation Flow

**Step-by-step what happens when you run `argocd app create`:**

1. **CLI Authentication**: CLI reads `~/.config/argocd/config` for auth token
2. **API Call**: Sends gRPC request to ArgoCD server with application spec
3. **RBAC Validation**: Server checks if user has permission to create apps
4. **Application CR Creation**: Server creates an `Application` custom resource in Kubernetes
5. **Controller Detection**: Application controller picks up the new CR
6. **Initial Sync**: If sync-policy is automated, sync starts immediately
7. **Resource Creation**: Controller creates Kubernetes resources from Git manifests

**Time to Deployment**: ~30-60 seconds from command execution to running pods

### Understanding CLI Flags

Every flag in `argocd app create` maps to a field in the Application CR:

| CLI Flag | Application CR Field | Purpose |
|----------|---------------------|---------|
| `--name` or first arg | `metadata.name` | Application name |
| `--repo` | `spec.source.repoURL` | Git repository URL |
| `--path` | `spec.source.path` | Path within repository |
| `--dest-server` | `spec.destination.server` | Target cluster API URL |
| `--dest-namespace` | `spec.destination.namespace` | Target namespace |
| `--sync-policy` | `spec.syncPolicy.automated` | Manual or automated sync |
| `--project` | `spec.project` | ArgoCD project name |

### Sync Policies via CLI

```bash
# Manual sync (default)
argocd app create myapp --sync-policy manual

# Automated sync
argocd app create myapp --sync-policy automated

# Automated with self-heal (fixes manual kubectl changes)
argocd app set myapp --sync-policy automated --self-heal

# Automated with prune (deletes orphaned resources)
argocd app set myapp --sync-policy automated --auto-prune

# Full automation (auto-sync + self-heal + prune)
argocd app set myapp --sync-policy automated --self-heal --auto-prune
```

## 4. Step-by-Step Walkthrough

### Phase 1: Prepare the CLI Environment

**Step 1: Verify ArgoCD CLI Installation**

```bash
# Check CLI version
argocd version
```

**Expected Output:**
```
argocd: v2.8.4+c279299
  BuildDate: 2023-10-11T16:42:42Z
  GitCommit: c279299ff96f4d5b8121419e345820494fe8f547
  GitTreeState: clean
  GoVersion: go1.20.8
  Compiler: gc
  Platform: linux/amd64
argocd-server: v2.8.4+c279299
  BuildDate: 2023-10-11T16:42:42Z
  GitCommit: c279299ff96f4d5b8121419e345820494fe8f547
  GitTreeState: clean
  GoVersion: go1.20.8
  Compiler: gc
  Platform: linux/amd64
  Kustomize Version: v5.1.1 2023-08-28T21:00:24Z
  Helm Version: v3.12.3+g3a31588
  Kubectl Version: v0.24.2
  Jsonnet Version: v0.20.0
```

**Step 2: Login to ArgoCD Server**

From the transcript, the instructor demonstrates:

```bash
# Login with public IP (if using cloud instance)
argocd login <PUBLIC_IP>:8080 --insecure

# Or login with localhost (if using port-forward)
argocd login localhost:8080 --insecure
```

**Interactive Prompt:**
```
Username: admin
Password: ********  (the password you retrieved earlier)
'admin:login' logged in successfully
```

**Important Flags:**
- `--insecure`: Skip TLS certificate verification (for HTTP, not HTTPS)
- `--username`: Specify username (optional, will prompt if omitted)
- `--password`: Specify password (optional, will prompt if omitted)

**Instructor's Security Note** (from transcript):

> "Password we've set is very strong: test@123... Now you understand security - this is very insecure! Because I'm not using HTTPS, using HTTP."

**Production Tip**: Always use HTTPS in production and change default password immediately.

**Step 3: Verify Login Status**

```bash
# Get current user information
argocd account get-user-info
```

**Expected Output:**
```
Username: admin
Logged In: true
Groups:
  - argoproj:admins
```

**Understanding Groups** (from transcript):

> "Groups relevant for RBAC (covered later)"

Groups determine your permissions. The `argoproj:admins` group has full access.

### Phase 2: Understand the Demo Repository Structure

**From the transcript**, the instructor explains the repository structure:

> Translation: "This is the first deployment repository. Just go to CLI approach. And here all commands are written for you."

**Repository**: `https://github.com/LondheShubham153/argocd-demos`

**Structure:**
```
argocd-demos/
├── ui-approach/
│   └── nginx/
│       ├── deployment.yaml  (3 replicas, nginx:1.25)
│       └── service.yaml
├── cli-approach/
│   └── apache/
│       ├── deployment.yaml  (4 replicas, Apache httpd)
│       ├── service.yaml
│       └── README.md        (Contains CLI commands!)
└── declarative/
    └── online-shop/
        ├── application.yaml
        └── manifests/
```

**Key Insight**: The `cli-approach/apache` directory contains:
- Kubernetes manifests for Apache web server
- README with example `argocd app create` commands
- Pre-configured for learning purposes

### Phase 3: Construct the CLI Command

**From the transcript**, the instructor shows command construction:

> Translation: "What will argocd app create do? It will create your application."

**Step 1: Gather Required Information**

Before creating the command, collect:

1. **Application Name**: What do you want to call this app?
   - Example: `apache-app`

2. **Git Repository URL**: Where are the manifests?
   - Example: `https://github.com/LondheShubham153/argocd-demos`

3. **Path in Repository**: Which directory has the manifests?
   - Example: `cli-approach/apache`

4. **Destination Server**: Which cluster to deploy to?
   - Get from: `argocd cluster list`
   - Example: `https://kubernetes.default.svc` (in-cluster)

5. **Destination Namespace**: Which namespace?
   - Example: `default`

6. **Sync Policy**: Manual or automated?
   - Example: `automated`

**Step 2: Get Cluster Server URL**

```bash
# List all clusters known to ArgoCD
argocd cluster list
```

**Expected Output:**
```
SERVER                          NAME              VERSION  STATUS   MESSAGE                                              PROJECT
https://kubernetes.default.svc  in-cluster               Unknown  Cluster has no applications and is not being monitored.
https://172.18.0.2:6443         argocd-cluster           Unknown  Cluster has no applications and is not being monitored.
```

**Key Points:**
- `in-cluster`: The cluster ArgoCD is running on (always available)
- Other clusters: Added via `argocd cluster add` command
- Copy the `SERVER` URL for the `--dest-server` flag

**From the transcript** (instructor explains):

> Translation: "This path, this one, is what it's asking for. So copy this"

**Step 3: Build the Command (Progressive Learning)**

**Basic Command (Minimal Flags):**

```bash
argocd app create apache-app \
  --repo https://github.com/LondheShubham153/argocd-demos \
  --path cli-approach/apache \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace default
```

**Enhanced Command (With Sync Policy):**

```bash
argocd app create apache-app \
  --repo https://github.com/LondheShubham153/argocd-demos \
  --path cli-approach/apache \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace default \
  --sync-policy automated
```

**Production Command (Full Automation):**

```bash
argocd app create apache-app \
  --repo https://github.com/LondheShubham153/argocd-demos \
  --path cli-approach/apache \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace default \
  --sync-policy automated \
  --self-heal \
  --auto-prune
```

**Instructor's Approach** (from transcript):

The instructor demonstrates using a text editor to prepare the command:

> Translation: "Let's create the text first, then paste it... I used to work at a company called HipTrace. There was Omkar sir. So Omkar sir would first paste it somewhere and then edit things there."

**Pro Tip**: Use a text editor to build complex commands, test them, then execute:

```bash
# Create a temporary file
cat > /tmp/apache-deploy.sh <<'EOF'
argocd app create apache-app \
  --repo https://github.com/LondheShubham153/argocd-demos \
  --path cli-approach/apache \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace default \
  --sync-policy automated \
  --self-heal \
  --auto-prune
EOF

# Review and edit if needed
vim /tmp/apache-deploy.sh

# Execute
bash /tmp/apache-deploy.sh
```

### Phase 4: Execute the Application Creation

**Run the command:**

```bash
argocd app create apache-app \
  --repo https://github.com/LondheShubham153/argocd-demos \
  --path cli-approach/apache \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace default \
  --sync-policy automated \
  --self-heal \
  --auto-prune
```

**Expected Output:**

```
application 'apache-app' created
```

**What Just Happened?**

1. ✅ CLI authenticated with ArgoCD server
2. ✅ Application CR created in `argocd` namespace
3. ✅ Application appears in ArgoCD UI automatically
4. ✅ Since sync-policy is automated, sync starts immediately
5. ✅ ArgoCD reads manifests from Git
6. ✅ Resources (Deployment, Service) created in Kubernetes

**From the transcript** (instructor's reaction):

> Translation: "Application Apache app created and if you go here and refresh... Oh, there was no need to even refresh. It showed up there automatically. Your Apache app has been created."

### Phase 5: Monitor the Deployment

**Step 1: List All Applications**

```bash
argocd app list
```

**Expected Output:**

```
NAME          CLUSTER                         NAMESPACE  PROJECT  STATUS  HEALTH   SYNCPOLICY
nginx         https://kubernetes.default.svc  default    default  Synced  Healthy  Manual
apache-app    https://kubernetes.default.svc  default    default  Synced  Healthy  Auto
```

**Status Indicators:**
- **STATUS**: Synced (Git matches cluster), OutOfSync (differences exist)
- **HEALTH**: Healthy (all resources running), Progressing (deploying), Degraded (errors)
- **SYNCPOLICY**: Manual (requires manual sync), Auto (syncs automatically)

**Step 2: Get Detailed Application Info**

```bash
argocd app get apache-app
```

**Expected Output:**

```
Name:               apache-app
Project:            default
Server:             https://kubernetes.default.svc
Namespace:          default
URL:                https://argocd.example.com/applications/apache-app
Repo:               https://github.com/LondheShubham153/argocd-demos
Target:             main
Path:               cli-approach/apache
SyncWindow:         Sync Allowed
Sync Policy:        Automated (Prune=true, Self-Heal=true)
Sync Status:        Synced to main (abc1234)
Health Status:      Healthy

GROUP  KIND        NAMESPACE  NAME               STATUS  HEALTH   HOOK  MESSAGE
       Service     default    apache-service     Synced  Healthy        service/apache-service created
apps   Deployment  default    apache-deployment  Synced  Healthy        deployment.apps/apache-deployment created
```

**Key Sections:**
- **Repo/Target/Path**: Git source details
- **Sync Policy**: Shows automated with prune and self-heal enabled
- **Sync Status**: Shows which Git commit is deployed
- **Health Status**: Overall application health
- **Resources Table**: Lists all Kubernetes resources with their status

**Step 3: Watch Sync in Real-Time**

```bash
# Watch application status (refreshes every 2 seconds)
watch -n 2 argocd app get apache-app
```

Or use ArgoCD's built-in wait:

```bash
# Wait for application to be healthy
argocd app wait apache-app --health
```

**Expected Output:**
```
Name:               apache-app
...
Sync Status:        Synced to main (abc1234)
Health Status:      Progressing

Waiting for health status Healthy...
Health status changed to Healthy after 45s
```

### Phase 6: Verify in Kubernetes

**Step 1: Check Pods**

```bash
kubectl get pods -n default
```

**Expected Output** (from transcript):

```
NAME                                READY   STATUS    RESTARTS   AGE
nginx-deployment-xxx                3/3     Running   0          10m
apache-deployment-yyy-1             1/1     Running   0          2m
apache-deployment-yyy-2             1/1     Running   0          2m
apache-deployment-yyy-3             1/1     Running   0          2m
apache-deployment-yyy-4             1/1     Running   0          2m
```

**From the transcript**:

> Translation: "Replicas four, so brother made four replicas here. If I do kubectl get pods here, see Apache's four are running."

**Step 2: Check Service**

```bash
kubectl get svc apache-service -n default
```

**Expected Output:**
```
NAME             TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)   AGE
apache-service   ClusterIP   10.96.123.45    <none>        80/TCP    2m
```

**Step 3: Check Deployment Details**

```bash
kubectl describe deployment apache-deployment -n default
```

**Key Info to Look For:**
- **Replicas**: Should match Git manifest (4 replicas)
- **Image**: Apache httpd image
- **Events**: Deployment rollout events

### Phase 7: Access the Apache Application

**Method 1: Port-Forward (Quick Access)**

From the transcript:

> Translation: "Just as I exposed the nginx service, I'll expose this one too."

```bash
# Port-forward Apache service to local port
kubectl port-forward svc/apache-service -n default 8082:80 --address 0.0.0.0
```

**Expected Output:**
```
Forwarding from 0.0.0.0:8082 -> 80
Forwarding from [::]:8082 -> 80
```

**Step 2: Configure Security Group (AWS EC2 Users)**

From the transcript:

> Translation: "You need to go to the same security group. Go to edit inbound rules. And add 8082 there"

```bash
# If using AWS EC2
# 1. Go to EC2 → Security Groups
# 2. Edit Inbound Rules
# 3. Add Rule:
#    - Type: Custom TCP
#    - Port: 8082
#    - Source: My IP (or 0.0.0.0/0 for learning)
#    - Description: Apache app access
# 4. Save Rules
```

**Step 3: Access via Browser**

```
http://<PUBLIC_IP>:8082
```

**Expected Result**: Apache default page appears

From the transcript:

> Translation: "Now if I put 8082 instead of this port, does it work? Yes it works. So you've also deployed Apache. By which method? Command Line Interface"

## 5. Practical Examples

### Example 1: Create Application with Custom Project

```bash
# First, create a project (if not using default)
argocd proj create dev-team \
  --description "Development team applications"

# Then create application in that project
argocd app create apache-dev \
  --repo https://github.com/LondheShubham153/argocd-demos \
  --path cli-approach/apache \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace dev \
  --project dev-team \
  --sync-policy automated
```

### Example 2: Create Application with Helm Values Override

```bash
# For Helm chart applications
argocd app create my-helm-app \
  --repo https://github.com/myorg/helm-charts \
  --path charts/myapp \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace production \
  --helm-set replicaCount=5 \
  --helm-set image.tag=v2.0.0 \
  --sync-policy automated
```

### Example 3: Manual Sync After Creation

```bash
# Create with manual sync policy
argocd app create nginx-manual \
  --repo https://github.com/LondheShubham153/argocd-demos \
  --path ui-approach/nginx \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace default \
  --sync-policy manual

# Application created but not synced (OutOfSync state)

# Manually trigger sync when ready
argocd app sync nginx-manual
```

**Sync Output:**
```
TIMESTAMP                  GROUP        KIND   NAMESPACE                  NAME    STATUS    HEALTH        HOOK  MESSAGE
2025-12-30T10:15:23+00:00            Service     default          nginx-service    Synced   Healthy              service/nginx-service created
2025-12-30T10:15:24+00:00   apps  Deployment     default     nginx-deployment    Synced  Progressing           deployment.apps/nginx-deployment created

Name:               nginx-manual
Project:            default
Server:             https://kubernetes.default.svc
Namespace:          default
URL:                https://argocd.example.com/applications/nginx-manual
Repo:               https://github.com/LondheShubham153/argocd-demos
Target:             main
Path:               ui-approach/nginx
SyncWindow:         Sync Allowed
Sync Policy:        <none>
Sync Status:        Synced to main (abc1234)
Health Status:      Progressing

Operation:          Sync
Sync Revision:      abc1234567890abcdef1234567890abcdef123456
Phase:              Succeeded
Start:              2025-12-30 10:15:23 +0000 UTC
Finished:           2025-12-30 10:15:25 +0000 UTC
Duration:           2s
```

### Example 4: Update Existing Application

```bash
# Change sync policy from manual to automated
argocd app set apache-app --sync-policy automated --self-heal --auto-prune

# Update Git path
argocd app set apache-app --path cli-approach/apache-v2

# Change target revision (branch/tag/commit)
argocd app set apache-app --revision production-branch
```

### Example 5: Scripting Multiple Deployments

```bash
#!/bin/bash
# deploy-all-apps.sh - Deploy multiple applications

APPS=(
  "frontend:ui/frontend:prod"
  "backend:api/backend:prod"
  "database:db/postgres:prod"
)

for app in "${APPS[@]}"; do
  IFS=':' read -r name path namespace <<< "$app"
  
  echo "Deploying $name to $namespace..."
  
  argocd app create "$name" \
    --repo https://github.com/myorg/microservices \
    --path "$path" \
    --dest-server https://kubernetes.default.svc \
    --dest-namespace "$namespace" \
    --sync-policy automated \
    --self-heal \
    --auto-prune
  
  echo "Waiting for $name to be healthy..."
  argocd app wait "$name" --health --timeout 300
  
  echo "$name deployed successfully!"
  echo "---"
done

echo "All applications deployed!"
```

**Run the script:**
```bash
chmod +x deploy-all-apps.sh
./deploy-all-apps.sh
```

## 6. Deep Dive

### Complete Flag Reference

```bash
argocd app create <app-name> \
  # Source Configuration
  --repo <git-url>                          # Git repository URL
  --path <directory>                        # Path to manifests in repo
  --revision <branch|tag|commit>            # Git revision (default: HEAD)
  --helm-chart <chart-name>                 # Helm chart name (if using Helm)
  --helm-set <key=value>                    # Override Helm values
  --helm-set-string <key=value>             # Override Helm values (as string)
  --helm-set-file <key=filepath>            # Override Helm values from file
  --values <file>                           # Helm values file
  
  # Destination Configuration
  --dest-server <k8s-api-url>               # Kubernetes API server URL
  --dest-namespace <namespace>              # Target namespace
  --dest-name <cluster-name>                # Cluster name (alternative to server)
  
  # Sync Configuration
  --sync-policy <automated|manual>          # Sync policy (default: manual)
  --sync-option <option>                    # Sync options (CreateNamespace, etc.)
  --self-heal                               # Enable self-healing
  --auto-prune                              # Enable automatic pruning
  --prune-last                              # Prune resources last
  
  # Project and Metadata
  --project <project-name>                  # ArgoCD project (default: default)
  --label <key=value>                       # Add label to application
  --annotation <key=value>                  # Add annotation to application
  
  # Advanced Options
  --directory-recurse                       # Recurse into subdirectories
  --jsonnet-tla-str <key=value>             # Jsonnet top-level arguments (string)
  --jsonnet-tla-code <key=value>            # Jsonnet top-level arguments (code)
  --kustomize-image <image>                 # Kustomize image override
  
  # Output Options
  --output <json|yaml|wide>                 # Output format
  --upsert                                  # Update if exists, create if not
```

### Understanding Self-Heal and Auto-Prune

**Self-Heal:**

```bash
# Scenario: Someone manually changes replicas
kubectl scale deployment apache-deployment --replicas=2 -n default

# Without self-heal: OutOfSync state remains
# With self-heal: ArgoCD automatically restores to 4 replicas (from Git)
```

**Auto-Prune:**

```bash
# Scenario: A resource is removed from Git
# Git before: deployment.yaml + service.yaml + configmap.yaml
# Git after: deployment.yaml + service.yaml (configmap removed)

# Without auto-prune: ConfigMap remains in cluster (orphaned resource)
# With auto-prune: ArgoCD deletes the ConfigMap
```

**Instructor's Explanation** (from transcript):

> Translation: "Self-heal means if you accidentally delete pods here. But whatever replicas are written in your Git manifest file—2, 1, 4—it will sync them and automatically heal. Auto-prune can also automatically destroy when needed."

### CLI Configuration File

The CLI stores credentials in `~/.config/argocd/config`:

```yaml
contexts:
- name: localhost:8080
  server: localhost:8080
  user: admin
current-context: localhost:8080
servers:
- grpc-web-root-path: ""
  server: localhost:8080
users:
- auth-token: eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...
  name: admin
  refresh-token: ""
```

**Useful Commands:**

```bash
# View current context
argocd context

# List all contexts
argocd context --list

# Switch context
argocd context <context-name>

# Logout (removes auth token)
argocd logout <server>
```

## 7. Trade-offs & Pitfalls

### Pitfall 1: Forgetting --insecure Flag

**Problem**: Using HTTP instead of HTTPS without `--insecure` flag.

**Error:**
```
FATA[0000] rpc error: code = Unavailable desc = connection error: desc = "transport: Error while dialing dial tcp: tls: first record does not look like a TLS handshake"
```

**Solution:**
```bash
# Add --insecure for HTTP connections
argocd login <server>:8080 --insecure
```

### Pitfall 2: Wrong Cluster Server URL

**Problem**: Using cluster name instead of server URL in `--dest-server`.

**Wrong:**
```bash
argocd app create myapp --dest-server argocd-cluster  # ❌ This won't work
```

**Correct:**
```bash
# Get the correct server URL first
argocd cluster list

# Then use the SERVER column value
argocd app create myapp --dest-server https://172.18.0.2:6443  # ✅ Correct
```

### Pitfall 3: Creating Application Before Adding Cluster

**Problem**: Trying to deploy to a cluster not added to ArgoCD.

**Error:**
```
application spec is invalid: InvalidSpecError: unable to find cluster https://new-cluster.example.com
```

**Solution:**
```bash
# First, add the cluster
kubectl config use-context my-cluster
argocd cluster add my-cluster

# Then create the application
argocd app create myapp --dest-server https://new-cluster.example.com ...
```

### Pitfall 4: Not Escaping Special Characters in Repository URLs

**Problem**: Repository URLs with special characters cause errors.

**Wrong:**
```bash
argocd app create myapp --repo https://user:p@ssword@github.com/repo  # ❌ @ not escaped
```

**Correct:**
```bash
# Use SSH instead for private repos with authentication
argocd app create myapp --repo git@github.com:myorg/repo.git  # ✅ SSH

# Or add repository credentials separately
argocd repo add https://github.com/myorg/repo.git --username user --password 'p@ssword'
argocd app create myapp --repo https://github.com/myorg/repo.git
```

## 8. Mental Models & Analogies

### The Restaurant Order Analogy

Think of CLI application creation like placing a restaurant order:

**UI Approach** = Walking to counter, pointing at menu items, telling the server your preferences
- Visual, easy for first-timers
- Slow for regular customers
- Prone to miscommunication

**CLI Approach** = Calling the restaurant with your order ready
- Fast, no waiting in line
- Order is exact (no misunderstanding)
- Can place multiple orders quickly
- Order details can be written down and reused

**Declarative Approach** = Sending a written order form
- Most organized and traceable
- Can be filed for records (Git history)
- Multiple people can review before submission

### The Remote Control Model

```
UI Approach    = Using physical TV remote (must be in front of TV)
CLI Approach   = Using phone app (can control from anywhere)
Declarative    = Programming scheduled recordings (set it and forget it)
```

CLI is your "remote access" to ArgoCD—works from SSH, scripts, CI/CD pipelines, anywhere.

## 9. Troubleshooting Guide

### Issue 1: "Application Creation Failed - Authentication Required"

**Symptoms**:
```
FATA[0000] rpc error: code = Unauthenticated desc = no session information
```

**Diagnosis**: Not logged in or token expired.

**Solution**:
```bash
# Login again
argocd login <server>:8080 --insecure --username admin

# Or generate a long-lived token
argocd account generate-token --account admin
```

### Issue 2: "Application Created But Stuck in OutOfSync"

**Symptoms**: Application shows OutOfSync status even after creation.

**Diagnosis**: Manual sync policy requires explicit sync command.

**Solution**:
```bash
# Check sync policy
argocd app get apache-app | grep "Sync Policy"

# If manual, sync explicitly
argocd app sync apache-app

# Or change to automated
argocd app set apache-app --sync-policy automated
```

### Issue 3: "Cannot Find Repository"

**Symptoms**:
```
ComparisonError: rpc error: code = Unknown desc = authentication required
```

**Diagnosis**: Repository not added or wrong credentials.

**Solution**:
```bash
# List repositories
argocd repo list

# Add repository if missing
argocd repo add https://github.com/LondheShubham153/argocd-demos

# For private repos
argocd repo add https://github.com/myorg/private-repo \
  --username user \
  --password token
```

### Issue 4: "Sync Failed - Resource Quota Exceeded"

**Symptoms**: Sync operation fails with resource quota errors.

**Diagnosis**: Check Kubernetes resource quotas and limits.

**Solution**:
```bash
# Check namespace resource quota
kubectl describe resourcequota -n default

# Check node resources
kubectl top nodes

# Either increase quota or reduce resource requests in manifests
```

## 10. Key Takeaways

✅ **CLI approach is faster and more reliable** than UI for production workflows

✅ **One command creates the entire application**: `argocd app create` with required flags

✅ **Essential flags to remember**:
   - `--repo`: Git repository URL
   - `--path`: Path to manifests
   - `--dest-server`: Target cluster API URL
   - `--dest-namespace`: Target namespace
   - `--sync-policy`: Manual or automated

✅ **Automation trio**: `--sync-policy automated --self-heal --auto-prune`

✅ **Get cluster URL first**: `argocd cluster list` before creating apps

✅ **Monitor deployments**: `argocd app get <name>` and `argocd app wait <name>`

✅ **Verify in Kubernetes**: Always check `kubectl get pods` after deployment

✅ **Scripts amplify CLI power**: Automate repetitive tasks with bash scripts

## 11. Practice Exercises

### Exercise 1: Deploy Three-Tier Application

**Task**: Use CLI to deploy a three-tier application (frontend, backend, database).

```bash
# Your task: Create three applications with these requirements
# 1. frontend-app: cli-approach/frontend, namespace: frontend
# 2. backend-app: cli-approach/backend, namespace: backend
# 3. db-app: cli-approach/database, namespace: database
# All should have automated sync with self-heal

# Write the three argocd app create commands here
```

**Verification**:
```bash
argocd app list  # Should show 3 apps, all Healthy
kubectl get pods --all-namespaces  # Should show pods in 3 namespaces
```

### Exercise 2: CLI Troubleshooting Challenge

**Setup**: Create an application with a deliberate mistake.

```bash
argocd app create broken-app \
  --repo https://github.com/LondheShubham153/argocd-demos \
  --path wrong-path/nonexistent \
  --dest-server https://kubernetes.default.svc \
  --dest-namespace default \
  --sync-policy automated
```

**Task**: Use only CLI commands to:
1. Identify the error
2. Fix the path without deleting the app
3. Verify successful deployment

**Commands to use**:
```bash
argocd app get broken-app  # Check status
argocd app set broken-app --path cli-approach/apache  # Fix path
argocd app sync broken-app  # Force sync
```

### Exercise 3: Automation Script

**Task**: Write a bash script that:
1. Accepts application name, repo path, and namespace as arguments
2. Creates the application with automated sync
3. Waits for it to be healthy
4. Prints success message with application URL

**Template**:
```bash
#!/bin/bash
# deploy-app.sh <name> <path> <namespace>

NAME=$1
PATH=$2
NAMESPACE=$3

# Your code here
```

## 12. Further Reading

### Next Chapter
**Chapter 19: Deploying Applications Using Declarative Approach** – Learn the true GitOps way where even your Application definitions live in Git, enabling complete infrastructure as code.

### Key Commands Reference

```bash
# Application Lifecycle
argocd app create <name> [flags]   # Create application
argocd app get <name>              # Get application details
argocd app list                    # List all applications
argocd app set <name> [flags]      # Update application
argocd app sync <name>             # Sync application
argocd app wait <name>             # Wait for application to be healthy
argocd app delete <name>           # Delete application
argocd app history <name>          # Show sync history
argocd app rollback <name> <id>    # Rollback to previous sync

# Application Inspection
argocd app diff <name>             # Show diff between Git and cluster
argocd app manifests <name>        # Show manifests that would be applied
argocd app resources <name>        # List application resources
argocd app logs <name>             # Show application logs

# Cluster Management
argocd cluster add <context>       # Add cluster
argocd cluster list                # List clusters
argocd cluster get <server>        # Get cluster info
argocd cluster remove <server>     # Remove cluster

# Authentication
argocd login <server>              # Login to ArgoCD
argocd logout <server>             # Logout from ArgoCD
argocd account get-user-info       # Get current user info
```

### Official Documentation

- [ArgoCD CLI Documentation](https://argo-cd.readthedocs.io/en/stable/user-guide/commands/argocd/)
- [Application Creation Examples](https://argo-cd.readthedocs.io/en/stable/getting_started/#6-create-an-application-from-a-git-repository)
- [CLI Installation Guide](https://argo-cd.readthedocs.io/en/stable/cli_installation/)

---

**Instructor's Final Wisdom** (from the transcript):

> Translation: "Brother, this is a very powerful thing. You've learned both command line and UI methods."

Master both approaches. Use UI for learning and quick checks, use CLI for automation and production deployments!
