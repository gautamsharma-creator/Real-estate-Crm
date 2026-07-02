# Real Estate SMS CRM

A production-grade CRM for real estate sales teams: import leads, manage a pipeline,
send templated SMS campaigns, and track two-way conversations — built on Twilio's
official SMS API (not an unofficial/automated messaging client).

## Status: Phase 1 — Project Setup & Architecture ✅ (awaiting your approval to continue)

See [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) for the full system design and
[`docs/PHASES.md`](./docs/PHASES.md) for the build plan and current progress.

## Getting started (once you pull this locally)

```bash
npm install
cp .env.example .env       # fill in DATABASE_URL (Neon), TWILIO_*, NEXTAUTH_SECRET
npx prisma migrate dev     # created in Phase 2
npm run dev
```

Deploys as a single Netlify site — no separate worker or Redis to run, locally or
in production. See [`docs/ARCHITECTURE.md`](./docs/ARCHITECTURE.md) for how the
SMS sending queue works without a persistent server.

## Tech stack

| Layer          | Choice                                   |
|----------------|-------------------------------------------|
| Framework      | Next.js 14 (App Router) + TypeScript      |
| Styling        | Tailwind CSS, dark mode via class strategy|
| Hosting        | Netlify (single site, no extra servers)   |
| Database       | Neon (serverless Postgres) + Prisma ORM   |
| Auth           | NextAuth (credentials + role-based access)|
| SMS            | Twilio Programmable Messaging (official API) |
| Send queue     | DB-backed, driven by Netlify Scheduled Functions |
| Charts         | Recharts                                  |
| Forms/validation | react-hook-form + zod                   |
