# Production-Style Kubernetes Platform on Azure

A hands-on platform engineering project demonstrating how to package, validate, publish and operate a containerized application on **Azure Kubernetes Service (AKS)** using **Terraform, Docker, Kubernetes, Helm, GitHub Actions, GHCR, Argo CD, Prometheus and Grafana**.

> **Current environment status — 28 November 2026:** The Project 3 AKS cluster and its Azure resource groups were intentionally destroyed after implementation and validation. This repository preserves the source, configuration examples and evidence; it is not currently a live deployment. The runbooks explain how to inspect, rebuild, operate and safely decommission the platform.
>
> **Important redeployment note:** The last recorded GitHub publication contained the application, Docker, Helm, Kubernetes, CI/GitOps and documentation files, but did not include the Terraform `.tf` configuration. Before attempting a fresh Azure deployment, verify that reviewed Terraform source files and any bootstrap manifests are available locally or have been added to the repository. Do not run `terraform apply` without them.

## Project objectives

- Provision a managed Kubernetes environment on Azure using Infrastructure as Code.
- Containerize a frontend application with Docker.
- Package Kubernetes resources using Helm.
- Automate validation, image build, vulnerability reporting and image publishing with GitHub Actions.
- Publish versioned container images to GitHub Container Registry (GHCR).
- Use Git as the desired-state source and Argo CD as the application deployment controller.
- Demonstrate Kubernetes self-healing, health checks, horizontal scaling and release rollback.
- Expose platform metrics through Prometheus/Grafana.
- Preserve operational evidence and safely remove non-production cloud infrastructure when it is no longer needed.

## Architecture

```text
Developer
   |
   | push code / chart changes
   v
GitHub repository (main)
   |
   v
GitHub Actions
   |-- validate Kubernetes manifests and Helm chart
   |-- build Docker image
   |-- scan image with Trivy
   |-- publish commit-SHA image to GHCR
   |-- update GitOps image reference in Git
   |
   v
GitOps configuration in Git
   |
   v
Argo CD  (sole application deployment controller)
   |
   v
Azure Kubernetes Service
   |-- portfolio namespace
   |-- portfolio-frontend Deployment / Pods / Service
   |-- Horizontal Pod Autoscaler
   |
   v
Prometheus metrics -> Grafana dashboards
```

### Delivery model

1. A developer pushes a source or configuration change to GitHub.
2. GitHub Actions validates Kubernetes manifests and the Helm chart.
3. Docker builds the frontend image.
4. Trivy reports HIGH/CRITICAL image vulnerabilities. The recorded pipeline configuration was non-blocking (`exit-code: "0"`).
5. The image is published to GHCR using a commit-SHA tag.
6. The GitOps workflow updates the image SHA in `helm/portfolio-frontend/overrides/ghcr-values.yaml`.
7. Argo CD detects the Git change and synchronizes the desired state to AKS.
8. Kubernetes maintains the requested workload state.
9. Prometheus/Grafana provide metrics for operational review.

**Controller ownership:** GitHub Actions builds and publishes artifacts and updates Git. Argo CD owns application deployment. Avoid independently deploying the same application with Helm while Argo CD manages it.

## Technology stack

| Technology | Purpose |
|---|---|
| Microsoft Azure | Cloud platform |
| Azure Kubernetes Service (AKS) | Managed Kubernetes control plane and worker infrastructure |
| Terraform / AzureRM | Infrastructure as Code |
| Docker | Frontend container image |
| Kubernetes | Workload orchestration, health, services and autoscaling |
| Helm | Kubernetes packaging and release history |
| GitHub | Source control and project collaboration |
| GitHub Actions | CI validation, build, scan, publish and GitOps image update |
| GitHub Container Registry (GHCR) | Container image storage |
| Trivy | Container vulnerability reporting |
| Argo CD | GitOps continuous delivery and reconciliation |
| Microsoft Entra ID / Azure RBAC | Authentication and authorization |
| GitHub OIDC federation | Short-lived identity for workflow-to-Azure authentication |
| kubectl / kubelogin | Kubernetes administration and Entra authentication |
| Prometheus / Azure-managed Prometheus integration | Metrics collection |
| Grafana | Dashboards and metric visualization |
| Azure CLI | Azure resource and subscription administration |

## Key environment details

| Item | Recorded value |
|---|---|
| Azure region | `centralindia` |
| AKS cluster | `aks-project3-platform` |
| Resource group | `rg-project3-aks` |
| AKS-managed node resource group | `MC_rg-project3-aks_aks-project3-platform_centralindia` |
| Application namespace | `portfolio` |
| Argo CD namespace | `argocd` |
| Monitoring namespace | `monitoring` |
| Helm release | `portfolio-frontend` |
| Deployment / Service / HPA | `portfolio-frontend` |
| Argo CD Application | `portfolio-frontend` |
| Container image | `ghcr.io/712aniket/production-style-kubernetes-platform` |
| HPA target | 60% CPU |
| HPA replica range | 2–5 |

These are historical project settings. Confirm the actual configuration before rebuilding; do not assume the old cluster still exists.

## What was implemented and validated

| Capability | Recorded result |
|---|---|
| AKS provisioned through Terraform | Completed |
| Docker image build and GHCR publishing | Passed |
| GitHub Actions validation | Passed |
| GitOps image SHA update | Passed |
| Argo CD application synchronization | Synced and Healthy while cluster existed |
| HPA scale-out | Passed — reached 5 replicas |
| HPA scale-down | Passed — returned to 2 replicas |
| Pod self-healing | Passed — deleted Pod was replaced and became Ready |
| Readiness probe failure scenario | Demonstrated — affected Pod became NotReady |
| Liveness probe failure scenario | **Not executed** |
| Helm upgrade | Passed — revision 6 |
| Helm rollback | Passed — rollback to revision 3 recorded as revision 7 |
| Post-rollback workload health | 2/2 replicas available |
| Frontend HTTP check | HTTP 200 |
| Grafana dashboard validation | Passed — point-in-time metrics inspected |
| Argo CD self-healing | Passed for a Helm-managed ConfigMap field |
| ConfigMap extra-key pruning | **Not passed**; an extra key was not pruned because of server-side apply ownership behavior |
| Later restricted container build | Passed locally, but **not deployed to AKS** |

The Trivy scan was report-only/non-blocking. Do not describe it as a blocking security gate or claim that the image had zero vulnerabilities.

## Repository layout

```text
.
├── README.md
├── docker/
│   └── frontend/
│       └── Dockerfile
├── helm/
│   └── portfolio-frontend/
│       ├── Chart.yaml
│       ├── values.yaml
│       ├── templates/
│       └── overrides/
│           └── ghcr-values.yaml
├── kubernetes/
├── scripts/
├── .github/
│   └── workflows/
└── docs/
    ├── PROJECT3-CHECKPOINT.md
    ├── PROJECT3-RUNBOOK.md
    ├── evidence/
    └── runbooks/
        ├── 00-REBUILD-AND-INSTALL.md
        ├── 01-START-STOP.md
        ├── 02-OPERATIONS-AND-TROUBLESHOOTING.md
        └── 03-TEARDOWN-AND-COST-CONTROL.md
```

Some local working files and generated Terraform state/plan files were not published. The exact files present in a clone may differ; use `find` and `git ls-files` to inspect what is actually tracked.

## Start here

1. Read this README for the project overview and current status.
2. Read [`docs/PROJECT3-RUNBOOK.md`](docs/PROJECT3-RUNBOOK.md) for the runbook index and operating principles.
3. Follow [`00 — Rebuild and install`](docs/runbooks/00-REBUILD-AND-INSTALL.md) before attempting a new deployment.
4. Follow [`01 — Start and stop`](docs/runbooks/01-START-STOP.md) for day-to-day cluster lifecycle.
5. Follow [`02 — Operations and troubleshooting`](docs/runbooks/02-OPERATIONS-AND-TROUBLESHOOTING.md) when checking workload health or diagnosing issues.
6. Follow [`03 — Teardown and cost control`](docs/runbooks/03-TEARDOWN-AND-COST-CONTROL.md) before removing Azure resources.

## Quick local inspection

```bash
git clone https://github.com/712Aniket/production-style-kubernetes-platform.git
cd production-style-kubernetes-platform

git status --short
git log -1 --oneline
find . -maxdepth 3 -type f | sort
find scripts -maxdepth 1 -type f -print 2>/dev/null
```

To check the chart without deploying it (requires Helm):

```bash
helm lint helm/portfolio-frontend
helm template portfolio-frontend helm/portfolio-frontend -n portfolio
```

## Security and cost notes

- Never commit `.tfstate`, plan files, secrets, private keys, kubeconfig files or credential exports.
- Use OIDC federation and least-privilege Azure RBAC instead of long-lived credentials in CI.
- Review Trivy findings; the historic pipeline did not block on vulnerabilities.
- Treat Terraform plans as change proposals. Inspect them before applying or destroying anything.
- Stopping an AKS cluster reduces cluster compute charges but does not necessarily eliminate all charges for separately retained resources.
- The old Project 3 AKS infrastructure was destroyed and verified. This does not prove the entire Azure subscription has zero charges.

## Current project status

**Implementation and major validation: completed.**
**Azure infrastructure: intentionally decommissioned.**
**Azure Boards work-item reconciliation: deferred.**
**Additional hardening and liveness-probe failure test: outstanding.**

See the runbooks for the safe path to rebuild and operate the project.
