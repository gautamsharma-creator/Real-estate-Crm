# Build Phases

Each phase ships real, working code — no placeholders or mock data — and stops for
your approval before the next one starts.

- [x] **Phase 1 — Project setup & architecture** (this delivery)
- [ ] Phase 2 — Database schema (Prisma models: User, Customer, Tag, Project,
      Template, Campaign, CampaignRecipient, Message, Note, Notification, AuditLog)
- [ ] Phase 3 — Authentication & role-based access
- [ ] Phase 4 — Customer management (CRUD, search/filter, profile view)
- [ ] Phase 5 — Excel/CSV import with column auto-detection & dedup
- [ ] Phase 6 — Template engine & campaign builder wizard
- [ ] Phase 7 — SMS sending engine (Twilio + BullMQ queue, pause/resume/cancel)
- [ ] Phase 8 — Inbound replies (Twilio webhook, inbox UI, lead status updates)
- [ ] Phase 9 — Dashboard & analytics (Recharts, reply/delivery rates)
- [ ] Phase 10 — Testing, optimization, deployment guide

## Notes / decisions log

- Chose Twilio over WhatsApp automation (see ARCHITECTURE.md).
- Chose Netlify-only deployment: DB-backed send queue driven by Netlify Scheduled
  Functions instead of BullMQ/Redis + a standalone worker process.
- Database: Neon (serverless Postgres) so Prisma can run cleanly from short-lived
  Netlify Functions. Any Postgres-compatible host works if you prefer Supabase or
  Railway instead.
