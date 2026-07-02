# Netlify Functions

Three functions replace what would otherwise be a persistent worker process:

- **`sms-queue-processor.ts`** (Phase 7) — scheduled every minute by `netlify.toml`.
  Reads a small batch of `CampaignRecipient` rows with status `QUEUED`, sends each
  via the Twilio SDK, writes back `SENT` or `FAILED` (with retry count). Because
  it's DB-driven, a campaign's progress is always just a `SELECT ... GROUP BY status`
  away — safe across redeploys, cold starts, and browser refreshes.

- **`twilio-inbound.ts`** (Phase 8) — webhook Twilio calls when a customer replies.
  Configured as the "A message comes in" webhook on your Twilio number/Messaging
  Service, pointed at `https://<your-site>.netlify.app/.netlify/functions/twilio-inbound`.
  Persists the reply, marks the customer as replied, triggers an in-app notification.

- **`twilio-status.ts`** (Phase 7) — Twilio's delivery status callback
  (queued → sent → delivered/undelivered/failed), used to keep `Message.status`
  accurate for the dashboard's delivery-rate metric.

Each will validate the Twilio request signature (`X-Twilio-Signature`) before
trusting the payload — required for any public webhook accepting writes.
