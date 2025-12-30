# Chapter 24: ArgoCD Image Updater

## Prerequisites
- Completed Chapter 23: Notifications and Integrations
- Understanding of Docker images and semantic versioning
- GitHub account with repository access
- Docker Hub account (or other container registry)
- Working ArgoCD installation with applications deployed

## Introduction

### Why This Topic Matters

As a DevOps engineer, manually updating Docker image versions in your Git manifests is tedious, error-prone, and violates automation principles. Every time your CI pipeline builds a new Docker image, you shouldn't have to:
1. Manually edit deployment YAML files
2. Update image tags
3. Commit changes to Git
4. Wait for ArgoCD to sync

The instructor explains the problem:
> *Translation: "This mess I just did—going to GitHub, clicking 'Edit this file', and putting 'sss' there. This is amateurish. This is not how it should be done."*

And the solution:
> *Translation: "As a DevOps engineer, whatever image updates should happen, that should be automated. That should follow GitOps principles."*

This chapter teaches ArgoCD Image Updater—a service that automatically detects new Docker image versions and updates your Git manifests, creating a fully automated GitOps workflow.

## Concept Overview

### What is ArgoCD Image Updater?

ArgoCD Image Updater is a service that:
1. **Monitors container registries** (Docker Hub, ECR, GCR, etc.)
2. **Detects new image versions** based on semantic versioning
3. **Automatically updates Git manifests** with new image tags
4. **Commits changes** back to your Git repository
5. **Triggers ArgoCD sync** to deploy new versions

### The Automated Flow

```
Developer pushes code
       ↓
CI builds new Docker image
       ↓
Image pushed to registry (v1.0.1)
       ↓
Image Updater detects new version
       ↓
Image Updater updates Git manifest
       ↓
Image Updater commits to Git
       ↓
ArgoCD detects Git change
       ↓
ArgoCD syncs new version
       ↓
Application deployed automatically
```

The instructor describes the automation:
> *Translation: "As soon as you push a new version to Docker, as soon as you push a new version to Docker, this Image Updater detects this version and goes to the manifest file and updates it."*

### Three Key Components

1. **Image Updater Service** - Monitors registries for new images
2. **Git Write-Back** - Commits updated manifests to Git repository
3. **Semantic Versioning** - Intelligently determines which versions to update

### What Gets Automated

**Without Image Updater** (Manual):
```
1. CI builds image: myapp:v1.0.1
2. You manually edit deployment.yaml
3. Change: image: myapp:v1.0.0 → myapp:v1.0.1
4. You commit and push to Git
5. ArgoCD syncs the change
```

**With Image Updater** (Automated):
```
1. CI builds image: myapp:v1.0.1
2. Image Updater detects new tag
3. Image Updater edits deployment.yaml
4. Image Updater commits to Git
5. ArgoCD syncs automatically
```

**You do nothing** after step 1!

## Core Theory

### Image Updater Architecture

```
┌────────────────────────────────────────────────────┐
│          ArgoCD Namespace                          │
│                                                    │
│  ┌──────────────────────────────────────────────┐ │
│  │    Image Updater Deployment                  │ │
│  │    - Monitors registries                     │ │
│  │    - Checks for new versions                 │ │
│  │    - Updates Git manifests                   │ │
│  └──────────┬───────────────────────────────────┘ │
│             │                                      │
│  ┌──────────▼───────────────────────────────────┐ │
│  │    Git Credentials Secret                    │ │
│  │    - GitHub username                         │ │
│  │    - Personal Access Token                   │ │
│  └──────────────────────────────────────────────┘ │
│                                                    │
│  ┌──────────────────────────────────────────────┐ │
│  │    Docker Registry Credentials               │ │
│  │    - Docker username                         │ │
│  │    - Docker access token                     │ │
│  └──────────────────────────────────────────────┘ │
└────────────────────────────────────────────────────┘
         │                            │
         │                            │
         ▼                            ▼
   GitHub Repo                  Docker Registry
   (Manifests)                  (Images)
   deployment.yaml              myapp:v1.0.0
   image: myapp:v1.0.0          myapp:v1.0.1
                                myapp:v1.0.2
```

### Semantic Versioning (SemVer)

Image Updater relies on **semantic versioning** to intelligently determine versions:

**Format**: `MAJOR.MINOR.PATCH` (e.g., `v1.2.3`)

The instructor explains:
> *Translation: "Semantic versioning has some rules. Whenever you have a major update, like your version was one before. Now it becomes version 2.0.0."*

**Version Components**:

1. **MAJOR** (First number) - Breaking changes
   ```
   v1.0.0 → v2.0.0
   ```
   - Incompatible API changes
   - Complete rewrites
   - Breaking functionality changes

2. **MINOR** (Second number) - New features (backward compatible)
   ```
   v1.0.0 → v1.1.0 → v1.2.0
   ```
   - New features added
   - Functionality enhancements
   - Backward compatible

3. **PATCH** (Third number) - Bug fixes
   ```
   v1.0.0 → v1.0.1 → v1.0.2
   ```
   - Bug fixes
   - Security patches
   - Minor improvements

**Examples**:
```
v1.0.0  →  v1.0.1   (Patch: bug fix)
v1.0.1  →  v1.1.0   (Minor: new feature)
v1.1.0  →  v2.0.0   (Major: breaking change)
```

### Write-Back Mode

Image Updater operates in **write-back mode**:

> *Translation: "This thing is called write-back mode, that it writes back to Git. It creates a commit on the Git remote in which your image tags are updated."*

**Write-back process**:
1. Image Updater detects new version in registry
2. Clones Git repository
3. Updates image tag in manifest files
4. Creates a Git commit with descriptive message
5. Pushes commit to remote repository
6. ArgoCD detects commit and syncs

**Example commit message**:
```
build: automatic update of chai-app

updates image trainwithshubham/chai-devops tag 'v1.0.0' to 'v1.0.1'
```

### Update Strategies

Image Updater supports multiple strategies:

1. **semver** - Semantic versioning (most common)
   ```yaml
   argocd-image-updater.argoproj.io/image-list: myapp:~v1.0
   ```
   Updates to latest v1.x version

2. **latest** - Always use latest tag
   ```yaml
   argocd-image-updater.argoproj.io/image-list: myapp:latest
   ```

3. **digest** - Use image digest (SHA256)
   ```yaml
   argocd-image-updater.argoproj.io/image-list: myapp@sha256:abc123
   ```

4. **name** - Match by name pattern
   ```yaml
   argocd-image-updater.argoproj.io/image-list: myapp:^v[0-9]+\.[0-9]+\.[0-9]+$
   ```

## Step-by-Step Walkthrough

### Scenario Setup
We'll configure Image Updater to automatically update the `chai-app` application whenever a new Docker image version is pushed to Docker Hub.

**Current state**: `trainwithshubham/chai-devops:v1.0.0`  
**Goal**: Automatically update to `v1.0.1`, `v1.0.2`, etc.

### Step 1: Create GitHub Personal Access Token

Image Updater needs write access to your Git repository:

1. **Navigate to GitHub Settings**:
   - Go to https://github.com/settings/tokens
   - Click **Developer settings** → **Personal access tokens** → **Tokens (classic)**

2. **Generate New Token**:
   - Click **Generate new token (classic)**
   - Name: `argocd-image-updater`
   - Expiration: 7 days (or custom)

3. **Select Scopes**:
   - ✅ `repo` - Full control of private repositories
     - ✅ `repo:status`
     - ✅ `repo_deployment`
     - ✅ `public_repo`
     - ✅ `repo:invite`

4. **Generate and Copy Token**:
   - Click **Generate token**
   - **Copy immediately** - you won't see it again!
   - Format: `ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx`

**Save this token securely** - you'll need it in Step 4.

### Step 2: Create Docker Hub Access Token

Image Updater needs read access to Docker Hub:

1. **Log in to Docker Hub**:
   - Go to https://hub.docker.com
   - Navigate to **Account Settings** → **Security**

2. **Create Access Token**:
   - Click **Personal Access Tokens** (not the old password method)
   - Click **Generate New Token**
   - Name: `argocd-token`
   - Expiration: 30 days

3. **Set Permissions**:
   - ✅ Read
   - ✅ Write
   - ✅ Delete

4. **Generate and Copy**:
   - Click **Generate**
   - Copy the token immediately
   - Format: `dckr_pat_xxxxxxxxxxxxxxxxxxxx`

5. **Login via CLI** (optional test):
   ```bash
   docker login -u trainwithshubham
   # Password: [paste access token]
   # Login Succeeded
   ```

### Step 3: Install Image Updater

Install the Image Updater service in your ArgoCD namespace:

```bash
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj-labs/argocd-image-updater/stable/manifests/install.yaml
```

**What gets installed**:
```
serviceaccount/argocd-image-updater created
role.rbac.authorization.k8s.io/argocd-image-updater created
rolebinding.rbac.authorization.k8s.io/argocd-image-updater created
configmap/argocd-image-updater-config created
deployment.apps/argocd-image-updater created
```

**Verify installation**:
```bash
kubectl get pods -n argocd | grep image-updater
```

Expected output:
```
argocd-image-updater-xxxxxxxxxx-xxxxx   1/1   Running   0   30s
```

**Check logs**:
```bash
kubectl logs -n argocd deployment/argocd-image-updater -f
```

You should see:
```
time="2025-10-07T10:30:00Z" level=info msg="ArgoCD Image Updater v0.12.0 starting"
time="2025-10-07T10:30:00Z" level=info msg="Checking registries for new images"
```

### Step 4: Create Git Credentials Secret

Store your GitHub credentials for Image Updater:

```bash
vim secret.yaml
```

**secret.yaml**:
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: argocd-image-updater-git-creds
  namespace: argocd
type: Opaque
stringData:
  username: LondheShubham153                           # Your GitHub username
  password: ghp_xxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx   # GitHub PAT from Step 1
```

**Important**:
- Replace `username` with your GitHub username
- Replace `password` with your Personal Access Token (not your GitHub password!)

Apply the secret:
```bash
kubectl apply -f secret.yaml -n argocd
```

Output:
```
secret/argocd-image-updater-git-creds created
```

Verify:
```bash
kubectl get secret argocd-image-updater-git-creds -n argocd
```

### Step 5: Set Up Application with Kustomize

Image Updater works best with **Kustomize**-based applications. The instructor mentions:
> *Translation: "By the way, Kustomize is used for this. What is Kustomize? Kustomize is a templating engine. A configuration tool."*

**Directory structure**:
```
image-updater/
├── kustomization.yaml
├── deployment.yaml
└── service.yaml
```

**kustomization.yaml**:
```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - deployment.yaml
  - service.yaml

images:
  - name: chai-app
    newName: trainwithshubham/chai-devops
    newTag: v1.0.0
```

**deployment.yaml**:
```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: chai-app
  labels:
    app: chai-app
spec:
  replicas: 2
  selector:
    matchLabels:
      app: chai-app
  template:
    metadata:
      labels:
        app: chai-app
    spec:
      containers:
      - name: chai-app
        image: chai-app  # Kustomize will replace this
        ports:
        - containerPort: 3000
```

**service.yaml**:
```yaml
apiVersion: v1
kind: Service
metadata:
  name: chai-app-service
spec:
  selector:
    app: chai-app
  ports:
    - protocol: TCP
      port: 80
      targetPort: 3000
  type: NodePort
```

**Key point**: The `deployment.yaml` uses placeholder `image: chai-app`, which Kustomize replaces using the `images` section in `kustomization.yaml`.

Push this structure to your Git repository:
```bash
git add image-updater/
git commit -m "Add Kustomize structure for Image Updater"
git push origin main
```

### Step 6: Create ArgoCD Application with Annotations

Create an Application that uses Image Updater:

```bash
vim chai-app-image-updater.yaml
```

**chai-app-image-updater.yaml**:
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: chai-app
  namespace: argocd
  annotations:
    # Enable Image Updater for this application
    argocd-image-updater.argoproj.io/image-list: chai-app=trainwithshubham/chai-devops
    
    # Update strategy: semver (semantic versioning)
    argocd-image-updater.argoproj.io/chai-app.update-strategy: semver
    
    # Version constraint: update to any v1.x version
    argocd-image-updater.argoproj.io/chai-app.allow-tags: regexp:^v1\.\d+\.\d+$
    
    # Git write-back configuration
    argocd-image-updater.argoproj.io/write-back-method: git
    argocd-image-updater.argoproj.io/git-branch: main
    
spec:
  project: default
  
  source:
    repoURL: https://github.com/LondheShubham153/argocd-demos
    targetRevision: HEAD
    path: image-updater
  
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

**Annotation Breakdown**:

1. **`image-list`**: Which image to track
   ```yaml
   argocd-image-updater.argoproj.io/image-list: chai-app=trainwithshubham/chai-devops
   ```
   Format: `<alias>=<registry>/<repository>`

2. **`update-strategy`**: How to determine updates
   ```yaml
   argocd-image-updater.argoproj.io/chai-app.update-strategy: semver
   ```
   Options: `semver`, `latest`, `digest`, `name`

3. **`allow-tags`**: Version constraint regex
   ```yaml
   argocd-image-updater.argoproj.io/chai-app.allow-tags: regexp:^v1\.\d+\.\d+$
   ```
   Matches: `v1.0.0`, `v1.0.1`, `v1.2.5`  
   Rejects: `v2.0.0`, `latest`, `dev`

4. **`write-back-method`**: How to update Git
   ```yaml
   argocd-image-updater.argoproj.io/write-back-method: git
   ```
   Options: `git` (commit to repo) or `argocd` (update in cluster only)

Apply the application:
```bash
kubectl apply -f chai-app-image-updater.yaml -n argocd
```

Output:
```
application.argoproj.io/chai-app created
```

### Step 7: Configure Git Credentials in ConfigMap

Tell Image Updater how to authenticate with Git:

```bash
kubectl edit configmap argocd-image-updater-config -n argocd
```

Add the following to the `data` section:
```yaml
data:
  git.user: LondheShubham153
  git.email: mentor@trainwithshubham.com
  
  # Reference to Git credentials secret
  registries.conf: |
    registries:
    - name: Docker Hub
      prefix: docker.io
      api_url: https://registry-1.docker.io
      credentials: env:DOCKER_HUB_CREDENTIALS
      defaultns: library
```

Restart Image Updater to pick up changes:
```bash
kubectl rollout restart deployment/argocd-image-updater -n argocd
```

### Step 8: Push a New Image Version

Now test the automation by pushing a new image version:

**Pull base image** (if needed):
```bash
docker pull amitabhdevops/chai-devops:latest
```

**Tag with your username**:
```bash
docker tag amitabhdevops/chai-devops:latest trainwithshubham/chai-devops:v1.0.0
```

**Push initial version**:
```bash
docker push trainwithshubham/chai-devops:v1.0.0
```

**Create and push new version**:
```bash
# Tag as v1.0.1 (patch update)
docker tag trainwithshubham/chai-devops:v1.0.0 trainwithshubham/chai-devops:v1.0.1

# Push to Docker Hub
docker push trainwithshubham/chai-devops:v1.0.1
```

Output:
```
The push refers to repository [docker.io/trainwithshubham/chai-devops]
v1.0.1: digest: sha256:abc123... size: 1234
```

### Step 9: Watch Image Updater Detect and Update

**Monitor Image Updater logs**:
```bash
kubectl logs -n argocd deployment/argocd-image-updater -f
```

You'll see:
```
time="2025-10-07T11:00:00Z" level=info msg="Starting image update cycle"
time="2025-10-07T11:00:05Z" level=info msg="Checking image trainwithshubham/chai-devops"
time="2025-10-07T11:00:06Z" level=info msg="Found new version: v1.0.1 (current: v1.0.0)"
time="2025-10-07T11:00:07Z" level=info msg="Cloning repository https://github.com/LondheShubham153/argocd-demos"
time="2025-10-07T11:00:10Z" level=info msg="Updating kustomization.yaml"
time="2025-10-07T11:00:11Z" level=info msg="Committing changes to Git"
time="2025-10-07T11:00:12Z" level=info msg="Pushing to remote repository"
time="2025-10-07T11:00:13Z" level=info msg="Successfully updated image to v1.0.1"
```

**Check Git repository**:
Navigate to your GitHub repository. You'll see a new commit:

```
Commit by argocd-image-updater
2 minutes ago

build: automatic update of chai-app

updates image trainwithshubham/chai-devops tag 'v1.0.0' to 'v1.0.1'
```

**Changes in `kustomization.yaml`**:
```yaml
images:
  - name: chai-app
    newName: trainwithshubham/chai-devops
    newTag: v1.0.1  # ← Updated automatically!
```

**Check ArgoCD UI**:
```bash
# Application should show "Synced" status
kubectl get application chai-app -n argocd
```

Output:
```
NAME       SYNC STATUS   HEALTH STATUS
chai-app   Synced        Healthy
```

**Verify pod is running new version**:
```bash
kubectl describe pod -n default -l app=chai-app | grep Image:
```

Output:
```
Image: trainwithshubham/chai-devops:v1.0.1
```

### Step 10: Test Continuous Updates

Push another version to test continuous automation:

```bash
# Create v1.0.2
docker tag trainwithshubham/chai-devops:v1.0.1 trainwithshubham/chai-devops:v1.0.2
docker push trainwithshubham/chai-devops:v1.0.2

# Wait ~2 minutes
# Image Updater will detect and update automatically
```

**The complete flow**:
1. You push `v1.0.2` to Docker Hub
2. Image Updater detects new version (every 2 minutes)
3. Image Updater updates Git manifest
4. Image Updater commits to GitHub
5. ArgoCD detects Git change
6. ArgoCD syncs application
7. Kubernetes deploys new version

**You did nothing after step 1!** ✨

## Practical Examples

### Example 1: Update Only Minor Versions

Restrict updates to minor versions only (no major updates):

```yaml
metadata:
  annotations:
    argocd-image-updater.argoproj.io/image-list: myapp=myregistry/myapp
    argocd-image-updater.argoproj.io/myapp.update-strategy: semver
    argocd-image-updater.argoproj.io/myapp.allow-tags: regexp:^v1\.\d+\.\d+$
```

**Result**:
- ✅ Updates: `v1.0.0` → `v1.0.1` → `v1.1.0` → `v1.2.5`
- ❌ Ignores: `v2.0.0`, `v2.1.0`

### Example 2: Track Latest Tag

Always use the `latest` tag (not recommended for production):

```yaml
metadata:
  annotations:
    argocd-image-updater.argoproj.io/image-list: myapp=myregistry/myapp:latest
    argocd-image-updater.argoproj.io/myapp.update-strategy: latest
```

**Use case**: Development environments where you always want the newest build.

### Example 3: Multiple Images in One Application

Update multiple containers in a single application:

```yaml
metadata:
  annotations:
    argocd-image-updater.argoproj.io/image-list: |
      frontend=myregistry/frontend,
      backend=myregistry/backend,
      database=postgres
    
    argocd-image-updater.argoproj.io/frontend.update-strategy: semver
    argocd-image-updater.argoproj.io/frontend.allow-tags: regexp:^v2\.\d+\.\d+$
    
    argocd-image-updater.argoproj.io/backend.update-strategy: semver
    argocd-image-updater.argoproj.io/backend.allow-tags: regexp:^v1\.\d+\.\d+$
    
    argocd-image-updater.argoproj.io/database.update-strategy: semver
    argocd-image-updater.argoproj.io/database.allow-tags: regexp:^15\.\d+$
```

Each image tracked independently with different version constraints.

### Example 4: Write-Back to Different Branch

Commit updates to a staging branch instead of main:

```yaml
metadata:
  annotations:
    argocd-image-updater.argoproj.io/write-back-method: git
    argocd-image-updater.argoproj.io/git-branch: staging
    argocd-image-updater.argoproj.io/git-commit-message: |
      chore: update {{.AppName}} image to {{.NewTag}}
      
      Updated by ArgoCD Image Updater
```

**Use case**: Require pull request review before deploying to production.

### Example 5: Private Container Registry

Use a private registry like AWS ECR:

**Create registry secret**:
```bash
kubectl create secret docker-registry ecr-credentials \
  -n argocd \
  --docker-server=123456789012.dkr.ecr.us-east-1.amazonaws.com \
  --docker-username=AWS \
  --docker-password=$(aws ecr get-login-password --region us-east-1)
```

**Configure in ConfigMap**:
```yaml
data:
  registries.conf: |
    registries:
    - name: ECR
      prefix: 123456789012.dkr.ecr.us-east-1.amazonaws.com
      api_url: https://123456789012.dkr.ecr.us-east-1.amazonaws.com
      credentials: secret:argocd/ecr-credentials
```

**Application annotation**:
```yaml
argocd-image-updater.argoproj.io/image-list: myapp=123456789012.dkr.ecr.us-east-1.amazonaws.com/myapp
```

## Deep Dive

### How Image Updater Detects New Versions

**Polling mechanism**:
```
Every 2 minutes (configurable):
  For each tracked application:
    1. Query registry API for available tags
    2. Filter tags by allow-tags regex
    3. Parse versions using update-strategy
    4. Compare with current version
    5. If newer version found:
       - Clone Git repository
       - Update manifest
       - Commit and push
```

**Registry APIs used**:
- **Docker Hub**: `https://registry-1.docker.io/v2/`
- **GCR**: `https://gcr.io/v2/`
- **ECR**: `https://<account>.dkr.ecr.<region>.amazonaws.com/v2/`
- **Quay**: `https://quay.io/v2/`

### Git Commit Strategy

Image Updater creates structured commits:

**Default commit message**:
```
build: automatic update of chai-app

updates image trainwithshubham/chai-devops tag 'v1.0.0' to 'v1.0.1'
```

**Custom commit message template**:
```yaml
argocd-image-updater.argoproj.io/git-commit-message: |
  chore({{.AppName}}): bump image to {{.NewTag}}
  
  Previous: {{.OldTag}}
  Current: {{.NewTag}}
  Registry: {{.RegistryURL}}
  
  Updated by ArgoCD Image Updater at {{.UpdatedAt}}
```

**Available template variables**:
- `{{.AppName}}` - Application name
- `{{.OldTag}}` - Previous image tag
- `{{.NewTag}}` - New image tag
- `{{.RegistryURL}}` - Container registry URL
- `{{.UpdatedAt}}` - Timestamp

### Kustomize Integration Details

**Why Kustomize?**

The instructor explains:
> *Translation: "We've used Kustomize. Image Updater requires Kustomize."*

Image Updater modifies the `images` section in `kustomization.yaml`:

**Before update**:
```yaml
images:
  - name: chai-app
    newName: trainwithshubham/chai-devops
    newTag: v1.0.0
```

**After update** (automatic):
```yaml
images:
  - name: chai-app
    newName: trainwithshubham/chai-devops
    newTag: v1.0.1  # ← Changed
```

**Why not edit deployment.yaml directly?**
- Kustomize provides clean separation of base and overlays
- Multiple environments can share base deployment
- Image versions managed centrally in `kustomization.yaml`
- Easier to track what Image Updater changed

### Update Strategies Deep Dive

**1. Semver Strategy**

Compares semantic versions intelligently:

```yaml
argocd-image-updater.argoproj.io/myapp.update-strategy: semver
```

**Comparison logic**:
```
Current: v1.2.3
Available: v1.2.4, v1.3.0, v2.0.0, v1.1.0

Evaluation:
- v1.1.0: older (1.1 < 1.2) → skip
- v1.2.4: newer patch (1.2.4 > 1.2.3) → candidate
- v1.3.0: newer minor (1.3 > 1.2) → candidate
- v2.0.0: newer major (2.0 > 1.2) → candidate

With constraint ^v1\.\d+\.\d+$:
- v1.2.4: match → ✅ UPDATE
- v1.3.0: match → skip (already updating to v1.2.4)
- v2.0.0: no match → skip
```

**2. Latest Strategy**

Always use most recent tag (by timestamp):

```yaml
argocd-image-updater.argoproj.io/myapp.update-strategy: latest
```

Finds newest image by push timestamp, ignoring version numbers.

**3. Digest Strategy**

Track by content hash (immutable):

```yaml
argocd-image-updater.argoproj.io/myapp.update-strategy: digest
```

Uses SHA256 digest instead of tags:
```
myapp@sha256:abc123def456...
```

**Use case**: Ensure exact image version (tags can be moved).

### Performance and Scaling

**Resource usage**:
```
CPU: ~50m (idle) to 200m (during updates)
Memory: ~128Mi
Network: Registry API calls every 2 minutes
```

**Scaling considerations**:
- Each application checked independently
- Parallel checking of multiple images
- Rate limiting on registry APIs
- Git push serialization (one at a time)

**For large deployments** (100+ applications):
- Increase check interval to 5-10 minutes
- Use separate Image Updater instances per cluster
- Implement registry mirrors/caches

## Trade-offs & Pitfalls

### Common Pitfalls

#### Pitfall 1: Forgot to Create Git Credentials Secret

**Problem**:
```
level=error msg="Failed to push to repository" error="authentication required"
```

**Cause**: No Git credentials configured.

**Solution**:
```bash
# Create secret with GitHub token
kubectl create secret generic argocd-image-updater-git-creds \
  -n argocd \
  --from-literal=username=YourGitHubUsername \
  --from-literal=password=ghp_YourGitHubToken
```

#### Pitfall 2: Invalid Regex in allow-tags

**Problem**: All versions ignored, no updates happening.

**Cause**: Regex doesn't match any tags.

**Wrong**:
```yaml
allow-tags: regexp:v1\.0\.0  # Only matches exactly v1.0.0
```

**Correct**:
```yaml
allow-tags: regexp:^v1\.\d+\.\d+$  # Matches v1.x.y
```

**Test regex**: Use https://regex101.com/ to validate pattern.

#### Pitfall 3: Not Using Kustomize

**Problem**: Image Updater can't update plain YAML.

**Cause**: Application doesn't use Kustomize structure.

**Solution**: Convert to Kustomize:
```bash
# Create kustomization.yaml
cat > kustomization.yaml <<EOF
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - deployment.yaml
  - service.yaml

images:
  - name: myapp
    newName: registry/myapp
    newTag: v1.0.0
EOF

# Update deployment.yaml to use placeholder
# Change: image: registry/myapp:v1.0.0
# To: image: myapp
```

#### Pitfall 4: Git Push Permission Denied

**Problem**:
```
level=error msg="Failed to push" error="permission denied"
```

**Causes**:
1. Token doesn't have `repo` scope
2. Token expired
3. Wrong username in secret

**Solution**:
```bash
# Verify token has correct permissions
# GitHub → Settings → Developer settings → Tokens
# Ensure "repo" is checked

# Test token manually
git clone https://TOKEN@github.com/user/repo.git
```

#### Pitfall 5: Version Not Detected

**Problem**: New version pushed to registry but not detected.

**Debugging**:
```bash
# Check Image Updater logs
kubectl logs -n argocd deployment/argocd-image-updater | grep "Checking image"

# Verify registry access
docker pull trainwithshubham/chai-devops:v1.0.1

# Check annotation syntax
kubectl get application chai-app -n argocd -o yaml | grep image-updater
```

**Common causes**:
- Image tag doesn't match `allow-tags` regex
- Registry credentials incorrect
- Update interval hasn't elapsed (default 2 minutes)

### Trade-offs

#### Pro: Full Automation
✅ Zero manual intervention for image updates  
✅ Consistent deployment process  
✅ Faster time to production

#### Con: Less Control
❌ Automatic updates may surprise developers  
❌ Broken images deployed automatically  
❌ Rollback requires Git revert

#### Pro: GitOps Compliance
✅ All changes tracked in Git  
✅ Audit trail of updates  
✅ Easy rollback via Git history

#### Con: Git Noise
❌ Many automated commits  
❌ Hard to find manual changes  
❌ Cluttered commit history

#### Pro: Simplifies CI/CD
✅ CI just builds and pushes  
✅ No need for CD to update manifests  
✅ Decoupled image building from deployment

#### Con: Additional Component
❌ Another service to maintain  
❌ Requires credentials management  
❌ Potential single point of failure

### When to Use vs. Avoid

**Use Image Updater when:**
- You have frequent image updates
- You want full GitOps automation
- You use semantic versioning consistently
- Development and staging environments
- You can tolerate automatic deployments

**Avoid or use with caution when:**
- Production requires manual approval
- Images don't follow semantic versioning
- Regulatory compliance requires change control
- Breaking changes common
- Prefer explicit deployment triggers

**Best practice**: Use Image Updater for dev/staging, manual approval for production.

## Mental Models & Analogies

### Analogy 1: The Automated Shopper

Think of Image Updater as an **automated personal shopper**:

- **You** = Developer pushing Docker images
- **Docker Registry** = Supermarket with products
- **Image Updater** = Personal shopper watching for new arrivals
- **Git Repository** = Your shopping list
- **ArgoCD** = Chef who cooks from the shopping list

When a new product (image version) arrives at the supermarket (registry), your personal shopper (Image Updater) automatically updates your shopping list (Git), and your chef (ArgoCD) cooks the new recipe (deploys).

### Analogy 2: The Auto-Update Subscription

The instructor explains the value:
> *"You changed Docker. Automatically Image Updater put it on Git. Git synced and ArgoCD deployed on the cluster."*

- **Docker push** = Publishing new content
- **Image Updater** = Subscription service
- **Git commit** = Notification to subscribers
- **ArgoCD sync** = Content delivery

Like YouTube auto-playing the next video in your subscription feed.

### Analogy 3: The Mail Merge System

- **Docker images** = Data source (customer addresses)
- **Git manifests** = Template document
- **Image Updater** = Mail merge engine
- **Deployments** = Personalized letters

When data (new image version) changes, the mail merge (Image Updater) automatically updates all documents (manifests) with the new data.

## Troubleshooting Guide

### Issue 1: Image Updater Not Running

**Symptoms**:
- No pods with name `argocd-image-updater`
- Updates not happening

**Diagnosis**:
```bash
kubectl get pods -n argocd | grep image-updater
# No results
```

**Solution**:
```bash
# Reinstall Image Updater
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj-labs/argocd-image-updater/stable/manifests/install.yaml

# Verify installation
kubectl get deployment argocd-image-updater -n argocd
```

### Issue 2: Authentication Failed to Registry

**Symptoms**:
```
level=error msg="Failed to query registry" error="unauthorized"
```

**Diagnosis**:
```bash
# Check if Docker credentials work
docker login
# Enter credentials
docker pull trainwithshubham/chai-devops:latest
```

**Solution for Docker Hub**:
```bash
# Generate new access token from Docker Hub
# Settings → Security → New Access Token

# Test login with token
docker login -u trainwithshubham
Password: [paste token]

# If works, credentials are correct
# Issue is with how they're stored in Kubernetes
```

### Issue 3: Git Push Fails with Permission Error

**Symptoms**:
```
level=error msg="Failed to push changes" error="Permission denied (publickey)"
```

**Diagnosis**:
```bash
# Check secret exists and has correct data
kubectl get secret argocd-image-updater-git-creds -n argocd -o yaml

# Verify username and password are base64 encoded
echo "<base64-password>" | base64 -d
# Should show your GitHub token
```

**Solution**:
```bash
# Delete and recreate secret with correct credentials
kubectl delete secret argocd-image-updater-git-creds -n argocd

kubectl create secret generic argocd-image-updater-git-creds \
  -n argocd \
  --from-literal=username=YourGitHubUsername \
  --from-literal=password=ghp_YourNewGitHubToken

# Restart Image Updater
kubectl rollout restart deployment/argocd-image-updater -n argocd
```

### Issue 4: Kustomization Not Found

**Symptoms**:
```
level=error msg="Failed to update image" error="no kustomization.yaml found"
```

**Cause**: Application doesn't use Kustomize structure.

**Solution**:
```bash
# Add kustomization.yaml to your repository
cd your-app-directory

cat > kustomization.yaml <<EOF
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization

resources:
  - deployment.yaml

images:
  - name: myapp
    newName: registry/repository
    newTag: v1.0.0
EOF

git add kustomization.yaml
git commit -m "Add Kustomize support for Image Updater"
git push origin main

# Update ArgoCD Application to point to Kustomize directory
kubectl edit application myapp -n argocd
# Ensure source.path points to directory with kustomization.yaml
```

### Issue 5: Updates Happening Too Slowly

**Symptoms**:
- New image pushed 10 minutes ago
- Still not updated in cluster

**Diagnosis**:
```bash
# Check Image Updater configuration
kubectl get configmap argocd-image-updater-config -n argocd -o yaml | grep interval

# Check logs for when last check happened
kubectl logs -n argocd deployment/argocd-image-updater | grep "Starting image update cycle"
```

**Solution**:
```bash
# Reduce check interval (default is 2 minutes)
kubectl edit configmap argocd-image-updater-config -n argocd

# Add or modify:
data:
  interval: "1m"  # Check every 1 minute

# Restart Image Updater
kubectl rollout restart deployment/argocd-image-updater -n argocd
```

## Key Takeaways

1. **ArgoCD Image Updater automates Docker image version updates** in Git manifests, eliminating manual Git edits.

2. **Three prerequisites**: Git credentials (GitHub PAT), Docker credentials (access token), and Kustomize-based manifests.

3. **Semantic versioning (SemVer)** is the recommended update strategy - uses `MAJOR.MINOR.PATCH` format (e.g., `v1.2.3`).

4. **Write-back mode** means Image Updater commits changes to Git, maintaining GitOps principles and audit trails.

5. **Annotations on Applications control behavior** - specify which images to track, update strategy, version constraints, and Git settings.

6. **Kustomize is required** - Image Updater modifies the `images` section in `kustomization.yaml`, not deployment YAML directly.

7. **Update flow is fully automated**: Push image → Image Updater detects → Updates Git → ArgoCD syncs → Application deployed.

8. **Version constraints with regex** prevent unwanted updates - e.g., stay on v1.x versions, reject v2.x.

As the instructor emphasizes:
> *"As soon as you put a new version on Docker, as soon as you put a new version on Docker, this Image Updater detects this version and goes into the manifest file and updates it. Brother, what a great thing this is."*

Image Updater transforms ArgoCD from a deployment tool into a fully automated continuous deployment system.

## Practice Exercises

### Exercise 1: Basic Image Updater Setup
**Objective**: Set up Image Updater for a simple application.

**Tasks**:
1. Create GitHub Personal Access Token
2. Install Image Updater in ArgoCD namespace
3. Create Git credentials secret
4. Create Kustomize-based application
5. Add Image Updater annotations
6. Push new image version and verify automatic update

**Success Criteria**:
- Image Updater running in cluster
- New image version detected within 5 minutes
- Git repository shows automated commit
- Application deployed with new version

### Exercise 2: Semantic Versioning Constraints
**Objective**: Configure version constraints to control updates.

**Tasks**:
1. Create application tracking v1.x versions
2. Push images with tags: v1.0.0, v1.1.0, v2.0.0
3. Verify v1.1.0 applied, v2.0.0 rejected
4. Change constraint to allow v2.x
5. Verify v2.0.0 now applied

**Success Criteria**:
- Only matching versions applied
- Logs show rejected versions
- Constraint changes take effect

### Exercise 3: Multiple Image Tracking
**Objective**: Track and update multiple images in one application.

**Tasks**:
1. Create application with frontend and backend
2. Configure separate version constraints
3. Push new versions of both images
4. Verify independent updates
5. Check Git shows both updates in single commit

**Success Criteria**:
- Both images updated independently
- Correct version constraints respected
- Single commit contains both updates

### Exercise 4: Custom Git Commit Messages
**Objective**: Customize automated commit messages.

**Tasks**:
1. Add custom commit message template
2. Include variables like AppName, OldTag, NewTag
3. Push new image version
4. Verify custom message in Git

**Success Criteria**:
- Custom commit message appears
- Variables properly substituted
- Message follows your format

### Exercise 5: Private Registry Integration
**Objective**: Configure Image Updater with private container registry.

**Tasks**:
1. Set up private registry (Docker Hub private repo or ECR)
2. Create registry credentials
3. Configure Image Updater to access private registry
4. Push image to private registry
5. Verify Image Updater detects and updates

**Success Criteria**:
- Private registry authenticated
- Private images detected
- Updates work same as public registry

## Further Reading

### Official Documentation
- [ArgoCD Image Updater Documentation](https://argocd-image-updater.readthedocs.io/)
- [Installation Guide](https://argocd-image-updater.readthedocs.io/en/stable/install/installation/)
- [Configuration Reference](https://argocd-image-updater.readthedocs.io/en/stable/configuration/configuration/)

### Update Strategies
- [Semantic Versioning Strategy](https://argocd-image-updater.readthedocs.io/en/stable/configuration/images/#semantic-versioning)
- [Update Strategy Overview](https://argocd-image-updater.readthedocs.io/en/stable/configuration/images/#update-strategy)
- [Version Constraints](https://argocd-image-updater.readthedocs.io/en/stable/configuration/images/#version-constraints)

### Kustomize Integration
- [Kustomize Documentation](https://kustomize.io/)
- [ArgoCD with Kustomize](https://argo-cd.readthedocs.io/en/stable/user-guide/kustomize/)
- [Image Transformer](https://github.com/kubernetes-sigs/kustomize/blob/master/examples/image.md)

### Semantic Versioning
- [SemVer Specification](https://semver.org/)
- [SemVer in Practice](https://semver.org/#faq)

### Best Practices
- [GitOps Best Practices](https://www.gitops.tech/)
- [Image Updater Best Practices](https://argocd-image-updater.readthedocs.io/en/stable/basics/update-methods/)

### Video References
This chapter is based on the ArgoCD tutorial at timestamp **3:05:00 - 3:20:00** covering "Image Updater" setup, semantic versioning, and automated Git write-back.

---

**Next Chapter Preview**: Chapter 25 will explore the complete CI/CD pipeline—integrating GitHub Actions with ArgoCD Image Updater to create an end-to-end automated workflow from code commit to production deployment.
