# 02 — Project structure

## Current structure (application only)

```text
MicroServices/
├── docs/                          # ← This documentation
│   ├── README.md
│   ├── 01-overview.md
│   ├── 02-project-structure.md
│   ├── 03-architecture.md
│   ├── 04-deployment-approach.md
│   ├── 05-flowcharts.md
│   ├── 06-aws-infrastructure.md
│   ├── 07-cicd.md
│   ├── 08-devops-topics.md
│   ├── 09-environments.md
│   └── 10-runbook.md
├── protos/                        # Shared gRPC / Protobuf contracts
│   ├── demo.proto
│   └── grpc/health/v1/health.proto
├── src/                           # Microservices source code
│   ├── adservice/                 # Java (Gradle)
│   ├── cartservice/               # C# (.NET) + Redis/AlloyDB/Spanner stores
│   ├── checkoutservice/           # Go
│   ├── currencyservice/           # Node.js
│   ├── emailservice/              # Python
│   ├── frontend/                  # Go (HTTP UI)
│   ├── loadgenerator/             # Python (Locust)
│   ├── paymentservice/            # Node.js
│   ├── productcatalogservice/     # Go
│   ├── recommendationservice/     # Python
│   ├── shippingservice/           # Go
│   └── shoppingassistantservice/  # Python (optional / cloud extras)
├── LICENSE
├── README.md
├── .editorconfig
├── .gitattributes
└── .gitignore
```

## Service → language map

| Path | Language | Role |
|------|----------|------|
| `src/frontend` | Go | Web UI (HTTP) |
| `src/cartservice` | C# | Cart persistence |
| `src/productcatalogservice` | Go | Product list / get / search |
| `src/currencyservice` | Node.js | Currency conversion |
| `src/paymentservice` | Node.js | Mock card charge |
| `src/shippingservice` | Go | Shipping quote + mock ship |
| `src/emailservice` | Python | Mock confirmation email |
| `src/checkoutservice` | Go | Orchestrates checkout |
| `src/recommendationservice` | Python | Product recommendations |
| `src/adservice` | Java | Context ads |
| `src/shoppingassistantservice` | Python | Assistant (optional) |
| `src/loadgenerator` | Python | Synthetic traffic |

## Planned DevOps structure (target layout)

We will add these folders as we implement the AWS platform:

```text
MicroServices/
├── docs/                          # Documentation (done)
├── src/                           # App code (done)
├── protos/                        # Contracts (done)
│
├── docker/                        # Optional shared Docker helpers
│   └── ...
│
├── infra/                         # Terraform (AWS IaC)
│   ├── modules/
│   │   ├── vpc/
│   │   ├── eks/
│   │   ├── ecr/
│   │   ├── elasticache/
│   │   ├── alb-irsa/
│   │   └── secrets/
│   ├── envs/
│   │   ├── dev/
│   │   ├── staging/
│   │   └── prod/
│   └── backend/                   # S3 + DynamoDB state notes
│
├── charts/                        # Helm charts
│   └── online-boutique/
│       ├── Chart.yaml
│       ├── values.yaml
│       ├── values-dev.yaml
│       ├── values-staging.yaml
│       ├── values-prod.yaml
│       └── templates/
│
├── gitops/                        # Argo CD Application manifests
│   ├── apps/
│   └── projects/
│
├── .github/
│   └── workflows/
│       ├── ci.yaml                # lint/test/build/scan/push
│       ├── promote.yaml           # staging → prod gate
│       └── terraform.yaml         # plan/apply (optional)
│
└── scripts/
    ├── bootstrap.sh
    └── smoke-test.sh
```

Each service will also get its own:

```text
src/<service>/
├── Dockerfile                     # multi-stage production image
├── .dockerignore
└── (existing app files)
```

## What lives where (ownership)

| Concern | Location | Owned by |
|---------|----------|----------|
| Business logic | `src/*` | App / backend |
| API contracts | `protos/` | Platform + app |
| Cloud resources | `infra/` | DevOps / Platform |
| K8s packaging | `charts/` | DevOps |
| Desired cluster state | `gitops/` | DevOps (GitOps) |
| Automation | `.github/workflows/` | DevOps |
| How-to + standards | `docs/` | Whole team |

## Important note

Right now the repo is **source + docs only**.  
Dockerfiles, Terraform, Helm, and CI/CD will be added following [04 — Deployment approach](./04-deployment-approach.md).

Next: [03 — Application architecture](./03-architecture.md)
