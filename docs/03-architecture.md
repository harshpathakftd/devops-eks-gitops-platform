# 03 — Application architecture

## System view

Online Boutique is a **web storefront** plus **backend microservices** that talk mostly over **gRPC**.  
Only the **frontend** is exposed to end users over **HTTP/HTTPS**.

```mermaid
flowchart TB
  User[Browser / Locust loadgenerator] -->|HTTP| FE[frontend]

  FE -->|gRPC| PC[productcatalogservice]
  FE -->|gRPC| CUR[currencyservice]
  FE -->|gRPC| CART[cartservice]
  FE -->|gRPC| REC[recommendationservice]
  FE -->|gRPC| SHIP[shippingservice]
  FE -->|gRPC| AD[adservice]
  FE -->|gRPC| CHK[checkoutservice]

  CHK -->|gRPC| CART
  CHK -->|gRPC| PC
  CHK -->|gRPC| CUR
  CHK -->|gRPC| SHIP
  CHK -->|gRPC| PAY[paymentservice]
  CHK -->|gRPC| MAIL[emailservice]

  CART --> REDIS[(Redis / ElastiCache)]
```

## Service responsibilities

| Service | Responsibility |
|---------|----------------|
| frontend | Serves HTML/UI, sessions, calls other services |
| productcatalogservice | Product data (JSON file by default) |
| currencyservice | Convert money amounts between currencies |
| cartservice | Store cart contents in Redis |
| recommendationservice | Suggest related products |
| adservice | Return text ads for context keywords |
| cart → checkout path | User clicks checkout |
| checkoutservice | Orchestrates cart → quote → pay → ship → email |
| paymentservice | Mock charge, returns transaction id |
| shippingservice | Shipping cost + mock shipment tracking |
| emailservice | Mock order confirmation |
| loadgenerator | Continuous realistic traffic (Locust) |
| shoppingassistantservice | Optional assistant features (extra cloud deps) |

## Communication style

- **North-south traffic:** User → ALB → frontend (HTTP)  
- **East-west traffic:** Service → service (gRPC inside cluster)  
- **Data plane:** cartservice → Redis  

## Typical user journey

```mermaid
sequenceDiagram
  actor U as User
  participant F as frontend
  participant P as productcatalog
  participant C as cart
  participant X as checkout
  participant Pay as payment
  participant S as shipping
  participant E as email

  U->>F: Browse home
  F->>P: ListProducts
  P-->>F: Products
  F-->>U: Product page

  U->>F: Add to cart
  F->>C: AddItem
  C-->>F: OK

  U->>F: Place order
  F->>X: PlaceOrder
  X->>C: GetCart
  X->>S: GetQuote / ShipOrder
  X->>Pay: Charge
  X->>E: SendOrderConfirmation
  X-->>F: Order result
  F-->>U: Confirmation page
```

## Ports (conventional defaults)

Exact ports are set by env `PORT` at runtime. Common demo defaults:

| Service | Typical port | Protocol |
|---------|--------------|----------|
| frontend | 8080 | HTTP |
| Most gRPC services | 7000–8080 range (per env) | gRPC |
| Redis | 6379 | TCP |

In Kubernetes we use **Service DNS names**, for example:

```text
productcatalogservice:3550
cartservice:7070
checkoutservice:5050
...
```

(Final values will live in Helm `values-*.yaml`.)

## Health and readiness

Each service should expose:

- **liveness** — process alive  
- **readiness** — ready to take traffic (gRPC health where applicable)  

These probes are configured in Helm templates, not in app business logic alone.

## What we deploy vs optional

| Deploy by default | Optional / later |
|-------------------|------------------|
| frontend + core shop services | shoppingassistantservice (needs extra AWS/GCP-style deps) |
| loadgenerator (non-prod or controlled) | Full AlloyDB / Spanner variants |
| Redis (ElastiCache) | Multi-region DR |

Next: [04 — Deployment approach](./04-deployment-approach.md)
