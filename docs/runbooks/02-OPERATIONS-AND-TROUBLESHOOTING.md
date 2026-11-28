# Runbook 02 — Operations and Troubleshooting

## Purpose

Use this runbook after the cluster is running and kubectl is connected. It provides a consistent first response for workload, networking, autoscaling, Helm, GitOps and monitoring issues.

The commands below are historical operational commands and require a recreated AKS cluster.

## 1. Confirm the cluster context first

```bash
az account show --query "{subscription:name,id:id}" -o table
kubectl config current-context
kubectl get nodes
```

Never troubleshoot or change a cluster until the subscription and Kubernetes context are confirmed.

## 2. Standard health snapshot

```bash
kubectl get nodes -o wide
kubectl get namespaces
kubectl get deployment portfolio-frontend -n portfolio
kubectl get pods -n portfolio -o wide
kubectl get service portfolio-frontend -n portfolio
kubectl get hpa -n portfolio
kubectl get events -n portfolio --sort-by=.lastTimestamp
kubectl get application portfolio-frontend -n argocd
```

Capture this output when opening an incident or recording a test.

## 3. Pod troubleshooting

Inspect a Pod:

```bash
kubectl describe pod <pod-name> -n portfolio
kubectl logs <pod-name> -n portfolio
kubectl logs <pod-name> -n portfolio --previous
```

Common symptoms:

| Symptom | First checks |
|---|---|
| `Pending` | `describe pod`, events, node capacity, requests/limits, taints/tolerations, selectors and PVC binding. |
| `ImagePullBackOff` / `ErrImagePull` | Image name/tag/digest, GHCR package visibility, image pull credentials and registry/network access. |
| `CrashLoopBackOff` | Current and previous logs, exit code, command/args, config, mounted files, resource limits and probes. |
| `Running` but `NotReady` | Readiness probe path/port, application startup, container logs and events. |
| Frequent restarts | Previous logs, liveness probe, OOM events, exit codes and resource limits. |

## 4. Deployment and rollout

```bash
kubectl describe deployment portfolio-frontend -n portfolio
kubectl rollout status deployment/portfolio-frontend -n portfolio
kubectl rollout history deployment/portfolio-frontend -n portfolio
kubectl get replicasets -n portfolio
```

If rollout is stuck, inspect Deployment conditions, ReplicaSets, Pod events and image availability before changing the manifest.

## 5. Service and application connectivity

```bash
kubectl describe service portfolio-frontend -n portfolio
kubectl get endpointslices -n portfolio
kubectl get pods -n portfolio --show-labels
```

Check that:
- Service selectors match the Pod labels.
- Ready Pods are selected.
- Service target port matches the container's listening port.
- Ingress/load balancer and network rules are configured as intended.

Use the project's configured frontend endpoint or an approved port-forward for a local diagnostic. Do not create public exposure as an ad hoc troubleshooting step.

## 6. HPA troubleshooting

```bash
kubectl get hpa -n portfolio
kubectl describe hpa portfolio-frontend -n portfolio
kubectl top pods -n portfolio
kubectl top nodes
```

Historical HPA design:
- CPU utilization target: 60%.
- Minimum replicas: 2.
- Maximum replicas: 5.

If metrics are unavailable, investigate the metrics API/adapter and resource requests. HPA utilization calculations depend on CPU requests. Check events and HPA conditions before assuming the autoscaler is broken.

Historical validation:
- Scale-out reached 5 replicas under load.
- Scale-down returned to 2 after load stopped and the stabilization period elapsed.

## 7. Argo CD / GitOps troubleshooting

```bash
kubectl get application portfolio-frontend -n argocd
kubectl describe application portfolio-frontend -n argocd
```

If the Application is `OutOfSync`:
1. Inspect the Application source URL, path and target revision.
2. Confirm the expected commit exists in Git.
3. Check the image SHA in `helm/portfolio-frontend/overrides/ghcr-values.yaml`.
4. Inspect Argo CD diff and sync error details.
5. Confirm repository access and Helm rendering.
6. Correct the desired state in Git and allow Argo CD to reconcile.

If the Application is `Degraded`:
1. Inspect Deployment/Pod status and events.
2. Check image availability and pull access.
3. Inspect application logs and probes.
4. Check Service selectors/endpoints and network path.
5. Correct the underlying issue, then verify health.

**Controller ownership:** Argo CD is the sole application deployment controller. Do not routinely run `helm upgrade` or `helm rollback` directly against an Argo CD-managed application. A direct change may be reverted by Argo CD.

### GitOps rollback

1. Identify the last known-good Git commit and image SHA.
2. Revert the GitOps image/configuration change in Git.
3. Push the reviewed revert commit.
4. Allow Argo CD to synchronize.
5. Verify the Application is `Synced` and `Healthy`.
6. Verify the Deployment rollout, Pod readiness and application response.
7. Record the reason and commit IDs.

Example pattern (replace the placeholder with the actual change commit):

```bash
git log --oneline -- helm/portfolio-frontend/overrides/ghcr-values.yaml
git revert <gitops-image-update-commit>
git push origin main
```

The project previously tested Argo CD self-healing for a Helm-managed ConfigMap field. An extra ConfigMap key was not pruned because of server-side apply ownership behavior; do not claim that prune scenario passed.

## 8. Helm inspection

```bash
helm list -n portfolio
helm status portfolio-frontend -n portfolio
helm history portfolio-frontend -n portfolio
helm lint helm/portfolio-frontend
helm template portfolio-frontend helm/portfolio-frontend -n portfolio
```

`helm lint` and `helm template` can be run locally without changing the cluster. `helm history` and `helm status` require the release to exist in the connected cluster context.

The recorded upgrade completed at revision 6. The rollback to revision 3 was recorded as revision 7. Post-rollback Deployment availability was 2/2.

## 9. Monitoring checks

```bash
kubectl get pods -n monitoring
kubectl get services -n monitoring
kubectl get events -n monitoring --sort-by=.lastTimestamp
```

Then inspect Grafana using the configured deployment access method. Check:
- Dashboard time range and data freshness.
- Node readiness and resource usage.
- Pod state/restarts.
- Deployment availability.
- HPA replica count and CPU metrics.
- Prometheus target/collection health, where available.

Historical dashboard snapshot: one ready node, 20 running Pods, zero failed Pods and five healthy Deployments at the captured point in time. That is not a current/live reading.

## 10. Incident notes template

For each issue, record:
- Date/time and operator.
- Azure subscription and Kubernetes context.
- Symptom and impact.
- Relevant Deployment/Pod/Argo CD state.
- Events and logs (redact secrets).
- Last known-good Git commit/image SHA.
- Change made and why.
- Verification results.
- Follow-up action to prevent recurrence.

Never paste access tokens, kubeconfig contents, private keys or secret values into incident notes.
