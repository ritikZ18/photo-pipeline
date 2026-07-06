# Clariva AI — AWS Architecture (from scratch, event-driven)

> **Status:** Greenfield target design. Assumes **nothing exists in AWS yet** except the
> shared RDS database — no images built, no ECS, no VPC. This is what a clean,
> event-driven build looks like end to end, and the order to build it in.
> **Read with:** [README.md](README.md) (the step-by-step assignment book). This doc is
> the *shape*; the README is the *checklist*.
> **Diagrams:** Mermaid — renders on GitHub and most IDE markdown previews.

---

## 1. Design principles

| Principle | What it means here |
|-----------|--------------------|
| **Event-driven core** | Work is triggered by *events* (a campaign becomes due, a webhook arrives, a schedule fires) — not by services polling the database in a loop. Producers emit; consumers react. |
| **Private by default** | Only the ALB (frontend/backend) is public. The ML service, database, queues and workers live in private subnets, reachable only inside the VPC. |
| **Least privilege** | Every task/Lambda gets its own IAM role scoped to exactly the queues, secrets, and tables it touches — no shared master key. |
| **Immutable, reproducible** | Images tagged by git SHA in ECR; all infra in Terraform (remote state). A deploy is "point ECS at a new image", nothing hand-clicked. |
| **Observable** | Every event flow has a DLQ + a CloudWatch alarm → SNS → email/Slack. Failures page a human within minutes, not days. |

---

## 2. The whole picture

```mermaid
flowchart TB
    subgraph Internet
      U[Browser / API clients]
      SLY[Slybroadcast RVM]
      TLX[Telnyx SMS]
      GH[GitHub Actions]
    end

    subgraph AWS["AWS · us-east-1 · acct 085995317666"]
      direction TB
      ALB[Application Load Balancer<br/>public]

      subgraph PUB["Public subnets"]
        NAT[NAT Gateway]
      end

      subgraph PRIV["Private subnets (2 AZs)"]
        FE[ECS: clariva-frontend<br/>:3000 Next.js]
        BE[ECS: clariva-backend<br/>:3000 NestJS]
        ML[ECS: clariva-ml<br/>:8000 FastAPI<br/>Cloud Map clariva-ml.clariva.local]
        WK[ECS: campaign-worker<br/>SQS consumer]
        RDS[(RDS PostgreSQL<br/>+ RDS Proxy)]
      end

      subgraph EVENTS["Event backbone"]
        EB[EventBridge bus<br/>clariva-events]
        SCH[EventBridge Scheduler]
        Q1[[SQS: campaign-exec]]
        Q2[[SQS: contact-delivery]]
        DLQ[[SQS: DLQs]]
        SNS[SNS: clariva-alerts]
      end

      subgraph EDGE["Event edge (Lambda)"]
        LW[Lambda: webhook-normalizer]
        LC[Lambda: health-canary]
      end

      ECR[(ECR: backend/frontend/ml/admin)]
      SEC[Secrets Manager + SSM Param Store]
      S3[(S3: voicemail audio)]
      BR[Amazon Bedrock · Claude Haiku]
      CW[CloudWatch logs/metrics/alarms]
    end

    U --> ALB --> FE --> BE
    BE -->|X-Internal-Key| ML
    ML --> RDS
    BE --> RDS
    ML --> BR

    SLY & TLX --> ALB --> LW --> EB
    BE -->|CampaignDue schedule| SCH
    SCH --> EB
    EB --> Q1 --> WK --> Q2 --> WK
    WK --> S3
    WK --> SLY
    WK --> RDS
    Q1 & Q2 -. failures .-> DLQ --> SNS
    LC --> ML
    CW --> SNS
    GH -->|OIDC push :sha/:latest| ECR --> FE & BE & ML
    BE & ML --> SEC
```

**Reading it:** the left/top is anything outside AWS. Inside, only the **ALB** faces the
internet. Everything reactive hangs off the **event backbone** (EventBridge + SQS +
Scheduler + SNS). ECS runs the long-lived services; Lambda handles the thin, spiky
event-edge work (normalizing webhooks, health canary).

---

## 3. Event catalog

The contract of the system. Every event has one producer, one bus/queue, and defined consumers.

| Event | Producer | Transport | Consumers | Replaces (today) |
|-------|----------|-----------|-----------|------------------|
| `CampaignScheduled` | Backend (on form submit) | EventBridge Scheduler (one-time at launchTime) | — (arms the timer) | rows sitting `SCHEDULED` |
| `CampaignDue` | Scheduler (fires at launchTime) | EventBridge → **SQS campaign-exec** | campaign-worker | the every-minute polling cron |
| `ContactBatchReady` | campaign-worker (fan-out, credit-capped) | **SQS contact-delivery** | campaign-worker (delivery) | in-process loop |
| `RVMDispatched` | campaign-worker (after Slybroadcast accept) | EventBridge | analytics, DB update | inline `UPDATE` |
| `RVMDelivered` / `RVMFailed` | Slybroadcast webhook → Lambda | ALB → Lambda → EventBridge | DB update, alarms | unauth webhook → direct `UPDATE` |
| `SMSReceived` | Telnyx webhook → Lambda | ALB → Lambda → EventBridge | consent/reply handler | unauth webhook |
| `DataRefreshDue(FEC\|BLS\|news)` | EventBridge Scheduler (weekly) | EventBridge → ECS scheduled task | ML refresh job | manual/hand-set cron |
| `DataRefreshCompleted` / `Failed` | ML refresh job | EventBridge → CloudWatch/SNS | alerting | *nothing — silent failures* |
| `DeployRequested` | git push to `release-prod` | GitHub Actions | build → ECS | (already event-driven) |

**Why this matters:** the two biggest reliability wins are turning the **campaign
execution cron** (polls the DB every 60s) into a **scheduled event + queue** (fires
exactly when due, retries via SQS, dead-letters on failure), and giving the **weekly ML
scripts** real `Completed/Failed` events so a silent failure becomes a Slack page.

---

## 4. Key event flows

### 4.1 Campaign → voicemail (event-driven rewrite of the polling cron)

```mermaid
sequenceDiagram
    participant Mgr as Campaign manager
    participant BE as Backend (NestJS)
    participant SCH as EventBridge Scheduler
    participant Q1 as SQS campaign-exec
    participant WK as campaign-worker
    participant Q2 as SQS contact-delivery
    participant TTS as Cartesia + S3
    participant SLY as Slybroadcast
    participant DB as RDS

    Mgr->>BE: POST /:sector/campaigns (CSV + consent)
    BE->>DB: INSERT campaign(SCHEDULED) + campaign_contacts(PENDING)
    BE->>SCH: create one-time schedule @ launchTime  (CampaignScheduled)
    Note over SCH: no polling — the timer fires itself
    SCH-->>Q1: CampaignDue (at launchTime)
    Q1->>WK: consume
    WK->>DB: campaign -> EXECUTING; read due contacts (credit-capped)
    WK-->>Q2: one message per contact (ContactBatchReady)
    loop each contact
      Q2->>WK: consume
      WK->>TTS: personalize -> audio -> S3 pre-signed URL
      WK->>SLY: dispatch RVM (phone + URL)
      WK->>DB: rvmStatus=RVM_SENT; debit credit
    end
    SLY-->>BE: webhook: delivered / VM_FULL / failed
    BE->>DB: rvmStatus=DELIVERED|VM_FULL|FAILED
    Note over Q1,Q2: any failure -> DLQ -> SNS alert (no more silent drops)
```

### 4.2 Inbound webhooks (Slybroadcast / Telnyx) — normalized at the edge

```mermaid
flowchart LR
    SLY[Slybroadcast] & TLX[Telnyx] --> ALB
    ALB --> LW[Lambda webhook-normalizer<br/>verifies signature]
    LW -->|valid| EB[EventBridge: RVMDelivered / SMSReceived]
    LW -->|bad sig| REJ[401 + CloudWatch metric]
    EB --> BE[Backend handler] --> DB[(RDS)]
```
> Fixes a real audit finding: today these webhooks are **unauthenticated**. The Lambda
> normalizer verifies the provider signature *before* any event is emitted.

### 4.3 Weekly ML data refresh — scheduled, retried, alerted

```mermaid
flowchart LR
    SCH[EventBridge Scheduler<br/>weekly cron] --> EB[EventBridge]
    EB --> T1[ECS task: FEC filings]
    EB --> T2[ECS task: BLS unemployment]
    EB --> T3[ECS task: news topics]
    T1 & T2 & T3 --> DB[(intel_* tables)]
    T1 & T2 & T3 -->|Completed/Failed| EB
    EB --> CW[CloudWatch] --> SNS[SNS clariva-alerts] --> Slack[Email + #clariva-alerts]
```

### 4.4 Deploy (already event-driven — git push is the event)

```mermaid
flowchart LR
    push[git push release-prod] --> GH[GitHub Actions]
    GH --> CI[lint/test] --> BUILD[buildx + Trivy]
    BUILD -->|OIDC| ECR[(ECR :sha / :latest)]
    ECR --> DEP[ecs update-service --force-new-deployment]
    DEP --> ECS[ECS rolls out, waits stable]
```

---

## 5. Build order (from zero)

Build bottom-up: nothing above a layer works until the layer under it exists. Each row
lists the **Terraform resource types** so it maps straight to `.tf` files.

| # | Layer | Build | Terraform resources |
|---|-------|-------|---------------------|
| **L0** | **Remote state** | S3 bucket + DynamoDB lock table for Terraform state (before anything else — never local/committed state). | `aws_s3_bucket`, `aws_dynamodb_table`, `backend "s3"` |
| **L1** | **Network** | VPC, 2 public + 2 private subnets across AZs, IGW, 1 NAT GW, route tables, base security groups. | `aws_vpc`, `aws_subnet`, `aws_internet_gateway`, `aws_nat_gateway`, `aws_route_table`, `aws_security_group` |
| **L2** | **Registry** | ECR repos: `clariva-backend`, `clariva-frontend`, `clariva-ml`, `clariva-admin` (scan-on-push). | `aws_ecr_repository` |
| **L3** | **Identity** | GitHub **OIDC provider** + deploy role (scoped to this repo); ECS **task-execution** role + per-service **task roles**. | `aws_iam_openid_connect_provider`, `aws_iam_role`, `aws_iam_role_policy` |
| **L4** | **Secrets** | Secrets Manager: `DATABASE_URL`, `PYTHON_ML_INTERNAL_KEY`. SSM Param Store: `NEWS_API_KEY`, `FEC_API_KEY`. | `aws_secretsmanager_secret`, `aws_ssm_parameter` |
| **L5** | **Data** | Confirm RDS in private subnets; add **RDS Proxy** + its SG (backend/ML/worker SGs only). S3 bucket for voicemail audio. | `aws_db_proxy`, `aws_s3_bucket` |
| **L6** | **Event backbone** | EventBridge bus `clariva-events`; SQS `campaign-exec`, `contact-delivery` + DLQs; SNS `clariva-alerts`; EventBridge Scheduler group. | `aws_cloudwatch_event_bus`, `aws_sqs_queue`, `aws_sns_topic`, `aws_scheduler_schedule_group` |
| **L7** | **Compute** | ECS Fargate cluster `clariva-cluster`; task defs + services for frontend, backend, ml, admin, campaign-worker; **Cloud Map** namespace `clariva.local` for the ML service; ALB + listeners + target groups (frontend/backend only). | `aws_ecs_cluster`, `aws_ecs_task_definition`, `aws_ecs_service`, `aws_service_discovery_*`, `aws_lb*` |
| **L8** | **Event edge** | Lambdas: `webhook-normalizer`, `health-canary`; EventBridge rules + Scheduler targets wiring events→queues/tasks. | `aws_lambda_function`, `aws_cloudwatch_event_rule`, `aws_scheduler_schedule` |
| **L9** | **Observability** | CloudWatch log groups per service; alarms (task unhealthy, DLQ depth > 0, job failed, RDS connections) → SNS; X-Request-Id in logs. | `aws_cloudwatch_log_group`, `aws_cloudwatch_metric_alarm` |
| **L10** | **CI/CD** | `<app>.yml` workflows (backend/frontend/ml/admin) → `_ci`/`_build`/`_deploy` reusable workflows already on `release-prod`. | GitHub Actions (not Terraform) |

**Images (do before L7 can run):** write `Docker/{backend,frontend,ml,admin}.Dockerfile`,
build, and push `:latest` to each ECR repo — otherwise ECS services have nothing to pull.

---

## 6. What changes vs. today

| Today | Event-driven target |
|-------|--------------------|
| `ExecutionService` cron polls the DB **every 60s** for due campaigns | EventBridge Scheduler fires a **one-time event at launchTime** → SQS |
| Contact delivery is an in-process loop; a crash mid-run loses progress | Each contact is an **SQS message** — retried independently, dead-lettered on failure |
| Slybroadcast/Telnyx webhooks are **unauthenticated**, write DB directly | Verified at a **Lambda edge**, emitted as events, then handled |
| Weekly FEC/BLS/news scripts on a hand-set timer, **fail silently** | Scheduled events with `Completed/Failed` → **CloudWatch → SNS → Slack** |
| ML service on Railway, secrets in a plain-text dashboard | ECS private service (Cloud Map) with secrets in the **vault** |
| ECS/VPC/ALB exist (if at all) **outside code** | Everything in **Terraform** with remote state |

---

## 7. Cost shape

Event-driven pieces are cheap because they're **pay-per-use**: SQS/EventBridge/Scheduler
are fractions of a cent per message; Lambda edge functions are near-free at this traffic.
The cost is dominated by the always-on Fargate tasks + NAT Gateway + RDS — consistent
with the ~$50/mo ML-migration figure in [README.md §8](README.md#8-what-it-costs). Adding
the event backbone does **not** materially move that number.

---

*Confirm every resource against the live console before treating it as built. Producer/
consumer names here are the target contract — align them with the actual handler code in
`clariva_backend` and `politics_intelligence` as you implement each flow.*
