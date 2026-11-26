# 08 — DevOps topics map

Every important topic you practice with this project — mapped to **where it appears** in our approach.

## Core platform

| Topic | How we use it here |
|-------|--------------------|
| Linux basics | Nodes, containers, debugging pods |
| Networking | VPC, subnets, SG, NAT, ClusterIP, DNS |
| Git | Source of truth for app + GitOps |
| Containers | Docker multi-stage builds |
| Kubernetes | Deployments, Services, Ingress, HPA, Probes |
| Helm | App packaging + env values |
| Terraform | AWS infra as code |
| CI/CD | GitHub Actions + Argo CD |
| GitOps | Desired state in Git, cluster reconciles |

## AWS specifics

| Topic | Component |
|-------|-----------|
| IAM / IRSA | Pod identity to AWS APIs |
| ECR | Image registry |
| EKS | Managed Kubernetes |
| ElastiCache | Redis for cart |
| ALB + ACM + Route53 | Ingress + TLS + DNS |
| Secrets Manager | Secret store |
| CloudWatch | Logs / alarms |
| WAF | Edge filtering (prod) |
| Cost Explorer / Budgets | FinOps |

## Security (DevSecOps)

| Topic | Practice |
|-------|----------|
| Shift-left scanning | Trivy in CI |
| Secrets hygiene | No secrets in Git |
| Least privilege | Narrow IAM + K8s RBAC |
| Image hardening | Non-root, minimal base images |
| Network segmentation | Private subnets + NetworkPolicy |
| Admission policy | OPA/Kyverno (optional hardening) |
| Supply chain | Pin digests, SBOM |
| Audit | CloudTrail + CI logs |

## Reliability / SRE basics

| Topic | Practice |
|-------|----------|
| Health probes | liveness/readiness |
| Autoscaling | HPA + node scaling |
| Rolling / canary | Safe prod deploys |
| Rollback | Helm revision / Git revert |
| SLIs/SLOs | Latency, error rate, availability |
| Incident response | Alert → triage → rollback → postmortem |
| Multi-AZ | Infra design |

## Observability

| Signal | Tooling direction |
|--------|-------------------|
| Metrics | Prometheus + Grafana |
| Logs | Container logs → CloudWatch/Loki |
| Traces | OpenTelemetry (services already have hooks) |
| Alerts | Alertmanager / SNS / Slack |

## Delivery & process

| Topic | Practice |
|-------|----------|
| Trunk-based + PR reviews | Quality before merge |
| Environment promotion | Dev → Staging → Prod |
| Infrastructure review | `terraform plan` before apply |
| Change auditability | Git history = what changed |
| Runbooks | This docs set + [10-runbook](./10-runbook.md) |

## Interview-ready talking points (from this project)

1. “We build immutable images tagged by git SHA and promote the same digest.”  
2. “CD is GitOps with Argo CD; CI never kubectl-applies to prod directly.”  
3. “Terraform owns AWS; Helm owns K8s objects; clear separation.”  
4. “Cart state is on ElastiCache; app pods stay in private subnets.”  
5. “Security gates fail the pipeline on CRITICAL CVEs before deploy.”  
6. “Prod has approval + rollback path; observability validates release.”  

## Learning path order

```text
1. Dockerize services
2. Local Kind/Minikube + Helm
3. Terraform VPC + EKS
4. ECR + CI build/push
5. Argo CD GitOps
6. ALB HTTPS
7. Redis + secrets
8. Monitoring + alerts
9. Prod hardening (WAF, policies, canary)
```

Next: [09 — Environments](./09-environments.md)
