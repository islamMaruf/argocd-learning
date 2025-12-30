# Chapter 28: Single Sign-On (SSO) Integration with GitHub

## Prerequisites

Before diving into SSO integration, you should have:
- **Production ArgoCD deployment** with HTTPS enabled (Chapter 27)
- **Custom domain** configured with valid SSL certificate
- **GitHub account** with organization access
- **Basic understanding** of OAuth 2.0 and OIDC concepts
- **RBAC knowledge** from Chapter 26
- **kubectl access** to your ArgoCD namespace

## Introduction

After securing your ArgoCD with HTTPS in Chapter 27, the next critical production requirement is implementing Single Sign-On (SSO). In this chapter, you'll learn why SSO is essential for production environments and how to integrate ArgoCD with GitHub OAuth for seamless authentication.


**Why SSO Matters:**

1. **No Shared Passwords**: Instead of sharing the admin password with your entire team, each member uses their GitHub identity
2. **Centralized Access Control**: Manage user access through your GitHub organization
3. **Audit Trail**: Track who accessed ArgoCD and when using GitHub's authentication logs
4. **Onboarding/Offboarding**: Add or remove access by managing GitHub organization membership
5. **Multi-Factor Authentication**: Leverage GitHub's 2FA for enhanced security
6. **OAuth Compliance**: HTTPS is mandatory for OAuth callbacks, which is why Chapter 27 was essential

## Concept Overview

### What is SSO?

Single Sign-On (SSO) allows users to authenticate once with their GitHub account and access multiple applications (including ArgoCD) without separate login credentials. Instead of creating local users with passwords in ArgoCD, users click "Login via GitHub" and authenticate through GitHub's OAuth flow.

### OAuth 2.0 Flow

The authentication process follows this sequence:

1. **User clicks "Login via GitHub"** in ArgoCD UI
2. **Redirect to GitHub**: ArgoCD redirects user to GitHub's authorization page
3. **User authenticates**: User logs into GitHub (if not already logged in)
4. **User grants permission**: GitHub asks user to authorize ArgoCD application
5. **Authorization code**: GitHub redirects back to ArgoCD with authorization code
6. **Token exchange**: ArgoCD exchanges code for access token
7. **User information**: ArgoCD retrieves user's email and organization membership
8. **RBAC evaluation**: ArgoCD checks user's roles based on RBAC configuration
9. **Access granted**: User is logged into ArgoCD with appropriate permissions

### Dex - The Identity Provider

ArgoCD uses **Dex** as an intermediary identity provider. Dex is a federated OpenID Connect (OIDC) provider that acts as a portal to other identity providers like GitHub, Google, LDAP, SAML, etc.

**Architecture:**
```
User → ArgoCD UI → Dex → GitHub OAuth → GitHub
                     ↓
                 OIDC Token
                     ↓
              ArgoCD Server → RBAC Check → Grant Access
```

**Why Dex?**
- **Protocol Translation**: Converts GitHub OAuth to OIDC tokens
- **Multiple Providers**: Supports GitHub, Google, Microsoft, LDAP, etc.
- **Standardization**: Provides consistent OIDC interface regardless of backend
- **Flexibility**: Switch identity providers without changing ArgoCD configuration

## Core Theory

### GitHub OAuth Application

A GitHub OAuth App is an application registered with GitHub that can request user authorization. When creating an OAuth App, you specify:

**Homepage URL**: The main URL of your application
- Example: `https://argocd.trainwithshubham.com`

**Authorization Callback URL**: Where GitHub redirects after authorization
- Format: `https://<your-domain>/api/dex/callback`
- Example: `https://argocd.trainwithshubham.com/api/dex/callback`

**Client ID**: Public identifier for your OAuth application
- Not sensitive, can be committed to version control
- Used to identify your application to GitHub

**Client Secret**: Secret key for your OAuth application
- **HIGHLY SENSITIVE** - treat like a password
- Must be stored securely in Kubernetes Secrets
- Used to authenticate your application to GitHub

### ArgoCD Dex Configuration

Dex configuration in ArgoCD involves three main components:

**1. Secret (`argocd-secret`)**
Contains sensitive OAuth credentials:
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: argocd-secret
  namespace: argocd
type: Opaque
stringData:
  dex.github.clientId: "<your-client-id>"
  dex.github.clientSecret: "<your-client-secret>"
```

**2. ConfigMap (`argocd-cm`)**
Contains Dex connector configuration:
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-cm
  namespace: argocd
data:
  url: https://argocd.trainwithshubham.com
  dex.config: |
    connectors:
      - type: github
        id: github
        name: GitHub
        config:
          clientID: $dex.github.clientId
          clientSecret: $dex.github.clientSecret
          orgs:
            - name: argocd-tws  # Your GitHub organization
```

**3. RBAC ConfigMap (`argocd-rbac-cm`)**
Maps GitHub users/orgs to ArgoCD roles:
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-rbac-cm
  namespace: argocd
data:
  policy.csv: |
    g, trainwithshubham@gmail.com, role:admin
    g, argocd-tws:team-name, role:developer
  scopes: '[email,groups]'
```

### RBAC with SSO

RBAC policies for SSO users use the same syntax as local users but reference external identities:

**By Email:**
```
g, user@example.com, role:admin
```

**By Organization:**
```
g, my-org:*, role:developer
```
(All members of `my-org` get developer role)

**By Team:**
```
g, my-org:backend-team, role:admin
```
(Only `backend-team` members in `my-org` get admin role)

## Step-by-Step Walkthrough

### Step 1: Create GitHub Organization

If you don't already have a GitHub organization:

1. Navigate to **github.com** and click your profile picture
2. Click **"Your organizations"** → **"New organization"**
3. Select **"Create a free organization"**
4. Enter organization name (e.g., `argocd-tws`)
5. Contact email: Your email address
6. Organization belongs to: Select "My personal account"
7. Complete CAPTCHA verification
8. Click **"Next"** and **"Complete setup"**

The instructor created: `argocd-tws` organization during the video.

**Note**: Organization visibility can be Public or Private based on your needs.

### Step 2: Register GitHub OAuth Application

1. Go to **github.com/settings/developers**
2. Click **"OAuth Apps"** → **"New OAuth App"**
3. Fill in application details:
   - **Application name**: `ArgoCD SSO` (or any descriptive name)
   - **Homepage URL**: `https://argocd.trainwithshubham.com`
     - Replace with YOUR ArgoCD domain
   - **Authorization callback URL**: `https://argocd.trainwithshubham.com/api/dex/callback`
     - **CRITICAL**: Must be `<your-domain>/api/dex/callback`
4. Click **"Register application"**

### Step 3: Generate Client Credentials

After registering the OAuth app:

1. Copy the **Client ID** displayed on the page
   - Example: `Iv1.a1b2c3d4e5f6g7h8`
2. Click **"Generate a new client secret"**
3. **Authenticate with 2FA** if enabled (OTP or authenticator app)
4. Copy the **Client Secret** immediately
   - **WARNING**: You can only see it once! Store it securely.
   - Example: `a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0`


### Step 4: Create Kubernetes Secret

Create a file `argocd-github-secret.yaml`:

```yaml
apiVersion: v1
kind: Secret
metadata:
  name: argocd-secret
  namespace: argocd
type: Opaque
stringData:
  dex.github.clientId: "Iv1.a1b2c3d4e5f6g7h8"
  dex.github.clientSecret: "a1b2c3d4e5f6g7h8i9j0k1l2m3n4o5p6q7r8s9t0"
```

**Apply the secret:**
```bash
kubectl apply -f argocd-github-secret.yaml -n argocd
```

**Verification:**
```bash
kubectl get secret argocd-secret -n argocd -o yaml
```

The values will be base64 encoded in the output.

### Step 5: Configure Dex in ConfigMap

Create `argocd-cm-dex.yaml`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-cm
  namespace: argocd
data:
  url: https://argocd.trainwithshubham.com  # Your ArgoCD URL
  dex.config: |
    connectors:
      - type: github
        id: github
        name: GitHub
        config:
          clientID: $dex.github.clientId
          clientSecret: $dex.github.clientSecret
          orgs:
            - name: argocd-tws  # Your GitHub organization
              teams:
                - all  # Or specify specific teams
```

**Apply the ConfigMap:**
```bash
kubectl apply -f argocd-cm-dex.yaml -n argocd
```

**Important Notes:**
- `$dex.github.clientId` references the secret key, not literal value
- `url` must match your actual ArgoCD domain
- `orgs.name` must match your GitHub organization name exactly

### Step 6: Configure RBAC for SSO Users

Create `argocd-rbac-sso.yaml`:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-rbac-cm
  namespace: argocd
data:
  policy.default: role:readonly  # Default role for authenticated users
  policy.csv: |
    # Admin access for specific email
    g, trainwithshubham@gmail.com, role:admin
    
    # Admin access for organization members
    g, argocd-tws:*, role:admin
    
    # Developer access for specific user
    g, shubhamnath5@gmail.com, role:developer
    
    # Define custom role permissions
    p, role:developer, applications, get, */*, allow
    p, role:developer, applications, sync, */*, allow
    p, role:developer, repositories, get, *, allow
    p, role:developer, clusters, get, *, allow
    
  scopes: '[email,groups]'
```

**Apply RBAC configuration:**
```bash
kubectl apply -f argocd-rbac-sso.yaml -n argocd
```

**RBAC Breakdown:**
- `g, trainwithshubham@gmail.com, role:admin`: Specific email gets admin
- `g, argocd-tws:*, role:admin`: All org members get admin
- `g, shubhamnath5@gmail.com, role:developer`: Specific email gets developer role
- `scopes: '[email,groups]'`: Request email and group info from GitHub

### Step 7: Restart ArgoCD Server

For Dex configuration to take effect:

```bash
kubectl rollout restart deployment argocd-server -n argocd
```

**Wait for rollout to complete:**
```bash
kubectl rollout status deployment argocd-server -n argocd
```

Output:
```
deployment "argocd-server" successfully rolled out
```

**Verify pods are running:**
```bash
kubectl get pods -n argocd -l app.kubernetes.io/name=argocd-server
```

### Step 8: Test SSO Login

1. **Logout from ArgoCD** if currently logged in
2. **Navigate to your ArgoCD URL**: `https://argocd.trainwithshubham.com`
3. **Observe the login page**: You should now see:
   - Traditional username/password fields (for admin)
   - **"LOG IN VIA GITHUB"** button (new!)
4. **Click "LOG IN VIA GITHUB"**
5. **GitHub authentication**: Enter your GitHub username and password
6. **2FA prompt**: Enter OTP if 2FA is enabled
7. **Authorization request**: GitHub shows:
   ```
   ArgoCD by shubham londe wants access to your account
   ```
8. **Click "Authorize"**
9. **Redirect to ArgoCD**: You're now logged in with your GitHub identity!


### Step 9: Verify User Permissions

After logging in via GitHub:

1. **Check your username**: Top-right corner should show your GitHub email
2. **Test application access**: Navigate to Applications page
3. **Test sync permissions**: Try syncing an application
4. **Verify RBAC**: Permissions should match your assigned role

**Expected behavior based on roles:**
- **Admin**: Full access to all resources
- **Developer**: Can view and sync applications, cannot delete
- **Readonly**: Can only view, cannot modify

## Practical Examples

### Example 1: Organization-Wide Admin Access

Grant admin access to all members of your organization:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-rbac-cm
  namespace: argocd
data:
  policy.csv: |
    g, my-company:*, role:admin
  scopes: '[email,groups]'
```

**Use case**: Small team where all developers need full access.

### Example 2: Team-Based Access Control

Different teams get different roles:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-rbac-cm
  namespace: argocd
data:
  policy.csv: |
    # DevOps team gets admin
    g, my-company:devops, role:admin
    
    # Backend team gets developer access
    g, my-company:backend, role:developer
    
    # QA team gets readonly access
    g, my-company:qa, role:readonly
    
    # Custom developer permissions
    p, role:developer, applications, *, */*, allow
    p, role:developer, repositories, get, *, allow
    p, role:developer, clusters, get, *, allow
    
  scopes: '[email,groups]'
```

### Example 3: Individual User Overrides

Specific users get elevated permissions:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-rbac-cm
  namespace: argocd
data:
  policy.default: role:readonly
  policy.csv: |
    # Tech leads get admin
    g, john@company.com, role:admin
    g, sarah@company.com, role:admin
    
    # Senior developers get developer role
    g, alice@company.com, role:developer
    g, bob@company.com, role:developer
    
    # Everyone else gets readonly (from policy.default)
    
  scopes: '[email,groups]'
```

### Example 4: Project-Based Access

Restrict users to specific projects:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-rbac-cm
  namespace: argocd
data:
  policy.csv: |
    # Frontend team only accesses frontend project
    p, role:frontend-dev, applications, *, frontend-project/*, allow
    g, frontend-team@company.com, role:frontend-dev
    
    # Backend team only accesses backend project
    p, role:backend-dev, applications, *, backend-project/*, allow
    g, backend-team@company.com, role:backend-dev
    
    # Platform team accesses all projects
    g, platform-team@company.com, role:admin
    
  scopes: '[email,groups]'
```

### Example 5: Read-Only Stakeholders

Give view-only access to stakeholders:

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-rbac-cm
  namespace: argocd
data:
  policy.default: ''  # No default access
  policy.csv: |
    # Engineering gets full access
    g, my-company:engineering, role:admin
    
    # Product managers get readonly
    p, role:product-viewer, applications, get, */*, allow
    p, role:product-viewer, repositories, get, *, allow
    p, role:product-viewer, logs, get, */*, allow
    g, my-company:product, role:product-viewer
    
  scopes: '[email,groups]'
```

## Deep Dive

### Dex Architecture in ArgoCD

**Component Interaction:**

```
┌─────────────┐
│   Browser   │
└──────┬──────┘
       │ 1. Access ArgoCD
       ↓
┌─────────────────┐
│  ArgoCD Server  │
│  (Port 443)     │
└────────┬────────┘
         │ 2. Redirect to Dex
         ↓
┌─────────────────┐
│   Dex Server    │
│ (Internal OIDC) │
└────────┬────────┘
         │ 3. Redirect to GitHub
         ↓
┌─────────────────┐
│  GitHub OAuth   │
│  (External IdP) │
└────────┬────────┘
         │ 4. User authenticates
         │ 5. Authorization code
         ↓
┌─────────────────┐
│   Dex Server    │ ← 6. Exchange code for token
└────────┬────────┘
         │ 7. OIDC token with user info
         ↓
┌─────────────────┐
│  ArgoCD Server  │ ← 8. Validate token
│                 │ → 9. Check RBAC
│                 │ → 10. Grant access
└─────────────────┘
```

**Dex Configuration Deep Dive:**

```yaml
dex.config: |
  connectors:
    - type: github          # Connector type
      id: github            # Unique identifier
      name: GitHub          # Display name in UI
      config:
        clientID: $dex.github.clientId      # Reference to secret
        clientSecret: $dex.github.clientSecret
        redirectURI: https://argocd.example.com/api/dex/callback
        orgs:
          - name: my-org    # GitHub organization
            teams:
              - backend     # Specific team (optional)
              - frontend
        loadAllGroups: false  # Don't load all teams (performance)
        teamNameField: slug   # Use team slug, not name
        useLoginAsID: false   # Use GitHub ID, not login name
```

**Environment Variable References:**

Dex supports referencing Kubernetes secrets using `$variable` syntax:
- `$dex.github.clientId` → Looks for key `dex.github.clientId` in `argocd-secret`
- Prevents storing sensitive data in ConfigMaps
- Values are resolved at runtime by ArgoCD

### OAuth 2.0 Security Considerations

**State Parameter:**
- Dex generates random `state` parameter for each auth request
- GitHub includes it in callback URL
- Dex validates it matches original request
- **Prevents CSRF attacks**

**PKCE (Proof Key for Code Exchange):**
- For public clients (mobile apps, SPAs)
- ArgoCD/Dex uses confidential client flow (client secret)
- PKCE not required but can be enabled

**Token Storage:**
- Access tokens stored in browser session/cookies
- Refresh tokens (if enabled) stored securely
- Tokens expire based on GitHub's token lifetime
- ArgoCD re-validates tokens periodically

**Scope Limiting:**
- ArgoCD requests minimal scopes: `user:email`, `read:org`
- Never requests write permissions to GitHub
- Users see exactly what permissions are requested

### RBAC Scopes Explained

The `scopes` field in RBAC configuration determines what user information Dex requests:

```yaml
scopes: '[email,groups]'
```

**Available scopes:**
- `email`: User's email address
- `groups`: GitHub organization and team memberships
- `profile`: User's display name and avatar

**Why both email and groups?**
- `email`: For individual user policies (`g, user@example.com, role:admin`)
- `groups`: For organization/team policies (`g, my-org:team, role:developer`)

**Performance consideration:**
Loading all teams for large organizations can be slow. Use specific teams in Dex config:
```yaml
orgs:
  - name: my-org
    teams:
      - devops
      - backend
```

### Session Management

**Session Duration:**
- Default: 24 hours
- Configurable in `argocd-cm`:
```yaml
data:
  timeout.reconciliation: 180s
  users.session.duration: "24h"
```

**Token Refresh:**
- ArgoCD checks token validity on each request
- If token expired, forces re-authentication
- Refresh tokens can extend sessions (if GitHub provides them)

**Logout:**
- Logs out of ArgoCD only
- Does NOT log out of GitHub
- User remains authenticated with GitHub
- Next login to ArgoCD won't require GitHub password (SSO!)

### Multiple Identity Providers

ArgoCD/Dex supports multiple connectors simultaneously:

```yaml
dex.config: |
  connectors:
    - type: github
      id: github
      name: GitHub
      config:
        # GitHub config
    
    - type: google
      id: google
      name: Google
      config:
        # Google config
    
    - type: ldap
      id: corporate-ldap
      name: Corporate LDAP
      config:
        # LDAP config
```

**Login flow:**
- User sees multiple "Login via..." buttons
- Chooses their identity provider
- RBAC works the same way regardless of provider
- Email-based policies work across providers

### Troubleshooting Dex Issues

**Check Dex logs:**
```bash
kubectl logs -n argocd deployment/argocd-dex-server -f
```

**Common errors:**

**1. "Failed to query provider"**
- Client ID or Secret incorrect
- Check secret: `kubectl get secret argocd-secret -n argocd -o yaml`
- Verify base64 decoding matches GitHub values

**2. "Callback URL mismatch"**
- GitHub OAuth app callback doesn't match Dex configuration
- Must be exactly: `https://your-domain/api/dex/callback`
- Check both GitHub OAuth settings and ArgoCD URL

**3. "User not authorized"**
- User not member of specified organization
- Check organization membership in GitHub
- Verify org name in Dex config matches exactly (case-sensitive)

**4. "Login button doesn't appear"**
- Dex configuration not applied
- Restart ArgoCD server: `kubectl rollout restart deployment argocd-server -n argocd`
- Check ConfigMap: `kubectl get cm argocd-cm -n argocd -o yaml`

## Trade-offs & Pitfalls

### Trade-offs

**SSO vs Local Users:**

| Aspect | SSO (GitHub) | Local Users |
|--------|--------------|-------------|
| **Setup** | Complex initial setup | Simple (built-in) |
| **Maintenance** | Managed via GitHub org | Manual user management |
| **Security** | Leverages GitHub 2FA | Separate password mgmt |
| **Audit** | GitHub audit logs | ArgoCD logs only |
| **Dependency** | Requires GitHub availability | No external dependency |
| **Cost** | Free for public repos | Free |

**When to use SSO:**
- ✅ Teams of 5+ people
- ✅ Organization already uses GitHub
- ✅ Need centralized access control
- ✅ Compliance requires audit trails
- ✅ Want to leverage existing 2FA

**When to use local users:**
- ✅ Small teams (1-3 people)
- ✅ No GitHub organization
- ✅ Air-gapped environments
- ✅ Need offline access
- ✅ Simple POC/demo environments

### Common Pitfalls

**1. HTTP Instead of HTTPS**

**Problem**: GitHub OAuth requires HTTPS callback URLs.

**Symptom**:
```
OAuth callback must use HTTPS protocol
```

**Solution**: Complete Chapter 27 (EKS with HTTPS) before attempting SSO.

**2. Incorrect Callback URL**

**Problem**: Typo in GitHub OAuth callback URL.

**Symptom**: After GitHub login, browser shows 404 or "Page not found".

**Correct format**:
```
https://argocd.example.com/api/dex/callback
```

**Wrong examples**:
- ❌ `https://argocd.example.com/callback`
- ❌ `https://argocd.example.com/api/dex`
- ❌ `http://argocd.example.com/api/dex/callback` (HTTP)

**3. Secret Not Base64 Encoded**

**Problem**: Manually creating secret without base64 encoding.

**Wrong**:
```yaml
apiVersion: v1
kind: Secret
data:
  dex.github.clientSecret: my-secret-value  # NOT base64!
```

**Correct (use stringData)**:
```yaml
apiVersion: v1
kind: Secret
stringData:
  dex.github.clientSecret: my-secret-value  # Kubernetes encodes it
```

**4. Organization Name Mismatch**

**Problem**: Case-sensitive organization name.

**Symptom**: User is org member but gets "not authorized" error.

**GitHub org**: `MyCompany`
**Dex config**: `mycompany` ❌

**Solution**: Match exact case from GitHub.

**5. Forgetting to Restart ArgoCD**

**Problem**: Configuration changes don't take effect.

**Symptom**: Login button doesn't appear after applying Dex config.

**Solution**: Always restart after config changes:
```bash
kubectl rollout restart deployment argocd-server -n argocd
```

**6. Missing RBAC Scopes**

**Problem**: Policies reference groups but scopes only include email.

**Wrong**:
```yaml
data:
  policy.csv: |
    g, my-org:backend, role:admin  # Requires 'groups' scope
  scopes: '[email]'  # Missing 'groups'!
```

**Correct**:
```yaml
data:
  scopes: '[email,groups]'
```

**7. Exposed Client Secret**

**Problem**: Committing client secret to Git.

**Symptom**: Security vulnerability - anyone can impersonate your app.

**Prevention**:
- Use Kubernetes secrets
- Add `*.secret.yaml` to `.gitignore`
- Use sealed-secrets or external-secrets for GitOps
- Rotate secrets if exposed

**8. Token Expiration Issues**

**Problem**: Users get logged out unexpectedly.

**Cause**: Short session duration or GitHub token expiry.

**Solution**: Configure longer session:
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-cm
data:
  users.session.duration: "48h"  # Default: 24h
```

## Mental Models & Analogies

### The Nightclub Bouncer Analogy

**Without SSO (Local Users):**
You run a nightclub (ArgoCD) with your own membership cards. Each person needs a unique card (username/password) issued by YOU. You manage the card database, handle lost cards, and verify each card at the door. It's a lot of work!

**With SSO (GitHub OAuth):**
You partner with a trusted organization (GitHub). Instead of issuing your own cards, you accept their membership cards. Someone shows their GitHub card at your door, you call GitHub to verify it's legit, GitHub confirms and tells you what team they're on, and you let them in with appropriate privileges. You don't manage passwords, GitHub does!

**The Bouncer (Dex):**
Your bouncer (Dex) speaks multiple "card languages." Whether someone shows a GitHub card, Google card, or LDAP card, your bouncer translates it into one standard format (OIDC) that your club understands.

### The Embassy Visa Analogy

**GitHub OAuth App = Embassy Consulate:**
You register your app with GitHub, like opening a consulate. GitHub gives you official documents (client ID/secret) proving you're legitimate.

**User Authentication = Visa Application:**
A user wants to visit your country (ArgoCD). They go to the embassy (GitHub), prove their identity (login), and the embassy issues a visa (OAuth token) saying "this person is trustworthy."

**Callback URL = Return Address:**
The visa must be mailed to your official consulate address (callback URL). If the address doesn't match your registration, the embassy rejects the application (OAuth error).

**Token = Stamped Passport:**
The user arrives at your border (ArgoCD) with a stamped passport (token). You verify the stamp is genuine (validate token), check their credentials (RBAC), and grant entry (logged in).

### The Corporate Badge Analogy

**Traditional Login = Individual Badges:**
Every building (app) issues its own badge with unique PIN. You carry 20 different badges with 20 different PINs. Nightmare!

**SSO = Universal Badge:**
Your company issues ONE badge (GitHub account). This badge works across all buildings (ArgoCD, Jenkins, Jira). Security (Dex) at each building verifies your badge with corporate HR (GitHub), checks your department (organization), and grants appropriate access (RBAC).

**Badge Revocation:**
You leave the company. HR deactivates your badge. Automatically, you lose access to ALL buildings. No need to revoke 20 individual badges.

## Troubleshooting Guide

### Issue 1: "Login via GitHub" Button Not Appearing

**Symptoms:**
- ArgoCD login page only shows username/password
- No GitHub login button visible

**Diagnosis:**
```bash
# Check Dex configuration
kubectl get cm argocd-cm -n argocd -o yaml | grep -A 20 dex.config

# Check if Dex server is running
kubectl get pods -n argocd -l app.kubernetes.io/name=argocd-dex-server
```

**Solutions:**

1. **Verify Dex config exists:**
   ```bash
   kubectl get cm argocd-cm -n argocd -o yaml | grep "dex.config"
   ```
   If empty, reapply ConfigMap.

2. **Restart ArgoCD server:**
   ```bash
   kubectl rollout restart deployment argocd-server -n argocd
   ```

3. **Check ArgoCD server logs:**
   ```bash
   kubectl logs -n argocd deployment/argocd-server | grep -i dex
   ```

4. **Verify Dex server is healthy:**
   ```bash
   kubectl logs -n argocd deployment/argocd-dex-server
   ```

### Issue 2: Error After Clicking GitHub Login

**Symptoms:**
- Clicking "Login via GitHub" shows error
- Browser stays on ArgoCD page
- Error message: "Failed to connect to Dex"

**Diagnosis:**
```bash
# Check Dex server status
kubectl get pods -n argocd -l app.kubernetes.io/name=argocd-dex-server

# View Dex logs for errors
kubectl logs -n argocd deployment/argocd-dex-server --tail=50
```

**Solutions:**

1. **Dex pod not running:**
   ```bash
   kubectl get pods -n argocd | grep dex
   # If pod is CrashLoopBackOff, check logs:
   kubectl logs -n argocd <dex-pod-name>
   ```

2. **Invalid client credentials:**
   ```bash
   # Check secret exists and has correct keys
   kubectl get secret argocd-secret -n argocd -o jsonpath='{.data}' | jq
   ```
   Verify keys: `dex.github.clientId` and `dex.github.clientSecret`

3. **Network connectivity:**
   ```bash
   # Test Dex is accessible from server
   kubectl exec -n argocd deployment/argocd-server -- wget -O- http://argocd-dex-server:5556/dex/.well-known/openid-configuration
   ```

### Issue 3: Redirected to GitHub But Can't Authorize

**Symptoms:**
- GitHub login works
- Authorization page shows error
- Message: "Application not found" or "Redirect URI mismatch"

**Diagnosis:**
Check GitHub OAuth app settings:
1. Go to github.com/settings/developers
2. Click your OAuth app
3. Verify callback URL

**Solutions:**

1. **Callback URL mismatch:**
   - **GitHub OAuth app callback**: Must be `https://argocd.example.com/api/dex/callback`
   - **ArgoCD URL in ConfigMap**: Must match domain exactly
   
   ```bash
   # Check configured URL
   kubectl get cm argocd-cm -n argocd -o yaml | grep "url:"
   ```

2. **HTTPS requirement:**
   - GitHub OAuth requires HTTPS
   - HTTP callback URLs are rejected
   - Verify SSL certificate is valid

3. **Wrong OAuth app:**
   - Ensure you're using correct client ID/secret
   - Regenerate credentials if unsure:
     - Go to GitHub OAuth app settings
     - Generate new client secret
     - Update Kubernetes secret
     - Restart ArgoCD

### Issue 4: User Authorized But Gets "Forbidden"

**Symptoms:**
- Successfully logged in via GitHub
- ArgoCD shows: "You are not authorized"
- User sees empty applications page

**Diagnosis:**
```bash
# Check RBAC configuration
kubectl get cm argocd-rbac-cm -n argocd -o yaml

# Check ArgoCD server logs for RBAC denials
kubectl logs -n argocd deployment/argocd-server | grep -i "permission denied"
```

**Solutions:**

1. **No RBAC policy for user:**
   ```yaml
   # Add user to RBAC
   policy.csv: |
     g, user@example.com, role:admin
   ```

2. **Wrong email address:**
   - Check what email GitHub provides:
   ```bash
   # View user's GitHub email
   kubectl logs -n argocd deployment/argocd-server | grep "authenticated as"
   ```
   - GitHub might use different email than expected
   - Use primary email from GitHub settings

3. **Missing scopes:**
   ```yaml
   # Ensure scopes include email
   scopes: '[email,groups]'
   ```

4. **Organization membership:**
   - Verify user is member of GitHub organization specified in Dex config
   - Check organization membership visibility (must be Public or Private with access)

5. **Apply RBAC and restart:**
   ```bash
   kubectl apply -f argocd-rbac-cm.yaml -n argocd
   kubectl rollout restart deployment argocd-server -n argocd
   ```

### Issue 5: SSO Works But Roles Are Wrong

**Symptoms:**
- User can log in successfully
- User has wrong permissions (too many or too few)

**Diagnosis:**
```bash
# Check effective policies for user
kubectl exec -n argocd deployment/argocd-server -- \
  argocd admin settings rbac can user@example.com sync applications '*/*'
```

**Solutions:**

1. **Test specific permissions:**
   ```bash
   # Check what user can do
   argocd admin settings rbac can user@example.com get applications '*/*'
   argocd admin settings rbac can user@example.com sync applications '*/*'
   argocd admin settings rbac can user@example.com delete applications '*/*'
   ```

2. **Review RBAC policies:**
   ```bash
   # View all policies
   kubectl get cm argocd-rbac-cm -n argocd -o yaml
   ```
   
   Check for:
   - Conflicting policies
   - Deny rules (deny always wins)
   - Default policy

3. **Validate RBAC syntax:**
   ```bash
   # Validate RBAC configuration
   argocd admin settings rbac validate --policy-file argocd-rbac-cm.yaml
   ```

4. **Clear and reapply:**
   ```bash
   # Delete and recreate RBAC ConfigMap
   kubectl delete cm argocd-rbac-cm -n argocd
   kubectl apply -f argocd-rbac-cm.yaml -n argocd
   kubectl rollout restart deployment argocd-server -n argocd
   ```

### Issue 6: GitHub Organization Not Found

**Symptoms:**
- Error: "User is not a member of organization"
- User IS a member but still rejected

**Diagnosis:**
```bash
# Check Dex logs for org verification
kubectl logs -n argocd deployment/argocd-dex-server | grep -i "organization"

# Check Dex configuration
kubectl get cm argocd-cm -n argocd -o yaml | grep -A 10 "orgs:"
```

**Solutions:**

1. **Organization name case sensitivity:**
   - GitHub org: `MyCompany`
   - Dex config must match exactly: `MyCompany` (not `mycompany`)

2. **Organization membership visibility:**
   - Go to github.com/orgs/YOUR-ORG/people
   - Check member's visibility is Public (or Private with correct access)
   - Member might be "Private" - make Public or grant org read access

3. **Use correct organization:**
   ```yaml
   dex.config: |
     connectors:
       - type: github
         config:
           orgs:
             - name: correct-org-name  # Check spelling
   ```

4. **Test with personal account:**
   - Temporarily add yourself as admin by email:
   ```yaml
   policy.csv: |
     g, your-github-email@example.com, role:admin
   ```
   - This bypasses org check for testing

### Issue 7: Session Expires Too Quickly

**Symptoms:**
- User logged out after short time
- Need to re-authenticate frequently

**Diagnosis:**
```bash
# Check session duration setting
kubectl get cm argocd-cm -n argocd -o yaml | grep session.duration
```

**Solutions:**

1. **Increase session duration:**
   ```yaml
   apiVersion: v1
   kind: ConfigMap
   metadata:
     name: argocd-cm
     namespace: argocd
   data:
     users.session.duration: "72h"  # 3 days
   ```

2. **Configure token refresh:**
   - GitHub access tokens have fixed expiry
   - Enable refresh tokens (if supported by your setup)
   - Users will be seamlessly re-authenticated

3. **Restart to apply:**
   ```bash
   kubectl apply -f argocd-cm.yaml -n argocd
   kubectl rollout restart deployment argocd-server -n argocd
   ```

## Scaling ArgoCD for Multiple Users

The instructor demonstrated scaling ArgoCD for production use after completing SSO setup. As load increases with more users, ArgoCD components need scaling.

### High Availability (HA) Mode

**Default vs HA:**
- **Default**: Single replica of each component
- **HA**: Multiple replicas for redundancy and load distribution

**HA Manifest Installation:**
```bash
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/ha/install.yaml
```

**What HA provides:**
- **argocd-server**: 3 replicas (API server for UI/CLI)
- **argocd-repo-server**: 2 replicas (Git repository interaction)
- **argocd-application-controller**: 1 replica (state reconciliation)
- **Redis HA**: 3 replicas with Sentinel (caching and queuing)
- **HA Proxy**: Load balancer for Redis

### Manual Scaling

Scale individual components as needed:

**Scale API Server (for more concurrent users):**
```bash
kubectl scale deployment argocd-server --replicas=3 -n argocd
```

**Scale Repo Server (for faster Git operations):**
```bash
kubectl scale deployment argocd-repo-server --replicas=2 -n argocd
```

**Verify scaling:**
```bash
kubectl get pods -n argocd -l app.kubernetes.io/name=argocd-server
```

Output showing 3 pods:
```
NAME                            READY   STATUS    RESTARTS   AGE
argocd-server-7f5b8c9d6-abc12   1/1     Running   0          2m
argocd-server-7f5b8c9d6-def34   1/1     Running   0          2m
argocd-server-7f5b8c9d6-ghi56   1/1     Running   0          5h
```


### Resource Limits

For production, set resource requests/limits:

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: argocd-server
spec:
  template:
    spec:
      containers:
      - name: argocd-server
        resources:
          requests:
            memory: "256Mi"
            cpu: "250m"
          limits:
            memory: "512Mi"
            cpu: "500m"
```

### Horizontal Pod Autoscaling

Auto-scale based on CPU/memory:

```bash
kubectl autoscale deployment argocd-server \
  --min=2 --max=5 \
  --cpu-percent=80 \
  -n argocd
```

## Key Takeaways

1. **SSO is Production-Essential**: Never share admin passwords; use GitHub OAuth for team authentication
2. **HTTPS Required**: OAuth callbacks mandate HTTPS - complete Chapter 27 first
3. **Dex is the Bridge**: ArgoCD uses Dex to translate various identity providers into OIDC
4. **Three Components**: Secret (credentials), ConfigMap (Dex config), RBAC (permissions)
5. **Organization-Based Access**: Grant access by GitHub org membership for easy management
6. **RBAC Still Applies**: SSO handles authentication; RBAC handles authorization
7. **Restart After Changes**: Always restart argocd-server after config changes
8. **Callback URL Critical**: Must be exactly `https://domain/api/dex/callback`
9. **Email and Groups**: Request both scopes for individual and team-based policies
10. **Scale for Load**: Use HA mode or manual scaling for teams with 10+ concurrent users

**Production Checklist:**
- ✅ HTTPS enabled (Chapter 27)
- ✅ GitHub OAuth app created
- ✅ Client ID and secret stored in Kubernetes secret
- ✅ Dex configured with GitHub connector
- ✅ RBAC policies defined for users/teams
- ✅ ArgoCD server restarted
- ✅ SSO login tested successfully
- ✅ User permissions verified
- ✅ Scaling configured based on team size
- ✅ Session duration appropriate for workflow


## Practice Exercises

### Exercise 1: Basic SSO Setup
**Objective**: Implement GitHub SSO from scratch

**Steps:**
1. Create a GitHub organization (or use existing)
2. Register OAuth application with your ArgoCD domain
3. Create Kubernetes secret with credentials
4. Configure Dex in argocd-cm
5. Set up RBAC giving yourself admin access
6. Test login via GitHub

**Success criteria**: Successfully log in using GitHub without admin password

### Exercise 2: Team-Based Access
**Objective**: Configure different roles for different teams

**Scenario**: 
- DevOps team: Admin access
- Developers team: Can sync but not delete
- QA team: Read-only access

**Steps:**
1. Create three teams in your GitHub organization
2. Add yourself to one team for testing
3. Configure RBAC policies for each team
4. Test permissions match expected behavior

**Success criteria**: Different teams have different permissions in ArgoCD

### Exercise 3: Troubleshoot Callback Error
**Objective**: Practice debugging OAuth issues

**Scenario**: Intentionally misconfigure callback URL

**Steps:**
1. Change callback URL in GitHub OAuth app to `https://argocd.example.com/wrong-callback`
2. Try logging in via GitHub
3. Observe the error
4. Diagnose the issue from logs
5. Fix the callback URL
6. Verify login works

**Success criteria**: Understand callback URL errors and how to fix them

### Exercise 4: Multi-Repo Access Control
**Objective**: Restrict users to specific repositories

**Scenario**:
- User A can only sync apps from `frontend-repo`
- User B can only sync apps from `backend-repo`
- Admin can sync all repos

**Steps:**
1. Create RBAC policies with repository restrictions
2. Test each user can access only their repo
3. Verify admins can access all repos

**Success criteria**: Repository-level access control working correctly

### Exercise 5: Session Management
**Objective**: Configure and test session duration

**Steps:**
1. Set session duration to 5 minutes for testing
2. Log in via GitHub
3. Wait 6 minutes
4. Try to access ArgoCD
5. Observe re-authentication requirement
6. Set session to appropriate production duration (24h)

**Success criteria**: Understand session expiry and configuration

### Exercise 6: Scale for Load
**Objective**: Configure ArgoCD for high availability

**Steps:**
1. Check current replica count for argocd-server
2. Scale to 3 replicas
3. Generate load (multiple browser sessions)
4. Verify load is distributed across replicas
5. Simulate pod failure (delete one replica)
6. Verify service continues without interruption

**Success criteria**: HA setup survives pod failures

## Further Reading

**Official Documentation:**
- [ArgoCD SSO Configuration](https://argo-cd.readthedocs.io/en/stable/operator-manual/user-management/#sso)
- [Dex Documentation](https://dexidp.io/docs/)
- [GitHub OAuth Apps](https://docs.github.com/en/developers/apps/building-oauth-apps)

**Security:**
- [OAuth 2.0 Security Best Practices](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-security-topics)
- [OIDC Specification](https://openid.net/specs/openid-connect-core-1_0.html)
- [ArgoCD Security Considerations](https://argo-cd.readthedocs.io/en/stable/operator-manual/security/)

**RBAC:**
- [ArgoCD RBAC Documentation](https://argo-cd.readthedocs.io/en/stable/operator-manual/rbac/)
- [Kubernetes RBAC](https://kubernetes.io/docs/reference/access-authn-authz/rbac/)

**Scaling:**
- [ArgoCD High Availability](https://argo-cd.readthedocs.io/en/stable/operator-manual/high_availability/)
- [Performance Tuning](https://argo-cd.readthedocs.io/en/stable/operator-manual/high_availability/#performance)

**Alternative Identity Providers:**
- [Google OAuth with ArgoCD](https://argo-cd.readthedocs.io/en/stable/operator-manual/user-management/google/)
- [Microsoft Azure AD](https://argo-cd.readthedocs.io/en/stable/operator-manual/user-management/microsoft/)
- [Okta SAML](https://argo-cd.readthedocs.io/en/stable/operator-manual/user-management/okta/)
- [LDAP Integration](https://argo-cd.readthedocs.io/en/stable/operator-manual/user-management/#dex)

**Video References:**
- Original video timestamp: ~5:04:00 - 5:21:00 (SSO setup and testing)
- Instructor: Shubham Londhe (TrainWithShubham)
- Course: "ArgoCD In One Shot | Full CICD Pipeline | ArgoCD & GitHub Actions"

---

**Next Chapter Preview:**

