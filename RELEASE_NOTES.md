# META Reporting 7.0 — Released 1 December 2026

A full new static application, not an incremental patch to the older MP reporting dashboard.

### Backend changes applied to existing Supabase project

- Portfolio/member/asset hierarchy, metric catalogue, daily metrics and post records.
- Campaigns, ad sets, adverts and campaign-day advertising statistics.
- Multi-tenant RLS policies for public fictional data and authorised private user/member data.
- Private Meta connection metadata and a scheduled credential-aware sync queue.
- Protected `meta-v7-ingest` Edge Function for initial authorised asset discovery and selected metrics, with no Meta credentials installed.
- Ten-minute cron enqueue and worker invocation (inactive for real data until a real connection exists).
- 37 metric definitions, including candidate metrics marked `requires_verification` rather than claiming universal API availability.

### Website

- Narrow, text-only navigation: Overview, Analytics, Accounts & assets, Reports, Data & connections.
- Dense, original SaaS interface with charts, source explanations and reporting filters.
- 10-minute browser refresh, Supabase connection status and offline fictional fallback.
- Scope selector for entire portfolio, individual members and individual connected assets.
- Detailed weekly reporting: ten-week historical charts, 4-week trend comparison, platform breakdown, post details, advertising campaign objectives and methodology.
- PDF export via browser print; PowerPoint export as editable shapes and text.
- Supabase Auth sign-in pathway (real-user role flow remains to be tested end to end).

### Test evidence

- JavaScript syntax checks passed.
- Chromium local UI smoke tests passed for Overview, Analytics, Accounts, Reports, Data and sign-in modal.
- A seven-page PDF was generated from the browser report preview.
- An editable seven-slide PPTX was generated and ZIP integrity verified.
- Supabase anon-role RLS returned only the intentionally public fictional data; private connection records were not visible.

### Known remaining work

Real Meta OAuth and authorised account access; comprehensive API metric coverage; production-scale aggregation; private user end-to-end tests; scheduled delivery of v7-format reports; email / X / YouTube / TikTok integrations (none is part of Meta's Business Management APIs).
