# Runbook 00 — Rebuild and Install Project 3

## Purpose

Use this procedure when preparing a workstation and recreating the Project 3 platform after the original Azure resources have been deleted.

This is a controlled rebuild procedure, not a one-command installer. The original environment has been decommissioned, and the last recorded GitHub publication did not include the Terraform `.tf` source files. **Do not proceed to Terraform apply until the reviewed infrastructure source and required bootstrap configuration have been recovered or deliberately added to the repository.**

## Terraform adoption requirements

The previous environment is deleted. Follow the incremental approach: first codify the already-working setup when resources exist, import project-owned resources where appropriate, and add new capabilities to Terraform and Git as the project evolves. Do not rebuild working components unnecessarily.

The local generated import snapshot is not approved for deployment and contains old AKS/resource-group settings. The local state backup contains sensitive fields. Keep the entire local `terraform/` directory outside Git. A future deploy/validate/destroy workflow must use protected remote state, locking, backups, subscription/ownership checks and a destroy scope limited to the exact Project 3 resource groups. No such one-command lifecycle is claimed as currently ready.

## 1. Pre-flight checklist

You need:
- Git.
- Azure CLI.
- Terraform CLI and the AzureRM provider required by the project's Terraform source.
- Docker Engine or Docker Desktop with a working CLI.
- kubectl.
- Helm.
- kubelogin.
- Access to the GitHub repository and permission to push changes if using its workflows.
- Azure permissions to create the required resource group and AKS resources.
- Permission to use the GitHub Actions OIDC identity and Azure role assignments, if recreating CI-to-Azure authentication.

Check tools:

```bash
git --version
az version
terraform version
docker version
kubectl version --client
helm version
kubelogin --version
```

A missing tool must be installed using its official installation documentation. Do not copy binaries or credentials from an old machine without checking their origin.

## 2. Clone and inspect the repository

```bash
git clone https://github.com/712Aniket/production-style-kubernetes-platform.git
cd production-style-kubernetes-platform

git status --short
git log -1 --oneline
find . -maxdepth 4 -type f | sort
git ls-files
```

Review the workflow files, Helm chart, Kubernetes manifests, Dockerfile and scripts before making changes.

### Critical Terraform source check

```bash
find terraform -maxdepth 3 -type f \
  \( -name '*.tf' -o -name '*.tfvars.example' \) -print 2>/dev/null

git ls-files 'terraform/*.tf' 'terraform/**/*.tf'
```

If no reviewed `.tf` configuration is present, **STOP**. Recover the original reviewed Terraform source or create and peer-review a new configuration before provisioning. The repository's historical documentation alone is not a substitute for the missing source configuration.

Do not restore the pre-destroy Terraform state backup as the state for a new deployment. That backup is an audit/recovery artifact representing the prior environment before destroy; preserve it securely and do not commit it.

## 3. Authenticate to Azure and select the subscription

```bash
az login
az account list --output table
```

Set the intended subscription explicitly:

```bash
export AZURE_SUBSCRIPTION_ID="<your-subscription-id>"
az account set --subscription "$AZURE_SUBSCRIPTION_ID"

az account show \
  --query "{name:name,id:id,tenantId:tenantId,state:state}" \
  --output table
```

Verify the displayed subscription and tenant before continuing. Do not paste secrets or access tokens into shell history or documentation.

## 4. Review Terraform before provisioning

Only continue if the actual Terraform configuration has been recovered and reviewed.

```bash
terraform -chdir=terraform fmt -check -recursive
terraform -chdir=terraform init
terraform -chdir=terraform validate
terraform -chdir=terraform plan -out=project3.tfplan
terraform -chdir=terraform show project3.tfplan
```

Review the plan carefully:
- Confirm the expected Project 3 resource group and AKS cluster are the only intended Azure resources.
- Confirm region, node size/count, Kubernetes version and networking settings.
- Check role assignments, identities, monitoring and any additional resources.
- Confirm there are no references to Project 1, Project 2 or shared resources.
- Confirm expected cost and quota/region availability.

If the plan is not understood, do not apply it.

After explicit review:

```bash
terraform -chdir=terraform apply project3.tfplan
```

This creates billable Azure resources. Record the plan, resulting resource names and deployment timestamp, but do not publish state or secrets.

## 5. Connect to the AKS cluster

Use the cluster and resource group names from the reviewed Terraform outputs/configuration. Historical names were `aks-project3-platform` and `rg-project3-aks`.

```bash
az aks get-credentials \
  --resource-group rg-project3-aks \
  --name aks-project3-platform

kubelogin convert-kubeconfig -l azurecli

kubectl get nodes -o wide
kubectl get namespaces
```

Expected: the cluster API is reachable and the node(s) show `Ready`. If authentication fails, confirm the correct Azure subscription, permissions, kubeconfig context and kubelogin setup.

## 6. Bootstrap platform services and GitOps

The historical design used:
- Argo CD in namespace `argocd`.
- Monitoring in namespace `monitoring`.
- Application resources in namespace `portfolio`.
- Argo CD Application `portfolio-frontend`.

Before installing anything, locate the exact bootstrap manifests, Helm values and workflow files in the repository or approved project archive:

```bash
find . -maxdepth 5 -type f \
  \( -iname '*argo*' -o -iname '*prometheus*' -o -iname '*grafana*' -o -iname '*application*.yaml' \) \
  -print
```

Do not invent or apply an Argo CD Application manifest, repository credential, monitoring chart version or secret. Use the reviewed project configuration and follow its source-specific installation procedure. Verify Argo CD is available before expecting GitOps reconciliation.

Once the Argo CD Application is installed and healthy:

```bash
kubectl get application portfolio-frontend -n argocd
kubectl get pods -n portfolio
kubectl get deployment portfolio-frontend -n portfolio
kubectl get service portfolio-frontend -n portfolio
kubectl get hpa -n portfolio
```

## 7. Verify CI and image publishing

1. Inspect `.github/workflows/` and confirm which workflows are present.
2. Verify GitHub repository variables/secrets are not storing unnecessary long-lived Azure credentials.
3. Recreate or validate the GitHub OIDC federation trust and least-privilege Azure role assignments.
4. Push a reviewed change to the configured branch.
5. Confirm GitHub Actions validation succeeds.
6. Confirm Docker build succeeds.
7. Review Trivy findings. The historical pipeline used a non-blocking exit code; do not treat a successful workflow as proof of zero vulnerabilities.
8. Confirm a commit-SHA image is published to GHCR.
9. Confirm the GitOps image reference is updated in Git.
10. Confirm Argo CD reports `Synced` and `Healthy`, then verify the Deployment and application response.

## 8. Installation acceptance checklist

- [ ] Correct Azure subscription and tenant selected.
- [ ] Reviewed Terraform source is available.
- [ ] Terraform plan reviewed and applied only to Project 3.
- [ ] AKS node(s) are `Ready`.
- [ ] Entra authentication and RBAC work.
- [ ] Argo CD is installed and healthy.
- [ ] Monitoring components are installed and accessible.
- [ ] GitHub Actions workflow is successful.
- [ ] Image is present in GHCR with a commit-SHA tag.
- [ ] GitOps image reference matches the image built by CI.
- [ ] Argo CD Application is `Synced` and `Healthy`.
- [ ] Frontend Deployment has the expected available replicas.
- [ ] HTTP health check succeeds.
- [ ] Evidence is saved and timestamps/commit SHA are recorded.

## 9. Cost and safety

Provisioning AKS creates billable cloud resources. Review Azure Cost Management and budgets before applying. Use the stop/teardown runbooks when the environment is not needed. Do not assume stopping a cluster deletes disks, registries, monitoring or other retained resources.

Official AKS documentation:
- [Stop and start an AKS cluster](https://learn.microsoft.com/azure/aks/start-stop-cluster)
- [AKS CLI reference](https://learn.microsoft.com/cli/azure/aks)
