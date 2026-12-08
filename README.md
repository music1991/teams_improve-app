# Teams Improve

> **University thesis project.** Teams Improve was developed as my final thesis project for the
> **Information Systems Engineering** degree at **UTN – Facultad Regional Tucumán**.
> The public demo has been taken down now that the thesis is finished; the source code remains here as a reference.

Full-stack web platform to **improve team performance**: task management, performance evaluations,
KPIs and analytics, training plans with ROI tracking, and real-time user presence.

## Features

- **Authentication** — registration with email verification code, login with JWT in httpOnly cookies,
  refresh tokens, password recovery by email, session guard and rate limiting.
- **Roles** — separate admin and user dashboards with protected routes and API endpoints.
- **Tasks** — task templates, assignment to users and progress tracking.
- **Evaluations** — evaluation templates, assignment, results view and an approval workflow.
- **Analytics** — user and team performance, team ranking and date-range filtering.
- **Training** — training lines, courses, certifications, providers and sectors, with an ROI dashboard.
- **Presence** — online users in real time through Socket.IO (see [teams_improve-service](https://github.com/music1991/teams_improve-service)).
- **Profile** — editable avatar (upload + crop or generated with DiceBear) and theme selector.

## Tech stack

| Layer | Technologies |
|---|---|
| Frontend | Next.js 15 (App Router), React 19, TypeScript, Tailwind CSS, shadcn/ui, Ant Design |
| Backend | Next.js API routes, JWT (`jose`), bcrypt, Zod validation |
| Data | PostgreSQL on Neon (`@neondatabase/serverless`) |
| Email | Resend |
| Real time | Socket.IO client + [teams_improve-service](https://github.com/music1991/teams_improve-service) backend |
| Testing | Jest + Testing Library (unit), Cypress (end-to-end) |
| Tooling | Turborepo monorepo, ESLint, Vercel |

## Project structure

```
apps/web/
├── src/app/(auth)/      # login, register, verify, forgot and reset password
├── src/app/(site)/      # admin and user dashboards, profile, users
├── src/app/api/         # REST endpoints: auth, dashboard, training, profile, users
├── src/components/      # dashboard, layout, profile, shared and UI components
├── src/lib/db/          # data access layer split by domain
├── src/__tests__/       # Jest unit tests
└── cypress/e2e/         # end-to-end tests (auth, roles, kanban, evaluations, ROI, presence)
```

## Getting started

Requirements: Node.js 20+, Yarn 1 and a PostgreSQL database.

```bash
yarn install
# create apps/web/.env.local with the variables below
yarn dev
```

| Variable | Description |
|---|---|
| `DATABASE_URL` | PostgreSQL connection string |
| `JWT_SECRET` / `JWT_EXPIRES` | Secret and lifetime of the session token |
| `RESEND_API_KEY` / `EMAIL_FROM` | Email delivery for verification and password reset |
| `ADMIN_EMAILS` | Comma-separated emails that get the admin role |
| `NEXT_PUBLIC_APP_URL` | Public URL of the app |
| `NEXT_PUBLIC_SERVICES_URL` | URL of the [teams_improve-service](https://github.com/music1991/teams_improve-service) backend |

### Tests

```bash
cd apps/web
yarn test          # unit tests (Jest)
yarn test:e2e:ci   # end-to-end tests (Cypress, headless)
```

## Git workflow

Each feature or fix lives in its own branch (`feature/*`, `fix/*`, `refactor/*`, `chore/*`), merged into
`test`; `test` is merged into `main` for every release, tagged `vX.Y.Z`.
