# Connecting a real Meta Business Portfolio

The new platform has an asset model, permissioned metric storage, scheduled job queue and an ingestion worker. It does **not** have access to your Meta account credentials or an approved Meta app. There are no real-account insights yet.

## Required setup

1. Create/configure a Meta for Developers app for your organisation and complete Meta's business verification or App Review where required.
2. Request only the permissions actually needed. Candidate permissions include `business_management`, `pages_read_engagement`, `read_insights`, and relevant Instagram and advertising read permissions. Their exact combination and Advanced Access requirements must be verified against the app and endpoints used.
3. Implement and test a secure Meta OAuth authorisation flow. Store any returned credentials **server-side** with a reference in Supabase Vault, never in GitHub Pages or ChatGPT messages.
4. Create a **private, non-demo** Supabase organisation/portfolio with authorised HQ and member users. Ensure asset permissions and RLS are verified before loading sensitive content.
5. Link the portfolio's Meta business identifier to a `meta_v7_connections` record, with a securely stored credential reference and an explicitly enabled connection. The 10-minute Supabase scheduler will then enqueue sync checks. Use the `meta-v7-ingest` Edge Function with server-only authentication.
6. Test the discovered owned/client Pages, Instagram professional accounts and ad accounts, then compare retrieved metrics with the current Meta Business Suite and Ads Manager.
7. Extend the ingestion mapping only when a metric's API availability, timestamp, deduplication and breakdown behavior have been verified.

**Important:** The current Edge worker covers the first stage of discovery and a small initial metric subset. It does not magically ingest every Business Suite asset or metric: pixels/datasets, lead forms, video details, comment text, individual ad creatives and all reporting breakdowns require additional endpoint-specific implementation and permissions. Some Business Manager UI data may never be accessible in API form.

## Ten-minute cadence

- Browser display: refreshes data every 10 minutes when visible.
- Supabase Cron `meta-v7-portfolio-sync-queue`: checks active, credentialed portfolios every 10 minutes.
- Supabase Cron `meta-v7-portfolio-ingestion`: calls the protected worker shortly afterward **only if there are queued jobs**.
- The source data's own freshness remains controlled by Meta and rate limits. `last_successful_sync`, job status and source timestamps must be displayed separately.

## Source-of-truth metrics

Keep direct API fields, derived calculations and permission-dependent fields separate. For example, Meta's ad-account `clicks` is **all clicks** and must not be silently substituted for `link_clicks`. Account reach is non-additive across accounts, date ranges and campaign levels.

## Reporting automation

Reports can already be created in the browser as PDF and editable PowerPoint. To finish the backend delivery pipeline, implement the new v7 renderer in an authenticated worker and connect it to portfolio-specific report templates, approval controls, private file storage and chosen delivery recipients. The older backend report worker is still tied to the earlier MP-specific schema.
