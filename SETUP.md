# Setup Guide

Complete these steps **before** applying ArgoCD Applications.

## 1. Replace ECR registry

In each overlay you use (`overlays/dev`, `overlays/staging`, `overlays/production`), edit `kustomization.yaml`:

```yaml
images:
- name: h-game-backend
  newName: YOUR_AWS_ACCOUNT_ID.dkr.ecr.us-east-1.amazonaws.com/h-game-backend
  newTag: latest   # or v1.2.3 for staging/production
- name: h-game-frontend
  newName: YOUR_AWS_ACCOUNT_ID.dkr.ecr.us-east-1.amazonaws.com/h-game-frontend
  newTag: latest
```

Get your registry: `aws sts get-caller-identity --query Account --output text`

## 2. Replace GitHub URLs (if you forked)

If you forked this repo, find/replace `Osomudeya` in `argocd/applications/*.yaml` with your GitHub username.

## 3. Create secrets (do not commit passwords to Git)

```bash
# Postgres — keys must match base manifests: password, url
kubectl create secret generic postgres-secret \
  --from-literal=password='CHANGE_ME' \
  --from-literal=url='postgresql://postgres:CHANGE_ME@postgres:5432/hgame?sslmode=disable' \
  --namespace=h-game \
  --dry-run=client -o yaml | kubectl apply -f -

# Redis — key: url
kubectl create secret generic redis-secret \
  --from-literal=url='redis://redis:6379' \
  --namespace=h-game \
  --dry-run=client -o yaml | kubectl apply -f -
```

Repeat for `h-game-dev` and `h-game-staging` if deploying those overlays.

## 4. Verify Kustomize output

```bash
kubectl kustomize overlays/dev
kubectl kustomize overlays/production
```

## 5. Apply ArgoCD Applications

```bash
kubectl apply -f argocd/applications/
```
