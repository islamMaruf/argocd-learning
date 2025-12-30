# Chapter 23: Notifications and Integrations

## Prerequisites
- Completed Chapter 22: ApplicationSets
- Understanding of Kubernetes Secrets and ConfigMaps
- Gmail account (or other SMTP email service)
- Working ArgoCD installation
- Basic understanding of SMTP protocol

## Introduction

### Why This Topic Matters
In production environments, you can't constantly watch the ArgoCD UI to check deployment status. As a DevOps engineer, you need to be immediately notified when:
- A deployment fails
- An application's health degrades
- A deployment succeeds
- An application is deleted or updated

As the instructor explains:
> *Translation: "Sending notifications is very important for a DevOps engineer. When did your deployment fail? If it succeeded, when did its status change? If anything went wrong, you should receive an email notification or Slack notification."*

This chapter teaches you how to configure ArgoCD's notification system to receive real-time alerts via email (and other channels) whenever your applications change state.

## Concept Overview

### What are ArgoCD Notifications?

ArgoCD Notifications is a built-in notification engine that:
1. **Monitors application events** (deployment, sync, health changes)
2. **Evaluates triggers** (when should notifications fire)
3. **Renders templates** (what message to send)
4. **Delivers notifications** to configured services (email, Slack, Teams, etc.)

### The Notification Flow

```
Application State Change
         ↓
    Trigger Evaluation
    (Should we notify?)
         ↓
   Template Rendering
   (What message?)
         ↓
   Service Delivery
   (Email, Slack, etc.)
         ↓
    User Receives Alert
```

### Three Key Components

The instructor identifies the core concepts:
> *Translation: "In notifications, the important things you need to keep in mind are notification controller, triggers, and templates. These are just three things."*

1. **Notification Controller** - Built-in ArgoCD component (v1.7+)
2. **Triggers** - Conditions that fire notifications
3. **Templates** - Message format and content

### Supported Services

ArgoCD can send notifications to:
- **Email** (SMTP)
- **Slack**
- **Microsoft Teams**
- **Telegram**
- **Webhooks**
- **Grafana**
- **PagerDuty**
- **Opsgenie**

This chapter focuses on **email notifications** using Gmail's SMTP server.

## Core Theory

### Notification Architecture

```
┌─────────────────────────────────────────┐
│        ArgoCD Namespace                 │
│                                         │
│  ┌──────────────────────────────────┐  │
│  │  Notification Controller         │  │
│  │  (Built-in since v1.7)           │  │
│  └──────────┬───────────────────────┘  │
│             │                           │
│  ┌──────────▼───────────────────────┐  │
│  │  ConfigMap: Templates & Triggers │  │
│  │  - Email templates               │  │
│  │  - Slack templates               │  │
│  │  - Trigger conditions            │  │
│  └──────────────────────────────────┘  │
│                                         │
│  ┌──────────────────────────────────┐  │
│  │  Secret: Service Credentials     │  │
│  │  - SMTP password                 │  │
│  │  - Email username                │  │
│  └──────────────────────────────────┘  │
│                                         │
│  ┌──────────────────────────────────┐  │
│  │  Application (with annotations)  │  │
│  │  notifications.argoproj.io/...   │  │
│  └──────────────────────────────────┘  │
└─────────────────────────────────────────┘
```

### Configuration Storage

**Secrets vs ConfigMaps**:

The instructor explains the distinction:
> *Translation: "Whenever you need to store passwords, passwords will be stored in Secrets. Whenever you have templates or data that you want to reuse and even if it's visible to the public it's okay, you should store that in ConfigMaps"*

- **Secrets**: SMTP credentials (email username/password)
- **ConfigMaps**: Templates, triggers, service configurations

### Trigger Types

Common triggers available:

1. **on-deployed** - Application successfully deployed
2. **on-health-degraded** - Application health becomes degraded
3. **on-sync-failed** - Sync operation failed
4. **on-sync-succeeded** - Sync operation succeeded
5. **on-sync-running** - Sync operation in progress
6. **on-sync-status-unknown** - Sync status unknown
7. **on-deleted** - Application deleted

### Template Variables

Templates use Go template syntax with metadata:

```go
{{.app.metadata.name}}          // Application name
{{.app.metadata.namespace}}     // Namespace
{{.app.status.sync.status}}     // Sync status
{{.app.status.health.status}}   // Health status
{{.app.status.operationState.finishedAt}}  // Completion time
```

## Step-by-Step Walkthrough

### Scenario Setup
We'll configure email notifications for a sample application called "chai-app". You'll receive email alerts when:
1. Application is successfully deployed
2. Application health degrades

### Step 1: Set Up Gmail App Password

First, generate an app-specific password for Gmail:

1. **Go to Google Account Settings**:
   - Navigate to https://myaccount.google.com
   - Click on **Security** in the left sidebar

2. **Enable 2-Factor Authentication** (if not already enabled):
   - Find "2-Step Verification"
   - Follow prompts to enable it

3. **Generate App Password**:
   - Scroll to "App passwords"
   - Click on "App passwords"
   - You may need to verify your identity

4. **Create Password for ArgoCD**:
   - App name: `argocd-in-one-shot`
   - Click **Create**
   - Copy the 16-character password (format: `xxxx xxxx xxxx xxxx`)
   - **Save this immediately** - you won't see it again!

Example app password: `abcd efgh ijkl mnop` (remove spaces for use)

### Step 2: Create Notification Directory

```bash
mkdir notifications
cd notifications
```

### Step 3: Install Notification Templates

ArgoCD provides built-in notification templates. Install them:

```bash
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/notifications_catalog/install.yaml
```

Expected output:
```
configmap/argocd-notifications-cm configured
```

This installs:
- Default email templates
- Default Slack templates  
- Common triggers

### Step 4: Create Secret for SMTP Credentials

Create a Kubernetes Secret to store your Gmail credentials:

```bash
vim secret.yaml
```

**secret.yaml**:
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: argocd-notifications-secret
  namespace: argocd
type: Opaque
stringData:
  email-username: mentor@trainwithshubham.com  # Your Gmail address
  email-password: abcdefghijklmnop              # App password (no spaces!)
```

**Important**: 
- Replace `email-username` with your Gmail address
- Replace `email-password` with your app password (remove spaces)
- Keep variable names (`email-username`, `email-password`) as-is - they're referenced later

Apply the secret:
```bash
kubectl apply -f secret.yaml -n argocd
```

Output:
```
secret/argocd-notifications-secret created
```

### Step 5: Configure SMTP Service

Create a ConfigMap for email service configuration:

```bash
vim config-map-email.yaml
```

**config-map-email.yaml**:
```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-notifications-cm
  namespace: argocd
data:
  # ArgoCD URL (use your public IP or domain)
  context: |
    argocdUrl: http://52.23.45.67:30080

  # Email service configuration
  service.email.gmail: |
    username: $email-username
    password: $email-password
    host: smtp.gmail.com
    port: 465
    from: $email-username

  # Template for successful deployment
  template.app-deployed: |
    email:
      subject: ArgoCD - ✅ Application {{.app.metadata.name}} Deployed Successfully
    message: |
      Application: {{.app.metadata.name}}
      Namespace: {{.app.metadata.namespace}}
      Status: {{.app.status.sync.status}}
      Health: {{.app.status.health.status}}
      Revision: {{.app.status.sync.revision}}
      
      View in ArgoCD: {{.context.argocdUrl}}/applications/{{.app.metadata.name}}

  # Template for degraded health
  template.app-health-degraded: |
    email:
      subject: ArgoCD - ⚠️ Application {{.app.metadata.name}} Health Degraded
    message: |
      Application: {{.app.metadata.name}}
      Namespace: {{.app.metadata.namespace}}
      Health Status: {{.app.status.health.status}}
      Sync Status: {{.app.status.sync.status}}
      
      IMMEDIATE ACTION REQUIRED!
      
      View Details: {{.context.argocdUrl}}/applications/{{.app.metadata.name}}

  # Trigger definitions
  trigger.on-deployed: |
    - description: Application is deployed
      send:
      - app-deployed
      when: app.status.operationState.phase in ['Succeeded'] and app.status.health.status == 'Healthy'

  trigger.on-health-degraded: |
    - description: Application health is degraded
      send:
      - app-health-degraded
      when: app.status.health.status == 'Degraded'
```

**Key Configuration Points**:

1. **Context**: Your ArgoCD public URL
   ```yaml
   context: |
     argocdUrl: http://YOUR_PUBLIC_IP:30080
   ```

2. **Service Configuration**: Gmail SMTP settings
   ```yaml
   service.email.gmail: |
     username: $email-username    # References secret
     password: $email-password    # References secret
     host: smtp.gmail.com
     port: 465
     from: $email-username
   ```

3. **Template Variables**: The `$email-username` and `$email-password` reference the Secret keys created in Step 4.

Apply the ConfigMap:
```bash
kubectl apply -f config-map-email.yaml -n argocd
```

Output:
```
configmap/argocd-notifications-cm configured
```

### Step 6: Create Application with Notification Annotations

Create an Application that subscribes to notifications:

```bash
vim chai-app.yaml
```

**chai-app.yaml**:
```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: chai-app
  namespace: argocd
  annotations:
    # Subscribe to health degraded notifications
    notifications.argoproj.io/subscribe.on-health-degraded.gmail: recipient@example.com
    # Subscribe to deployed notifications
    notifications.argoproj.io/subscribe.on-deployed.gmail: recipient@example.com
spec:
  project: default
  
  source:
    repoURL: https://github.com/LondheShubham153/argocd-demos
    targetRevision: HEAD
    path: application-sets/chai-app
  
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

**Annotation Format**:
```
notifications.argoproj.io/subscribe.<trigger-name>.<service-name>: <recipient>
```

Examples:
- `notifications.argoproj.io/subscribe.on-deployed.gmail: user@example.com`
- `notifications.argoproj.io/subscribe.on-health-degraded.slack: dev-team`

Replace `recipient@example.com` with your actual email address.

Apply the application:
```bash
kubectl apply -f chai-app.yaml -n argocd
```

Output:
```
application.argoproj.io/chai-app created
```

### Step 7: Verify Notification Controller

Check that the notification controller is running:

```bash
kubectl get pods -n argocd | grep notification
```

Expected output:
```
argocd-notifications-controller-xxx   1/1   Running
```

Check controller logs:
```bash
kubectl logs -n argocd deployment/argocd-notifications-controller -f
```

You should see logs indicating it's watching applications and processing triggers.

### Step 8: Test Notifications

**Method 1: Deploy the Application**

If the application deploys successfully, you'll receive an email with:
- Subject: `ArgoCD - ✅ Application chai-app Deployed Successfully`
- Details about the application, sync status, and health

**Method 2: Simulate Health Degradation**

Delete a pod to trigger degraded health:
```bash
# Find pods in the application
kubectl get pods -n default | grep chai

# Delete a pod to cause temporary degradation
kubectl delete pod chai-app-xxx -n default
```

You should receive an email with:
- Subject: `ArgoCD - ⚠️ Application chai-app Health Degraded`
- Alert indicating immediate action required

### Step 9: Check Email Delivery

1. **Check your email inbox** (including spam folder)
2. **Expected email format**:

```
From: mentor@trainwithshubham.com
To: recipient@example.com
Subject: ArgoCD - ✅ Application chai-app Deployed Successfully

Application: chai-app
Namespace: default
Status: Synced
Health: Healthy
Revision: abc123def456

View in ArgoCD: http://52.23.45.67:30080/applications/chai-app
```

### Step 10: Monitor Notification Delivery

Check notification controller logs for delivery status:

```bash
kubectl logs -n argocd deployment/argocd-notifications-controller --tail=50
```

Successful delivery logs:
```
time="2025-01-01T10:30:00Z" level=info msg="Notification sent" app=chai-app trigger=on-deployed dest=recipient@example.com
```

Error logs (if any):
```
time="2025-01-01T10:30:00Z" level=error msg="Failed to send notification" error="SMTP auth failed"
```

## Practical Examples

### Example 1: Multiple Recipients for Critical Alerts

Send degraded health alerts to multiple team members:

```yaml
metadata:
  annotations:
    notifications.argoproj.io/subscribe.on-health-degraded.gmail: |
      - devops-team@company.com
      - oncall-engineer@company.com
      - manager@company.com
```

### Example 2: Slack Integration

Configure Slack notifications alongside email:

**Add to config-map**:
```yaml
data:
  service.slack: |
    token: $slack-token
  
  template.app-deployed-slack: |
    slack:
      attachments: |
        [{
          "title": "{{.app.metadata.name}} Deployed",
          "color": "good",
          "fields": [
            {"title": "Status", "value": "{{.app.status.sync.status}}", "short": true},
            {"title": "Health", "value": "{{.app.status.health.status}}", "short": true}
          ]
        }]
```

**Add secret for Slack token**:
```yaml
stringData:
  slack-token: xoxb-your-slack-bot-token
```

**Subscribe in Application**:
```yaml
annotations:
  notifications.argoproj.io/subscribe.on-deployed.slack: dev-channel
```

### Example 3: Custom Trigger for Sync Failures

Create a trigger that fires only on sync failures:

```yaml
data:
  trigger.on-sync-failed: |
    - description: Sync operation failed
      send:
      - app-sync-failed
      when: app.status.operationState.phase in ['Error', 'Failed']
  
  template.app-sync-failed: |
    email:
      subject: ArgoCD - ❌ Sync Failed for {{.app.metadata.name}}
    message: |
      SYNC OPERATION FAILED!
      
      Application: {{.app.metadata.name}}
      Error: {{.app.status.operationState.message}}
      
      Check logs immediately: {{.context.argocdUrl}}/applications/{{.app.metadata.name}}
```

### Example 4: Different Notifications for Different Projects

Production apps get email; dev apps get Slack only:

**Production application**:
```yaml
metadata:
  annotations:
    notifications.argoproj.io/subscribe.on-deployed.gmail: prod-team@company.com
    notifications.argoproj.io/subscribe.on-health-degraded.gmail: oncall@company.com
spec:
  project: production
```

**Dev application**:
```yaml
metadata:
  annotations:
    notifications.argoproj.io/subscribe.on-deployed.slack: dev-channel
spec:
  project: default
```

### Example 5: Webhook Integration for Custom Monitoring

Send notifications to external monitoring systems:

```yaml
data:
  service.webhook.monitoring: |
    url: https://monitoring.company.com/webhook
    headers:
    - name: Authorization
      value: Bearer $webhook-token
  
  template.app-monitoring: |
    webhook:
      monitoring:
        method: POST
        body: |
          {
            "app": "{{.app.metadata.name}}",
            "status": "{{.app.status.sync.status}}",
            "health": "{{.app.status.health.status}}",
            "timestamp": "{{.app.status.operationState.finishedAt}}"
          }
```

## Deep Dive

### Template Customization

Templates support full Go template syntax:

**Conditional content**:
```yaml
template.custom-alert: |
  email:
    subject: ArgoCD - {{.app.metadata.name}}
  message: |
    {{if eq .app.status.health.status "Degraded"}}
    🚨 CRITICAL ALERT - Application degraded!
    {{else if eq .app.status.health.status "Healthy"}}
    ✅ Application is healthy
    {{else}}
    ⚠️ Unknown application state
    {{end}}
    
    Details:
    - App: {{.app.metadata.name}}
    - Status: {{.app.status.health.status}}
```

**Looping through resources**:
```yaml
message: |
  Resources:
  {{range .app.status.resources}}
  - {{.kind}}/{{.name}}: {{.status}}
  {{end}}
```

### Advanced Trigger Conditions

Triggers use CEL (Common Expression Language):

**Multiple conditions (AND)**:
```yaml
trigger.on-prod-deployment: |
  when: >
    app.status.operationState.phase in ['Succeeded'] 
    and app.status.health.status == 'Healthy'
    and app.spec.project == 'production'
```

**Multiple conditions (OR)**:
```yaml
trigger.on-any-issue: |
  when: >
    app.status.sync.status == 'OutOfSync'
    or app.status.health.status == 'Degraded'
    or app.status.operationState.phase == 'Failed'
```

**Time-based conditions**:
```yaml
trigger.on-long-sync: |
  when: >
    app.status.operationState.phase == 'Running'
    and time.Now().Sub(time.Parse(app.status.operationState.startedAt)) > duration('10m')
```

### Notification Throttling

Prevent notification spam with throttling:

```yaml
data:
  defaultTriggers: |
    - on-health-degraded
  
  # Global rate limiting
  subscriptions: |
    global:
      triggers:
      - on-health-degraded
      throttle:
        time: 5m  # Max one notification per 5 minutes
```

### Service Configuration Options

**Gmail with custom port**:
```yaml
service.email.gmail: |
  username: $email-username
  password: $email-password
  host: smtp.gmail.com
  port: 587      # TLS port instead of SSL
  insecure_skip_verify: false
```

**Microsoft Office 365**:
```yaml
service.email.office365: |
  username: $email-username
  password: $email-password
  host: smtp.office365.com
  port: 587
```

**Custom SMTP server**:
```yaml
service.email.custom: |
  username: $smtp-username
  password: $smtp-password
  host: smtp.yourcompany.com
  port: 25
  from: argocd@yourcompany.com
```

### Debugging Notifications

**Check if annotations are correct**:
```bash
kubectl get application chai-app -n argocd -o yaml | grep -A 5 annotations
```

**Verify ConfigMap has templates**:
```bash
kubectl get configmap argocd-notifications-cm -n argocd -o yaml | grep -A 10 "template.app"
```

**Check Secret has credentials**:
```bash
kubectl get secret argocd-notifications-secret -n argocd -o yaml
```

**Force trigger evaluation**:
```bash
# Add annotation to force immediate notification
kubectl annotate application chai-app -n argocd \
  notifications.argoproj.io/force=true --overwrite
```

**Test notification manually**:
```bash
# Create a test notification job
kubectl run argocd-notify-test -n argocd --rm -it --restart=Never \
  --image=argoproj/argocd:latest -- \
  argocd-notifications trigger get on-deployed
```

## Trade-offs & Pitfalls

### Common Pitfalls

#### Pitfall 1: Forgetting to Remove Spaces from App Password

**Problem**:
```yaml
stringData:
  email-password: abcd efgh ijkl mnop  # Has spaces!
```

**Result**: SMTP authentication fails.

**Solution**: Remove all spaces:
```yaml
stringData:
  email-password: abcdefghijklmnop
```

#### Pitfall 2: Using Private IP in Context URL

**Problem**:
```yaml
context: |
  argocdUrl: http://172.18.0.2:6443  # Private IP
```

**Result**: Email links don't work from outside the cluster.

**Solution**: Use public IP or domain:
```yaml
context: |
  argocdUrl: http://52.23.45.67:30080
```

#### Pitfall 3: Wrong Annotation Format

**Problem**:
```yaml
annotations:
  # Wrong format
  notifications.argoproj.io/subscribe: on-deployed.gmail:user@example.com
```

**Result**: Notifications never sent.

**Solution**: Use correct format:
```yaml
annotations:
  notifications.argoproj.io/subscribe.on-deployed.gmail: user@example.com
```

#### Pitfall 4: Missing Service Name in Template

**Problem**:
```yaml
template.app-deployed: |
  # Missing email: key
  subject: Deployed
  message: App deployed
```

**Result**: Template not matched to service.

**Solution**: Include service type:
```yaml
template.app-deployed: |
  email:
    subject: Deployed
  message: App deployed
```

#### Pitfall 5: Emails Going to Spam

**Problem**: Notifications sent but landing in spam folder.

**Causes**:
- No SPF/DKIM configured for sending domain
- Gmail marks automated emails as spam
- High volume of emails

**Solutions**:
- Check spam folder regularly
- Whitelist sender email
- Use business Gmail (Google Workspace) with proper DNS records
- Add descriptive subjects that don't look like spam

### Trade-offs

#### Pro: Real-Time Awareness
✅ Immediate notification of issues  
✅ Don't need to watch ArgoCD UI constantly  
✅ Can respond to incidents faster

#### Con: Notification Fatigue
❌ Too many notifications become noise  
❌ Critical alerts may be missed in flood of emails  
❌ Need careful trigger configuration

#### Pro: Multi-Channel Support
✅ Email, Slack, Teams, PagerDuty, etc.  
✅ Route different severity to different channels  
✅ Integrate with existing monitoring systems

#### Con: Configuration Complexity
❌ Templates and triggers can be hard to debug  
❌ Go template syntax has learning curve  
❌ Each service requires different configuration

#### Pro: Flexible and Customizable
✅ Full control over message content  
✅ Conditional logic in templates  
✅ Custom triggers for specific scenarios

#### Con: Maintenance Overhead
❌ Templates need updates as requirements change  
❌ Service credentials must be rotated  
❌ Different teams may want different notifications

### When to Use vs. Avoid

**Use notifications when:**
- Managing production applications
- Multiple team members need awareness
- Applications are mission-critical
- You have on-call rotation

**Avoid over-notifying when:**
- Dev/test environments (too noisy)
- Frequent syncs expected
- Team already monitoring ArgoCD UI actively
- Would cause alert fatigue

## Mental Models & Analogies

### Analogy 1: The Security Alarm System

Think of ArgoCD notifications like a **home security system**:

- **Application** = Your house
- **Triggers** = Motion sensors, glass break detectors
- **Templates** = Pre-recorded messages ("Intruder detected in living room")
- **Services** = Notification methods (SMS, phone call, app notification)
- **Controller** = Central alarm panel

When a sensor (trigger) detects something (app state change), the panel (controller) sends a pre-recorded message (template) through your chosen method (service).

### Analogy 2: The News Alert System

As the instructor describes notifications:

> *"When did your deployment fail? If it succeeded, when did its status change?"*

- **ArgoCD** = News organization
- **Applications** = Stories being covered
- **Triggers** = Breaking news criteria
- **Templates** = News bulletin format
- **Your inbox** = News subscriber

You subscribe to stories (applications) you care about and receive formatted bulletins (templates) when breaking news happens (triggers fire).

### Analogy 3: The Restaurant Notification System

- **Application** = Customer order
- **Trigger on-deployed** = "Order ready for pickup"
- **Trigger on-health-degraded** = "Order delayed"
- **Template** = SMS message format
- **Email service** = SMS gateway
- **Customer** = You (notification recipient)

The restaurant (ArgoCD) automatically notifies customers when their order status changes, using pre-formatted messages sent via SMS.

## Troubleshooting Guide

### Issue 1: Notifications Not Received

**Symptoms**:
- Application has annotations
- No emails received
- Notification controller running

**Diagnosis**:
```bash
# Check controller logs
kubectl logs -n argocd deployment/argocd-notifications-controller --tail=100

# Look for errors
kubectl logs -n argocd deployment/argocd-notifications-controller | grep -i error
```

**Common Causes**:
1. SMTP authentication failure
2. Wrong email address in annotation
3. Trigger condition not met
4. Template not found

**Solution**:
```bash
# 1. Verify secret has credentials
kubectl get secret argocd-notifications-secret -n argocd -o yaml | grep email

# 2. Check annotation syntax
kubectl get application chai-app -n argocd -o jsonpath='{.metadata.annotations}'

# 3. Force trigger manually
kubectl annotate application chai-app -n argocd \
  notifications.argoproj.io/force=true --overwrite

# 4. Check ConfigMap has template
kubectl get configmap argocd-notifications-cm -n argocd -o yaml | grep "template.app-deployed"
```

### Issue 2: SMTP Authentication Error

**Symptoms**:
- Logs show: `SMTP auth failed` or `535 Authentication failed`

**Diagnosis**:
```bash
kubectl logs -n argocd deployment/argocd-notifications-controller | grep -i smtp
```

**Common Causes**:
1. Wrong app password
2. Spaces in password
3. 2FA not enabled on Gmail
4. App password not generated

**Solution**:
```bash
# 1. Regenerate app password (no spaces!)
# 2. Update secret
kubectl create secret generic argocd-notifications-secret -n argocd \
  --from-literal=email-username=your@gmail.com \
  --from-literal=email-password=newpasswordnospaces \
  --dry-run=client -o yaml | kubectl apply -f -

# 3. Restart notification controller
kubectl rollout restart deployment/argocd-notifications-controller -n argocd

# 4. Test again
```

### Issue 3: Emails in Spam Folder

**Symptoms**:
- Notifications sent successfully (logs confirm)
- Emails not in inbox
- Found in spam folder

**Diagnosis**:
Check spam folder for emails from your sender address.

**Solution**:
1. **Whitelist sender**:
   - Add sender to contacts
   - Mark as "Not spam"
   - Create filter to never send to spam

2. **Improve email content**:
   ```yaml
   template.app-deployed: |
     email:
       subject: "[ArgoCD Production] Deployment Success - {{.app.metadata.name}}"
     message: |
       This is an automated notification from your ArgoCD deployment system.
       
       # Add descriptive content, not just variables
   ```

3. **Use business email**:
   - Google Workspace with proper SPF/DKIM
   - Custom domain email server

### Issue 4: Template Not Applied

**Symptoms**:
- Notification received but content is wrong
- Missing expected variables
- Generic message instead of custom template

**Diagnosis**:
```bash
# Check ConfigMap has your template
kubectl get configmap argocd-notifications-cm -n argocd -o yaml | grep -A 20 "template.your-template-name"

# Check trigger references correct template
kubectl get configmap argocd-notifications-cm -n argocd -o yaml | grep -A 10 "trigger.your-trigger-name"
```

**Solution**:
```bash
# 1. Verify template name matches trigger
# In ConfigMap:
# template.app-deployed: |  <-- This name
#   ...
# trigger.on-deployed: |
#   send:
#   - app-deployed           <-- Must match

# 2. Reapply ConfigMap
kubectl apply -f config-map-email.yaml -n argocd

# 3. Restart controller
kubectl rollout restart deployment/argocd-notifications-controller -n argocd
```

### Issue 5: Variable Not Rendered

**Symptoms**:
- Email received but shows `{{.app.metadata.name}}` literally
- Variables not substituted

**Diagnosis**:
Check template syntax in ConfigMap.

**Cause**: YAML indentation or quoting issue.

**Solution**:
```yaml
# Wrong (single quotes prevent interpolation)
message: '{{.app.metadata.name}}'

# Wrong (missing pipe)
message:
  Application: {{.app.metadata.name}}

# Correct (use pipe for multiline)
message: |
  Application: {{.app.metadata.name}}
  Status: {{.app.status.sync.status}}
```

## Key Takeaways

1. **ArgoCD notifications provide real-time alerts** for application state changes via email, Slack, Teams, and other channels.

2. **Three core components**: Notification controller (built-in), triggers (when to notify), and templates (what message to send).

3. **Use Secrets for credentials and ConfigMaps for templates** - never hardcode passwords in ConfigMaps.

4. **Gmail requires app-specific passwords** - generate one from Google Account settings, not your regular password.

5. **Annotations on Applications control subscriptions** - format is `notifications.argoproj.io/subscribe.<trigger>.<service>: <recipient>`.

6. **Templates use Go template syntax** - access application metadata via `{{.app.metadata.name}}`, `{{.app.status.health.status}}`, etc.

7. **Triggers use CEL for conditions** - combine multiple conditions with `and`/`or`, check specific values with `==`.

8. **Built-in catalog provides starting templates** - install via `kubectl apply -f notifications_catalog/install.yaml`.

As the instructor emphasizes:
> *"If we talk about integrations, sending notifications is very important for a DevOps engineer."*

Notifications transform ArgoCD from a deployment tool into a comprehensive monitoring and alerting system.

## Practice Exercises

### Exercise 1: Basic Email Notification Setup
**Objective**: Configure email notifications for a simple application.

**Tasks**:
1. Create Gmail app password
2. Create Secret with SMTP credentials
3. Install notification templates catalog
4. Create ConfigMap with email service config
5. Deploy application with deployment notification
6. Verify email received

**Success Criteria**:
- Email received upon successful deployment
- Email contains application name and status
- Links in email work correctly

### Exercise 2: Multiple Trigger Configuration
**Objective**: Set up notifications for multiple events.

**Tasks**:
1. Configure notifications for:
   - on-deployed
   - on-health-degraded
   - on-sync-failed
2. Create custom templates for each
3. Test all three triggers
4. Verify different email formats

**Success Criteria**:
- Three different email templates working
- Each trigger fires at appropriate time
- Email subjects clearly distinguish events

### Exercise 3: Slack Integration
**Objective**: Add Slack notifications alongside email.

**Tasks**:
1. Create Slack app and get bot token
2. Configure Slack service in ConfigMap
3. Create Slack-specific templates
4. Subscribe application to both email and Slack
5. Test notifications on both channels

**Success Criteria**:
- Notifications sent to both email and Slack
- Slack messages properly formatted
- Both channels receive same events

### Exercise 4: Custom Template with Conditionals
**Objective**: Create advanced template with conditional content.

**Tasks**:
1. Create template that shows different messages based on:
   - Health status (Healthy, Degraded, Unknown)
   - Sync status (Synced, OutOfSync)
   - Project (production vs. default)
2. Use if/else statements in Go templates
3. Test with applications in different states

**Success Criteria**:
- Email content varies based on application state
- Conditional logic works correctly
- Production apps highlighted in emails

### Exercise 5: Troubleshooting Broken Notifications
**Objective**: Debug common notification issues.

**Tasks**:
1. Intentionally break configuration:
   - Wrong SMTP password
   - Missing template
   - Invalid annotation format
2. Use logs to diagnose each issue
3. Fix all configurations
4. Verify notifications working

**Success Criteria**:
- Identified issues from logs
- Fixed all configurations
- All notifications working properly

## Further Reading

### Official Documentation
- [ArgoCD Notifications Documentation](https://argo-cd.readthedocs.io/en/stable/operator-manual/notifications/)
- [Notification Templates](https://argo-cd.readthedocs.io/en/stable/operator-manual/notifications/templates/)
- [Notification Triggers](https://argo-cd.readthedocs.io/en/stable/operator-manual/notifications/triggers/)

### Service-Specific Guides
- [Email Service Configuration](https://argo-cd.readthedocs.io/en/stable/operator-manual/notifications/services/email/)
- [Slack Integration](https://argo-cd.readthedocs.io/en/stable/operator-manual/notifications/services/slack/)
- [Microsoft Teams Integration](https://argo-cd.readthedocs.io/en/stable/operator-manual/notifications/services/teams/)

### Templates and Triggers
- [Built-in Catalog](https://github.com/argoproj/argo-cd/tree/master/notifications_catalog)
- [CEL Expression Language](https://github.com/google/cel-spec)
- [Go Template Documentation](https://pkg.go.dev/text/template)

### Best Practices
- [Notification Best Practices](https://argo-cd.readthedocs.io/en/stable/operator-manual/notifications/best-practices/)
- [Avoiding Alert Fatigue](https://www.atlassian.com/incident-management/on-call/alert-fatigue)

### Video References
This chapter is based on the ArgoCD tutorial at timestamp **2:37:00 - 2:54:00** covering "Notifications and Integrations" setup and demonstration.

---

**Next Chapter Preview**: Chapter 24 will explore the complete CI/CD pipeline—integrating GitHub Actions with ArgoCD to automatically build Docker images, update manifests in Git, and trigger deployments in a fully automated workflow.
