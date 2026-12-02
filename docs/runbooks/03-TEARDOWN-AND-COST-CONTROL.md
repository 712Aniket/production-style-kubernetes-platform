> **Completed historical teardown — 28 November 2026.** The Project 3 resource group, AKS cluster and AKS-managed node resource group were removed and verified. Do not rerun the destroy procedure against the current subscription. This file records the procedure and evidence only.

# Runbook 03 — Teardown and Cost Control

## Purpose

Use this procedure when the non-production Project 3 environment is no longer required. The objective is to remove only the intended Project 3 resources, preserve source/evidence and verify the result.

**Warning:** Destroy operations are irreversible. Do not run a destroy command until the Azure subscription, Terraform workspace/backend, state and destroy plan have been reviewed.

## 1. Confirm target and ownership

```bash
az account show --query "{name:name,id:id,tenantId:tenantId}" -o table
terraform -chdir=terraform workspace show
terraform -chdir=terraform state list
```

Historical Project 3 resource names:
- Resource group: `rg-project3-aks`.
- AKS cluster: `aks-project3-platform`.
- AKS-managed node resource group: `MC_rg-project3-aks_aks-project3-platform_centralindia`.

A future Project 3 teardown must target only `rg-project3-aks` and the matching AKS-managed node resource group. Never target Project 1's live `rg-portfolio` resources. Project 2 monitoring infrastructure has already been decommissioned. Do not delete shared storage, identities, registries or any other resource group.

## 2. Prepare evidence and repository

Before teardown:
- Save required screenshots and test output.
- Record the latest Git commit and GitOps image SHA.
- Confirm documentation and source changes are pushed.
- Confirm no one else is using the environment.
- Preserve Terraform configuration and a protected backup of state if needed for audit.
- Keep state backups and plan files outside Git.

## 3. Review the Terraform destroy plan

Only use the reviewed Terraform configuration and the correct backend/workspace.

```bash
terraform -chdir=terraform plan -destroy -out=project3-destroy.tfplan
terraform -chdir=terraform show project3-destroy.tfplan
```

Inspect every resource in the plan. Confirm that only the intended Project 3 infrastructure is being destroyed. If a resource belongs to another project or is shared, stop and resolve ownership before applying.

For a controlled apply of the reviewed plan:

```bash
terraform -chdir=terraform apply project3-destroy.tfplan
```

Do not substitute a broad `az group delete` or a hand-written list of deletion commands unless the ownership and dependencies have been independently reviewed.

## 4. Verify the result

For the historical resource names:

```bash
az group exists --name rg-project3-aks

az aks list \
  --query "[?name=='aks-project3-platform'].{name:name,resourceGroup:resourceGroup}" \
  --output table

az group exists \
  --name MC_rg-project3-aks_aks-project3-platform_centralindia

terraform -chdir=terraform state list
```

Also inspect resources with the Project 3 tag, if the project tag was applied consistently:

```bash
az resource list \
  --tag Project=KubernetesPlatformEngineering \
  --query "[].{name:name,type:type,resourceGroup:resourceGroup}" \
  --output table
```

An empty tag query is useful evidence but does not prove that every resource was tagged or that the entire subscription is empty. Review Azure Resource Graph/portal and Cost Management as appropriate.

## 5. Historical Project 3 teardown record

The following result was recorded on 28 November 2026:
- Terraform destroy plan: 0 to add, 0 to change, 2 to destroy.
- Terraform apply: `Apply complete! Resources: 0 added, 0 changed, 2 destroyed.`
- `rg-project3-aks`: existence check returned `false`.
- AKS-managed node resource group: existence check returned `false`.
- AKS listing: no matching cluster.
- Terraform state list: empty.
- Query for `Project=KubernetesPlatformEngineering`: no matching resources returned.

This records the completed Project 3 teardown. It does not certify that all charges in the Azure subscription are zero.

## 6. Cost review

Even after an AKS cluster is stopped or deleted, review separately retained services and resources, including:
- Managed disks and snapshots.
- Public IP addresses and load balancer resources.
- Storage accounts and blob operations.
- Container registry storage and data transfer.
- Monitoring, metrics, logs, alerts and web tests.
- Shared resources owned by other projects.

Use Azure Cost Management by subscription, resource group, resource and service. Billing exports can lag actual usage. Confirm the billing period and resource identity before attributing a charge to Project 3.

## 7. What to preserve

Keep:
- GitHub repository and source.
- Dockerfile, Helm chart and Kubernetes manifests.
- GitHub Actions and GitOps workflow definitions.
- Test screenshots and validation records.
- Runbooks and project checkpoint.
- Protected Terraform state backup where required for audit.

Never publish Terraform state, plan files, secrets, kubeconfig, private keys or access tokens.

## 8. Historical completion checklist

- [x] Project 3 teardown plan reviewed and applied.
- [x] Project 3 resource group absent.
- [x] AKS cluster absent.
- [x] AKS-managed node resource group absent.
- [x] Terraform state empty after teardown.
- [x] Teardown date and result recorded.
- [ ] Final post-decommission billing review after Azure cost data refreshes.
