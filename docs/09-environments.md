# 09 — Environments

## Environment matrix

| Item | Dev | Staging | Prod |
|------|-----|---------|------|
| Purpose | Fast iteration | Pre-prod validation | Real users |
| Deploy trigger | Auto on main | Auto on promote | Manual approval |
| Replica count | Low (1) | Medium (2) | Higher (2–N) + HPA |
| Redis | Small / single | Multi-AZ preferred | Multi-AZ required |
| Custom domain | Optional | Yes | Yes + WAF |
| Loadgenerator | Yes | Limited | Off or isolated |
| Log retention | Short | Medium | Longer |
| Change window | Anytime | Business hours preferred | Controlled |

## Namespace / cluster strategy

### Phase 1 (learning / cost-friendly)

- One AWS account  
- One EKS cluster  
- Namespaces: `boutique-dev`, `boutique-staging`, `boutique-prod`  
- Hard RBAC + NetworkPolicy between namespaces  

### Phase 2 (market maturity)

- Separate AWS accounts per env (or at least prod isolated)  
- Separate EKS clusters  
- Promote images across accounts via ECR permissions / replication  

## Configuration differences

Handled only via Helm values files:

```text
charts/online-boutique/values.yaml           # defaults
charts/online-boutique/values-dev.yaml
charts/online-boutique/values-staging.yaml
charts/online-boutique/values-prod.yaml
```

Examples of what changes per env:

- `image.tag` / digest  
- `replicaCount`  
- `resources.requests/limits`  
- `ingress.host`  
- `redis.url` (secret ref)  
- `loadgenerator.enabled`  

## Promotion rules

1. Only promote **image digests that passed staging**  
2. Infra changes to prod require Terraform plan review  
3. Hotfix still goes through Git (no manual cluster mutate that isn’t recorded)  

## Data rules

| Env | Data policy |
|-----|-------------|
| Dev | Fake / disposable |
| Staging | Anonymized-like / mock payments only |
| Prod | Real traffic; payments still mock in this demo app |

> Note: This boutique app uses **mock payment/email**. Still treat prod credentials and Redis auth as real secrets.

Next: [10 — Runbook](./10-runbook.md)
