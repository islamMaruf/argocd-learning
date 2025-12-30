# Prerequisites to Install ArgoCD: Complete Setup Guide

## Prerequisites

**What you need to know before reading this:**
- Basic Linux command-line skills
- Understanding of package management (apt, brew)
- Familiarity with terminal operations
- Basic networking concepts

**Required setup or installations:**
- A Linux machine (Ubuntu 20.04+ recommended) or macOS
- OR AWS EC2 instance (t2.large minimum)
- Internet connection for downloading packages
- Root/sudo access on your machine

**Estimated reading time:** 30-35 minutes

---

## 1. Introduction

### Why This Topic Matters

Before you can use ArgoCD, you need to set up your environment properly. This chapter provides a **comprehensive, step-by-step guide** to installing all required prerequisites.

**What makes this chapter valuable:**
- No assumed knowledge - starts from scratch
- Covers Linux, macOS, and Windows (WSL)
- Troubleshooting for common installation issues
- Verification steps to ensure everything works
- Alternative installation methods

**The Four Essential Prerequisites:**
```
1. Docker     → Container runtime (runs Kind)
2. Kind       → Local Kubernetes cluster
3. kubectl    → Kubernetes command-line tool
4. Helm       → Kubernetes package manager (optional but recommended)
```

### What You'll Learn in This Chapter

1. **Why each prerequisite is needed** and what it does
2. **Step-by-step installation** for Docker, Kind, kubectl, Helm
3. **Platform-specific instructions** (Linux, macOS, Windows)
4. **Verification steps** to confirm successful installation
5. **Troubleshooting common issues** during setup
6. **Permission configuration** (especially for Docker)
7. **Version management** and updates
8. **Alternative installation methods**

### The Problem Being Solved

**Without proper prerequisites:**
```
❌ Kind won't run without Docker
❌ Can't manage cluster without kubectl
❌ ArgoCD Helm installation fails without Helm
❌ Permission errors block Docker operations
❌ Wrong versions cause compatibility issues
```

**With proper setup:**
```
✅ All tools work seamlessly
✅ No permission issues
✅ Compatible versions
✅ Ready for ArgoCD installation
✅ Smooth learning experience
```

---

## 2. Concept Overview

### Understanding the Prerequisites Stack

```
┌──────────────────────────────────────────┐
│        Your Machine (Linux/macOS)        │
│                                          │
│  ┌────────────────────────────────────┐ │
│  │         Docker Engine              │ │
│  │  (Container Runtime)               │ │
│  │                                    │ │
│  │  ┌──────────────────────────────┐ │ │
│  │  │    Kind                      │ │ │
│  │  │  (Creates K8s in Docker)     │ │ │
│  │  │                              │ │ │
│  │  │  ┌────────────────────────┐  │ │ │
│  │  │  │  Kubernetes Cluster   │  │ │ │
│  │  │  │  (Control+Worker nodes│  │ │ │
│  │  │  └────────────────────────┘  │ │ │
│  │  └──────────────────────────────┘ │ │
│  └────────────────────────────────────┘ │
│                                          │
│  Tools to interact with above:          │
│  - kubectl (manage Kubernetes)           │
│  - Helm (package manager)                │
└──────────────────────────────────────────┘
```

### Why Each Tool is Needed

**1. Docker**
```
Purpose: Container runtime engine
Why needed: Kind runs Kubernetes nodes AS Docker containers
Analogy: Docker is like the engine that runs virtual machines
Without it: Can't use Kind at all
```

**2. Kind (Kubernetes in Docker)**
```
Purpose: Local Kubernetes cluster
Why needed: Practice environment for ArgoCD
Analogy: Like a mini production cluster on your laptop
Without it: Would need expensive cloud K8s (EKS, GKE, AKS)
```

**3. kubectl**
```
Purpose: Kubernetes command-line client
Why needed: Interact with Kubernetes API (create/read/update/delete resources)
Analogy: Like SSH for remote servers, kubectl for Kubernetes
Without it: Can't manage the cluster
```

**4. Helm**
```
Purpose: Kubernetes package manager
Why needed: Install ArgoCD easily (recommended method)
Analogy: Like apt/brew for Kubernetes applications
Without it: Manual YAML installation (more complex)
```

---

## 3. Core Theory

### System Requirements

**Minimum Requirements:**
```
CPU: 2 cores
RAM: 8 GB
Disk: 20 GB free space
OS: Linux (Ubuntu 20.04+), macOS (10.15+), Windows 10+ with WSL2
```

**Why these specs?**
```
Kind cluster: ~2 GB RAM
ArgoCD: ~1-2 GB RAM
Applications: ~2-4 GB RAM
OS + buffer: ~2-3 GB RAM
Total: 8 GB minimum
```

**Recommended for this course:**
```
AWS EC2 t2.large:
- 2 vCPUs
- 8 GB RAM
- Cost: ~$0.09/hour
- Perfect for learning
```

### Installation Order Matters

**Correct Order:**
```
1. Docker first (foundation)
   ↓
2. Kind (depends on Docker)
   ↓
3. kubectl (interacts with Kind cluster)
   ↓
4. Helm (optional, for easier ArgoCD install)
```

**Wrong Order = Errors:**
```
❌ Install Kind before Docker → "Docker not found" error
❌ Use kubectl before cluster exists → "connection refused" error
✅ Follow the order above → Everything works!
```

---

## 4. Step-by-Step Walkthrough

### Phase 1: Update System (All Platforms)

**Ubuntu/Debian:**
```bash
# Update package lists
sudo apt-get update

# Expected output:
# Hit:1 http://archive.ubuntu.com/ubuntu jammy InRelease
# Get:2 http://archive.ubuntu.com/ubuntu jammy-updates InRelease
# ...
# Reading package lists... Done

# This fetches latest package information
# Takes 5-15 seconds depending on connection
```

**macOS:**
```bash
# Install Homebrew if not already installed
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"

# Update Homebrew
brew update
```

**Windows:**
```powershell
# Install WSL2 first
wsl --install

# After restart, update WSL
wsl --update

# Then proceed with Ubuntu commands inside WSL
```

---

### Phase 2: Install Docker

**Why Docker First?**
Docker is the foundation - Kind runs Kubernetes nodes as Docker containers.

#### Ubuntu/Debian Installation

**Method 1: Quick Install (Recommended)**
```bash
# Install Docker engine
sudo apt install docker.io -y

# This installs:
# - Docker daemon
# - Docker CLI
# - containerd runtime

# Installation takes 1-2 minutes
# Output shows: Setting up docker.io...
```

**Method 2: Official Docker Repository**
```bash
# Add Docker's official GPG key
sudo apt-get update
sudo apt-get install ca-certificates curl gnupg
sudo install -m 0755 -d /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
sudo chmod a+r /etc/apt/keyrings/docker.gpg

# Add repository
echo \
  "deb [arch="$(dpkg --print-architecture)" signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
  "$(. /etc/os-release && echo "$VERSION_CODENAME")" stable" | \
  sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

# Install Docker Engine
sudo apt-get update
sudo apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
```

#### macOS Installation

```bash
# Using Homebrew
brew install --cask docker

# OR download Docker Desktop from:
# https://www.docker.com/products/docker-desktop

# Start Docker Desktop application
# Wait for "Docker is running" indicator
```

#### Configure Docker Permissions (Linux Only)

**The Problem:**
```bash
# Without permissions:
docker ps
# permission denied while trying to connect to the Docker daemon socket

# You'd need sudo every time:
sudo docker ps  # Annoying!
```

**The Solution:**
```bash
# Add your user to docker group
sudo usermod -aG docker $USER

# Apply changes immediately (or logout/login)
newgrp docker

# Verify it works
docker ps

# Output should be:
# CONTAINER ID   IMAGE     COMMAND   CREATED   STATUS    PORTS     NAMES
# (empty list - that's fine)

# No "permission denied" error = Success!
```

**Why This Matters:**
```
Without docker group:
├── Must use 'sudo docker' every time
├── Scripts fail (sudo not in scripts)
├── Kind commands fail
└── Annoying workflow

With docker group:
├── Just 'docker' works
├── Scripts work seamlessly
├── Kind works properly
└── Smooth workflow
```

#### Verify Docker Installation

```bash
# Check Docker version
docker --version
# Output: Docker version 24.0.7, build afdd53b

# Check Docker is running
docker info
# Should show Docker info, not connection errors

# Test Docker with hello-world
docker run hello-world

# Expected output:
# Unable to find image 'hello-world:latest' locally
# latest: Pulling from library/hello-world
# ...
# Hello from Docker!
# This message shows that your installation appears to be working correctly.

# If you see "Hello from Docker!" = SUCCESS!
```

**Troubleshooting Docker:**
```bash
# Docker daemon not running:
sudo systemctl start docker
sudo systemctl enable docker  # Start on boot

# Check Docker service status:
sudo systemctl status docker
# Should show "active (running)"

# View Docker logs if issues:
sudo journalctl -u docker.service
```

---

### Phase 3: Install Kind

**What is Kind?**
- **K**ubernetes **in** **D**ocker
- Creates Kubernetes clusters using Docker containers
- Perfect for local development and testing
- Fast to create/destroy clusters

#### Linux Installation

```bash
# Download Kind binary for Linux x86_64
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.20.0/kind-linux-amd64

# Verify download
ls -lh kind
# Should show file size (~8-10 MB)

# Make executable
chmod +x ./kind

# Move to system PATH
sudo mv ./kind /usr/local/bin/kind

# Verify installation
kind version
# Output: kind v0.20.0 go1.20.4 linux/amd64
```

#### macOS Installation

```bash
# Using Homebrew (easiest)
brew install kind

# OR manual installation:
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.20.0/kind-darwin-amd64
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind

# Verify
kind version
```

#### Windows (WSL2) Installation

```bash
# Inside WSL2 Ubuntu terminal
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.20.0/kind-linux-amd64
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind

# Verify
kind version
```

**Understanding the Installation:**
```
curl -Lo ./kind <URL>
├── curl: Download tool
├── -L: Follow redirects
├── -o ./kind: Output to file named "kind"
└── Downloads binary to current directory

chmod +x ./kind
├── chmod: Change file mode
├── +x: Add execute permission
└── Makes file executable

sudo mv ./kind /usr/local/bin/kind
├── mv: Move file
├── /usr/local/bin/: System-wide binary directory
└── Now 'kind' command available everywhere
```

#### Verify Kind Installation

```bash
# Check version
kind version
# Output: kind v0.20.0 go1.20.4 linux/amd64

# View help
kind --help
# Shows available commands

# Test creating a cluster (optional, we'll do properly later)
kind create cluster --name test-cluster
# Creates a test cluster

# List clusters
kind get clusters
# Output: test-cluster

# Delete test cluster
kind delete cluster --name test-cluster
# Output: Deleting cluster "test-cluster" ...
```

---

### Phase 4: Install kubectl

**What is kubectl?**
- Kubernetes command-line tool
- Interacts with Kubernetes API
- Essential for managing clusters

#### Linux Installation

```bash
# Download latest stable kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"

# Explanation:
# $(curl -L -s https://dl.k8s.io/release/stable.txt)
# ├── Gets latest stable version number
# └── Embeds in download URL

# Verify download (optional)
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl.sha256"
echo "$(cat kubectl.sha256)  kubectl" | sha256sum --check
# Output should include: kubectl: OK

# Make executable
chmod +x kubectl

# Move to PATH
sudo mv kubectl /usr/local/bin/kubectl

# Verify installation
kubectl version --client
# Output: Client Version: v1.28.4
```

#### macOS Installation

```bash
# Using Homebrew
brew install kubectl

# OR manual installation:
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/darwin/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/kubectl

# Verify
kubectl version --client
```

#### Windows (WSL2) Installation

```bash
# Same as Linux installation
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/kubectl
```

#### Verify kubectl Installation

```bash
# Check client version
kubectl version --client
# Output: Client Version: v1.28.4
# GitCommit: ...
# Platform: linux/amd64

# Note: Don't worry about "connection refused" error yet
# We haven't created a cluster to connect to

# Check kubectl can find config
kubectl config view
# Shows empty or default config (normal at this stage)

# Test kubectl command
kubectl --help
# Shows available commands
```

**Why "--client" flag?**
```
kubectl version --client
├── Shows only kubectl version (client-side)
├── Doesn't try to connect to cluster
└── Works even without a cluster

kubectl version (without --client)
├── Tries to show both client and server versions
├── Fails if no cluster running
└── Shows connection error
```

---

### Phase 5: Install Helm (Optional but Recommended)

**What is Helm?**
- Package manager for Kubernetes
- Like apt/brew for Kubernetes applications
- Makes installing ArgoCD much easier

**Why Recommended:**
```
With Helm:
✓ One command to install ArgoCD
✓ Easy version management
✓ Simple upgrades
✓ Built-in rollback
✓ Customizable with values.yaml

Without Helm:
✗ Manual YAML file application
✗ Complex upgrades
✗ No easy rollback
✗ More error-prone
```

#### Linux Installation

```bash
# Download Helm installation script
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3

# Make script executable
chmod 700 get_helm.sh

# Run installation script
./get_helm.sh

# This script:
# 1. Detects your OS and architecture
# 2. Downloads appropriate Helm binary
# 3. Installs to /usr/local/bin
# 4. Cleans up

# Output shows: Helm v3.13.x is now installed

# Verify installation
helm version
# Output: version.BuildInfo{Version:"v3.13.1", ...}
```

#### macOS Installation

```bash
# Using Homebrew (easiest)
brew install helm

# Verify
helm version
```

#### Windows (WSL2) Installation

```bash
# Same as Linux
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 get_helm.sh
./get_helm.sh
```

#### Verify Helm Installation

```bash
# Check version
helm version
# Output: version.BuildInfo{Version:"v3.13.1", GitCommit:..., GoVersion:...}

# View help
helm --help
# Shows Helm commands

# List Helm repositories (empty initially)
helm repo list
# Error: no repositories to show (expected)

# Add a test repository
helm repo add stable https://charts.helm.sh/stable
# Output: "stable" has been added to your repositories

# Update repositories
helm repo update
# Output: ...Successfully got an update from the "stable" chart repository

# List repositories again
helm repo list
# Now shows: stable    https://charts.helm.sh/stable
```

---

### Phase 6: Final Verification

**Complete Verification Checklist:**

```bash
# 1. Docker
docker --version
# Expected: Docker version 24.0.x or higher
docker ps
# Expected: Empty list (no permission errors)

# 2. Kind
kind version
# Expected: kind v0.20.0 or higher

# 3. kubectl
kubectl version --client
# Expected: Client Version: v1.28.x or higher

# 4. Helm
helm version
# Expected: version.BuildInfo{Version:"v3.13.x", ...}
```

**All Commands Should Work Without Errors!**

**If ANY command fails:**
- Review installation steps for that tool
- Check troubleshooting section below
- Verify prerequisites for that tool

---

## 5. Practical Examples

### Example 1: Complete Fresh Installation (Ubuntu)

**Scenario:** Brand new Ubuntu 22.04 server

```bash
# Step 1: Update system
sudo apt-get update
# Takes 10-20 seconds

# Step 2: Install Docker
sudo apt install docker.io -y
sudo usermod -aG docker $USER
newgrp docker
# Takes 1-2 minutes

# Step 3: Install Kind
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.20.0/kind-linux-amd64
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind
# Takes 10-20 seconds

# Step 4: Install kubectl
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/kubectl
# Takes 10-20 seconds

# Step 5: Install Helm
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 get_helm.sh
./get_helm.sh
# Takes 10-20 seconds

# Total time: ~3-5 minutes
```

### Example 2: Verification Script

Create a script to verify all prerequisites:

```bash
# Create file
vi check_prerequisites.sh

# Add content:
#!/bin/bash

echo "=== Checking Prerequisites ==="
echo ""

# Check Docker
if command -v docker &> /dev/null; then
    echo "✓ Docker: $(docker --version)"
    if docker ps &> /dev/null; then
        echo "  ✓ Docker permissions: OK"
    else
        echo "  ✗ Docker permissions: FAIL (run: sudo usermod -aG docker $USER)"
    fi
else
    echo "✗ Docker: NOT INSTALLED"
fi

echo ""

# Check Kind
if command -v kind &> /dev/null; then
    echo "✓ Kind: $(kind version | cut -d' ' -f2)"
else
    echo "✗ Kind: NOT INSTALLED"
fi

echo ""

# Check kubectl
if command -v kubectl &> /dev/null; then
    echo "✓ kubectl: $(kubectl version --client --short 2>/dev/null)"
else
    echo "✗ kubectl: NOT INSTALLED"
fi

echo ""

# Check Helm
if command -v helm &> /dev/null; then
    echo "✓ Helm: $(helm version --short)"
else
    echo "✗ Helm: NOT INSTALLED"
fi

echo ""
echo "=== End of Check ==="

# Save and make executable
chmod +x check_prerequisites.sh

# Run script
./check_prerequisites.sh
```

**Expected Output (All Prerequisites Installed):**
```
=== Checking Prerequisites ===

✓ Docker: Docker version 24.0.7, build afdd53b
  ✓ Docker permissions: OK

✓ Kind: v0.20.0

✓ kubectl: Client Version: v1.28.4

✓ Helm: v3.13.1+g3547a4b

=== End of Check ===
```

---

## 6. Deep Dive

### Understanding Binary Installation

**Why Download and Move?**

```bash
curl -Lo ./kind <URL>     # Download to current directory
chmod +x ./kind            # Make executable
sudo mv ./kind /usr/local/bin/kind  # Move to PATH

Why this pattern?
├── Download first: Verify size, scan for malware
├── chmod +x: Explicitly grant execute permission
├── Move to /usr/local/bin: Available system-wide
└── No package manager: Direct control over version
```

**Explanation of /usr/local/bin:**
```
/usr/local/bin/
├── Part of system PATH
├── For locally installed binaries
├── Takes precedence over /usr/bin
├── Survives system upgrades
└── Standard location for manual installs
```

**Check Your PATH:**
```bash
echo $PATH
# Output: /usr/local/bin:/usr/bin:/bin:...

# /usr/local/bin is first → our binaries found first
```

### Docker Groups Explained

**Linux User Groups:**
```
Every user belongs to groups
Groups have permissions to resources
Docker daemon socket: /var/run/docker.sock
Default permissions: Only 'docker' group can access

Solution: Add user to 'docker' group
Result: User can access Docker daemon
```

**Commands Breakdown:**
```bash
sudo usermod -aG docker $USER
│    │      │  │      └─ Current username
│    │      │  └─ docker group
│    │      └─ append to group (don't replace)
│    └─ modify user
└─ requires root

newgrp docker
└─ Start new shell with docker group active
   (alternative to logout/login)
```

---

## 7. Trade-offs & Pitfalls

### Common Pitfalls

**Pitfall 1: Forgetting Docker Permissions**
```
Symptom: "permission denied" when running docker commands

Cause: User not in docker group

Solution:
sudo usermod -aG docker $USER
newgrp docker

Verification:
docker ps  # Should work without sudo
```

**Pitfall 2: Wrong Architecture**
```
Symptom: "cannot execute binary file: Exec format error"

Cause: Downloaded wrong architecture (e.g., ARM on x86)

Solution:
# Check your architecture
uname -m
# Output: x86_64 (use amd64 binaries)
# Output: aarch64 (use arm64 binaries)

# Download correct version
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.20.0/kind-linux-amd64  # For x86_64
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.20.0/kind-linux-arm64  # For ARM
```

**Pitfall 3: Docker Not Running**
```
Symptom: "Cannot connect to the Docker daemon"

Cause: Docker service not started

Solution:
sudo systemctl start docker
sudo systemctl enable docker  # Auto-start on boot

# For macOS: Start Docker Desktop app
```

**Pitfall 4: PATH Issues**
```
Symptom: "command not found" after installation

Cause: Binary not in PATH or shell not reloaded

Solution:
# Verify binary location
ls -l /usr/local/bin/kind  # Should exist

# Check PATH
echo $PATH | grep /usr/local/bin  # Should be there

# Reload shell
exec $SHELL

# OR logout and login again
```

---

## 8. Mental Models & Analogies

### The Construction Analogy

```
Building a House (ArgoCD Environment):

1. Foundation (System Update)
   └─ Like preparing the ground

2. Concrete Platform (Docker)
   └─ The base everything runs on

3. Frame Structure (Kind)
   └─ Creates the spaces (cluster)

4. Door and Windows (kubectl)
   └─ Way to access and control

5. Interior Designer (Helm)
   └─ Makes furnishing (installation) easier

Skip ANY step → House incomplete or unstable
```

---

## 9. Troubleshooting Guide

**Q: "Docker ps shows permission denied"**

**A:**
```bash
# Add user to docker group
sudo usermod -aG docker $USER

# Apply changes
newgrp docker

# OR logout and login

# Verify
docker ps  # Should work

# If still fails, check Docker daemon
sudo systemctl status docker
sudo systemctl start docker
```

**Q: "kind version shows 'command not found'"**

**A:**
```bash
# Check if binary exists
ls -l /usr/local/bin/kind

# If exists but not found, PATH issue:
echo $PATH | grep /usr/local/bin

# If not in PATH, add to ~/.bashrc or ~/.zshrc:
echo 'export PATH="/usr/local/bin:$PATH"' >> ~/.bashrc
source ~/.bashrc

# If binary doesn't exist, reinstall:
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.20.0/kind-linux-amd64
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind
```

**Q: "kubectl shows connection refused"**

**A:**
```bash
# This is NORMAL if no cluster is running yet!

# To verify kubectl works, check client version:
kubectl version --client  # Should show version

# Connection refused = no cluster to connect to
# We'll create cluster in next chapter

# If you want to test now:
kind create cluster --name test
kubectl get nodes  # Should work now
kind delete cluster --name test  # Clean up
```

---

## 10. Key Takeaways

✅ **Four prerequisites:** Docker, Kind, kubectl, Helm

✅ **Installation order matters:** Docker → Kind → kubectl → Helm

✅ **Docker permissions critical** on Linux (usermod -aG docker)

✅ **All binaries go to** /usr/local/bin for system-wide access

✅ **Verification is essential** - test each tool after installation

✅ **Helm is optional** but highly recommended for easier ArgoCD install

✅ **Total installation time:** 5-10 minutes for all tools

---

## 11. Practice Exercises

### Exercise 1: Fresh Installation

1. On a clean VM or machine, install all prerequisites
2. Time yourself - aim for under 10 minutes
3. Run verification script
4. Document any issues encountered

### Exercise 2: Troubleshooting Simulation

Deliberately break things to practice fixing:

```bash
# Break Docker permissions
sudo usermod -rG docker $USER
# Now fix it

# Remove Kind from PATH
sudo mv /usr/local/bin/kind /tmp/kind
# Now fix it

# Practice makes perfect!
```

### Exercise 3: Automation Script

Create a single script that installs everything:

```bash
#!/bin/bash
# install_all_prerequisites.sh

echo "Installing Docker..."
sudo apt install docker.io -y
sudo usermod -aG docker $USER

echo "Installing Kind..."
curl -Lo ./kind https://kind.sigs.k8s.io/dl/v0.20.0/kind-linux-amd64
chmod +x ./kind
sudo mv ./kind /usr/local/bin/kind

echo "Installing kubectl..."
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
chmod +x kubectl
sudo mv kubectl /usr/local/bin/kubectl

echo "Installing Helm..."
curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 get_helm.sh
./get_helm.sh

echo "Done! Please logout and login to apply Docker group changes."
```

---

## 12. Further Reading

**Next Chapter:** Kind Cluster Creation (creating your Kubernetes cluster)

**Official Documentation:**
- Docker: https://docs.docker.com/
- Kind: https://kind.sigs.k8s.io/
- kubectl: https://kubernetes.io/docs/reference/kubectl/
- Helm: https://helm.sh/docs/

---

## Conclusion

**What You Accomplished:**

You now have a complete development environment with:
- ✅ Docker installed and configured
- ✅ Kind ready to create Kubernetes clusters
- ✅ kubectl ready to manage clusters
- ✅ Helm ready for package management

**Prerequisites Completed!**

All tools are installed, tested, and ready. In the next chapter, we'll use these tools to create a Kubernetes cluster with Kind!

**Time Investment:**
- Installation: 5-10 minutes
- Learning: 30-40 minutes reading this chapter
- Total: Under 1 hour to be fully prepared

**You're Ready for:** Creating a Kind cluster and installing ArgoCD! 🚀
