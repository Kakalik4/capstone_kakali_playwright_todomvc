# capstone_kakali_playwright_todomvc

**Capstone:** Containerization, Orchestration, Packaging, GitOps Deployment
**Author:** Kakali

## Purpose
This repository contains configuration and deployment artifacts (no application code) to containerize the Playwright `todomvc` example and deploy it to Kubernetes using Helm and Argo CD, following GitOps principles.

## What this repo contains
- Dockerfile and .dockerignore (build context expects application sources in `app-src/` when building locally or in CI)
- Kubernetes manifests in `k8s/`
- Helm chart in `charts/todomvc/`
- Argo CD application manifest in `argo/`
- GitHub Actions workflow example in `.github/workflows/`
- docs/ with screenshot instructions

## Quick usage
1. Build image (locally or in CI) by providing Playwright todomvc sources as build context (`app-src/`):
   ```bash
   docker build -t <REGISTRY>/<IMAGE>:<TAG> -f Dockerfile ./app-src
   docker push <REGISTRY>/<IMAGE>:<TAG>
   ```
2. Update `k8s/deployment.yaml` or `charts/todomvc/values.yaml` with your image location.
3. Deploy with kubectl (k8s/) or Helm (charts/todomvc/).
4. Configure Argo CD (apply `argo/application.yaml` after updating repoURL).

See `docs/` and the Helm chart for more details.
