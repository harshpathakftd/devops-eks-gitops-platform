# 06 — AWS infrastructure

## Design goals

- Multi-AZ for resilience  
- Private worker nodes (no public NodePorts for app)  
- Public only via ALB in public subnets  
- One EKS cluster per environment **or** one cluster with hard namespace isolation (start simple: namespace isolation; mature: separate accounts/clusters)  

## Target architecture components

| AWS service | Purpose |
|-------------|---------|
| VPC | Network boundary |
| Public subnets | ALB, NAT |
| Private subnets | EKS nodes, Redis |
| NAT Gateway | Egress for private nodes (pull images, OS updates) |
| EKS | Kubernetes control plane |
| Managed node group / Karpenter | Compute |
| ECR | Container images |
| ElastiCache Redis | cartservice store |
| ALB | North-south HTTP(S) |
| ACM | TLS certificates |
| Route 53 | DNS |
| WAF | Edge protection (prod) |
| IAM + IRSA | Pod → AWS API auth |
| Secrets Manager | DB/redis/app secrets |
| CloudWatch | Logs / some metrics |
| Guage/GuardDuty/CloudTrail | Security posture (org level) |

## Network sketch

```text
                    Internet
                        |
                   Route 53
                        |
                     AWS WAF
                        |
                 ALB (public subnets)
                        |
        ---------------------------------
        |         Private subnets       |
        |  EKS nodes + app pods         |
        |  ElastiCache Redis            |
        ---------------------------------
                        |
                   NAT Gateway
                        |
                 AWS APIs / ECR pull
```

## EKS layout

| Object | Recommendation |
|--------|----------------|
| Namespaces | `boutique-dev`, `boutique-staging`, `boutique-prod` (or separate clusters) |
| Ingress | AWS Load Balancer Controller |
| DNS for services | ClusterIP Services + K8s DNS |
| Autoscaling | HPA on CPU/RPS + node autoscaler/Karpenter |
| Pod security | Non-root, readOnlyRootFilesystem where possible, drop caps |

## ECR layout

One repository per service:

```text
<account>.dkr.ecr.<region>.amazonaws.com/online-boutique/frontend
<account>.dkr.ecr.<region>.amazonaws.com/online-boutique/cartservice
...
```

Lifecycle policy: keep last N images + all prod tags.

## Redis

- Engine: Redis (ElastiCache)  
- Mode: single node for dev; Multi-AZ replication for staging/prod  
- Auth token in Secrets Manager  
- Security group: allow only cartservice / node SG on 6379  

## IAM / IRSA examples

| Role use | Permission idea |
|----------|-----------------|
| External Secrets | Read specific Secrets Manager ARNs |
| AWS LB Controller | Manage ALB/TG/SG |
| App pods | Usually **no** AWS admin; only if needed |

## Terraform module map (planned)

```text
infra/
  modules/vpc
  modules/eks
  modules/ecr
  modules/elasticache
  modules/irsa
  envs/dev
  envs/staging
  envs/prod
```

State backend:

- S3 bucket for state  
- DynamoDB table for locks  

## Bootstrap order

1. Remote state backend  
2. VPC  
3. EKS + critical addons  
4. ECR  
5. Redis  
6. Secrets + IRSA  
7. Argo CD  
8. App GitOps  

Details in [10 — Runbook](./10-runbook.md).

Next: [07 — CI/CD pipeline](./07-cicd.md)
