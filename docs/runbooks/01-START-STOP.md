# Runbook 01 — Start, Connect to and Stop Project 3

## Purpose

Use this runbook for the normal start-of-work and end-of-work lifecycle when a Project 3 AKS cluster exists.

**Current status:** The original cluster `aks-project3-platform` was deleted, not merely stopped. The commands below cannot restore that deleted cluster. Follow [Runbook 00 — Rebuild and install](00-REBUILD-AND-INSTALL.md) to recreate it first.

## 1. Understand the difference: stopped versus deleted

- **Stopped AKS cluster:** Azure retains cluster state. `az aks start` can start it again, subject to AKS support/availability constraints.
- **Deleted AKS cluster:** The cluster resource and control plane no longer exist. `az aks start` cannot recreate it. Reprovision using reviewed Terraform source.

Microsoft documents that AKS stop/start is supported for VM Scale Set-backed clusters, preserves cluster state for up to 12 months, and deletes standalone Pods during stop. Review the current [AKS stop/start limitations](https://learn.microsoft.com/azure/aks/start-stop-cluster) before use.

## 2. Confirm subscription and cluster existence

```bash
az account show --query "{name:name,id:id,tenantId:tenantId}" -o table

az aks show \
  --resource-group rg-project3-aks \
  --name aks-project3-platform \
  --query "{name:name,powerState:powerState.code,provisioningState:provisioningState}" \
  --output table
```

If `az aks show` reports that the resource cannot be found, stop here. The cluster must be rebuilt; do not try `az aks start`.

## 3. Start a stopped cluster

Only run this when `powerState` is `Stopped` and you have confirmed the target subscription and cluster:

```bash
az aks start \
  --resource-group rg-project3-aks \
  --name aks-project3-platform
```

Wait for the operation to complete, then verify:

```bash
az aks show \
  --resource-group rg-project3-aks \
  --name aks-project3-platform \
  --query "{powerState:powerState.code,provisioningState:provisioningState}" \
  --output table
```

Expected: power state `Running` and provisioning state `Succeeded`.

Microsoft advises allowing approximately 15–30 minutes after stopping before attempting to start the cluster again. A stopped cluster releases capacity; capacity constraints in the Azure region can affect restart availability. See the official documentation linked above.

## 4. Connect kubectl

```bash
az aks get-credentials \
  --resource-group rg-project3-aks \
  --name aks-project3-platform

kubelogin convert-kubeconfig -l azurecli

kubectl config current-context
kubectl get nodes -o wide
kubectl get namespaces
```

Expected: the selected context is the intended AKS cluster and worker node(s) are `Ready`.

## 5. Check application and platform health

```bash
kubectl get application portfolio-frontend -n argocd

kubectl get deployment portfolio-frontend -n portfolio
kubectl get pods -n portfolio -o wide
kubectl get service portfolio-frontend -n portfolio
kubectl get hpa -n portfolio

kubectl rollout status deployment/portfolio-frontend -n portfolio
```

Healthy-state expectations recorded during the project:
- Argo CD Application: `Synced` and `Healthy`.
- Deployment: expected replicas available.
- Application Pods: `Running` and `Ready`.
- HPA: minimum 2 and maximum 5 replicas, 60% CPU target.
- Frontend: HTTP health check returns 200.

If these expectations are not met, use [Runbook 02 — Operations and troubleshooting](02-OPERATIONS-AND-TROUBLESHOOTING.md).

## 6. Verify monitoring

The original monitoring namespace was `monitoring`.

```bash
kubectl get pods -n monitoring
kubectl get services -n monitoring
```

Use the configured Grafana access method from the actual deployment configuration. Do not expose Grafana publicly or invent default credentials. Confirm dashboards have fresh data before treating the monitoring system as healthy.

## 7. Stop AKS when finished

Stopping AKS is appropriate when the environment will be used again soon and the cluster's state should be retained. It stops the control plane and agent nodes, reducing associated compute costs; it is not equivalent to deleting every separately retained Azure resource.

Before stopping:
- Finish tests and save evidence.
- Confirm no one else is using the environment.
- Ensure important work is committed to Git.
- Ensure no critical Job or standalone Pod must survive the stop.
- Confirm this is the Project 3 cluster.

Stop:

```bash
az aks stop \
  --resource-group rg-project3-aks \
  --name aks-project3-platform
```

Verify:

```bash
az aks show \
  --resource-group rg-project3-aks \
  --name aks-project3-platform \
  --query "{powerState:powerState.code,provisioningState:provisioningState}" \
  --output table
```

Expected: power state `Stopped` and provisioning state `Succeeded`.

## 8. Important lifecycle and cost notes

- Stop/start is not a substitute for teardown when the project is finished for an extended period.
- The feature is supported only for VM Scale Set-backed clusters and has other limitations. Review Microsoft's current documentation before relying on it.
- Standalone Pods are deleted during stop; controller-managed workloads are restored from stored cluster state.
- A stopped cluster's state is preserved for up to 12 months under the current AKS documentation.
- Separately retained disks, snapshots, public IPs, registries, monitoring, logs and other resources may continue to incur charges. Review Cost Management.
- Because the historical Project 3 cluster was deleted, only a fresh installation can make it available again.

Reference: [Microsoft Learn — Stop and start an AKS cluster](https://learn.microsoft.com/azure/aks/start-stop-cluster).
