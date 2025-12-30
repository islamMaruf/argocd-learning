# Chapter 25: Complete CI/CD Automation and Monitoring

## Prerequisites
- Completed Chapter 24: ArgoCD Image Updater
- Understanding of CI/CD concepts
- Prometheus and Grafana basics (optional but helpful)
- Working ArgoCD installation with Image Updater configured
- Deployed applications running in Kubernetes

## Introduction

### Why This Topic Matters

You've now learned individual ArgoCD components:
- GitOps principles (Chapters 13-14)
- Application deployment (Chapters 15-18)
- Advanced features (Chapters 19-22)
- Notifications (Chapter 23)
- Image Updater (Chapter 24)

But the real magic happens when **all these pieces work together** to create a fully automated CI/CD pipeline. The instructor celebrates this automation:

> *Translation: "I only did a Docker push there. The system updated it. I didn't do anything—no CI/CD pipeline run, nothing. Automatically CD, continuous deployment. This is amazing."*

This chapter demonstrates the **complete end-to-end workflow** and adds monitoring with Prometheus and Grafana to visualize everything happening in real-time.

## Concept Overview

### The Complete Automation Flow

```
Developer commits code to GitHub
         ↓
CI builds Docker image (GitHub Actions/Jenkins)
         ↓
CI pushes image to registry (v1.0.3)
         ↓
Image Updater detects new version (every 2 min)
         ↓
Image Updater updates Git manifest (kustomization.yaml)
         ↓
Image Updater commits to Git repository
         ↓
ArgoCD detects Git change (via polling/webhook)
         ↓
ArgoCD syncs application automatically
         ↓
Kubernetes deploys new version
         ↓
Prometheus scrapes metrics
         ↓
Grafana displays dashboards
         ↓
Notifications sent (email/Slack)
```

**You touch code once. Everything else is automatic.**

### What Gets Automated

1. **Image Building** - CI builds new Docker images on every commit
2. **Image Versioning** - Semantic versions auto-incremented
3. **Manifest Updates** - Git files updated automatically
4. **Deployment** - Applications deployed without manual intervention
5. **Monitoring** - Metrics collected and visualized
6. **Alerting** - Teams notified of deployment status

### The Three Pillars of Modern DevOps

The instructor explains the comprehensive approach:
> *Translation: "I want to show you Prometheus Grafana integration as well—that notifications are being sent, images are being updated, Prometheus Grafana dashboards are being created."*

**Three Pillars**:
1. **Deployment Automation** (ArgoCD + Image Updater)
2. **Observability** (Prometheus + Grafana)
3. **Communication** (Notifications)

## Core Theory

### End-to-End Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Developer Workflow                    │
│                                                          │
│  Developer → Git Push → GitHub Actions/CI               │
└────────────────────┬────────────────────────────────────┘
                     │
                     ▼
         ┌───────────────────────┐
         │   Docker Registry     │
         │   (Docker Hub/ECR)    │
         │   v1.0.0 → v1.0.1    │
         └───────────┬───────────┘
                     │
                     ▼
         ┌───────────────────────────────────────┐
         │    ArgoCD Image Updater               │
         │    - Detects new version              │
         │    - Updates kustomization.yaml       │
         │    - Commits to Git                   │
         └───────────┬───────────────────────────┘
                     │
                     ▼
         ┌───────────────────────┐
         │   Git Repository      │
         │   (Manifests Updated) │
         └───────────┬───────────┘
                     │
                     ▼
         ┌───────────────────────────────────────┐
         │    ArgoCD Server                      │
         │    - Detects Git change               │
         │    - Syncs application                │
         └───────────┬───────────────────────────┘
                     │
                     ▼
         ┌───────────────────────────────────────┐
         │    Kubernetes Cluster                 │
         │    - Rolling update                   │
         │    - New pods deployed                │
         └───────────┬───────────────────────────┘
                     │
         ┌───────────┴──────────┬────────────────┐
         ▼                      ▼                 ▼
┌────────────────┐   ┌──────────────┐   ┌──────────────┐
│  Prometheus    │   │  Grafana     │   │ Notifications│
│  (Metrics)     │──▶│  (Dashboards)│   │ (Email/Slack)│
└────────────────┘   └──────────────┘   └──────────────┘
```

### Monitoring Integration

The instructor explains why monitoring is essential:
> *Translation: "Are the applications playing well? Are all applications good or not? What would I want? I'd want to have a Grafana dashboard for visualization, a Prometheus server that picks up all the metrics from ArgoCD"*

**Why Monitor ArgoCD?**
- Track deployment frequency
- Monitor sync status across applications
- Detect failed deployments immediately
- View resource usage trends
- Plan capacity and scaling

### Prometheus + Grafana Stack

**Prometheus**:
- Time-series metrics database
- Scrapes metrics from ArgoCD components
- Stores metric history
- Provides query language (PromQL)

**Grafana**:
- Visualization platform
- Creates dashboards from Prometheus data
- Real-time updates
- Alerting capabilities

**Components Monitored**:
1. `argocd-metrics` - Application controller metrics
2. `argocd-server-metrics` - API server metrics
3. `argocd-repo-server-metrics` - Repository server metrics
4. `argocd-notifications-controller-metrics` - Notification metrics

## Step-by-Step Walkthrough

### Scenario Setup
We'll complete the full automation loop:
1. Push new Docker image version
2. Watch Image Updater detect and update Git
3. Observe ArgoCD sync automatically
4. Monitor deployment in Grafana dashboards
5. Receive email notification

### Step 1: Verify Current State

Check your current application version:

```bash
# View application in ArgoCD UI
kubectl get application chai-app -n argocd -o yaml | grep image
```

You should see:
```yaml
image: trainwithshubham/chai-devops:v1.0.0
```

**Check Git repository**:
Navigate to your GitHub repository:
```
https://github.com/YourUsername/argocd-demos/blob/main/image-updater/kustomization.yaml
```

Current content:
```yaml
images:
  - name: chai-app
    newName: trainwithshubham/chai-devops
    newTag: v1.0.0
```

### Step 2: Push New Image Version

Simulate a developer creating a new version:

```bash
# Tag existing image with new version
docker tag trainwithshubham/chai-devops:v1.0.0 trainwithshubham/chai-devops:v1.0.1

# Push to Docker Hub
docker push trainwithshubham/chai-devops:v1.0.1
```

Output:
```
The push refers to repository [docker.io/trainwithshubham/chai-devops]
v1.0.1: digest: sha256:abc123... size: 1234
```

**What happens next?** Nothing manual. You wait.

### Step 3: Watch Image Updater Detect New Version

Monitor Image Updater logs in real-time:

```bash
kubectl logs -n argocd deployment/argocd-image-updater -f
```

**Initial logs** (checking every 2 minutes):
```
time="2025-10-07T15:00:00Z" level=info msg="Starting image update cycle"
time="2025-10-07T15:00:01Z" level=info msg="Considering 1 annotated applications for update"
time="2025-10-07T15:00:02Z" level=info msg="Processing application chai-app"
time="2025-10-07:15:00:03Z" level=info msg="1 images considered for app chai-app"
```

**Detection happens** (after image push):
```
time="2025-10-07T15:02:00Z" level=info msg="Checking image trainwithshubham/chai-devops"
time="2025-10-07T15:02:01Z" level=info msg="Found new version: v1.0.1 (current: v1.0.0)"
```

**Git update begins**:
```
time="2025-10-07T15:02:02Z" level=info msg="Setting new image to trainwithshubham/chai-devops:v1.0.1"
time="2025-10-07T15:02:03Z" level=info msg="Successfully updated image v1.0.0 to v1.0.1"
time="2025-10-07T15:02:04Z" level=info msg="Committing 1 parameter updates for application chai-app"
time="2025-10-07T15:02:05Z" level=info msg="Successfully committed the live application spec"
```

The instructor celebrates this automation:
> *Translation: "Successfully updated the live application. Wow. Meaning if I go here and check my chai-app, can you see—1 minute ago, automatic update of chai-app has happened."*

### Step 4: Verify Git Repository Updated

Check your GitHub repository:

```bash
# Navigate to GitHub repo
# https://github.com/YourUsername/argocd-demos/commits/main
```

**New commit appears**:
```
Author: argocd-image-updater
Date: 1 minute ago

build: automatic update of chai-app

updates image trainwithshubham/chai-devops tag 'v1.0.0' to 'v1.0.1'
```

**View changed file**:
```yaml
# kustomization.yaml
images:
  - name: chai-app
    newName: trainwithshubham/chai-devops
    newTag: v1.0.1  # ← Updated automatically!
```

**You didn't touch GitHub. Image Updater did it all.**

### Step 5: Watch ArgoCD Sync Automatically

ArgoCD detects the Git change and syncs:

```bash
# Watch application status
watch kubectl get application chai-app -n argocd
```

You'll see status change:
```
NAME       SYNC STATUS    HEALTH STATUS
chai-app   OutOfSync      Healthy        # Git changed, not synced yet
chai-app   Syncing        Progressing    # ArgoCD syncing
chai-app   Synced         Healthy        # Deployment complete!
```

**Check ArgoCD UI**:
- Application shows "Synced" status
- Last sync: "few seconds ago"
- Sync revision: New commit hash
- Health: Healthy

### Step 6: Verify Kubernetes Deployment

Check that pods are running new version:

```bash
# View pod details
kubectl describe pod -n default -l app=chai-app | grep Image:
```

Output:
```
Image: trainwithshubham/chai-devops:v1.0.1
```

**Rolling update happened automatically**:
```bash
# View replica set history
kubectl get replicasets -n default -l app=chai-app
```

Output:
```
NAME                  DESIRED   CURRENT   READY   AGE
chai-app-7d6b8c9f5d   2         2         2       2m   (v1.0.1 - new)
chai-app-5c7a9b8d4e   0         0         0       10m  (v1.0.0 - old)
```

### Step 7: Test Continuous Updates

Push another version to test the loop:

```bash
# Create v1.0.2
docker tag trainwithshubham/chai-devops:v1.0.1 trainwithshubham/chai-devops:v1.0.2
docker push trainwithshubham/chai-devops:v1.0.2

# Wait ~2 minutes
# Watch logs
kubectl logs -n argocd deployment/argocd-image-updater -f
```

**Within 2-3 minutes**:
1. Image Updater detects v1.0.2
2. Git updated automatically
3. ArgoCD syncs automatically
4. Pods restart with v1.0.2

The instructor emphasizes:
> *Translation: "Without doing anything. I didn't do anything—no CI/CD pipeline run, nothing. Automatically CD, continuous deployment brother."*

### Step 8: Install Prometheus and Grafana

Now add monitoring to visualize everything:

**Install kube-prometheus-stack** (includes both Prometheus and Grafana):

```bash
# Add Helm repository
helm repo add prometheus-community https://prometheus-community.github.io/helm-charts
helm repo update
```

Output:
```
"prometheus-community" has been added to your repositories
```

**Create monitoring namespace**:
```bash
kubectl create namespace monitoring
```

**Install the stack**:
```bash
helm install kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  -n monitoring
```

Output:
```
NAME: kube-prometheus-stack
NAMESPACE: monitoring
STATUS: deployed
...
Grafana admin credentials:
  Username: admin
  Password: prom-operator
```

**Wait for pods to be ready**:
```bash
kubectl get pods -n monitoring
```

Expected pods:
```
NAME                                                   READY   STATUS
kube-prometheus-stack-grafana-xxx                      1/1     Running
kube-prometheus-stack-prometheus-node-exporter-xxx     1/1     Running
kube-prometheus-stack-kube-state-metrics-xxx           1/1     Running
kube-prometheus-stack-operator-xxx                     1/1     Running
prometheus-kube-prometheus-stack-prometheus-0          2/2     Running
```

### Step 9: Configure ServiceMonitors for ArgoCD

Prometheus needs to know **which ArgoCD services to scrape metrics from**.

Create ServiceMonitor custom resources:

```bash
vim metrics.yaml
```

**metrics.yaml**:
```yaml
---
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: argocd-metrics
  namespace: argocd
spec:
  selector:
    matchLabels:
      app.kubernetes.io/name: argocd-metrics
  endpoints:
  - port: metrics
---
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: argocd-server-metrics
  namespace: argocd
spec:
  selector:
    matchLabels:
      app.kubernetes.io/name: argocd-server-metrics
  endpoints:
  - port: metrics
---
apiVersion: monitoring.coreos.com/v1
kind: ServiceMonitor
metadata:
  name: argocd-repo-server-metrics
  namespace: argocd
spec:
  selector:
    matchLabels:
      app.kubernetes.io/name: argocd-repo-server-metrics
  endpoints:
  - port: metrics
```

**Apply ServiceMonitors**:
```bash
kubectl apply -f metrics.yaml -n argocd
```

Output:
```
servicemonitor.monitoring.coreos.com/argocd-metrics created
servicemonitor.monitoring.coreos.com/argocd-server-metrics created
servicemonitor.monitoring.coreos.com/argocd-repo-server-metrics created
```

**What this does**:
- Tells Prometheus to scrape `argocd-metrics` service
- Tells Prometheus to scrape `argocd-server-metrics` service
- Tells Prometheus to scrape `argocd-repo-server-metrics` service

The instructor explains:
> *Translation: "You need to pick up three services. The first service will be ArgoCD metrics, then the second service will be ArgoCD server metrics, and the third service will be your ArgoCD repository server metrics."*

### Step 10: Access Grafana Dashboard

**Get Grafana service**:
```bash
kubectl get svc -n monitoring | grep grafana
```

Output:
```
kube-prometheus-stack-grafana   ClusterIP   10.96.45.123   <none>   80/TCP
```

**Port-forward Grafana**:
```bash
kubectl port-forward -n monitoring svc/kube-prometheus-stack-grafana 3000:80 --address=0.0.0.0 &
```

**Open Grafana**:
- URL: `http://YOUR_PUBLIC_IP:3000`
- Username: `admin`
- Password: `prom-operator`

**First login**:
1. You'll see Grafana home page
2. Click on "Dashboards" (left sidebar)
3. Browse available dashboards

### Step 11: Import ArgoCD Dashboard

Grafana needs a pre-built ArgoCD dashboard.

**Import official ArgoCD dashboard**:
1. Click **+ (Plus)** → **Import**
2. Enter dashboard ID: **14584** (ArgoCD official dashboard)
3. Click **Load**
4. Select Prometheus data source: `Prometheus`
5. Click **Import**

**Dashboard shows**:
- Total applications
- Sync status (Synced/OutOfSync)
- Health status (Healthy/Degraded/Progressing)
- Sync activity over time
- Repository server requests
- Controller statistics

### Step 12: View Real-Time Metrics

**Navigate through panels**:

1. **Application Status**:
   - Synced: 3 applications
   - OutOfSync: 0 applications
   - Healthy: 3 applications

2. **Sync Activity**:
   - Graph showing syncs over last hour
   - Spike when Image Updater triggered sync

3. **Resource Usage**:
   - CPU usage of ArgoCD components
   - Memory usage trends
   - Network I/O

4. **Repository Operations**:
   - Git fetch operations
   - Repository connection status
   - Manifest generation time

### Step 13: Test Complete Flow with Monitoring

Push a new version and watch everything in Grafana:

```bash
# Push v1.0.3
docker tag trainwithshubham/chai-devops:v1.0.2 trainwithshubham/chai-devops:v1.0.3
docker push trainwithshubham/chai-devops:v1.0.3

# Watch in multiple terminals:
# Terminal 1: Image Updater logs
kubectl logs -n argocd deployment/argocd-image-updater -f

# Terminal 2: Application status
watch kubectl get application chai-app -n argocd

# Terminal 3: Pod status
watch kubectl get pods -n default -l app=chai-app
```

**In Grafana dashboard**:
- Watch "Sync Activity" graph update
- See "Application Status" show "Syncing" briefly
- Observe metrics spike during deployment

**Complete visibility**:
1. Image push → Visible in Docker Hub
2. Image detection → Visible in Image Updater logs
3. Git update → Visible in GitHub commits
4. ArgoCD sync → Visible in ArgoCD UI and Grafana
5. Deployment → Visible in Kubernetes and Grafana
6. Email notification → Received in inbox

## Practical Examples

### Example 1: Multi-Environment Deployment Pipeline

Deploy to dev, staging, and prod with different automation levels:

**Dev environment** (full automation):
```yaml
metadata:
  annotations:
    argocd-image-updater.argoproj.io/image-list: myapp=registry/myapp
    argocd-image-updater.argoproj.io/myapp.update-strategy: latest
    argocd-image-updater.argoproj.io/write-back-method: git
spec:
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
```

**Staging environment** (semi-automated):
```yaml
metadata:
  annotations:
    argocd-image-updater.argoproj.io/image-list: myapp=registry/myapp
    argocd-image-updater.argoproj.io/myapp.allow-tags: regexp:^v\d+\.\d+\.\d+$
    argocd-image-updater.argoproj.io/write-back-method: git
spec:
  syncPolicy:
    automated:
      prune: true
      selfHeal: false  # Requires manual sync
```

**Production environment** (manual approval):
```yaml
# No Image Updater annotations
# Manual image updates via pull request
spec:
  syncPolicy: {}  # Fully manual sync
```

### Example 2: Alerting on Deployment Failures

Configure Grafana alerts for failed syncs:

**Create alert rule**:
1. Open ArgoCD dashboard in Grafana
2. Click on "Sync Status" panel
3. Click **Alert** tab → **Create Alert**
4. Condition: `When Synced < Total Applications`
5. Notification: Send to email/Slack

**Alert fires when**:
- Application fails to sync
- Health becomes Degraded
- Sync takes longer than 5 minutes

### Example 3: Custom Prometheus Queries

Query ArgoCD metrics directly:

**Total applications**:
```promql
count(argocd_app_info)
```

**Out-of-sync applications**:
```promql
count(argocd_app_info{sync_status!="Synced"})
```

**Sync activity (last hour)**:
```promql
increase(argocd_app_sync_total[1h])
```

**Failed syncs**:
```promql
argocd_app_sync_total{phase="Failed"}
```

### Example 4: Dashboard for Specific Team

Create filtered dashboard for a team's applications:

**Filter by project**:
```promql
argocd_app_info{project="team-backend"}
```

**Filter by namespace**:
```promql
argocd_app_info{dest_namespace="production"}
```

**Filter by label**:
```promql
argocd_app_info{app_label_team="platform"}
```

## Deep Dive

### Image Updater Timing

**Why 2-minute delay?**

Default check interval: **2 minutes**

```yaml
# ConfigMap: argocd-image-updater-config
data:
  interval: "2m"
```

**Trade-offs**:
- Faster interval (30s): More API calls, higher load
- Slower interval (10m): Less load, slower updates

**Recommendation**: Keep 2 minutes for development, increase to 5-10 minutes for production.

### ArgoCD Sync Strategies

**Auto-sync with prune + selfHeal** (used in our example):
```yaml
syncPolicy:
  automated:
    prune: true      # Delete removed resources
    selfHeal: true   # Revert manual changes
```

**When to use**:
- Development environments
- Non-critical applications
- Trusted automation pipelines

**When to avoid**:
- Production without approval process
- Applications with manual overrides
- Compliance-sensitive workloads

### Prometheus Scrape Configuration

ServiceMonitor creates Prometheus scrape configs:

**Generated config**:
```yaml
scrape_configs:
  - job_name: 'argocd-metrics'
    kubernetes_sd_configs:
      - role: endpoints
        namespaces:
          names: [argocd]
    relabel_configs:
      - source_labels: [__meta_kubernetes_service_label_app_kubernetes_io_name]
        regex: argocd-metrics
        action: keep
```

**What happens**:
1. Prometheus discovers ArgoCD services via Kubernetes API
2. Scrapes `/metrics` endpoint every 30 seconds
3. Stores time-series data
4. Makes data available for Grafana queries

### Grafana Data Source Configuration

Prometheus is configured as Grafana data source:

```yaml
apiVersion: 1
datasources:
  - name: Prometheus
    type: prometheus
    access: proxy
    url: http://kube-prometheus-stack-prometheus.monitoring:9090
    isDefault: true
```

**Query execution**:
1. User views dashboard
2. Grafana sends PromQL query to Prometheus
3. Prometheus evaluates query against stored metrics
4. Results rendered as graphs/tables

## Trade-offs & Pitfalls

### Common Pitfalls

#### Pitfall 1: Too Many Automated Updates

**Problem**: Every minor version auto-deploys to production.

**Impact**: Unstable production environment, frequent rollbacks.

**Solution**:
```yaml
# Only allow patch versions in production
argocd-image-updater.argoproj.io/myapp.allow-tags: regexp:^v1\.0\.\d+$
```

#### Pitfall 2: No Monitoring of Automation

**Problem**: Automation fails silently, no one notices.

**Impact**: Applications outdated, security vulnerabilities unpatched.

**Solution**:
- Set up Grafana alerts for stale applications
- Monitor Image Updater logs
- Weekly review of deployment activity

#### Pitfall 3: Prometheus Data Retention Too Short

**Problem**: Default retention is 15 days.

**Impact**: Can't analyze historical trends, troubleshoot old issues.

**Solution**:
```bash
# Increase retention to 30 days
helm upgrade kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  -n monitoring \
  --set prometheus.prometheusSpec.retention=30d
```

#### Pitfall 4: ServiceMonitor Not Discovered

**Problem**: Prometheus not scraping ArgoCD metrics.

**Debugging**:
```bash
# Check if ServiceMonitor exists
kubectl get servicemonitor -n argocd

# Check Prometheus targets
kubectl port-forward -n monitoring prometheus-kube-prometheus-stack-prometheus-0 9090:9090
# Open http://localhost:9090/targets
# Look for argocd-* targets
```

**Common cause**: Label mismatch between ServiceMonitor selector and Service labels.

#### Pitfall 5: Grafana Dashboard Shows No Data

**Problem**: Dashboard imported but all panels show "No data".

**Causes**:
1. Wrong Prometheus data source selected
2. ServiceMonitors not configured
3. ArgoCD metrics not enabled

**Solution**:
```bash
# Verify Prometheus has ArgoCD metrics
kubectl exec -n monitoring prometheus-kube-prometheus-stack-prometheus-0 -c prometheus -- \
  wget -O- http://localhost:9090/api/v1/label/__name__/values | grep argocd

# Should show:
# argocd_app_info
# argocd_app_sync_total
# argocd_app_reconcile_count
```

### Trade-offs

#### Pro: Zero-Touch Deployment
✅ Developers commit code, deployment happens automatically  
✅ Faster time to production  
✅ Consistent deployment process

#### Con: Less Control
❌ No manual review before production  
❌ Bad commits deploy automatically  
❌ Requires strong testing in CI

#### Pro: Complete Visibility
✅ Real-time dashboards showing all activity  
✅ Historical data for analysis  
✅ Easy troubleshooting

#### Con: Operational Overhead
❌ Prometheus and Grafana require resources  
❌ More components to maintain  
❌ Learning curve for PromQL

## Mental Models & Analogies

### Analogy 1: The Assembly Line

Think of the complete automation as an **automobile assembly line**:

- **Developer commits** = Raw materials arriving
- **CI builds image** = Parts manufactured
- **Image registry** = Parts warehouse
- **Image Updater** = Inventory system detecting new parts
- **Git update** = Blueprint updated with new part numbers
- **ArgoCD sync** = Assembly line building car from new blueprint
- **Kubernetes pods** = Finished automobiles
- **Prometheus** = Quality sensors throughout factory
- **Grafana** = Factory control room displays
- **Notifications** = Alert system for line workers

Just as a modern factory operates with minimal human intervention, your deployment pipeline runs automatically with full visibility.

### Analogy 2: The Restaurant Kitchen

- **Developer** = Chef creating new recipe
- **Docker image** = Prepared ingredients (mise en place)
- **Image Updater** = Kitchen manager updating menu board
- **Git repository** = Recipe book
- **ArgoCD** = Line cooks following recipe book
- **Kubernetes** = Serving station
- **Prometheus** = Kitchen thermometers and timers
- **Grafana** = Kitchen display system (KDS)
- **Notifications** = Order ready alerts

When chef updates recipe, kitchen manager updates menu, line cooks see changes, food is prepared and served automatically.

### Analogy 3: The Self-Driving Car

The instructor celebrates the automation:
> *Translation: "This is fun. This is fun, so friend, tell me once in the comments. Four hours have passed teaching."*

- **Traditional deployment** = Manual driving (you control everything)
- **ArgoCD** = Cruise control (maintains speed)
- **Image Updater** = Self-driving (navigates automatically)
- **Monitoring** = Dashboard and sensors
- **Notifications** = Warning alerts

You set the destination (desired state), the car drives itself (automation), sensors monitor everything (observability), and you're alerted if anything goes wrong (notifications).

## Troubleshooting Guide

### Issue 1: Git Not Updating Despite New Image

**Symptoms**:
- New image pushed to registry
- Image Updater logs show detection
- But Git repository not updated

**Diagnosis**:
```bash
kubectl logs -n argocd deployment/argocd-image-updater | grep -i error
```

Look for:
```
error="authentication failed"
error="permission denied"
```

**Solution**:
```bash
# Verify Git credentials secret exists
kubectl get secret argocd-image-updater-git-creds -n argocd

# Check secret has correct data
kubectl get secret argocd-image-updater-git-creds -n argocd -o yaml

# Recreate if needed
kubectl delete secret argocd-image-updater-git-creds -n argocd
kubectl create secret generic argocd-image-updater-git-creds \
  -n argocd \
  --from-literal=username=YourGitHubUsername \
  --from-literal=password=ghp_YourNewToken
```

### Issue 2: Prometheus Not Scraping ArgoCD Metrics

**Symptoms**:
- Grafana dashboard shows "No data"
- Prometheus targets page doesn't show ArgoCD

**Diagnosis**:
```bash
# Check ServiceMonitors exist
kubectl get servicemonitor -n argocd

# Port-forward to Prometheus
kubectl port-forward -n monitoring prometheus-kube-prometheus-stack-prometheus-0 9090:9090

# Open http://localhost:9090/targets
# Look for argocd targets (should be "UP")
```

**Solution**:
```bash
# Verify services have correct labels
kubectl get svc -n argocd argocd-metrics -o yaml | grep -A5 labels

# Should match ServiceMonitor selector
# If not, edit ServiceMonitor to match actual labels

kubectl edit servicemonitor argocd-metrics -n argocd
# Update matchLabels to match service labels
```

### Issue 3: Grafana Dashboard Not Loading

**Symptoms**:
- Grafana accessible
- Dashboard imported but shows errors

**Diagnosis**:
Check browser console for errors.

**Common causes**:
1. Wrong Prometheus data source
2. Dashboard uses incompatible Grafana version

**Solution**:
```bash
# Verify Prometheus data source configured
kubectl exec -n monitoring deployment/kube-prometheus-stack-grafana -- \
  grafana-cli admin data-sources list

# Should show Prometheus

# If missing, configure data source
# Grafana UI → Configuration → Data Sources → Add data source
# Select Prometheus
# URL: http://kube-prometheus-stack-prometheus.monitoring:9090
```

### Issue 4: Sync Takes Too Long

**Symptoms**:
- Image updated in Git
- ArgoCD takes 5+ minutes to sync

**Causes**:
- ArgoCD polling interval (default 3 minutes)
- Large manifest repository
- Network latency

**Solution**:
```bash
# Reduce polling interval
kubectl edit configmap argocd-cm -n argocd

# Add/modify:
data:
  timeout.reconciliation: 60s  # Default is 180s

# Or use webhooks for instant sync
# GitHub → Repository Settings → Webhooks
# Payload URL: http://your-argocd-server/api/webhook
# Content type: application/json
# Events: Just the push event
```

### Issue 5: High Resource Usage from Monitoring

**Symptoms**:
- Prometheus pod using high CPU/memory
- Cluster performance degraded

**Diagnosis**:
```bash
kubectl top pods -n monitoring
```

**Solution**:
```bash
# Reduce metrics retention
helm upgrade kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  -n monitoring \
  --set prometheus.prometheusSpec.retention=7d \
  --set prometheus.prometheusSpec.retentionSize=5GB

# Reduce scrape interval
helm upgrade kube-prometheus-stack prometheus-community/kube-prometheus-stack \
  -n monitoring \
  --set prometheus.prometheusSpec.scrapeInterval=60s  # Default 30s
```

## Key Takeaways

1. **Complete automation is achievable** - From code commit to production deployment without manual intervention.

2. **Three integration points**: CI builds images → Image Updater updates Git → ArgoCD deploys → Kubernetes runs.

3. **Observability is critical** - Prometheus + Grafana provide real-time visibility into the entire pipeline.

4. **ServiceMonitors connect ArgoCD to Prometheus** - Three ServiceMonitors scrape metrics from ArgoCD components.

5. **Time-based automation has latency** - Image Updater checks every 2 minutes, ArgoCD polls Git every 3 minutes (use webhooks for faster sync).

6. **Monitoring adds operational overhead** - Prometheus and Grafana consume cluster resources, need proper sizing.

7. **Full automation requires strong CI** - Since deployments are automatic, testing in CI must be comprehensive.

8. **Dashboards provide team visibility** - Non-DevOps team members can see deployment status without accessing ArgoCD UI.

The instructor summarizes the achievement:
> *Translation: "I only did a Docker push there. The system updated it. Without doing anything. Automatically CD, continuous deployment brother. This is amazing."*

You've built a **production-grade, fully automated, observable GitOps pipeline**.

## Practice Exercises

### Exercise 1: Complete Automation Flow
**Objective**: Execute the full automation pipeline end-to-end.

**Tasks**:
1. Start with application running v1.0.0
2. Build and push v1.0.1 to Docker Hub
3. Watch Image Updater detect and update Git
4. Observe ArgoCD sync automatically
5. Verify pods running new version
6. Document time taken for each step

**Success Criteria**:
- Total time from push to deployment < 5 minutes
- No manual intervention required
- Git shows automated commit
- Application healthy after deployment

### Exercise 2: Set Up Monitoring Stack
**Objective**: Install and configure Prometheus + Grafana.

**Tasks**:
1. Install kube-prometheus-stack via Helm
2. Create ServiceMonitors for ArgoCD
3. Access Grafana dashboard
4. Import ArgoCD dashboard (ID 14584)
5. Verify all panels show data

**Success Criteria**:
- Grafana accessible via port-forward
- ArgoCD dashboard displays metrics
- All three ServiceMonitors active
- Prometheus targets show "UP" status

### Exercise 3: Create Custom Dashboard
**Objective**: Build custom Grafana dashboard for your team.

**Tasks**:
1. Create new dashboard in Grafana
2. Add panel showing application count
3. Add panel showing sync activity
4. Add panel showing failed syncs
5. Filter by specific project or namespace
6. Export dashboard as JSON

**Success Criteria**:
- Dashboard shows relevant metrics
- Filters work correctly
- Dashboard refreshes automatically
- JSON export successful

### Exercise 4: Configure Alerting
**Objective**: Set up alerts for deployment failures.

**Tasks**:
1. Create alert rule for OutOfSync applications
2. Configure email notification channel
3. Test alert by breaking application
4. Verify alert received
5. Fix application and verify alert clears

**Success Criteria**:
- Alert fires when application OutOfSync
- Email notification received within 5 minutes
- Alert clears when application fixed
- Alert includes application details

### Exercise 5: Multi-Version Pipeline
**Objective**: Deploy multiple versions rapidly to test automation.

**Tasks**:
1. Push v1.0.1, v1.0.2, v1.0.3 in quick succession
2. Monitor Image Updater handling multiple versions
3. Verify Git shows all commits
4. Check ArgoCD deploys latest version
5. Document any issues with rapid updates

**Success Criteria**:
- All versions detected by Image Updater
- Git shows three automated commits
- Final deployment uses v1.0.3
- No conflicts or errors

## Further Reading

### Official Documentation
- [ArgoCD Best Practices](https://argo-cd.readthedocs.io/en/stable/user-guide/best_practices/)
- [Image Updater Documentation](https://argocd-image-updater.readthedocs.io/)
- [Prometheus Operator](https://prometheus-operator.dev/)
- [Grafana Provisioning](https://grafana.com/docs/grafana/latest/administration/provisioning/)

### Monitoring and Observability
- [Prometheus Best Practices](https://prometheus.io/docs/practices/)
- [PromQL Basics](https://prometheus.io/docs/prometheus/latest/querying/basics/)
- [Grafana Dashboards](https://grafana.com/grafana/dashboards/)
- [ArgoCD Dashboard 14584](https://grafana.com/grafana/dashboards/14584)

### Advanced Topics
- [ArgoCD Webhooks](https://argo-cd.readthedocs.io/en/stable/operator-manual/webhook/)
- [Notifications Catalog](https://argo-cd.readthedocs.io/en/stable/operator-manual/notifications/catalog/)
- [Prometheus Federation](https://prometheus.io/docs/prometheus/latest/federation/)
- [Grafana Alerting](https://grafana.com/docs/grafana/latest/alerting/)

### CI/CD Integration
- [GitHub Actions with ArgoCD](https://docs.github.com/en/actions)
- [Jenkins Pipeline Examples](https://www.jenkins.io/doc/book/pipeline/)
- [GitLab CI/CD Integration](https://docs.gitlab.com/ee/ci/)

### Video References
This chapter is based on the ArgoCD tutorial at timestamp **3:27:00 - 3:50:00** covering complete automation flow, Image Updater in action, and Prometheus/Grafana integration.

---

**Next Chapter Preview**: Chapter 26 will explore production deployment patterns—deploying ArgoCD and applications to AWS EKS, implementing high availability, disaster recovery, and production hardening strategies.
