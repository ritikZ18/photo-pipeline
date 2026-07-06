# Architecture & Threat Model

## Services

| Service | Tech | Container | Host port | Internal port | Source |
|---------|------|-----------|-----------|---------------|--------|
| Backend | NestJS (Node 22) | `clariva_backend` | `3000:3000` | 3000 | `clariva_backend` (PROD branch) |
| Politics Intelligence | FastAPI + asyncpg (Python 3.12) | `clariva_politics_intelligence` | *none* (`expose: 8000`) | 8000 | `../politics_intelligence` (sibling repo) |
| Public frontend | Next.js 16 / React 19 | `clariva_frontend` | `3001:3001` | 3001 | `.worktrees/frontend/...` (`frontend-branding-page-ritik` branch) |
| Admin | Next.js 16 / React 19 | `clariva_admin` | `3002:3002` | 3002 | `clariva_admin` |
| Database | AWS RDS PostgreSQL | external (cloud) | — | 5432 | `clariva-dev.*.rds.amazonaws.com` |

Orchestrated by `docker-compose.yml` + `start.sh`. The Python service is **not** published to the host (internal-only on the compose network).

## Data flows

```
                         ┌─────────────────────────────┐
   Browser (user) ──────▶│  frontend :3001 (Next.js)   │
                         │  - server cookie session     │
                         └───────────────┬─────────────┘
                                         │ httpOnly "token" cookie (withCredentials)
                                         ▼
   Browser (admin) ─────▶ admin :3002 ──▶│
   (Bearer in localStorage)              ▼
                         ┌─────────────────────────────────────────────┐
   Public API client ──▶│            backend :3000 (NestJS)            │
   (clv_… API key)      │  auth · campaigns · contacts · payments ·    │
                        │  intelligence proxy · /v1 developer API      │
                        └───┬───────────────────────┬──────────────┬───┘
                            │ Prisma                │ fetch +       │ Stripe / Telnyx /
                            │                        │ X-Internal-Key│ Slybroadcast / Cartesia / S3
                            ▼                        ▼              ▼
                ┌────────────────────┐   ┌──────────────────────┐  (external APIs;
                │  AWS RDS Postgres  │◀──│ politics_intelligence│   inbound webhooks
                │  (SHARED)          │   │  :8000 (FastAPI)     │   to backend)
                └────────────────────┘   │  asyncpg → SAME RDS  │
                            ▲            └──────────────────────┘
                            └──────── same DATABASE_URL ─────────┘
```

- **Browsers → backend:3000:** public frontend uses an httpOnly `token` cookie; the admin app uses a Bearer JWT stored in `localStorage`.
- **Public developer API → backend `/v1/:sector/*`:** Bearer `clv_…` API keys (bcrypt-hashed, indexed `keyId` lookup).
- **Backend → Python (`politics_intelligence:8000`):** over the compose network, authenticated with a single static `X-Internal-Key` (`PYTHON_ML_INTERNAL_KEY`).
- **Shared database:** both the backend (Prisma) and the Python service (asyncpg) connect to the **same** RDS with the **same** `DATABASE_URL`.
- **Inbound webhooks to the backend:** Stripe `/stripe/webhook` (HMAC-verified ✅), Telnyx `/telnyx/sms-webhook` (no verification ❌), Slybroadcast RVM `/campaigns/rvm-webhook` (no verification ❌).

## Trust boundaries (and where they are weak)

| Boundary | Control | Weakness |
|----------|---------|----------|
| Internet ↔ backend (3000/3001/3002 published) | JWT cookie / API key / guards | MFA bypassable (BA-01/02); unauth webhooks (BI-01/02) |
| Backend ↔ Python ML | single static shared key | no per-caller identity, no rotation, leaked in history (INF-05); Python trusts body `accountId` (PI-03) |
| "dev" ↔ "prod data" | — | **collapsed** — local dev points directly at the shared cloud RDS (INF-04) |
| Admin portal ↔ client portal | DB `isAdmin` re-check (good) | **same** `JWT_SECRET` signs both, and it is leaked (INF-08) |
| Container ↔ host | Docker | containers run as **root**, no resource limits, source bind-mounted (INF-11) |

## Key threat-model observations

- **Single shared secret blast radius.** One `.env` carries every secret and is shared into a second (less-hardened) container (INF-03). A compromise of the smaller Python service exposes Stripe/AWS/JWT secrets unrelated to ML.
- **Tenant isolation depends on the NestJS layer.** The Python service does no ownership check on `accountId` — bypass the backend (or leak the internal key) and any tenant's intelligence is readable (PI-03).
- **Webhooks are an unauthenticated write path** into the database for consent/DNC/delivery state (BI-01/02), directly impacting compliance records.
- **Stateless JWTs with no revocation** mean credential theft persists for the full token TTL even after logout/password change (BA-04).

## Positive architecture notes

- The ML service is correctly **not host-published** (internal-only).
- Backend `.dockerignore` excludes `.env`, so secrets are **not baked into images** (the leak is via git history + runtime `env_file`, not image layers).
- Per-sector ML routing is structured so a Politics request can only reach the Politics service (no cross-sector bleed by construction).