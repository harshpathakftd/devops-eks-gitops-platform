# Online Boutique — Microservices on AWS (DevOps)

Polyglot e-commerce microservices demo (based on Google Online Boutique).  
This repo keeps **application source** clean and documents a **market-standard AWS DevOps** deployment approach.

## Start here

**Full documentation:** [`docs/README.md`](./docs/README.md)

| Doc | Description |
|-----|-------------|
| [Overview](./docs/01-overview.md) | Project goals & stack |
| [Project structure](./docs/02-project-structure.md) | Current + planned folders |
| [Architecture](./docs/03-architecture.md) | Services & request flow |
| [Deployment approach](./docs/04-deployment-approach.md) | Strategy we follow |
| [Flowcharts](./docs/05-flowcharts.md) | CI/CD, AWS, rollback diagrams |
| [AWS infrastructure](./docs/06-aws-infrastructure.md) | VPC, EKS, ECR, Redis… |
| [CI/CD](./docs/07-cicd.md) | GitHub Actions + Argo CD |
| [DevOps topics](./docs/08-devops-topics.md) | Skills / interview map |
| [Environments](./docs/09-environments.md) | Dev / Staging / Prod |
| [Runbook](./docs/10-runbook.md) | Step-by-step operations |

## Current layout

```text
docs/     → DevOps documentation (complete)
protos/   → gRPC contracts
src/      → 12 microservices (source only)
```

## Target deploy approach (summary)

```text
GitHub → CI (test/build/scan) → Amazon ECR → GitOps (Argo CD)
      → Helm on Amazon EKS → ALB + ACM → Route53
      → ElastiCache Redis + Secrets Manager + Observability
```

## Services (`src/`)

frontend, cartservice, productcatalogservice, currencyservice, paymentservice, shippingservice, emailservice, checkoutservice, recommendationservice, adservice, shoppingassistantservice, loadgenerator

## Status

- [x] Application source  
- [x] Documentation + flowcharts + AWS approach  
- [ ] Dockerfiles / Helm / Terraform / CI (next implementation phase)

Original upstream: [GoogleCloudPlatform/microservices-demo](https://github.com/GoogleCloudPlatform/microservices-demo)
