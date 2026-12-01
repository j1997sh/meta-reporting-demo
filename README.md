# META Reporting 7.0 — Business Portfolio Intelligence

A fresh, standalone rebuild for the existing GitHub Pages deployment. The application uses a public fictional Supabase Business Portfolio by default and has a secure sign-in path for authorised private Supabase portfolios. It does not attempt to reuse the previous UI or the previous MP-specific demo data model.

## Install on GitHub Pages

1. Extract `META_Reporting_7_0_Business_Portfolio_Rebuild.zip`.
2. Upload **all files from inside the extracted folder** into the root of the existing `j1997sh/meta-reporting-demo` repository. Keep `index.html`, `app.js`, `styles.css`, `demo-fallback.js`, `jszip.min.js`, `pptxgen.min.js` and `.nojekyll` together.
3. Commit the changes. The existing GitHub Pages URL remains `https://j1997sh.github.io/meta-reporting-demo/`.
4. Open the website and confirm the top-right status says `Updated HH:MM` rather than `Offline local demo`.
5. Use **Accounts & assets** to inspect the sample Business Portfolio. Use **Reports** to preview the complete report, select sections, add context, print to PDF or export editable PowerPoint.

The existing Supabase project `hlwqgzhtmhmwfywiiwdx` was extended in place. No manual SQL is needed for this specific project. No other Supabase project or existing MP data was deleted or overwritten.

## How the application works

- **Overview:** followers, organic views, post totals, spend, 10-week charts with four-week rolling-average lines, account/channel breakdown and post detail.
- **Analytics:** organic social, audience growth, video, advertising (including campaign-level figures) and post explorer.
- **Accounts & assets:** portfolio members and their Facebook Pages, Instagram accounts, ad accounts, pixels/datasets; campaign/ad-set/advert inventory.
- **Reports:** 7-section reporting template based on the information architecture of the supplied CCHQ weekly report. Live browser report preview; print/PDF; editable PowerPoint export with seven corresponding slides. Report contents are derived from the selected dataset and weekly date range. Human commentary can be added, without automatically inferring the causes of movements.
- **Data & connections:** 37 metric definitions, source/aggregation/availability flags, and clear connection readiness indicators.
- **Automatic refresh:** while the page is open and visible, the browser queries Supabase every 10 minutes. A separate 10-minute backend job queue has also been installed for **future** authorised Meta connections. The job queue contains zero real connections today; there is no live Meta data to update.
- **Access:** `Sign in` uses Supabase Auth. When an authorised private portfolio is available, the user sees records permitted by Supabase RLS. HQ owns the portfolio; member-specific access is linked through `meta_portfolio_member_access`. Real signed-in cross-role access still needs an end-to-end test with actual invited accounts before production use.
- **Offline fallback:** if Supabase is temporarily unreachable, an explicitly labelled bundled fictional dataset allows the demo to remain browsable. This is NOT live or current Meta data.

## What is connected today

- Existing Supabase database: **yes**.
- Fictional example data: **yes** — 8 members, 26 Business assets, 15,456 daily metric records, 3,328 sample posts, 24 campaigns, 48 ad sets, 96 adverts and 2,208 campaign-day records.
- Supabase metric catalogue: **yes**, 37 source/availability definitions.
- Supabase Edge Function `meta-v7-ingest`: **deployed**, protected by a server-side worker token. It prepares permitted asset discovery and a small supported-metric subset, but cannot ingest any real data before the Business Portfolio has an authorised, securely stored credential.
- Database queue: **yes**, checks for eligible connected portfolios every 10 minutes; Edge worker invokes one minute after each queue check if any jobs exist.
- Meta Business Portfolio OAuth / token authorisation flow: **not yet configured**. Requires a Meta app, API permissions and approval. Do not put tokens in public JavaScript or the GitHub repository.
- Historical Meta post, advertising, Instagram and geographic metrics: **not yet verified with a real account**.
- Automatic delivery of the new v7 report format by email: **not yet implemented**. Browser PDF and PowerPoint exports work; the earlier legacy scheduled report engine remains separate.

## Design decisions

- Reports follow the CCHQ example's executive overview, platform breakdown, ten-week charting, previous-period comparisons and explanatory analysis; the branding is original and distinctly META Reporting.
- No office task management, political recommendations, individual voter profiling or rankings of political actors.
- No data shown as zero when the API did not supply it. Reach and other deduplicated metrics are not summed as unique people across accounts.
- The `meta_metric_catalog` distinguishes currently demo-filled metrics from candidates needing permission checks and live API validation.

## Security / development notes

- Only a **publishable Supabase key** appears in `app.js`. This key is intended for public clients; RLS protects records.
- Never add a service-role key, business token, app secret or personal access token to this GitHub site.
- The original V4 workspace activation RPC continues to generate a security-definer advisory in the Supabase database linter, despite having a one-time-code check. Review or replace that older activation flow before adding sensitive production data.
- Demo data is public by design. Private data belongs in separate non-demo portfolios with RLS and thoroughly tested role assignments.
- Campaign aggregations in the fictional dataset are illustrative. Real Marketing API reporting must preserve attribution windows, objectives, currency and non-additive reach.
- For hundreds of assets, use server-side metric aggregation and paged queries rather than indiscriminately loading raw historical rows into browser memory. Version 7.0 is a tested **portfolio product prototype**, not a production load-tested service.
