# Chapter 22: ApplicationSets - Template-Based Multi-App Deployment

## Prerequisites
- Completed Chapter 20: App of Apps Pattern
- Understanding of Application CRD structure
- Familiarity with YAML templating concepts
- ArgoCD installation with ApplicationSet controller enabled (v2.3+)

## Introduction

### Why This Topic Matters
Imagine you need to deploy 50 applications to ArgoCD. With the App of Apps pattern, you'd write 50 individual Application YAML files manually. That's repetitive, error-prone, and tedious. ApplicationSets solve this problem by introducing **template-based application generation**. You define one template and let ArgoCD generate multiple applications automatically based on a list, Git repository structure, or other dynamic sources.

As the instructor explains:
> *Translation: "If you had to create 50 more apps, you'd write 50 more YAMLs which is very wrong. What can you do? You can create one template."*

This chapter teaches you ApplicationSets—a powerful ArgoCD feature that dramatically reduces configuration overhead and enables dynamic application management at scale.

## Concept Overview

### What are ApplicationSets?

ApplicationSets are a **declarative way to create multiple Applications from a single template**:
1. You define an **ApplicationSet CRD** (Custom Resource Definition)
2. Specify **generators** that produce a list of parameters
3. Create an **Application template** using those parameters
4. ArgoCD automatically generates individual Applications

### The Transformation

**Before (App of Apps - Manual YAMLs)**:
```
apps/
├── nginx-app.yaml       # Manually written
├── apache-app.yaml      # Manually written
├── online-shop.yaml     # Manually written
└── redis-app.yaml       # Manually written
```

**After (ApplicationSet - Template-Based)**:
```
applicationset.yaml      # One template generates all apps!
```

### The Problem It Solves

The instructor captures this perfectly:
> *Translation: "How did you create these apps? You manually wrote this YAML. This YAML, this YAML, and if tomorrow you had to create 50 more apps, you'd write 50 more YAMLs"*

ApplicationSets eliminate this repetition by generating applications dynamically from templates.

## Core Theory

### ApplicationSet Architecture

```
┌─────────────────────────────────────┐
│       ApplicationSet CRD            │
│                                     │
│  ┌──────────────┐  ┌─────────────┐ │
│  │  Generators  │→ │  Template   │ │
│  └──────────────┘  └─────────────┘ │
└───────────────┬─────────────────────┘
                │
                │ Generates
                ▼
    ┌───────────────────────────┐
    │   Multiple Applications   │
    │                           │
    │  ┌─────┐  ┌─────┐  ┌─────┐│
    │  │App1 │  │App2 │  │App3 ││
    │  └─────┘  └─────┘  └─────┘│
    └───────────────────────────┘
```

### The Three Custom Resource Types

As the instructor explains:
> *Translation: "Until now, what kinds have we seen? We saw Application kind, AppProject kind, and ApplicationSet kind. So you've seen these three kinds."*

1. **Application** (`kind: Application`) - Individual app deployment
2. **AppProject** (`kind: AppProject`) - Multi-tenancy and RBAC
3. **ApplicationSet** (`kind: ApplicationSet`) - Template-based app generation

### Basic ApplicationSet Structure

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: demo-list
  namespace: argocd
spec:
  generators:
    - list:
        elements:
          - app: nginx
            path: ui-approach/nginx
          - app: apache
            path: cli-approach/apache
          - app: online-shop
            path: declarative-approach/online-shop
  
  template:
    metadata:
      name: '{{app}}'
    spec:
      project: default
      source:
        repoURL: https://github.com/LondheShubham153/argocd-demos
        targetRevision: HEAD
        path: '{{path}}'
      destination:
        server: https://kubernetes.default.svc
        namespace: default
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
```

### How It Works

The instructor describes the mechanism beautifully:
> *Translation: "The generator will inject these variables into the template, and that template works like—put potatoes in this side, gold comes out the other side"*

**The Process**:
1. **Generator produces parameters**: `[{app: nginx, path: ui-approach/nginx}, {app: apache, path: cli-approach/apache}, ...]`
2. **Template substitutes variables**: `{{app}}` becomes `nginx`, `{{path}}` becomes `ui-approach/nginx`
3. **ArgoCD creates Applications**: Individual Application CRDs are generated for each element

### Generator Types

ArgoCD supports multiple generator types:

1. **List Generator**: Hardcoded list of parameters
2. **Git Generator**: Discover applications from Git repository structure
3. **Cluster Generator**: Generate apps for each registered cluster
4. **Matrix Generator**: Combine multiple generators
5. **Merge Generator**: Advanced composition

This chapter focuses primarily on **List Generator** and introduces **Git Generator**.

## Step-by-Step Walkthrough

### Scenario Setup
We'll create an ApplicationSet that deploys three applications (nginx, apache, online-shop) using a single template definition.

### Step 1: Understand the Application Pattern

First, examine what you want to generate. Here's what individual Applications look like:

**nginx-app.yaml**:
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: nginx
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/LondheShubham153/argocd-demos
    targetRevision: HEAD
    path: ui-approach/nginx
  destination:
    server: https://kubernetes.default.svc
    namespace: default
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

**apache-app.yaml**:
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: apache
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/LondheShubham153/argocd-demos
    targetRevision: HEAD
    path: cli-approach/apache  # Different path
  destination:
    server: https://kubernetes.default.svc
    namespace: default
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

**Notice the pattern**: Everything is the same except `metadata.name` and `source.path`. This is perfect for templating!

### Step 2: Identify Variables

Extract the varying parts:
- **Variable 1**: Application name (`nginx`, `apache`, `online-shop`)
- **Variable 2**: Path in repository (`ui-approach/nginx`, `cli-approach/apache`, `declarative-approach/online-shop`)

### Step 3: Create ApplicationSet with List Generator

Create the ApplicationSet YAML:

```bash
vim list-generator.yaml
```

**list-generator.yaml**:
```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: demo-list
  namespace: argocd
spec:
  generators:
    - list:
        elements:
          - app: nginx
            path: ui-approach/nginx
          - app: apache
            path: cli-approach/apache
          - app: online-shop
            path: declarative-approach/online-shop
  
  template:
    metadata:
      name: '{{app}}-list'  # Will become: nginx-list, apache-list, online-shop-list
    spec:
      project: default
      
      source:
        repoURL: https://github.com/LondheShubham153/argocd-demos
        targetRevision: HEAD
        path: '{{path}}'  # Variable substitution
      
      destination:
        server: https://172.18.0.2:6443  # Your ArgoCD cluster URL
        namespace: default
      
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
        syncOptions:
          - CreateNamespace=true
```

### Step 4: Understand Template Variable Substitution

The template uses **Go template syntax** with double curly braces:

- `{{app}}` - Replaced with `app` value from generator
- `{{path}}` - Replaced with `path` value from generator

**For the first element**:
```yaml
- app: nginx
  path: ui-approach/nginx
```

**Generates**:
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: nginx-list
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/LondheShubham153/argocd-demos
    targetRevision: HEAD
    path: ui-approach/nginx
  destination:
    server: https://172.18.0.2:6443
    namespace: default
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
      - CreateNamespace=true
```

### Step 5: Get Cluster URL

Determine your target cluster URL:
```bash
argocd cluster list
```

Output:
```
SERVER                          NAME        VERSION  STATUS   MESSAGE
https://kubernetes.default.svc  in-cluster  1.27     Healthy  
https://172.18.0.2:6443         kind-kind   1.27     Healthy  
```

Update `destination.server` in your ApplicationSet template with the appropriate URL.

### Step 6: Update Repository URL

Replace the repository URL with your GitHub username:
```yaml
source:
  repoURL: https://github.com/YourUsername/argocd-demos
```

### Step 7: Deploy the ApplicationSet

Apply the ApplicationSet:
```bash
kubectl apply -f list-generator.yaml -n argocd
```

Expected output:
```
applicationset.argoproj.io/demo-list created
```

### Step 8: Verify Generated Applications

List all applications:
```bash
argocd app list
```

Output:
```
NAME            CLUSTER                     NAMESPACE  PROJECT  STATUS  HEALTH
nginx-list      https://172.18.0.2:6443     default    default  Synced  Healthy
apache-list     https://172.18.0.2:6443     default    default  Synced  Healthy
online-shop-list https://172.18.0.2:6443    default    default  Synced  Healthy
```

**Three applications created from one ApplicationSet!**

### Step 9: Verify in ArgoCD UI

Navigate to ArgoCD UI:
- You'll see three applications: `nginx-list`, `apache-list`, `online-shop-list`
- All show their destination as your ArgoCD cluster
- All are syncing from their respective Git paths

### Step 10: Add a Fourth Application Dynamically

Edit the ApplicationSet:
```bash
kubectl edit applicationset demo-list -n argocd
```

Add a new element to the list:
```yaml
spec:
  generators:
    - list:
        elements:
          - app: nginx
            path: ui-approach/nginx
          - app: apache
            path: cli-approach/apache
          - app: online-shop
            path: declarative-approach/online-shop
          - app: redis    # New application!
            path: databases/redis
```

Save and exit. ArgoCD automatically generates the fourth application:
```bash
argocd app list | grep redis
```

Output:
```
redis-list      https://172.18.0.2:6443     default    default  Synced  Healthy
```

**No separate YAML file needed—just update the list!**

## Practical Examples

### Example 1: Multi-Cluster Deployment with ApplicationSet

Deploy the same applications to multiple clusters:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: multi-cluster-apps
  namespace: argocd
spec:
  generators:
    - list:
        elements:
          - cluster: https://kubernetes.default.svc
            env: dev
          - cluster: https://172.18.0.2:6443
            env: staging
          - cluster: https://172.18.0.3:6443
            env: prod
  
  template:
    metadata:
      name: 'myapp-{{env}}'
    spec:
      project: default
      source:
        repoURL: https://github.com/your-org/myapp
        targetRevision: HEAD
        path: k8s/
      destination:
        server: '{{cluster}}'
        namespace: '{{env}}'
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
```

This creates:
- `myapp-dev` → dev cluster
- `myapp-staging` → staging cluster
- `myapp-prod` → prod cluster

### Example 2: Git Directory Generator

Automatically discover applications from Git repository structure:

**Repository structure**:
```
my-apps/
├── nginx/
│   └── deployment.yaml
├── apache/
│   └── deployment.yaml
└── redis/
    └── deployment.yaml
```

**ApplicationSet**:
```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: git-directory-generator
  namespace: argocd
spec:
  generators:
    - git:
        repoURL: https://github.com/your-org/my-apps
        revision: HEAD
        directories:
          - path: '*'  # Match all directories
  
  template:
    metadata:
      name: '{{path.basename}}'  # nginx, apache, redis
    spec:
      project: default
      source:
        repoURL: https://github.com/your-org/my-apps
        targetRevision: HEAD
        path: '{{path}}'
      destination:
        server: https://kubernetes.default.svc
        namespace: '{{path.basename}}'
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
```

ArgoCD automatically creates applications for every directory in the repository!

### Example 3: Cluster Generator

Generate applications for every registered cluster:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: cluster-generator
  namespace: argocd
spec:
  generators:
    - clusters: {}  # Use all registered clusters
  
  template:
    metadata:
      name: 'guestbook-{{name}}'
    spec:
      project: default
      source:
        repoURL: https://github.com/argoproj/argocd-example-apps
        targetRevision: HEAD
        path: guestbook
      destination:
        server: '{{server}}'
        namespace: guestbook
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
```

This deploys `guestbook` to **every cluster** ArgoCD knows about!

### Example 4: Matrix Generator (Advanced)

Combine multiple generators:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: matrix-generator
  namespace: argocd
spec:
  generators:
    - matrix:
        generators:
          - list:
              elements:
                - app: frontend
                - app: backend
          - list:
              elements:
                - env: dev
                - env: staging
                - env: prod
  
  template:
    metadata:
      name: '{{app}}-{{env}}'
    spec:
      project: default
      source:
        repoURL: https://github.com/your-org/myapp
        targetRevision: HEAD
        path: '{{app}}/{{env}}'
      destination:
        server: https://kubernetes.default.svc
        namespace: '{{app}}-{{env}}'
      syncPolicy:
        automated:
          prune: true
          selfHeal: true
```

This creates **6 applications** (2 apps × 3 environments):
- frontend-dev
- frontend-staging
- frontend-prod
- backend-dev
- backend-staging
- backend-prod

### Example 5: Template with Advanced Go Templating

Use conditional logic and functions:

```yaml
template:
  metadata:
    name: '{{app}}'
    labels:
      environment: '{{env}}'
  spec:
    project: '{{if eq .env "prod"}}production{{else}}default{{end}}'
    source:
      repoURL: https://github.com/your-org/myapp
      targetRevision: HEAD
      path: '{{app}}'
      helm:
        parameters:
          - name: replicaCount
            value: '{{if eq .env "prod"}}5{{else}}2{{end}}'
    destination:
      server: https://kubernetes.default.svc
      namespace: '{{app}}-{{env}}'
```

This uses different projects and replica counts based on environment!

## Deep Dive

### Generator Priority and Ordering

When multiple generators are used, they execute in order:

```yaml
generators:
  - list:  # Generator 1
      elements: [...]
  - git:   # Generator 2
      repoURL: ...
```

Each generator produces parameters independently. Use **matrix** or **merge** generators to combine them.

### Template Functions Available

ApplicationSets support Go template functions:

**String manipulation**:
- `{{.app | upper}}` → NGINX
- `{{.app | lower}}` → nginx
- `{{.app | replace "-" "_"}}` → nginx_app

**Conditional logic**:
```yaml
{{if eq .env "prod"}}
  replicas: 5
{{else}}
  replicas: 2
{{end}}
```

**Path manipulation**:
- `{{path.basename}}` → nginx (from path/to/nginx)
- `{{path.basenameNormalized}}` → nginx (normalized for DNS)

### ApplicationSet Controller

The ApplicationSet controller runs as a separate component:

```bash
kubectl get pods -n argocd | grep applicationset
```

Output:
```
argocd-applicationset-controller-xxx   1/1   Running
```

**What it does**:
1. Watches ApplicationSet CRDs
2. Evaluates generators
3. Renders templates with parameters
4. Creates/updates/deletes Application CRDs
5. Reconciles every 3 minutes by default

### Sync Policy Behavior

ApplicationSets respect Application-level sync policies:

```yaml
template:
  spec:
    syncPolicy:
      automated:
        prune: true
        selfHeal: true
```

Each generated Application inherits this policy independently. You can:
- **Auto-sync all**: Set automated in template
- **Manual sync all**: Omit syncPolicy in template
- **Mixed**: Use template logic to conditionally set syncPolicy

### Deleting ApplicationSets

When you delete an ApplicationSet, by default:
1. ApplicationSet is deleted
2. Generated Applications remain (orphaned)

To delete Applications along with the ApplicationSet:

```yaml
metadata:
  finalizers:
    - resources-finalizer.argocd.argoproj.io
```

Or use `--cascade` flag:
```bash
kubectl delete applicationset demo-list -n argocd --cascade=foreground
```

### Performance Considerations

**Large-scale ApplicationSets**:
- Generating 100+ applications is possible but slower
- Each Application creates watch on Git repository
- Use `syncPolicy.retry.limit` to avoid thundering herd on sync failures

**Generator refresh intervals**:
```yaml
spec:
  generators:
    - git:
        repoURL: ...
        requeueAfterSeconds: 300  # Check Git every 5 minutes
```

Lower values increase load but improve responsiveness.

### Security Implications

ApplicationSets can generate Applications across projects:

```yaml
template:
  spec:
    project: '{{project}}'  # Dynamic project assignment
```

**Risk**: If generator source is compromised, attacker could create Applications in restricted projects.

**Mitigation**: Use AppProject restrictions:
```yaml
apiVersion: argoproj.io/v1alpha1
kind: AppProject
metadata:
  name: production
spec:
  # Only allow specific ApplicationSets
  sourceRepos:
    - https://github.com/trusted-org/*
```

## Trade-offs & Pitfalls

### Common Pitfalls

#### Pitfall 1: Template Variable Typos

**Problem**:
```yaml
template:
  metadata:
    name: '{{ap}}'  # Typo! Should be {{app}}
```

**Result**: Application name becomes literal `{{ap}}`, not the substituted value.

**Solution**: Validate templates carefully. Use `argocd app list` to verify generated names.

#### Pitfall 2: Missing Variables in Generator

**Problem**:
```yaml
generators:
  - list:
      elements:
        - app: nginx
          # Missing 'path' variable!
```

**Template uses**:
```yaml
path: '{{path}}'  # Undefined variable!
```

**Result**: Applications created with empty or literal `{{path}}` in their spec, causing sync failures.

**Solution**: Ensure all template variables are provided by generators.

#### Pitfall 3: Name Collisions

**Problem**:
```yaml
template:
  metadata:
    name: 'myapp'  # Same name for all generated apps!
```

**Result**: Only one Application is created because names must be unique. Others are skipped.

**Solution**: Always use generator variables in names:
```yaml
name: 'myapp-{{env}}-{{cluster}}'
```

#### Pitfall 4: Forgetting to Update Cluster URLs

**Problem**:
```yaml
destination:
  server: https://172.18.0.2:6443  # Hardcoded Kind cluster IP
```

**Issue**: IP changes when Kind cluster is recreated.

**Solution**: Use `in-cluster` URL or parameterize cluster selection:
```yaml
destination:
  server: '{{clusterUrl}}'
```

#### Pitfall 5: Over-Complicated Templates

**Problem**: Using too much logic in templates makes them hard to debug:
```yaml
name: '{{if eq .env "prod"}}{{.app}}-production{{else if eq .env "staging"}}{{.app}}-stg{{else}}{{.app}}-dev{{end}}'
```

**Solution**: Keep templates simple. Use generator preprocessing or separate ApplicationSets for complex logic.

### Trade-offs

#### Pro: Massive Scale
✅ Generate 100+ applications from one template  
✅ Dynamic discovery from Git repositories  
✅ Automatic application creation for new clusters

#### Con: Debugging Complexity
❌ Template errors affect all generated applications  
❌ Harder to troubleshoot individual app issues  
❌ Changes to ApplicationSet trigger bulk updates

#### Pro: DRY Principle
✅ No duplicate YAML files  
✅ Single source of truth for application structure  
✅ Easy to enforce standards across all apps

#### Con: Learning Curve
❌ Go template syntax can be confusing  
❌ Multiple generator types to understand  
❌ Requires planning template structure upfront

#### Pro: GitOps Excellence
✅ Git repository structure drives application creation  
✅ Adding new app = adding new directory  
✅ Perfect for monorepo structures

#### Con: Less Granular Control
❌ All generated apps share same template structure  
❌ Hard to customize one app without affecting others  
❌ May need multiple ApplicationSets for different app types

### When to Use vs. Avoid

**Use ApplicationSets when:**
- Managing 10+ similar applications
- Applications follow consistent structure
- Need dynamic discovery from Git
- Want to deploy same app to multiple clusters/environments

**Avoid when:**
- Managing 2-3 applications (overhead not justified)
- Applications are highly customized
- Team unfamiliar with Go templates
- Need fine-grained control over each application

**Consider App of Apps when:**
- Need maximum flexibility per application
- Applications are heterogeneous
- Team prefers explicit configuration

## Mental Models & Analogies

### Analogy 1: The Cookie Cutter Factory

As the instructor describes:
> *"Put potatoes in this side, gold comes out the other side—with this scheme, put app and path in this side, application files come out the other side"*

- **ApplicationSet** = Cookie cutter mold
- **Template** = Cookie shape
- **Generator** = Dough (raw ingredients)
- **Generated Applications** = Perfectly shaped cookies

One mold (template) produces many identical-shaped cookies (applications), but each cookie can have different flavors (paths, namespaces) based on the dough (generator parameters).

### Analogy 2: The Mail Merge

Think of ApplicationSets like a mail merge in a word processor:

- **Template** = Letter template ("Dear {{name}}, you won {{prize}}...")
- **Generator** = Spreadsheet with names and prizes
- **Generated Applications** = Individual personalized letters

You write one letter template, and the system generates hundreds of personalized letters automatically.

### Analogy 3: The Manufacturing Assembly Line

- **ApplicationSet** = Assembly line configuration
- **Template** = Product blueprint
- **Generator** = Parts catalog
- **ApplicationSet Controller** = Assembly line workers

The assembly line (ApplicationSet controller) takes parts from the catalog (generator), follows the blueprint (template), and produces finished products (Applications) automatically without manual intervention.

## Troubleshooting Guide

### Issue 1: ApplicationSet Created But No Applications Generated

**Symptoms**:
- ApplicationSet exists: `kubectl get applicationset -n argocd`
- No Applications created: `argocd app list` is empty

**Diagnosis**:
```bash
kubectl describe applicationset demo-list -n argocd
kubectl logs -n argocd deployment/argocd-applicationset-controller
```

**Common Causes**:
1. Generator produces no results (empty list, Git path doesn't exist)
2. Template syntax errors
3. ApplicationSet controller not running

**Solution**:
```bash
# 1. Verify generator produces results
kubectl get applicationset demo-list -n argocd -o yaml | grep -A 20 generators

# 2. Check controller logs for errors
kubectl logs -n argocd -l app.kubernetes.io/name=argocd-applicationset-controller

# 3. Ensure controller is running
kubectl get pods -n argocd | grep applicationset

# 4. Test with minimal ApplicationSet
cat <<EOF | kubectl apply -f -
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: test
  namespace: argocd
spec:
  generators:
    - list:
        elements:
          - app: test
  template:
    metadata:
      name: '{{app}}'
    spec:
      project: default
      source:
        repoURL: https://github.com/argoproj/argocd-example-apps
        targetRevision: HEAD
        path: guestbook
      destination:
        server: https://kubernetes.default.svc
        namespace: default
EOF
```

### Issue 2: Generated Applications Have Wrong Names

**Symptoms**:
- Applications created with names like `{{app}}-list` literally

**Diagnosis**:
```bash
argocd app list
# Shows: {{app}}-list instead of nginx-list
```

**Cause**: Template variables not being substituted.

**Solution**:
```bash
# Check ApplicationSet template syntax
kubectl get applicationset demo-list -n argocd -o yaml

# Ensure variables are in single quotes:
# Correct: name: '{{app}}'
# Wrong: name: {{app}}  # Unquoted
# Wrong: name: "{{app}}"  # Double quotes can cause issues

# Fix template:
kubectl edit applicationset demo-list -n argocd
# Update to: name: '{{app}}-list'
```

### Issue 3: Applications Stuck in "Unknown" Status

**Symptoms**:
- Applications created by ApplicationSet
- All show "Unknown" health and sync status

**Diagnosis**:
```bash
argocd app get nginx-list
# Check status and errors
```

**Common Causes**:
1. Invalid cluster URL in template
2. Repository URL doesn't exist
3. Path in repository doesn't exist

**Solution**:
```bash
# 1. Verify cluster URL
argocd cluster list
# Update ApplicationSet template with correct URL

# 2. Verify repository access
git clone https://github.com/your-username/argocd-demos
cd argocd-demos
ls -la ui-approach/nginx  # Verify path exists

# 3. Fix ApplicationSet
kubectl edit applicationset demo-list -n argocd
# Update repository URL and paths
```

### Issue 4: Deleting ApplicationSet Doesn't Delete Applications

**Symptoms**:
- ApplicationSet deleted
- Generated Applications still exist (orphaned)

**Diagnosis**:
```bash
kubectl get applicationset -n argocd
# ApplicationSet gone

argocd app list
# Applications still present
```

**Cause**: Default behavior is to orphan Applications when ApplicationSet is deleted.

**Solution**:
```bash
# Delete Applications manually
argocd app delete nginx-list apache-list online-shop-list

# Or delete ApplicationSet with cascade
kubectl delete applicationset demo-list -n argocd --cascade=foreground

# Or add finalizer before deletion (preventive)
kubectl patch applicationset demo-list -n argocd --type=merge -p '{
  "metadata": {
    "finalizers": ["resources-finalizer.argocd.argoproj.io"]
  }
}'
```

### Issue 5: Template Changes Not Reflected in Applications

**Symptoms**:
- Updated ApplicationSet template
- Generated Applications don't change

**Diagnosis**:
```bash
kubectl get application nginx-list -n argocd -o yaml
# Check if spec matches new template
```

**Cause**: ApplicationSet controller hasn't reconciled yet (default 3 minutes).

**Solution**:
```bash
# 1. Force reconciliation by adding annotation
kubectl annotate applicationset demo-list -n argocd \
  argocd.argoproj.io/refresh=normal --overwrite

# 2. Or restart ApplicationSet controller
kubectl rollout restart deployment/argocd-applicationset-controller -n argocd

# 3. Wait and verify
sleep 10
kubectl get application nginx-list -n argocd -o yaml | grep -A 5 spec
```

## Key Takeaways

1. **ApplicationSets generate multiple Applications from a single template** - write one YAML, create dozens of applications automatically.

2. **Three CRD kinds in ArgoCD**: Application (individual apps), AppProject (multi-tenancy), ApplicationSet (template-based generation).

3. **Generators produce parameters for templates** - List, Git, Cluster, Matrix, and Merge generators provide dynamic input.

4. **Templates use Go template syntax with `{{variable}}`** - double curly braces substitute values from generators.

5. **ApplicationSets dramatically reduce YAML duplication** - especially valuable when managing 10+ similar applications.

6. **Git Directory Generator enables discovery-based deployment** - adding a new directory in Git automatically creates a new Application.

7. **Matrix Generator combines generators multiplicatively** - 2 apps × 3 environments = 6 applications automatically.

8. **ApplicationSets are perfect for multi-cluster deployments** - deploy same app to dev/staging/prod clusters with one definition.

As the instructor emphasizes:
> *"This template is your application's template. And you just need to put generators in the spec above which will keep generating multiple apps. And that's it."*

ApplicationSets represent the evolution from manual Application management to automated, template-driven GitOps at scale.

## Practice Exercises

### Exercise 1: Basic List Generator
**Objective**: Create an ApplicationSet with List Generator for three applications.

**Tasks**:
1. Create ApplicationSet with list generator
2. Include three elements: nginx, apache, redis
3. Use different paths for each
4. Deploy and verify three Applications are created
5. Add a fourth application to the list dynamically

**Success Criteria**:
- ApplicationSet created successfully
- Three (then four) Applications automatically generated
- All Applications show "Synced" and "Healthy"

### Exercise 2: Git Directory Generator
**Objective**: Use Git repository structure to auto-discover applications.

**Tasks**:
1. Create a Git repository with structure:
   ```
   apps/
   ├── app1/
   ├── app2/
   └── app3/
   ```
2. Create ApplicationSet with Git Directory Generator
3. Point to your repository
4. Verify three Applications are created automatically
5. Add a fourth directory and observe automatic discovery

**Success Criteria**:
- Applications created for each directory
- Adding new directory automatically creates new Application
- Removing directory deletes Application (with prune: true)

### Exercise 3: Multi-Cluster Matrix Generator
**Objective**: Deploy applications to multiple clusters using Matrix Generator.

**Tasks**:
1. Set up two clusters (in-cluster and remote)
2. Create ApplicationSet with Matrix Generator:
   - Generator 1: List of apps (app1, app2)
   - Generator 2: List of clusters (cluster1, cluster2)
3. Verify 4 Applications are created (2 apps × 2 clusters)
4. Each app deployed to its respective cluster

**Success Criteria**:
- Four Applications created automatically
- Two apps running on first cluster
- Two apps running on second cluster

### Exercise 4: Template with Conditional Logic
**Objective**: Use Go template conditions for environment-specific configurations.

**Tasks**:
1. Create ApplicationSet with environments: dev, staging, prod
2. Use conditional logic in template:
   - Dev: 1 replica, no resource limits
   - Staging: 2 replicas, small limits
   - Prod: 5 replicas, large limits, different project
3. Deploy and verify each environment has correct configuration

**Success Criteria**:
- Three Applications with different replica counts
- Prod application in production project
- Dev/staging in default project

### Exercise 5: Cleanup and Deletion
**Objective**: Properly manage ApplicationSet lifecycle.

**Tasks**:
1. Create ApplicationSet with finalizer
2. Generate three Applications
3. Delete ApplicationSet with cascade
4. Verify all Applications and resources are cleaned up
5. Recreate without finalizer and observe orphaned Applications

**Success Criteria**:
- Understand finalizer behavior
- Applications deleted with cascade deletion
- Orphaned Applications when no finalizer present

## Further Reading

### Official Documentation
- [ApplicationSet Documentation](https://argo-cd.readthedocs.io/en/stable/user-guide/application-set/)
- [ApplicationSet Generators](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Generators/)
- [Go Template Syntax](https://pkg.go.dev/text/template)

### Generators Deep Dive
- [List Generator](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Generators-List/)
- [Git Generator](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Generators-Git/)
- [Cluster Generator](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Generators-Cluster/)
- [Matrix Generator](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Generators-Matrix/)

### Best Practices
- [ApplicationSet Best Practices](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Best-Practices/)
- [Progressive Delivery with ApplicationSets](https://blog.argoproj.io/progressive-delivery-with-argo-cd-and-applicationsets/)
- [Managing Multi-Tenant Clusters](https://codefresh.io/blog/argo-cd-application-sets/)

### Community Resources
- [ApplicationSet Examples Repository](https://github.com/argoproj/applicationset/tree/master/examples)
- [Argo CD Autopilot](https://argocd-autopilot.readthedocs.io/) - Bootstrap tool using ApplicationSets

### Video References
This chapter is based on the ArgoCD tutorial at timestamp **2:19:05 - 2:27:00** covering "ApplicationSets - Template-Based Multi-App Deployment" explanation and demonstration.

---

**Next Chapter Preview**: Chapter 23 will explore the complete CI/CD pipeline integration—connecting GitHub Actions with ArgoCD to automate image builds, manifest updates, and deployments in a full end-to-end workflow.
