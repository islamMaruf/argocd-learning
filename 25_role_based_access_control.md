# Chapter 26: Role-Based Access Control (RBAC) in ArgoCD

> **Video Timestamps**: 03:59:57 - 04:23:32  
> **Key Topics**: User Management, Roles, Policies, Permissions, Access Control

## Prerequisites

Before diving into this chapter, you should:
- Have ArgoCD installed and running
- Understand basic Kubernetes concepts (ConfigMaps, Secrets)
- Be familiar with ArgoCD applications and projects
- Have admin access to your ArgoCD instance
- Understand security principles and the principle of least privilege

## Introduction

After spending hours setting up ArgoCD, configuring notifications, implementing Image Updater, and establishing complete monitoring with Prometheus and Grafana, you might think: "Should I give my entire team the admin username and password?" The answer is a resounding **no**. This is where Role-Based Access Control (RBAC) becomes critical.


RBAC in ArgoCD allows you to:
- Create multiple users with different permission levels
- Control who can view, create, update, or delete applications
- Manage access to specific projects or all projects
- Enforce security policies across your deployment pipeline
- Audit user actions and maintain compliance

This chapter will guide you through setting up local users, defining roles, creating policies, and testing permissions to ensure your ArgoCD installation is production-ready and secure.

## Concept Overview

### What is RBAC?

Role-Based Access Control (RBAC) is a security paradigm where access permissions are assigned based on roles rather than individual users. In ArgoCD, RBAC consists of three core components:

1. **Users/Groups**: The entities that need access to ArgoCD
2. **Roles**: Named sets of permissions (e.g., Admin, Developer, ReadOnly)
3. **Policies**: Rules that bind roles to specific actions on resources

### ArgoCD User Types

ArgoCD supports two types of user accounts:

**1. Admin User**
- Single built-in account with full privileges
- Username: `admin`
- Password: Retrieved from the `argocd-initial-admin-secret`
- Should only be used for initial setup and emergency access
- Cannot be deleted or modified through normal means

**2. Local Users**
- Created and managed through ConfigMaps
- Can have different access levels based on assigned roles
- Can access ArgoCD through:
  - **UI/Console**: Web interface login
  - **CLI**: Command-line interface
  - **API Tokens**: Personal Access Tokens for automation
  - **Both**: UI and token-based access


### RBAC Components Deep Dive

**Roles**
- Named sets of permissions
- Examples: `admin`, `readonly`, `developer`, `tester`
- Define what category of access a user has
- Can be built-in or custom-defined

**Policies**
- Statements that bind roles to actions and resources
- Format: `p, <role/user/group>, <resource>, <action>, <object>, <effect>`
- Granular control over what each role can do
- Applied at the project or cluster level

**Resources in ArgoCD**
- `applications`: Application deployments
- `clusters`: Kubernetes clusters
- `projects`: ArgoCD projects
- `repositories`: Git repositories
- `certificates`: TLS certificates
- `accounts`: User accounts
- `gpgkeys`: GPG keys
- `logs`: Application logs
- `exec`: Execute commands in pods

**Actions**
- `get`: Read/view resources
- `create`: Create new resources
- `update`: Modify existing resources
- `delete`: Remove resources
- `sync`: Trigger application synchronization
- `override`: Override sync parameters
- `action`: Execute resource actions
- `*`: All actions (wildcard)

**Effect**
- `allow`: Grant permission
- `deny`: Explicitly deny permission (takes precedence over allow)

## Core Theory

### Policy Statement Structure

Every RBAC policy in ArgoCD follows this structure:

```
p, <subject>, <resource>, <action>, <object>, <effect>
```

Let's break down each component:

**Subject**: Who is trying to perform the action
- Can be a role: `role:developer`
- Can be a user: `alice`
- Can be a group: `group:engineering`

**Resource**: What type of resource is being accessed
- Examples: `applications`, `clusters`, `projects`, `repositories`

**Action**: What operation is being performed
- Examples: `get`, `create`, `update`, `delete`, `sync`, `*`

**Object**: Which specific resource instance
- Project scope: `my-project/*` (all apps in my-project)
- All resources: `*/*` (all apps in all projects)
- Specific app: `default/online-shop` (specific application)

**Effect**: Whether to allow or deny
- `allow`: Grant the permission
- `deny`: Explicitly block the permission

### Example Policy Statements

**Allow read-only access to all applications:**
```
p, role:readonly, applications, get, */*, allow
```
Translation: Users with the `readonly` role can **get** (view) **applications** in **all projects** (*/*) - this is **allowed**.

**Allow developers to sync applications in their project:**
```
p, role:developer, applications, sync, my-project/*, allow
```
Translation: Users with the `developer` role can **sync applications** in **my-project** - this is **allowed**.

**Deny read-only users from syncing:**
```
p, role:readonly, applications, sync, */*, deny
```
Translation: Users with the `readonly` role **cannot sync applications** in any project - this is **denied**.

**Allow admin to do everything:**
```
p, role:admin, applications, *, */*, allow
```
Translation: Users with the `admin` role can perform **all actions** (*) on **applications** in **all projects** - this is **allowed**.

### Built-in Roles

ArgoCD provides some commonly used role definitions:

**Read-Only Role:**
```yaml
p, role:readonly, applications, get, */*, allow
p, role:readonly, applications, sync, */*, deny
```
- Can view all applications
- Cannot sync or modify applications

**Admin Role:**
```yaml
p, role:admin, applications, *, */*, allow
p, role:admin, clusters, *, *, allow
p, role:admin, repositories, *, *, allow
p, role:admin, projects, *, *, allow
```
- Full access to all resources
- Can perform all actions
- Equivalent to the built-in admin user

### Role Assignment

Once policies are defined, you assign roles to users or groups:

```yaml
g, alice, role:developer
g, bob, role:admin
g, charlie, role:readonly
```

The `g` prefix stands for "group" assignment. This maps users to their roles, which in turn determine their permissions through policies.

### Policy Evaluation Order

When ArgoCD evaluates permissions:

1. **Collect all applicable policies** for the user's roles
2. **Check for explicit deny rules** - if found, access is denied immediately
3. **Check for allow rules** - if found, access is granted
4. **Default deny** - if no allow rule exists, access is denied

The key principle: **Deny always wins over allow**.

## Step-by-Step Walkthrough

### Step 1: Create Local Users ConfigMap

First, create a ConfigMap to define local users. This ConfigMap will be read by ArgoCD to create user accounts.

Create a file `local-users-cm.yaml`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-cm
  namespace: argocd
  labels:
    app.kubernetes.io/name: argocd-cm
    app.kubernetes.io/part-of: argocd
data:
  # Define local user accounts
  accounts.alice: apiKey, login
  accounts.bob: login
  accounts.shubham: login
  accounts.ci-user: apiKey
```

**Understanding the access types:**
- `apiKey`: User can generate API tokens for CLI/automation access
- `login`: User can log in through the web UI
- `apiKey, login`: User can use both UI and API tokens

As shown in the video, the instructor creates users with different access patterns:
- **Alice**: Both API key and login access
- **Bob**: Only login (UI) access
- **Shubham**: Only login access
- **CI User**: Only API key (for automation)

Apply the ConfigMap:

```bash
kubectl apply -f local-users-cm.yaml -n argocd
```

### Step 2: Verify Users Are Created

Check that the users appear in ArgoCD:

**Via UI:**
1. Log in as admin
2. Navigate to Settings → User Info
3. Click on Settings → Accounts
4. You should see: admin, alice, bob, shubham, ci-user

**Via CLI:**
```bash
argocd account list
```

Expected output:
```
NAME       ENABLED  CAPABILITIES
admin      true     login
alice      true     apiKey, login
bob        true     login
ci-user    true     apiKey
shubham    true     login
```

### Step 3: Set User Passwords

Newly created users don't have passwords. Set them using the ArgoCD CLI:

```bash
# Update password for alice
argocd account update-password --account alice

# You'll be prompted for:
# 1. Current admin password (to authenticate)
# 2. New password for alice
# 3. Confirm new password
```

Example session:
```bash
$ argocd account update-password --account shubham
*** Enter password of currently logged in user (admin):
*** Enter new password for user shubham:
*** Confirm new password for user shubham:
Password updated
```

The instructor uses `test@123` as the password for demonstration. In production, enforce strong password policies.

Repeat for each user:
```bash
argocd account update-password --account alice
argocd account update-password --account bob
argocd account update-password --account shubham
```

### Step 4: Test Login with New User

Before assigning roles, test that the user can log in:

1. Open an incognito/private browser window
2. Navigate to your ArgoCD URL
3. Enter username: `shubham`, password: `test@123`
4. Click "Sign In"

**What you'll see:**
- Login succeeds
- **Applications**: "No applications available to you"
- **Repositories**: No repositories visible
- **Clusters**: No clusters visible


### Step 5: Define Roles and Policies

Create a ConfigMap with role definitions and policies. Create `rbac-cm.yaml`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-rbac-cm
  namespace: argocd
  labels:
    app.kubernetes.io/name: argocd-rbac-cm
    app.kubernetes.io/part-of: argocd
data:
  # Policy definitions
  policy.csv: |
    # Developer role - can view and sync applications in specific project
    p, role:developer, applications, get, my-project/*, allow
    p, role:developer, applications, sync, my-project/*, allow
    
    # Admin role - can do everything with applications
    p, role:admin, applications, *, */*, allow
    
  # Default policy for all authenticated users (optional)
  policy.default: role:readonly
  
  # Role assignments - map users to roles
  policy.csv: |
    # Policies for developer role
    p, role:developer, applications, get, my-project/*, allow
    p, role:developer, applications, sync, my-project/*, allow
    
    # Policies for admin role
    p, role:admin, applications, *, */*, allow
    
    # Assign roles to users
    g, alice, role:developer
    g, bob, role:admin
    g, shubham, role:admin
```

**Understanding this configuration:**

1. **Developer Policy**: 
   - Can `get` (view) applications in `my-project`
   - Can `sync` applications in `my-project`
   - Cannot delete, create, or modify applications

2. **Admin Policy**:
   - Can perform all actions (`*`) on applications
   - Access to all projects (`*/*)

3. **Role Assignments**:
   - Alice → Developer role
   - Bob → Admin role
   - Shubham → Admin role

Apply the RBAC ConfigMap:

```bash
kubectl apply -f rbac-cm.yaml -n argocd
```

### Step 6: Verify Permissions

ArgoCD provides a command to test permissions before they take effect:

**Test what Shubham can do:**

```bash
# Can Shubham get applications?
argocd admin settings rbac can shubham get applications my-project argocd
# Output: yes

# Can Shubham delete applications?
argocd admin settings rbac can shubham delete applications my-project argocd
# Output: yes (because shubham has admin role)
```

**Test Alice's permissions:**

```bash
# Can Alice get applications?
argocd admin settings rbac can alice get applications my-project argocd
# Output: yes

# Can Alice sync applications?
argocd admin settings rbac can alice sync applications my-project argocd
# Output: yes

# Can Alice delete applications?
argocd admin settings rbac can alice delete applications my-project argocd
# Output: no (developer role doesn't allow delete)
```


### Step 7: Change User Roles Dynamically

You can modify role assignments without recreating users. Edit the RBAC ConfigMap:

```bash
kubectl edit configmap argocd-rbac-cm -n argocd
```

Change Shubham's role from admin to developer:

```yaml
# Before
g, shubham, role:admin

# After
g, shubham, role:developer
```

Save and exit. Test the change:

```bash
# Shubham can now only get and sync
argocd admin settings rbac can shubham get applications my-project argocd
# Output: yes

argocd admin settings rbac can shubham delete applications my-project argocd
# Output: no (no longer admin)

argocd admin settings rbac can shubham sync applications my-project argocd
# Output: yes (developer can sync)
```

Change it back to admin:

```bash
kubectl edit configmap argocd-rbac-cm -n argocd
# Change: g, shubham, role:developer → g, shubham, role:admin
```

Test again:

```bash
argocd admin settings rbac can shubham delete applications my-project argocd
# Output: yes (admin can delete)
```

### Step 8: Validate Policy Syntax

ArgoCD provides a validation command to check your policy file for errors:

```bash
argocd admin settings rbac validate --policy-file rbac-cm.yaml
```

Expected output:
```
Policy is valid
```

If there's a syntax error:
```
Policy is invalid: line 5: invalid policy format
```

This helps catch configuration errors before applying them to production.

### Step 9: View Effective Permissions

Log in as a user through the UI and check what they can see:

**As Shubham (Admin role):**
1. Log in with username `shubham`
2. Navigate to Applications
3. You can see all applications
4. You can sync, delete, and create applications

**As Alice (Developer role):**
1. Log in with username `alice`
2. Navigate to Applications
3. You can see applications in `my-project`
4. You can sync applications
5. Delete button is grayed out or shows "Unauthorized"

## Practical Examples

### Example 1: Frontend Team Isolation

Create isolated access for a frontend team:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-rbac-cm
  namespace: argocd
data:
  policy.csv: |
    # Frontend developer role
    p, role:frontend-dev, applications, get, frontend-team/*, allow
    p, role:frontend-dev, applications, sync, frontend-team/*, allow
    p, role:frontend-dev, applications, update, frontend-team/*, allow
    
    # Assign users to frontend-dev role
    g, john, role:frontend-dev
    g, jane, role:frontend-dev
    g, mike, role:frontend-dev
```

**Result:**
- John, Jane, and Mike can only access applications in the `frontend-team` project
- They can view, sync, and update their applications
- They cannot delete applications or access other projects

### Example 2: Read-Only Auditor

Create an auditor role that can view everything but change nothing:

```yaml
data:
  policy.csv: |
    # Auditor role - read-only access to everything
    p, role:auditor, applications, get, */*, allow
    p, role:auditor, clusters, get, *, allow
    p, role:auditor, projects, get, *, allow
    p, role:auditor, repositories, get, *, allow
    p, role:auditor, logs, get, */*, allow
    
    # Explicitly deny all write operations
    p, role:auditor, applications, *, */*, deny
    p, role:auditor, applications, get, */*, allow
    
    # Assign auditor role
    g, security-team, role:auditor
```

**Result:**
- Auditors can view all applications, clusters, projects, and repositories
- They can view application logs
- They cannot make any changes (deny rules prevent all modifications)

### Example 3: CI/CD Service Account

Create a service account for automated deployments:

```yaml
data:
  accounts.ci-bot: apiKey
  
  policy.csv: |
    # CI/CD bot role - can sync and update applications
    p, role:ci-bot, applications, get, */*, allow
    p, role:ci-bot, applications, sync, */*, allow
    p, role:ci-bot, applications, update, */*, allow
    
    # Assign role to CI bot account
    g, ci-bot, role:ci-bot
```

Generate an API token for the bot:

```bash
argocd account generate-token --account ci-bot
```

Use this token in your CI/CD pipeline:

```bash
export ARGOCD_AUTH_TOKEN="your-generated-token"
argocd app sync my-app --grpc-web
```

**Result:**
- CI/CD pipeline can sync and update applications
- No human intervention required
- Token can be rotated without changing pipeline configuration

### Example 4: Project-Based Segregation

Create multiple teams with project-based access:

```yaml
data:
  policy.csv: |
    # Backend team
    p, role:backend-dev, applications, *, backend-project/*, allow
    g, backend-dev-1, role:backend-dev
    g, backend-dev-2, role:backend-dev
    
    # Frontend team
    p, role:frontend-dev, applications, *, frontend-project/*, allow
    g, frontend-dev-1, role:frontend-dev
    g, frontend-dev-2, role:frontend-dev
    
    # DevOps team - full access
    p, role:devops, applications, *, */*, allow
    p, role:devops, clusters, *, *, allow
    g, devops-1, role:devops
    g, devops-2, role:devops
```

**Result:**
- Backend developers only access `backend-project` applications
- Frontend developers only access `frontend-project` applications
- DevOps team has full access to all projects and clusters
- Complete segregation of duties

### Example 5: Temporary Emergency Access

Grant temporary admin access for troubleshooting:

```yaml
data:
  policy.csv: |
    # Emergency access role
    p, role:emergency, applications, *, */*, allow
    p, role:emergency, clusters, get, *, allow
    p, role:emergency, logs, get, */*, allow
    
    # Temporarily assign to user
    g, alice, role:emergency
```

After emergency is resolved, edit ConfigMap to remove:

```bash
kubectl edit configmap argocd-rbac-cm -n argocd
# Remove line: g, alice, role:emergency
```

**Result:**
- Alice gets full access during incident
- Access is easily revoked after resolution
- Auditable through ConfigMap change history

## Deep Dive

### RBAC Architecture in ArgoCD

ArgoCD's RBAC system is built on **Casbin**, an authorization library that supports various access control models. Understanding the underlying architecture helps troubleshoot complex permission scenarios.

**Components:**

1. **Policy Enforcer**: Intercepts all API requests and checks permissions
2. **Policy Storage**: ConfigMaps (`argocd-cm`, `argocd-rbac-cm`)
3. **Policy Evaluator**: Casbin engine that evaluates rules
4. **User Context**: JWT tokens containing user identity and groups

**Request Flow:**

```
User Request → JWT Validation → Extract User/Groups → Load Policies
    → Casbin Evaluation → Allow/Deny → Execute Request
```

### Advanced Policy Patterns

**Wildcard Matching:**

```yaml
# Allow access to all applications starting with "dev-"
p, role:developer, applications, *, */dev-*, allow

# Allow access to specific clusters
p, role:developer, applications, *, dev-cluster/*, allow
```

**Nested Resources:**

```yaml
# Allow viewing logs only for specific applications
p, role:developer, logs, get, my-project/my-app, allow

# Allow executing commands in pods (dangerous!)
p, role:admin, exec, create, */*, allow
```

**Multiple Actions:**

You must create separate rules for each action (no shorthand):

```yaml
# Incorrect - this won't work
p, role:developer, applications, get|sync, */*, allow

# Correct - separate rules
p, role:developer, applications, get, */*, allow
p, role:developer, applications, sync, */*, allow
```

### Policy Inheritance and Groups

You can create hierarchical role structures:

```yaml
# Define base roles
p, role:base-viewer, applications, get, */*, allow

# Define specialized roles that inherit base
g, role:developer, role:base-viewer
p, role:developer, applications, sync, my-project/*, allow

g, role:admin, role:developer
p, role:admin, applications, *, */*, allow
```

This creates a hierarchy:
- **base-viewer** → can view
- **developer** → inherits viewer + can sync
- **admin** → inherits developer + can do everything

### JWT Token Claims

When using SSO (covered in next chapter), user information comes from JWT claims:

```json
{
  "sub": "alice@example.com",
  "groups": [
    "frontend-team",
    "developers"
  ]
}
```

You can write policies for groups:

```yaml
g, "frontend-team", role:frontend-dev
```

All users in the `frontend-team` group automatically get `frontend-dev` permissions.

### Default Policy

Set a default role for all authenticated users:

```yaml
data:
  policy.default: role:readonly
```

This means any authenticated user without explicit role assignment gets read-only access. Use with caution in production.

### Scoped Tokens

When generating API tokens, you can scope them to specific projects:

```bash
# Generate token for ci-bot limited to my-project
argocd proj role create my-project ci-bot
argocd proj role create-token my-project ci-bot
```

This creates a token that only works within the specified project.

## Trade-offs & Pitfalls

### Trade-offs

**1. Complexity vs. Security**
- **More granular roles** = More secure but harder to manage
- **Fewer broad roles** = Easier to manage but less secure
- **Sweet spot**: 3-5 roles that map to actual team responsibilities

**2. ConfigMap vs. External Identity Provider**
- **ConfigMaps**: Simple, version-controlled, but requires manual user management
- **SSO (next chapter)**: Automatic user provisioning, but adds infrastructure dependency

**3. Default Deny vs. Default Allow**
- **Default deny** (recommended): Secure by default, but requires explicit permissions
- **Default allow**: Easier onboarding, but one misconfiguration exposes everything

**4. Fine-grained vs. Coarse-grained**
- **Application-level** policies: Maximum security, maximum complexity
- **Project-level** policies: Balance of security and manageability
- **Cluster-level** policies: Simplest, but least secure

### Common Pitfalls

**1. Not Testing Permissions**

❌ **Mistake**: Apply RBAC policies without testing

```bash
kubectl apply -f rbac-cm.yaml
# Hope it works...
```

✅ **Solution**: Always validate first

```bash
# Test before applying
argocd admin settings rbac validate --policy-file rbac-cm.yaml

# Test specific permissions
argocd admin settings rbac can alice sync applications my-project argocd
```

**2. Conflicting Policies**

❌ **Mistake**: Creating contradictory rules

```yaml
p, role:developer, applications, get, */*, allow
p, role:developer, applications, get, */*, deny  # Contradicts above
```

**Result**: Deny always wins. Developer cannot view applications.

✅ **Solution**: Be explicit and consistent

```yaml
# Allow viewing most applications
p, role:developer, applications, get, */*, allow

# Explicitly deny sensitive project
p, role:developer, applications, get, production/*, deny
```

**3. Forgetting to Assign Roles**

❌ **Mistake**: Creating users but not assigning roles

```yaml
data:
  accounts.john: login
  # No role assignment!
```

**Result**: John can log in but sees nothing.

✅ **Solution**: Always map users to roles

```yaml
data:
  accounts.john: login
  policy.csv: |
    g, john, role:developer
```

**4. Using Wildcards Incorrectly**

❌ **Mistake**: Thinking `*` matches partial strings

```yaml
# This does NOT match "my-project-dev"
p, role:developer, applications, get, my-project/*, allow
```

✅ **Solution**: Understand wildcard matching

```yaml
# Match all projects starting with "dev-"
p, role:developer, applications, get, dev-*/*, allow

# Match all applications in any project
p, role:developer, applications, get, */*, allow
```

**5. Exposing Admin Credentials**

❌ **Mistake**: Sharing admin password with team

```bash
# DON'T DO THIS
echo "Admin password: test@123" | send-to-team
```

✅ **Solution**: Create role-based accounts

```bash
# Create specific accounts for each person
argocd account update-password --account alice
argocd account update-password --account bob
```

**6. Not Rotating Tokens**

❌ **Mistake**: Using the same API token forever

```bash
# Token created once, used forever
export ARGOCD_TOKEN="generated-2020-token"
```

✅ **Solution**: Regularly rotate tokens

```bash
# Set token expiration
argocd account generate-token --account ci-bot --expires-in 30d

# Rotate periodically
argocd account generate-token --account ci-bot --expires-in 30d --rotate
```

**7. Over-permissioning**

❌ **Mistake**: Giving everyone admin access "to make it easier"

```yaml
g, alice, role:admin
g, bob, role:admin
g, charlie, role:admin
# Everyone is admin!
```

✅ **Solution**: Follow principle of least privilege

```yaml
g, alice, role:developer    # Needs to deploy
g, bob, role:readonly       # Needs to monitor
g, charlie, role:admin      # Actually needs admin
```

**8. Not Documenting Roles**

❌ **Mistake**: Creating roles without documentation

```yaml
p, role:xyz, applications, *, */*, allow
g, alice, role:xyz
# What does xyz mean?
```

✅ **Solution**: Document role purposes

```yaml
# Developer Role: Can view and sync applications in assigned projects
# Use for: Frontend/Backend developers who deploy to dev/staging
p, role:developer, applications, get, */*, allow
p, role:developer, applications, sync, dev-*/*, allow
p, role:developer, applications, sync, staging-*/*, allow
```

## Mental Models & Analogies

### The Nightclub Bouncer Model

Think of ArgoCD RBAC like a nightclub with multiple rooms:

- **Admin**: VIP pass holder - can enter all rooms, use all facilities, even go backstage
- **Developer**: Regular ticket holder - can enter specific rooms (projects), dance (sync), but can't DJ (delete/create)
- **ReadOnly**: Observer pass - can watch from the balcony, but can't enter the dance floor
- **CI Bot**: Staff pass - can do specific tasks (sync applications) but can't change the music

The bouncer (RBAC enforcer) checks your wristband (JWT token) against the guest list (policies) before letting you through each door (API request).

### The Company Office Building Model

ArgoCD projects are like floors in an office building:

- **Projects** = Floors (Frontend on 5th, Backend on 6th)
- **Applications** = Offices on each floor
- **RBAC Policies** = Key card access rules
- **Roles** = Job titles (Manager, Employee, Visitor)

Your role determines which floors you can access:
- **Manager (Admin)**: Master key - all floors
- **Frontend Dev**: Key to 5th floor only
- **Backend Dev**: Key to 6th floor only
- **Security (Auditor)**: Can view all floors but can't open doors

### The Restaurant Kitchen Model

Think of application deployments like a restaurant:

- **Admin**: Head Chef - full control of kitchen, can change menu
- **Developer**: Line Cook - can prepare dishes (sync) but can't redesign recipes (delete/create)
- **ReadOnly**: Health Inspector - can observe everything but can't cook
- **CI Bot**: Dishwasher - specific automated task, doesn't interact with customers

RBAC ensures the right people have the right tools for their job, without giving everyone the master key to the restaurant.

### The Document Collaboration Model

Like Google Docs permissions:

- **Owner (Admin)**: Can edit, delete, share, change permissions
- **Editor (Developer)**: Can edit content (sync apps) but can't delete document
- **Commenter (ReadOnly)**: Can view and comment but can't edit
- **View-only**: Can only view

ArgoCD RBAC provides this same gradation of access for your Kubernetes deployments.

## Troubleshooting Guide

### Issue 1: User Can Log In But Sees Nothing

**Symptoms:**
- User successfully logs in
- "No applications available to you" message
- Empty repositories, clusters, projects

**Diagnosis:**

```bash
# Check if user exists
argocd account list | grep username

# Check user's assigned roles
kubectl get configmap argocd-rbac-cm -n argocd -o yaml | grep username
```

**Solution:**

User exists but has no role assignment. Edit RBAC ConfigMap:

```bash
kubectl edit configmap argocd-rbac-cm -n argocd
```

Add role assignment:

```yaml
data:
  policy.csv: |
    g, username, role:developer
```

### Issue 2: Permission Denied Despite Correct Role

**Symptoms:**
- User has role assigned
- Still gets "permission denied" errors
- `can` command shows `no`

**Diagnosis:**

```bash
# Check policy syntax
argocd admin settings rbac validate --policy-file rbac-cm.yaml

# Check exact permission
argocd admin settings rbac can username action resource project/app argocd
```

**Common Causes:**

1. **Explicit deny rule**: Deny always wins over allow
2. **Typo in resource name**: `applications` not `application`
3. **Wrong project scope**: Policy applies to different project

**Solution:**

Review and fix policy:

```yaml
# Check for conflicting deny rules
p, role:developer, applications, sync, */*, deny  # Remove this

# Ensure correct resource name
p, role:developer, applications, get, */*, allow  # Not "application"

# Verify project scope
p, role:developer, applications, get, correct-project/*, allow
```

### Issue 3: Policy Changes Not Taking Effect

**Symptoms:**
- Updated RBAC ConfigMap
- Permissions remain unchanged
- Users still have old access

**Diagnosis:**

```bash
# Check if ConfigMap was applied
kubectl get configmap argocd-rbac-cm -n argocd -o yaml

# Verify ArgoCD server pod is running
kubectl get pods -n argocd | grep argocd-server
```

**Solution:**

ArgoCD caches policies. Restart the server:

```bash
# Restart ArgoCD server to reload policies
kubectl rollout restart deployment argocd-server -n argocd

# Wait for rollout to complete
kubectl rollout status deployment argocd-server -n argocd
```

### Issue 4: Admin Locked Out

**Symptoms:**
- Misconfigured RBAC
- Even admin user can't access
- "Permission denied" for admin

**Diagnosis:**

Check if RBAC is misconfigured:

```bash
kubectl get configmap argocd-rbac-cm -n argocd -o yaml
```

**Solution:**

**Option 1**: Delete RBAC ConfigMap temporarily

```bash
# Backup first
kubectl get configmap argocd-rbac-cm -n argocd -o yaml > rbac-backup.yaml

# Delete ConfigMap (falls back to default - admin has full access)
kubectl delete configmap argocd-rbac-cm -n argocd

# Login as admin, fix issues, then re-apply
```

**Option 2**: Edit directly

```bash
kubectl edit configmap argocd-rbac-cm -n argocd
# Fix the policies
```

**Option 3**: Use built-in admin account

The admin account defined in `argocd-cm` always has full access regardless of RBAC policies.

### Issue 5: Token Authentication Failing

**Symptoms:**
- Generated API token
- CLI commands fail with "Unauthenticated"
- Token appears valid

**Diagnosis:**

```bash
# Check token expiration
argocd account get-user-info

# Verify token format
echo $ARGOCD_AUTH_TOKEN | cut -d'.' -f2 | base64 -d
```

**Solution:**

**Common causes:**

1. **Token expired**: Generate new token with longer expiration

```bash
argocd account generate-token --account ci-bot --expires-in 90d
```

2. **Wrong token format**: Ensure Bearer prefix not included

```bash
# Wrong
export ARGOCD_AUTH_TOKEN="Bearer eyJhbGc..."

# Correct
export ARGOCD_AUTH_TOKEN="eyJhbGc..."
```

3. **Account disabled**: Re-enable account

```bash
kubectl edit configmap argocd-cm -n argocd
# Verify accounts.username: apiKey is present
```

### Issue 6: Group Assignment Not Working

**Symptoms:**
- Using SSO with group claims
- Users in groups don't get permissions
- Manual user assignment works

**Diagnosis:**

```bash
# Check JWT token claims
argocd account get-user-info

# Verify group mapping
kubectl get configmap argocd-rbac-cm -n argocd -o yaml | grep group
```

**Solution:**

Ensure group names match exactly (case-sensitive):

```yaml
# JWT claim: "groups": ["frontend-team"]

# Policy must match exactly
g, "frontend-team", role:developer  # Correct
g, Frontend-Team, role:developer    # Wrong - case mismatch
g, frontend-team, role:developer    # Wrong - missing quotes for groups
```

### Issue 7: Cannot Delete RBAC ConfigMap

**Symptoms:**
- Trying to reset RBAC
- `kubectl delete` hangs
- ConfigMap recreates immediately

**Diagnosis:**

ArgoCD might be managing the ConfigMap with finalizers.

**Solution:**

```bash
# Check for finalizers
kubectl get configmap argocd-rbac-cm -n argocd -o yaml | grep finalizer

# Remove finalizers if present
kubectl patch configmap argocd-rbac-cm -n argocd -p '{"metadata":{"finalizers":[]}}' --type=merge

# Now delete
kubectl delete configmap argocd-rbac-cm -n argocd
```

### Issue 8: Validation Command Shows Wrong Result

**Symptoms:**
- `argocd admin settings rbac can` shows `yes`
- Actual UI/API shows "Permission denied"
- Inconsistency between validation and reality

**Diagnosis:**

Validation command might be using wrong policy file.

**Solution:**

Always specify the correct context:

```bash
# Wrong - might use default context
argocd admin settings rbac can alice sync applications */*, allow

# Correct - specify namespace and use live cluster config
argocd admin settings rbac can alice sync applications my-project/my-app \
  --namespace argocd
```

Or validate against the actual ConfigMap:

```bash
kubectl get configmap argocd-rbac-cm -n argocd -o yaml > current-rbac.yaml
argocd admin settings rbac validate --policy-file current-rbac.yaml
```

## Key Takeaways

1. **Never share admin credentials** - Create local users with appropriate roles instead

2. **Two RBAC components**: Roles (what permissions exist) and Policies (who gets what permissions)

3. **Policy format**: `p, <subject>, <resource>, <action>, <object>, <effect>`

4. **User creation**: Define in `argocd-cm` ConfigMap with access types (login, apiKey, or both)

5. **Role assignment**: Use `g, username, role:rolename` in `argocd-rbac-cm` ConfigMap

6. **Deny wins**: Explicit deny rules always override allow rules

7. **Test before applying**: Use `argocd admin settings rbac can` to validate permissions

8. **Built-in roles**: Use `role:readonly` and `role:admin` for common patterns

9. **Principle of least privilege**: Grant minimum permissions needed for each role

10. **Token security**: Rotate API tokens regularly and set expiration dates

11. **Project-based isolation**: Scope users to specific projects using `project/*` patterns

12. **Restart required**: Some changes need `argocd-server` restart to take effect

13. **Validation is critical**: Always run `argocd admin settings rbac validate` before applying

14. **Document your roles**: Comment what each role is for and who should have it


## Practice Exercises

### Exercise 1: Basic User Setup
Create three users with different access levels:
1. `developer-1` - Can view and sync applications in `dev-project`
2. `developer-2` - Can view and sync applications in `staging-project`
3. `manager` - Can do everything in both projects

**Deliverables:**
- ConfigMap YAML files
- Evidence of successful login for each user
- Screenshot showing different permissions in UI

### Exercise 2: Policy Testing
Write a policy that:
1. Allows developers to sync applications
2. Prevents developers from deleting applications
3. Allows developers to view logs
4. Denies developers from accessing `prod-project`

Test with `argocd admin settings rbac can` command.

### Exercise 3: Role Hierarchy
Create a role hierarchy:
- `role:viewer` - Can only view applications
- `role:deployer` - Inherits viewer, can also sync
- `role:manager` - Inherits deployer, can also delete

Implement using policy inheritance.

### Exercise 4: CI/CD Service Account
Create a service account for your CI/CD pipeline:
1. Account should only use API tokens (no UI access)
2. Can sync specific applications
3. Cannot delete or create applications
4. Generate a 30-day token

### Exercise 5: Troubleshooting Challenge
Intentionally break RBAC:
1. Create conflicting policies
2. Lock yourself out (safely, with backup)
3. Practice recovery procedures
4. Document lessons learned

### Exercise 6: Production-Ready RBAC
Design RBAC for a team with:
- 3 frontend developers
- 2 backend developers
- 1 DevOps engineer
- 2 QA testers
- 1 manager (read-only, all projects)

Create appropriate roles, policies, and user assignments.

## Further Reading

**Official ArgoCD Documentation:**
- [ArgoCD RBAC Documentation](https://argo-cd.readthedocs.io/en/stable/operator-manual/rbac/)
- [User Management Guide](https://argo-cd.readthedocs.io/en/stable/operator-manual/user-management/)

**Casbin (Underlying Authorization Library):**
- [Casbin Documentation](https://casbin.org/docs/overview)
- [Casbin Policy Syntax](https://casbin.org/docs/syntax-for-models)

**Security Best Practices:**
- [Kubernetes RBAC Best Practices](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)
- [CNCF Security Whitepaper](https://www.cncf.io/wp-content/uploads/2020/08/CNCF_Security_Whitepaper_Aug2020.pdf)

**Related Topics:**
- Chapter 27: Single Sign-On (SSO) with GitHub/GitLab/Google
- Chapter 28: Secrets Management and Security
- Policy as Code with OPA (Open Policy Agent)

**Community Resources:**
- [ArgoCD GitHub Discussions](https://github.com/argoproj/argo-cd/discussions)
- [CNCF Slack #argo-cd channel](https://cloud-native.slack.com/)
- [ArgoCD RBAC Examples Repository](https://github.com/argoproj/argo-cd/tree/master/docs/operator-manual/rbac)

---

**Chapter Summary**: You've learned how to implement Role-Based Access Control in ArgoCD, creating secure multi-user environments where team members have appropriate access levels. From creating local users and defining roles to writing granular policies and troubleshooting permission issues, you now have the knowledge to deploy ArgoCD securely in production. The instructor's key message resonates: proper access control is not optional—it's essential for maintaining a safe, auditable deployment pipeline. In the next chapter, we'll explore Single Sign-On (SSO) integration, allowing teams to authenticate using existing identity providers like GitHub, Google, or corporate SSO systems.
