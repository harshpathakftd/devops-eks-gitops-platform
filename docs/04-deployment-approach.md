# 04 — Deployment approach (what we follow)

## One-line strategy

> **Build once → scan → store in ECR → promote the same image through Dev → Staging → Prod using GitOps on EKS.**

This is the market-standard pattern used by most mature platform teams.

## Principles

1. **Immutable artifacts** — image tagged with git SHA; no “latest” in prod  
2. **IaC everywhere** — VPC/EKS/ECR/Redis/IAM via Terraform  
3. **GitOps for CD** — cluster state declared in Git (Argo CD)  
4. **Shift-left security** — scan before image reaches any cluster  
5. **Progressive delivery** — staging auto; prod gated + canary/rolling  
6. **Observe by default** — metrics/logs/traces/alerts from day one  
7. **Least privilege** — IRSA, no long-lived keys on nodes where avoidable  

## Approach vs alternatives

| Approach | We use? | Why |
|----------|---------|-----|
| kubectl apply YAML by hand | No (except bootstrap) | Not repeatable / drift-prone |
| Docker Compose on EC2 | Local only (optional) | Not market prod for 12 services |
| ECS Fargate | Possible later | EKS chosen for K8s skill + GitOps |
| Jenkins on VM | Optional | GitHub Actions is simpler for this repo |
| Spinnaker | No | Overkill for this size |
| Argo CD GitOps | **Yes** | Industry standard for K8s CD |
| Terraform | **Yes** | Standard AWS IaC |

## End-to-end flow we follow

```text
1. Developer opens PR
2. CI runs lint/tests (and optional chart validate)
3. Merge to main
4. CI builds Docker images for changed/all services
5. Trivy (or equivalent) scans images
6. Images pushed to Amazon ECR with git-sha tags
7. CI updates Helm values image tags in gitops/ (or charts values)
8. Argo CD syncs Dev automatically
9. Smoke tests on Dev
10. Promote same image tags to Staging
11. Integration / load checks
12. Manual approval → Prod (canary or rolling)
13. Monitor SLOs; rollback on failure
```

## Layered ownership model

```mermaid
flowchart TB
  subgraph App["Application layer"]
    SRC[src/* code]
  end

  subgraph Build["Build layer"]
    DOC[Dockerfiles]
    CI[GitHub Actions]
    ECR[Amazon ECR]
  end

  subgraph Infra["Infrastructure layer"]
    TF[Terraform]
    EKS[EKS + VPC + Redis]
  end

  subgraph Delivery["Delivery layer"]
    HELM[Helm charts]
    GITOPS[gitops repo/folder]
    ARGO[Argo CD]
  end

  subgraph Runtime["Runtime layer"]
    PODS[Pods / Services / HPA]
    ALB[ALB Ingress + ACM]
    OBS[Observability stack]
  end

  SRC --> DOC --> CI --> ECR
  TF --> EKS
  ECR --> HELM --> GITOPS --> ARGO --> PODS
  EKS --> PODS
  PODS --> ALB
  PODS --> OBS
```

## Image tagging strategy

| Tag | Example | Used for |
|-----|---------|----------|
| Git SHA | `frontend:a1b2c3d` | Traceability (primary) |
| Branch build | `frontend:dev-a1b2c3d` | Optional debug |
| Semver release | `frontend:1.4.0` | Human releases (optional) |
| `latest` | — | **Forbidden in prod** |

## Config strategy

| Type | Mechanism |
|------|-----------|
| Non-secret config | ConfigMap / Helm values |
| Secrets | AWS Secrets Manager → External Secrets Operator |
| Per-env differences | `values-dev.yaml` / `values-staging.yaml` / `values-prod.yaml` |
| Service discovery | K8s DNS (`svc.cluster.local`) |

## Deploy styles we use

| Environment | Strategy |
|-------------|----------|
| Dev | Rolling update, auto sync |
| Staging | Rolling update, auto sync after Dev OK |
| Prod | Rolling or canary + manual approval + fast rollback |

## Rollback strategy

1. Argo CD / Helm rollback to previous revision **or**  
2. Revert image tag in Git and sync **or**  
3. Instant traffic shift back (if canary/blue-green)

## What “done” means for this approach

- Infra creatable with `terraform apply` per env  
- App deployable with Git commit only (no SSH to nodes)  
- Prod change is auditable (who/what/when in Git + CI logs)  
- Failure path documented in [10 — Runbook](./10-runbook.md)  

Next: [05 — Flowcharts](./05-flowcharts.md)
