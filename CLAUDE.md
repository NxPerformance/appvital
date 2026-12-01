# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

Vitalissy ("Saúde & Performance") — a health/wellness app for clients of a clinic, with a personal-trainer and admin side. Portuguese (pt-BR) is the UI and commit-message language throughout; keep that consistent in new code, user-facing strings, and commit messages.

Two independent packages in one repo, each with its own `node_modules`/`package.json`/`tsconfig`:

- **Frontend**: Vite + React + TypeScript SPA at the repo root (`src/`).
- **Backend**: Express + TypeScript + Prisma + PostgreSQL API in `backend/`.

There is no shared-code package between them — the same business rules (e.g. phone-number format, injection-site lists) sometimes need a matching change in both `src/lib/*` and `backend/src/*` if they independently duplicate a constant or validation rule.

## Commands

Run frontend commands from the repo root, backend commands from `backend/`.

Frontend:
```sh
npm install
npm run dev              # Vite dev server on :8080, proxies /api to the deployed backend by default — see "Local full-stack dev" below
npm run build             # vite build — does NOT typecheck, just transpiles
npx tsc --noEmit -p tsconfig.app.json   # the actual typecheck; run this separately, build alone won't catch type errors
npm run lint
```

Backend:
```sh
cd backend
npm install
npm run prisma:generate
npm run prisma:migrate    # prisma migrate dev — creates a new migration from schema.prisma changes
npm run prisma:seed       # creates the dev admin user, achievements, and the Premium product
npm run dev               # tsx watch src/index.ts, serves on :3001 (GET /api/health to check)
npm run build              # tsc -p tsconfig.json
npx tsc --noEmit           # typecheck only
```

**There is no automated test suite in either package** (no test runner dependency, no `test` script). Verification in this codebase is manual: typecheck/build both packages, then exercise the change against a running local stack (curl for API behavior, a browser/Playwright for UI) before considering it done.

### Local full-stack dev

The frontend's Vite proxy for `/api` defaults to the **production** backend (`vite.config.ts`), not localhost. To run against a local backend, set `VITE_API_URL=http://localhost:3001/api` when starting the frontend dev server. The backend needs a local Postgres reachable at `DATABASE_URL` and a `JWT_SECRET` of 32+ characters (see `backend/.env.example`); `COOKIE_DOMAIN` must stay unset for local dev since cookies can't take a `Domain` attribute on `localhost`.

## Architecture

### Auth: httpOnly session cookie + double-submit CSRF

This is the one piece of plumbing that touches the most files and is easiest to get wrong when extending:

- Login/register (`backend/src/routes/auth.routes.ts`) issue two cookies via `backend/src/lib/auth-cookies.ts`: `vitalissy_session` (httpOnly, holds the JWT — never readable or sent by frontend JS) and `vitalissy_csrf` (plain, a random token).
- `backend/src/middleware/auth.ts`'s `requireAuth` reads the JWT from `vitalissy_session`, re-confirms the user still exists in the DB (not just that the JWT is valid), and on any `POST`/`PUT`/`PATCH`/`DELETE` also requires an `X-CSRF-Token` header that matches the `vitalissy_csrf` cookie value. The frontend (`src/lib/api.ts`) echoes that cookie back as the header automatically on every mutating request.
- `requireTrustedOrigin` (same file) additionally gates `POST /auth/login` and `/auth/register` specifically, since the CSRF cookie doesn't exist yet pre-login — it checks `Origin`/`Referer` against `CORS_ORIGIN`.
- **`COOKIE_DOMAIN`** (`backend/src/config/env.ts`) only matters when frontend and backend are deployed on different subdomains of the same site (e.g. `app.example.com` / `api.example.com` in production) — without a shared `Domain=.example.com` on the cookies, the readable CSRF cookie is invisible to frontend JS running on the other subdomain and every mutating request 403s. It must stay unset on `localhost` (can't take a leading-dot `Domain`) and on any same-host deploy. `CORS_ORIGIN` is the actual security boundary once cookies are domain-shared across subdomains — keep it to the exact frontend origin(s), never widen it casually.
- `requireAdmin` / `requireRole(role)` stack on top of `requireAuth` for role checks; roles live in `UserRoleAssignment`, not on `User` directly.

### Backend request lifecycle

- Every route handler is wrapped in `asyncHandler` (`backend/src/utils/async-handler.ts`) so a rejected promise reaches Express's error pipeline instead of hanging.
- Errors are thrown as `HttpError(status, message)` and resolved centrally by `backend/src/middleware/error-handler.ts`, which also auto-formats `ZodError` (400 + issues) and `MulterError` (400) — don't hand-roll try/catch + res.status in a handler, throw instead.
- Ownership checks ("this record exists but isn't yours") use the shared `assertOwner(ownerId, userId)` from `backend/src/utils/ownership.ts` — throws 403. One route (`appointments.routes.ts`) deliberately returns 404 instead when the appointment isn't the caller's, to avoid revealing the resource exists; that's intentional, not an inconsistency to "fix".
- API responses are snake_case; Prisma models are camelCase. The mapping is centralized in `backend/src/utils/serializers.ts` (`serializeProfile` is the canonical profile shape — admin and trainer views build on it rather than re-deriving fields, to avoid them drifting out of sync) — follow that pattern for any new entity with more than one view of the same data (admin vs. self vs. trainer, etc).
- `routes/index.ts` is the single place all routers get mounted under `/api/<name>`; `GET /api/health` also reports the build's git SHA (baked in at Docker build time) so a stale deploy is visible from the API response itself.

### Frontend routing and data

- Routes are defined in one place, `src/App.tsx`, as a `createBrowserRouter` tree. Three guard components wrap subtrees: `ProtectedRoute` (must be logged in → else `/onboarding`), `AdminRoute` (must have the `ADMIN` role → else `/`), `TrainerRoute` (must have `PERSONAL_TRAINER` → else `/`). Client-side guards are UX only — the backend enforces the real authorization on every route regardless.
- Every domain has a dedicated hook in `src/hooks/` (e.g. `useBioimpedance`, `useTrainer`, `useAdmin`) built on TanStack Query, and that hook owns the backend-shape → frontend-shape mapping for its domain. When two hooks need the same mapping (e.g. admin and self views of the same record), share it from `src/lib/` rather than re-implementing it per hook — see `src/lib/bioimpedanceRecord.ts` for the pattern.
- `src/lib/api.ts` is the only HTTP client; it handles `credentials: 'include'` and the CSRF header echo automatically, and exposes `resolveUploadUrl()` for turning a backend-relative `/uploads/...` path into an absolute URL against the API's own origin (needed since frontend and API can be on different hosts in production).
- Path alias `@/*` → `src/*` (both `tsconfig.app.json` and `vite.config.ts` — keep them in sync if it ever changes).

### Deploy topology

Production splits frontend and backend across hosts: frontend on Vercel (`app.vitalissy.com.br`), backend on a VPS via Easypanel (`api.vitalissy.com.br`), both sitting behind Cloudflare. This is why `COOKIE_DOMAIN`/`CORS_ORIGIN` above matter, and why `backend/src/app.ts` sets `app.set("trust proxy", 1)` — without it, IP-based middleware (the login rate limiter) would see every request as coming from the one reverse-proxy IP instead of the real client. See `docs/dokploy-vps.md` and `docs/hostinger-vps.md` for the deploy procedures themselves.

### Payments

Stripe is **not yet integrated** — `GET /api/payments/products` works, but checkout is a stub that returns "coming soon". `docs/payments-readiness.md` has the plan for the real integration; don't build out Stripe-specific code paths without checking whether that work has since landed.
