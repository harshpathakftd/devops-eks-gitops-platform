# 05 — Flowcharts

All critical flows for this project in one place.

---

## 1) Full CI/CD + deploy pipeline

```mermaid
flowchart TD
  A[Git push / PR merge] --> B[GitHub Actions CI]
  B --> C[Lint + Unit tests]
  C --> D{Pass?}
  D -->|No| F[Fail + notify]
  D -->|Yes| E[Build Docker images]
  E --> G[Trivy / security scan]
  G --> H{Policy OK?}
  H -->|No| F
  H -->|Yes| I[Push to Amazon ECR]
  I --> J[Update image tags in GitOps/Helm values]
  J --> K[Argo CD detects Git change]
  K --> L[Sync Dev namespace]
  L --> M[Smoke tests]
  M --> N{Dev healthy?}
  N -->|No| R[Rollback + alert]
  N -->|Yes| O[Promote to Staging]
  O --> P[Integration / API tests]
  P --> Q{Staging OK?}
  Q -->|No| R
  Q -->|Yes| S[Manual approval]
  S --> T[Deploy Prod canary/rolling]
  T --> U[Watch metrics / error rate]
  U --> V{SLO OK?}
  V -->|No| R
  V -->|Yes| W[Complete release]
```

---

## 2) AWS runtime architecture

```mermaid
flowchart LR
  U[Users] --> DNS[Route 53]
  DNS --> WAF[AWS WAF]
  WAF --> ALB[ALB + ACM TLS]
  ALB --> ING[Ingress / AWS LB Controller]
  ING --> FE[frontend pods]

  FE --> S1[checkout]
  FE --> S2[cart]
  FE --> S3[catalog]
  FE --> S4[other services]

  S2 --> REDIS[(ElastiCache Redis)]

  CI[GitHub Actions] --> ECR[ECR]
  ECR --> EKS[EKS nodes]
  TF[Terraform] --> VPC[VPC / EKS / Redis / IAM]
  ARGO[Argo CD] --> EKS
  EKS --> PROM[Prometheus / Grafana]
  EKS --> CW[CloudWatch Logs]
```

---

## 3) Environment promotion

```mermaid
flowchart LR
  DEV[Dev<br/>auto deploy] -->|same image digest| STG[Staging<br/>auto after checks]
  STG -->|approval gate| PROD[Production<br/>canary / rolling]
  PROD -->|failure| ROLL[Rollback previous revision]
```

---

## 4) Request path inside the cluster

```mermaid
flowchart TD
  Browser --> ALB
  ALB --> Frontend
  Frontend --> ProductCatalog
  Frontend --> Currency
  Frontend --> Cart
  Frontend --> Recommendation
  Frontend --> Ads
  Frontend --> Checkout
  Checkout --> Cart
  Checkout --> Shipping
  Checkout --> Payment
  Checkout --> Email
  Cart --> Redis
```

---

## 5) Infrastructure provisioning flow (Terraform)

```mermaid
flowchart TD
  A[Write / update Terraform modules] --> B[terraform plan -env]
  B --> C{Review plan}
  C -->|reject| A
  C -->|approve| D[terraform apply]
  D --> E[VPC + subnets + NAT]
  E --> F[EKS control plane + node groups / Karpenter]
  F --> G[ECR repos per service]
  G --> H[ElastiCache Redis]
  H --> I[IAM roles for IRSA]
  I --> J[Install cluster addons: LB controller, External Secrets, Argo CD]
  J --> K[Ready for app GitOps sync]
```

---

## 6) Security controls flow

```mermaid
flowchart TD
  CODE[Source code] --> SAST[Dependency / secret scan in CI]
  SAST --> BUILD[Image build]
  BUILD --> IMGSCAN[Container CVE scan]
  IMGSCAN --> ECR[ECR with scan-on-push]
  ECR --> ADMIT[Optional: Kyverno/OPA admission]
  ADMIT --> RUN[Pods with non-root + resource limits]
  RUN --> IRSA[IRSA least-privilege AWS access]
  RUN --> NET[NetworkPolicy + SG]
  RUN --> SEC[Secrets from Secrets Manager]
```

---

## 7) Observability flow

```mermaid
flowchart LR
  PODS[App pods] --> METRICS[Prometheus metrics]
  PODS --> LOGS[Stdout → CloudWatch / Loki]
  PODS --> TRACES[OpenTelemetry traces]
  METRICS --> GRAF[Grafana dashboards]
  LOGS --> GRAF
  TRACES --> GRAF
  GRAF --> ALERT[Alertmanager / SNS / Slack]
  ALERT --> HUMANS[On-call / DevOps]
```

---

## 8) Incident / rollback flow

```mermaid
flowchart TD
  A[Alert: high 5xx / latency / pod crash] --> B[Check Grafana + logs]
  B --> C{Recent deploy?}
  C -->|Yes| D[Helm/Argo rollback OR revert Git tag]
  C -->|No| E[Debug service / dependency / Redis / networking]
  D --> F[Verify golden signals recover]
  E --> F
  F --> G[Postmortem + fix pipeline/tests]
```

---

## How to read these charts

| Chart | Use when |
|-------|----------|
| CI/CD pipeline | Explaining release process |
| AWS architecture | Explaining cloud design |
| Promotion | Explaining env strategy |
| Request path | Explaining microservices behavior |
| Terraform flow | Explaining infra bootstrap |
| Security flow | Explaining DevSecOps |
| Observability | Explaining monitoring design |
| Rollback | Explaining operations / SRE basics |

Next: [06 — AWS infrastructure](./06-aws-infrastructure.md)
