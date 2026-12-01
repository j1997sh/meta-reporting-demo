# META Reporting 7.1 — Advanced Reporting Engine

Complete GitHub Pages-ready static website. Upload all root files, replacing v7.0. The Supabase schema and the existing analytics data from v7.0 are preserved. The three fictional demonstration report layouts in Supabase have also been updated to the new detailed section lists; no new database migration is required.

## Upgraded Report Studio

- 16 sections in the detailed Portfolio Weekly Review, using a finished Monday–Sunday reporting week.
- Templates: Portfolio Weekly Review, Member Weekly Review, Paid Social Performance, Content & Video Review.
- 10-week chart with individual weekly bars and four-week rolling averages (only when four real data points exist).
- Weekly and preceding-four-week comparisons for recorded metrics.
- Facebook and Instagram account breakdowns, video and Reels, content formats, selected post-level results, paid campaigns, ad-set/ad-creative inventory, member breakdown, and data availability.
- Editable three-column editorial annotations (What we've seen / Why it happened / What we're changing); calculations do NOT invent causes.
- Flexible section inclusion and ordering, with layout and commentary saved in local browser storage.
- Print / Save as PDF from the browser using A4-oriented print CSS; export editable PowerPoint slides; export analysis-ready CSV.
- Metric definitions and cautions for additive/non-additive metrics; no fake 90-day engagement score.

## Testing

`node --check app.js` completed successfully, and the build is designed for Chrome, Safari and Edge. Browser automation could not navigate localhost or file:// in this execution environment (ERR_BLOCKED_BY_ADMINISTRATOR), so the actual browser preview and exports should still be smoke-tested after GitHub Pages deployment. The previous v7.0 export generation was independently tested; this v7.1 PowerPoint implementation has NOT been verified with a live browser run.

## Current limits

- All public statistics remain fictional. Connecting a real Meta Business Portfolio and validating metric coverage still require Meta authorisation.
- The interactive detailed report generator is client-side. The older Supabase scheduled report worker uses a separate, simpler template engine; scheduled exports have NOT yet been upgraded to v7.1's 16-section output.
- Local layout and editorial notes are not centrally stored in Supabase.
- Metrics absent from ingestion cannot be fabricated: video retention, geographic insights, ad-set and ad-level breakdowns require verified API collection.
- The post comparison is based on observed engagement per reach and is not a calibrated equivalent of the 90-day post engagement score described in the supplied example report.

## Deployment

Extract ZIP and upload files from inside the folder to the GitHub repository root. No secrets may be committed. The only frontend key is the existing Supabase publishable key. The app refreshes from Supabase every ten minutes; this does not guarantee the source data has changed.
