# Online Boutique — DevOps Documentation

Complete documentation for deploying the **Online Boutique** microservices application on **AWS** using a **market-standard DevOps** approach.

> Application source is based on [GoogleCloudPlatform/microservices-demo](https://github.com/GoogleCloudPlatform/microservices-demo).  
> Original Google Cloud / K8s / Helm / Terraform assets were removed so we can build a clean AWS DevOps platform from scratch.

---

## Documentation index

| # | Document | What it covers |
|---|----------|----------------|
| 01 | [Overview](./01-overview.md) | What the project is, goals, tech stack |
| 02 | [Project structure](./02-project-structure.md) | Full folder layout (current + planned DevOps) |
| 03 | [Application architecture](./03-architecture.md) | Services, communication, request flow |
| 04 | [Deployment approach](./04-deployment-approach.md) | Strategy we follow on AWS (why + how) |
| 05 | [Flowcharts](./05-flowcharts.md) | All visual flows (CI/CD, promote, rollback) |
| 06 | [AWS infrastructure](./06-aws-infrastructure.md) | VPC, EKS, ECR, Redis, ALB, IAM |
| 07 | [CI/CD pipeline](./07-cicd.md) | GitHub Actions → ECR → GitOps → EKS |
| 08 | [DevOps topics map](./08-devops-topics.md) | Interview + real-world topic checklist |
| 09 | [Environments](./09-environments.md) | Dev / Staging / Prod standards |
| 10 | [Runbook](./10-runbook.md) | Step-by-step deploy & operate guide |

---

## Quick mental model

```text
Source code (src/) 
    → Docker images 
    → Amazon ECR 
    → Helm + GitOps (Argo CD) 
    → Amazon EKS 
    → Users via Route53 + ALB + TLS
```

Start here if you are new: **[01-Overview](./01-overview.md)** → **[04-Deployment approach](./04-deployment-approach.md)** → **[05-Flowcharts](./05-flowcharts.md)**.
