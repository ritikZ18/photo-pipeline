# Campaign → RVM Delivery — Infrastructure v2 (Cartesia-aware)

> **Status:** v2 target design for the voicemail delivery pipeline — the part v1 under-
> specified. Grounds the event-driven flow in the **real backend** (`ExecutionService`,
> `CartesiaService`, `SlybroadcastService`, `S3Service`) and adds the three things the
> current code can't do at scale: a **launch lock**, **pre-generation of every contact's
> audio**, and **elastic scale-up** to thousands of concurrent calls — plus the
> **metrics loop** back to the dashboard.
> **Read with:** [ARCHITECTURE.md](ARCHITECTURE.md) · [INFRASTRUCTURE.md](INFRASTRUCTURE.md)
> (VPC placement) · [README.md](README.md) (checklist).

---

## 0. What the backend really does today (verified)

| Fact | Evidence |
|------|----------|
| One `@Cron(EVERY_MINUTE)` `tick()` runs everything | `execution.service.ts` — `generateSamples` → `executeDueCampaigns` → SMS → `pollStuckRvmStatus` → consent/idempotency |
| **T-30 makes ONE preview sample only** (placeholders *stripped*, no names) | `generateSamples()` → `generateSampleForCampaign` → S3 `…/campaigns/{id}/sample.wav` |
| **Per-contact audio is generated at LAUNCH (T-0)**, not T-30 | `processContact()` → `cartesia.generateSpeech()` per contact → S3 `…/voices/wav/{acct}/{campaign}/{contact}.wav` |
| **Audio format = WAV** (`container: wav`, `pcm_f32le`, 44.1 kHz) | `cartesia.service.ts` `generateSpeech` `output_format` → `s3.upload(key, buf, 'audio/wav')` |
| Delivery is per-contact `sendRvm(phone, signedUrl,…)` → `sessionId` → `RVM_SENT` | `processContact` → `slybroadcast.sendRvm` |
| Concurrency guard is an **in-memory `Set`** on a **single** instance | `private readonly runningCampaigns = new Set<string>()` |
| Contacts processed **100 at a time**, 50 ms apart, `Promise.all` per batch | `BATCH_SIZE = 100`, `BATCH_DELAY_MS = 50` |
| Disposition via Slybroadcast webhook; **reconcile cron** polls stuck `RVM_SENT` > 10 min | `rvm-webhook.controller.ts`, `pollStuckRvmStatus` |

**Why this can't scale to 10k concurrent:** all TTS + delivery happen on one Node process
during a single cron tick, and the "only run once" guarantee is an **in-memory Set** — the
moment you run 2+ ECS tasks, two workers can grab the same campaign, and a task crash mid-run
loses its place. **Answer to "mp4 or wav?": it's WAV today**, and WAV (lossless) is the right
master to keep in S3; transcode only if Slybroadcast requires a smaller codec.

---

## 1. The v2 pipeline, phase by phase

```mermaid
flowchart TD

  subgraph P0["Phase 0 - Deploy"]
    PUSH["Git push to GitHub Actions<br/>ECR to ECS<br/>Frontend, Backend, Admin, ML, Workers"]
  end

  subgraph P1["Phase 1 - Create and Lock (T-30)"]
    UI["User to Frontend to Backend<br/>Create campaign: SCHEDULED"]
    LOCK["EventBridge Scheduler at T-30<br/>Campaign becomes LOCKED"]
    GENQ[["SQS: tts-generation<br/>One message per contact"]]
    TTSW["ECS TTS worker<br/>Autoscaled<br/>Cartesia generateSpeech"]
    S3[("S3 per-contact WAV<br/>voices/wav/account/campaign/contact.wav")]
  end

  subgraph P2["Phase 2 - Execute (T-0)"]
    LAUNCH["EventBridge Scheduler at T-0<br/>CampaignDue event"]
    EXECQ[["SQS: campaign-exec"]]
    DBEV[("RDS<br/>Campaign RUNNING<br/>Campaign run record")]
    DELQ[["SQS: contact-delivery<br/>Batches of 10 to 20"]]
    DELW["ECS delivery worker<br/>Autoscaled"]
    SLY["Slybroadcast"]
    PHONE["End-user voicemail<br/>No ring"]
  end

  subgraph P3["Phase 3 - Metrics Loop"]
    WH["Slybroadcast webhook to ALB<br/>Lambda normalizer"]
    EB["EventBridge<br/>RVMDelivered or RVMFailed"]
    RDS2[("RDS<br/>Final delivery status")]
    CW["CloudWatch metrics<br/>Success and Miss per campaign"]
    FE["Frontend results dashboard"]
  end

  DLQ[["Dead-letter queue<br/>SNS alert"]]

  PUSH --> UI
  UI --> LOCK
  LOCK --> GENQ
  GENQ --> TTSW
  TTSW --> S3

  LOCK --> LAUNCH
  LAUNCH --> EXECQ
  EXECQ --> DBEV
  DBEV --> DELQ
  DELQ --> DELW

  S3 --> DELW
  DELW --> SLY
  SLY --> PHONE

  SLY --> WH
  WH --> EB
  EB --> RDS2
  RDS2 --> CW
  CW --> FE

  DELQ -. Failure .-> DLQ
```

### Phase 0 — Deploy
`git push` → GitHub Actions → OIDC → ECR → ECS. All services live, including the two new
**delivery workers** (`tts-worker`, `delivery-worker`) and the ML service.

### Phase 1 — Create, then **lock** and **pre-generate** (T−30)
1. User → Frontend → Backend: create campaign (`SCHEDULED`, consent/IP/UA/legal captured).
2. Backend arms an **EventBridge Scheduler** one-time event for **T−30**.
3. At T−30 the campaign is **LOCKED** — `status = LOCKED/PREPARING`, and the backend
   **rejects any further edits** to a locked campaign. *(This is the "freeze the whole system,
   no new changes" the current in-memory Set can't guarantee.)*
4. **Pre-generation fans out:** one **SQS `tts-generation`** message per contact →
   **`tts-worker`** ECS service (autoscaled on queue depth) calls **Cartesia** with the
   contact's personalized transcript → writes the WAV to **S3** → records the S3 key on the
   `campaign_contact` row. 10k contacts = 10k messages = workers scale out to hit Cartesia
   concurrently, and **every WAV is in S3 before launch**. *(Moves per-contact TTS from T-0 to
   T-30 — the big change vs today's `processContact`.)*

### Phase 2 — Execute + deliver (T−0)
5. **EventBridge Scheduler** fires `CampaignDue` at `scheduledAt` → **SQS `campaign-exec`**.
6. A worker consumes → confirms all WAVs ready → writes the **run record in RDS**
   (`campaign → RUNNING` — the "DB event") → **fans out delivery**: reads `campaign_contacts`
   (`READY`, each with its S3 WAV key) and enqueues **SQS `contact-delivery`** messages in
   **batches of 10–20**.
7. **`delivery-worker`** (autoscaled on `contact-delivery` depth) consumes each batch → reads
   the contact's **S3 signed URL** + phone from the DB event → calls **Slybroadcast**
   `sendRvm` → stores `sessionId`, sets `RVM_SENT`, debits credit.
8. **Slybroadcast** deposits the RVM directly into the recipient's voicemail — the phone never
   rings.

### Phase 3 — Metrics loop (Success / Miss → dashboard)
9. Slybroadcast disposition **webhook** → **public ALB** → **Lambda webhook-normalizer**
   (verify signature) → **EventBridge** `RVMDelivered` / `RVMFailed` → backend → **RDS** final
   status (`DELIVERED` / `VM_FULL` / `FAILED` / `UNDETECTED`).
10. Backend emits **CloudWatch** custom metrics — **Success** and **Miss** counts per campaign.
11. A **reconcile Lambda** (the v2 form of `pollStuckRvmStatus`) polls Slybroadcast for
    contacts stuck on `RVM_SENT` > 10 min — the webhook safety net.
12. Frontend's campaign-results view reads the aggregated status from RDS (+ CloudWatch
    dashboards) → shows the **Success / Miss** breakdown live.

---

## 2. AWS services this pipeline adds (on top of the base VPC)

| Service | Role in delivery | Where it sits ([INFRASTRUCTURE.md](INFRASTRUCTURE.md)) |
|---------|------------------|----------------------|
| **EventBridge Scheduler** | one-time T−30 (lock+pregen) and T−0 (launch) per campaign | managed |
| **SQS `tts-generation`** (+DLQ) | one msg/contact → parallel Cartesia calls | managed |
| **SQS `campaign-exec`** (+DLQ) | the launch trigger → run record | managed |
| **SQS `contact-delivery`** (+DLQ) | batched (10–20) delivery to Slybroadcast | managed |
| **ECS `tts-worker`** (Fargate, autoscaled) | calls Cartesia, writes WAV → S3 | private-app subnet; **NAT** out to `api.cartesia.ai` |
| **ECS `delivery-worker`** (Fargate, autoscaled) | reads S3 URL, calls Slybroadcast | private-app subnet; **NAT** out to Slybroadcast |
| **S3** | per-contact WAV + preview sample; signed URLs | gateway VPC endpoint |
| **Lambda webhook-normalizer** | verify + normalize Slybroadcast dispositions | ALB target |
| **Lambda reconcile-poller** | poll stuck `RVM_SENT` (replaces the cron) | VPC-attached, NAT out |
| **CloudWatch** | Success/Miss metrics, autoscale signals, alarms | managed |
| **SNS `clariva-alerts`** | DLQ / failure → email + Slack | managed |
| **Secrets Manager** | `CARTESIA_API_KEY`, Slybroadcast + Telnyx creds | via endpoint |

**Autoscaling:** both workers scale on the SQS `ApproximateNumberOfMessagesVisible` metric
(target-tracking) — 10k queued messages spins the fleet up, drains, then scales back to zero-ish.
This is the "spin up all backend services to scale the campaign" behaviour, done elastically
instead of on one cron process.

---

## 3. The lock — replace the in-memory Set

Today's run-once guarantee is `runningCampaigns: Set<string>` on a single instance. For a
scaled, event-driven system it must become **durable and distributed**:

- **Campaign edit lock:** a `status`/`lockedAt` column enforced by the backend — any mutation
  to a `LOCKED`/`RUNNING`/`PREPARING` campaign is rejected. This is the "no new changes once
  it's due" rule.
- **Run-once delivery:** rely on **SQS message dedup + visibility timeout** so a delivery
  message is processed once; make `processContact` **idempotent** on `campaignContactId`
  (the `idempotency_keys` table already exists) so a redelivery can't double-send or
  double-charge. For the campaign-level "only one worker starts this run", use a **DynamoDB
  conditional put** (or SQS FIFO with the campaign id as group id) instead of the in-memory Set.

---

## 4. What changes vs. today

| Today (single-cron monolith) | v2 (event-driven, elastic) |
|------------------------------|----------------------------|
| Per-contact TTS at **launch** inside `processContact` | Per-contact TTS **pre-generated at T−30** via `tts-generation` queue |
| `runningCampaigns` **in-memory Set** (one instance only) | Durable lock (DynamoDB / SQS FIFO) + idempotent workers |
| 100-at-a-time on **one** Node process | Autoscaled `tts-worker` + `delivery-worker` fleets on SQS depth |
| Delivery inline, per contact | Batched (10–20) via `contact-delivery` queue |
| Reconcile is a cron on the API | Reconcile **Lambda**; webhook verified at a Lambda edge |
| Success/Miss only in RDS | RDS **+ CloudWatch metrics** → live dashboard |
| A crash mid-run loses its place | Messages redelivered from SQS; failures → DLQ → SNS |

---

## 5. Open decisions (confirm before building)

1. **Pre-gen vs. just-in-time TTS.** Pre-generating all WAVs at T−30 (recommended) needs the
   full contact list frozen at T−30 and enough S3/Cartesia budget. Keeping TTS at T−0 is
   simpler but re-introduces launch-time latency. → pick per campaign size?
2. **Slybroadcast batch API.** Current `sendRvm` is per-contact. Confirm whether Slybroadcast
   exposes a true bulk endpoint (then a "batch of 10–20" is one call) or whether the batch is
   just SQS-level fan-out of single sends.
3. **Audio codec.** WAV is the S3 master. If Slybroadcast prefers MP3/µ-law for smaller
   payloads, add a transcode step in `tts-worker` (keep WAV, deliver the transcoded URL).
4. **Signed-URL TTL.** Today delivery URLs are signed for 24 h (`getSignedUrl(key, 86400)`) —
   confirm that outlives the longest Slybroadcast retry window.

---

*Companion visuals: [clariva-transaction-traces.html](clariva-transaction-traces.html) traces
the current (v1) campaign flow; this doc is the v2 target. Confirm every resource against the
live console and the real handler code before building.*
