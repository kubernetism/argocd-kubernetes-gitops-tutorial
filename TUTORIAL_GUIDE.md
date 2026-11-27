# Complete ArgoCD & Kubernetes GitOps Tutorial Guide

A hands-on, end-to-end guide to learning **GitOps with ArgoCD** using all three deployment patterns included in this repository:
1. **Plain Kubernetes Manifests** (`gitops/basic/`)
2. **Helm Charts** (`helm/grade-submission/`)
3. **Kustomize Base & Overlays** (`kustomize/`)

---

## Table of Contents

1. [What Is GitOps & How ArgoCD Works](#1-what-is-gitops--how-argocd-works)
2. [Repository Structure](#2-repository-structure)
3. [Prerequisites](#3-prerequisites)
4. [Step 1: Fork & Clone the Repository](#4-step-1-fork--clone-the-repository)
5. [Step 2: Install ArgoCD on Kubernetes](#5-step-2-install-argocd-on-kubernetes)
6. [Step 3: Access the ArgoCD Web UI & CLI](#6-step-3-access-the-argocd-web-ui--cli)
7. [Part 1: Plain Kubernetes Manifests (`gitops/basic`)](#7-part-1-plain-kubernetes-manifests-gitopsbasic)
8. [Part 2: GitOps in Action (Self-Heal, Auto-Sync, Prune)](#8-part-2-gitops-in-action-self-heal-auto-sync-prune)
9. [Part 3: Deploying with Helm (`helm/grade-submission`)](#9-part-3-deploying-with-helm-helmgrade-submission)
10. [Part 4: Multi-Environment Deployments with Kustomize (`kustomize/`)](#10-part-4-multi-environment-deployments-with-kustomize-kustomize)
11. [ArgoCD & `kubectl` Quick Reference](#11-argocd--kubectl-quick-reference)
12. [Troubleshooting Common Issues](#12-troubleshooting-common-issues)
13. [Clean Up](#13-clean-up)

---

## 1. What Is GitOps & How ArgoCD Works

Traditional CI/CD pipelines **push** manifests into a cluster (`kubectl apply` from CI). With **GitOps**, a controller running *inside* the cluster **pulls** the desired state from Git and continuously reconciles the cluster to match it.

```text
+-------------------------------+
|        Git Repository         |  <-- Single Source of Truth
|  (YAML, Helm, or Kustomize)   |
+---------------+---------------+
                |
                | ArgoCD polls/watches repo (default: every 3 min, or webhook)
                v
+-------------------------------------------------------------------+
| Kubernetes Cluster                                                |
|                                                                   |
|  [argocd namespace]                                               |
|  +-------------------------------------------------------------+  |
|  | ArgoCD Application Controller                               |  |
|  |  - Compares Desired State (Git) vs Live State (Cluster)     |  |
|  |  - Sync Status:   Synced / OutOfSync                        |  |
|  |  - Health Status: Healthy / Progressing / Degraded / Missing|  |
|  +------------------------------+------------------------------+  |
|                                 |                                 |
|                                 | Applies & self-heals resources  |
|                                 v                                 |
|  [target namespace: e.g. grade-demo / grade-helm-demo]            |
|  +-------------------------------------------------------------+  |
|  | Deployment (grade-submission-api) + Service                 |  |
|  +-------------------------------------------------------------+  |
+-------------------------------------------------------------------+
```

### Core ArgoCD Concepts Used in This Repo

- **`Application` CRD (`argoproj.io/v1alpha1`)**: Tells ArgoCD *what* Git repo/path to watch (`spec.source`), *where* to deploy (`spec.destination`), and *how* to sync (`spec.syncPolicy`).
- **`automated.selfHeal: true`**: Reverts manual `kubectl` changes in the cluster back to what is declared in Git.
- **`automated.prune: true`**: Deletes Kubernetes resources from the cluster when their manifests are removed from Git.
- **`syncOptions: [CreateNamespace=true]`**: Automatically creates the target namespace if it does not exist yet.

---

## 2. Repository Structure

| Path | Purpose |
| :--- | :--- |
| [`argocd/applications/basic-application.yaml`](argocd/applications/basic-application.yaml) | ArgoCD `Application` (`grade-submission`) pointing to `gitops/basic` -> namespace `grade-demo` |
| [`argocd/applications/helm-application.yaml`](argocd/applications/helm-application.yaml) | ArgoCD `Application` (`grade-submission-helm`) pointing to `helm/grade-submission` -> namespace `grade-helm-demo` |
| [`argocd/applications/kustomize-application.yaml`](argocd/applications/kustomize-application.yaml) | ArgoCD `Application` (`grade-submission-dev`) pointing to `kustomize/overlays/dev` -> namespace `grade-demo` |
| [`gitops/basic/`](gitops/basic) | Raw Kubernetes Deployment (9 replicas) and NodePort Service (`31000` -> `3000`) |
| [`helm/grade-submission/`](helm/grade-submission) | Helm v2 chart (`Chart.yaml`, `values.yaml`, `templates/deployment.yaml`, `templates/service.yaml`) |
| [`kustomize/base/`](kustomize/base) | Shared Kustomize base Deployment (3 replicas) and NodePort Service |
| [`kustomize/overlays/dev/`](kustomize/overlays/dev) | Dev overlay (`namePrefix: dev-`, patches Deployment to `1` replica) |
| [`kustomize/overlays/prod/`](kustomize/overlays/prod) | Prod overlay (`namePrefix: prod-`, patches Deployment to `3` replicas) |

---

## 3. Prerequisites

Before starting, make sure you have:

1. **A running Kubernetes cluster**:
   - Local: **Docker Desktop** (enable Kubernetes in Settings), **Minikube**, **Kind**, or **k3d**.
   - Cloud: EKS, GKE, or AKS.
2. **`kubectl`** installed and pointing to your cluster:
   ```bash
   kubectl cluster-info
   kubectl get nodes
   ```
3. **Git** and a **GitHub account** (needed so you can commit changes and watch ArgoCD react).
4. *(Optional)* **`argocd` CLI** and **`helm` CLI** / **`kustomize` CLI** for local template inspection and CLI-based ArgoCD management.

---

## 4. Step 1: Fork & Clone the Repository

> **Important:** The Application manifests in `argocd/applications/` currently have `repoURL` set to `https://github.com/Maliksaad69/argocd-kubernetes-gitops-tutorial.git`. If you want to edit manifests and see ArgoCD automatically sync *your* commits, fork the repository first and update `repoURL` to your fork.

1. Fork the repository on GitHub into your own account.
2. Clone your fork locally:
   ```bash
   git clone https://github.com/<YOUR-USERNAME>/argocd-kubernetes-gitops-tutorial.git
   cd argocd-kubernetes-gitops-tutorial
   ```
3. Update `spec.source.repoURL` in the files inside `argocd/applications/`:
   - `argocd/applications/basic-application.yaml`
   - `argocd/applications/helm-application.yaml`
   - `argocd/applications/kustomize-application.yaml`
   ```yaml
   repoURL: https://github.com/<YOUR-USERNAME>/argocd-kubernetes-gitops-tutorial.git
   ```
4. Commit and push the updated `repoURL`s:
   ```bash
   git add argocd/applications/
   git commit -m "Point ArgoCD applications to personal fork"
   git push origin main
   ```

*(If you only want to observe deployments without pushing your own Git changes, you can leave the existing `repoURL` as-is.)*

---

## 5. Step 2: Install ArgoCD on Kubernetes

Install ArgoCD into a dedicated `argocd` namespace using the official upstream manifests:

```bash
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
```

Wait until all pods in the `argocd` namespace are `Running`:

```bash
kubectl get pods -n argocd -w
```

*(Press `Ctrl+C` once all pods show `Running` and `1/1` ready.)*

---

## 6. Step 3: Access the ArgoCD Web UI & CLI

### Web UI (via Port-Forward)

1. Forward local port `8080` to the `argocd-server` service:
   ```bash
   kubectl port-forward svc/argocd-server -n argocd 8080:443
   ```
   Keep this terminal open and visit **[https://localhost:8080](https://localhost:8080)** (accept the self-signed certificate warning).

2. Retrieve the initial `admin` password in a second terminal:
   - **Linux / macOS / Git Bash:**
     ```bash
     kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d; echo
     ```
   - **Windows PowerShell:**
     ```powershell
     [System.Text.Encoding]::UTF8.GetString([System.Convert]::FromBase64String((kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}")))
     ```

3. Log in with:
   - **Username:** `admin`
   - **Password:** *(output from the command above)*

### Optional: Log In with the `argocd` CLI

If you have the `argocd` CLI installed and `port-forward` running on `localhost:8080`:

```bash
argocd login localhost:8080 --username admin --password <PASSWORD> --insecure
```

---

## 7. Part 1: Plain Kubernetes Manifests (`gitops/basic`)

Start with the simplest pattern: raw YAML manifests in `gitops/basic/`.

### What Gets Deployed
- **`Deployment` (`grade-submission-api`)**: Runs **9 replicas** of `rslim087/kubernetes-course-grade-submission-api:stateless` listening on container port `3000`.
- **`Service` (`grade-submission-api`)**: `NodePort` exposing port `3000` (nodePort `31000`).

### Deploy the Application

**Option A — Declarative CLI (Recommended):**
```bash
kubectl apply -f argocd/applications/basic-application.yaml
```

**Option B — ArgoCD Web UI:**
1. Click **+ NEW APP**.
2. Enter:
   - **Application Name:** `grade-submission`
   - **Project Name:** `default`
   - **Sync Policy:** `Automatic` (check **Prune Resources** and **Self Heal**)
   - **Sync Options:** Check **Auto-Create Namespace**
   - **Repository URL:** `https://github.com/<YOUR-USERNAME>/argocd-kubernetes-gitops-tutorial.git`
   - **Revision:** `HEAD`
   - **Path:** `gitops/basic`
   - **Cluster URL:** `https://kubernetes.default.svc`
   - **Namespace:** `grade-demo`
3. Click **CREATE**.

### Verify & Test the API

1. Check the ArgoCD UI (it should turn **Synced** and **Healthy**) or run:
   ```bash
   kubectl get all -n grade-demo
   ```
   You should see 9 pods for `grade-submission-api` and the `NodePort` service.

2. Forward port `3000` to the service:
   ```bash
   kubectl port-forward svc/grade-submission-api -n grade-demo 3000:3000
   ```
   *(If using Minikube/Kind/Docker Desktop with NodePort accessible, `http://localhost:31000` may also work directly depending on your cluster driver.)*

3. Send test requests in another terminal:
   ```bash
   # Create grades
   curl -X POST http://localhost:3000/grades \
     -H "Content-Type: application/json" \
     -d '{"name": "Harry", "subject": "Defense Against Dark Arts", "score": 95}'

   curl -X POST http://localhost:3000/grades \
     -H "Content-Type: application/json" \
     -d '{"name": "Hermione", "subject": "Potions", "score": 98}'

   # List all grades
   curl http://localhost:3000/grades
   ```

> **Note:** The container image uses the `:stateless` tag, meaning data is stored in memory per pod. Because there are 9 replicas, consecutive `GET` requests can hit different pods! Watching this is a great way to demonstrate Kubernetes load balancing—and scaling down to 1 replica makes responses consistent.

---

## 8. Part 2: GitOps in Action (Self-Heal, Auto-Sync, Prune)

Now test the three core GitOps guarantees configured in `basic-application.yaml`.

### A. Self-Heal (Drift Detection & Correction)

Simulate someone making an unauthorized manual change directly on the cluster:

```bash
kubectl scale deployment grade-submission-api -n grade-demo --replicas=1
kubectl get pods -n grade-demo -w
```

**Expected behavior:** Because `selfHeal: true` is enabled, ArgoCD detects that the cluster (`1` replica) has drifted from Git (`9` replicas) and automatically scales the Deployment back up to **9 replicas** within seconds.

### B. Auto-Sync (Git as Single Source of Truth)

Make a change the GitOps way—through Git:

1. Open `gitops/basic/grade-submission-api-deployment.yaml` and change `replicas: 9` to `replicas: 3`.
2. Commit and push:
   ```bash
   git add gitops/basic/grade-submission-api-deployment.yaml
   git commit -m "Scale grade-submission-api to 3 replicas"
   git push origin main
   ```
3. In the ArgoCD UI, click **Refresh** (or wait ~3 minutes for the default polling interval). ArgoCD detects the new commit and scales the pods down to **3**.

### C. Prune (Automatic Cleanup)

When `prune: true` is set, removing a YAML file from `gitops/basic/` and pushing to Git causes ArgoCD to delete that resource from the cluster automatically—preventing orphaned resources.

### Clean Up Part 1 Before Moving On

Before testing Helm or Kustomize, remove the `basic` application (especially important before Kustomize, which shares the `grade-demo` namespace):

```bash
kubectl delete -f argocd/applications/basic-application.yaml
```

Wait until `kubectl get all -n grade-demo` shows the resources are gone.

---

## 9. Part 3: Deploying with Helm (`helm/grade-submission`)

ArgoCD natively understands Helm charts—you do **not** need to run `helm install` manually. ArgoCD runs `helm template` under the hood and applies the rendered Kubernetes manifests.

### How `helm-application.yaml` Works

```yaml
source:
  repoURL: https://github.com/Maliksaad69/argocd-kubernetes-gitops-tutorial.git
  targetRevision: HEAD
  path: helm/grade-submission
  helm:
    valueFiles:
      - values.yaml
destination:
  server: https://kubernetes.default.svc
  namespace: grade-helm-demo
```

- ArgoCD uses the Application name (`grade-submission-helm`) as `{{ .Release.Name }}`.
- Therefore, the generated Deployment and Service are named `grade-submission-helm-grade-submission-api`.
- The Service type in `values.yaml` is `ClusterIP` on port `3000`.

### Important Check Before Deploying the Helm Chart

Inspect `helm/grade-submission/values.yaml` carefully:

```yaml
image:
  repository: Maliksaad69/kubernetes-course-grade-submission-api
  tag: stateless
  pullPolicy: IfNotPresent
...
resources:
  limits:
    cpu: 100m
    memory: 256Mi
  requests:
    cpu: 550m
    memory: 128Mi
```

Notice a classic Kubernetes misconfiguration in `values.yaml`:
- `resources.requests.cpu` (`550m`) is **greater than** `resources.limits.cpu` (`100m`). Kubernetes will reject Pod creation with `Invalid value: "550m": must be less than or equal to cpu limit of 100m` (visible in ArgoCD under the ReplicaSet/Deployment events).
- Also verify `image.repository`: if `Maliksaad69/kubernetes-course-grade-submission-api:stateless` is not accessible/present, switch it to `rslim087/kubernetes-course-grade-submission-api`.

**Great Tutorial Exercise:**
1. Deploy the Helm application first to see how ArgoCD surfaces a **Degraded / SyncFailed** validation error in the UI.
2. Fix `helm/grade-submission/values.yaml` in your fork (for example, `requests.cpu: 100m` and `limits.cpu: 200m`), commit, and push:
   ```bash
   git add helm/grade-submission/values.yaml
   git commit -m "Fix CPU request/limit values in Helm chart"
   git push origin main
   ```
3. Watch ArgoCD auto-sync the fixed chart until pods become `Running` and **Healthy**.

### Deploy & Verify

```bash
kubectl apply -f argocd/applications/helm-application.yaml
kubectl get all -n grade-helm-demo
```

Test the API via port-forward:

```bash
kubectl port-forward svc/grade-submission-helm-grade-submission-api -n grade-helm-demo 3000:3000
curl http://localhost:3000/grades
```

When finished with Part 3, clean up:

```bash
kubectl delete -f argocd/applications/helm-application.yaml
```

---

## 10. Part 4: Multi-Environment Deployments with Kustomize (`kustomize/`)

Kustomize lets you keep one shared **base** of Kubernetes YAML manifests and apply thin **overlays** (`dev`, `prod`) without duplicating full YAML files.

### How This Repo's Kustomize Layout Works

- **`kustomize/base/`**: Defines the shared Deployment (3 replicas) and Service (`NodePort`, port `3000`) in namespace `grade-demo`.
- **`kustomize/overlays/dev/`**:
  - References `../../base`
  - Prepends `namePrefix: dev-` -> creates `dev-grade-submission-api`
  - Patches `replicas` to `1` via `replicas-patch.yaml`
- **`kustomize/overlays/prod/`**:
  - References `../../base`
  - Prepends `namePrefix: prod-` -> creates `prod-grade-submission-api`
  - Patches `replicas` to `3` via `replicas-patch.yaml`

*(Tip: You can preview what Kustomize generates locally before committing by running `kubectl kustomize kustomize/overlays/dev`.)*

### Deploy the `dev` Overlay

```bash
kubectl apply -f argocd/applications/kustomize-application.yaml
kubectl get all -n grade-demo
```

You should see:
- `deployment.apps/dev-grade-submission-api` with `1/1` ready pod
- `service/dev-grade-submission-api`

Test it:

```bash
kubectl port-forward svc/dev-grade-submission-api -n grade-demo 3000:3000
curl http://localhost:3000/grades
```

> **Watch out for namespace sharing:** Both `basic-application.yaml` and `kustomize-application.yaml` target `namespace: grade-demo`, and both deployments use the label `app: grade-submission`. If both are deployed at once, their Services will load-balance across each other's pods. Always delete `basic-application.yaml` first—or set distinct namespaces per environment in `kustomization.yaml` (`namespace: grade-dev`, `namespace: grade-prod`) and in the ArgoCD `Application` manifest.

### Hands-On Exercise: Deploy the `prod` Overlay

The repository includes `kustomize/overlays/prod/`, and you can create an ArgoCD Application for it to run `dev` and `prod` side by side.

Create `argocd/applications/kustomize-prod-application.yaml`:

```yaml
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: grade-submission-prod
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/<YOUR-USERNAME>/argocd-kubernetes-gitops-tutorial.git
    targetRevision: HEAD
    path: kustomize/overlays/prod
  destination:
    server: https://kubernetes.default.svc
    namespace: grade-demo
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
    syncOptions:
    - CreateNamespace=true
```

Apply it and compare the two environments:

```bash
kubectl apply -f argocd/applications/kustomize-prod-application.yaml
kubectl get deployments -n grade-demo
```

You will see `dev-grade-submission-api` (`1/1`) and `prod-grade-submission-api` (`3/3`) managed as independent ArgoCD Applications from the same Kustomize base.

---

## 11. ArgoCD & `kubectl` Quick Reference

### Inspecting Applications with `kubectl`

```bash
# List all ArgoCD Applications
kubectl get applications -n argocd

# Inspect sync status, health, and error messages
kubectl describe application grade-submission -n argocd
```

### Managing Applications with `argocd` CLI

```bash
# List applications
argocd app list

# Show detailed resource tree and diff
argocd app get grade-submission
argocd app diff grade-submission

# Trigger an immediate refresh & sync (instead of waiting 3 minutes)
argocd app sync grade-submission

# View sync history and rollback if needed
argocd app history grade-submission
argocd app rollback grade-submission <REVISION_ID>
```

---

## 12. Troubleshooting Common Issues

| Symptom | Likely Cause | How to Fix |
| :--- | :--- | :--- |
| **Application stuck `OutOfSync` after pushing to Git** | ArgoCD default polling interval is ~3 minutes, or `repoURL` still points to the upstream repo instead of your fork. | Verify `spec.source.repoURL` in your `Application` YAML, then click **Refresh** in the UI or run `argocd app get <name> --refresh`. |
| **Pods fail to start (`CreateContainerConfigError` or ReplicaSet failure)** | Invalid resource requests (`requests.cpu > limits.cpu` in `helm/grade-submission/values.yaml`) or `ImagePullBackOff`. | Check Events in the ArgoCD UI (click the failing resource -> **Events** tab) or run `kubectl describe pod -n <namespace>`. |
| **`kubectl port-forward` to `argocd-server` disconnects** | Idle connection timeout or pod restart. | Re-run `kubectl port-forward svc/argocd-server -n argocd 8080:443`. |
| **Deleting an Application hangs in `Terminating`** | Finalizer waiting on unreachable resources or deleted namespace. | Check `kubectl describe app <name> -n argocd`. Only remove `metadata.finalizers` if the cluster resources are already gone. |
| **Private GitHub repository fails to sync** | ArgoCD needs credentials to pull private repos. | In ArgoCD UI go to **Settings -> Repositories -> + Connect Repo** and add a GitHub Personal Access Token (HTTPS) or SSH key. |

---

## 13. Clean Up

1. Delete any deployed ArgoCD Applications (this also deletes the managed Kubernetes resources because ArgoCD attaches cascade finalizers by default):
   ```bash
   kubectl delete -f argocd/applications/basic-application.yaml --ignore-not-found
   kubectl delete -f argocd/applications/helm-application.yaml --ignore-not-found
   kubectl delete -f argocd/applications/kustomize-application.yaml --ignore-not-found
   ```
   *(Also delete `kustomize-prod-application.yaml` if you created it in Part 4.)*

2. Remove the target namespaces:
   ```bash
   kubectl delete namespace grade-demo --ignore-not-found
   kubectl delete namespace grade-helm-demo --ignore-not-found
   ```

3. *(Optional)* Uninstall ArgoCD completely:
   ```bash
   kubectl delete -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
   kubectl delete namespace argocd
   ```
