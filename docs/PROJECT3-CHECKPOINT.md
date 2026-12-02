# Project 3 — Kubernetes Platform Engineering Checkpoint

**Checkpoint updated:** 2 December 2026

**Environment status:** Azure AKS environment intentionally decommissioned after validation (28 November 2026). No live Project 3 cluster is expected.

## Completed implementation and validation

- AKS cluster provisioned through Terraform and operated in `centralindia`.
- Frontend container built and published to GHCR.
- Kubernetes manifests and Helm chart validated in GitHub Actions.
- GitOps image SHA update workflow passed; Argo CD synchronized the application while AKS existed.
- HPA scale-out validated to 5 replicas and scale-down to 2 replicas.
- Pod self-healing validated after deleting a Pod.
- Readiness-probe failure behavior demonstrated; affected Pod became NotReady.
- Helm upgrade completed (revision 6) and rollback completed (revision 7); post-rollback workload showed 2/2 replicas available.
- Frontend HTTP response verified as HTTP 200.
- Prometheus/Grafana dashboard and point-in-time metrics were inspected.
- Argo CD self-healing was demonstrated for a Helm-managed ConfigMap field.
- Terraform import/plan validation was recorded as a no-change plan before teardown.
- Azure teardown was completed and verified: the Project 3 resource group and AKS-managed node resource group were absent, the AKS cluster was absent, and the Terraform state list was empty.

## Reliability and security test results

| Test | Result |
|---|---|
| HPA scale-out | PASS — 5 replicas |
| HPA scale-down | PASS — 2 replicas |
| Pod self-healing | PASS |
| Readiness-probe failure | PASS |
| Liveness-probe failure | Not executed |
| Helm upgrade | PASS |
| Helm rollback | PASS |
| Frontend HTTP | PASS — 200 |
| Grafana metrics review | PASS — point-in-time evidence |
| ConfigMap extra-key pruning | Not passed — server-side apply ownership behavior prevented pruning |
| Later restricted container build | Passed locally, not deployed to AKS |
| Trivy blocking gate | Not implemented — historical scan was report-only/non-blocking |

## Azure decommissioning record

The AKS environment was deliberately destroyed after implementation and reliability validation. The historical teardown recorded a plan with 2 resources to destroy and an apply result of 0 added, 0 changed, 2 destroyed. Follow-up checks showed `rg-project3-aks` absent, the AKS-managed node resource group absent, no matching AKS cluster, and an empty Terraform state list.

This is a Project 3 teardown record only. It does not claim that the whole Azure subscription has zero charges. The separate December 2 subscription cleanup addressed Project 1/2 monitoring and state resources.

## Repository and Terraform safety

The public repository intentionally does not publish a deployable Project 3 Terraform configuration. A local generated import snapshot exists in a working directory, but it describes the destroyed AKS/resource-group configuration and is not a reviewed reusable deployment baseline. The same local Terraform workspace contains a state backup with sensitive fields. Keep the entire local `terraform/` directory out of Git; never commit state, plan files, credentials, kubeconfig or private keys.

The established incremental Terraform adoption strategy remains the standard for any future Project 3 redeployment:

1. Preserve and codify the existing working Azure/AKS/Kubernetes/Prometheus/Grafana setup first when it exists.
2. Import existing project-owned resources into the reviewed state where appropriate; do not rebuild working components unnecessarily.
3. Add each new capability/configuration to Terraform and Git as the project evolves.
4. Use a protected remote backend, state locking, backups, secret/state protection and explicit plan review.
5. Provide a controlled deploy → validate → destroy lifecycle with checks that teardown is scoped only to the exact Project 3 resource group and AKS-managed node resource group.

Because the former cluster has been destroyed and the published repository lacks approved Terraform source, no `terraform apply` should be run until a complete configuration and state/backend design are reviewed and intentionally published.

## Remaining validation boundaries

- Liveness-probe failure simulation was not executed.
- ConfigMap extra-key pruning was not successful.
- The later restricted container image was not deployed to AKS.
- Trivy did not block CI on vulnerability findings.
- Azure Boards reconciliation scripts, generated review exports, AKS reference snapshots and dashboard evidence are preserved in the local reconciliation backup and excluded from publication.

## Final status

**Core implementation and major validation:** completed.

**Azure infrastructure:** intentionally decommissioned.

**Documentation:** updated to reflect actual teardown and known validation boundaries.

**Optional reliability/security hardening:** may be completed in a future iteration; no rebuild is required now.
