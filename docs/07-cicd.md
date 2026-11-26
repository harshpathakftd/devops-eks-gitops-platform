# 07 — CI/CD pipeline

## Model

We split **CI** (verify + build + push) from **CD** (deploy via GitOps).

```text
CI  = GitHub Actions
CD  = Argo CD watching Git (Helm values / Application manifests)
```

## CI stages (GitHub Actions)

| Stage | What happens | Fail means |
|-------|--------------|------------|
| Checkout | Pull code | — |
| Detect changes | Optional path filters per service | — |
| Lint / unit tests | Language-specific jobs | Block merge/build |
| Docker build | Multi-stage build per service | Block |
| SBOM / CVE scan | Trivy | Block on HIGH/CRITICAL policy |
| Push | ECR login + push `:gitsha` | Block |
| GitOps bump | Update image tag in `charts/` or `gitops/` | Block |
| Notify | Slack / email on failure | — |

## Example logical workflow

```yaml
# Conceptual — not the final file yet
name: ci
on:
  push:
    branches: [main]
  pull_request:

jobs:
  test:
    # go test / npm test / pytest / dotnet test / gradle test
  build-and-push:
    needs: test
    # buildx → scan → ecr push
  update-gitops:
    needs: build-and-push
    # commit new image digests/tags for dev
```

## CD stages (Argo CD)

| Stage | Behavior |
|-------|----------|
| Dev Application | Auto-sync from `values-dev.yaml` |
| Staging Application | Auto-sync after promotion commit |
| Prod Application | Manual sync **or** auto-sync only after approval workflow updates prod values |

## Promotion mechanism

1. Dev runs on SHA `abc123`  
2. After smoke success, promotion job / PR updates staging values to `abc123`  
3. After staging success + human approval, prod values set to `abc123`  

**Same digest everywhere** — avoids “works in staging, different bits in prod”.

## Quality gates

| Gate | Where |
|------|-------|
| Unit tests | CI |
| Image CVE policy | CI |
| Kubernetes manifest validate / kubeconform | CI |
| Helm lint | CI |
| Smoke HTTP check on frontend | Post-deploy Dev/Staging |
| Manual approval | Before Prod |

## Branching (recommended)

| Branch | Purpose |
|--------|---------|
| `main` | Production-ready line; builds images |
| `feature/*` | PRs; test only (optional build) |
| `gitops` changes | Prefer PR for prod value changes |

## Secrets in CI

- Use GitHub OIDC → AWS IAM role (no long-lived AWS keys in GitHub if possible)  
- ECR push role limited to required repos  
- Never print secrets in logs  

## Artifact outputs

For every successful main build:

- Images in ECR  
- Image digest recorded in Git  
- CI run URL for audit  

Next: [08 — DevOps topics map](./08-devops-topics.md)
