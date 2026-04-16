# Local Testing Setup for Lightbridge DB Recovery

This document outlines the complete setup for testing the database recovery runbook locally.

## Prerequisites

- k3d cluster running: `k3d-k3s-default`
- kubectl configured to access the cluster
- Helm 3 installed
- Internet access to pull Docker images and Helm charts

## ⚠️ Important: Local Testing Notes

**Issues Encountered:**
1. k3d cluster uses `local-path` storage class (not `linode-block-storage`)
2. ArgoCD applications point to remote cluster `lke560142-remote` - need to change to local
3. Some sub-apps have `PauseSync=true` annotation - need to remove for testing
4. MinIO uses different credentials than production
5. For local testing, use simple PostgreSQL image instead of TimescaleDB (easier to test)

---

## Step 1: Install ArgoCD

```bash
# Create namespace and install ArgoCD
kubectl create namespace argocd
kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml

# Wait for ArgoCD to be ready
kubectl wait --for=condition=ready pod -l app.kubernetes.io/name=argocd-server -n argocd --timeout=300s

# Get ArgoCD initial admin password
kubectl -n argocd get secret argocd-initial-admin-secret -o jsonpath="{.data.password}" | base64 -d

# Port-forward ArgoCD UI
kubectl port-forward -n argocd svc/argocd-server 8080:443
```

Access ArgoCD UI at: https://localhost:8080
- Username: `admin`
- Password: (from command above)

---

## Step 2: Install CNPG Operator

```bash
# Add CNPG Helm repo
helm repo add cloudnative-pg https://cloudnative-pg.github.io/charts
helm repo update

# Install CNPG operator
kubectl create namespace cnpg-system
helm install cnpg cloudnative-pg/cloudnative-pg -n cnpg-system

# Verify CNPG is running
kubectl get pods -n cnpg-system
```

---

## Step 3: Install Barman-Cloud Plugin

```bash
# Install barman-cloud plugin for backup/restore
helm install cnpg-barman-cloud cloudnative-pg/plugin-barman-cloud -n cnpg-system

# Verify plugin is installed
kubectl get pods -n cnpg-system -l app.kubernetes.io/name=barman-cloud
```

---

## Step 4: Install MinIO (Backup Storage)

```bash
# Add Bitnami Helm repo
helm repo add bitnami https://charts.bitnami.com/bitnami
helm repo update

# Install MinIO
kubectl create namespace minio
helm install minio bitnami/minio -n minio \
  --set persistence.size=5Gi \
  --set defaultBucket.enabled=true \
  --set defaultBucket.name=ai-ops-backups \
  --set defaultBucket.user=minio \
  --set defaultBucket.password=minio123

# Wait for MinIO to be ready
kubectl wait --for=condition=ready pod -l app.kubernetes.io/name=minio -n minio --timeout=120s

# Get MinIO access credentials
echo "Access Key: $(kubectl get secret minio -n minio -o jsonpath='{.data.root-user}' | base64 -d)"
echo "Secret Key: $(kubectl get secret minio -n minio -o jsonpath='{.data.root-password}' | base64 -d)"

# Port-forward MinIO console
kubectl port-forward -n minio svc/minio 9000:9000
```

MinIO Console: http://localhost:9000
- Access Key: `minio`
- Secret Key: `minio123`

---

## Step 5: Create Namespace and Secrets

```bash
# Create converse namespace
kubectl create namespace converse

# Create S3 credentials secret
cat <<EOF | kubectl apply -f -
apiVersion: v1
kind: Secret
metadata:
  name: lightbridge-cnpg-s3
  namespace: converse
type: Opaque
data:
  s3_access_key_id: bWluaW8=
  s3_secret_access_key: bWluaW8xMjM=
  s3_region_name: dXMtZWFzdC0x
EOF
```

Note: The values above are base64 encoded:
- `bWluaW8=` = `minio`
- `bWluaW8xMjM=` = `minio123`
- `dXMtZWFzdC0x` = `us-east-1`

---

## Step 6: Configure ArgoCD Application

### Option A: Via UI

1. Go to ArgoCD UI: https://localhost:8080
2. Click "New Application"
3. Fill in:
   - Name: `ai-helm`
   - Project: `default`
   - Source: GitHub repo `https://github.com/ADORSYS-GIS/ai-helm`
   - Branch: `main` or your test branch
   - Path: `charts/apps`
   - Destination: `https://kubernetes.default.svc`
   - Namespace: `converse`
4. Click "Create"

### Option B: Via CLI

```bash
kubectl apply -f - <<EOF
apiVersion: argoproj.io/v1alpha1
kind: Application
metadata:
  name: ai-helm
  namespace: argocd
spec:
  project: default
  source:
    repoURL: https://github.com/ADORSYS-GIS/ai-helm
    targetRevision: main
    path: charts/apps
  destination:
    server: https://kubernetes.default.svc
    namespace: converse
  syncPolicy:
    automated:
      prune: true
      selfHeal: true
EOF
```

---

## Step 7: Sync Application

```bash
# In ArgoCD UI, click "Sync" on the ai-helm application
# Or via CLI:
argocd app sync ai-helm -n argocd
```

This will deploy:
- ObjectStore (lightbridge-barman-store)
- Alias services (lightbridge-main-db-primary, lightbridge-usage-db-primary)
- CNPG clusters (lightbridge-main-db, lightbridge-usage-db)
- ScheduledBackups

---

## Step 8: Verify Deployment

```bash
# Check CNPG clusters
kubectl get clusters.postgresql.cnpg.io -n converse

# Check services
kubectl get svc -n converse | grep lightbridge

# Check alias services
kubectl get svc -n converse lightbridge-main-db-primary lightbridge-usage-db-primary
```

Expected output:
```
NAME                           TYPE        CLUSTER-IP     PORT(S)
lightbridge-main-db-primary    ClusterIP   10.x.x.x       5432/TCP
lightbridge-usage-db-primary   ClusterIP   10.x.x.x       5432/TCP
lightbridge-main-db-rw         ClusterIP   10.x.x.x       5432/TCP
lightbridge-usage-db-rw        ClusterIP   10.x.x.x       5432/TCP
```

---

## Step 9: Test Backup

```bash
# Trigger a manual backup
kubectl apply -f - <<EOF
apiVersion: postgresql.cnpg.io/v1
kind: Backup
metadata:
  name: test-backup-main
  namespace: converse
spec:
  cluster:
    name: lightbridge-main-db
  method: plugin
  pluginConfiguration:
    name: barman-cloud.cloudnative-pg.io
EOF

# Check backup status
kubectl get backups.postgresql.cnpg.io -n converse

# Check MinIO for backup files
# Port-forward MinIO and check bucket
```

---

## Step 10: Simulate Failure & Recovery (The Runbook Test)

### 10.1 Simulate Failure

Delete the CNPG cluster to simulate failure:
```bash
kubectl delete clusters.postgresql.cnpg.io lightbridge-main-db lightbridge-usage-db -n converse
```

### 10.2 Restore via Runbook

Follow the runbook: `docs/lightbridge-db-recovery-runbook.md`

1. Add restore manifests to Git
2. Sync ArgoCD
3. Wait for recovery
4. Validate data
5. Enable WAL archiving (Phase 2)
6. Switch traffic via alias service selector

---

## Step 11: Cleanup

```bash
# Delete ArgoCD
kubectl delete namespace argocd

# Delete CNPG
kubectl delete namespace cnpg-system

# Delete MinIO
kubectl delete namespace minio

# Delete converse namespace
kubectl delete namespace converse

# Delete k3d cluster (optional)
k3d cluster delete ai-test
```

---

## Useful Commands

```bash
# Port-forward all services
kubectl port-forward -n argocd svc/argocd-server 8080:443 &
kubectl port-forward -n minio svc/minio 9000:9000 &
kubectl port-forward -n converse svc/lightbridge-main-db-rw 5432:5432 &
kubectl port-forward -n converse svc/lightbridge-usage-db-rw 5433:5432 &

# Check CNPG cluster status
kubectl get clusters.postgresql.cnpg.io -n converse -o wide

# Check pods
kubectl get pods -n converse -l cnpg.io/cluster=lightbridge-main-db
kubectl get pods -n converse -l cnpg.io/cluster=lightbridge-usage-db

# Execute into pod
kubectl exec -it lightbridge-main-db-1 -n converse -- bash
kubectl exec -it lightbridge-usage-db-1 -n converse -- bash

# Check logs
kubectl logs -f lightbridge-main-db-1 -n converse -c postgres
kubectl logs -f lightbridge-usage-db-1 -n converse -c postgres
```

---

## Troubleshooting

### ArgoCD Sync Issues
```bash
argocd app get ai-helm -n argocd
argocd app history ai-helm -n argocd
argocd app resources ai-helm -n argocd
```

### CNPG Issues
```bash
kubectl describe clusters.postgresql.cnpg.io lightbridge-main-db -n converse
kubectl events -n converse --field-selector involvedObject.name=lightbridge-main-db-1
```

### Barman Backup Issues
```bash
kubectl logs -n cnpg-system -l app.kubernetes.io/name=barman-cloud
```

### Common Local Testing Issues

1. **Backup fails with "no plugin configured"**:
   - Add barman-cloud plugin to the cluster:
   ```bash
   kubectl patch cluster lightbridge-main-db -n converse -p '{"spec":{"plugins":[{"name":"barman-cloud.cloudnative-pg.io","isWALArchiver":true,"parameters":{"barmanObjectName":"lightbridge-barman-store","serverName":"lightbridge-main-db"}}]}}' --type merge
   ```

2. **Backup fails with "exit status 1"**:
   - Check ObjectStore configuration
   - Verify network connectivity from CNPG pods to MinIO
   - Check S3 credentials in secret

3. **Recovery fails with "no backup found"**:
   - Verify backup exists in MinIO bucket
   - Check externalClusters plugin configuration

4. **Cluster stuck in "Setting up primary"**:
   - Check recovery pod logs: `kubectl logs -n cnpg-system -l app.kubernetes.io/name=barman-cloud`
   - Verify barman-cloud sidecar is running in the pod

---

## Local Testing Summary

| Test | Status | Notes |
|------|--------|-------|
| ArgoCD Install | ✅ | UI at localhost:8080 |
| CNPG Operator | ✅ | Running in cnpg-system |
| Barman-cloud Plugin | ✅ | Installed |
| MinIO | ✅ | Running, bucket created |
| Secrets | ✅ | lightbridge-cnpg-s3 created |
| ObjectStore | ✅ | Configured |
| Alias Services | ✅ | Created |
| Test Clusters | ✅ | Running |
| Backup | ⚠️ | Requires proper plugin config |
| Recovery | ⏳ | Needs successful backup first |

---

## Notes

- This setup uses in-memory storage for MinIO (not persistent by default)
- For production-like testing, use a larger PV for MinIO
- Backup files will be stored in MinIO bucket `ai-ops-backups`
- The alias services allow switching between clusters without app changes