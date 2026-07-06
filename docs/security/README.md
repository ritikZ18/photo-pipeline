# Clariva AI — Security Audit

> **Status:** Internal security review of the Clariva AI platform (backend, frontend, admin, and the Politics Intelligence Python service).
> **Scope:** Source-level review of authentication/authorization, injection, XSS/CSRF, secrets management, infrastructure/Docker, architecture, and API design.
> **Nature:** Authorized review of first-party code. No exploitation was performed against production; findings are evidence-based from the source.

---

## How this folder is organized

| Doc | Contents |
|-----|----------|
| [ARCHITECTURE.md](ARCHITECTURE.md) | Services, ports, data flows, trust boundaries, threat model |
| [FINDINGS-backend.md](FINDINGS-backend.md) | NestJS backend — authn/authz + injection/data handling |
| [FINDINGS-python-intelligence.md](FINDINGS-python-intelligence.md) | FastAPI Politics Intelligence service |
| [FINDINGS-frontend-admin.md](FINDINGS-frontend-admin.md) | Next.js public frontend + admin app |
| [FINDINGS-infra-secrets.md](FINDINGS-infra-secrets.md) | Secrets management, Docker/infra, containers |
| [API-DESIGN.md](API-DESIGN.md) | API design issues, contract mismatches, error handling |
| [REMEDIATION.md](REMEDIATION.md) | Prioritized remediation roadmap |

Each finding has a stable ID (e.g. `BA-01`, `BI-01`, `PI-03`, `FE-01`, `INF-01`) used across docs.

---

## Executive summary

The platform has **solid foundations in some areas** — tenant isolation in the backend data services is consistently enforced by `accountId`, there is **no SQL injection** anywhere (Prisma query-builder + parameterized asyncpg throughout), the Stripe webhook signature is verified, the public `/v1` developer API has well-built API-key auth + idempotency + a safe error envelope, and the frontend uses a server-side cookie session (not JS-readable).

However, there are **several critical and high-severity issues** that an attacker could chain into account takeover, cross-tenant data theft, or campaign sabotage. The two highest-impact themes:

1. **Secrets are compromised.** Real production-grade credentials (AWS keys, RDS password, Stripe keys, Telnyx/Cartesia keys, `JWT_SECRET`, the ML internal key) exist in committed git history (pushed to the remote) and were additionally disclosed out-of-band. With the leaked `JWT_SECRET`, an attacker can forge session/admin tokens. **All secrets must be rotated.**
2. **MFA can be fully bypassed** by an attacker who has a password, via two independent flaws (a reusable MFA-pending token and a client-controlled `portal:'admin'` flag).
3. **Two webhooks (Telnyx SMS, Slybroadcast RVM) are unauthenticated**, allowing forged inbound SMS / consent / delivery events against any account whose contact phone or campaign/contact IDs can be guessed.

---

## Severity summary

| Severity | Count | Findings |
|----------|-------|----------|
| **Critical** | 5 | BA-01, BA-02, BI-01, INF-01, INF-02 |
| **High** | 11 | BA-03, BA-04, BA-05, BA-06, BI-02, PI-02, PI-03, FE-01, FE-02, FE-03, INF-03/04/05/08 (grouped) |
| **Medium** | 17 | BA-07, BA-08, BA-09, BA-10, BI-03, BI-04, BI-05, BI-06, PI-01, PI-04, PI-05, PI-07, FE-04, FE-05, FE-06, FE-07, INF-07/09/11 |
| **Low / Info** | many | BA-11, BA-12, BI-07/08/09, PI-06, PI-08, FE-08, FE-09, FE-10, INF-10, INF-12 |

> Counts approximate; some findings appear in multiple lenses (e.g. the unauthenticated webhooks are both a backend finding and an infra/threat-model finding).

---

## Top 10 issues to fix first

1. **INF-01 / INF-02 — Rotate every secret.** They are in git history and were disclosed. Treat all as compromised.
2. **BA-01 — MFA-pending temp token is a full session token** (MFA bypass).
3. **BA-02 — `portal:'admin'` request flag bypasses MFA** for any account.
4. **BI-01 — Telnyx SMS webhook has no signature verification** (forge consent/DNC for any contact).
5. **INF-08 — Same leaked `JWT_SECRET` signs admin + client tokens** → forge admin tokens.
6. **BA-04 — No token revocation** on logout / password change / lock.
7. **BI-02 — RVM webhook is unauthenticated** (forge campaign delivery results).
8. **PI-03 — Python service trusts `accountId` from the body** (cross-tenant IDOR if the internal key leaks).
9. **INF-04 — Local dev points at the shared cloud RDS** (a laptop can corrupt shared data).
10. **FE-01 / FE-03 — Admin token in localStorage + client-only auth gates.**

See [REMEDIATION.md](REMEDIATION.md) for the full prioritized plan.

---

## Methodology & scope notes

- Review covered: `clariva_backend` (NestJS, PROD branch), `clariva_frontend` (the full app on the `frontend-branding-page-ritik` branch), `clariva_admin`, and `politics_intelligence` (FastAPI).
- Database: a shared AWS RDS PostgreSQL instance used by both the backend (Prisma) and the Python service (asyncpg).
- Findings cite exact `file:line` evidence. Items marked **Info** were checked and found acceptable (documented so the next reviewer doesn't re-investigate).
- This is a point-in-time review; re-audit after remediation.