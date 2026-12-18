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

Terraform installs Argo CD once, as the day-0 bootstrap for a new platform
cluster (`helm_release.argocd`, chart `9.7.0`, in
`clusters/dieubernetes-platform-do-atl1/main.tf` on `jonathandieu/terraform`).
`helm_release.argocd_root` then syncs `argocd/apps`, picks up this
Application, and Argo CD manages itself from then on.

Same release name `argocd`, same 49 objects, identical ConfigMaps. The first
sync changes the image, the version labels, and the CRD annotations below.
Nothing is reinstalled.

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

## Terraform

Terraform stays the installer. Without the block below, the next apply runs
`helm upgrade` and rolls the release back to chart `9.7.0` (`v3.4.4`) over
this Application. Add it to `helm_release.argocd` in the terraform repo:

```hcl
lifecycle {
  ignore_changes = all
}
```

Leave the Helm release Secrets (`sh.helm.release.v1.argocd.v*`) in place.
Deleting them makes Terraform treat the release as missing and reinstall it.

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
