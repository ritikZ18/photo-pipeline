# Clariva AI — Infrastructure Plan (containers, VPC, Terraform)

> **Status:** Detailed build plan. Answers three questions: *(1)* what Docker image does
> each service get, *(2)* which AWS services/artifacts we create and **where each service
> sits in the VPC** (public vs private), and *(3)* how Terraform is structured and in what
> order it applies.
> **Read with:** [ARCHITECTURE.md](ARCHITECTURE.md) (event flows + build layers) and
> [README.md](README.md) (the step checklist). This doc is the **network & packaging** view.
> **Topology fact (verified from code):** the browser calls the backend **directly**
> (`NEXT_PUBLIC_API_URL`; `proxy.ts` is only an auth redirect, not an API proxy). So
> **frontend and backend are both public-facing**; ML, admin, workers and data are private.

---

## 1. Containerize every service — yes, including Politics Intelligence

**Should the ML service get a Docker image too? Yes.** That is the whole point of the
migration: put it on the same paved road as the rest so it gets private networking, secrets
in a vault, health checks, autoscaling, and one deploy pipeline — instead of living alone on
Railway. All four services are containerized identically in spirit.

| Service | Image (`Docker/…`) | Base | Build | Port | ECR repo | Exposure |
|---------|--------------------|------|-------|------|----------|----------|
| Frontend | `frontend.Dockerfile` `[exists]` | `node:24` | `next build` → `next start` | 3000 | `clariva-frontend` | **Public** (via public ALB) |
| Backend | `backend.Dockerfile` `[exists]` | `node:24` | `prisma generate` + `nest build` → `start:prod` | 3000 | `clariva-backend` | **Public** (via public ALB) |
| Admin | `admin.Dockerfile` `[to-build]` | `node:24` | `next build` → `next start` | 3000 | `clariva-admin` | **Private** (internal ALB + VPN) |
| Politics ML | `ml.Dockerfile` `[to-build]` | `python:3.12-slim` | `pip install -r requirements.txt` → `uvicorn api.main:app` | 8000 | `clariva-ml` | **Private** (Cloud Map, no ALB) |
| campaign-worker | reuse `backend.Dockerfile` w/ worker command | `node:24` | same image, `CMD` = SQS consumer | — | `clariva-backend` | **Private** (no inbound) |

> **Improvement over the current `[exists]` Dockerfiles:** make them **multi-stage**
> (builder + slim runtime), use `npm ci` not `npm install`, run as a non-root user, and add a
> `HEALTHCHECK`. The current ones are single-stage `node:24` with `npm install` — fine to
> start, worth hardening before real prod.

---

## 2. Every AWS service we create, grouped by job

| Group | Services | Why |
|-------|----------|-----|
| **Networking** | VPC, subnets (3 tiers × 2 AZ), Internet Gateway, NAT Gateway, route tables, **VPC endpoints** | Private-by-default network; endpoints keep AWS-API traffic off the internet |
| **Edge / LB** | Public ALB + **WAF**, Internal ALB, target groups, ACM certs, Route 53 | One public door (`app.` / `api.`), one private door (admin) |
| **Compute** | ECS **Fargate** cluster, task definitions, services, **Cloud Map** namespace `clariva.local` | Runs the 4 services + worker; Cloud Map gives ML a private DNS name |
| **Registry** | ECR × 4 | Image storage the pipeline pushes, ECS pulls |
| **Data** | RDS PostgreSQL (`[exists]`), **RDS Proxy**, S3 (voicemail audio) | Managed DB + pooled connections + object storage |
| **Event backbone** | **EventBridge** bus, **EventBridge Scheduler**, **SQS** (+ DLQs), **SNS** | Reactive glue (see [ARCHITECTURE.md](ARCHITECTURE.md)) |
| **Serverless edge** | **Lambda** (webhook-normalizer, health-canary) | Verify webhooks; poll ML `/health` |
| **AI** | **Bedrock** (Claude Haiku) | ML asks for the 4 insight bullets with the AWS identity |
| **Secrets** | **Secrets Manager** (DB URL, `PYTHON_ML_INTERNAL_KEY`), **SSM Parameter Store** (vendor keys) | Encrypted, referenced by task defs — never plain-text env |
| **Identity** | IAM: GitHub **OIDC** provider, deploy role, ECS execution role, **per-service task roles** | Least-privilege badges |
| **Observability** | CloudWatch (logs/metrics/alarms), SNS routing to email + Slack | Someone gets paged when something breaks |
| **CI/CD** | GitHub Actions (`[exists]`) → OIDC → ECR → ECS | Same pipeline for all four services |

---

## 3. The VPC — where each service sits

**One VPC, three subnet tiers, across two AZs (HA).** Only the **public ALB** and **NAT**
live in public subnets. **Every container runs in a private subnet** — a "public-facing"
service just means the public ALB forwards to it; the task itself has no public IP.

```
VPC 10.0.0.0/16  ·  us-east-1  (AZ-a + AZ-b)

  ┌── PUBLIC subnets (10.0.0.0/24, 10.0.1.0/24) ──────────────────────────┐
  │   Public ALB + WAF   ·   NAT Gateway                                   │
  └───────────────────────────────────────────────────────────────────────┘
        │ (forwards, never exposes the tasks)
  ┌── PRIVATE-APP subnets (10.0.10.0/24, 10.0.11.0/24) ───────────────────┐
  │   ECS frontend :3000   ECS backend :3000   ECS admin :3000            │
  │   ECS ml :8000 (Cloud Map)   ECS campaign-worker                      │
  │   Internal ALB (admin only)   Lambda health-canary (VPC-attached)     │
  └───────────────────────────────────────────────────────────────────────┘
        │
  ┌── PRIVATE-DATA subnets (10.0.20.0/24, 10.0.21.0/24) ──────────────────┐
  │   RDS PostgreSQL   +   RDS Proxy                                       │
  └───────────────────────────────────────────────────────────────────────┘

  VPC Endpoints (interface/gateway): ECR, S3, Secrets Manager, SSM,
  SQS, SNS, CloudWatch Logs, Bedrock  →  AWS-API traffic stays private.
```

```mermaid
flowchart TB
  users[Users / Browser]
  admins[Admins]
  prov[Cartesia · Slybroadcast · Census/FEC]

  subgraph VPC["VPC 10.0.0.0/16 · us-east-1"]
    subgraph PUB["Public subnets a/b"]
      ALBP[Public ALB + WAF<br/>app. / api.]
      NAT[NAT Gateway]
    end
    subgraph APP["Private-app subnets a/b"]
      FE[ECS frontend :3000]
      BE[ECS backend :3000]
      ADM[ECS admin :3000]
      ML[ECS ml :8000<br/>Cloud Map clariva-ml.clariva.local]
      WK[ECS campaign-worker]
      ALBI[Internal ALB · admin]
      CAN[Lambda health-canary]
    end
    subgraph DAT["Private-data subnets a/b"]
      RDS[(RDS + RDS Proxy)]
    end
  end

  EB[EventBridge]
  SQS[SQS + DLQ]
  SCH[Scheduler]
  SNS[SNS clariva-alerts]
  S3[S3 audio]
  BR[Bedrock]
  LW[Lambda webhook-normalizer]

  users --> ALBP
  ALBP --> FE
  ALBP --> BE
  admins -->|Client VPN| ALBI --> ADM
  BE -->|X-Internal-Key| ML
  BE --> RDS
  ML --> RDS
  WK --> RDS
  ML --> BR
  prov -->|webhook| ALBP --> LW --> EB
  BE -->|arm timer| SCH --> EB --> SQS --> WK
  WK --> S3
  WK -->|via NAT| prov
  WK -.->|failures| SNS
  CAN --> ML
```

### Placement & firewall table (security-group chain)

| Service | Subnet tier | Public? | Reached via | Security group inbound from |
|---------|-------------|---------|-------------|------------------------------|
| **Public ALB** | public | yes | internet :443 | `0.0.0.0/0` (WAF in front) |
| **Frontend** | private-app | via ALB | `app.clariva.ai` | `:3000` from **public-ALB SG** |
| **Backend** | private-app | via ALB | `api.clariva.ai` | `:3000` from **public-ALB SG** |
| **Internal ALB** | private-app | no | VPN only | `:443` from **VPN/corp CIDR** |
| **Admin** | private-app | **no** | internal ALB | `:3000` from **internal-ALB SG** |
| **Politics ML** | private-app | **no** | Cloud Map DNS | `:8000` from **backend SG** + canary SG |
| **campaign-worker** | private-app | no | (pulls SQS) | **none** (no inbound) |
| **RDS Proxy → RDS** | private-data | **no** | in-VPC only | `:5432` from **backend / ML / worker SGs** |

**Key rules encoded here** (least privilege):
- The ML service's door opens **only** for the backend's badge — a Wisconsin client, the
  public internet, even the frontend cannot reach it directly.
- Admin is **not** on the public ALB at all. Admins reach it through **AWS Client VPN → the
  internal ALB**. (Alternative if VPN is overkill: put admin behind the public ALB but lock
  it with a WAF IP-allowlist + Cognito auth — less clean, note the trade-off.)
- Nothing talks to RDS except through the **RDS Proxy**, and only the three app SGs may.
- Managed services (EventBridge/SQS/SNS/S3/Secrets/Bedrock/ECR) are reached through **VPC
  endpoints**, so that traffic never leaves the AWS network or needs the NAT.
- The **NAT Gateway** is only for genuinely-external outbound calls: the worker reaching
  Cartesia/Slybroadcast, and the ML jobs fetching Census/FEC/news.

---

## 4. A request's journey through the VPC

**A) A dashboard page (read path)**
1. Browser → `app.clariva.ai` → **public ALB** → **frontend** task (private-app).
2. Browser → `api.clariva.ai` → **public ALB** → **backend** task (private-app).
3. Backend → **ML** at `clariva-ml.clariva.local:8000` (Cloud Map, private) with `X-Internal-Key`.
4. ML → **RDS Proxy** → RDS (private-data); ML → **Bedrock** (via VPC endpoint) for insights.
5. Response walks back out through the ALB. *ML and RDS were never on the internet.*

**B) A campaign send (event-driven write path)** — the Lambda/Scheduler/SQS/S3/SNS chain:
1. Manager → `api.clariva.ai` → backend: create campaign → **RDS** (SCHEDULED) + arms an
   **EventBridge Scheduler** one-time timer.
2. At launch time the Scheduler emits `CampaignDue` → **EventBridge** → **SQS campaign-exec**.
3. **campaign-worker** (private-app) consumes, fans contacts into **SQS contact-delivery**.
4. Per contact: worker → Cartesia TTS → **S3** (audio, via gateway endpoint) → **Slybroadcast**
   (external, out via **NAT**) → **RDS** (`RVM_SENT`, debit credit).
5. Slybroadcast delivery webhook → **public ALB** → **Lambda webhook-normalizer** (verifies
   signature) → **EventBridge** `RVMDelivered` → backend → **RDS** final status.
6. Any queue failure → **DLQ** → **SNS** `clariva-alerts` → email + `#clariva-alerts`.

**C) Weekly ML refresh:** **EventBridge Scheduler** (weekly) → EventBridge → ML **scheduled
ECS tasks** (FEC/BLS/news) → write `intel_*` → emit `Completed/Failed` → CloudWatch → SNS.

---

## 5. Terraform methodology

### 5.1 Module layout
```
terraform/
  bootstrap/            # remote state: S3 bucket + DynamoDB lock (run ONCE, local state)
  modules/
    network/            # VPC, subnets(3 tiers×2AZ), IGW, NAT, routes, VPC endpoints
    security/           # all security groups (the chain in §3)
    ecr/                # 4 repositories
    iam/                # OIDC provider, deploy role, ECS exec role, per-service task roles
    secrets/            # Secrets Manager + SSM parameters
    data/               # RDS Proxy, S3 buckets
    events/             # EventBridge bus, SQS + DLQs, SNS, Scheduler group
    alb/                # public ALB + WAF, internal ALB, listeners, target groups, ACM
    ecs/                # cluster, task defs, services, Cloud Map
    edge/               # Lambdas + EventBridge rules + Scheduler targets
    observability/      # log groups, metric alarms
  envs/
    prod/               # composes the modules; declares  backend "s3" { ... }
```

### 5.2 Apply order (this is a dependency graph, not a preference)

> ⚠️ **On "ECR → ECS → then VPC":** that order can't work — ECS services need the **VPC,
> subnets, ALB, secrets and RDS to already exist** before they can start. ECR *is*
> independent and can go early, but **the network must come before ECS.** Correct order:

```
0  bootstrap        remote state           (once, local state, then migrate)
1  network          VPC + subnets + NAT + endpoints
2  security         security groups (needs VPC)
3  ecr | iam | secrets   (independent-ish — can run together)
4  data             RDS Proxy + S3         (needs network + security)
5  events           EventBridge + SQS + SNS + Scheduler
6  alb              public + internal ALB  (needs network + security + certs)
7  ecs              cluster + task defs + services + Cloud Map   ← needs 1–6
8  edge             Lambdas + rules + scheduler targets
9  observability    log groups + alarms
── then CI/CD (GitHub Actions) builds images & deploys — images must exist in ECR first ──
```

### 5.3 Rules to bake in from day one
- **Remote state, never committed.** `terraform/terraform.tfstate` is currently tracked on
  `release-prod` and holds the IAM secret — move it to the S3 backend and `git rm --cached`.
  (See [README.md](README.md) D-02.)
- **OIDC, not access keys.** The pipeline uses an OIDC role; declare it in `iam/` and delete
  the legacy `github-actions-deployer` user. (README D-03.)
- **One state per env**, `plan` in CI on PRs, `apply` gated behind the `production`
  environment — same approval gate the deploy workflow already uses.
- **Tag everything** (`Project=clariva`, `Env=prod`, `ManagedBy=terraform`) for cost/audit.

---

## 6. Cost shape

Always-on pieces dominate: Fargate tasks (frontend/backend/admin/ml/worker), the NAT
Gateway (~$32/mo + data), RDS, and the two ALBs (~$16/mo each). Event services
(SQS/EventBridge/Scheduler/SNS) and Lambda are pay-per-use — cents at this scale. VPC
**interface** endpoints have a small hourly cost each, offset by lower NAT data charges and
a tighter security posture. Broadly consistent with the ML-migration figure in
[README.md §8](README.md#8-what-it-costs); the network hardening adds tens of dollars, not
hundreds.

---

*Companion visuals: [clariva-aws-architecture.html](clariva-aws-architecture.html) (system
map) and [clariva-transaction-traces.html](clariva-transaction-traces.html) (per-request
traces). Confirm every resource against the live console before treating it as built.*
