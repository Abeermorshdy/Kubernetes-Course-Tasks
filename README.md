# Kubernetes Course Tasks

**In this repository, you will find all tasks related to the Kubernetes course provided by the MLOps MENA community.**

---

## Task Session 1: Multi-Container Pods (Init Container & Sidecar)

Implemented a multi-container Pod that serves an Nginx "Hello" page with a continuously updating timestamp.

### Features

- Three-container Pod architecture.
- Init container that prints `done` and exits successfully.
- Nginx main container serving `index.html` on port 80.
- Sidecar container updating the timestamp every 5 seconds.
- Shared process namespace using `shareProcessNamespace: true`.
- No Kubernetes volumes; the sidecar updates Nginx files through `/proc/<pid>/root`.
- Three-node Minikube cluster.
- Init-container failure test using exit code 1.
- Recovery after restoring the successful init container.

### Architecture

```text
Browser / curl
     |
     v
NodePort Service
     |
     v
Pod: nginx-timestamp
     |
     |-- init-done
     |     prints "done"
     |     exits successfully
     |
     |-- nginx
     |     creates index.html
     |     serves page on port 80
     |
     |-- time-updater
           finds Nginx master PID
           updates index.html every 5 seconds
           through /proc/<nginx-pid>/root
```

### How to Deploy

```bash
minikube start -p task1 --driver=docker --nodes=3 --cpus=2 --memory=4096
kubectl config use-context task1
kubectl apply -f Task-1/nginx-timestamp-pod.yaml
kubectl apply -f Task-1/nginx-timestamp-service.yaml
```

### How to Test

Get the Service URL:

```bash
minikube service nginx-timestamp-svc --url -p task1
```

Test from WSL:

```bash
for i in {1..3}; do
  curl http://$(minikube ip -p task1):30080
  echo
  sleep 6
done
```

The timestamp should change approximately every five seconds.

### Init Container Failure Test

Change the init container command to:

```yaml
args:
  - echo "init failed"; exit 1
```

For a bare Pod, delete and reapply it:

```bash
kubectl delete pod nginx-timestamp
kubectl apply -f nginx-timestamp-pod.yaml
kubectl get pod nginx-timestamp -w
```

Expected status:

```text
Init:Error
Init:BackOff
Init:CrashLoopBackOff
```

Then restore:

```yaml
args:
  - echo "done"
```

Apply again:

```bash
kubectl delete pod nginx-timestamp
kubectl apply -f nginx-timestamp-pod.yaml
kubectl get pod nginx-timestamp -w
```

### Screenshots

- Pod running with `2/2` containers ready.
- Timestamp changing after browser refresh or repeated `curl`.
- `Init:CrashLoopBackOff` after intentionally failing the init container.
- Pod recovery after restoring the successful init command.
- Three-node Minikube cluster.

### Files

- [Pod manifest](./Task-1/nginx-timestamp-pod.yaml)
- [Service manifest](./Task-1/nginx-timestamp-service.yaml)
- [Task 1 README](./Task-1/README.md)

---

## Task Session 2: FastAPI + MySQL with ConfigMap, Secret & Ingress

Implemented a multi-tier guestbook application using FastAPI and MySQL on Kubernetes.

### Features

- FastAPI application deployed with 2 replicas.
- MySQL database with persistent storage.
- ConfigMap for non-sensitive application configuration.
- Secret for database credentials.
- PersistentVolume and PersistentVolumeClaim for MySQL data.
- Node affinity to pin MySQL storage to `minikube-m02`.
- NGINX Ingress Controller and Ingress resource for external access.
- Persistence verification by deleting and recreating the MySQL Pod.

### Architecture

```text
Browser / curl
     |
     v
NGINX Ingress Controller
     |
     v
webapp-api Service
     |
     v
FastAPI Deployment (2 replicas)
     |
     v
MySQL Service
     |
     v
MySQL Pod
     |
     v
PVC -> PV -> hostPath on minikube-m02
```

### How to Deploy

```bash
kubectl apply -f Task-2/k8s/00-namespace.yaml
kubectl apply -f Task-2/k8s/01-configmap.yaml
kubectl apply -f Task-2/k8s/02-secret.yaml
kubectl apply -f Task-2/k8s/03-mysql-pv.yaml
kubectl apply -f Task-2/k8s/04-mysql-pvc.yaml
kubectl apply -f Task-2/k8s/05-mysql-deployment.yaml
kubectl apply -f Task-2/k8s/06-mysql-service.yaml
kubectl apply -f Task-2/k8s/07-webapp-deployment.yaml
kubectl apply -f Task-2/k8s/08-webapp-service.yaml
kubectl apply -f Task-2/k8s/09-ingress.yaml
```

### How to Test

```bash
curl http://127.0.0.1/api/info
curl http://127.0.0.1/api/messages
```

Create a message:

```bash
curl -X POST http://127.0.0.1/api/messages \
  -H "Content-Type: application/json" \
  -d '{"name":"Abeer","message":"Hello Kubernetes"}'
```

### Persistence Test

Delete the MySQL Pod:

```bash
kubectl delete pod -l app=mysql -n task2
```

Then verify that previously submitted messages remain available:

```bash
curl http://127.0.0.1/api/messages
```

### Screenshots

- Ingress access to `/api/info`.
- Ingress access to `/api/messages`.
- Bound PV and PVC.
- MySQL Pod deletion and replacement.
- Messages preserved after MySQL Pod restart.

---

## Task Session 5: Health Checks, Zero-Downtime Releases & GitOps with Argo CD

### Overview

Task 5 focuses on improving application reliability, availability, and deployment automation using Kubernetes health probes, rolling updates, graceful shutdown, PodDisruptionBudgets, and GitOps.

The task builds on the Kubernetes infrastructure and Helm deployment created in the previous sessions.

### Features

- Startup, liveness, and readiness probes.
- Rolling update strategy for application releases.
- Graceful shutdown to allow ongoing requests to finish.
- PodDisruptionBudget to protect API availability.
- Node maintenance using `kubectl drain` and `kubectl uncordon`.
- Helm-based application deployment.
- GitOps workflow using Argo CD.
- Automated synchronization from Git.
- Self-healing to restore the desired Kubernetes state.
- Git-based rollback and release recovery.

### Architecture

```text
                 GitHub
                   |
                   v
          GitOps Repository
          (webapp-gitops)
                   |
                   v
                Argo CD
                   |
          Automated Sync
           + Self-Heal
                   |
                   v
             Kubernetes
            webapp-stack
                   |
          Helm Chart Release
                   |
        +----------+----------+
        |                     |
        v                     v
   webapp-api             MySQL
   Deployment           Deployments
   (2 replicas)          (Primary +
        |                Read Replicas)
        v                     |
   API Service                v
        |                Persistent
        v                 Storage
      Ingress
```

### 1. Health Checks

Kubernetes probes are used to monitor container health and application availability.

- **Startup Probe:** Determines whether the application has completed its startup process.
- **Liveness Probe:** Detects an unhealthy container and allows Kubernetes to restart it.
- **Readiness Probe:** Determines whether a Pod is ready to receive application traffic.

These probes help prevent traffic from reaching application Pods that are not ready.

### 2. Zero-Downtime Rolling Updates

The API deployment uses Kubernetes rolling updates to gradually replace old Pods with new ones.

The Task 5 API image is:

```text
webapp-api:task5
```

The MySQL image remains:

```text
webapp-mysql:task3
```

The rolling update strategy helps maintain application availability while deploying a new version.

Graceful shutdown allows the application to handle termination more safely by giving ongoing requests time to finish.

### 3. PodDisruptionBudget (PDB)

A PodDisruptionBudget is configured for the API deployment to protect application availability during voluntary disruptions.

Configuration:

- API replicas: 2.
- Minimum available Pods: 1.
- Maximum unavailable Pods: 1.

Check the PDB:

```bash
kubectl get pdb webapp-api -n webapp-stack
```

Example output:

```text
NAME         MIN AVAILABLE   MAX UNAVAILABLE   ALLOWED DISRUPTIONS
webapp-api   1               N/A               1
```

`ALLOWED DISRUPTIONS: 1` means Kubernetes can voluntarily disrupt one API Pod while maintaining at least one available replica.

### 4. Node Maintenance: Drain and Uncordon

Node maintenance is tested by draining a selected node and allowing Kubernetes to reschedule eligible Pods onto other available nodes.

Check Pods and their assigned nodes:

```bash
kubectl get pods -n webapp-stack -o wide
```

Check the available nodes:

```bash
kubectl get nodes
```

Drain a selected node:

```bash
kubectl drain <node-name> --ignore-daemonsets --delete-emptydir-data
```

Verify API Pod placement:

```bash
kubectl get pods -n webapp-stack -l app=webapp-api -o wide
```

Return the node to service:

```bash
kubectl uncordon <node-name>
```

The PodDisruptionBudget helps prevent voluntary eviction from reducing the number of available API replicas below the configured minimum.

### 5. GitOps Repository and Argo CD

The application deployment is managed through a separate GitOps repository.

**GitHub Repository:**

https://github.com/Abeermorshdy/webapp-gitops

Argo CD Application configuration:

| Setting          | Value                                  |
| ---------------- | -------------------------------------- |
| Application      | `webapp`                             |
| Namespace        | `argocd`                             |
| Target Namespace | `webapp-stack`                       |
| Git Branch       | `main`                               |
| Helm Chart Path  | `charts/webapp-stack`                |
| Values File      | `../../environments/dev/values.yaml` |
| Repository       | `webapp-gitops`                      |

The Helm chart is used as the deployment source, allowing Kubernetes resources to be managed through Git.

### 6. Automated Sync and Self-Healing

Argo CD automated synchronization is enabled with:

- **Auto-Sync:** Automatically applies changes committed to the GitOps repository.
- **Prune:** Removes resources that are no longer defined in Git.
- **Self-Heal:** Reconciles manual changes in the Kubernetes cluster with the desired state stored in Git.

Self-healing can be tested by manually scaling the API deployment:

```bash
kubectl scale deployment webapp-api -n webapp-stack --replicas=5
```

Watch the deployment:

```bash
kubectl get deployment webapp-api -n webapp-stack -w
```

Since the desired replica count is maintained in Git, Argo CD detects the manual change and restores the configured replica count of 2.

### 7. Git-Based Rollback

Git history is used to roll back a release by reverting the commit that introduced it.

Revert the latest release commit:

```bash
git revert --no-edit HEAD
git push
```

Refresh the Argo CD application:

```bash
kubectl annotate application webapp -n argocd \
  argocd.argoproj.io/refresh=normal --overwrite
```

Verify the application version:

```bash
curl -s http://localhost:8080/api/info
```

The previous release should report:

```json
{
  "version": "task3"
}
```

To restore the Task 5 release, revert the rollback commit:

```bash
git revert --no-edit HEAD
git push
```

Refresh Argo CD again:

```bash
kubectl annotate application webapp -n argocd \
  argocd.argoproj.io/refresh=normal --overwrite
```

This demonstrates how Git history can be used to manage application releases and restore previous versions.

### 8. Verification Commands

Check the Kubernetes environment:

```bash
# Check all Pods
kubectl get pods -n webapp-stack -o wide

# Check Deployments
kubectl get deployments -n webapp-stack

# Check Services
kubectl get services -n webapp-stack

# Check PodDisruptionBudget
kubectl get pdb -n webapp-stack

# Check Kubernetes nodes
kubectl get nodes

# Check Argo CD Application
kubectl get application webapp -n argocd

# Inspect Argo CD Application details
kubectl describe application webapp -n argocd

# Check deployed API image
kubectl get deployment webapp-api -n webapp-stack \
  -o=jsonpath='{.spec.template.spec.containers[0].image}'

# Check application version
curl -s http://localhost:8080/api/info
```

### Screenshots

- API Pods running with health probes configured.
- Rolling update showing old and new ReplicaSets.
- API Pods available during an application update.
- PodDisruptionBudget showing minimum available replicas and allowed disruptions.
- API Pods rescheduled after draining a node.
- Argo CD Application showing synchronization status.
- Self-healing test restoring the API replica count from 5 to 2.
- Git rollback showing the previous application version.



Task 5 introduces production-oriented Kubernetes practices:

- Improved application health monitoring.
- Safer application deployment through rolling updates.
- Graceful application termination.
- Availability protection during node maintenance.
- GitOps deployment management using Helm and Argo CD.
- Automated synchronization and self-healing.
- Version rollback and release recovery through Git.

These practices make Kubernetes applications more reliable, maintainable, and easier to manage.
