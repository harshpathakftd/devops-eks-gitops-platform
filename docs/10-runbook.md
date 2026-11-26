# 10 — Runbook (deploy & operate)

Practical checklist for bringing the platform up and running releases.

> Status today: **docs + application source ready**.  
> Infra/CI/Helm folders are **planned** (see [02-project-structure](./02-project-structure.md)). Follow this runbook as we implement each layer.

---

## A) Prerequisites

### Tools

- AWS CLI v2 (configured)  
- Terraform >= 1.5  
- kubectl  
- Helm 3  
- Docker  
- GitHub repo access  

### AWS access

- Ability to create VPC, EKS, ECR, ElastiCache, IAM, ALB  
- Preferred: admin for bootstrap, then move to least privilege  

---

## B) Bootstrap infrastructure

1. Create Terraform state backend (S3 + DynamoDB)  
2. Apply `infra/envs/dev`  
3. Update kubeconfig:

```bash
aws eks update-kubeconfig --name <cluster-name> --region <region>
kubectl get nodes
```

4. Install cluster addons:
   - AWS Load Balancer Controller  
   - External Secrets Operator  
   - Metrics Server  
   - Argo CD  
5. Create ECR repos for each service  
6. Provision Redis and store auth in Secrets Manager  

---

## C) Build & push images (CI or manual first time)

Manual pattern (per service):

```bash
aws ecr get-login-password --region <region> \
  | docker login --username AWS --password-stdin <account>.dkr.ecr.<region>.amazonaws.com

docker build -t <account>.dkr.ecr.<region>.amazonaws.com/online-boutique/frontend:<gitsha> ./src/frontend
docker push <account>.dkr.ecr.<region>.amazonaws.com/online-boutique/frontend:<gitsha>
```

Prefer GitHub Actions once workflows exist.

---

## D) First application deploy

1. Fill Helm values for Dev (image tags, redis secret ref, ingress host)  
2. Create Argo CD Application pointing at `charts/online-boutique` + `values-dev.yaml`  
3. Sync Application  
4. Watch:

```bash
kubectl -n boutique-dev get pods
kubectl -n boutique-dev get ingress
```

5. Open the ALB URL / Route53 hostname  
6. Run smoke checks (home page, add to cart, checkout)  

---

## E) Standard release procedure

1. Merge PR to `main`  
2. Confirm CI: tests green, images pushed, GitOps tag updated  
3. Confirm Argo CD Dev synced & healthy  
4. Run smoke script  
5. Promote tags to Staging  
6. Validate Staging  
7. Get approval → promote to Prod  
8. Watch dashboards 15–30 minutes  
9. Close release notes / commit link  

---

## F) Rollback procedure

### App rollback

```bash
# Option 1: Argo/Helm history
helm -n boutique-prod history online-boutique
helm -n boutique-prod rollback online-boutique <revision>

# Option 2: GitOps revert image tags and sync
```

### Infra rollback

- Prefer forward fix  
- If required: previous Terraform commit + `terraform apply` (careful with destructive changes)  

---

## G) Common failures

| Symptom | Likely cause | Check |
|---------|--------------|-------|
| ImagePullBackOff | ECR auth / wrong tag | Node IAM, image name |
| CrashLoopBackOff | Bad env / missing Redis | Pod logs |
| Cart errors | Redis SG / auth | ElastiCache SG + secret |
| 502 from ALB | No healthy targets | Readiness probes, target group |
| Argo OutOfSync | Manual cluster change | Diff + resync policy |

---

## H) Day-2 operations checklist

- [ ] Pod CPU/mem requests set  
- [ ] HPA enabled on frontend/checkout  
- [ ] Alerts for 5xx, pod restarts, Redis CPU  
- [ ] Certificate auto-renew (ACM)  
- [ ] ECR lifecycle policy active  
- [ ] Backup/retention for Terraform state  
- [ ] Quarterly access review (IAM/RBAC)  

---

## I) Implementation order for this repo

Use this as the execution backlog:

1. Add Dockerfiles for all services  
2. Add Helm chart  
3. Add Terraform modules (dev first)  
4. Add GitHub Actions CI  
5. Install Argo CD + GitOps apps  
6. Wire Redis + secrets  
7. Add HTTPS ingress  
8. Add monitoring pack  
9. Add staging/prod values + approval promote  
10. Harden (WAF, NetworkPolicy, canary)  

---

## Related docs

- Approach: [04-deployment-approach](./04-deployment-approach.md)  
- Flowcharts: [05-flowcharts](./05-flowcharts.md)  
- AWS: [06-aws-infrastructure](./06-aws-infrastructure.md)  
- CI/CD: [07-cicd](./07-cicd.md)
