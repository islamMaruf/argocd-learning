# ArgoCD Projects: Multi-Tenancy and RBAC Organization

## Prerequisites

- ArgoCD installed and running on Kubernetes cluster
- Multiple applications deployed (from previous chapters)
- Understanding of Kubernetes RBAC concepts
- Basic knowledge of YAML structure
- Familiarity with ArgoCD Application CR (Chapter 18)

## 1. Introduction

### Why This Topic Matters

So far, you've deployed applications to ArgoCD without any organizational structure—everything goes into the `default` project. But what happens when:

- **Multiple teams** share one ArgoCD instance (frontend team, backend team, DevOps team)
- **Different environments** need different access controls (dev, staging, production)
- **Security requirements** demand restricted access to specific clusters or namespaces
- **Compliance needs** require auditing who can deploy what and where

**ArgoCD Projects** solve all these problems by providing **logical grouping**, **access control**, and **resource restrictions**.

**Instructor's Key Explanation** (from the transcript):


> Translation: "This is a group. Just like in Kubernetes cluster there are namespaces. In that namespace, however many people you want to give access to, however many resources you want to group together, combine together, that's what a project is in Argo."

### Real-World Scenario

**Before Projects (Everything in "default"):**
```
ArgoCD Instance
└── default project
    ├── frontend-app (owned by Team A)
    ├── backend-app (owned by Team B)
    ├── database-app (owned by Team C)
    └── payment-app (CRITICAL - Team D only!)
```

**Problem**: Everyone can see and modify everything. No isolation. Security nightmare.

**After Projects (Organized and Isolated):**
```
ArgoCD Instance
├── frontend-team project
│   ├── ui-app
│   └── landing-page-app
│   (Only frontend team has access)
│
├── backend-team project
│   ├── api-app
│   └── auth-service-app
│   (Only backend team has access)
│
└── production project
    ├── payment-app
    └── checkout-app
    (Only DevOps + approved developers)
```

**Result**: Clear boundaries, enforced access control, audit trail per project.

**After completing this chapter, you will:**
- Understand ArgoCD Projects architecture
- Create projects via declarative YAML
- Configure source repository restrictions
- Define destination cluster and namespace restrictions
- Implement role-based access control (RBAC) for projects
- Organize applications into logical groups
- Build multi-tenant ArgoCD environments

## 2. Concept Overview

### What is an ArgoCD Project?

**Definition**: An ArgoCD Project (AppProject) is a **logical grouping of applications** with **restrictions on source repositories, destination clusters, and RBAC policies**.

Think of it as a **security boundary** and **organizational unit** combined.

### Projects vs Namespaces Analogy

**From the transcript**, the instructor provides a perfect analogy:


> Translation: "Just like in Kubernetes cluster there are namespaces... similarly in Argo there are projects."

```
┌────────────────────────────────────────────────────────┐
│              Kubernetes Namespaces                     │
├────────────────────────────────────────────────────────┤
│  Namespace: dev                                        │
│  ├─ Pods, Services, Deployments                        │
│  ├─ ResourceQuotas (CPU/Memory limits)                 │
│  └─ RBAC: Only dev team can access                     │
│                                                        │
│  Namespace: prod                                       │
│  ├─ Pods, Services, Deployments                        │
│  ├─ ResourceQuotas (Higher limits)                     │
│  └─ RBAC: Only ops team can access                     │
└────────────────────────────────────────────────────────┘

        ↕️ Similar Concept ↕️

┌────────────────────────────────────────────────────────┐
│              ArgoCD Projects                           │
├────────────────────────────────────────────────────────┤
│  Project: frontend-team                                │
│  ├─ Applications: ui-app, landing-page                 │
│  ├─ Source Restrictions: Only frontend-repo            │
│  ├─ Destination Restrictions: Only dev/staging namespaces│
│  └─ RBAC: Only frontend team members                   │
│                                                        │
│  Project: production                                   │
│  ├─ Applications: payment-app, checkout-app            │
│  ├─ Source Restrictions: Only prod-repo                │
│  ├─ Destination Restrictions: Only prod cluster        │
│  └─ RBAC: Only ops team + approved developers          │
└────────────────────────────────────────────────────────┘
```

### Project Components

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: frontend-team
  namespace: argocd
spec:
  description: "This project holds new frontend apps"
  
  # SOURCE RESTRICTIONS: Where apps can pull manifests from
  sourceRepos:
    - https://github.com/myorg/frontend-repo
  
  # DESTINATION RESTRICTIONS: Where apps can deploy to
  destinations:
    - server: https://kubernetes.default.svc
      namespace: frontend
      name: dev-cluster
  
  # RESOURCE WHITELIST: What Kubernetes resources are allowed
  clusterResourceWhitelist:
    - group: '*'
      kind: '*'
  
  # NAMESPACE WHITELIST: Which namespaces are accessible
  namespaceResourceWhitelist:
    - group: '*'
      kind: '*'
  
  # RBAC: Roles and permissions
  roles:
    - name: frontend-admin
      policies:
        - p, proj:frontend-team:frontend-admin, applications, *, frontend-team/*, allow
```

### The Default Project

Every ArgoCD installation comes with a **default project**:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: default
  namespace: argocd
spec:
  sourceRepos:
    - '*'  # Any Git repository allowed
  destinations:
    - server: '*'  # Any cluster allowed
      namespace: '*'  # Any namespace allowed
  clusterResourceWhitelist:
    - group: '*'
      kind: '*'  # All resources allowed
```

**Characteristics of default project:**
- ✅ No restrictions (wide open)
- ✅ Useful for learning and testing
- ❌ Not suitable for production (security risk)
- ❌ No team isolation

## 3. Core Theory

### Project Restrictions: The Three Pillars

ArgoCD Projects enforce restrictions on three dimensions:

#### 1. Source Repositories (Where manifests come from)

```yaml
sourceRepos:
  - https://github.com/myorg/frontend-apps
  - https://github.com/myorg/shared-configs
```

**What this prevents:**
- ❌ Applications in this project cannot use manifests from `https://github.com/randomuser/malicious-repo`
- ✅ Only approved Git repositories are allowed

**Use Case**: Prevent developers from deploying untrusted code.

#### 2. Destination Clusters and Namespaces (Where apps deploy)

```yaml
destinations:
  - server: https://dev-cluster.example.com
    namespace: frontend-dev
  - server: https://dev-cluster.example.com
    namespace: frontend-staging
```

**What this prevents:**
- ❌ Applications in this project cannot deploy to production cluster
- ❌ Cannot deploy to backend team's namespace
- ✅ Isolated to specific environments

**Use Case**: Prevent accidental production deployments from dev teams.

#### 3. Kubernetes Resources (What types of resources)

```yaml
clusterResourceWhitelist:
  - group: 'apps'
    kind: Deployment
  - group: ''
    kind: Service
  - group: ''
    kind: ConfigMap

# Deny cluster-scoped resources like ClusterRole
clusterResourceBlacklist:
  - group: 'rbac.authorization.k8s.io'
    kind: ClusterRole
```

**What this prevents:**
- ❌ Applications cannot create ClusterRoles (cluster-scoped RBAC)
- ❌ Cannot create PersistentVolumes (cluster-scoped storage)
- ✅ Limited to safe, namespace-scoped resources

**Use Case**: Prevent privilege escalation attempts.

### RBAC Roles in Projects

**From the transcript**, the instructor explains roles:


> Translation: "Now what's most important is roles, because this is your group. What roles do you want to give to that group?"

**Role Structure:**

```yaml
roles:
  - name: frontend-admin
    description: Admin access for frontend team
    policies:
      - p, proj:frontend-team:frontend-admin, applications, *, frontend-team/*, allow
    groups:
      - frontend-team-admins  # SSO group from GitHub/LDAP
```

**Policy Format Explained:**

```
p, proj:<project>:<role>, <resource>, <action>, <object>, <effect>
│  │                      │           │         │         │
│  │                      │           │         │         └─ allow/deny
│  │                      │           │         └─ Application pattern
│  │                      │           └─ Action (get, create, update, delete, sync, override, *)
│  │                      └─ Resource type (applications, clusters, repositories, etc.)
│  └─ Subject (project:role)
└─ Policy type
```

**Example Policies:**

```yaml
# Full admin access to all apps in project
- p, proj:frontend-team:admin, applications, *, frontend-team/*, allow

# Read-only access to all apps
- p, proj:frontend-team:readonly, applications, get, frontend-team/*, allow

# Sync-only access (can trigger syncs but not create/delete apps)
- p, proj:frontend-team:deployer, applications, sync, frontend-team/*, allow
- p, proj:frontend-team:deployer, applications, get, frontend-team/*, allow
```

## 4. Step-by-Step Walkthrough

### Phase 1: Understand the Project Use Case

**From the transcript**, the instructor demonstrates creating a `frontend-team` project:


> Translation: "Let's say you created a project, frontend project. In that you created an application, online shop application."

**Scenario**: 
- **Team**: Frontend developers
- **Applications**: UI apps, landing pages
- **Allowed Repos**: Only `github.com/myorg/argocd-demos`
- **Allowed Destinations**: Dev cluster, frontend namespace
- **Access**: Frontend team admins can manage apps

### Phase 2: Create Project Directory Structure

**From the transcript**:


> Translation: "So I'll create a folder here using vim... mkdir projects... I'll go into projects"

```bash
# Create directory for project manifests
mkdir -p projects
cd projects

# Create project YAML file
vim project.yaml
```

### Phase 3: Construct the AppProject YAML

**Step 1: Start with API Version and Kind**

From the transcript:


> Translation: "What should your kind be? It should be brother, AppProject. Correct?"

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
```

**Where does this come from?**


> Translation: "Brother, where did you get this from? I'll tell you... If you go to ArgoCD In One Shot and if you go to the next chapter which is ArgoCD Features, and if you go to Projects, you'll find projects there."

**Official Source**: ArgoCD documentation → Projects section

**Step 2: Add Metadata**

```yaml
metadata:
  name: frontend-team
  namespace: argocd
```

**From the transcript**:


> Translation: "Namespace generally, whatever YAML files you create for ArgoCD, its namespace remains argocd."

**Key Point**: AppProject CR must be in `argocd` namespace (where ArgoCD components run).

**Step 3: Add Description**

From the transcript:


> Translation: "For example, if you want to give this project a description... put description here. This project holds new frontend frontend app."

```yaml
spec:
  description: "This project holds new frontend apps"
```

**Step 4: Configure Source Repositories**

From the transcript:


> Translation: "Now what is its source repo, source repository?... This was my repository, the argocd-demos one. So this demos repository, I'll put this one."

```yaml
  sourceRepos:
    - https://github.com/LondheShubham153/argocd-demos
```

**Note**: This is a list (can have multiple repositories)


> Translation: "So you can have source repositories, you can pull applications from multiple repositories."

**Step 5: Configure Destinations**

From the transcript:


> Translation: "Now comes your destination. So where is destination? Destination has your clusters."

```bash
# Get cluster URL
argocd cluster list
```

**Expected Output:**
```
SERVER                          NAME
https://kubernetes.default.svc  in-cluster
https://172.18.0.2:6443         argocd-cluster
```

**Add to YAML:**

```yaml
  destinations:
    - server: https://172.18.0.2:6443
      namespace: frontend
      name: dev-cluster
```

**From the transcript**:


> Translation: "In server, basically your ArgoCD server's private URL is there, and namespace if you want to put any namespace, let's say frontend, you can put that namespace."

**Step 6: Configure Resource Whitelists**

From the transcript:


> Translation: "Cluster resource whitelist means which groups, which resources do you want. Group means, look, I explained in Kubernetes One Shot. Apps/v1, v1 is a group. Inside v1 group you have Pod, Namespace, Service, all those things. Then inside apps you have Deployment"

```yaml
  clusterResourceWhitelist:
    - group: '*'
      kind: '*'
  
  namespaceResourceWhitelist:
    - group: '*'
      kind: '*'
```

**From the transcript**:


> Translation: "So I'll do this cluster resource whitelisting here, all types of things, all types of resources are allowed for me in cluster resources.... Now in namespace whitelist, which namespaces are allowed? So I'll allow all namespaces."

**Step 7: Add RBAC Roles**

**From the transcript**:


> Translation: "Now what's most important is roles, because this is your group. What roles do you want to give to that group? What kind of access you want to give, that stays here."

```yaml
  roles:
    - name: frontend-admin
      description: Admin access to frontend team applications
      policies:
        - p, proj:frontend-team:frontend-admin, applications, *, frontend-team/*, allow
      groups:
        - frontend-team-admins
```

**Policy Breakdown:**

```
p, proj:frontend-team:frontend-admin, applications, *, frontend-team/*, allow
   │                                  │              │   │                │
   │                                  │              │   │                └─ allow (grant access)
   │                                  │              │   └─ Pattern: all apps in this project
   │                                  │              └─ Action: * (all actions)
   │                                  └─ Resource: applications
   └─ Subject: project:role combination
```

**From the transcript**:


> Translation: "So I created a role named frontend admin where there are some policies... project, project name... frontend team and frontend admins, this role is allowed for this project."

### Phase 4: Complete Project YAML

**Full YAML file:**

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: frontend-team
  namespace: argocd
spec:
  description: "This project holds new frontend apps"
  
  # Source repositories whitelist
  sourceRepos:
    - https://github.com/LondheShubham153/argocd-demos
  
  # Destination clusters and namespaces
  destinations:
    - server: https://172.18.0.2:6443
      namespace: frontend
      name: dev-cluster
  
  # Cluster-scoped resource whitelist
  clusterResourceWhitelist:
    - group: '*'
      kind: '*'
  
  # Namespace-scoped resource whitelist
  namespaceResourceWhitelist:
    - group: '*'
      kind: '*'
  
  # RBAC roles
  roles:
    - name: frontend-admin
      description: Admin access to frontend team applications
      policies:
        - p, proj:frontend-team:frontend-admin, applications, *, frontend-team/*, allow
      groups:
        - frontend-team-admins
```

**From the transcript**, the instructor verifies:


> Translation: "Let me just cat project.yaml once. All things correct right? Yes, in source repos, repos, yes I think everything is looking good."

```bash
# Verify YAML syntax
cat project.yaml
```

### Phase 5: Apply the Project

```bash
# Apply the AppProject
kubectl apply -f project.yaml
```

**Expected Output:**
```
appproject.argoproj.io/frontend-team created
```

**Verify in ArgoCD UI:**

Navigate to: **Settings → Projects**

You'll see:

```
┌────────────────────────────────────────────────────────┐
│  Projects                           + NEW PROJECT      │
├────────────────────────────────────────────────────────┤
│  NAME            DESCRIPTION              APPLICATIONS  │
│  default         Default project          3 apps        │
│  frontend-team   This project holds...    0 apps        │
└────────────────────────────────────────────────────────┘
```

### Phase 6: Create Application in the Project

**Now create an application that belongs to this project:**

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: frontend-ui-app
  namespace: argocd
spec:
  project: frontend-team  # ← Specify the project!
  
  source:
    repoURL: https://github.com/LondheShubham153/argocd-demos
    targetRevision: main
    path: ui-approach/nginx
  
  destination:
    server: https://172.18.0.2:6443
    namespace: frontend
  
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

**Apply it:**

```bash
kubectl apply -f frontend-app.yaml
```

**Verification:**

```bash
# List applications in the project
argocd app list --project frontend-team
```

**Expected Output:**
```
NAME              CLUSTER                 NAMESPACE  PROJECT        STATUS  HEALTH
frontend-ui-app   https://172.18.0.2:...  frontend   frontend-team  Synced  Healthy
```

## 5. Practical Examples

### Example 1: Multi-Environment Project

**Scenario**: One project for dev and staging, separate project for production.

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: non-prod
  namespace: argocd
spec:
  description: "Development and Staging environments"
  
  sourceRepos:
    - https://github.com/myorg/*  # All repos in org
  
  destinations:
    # Dev cluster
    - server: https://dev-cluster.example.com
      namespace: '*'  # All namespaces in dev
    # Staging cluster
    - server: https://staging-cluster.example.com
      namespace: '*'  # All namespaces in staging
    # But NOT production!
  
  clusterResourceWhitelist:
    - group: '*'
      kind: '*'
  
  roles:
    - name: developer
      policies:
        - p, proj:non-prod:developer, applications, *, non-prod/*, allow
```

### Example 2: Restricted Production Project

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: production
  namespace: argocd
spec:
  description: "Production environment - restricted access"
  
  sourceRepos:
    - https://github.com/myorg/prod-manifests  # Only approved repo
  
  destinations:
    - server: https://prod-cluster.example.com
      namespace: production  # Only production namespace
  
  # Restrict to safe resources only
  clusterResourceWhitelist:
    - group: 'apps'
      kind: Deployment
    - group: ''
      kind: Service
    - group: ''
      kind: ConfigMap
    - group: ''
      kind: Secret
  
  # Deny cluster-scoped resources
  clusterResourceBlacklist:
    - group: 'rbac.authorization.k8s.io'
      kind: ClusterRole
    - group: ''
      kind: Namespace
  
  roles:
    - name: deployer
      description: Can only sync existing apps
      policies:
        - p, proj:production:deployer, applications, sync, production/*, allow
        - p, proj:production:deployer, applications, get, production/*, allow
      groups:
        - prod-deployers
    
    - name: admin
      description: Full control
      policies:
        - p, proj:production:admin, applications, *, production/*, allow
      groups:
        - prod-admins
```

### Example 3: Read-Only Project (Observability)

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: monitoring
  namespace: argocd
spec:
  description: "Read-only access for monitoring team"
  
  sourceRepos:
    - '*'  # Can see apps from any repo
  
  destinations:
    - server: '*'
      namespace: '*'  # Can see all clusters/namespaces
  
  roles:
    - name: viewer
      description: Read-only access to all applications
      policies:
        - p, proj:monitoring:viewer, applications, get, */*, allow
        # Note: No create, update, delete, sync permissions
      groups:
        - monitoring-team
```

## 6. Deep Dive

### Complete AppProject Specification

```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: my-project
  namespace: argocd
  
spec:
  description: "Project description"
  
  # Source repository restrictions
  sourceRepos:
    - https://github.com/myorg/repo1
    - https://github.com/myorg/repo2
    - 'https://github.com/myorg/*'  # Wildcard support
  
  # Destination restrictions
  destinations:
    - server: https://kubernetes.default.svc
      namespace: my-namespace
      name: my-cluster-name  # Optional: friendly name
  
  # Cluster-scoped resources (requires cluster RBAC)
  clusterResourceWhitelist:
    - group: 'apps'
      kind: Deployment
    - group: ''
      kind: Service
  
  clusterResourceBlacklist:
    - group: '*'
      kind: '*'
  
  # Namespace-scoped resources
  namespaceResourceWhitelist:
    - group: '*'
      kind: '*'
  
  namespaceResourceBlacklist:
    - group: ''
      kind: Secret  # Prevent viewing secrets
  
  # RBAC roles
  roles:
    - name: admin
      description: "Admin role"
      policies:
        - p, proj:my-project:admin, applications, *, my-project/*, allow
      groups:
        - my-oidc-group
        - my-ldap-group
    
    - name: readonly
      description: "Read-only role"
      policies:
        - p, proj:my-project:readonly, applications, get, my-project/*, allow
  
  # Sync windows (time-based restrictions)
  syncWindows:
    - kind: allow
      schedule: '0 22 * * *'  # Allow at 10 PM daily
      duration: 1h
      applications:
        - '*'
    - kind: deny
      schedule: '0 0 * * 0'  # Deny on Sundays
      duration: 24h
      namespaces:
        - production
  
  # Orphaned resources (resources not in Git)
  orphanedResources:
    warn: true  # Warn about orphaned resources
```

### Policy Language Deep Dive

**Format:**
```
<policy-type>, <subject>, <resource>, <action>, <object>, <effect>
```

**Examples:**

```yaml
# Allow all actions on all applications in project
- p, proj:my-project:admin, applications, *, my-project/*, allow

# Allow only get and sync
- p, proj:my-project:deployer, applications, get, my-project/*, allow
- p, proj:my-project:deployer, applications, sync, my-project/*, allow

# Allow specific application
- p, proj:my-project:dev, applications, *, my-project/my-app, allow

# Deny delete action
- p, proj:my-project:junior-dev, applications, delete, my-project/*, deny
```

**Actions available:**
- `get` - View application
- `create` - Create new application
- `update` - Modify application
- `delete` - Delete application
- `sync` - Trigger sync
- `override` - Override sync options
- `action` - Execute resource actions (restart, etc.)
- `*` - All actions

## 7. Trade-offs & Pitfalls

### Pitfall 1: Application Restricted by Project

**Problem**: Application fails to create because it violates project restrictions.

**Error:**
```
application spec is invalid: InvalidSpecError: 
application repo https://github.com/untrusted/repo is not permitted in project 'frontend-team'
```

**Solution**: Either:
1. Add the repository to project's `sourceRepos`
2. Move application to a different project
3. Use `default` project (if appropriate)

### Pitfall 2: Wrong Namespace for AppProject

**Problem**: Creating AppProject in wrong namespace.

**Wrong:**
```yaml
metadata:
  name: my-project
  namespace: default  # ❌ Wrong!
```

**Correct:**
```yaml
metadata:
  name: my-project
  namespace: argocd  # ✅ Must be argocd
```

### Pitfall 3: Overly Restrictive Whitelists

**Problem**: Application can't deploy because required resources are not whitelisted.

**Error:**
```
resource Ingress is not permitted in project
```

**Solution**: Add resource to whitelist:

```yaml
clusterResourceWhitelist:
  - group: 'networking.k8s.io'
    kind: Ingress
```

### Pitfall 4: Forgetting to Update Application's Project Field

**Problem**: Application created but still uses `default` project.

**Check:**
```bash
argocd app get my-app | grep Project
```

**Output:**
```
Project:  default  # ❌ Not using your new project!
```

**Fix:**
```yaml
spec:
  project: frontend-team  # ✅ Specify the project
```

## 8. Mental Models & Analogies

### The Office Building Analogy

Think of ArgoCD as an **office building** with multiple **departments**:

```
Office Building (ArgoCD Instance)
├── Floor 1 (frontend-team project)
│   ├── Badge access: Only frontend team
│   ├── Allowed files: Only frontend Git repos
│   ├── Can deploy to: Only dev/staging floors
│   └── Offices (applications): UI app, Landing page
│
├── Floor 2 (backend-team project)
│   ├── Badge access: Only backend team
│   ├── Allowed files: Only backend Git repos
│   ├── Can deploy to: Only dev/staging floors
│   └── Offices (applications): API app, Auth service
│
└── Executive Floor (production project)
    ├── Badge access: Only executives + approved staff
    ├── Allowed files: Only approved prod repos
    ├── Can deploy to: Only production floor
    └── Offices (applications): Payment app, Critical services
```

**Key insights:**
- **Projects = Floors**: Physical isolation and access control
- **RBAC = Badge system**: Who can enter which floor
- **Source repos = File cabinets**: Only approved files allowed on each floor
- **Destinations = Deploy targets**: Each floor can only deploy to specific locations

### The Restaurant Kitchen Analogy

```
Restaurant (ArgoCD)
├── Dessert Station (dessert-project)
│   ├── Chefs: Pastry team only
│   ├── Ingredients: Only dessert recipes (repos)
│   ├── Service areas: Only dessert section
│   └── Dishes: Cakes, pastries (applications)
│
├── Main Kitchen (main-course-project)
│   ├── Chefs: Main course team
│   ├── Ingredients: Main course recipes
│   ├── Service areas: Main dining area
│   └── Dishes: Entrees, sides (applications)
│
└── Fine Dining (vip-project)
    ├── Chefs: Head chef + approved sous chefs
    ├── Ingredients: Premium recipes only
    ├── Service areas: VIP room only
    └── Dishes: Exclusive menu (critical apps)
```

**Projects enforce:**
- Who can cook (RBAC)
- What recipes to use (source repos)
- Where to serve (destinations)

## 9. Troubleshooting Guide

### Issue 1: "Project Not Found" When Creating Application

**Symptoms**:
```
application spec is invalid: InvalidSpecError: 
application references project frontend-team which does not exist
```

**Diagnosis**: Project doesn't exist or name mismatch.

**Solution:**

```bash
# List all projects
kubectl get appproject -n argocd

# If missing, create it
kubectl apply -f project.yaml

# Verify name matches
kubectl get appproject frontend-team -n argocd
```

### Issue 2: "Permission Denied" When Syncing Application

**Symptoms**: User can see application but cannot sync it.

**Diagnosis**: User's role lacks sync permission.

**Solution**: Update project roles:

```yaml
roles:
  - name: deployer
    policies:
      - p, proj:my-project:deployer, applications, sync, my-project/*, allow
      - p, proj:my-project:deployer, applications, get, my-project/*, allow
```

Then assign user to the role (via SSO groups or local users).

### Issue 3: Application Shows "Unknown" Health Status

**Symptoms**: Application deployed but health shows "Unknown".

**Diagnosis**: Required resource type not in whitelist.

**Solution:**

```bash
# Check application events
argocd app get my-app

# Look for resource permission errors
# Add missing resource to project whitelist
```

### Issue 4: Can't Delete Project (Has Applications)

**Symptoms**:
```
error deleting project: project has applications
```

**Solution:**

```bash
# Delete all applications in project first
argocd app list --project my-project
argocd app delete app1 app2 app3

# Or move apps to another project
argocd app set app1 --project default

# Then delete project
kubectl delete appproject my-project -n argocd
```

## 10. Key Takeaways

✅ **Projects are logical groupings** of applications with security boundaries

✅ **Three restriction dimensions**: Source repos, destination clusters/namespaces, resource types

✅ **RBAC via roles**: Fine-grained access control per project

✅ **AppProject CRD**: Created in `argocd` namespace, similar to Application CR

✅ **Multi-tenancy enabler**: Different teams can safely share one ArgoCD instance

✅ **Security best practice**: Never use `default` project in production

✅ **Applications reference projects**: `spec.project` field links app to project

✅ **Foundation for advanced features**: App-of-Apps, ApplicationSets build on projects

## 11. Practice Exercises

### Exercise 1: Create a Three-Project Setup

**Task**: Create projects for dev, staging, and production with appropriate restrictions.

```yaml
# Your task: Create three AppProject YAMLs
# 1. dev-project: Allow all repos, only dev cluster
# 2. staging-project: Allow all repos, only staging cluster
# 3. prod-project: Allow only prod-repo, only prod cluster, restricted resources

# Apply all three and verify
```

### Exercise 2: Test Project Restrictions

**Setup**: Create a project with restricted source repos.

**Task**:
1. Create project that only allows `github.com/myorg/approved-repo`
2. Try to create application using `github.com/untrusted/repo`
3. Document the error message
4. Fix by using approved repo

### Exercise 3: RBAC Policy Creation

**Task**: Create a project with three roles:
- `admin`: Full access
- `deployer`: Can sync but not create/delete
- `viewer`: Read-only

**Verification**:
```bash
# Test each role's permissions
argocd proj role list my-project
```

## 12. Further Reading

### Next Chapter
**Chapter 21: App-of-Apps Pattern** – Learn how to manage multiple applications using a meta-application, building on your project knowledge for scalable application management.

### Key Commands Reference

```bash
# Project Management
kubectl apply -f project.yaml                 # Create project
kubectl get appproject -n argocd              # List projects
kubectl get appproject <name> -n argocd -o yaml  # Get project YAML
kubectl describe appproject <name> -n argocd  # Describe project
kubectl delete appproject <name> -n argocd    # Delete project

# ArgoCD CLI
argocd proj list                              # List projects
argocd proj get <name>                        # Get project details
argocd proj role list <project>               # List roles in project
argocd app list --project <name>              # List apps in project

# Application with Project
argocd app create <name> --project <project>  # Create app in project
argocd app set <name> --project <project>     # Move app to project
```

### Official Documentation

- [Projects Overview](https://argo-cd.readthedocs.io/en/stable/user-guide/projects/)
- [AppProject Specification](https://argo-cd.readthedocs.io/en/stable/operator-manual/project.yaml)
- [RBAC Configuration](https://argo-cd.readthedocs.io/en/stable/operator-manual/rbac/)

---

**Remember**: Projects are your organization's structure within ArgoCD. Design them around your team structure, not your application structure. Good project design scales with your organization!
