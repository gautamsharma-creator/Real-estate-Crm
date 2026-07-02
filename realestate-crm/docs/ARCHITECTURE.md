# Architecture

## Deployment: Netlify only, no separate server

The app is built to deploy as a single Netlify site — Next.js frontend, API routes,
and the SMS sending engine all run as Netlify Functions. No Redis, no standalone
worker process, no second host to manage.

## Why Twilio instead of WhatsApp automation

Twilio Programmable Messaging is Meta/WhatsApp-alternative-free: it's a first-party,
carrier-grade SMS API. Two-way SMS (inbound replies), delivery status webhooks, and
number provisioning are all natively supported and documented, with no risk of an
account/number ban and no need to simulate human sending behavior. This is the same
category of API HubSpot/Salesforce-style tools use under the hood for SMS channels.

## Folder structure

```
src/
  app/                      # Next.js App Router routes
    (dashboard)/            # Authenticated app shell: dashboard, customers, campaigns...
    api/
      auth/                 # NextAuth route handlers (Phase 3)
    (auth)/                 # Sign-in pages
  components/
    ui/                     # Low-level primitives (button, card, dialog, table...)
    customers/               # Customer table, profile, filters
    campaigns/                # Campaign builder wizard
    dashboard/                # Charts, stat cards
    inbox/                    # Two-way conversation view
  lib/
    prisma.ts                # Prisma client singleton (Neon-aware)
    auth.ts                  # NextAuth config
    validation/               # zod schemas shared by forms + server actions
    sms/
      twilioClient.ts         # Twilio SDK wrapper
      templateRenderer.ts     # {{variable}} substitution engine
  server/
    actions/                  # Next.js server actions (customers, campaigns, templates)
netlify/
  functions/
    sms-queue-processor.ts    # Scheduled function: sends QUEUED CampaignRecipients
    twilio-inbound.ts         # Webhook: inbound SMS replies
    twilio-status.ts          # Webhook: delivery status callbacks
prisma/
  schema.prisma               # Phase 2
netlify.toml                  # Build config + scheduled function definition
docs/
  ARCHITECTURE.md             # This file
  PHASES.md                   # Build plan + approval log
```

## Deployment target: Netlify only

The whole app — frontend, API routes, and the SMS sending engine — runs on Netlify
with no separate always-on server. Two consequences that shape the design:

- **Database**: Netlify doesn't host Postgres, so the app connects to a hosted
  serverless Postgres — **Neon** — over its pooled connection string. Any
  Postgres-compatible host works (Supabase, Railway); Neon's serverless driver is
  just the best fit for short-lived Netlify Functions.
- **No persistent worker**: Netlify Functions are request/schedule-triggered and
  don't keep state between invocations, so the queue can't live in Redis/BullMQ
  in memory. It lives in the database instead (see below).

## Sending engine design (DB-backed queue, Netlify Scheduled Functions)

- Each customer in a campaign gets a `CampaignRecipient` row with a `status`
  (`QUEUED`, `SENDING`, `SENT`, `DELIVERED`, `FAILED`).
- A **Netlify Scheduled Function** (`netlify/functions/sms-queue-processor.ts`,
  configured in `netlify.toml` to run every minute) selects a small batch of
  `QUEUED` rows, sends each through Twilio, and writes back the result. Batch size
  and the schedule interval together act as the rate limiter — no in-memory queue
  needed.
- **Pause**: setting the parent `Campaign.status` to `PAUSED` is checked by the
  scheduled function before it claims any rows for that campaign — it simply skips
  them until resumed.
- **Resume**: flip `Campaign.status` back to `ACTIVE`; the next scheduled run picks
  up where it left off automatically.
- **Cancel**: bulk-update remaining `QUEUED` rows to `CANCELLED`.
- **Progress bar**: `COUNT(*) GROUP BY status` for the campaign — read directly
  from Postgres, so a refreshed browser, a redeploy, or a cold start never loses
  progress.
- **Retries**: `FAILED` rows below a `retryCount` threshold are re-queued by the
  same scheduled function on a later run, with exponential backoff tracked via a
  `nextRetryAt` timestamp.
- **Inbound replies & delivery status**: two more Netlify Functions
  (`twilio-inbound.ts`, `twilio-status.ts`) act as Twilio's webhook targets —
  see `netlify/functions/README.md`.

This trades a small amount of latency (up to ~1 minute between a message being
queued and actually sent, bounded by the schedule interval) for zero
infrastructure beyond Netlify + a hosted Postgres instance.

## Auth & roles

NextAuth with a credentials provider (email/password, bcrypt-hashed) and a `role`
field on `User` (`ADMIN`, `MANAGER`, `SALESPERSON`). Route handlers and server
actions check role via middleware + per-action guards. Audit log entries are
written for status changes, campaign sends, and data exports.
