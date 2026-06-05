# H-Game GitOps Repository

Starter GitOps manifests for **Section 9 (ArgoCD)** of the DevOps Playbook.

This repo is **separate from** [humour-game-playbook](https://github.com/Osomudeya/humour-game-playbook), which holds the application code and production `k8s/` manifests (RDS, ElastiCache, ALB). This repo teaches GitOps with **in-cluster Postgres and Redis** for learning.

## Quick start

```bash
# Option A: Clone the published starter repo
git clone https://github.com/Osomudeya/h-game-gitops.git
cd h-game-gitops

# Option B: Copy from the playbook monorepo
cp -r ~/path/to/humour-game-playbook/h-game-gitops ~/projects/h-game-gitops
cd ~/projects/h-game-gitops
git init && git remote add origin https://github.com/YOUR_USERNAME/h-game-gitops.git
```

Then follow [SETUP.md](SETUP.md) before applying ArgoCD Applications.

## Structure

```
h-game-gitops/
├── README.md
├── SETUP.md
├── base/
│   ├── backend/
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   ├── smoke-test-hook.yaml
│   │   └── kustomization.yaml
│   ├── frontend/
│   │   ├── deployment.yaml
│   │   ├── service.yaml
│   │   └── kustomization.yaml
│   ├── database/
│   │   ├── statefulset.yaml
│   │   ├── service.yaml
│   │   ├── migration-hook.yaml
│   │   └── kustomization.yaml
│   └── redis/
│       ├── deployment.yaml
│       ├── service.yaml
│       └── kustomization.yaml
├── overlays/
│   ├── dev/
│   │   ├── kustomization.yaml
│   │   └── deployment-annotations.yaml
│   ├── staging/
│   │   └── kustomization.yaml
│   └── production/
│       └── kustomization.yaml
└── argocd/applications/
    ├── backend-dev.yaml
    ├── backend-staging.yaml
    └── backend-production.yaml
```

## Two-repo model

| Layer | What it is | Who owns it |
|-------|------------|-------------|
| `humour-game-playbook` | The real application (RDS, ElastiCache, ALB) | Fixed — production decisions from earlier modules |
| `h-game-gitops` | GitOps config repo for Section 9 | Created by learners (or cloned from this starter) |
| `base/backend/deployment.yaml` here | Learning manifest | Book is authoritative — works for the exercise |

Do **not** copy production manifests from `humour-game-playbook/k8s/` into this repo. They use different service names, secret keys, and external AWS databases.

## Environments

| Overlay | Namespace | Backend replicas | Image tag |
|---------|-----------|------------------|-----------|
| dev | h-game-dev | 1 | latest |
| staging | h-game-staging | 2 | v1.2.3 |
| production | h-game | 5 | v1.2.3 |

## Image configuration

Replace `YOUR_ECR_REGISTRY` in each overlay's `kustomization.yaml` `images:` block (one place per environment). Base manifests use short image names (`h-game-backend`, `h-game-frontend`) so Kustomize can rewrite registry and tag.

## Usage

ArgoCD monitors this repository and syncs manifests to your cluster. Setup steps are in SETUP.md and in Section 9 of the DevOps Playbook PDF.
