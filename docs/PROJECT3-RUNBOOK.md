# Project 3 — Runbook Index

## Purpose

This document is the entry point for operating and maintaining the
Kubernetes Platform Engineering project.

The runbooks provide repeatable procedures for rebuilding, starting,
operating, troubleshooting and decommissioning the platform.

## Current Environment Status

**Last updated:** 2 December 2026

The original Azure Kubernetes Service (AKS) cluster,
`aks-project3-platform`, and its Project 3 resource groups were
intentionally destroyed after implementation and validation.

The repository preserves the application source, Kubernetes configuration, Helm chart, CI/GitOps workflows and evidence. The public repository does not include an approved Terraform deployment configuration; a generated local import snapshot is excluded because it describes the destroyed cluster and has a sensitive state backup.

A future deployment requires reviewed Terraform source and a protected backend. Do not assume the old cluster still exists or run Terraform apply from the local snapshot.

## Runbook Directory

| Runbook | Purpose |
|---|---|
| [00 — Rebuild and Installation](runbooks/00-REBUILD-AND-INSTALL.md) | Prepare the workstation, verify prerequisites, authenticate to Azure, review Terraform and recreate the environment. |
| [01 — Start and Stop](runbooks/01-START-STOP.md) | Start an existing stopped AKS cluster, connect kubectl, verify health and stop the cluster when finished. |
| [02 — Operations and Troubleshooting](runbooks/02-OPERATIONS-AND-TROUBLESHOOTING.md) | Inspect workloads, troubleshoot Pods, Services, HPA, Helm, Argo CD and monitoring. |
| [03 — Teardown and Cost Control](runbooks/03-TEARDOWN-AND-COST-CONTROL.md) | Review destruction plans, remove Project 3 resources safely and verify cleanup. |

## Recommended Reading Order

For someone returning to the project:

1. Read the repository [README](../README.md).
2. Understand the architecture and delivery flow.
3. Review the [rebuild and installation runbook](runbooks/00-REBUILD-AND-INSTALL.md).
4. Use the [start and stop runbook](runbooks/01-START-STOP.md) for cluster lifecycle.
5. Use the [operations runbook](runbooks/02-OPERATIONS-AND-TROUBLESHOOTING.md) for diagnostics.
6. Read the [teardown runbook](runbooks/03-TEARDOWN-AND-COST-CONTROL.md) before deleting infrastructure.

## Platform Architecture

The deployment workflow is:

1. Developer pushes application or configuration changes to GitHub.
2. GitHub Actions validates Kubernetes manifests and Helm charts.
3. Docker builds the frontend image.
4. Trivy scans the image and reports vulnerabilities.
5. GitHub Actions publishes the image to GitHub Container Registry (GHCR).
6. The GitOps workflow updates the image SHA in Git.
7. Argo CD detects the change and synchronizes the application to AKS.
8. Kubernetes maintains the desired workload state.
9. Prometheus and Grafana provide operational metrics.

**Deployment ownership:** Argo CD is the sole application deployment controller.
Do not independently deploy the same application with Helm while Argo CD
manages it.

## Operational Safety Rules

Before executing any Azure or Kubernetes command:

- Verify the active Azure subscription.
- Verify the Kubernetes context before making cluster changes.
- Review Terraform configuration and plans before applying them.
- Do not use an old Terraform state backup to recreate a new environment.
- Never commit Terraform state, plan files, credentials or private keys.
- Keep any future Project 3 teardown strictly scoped to `rg-project3-aks` and its AKS-managed node resource group. Do not touch the live Project 1 `rg-portfolio` resources. Project 2 monitoring infrastructure has been decommissioned.
- Do not delete shared storage, identities, registries or monitoring resources
  without independently confirming ownership.
- Review Azure costs before and after running the non-production environment.

## Known Validation Boundaries

Previously demonstrated:

- HPA scale-out to 5 replicas and scale-down to 2.
- Pod self-healing after Pod deletion.
- Readiness probe failure behavior.
- Helm upgrade and rollback.
- Frontend HTTP 200 response.
- Grafana dashboard metrics.
- Argo CD self-healing for a Helm-managed ConfigMap field.

Not completed or not fully validated:

- Liveness-probe failure simulation.
- Successful pruning of an additional ConfigMap key.
- NetworkPolicy enforcement.
- Admission controls.
- Blocking vulnerability thresholds in Trivy.
- Deployment of the later locally hardened container configuration to AKS.

Trivy was configured as a non-blocking scan. Findings were reported but
did not fail the CI pipeline.

## Evidence and Supporting Documentation

- [Project checkpoint](PROJECT3-CHECKPOINT.md)
- [Reliability evidence](evidence/05-testing-reliability/)
- [Repository README](../README.md)

## Important

The commands in these runbooks describe the historical platform and its
intended rebuild/operation procedures. Commands requiring AKS will not work
until the cluster has been recreated.

Always follow the rebuild runbook before attempting to start or operate
a deleted cluster.
