# Frontend & Admin Findings (Next.js 16)

Two apps: **Public frontend** (`.worktrees/frontend/clariva_frontend`, the full `frontend-branding-page-ritik` app) and **Admin** (`clariva_admin`).

| # | Title | Severity | App |
|---|-------|----------|-----|
| FE-01 | Admin JWT stored in `localStorage` (XSS-stealable) | **High** | Admin |
| FE-02 | Admin auth is entirely client-side — no server gate | **High** | Admin |
| FE-03 | Frontend route protection relies solely on `proxy.ts`; layouts never enforce | **High** | Frontend |
| FE-04 | `isPublicPath` over-broad `startsWith` matching | Medium | Frontend |
| FE-05 | No security headers / CSP | Medium | Both |
| FE-06 | Cookie session with no anti-CSRF protection | Medium | Frontend |
| FE-07 | Admin API base URL hardcoded to `http://localhost:3000` | Medium | Admin |
| FE-08 | Admin authorization trusts client-reported `isAdmin` | Low/Med | Admin |
| FE-09 | Sensitive error responses logged to console | Low | Admin |
| FE-10 | Dead `requireAuth` helper (false sense of protection) | Info | Frontend |

---

## FE-01 — Admin JWT stored in localStorage (XSS-stealable) — **High**
- **Location:** `clariva_admin/src/store/admin-auth.ts:5-31, 71`
- **Description:** The admin session token is persisted in `localStorage` (`TOKEN_KEY='clariva_admin_token'`) and re-attached as a Bearer header by an axios interceptor. An in-file comment claims this is "more secure," but `localStorage` is readable by any JS in the origin (unlike an httpOnly cookie).
- **Exploit:** Any XSS (malicious dep, future `dangerouslySetInnerHTML`, compromised script) runs `localStorage.getItem('clariva_admin_token')` and exfiltrates a full admin JWT. The admin panel exposes accounts, transactions, login history, PII → high impact.
- **Fix:** Move the admin session to an httpOnly/Secure/SameSite cookie set by the backend. If Bearer must stay, keep the token in memory only + short-lived access token + httpOnly refresh cookie.

## FE-02 — Admin auth is entirely client-side; no server-side gate — **High**
- **Location:** `clariva_admin/src/app/dashboard/layout.tsx:20-29`; no `middleware.ts`/`proxy.ts` in the admin app
- **Description:** Route protection is a client `useEffect` that calls `checkAuth()` and redirects on failure (`if (!user) return null`). No server middleware; page shells/RSC payloads are served before any auth decision.
- **Exploit:** Protection is cosmetic — bypassable by disabling JS or reading prefetched RSC payloads. The real boundary is entirely the backend API; any under-protected admin endpoint has no front-end defense in depth.
- **Fix:** Add a server-side gate (Next 16 `proxy.ts`/route handlers) validating the admin session before serving dashboard routes; ensure every `/admin/*` endpoint enforces `isAdmin` server-side.

## FE-03 — Frontend route protection relies solely on `proxy.ts`; layouts never enforce — **High**
- **Location:** `clariva_frontend/src/proxy.ts:37-51`; `src/app/(app)/layout.tsx` and `src/app/(app)/[sector]/layout.tsx` (no auth check); `src/lib/auth.server.ts:9-14` (`requireAuth()` defined but **never called**)
- **Description:** The only enforcement is the edge proxy, and it checks merely for the **presence** of a `token` cookie, not validity: `if (!token && !isPublicPath(pathname)) redirect('/login')`. Layouts don't independently validate, so a single matcher gap or a non-empty `token` value passes the gate.
- **Exploit:** Any non-empty `token` cookie renders protected dashboards; combined with FE-04, reachable protected content increases. No second layer.
- **Fix:** Call `requireAuth()` (validate signature/expiry against the backend) inside the `(app)`/`[sector]` server layouts.

## FE-04 — `isPublicPath` over-broad `startsWith` matching — **Medium**
- **Location:** `clariva_frontend/src/proxy.ts:12-35`
- **Description:** `PUBLIC_PREFIXES.some(p => pathname.startsWith(p))` — any path *beginning* with a public prefix is public. `/securityXYZ`, `/contact-anything`, `/demo/<protected>` bypass the gate; a future protected route named with a whitelisted prefix would be silently public.
- **Fix:** Match exact paths or segment boundaries (`pathname === p || pathname.startsWith(p + "/")`); prefer an allowlist of public route groups. Pair with FE-03.

## FE-05 — No security headers / CSP in either app — **Medium**
- **Location:** `clariva_frontend/next.config.ts` and `clariva_admin/next.config.ts` (both empty stubs); `vercel.json` has no `headers`
- **Description:** No `Content-Security-Policy`, `X-Frame-Options`/`frame-ancestors`, `X-Content-Type-Options`, `Referrer-Policy`, `Strict-Transport-Security`, or `Permissions-Policy`.
- **Exploit:** No CSP removes the strongest XSS mitigation (worsens FE-01); no `frame-ancestors` allows clickjacking; no HSTS allows SSL-strip.
- **Fix:** Add a `headers()` config (or `vercel.json headers`) to both apps with a strict CSP (no `unsafe-inline`/`unsafe-eval`), `frame-ancestors 'none'`, `nosniff`, `Referrer-Policy`, HSTS.

## FE-06 — Cookie-based session with no anti-CSRF protection — **Medium**
- **Location:** `clariva_frontend/src/lib/api.ts:4-7` (`axios.create({ baseURL, withCredentials: true })`); state-changing calls throughout
- **Description:** Cookies are sent on every request; state-changing operations (login, logout, `PATCH /auth/profile`, campaign + API-key creation) carry no CSRF token. Protection depends entirely on the backend cookie `SameSite`/Origin checks.
- **Exploit:** If the `token` cookie is `SameSite=None` (likely, given a separate API origin + `withCredentials`), a malicious page can issue authenticated cross-site POSTs (create a billable API key, change profile).
- **Fix:** Double-submit CSRF tokens or an Origin/`X-Requested-With` check on all state-changing backend routes; `SameSite=Strict` (or `Lax` + Origin validation) + `Secure`.

## FE-07 — Admin API base URL hardcoded to localhost — **Medium**
- **Location:** `clariva_admin/src/store/admin-auth.ts:4` (`const API = 'http://localhost:3000'`); every fetch in `clariva_admin/src/app/dashboard/**`
- **Description:** Unlike the frontend (`env.ts` reads `NEXT_PUBLIC_API_URL`), the admin app hardcodes a plaintext `http://` URL compiled into the bundle. In any non-local deploy it breaks or sends admin Bearer tokens over plaintext.
- **Fix:** Read the admin API base from an env var; require `https://`; fail closed if unset in production.

## FE-08 — Admin authorization trusts client-reported `isAdmin` — **Low/Medium**
- **Location:** `clariva_admin/src/store/admin-auth.ts:74-85, 111-118`
- **Description:** After login the client calls `/auth/me` and decides admin access from `meRes.data.isAdmin`. This is only a UX gate; safety depends on each `/admin/*` backend endpoint re-checking the role.
- **Exploit:** A regular user with a normal token skips the UI and calls `/admin/*` directly.
- **Fix:** Ensure every `/admin/*` endpoint authorizes server-side (the backend `AdminGuard` does — keep it). Treat the client check as cosmetic.

## FE-09 — Sensitive error responses logged to console — **Low**
- **Location:** `clariva_admin/src/app/dashboard/transactions/page.tsx:61`; `coupons/page.tsx:36,72`
- **Description:** `console.error('...', err.response?.data || err.message)` may surface transaction/internal error context in the browser console. No source-map suppression configured.
- **Fix:** Generic messages in production; gate verbose logging behind a dev flag; confirm source maps aren't deployed.

## FE-10 — Dead `requireAuth` helper — **Info**
- **Location:** `clariva_frontend/src/lib/auth.server.ts:9-14`
- **Description:** `requireAuth()`/`hasSessionCookie()` are implemented but never called — a maintainer may assume server-side auth exists (see FE-03).
- **Fix:** Wire it into the protected layouts or remove it.

## Checked & clean (evidence-based)
- **XSS sinks:** grep for `dangerouslySetInnerHTML|innerHTML|eval|new Function|document.write|outerHTML` → **no matches in either app**. All rendering is JSX-escaped.
- **Open redirect:** all `router.push`/`redirect` targets are hardcoded path templates; the only user-influenced one (`HeroEmailInput.tsx:11`) builds `/contact-sales?email=${encodeURIComponent(email)}` — fixed internal path.
- **Frontend token storage:** the frontend does **not** use `localStorage`/`sessionStorage` for the token; it relies on a backend-set cookie read server-side (correct model). The weakness is enforcement (FE-03/04), not storage. The admin app is the opposite (FE-01).
- **Secrets in bundle:** no API keys/secrets/`sk_`/`AKIA` hardcoded in client code; only `NEXT_PUBLIC_API_URL` (non-secret) and the admin localhost URL (FE-07).