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

Section 9 learning deploys to **`h-game-dev`** (G1–G4) and **`h-game-staging`** (G3). Do **not** create these in-cluster secrets in **`h-game`** — that namespace is your live RDS-backed production app from earlier sections.

**Dev namespace (G1 — required before first sync):**

```bash
kubectl create namespace h-game-dev

# Postgres — keys must match base manifests: password, url
kubectl create secret generic postgres-secret \
  --from-literal=password='CHANGE_ME' \
  --from-literal=url='postgresql://postgres:CHANGE_ME@postgres:5432/hgame?sslmode=disable' \
  --namespace=h-game-dev

# Redis — key: url
kubectl create secret generic redis-secret \
  --from-literal=url='redis://redis:6379' \
  --namespace=h-game-dev
```

**Staging namespace (G3 — repeat when you add staging):**

```bash
kubectl create namespace h-game-staging

kubectl create secret generic postgres-secret \
  --from-literal=password='CHANGE_ME' \
  --from-literal=url='postgresql://postgres:CHANGE_ME@postgres:5432/hgame?sslmode=disable' \
  --namespace=h-game-staging

kubectl create secret generic redis-secret \
  --from-literal=url='redis://redis:6379' \
  --namespace=h-game-staging
```

## 4. Verify Kustomize output

```bash
kubectl kustomize overlays/dev
kubectl kustomize overlays/staging
# Production overlay builds for reference only — do not apply during learning
kubectl kustomize overlays/production
```

## 5. Apply ArgoCD Applications

Apply **one Application at a time**. Do **not** run `kubectl apply -f argocd/applications/` — that includes `backend-production`, which targets namespace `h-game` and conflicts with your live production deployment.

**G1 — dev only:**

```bash
kubectl apply -f argocd/applications/backend-dev.yaml
```

**G3 — add staging (after secrets exist in `h-game-staging`):**

```bash
kubectl apply -f argocd/applications/backend-staging.yaml
```

**Do not apply during the course:**

```bash
# backend-production.yaml → namespace h-game — conflicts with RDS-backed production app
# kubectl apply -f argocd/applications/backend-production.yaml
```
