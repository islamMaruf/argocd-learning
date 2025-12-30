# Chapter 31: Continuous Integration with GitHub Actions

## Prerequisites

Before diving into this chapter, ensure you have:

1. **Completed Chapter 30**: Understanding of application deployment and manual deployment pain points
2. **GitHub Account**: Active GitHub account with repository access
3. **AWS IAM Knowledge**: Understanding of IAM users, roles, and policies
4. **Docker Fundamentals**: Knowledge of Docker build, tag, and push workflows
5. **YAML Syntax**: Familiarity with YAML for workflow configuration
6. **Git Basics**: Understanding of branches, commits, and push operations
7. **ECR Access**: AWS Elastic Container Registry configured and accessible
8. **Security Awareness**: Understanding of least privilege principle and secrets management

## Introduction

In the previous chapter, we witnessed the painful reality of manual deployments—30-45 minutes spent manually building Docker images, tagging them, pushing to ECR, updating Helm values, and committing changes. This is where the "I" in CI/CD comes into play: **Continuous Integration**.

The instructor emphasizes a crucial lesson:

> *(It is all manual. I need to automate this. I don't want to wait for hours.)*

This chapter bridges the gap between manual deployment workflows and fully automated GitOps pipelines. We'll implement GitHub Actions to automate:
- Code change detection
- Docker image building and pushing to ECR
- Helm values updates
- Git commits for triggering ArgoCD sync

The beautiful part? Once configured, **you never touch the deployment process manually again**. Push code to GitHub, and the entire CI/CD pipeline handles everything—from building containers to deploying to production.

## Concept Overview

### GitOps Definition

The instructor clarifies the difference between DevOps and GitOps:

> *(What is GitOps? GitOps says your Git and your version control system is the single source of truth.)*

**Key Principles**:
- **Git as Single Source of Truth**: Everything deployed in production must match what's in Git
- **Declarative Configuration**: Infrastructure and application state defined in Git
- **Automated Synchronization**: Changes in Git automatically trigger deployments
- **Auditability**: Git history provides complete audit trail of who changed what and when
- **Rollback Capability**: Git history enables instant rollback to any previous state

### Configuration Drift Problem

The instructor demonstrates a critical production issue:

> *(Do those values match the code in GitHub? No. This means what's running in production doesn't match the GitHub state.)*

**Consequences of Configuration Drift**:
1. **Lost Auditability**: No record of who made changes or why
2. **Impossible Rollback**: Can't revert to previous working state
3. **Team Confusion**: Different team members see different states
4. **Compliance Issues**: Production state doesn't match documented configuration
5. **Debugging Nightmares**: Can't reproduce issues from Git history

### CI vs CD Breakdown

```
┌─────────────────────────────────────────────────────────────┐
│                    CI/CD Pipeline Overview                  │
└─────────────────────────────────────────────────────────────┘

┌──────────────────────────────────────┐
│  Continuous Integration (CI)         │  ← This Chapter
│  • Detect code changes               │
│  • Build Docker images               │
│  • Tag with version/SHA              │
│  • Push to ECR                       │
│  • Update Helm values                │
│  • Commit changes to Git             │
│                                      │
│  Tool: GitHub Actions                │
└──────────────────────────────────────┘
                  ↓
┌──────────────────────────────────────┐
│  Continuous Deployment (CD)          │  ← Already Done (Chapter 30)
│  • Detect Git changes                │
│  • Pull updated Helm values          │
│  • Deploy to Kubernetes              │
│  • Verify health                     │
│  • Self-heal if needed               │
│                                      │
│  Tool: ArgoCD                        │
└──────────────────────────────────────┘
```

### GitHub Actions Workflow Architecture

```
Developer Workflow:
┌─────────────┐
│  Developer  │
│  Makes Code │
│  Change     │
└─────┬───────┘
      ↓
┌─────────────────────────────────────────────────────────┐
│  Git Push to 'gitops' Branch                           │
└─────┬───────────────────────────────────────────────────┘
      ↓
┌─────────────────────────────────────────────────────────┐
│  GitHub Actions Triggered (On Push Event)              │
│                                                         │
│  Job 1: Detect Changes                                 │
│    • Analyze which microservices changed              │
│    • Filter by src/ path changes                       │
│    • Output: changed_services matrix                   │
│                                                         │
│  Job 2: Deploy (Matrix Strategy - Parallel)           │
│    For each changed service:                           │
│      1. Configure AWS Credentials                      │
│      2. Login to ECR                                   │
│      3. Build Docker image                             │
│      4. Tag with Git SHA                               │
│      5. Push to ECR                                    │
│      6. Update Helm values.yaml                        │
│      7. Commit updated values to Git                   │
│                                                         │
│  Job 3: Deployment Summary                             │
│    • Report which services deployed                    │
│    • Show commit SHA                                   │
│    • List updated images                               │
└─────┬───────────────────────────────────────────────────┘
      ↓
┌─────────────────────────────────────────────────────────┐
│  ArgoCD Detects Git Change                             │
│    • Polls Git repository (gitops branch)              │
│    • Detects Helm values update                        │
│    • Syncs new images to EKS cluster                   │
│    • Verifies health                                   │
└─────────────────────────────────────────────────────────┘
```

### Path-Based Filtering Strategy

The instructor emphasizes intelligent workflow design:

> *(Here you need to use your brain—I don't want changes in the entire repository. If README changes, my pipeline shouldn't run.)*

**Path Filtering Logic**:
```yaml
on:
  push:
    branches:
      - gitops
    paths:
      - 'src/**'  # Only trigger on source code changes
```

This prevents unnecessary builds when documentation or configuration files change, saving time and compute resources.

## Core Theory

### 1. GitHub Actions Fundamentals

GitHub Actions is a CI/CD platform built directly into GitHub, providing:
- **Runners**: Virtual machines (Ubuntu, Windows, macOS) that execute workflows
- **Workflows**: YAML files defining automation pipelines
- **Jobs**: Groups of steps executed on the same runner
- **Steps**: Individual tasks (shell commands or actions)
- **Actions**: Reusable units of code (from GitHub Marketplace or custom)
- **Secrets**: Encrypted environment variables for sensitive data
- **Matrix Strategy**: Parallel execution of jobs with different parameters

**Key Advantages**:
- No external CI/CD tool setup required
- Tight integration with GitHub repository
- Free tier includes 2,000 minutes/month for private repositories
- Rich ecosystem of community actions
- Built-in secrets management
- Native support for Docker and container registries

### 2. Workflow File Structure

GitHub Actions workflows live in `.github/workflows/` directory:

```
retail-store-app/
├── .github/
│   └── workflows/
│       └── deploy.yml  # Main CI/CD workflow
├── src/
│   ├── ui/
│   ├── cart/
│   ├── catalog/
│   ├── checkout/
│   └── orders/
├── helm-charts/
│   └── retail-store/
│       └── values.yaml
└── argocd/
    ├── applications/
    └── projects/
```

**Workflow YAML Components**:
```yaml
name: Deploy  # Workflow name (appears in GitHub UI)

on:  # Trigger conditions
  push:
    branches:
      - gitops  # Only trigger on this branch
    paths:
      - 'src/**'  # Only when source code changes

env:  # Environment variables (available to all jobs)
  AWS_REGION: ${{ secrets.AWS_REGION }}

jobs:  # One or more jobs to execute
  detect-changes:  # Job ID
    runs-on: ubuntu-latest  # Runner operating system
    outputs:  # Values accessible by other jobs
      changed_services: ${{ steps.changes.outputs.changes }}
    steps:  # Sequential tasks
      - name: Checkout code
        uses: actions/checkout@v4  # Reusable action
      - name: Detect changes
        id: changes
        run: |  # Shell commands
          echo "ui=true" >> $GITHUB_OUTPUT
```

### 3. AWS IAM Security Configuration

The instructor emphasizes the **Least Privilege Principle**:

> *(Don't mix up your users. Don't use the same user who created the EKS cluster for GitHub. Create a separate user.)*

**IAM User Setup for GitHub Actions**:

1. **Create Dedicated User**:
   - Name: `github-actions-ecr-user`
   - Purpose: Only ECR access, no cluster management
   - Reason: Minimize blast radius if credentials compromised

2. **Required Permissions** (AI-assisted policy):
   ```json
   {
     "Version": "2012-10-17",
     "Statement": [
       {
         "Effect": "Allow",
         "Action": [
           "ecr:GetAuthorizationToken",
           "ecr:BatchCheckLayerAvailability",
           "ecr:GetDownloadUrlForLayer",
           "ecr:PutImage",
           "ecr:InitiateLayerUpload",
           "ecr:UploadLayerPart",
           "ecr:CompleteLayerUpload",
           "ecr:CreateRepository",
           "ecr:DescribeRepositories",
           "ecr:ListImages",
           "ecr:DescribeImages",
           "ecr:BatchGetImage",
           "ecr:GetLifecyclePolicy",
           "ecr:ListTagsForResource"
         ],
         "Resource": "*"
       }
     ]
   }
   ```

3. **Generate Access Keys**:
   - Access Key ID: `AKIAIOSFODNN7EXAMPLE`
   - Secret Access Key: `wJalrXUtnFEMI/K7MDENG/bPxRfiCYEXAMPLEKEY`

4. **Store as GitHub Secrets**:
   - Navigate to: `Repository → Settings → Secrets and variables → Actions`
   - Add secrets:
     - `AWS_ACCESS_KEY_ID`
     - `AWS_SECRET_ACCESS_KEY`
     - `AWS_REGION` (e.g., `us-west-2`)
     - `AWS_ACCOUNT_ID` (e.g., `123456789012`)

**Security Best Practices**:
- Never commit AWS credentials to Git
- Rotate access keys every 90 days
- Use IAM roles for EC2 instances (not applicable here but good practice)
- Monitor CloudTrail logs for unusual API calls
- Enable MFA for IAM users with console access
- Use AWS Organizations SCPs to enforce security policies

### 4. Matrix Strategy for Parallel Builds

The instructor highlights efficiency gains:

> *(This matrix is very important, friends, because you can run multiple jobs in parallel.)*

**How Matrix Strategy Works**:

```yaml
jobs:
  deploy:
    needs: detect-changes
    if: needs.detect-changes.outputs.changed_services != ''
    runs-on: ubuntu-latest
    strategy:
      matrix:
        service: ${{ fromJson(needs.detect-changes.outputs.changed_services) }}
    
    steps:
      - name: Build ${{ matrix.service }}
        run: |
          echo "Building ${{ matrix.service }}..."
          docker build -t ${{ matrix.service }}:latest src/${{ matrix.service }}
```

**Example Execution**:
- If 3 services changed (ui, cart, orders), GitHub Actions spawns 3 parallel jobs
- Each job runs on separate runner simultaneously
- Total build time = time for slowest service (not sum of all)
- Visualization in GitHub UI:

```
Detect Changes ✓ (10s)
    ↓
    ├─ Deploy ui     (2m 30s) ✓
    ├─ Deploy cart   (1m 45s) ✓
    └─ Deploy orders (2m 10s) ✓
    ↓
Deployment Summary ✓ (5s)
```

**Benefits**:
- **Speed**: 5 microservices building serially = 10 minutes; parallel = 2 minutes
- **Efficiency**: Utilize GitHub Actions' concurrent job limit (20 for free tier)
- **Clarity**: Each service has isolated logs for debugging
- **Scalability**: Adding new microservices requires no workflow changes

### 5. ECR Image Naming Convention

ECR images follow a strict naming pattern:

```
<account-id>.dkr.ecr.<region>.amazonaws.com/<repository-name>:<tag>

Example:
123456789012.dkr.ecr.us-west-2.amazonaws.com/retail-store-ui:abc123def
                                                              ↑
                                                              Git SHA (immutable tag)
```

**Tagging Strategy**:
- **Git SHA**: `abc123def` (short commit hash, 7 characters)
  - **Pros**: Immutable, traceable to exact code version
  - **Cons**: Not human-readable
- **Semantic Versioning**: `v1.2.3`
  - **Pros**: Human-readable, follows semver standards
  - **Cons**: Requires manual version bumping
- **Date-based**: `2024-07-27-153045`
  - **Pros**: Sortable, indicates deployment time
  - **Cons**: Doesn't indicate code state
- **Latest**: `:latest`
  - **⚠️ NEVER USE IN PRODUCTION**: Not immutable, causes unpredictable rollouts

**Recommended**: Use Git SHA for production, latest for development.

### 6. Helm Values Update Automation

After pushing to ECR, the workflow updates Helm values:

```yaml
- name: Update Helm values
  run: |
    REPO="${{ secrets.AWS_ACCOUNT_ID }}.dkr.ecr.${{ secrets.AWS_REGION }}.amazonaws.com"
    SERVICE="${{ matrix.service }}"
    TAG="${{ github.sha }}"
    
    # Update main image if service has it
    if yq eval ".${SERVICE}.image" helm-charts/retail-store/values.yaml > /dev/null 2>&1; then
      yq eval ".${SERVICE}.image.repository = \"${REPO}/retail-store-${SERVICE}\"" -i helm-charts/retail-store/values.yaml
      yq eval ".${SERVICE}.image.tag = \"${TAG}\"" -i helm-charts/retail-store/values.yaml
    fi
    
    git config --global user.name "GitHub Actions"
    git config --global user.email "actions@github.com"
    git add helm-charts/retail-store/values.yaml
    git commit -m "Updated ${SERVICE} image to ${TAG}"
    git push origin gitops
```

**Why This Matters**:
- **Traceability**: Git commit links code change to deployment
- **ArgoCD Trigger**: Git push automatically triggers ArgoCD sync
- **Rollback**: Revert Git commit to instantly roll back
- **Audit Trail**: Git history shows who deployed what and when

### 7. AI-Assisted Workflow Generation

The instructor demonstrates using AI (Kria, Claude 4.0) to generate workflows:

> *(I'll tell Kria: Hey Kria, do me a favor... generate .github workflow for this application.)*

**AI Workflow Generation Process**:

1. **Specification Phase**:
   ```
   User Prompt:
   "I want to generate .github/workflows for this application which does:
   1. Detect any new changes
   2. Build and push Docker images to ECR
   3. Update the values in Helm charts"
   ```

2. **Design Phase**:
   - AI analyzes repository structure
   - Identifies microservices (src/ui, src/cart, etc.)
   - Proposes workflow with jobs: detect-changes, deploy, summary
   - Shows YAML structure for review

3. **Implementation Phase**:
   - AI generates complete workflow file
   - Creates task list (create .github/workflows/, configure triggers, etc.)
   - Executes tasks step-by-step

4. **Review Phase** (Critical):
   > *(You have to review it. Don't tell your boss later: 'I didn't write it, AI did.')*

**AI Benefits**:
- **Speed**: Generates complex workflows in minutes vs. hours
- **Best Practices**: Suggests security policies, error handling
- **Learning**: Explains each step, helping you understand GitOps

**AI Limitations**:
- **Context Gaps**: May assume default configurations
- **Over-Engineering**: Might add unnecessary complexity
- **Security Blind Spots**: May suggest overly permissive IAM policies
- **No Business Context**: Doesn't understand your specific requirements

**Key Lesson**:
> *(AI is an assistant. So you need a human in the loop. Treat AI as an assistant. Sharpen your own knowledge.)*

## Step-by-Step Walkthrough

### Step 1: Create GitHub Actions Workflow Directory

```bash
# Navigate to repository root
cd retail-store-app

# Switch to gitops branch (production branch)
git checkout gitops

# Create workflows directory
mkdir -p .github/workflows

# Verify structure
tree .github/
# Output:
# .github/
# └── workflows/
```

### Step 2: Create Deploy Workflow File

Create `.github/workflows/deploy.yml`:

```yaml
name: Deploy

on:
  push:
    branches:
      - gitops  # Only trigger on gitops branch
    paths:
      - 'src/**'  # Only when source code changes

env:
  AWS_REGION: ${{ secrets.AWS_REGION }}

jobs:
  detect-changes:
    runs-on: ubuntu-latest
    outputs:
      changed_services: ${{ steps.changes.outputs.changes }}
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
        with:
          fetch-depth: 2  # Need previous commit for diff
      
      - name: Detect changed services
        id: changes
        run: |
          # Get list of changed files in src/
          CHANGED_FILES=$(git diff --name-only HEAD^ HEAD | grep '^src/')
          
          # Extract service names
          SERVICES=""
          for service in ui cart catalog checkout orders; do
            if echo "$CHANGED_FILES" | grep -q "^src/$service/"; then
              SERVICES="$SERVICES\"$service\","
            fi
          done
          
          # Remove trailing comma and format as JSON array
          SERVICES=$(echo "[$SERVICES]" | sed 's/,]/]/')
          
          echo "changes=$SERVICES" >> $GITHUB_OUTPUT
          echo "Changed services: $SERVICES"

  deploy:
    needs: detect-changes
    if: needs.detect-changes.outputs.changed_services != '[]'
    runs-on: ubuntu-latest
    
    strategy:
      matrix:
        service: ${{ fromJson(needs.detect-changes.outputs.changed_services) }}
    
    steps:
      - name: Checkout code
        uses: actions/checkout@v4
      
      - name: Configure AWS credentials
        uses: aws-actions/configure-aws-credentials@v4
        with:
          aws-access-key-id: ${{ secrets.AWS_ACCESS_KEY_ID }}
          aws-secret-access-key: ${{ secrets.AWS_SECRET_ACCESS_KEY }}
          aws-region: ${{ secrets.AWS_REGION }}
      
      - name: Login to Amazon ECR
        id: login-ecr
        uses: aws-actions/amazon-ecr-login@v2
      
      - name: Build and push Docker image
        env:
          ECR_REGISTRY: ${{ steps.login-ecr.outputs.registry }}
          ECR_REPOSITORY: retail-store-${{ matrix.service }}
          IMAGE_TAG: ${{ github.sha }}
        run: |
          # Create ECR repository if it doesn't exist
          aws ecr describe-repositories --repository-names $ECR_REPOSITORY || \
            aws ecr create-repository --repository-name $ECR_REPOSITORY
          
          # Build Docker image
          docker build -t $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG src/${{ matrix.service }}
          
          # Push to ECR
          docker push $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG
          
          echo "Pushed image: $ECR_REGISTRY/$ECR_REPOSITORY:$IMAGE_TAG"
      
      - name: Update Helm values
        env:
          SERVICE: ${{ matrix.service }}
          IMAGE_TAG: ${{ github.sha }}
        run: |
          # Install yq for YAML manipulation
          sudo wget https://github.com/mikefarah/yq/releases/latest/download/yq_linux_amd64 -O /usr/bin/yq
          sudo chmod +x /usr/bin/yq
          
          # Update image tag in values.yaml
          REPO="${{ secrets.AWS_ACCOUNT_ID }}.dkr.ecr.${{ secrets.AWS_REGION }}.amazonaws.com"
          
          if yq eval ".${SERVICE}.image" helm-charts/retail-store/values.yaml > /dev/null 2>&1; then
            yq eval ".${SERVICE}.image.repository = \"${REPO}/retail-store-${SERVICE}\"" -i helm-charts/retail-store/values.yaml
            yq eval ".${SERVICE}.image.tag = \"${IMAGE_TAG}\"" -i helm-charts/retail-store/values.yaml
          fi
          
          echo "Updated ${SERVICE} image tag to ${IMAGE_TAG}"
      
      - name: Commit and push changes
        run: |
          git config --global user.name "GitHub Actions Bot"
          git config --global user.email "actions@github.com"
          git add helm-charts/retail-store/values.yaml
          git commit -m "ci: update ${{ matrix.service }} image to ${{ github.sha }}"
          git push origin gitops

  summary:
    needs: [detect-changes, deploy]
    if: always()
    runs-on: ubuntu-latest
    
    steps:
      - name: Deployment summary
        run: |
          echo "## Deployment Summary" >> $GITHUB_STEP_SUMMARY
          echo "**Commit:** ${{ github.sha }}" >> $GITHUB_STEP_SUMMARY
          echo "**Branch:** ${{ github.ref_name }}" >> $GITHUB_STEP_SUMMARY
          echo "**Triggered by:** ${{ github.actor }}" >> $GITHUB_STEP_SUMMARY
          echo "**Changed services:**" >> $GITHUB_STEP_SUMMARY
          echo '${{ needs.detect-changes.outputs.changed_services }}' >> $GITHUB_STEP_SUMMARY
          echo "**Status:** ${{ job.status }}" >> $GITHUB_STEP_SUMMARY
```

### Step 3: Configure GitHub Secrets

1. **Create IAM User**:
```bash
# Using AI assistance (Amazon Q)
aws iam create-user --user-name github-actions-ecr-user

# Attach ECR policy
aws iam attach-user-policy \
  --user-name github-actions-ecr-user \
  --policy-arn arn:aws:iam::aws:policy/AmazonEC2ContainerRegistryPowerUser

# Generate access keys
aws iam create-access-key --user-name github-actions-ecr-user
```

2. **Add Secrets to GitHub**:
   - Navigate to: `https://github.com/<your-org>/<repo>/settings/secrets/actions`
   - Click "New repository secret"
   - Add the following:
     - `AWS_ACCESS_KEY_ID`: From IAM user creation
     - `AWS_SECRET_ACCESS_KEY`: From IAM user creation
     - `AWS_REGION`: Your AWS region (e.g., `us-west-2`)
     - `AWS_ACCOUNT_ID`: Your 12-digit AWS account ID

### Step 4: Test the Workflow

1. **Make a Code Change**:
```bash
# Switch to gitops branch
git checkout gitops

# Make a simple change to test
cd src/ui/src/main/resources/templates
echo "<!-- Test change -->" >> home.html

# Commit and push
git add .
git commit -m "test: verify GitHub Actions workflow"
git push origin gitops
```

2. **Monitor Workflow Execution**:
   - Navigate to: `https://github.com/<your-org>/<repo>/actions`
   - Click on the running workflow
   - Observe jobs: `detect-changes`, `deploy`, `summary`

3. **Expected Behavior**:
   - `detect-changes`: Identifies `ui` service changed
   - `deploy`: Builds and pushes `retail-store-ui` image to ECR
   - `summary`: Reports successful deployment

### Step 5: Verify ECR Image

```bash
# List ECR repositories
aws ecr describe-repositories --region us-west-2

# List images in ui repository
aws ecr list-images \
  --repository-name retail-store-ui \
  --region us-west-2

# Output should show image tagged with Git SHA
{
  "imageIds": [
    {
      "imageDigest": "sha256:abc123...",
      "imageTag": "abc123def"  # Your Git commit SHA
    }
  ]
}
```

### Step 6: Verify Helm Values Update

```bash
# Check values.yaml in Git
git pull origin gitops
cat helm-charts/retail-store/values.yaml

# Should see updated image tag:
ui:
  image:
    repository: 123456789012.dkr.ecr.us-west-2.amazonaws.com/retail-store-ui
    tag: abc123def  # Your Git SHA
```

### Step 7: Watch ArgoCD Sync

```bash
# Port-forward to ArgoCD UI
kubectl port-forward svc/argocd-server -n argocd 8080:443

# Open browser to https://localhost:8080
# Login with admin credentials

# Observe ui application:
# - Status: Syncing → Synced
# - Health: Progressing → Healthy
```

**What's Happening Behind the Scenes**:
1. GitHub Actions pushed image to ECR
2. GitHub Actions committed updated Helm values to Git
3. ArgoCD detected Git change (polls every 3 minutes by default)
4. ArgoCD applied new Helm values to Kubernetes
5. Kubernetes pulled new image from ECR
6. Kubernetes deployed updated pods

### Step 8: Verify Application

```bash
# Get LoadBalancer URL
cd infrastructure/terraform
terraform output retail_store_url

# Or directly from Kubernetes
kubectl get ingress -n retail-store

# Open in browser and verify changes appear
```

The instructor's excitement:

> *(Hello friends, how was the video? If you enjoyed it, like, share, and subscribe. Complete GitOps Kubernetes to production in one shot.)*

### Step 9: Test Multiple Service Changes

```bash
# Make changes to multiple services
echo "# Test" >> src/cart/README.md
echo "# Test" >> src/catalog/README.md
echo "# Test" >> src/checkout/README.md
echo "# Test" >> src/orders/README.md
echo "# Test" >> src/ui/README.md

git add src/
git commit -m "test: multiple service changes"
git push origin gitops
```

**Expected Behavior**:
- GitHub Actions detects all 5 services changed
- Matrix strategy spawns 5 parallel jobs
- All services build and push simultaneously
- Total time ≈ slowest service (not sum of all)

### Step 10: Handle Build Failures

Intentionally break a build to test error handling:

```bash
# Break Dockerfile
cd src/ui
echo "INVALID SYNTAX" >> Dockerfile

git add .
git commit -m "test: intentional build failure"
git push origin gitops
```

**What Happens**:
1. GitHub Actions detects change
2. Docker build fails
3. Job marked as failed (red X in GitHub UI)
4. Other services continue building (failure isolation)
5. Summary shows which services failed

**Troubleshooting**:
- Click on failed job
- Expand "Build and push Docker image" step
- Read error logs
- Fix issue and re-run workflow with "Re-run failed jobs" button

## Practical Examples

### Example 1: Path-Based Filtering Optimization

**Scenario**: Developers frequently update README files, triggering unnecessary builds.

**Solution**: Exclude documentation from trigger paths.

```yaml
on:
  push:
    branches:
      - gitops
    paths:
      - 'src/**/src/**'  # Only source code
      - 'src/**/Dockerfile'  # Docker configs
      - '!src/**/README.md'  # Exclude READMEs
```

**Benefit**: Reduces pipeline runs by ~40% in typical projects.

### Example 2: Multi-Environment Workflows

**Scenario**: Need separate workflows for dev, staging, production.

**Solution**: Branch-based environments.

```yaml
on:
  push:
    branches:
      - develop  # Dev environment
      - staging  # Staging environment
      - main     # Production environment

jobs:
  deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Set environment
        run: |
          case "${{ github.ref_name }}" in
            develop) ENV="dev" ;;
            staging) ENV="staging" ;;
            main) ENV="prod" ;;
          esac
          echo "ENVIRONMENT=$ENV" >> $GITHUB_ENV
      
      - name: Deploy to ${{ env.ENVIRONMENT }}
        run: |
          echo "Deploying to ${{ env.ENVIRONMENT }}..."
          # Use environment-specific secrets
          # Deploy to environment-specific EKS cluster
```

### Example 3: Slack Notifications

**Scenario**: Team wants real-time notifications of deployments.

**Solution**: Add Slack notification step.

```yaml
jobs:
  notify:
    needs: deploy
    if: always()
    runs-on: ubuntu-latest
    steps:
      - name: Send Slack notification
        uses: slackapi/slack-github-action@v1
        with:
          webhook-url: ${{ secrets.SLACK_WEBHOOK_URL }}
          payload: |
            {
              "text": "Deployment ${{ job.status }}",
              "blocks": [
                {
                  "type": "section",
                  "text": {
                    "type": "mrkdwn",
                    "text": "*Deployment ${{ job.status }}*\nCommit: `${{ github.sha }}`\nActor: ${{ github.actor }}"
                  }
                }
              ]
            }
```

### Example 4: Image Scanning with Trivy

**Scenario**: Need to scan images for vulnerabilities before deploying.

**Solution**: Add Trivy security scan step.

```yaml
- name: Run Trivy vulnerability scanner
  uses: aquasecurity/trivy-action@master
  with:
    image-ref: ${{ env.ECR_REGISTRY }}/${{ env.ECR_REPOSITORY }}:${{ env.IMAGE_TAG }}
    format: 'sarif'
    output: 'trivy-results.sarif'

- name: Upload Trivy results to GitHub Security tab
  uses: github/codeql-action/upload-sarif@v2
  with:
    sarif_file: 'trivy-results.sarif'

- name: Fail on critical vulnerabilities
  run: |
    if grep -q '"severity":"CRITICAL"' trivy-results.sarif; then
      echo "Critical vulnerabilities found!"
      exit 1
    fi
```

### Example 5: Rollback Mechanism

**Scenario**: Deployment introduced a bug; need quick rollback.

**Solution**: Revert Git commit that updated Helm values.

```bash
# Find the problematic commit
git log helm-charts/retail-store/values.yaml

# Revert the commit
git revert abc123def

# Push revert commit
git push origin gitops

# ArgoCD automatically syncs to previous image version
```

**Key Insight**: With GitOps, rollback is just a `git revert`. No complex deployment scripts needed.

### Example 6: Caching Docker Layers

**Scenario**: Docker builds are slow (10+ minutes per microservice).

**Solution**: Use GitHub Actions caching for Docker layers.

```yaml
- name: Set up Docker Buildx
  uses: docker/setup-buildx-action@v3

- name: Build and push with cache
  uses: docker/build-push-action@v5
  with:
    context: src/${{ matrix.service }}
    push: true
    tags: ${{ env.ECR_REGISTRY }}/${{ env.ECR_REPOSITORY }}:${{ env.IMAGE_TAG }}
    cache-from: type=gha
    cache-to: type=gha,mode=max
```

**Benefit**: Subsequent builds use cached layers, reducing build time from 10 minutes to 2 minutes.

## Deep Dive

### 1. GitHub Actions Runner Architecture

**Runner Types**:
- **GitHub-hosted Runners**:
  - Ubuntu 22.04, Windows Server 2022, macOS 12
  - 2-core CPU, 7 GB RAM, 14 GB SSD
  - Free: 2,000 minutes/month (private repos), unlimited (public repos)
  - Ephemeral: Fresh VM for each job
  - No data persistence between runs

- **Self-hosted Runners**:
  - Custom hardware (on-premises or cloud VMs)
  - Any OS that supports Node.js
  - Persistent environment
  - No minute limits
  - Use cases: GPU workloads, large datasets, air-gapped environments

**How Runners Work**:
1. Workflow triggered by Git event
2. GitHub queues job
3. Runner polls GitHub for jobs
4. Runner downloads code and executes steps
5. Runner uploads logs and artifacts
6. Runner cleans up and waits for next job

**Runner Security**:
- Each job runs in isolated container
- Secrets injected at runtime, never written to disk
- Logs scrubbed of secret values
- Network egress monitored and limited

### 2. GitHub Actions Context and Expressions

**Context Objects** (available in workflows):

```yaml
${{ github.sha }}           # Commit SHA
${{ github.ref_name }}      # Branch name
${{ github.actor }}         # User who triggered workflow
${{ github.event_name }}    # push, pull_request, etc.
${{ github.repository }}    # owner/repo
${{ secrets.AWS_REGION }}   # Secret value
${{ env.ENVIRONMENT }}      # Environment variable
${{ steps.login-ecr.outputs.registry }}  # Step output
```

**Expression Functions**:

```yaml
# String manipulation
${{ contains(github.ref, 'main') }}  # Boolean
${{ startsWith(github.ref, 'refs/tags') }}
${{ endsWith(github.event.ref, '/main') }}
${{ format('Image: {0}:{1}', repo, tag) }}

# JSON manipulation
${{ toJson(github.event) }}  # Convert to JSON string
${{ fromJson(needs.detect-changes.outputs.changed_services) }}  # Parse JSON

# Conditionals
${{ github.event_name == 'push' && github.ref == 'refs/heads/main' }}
```

**Advanced Example**:
```yaml
- name: Conditional deployment
  if: |
    github.event_name == 'push' &&
    github.ref == 'refs/heads/main' &&
    !contains(github.event.head_commit.message, '[skip ci]')
  run: |
    echo "Deploying to production..."
```

### 3. Debugging Workflows

**Enable Debug Logging**:
```bash
# Set repository secrets
DEBUG: true
ACTIONS_STEP_DEBUG: true
```

**Common Issues and Solutions**:

| Issue | Symptom | Solution |
|-------|---------|----------|
| **Secrets not found** | `Error: Input required and not supplied: aws-access-key-id` | Verify secret name matches exactly (case-sensitive) |
| **IAM permissions** | `AccessDeniedException: User is not authorized to perform: ecr:CreateRepository` | Add missing IAM permissions |
| **Git push fails** | `remote: Permission denied` | Ensure `GITHUB_TOKEN` has write permissions |
| **Docker build fails** | `error building image: failed to solve with frontend dockerfile.v0` | Check Dockerfile syntax, verify base image exists |
| **Job timeout** | `Error: The operation was canceled.` | Increase `timeout-minutes` or optimize build |
| **Rate limits** | `Error: API rate limit exceeded` | Use authentication tokens, cache dependencies |

**Debugging Steps**:
1. Check workflow logs in GitHub UI
2. Re-run job with "Enable debug logging"
3. Add `echo` statements to shell scripts
4. Use `actions/upload-artifact` to save debug files
5. Test workflow locally with `act` (GitHub Actions runner simulator)

### 4. Workflow Optimization Techniques

**1. Caching Dependencies**:
```yaml
- name: Cache Maven dependencies
  uses: actions/cache@v3
  with:
    path: ~/.m2/repository
    key: ${{ runner.os }}-maven-${{ hashFiles('**/pom.xml') }}
    restore-keys: |
      ${{ runner.os }}-maven-
```

**2. Parallel Job Execution**:
```yaml
jobs:
  lint:
    runs-on: ubuntu-latest
    steps: [...]
  
  test:
    runs-on: ubuntu-latest
    steps: [...]
  
  build:
    needs: [lint, test]  # Runs after both lint and test complete
    runs-on: ubuntu-latest
    steps: [...]
```

**3. Conditional Job Execution**:
```yaml
jobs:
  deploy-dev:
    if: github.ref == 'refs/heads/develop'
    runs-on: ubuntu-latest
    steps: [...]
  
  deploy-prod:
    if: github.ref == 'refs/heads/main'
    runs-on: ubuntu-latest
    steps: [...]
```

**4. Reusable Workflows**:
```yaml
# .github/workflows/build-microservice.yml
name: Build Microservice
on:
  workflow_call:
    inputs:
      service:
        required: true
        type: string

jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - name: Build ${{ inputs.service }}
        run: |
          docker build -t ${{ inputs.service }}:latest src/${{ inputs.service }}

# .github/workflows/deploy.yml
jobs:
  build-ui:
    uses: ./.github/workflows/build-microservice.yml
    with:
      service: ui
  
  build-cart:
    uses: ./.github/workflows/build-microservice.yml
    with:
      service: cart
```

### 5. GitOps Pull vs. Push Models

**Push Model** (What we implemented):
- CI pipeline **pushes** changes to cluster
- GitHub Actions has direct Kubernetes access
- Faster deployments (immediate)
- Security concern: Credentials in CI

**Pull Model** (ArgoCD approach):
- ArgoCD **pulls** changes from Git
- No cluster credentials in CI
- Slight delay (polling interval)
- More secure (cluster credentials stay in cluster)

**Hybrid Approach** (Our implementation):
```
GitHub Actions (Push) → Git Repository → ArgoCD (Pull) → Kubernetes Cluster
     [CI: Build]         [Single Source]      [CD: Deploy]
```

**Benefits**:
- CI has no cluster access (security)
- CD has no CI dependency (decoupling)
- Git is single source of truth (auditability)

## Trade-offs & Pitfalls

### Manual vs. CI/CD Automation Comparison

| Aspect | Manual Deployment | CI/CD with GitHub Actions |
|--------|-------------------|---------------------------|
| **Time per deployment** | 30-45 minutes | 2-5 minutes (automated) |
| **Human effort** | High (every step manual) | Low (only code changes) |
| **Error rate** | High (typos, missed steps) | Low (automated, tested) |
| **Auditability** | Poor (no automatic logs) | Excellent (Git history + workflow logs) |
| **Rollback** | Complex (manual revert) | Simple (git revert) |
| **Multi-service deployment** | Sequential (slow) | Parallel (fast) |
| **Consistency** | Varies by person | Identical every time |
| **Scaling** | Doesn't scale | Scales to 100+ services |
| **Onboarding new devs** | Requires training | Self-service (push code) |
| **Cost** | High (human time) | Low (compute + dev time) |

### Common Pitfalls

#### 1. Forgetting to Update IAM Permissions

**Symptom**:
```
Error: User is not authorized to perform: ecr:CreateRepository
```

**Cause**: IAM policy missing required permissions.

**Solution**: Use AI-assisted policy generation:
```bash
# Ask Amazon Q or similar AI
"What permissions should I give to my GitHub Actions user so that it can:
- Build and push images to ECR
- Use best security practices"

# Review and apply suggested policy
```

**Lesson**:
> *(That's why you should always read create, describe permissions. Whatever AI generates, read it.)*

#### 2. Not Validating AI-Generated Workflows

**Pitfall**: Blindly trusting AI to generate perfect workflows.

**Example Issue**: AI suggests `AWS_REGION: us-east-1` but your infrastructure is in `us-west-2`.

**Solution**: Always review and customize:
```yaml
# AI-generated (wrong):
env:
  AWS_REGION: us-east-1  # AI's default

# Corrected:
env:
  AWS_REGION: ${{ secrets.AWS_REGION }}  # Your actual region
```

**Human-in-the-Loop Principle**:
> *(AI is an assistant. You need a human in the loop. Human in the loop is very important.)*

#### 3. Using `:latest` Tag in Production

**Why It's Dangerous**:
- Not immutable (tag can point to different images over time)
- No traceability (can't determine which code version is deployed)
- Unpredictable rollouts (different nodes may pull different images)

**Example Failure Scenario**:
```yaml
# Bad practice:
image: retail-store-ui:latest

# What happens:
# 1. Deploy v1 with :latest tag
# 2. Deploy v2 with :latest tag (overwrites)
# 3. New pod starts on Node B, pulls v2
# 4. Old pod still running on Node A with v1
# 5. Users see inconsistent behavior (A/B testing nightmare)
```

**Correct Approach**:
```yaml
# Good practice:
image: retail-store-ui:abc123def  # Git SHA (immutable)
```

#### 4. Ignoring Build Failures

**Scenario**: One service fails to build, but workflow continues.

**Problem**: Partial deployment can break application.

**Solution**: Fail workflow on first error.

```yaml
jobs:
  deploy:
    strategy:
      fail-fast: true  # Stop all jobs on first failure
      matrix:
        service: [ui, cart, catalog, checkout, orders]
```

**Alternative**: Use dependencies.

```yaml
jobs:
  lint:
    runs-on: ubuntu-latest
    steps: [...]
  
  test:
    needs: lint  # Only runs if lint succeeds
    runs-on: ubuntu-latest
    steps: [...]
  
  deploy:
    needs: [lint, test]  # Only runs if both succeed
    runs-on: ubuntu-latest
    steps: [...]
```

#### 5. Not Handling Git Conflicts

**Scenario**: Multiple workflows try to push to Git simultaneously.

**Problem**: Merge conflicts, push failures.

**Solution**: Use git pull with rebase before push.

```yaml
- name: Commit and push with conflict handling
  run: |
    git config --global user.name "GitHub Actions Bot"
    git config --global user.email "actions@github.com"
    
    # Pull latest changes
    git pull --rebase origin gitops
    
    # Add changes
    git add helm-charts/retail-store/values.yaml
    
    # Commit
    git commit -m "ci: update ${{ matrix.service }} image to ${{ github.sha }}"
    
    # Push with retry logic
    for i in {1..3}; do
      if git push origin gitops; then
        break
      else
        echo "Push failed, attempt $i of 3"
        git pull --rebase origin gitops
        sleep 5
      fi
    done
```

#### 6. Exposing Secrets in Logs

**Dangerous Practice**:
```yaml
- name: Debug credentials (DON'T DO THIS!)
  run: |
    echo "AWS Key: ${{ secrets.AWS_ACCESS_KEY_ID }}"
```

**What Happens**: GitHub scrubs secrets in logs, but context can leak information.

**Best Practice**:
```yaml
- name: Debug (safe)
  run: |
    echo "AWS Region configured: ${{ secrets.AWS_REGION }}"
    echo "Account ID configured: ${AWS_ACCOUNT_ID:0:4}****"  # Partial mask
```

#### 7. Ignoring Workflow Minute Limits

**Free Tier Limits**:
- 2,000 minutes/month for private repositories
- Linux runners: 1x multiplier
- Windows runners: 2x multiplier
- macOS runners: 10x multiplier

**Cost Overrun Scenario**:
```
10 microservices × 5 deployments/day × 5 minutes/deployment × 30 days = 7,500 minutes
Cost: (7,500 - 2,000) × $0.008 = $44/month
```

**Optimization**:
- Use caching to reduce build time
- Self-host runners for large projects
- Optimize Dockerfiles (multi-stage builds)
- Only trigger on meaningful changes (path filters)

#### 8. Not Testing Workflows Before Merging

**Problem**: Broken workflow in production branch blocks all deployments.

**Solution**: Test workflows in feature branches.

```yaml
on:
  push:
    branches:
      - '**'  # Trigger on all branches
  pull_request:
    branches:
      - gitops  # Test on PRs to production branch
```

**Workflow Testing Strategy**:
1. Create feature branch: `git checkout -b feature/ci-improvements`
2. Modify workflow file
3. Push to GitHub: `git push origin feature/ci-improvements`
4. Workflow runs on feature branch (safe to fail)
5. Fix issues, push again
6. Once working, create PR to `gitops` branch
7. Merge PR to deploy to production

## Key Takeaways

### 1. GitOps is About Single Source of Truth

> *(GitOps says your Git is the single source of truth. Whatever is written in your Git code, that's what will go to your deployment.)*

**What This Means**:
- Every production change must originate from Git commit
- Manual `kubectl apply` is forbidden (causes drift)
- Production state = Git state (always verifiable)
- Rollback = `git revert` (simple and safe)

### 2. CI/CD is Not One Tool, It's a Pipeline

**Separation of Concerns**:
- **CI (GitHub Actions)**: Build, test, package
- **CD (ArgoCD)**: Deploy, verify, heal
- **Why Split**: Security, decoupling, specialized tools

**Key Insight**: You can swap out CI tool (Jenkins, GitLab CI) without touching CD, and vice versa.

### 3. Automation Frees You to Solve Real Problems

The instructor's philosophy:

> *(Friends, crazy times are happening. You need to be mindful not to get stuck in tutorial hell.)*

**What Automation Enables**:
- Deploy 10 times/day instead of struggling with manual process
- Focus on feature development, not deployment mechanics
- Experiment quickly (easy rollback reduces fear)
- Scale to 100+ microservices without increasing ops team

### 4. AI is a Productivity Multiplier, Not a Replacement

> *(AI is an assistant. Treat AI as an assistant. Sharpen your own knowledge.)*

**Use AI for**:
- Generating boilerplate (workflows, IAM policies)
- Explaining unfamiliar code
- Suggesting best practices
- Finding bugs

**Don't Use AI for**:
- Blindly applying suggestions without review
- Making architectural decisions
- Understanding business requirements
- Replacing your own learning

### 5. Security is Non-Negotiable

**Least Privilege Principle**:
- Create separate IAM users for CI/CD
- Grant only necessary permissions
- Rotate credentials regularly
- Monitor CloudTrail for suspicious activity

> *(Least privilege security principal. This can only push images. That's it.)*

### 6. Matrix Strategy Saves Time

**Without Matrix**:
```
Build ui      (2m 30s)
Build cart    (1m 45s)
Build catalog (2m 10s)
Build checkout(2m 00s)
Build orders  (1m 50s)
Total: 10m 15s
```

**With Matrix**:
```
All services build in parallel
Total: 2m 30s (longest service)
```

**Result**: 4x faster deployments.

### 7. Observability is Built-In

Every deployment generates:
- GitHub Actions workflow logs
- Git commit history (who, what, when, why)
- ArgoCD sync logs
- Kubernetes events
- Application logs

**Complete Audit Trail**: Can trace any production issue back to exact code change.

### 8. GitOps Enables True DevOps Culture

**Before GitOps**:
- Developers write code
- Ops team deploys
- Handoff friction
- Slow feedback loop

**After GitOps**:
- Developers write code AND trigger deployments
- Ops team maintains infrastructure and pipelines
- Self-service deployments
- Fast feedback (minutes, not hours)

### 9. Start Simple, Iterate

**Phase 1** (Manual): Understand the process
**Phase 2** (This Chapter): Automate the basics
**Phase 3** (Next Level): Add testing, security scanning, multi-environment, canary deployments

Don't try to build the perfect pipeline on day one.

### 10. Education is Your Superpower

The instructor's closing message:

> *(More than 60% of people watching my one-shot videos haven't even subscribed. When you like and share, it motivates me to do more.)*

**Lesson**: Learning DevOps is a community effort. Share knowledge, ask questions, help others. The ecosystem thrives on collaboration.

## Practice Exercises

### Exercise 1: Add Unit Testing Stage

**Objective**: Modify workflow to run tests before building images.

**Steps**:
1. Add test job before deploy job
2. Use matrix strategy to test all services in parallel
3. Only deploy if all tests pass
4. Report test results in GitHub Actions UI

**Hint**: Use `needs` keyword to create job dependencies.

### Exercise 2: Implement Blue-Green Deployments

**Objective**: Deploy to staging environment first, then promote to production.

**Steps**:
1. Create separate branches: `gitops-staging`, `gitops-production`
2. Modify workflow to deploy to staging on push to `gitops-staging`
3. Add manual approval step to promote to production
4. Update ArgoCD applications to watch different branches per environment

### Exercise 3: Add Slack Notifications

**Objective**: Send Slack message when deployment succeeds or fails.

**Steps**:
1. Create Slack webhook URL
2. Add `SLACK_WEBHOOK_URL` secret to GitHub
3. Add notification job to workflow
4. Include commit SHA, changed services, and deployment status

### Exercise 4: Implement Image Vulnerability Scanning

**Objective**: Scan Docker images for security vulnerabilities before pushing to ECR.

**Steps**:
1. Add Trivy scanner to workflow
2. Fail build if critical vulnerabilities found
3. Upload results to GitHub Security tab (SARIF format)
4. Set up notifications for new vulnerabilities

### Exercise 5: Optimize Build Times with Caching

**Objective**: Reduce Docker build times by 50% using layer caching.

**Steps**:
1. Enable Docker BuildKit
2. Use `docker/build-push-action@v5` with cache options
3. Configure cache storage (GitHub Actions cache or registry cache)
4. Measure build time before and after

### Exercise 6: Create Reusable Workflow

**Objective**: Extract common build logic into reusable workflow.

**Steps**:
1. Create `.github/workflows/build-service.yml` (reusable workflow)
2. Define inputs: service name, Dockerfile path, ECR repository
3. Call reusable workflow from main deploy workflow
4. Reduce code duplication by 80%

## Further Reading

### 1. GitHub Actions Documentation
- **Official Docs**: https://docs.github.com/en/actions
- **Workflow Syntax**: https://docs.github.com/en/actions/using-workflows/workflow-syntax-for-github-actions
- **Security Best Practices**: https://docs.github.com/en/actions/security-guides/security-hardening-for-github-actions

### 2. GitOps Principles
- **GitOps Manifesto**: https://opengitops.dev/
- **Weaveworks GitOps Guide**: https://www.weave.works/technologies/gitops/
- **CNCF GitOps Working Group**: https://github.com/cncf/tag-app-delivery/tree/main/gitops-wg

### 3. Docker Best Practices
- **Multi-Stage Builds**: https://docs.docker.com/build/building/multi-stage/
- **Image Optimization**: https://docs.docker.com/develop/dev-best-practices/
- **Dockerfile Best Practices**: https://docs.docker.com/develop/develop-images/dockerfile_best-practices/

### 4. AWS ECR Documentation
- **ECR User Guide**: https://docs.aws.amazon.com/ecr/
- **IAM Policies for ECR**: https://docs.aws.amazon.com/ecr/latest/userguide/security_iam_service-with-iam.html
- **ECR Image Scanning**: https://docs.aws.amazon.com/ecr/latest/userguide/image-scanning.html

### 5. Security and Compliance
- **OWASP Container Security**: https://cheatsheetseries.owasp.org/cheatsheets/Docker_Security_Cheat_Sheet.html
- **CIS Docker Benchmark**: https://www.cisecurity.org/benchmark/docker
- **Snyk Container Security**: https://snyk.io/learn/container-security/

### 6. CI/CD Patterns
- **Martin Fowler on CI**: https://martinfowler.com/articles/continuousIntegration.html
- **Continuous Delivery Book**: https://continuousdelivery.com/
- **The DevOps Handbook**: https://itrevolution.com/product/the-devops-handbook/

### 7. Instructor's Resources
- **Train with Shubham YouTube**: https://www.youtube.com/@TrainWithShubham
- **GitHub Repository**: https://github.com/LondheShubham153/retail-store-app (example project)
- **DevOps in One Shot Series**: Complete DevOps learning path
- **Community Discord**: Join for support and discussions

---

**Chapter Summary**: You've implemented a complete CI pipeline using GitHub Actions, automating the previously manual process of building, tagging, pushing Docker images, and updating Helm values. Combined with ArgoCD from Chapter 30, you now have a full GitOps workflow where code changes automatically flow to production—securely, reliably, and with complete auditability. The instructor's 2-hour, 22-minute unedited demonstration proves this isn't theory—it's production-ready infrastructure.

**Next Steps**: In the final chapter, we'll review best practices, discuss scaling strategies, explore monitoring and observability, and ensure your production deployment is truly production-ready.

> *(Complete GitOps Kubernetes to production in one shot.)*
