# Lua Health Check - Crossplane + AWS LBC on EKS with Argo CD

This folder contains manifests to deploy Crossplane (with IAM & EKS family providers) and the AWS Load Balancer Controller via Argo CD, with custom Lua health checks ensuring sync waves work correctly for Crossplane resources.

## Structure

```
lua-health-check/
├── Taskfile.yaml                          # Task runner for IAM roles, kubectl applies
├── cluster-secret.yaml                    # Argo CD cluster secret (EKS capability format)
├── argocd-cm.yaml                         # Argo CD ConfigMap with Lua health checks
├── applications/
│   ├── crossplane.yaml                    # Argo CD App: Crossplane Helm chart (wave 1)
│   ├── crossplane-providers.yaml          # Argo CD App: Providers + configs (wave 2)
│   └── aws-load-balancer-controller.yaml  # Argo CD App: AWS LBC (wave 3)
└── charts/
    ├── crossplane/                        # Custom chart: providers, DRCs, ProviderConfig
    │   ├── Chart.yaml
    │   ├── values.yaml
    │   └── templates/
    │       ├── namespace.yaml                     (wave -5)
    │       ├── deployment-runtime-config-iam.yaml (wave 1)
    │       ├── deployment-runtime-config-eks.yaml (wave 1)
    │       ├── provider-iam.yaml                  (wave 2)
    │       ├── provider-eks.yaml                  (wave 2)
    │       └── provider-config.yaml               (wave 3)
    └── aws-lbc/                           # Custom chart: Pod Identity + LBC subchart
        ├── Chart.yaml
        ├── values.yaml
        └── templates/
            └── pod-identity-association.yaml      (wave -1)
```

## Sync Wave Strategy

The Lua health checks ensure Argo CD waits for Crossplane resources to be truly ready before proceeding:

1. **Wave -5**: Namespace creation
2. **Wave 1 (App)**: Crossplane Helm install via Argo CD Application
3. **Wave 1 (Chart)**: DeploymentRuntimeConfigs (no status, marked Healthy by Lua)
4. **Wave 2 (App)**: Crossplane providers Application
5. **Wave 2 (Chart)**: Provider installs (Lua waits for `Ready=True`)
6. **Wave 3 (Chart)**: ProviderConfig (Lua waits for proper status)
7. **Wave 3 (App)**: AWS LBC Application
8. **Wave -1 (LBC chart)**: Pod Identity Association via Crossplane (Lua waits for `Ready=True`)
9. **Wave 0 (LBC chart)**: AWS Load Balancer Controller deployment

Without the Lua health checks, Argo CD would mark Providers and managed resources as Healthy immediately (since they have no standard Kubernetes conditions), causing downstream resources to deploy before providers are actually ready.

## Usage

```bash
cd lua-health-check

# 1. Create IAM roles and Pod Identity associations
task create-iam-roles

# 2. Apply cluster secret and Argo CD ConfigMap
task apply-cluster-secret
task apply-argocd-cm

# 3. Apply Argo CD Applications
task apply-applications

# Or run everything:
task
```

## Cleanup

```bash
task cleanup-iam-roles
kubectl delete -f applications/
kubectl delete -f cluster-secret.yaml
```

## Prerequisites

- AWS CLI configured with appropriate permissions
- `kubectl` connected to the hub cluster
- Argo CD installed with EKS capability
- [Task](https://taskfile.dev) installed
