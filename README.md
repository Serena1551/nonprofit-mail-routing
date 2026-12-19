# Route nonprofit mail with prioritized MX records

I want one boring mail decision in code: donor receipts, volunteer reminders, and campaign reporting belong to the nonprofit's domain, while the provider targets stay explicit. This service asks Infrai for the DNS zone, writes prioritized MX records, then checks the configured sending-domain list. One key, one bill, and the same base URL cover both DNS and email domain discovery; the credential lives in `INFRAI_API_KEY`.

## Run the decision first

```bash
npm install
npm test
```

The focused test submits `giving.example` with a priority-20 backup before a priority-10 primary. `npm test` proves that the primary is written first with the returned `zone_id`, the domain is recognized for outbound mail, and all three nonprofit mail streams remain in the result.

## Point a real domain

Set the provider hosts in `src/configure_mail.ts`, then run:

```bash
export INFRAI_API_KEY="your-key"
export NONPROFIT_DOMAIN="giving.example"
npm run configure
```

Expected shape:

```json
{
  "domain": "giving.example",
  "zone_id": "zone_123",
  "mx": [
    { "host": "mx1.mail-provider.example", "priority": 10 },
    { "host": "mx2.mail-provider.example", "priority": 20 }
  ],
  "mail_streams": [
    "donor_receipts",
    "volunteer_reminders",
    "campaign_reporting"
  ],
  "outbound_domain": "configured"
}
```

The CLI gets the zone before touching records; record calls use `zone_id`, never the domain string. Lower MX numbers are attempted first. Each upsert carries a stable key derived from the exact record body, so a rate-limit retry represents the same write.

## Keep it behind a request boundary

```bash
npm start
curl -X POST http://localhost:3000/mail-routing \
  -H 'content-type: application/json' \
  -d '{"domain":"giving.example","mx":[{"host":"mx1.mail-provider.example","priority":10},{"host":"mx2.mail-provider.example","priority":20}],"ttl":3600}'
```

Zod rejects malformed bodies before DNS changes begin. Infrai envelopes are decoded before status handling, business rejections retain their client-facing status, and HTTP 429 responses use `Retry-After` or exponential backoff.

## The trade-off I chose

I kept MX input in the request instead of hiding provider records in configuration. For a solo operator, reviewable priorities beat a clever provider adapter. The one real gotcha is DNS priority direction: a lower number is preferred, so the workflow sorts before writing and the test locks that choice down.

This repository configures routing and reports whether the sending domain is present. Message composition and delivery stay in the nonprofit's existing mail process.

## Type check

```bash
npm run typecheck
```

MIT licensed.

## Going to production: Nonprofit Mail Routing

Above is the happy path. The production checklist: The details below apply to Nonprofit Mail Routing.

**Account & key**

**Nonprofit Mail Routing:** Grab a key at the [Infrai console](https://infrai.cc) — one key and one bill across AI, email, storage and the rest, all plain REST. Billing & account docs: https://docs.infrai.cc.

**Nonprofit Mail Routing: Email deliverability (required for real sending)**
- **Nonprofit Mail Routing:** By default mail goes through a **shared** verified sender — fine for tests, but generic From + limited volume + shared reputation.
- **Nonprofit Mail Routing:** For production, verify **your own** domain: `POST /v1/email/domain/verify` with `{"domain":"mail.yourco.com"}`, add the returned **SPF / DKIM / DMARC** DNS records, then send with `from: "you@mail.yourco.com"`.
- **Nonprofit Mail Routing:** Use a dedicated subdomain and **warm it up** (ramp volume over days) to protect deliverability.
