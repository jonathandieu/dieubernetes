# argocd bootstrap

Argo CD runs on `dieubernetes-platform-do-atl1` as a hand-applied Helm release
(`argocd`, namespace `argocd`). It is not an Argo CD Application, so merging a
change here deploys nothing. Apply it by hand.

| Field | Value |
|---|---|
| Chart | `argo/argo-cd` `9.7.0` |
| Image | `quay.io/argoproj/argocd:v3.4.16` (`global.image.tag`) |

The newest chart on the 3.4 line ships `v3.4.6`, so patches past that are
pinned through `global.image.tag`. Chart `10.0.0` turns on NetworkPolicies by
default; read its upgrade notes before moving to it.

## Apply

```bash
helm repo add argo https://argoproj.github.io/argo-helm
helm repo update argo
kubectl config use-context do-atl1-dieubernetes-platform-do-atl1

helm diff upgrade argocd argo/argo-cd -n argocd --version 9.7.0 \
  --reuse-values -f bootstrap/argocd/values.yaml

helm upgrade argocd argo/argo-cd -n argocd --version 9.7.0 \
  --reuse-values -f bootstrap/argocd/values.yaml
```

`--reuse-values` keeps `configs.secret.argocdServerAdminPassword`, which lives
on the release and not in git.

## Verify

```bash
kubectl -n argocd get deploy,sts \
  -o 'custom-columns=NAME:.metadata.name,IMAGE:.spec.template.spec.containers[*].image'
kubectl -n argocd get applications
```
