# argocd

Argo CD on `dieubernetes-platform-do-atl1`, managed by itself through
`argocd/apps/platform/argocd.yaml`. The wrapper pins upstream `argo-cd`
`9.7.0` and overrides `global.image.tag`, because no 3.4-line chart ships an
appVersion past `v3.4.6`.

Renovate opens one `argo-cd` group PR for chart and image patches. Chart
majors and image minors wait for approval on the Dependency Dashboard. Chart
`10.0.0` turns on NetworkPolicies by default, so read its notes before
approving it.

## Adoption

The live release was installed by Terraform (`helm_release.argocd`,
terraform-provider-helm). Argo CD adopts it in place: same release name
`argocd`, same 49 objects, identical ConfigMaps. Only the image and version
labels change. Nothing is reinstalled.

- Tracking is by annotation (`application.instanceLabelKey` is
  `argocd.argoproj.io/instance`). Helm's `app.kubernetes.io/instance` labels
  do not collide.
- `argocd-secret` renders with no `data`. Under ServerSideApply, Argo CD never
  owns `admin.password`, `admin.passwordMtime` or `server.secretkey`, so they
  stay as they are. Do not sync with `Replace=true`, and do not set
  `configs.secret.argocdServerAdminPassword` here: this repo is public.
- CRDs keep `helm.sh/resource-policy: keep` and add
  `Prune=false,Delete=false`.
- The Application has no resources finalizer and does not prune. Deleting it
  orphans Argo CD instead of removing it.
- `argocd-redis-secret-init` runs as a PreSync hook on every sync. It only
  creates `argocd-redis` if missing.

## One-time manual steps

Before merging the adoption PR, make sure Terraform cannot touch the release.
If workspace `dieubernetes-platform-do-atl1` still has `helm_release.argocd` in
state, an apply reverts it to `v3.4.4`, and deleting the resource from config
uninstalls Argo CD. Detach it without destroying:

```hcl
removed {
  from = helm_release.argocd
  lifecycle {
    destroy = false
  }
}
```

After the first sync is Healthy, delete the stale Helm release records so no
one runs `helm upgrade` against a release Argo CD now owns. This removes only
the release history, not the resources:

```bash
kubectl config use-context do-atl1-dieubernetes-platform-do-atl1
kubectl -n argocd get application argocd
kubectl -n argocd delete secret -l owner=helm,name=argocd
```

## Verify

```bash
kubectl -n argocd get deploy,sts \
  -o 'custom-columns=NAME:.metadata.name,IMAGE:.spec.template.spec.containers[*].image'
kubectl -n argocd get secret argocd-secret -o json | jq '.data | keys'
```

`argocd-secret` should still list `admin.password`, `admin.passwordMtime` and
`server.secretkey`.

## Recovery

If Argo CD breaks itself, revert the commit and re-apply the last good render
by hand:

```bash
helm dependency build charts/platform/argocd
helm template argocd charts/platform/argocd -n argocd \
  | kubectl apply --server-side --force-conflicts -f -
```
