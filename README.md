# CNPG Backup & Recovery - Local Testing Repository

This repository contains resources for testing CloudNativePG backup and recovery procedures in a local k3d cluster environment.

## Purpose

Test the GitOps-based disaster recovery workflow for CloudNativePG clusters without affecting production systems.

## Components

### 1. SETUP.md
Complete local testing setup guide including:
- ArgoCD installation
- CNPG operator installation
- Barman-cloud plugin setup
- MinIO for backup storage
- Namespace and secrets configuration

### 2. Restore Manifests
- `lightbridge-main-db-restore.yaml` - Recovery manifest for main database
- `lightbridge-usage-db-restore.yaml` - Recovery manifest for usage database

## Quick Start (Local Testing)

### Prerequisites
- k3d cluster running
- kubectl configured
- Helm 3 installed

### Setup Steps

1. **Install Infrastructure:**
   ```bash
   # Install ArgoCD
   kubectl create namespace argocd
   kubectl apply -n argocd -f https://raw.githubusercontent.com/argoproj/argo-cd/stable/manifests/install.yaml
   
   # Install CNPG operator
   kubectl create namespace cnpg-system
   helm repo add cloudnative-pg https://cloudnative-pg.github.io/charts
   helm install cnpg cloudnative-pg/cloudnative-pg -n cnpg-system
   
   # Install cert-manager (for barman-cloud plugin)
   helm repo add jetstack https://charts.jetstack.io
   kubectl create namespace cert-manager
   helm install cert-manager jetstack/cert-manager -n cert-manager --set installCRDs=true
   
   # Install Barman-cloud plugin
   helm install barman-plugin cloudnative-pg/plugin-barman-cloud -n cnpg-system
   
   # Install MinIO
   kubectl create namespace minio
   helm repo add bitnami https://charts.bitnami.com/bitnami
   helm install minio bitnami/minio -n minio --set persistence.size=1Gi --set defaultBucket.enabled=true --set defaultBucket.name=ai-ops-backups
   ```

2. **Configure Secrets:**
   ```bash
   # Create converse namespace
   kubectl create namespace converse
   
   # Create S3 credentials secret
   kubectl apply -f - <<EOF
   apiVersion: v1
   kind: Secret
   metadata:
     name: lightbridge-cnpg-s3
     namespace: converse
   type: Opaque
   data:
     s3_access_key_id: <base64-encoded-access-key>
     s3_secret_access_key: <base64-encoded-secret-key>
     s3_region_name: dXMtZWFzdC0x
   EOF
   ```

3. **Deploy ObjectStore:**
   ```bash
   kubectl apply -f - <<EOF
   apiVersion: barmancloud.cnpg.io/v1
   kind: ObjectStore
   metadata:
     name: lightbridge-barman-store
     namespace: converse
   spec:
     configuration:
       destinationPath: s3://ai-ops-backups/lightbridge-cnpg-backups/
       endpointURL: http://minio.minio.svc.cluster.local:9000
       s3Credentials:
         accessKeyId:
           name: lightbridge-cnpg-s3
           key: s3_access_key_id
         secretAccessKey:
           name: lightbridge-cnpg-s3
           key: s3_secret_access_key
   EOF
   ```

4. **Create Alias Services:**
   ```bash
   kubectl apply -f - <<EOF
   apiVersion: v1
   kind: Service
   metadata:
     name: lightbridge-main-db-primary
     namespace: converse
   spec:
     type: ClusterIP
     ports:
       - port: 5432
         targetPort: 5432
         name: postgres
     selector:
       cnpg.io/cluster: lightbridge-main-db
       cnpg.io/instanceRole: primary
   ---
   apiVersion: v1
   kind: Service
   metadata:
     name: lightbridge-usage-db-primary
     namespace: converse
   spec:
     type: ClusterIP
     ports:
       - port: 5432
         targetPort: 5432
         name: postgres
     selector:
       cnpg.io/cluster: lightbridge-usage-db
       cnpg.io/instanceRole: primary
   EOF
   ```

5. **Deploy Test Clusters:**
   ```bash
   # Main DB
   kubectl apply -f - <<EOF
   apiVersion: postgresql.cnpg.io/v1
   kind: Cluster
   metadata:
     name: lightbridge-main-db
     namespace: converse
   spec:
     instances: 1
     imageName: ghcr.io/cloudnative-pg/postgresql:18.1-system-trixie
     storage:
       storageClass: local-path
       size: 1Gi
     postgresUID: 26
     postgresGID: 26
   EOF
   
   # Usage DB
   kubectl apply -f - <<EOF
   apiVersion: postgresql.cnpg.io/v1
   kind: Cluster
   metadata:
     name: lightbridge-usage-db
     namespace: converse
   spec:
     instances: 1
     imageName: ghcr.io/cloudnative-pg/postgresql:18.1-system-trixie
     storage:
       storageClass: local-path
       size: 1Gi
     postgresUID: 26
     postgresGID: 26
   EOF
   ```

## Testing Recovery Flow

See SETUP.md for complete recovery testing procedure.

### Quick Recovery Test:

1. **Simulate failure:**
   ```bash
   kubectl delete clusters.postgresql.cnpg.io lightbridge-main-db lightbridge-usage-db -n converse
   ```

2. **Deploy restore clusters (Phase 1):**
   ```bash
   kubectl apply -f lightbridge-main-db-restore.yaml
   kubectl apply -f lightbridge-usage-db-restore.yaml
   ```

3. **Wait for recovery:**
   ```bash
   kubectl get clusters.postgresql.cnpg.io -n converse -w
   ```

4. **Validate data:**
   ```bash
   kubectl exec -it lightbridge-main-db-restore-1 -n converse -- psql -U postgres -c "SELECT 1;"
   ```

5. **Enable WAL archiving (Phase 2):**
   - Uncomment plugins section in restore manifests
   - Apply changes

6. **Switch traffic:**
   - Update alias service selectors to point to restore clusters

## Storage Notes

- Uses `local-path` storage class for k3d local testing
- For production, use appropriate storage class (e.g., `linode-block-storage`)

## Cleanup

```bash
kubectl delete cluster lightbridge-main-db lightbridge-main-db-restore -n converse
kubectl delete cluster lightbridge-usage-db lightbridge-usage-db-restore -n converse
kubectl delete objectstore lightbridge-barman-store -n converse
kubectl delete svc lightbridge-main-db-primary lightbridge-usage-db-primary -n converse
```