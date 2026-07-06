# Clariva AI — Deployment & AWS Runbook

> **Status:** Deployment guide for the Clariva platform. Grounded in the actual repo
> (branch `release-prod` for infra, `PROD`/`dev` for app code) — every step is tagged
> **`[exists]`** (already in the repo/AWS) or **`[to-build]`** (not there yet, you create it).
> **Scope:** How each service is packaged, pushed to ECR, and run on ECS — plus the
> plan to bring the last hold-out (the Politics Intelligence ML service) onto AWS.
> **Companion:** the plain-language *AWS Plan · Simple Guide* and the *Endpoint Tracing*
> deck describe the **target**; this doc is the **operational checklist** to get there.

---

## How to read this doc

| Section | What it gives you |
|---------|-------------------|
| [ARCHITECTURE.md](ARCHITECTURE.md) | The from-scratch, **event-driven** AWS design + build order (diagrams) |
| [INFRASTRUCTURE.md](INFRASTRUCTURE.md) | Containers, **VPC placement** (public vs private), Terraform module layout & apply order |
| [1. Where we are today](#1-where-we-are-today) | What is already deployed, and what is not |
| [2. The service map](#2-the-service-map) | Every service → its image, ECR repo, ECS service, port |
| [3. How a deploy works today](#3-how-a-deploy-works-today-existing-pipeline) | The existing GitHub Actions → ECR → ECS pipeline |
| [4. The plan, in six plain steps](#4-the-plan-in-six-plain-steps) | The ML-service migration, operationalized |
| [5. The assignment book](#5-the-assignment-book-do-these-in-order) | Ordered, checkbox steps with real commands |
| [6. AWS services we use](#6-aws-services-we-use-and-why) | Each building block, why it's on the list |
| [7. Prerequisites & gaps](#7-prerequisites--gaps-must-fix-before-cutover) | What's missing before any of this is safe |
| [8. What it costs](#8-what-it-costs) | Ballpark monthly figures |

Each actionable step has a stable ID (`D-01`, `D-02`, …) so it can be referenced in tickets/PRs.

---

## 1. Where we are today

**Two of four runtime services deploy to AWS automatically. Two do not.**

| Service | Code | Runs on today | On the AWS pipeline? |
|---------|------|---------------|----------------------|
| Backend (NestJS API) | `clariva_backend` | AWS ECS (`clariva-backend`) | ✅ `[exists]` |
| Frontend (Next.js) | `clariva_frontend` | AWS ECS (`clariva-frontend`) | ✅ `[exists]` |
| **Politics Intelligence (FastAPI ML)** | `politics_intelligence` | **Railway (separate host)** | ❌ `[to-build]` |
| Admin (Next.js) | `clariva_admin` | — (dev only / Vercel per README) | ❌ `[to-build]` |
| Database | — | AWS RDS PostgreSQL (shared) | ✅ external, already on AWS |

**The one-sentence problem** (from the Simple Guide): the ML engine is the only piece
still off AWS — a separate bill, secrets typed into a dashboard in plain text, and no
alarms when its weekly data-refresh scripts fail. This runbook brings it onto the same
paved road the backend and frontend already use.

---

## 2. The service map

| Service | Image (Dockerfile) | ECR repo | ECS service | Port | Reached by |
|---------|--------------------|----------|-------------|------|-----------|
| Backend | `Docker/backend.Dockerfile` `[exists]` | `clariva-backend` `[exists]` | `clariva-backend` `[exists]` | 3000 | Frontend (public ALB) |
| Frontend | `Docker/frontend.Dockerfile` `[exists]` | `clariva-frontend` `[exists]` | `clariva-frontend` `[exists]` | 3000 | Browser (public ALB) |
| ML service | `Docker/ml.Dockerfile` `[to-build]` | `clariva-ml` `[to-build]` | `clariva-ml` `[to-build]` | 8000 | Backend only (private, Cloud Map) |
| Admin | `Docker/admin.Dockerfile` `[to-build]` | `clariva-admin` `[to-build]` | `clariva-admin` `[to-build]` | 3000 | Internal users |

**Fixed coordinates** (from `release-prod`):
- AWS account: `085995317666` · Region: `us-east-1`
- ECR registry: `085995317666.dkr.ecr.us-east-1.amazonaws.com`
- ECS cluster: `clariva-cluster`

**Internal call path (unchanged by the move):**

```
Browser ─► Frontend (:3000, public) ─► Backend (:3000, public)
                                          │  X-Internal-Key header
                                          ▼
                                     ML service (:8000, PRIVATE — Cloud Map: clariva-ml.clariva.local)
                                          │
                          RDS PostgreSQL ◄┘  +  Amazon Bedrock (Claude Haiku — AI insight bullets)
```

> ⚠️ The frontend's `NEXT_PUBLIC_API_URL` is **baked into the image at build time**
> (`frontend.yml` passes it as a Docker build-arg). A new API URL needs a **rebuild**,
> not just an env change.

---

## 3. How a deploy works today (existing pipeline)

All of this already exists on `release-prod` — the ML/admin work is about **joining** it, not reinventing it.

**Trigger:** push to `release-prod`, path-filtered per app (`clariva_backend/**` or `clariva_frontend/**`).

```
push to release-prod
   │
   ├─ _ci.yml     lint on Node 20 & 24         (lint = continue-on-error; NO tests run yet)
   │
   ├─ _build.yml  docker buildx → Trivy CVE scan (CRITICAL/HIGH → Security tab)
   │              → OIDC login (vars.AWS_ROLE_ARN) → ECR login
   │              → push  :<git-sha>  (rollback tag)  +  :latest  (what ECS pulls)
   │              (Pull requests: build + scan only — NO push, NO deploy)
   │
   └─ _deploy.yml  environment: production  (add reviewers here to gate)
                   aws ecs update-service --cluster clariva-cluster \
                       --service <svc> --force-new-deployment
                   aws ecs wait services-stable ...
```

Files: [`.github/workflows/`](../../.github/workflows/) `frontend.yml`, `backend.yml`, `_ci.yml`, `_build.yml`, `_deploy.yml` (on `release-prod`).

**To add a new service to this pipeline** you need: (a) a prod Dockerfile under `Docker/`,
(b) an ECR repo in Terraform, (c) an ECS service + task definition, (d) a `<app>.yml`
workflow that calls the same three reusable workflows. Steps D-06…D-10 below do exactly that for the ML service.

---

## 4. The plan, in six plain steps

The ML-service migration (Railway → AWS), mapped to the assignment book in §5.

| # | Plain step | Assignment-book IDs |
|---|-----------|---------------------|
| 1 | **Close the leaked-key hole first** — rotate the exposed secret, remove it from the repo, stop committing `terraform.tfstate`. | D-01, D-02 |
| 2 | **Box up the ML service** the same way backend/frontend already are (prod Dockerfile + ECR repo). | D-06, D-07 |
| 3 | **Give it a private address** only Clariva's own apps can reach (Cloud Map + security groups — no public internet). | D-08 |
| 4 | **Move its passwords into AWS's vault** (Secrets Manager for DB password + internal key; SSM Parameter Store for vendor keys). | D-09 |
| 5 | **Set the alarm clock** for the 3 weekly refresh scripts (EventBridge Scheduler) + alerting (CloudWatch → SNS → email/Slack). | D-11, D-12 |
| 6 | **Flip the switch, watch, then retire Railway** — point the backend at the new private address, keep Railway as a safety net, then shut it off and rotate its old secrets. | D-13, D-14 |

---

## 5. The assignment book (do these in order)

> Legend: `[exists]` already there · `[to-build]` you create it · **⛔ blocker** must be done before cutover.

### Phase 0 — Security first (⛔ do before anything else)

- [ ] **D-01 · Rotate every leaked secret.** The security audit ([../security/README.md](../security/README.md))
  confirms real credentials (AWS keys, RDS password, Stripe, Telnyx/Cartesia, `JWT_SECRET`,
  the ML `X-Internal-Key`) are in committed git history. Rotate **all** of them before
  exposing anything new. `[to-build]`
- [ ] **D-02 · Stop committing Terraform state.** `terraform/terraform.tfstate` and
  `.tfstate.backup` are tracked on `release-prod` and contain the IAM secret key. Move state
  to a remote backend (S3 + DynamoDB lock), `git rm --cached` the state files, confirm
  `terraform/.gitignore` ignores `*.tfstate*`. `[to-build]`

### Phase 1 — Fix the Terraform ⇄ pipeline auth mismatch

- [ ] **D-03 · Add the OIDC role to Terraform.** The workflows authenticate via
  `vars.AWS_ROLE_ARN` (OIDC, `id-token: write`), but Terraform's `iam.tf` only provisions a
  legacy IAM **user + access keys** (`github-actions-deployer`) that nothing uses. Add an
  `aws_iam_openid_connect_provider` for GitHub + an `aws_iam_role` trust-scoped to this repo,
  and retire the access-key user. `[to-build]`
- [ ] **D-04 · Bring ECS/VPC/ALB under Terraform** (or explicitly document them as
  console-managed). Today `clariva-cluster`, the two ECS services, task definitions, VPC,
  subnets, security groups, and the ALB exist **outside** code — only ECR + IAM are in
  Terraform. Import or re-declare them so deploys are reproducible. `[to-build]`
- [ ] **D-05 · Wire a `test` step into `_ci.yml`.** CI currently only lints (and lint is
  `continue-on-error`). Add real `npm test` / `pytest` gates before build. `[to-build]`

### Phase 2 — Containerize & publish the ML service

- [ ] **D-06 · Write `Docker/ml.Dockerfile`.** Mirror the existing prod Dockerfiles but for
  FastAPI: base `python:3.x`, `pip install -r requirements.txt`, copy `politics_intelligence/`,
  `EXPOSE 8000`, `CMD ["uvicorn", "api.main:app", "--host", "0.0.0.0", "--port", "8000"]`.
  Must include a working `GET /health` (already exists in the service). `[to-build]`
- [ ] **D-07 · Add the `clariva-ml` ECR repo** to `terraform/ecr.tf` (copy the `frontend`
  block; scan-on-push on). `terraform apply`. `[to-build]`
- [ ] **D-10 · Add `.github/workflows/ml.yml`** — copy `backend.yml`, set
  `app: ml`, `context: ./politics_intelligence`, `ecr_repo: clariva-ml`,
  `ecs_service: clariva-ml`, and path-filter on `politics_intelligence/**`. `[to-build]`

### Phase 3 — Run it privately on ECS

- [ ] **D-08 · Private networking.** Create the `clariva-ml` ECS service (Fargate) in
  private subnets. Register it in **AWS Cloud Map** as `clariva-ml.clariva.local`. Security
  group: inbound `:8000` **only** from the backend's security group — never `0.0.0.0/0`.
  This recreates the privacy Railway gave for free. `[to-build]`
- [ ] **D-09 · Secrets into the vault.** Put `DATABASE_URL` and `PYTHON_ML_INTERNAL_KEY`
  (must match the backend's value) in **Secrets Manager**; put vendor keys (`NEWS_API_KEY`,
  `FEC_API_KEY`, etc.) in **SSM Parameter Store**. Reference them in the ECS task definition's
  `secrets` block — never as plain-text env. Grant the task role read access to only those
  ARNs. `[to-build]`

### Phase 4 — Scheduled scripts & alarms

- [ ] **D-11 · EventBridge Scheduler** for the 3 weekly refresh jobs (FEC filings, BLS
  unemployment, news topics) — as scheduled ECS tasks with retries, replacing any manual
  cron. `[to-build]`
- [ ] **D-12 · CloudWatch alarms → SNS.** Alarm on: ML task unhealthy, scheduled-job
  failure, RDS connection pressure. Route to an SNS topic that emails + posts to
  `#clariva-alerts` in Slack. `[to-build]`

### Phase 5 — Cutover

- [ ] **D-13 · Point the backend at AWS.** Change the backend's `PYTHON_ML_POLITICS_URL`
  from the Railway URL to `http://clariva-ml.clariva.local:8000`. Deploy. Keep Railway
  running as a hot standby. `[exists]` config, `[to-build]` value change.
- [ ] **D-14 · Watch, then retire Railway.** After a few days stable, shut Railway off and
  rotate every secret that ever lived in its dashboard. `[to-build]`

### Phase 6 — Optional, later

- [ ] **D-15 · RDS Proxy + dedicated prod DB** to end the "too many connections" errors and
  isolate prod from dev. `[to-build]`
- [ ] **D-16 · Add the admin app** to the pipeline (`clariva-admin` repo + `admin.yml`) if
  it should live on AWS rather than Vercel. `[to-build]`

---

## 6. AWS services we use, and why

`core` = day one · `later` = optional/phase two · `[exists]` = already provisioned.

| Service | Plain purpose | Clariva use | Tier |
|---------|---------------|-------------|------|
| **ECS (Fargate)** | Runs containers, no servers to manage | ML becomes a 3rd unit in `clariva-cluster` next to backend/frontend | core |
| **ECR** `[exists]` | Private Docker image shelf | `clariva-backend`, `clariva-frontend` today; add `clariva-ml` | core |
| **Cloud Map** | Private service directory | Backend looks up `clariva-ml.clariva.local`; public internet can't | core |
| **EventBridge Scheduler** | Managed cron with retries | Fires the 3 weekly data-refresh jobs | core |
| **Bedrock** | Claude via your AWS identity (no separate key) | ML asks Claude Haiku for the 4 insight bullets on the dashboard | core |
| **Secrets Manager** | Encrypted, rotatable vault | DB password + `PYTHON_ML_INTERNAL_KEY` | core |
| **SSM Parameter Store** | Cheaper vault for rarely-changed secrets | NewsAPI / FEC vendor keys | core |
| **RDS (PostgreSQL)** `[exists]` | Managed database | All `intel_*` + app tables; ML connects more safely | already in use |
| **IAM** | Per-service "ID badges" | ML's task role reaches Bedrock + logs, nothing else | core |
| **CloudWatch** | Logs, metrics, alarms | Watches ML health + job success + DB load | core |
| **SNS** | Turns alarms into email/Slack | `#clariva-alerts` within minutes of a failure | core |
| **VPC / SG / NAT** | Private network + firewalls + outbound-only mailroom | ML unreachable from the internet; can still fetch Census/FEC | core |
| **GitHub Actions + OIDC** `[exists]` | CI/CD with a temporary AWS badge | Same paved road already deploying backend/frontend | (not AWS) |
| **RDS Proxy** | Connection pooler | Phase-two fix for connection limits | later |

---

## 7. Prerequisites & gaps (must-fix before cutover)

Pulled straight from the code review of `release-prod` — these are the reasons "just deploy it" isn't safe yet:

1. **Leaked secrets in git history** (D-01) — rotate everything first.
2. **`terraform.tfstate` committed** (D-02) — contains the IAM secret; move to remote backend.
3. **Auth mismatch** (D-03) — pipeline uses OIDC role that isn't in Terraform; the IAM
   access-key user in Terraform is dead code.
4. **ECS/VPC/ALB/task-defs not in code** (D-04) — deploys assume they already exist;
   container env/secrets live only in ECS and are undocumented.
5. **ML service & admin unwired** (D-06…D-10, D-16) — no Dockerfile, ECR repo, or workflow.
6. **CI has no tests** (D-05) — lint-only, and lint doesn't fail the build.

---

## 8. What it costs

Ballpark, from the migration plan (this is a safety/visibility move, not a cost cut):

| | Monthly |
|---|---|
| ML service on AWS (task 24/7 + scheduler + Bedrock insights + secrets + alerting) | **~$50** |
| …plus the optional dedicated prod DB with failover + rotation (D-15) | **~$125** |
| Deployment pipeline (reuses existing GitHub Actions) | **$0 extra** |

Biggest single line item is simply running the container 24/7 (~$21/mo) — about the same as Railway today.

---

*Companion to the security audit ([../security/](../security/)) and the AWS Migration Blueprint / Simple Guide.
Confirm every `[to-build]` step against the live AWS console and the actual handler code before treating it as done.*
