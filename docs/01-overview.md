# 01 — Project overview

## What is this project?

**Online Boutique** is a cloud-native e-commerce demo built as **multiple independent microservices**.  
Users can browse products, add items to a cart, change currency, checkout, and receive a mock order confirmation.

It is intentionally **polyglot** (many languages) so it behaves like a real enterprise system — perfect for DevOps practice.

## Why this project for DevOps?

- Many services → real CI/CD, image build, and deploy complexity  
- Mixed languages → multi-stage Docker builds, different runtimes  
- gRPC between services → networking + service discovery practice  
- Stateful dependency (Redis for cart) → managed data store on AWS  
- Frontend + backend + load generator → full traffic path to observe  

## Current repo state

| Layer | Status |
|-------|--------|
| Application source (`src/`) | Present |
| Shared protos (`protos/`) | Present |
| Docker / K8s / Helm / Terraform / CI | Removed (to rebuild market-standard on AWS) |
| Documentation (`docs/`) | This folder |

## Goals of our DevOps platform

1. Deploy all services to **AWS EKS** in a production-like way  
2. Use **Infrastructure as Code** (Terraform)  
3. Use **CI/CD + GitOps** (GitHub Actions + Argo CD)  
4. Cover **security, observability, reliability, cost**  
5. Keep environments: **dev → staging → prod**  

## High-level tech stack (target)

| Area | Choice |
|------|--------|
| Cloud | AWS |
| Compute | Amazon EKS |
| Containers | Docker |
| Registry | Amazon ECR |
| IaC | Terraform |
| Packaging | Helm |
| CI | GitHub Actions |
| CD / GitOps | Argo CD |
| Ingress | AWS Load Balancer Controller (ALB) |
| DNS / TLS | Route53 + ACM |
| Cart store | ElastiCache (Redis) |
| Secrets | Secrets Manager + External Secrets |
| Observability | CloudWatch + Prometheus + Grafana |
| Security scans | Trivy (images + deps) |

## Success criteria

- `kubectl get pods` shows all boutique services healthy in an environment  
- Frontend reachable over HTTPS via ALB  
- Push to `main` builds, scans, and updates images automatically  
- Staging → Prod requires approval and supports rollback  
- Metrics, logs, and alerts exist for key services  

Next: [02 — Project structure](./02-project-structure.md)
